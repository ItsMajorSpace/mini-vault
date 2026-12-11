# Host the server stack on Coolify, deployed on release

The server stack moves from the SSH + `deploy.sh` + host nginx setup of ADR 0005 to Coolify on the same server, as Bingoscape already did. Coolify's proxy (Traefik) now owns ports 80 and 443 on that server, so the nginx vhosts Mini Vault relied on are gone. The domains stay `auth.`, `sync.` and `api.minivault.bingoscape.org`, because every shipped app build has them compiled in.

- **Postgres** is its own Coolify PostgreSQL 18 resource with `wal_level = logical`, backed up daily to R2 (all databases, so roles are included) and once more before every deploy.
- **GoTrue, `migrate`, the write API and PowerSync** are one Coolify Docker Compose resource (`server/docker-compose.coolify.yml`) that pulls GHCR images by an immutable `IMAGE_TAG`. Coolify builds nothing.
- **PowerSync's config is baked into an image**, `mini-vault-powersync`, published by CI with the same tags as `mini-vault-server`. The sync rules therefore always match the server and roll back with it; a bind from the repository would follow the branch, not the tag.
- **Photos** live in a host directory, `/data/mini-vault/prod/photos`.
- **Deploys** run by hand with a tag, or on every published non-pre release, through `scripts/coolify-deploy.sh` (copied from Bingoscape). This replaces "every green commit on `main` deploys" from ADR 0005 and ADR 0006: the server now moves with app releases.

_Status: supersedes ADR 0005._

## Considered Options

- **Postgres inside the compose resource, as before**: keeps `init.sh` and the passwords in one place, but loses Coolify's scheduled R2 backups and the pre-deploy backup; the old setup kept its dumps on the same disk.
- **Keep deploying every green `main`**: there is no staging, so every merge would hit the only server real installs use. Releases already exist and are cut by hand.
- **PowerSync config bound from the repository or pasted inline (`content:`)**: no extra image, but a rollback would keep the newer sync rules, or the rules would live in Coolify instead of git.
- **Staging and test environments like Bingoscape's**: of no use until the app also ships a build pointed at them.

## Consequences

Coolify gives compose resources no rolling update: every deploy stops auth, sync and the API for the length of the migrations and the restart. The app is offline-first, so users only sync a little later. A failed migration leaves the stack down until the previous tag is deployed; migrations stay expand, then contract (ADR 0006).

A merge to `main` no longer reaches production on its own. Run the deploy workflow with the `sha-<short>` tag, or cut a release.

Photos are still not backed up.
