# ギャンビット＆タクティクス解説チェス（PWA版）

Pixel などの Android スマホに、アプリとしてインストールして使うためのファイル一式です。
Stockfish を中に組み込んであるので、インストール後はオフラインでも動きます。

## ファイル

| ファイル | 役割 |
|---|---|
| index.html | アプリ本体（チェス盤・定跡・Stockfish すべて入り） |
| manifest.webmanifest | アプリ名・アイコン・全画面表示の設定 |
| sw.js | オフラインで動かすためのサービスワーカー |
| icon-*.png / apple-touch-icon.png | アプリのアイコン |

## 公開手順（GitHub Pages・無料）

1. GitHub にログインし、右上の「+」→「New repository」。名前は例えば `chess-coach`、**Public** を選んで作成。
2. 作成したリポジトリで「Add file」→「Upload files」。このフォルダの中身（7ファイル）をまとめてドラッグして「Commit changes」。
3. リポジトリの「Settings」→ 左メニュー「Pages」→「Branch」を `main`、フォルダを `/ (root)` にして「Save」。
4. 1〜2分待つと `https://（ユーザー名）.github.io/chess-coach/` で公開されます。

※ GitHub Pages は、無料プランでは Public リポジトリでのみ使えます。URL を知っている人は誰でも開けます。

## Pixel にインストール

1. Pixel の Chrome で上の URL を開く。
2. 右上の「︙」→「アプリをインストール」（または「ホーム画面に追加」→「インストール」）。
3. ホーム画面のアイコンから起動すると、ブラウザのバーなしで全画面で開きます。

## アプリを更新するとき

1. 新しい `index.html` を GitHub に上書きアップロード。
2. `sw.js` の `VERSION` を `chess-coach-v2` のように1つ上げてアップロード。
3. スマホでアプリを開き直すと（2回ほど開くと確実）、新しい版に切り替わります。

## メモ

- 対局の途中経過は保存されません（アプリを閉じると最初からになります）。
- Stockfish の初回読み込みには数秒かかることがあります。
