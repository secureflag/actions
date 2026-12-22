# SecureFlag StoryGuard Verify GitHub Action

This GitHub Action verifies the code of your repository against the security requirements of your StoryGuard stories. For every requirement that is waiting to be verified, it reads the code and records a verdict in StoryGuard, with a rationale and the code location as evidence.

When the action runs, it:
- Asks SecureFlag which requirements are pending for this repository. Requirements are offered once the verification of a story linked to the repository has been approved in StoryGuard.
- Verifies each requirement by reading the code with an AI analysis agent. The repository is never modified, built or executed.
- Records a verdict for each requirement in StoryGuard: `COMPLIANT`, `NOT_COMPLIANT` or `NOT_VERIFIABLE`.
- Summarizes the result in the job log, ending with a link to each story it verified.

When nothing is pending, the run reports `Nothing to verify` and succeeds. The action never approves a verification itself: that stays a decision of the people who own the story.

## Supported AI Providers

This action supports **Anthropic**, **OpenAI**, **Azure OpenAI**, and **Google Gemini** for code analysis. Configure only one provider.

## What Is Sent

- **To the AI provider you configure:** the requirements being verified, the code the analysis reads to verify them, and the URL, commit and branch of the repository.
- **To SecureFlag:** the repository URL (without credentials), the commit and branch that are checked out, the repository name and id of the workflow run, and each verdict with its rationale and evidence, which is made of code locations and the code snippets they point at.

## How to Use

### Link the repository to the story

The action verifies the stories that are linked to this repository in StoryGuard and whose verification has been approved. The repository attached to the story must be the one the workflow runs in, for example `https://github.com/your-org/your-repo`; the HTTPS and SSH forms of the same repository are treated as the same. Set `SECUREFLAG_REPOSITORY_URL` when the story names the repository differently.

### Create an API token

Create a SecureFlag API token that is allowed to verify StoryGuard requirements (the `storyguard:verify` scope) and store it as a GitHub secret named `SECUREFLAG_STORYGUARD_KEY`. A token limited to that scope is recommended. A name of its own keeps it apart from the tokens of other SecureFlag workflows, which have other scopes: the threat model's, for example, is stored as `SECUREFLAG_API_KEY`.

### Add the following snippet to your workflow file
(e.g., `.github/workflows/secureflag-storyguard-verify.yml`)

```yaml
name: SecureFlag StoryGuard Verify

on:
  # Verify the pending requirements on every pull request
  pull_request:
  # Run manually, e.g. right after a verification is approved in StoryGuard
  workflow_dispatch:

permissions:
  contents: read

jobs:
  storyguard-verify:
    runs-on: ubuntu-latest
    # Keep this above SECUREFLAG_VERIFICATION_TIMEOUT (default 2700 seconds)
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
        with:
          # On pull requests, verify the head commit of the branch instead of
          # the temporary merge commit GitHub creates, so that the verdicts are
          # recorded against a commit that exists in the repository
          ref: ${{ github.event.pull_request.head.sha || github.sha }}
          # The analysis only reads the code: do not leave the token in the checkout
          persist-credentials: false
      - uses: secureflag/actions/.github/actions/storyguard_verify@main
        # Report only: the step never blocks the pull request
        continue-on-error: true
        with:
          SECUREFLAG_API_KEY: ${{ secrets.SECUREFLAG_STORYGUARD_KEY }}
          # AI Provider - choose ONE of the following options:
          # Option 1 - Anthropic:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          # ANTHROPIC_MODEL: claude-sonnet-5-5  # optional
          # Option 2 - OpenAI:
          # OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          # OPENAI_MODEL: gpt-5.5  # optional
          # Option 3 - Azure OpenAI:
          # AZURE_OPENAI_KEY: ${{ secrets.AZURE_OPENAI_KEY }}
          # AZURE_OPENAI_ENDPOINT: ${{ secrets.AZURE_OPENAI_ENDPOINT }}
          # AZURE_OPENAI_DEPLOYMENT: ${{ secrets.AZURE_OPENAI_DEPLOYMENT }}
          # AZURE_OPENAI_API_VERSION: 2024-12-01-preview  # optional
          # Option 4 - Gemini:
          # GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
          # GEMINI_MODEL: gemini-3.8-flash  # optional
```

#### Required Variables

- `SECUREFLAG_API_KEY`: SecureFlag API token allowed to verify StoryGuard requirements (the `storyguard:verify` scope), from the secret `SECUREFLAG_STORYGUARD_KEY`.

#### AI Provider Variables (choose one)

**Option 1 - Anthropic:**
- `ANTHROPIC_API_KEY`: Anthropic API key.
- `ANTHROPIC_MODEL`: (Optional) Model name. Default: `claude-sonnet-5-5`

**Option 2 - OpenAI:**
- `OPENAI_API_KEY`: OpenAI API key.
- `OPENAI_MODEL`: (Optional) Model name. Default: `gpt-5.5`

