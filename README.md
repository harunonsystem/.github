# .github

This repository provides shared community health files, Renovate presets, and reusable workflows for repositories owned by [@harunonsystem](https://github.com/harunonsystem). The Renovate presets can also be referenced across owners.

Currently, the following files are managed here:

*   **`FUNDING.yml`**: Provides information on how to support my projects. If you'd like to support my work, please check the sponsor button in any of my repositories for details.
*   **`LICENSE`**: Defines the open-source license used across my projects.
*   **`renovate-config.jsonc`**: Shared Renovate preset for repositories where GitHub platform auto-merge is available.
*   **`renovate-config-private.jsonc`**: Shared Renovate preset for private repositories where GitHub platform auto-merge is unavailable.
*   **`renovate-npm-lockfile.jsonc`**: Opt-in npm/pnpm lockfile maintenance rules.

## Renovate presets

Use `renovate-config.jsonc` for public repositories and private repositories with GitHub platform auto-merge enabled. Use `renovate-config-private.jsonc` for private repositories on GitHub Free, where platform auto-merge is unavailable; it inherits the base preset, disables `platformAutomerge`, and enables `assignAutomerge` so Renovate assigns automerge PRs to the configured reviewer.

For repositories under another owner, such as `harunon-labs`, reference the presets with fully qualified `github>` preset references:

```jsonc
{
  "extends": [
    "github>harunonsystem/.github//renovate-config-private.jsonc"
  ]
}
```

For public repositories, or private repositories with platform auto-merge available, use the base preset instead:

```jsonc
{
  "extends": [
    "github>harunonsystem/.github//renovate-config.jsonc"
  ]
}
```

npm/pnpm repositories that should receive weekly lockfile maintenance can additionally extend `github>harunonsystem/.github//renovate-npm-lockfile.jsonc`.

## Reusable workflows

### `renovate-actions-lock.yml`

Regenerates `.github/workflows/actions.lock` on a Renovate PR branch and pushes the result. Call it from a thin workflow in each repository:

```yaml
name: Sync actions.lock on Renovate PRs
on:
  pull_request:
    types: [opened, synchronize, reopened]
    paths: [".github/workflows/**", ".github/actions/**"]

concurrency:
  group: renovate-actions-lock-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  sync:
    if: github.event.pull_request.user.login == 'renovate[bot]' && github.event.pull_request.head.repo.full_name == github.repository
    uses: harunonsystem/.github/.github/workflows/renovate-actions-lock.yml@main
    with:
      head-ref: ${{ github.event.pull_request.head.ref }}
    permissions:
      contents: write
```

---
