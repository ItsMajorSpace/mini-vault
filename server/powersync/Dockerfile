# PowerSync with this repository's config baked in, for production on Coolify (ADR 0013). CI publishes it as
# ghcr.io/itsmajorspace/mini-vault-powersync with the same tags as mini-vault-server, so the sync rules always
# match the server image and roll back with it. The dev stack (docker-compose.yaml) mounts this folder instead.
FROM journeyapps/powersync-service:1.28.3
COPY service.yaml sync-config.yaml /config/
ENV POWERSYNC_CONFIG_PATH=/config/service.yaml
