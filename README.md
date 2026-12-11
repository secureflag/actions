# SecureFlag GitHub Actions

This is a collection of SecureFlag's GitHub Actions for integrating our hands-on virtual labs and Knowledge Base articles into your CI/CD pipelines and GitHub experience.

## Actions

- [`assignments_check`](https://github.com/secureflag/actions/blob/main/.github/actions/assignments_check/README.md): Verify that contributors have completed their required SecureFlag assignments (initial, pending, or non-expired) before allowing code to be merged.

- [`advisory_training_check`](https://github.com/secureflag/actions/blob/main/.github/actions/advisory_training_check/README.md): Help enforce secure development practices by checking whether contributors have completed relevant security training.

- [`sarif_contextual_training`](https://github.com/secureflag/actions/blob/main/.github/actions/sarif_contextual_training/README.md): Augment Code Scanning Alerts by linking to relevant labs and articles from the SecureFlag Knowledge Base.

- [`repo_to_threat_model`](https://github.com/secureflag/actions/blob/main/.github/actions/repo_to_threat_model/README.md): Analyze your codebase and generate threat models using SecureFlag's ThreatCanvas.

- [`sdlc_metrics`](https://github.com/secureflag/actions/blob/main/.github/actions/sdlc_metrics/README.md): Send your repository's commit history to SecureFlag to measure how much of your code comes from security-trained developers.

- [`storyguard_verify`](https://github.com/secureflag/actions/blob/main/.github/actions/storyguard_verify/README.md): Verify your code against the security requirements of your StoryGuard stories and record a verdict for each one.