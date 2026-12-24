# Study Go 紹介サイト

勉強アプリ「Study Go」の紹介サイトです。アプリの特長・勉強のながれ・機能・入試対策・教科と単元・よくある質問と、ダウンロードページ（`index.html#app-download`）があります。

- アプリ本体：https://github.com/yukiaisu1025/StudyGo.app
- ブラウザ版（いつも最新版）：https://yukiaisu1025.github.io/StudyGo.app/
- Android 版（APK）：StudyGo.app リポジトリの `apk` ブランチ
- Windows 版（exe）：StudyGo.app リポジトリの `windows` ブランチ
- Mac 版（zip）：StudyGo.app リポジトリの `mac` ブランチ
- Linux 版（AppImage・deb・rpm・tar.xz）：StudyGo.app リポジトリの `linux` ブランチ

## ファイル

```
index.html          サイトのページ（トップとダウンロードページ）
img/icon.png        アプリのアイコン
img/favicon.png     ブラウザのタブのアイコン
img/fuwarin/        ふわりんの画像
img/shots/          アプリの画面（ゲストで実際に動かして撮ったサンプル）
.nojekyll           GitHub Pages でファイルをそのまま公開するための空ファイル
```

サーバーはいりません。`index.html` をブラウザで開くだけで見られます。

## 新しい版を出すとき

`index.html` の中の次の場所を、新しい版に合わせて書きかえます。

- ダウンロードボタンのリンク（`StudyGo-<版>.apk`・`StudyGo-Setup-<版>.exe`・`StudyGo-<版>-mac-….zip`・`StudyGo-<版>-linux-…`）
- `ver ...` と書いてあるところ（ダウンロード欄・ダウンロードページ・フッター）
- ファイルの確認用（SHA-256）
