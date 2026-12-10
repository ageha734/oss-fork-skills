# fork 専用 workflow の適用仕様

設定 PR は管理ブランチ宛てに作成する。参考実装は下記の固定リビジョンで読める。導入時は対象の実名・権限・貢献ルールを使って YAML を生成する。Crest の workflow ファイル名、組織名、ガード用コミット、CI チェック名は転用しない。

| 用途 | 動作 | 参考実装 |
| --- | --- | --- |
| 同期・workflow 管理 | schedule / workflow_dispatch。fork と管理ブランチをガードし、同期と競合する run は直列化 | [fork-maintenance.yml](https://github.com/ageha734/Crest/blob/3da15bf9dce94dc3c4e35026e5d7064772d439f1/.github/workflows/fork-maintenance.yml) |
| プレビュー・Draft 投稿 | fork PR 番号と publish フラグを入力。認証情報は書き込みが必要なジョブだけで使う | [fork-upstream-pr.yml](https://github.com/ageha734/Crest/blob/3da15bf9dce94dc3c4e35026e5d7064772d439f1/.github/workflows/fork-upstream-pr.yml) |
| 上流採用後の整理 | 対象 PR のページ送り、番号ラベル、マージ結果、競合する更新を照合 | [fork-reconcile.yml](https://github.com/ageha734/Crest/blob/3da15bf9dce94dc3c4e35026e5d7064772d439f1/.github/workflows/fork-reconcile.yml) |

## 同期

1. 設定したリポジトリと管理 ref を照合する。停止対象 workflow の状態を読み、必要な場合だけ disable し、fork の検証が有効か確認する。
2. 上流の基準ブランチを SHA に解決する。ミラーに独自コミットがあれば失敗として停止する。進める場合は同期 App のトークンを用い、対象 SHA に `PATCH /git/refs/heads/…` を `force: false` で実行する。
3. 管理ブランチへ未反映なら、ミラーを head、管理ブランチを base とした既存の Open PR を検索する。存在しなければ1件作る。既存 PR の head repo/ref/SHA、base、draft、mergeable state を再確認し、clean なら確認済み head SHA を指定して merge commit でマージする。blocked・unknown・unstable は次回判定。競合は管理ブランチ側の解消用 PR で扱う。
4. 定期実行は GitHub の default branch の workflow が起点。リポジトリ全体で無効化された workflow は default branch 変更だけでは復活しない。設定 PR の説明に、手動検証とスケジュールでの確認をそれぞれ含める。

## 上流への提出

- 入力は fork PR 番号と publish フラグ。送信元ブランチは API の PR から取得する。自分の fork かつ管理ブランチ宛ての機能 PR に限定し、ミラー、管理ブランチ、別 fork の head を拒否する。
- 基準ブランチとの三点比較で実際の差分を調べる。fork 専用履歴・設定の混入、空の差分、不完全な取得結果は投稿を止める。比較 API のファイル上限に達した場合は完全な Git 差分で検証する。履歴マーカーを使う場合は対象 fork で実在する最初の専用コミットを採用し、履歴を書き換えた際は再点検する。
- preview は read-only。publish は承認後に head SHA、ブランチ名、差分と重複を再取得する。既存の上流 PR は base と head 所有者・ブランチで見つける。作成時は元 PR の最新タイトル・本文を JSON としてそのまま送る。未信頼のタイトル等を shell コマンドに展開しない。特権ジョブで機能ブランチのコードを実行しない。
- 新規・再実行とも fork PR に `upstream-linked` と `upstream-pr-<番号>` を追加する。ラベルを上書きする API は避ける。既存 PR に後から適用する場合は両方が同じ head を見ていることを確認する。

## 自動クローズ

- 同期後に共通ラベル付きの Open PR を列挙する。GraphQL の cursor と Actions の matrix を使い、全ページを処理する。番号、ラベル、head repository/ref、base を照合する。上流が単に Close されただけなら処理を終える。
- 比較に使う SHA は2種類ある。上流の **マージ結果** が管理ブランチに到達していることと、fork の **機能 head** が上流採用時の機能 head と同じことを別々に確認する。squash/rebase 後のマージ結果を元の機能 SHA と直比較しない。
- 統合済みならリンクをコメントして閉じる。既存コメントがあれば重ねて投稿しない。閉じる直前にラベル・head・base・状態を再取得する。GitHub の close には期待 SHA を渡せないため、応答から操作中の push を検知した場合は PR を戻す。GitHub がすでに間接マージ扱いにした PR は対象外。

## 実装方針と受け入れ条件

- REST は SHA 固定の `octokit/request-action`、GraphQL は `octokit/graphql-action`、短命トークンは `actions/create-github-app-token`、コメント検索は `peter-evans/find-comment` が候補。採用時点の実装・ライセンス・SHA を確認する。この運用ではカスタム Action、`actions/github-script`、シェルでの API ループや独自 Python は使わない。上流由来のビルド・検証コマンドはそのまま利用できる。
- 参照実装には Git の完全な履歴・差分検証や Summary 出力のシェルがある。導入先で宣言的に置き換える場合も、ページ上限、rename 前のパス、分岐判定を落とさない。同等の検証ができない部分は plan に残し、手動 preview を選べるようにする。
- 適用後は、無変更同期が書き込まない、分岐したミラーを上書きしない、同じ PR の再投稿で重複しない、投稿前の SHA 変更を拒否する、採用後の追加コミットを閉じない、の5点を確認する。本家への実投稿をテスト目的で行わない。
