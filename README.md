[![StepSecurity Maintained Action](https://raw.githubusercontent.com/step-security/maintained-actions-assets/main/assets/maintained-action-banner.png)](https://docs.stepsecurity.io/actions/stepsecurity-maintained-actions)

<div align="center">

<a href="https://jactionlint.jdx.dev"><img src="https://jactionlint.jdx.dev/logo.svg" alt="" width="88" height="88"></a>

# step-security/jactionlint

**Lint, fix and run GitHub Actions workflows before you push.**

[Documentation](https://jactionlint.jdx.dev) · [Playground](https://jactionlint.jdx.dev/playground) · [Rules](https://jactionlint.jdx.dev/rules)

</div>

jactionlint is a linter and a local runner for GitHub Actions. It finds the bugs and the security holes in your workflows, composite actions and `dependabot.yml` and fixes what it can. It also runs the jobs of a workflow on your machine, actions included, with every step in a sandbox, and it updates the actions that your workflows use. One binary does the four things:
## Usage

```yaml
name: jactionlint
on:
  push:
    branches: [main]
  pull_request:

permissions: {}

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  jactionlint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: step-security/jactionlint@v2
```

### Upload findings to code scanning (SARIF)

```yaml
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: step-security/jactionlint@v2
        with:
          advanced-security: "true"
```

## Inputs

| Input | Description | Default |
|---|---|---|
| `version` | Exact `X.Y.Z` version of jactionlint to download. Pinning the action pins jactionlint too. | Bundled version |
| `executable` | Path of a pre-installed jactionlint binary. When set, `version` is ignored. | |
| `files` | Whitespace-separated list of files to check. Without it, checks all workflows, composite actions, `dependabot.yml` and the Actions lock file. | |
| `profile` | Rule profile: `correctness`, `default` or `pedantic`. | Config file or `default` |
| `config-file` | Path to the config file when it is not `.github/jactionlint.yaml`. | |
| `min-severity` | Hide findings below this level: `info`, `warn` or `error`. | |
| `strict-exit` | Fail the step for `warn` and `info` findings too, not only `error`. | `false` |
| `online` | Run checks that query the GitHub API: `true`, `false`, `cache` or `strict`. | Config file |
| `token` | GitHub API token for online checks. Not passed to jactionlint when `online` is `false`. | `github.token` |
| `annotations` | Annotate pull request files with findings. No effect when `advanced-security` is `true`. | `true` |
| `advanced-security` | Upload findings to code scanning as SARIF. Requires `security-events: write`. Takes precedence over `annotations`. | `false` |
| `fail-on-findings` | Fail the job when jactionlint reports findings and `advanced-security` is `true`. By default the findings are left to code scanning and the job fails only if jactionlint itself fails. No effect when `advanced-security` is `false`. | `false` |
| `color` | Colorize the text output. | `true` |
| `args` | Extra command-line options, split with shell word-splitting rules (e.g. `--ignore=unpinned-images`). | |
| `working-directory` | Directory to run jactionlint in. | `.` |

## Outputs

| Output | Description |
|---|---|
| `executable` | Path of the jactionlint executable the action used. |
| `sarif-file` | Path of the SARIF file, when `advanced-security` is `true`. |

## Issue

Tool documentation, rules reference and configuration guide: [jactionlint.jdx.dev](https://jactionlint.jdx.dev).

Report issues with this action at [step-security/jactionlint](https://github.com/step-security/jactionlint/issues).
