# pls-application-platform — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer would need to:
1.  Rename the `paperless` Django application name and update `DJANGO_SETTINGS_MODULE` from `paperless.settings` to the new application name.
2.  Replace or reconfigure the `SECRET_KEY` environment variable with a new, unique secret.
3.  Update `PAPERLESS_URL` if the application's base URL changes.
4.  Adjust `AUTO_LOGIN_USERNAME` and `HTTP_REMOTE_USER_HEADER_NAME` if different auto-login or remote user authentication strategies are desired.
5.  Reconfigure all `CELERY_` prefixed environment variables (e.g., `CELERY_BROKER_URL`, `CELERY_RESULT_BACKEND`) to point to the new message broker and result backend.
6.  Define and ensure writability of `DATA_DIR`, `EMPTY_TRASH_DIR`, `MEDIA_ROOT`, and `CONSUMPTION_DIR` for the new environment.
7.  Ensure `tesseract`, `gs`, and `convert` binaries are installed and accessible in the system's PATH.
8.  Update `REST_FRAMEWORK` settings, particularly `ALLOWED_VERSIONS` and `DEFAULT_AUTHENTICATION_CLASSES`, to match the new API versioning and authentication requirements.
9.  Modify the `pngx_cachalot_` prefix in `db_cache.py` if a different cache key namespace is preferred.
10. Adjust the `status_updates` WebSocket group name in `consumers.py` if a different group identifier is needed.

## Required environment variables

- `DJANGO_SETTINGS_MODULE`
- `SECRET_KEY`
- `ACCOUNT_ALLOW_SIGNUPS`
- `DISABLE_REGULAR_LOGIN`
- `PAPERLESS_URL`
- `ACCOUNT_DEFAULT_GROUPS`
- `ALLOWED_HOSTS`
- `AUTO_LOGIN_USERNAME`
- `DEBUG`
- `HTTP_REMOTE_USER_HEADER_NAME`
- `REST_FRAMEWORK`
- `CELERY_BROKER_URL`
- `CELERY_RESULT_BACKEND`
- `DATA_DIR`
- `EMPTY_TRASH_DIR`
- `MEDIA_ROOT`
- `CONSUMPTION_DIR`
- `CONVERT_BINARY`
- `OCR_OUTPUT_TYPE`
- `OCR_PAGES`
- `OCR_LANGUAGE`
- `OCR_MODE`
- `ARCHIVE_FILE_GENERATION`
- `OCR_IMAGE_DPI`
- `OCR_CLEAN`
- `OCR_DESKEW`
- `OCR_ROTATE_PAGES`
- `OCR_ROTATE_PAGES_THRESHOLD`
- `OCR_MAX_IMAGE_PIXELS`
- `OCR_COLOR_CONVERSION_STRATEGY`
- `OCR_USER_ARGS`

## Required peer capsules

- `pls-document-management`
- `pls-i18n`

## Invariants you must not break

- The `DJANGO_SETTINGS_MODULE` environment variable must always be set to `paperless.settings` for the application to load its configuration.
- The `SECRET_KEY` Django setting must be unique, strong, and kept secret, especially as it's used for Celery message signing.
- All directories specified by `DATA_DIR`, `EMPTY_TRASH_DIR`, `MEDIA_ROOT`, and `CONSUMPTION_DIR` must exist and be writable by the user running the Paperless services.
- Essential binaries (`tesseract`, `gs`, `convert`) must be discoverable in the system's PATH.
- Only superusers can change the superuser status of other users via the admin interface.
- The Celery `signed-pickle` serializer must correctly verify HMAC signatures to prevent deserialization attacks.
