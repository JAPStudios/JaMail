# JaMail security review

Review date: 2026-11-28
Repository: https://github.com/JAPStudios/JaMail

## Immediate credential response

The current `import.py` contains a hard-coded Google OAuth client secret. It has been replaced in the current source with an environment-variable lookup (`GOOGLE_CLIENT_SECRET`). This source edit does not revoke the credential and does not erase it from prior Git history.

Required action in Google Cloud:
1. Identify the OAuth client associated with the exposed credential in project `jmail-420719`.
2. Rotate or delete the exposed client secret immediately.
3. Create a replacement secret only if the application has a reviewed server-side OAuth implementation.
4. Store the replacement in a managed secret store; never commit it to Git.
5. Review OAuth consent-screen publishing status, authorized redirect URIs, enabled APIs, scopes, and audit logs.
6. Review repository history and revoke any other exposed tokens or credentials. History rewriting alone is not a substitute for credential rotation.

## Findings

- `wix.config.json` references a site ID that does not match the JaMail Wix site context. The JaMail site ID returned by Wix is `2a0eb906-0783-48ce-aa84-fa9bf0cac827`; the checked-in config instead points to another JAPStudios site. Do not sync or publish until this mismatch is corrected deliberately.
- `auth.py` contains hard-coded demonstration usernames/passwords and a hard-coded placeholder JWT signing secret. This is not production authentication.
- `config.py` uses the Wix website URL as the SMTP host and database URL. These are not valid service endpoints.
- `server.py` repeats Express application declarations and references a `./db` module not present at repository root.
- `encryption_utils.py` generates a new key at import time and prints sample sensitive data. It is a demonstration, not persistent key management.
- `import.py` combines repeated function definitions, placeholder OAuth flows, broad account-data collection, and an exposed client secret. It does not demonstrate a reliable end-to-end import pipeline.
- `AndroidManifest.xml` includes a malformed Android namespace URL.
- The tracked `save.pickle` file should be reviewed for user data or secrets before further distribution. Do not load untrusted pickle files.

## Identity and privacy controls

Do not collect Social Security numbers, birth certificates, every government document, or biometric templates by default. Use a risk-based identity assurance model. Keep identity verification records separate from mailbox content and service-account data. Prefer a vetted identity provider that returns a limited verification result rather than retaining document images or fingerprint templates. Provide accessible alternatives for users who cannot complete video or biometric checks.

Account recovery must use multiple independent, revocable methods. A password should not be treated as a secret emergency proof of ownership. Enforce rate limits, MFA options, session revocation, audit logging, abuse response, data retention limits, encryption in transit and at rest, tested backups, and independent security review.

Law-enforcement disclosure must be governed by documented legal process, jurisdiction review, minimization, audit trails, and user-notice rules where legally permitted. Do not provide unrestricted authority access to all messages or cross-service data. Automated moderation flags are not proof of a crime and must not automatically trigger a police report without human review and a defined legal basis.

## Deployment gate

Do not deploy this repository as a live mailbox, identity-verification service, or government email system until credentials are rotated, the Wix-site mismatch is resolved, authentication and authorization are redesigned, data flows are documented, dependencies are updated, and security testing is completed.
