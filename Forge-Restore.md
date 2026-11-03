# Forge restore

Everything needed to bring the forge back lives in the **Realliance** Backblaze B2 account (either
operator can get to it) and in `realliance/sso-secrets`:

| What | Where |
|---|---|
| Database: nightly `pg_dumpall` (00:30 UTC) | `realliance-forge-backups/spilo/acid-forgejo/…/logical_backups/*.sql.gz` |
| Repos, `data/` (SSH host key, avatars), `app.ini`: nightly `forgejo dump` (01:30 UTC) | `realliance-forge-backups/dump/forgejo-<UTC>.tar.gz` |
| LFS, packages, container images, attachments | `realliance-forge-objects` (live; deleted versions kept 30 days) |
| App secrets (`SECRET_KEY`, `INTERNAL_TOKEN`, JWT secrets), break-glass admin, signing key | `realliance/sso-secrets` `forge/` |

Backups are object-locked for 30 days; the backup key cannot delete. **A dump contains `app.ini` in
plain text** — whoever can read the backups bucket can read the forge's secrets.

## Order

1. Fresh Forgejo 15.0.11 + PostgreSQL 16, **not started yet**, with the app secrets from
   `sso-secrets` (never generate new ones: `SECRET_KEY` decrypts stored 2FA and OAuth secrets).
2. Database from the newest `spilo/` dump — **not** from the `forgejo-db.sql` inside a dump, which
   creates tables in an order that ignores Forgejo 15's foreign keys and does not load.
   Load as the postgres superuser, keep the target's role passwords, re-apply them after.
3. From the newest `dump/` archive (close in time to the DB dump): `repos/` → the repository root,
   `data/` → the data dir, `app.ini` → `custom/conf/app.ini` (owner uid 1000).
4. Start Forgejo; `forgejo admin regenerate hooks`; `forgejo doctor check --all`.
5. Check: sign in, `git ls-remote` a few repos, fetch an LFS object, compare the SSH host key.

On galaxy this is scripted: `luma-homeops/docs/forgejo/restore-drill.sh` (`up --fresh`, `check`,
`down`) restores into a throwaway namespace and compares with production — last run **2026-11-02,
passed** (~90 s).
