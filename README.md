# Salp GitHub Actions

By default, [Salp](https://salp.app) updates one comment on each pull request
with the latest Minecraft downloads. New standalone projects include both
workflows. For an existing project, run `salp ci init` and commit both files
to the default branch.

Sign in to GitHub to download the files. Private repositories also require
read access. Choose **Phone** for QR codes or **Before and after** to review
changed models, textures, particles and sounds when a comparison is available.
**Phone** opens directly at `preview.salp.dev/phone`. The browser generates the
codes from the URL fragment. Treat the link as private for private projects.
**How to install** includes the offline QR page. **Before and after** still
downloads a standalone HTML file to open in your browser.

```yaml
# .github/workflows/salp-build.yml
name: Salp Build

on:
  pull_request:
  push:
    branches: [main]
    tags: ['v*']

permissions:
  contents: read

jobs:
  build:
    name: Check and build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: salpland/actions/build@v1
```

```yaml
# .github/workflows/salp-preview.yml
name: Salp Preview

on:
  workflow_run:
    workflows: [Salp Build]
    types: [requested, in_progress, completed]
  pull_request_target:
    types: [closed]
  # Once a day, marks downloads that GitHub deleted. Remove it to save the run.
  schedule:
    - cron: '23 4 * * *'

permissions:
  actions: read
  pull-requests: write

jobs:
  preview:
    name: Publish preview
    # The first attempt was announced by `requested`, so only reruns need `in_progress`.
    if: >-
      github.event_name != 'workflow_run' ||
      (github.event.workflow_run.event == 'pull_request' &&
      (github.event.action != 'in_progress' || github.event.workflow_run.run_attempt > 1))
    concurrency:
      group: salp-preview-${{ github.event.workflow_run.head_repository.full_name || github.event.pull_request.head.repo.full_name }}-${{ github.event.workflow_run.head_branch || github.event.pull_request.head.ref }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: salpland/actions/preview@v1
```

The build only reads the repository. The preview workflow never runs pull
request code. Omit it to keep downloads in the run summary only. Pre-release
downloads require explicit opt-in (`release: true`) and `contents: write`.

| Action                        | What it does                                                                                                                                                   |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `salpland/actions/build@v1`   | Installs Salp, runs `salp ci` (check, annotations, job summary, exports) and uploads each export as its own file.                                              |
| `salpland/actions/preview@v1` | Keeps one comment per pull request with the state and downloads of its latest commit, QR codes for phones and a before-and-after comparison of changed assets. |
| `salpland/actions/release@v1` | [Optional tag job](https://salp.app/docs/cli/ci#attach-files-to-github-releases). Attaches exports to the matching release or creates a draft.                 |
| `salpland/actions/setup@v1`   | Only installs a checksum-verified Salp CLI and puts `salp` on `PATH`.                                                                                          |

The `ci` build profile in `config.json` lists the exports, and follows your
`release` profile without any setup. Each pull request and branch gets its own
export channel, so a newer build replaces the older one in Minecraft. See the [walkthrough](https://salp.app/guides/pull-request-previews)
or the [CI reference](https://salp.app/docs/cli/ci).

## Development

Comments load their icons from `assets/` at the `v1` tag of the public
repository, so a renamed or changed file also changes comments that exist.

The actions run straight from source with the runner's Node and no
dependencies. Only the page that shows changes before and after is built, from
`page/` into `dist/`; without it, comments don't link that page. This folder is the source of truth; releases copy it to the
`salpland/actions` repository (see `docs/cli-release.md`).

```sh
pnpm -C packages/actions test
pnpm -C packages/actions build
```
