# .github

This repository provides common community health files for all public repositories owned by [@harunonsystem](https://github.com/harunonsystem).

Currently, the following files are managed here:

*   **`FUNDING.yml`**: Provides information on how to support my projects. If you'd like to support my work, please check the sponsor button in any of my repositories for details.
*   **`LICENSE`**: Defines the open-source license used across my projects.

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
