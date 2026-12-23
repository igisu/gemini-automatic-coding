# Gemini で進める業務アプリ開発

配送先の件数制限を例に、調査・判断・実装・検証・レビューを分けるための日本語テンプレートです。このリポジトリにアプリ本体や CI 設定は含まれません。

## 使い始める

1. 対象リポジトリで既存規約と照合し、`.agents/skills/route-development/` と `docs/` を取り込みます。別案件ではスキル名と説明、業務例、ID、件数を置き換えます。
2. [依頼文の「調査」](docs/prompts.md)を使い、[スキルの入口](.agents/skills/route-development/SKILL.md)から参照先をたどらせます。DB 定義とテストコマンドを実環境で確認します。
3. [仕様](docs/product-specs/index.md)と[設計](docs/design-docs/index.md)を確認し、担当者が数え方と変更範囲を[実行計画](docs/exec-plans/active/route-limit.md)に記録します。
4. 承認後に実装を依頼し、[テスト結果](docs/testing.md)と[PR の確認項目](docs/review.md)を照合します。取り込みは人間が判断します。

例題では **配送先300件まで計算可能、301件以上で拒否** とします。注文の重複の扱いは未決です。Markdown の指示だけでは書き込みやマージを強制的に阻止できません。確実に作業を分ける場合は調査を読み取り専用で行い、承認後に別タスクで編集を許可します。

## 参考にした範囲

[Google ADK 開発チームの公開記事](https://developers.googleblog.com/en/optimizing-a-200000-line-python-codebase-overnight-with-gemini-4-argon/)を参考に、作業別の短い SKILL.md、必要時に読む references、変更前後の測定、未マージの PR という進め方を採用しました。[Google のスキル一覧](https://github.com/google/adk-python/tree/main/.agents/skills)も参照できます。

スキル名、各文書の本文、docs 配下の構成、REQ・FEAT・AC の対応と承認手順は、比較表の Gemini シートを基にした社内向けの例です。
