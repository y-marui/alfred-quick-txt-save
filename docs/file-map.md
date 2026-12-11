---
description: "このワークフローのファイル単位の依存関係（エントリポイント、internal/ の各パッケージの役割と依存先）を日本語でまとめたもの。コードを探索・変更する前に読む。"
---
# File Map

_最終更新: 2026-09-05_（クリップボード読み取りをAlfredネイティブの `{clipboard}` プレースホルダーへ移管）

## Entry Point

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `cmd/quick-txt-save-alfred/main.go` | Alfred が実行する唯一のバイナリ。サブコマンド (`list`/`write [path]`) ディスパッチのみ | `internal/quicksavecmd`、`internal/quicksave`、`internal/scriptfilter` |

## Alfred JSON (`internal/scriptfilter/`)

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `internal/scriptfilter/scriptfilter.go` | Script Filter JSON レスポンス型・エンコード | — |

## Application Layer (`internal/`)

| ファイル | 役割 | 主な依存先 |
|---|---|---|
| `internal/quicksave/quicksave.go` | 保存先パス解決（`save_dir`/`file_prefix`/`file_ext` 環境変数、衝突回避） | — |
| `internal/quicksave/save.go` | ファイル書き込み・macOS 通知（保存成功/クリップボード空/書き込み失敗）。クリップボードの読み取りは `workflow/info.plist` の Arguments and Variables ノード（`{clipboard}` → `text` 変数）が担い、このパッケージは `text` を受け取るのみ。`path` が空（Universal Action 経由）のときは `ResolvePath("")` で自動生成名を使う | — |
| `internal/quicksavecmd/quicksavecmd.go` | `list` サブコマンド用の Script Filter レスポンス生成 | `internal/quicksave`、`internal/scriptfilter` |
