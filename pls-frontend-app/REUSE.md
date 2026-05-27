# pls-frontend-app — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

The production 'outputPath' (e.g., '../src/documents/static/frontend/') is hardcoded and assumes a specific relative path to the 'pls-application-platform' backend's static file serving directory. The API base URL, currently inferred as 'http://localhost:8000' from E2E HAR files, is configured via 'src/environments/environment.ts' and its production replacement, and would need to be updated for different deployment environments. The Angular component prefix 'pngx-' is specific to Paperless-ngx. The 'i18n.locales' paths (e.g., 'src/locale/messages.<lang>.xlf') are specific to the 'pls-i18n' integration. CORS configuration (e.g., 'Access-Control-Allow-Origin: http://localhost:4200') would need adjustment if the frontend is hosted on a different domain or port.

## Required peer capsules

- `pls-application-platform`
- `pls-i18n`

## Invariants you must not break

- The Angular application must successfully build into static assets without errors.
- The application must be able to communicate with the 'pls-application-platform' API using the configured base URL.
- All custom Angular components must adhere to the 'pngx-' prefix.
- All required internationalization message keys must be present and correctly mapped to the 'pls-i18n' library.
