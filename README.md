# llmtap secret scan

A GitHub Action that fails the build if your repository contains a secret:

- **API and private keys**: Anthropic, OpenAI, AWS, GitHub, Slack, Stripe, Google, PEM private keys, JWTs and
  `password = "..."` style assignments.
- **Your own secrets, by exact value**: pass your CI secrets in `env` and the action fails if any of them appears
  anywhere in the repository, in plain, base64, hex, URL-encoded or JSON-escaped form. A pattern scanner can't tell
  that a base64 blob in a test fixture or a recorded API call is your production token; this can.
- **A committed `.env` file.**

Each finding is shown on its line in the pull request. The output names where a secret came from
(`OPENAI_API_KEY from the environment`), never the value.

It runs [`llmtap scan`](https://github.com/AshishAgrawal101/llmtap/blob/main/docs/guard.md#scanning-outside-the-proxy-llmtap-scan)
from [llmtap](https://github.com/AshishAgrawal101/llmtap), installed from PyPI into its own virtualenv, so it
doesn't touch your project's environment.

## Usage

```yaml
name: secrets
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: AshishAgrawal101/llmtap-scan-action@v1
        env:                       # optional: also fail if one of these values is anywhere in the repo
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

## Inputs

| Input | Default | |
|---|---|---|
| `paths` | `.` | Files or folders to scan, separated by spaces. In a git repository a folder means its tracked and untracked (not ignored) files. |
| `args` | | Extra flags for `llmtap scan`, e.g. `--exclude 'tests/fixtures/*'` or `--pii` |
| `version` | `0.6.0` | llmtap-proxy version from PyPI, or `latest` |
| `python` | `python3` | Python 3.11+ interpreter used to create the virtualenv |

## Fewer false positives

Skipped automatically:

- binary files, `node_modules`, virtualenvs and caches
- AWS's published example keys
- placeholders like `sk-ant-...`

To keep a line on purpose, add a comment containing `llmtap:allow` to it. To skip whole folders, use
`args: --exclude 'tests/fixtures/*'`.

## Locally and in pre-commit

```bash
pip install llmtap-proxy
llmtap scan .
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/AshishAgrawal101/llmtap
    rev: v0.6.0
    hooks:
      - id: llmtap-scan
```

## License

MIT
