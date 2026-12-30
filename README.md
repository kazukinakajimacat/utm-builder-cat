<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="icons/logo-dark.svg">
    <img src="icons/logo.svg" alt="UTM Builder" width="420">
  </picture>
</p>

<p align="center">
  <a href="https://kazukinakajimacat.github.io/utm-builder-cat/"><b>▶ ツールを開く</b></a>
</p>

# 流入計測URL作成ツール ( UTM Builder )

LinkedIn・X・Facebook・YOUTRUST・メルマガなどへの投稿用に、GA4で識別できるUTMパラメータ付きURLを生成するシンプルなWebツールです。

**公開ページ：** https://kazukinakajimacat.github.io/utm-builder-cat/

---

## 特徴

- 遷移先URLとチャネルを選ぶだけでトラッキングURLを自動生成
- キャンペーン名はURLのスラッグから自動生成 ( 手動編集も可 )
- 大文字・スペース・全角文字を検知してリアルタイムで警告表示
- 生成URLは履歴として直近20件までブラウザ内に保存
- アカウント登録不要・外部送信なし・データはローカル保存のみ

---

## 使い方

1. 遷移先URLを入力する ( https:// から始まる形式 )
2. 投稿先チャネルを選ぶ ( プリセット5種+その他 )
3. 必要に応じてキャンペーン名を編集する
4. 生成されたURLをコピー、または新しいタブで開く
5. 残しておきたい場合は「履歴に保存」で記録

---

## チャネルプリセット

| ボタン     | utm_source  | utm_medium |
| ---------- | ----------- | ---------- |
| LinkedIn   | linkedin    | social     |
| Facebook   | facebook    | social     |
| YOUTRUST   | youtrust    | social     |
| X          | twitter     | social     |
| メルマガ   | newsletter  | email      |
| その他     | 手入力      | 手入力     |

---

## 動作要件

`index.html` と `fonts/`・`icons/` だけで完結します。モダンブラウザで開くだけで動作し、サーバーやビルド環境は不要です。

フォントは Zen Maru Gothic を `fonts/` に同梱しています ( SIL Open Font License 1.1 / `fonts/OFL.txt` )。外部からの読み込みはありません。

---

## 注意点

自社サイト内のリンクにUTMを付けるとセッションが途中でリセットされ、GA4のデータが壊れる場合があります。外部からの流入計測にのみ使用してください。

キャンペーン名は半角小文字・アンダースコア区切りが推奨です。大文字や日本語を含むと、GA4側で別データとして集計される場合があります。
