# aicrew, inc. — コーポレートサイト（リニューアル）

生成AIクリエイティブカンパニー **aicrew株式会社** の新しいコーポレートサイトです。
「シック・おしゃれ・クリエイティブ」をコンセプトにした、ダークトーンのエディトリアルなデザイン。
依存パッケージ・ビルド不要の **静的サイト**（HTML / CSS / Vanilla JS）なので、どこにでもそのまま設置できます。

## 構成

```
aicrew-website/
├── index.html        # ページ本体（1ページ・セクション構成）
├── css/style.css     # スタイル
├── js/main.js        # スクロール演出・カウンター・モバイルメニュー
├── assets/           # 画像など（必要に応じて追加）
└── README.md
```

## ローカルで確認する

ビルドは不要です。ブラウザで `index.html` を開くだけでも動きますが、簡易サーバー推奨：

```bash
cd aicrew-website
python3 -m http.server 8000
# → http://localhost:8000
```

## デザインの特徴

- ダーク基調 × グラデーションアクセント（violet → chartreuse → coral）のシックな配色
- 明朝体（Noto Serif JP / Cormorant Garamond）とサンセリフ（Inter / Noto Sans JP）のミックス
- スクロール連動のフェードイン、数字カウントアップ、流れるマーキー、浮遊カード等の演出
- レスポンシブ対応（モバイルはハンバーガーメニュー）
- `prefers-reduced-motion` 配慮、OGP・favicon 同梱

## ⚠️ 公開前に確認・差し替えてほしい項目

公開情報をもとに作成していますが、**一次情報での確認をお願いします**。

- **所在地**：出典により表記が異なったため `index.html` 内で仮表記（`（住所はご確認のうえ確定してください）`）。正式住所に差し替えてください。
- **数値表現**：「累計受講者300+」「27講座」「最短10時間」「助成金で最大75%（※印）」はプレスリリース等の公開情報ベース。最新の実績に更新してください。
- **代表者・設立・資本金**：`2024年3月 / 明賀 大介 / 1,000万円` で記載。社内情報とご確認ください。
- **お問い合わせ先**：`info@aicrew.jp`。フォーム化したい場合は `#contact` を差し替え。
- 画像（写真・ロゴ）は未配置。`assets/` に入れて差し込むと、より“らしさ”が出ます。

## 新しいリポジトリへ移す手順

このフォルダ一式を、新規リポジトリのルートにコピーすればそのまま公開できます。

```bash
# 例）新しい空リポジトリを作成後
cp -r aicrew-website/* /path/to/new-repo/
cd /path/to/new-repo
git init && git add . && git commit -m "init: aicrew corporate site"
git remote add origin <新リポジトリのURL>
git push -u origin main
```

GitHub Pages で公開する場合は、リポジトリ Settings → Pages で `main` ブランチのルートを指定するだけで配信できます。
（独立リポジトリ化が前提のため、本リポジトリでは既存の研修申込フォーム `../index.html` には一切手を加えていません。）
