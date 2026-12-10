# OSS Fork Skills

OSS の個人 fork で検証し、同じ機能ブランチから本家に修正 PR を提出するための Agent Skills。GitHub の設定と workflow は各 fork に置く。

| やりたいこと | AI に渡す skill |
| --- | --- |
| 新しい fork を設定する、既存設定との差分を確認する | [configure-oss-fork](skills/configure-oss-fork/SKILL.md) |
| 機能 PR を作成する、レビュー修正を両方に反映する、採用後に整理する | [submit-upstream-pr](skills/submit-upstream-pr/SKILL.md) |

## 使い方

skill を読む機能のある AI には、このリポジトリを取得し、対象の `SKILL.md` とそこから参照するファイルを渡す。Codex で個人用に使う場合は、クローンしたディレクトリで次を一度実行する。

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/configure-oss-fork" "$HOME/.agents/skills/configure-oss-fork"
ln -s "$PWD/skills/submit-upstream-pr" "$HOME/.agents/skills/submit-upstream-pr"
```

設定前の依頼例

> $configure-oss-fork を使って OWNER/PROJECT の fork を点検してください。本家と fork のデフォルトブランチを検出し、停止する workflow、必要な権限、変更対象を表にしてください。まずは plan のみ。

適用時の依頼例

> この計画を自分の fork に適用してください。管理用ブランチに設定 PR を作り、ビルド・リリースは起動せず検証してください。秘密値は自分の端末から登録します。

提出時の依頼例

> $submit-upstream-pr を使って fork の PR #12 を確認してください。プレビュー後、指定した PR のタイトル・本文を保持して本家に Draft PR を作成してください。

[設定項目と選択肢](skills/configure-oss-fork/references/settings.md) · [設定プロファイル例](skills/configure-oss-fork/assets/fork-profile.example.yml) · [同期・投稿・自動クローズの実装手順](skills/configure-oss-fork/references/workflows.md)
