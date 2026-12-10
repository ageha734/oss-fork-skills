# 設定の選択肢

| 項目 | 個人 fork の初期案 | 対象に合わせて変える点 |
| --- | --- | --- |
| ブランチ | fork の `main` は上流のミラー、`fork-ci` を fork の default にする | 上流が `master` 等なら実名を採用。fork の default を `main` に保つなら、この cron は別の管理リポジトリの default で運用する |
| 同期 | 毎時17分 UTC、手動実行も用意。ミラーは fast-forward のみ | 更新頻度が低ければ日次。GitHub の遅延を許容する |
| 管理ブランチへの反映 | ミラー → 管理ブランチの PR。head SHA が一致し、必須チェックが通り、mergeable state が clean の時だけ通常マージ | 管理者の確認が必要なら手動マージ。競合は別ブランチで解消 |
| Actions の許可 | フル SHA 固定。既定 token は contents/packages read。App/PAT を使う構成では組み込み token の PR 作成・承認は OFF | allowlist にする場合は、再利用 workflow 内も含め依存する Action を列挙する |
| workflow の選別 | 製品ビルド・署名・公開・リリースを停止。lint、軽量テスト、ライセンス・DCO 等を継続 | build と lint が同じ workflow の場合は軽量検証を fork 用に切り出す。workflow の disable はリポジトリ全体に効く |
| 外部 fork の PR | 初回コントリビューターの workflow は承認制 | すべての外部投稿を承認制にもできる。これは上流投稿用 Environment の承認とは別設定 |
| 履歴・ログ | 保持期間例 30〜90日 | 調査に必要な期間と容量で選ぶ |
| マージ方式 | 同期 PR は merge commit を許可し、上流コミットの到達可能性を保持する | 管理ブランチに linear history を強制すると、この方式と両立しない |
| 本家への投稿 | preview を既定にし、指定した fork PR のタイトル・本文を使って Draft を作成 | PAT を用意しない運用なら比較 URL から本人が投稿する |
| 上流採用後 | 管理ブランチへの反映と機能 head の一致を確認後、対応する fork PR を閉じる | 本家で未採用の追加変更があれば開いたまま |
| この skill 配布リポジトリ | public、default は main。通常のドキュメント・skill 管理 | fork 運用 workflow は導入対象の fork に置く。配布 repo には対象 fork のトークンを置かない |

## Rulesets

- 両ブランチを対象に deletion と non-fast-forward を禁止するルールを作る。この保護に App の bypass は付けない。既存 rulesets と classic protection の両方を確認する。
- ミラーの更新制限を別ルールにする。Restrict updates を有効にし、同期 App のみ Always allow にする。App は上記の履歴保護を受ける。ミラーへの通常 PR や squash は上流と異なる SHA を作るので、同期は検証した SHA への ref 更新を使う。
- 管理ブランチには PR と実在する必須チェックを要求する。同期 App に bypass を付けない。本人だけで運用する場合、必須承認数は 0 が候補。1名以上にする場合は別の承認者を用意する。ルール自体の編集権限は別に管理する。
- 初回の CI が完了してから同じ表示名・発行 App のチェックを選ぶ。スキップ、キャンセル、ホストランナー割り当て失敗を成功として扱わない。
- ruleset を API で作る場合の branch 条件は `conditions.ref_name.include` に `refs/heads/<実名>` を指定する。App bypass の actor_id には GitHub App ID を使い、Client ID や installation ID と取り違えない。

## Environments と資格情報

| 設定 | fork-maintenance | upstream-pr |
| --- | --- | --- |
| Deployment branches and tags | Selected → Branch → 管理ブランチのみ | 同左 |
| Required reviewers | 毎時無人で動かす場合は OFF | 本人の承認後に投稿するなら本人を登録 |
| Prevent self-review | 承認なしなら適用外 | 本人が実行・承認するなら OFF。二者承認なら ON |
| Wait timer / 管理者 bypass | 通常は OFF / OFF | 通常は OFF / OFF |
| Variable | FORK_SYNC_CLIENT_ID | なし |
| Secret | FORK_SYNC_PRIVATE_KEY | UPSTREAM_PR_TOKEN（自動投稿時） |

同期 App は fork 所有者が作成し、その fork だけにインストールする。Contents と Pull requests は write。上流の workflow ファイルの変更もミラーする場合は Workflows write。Webhook と OAuth ユーザー認証はこの用途では不要。workflow の有効・無効の管理には専用ジョブの組み込み token に actions:write を指定する。ラベルとコメントの権限は PR の API 操作に絞る。

公開 OSS に外部コントリビューターとして送る構成では、本人の期限付き classic PAT の public_repo が選択肢。対象組織が許可する方式を確認する。fine-grained PAT は所有者と対象リポジトリの制限があり、fork にだけ発行しても外部組織のリポジトリへ書き込めるとは限らない。投稿資格情報を置きたくない場合は手動投稿を使う。

```sh
gh variable set FORK_SYNC_CLIENT_ID --repo "$FORK" --env fork-maintenance --body "$CLIENT_ID"
gh secret set FORK_SYNC_PRIVATE_KEY --repo "$FORK" --env fork-maintenance < "$KEY_FILE"
gh secret set UPSTREAM_PR_TOKEN --repo "$FORK" --env upstream-pr
```

[GitHub Environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments) · [Rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [PAT の対応範囲](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

[共通の履歴保護ルールの import 用 JSON](../assets/branch-history.ruleset.json) を使う場合は、対象 ref を実値に置き換えてから fork の Settings → Rules → Rulesets で読み込む。この例は削除と force-push の保護を担当する。ミラーの更新制限と管理ブランチの必須チェックは、上記のとおり実際の App とチェック名を選んで別に追加する。
