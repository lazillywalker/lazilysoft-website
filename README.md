# Lazilysoft website

Lazilysoftの静的ホームページ。HTMLとCSSのみで動作します。

## ファイル

- `public/index.html`: ホームページ本体。ブラウザーで直接開いて確認できます。
- `wrangler.jsonc`: Cloudflare Workersで`public`を公開する設定。

## CloudflareでGitHubから公開

1. GitHub連携で`lazillywalker/lazilysoft-website`を選びます。
2. 本番ブランチは`main`、ルートディレクトリはリポジトリのルートを指定します。
3. ビルドコマンドは空欄、デプロイコマンドは`npx wrangler deploy`にします。
4. 設定を確認してデプロイします。

公式ガイド: https://developers.cloudflare.com/workers/static-assets/migration-guides/github-pages-to-workers/

## ファイルを直接アップロードする場合

`public`フォルダーの中身（`index.html`）をアップロードします。READMEや設定ファイルは公開用ファイルに含めません。

## 内容の変更

紹介文は初期案です。`public/index.html`を編集して変更できます。
AYAとあかねの画像は、提供された動画の冒頭から取り出した静止画です。動画本体は含めていません。
ダウンロード先と連絡先は未確定のため、ダウンロードや問い合わせフォームは設置していません。
