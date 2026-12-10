# GitHub Actions の導入

## 配置

1. 対象が公開 fork であることを確認し、親のデフォルトブランチ、fork のミラー、管理ブランチを取得します。
2. 管理ブランチを fork のデフォルトに設定します。
   ミラーに上流以外のコミットがある場合は自動同期を開始する前に履歴を確認します。
3. 配布元の採用するリリースタグからコミット SHA を解決します。
   初回リリース前は配布元の検証済みコミットを指定できます。
4. [呼び出し用 workflow](../assets/workflows/) の3ファイルを対象 fork の管理ブランチの `.github/workflows/` に同名で配置します。
   すべての `DISTRIBUTION_SHA` を手順3の完全なコミット SHA に置換します。
   続きのページ処理は `fork-reconcile.yml` を名前で呼び出します。
5. 対象 OSS の軽量な検証 workflow と実在する必須チェックを設定します。
   [設定項目](settings.md)に沿って ruleset と Environments を用意し、fork の設定 PR を作成します。

## リポジトリ変数

| 名前 | 設定内容 |
| --- | --- |
| `FORK_ONLY_COMMIT` | 上流に存在せず、管理ブランチから到達できる最初の fork 専用コミットの完全な SHA。<br>履歴を変更した場合は再確認します。 |
| `FORK_MIRROR_BRANCH` | ミラーの名前が親のデフォルトブランチと異なる場合に設定します。 |
| `FORK_WORKFLOW_POLICY` | `file` と `state` を持つオブジェクトの JSON 配列。<br>停止する実在の workflow は `disabled_manually`、継続するものは `active` を指定します。 |

ビルドやリリースを初回から抑止するには、fork の Actions を有効化する段階で対象を確認し、ミラーを進める前に停止します。\
有効なままにする検証が停止している場合、同期ジョブは失敗して設定の修正を待ちます。

## 上流 PR

`Submit upstream draft PR` を管理ブランチで実行し、fork 側の PR 番号を入力します。\
既定の preview は読み取りのみです。\
Action の `head` 出力は検証済みの機能ブランチ SHA、`upstream-url` は該当する上流 PR がある場合の URL です。\
投稿時は `publish` を選び、`upstream-pr` Environment で承認します。\
Action は preview の SHA と照合し、元 PR のタイトルと本文を使って Draft を作成します。\
既存 PR がある場合は再利用し、fork に `upstream-linked` と番号ラベルを追加します。\
GitHub の比較 API が返す変更ファイル数が上限の300件に達した場合は自動投稿を止めます。\
その場合は完全な Git 差分を確認して手動で投稿します。

## 同期とクローズ

`Maintain fork` は毎時17分 UTC と手動実行に対応します。\
同期 App がミラーを fast-forward し、管理ブランチへの PR を作成します。\
次回以降、必須チェックを満たしてマージ可能なときに、確認済みの SHA で merge commit を作ります。\
上流 PR のマージ結果が管理ブランチにあり、最新の対象 PR の番号・機能ブランチ・head SHA とラベルが一致した場合に fork PR を閉じます。\
機能ブランチに追加の push があった場合は開いたままにします。

## 初回確認

同期を手動実行してミラーと上流の SHA、検証 workflow の有効状態、管理ブランチの同期 PR を確認します。\
上流への投稿は preview を実行し、対象の PR と head SHA が一致することを確認します。
