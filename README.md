# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for `ashbrener` plugins
and repos.

## Usage

Add a `renovate.json` to any repo:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>ashbrener/renovate-config"]
}
```

Then enable the [Renovate GitHub App](https://github.com/apps/renovate) on the
repo. Change policy once here and every consuming repo inherits it.

## What the preset does

- Extends `config:best-practices` (pins Actions to digests, dependency
  dashboard, sensible defaults) and `:semanticCommits`.
- Auto-merges low-risk **GitHub Actions** updates (minor/patch/digest).
- Auto-merges **dev-dependency** patch/minor updates.
- Labels all dependency PRs `dependencies`.

Do not also enable Dependabot on repos that use this preset — the two would open
duplicate PRs.
