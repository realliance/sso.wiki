# Forge operations (git.realliance.net)

Sign-in is only through Realliance SSO. Never grant access in Forgejo by hand.

| SSO group (sso-people) | In the forge |
|---|---|
| `/apps/forgejo` | may sign in; account created on first sign-in |
| `/forgejo-admins` | site admin |
| `/realliance` | team `realliance/members` — write to every repo, create repos |
| `/realliance-maintainers` | team `realliance/maintainers` — admin on every repo |

Members and maintainers can never delete or transfer repos — only org Owners (declared in the
inventory) can. Org creation is admin-only: orgs are code.

## Groups sync only at sign-in

Granting takes effect at the person's next forge sign-in. **Taking away does not happen by itself**
(SSH keys and tokens never trigger a sync), so removals and demotions are always two steps:

**Removing someone**
1. sso-people: `active: false` (or drop `/apps/forgejo`), merge.
2. Forgejo: Site Administration → User Accounts → them → **Prohibit login**. This blocks their web
   session, API tokens and SSH at once. Until then, access lingers.

**Taking away admin or a team**
1. sso-people: remove the group, merge.
2. Forgejo: untick **Administrator** and/or remove them from the team. The next sign-in agrees.

*forge-sync* (planned) will do step 2 automatically.

## Changing orgs, teams, owners: the inventory

`git.realliance.net/realliance/forge` (OpenTofu, private) owns orgs, teams, Owners and a few
critical repos. Everyday repos are created freely and never appear there.

- Changes by PR, **signed commits**, only Owners merge or approve.
- Fast-forward is the only merge style (your signed commits land unchanged). From a laptop:
  `fj -H git.realliance.net pr merge realliance/forge#<n> -d`
- Then an operator applies (`tofu apply`, README in that repo).
- The forge signs merges and web edits with its own key ("Realliance Forge
  &lt;git@realliance.net&gt;"); without it, branches that require signed commits can't merge at all.

**`fj` (forgejo-cli) login:** add `git.realliance.net 41ec7227-eca9-435c-a904-1785bcae60b9` to
`~/.config/forgejo-cli/client_ids` (a public OAuth client id), then
`fj -H git.realliance.net auth login` signs in through the SSO in your browser.

## Before the first hidden org

Hidden-project names must never appear in a public repo or page. Before creating a hidden org:

1. Move the SSO-group → team map out of the forge's public deploy config.
2. Move the inventory repo out of the public `realliance` org (whose members can read every repo).
3. Set the GitHub `realliance` org's default repository permission to *none* (the inventory's
   private GitHub mirror is otherwise readable by every GitHub org member).
