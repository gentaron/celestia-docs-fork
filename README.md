# Celestia 文書の参照版

## 対象

Celestia の文書リポジトリのフォークです。Docusaurus 2 を使用します。上流の公開版は文書の現行内容を確認する際の参照先です。 [Celestia Docs](https://docs.celestia.org)

## ローカル確認

```sh
yarn
yarn start
yarn build
```

ビルド成果物は `build/` に出力されます。

## 配信

`yarn deploy` は構成済みの `gh-pages` ブランチに成果物を送信します。SSH 経由では `USE_SSH=true` を指定し、HTTPS 経由では `GIT_USER` に実行アカウントを指定します。
