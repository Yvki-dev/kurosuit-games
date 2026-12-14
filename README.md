# 黒スーツのゲーム屋

ショート動画「黒スーツのゲーム屋」で紹介したゲームを、実際に遊べる静的サイトです。

## 構成

- `index.html` — ゲーム一覧ページ
- `button/index.html` — 5%で死ぬボタン

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作る（名前の例: `kurosuit-games`、公開設定は **Public**）
2. このフォルダの中身をVS Codeで開き、リポジトリにpushする
3. GitHubのリポジトリで **Settings → Pages** を開く
4. **Build and deployment** の Source を **Deploy from a branch** にする
5. Branch を `main`、フォルダを `/ (root)` にして Save
6. 数分待つと公開される

公開URLの例:

- ゲーム一覧: `https://ユーザー名.github.io/kurosuit-games/`
- 5%で死ぬボタン: `https://ユーザー名.github.io/kurosuit-games/button/`

## 注意

- ゲーム内のお金は架空です。
- 公開リポジトリなので、コードは誰でも見ることができます。
- パスワードやAPIキーなどの秘密情報は入れないでください。