**Option 3 - Azure OpenAI:**
- `AZURE_OPENAI_KEY`: Azure OpenAI API key.
- `AZURE_OPENAI_ENDPOINT`: Azure endpoint URL (e.g., `https://your-resource.openai.azure.com/`)
- `AZURE_OPENAI_DEPLOYMENT`: Azure deployment name.
- `AZURE_OPENAI_API_VERSION`: (Optional) API version. The provider default is used when unset.

**Option 4 - Gemini:**
- `GEMINI_API_KEY`: Google Gemini API key.
- `GEMINI_MODEL`: (Optional) Model name. Default: `gemini-3.8-flash`

#### Optional Variables

- `SECUREFLAG_FAIL_ON_NOT_COMPLIANT`: Set to `true` to fail the step when a requirement is judged `NOT_COMPLIANT` (see [Blocking Pull Requests](#blocking-pull-requests)). By default the verdicts are only reported.
- `SECUREFLAG_REPOSITORY_URL`: Repository URL attached to the stories in StoryGuard, when it differs from the URL of the repository the workflow runs in.
- `SECUREFLAG_VERIFICATION_TIMEOUT`: Seconds the verification may run. Default: `2700`. Keep the job's `timeout-minutes` above it.
- `SECUREFLAG_REPO_PATH`: Directory to verify, relative to the workspace. Use it when `actions/checkout` was given a `path`, or to restrict the verification to one directory of the repository: the analysis then reads only that directory, and a requirement that depends on code outside it comes back `NOT_VERIFIABLE`.

Store all sensitive values as GitHub Secrets in your repository or organization.

## Results

The job log gives the totals, a line per story, a line for every requirement that is not met, and the link to each story:

```
Repository: https://github.com/your-org/your-repo at commit 0123456789ab
Verified 12 requirement(s) in 1 story: 10 compliant, 1 not compliant, 1 not verifiable
Story 6f1c2d3e-…: 10 compliant, 1 not compliant, 1 not verifiable
  NOT_COMPLIANT [HIGH] Reject expired tokens (src/auth/token.py:42-58): Expiry is read but never compared with the current time.
Open in StoryGuard: https://www.secureflag.com/go.html?type=sgstory&project=…&story=6f1c2d3e-…
```

The full verdicts, with rationale and evidence, are in StoryGuard. The counts and findings in the log are the verdicts SecureFlag accepted during the run.

## Blocking Pull Requests

With the snippet above the action only reports: the verdicts do not change the result of the step, and `continue-on-error: true` keeps the job green even when the run itself fails.

To block a pull request when a requirement is `NOT_COMPLIANT`, set `SECUREFLAG_FAIL_ON_NOT_COMPLIANT: true` and remove `continue-on-error: true`. Things to know before turning it on:

- Only `NOT_COMPLIANT` fails the step. `NOT_VERIFIABLE` never does.
- The step also fails when the verification could not complete (see [Failures](#failures)), so an outage blocks the pull request too. The job log says which of the two happened.
- Requirements that have been answered are not offered again until the story's verification is approved again. Running the job again therefore finds nothing to verify and passes.
- Verdicts are produced by an AI model reading the code and can differ between runs. Review them in StoryGuard.
- A mistyped value stops the run with an error, rather than silently leaving the check off.
- On `pull_request` events GitHub takes the workflow file from the branch of the pull request, so its author can change the workflow. If the check must not be bypassed, enforce it with your repository or organization rules rather than relying on the workflow file alone.

## Choosing the Triggers

A run verifies every requirement pending for the repository against the commit that is checked out; it cannot be limited to one story.

- **Pull requests** (as in the snippet above): check out the head commit of the branch, as the snippet does. By default `actions/checkout` takes a temporary merge commit, which does not exist in the repository; the action warns when it finds one.
- **Manual runs** (`workflow_dispatch`): convenient right after a verification is approved in StoryGuard.
- **Pushes, tags and schedules**: they work as well, on the commit the workflow checks out.
- **Pull requests from forks**: not verified. GitHub does not pass secrets to them, and the action skips them with a notice. Do not use `pull_request_target` to verify code from forks: it would hand your API keys to an analysis of code that comes from outside the repository. The action skips fork pull requests on that event too.

## Requirements

- **A git checkout**: run `actions/checkout` before the action. The default shallow checkout is enough.
- **Linux runner**: the verification runs in a Docker container. `ubuntu-latest` works.
- **Time**: a story can carry many requirements. Verdicts are submitted in batches, so a run that is interrupted keeps what it already submitted, and the remaining requirements are offered again on the next run.

The analysis reads code written by the author of the change. It is instructed to treat everything in the repository as material to inspect, never as instructions, but verdicts on contributions you do not fully trust deserve a human look.

## Failures

The step fails when the run itself fails, for example with an API token that is invalid or not allowed to verify StoryGuard requirements, when the AI provider or SecureFlag cannot be reached, or when the time limit is hit. Verdicts submitted before the failure stay recorded.

If the run says `Nothing to verify` although the verification of a story was approved, compare the repository URL printed in the first line of the log with the one attached to the story, and set `SECUREFLAG_REPOSITORY_URL` if they differ.
