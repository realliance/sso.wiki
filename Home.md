# Realliance operations

Realliance runs two services for its members:

| Service | Where | Config (all changes by PR) |
|---|---|---|
| **Realliance SSO** (Keycloak) | <https://sso.realliance.net> — off-site VPS | [`realliance/sso`](https://github.com/realliance/sso) (public), `realliance/sso-people` + `realliance/sso-secrets` (private) |
| **Realliance Forge** (Forgejo 15) | <https://git.realliance.net> — Chris's galaxy cluster | [`luma-homeops/docs/forgejo.md`](https://github.com/ChristopherJMiller/luma-homeops/blob/main/docs/forgejo.md) (deploy), `git.realliance.net/realliance/forge` (orgs/teams, private) |

Operators: Chris and Connor. The SSO's own runbook is in the repo:
[`docs/runbook.md`](https://github.com/realliance/sso/blob/main/docs/runbook.md); the
[README](https://github.com/realliance/sso#readme) explains people, apps and sign-in.

Pages here:

- [[Accounts and profiles|Accounts-and-Profiles]] — adding people, what they can edit themselves, access to apps
- [[Forge operations|Forge-Operations]] — granting and removing forge access, the inventory, merging
- [[Forge restore|Forge-Restore]] — getting the forge back from the Realliance B2 backups
- [[Gotchas]] — non-obvious behaviour we have already tripped over

This wiki is public: never put secrets, hidden-project names or personal details here.
