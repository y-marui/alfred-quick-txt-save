---
description: "docs/architecture.md の更新案を、ローカル LLM（読み取り専用）に作らせるためのプロンプト集。主 AI が実ファイルで検証してから保存する前提で、ドキュメントを更新するときに読む。"
---
# Maintenance Prompts

Prompts for a local LLM (read-only) to draft updates to `docs/` files. The
primary AI reviews and verifies against real files before saving anything.

## Update docs/architecture.md

```
Review this project's directory structure and entry points.

Steps:
1. List top-level directories and their purpose
2. Identify entry points (main packages, executables)
3. List key external dependencies (from go.mod)
4. Propose an update to docs/architecture.md following this format:

# Architecture

## Overview
<!-- 3 lines max -->

## Entry Points
- `path/file` — description

## Directory Structure
| Directory | Role |
|---|---|

## Key Dependencies
| Library / Module | Purpose |
|---|---|

Note: keep Overview to 3 lines max. Don't list file-level detail. List only key dependencies, not every one.
```
