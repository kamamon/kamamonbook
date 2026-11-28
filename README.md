# Kamamon Book — えほんのほんだな

スマートフォン・タブレット・PCで使える静的な絵本ライブラリです。

## 公開
GitHub の Settings → Pages → Build and deployment で Deploy from a branch、main / (root) を選んで保存します。公開URLは https://kamamon.github.io/kamamonbook/ です。

## 絵本の追加
1. books/作品ID/ に表紙と見開き画像を順に保存する（WebP / PNG / JPEG）。
2. books/作品ID.json を作成し、id, title, age, description, cover, pages を指定する。pages の先頭は表紙。
3. books.json に id, title, age, count, cover, file, description を追加する。
4. main ブランチに反映する。タイトルの選択で閲覧できる。

端末内に作品を追加する場合は、本棚の「本を追加」から画像を data:image/webp;base64,... 形式で埋め込んだ同じ構造の JSON を読み込みます。端末内で追加した作品と読書位置はそのブラウザーにのみ保存されます。

最初の作品：ぴきぴきピーマン（表紙＋本文11見開き）。最新の全面イラスト版3〜11を採用し、表紙・1〜2は前の見開き版を使用。画像をスマホ向けにWebP化しています。

## ホーム画面に追加
公開URLをSafariで開き、共有メニューから「ホーム画面に追加」を選択します。専用の絵本アイコンで起動できます。Android向けWeb App Manifestとブラウザーのfaviconも用意しています。既存のホーム画面ショートカットで古い画像が表示される場合は、削除して追加し直してください。
