---
root: false
targets:
  - "*"
globs:
  - "docker/work/**/*.ipynb"
description: ノートブックを編集する際の決まりごと
---

# ノートブック

`docker/work/` 直下の問題ノートブックと、`docker/work/answer/` 内の解答ノートブックは1対1で対応している。最初のコードセル（初期設定・インポート）は両者で同一内容を持つ。問題ノートブックでは演習用に配置されたインポートが使用されていないため `# noqa: F401` を付与している。

- **Python** — 最初のセルは、環境変数 `PG_PORT` があれば DB から読み込む。なければ Colab / SageMaker Studio Lab 向けのフォールバックとして、リポジトリを `git clone` して CSV を、コード類などの列を文字列に指定した `dtype` 付きで読む。この分岐は両方とも維持すること。
- **SQL** — JupySQL を使う。問題ノートブックの空の `%%sql` セルは `UsageError` になるが、これは想定どおりの挙動（CI でも許容している）。
- 本リポジトリへの PR では、問題ノートブックに解答を書かない。解答は `docker/work/answer/` の解答ノートブックに置く（利用者が手元で問題を解くときに、問題ノートブックへ書き込むのは問題ない）。
- 解答コードの書き方は、いろいろな書き方を知ってもらうためにあえて統一していない（属性アクセスと `[]` の混在、コメントで説明するために残している `regex=True` など）。書き方を揃えるだけの変更はしない。
- ノートブックは Docker 環境で実行し直してからコミットする。SageMaker Studio Lab などで保存すると kernelspec が書き換わり、CI でカーネルが見つからず失敗する。kernelspec の `name` は Python と SQL が `python3`、R が `ir`。
- CSV は BOM 付きのため、pandas で読むときは `encoding="utf-8-sig"` を指定する。
