# ほのえとよつき

伺か（SSP等）向けのYAYAゴーストです。メインキャラクターは「ほのえ」、相方は「よつき」です。

## インストール

`install.txt` を含む `HonoeAndYotuki.nar` をベースウェアにドロップしてインストールしてください。配布物にはゴースト本体とシェルを含み、開発用ツールは含みません。

## NARの作成

GitHub Actions の **Build NAR** は、ブランチへのpush時にリポジトリ直下の `install.txt`、`readme.txt`、`ghost/`、`shell/` からNARを作成します。生成物は Actions の実行結果から `HonoeAndYotuki-nar` アーティファクトとしてダウンロードできます。

`main` へのpush時はGitHub Pagesも更新し、[配布ページ](https://payaneco.github.io/HonoeAndYotuki/)からNARをダウンロードできます。初回公開時はリポジトリの **Settings → Pages → Build and deployment** で **GitHub Actions** を選択してください。ワークフローは手動実行にも対応しています。
