---
name: configure-oss-fork
description: GitHub の個人 OSS fork を点検・設定する。上流ミラー、管理ブランチ、Actions、rulesets、Environments、上流 Draft PR と採用後の整理を構成するときに使う。
---

# GitHub の OSS fork を設定する

1. 対象の fork と `parent.full_name`、双方の default branch、既存の保護・workflow・未マージ PR を取得する。\
   fork が多段なら提出先を確認する。\
   権限不足は「未確認」と記録する。\
   対象プロジェクトの CONTRIBUTING、AGENTS、DCO と PR テンプレートを読む。
2. ブランチ名、workflow 名、必須チェックは対象 fork から取得する。\
   ミラーの独自コミット、既存の管理ブランチ、同名の Environment があれば現行設定を保存してから差分を出す。
3. [設定の選択肢](references/settings.md)を使い、各項目の「現在値 → 提案値」「対象」「必要なアクセス」を表示する。\
   設定の相談や plan の依頼では読み取りまで。\
   適用の依頼では fork だけを更新し、すでに一致する項目を再作成しない。
4. 既存の Actions が有効なら、高コストまたは公開を伴う workflow の停止を先に確認する。\
   管理ブランチを作成し、[workflow の実装手順](references/workflows.md)に従い 呼び出し用 workflow を配布元のコミットに固定し、CI と運用手順を対象 fork の設定 PR にまとめる。\
   存在する管理ブランチには PR で入れる。\
   初回に必要な workflow が対象ブランチに入ったら、fork の default branch を管理ブランチに設定する。\
   上流への提出用ブランチは常に上流の基準ブランチから作る。
5. 保護と Environments を設定する。\
   必要な秘密値の名前と登録先を案内し、端末から登録してもらう。\
   設定されているかは名前だけで確認する。\
   ルールを上書き・削除する前には対象と影響を示す。
6. workflow の構文、Action の実在 SHA と入出力、ルールの対象 ref を確認する。\
   手動で同期と投稿プレビューを検証する。\
   対象外ブランチ、同期の分岐、追加コミット、重複 PR を含めて確認する。\
   外部への投稿は依頼された場合だけ実行する。\
   設定した内容、CI の結果、実 API で確認できた範囲、次回の自動運用で初めて確認できる範囲を分けて報告する。
