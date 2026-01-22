# AR Quick Look Demo

iPhone Safari で AR Quick Look を体験できる静的 Web ページです。

**デモ URL**: https://ar-quick-look-demo.pages.dev/

## 概要

このプロジェクトは、iOS Safari の AR Quick Look 機能を使って、Web ページから直接 AR 体験を提供するデモです。アプリのインストールは不要で、URL を開いてタップするだけで 3D モデルを現実空間に表示できます。

## ファイル構成

| ファイル | 説明 |
|---------|------|
| `index.html` | メインページ。AR Quick Look 起動リンクを含む |
| `assets/model.usdz` | AR 表示用 3D モデル（USDZ 形式） |
| `assets/poster.svg` | プレビュー用サムネイル画像 |

## 動作確認手順

### 1. ローカルサーバーの起動

Python がインストールされている環境で、以下のコマンドを実行します：

```bash
cd D:\Src\ARAppli
python -m http.server 8080
```

### 2. iPhone からアクセス

1. PC と iPhone を同じ Wi-Fi ネットワークに接続
2. PC の IP アドレスを確認（`ipconfig` コマンドなど）
3. iPhone Safari で `http://<PCのIPアドレス>:8080` にアクセス
4. 「View in AR」ボタンをタップ
5. カメラが起動し、平面を検出すると 3D モデルが表示される

### 3. ngrok を使う場合（外部公開）

```bash
ngrok http 8080
```

生成された HTTPS URL を iPhone Safari で開きます。

## 対応環境

| 環境 | 対応状況 |
|------|---------|
| iPhone / iPad (iOS 12+) Safari | ✅ AR Quick Look 対応 |
| Android Chrome | ❌ 非対応（Scene Viewer が必要） |
| Desktop browsers | ❌ 3D プレビューのみ（AR 非対応） |

## カスタマイズ

### 別の 3D モデルを使う

1. USDZ 形式の 3D モデルを用意
   - [Reality Converter](https://developer.apple.com/augmented-reality/tools/) で glTF/OBJ/USD から変換可能
   - [Apple AR Quick Look Gallery](https://developer.apple.com/augmented-reality/quick-look/) からサンプルを取得可能
2. `assets/model.usdz` を置き換え
3. 必要に応じて `assets/poster.svg` もモデルに合わせて更新

### モデルの表示オプション

`<a>` タグの href に以下のパラメータを追加できます：

```html
<a rel="ar" href="assets/model.usdz#allowsContentScaling=0">
```

| パラメータ | 説明 |
|-----------|------|
| `allowsContentScaling=0` | ピンチによるスケール変更を無効化 |
| `canonicalWebPageURL=https://...` | 共有時のリンク先を指定 |

## トラブルシューティング

### AR ボタンが表示されない

- iOS 12 以上の Safari で開いているか確認
- Chrome や Firefox では AR Quick Look は動作しません

### モデルが表示されない

- USDZ ファイルが正しく配置されているか確認
- ファイルサイズが大きすぎる場合、ダウンロードに時間がかかることがあります
- サーバーの MIME タイプ設定を確認（`model/vnd.usdz+zip`）

### ローカルで動作しない

- `file://` プロトコルでは動作しません。必ず HTTP サーバー経由でアクセスしてください

## 技術詳細

### AR Quick Look の仕組み

```mermaid
sequenceDiagram
    participant User
    participant Safari
    participant WebPage
    participant ARQuickLook

    User->>Safari: Open URL
    Safari->>WebPage: Load index.html
    WebPage->>Safari: Render page with AR link
    User->>WebPage: Tap "View in AR"
    Safari->>ARQuickLook: Launch with USDZ
    ARQuickLook->>User: Display 3D model in camera view
```

### 必須要素

AR Quick Look を起動するには、以下の条件を満たす `<a>` タグが必要です：

```html
<a rel="ar" href="model.usdz">
  <img src="poster.jpg">  <!-- 子要素に img が必須 -->
</a>
```

- `rel="ar"` 属性が必要
- 子要素に `<img>` が必要（ポスター画像として使用される）
- href は `.usdz` ファイルを指す

## デプロイ

Cloudflare Pages にデプロイされています。

```bash
npm run deploy
```

## 参考リンク

- [Apple AR Quick Look](https://developer.apple.com/augmented-reality/quick-look/)
- [USDZ File Format](https://graphics.pixar.com/usd/release/spec_usdz.html)
- [Reality Converter](https://developer.apple.com/augmented-reality/tools/)
