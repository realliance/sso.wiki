# Gotchas

Things that already bit us, so nobody has to rediscover them.

**SSO / Keycloak**
- The `enrol` workflow emails *every* user created in the realm. Test users are created disabled,
  then enabled, or a test run burns Resend's free tier (100 mails/day, shared by SSO and forge).
- Undeclared user attributes are silently dropped: add new profile fields to `realm/user_profile.tf`.
- Group names in the `groups` claim are flat (last path segment) and only go to apps that ask.

**Forge / Forgejo 15**
- Groups, admin status and teams sync **only at sign-in**; SSO email changes are not synced at all.
- No CSRF tokens (it checks browser fetch metadata); the token form is at
  `/user/settings/applications/tokens/new`.
- A suspended (prohibit-login) account gets a normal-looking "Account is suspended" page (HTTP 200).
- The built-in SSH server has an RSA host key only.
- A branch that requires signed commits can't be merged unless the forge itself can sign ("won't
  sign: nokey"), even for a fast-forward.
- `forgejo dump`'s SQL does not load as-is (foreign-key order) — restore the DB from `pg_dumpall`.
- Notification mail is off for now (Resend quota); people get in-app notifications.
- "minio" in the config just means "an S3 server" (here Backblaze B2, which needs `md5` checksums).

**OpenTofu provider `svalabs/forgejo` 1.7.0**
- Cannot import organizations — orgs are always created by the inventory, never by hand.
- New repos get an unsigned auto-generated "Initial commit".
- The Owners team's units read back as `owner`, not `admin`.
