---
description: "このプロジェクト（alfred-quick-txt-save）の AI 向けコンテキスト。参照順、プロジェクト概要、常に守る憲章の要点、アーキテクチャ制約、テスト・コード規約、list と write のディスパッチ構成、設定項目、禁止事項、開発コマンドとリリース手順を扱う。タスク開始時に最初に読む。"
---
# AI_CONTEXT.md — alfred-quick-txt-save

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（機能仕様・データフロー）
- `docs/ui-design.md`（Alfred Script Filter UI 設計）
- `docs/developing-security.md`（自動セキュリティチェックと開発時のセキュリティ規則）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）
- `docs/applied-charter-principles.md`（憲章のまとめ全文）

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

Alfred 5 Script Filter ワークフロー。クリップボードのテキストを一発で `.txt` ファイルに保存する。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイアウト、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/quick-txt-save-alfred/  ← Alfred が実行する唯一のバイナリ
internal/quicksave/         ← 保存先パス解決・テキストのファイル書き込みロジック（コア、stdlib のみ）
internal/quicksavecmd/      ← Script Filter レスポンス生成（Alfred 依存はここまで）
internal/scriptfilter/      ← Alfred Script Filter JSON 型
workflow/                   ← Alfred パッケージ（info.plist / icon.png）
scripts/                    ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章をこのプロジェクト向けにまとめた全文は [docs/applied-charter-principles.md](docs/applied-charter-principles.md)
（言語・コミット・セキュリティ・UI・マネタイズなどの詳細な規則を確認するときに読む）。常に守る要点:

- 変更範囲は必要最小限（YAGNI）。TODO/FIXME を残さない。不要な依存を足さない（stdlib のみ）
- Scope 厳守。重要な不明点は作業前に 1 回でまとめて質問する
- 仕様・ルール・構成の変更と同じ作業で、関連ドキュメント（`docs/`、`AI_CONTEXT.md`、`README.md` 等）を更新する
- `docs/dev-charter/` は直接編集しない（`git subtree pull` のみ）。憲章に関わる不明点は `CHARTER_INDEX.md` から該当ファイル（原則 1〜2 件）だけを読む
- Issue は、リポジトリオーナーを `assignee` にして作る（`--assignee @me`）
- 公開面（README、コミット、Issue/PR、公開 API の docstring、エラー・ログ）は英語。日本語版が正本（`README-jp.md`）で、英語版は同一コミットで同期する
- Conventional Commits（feat / fix / refactor / docs / chore）、機能単位、WIP 禁止
- Alfred の結果アイテム（`title` / `subtitle`）に Unicode 絵文字を使わない（代替は ASCII 記号）
- シークレットをコミットしない。`--no-verify` を使わない

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/quick-txt-save-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/quicksavecmd/` はディスパッチ・レスポンス生成のみ — 保存先解決・書き込みロジックは `internal/quicksave/` に置く
- `internal/quicksave/` は Alfred 非依存の純粋ロジック — stdlib のみ使用し、単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` は panic を `recover()` でラップする（未捕捉 panic = Alfred が空白表示になる。ただし
  `write` サブコマンドは JSON 契約を持たない Run Script アクションのため対象外）

### Testing Conventions

- `internal/quicksave/`・`internal/quicksavecmd/` をテスト対象とする（`go test ./...`）
- クリップボードは Alfred の `{clipboard}` プレースホルダー経由でのみ渡され、Go コードは
  `pbpaste`/`pbcopy` を一切呼ばないため、実クリップボードの退避・復元は不要
- `SaveText` は `osascript` 経由の通知を呼ぶが、失敗時は無視するだけなので macOS 以外でも
  テストは通る（実際の通知内容の検証はしない）
- パス解決・ファイル書き込みロジックは `t.TempDir()`/`t.Setenv()` のみで完結させる

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシーは
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

### Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の各ノードの `script` キー（このプロジェクト固有のディスパッチ構成）:

```bash
./quick-txt-save-alfred list "$1"    # Script Filter（"save" キーワード）
./quick-txt-save-alfred write "$1"   # Run Script（保存実行）
```

`list` と `write` の間には Arguments and Variables ノードを挟み、Alfred の `{clipboard}`
プレースホルダーを `text` 変数に設定して渡す（`$1` は解決済みパスのまま素通し）。
`write` サブコマンドは `pbpaste` を自前で呼ばず、`os.Getenv("text")` で受け取るだけ
— クリップボード読み取りは Alfred 側の責務とし、Go 側では行わない。

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 現在の設定項目: `save_dir`（filepicker）/ `file_prefix`（textfield）/ `file_ext`（textfield）
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `DEVELOPING.md` を参照する。

### Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**（コンパイル済みバイナリのため通常余裕がある）

---

## AI Tool Assignments

- **使用ツール**: Claude Code、GitHub Copilot
- **標準担当の正本**: `docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**: なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/quick-txt-save-alfred/main.go` へのビジネスロジックの追加
- テストでの実際の HTTP 通信
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI に秘密情報を含むファイルやコードを渡すこと
- AI との会話ログのリポジトリへのコミット

---

## Development Commands

```bash
go build ./...                                  # ビルド
go test ./...                                   # テスト実行
make lint                                       # gofmt -l + go vet
make fmt                                        # gofmt -w（フォーマット適用）
make build-workflow                             # dist/*.alfredworkflow を生成
go run ./cmd/quick-txt-save-alfred list "notes" # Alfred をローカルでシミュレート
```

## Release Process

```bash
# workflow/info.plist のバージョンを更新
git tag v1.2.3
git push --tags
# GitHub Actions が .alfredworkflow を生成して GitHub Release を作成
```

Actions が実行できない場合（課金・spending limit の問題等）は、`make release`
でこのマシンから同じビルド・GitHub Release 作成を行える。タグの push・
Release 作成の実行前にそれぞれ確認を挟む。

---

*このファイルは `docs/dev-charter/` の内容をプロジェクト向けにまとめたものです。
憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新してください。*
