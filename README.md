# ARCANA 配信データ（arcana-data リポジトリ用ひな形）

このフォルダの中身が、そのままデータ専用リポジトリ **`arcana-data`** の
中身になります。設計の詳細：
`~/workspace/arcana/arcana-network-update-design-2026-12-07.md`

```
manifest.json   ← 配信マニフェスト（スクリプトで再生成する。手で書かない）
data/
    story.json  ← 配信するデータJSON（同梱から変わるファイルだけを置く）
    news.json   ← お知らせ（ゲーム内「おしらせ」）のデータ
packs/          ← 素材パック（第109便。方式：arcana-asset-pack-design-2026-12-22.md）
    story_bg/   ← ストーリー背景パック（bg_story_*.webp、97点・約25.5MB）
```

## 現在の状態

- `data/story.json` は現在の仮ストーリー（序章・第1章プレースホルダ）の
  コピーで、同梱データと同一内容。
- `data/news.json` はゲーム同梱のお知らせデータのコピーで、同一内容
  （2026-12-10 のお知らせ追加に合わせて用意。今夜分のお知らせは
  同梱側にも入っているため、このままでは配信差分にならない）。
- `manifest.json` は版数 **1** で生成済み。同梱版数と同じため、このまま
  公開してもゲーム側は「最新のデータです」となり、何もダウンロードしない
  （＝公開しても安全なひな形）。

## 配信の手順

1. `data/` の JSON を編集する（例：story.json に章を追加。
   既存章の `id` と並び順は変えないこと）。
2. マニフェストを再生成する（**版数を上げるのを忘れない**）：
   ```
   python3 ~/workspace/arcana/tools/build_update_manifest.py --bump
   ```
3. このフォルダの中身（`manifest.json` と `data/` と `packs/`）を、GitHub Desktop で
   `arcana-data` リポジトリにコピーしてコミット＆Push する。

## 素材パックの配信手順（第109便）

- パックの実ファイルは生成ツールで作る（story_bg の場合）：
  ```
  # godot-project/ で実行。update-data/packs/story_bg/ へ書き出される
  Godot --headless --path . -s res://tools/build_pack_story_bg.gd
  ```
- その後 `build_update_manifest.py` を再生成する（`--bump` は不要。
  パック版数はファイル集合が変わったパックだけ自動で +1 される。
  データ版数はパックだけの更新では上げない）。
- Push は従来手順に `packs/` フォルダが増えるだけ。ゲーム側はタイトル画面で
  ハッシュ差分のあるファイルだけを取得し、`user://packs/` に保存する。
  未取得の間は既定背景へフォールバックするので、Push の順序
  （本体→データ／データ→本体）はどちらでも事故にならない。
4. 公開 URL の manifest.json が新しい版数になっているかブラウザで確認する
   （GitHub Pages の反映には数分かかることがある）。
5. ゲームを起動して、タイトル画面で更新が適用されるか実機で確認する。

## リポジトリの用意（初回のみ・かずみ本人）

1. GitHub で新規リポジトリ `arcana-data` を作成（Public）。
2. Settings → Pages で GitHub Pages を有効化（ブランチ `main`、ルート）。
3. このフォルダの中身を初回コミットとして Push。
4. マニフェスト URL（想定：`https://karakusa0816.github.io/arcana-data/manifest.json`）
   をルカ側に共有 → ゲーム側の定数 `UPDATE_MANIFEST_URL` を差し替える。

注意：公開リポジトリです。個人情報や秘密（合言葉など）は入れないこと。

## story.json の書き方メモ

- 章は `chapters[]` の並び順に解放される。既存章の `id` と並び順は
  変えないこと（解放・既読の記録がずれる）。
- 各行は `speaker`（話者名。ナレーションは空文字）と `text`（本文）。
  任意キー `bg`（背景キー）と `stage`（立ち絵の並び）も使える。
- **指揮者名プレースホルダ `{commander}`**（2026-12-08 追加）：
  `speaker` / `text` の中に `{commander}` と書くと、再生時に
  プレイヤーの指揮者名（シナリオ上の名前。ゲーム内で変更可能、
  未設定なら既定の「指揮者」）へ置換される。`speaker` に単独で
  `{commander}` と書けば、名前札にも指揮者名が出る。メイン
  ストーリーだけでなく、キャラストーリー・好感度の交流シーン
  （ゲーム同梱データ側）でも同じ規約が効く。実装は
  `godot-project/src/story_data.gd` の `expand_commander()`。

## news.json の書き方メモ（お知らせの配信）

- **お知らせは news.json を編集して配信できる**（2026-12-10 夜・
  第5便でデータ化）。アプリの更新なしで、新しいお知らせを
  プレイヤーに届けられる。
- 形式：`news` 配列の各要素が `id`／`date`（YYYY-MM-DD）／
  `title`／`body`。表示は配列の並び順（新しいものを先頭に置く）。
- 新しいお知らせは、先頭に要素を1つ足すだけ。`id` は一意なものを
  新しく付ける（例：`news_20261215_update`）。
- **配信済みの `id` は変えないこと。** 開封状態はプレイヤーの
  セーブ側が `id` で保持しているため、変えると既読が未開封に
  戻ってしまう。本文の修正だけなら同じ `id` のまま編集してよい。
- 配信は通常の手順どおり：このフォルダの `data/news.json` を
  編集 → マニフェスト再生成（`--bump` で版数を上げる）→
  arcana-data へ Push。ゲーム側はタイトル画面で更新を取りに行き、
  次に HOME を開いたときから新しいお知らせが未開封で届く。
