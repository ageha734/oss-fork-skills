# OSS Fork Skills

公開 OSS の fork を同期し、同じ機能ブランチから上流へ修正 PR を提出するためのプラグインと GitHub Action です。\
上流のレビュー修正は fork に一度 push すると、両方の PR に反映されます。

## Claude Code

```sh
claude plugin marketplace add ageha734/oss-fork-skills
claude plugin install oss-fork-skills@ageha734-oss-forks
```

セッションで `/oss-fork-skills:configure-oss-fork` または `/oss-fork-skills:submit-upstream-pr` を選びます。

## Codex CLI

```sh
codex plugin marketplace add ageha734/oss-fork-skills
codex plugin add oss-fork-skills@ageha734-oss-forks
```

対象 fork を開いて `$configure-oss-fork` に設定を依頼します。\
提出する際は `$submit-upstream-pr` に fork 側の PR 番号を渡します。

## GitHub Actions

| 配布物 | 用途 |
| --- | --- |
| [OSS Fork Skills Upstream PR](action.yml) | PR の履歴と差分の検証、上流 Draft の作成、fork PR へのラベル付与 |
| [同期 workflow](.github/workflows/sync.yml) | 対象 workflow の停止確認、ミラーの早送り、管理ブランチへの同期 PR |
| [採用後の整理](.github/workflows/reconcile.yml) | 上流で採用されたコミットが管理ブランチに入った後、対応する fork PR を閉じる |

導入する fork には[呼び出し用の3ファイル](skills/configure-oss-fork/assets/workflows)を配置します。\
設定から動作確認までの手順は[導入手順](skills/configure-oss-fork/references/workflows.md)にあります。

## リリース

公開済みのバージョンに変更が加わると、Actions が Claude Code と Codex のバージョンを同じパッチ番号に更新する PR を作ります。\
その PR を手動で `master` にマージすると、検証後にタグとリリースノートを作成し、GitHub Release を公開します。\
通常の PR も手動でマージします。\
GitHub Marketplace に掲載するバージョンは、公開済みリリースの編集画面で **Publish this Action to the GitHub Marketplace** を選びます。

## ライセンス

基本ライセンスは [MIT](LICENSE) です。\
`sync.yml` と `reconcile.yml` には、ファイル先頭に記載した [MPL-2.0](licenses/MPL-2.0.txt) が適用されます。
