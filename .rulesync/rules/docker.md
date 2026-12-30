---
root: false
targets:
  - "*"
globs:
  - "docker-compose.yml"
  - "dockerfiles/**/*"
  - "docker/.jupyter/**/*"
  - "docker/db/**/*"
  - "README.md"
  - "docker/doc/100knocks_guide.pdf"
description: Docker 環境を変更する際の決まりごと
---

# Docker 環境

- Dockerfile 内の setuid/setgid ビットの除去や不要キャッシュの削除は、dockle の指摘に対応するためのもの。削除しないこと。
- notebook コンテナには、`docker/work`、`docker/doc`、`docker/.jupyter/jupyter_lab_config.py` だけをマウントする。`docker/db/` は環境構築のためだけのものなので、JupyterLab から見せない。
- 環境構築の手順や構成を変えたら、`README.md` とガイド PDF の記述と食い違わないか確認し、食い違う場合は PR の本文に書く。
- イメージの内容は Dockerfile に、接続情報などの実行時の設定は `docker-compose.yml` に置く。
- notebook イメージは、amd64 と arm64（Apple Silicon の Mac）の両方でビルドできるようにする。
