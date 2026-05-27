# pls-dev-environment — reusability notes

**Type:** `template`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer would need to change several hardcoded values and paths. Specific items include: the 'dockerComposeFile' name ('docker-compose.devcontainer.sqlite-tika.yml'), the 'service' name ('paperless-development'), the 'workspaceFolder' path ('/usr/src/paperless/paperless-ngx'), 'forwardPorts' (4200, 8000), and the 'containerEnv.UV_CACHE_DIR' path ('/usr/src/paperless/paperless-ngx/.uv-cache'). All Docker image names (e.g., 'docker.io/library/redis:7', 'docker.io/gotenberg/gotenberg:8.17', 'docker.io/apache/tika:latest') and the base image ('docker.io/node:24-trixie-slim') are specific. Volume mounts (e.g., '..:/usr/src/paperless/paperless-ngx:delegated', './data:/usr/src/paperless/paperless-ngx/data') are tied to the Paperless-ngx project structure. Environment variables like 'PAPERLESS_REDIS', 'PAPERLESS_TIKA_ENABLED', 'PAPERLESS_TIKA_GOTENBERG_ENDPOINT', 'PAPERLESS_TIKA_ENDPOINT', 'PAPERLESS_STATICDIR', 'PAPERLESS_DEBUG' are specific to Paperless-ngx configuration. VSCode extensions, launch configurations (e.g., 'Chrome: Debug Angular Frontend', 'Debug: Backend Server (manage.py runserver)') and tasks (e.g., 'Start: Celery Worker', 'Start: Frontend Angular', 'Maintenance: manage.py migrate') are tailored to Paperless-ngx services and command structures. The 'JBIG2ENC_VERSION' download URL is also specific to Paperless-ngx's builder project.

## Required environment variables

- `BUILDPLATFORM`
- `TARGETARCH`
- `JBIG2ENC_VERSION`

## Required peer capsules

- `pls-application-platform`
- `pls-frontend-app`
- `pls-document-management`

## Invariants you must not break

- The VSCode DevContainer must always provide a consistent and reproducible development environment.
- The 'paperless-development' service must always be able to build and run the Paperless-ngx application.
- Essential services (Redis, Gotenberg, Tika) must be available and correctly configured for the 'paperless-development' service.
- The 'uv' and 'prek' tools must be installed and functional within the container.
- The 'workspaceFolder' must always be '/usr/src/paperless/paperless-ngx'.
