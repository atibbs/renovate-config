# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) policy for Andrew's repos. Part of the
software factory (`atibbs/factory`, private), split out because Renovate can't load a
preset from a private repo into a public one.

Opt a repo in with `renovate.json`:

```json
{ "extends": ["github>atibbs/renovate-config"] }
```

## Policy (`default.json`)

- Runs Monday before 6am Pacific; at most 5 open PRs per repo.
- All non-major updates for a repo are grouped into one PR and **auto-merge when every check passes**. If there are no checks, nothing auto-merges.
- Majors, 0.x minors and anything under `cms/` (Strapi on Railway) always wait for a human.
- New releases must be 3 days old before Renovate proposes them. Security fixes skip the wait.
- Security fixes target the **highest** fixed version, not the lowest, so they don't land on a release that has newer advisories.
- GitHub Actions are pinned to commit digests.

Repos without CI need auto-merge off. The preset's `packageRules` override a top-level
`"automerge": false`, so the opt-out has to be a rule:

```json
"lockFileMaintenance": { "automerge": false },
"packageRules": [{ "matchPackageNames": ["*"], "automerge": false }]
```
