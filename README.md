# 4649.net - よろしくねっ 🌈

日本語の語呂合わせ「よろしく（4649）」をドメインにしたウェブサイトです。

## 🌐 公開URL

- **本番サイト**: [https://4649.net](https://4649.net)（`https://www.4649.net` も対応）

## ✨ 特徴

- WebGL GPU 流体シミュレーション（カールノイズによるフィードバック移流）
- マウス／タッチで絵の具をかき混ぜられる（動かすほどカオスが増す）
- 操作しなくても自動操縦で画面全体が常に混ざり続ける
- 多層パララックス＋法線ライティングによる立体的な質感
- クリックで色の爆発＋サブタイトル変更
- ジャイロ対応（スマホの傾きで視差が動く）
- WebGL 非対応環境は CSS グラデーションにフォールバック
- 検証用: URL に `?warp=1800` を付けると30秒先の状態から開始

## 🛠 技術スタック

- HTML5 / Vanilla JavaScript（1ファイル・依存ライブラリなし）
- WebGL 1/2（GLSL シェーダー、half-float ピンポンバッファ）
- Google Fonts（Noto Sans JP）

## 📦 ホスティング・デプロイ

このプロジェクトは **Cloudflare Workers Static Assets**（`4649-net` / Free プラン）でホスティングされています。  
GitHub（`TadFuji/4649.net`）の `main` ブランチへプッシュすると、Cloudflare Workers Builds により自動で本番デプロイされます。  
公開ファイルは `.assetsignore` により `index.html` と `ogp.png` のみに限定しています。

```bash
# ローカルでプレビュー確認
cd /Volumes/ROCKET_XTRM/coding/4649.net && npx wrangler dev

# 手動で本番へデプロイする場合
cd /Volumes/ROCKET_XTRM/coding/4649.net && wrangler deploy
```

## 📝 ライセンス

© 2025 TadFuji
