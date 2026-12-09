# Coffee Bean Website

Coffee Bean Website Portfolio - Cebu IT Study Project

フィリピン・セブ島でのIT留学中（Kredo IT Abroad）に制作した、架空のコーヒーショップ「Coffee Bean」の静的Webサイトです。HTMLとCSSで、ページ全体のレイアウトをコーディングしました。

- 公開URL: https://ayanexxx.github.io/coffee-bean-portfolio/
- リポジトリ: https://github.com/Ayanexxx/coffee-bean-portfolio

## 概要

学習課題として制作した架空店舗のサイトで、実在の店舗やサービスとは関係ありません。商品名・価格・住所・連絡先などは、すべてダミーのデータです。予約フォームは見た目のみで、入力内容の送信や保存は行いません。

## ページ構成（1ページ構成）

1. ヘッダー（ナビゲーション）
2. バナー（メインビジュアル）
3. 広告エリア（2カラム）
4. 商品一覧（Merchandise）
5. 割引バナー（Discount）
6. セール商品（Merchandise Sale）
7. 広告エリア（2×2）
8. 予約フォーム（Reservation Form）
9. フッター（営業時間・最新記事・連絡先・拠点・SNSリンク）

## 使用技術

- HTML5
- CSS3（フロート・パーセント指定によるレイアウト、`background-image`、`@media`によるレスポンシブ対応）
- Google Fonts（Oswald / Raleway）

JavaScriptやビルドツールは使用していません。

## ローカルでの確認方法

`index.html` をブラウザで開くか、次のコマンドで簡易サーバーを起動します。

```bash
python3 -m http.server 8000
# http://localhost:8000/ を開く
```

## ディレクトリ構成

```
.
├── index.html
├── assets/
│   ├── images/   # 画像（商品・バナー・アイコンなど）
│   └── styles/
│       └── style.css
└── README.md
```

## 公開にあたっての変更点

学習時の成果物から、公開用に次の点を調整しました。

- スマートフォン表示用のCSS（`@media (max-width: 900px)`）を追加
- SNSアイコンのリンクのHTMLの閉じタグの誤りを修正
- 営業時間の表記ミス（Thusday → Thursday）を修正
- 表示速度のため、JPEG画像を最大幅1600pxに縮小・圧縮（見た目・構成は元のまま）

## クレジット

- 本サイトは Kredo IT Abroad の学習課題として制作したものです。
- 画像素材は、同課題で配布されたものを、学校の許可を得てポートフォリオとして掲載しています。
