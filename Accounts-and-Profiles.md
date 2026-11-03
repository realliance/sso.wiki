# Accounts and profiles

**People are code.** Everyone is an entry in `realliance/sso-people/people.yaml` (private); the SSO
box applies it a few minutes after a PR merges. Usernames are permanent.

```yaml
  - username: example
    active: true
    groups: [/realliance, /apps/forgejo]   # /apps/<app> = may sign in to that app
    bootstrap:                             # used ONCE, when the account is created
      email: example@example.com
      first_name: Example
      last_name: Person                    # optional — leave it out if they prefer
```

- **Creating** sends a one-time invite (72 h) to set a password; MFA (passkey/security key, or
  TOTP with `mfa: totp`) is set up at first sign-in.
- **After creation the person owns their profile** — email, name and pronouns are edited on their
  account page (<https://sso.realliance.net>), and applies never revert them. Editing `bootstrap`
  later changes nothing.
- **Deactivate** with `active: false`. Removing an entry is refused.

## What people can do on their account page

- Name, email (re-verified on change), **pronouns** (optional), password, MFA, recovery codes.
- **Link GitHub** (Linked accounts — being set up): proves their GitHub username for Realliance tools such as the
  forge's GitHub mirroring. It is link-only — never a way to sign in.
- **Applications** lists the Realliance apps they can use, with links (e.g. the forge).

Profile fields reach apps over time: pronouns and avatars flow into the forge once *forge-sync*
exists (avatars are uploaded in the forge and published back to the SSO). A Matrix ID will be
verified by a bot, not typed.

## Access to apps

Each app is one `module "app"` block in `realm/apps.tf`; only members of `/apps/<app>` can sign in
to it (a Realliance account alone opens nothing). Group names reach an app only if it asks for the
`groups` scope.
