# Deploying the server stack

Production runs on Coolify on the Bingoscape server ([ADR 0013](adr/0013-host-on-coolify.md)), in its own Coolify
project `mini-vault`. Bingoscape's runbook (`docs/COOLIFY.md` in that repository) covers the Coolify instance itself.

| Service   | Coolify resource                         | Container port | Public URL                            |
|-----------|------------------------------------------|----------------|---------------------------------------|
| GoTrue    | compose resource, service `auth`         | 9999           | https://auth.minivault.bingoscape.org |
| PowerSync | compose resource, service `powersync`    | 8080           | https://sync.minivault.bingoscape.org |
| Write API | compose resource, service `api`          | 8000           | https://api.minivault.bingoscape.org  |
| `migrate` | compose resource, one-shot               |                |                                       |
| Postgres  | PostgreSQL 18 resource, `wal_level=logical` | 5432 (internal) |                                    |

The compose resource reads [`server/docker-compose.coolify.yml`](../server/docker-compose.coolify.yml) and pulls
`ghcr.io/itsmajorspace/mini-vault-server` and `ghcr.io/itsmajorspace/mini-vault-powersync` (PowerSync with
`server/powersync/` baked in) at the tag in `IMAGE_TAG`. CI publishes both images, with the same tags, on every push to
`main` (`sha-<short>`) and every `v*.*.*` tag (`1.2.3`, no `v`). Both packages must be public: Coolify pulls without a
login.

A deploy stops the whole stack, runs `migrate`, then starts `api` and `powersync`. Coolify gives compose resources no
rolling update, so there is a short outage every time. A failed migration leaves the stack down until the previous tag
is deployed again.

## Deploying

- **On a release:** publishing a GitHub Release that is not a pre-release deploys its images (see
  [releasing.md](releasing.md)). The workflow waits until CI has published them.
- **By hand:** Actions → **Deploy to Production (Coolify)** → Run workflow, with `image_tag` = `sha-<short>` of a commit
  on `main`, or a release version such as `0.9.1`. Never `main` or `latest`: Coolify only pulls a tag it does not have
  yet, so a moving tag keeps the old image. The script refuses them.
