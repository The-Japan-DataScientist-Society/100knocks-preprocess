---
root: true
targets:
  - "*"
globs:
  - "**/*"
description: 本リポジトリで作業する際のAIエージェント向けのガイド
---

# 本リポジトリで作業する際のガイド

データサイエンス100本ノック（構造化データ加工編）の教材リポジトリ。同じ100問を SQL / Python / R の3言語で、問題ノートブックと解答ノートブックとして提供している。

`CLAUDE.md`、`AGENTS.md`、`.claude/rules/`はrulesyncで生成しています。
`.github/`の`copilot-instructions.md`と`instructions/`も同様です。
直接編集せず、`.rulesync/rules/`を編集してから`npx rulesync generate`を実行してください。

## ノートブックの実行（テスト相当）

```bash
# 環境を起動する（DB のヘルスチェック完了まで待つ）
docker compose up -d --build --wait

# ノートブックを1本だけ CI と同じ方法で実行する（docker/work からの相対パスで指定）
docker compose exec -T notebook bash -c "cd work && jupyter nbconvert --to notebook --execute --NotebookClient.allow_error_names UsageError answer/ans_preprocess_knock_Python.ipynb"
```

実行結果は `*.nbconvert.ipynb` として出力される。
CI では、実行結果に `unexpected` という文字列（SQLAlchemy の `MetaData(bind=...)` 系エラー）が含まれると失敗にしている。

## Issue と Pull Request

- レビューで脆弱性を見つけた場合は、公開の Issue や PR に詳細を書かず、まず報告する。
- Issue や PR を作成する前に、同様の Issue や PR がすでにないかを確認する。
  - Issue と PR の両方を、クローズ済みのものも含めて検索する。
  - Issue は `gh issue list --state all --search "<キーワード>"` で検索する。
  - PR は `gh pr list --state all --search "<キーワード>"` で検索する。
  - 同様のものが見つかった場合は、新しく作成せず、その Issue や PR を報告して対応を相談する。

## 過去のレビューで指摘された点

同じ指摘を繰り返さないよう、過去の PR のレビューで指摘された点をまとめる。

- 正式に対象としていない環境（Azure Notebooks など）向けのファイルや、エディタ・IDE の設定（`.devcontainer`、`.vscode` など）は追加しない。ツールの選択は利用者に任せている。
- ディレクトリ構成やファイル名を変えない。外部の解説サイトや `docker/doc/` のガイド PDF が、今の構成を前提にしている。
