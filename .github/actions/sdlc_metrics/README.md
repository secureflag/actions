# SecureFlag SDLC Metrics GitHub Action

This GitHub Action sends your repository's commit history to SecureFlag. SecureFlag matches each commit to its author's secure coding training, to show how much of the code you ship comes from trained developers.

When the action runs, it:
- Asks SecureFlag for the last commit it received from this repository and branch.
- Collects the commits made since then, with the technologies each one touched (detected from the extensions of the changed files).
- Sends those commits to SecureFlag, where they appear in your organization's dashboards.

Each run only sends what is new, so it stays fast on large repositories, and running it again never duplicates data.

## What Is Sent

For each commit, only:
- its hash and date,
- its author's email, used to match the commit to a SecureFlag user,
- the names of the technologies it touched (e.g. `java`, `nodejs`, `python`).

Source code, diffs, file names and commit messages are never sent: the repository stays on your runner. Commits that touch no recognized technology (documentation, configuration, lockfiles) are not sent.

## How to Use

### Create an API token

An organization admin creates the token in the SecureFlag Management Portal, under **Settings** > **API Access Tokens**: create a token with the **Write SDLC data** scope and copy it right away, as it is shown only once. Store it as a GitHub secret named `SECUREFLAG_SDLC_KEY`. A name of its own keeps it apart from the tokens of other SecureFlag workflows, which have other scopes: the threat model's, for example, is stored as `SECUREFLAG_API_KEY`.

### Add the following snippet to your workflow file
(e.g., `.github/workflows/secureflag-sdlc-metrics.yml`)

```yaml
name: SecureFlag SDLC Metrics

on:
  push:
    tags:
      - '*'
  # Run on a schedule to keep the metrics current between releases
  # schedule:
  #   - cron: '0 2 * * *'
  workflow_dispatch:

permissions:
  contents: read

jobs:
  sdlc-metrics:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          # Full history is required
          fetch-depth: 0
      - uses: secureflag/actions/.github/actions/sdlc_metrics@main
        with:
          SECUREFLAG_API_KEY: ${{ secrets.SECUREFLAG_SDLC_KEY }}
```

#### Required Variables

- `SECUREFLAG_API_KEY`: SecureFlag API token with the **Write SDLC data** scope, from the secret `SECUREFLAG_SDLC_KEY`.

#### Optional Variables

- `SECUREFLAG_REPOSITORY`: Repository identifier reported to SecureFlag. Defaults to the repository the workflow runs in (`owner/repo`). SecureFlag tells the commits it already has apart by repository and branch, so keep this value the same on every run: changing it, even only in case, starts the history over under a new name.
- `SECUREFLAG_BRANCH`: Branch whose commits are reported. Defaults to the branch the workflow runs on, or to the repository's default branch on tag-triggered runs (see [Choosing the Triggers](#choosing-the-triggers)). Keep it the same on every run, for the same reason.
- `SECUREFLAG_SINCE`: One-off backfill. Reports the commits since this date (e.g. `2026-01-01`, or `90 days ago`) instead of resuming from the last commit SecureFlag received. Remove it after the backfill: while it is set, every run sends the whole period again (SecureFlag still stores each commit only once).
- `SECUREFLAG_REPO_PATH`: Path of the repository relative to the workspace, when `actions/checkout` was given a `path`.

Store all sensitive values as GitHub Secrets in your repository or organization.

## Choosing the Triggers

SecureFlag keeps the commits of each branch apart, and the first run on a branch sends its whole history. Choose triggers that always report the same branch, usually the default one:

- **Tags** (as in the snippet above): a tag-triggered workflow runs on the tag rather than on a branch, so the action reports the repository's default branch.
- **Schedule**: scheduled workflows run on the default branch.
- **Pushes**: limit them to the default branch (`branches: [main]`). Pushes to every branch would send the whole history again under each new branch name.
- **Pull requests**: not supported. Their commits have not landed yet, and their ref (`<number>/merge`) is not a branch. The action fails on `pull_request`, `pull_request_target` and `merge_group` events unless `SECUREFLAG_BRANCH` is set.

## Requirements

- **Full git history**: check out the repository with `fetch-depth: 0`. SecureFlag resumes from the last commit it received, and in a shallow checkout the commits made between two runs are missing, so they would never be sent. The action stops with an error on a shallow checkout.
- **Linux runner**: the commits are collected in a Docker container. `ubuntu-latest` works.

## Failures

The step fails when the run fails, for example with an invalid API token or when SecureFlag cannot be reached. Nothing is lost: the next run resumes from the last commit SecureFlag received. To keep the workflow green in that case, add `continue-on-error: true` to the step.
