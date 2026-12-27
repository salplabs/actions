<p align="center">
  <a href="https://salp.app/guides/pull-request-previews">
    <img src="images/hero.webp" width="100%" alt="Salp: Play every pull request. GitHub Actions for Bedrock add-ons. A slider moves over a blocky mob and shows its new gold tooth.">
  </a>
</p>

<h1 align="center">Salp for GitHub Actions</h1>

<p align="center">
  Somebody changes a mob. Your whole team can play it before it ships.
</p>

<p align="center">
  <a href="https://salp.app/guides/pull-request-previews"><strong>Guide</strong></a> ·
  <a href="https://salp.app/docs/cli/ci">Docs</a> ·
  <a href="https://github.com/salpland/salp">Salp</a>
</p>

<br>

<p align="center">
  <img src="images/comment.webp" width="760" alt="A pull request comment that says Ready to play, with cards for the add-on, a page for phones and a before and after comparison">
</p>

<p align="center">
  One comment on every pull request, always with the latest build.
</p>

## Set it up

In your [Salp project](https://salp.app/guides/existing-addon), run:

```sh
salp ci init
```

Commit the two new files to your default branch and open a pull request. Done.

<details>
<summary><strong>Add the files by hand</strong></summary>
<br>

The first workflow checks and builds your add-on.

```yaml
# .github/workflows/salp-build.yml
# Checks this project and builds it for Minecraft on every pull request.
# The `ci` profile in config.json chooses the exports. See https://salp.app/docs/cli/ci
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
      - uses: salpland/actions/build@main
```

The second one writes the comment. It never runs code from the pull request.

```yaml
# .github/workflows/salp-preview.yml
# Keeps one comment on each pull request with its Minecraft downloads.
# It never checks out or runs code of the pull request. See https://salp.app/docs/cli/ci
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
      - uses: salpland/actions/preview@main
```

</details>

## See what changed

![The comparison page with a mob twice, side by side. On the right it has a new gold tooth](images/before-and-after.webp)

Compare models, textures, particles and sounds without starting the game.

## The actions

|                                 | What it does                           |
| ------------------------------- | -------------------------------------- |
| [`build`](build/action.yml)     | Checks your add-on and builds it       |
| [`preview`](preview/action.yml) | Keeps the comment up to date           |
| [`release`](release/action.yml) | Adds the files to a GitHub release     |
| [`setup`](setup/action.yml)     | Installs `salp` for your own workflows |

Use them as `salpland/actions/build@main`. The [docs](https://salp.app/docs/cli/ci) have every setting.

<br>

<p align="center">
  <sub>
    Salp is in alpha, and open source under the <a href="https://github.com/salpland/salp/blob/main/LICENSE">AGPL 3.0</a>. Your add-ons stay yours.<br>
    Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
  </sub>
</p>
