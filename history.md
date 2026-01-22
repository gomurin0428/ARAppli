# History

## 2026-01-22T08:48:53+09:00

- 変更概要：WebAR Quick Look デモプロジェクトの初期実装
- 実施内容：
  - `index.html` を作成し、AR Quick Look 起動リンクを実装
  - `assets/` ディレクトリを作成
  - Apple の公式サンプル USDZ（Teapot）をダウンロードして配置
  - `assets/poster.svg` をプレビュー用サムネイルとして作成
  - `README.md` に動作確認手順、カスタマイズ方法、トラブルシューティングを記載
- 備考：iOS Safari で AR Quick Look を起動する最小構成のデモ

## 2026-01-22T08:51:42+09:00

- 変更概要：Cloudflare Pages へデプロイ
- 実施内容：
  - wrangler をインストール
  - `ar-quick-look-demo` プロジェクトを作成
  - 静的ファイルをデプロイ
- デプロイ先：https://ar-quick-look-demo.pages.dev/
- 備考：iPhone Safari で上記 URL にアクセスして AR 体験可能
