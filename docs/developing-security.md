---
description: "コミット時・CI で動く自動セキュリティチェック（gitleaks など）の一覧と、開発時のセキュリティ規則（シークレット・クエリ文字列・依存関係）。フック・CI のセキュリティ設定を触る前や、コードをコミットする前に読む。"
read_when: "pre-commit・CI のセキュリティ検査を変更するとき、シークレットや外部入力の扱いを判断するとき"
---
# Security Checks and Rules

## Automated Checks

The following hooks run on every commit (pre-commit) and in CI (`security` job):

| Hook | What it detects |
|---|---|
| `gitleaks` (`.gitleaks.toml`) | Hardcoded secrets, API keys, local absolute paths |
| `detect-private-key` | SSH/TLS private key headers |
| `no-commit-dotenv` | `.env` files accidentally staged |
| `check-added-large-files` | Files over 500 KB |
| `gofmt` / `go-vet` | Formatting and suspicious Go constructs |

Do **not** skip hooks with `--no-verify`.

## Development Security Rules

- Never store secrets in `workflow/info.plist` or committed files; use Alfred's built-in encrypted keychain instead.
- Alfred query strings are passed to `cmd/quick-txt-save-alfred`; do not interpolate them into shell commands without sanitization.
- This project has no third-party Go dependencies by design; Dependabot monitors `.github/workflows/` automatically.

For vulnerability reporting, see [SECURITY.md](../SECURITY.md).
