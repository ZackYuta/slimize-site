# slimize-site

iOSアプリ「Slimize」の公開ページ（紹介・使い方・場面別ガイド・FAQ・更新情報・お問い合わせ・プライバシーポリシー等）です。AWS（S3 + CloudFront）で公開しています。移行前は GitHub Pages（旧URL）でも公開していました。

- トップ: https://slimize.yutazack.com/
- プライバシーポリシー: https://slimize.yutazack.com/privacy/

公開は、開発用リポジトリの `main` に `slimize-site/` の変更が入ると、GitHub Actions が S3 へ同期して行います（構成は開発用リポジトリの `infra/static_hosting/README.md`）。旧 GitHub Pages の公開リポジトリへの同期は、旧URLを残す間だけ続けます。

## 画像について

- `assets/badge-appstore-ja.svg` は Apple 公式の「App Store からダウンロード」バッジ（日本語・黒）です。改変せず、そのまま使います。
- `assets/icon-*.png`・`apple-touch-icon.png`・`favicon-32.png` は、アプリのアイコン（`AppIcon.appiconset/icon2.png`）から書き出したものです。

## 言語（日本語・英語）

- 日本語がルート（`/`）、英語は `/en/` 以下に同じ構成で置いています（`en/index.html`・`en/how-to/` など）。
- 各ページのメニュー（スマホはメニューの中）とフッターに、もう一方の言語へのリンクがあります。`<head>` には `hreflang` を付けてあり、`sitemap.xml` にも両言語を載せています。
- 英語ページのスクリーンショットは日本語の画面のままです（英語の画面を撮ったら `assets/shots/` に追加して差し替える）。
- 英語ページの App Store ボタンは、Apple 公式の英語バッジを置くまでの代替の文字ボタン（`.badge-text`）です。公式のバッジ（`badge-appstore-en.svg`。Apple の Marketing Resources から取得し、改変しない）を `assets/` に置いたら、`en/` 配下の `.badge-text` のリンクを画像に差し替えてください。
- ページを直すときは、日本語と英語の両方を直します。
