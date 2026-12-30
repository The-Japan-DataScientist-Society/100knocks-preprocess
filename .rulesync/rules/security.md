---
root: false
targets:
  - "*"
globs:
  - "docker-compose.yml"
  - "dockerfiles/**/*"
  - "docker/.jupyter/**/*"
  - "docker/db/**/*"
  - "docker/work/**/*.ipynb"
  - ".github/workflows/**/*"
  - "pyproject.toml"
  - "uv.lock"
  - "environment.yml"
  - "install.R"
  - "go.mod"
description: 悪意ある入力や操作に備えるためのルール
---

# セキュリティ

本リポジトリは、学習者が手元で動かす環境と、書き込み権限のあるトークンで動くワークフローを含みます。
実装やレビューでは、正しく動くかに加えて、悪意ある入力や操作に耐えられるかを必ず確認してください。

- JupyterLab はトークン認証を無効にしており、ポートは `127.0.0.1` にのみ公開している。`docker-compose.yml` のポート設定を変更して外部ネットワークに公開しないこと。DB のポートも同様。
- `docker-compose.yml` の DB のパスワードは、ローカルの学習環境専用の固定値である。本物の認証情報を書き込んだり、ノートブックやログに出力したりしない。
- ワークフロー
  - PR のブランチ名やタイトル、PR 内のファイルなどの外部から入る値は、攻撃者が自由に決められるものとして扱う。
  - `run:` や `script:` には `${{ }}` で埋め込まず、`env:` 経由で渡す。シェルでは変数を必ずダブルクォートで囲み、外部から入る値を `eval` や文字列からのコマンド組み立てに使わない。
  - `GITHUB_ENV` や `GITHUB_OUTPUT` に外部から入る値を書き込む場合は、改行で別の値を注入されないよう、ランダムな delimiter の heredoc 形式で書き込む。
  - `permissions` は必要最小限にし、`actions/checkout` には `persist-credentials: false` を付ける。`pull_request_target` や `workflow_run` で PR のコードを書き込み権限付きで実行しない。
  - トークンをログやエラーメッセージに出さない。
- 新しい外部の Actions はコミットハッシュで固定し、`.github/workflows/actions.lock` を更新する。依存パッケージは、公開から日が浅い版を避ける。
- ノートブックの Colab / SageMaker Studio Lab 向けフォールバックで `git clone` する先は、本リポジトリの公式 URL から変えない。
