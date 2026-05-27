# pls-deployment-platform — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer will need to: 
- Rename the `COMPOSE_PROJECT_NAME` (default `paperless`) to avoid conflicts. 
- Replace the hardcoded `PAPERLESS_SECRET_KEY=change-me` in `docker-compose.env` with a strong, unique secret. 
- Change default database credentials (e.g., `MARIADB_USER=paperless`, `MARIADB_PASSWORD=paperless`, `POSTGRES_USER=paperless`, `POSTGRES_PASSWORD=paperless`) for production environments. 
- Adjust exposed ports (e.g., `8000:8000`, `8010:8000`, `3143:3143`, `8080:8080`) to avoid host port conflicts. 
- Configure volume mount paths (`./export`, `./consume`) to persistent host paths suitable for their environment. 
- Pin container image versions (e.g., `redis:8`, `mariadb:12`, `postgres:18`, `gotenberg:8.27`, `tika:latest`, `nginx:1.29.5-alpine`, `greenmail/standalone:2.1.8`, `paperless-ngx:latest`) to specific, stable versions for production deployments. 
- Adjust hardcoded internal service endpoints (e.g., `PAPERLESS_REDIS: redis://broker:6379`, `PAPERLESS_TIKA_GOTENBERG_ENDPOINT: http://gotenberg:3000`, `PAPERLESS_TIKA_ENDPOINT: http://tika:9998`) if not using a Docker Compose network or if service names differ. 
- Tune ImageMagick resource limits (`memory`, `map`, `area`, `disk`) in `docker/rootfs/etc/ImageMagick-6/paperless-policy.xml` based on available system resources and expected workload.

## Required environment variables

- `COMPOSE_PROJECT_NAME`
- `USERMAP_UID`
- `USERMAP_GID`
- `PAPERLESS_URL`
- `PAPERLESS_SECRET_KEY`
- `PAPERLESS_TIME_ZONE`
- `PAPERLESS_OCR_LANGUAGE`
- `PAPERLESS_OCR_LANGUAGES`
- `MARIADB_HOST`
- `MARIADB_DATABASE`
- `MARIADB_USER`
- `MARIADB_PASSWORD`
- `MARIADB_ROOT_PASSWORD`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `PAPERLESS_REDIS`
- `PAPERLESS_DBENGINE`
- `PAPERLESS_DBHOST`
- `PAPERLESS_DBUSER`
- `PAPERLESS_DBPASS`
- `PAPERLESS_DBPORT`
- `PAPERLESS_TIKA_ENABLED`
- `PAPERLESS_TIKA_GOTENBERG_ENDPOINT`
- `PAPERLESS_TIKA_ENDPOINT`
- `GREENMAIL_OPTS`
- `USER_IS_NON_ROOT`
- `PAPERLESS_SRC_DIR`
- `PAPERLESS_START_TIME_S`

## Required peer capsules

- `pls-application-platform`
- `pls-document-management`
- `pls-mail-processor`
- `pls-ai-integration`
- `pls-i18n`

## Invariants you must not break

- The 'webserver' container must always successfully connect to the configured database ('db') and Redis broker ('broker').
- Required volumes ('data', 'media', 'export', 'consume') must be correctly mounted and accessible by the 'webserver' container with appropriate permissions.
- ImageMagick policies, as defined in 'paperless-policy.xml', must be applied to enforce resource limits and restrict dangerous operations.
- The 'PAPERLESS_SECRET_KEY' must be a unique, strong secret in production deployments to ensure session security.
- All necessary environment variables for the chosen deployment configuration (e.g., database type, Tika/Gotenberg endpoints) must be correctly set and accessible to the respective containers.
