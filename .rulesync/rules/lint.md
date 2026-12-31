---
root: false
targets:
  - "*"
globs:
  - "dockerfiles/**/*"
  - "**/*.sh"
  - ".github/workflows/**/*"
  - ".github/linters/**/*"
description: Linter の指摘を無効化する際の決まりごと
---

# Linter の指摘の無効化

- hadolint や ShellCheck の指摘を無効化するときは、必要な最小の範囲で無効化する。該当箇所だけで済むなら、`# shellcheck disable=SC2016` のようにその箇所だけで無効化する。リポジトリ全体で当てはまらないルールなら、設定ファイルでルールごと無効化してよい。
