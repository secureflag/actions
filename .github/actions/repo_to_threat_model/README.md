# SecureFlag Repo To Threat Model GitHub Action

This GitHub Action analyzes your codebase and generates threat models using SecureFlag's ThreatCanvas.

When the action runs, it:
- Scans your repository's codebase to understand its architecture and components.
- Uses AI to identify potential security threats and attack vectors.
- Generates a threat model in SecureFlag's ThreatCanvas format.

## Supported AI Providers

This action supports **Anthropic**, **OpenAI**, **Azure OpenAI**, and **Google Gemini** for code analysis. Configure only one provider.

## How to Use
### Add the following snippet to your workflow file
(e.g., `.github/workflows/threatcanvas.yml`)

```yaml
name: Generate Threat Model with ThreatCanvas

on:
  push:
    tags:
      - '*'

jobs:
  threat-model:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: secureflag/actions/.github/actions/repo_to_threat_model@main
        with:
          SECUREFLAG_API_KEY: ${{ secrets.SECUREFLAG_API_KEY }}
          SECUREFLAG_MODEL_UUID: ${{ vars.SECUREFLAG_MODEL_UUID }}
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

- `SECUREFLAG_API_KEY`: SecureFlag API key for authentication.
- `SECUREFLAG_MODEL_UUID`: UUID of the ThreatCanvas model to maintain. Each run updates that model incrementally: the existing model is fetched first and only nodes that the code changes clearly add or remove are changed, so re-running on unchanged code leaves the model as it is. The run log states in one line whether the model was changed and why.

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

- `SECUREFLAG_COMMANDS`: Comma-separated commands to run: `threatcanvas` (default), `sdlc-metrics`, `health-check`.
- `SECUREFLAG_REPO_PATH`: Restrict analysis to a specific directory within the repository.
- `SECUREFLAG_COMPONENT_LIMIT`: Hinted number of nodes in ThreatCanvas diagrams.

Store all sensitive values as GitHub Secrets in your repository or organization.
