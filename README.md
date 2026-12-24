# Renovate Presets

Collection of out-of-the-box [Renovate](https://github.com/renovatebot/renovate) [config presets](https://docs.renovatebot.com/config-presets/) for various PLs, frameworks, and tools

## Getting Started

1. Choose presets for your project
1. Extend them in your Renovate config file

_renovate.json_

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>aentwist/renovate//presets/default"]
}
```

Feel free to combine these with other presets, such as Renovate [default presets](https://docs.renovatebot.com/presets-default/).

## Config Preset Features

### [default](presets/default.json)

`github>aentwist/renovate//presets/default`

- Extends [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices) and [`:automergeBranch`](https://docs.renovatebot.com/presets-default/#automergebranch)
- Ignores presets' opinionated `rangeStrategy` modifications
- Require manual action for breaking updates
- Automerge non-breaking version updates and digest updates
- Batch updates on the 1st and 3rd Monday of every month from 12-8am

### [gitlab](presets/gitlab.json)

`github>aentwist/renovate//presets/gitlab`

- Add GitLab-style labels to merge requests and Dependency Dashboard issues

### [node](presets/node.json)

`github>aentwist/renovate//presets/node`

- Enable npm minimum release age security setting
- [`dedupe`](https://docs.npmjs.com/cli/v8/commands/npm-dedupe) after updating
- Handle minor TypeScript releases, which may break type-checking
- Group jsdom

### [pre-commit](presets/pre-commit.json)

`github>aentwist/renovate//presets/pre-commit`

- Enable pre-commit
- Wait to update pre-commit mirrors for "unpublishable" packages until they are unpublish-safe
- Group pre-commit mirrors with their respective packages

### [python](presets/python.json)

`github>aentwist/renovate//presets/python`

- Group python
- Handle minor python releases from GitHub tags and Docker, which may be breaking

## Examples

### Vue with pre-commit and GitLab labels

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>aentwist/renovate//presets/default",
    "github>aentwist/renovate//presets/node",
    "github>aentwist/renovate//presets/pre-commit",
    "github>aentwist/renovate//presets/gitlab"
  ]
}
```

## See Also

- [`ignorePresets`](https://docs.renovatebot.com/configuration-options/#ignorepresets)
