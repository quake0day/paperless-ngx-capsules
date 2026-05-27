# Decomposition

**Source:** `https://github.com/paperless-ngx/paperless-ngx`

**Plan summary.** The paperless-ngx repository is a comprehensive document management system, primarily built with Django (Python) for the backend and Angular for the frontend. It includes features for document consumption, OCR, search, workflows, AI integration, and mail processing. The decomposition aims to separate the core document management logic, the main application platform, AI and mail functionalities, the frontend application, deployment configurations, internationalization resources, and development environment setup into distinct, reusable capsules.

## Capsules produced (8)

- [`pls-application-platform`](pls-application-platform/) — see [REUSE.md](pls-application-platform/REUSE.md)
- [`pls-document-management`](pls-document-management/) — see [REUSE.md](pls-document-management/REUSE.md)
- [`pls-ai-integration`](pls-ai-integration/) — see [REUSE.md](pls-ai-integration/REUSE.md)
- [`pls-mail-processor`](pls-mail-processor/) — see [REUSE.md](pls-mail-processor/REUSE.md)
- [`pls-frontend-app`](pls-frontend-app/) — see [REUSE.md](pls-frontend-app/REUSE.md)
- [`pls-deployment-platform`](pls-deployment-platform/) — see [REUSE.md](pls-deployment-platform/REUSE.md)
- [`pls-dev-environment`](pls-dev-environment/) — see [REUSE.md](pls-dev-environment/REUSE.md)
- [`pls-i18n`](pls-i18n/) — see [REUSE.md](pls-i18n/REUSE.md)

## Leftover files: 97

These files are considered leftover because they are either project-specific documentation, build configuration, CI/CD pipelines, repository metadata, or top-level project scripts that are not part of a reusable application component or library. They serve the purpose of managing the entire Paperless-ngx project rather than contributing to a specific, encapsulated functionality that could be reused independently in other projects.

## Next steps

```bash
# Validate every produced capsule
capsule validate .

# Reconstruct the whole composition into a runnable site
capsule reconstruct --from . --out ./out
```
