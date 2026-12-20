# 2026年のPRレビュー・自動承認事例

2026年に公開された記事を中心に、人間の追加レビューを省いてマージした割合と、AI・Botによる自動承認の実績を整理しています。記事の指標をそのまま記載しており、承認率を完全自動マージ率とはみなしません。

## 企業別事例

| 企業 | 公開割合 | 記事公開日 | 備考 | 出典 |
|---|---:|---|---|---|
| Fin（Intercom） | 78%超 | 2026-12-03 | コア製品リポジトリのマージ済みPRに対するAI承認率。追加の人間承認なし。4月の記事では19.2%。 | [12月記事](https://ideas.fin.ai/p/from-ai-code-review-to-pr-approval)・[4月記事](https://ideas.fin.ai/p/2x-nine-months-later) |
| Tessl | 約75% | 2026-10-16 | モノレポで人間による修正指示や技術的議論なしにマージ。最終操作の自動化率は不明。 | [公式記事](https://tessl.io/blog/75-of-tessls-prs-now-merge-without-human-review) |
| Anthropic | 約33% | 2026-12-08 | 11月上旬のWeb・デスクトップ・モバイル・CLIの変更。人間レビューなしで取り込み。作成者が確認するケースもある。 | [公式記事](https://claude.dev/blog/our-prs-doubled-every-45-days/) |
| Zalando | 33% | 2026-08-14 | 低リスクPRのBot自動承認率。作成者がマージを判断。 | [公式記事](https://engineering.zalando.com/posts/2026/08/agentic-engineering-at-zalando-a-snapshot.html) |
| Dash0 | 46% | 2026-11-17 | モノレポの10月5日週のマージ済みPRの自動承認率。自動承認後に人間がレビューする場合もある。 | [公式記事](https://www.dash0.com/blog/moving-fast-with-ai-without-losing-control) |
| Augment Code | 約14% | 2026-05-13 | リスク分析による自動承認率。最終マージ操作は不明。本人インタビュー。 | [インタビュー](https://www.augmentcode.com/resources/podcast/we-thought-we-were-ai-native-we-weren-t) |
| brightwheel | 約40% | 2026-11-24 | チームごとのリスク規則による自動承認。最終マージ操作は不明。経営者インタビュー。 | [インタビュー](https://www.revelo.com/podcast/pranav-shah-brightwheel-ai-product-engineers) |

## 補足事例

| 企業 | 公開割合 | 記事公開日 | 備考 | 出典 |
|---|---:|---|---|---|
| Rewind | 約40% | 2026年（日付未確認） | シャドー運用と初週の自動承認判定。人間もレビューしたPRを含むため、人間レビューなしの実績率は不明。依存ライブラリ更新が多い。 | [公式記事](https://rewind.com/blog/ai-approve-pull-requests-safely/) |
| Ona | 非公開 | 2026-04-09 | 低リスクPRをAI承認。マージ操作は必ず人間が実施。 | [公式記事](https://ona.com/stories/auto-approving-low-risk-prs) |
| Linear | 53% | 公開日不明（2026年10月実績） | データページの追加レビュアーなしのマージ率。作成者本人はレビューする。記事公開日を確認できないため参考扱い。 | [公式データ](https://linear.app/data/code-review) |

## 比較上の注意

- 分母は企業ごとに異なり、全社、特定リポジトリ、対象PRなどを含みます。期間も異なります。
- 自動承認は、人間の追加承認を省けることを意味する場合があります。作成者の確認やマージ操作の有無は別途確認が必要です。
- 依存ライブラリ更新に限定した率は、機能開発を含む全PRの率として扱いません。食べログのRenovate事例は2026年以前のため対象外です。
- 公開値を単純平均して業界平均とすることはできません。

## 条件の比較

[自動承認の条件と企業別の採用事例](docs/approval-conditions.md)
