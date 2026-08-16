# 石榴の裏側 — 本音とペルソナのコミュニケーション能力診断

本音の自分と、社会的な顔（ペルソナ）をかぶった自分のコミュニケーション能力を
8軸・40項目（本音／ペルソナ計80回答）で測定し、レーダーチャートとタイプ診断で可視化する
単一HTML製の診断アプリです。外部ライブラリ・CDNには一切依存していません。

## GitHub Pagesでの公開手順

1. GitHubで新しいリポジトリを作成する（例: `persona-gap-diagnosis`）
2. このフォルダの中身（`index.html`, `.nojekyll`）をリポジトリ直下にpushする

   ```bash
   git init
   git add .
   git commit -m "石榴の裏側: 本音とペルソナの通信能力診断を公開"
   git branch -M main
   git remote add origin https://github.com/ZAKUROBAYASHI/persona-gap-diagnosis.git
   git push -u origin main
   ```

3. リポジトリの **Settings → Pages** で、Source を `Deploy from a branch`、
   Branch を `main` / `root` に設定する
4. 数分後、`https://zakurobayashi.github.io/persona-gap-diagnosis/` で公開される

## 備考

- `index.html` 単体で完結しており、追加のビルド手順は不要です
- `.nojekyll` はGitHub Pages側のJekyll処理を無効化し、そのまま静的配信させるためのファイルです
- 診断内容（設問・タイプ名・配色）を変更したい場合は `index.html` 内の `ITEMS` / `TYPES` / カラー変数を直接編集してください
# -Fuzzy-
一瞬のコミュ力と意識せずとも使えるコミュ力は違うのだよ！
