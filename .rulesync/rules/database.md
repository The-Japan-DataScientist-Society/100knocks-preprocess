---
root: false
targets:
  - "*"
globs:
  - "docker/db/**/*"
  - "docker/work/data/**/*"
  - "docker-compose.yml"
  - "dockerfiles/postgres/**/*"
  - "docker/work/**/*.ipynb"
description: DB 接続とデータ投入の注意点
---

# DB 接続とデータ投入の注意点

- notebook コンテナからの接続先ホスト名は `db`。接続情報は環境変数 `PG_PORT` / `PG_USER` / `PG_PASSWORD` / `PG_DATABASE` で渡す。
- `docker/db/init/` の初期化スクリプト（ユーザー作成 → テーブル作成 → CSV の `COPY`）は、DB ボリュームが空のときだけ実行される。CSV やスキーマを変更したら、`docker compose down -v` でボリュームごと削除してから起動し直す。DB のデータは匿名ボリュームにあるため、`--force-recreate` だけでは再投入されない。
- データの CSV は `docker/work/data/` にあり、DB コンテナには `/tmp/data` としてマウントされる。Colab 向けのフォールバックも同じ CSV を読むため、変更は両方の経路に影響する。
