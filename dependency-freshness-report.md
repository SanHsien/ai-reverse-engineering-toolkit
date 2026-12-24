# Dependency freshness report

## GitHub Actions (pinned in .github/workflows/)

| Package | Declared in | Requirement | Latest | Status |
| --- | --- | --- | --- | --- |
| `actions/checkout` | `ci.yml, codeql.yml, dependency-freshness.yml` | `actions/checkout@v7.0.1` | `7.0.1` | OK |
| `actions/setup-python` | `ci.yml, dependency-freshness.yml` | `actions/setup-python@v7.1.0` | `7.1.0` | OK |
| `github/codeql-action/analyze` | `codeql.yml` | `github/codeql-action/analyze@v4.39.6` | `4.39.7` | REVIEW UPDATE |
| `github/codeql-action/init` | `codeql.yml` | `github/codeql-action/init@v4.39.6` | `4.39.7` | REVIEW UPDATE |

Declared floors are compared with the current release at the precision each
declaration states. The installed environment is not inspected and no file is
edited by this check.

## Review policy

1. Read the release notes, then run the repository gate before raising anything.
2. Repin a GitHub Action by its new commit SHA with a `# vX.Y.Z` comment; do not
   switch a pinned SHA back to a floating tag.
3. Raising a floor only to silence this report is not an exit: a declaration is a
   compatibility promise. When the floor really must stay, record why:
   `# freshness-hold: <why>` on the declaring line for a standing policy, or an
   entry in `.github/dependency-deferrals.json` with `deferredLatest` for
   "reviewed, not now" (it expires once the registry passes that release).
