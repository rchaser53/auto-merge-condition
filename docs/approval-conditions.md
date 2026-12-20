# PR自動承認の条件と採用事例

2026年の公開記事・当事者インタビューから、承認条件を比較します。対象は追加の人間レビューの省略と自動承認です。自動マージの実行まで保証するものではありません。

## 条件別の採用事例

社数は下記10社のうち、該当する条件や方法を公開資料で確認できた数です。重複を含みます。未記載の企業は未採用とは限りません。

| 条件・方法 | 確認数 | 企業・確認内容 |
|---|---:|---|
| 変更量の数値上限 | 2/10 | Fin（主力リポジトリ150行）、Ona（1,000行未満）。追加と削除の合計 |
| AIによるコードレビュー | 7/10以上 | Fin、Anthropic、Tessl、Dash0、Ona、Rewind、Linear |
| リスク・影響範囲による振り分け | 8/10以上 | Anthropic、Fin、Zalando、Dash0、Ona、Rewind、Augment Code、brightwheel |
| リポジトリ固有の方針 | 4/10以上 | Fin、Tessl、Zalando、Rewind |
| 保護対象パス・変更の除外 | 4/10以上 | Fin、Anthropic、Dash0、Rewind |
| 複数項目の加重スコア | 1/10 | Dash0 |
| 作成者の過去実績を評価 | 1/10 | Dash0 |
| 明示的な人間レビューへの切り替え | 1/10以上 | Rewind |
| ドキュメントのみの変更を低リスクと分類 | 1/10 | Zalando |
| 依存ライブラリ更新を低リスクの例として挙げる | 2/10 | Ona、Rewind。更新であれば無条件に承認するという意味ではない |

社数は記事に記述された方法を数えた下限です。実績率や全社への適用範囲を示す数値ではありません。

## 変更対象ごとの条件

以下は公開記事に明示された条件です。対象領域全体が常に禁止されるとは限りません。

| 変更対象 | 人間確認に回す条件・具体例 | 明示例 |
|---|---|---|
| 認証 | ログインなど認証ロジックの変更 | Anthropic、Ona |
| 認可 | 権限判定やアクセス制御の変更 | Ona、Tessl |
| 課金 | 課金に関わる変更 | Anthropic |
| ユーザーデータ | ユーザーデータの取り扱い、重要データ処理、プライバシーに関わる変更 | Anthropic、Fin、Tessl |
| DB移行 | マイグレーションの追加・変更 | Ona |
| API互換性 | 後方互換性を壊す変更は事業上の妥当性を人間が確認 | Zalando |
| インフラ・CI | インフラまたはCI設定の変更 | Ona |
| 設定 | 設定破損につながる変更を高リスクと評価 | Zalando |
| 監査・監視 | 監査ログまたは監視の変更 | Ona |
| Protobuf | 定義の追加・変更 | Ona |
| 起動処理 | CLI起動経路など、障害時の復旧コストが高い箇所をリスクとして評価。起動変更の一律禁止は確認できず | Anthropic |

## 具体的な判定方式

- **Fin** は主力リポジトリで変更量150行を上限とし、仕様との整合性、論理、社内規約、安全性などの全評価を通過した場合に承認します。保護パスは承認しません。
- **Ona** は変更量1,000行未満、Protobuf、DB移行、インフラ・CI、認証・認可、監査ログ・監視の変更なしという6条件をすべて要求します。AIが品質を確認し、最終マージは人間が行います。
- **Dash0** は作成者実績、影響範囲、レビュー証拠、変更範囲を評価し、75点の閾値と各項目の最低点を使います。保護パスは総合点にかかわらず人間に回します。
- **Anthropic** は変更の影響と製品固有のリスクを分類し、レビューやセキュリティ検証の結果を利用します。規制対象など人間の承認が必要な箇所を残しています。
- **Zalando** は障害履歴をもとにルールを作り、文書のみを低リスク、後方互換性破壊を人間判断が必要な中リスクとしています。
- **Rewind** は高リスクパス、変更量上限超過、明示的な人間レビュー要求を人間に回します。自動承認とマージは別の操作です。

## 出典

- [Fin](https://ideas.fin.ai/p/from-ai-code-review-to-pr-approval)
- [Anthropic](https://claude.dev/blog/our-prs-doubled-every-45-days/)
- [Tessl](https://tessl.io/blog/75-of-tessls-prs-now-merge-without-human-review)
- [Zalando](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html)
- [Dash0](https://www.dash0.com/blog/moving-fast-with-ai-without-losing-control)
- [Ona](https://ona.com/stories/auto-approving-low-risk-prs)
- [Rewind](https://rewind.com/blog/ai-approve-pull-requests-safely/)
- [Augment Code](https://www.augmentcode.com/resources/podcast/we-thought-we-were-ai-native-we-weren-t)
- [brightwheel](https://www.revelo.com/podcast/pranav-shah-brightwheel-ai-product-engineers)
- [Linear](https://linear.app/data/code-review)
