# pls-mail-processor — reusability notes

**Type:** `subsystem`

## What the consumer must change to use this elsewhere

To reuse this capsule, a consumer would need to:
1. Rename the Django application name 'paperless_mail' if integrating into a different project structure.
2. Configure the following environment variables/settings for OAuth integration: `GMAIL_OAUTH_CLIENT_ID`, `GMAIL_OAUTH_CLIENT_SECRET`, `OUTLOOK_OAUTH_CLIENT_ID`, `OUTLOOK_OAUTH_CLIENT_SECRET`.
3. Adjust `OAUTH_CALLBACK_BASE_URL`, `PAPERLESS_URL`, and `BASE_URL` settings to match the new application's deployment environment.
4. Update the hardcoded debug OAuth redirect URL `http://localhost:4200/mail` in `src/paperless_mail/oauth.py` if the frontend development server differs.
5. Ensure compatibility with the `pls-document-management` capsule's models (`Correspondent`, `DocumentType`, `Tag`, `PaperlessTask`) and tasks (`consume_file`), as well as `pls-application-platform`'s network utilities (`is_public_ip`, `resolve_hostname_ips`) and user model (`settings.AUTH_USER_MODEL`).
6. Adjust the hardcoded OAuth scopes (`https://mail.google.com/`, `offline_access`, `https://outlook.office.com/IMAP.AccessAsUser.All`) if different permissions are required.

## Required environment variables

- `GMAIL_OAUTH_CLIENT_ID`
- `GMAIL_OAUTH_CLIENT_SECRET`
- `OUTLOOK_OAUTH_CLIENT_ID`
- `OUTLOOK_OAUTH_CLIENT_SECRET`
- `OAUTH_CALLBACK_BASE_URL`
- `PAPERLESS_URL`
- `BASE_URL`
- `DEBUG`

## Required peer capsules

- `pls-application-platform`
- `pls-document-management`
- `pls-i18n`

## Invariants you must not break

- Each MailAccount must have a unique name per owner (or globally if no owner).
- Each MailRule must have a unique name per owner (or globally if no owner).
- OAuth access tokens for mail accounts must be refreshed before their expiration to maintain connectivity.
- Mail processing must strictly adhere to the order and conditions defined in MailRules.
- Sensitive credentials (passwords, refresh tokens) must be stored and handled securely.
