# pls-i18n — reusability notes

**Type:** `library`

## What the consumer must change to use this elsewhere

To reuse this capsule in a different project, the 'Project-Id-Version' header (currently 'paperless-ngx') in all '.po' files would need to be updated to reflect the new project name. The 'X-Crowdin-Project' (e.g., 'paperless-ngx'), 'X-Crowdin-Project-ID' (e.g., '500308'), 'X-Crowdin-Language' (e.g., 'af'), 'X-Crowdin-File' (e.g., '/dev/src/locale/en_US/LC_MESSAGES/django.po'), and 'X-Crowdin-File-ID' (e.g., '14') headers are specific to the Paperless-ngx Crowdin integration and would need to be removed or reconfigured for a new translation management system. The 'msgid' entries are tightly coupled to the source code of 'pls-application-platform', 'pls-document-management', and 'pls-mail-processor'. A new consumer would need to regenerate these 'msgid' entries from their own application's source code or replace them entirely with their own translatable strings. The directory structure 'src/locale/<lang_code>/LC_MESSAGES/' is standard for Gettext but might need adjustment if the new application uses a different i18n loading mechanism or path.

## Required peer capsules

- `pls-application-platform`
- `pls-document-management`
- `pls-mail-processor`

## Invariants you must not break

- All '.po' files must be valid Gettext Portable Object files.
- The 'msgid' entries in all '.po' files must accurately reflect the translatable strings present in the application's source code.
- Each '.po' file must contain a 'Language' header corresponding to its directory name (e.g., 'af_ZA' for 'src/locale/af_ZA/').
