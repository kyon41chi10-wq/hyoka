# 京町亭 スタッフ個別評価（自己評価アプリ）

職員が自己評価を入力し、集計・印刷するためのWebアプリです。

- 公開URL: https://kyon41chi10-wq.github.io/hyoka/
- データの保存先: Supabase（`eval_boards` / `eval_staff` の2テーブル）
- 入力した内容は自動保存され、全員の端末で共有されます

## ファイル構成

| ファイル | 役割 |
|---|---|
| `index.html` | **公開されている本体。自動生成なので直接編集しないでください** |
| `src/hyoka.html` | 編集するのはこちら。整形済みのソース（HTML＋CSS＋JS を1ファイルに収めたもの） |
| `src/build.mjs` | `src/hyoka.html` を圧縮して `index.html` を書き出すスクリプト |
| `staff-survey/` | 別物（スタッフアンケート）。この評価アプリとは関係ありません |

## 直し方

1. `src/hyoka.html` を編集する
2. 組み立て直す（Node.js が必要）

   ```bash
   npm install -g terser clean-css-cli    # 初回だけ
   node src/build.mjs                     # index.html が書き換わる
   ```

3. GitHub Desktop で Commit → **Push origin**
4. 1〜2分後に公開URLへ反映されます

`src/hyoka.html` の先頭近くにある `APP_VER` を直すと、ログイン画面の下に出る版表記が変わります。
**直すたびにここを更新してください。** 反映できたかどうかを、この表記だけで確かめられます。

## Claude に作業を頼むとき

Claude（Cowork / Claude アプリ）には、次の手順で作業してもらいます。

1. 最初にこの README.md を読む
2. 最新を取り込む（GitHub Desktop の Fetch origin → Pull origin、または同じ内容の `git fetch` / `git pull`）
3. `src/hyoka.html` を編集する（`index.html` は直接編集しない）
4. `APP_VER` を更新する
5. `node src/build.mjs` で `index.html` を作り直す
6. コミットする
7. **GitHub Desktop の「Push origin」は Claude が画面操作で押してよい**（Claude の作業環境からの `git push` はできないため）
8. 1〜2分後に公開URLの版表記（`APP_VER`）が変わったことを確かめて、内容を報告する

Claude 側で用意が必要なもの:

- `ドキュメント\GitHub\hyoka` フォルダへのアクセス許可
- このフォルダでのファイル削除の許可（git が自分のロックファイル `.lock` を消すため。許可がないと `.git` にロックファイルが残り、GitHub Desktop でもエラーになります）
- GitHub Desktop の画面操作の許可

## 2台以上のパソコンで作業するとき

**作業を始める前に必ず GitHub Desktop の「Fetch origin」→「Pull origin」を押してください。**
片方で Push し忘れたまま、もう片方で編集すると食い違いが起きます。

- 始める前: Pull origin
- 終わったら: Commit → Push origin

## 覚えておくこと

- 提出・保管する正本は、アプリから出力した **PDF** と、設定・データタブから書き出した **JSON** です。アプリは入力と集計の道具として扱ってください
- `index.html` に埋め込まれている Supabase のキーは、公開されることを前提とした閲覧用のキー（anon key）です。テーブルの中身は誰でも読み書きできる設定なので、**個人が特定される機微な情報は書き込まないでください**
- 職員の暗証番号はハッシュ化して保存しており、元の番号は誰にも見えません。忘れた場合は管理者が消して、本人に決め直してもらいます
