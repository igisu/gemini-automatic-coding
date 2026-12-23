# 7つの役割と作業の流れ

役割名は Google の公開記事に対応する。下の連携順、記録様式、担当間の権限分離は社内で試すための設計例。各担当には自分の役割ファイルと対象の AC を渡す。

| 役割 | 責任 | 主な出力 |
|---|---|---|
| [Sentinel](docs/roles/sentinel.md) | 要求整理、監督 | 開始可否・完了報告 |
| [Orchestrator](docs/roles/orchestrator.md) | 分解、割当、統合 | 工程表と進捗 |
| [Explorer](docs/roles/explorer.md) | 調査、戦略 | 部品間の契約 |
| [Worker](docs/roles/worker.md) | 実装、ビルド | 差分とテスト記録 |
| [Reviewer](docs/roles/reviewer.md) | 独立した設計検査 | 契約違反と修正条件 |
| [Critic](docs/roles/critic.md) | 追加テスト | 再現例と見落とし |
| [Auditor](docs/roles/auditor.md) | 実装の真正性確認 | 最終判定 |

```mermaid
flowchart TD
 S[Sentinel] --> O[Orchestrator]
 O --> E[Explorer]
 E --> W[Worker]
 W --> R[Reviewer]
 W --> C[Critic]
 R --> D{検査結果}
 C --> D
 D -->|要修正| W
 D -->|全工程合格| A[Auditor]
 A -->|差し戻し| O
 A -->|監査合格| F[Sentinel が報告]
```

## 運用ルール

- 進行役は実装しない。同じパスを複数の Worker に同時に割り当てない。統合担当を指名し、統合後の版も再検証する。
- 検証担当には対象コードへの書き込み権限を与えない。独立した担当を起動できない場合は未実施として記録する。
- [停止監視](docs/watchdog.md)は実行環境で別途設定する。予算が尽きたら未達の状態で報告する。自動で上限を引き上げない。
