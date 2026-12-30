---
root: false
targets:
  - "*"
globs:
  - "pyproject.toml"
  - "uv.lock"
  - "environment.yml"
  - "install.R"
  - "dockerfiles/notebook/**/*"
  - ".github/workflows/fix_env.yml"
description: 依存パッケージの管理方法
---

# 依存関係の管理

notebook コンテナには、Python パッケージは `uv.lock` から（`--frozen --require-hashes`）、R パッケージは `install.R` からビルド時にインストールされる。

Python パッケージを追加する際は、`uv add` などで `uv.lock` も更新したうえで、`environment.yml` にも記載する必要がある。`fix_env.yml` ワークフローは、`pyproject.toml` にあって `environment.yml` にないパッケージがあるとエラーにする。また、両ファイルのバージョンを自動修正する PR を作成する。
