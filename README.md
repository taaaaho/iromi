# iromi

iOS アプリ「いろみわけ」(パーソナルカラーのモジュール1・2に向けた学習アプリ)の公開情報(サポート・プライバシーポリシー・利用規約)。GitHub Pages(`main` ブランチの `/docs`)で公開する。**まだ push していない(公開はユーザーが決める)。**

- サポート: https://taaaaho.github.io/iromi/
- プライバシーポリシー: https://taaaaho.github.io/iromi/privacy.html
- 利用規約: https://taaaaho.github.io/iromi/terms.html

アプリ本体は `../iromi`。アプリの設定画面はこの3つの URL を開く(`iromi/Iromi/Settings/SettingsPane.swift`)。

## 直すとき

- ページは手書きの HTML(`docs/*.html`)と `docs/style.css`。ビルドは要らない。`docs/icon.png` はアプリのアイコンを 256px に縮めたもの(`iromi/Scripts/make_icon.py` を直したら作り直す)
- App Store の ID は 6846580592(入力済み)。公開されたら `docs/index.html` のスマートアプリバナーのコメントを外し、`APP_STORE_LINK` の行をボタンにする
- 価格(¥980)・問題数(540問)・無料の範囲(120問など)を変えたら、`docs/index.html` の冒頭・表・FAQ(本文と JSON-LD の両方)と `iromi/app_store_listing.md` を直す
- 検定の日程(「検定の基本」の表)は、夏期・冬期の後に実施団体のページで確かめて書き換える
- 検定の登録商標と実施団体の名前はページに書かない。「パーソナルカラーのモジュール1・2」「検定の実施団体」と書く(`iromi/app_store_listing.md` 0章)

本アプリは個人が制作した非公式の学習アプリで、検定の実施団体とは関係がなく、その承認や推奨を受けたものではありません。