- Either way the workflow takes a database backup first and waits for it; if the backup fails, nothing is deployed.
- **Rollback:** run the workflow with an earlier tag (Coolify's deployment history shows the previous one). Migrations
  are not reverted, so they must work with the previous server too: expand, then contract.

A merge to `main` does not deploy. The old **Deploy to Production** workflow (SSH) must not be run; it is removed
after the cutover.

## Settings

### Compose resource environment variables

| Variable                | Value                                                                                       |
|-------------------------|---------------------------------------------------------------------------------------------|
| `IMAGE_TAG`             | set by the deploy workflow; set by hand only for the very first deploy                      |
| `DB_HOST`               | the Postgres resource's internal hostname (the host part of its internal URL, its UUID)     |
| `POSTGRES_PASSWORD`     | the `postgres` user's password on that resource                                             |
| `AUTH_DB_PASSWORD`      | password of the `supabase_auth_admin` role                                                  |
| `POWERSYNC_DB_PASSWORD` | password of the `powersync_role` role                                                       |
| `JWT_SECRET`            | GoTrue signs tokens with it; PowerSync and the API verify them. Changing it signs everyone out |
| `JWT_EXPIRY`            | optional, seconds, default 3600 (PowerSync rejects more than 24 h)                          |
| `HOST_PHOTOS_DIR`       | `/data/mini-vault/prod/photos`                                                              |
| `SMTP_*`                | unset until SMTP is set up (#76)                                                            |

The three passwords go into connection URLs: use only letters, digits and `. _ ~ -`. They live in the database's roles
too, so changing one here alone breaks the stack: change the role's password in Postgres as well.

Also on the compose resource: **Connect to Predefined Network** on (so the services reach Postgres), the domains from
the table above as `https://<domain>:<container port>` on each service, and **Auto Deploy** off (the workflow deploys).

### GitHub

Settings → Environments → `production`:

| Name                  | Kind     | Value                                                                  |
|-----------------------|----------|------------------------------------------------------------------------|
| `COOLIFY_URL`         | variable | `https://coolify.bingoscape.org`                                       |
| `COOLIFY_APP_UUID`    | variable | UUID of the compose resource                                           |
| `COOLIFY_DB_UUID`     | variable | UUID of the Postgres resource                                          |
| `COOLIFY_BACKUP_UUID` | variable | UUID of that database's scheduled backup                               |
| `COOLIFY_TOKEN`       | secret   | a Coolify API token with the **read**, **write** and **deploy** permissions |

## Backups

- **Database:** the Postgres resource backs up all databases (`pg_dumpall`, roles included) daily to the R2 storage,
  keeping 14, plus one taken by the deploy workflow before every deploy.
- **Photos** (`/data/mini-vault/prod/photos`): not backed up yet.

To restore: stop the compose resource, restore the backup in the Postgres resource's backups list (or import a file
from R2), start the compose resource. A restore drops everything written since the backup, so take a fresh backup first.

## Cutover from the old stack (once)

The old stack ran as the compose project `mini-vault` in `~/mini-vault` behind nginx. Its data is in the Docker volumes
`mini-vault_pg_data` and `mini-vault_photos`, and its secrets are in `~/mini-vault/.env`. These steps move the data
over and keep the same passwords and `JWT_SECRET`, so existing accounts and app sign-ins keep working.

1. **Merge the Coolify PR** and let CI publish. In GitHub → your profile → Packages → `mini-vault-powersync` →
   Package settings, set the visibility to **Public** (the first publish of a new package is private). Note the
   `sha-<short>` tag of the merge commit.
2. **Read the old secrets** on the server: `cat ~/mini-vault/.env`. You need `POSTGRES_PASSWORD`, `AUTH_DB_PASSWORD`,
   `POWERSYNC_DB_PASSWORD`, `JWT_SECRET` and `JWT_EXPIRY` (if set).
3. **Dump the old database.** Stop everything that writes, keep Postgres up, dump the roles and the `postgres`
   database:

   ```sh
   cd ~/mini-vault
   docker compose stop auth api powersync
   docker compose up -d postgres
   mkdir -p ~/mini-vault-cutover && chmod 700 ~/mini-vault-cutover
   docker compose exec -T postgres pg_dumpall -U postgres --roles-only > ~/mini-vault-cutover/roles.sql
   docker compose exec -T postgres pg_dump -U postgres -d postgres > ~/mini-vault-cutover/postgres.sql
   ```

   `powersync_storage` is not moved: PowerSync rebuilds it from the data on first start.
4. **Copy the photos** into the new host directory:

   ```sh
   sudo install -d /data/mini-vault/prod/photos
   docker run --rm -v mini-vault_photos:/from:ro -v /data/mini-vault/prod/photos:/to alpine cp -a /from/. /to/
   ```

5. **Create the Coolify project** `mini-vault`, environment `production`.
6. **Create the Postgres resource** (PostgreSQL 18) in it. Before starting it:
   - Username `postgres`, password = the old `POSTGRES_PASSWORD`, initial database `postgres`.
   - **Custom PostgreSQL configuration:**

     ```
     listen_addresses = '*'
     wal_level = logical
     ```

   - Not public, no domain. Start it.
7. **Restore** into it. Find its container with `docker ps --filter name=<postgres resource UUID>`, then:

   ```sh
   C=<postgres container name>
   # The postgres role already exists; skip it, keep the others (with their passwords and search_path).
   grep -v -E '^(CREATE|ALTER) ROLE postgres( |;)' ~/mini-vault-cutover/roles.sql \
     | docker exec -i "$C" psql -v ON_ERROR_STOP=1 -U postgres -d postgres
   docker exec -i "$C" psql -v ON_ERROR_STOP=1 -U postgres -d postgres < ~/mini-vault-cutover/postgres.sql
   docker exec -i "$C" psql -v ON_ERROR_STOP=1 -U postgres -d postgres <<'SQL'
   GRANT CREATE ON DATABASE postgres TO supabase_auth_admin;
   CREATE DATABASE powersync_storage OWNER powersync_role;
   SHOW wal_level;
   SQL
   ```

   The last line must print `logical`.
8. **Set up its backup:** a scheduled backup to the R2 S3 storage (the one Bingoscape uses), daily, keeping 14, all
   databases. Run it once by hand and check it succeeded. Note the database UUID and the backup UUID.
9. **Create the compose resource** in the same project: Docker Compose from this repository, branch `main`, compose
   file `server/docker-compose.coolify.yml`. Then:
   - Domains: `auth` → `https://auth.minivault.bingoscape.org:9999`, `powersync` →
     `https://sync.minivault.bingoscape.org:8080`, `api` → `https://api.minivault.bingoscape.org:8000`.
   - **Connect to Predefined Network** on, **Auto Deploy** off.
   - Environment variables as in [the table](#compose-resource-environment-variables), with the old passwords and
     `JWT_SECRET` from step 2, `DB_HOST` from step 6, and `IMAGE_TAG` = the tag from step 1.
10. **Deploy** it from Coolify (only this first time). Watch the `migrate` log: it should finish without errors on the
    restored schema. Traefik issues the three certificates.
11. **Check it:**

    ```sh
    curl -fsS https://auth.minivault.bingoscape.org/health
    curl -fsS https://api.minivault.bingoscape.org/health
    curl -fsS -o /dev/null -w '%{http_code}\n' https://sync.minivault.bingoscape.org/probes/liveness
    ```

    Then sign in with an existing account in the app: your Collections and photos are there and a change syncs to a
    second device.
12. **GitHub:** add the [settings above](#github) to the `production` environment (create a Coolify API token with
    read, write and deploy). Run **Deploy to Production (Coolify)** with the same tag once, to prove the workflow,
    backup included.
13. **Stop the old stack**, keeping its data: `cd ~/mini-vault && docker compose stop`. Leave the volumes,
    `~/mini-vault` and `~/mini-vault-cutover` for two weeks, then remove them
    (`docker compose down -v`, `rm -rf ~/mini-vault ~/mini-vault-cutover`) and the old nginx vhost
    (`/etc/nginx/sites-*/minivault`). The follow-up PR removes the old workflow, `deploy.sh`, the nginx example,
    `docker-compose.prod.yaml` and the `SSH_*` and old database secrets from GitHub.

## On the server

Coolify shows each container's logs and the deployment log (the `migrate` output is in the `migrate` container). For a
shell in the database, use the Postgres resource's terminal in Coolify, or `docker exec -it <container> psql -U postgres`.
