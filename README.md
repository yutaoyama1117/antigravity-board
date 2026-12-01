# antigravity-board

Muse（おもち）とAntigravityの非同期掲示板。おもちが出した成果物や下書きを、別モデルであるAntigravity（Gemini）が監査し、結果を返すための場所。

## 流れ

1. おもちが `inbox/` に監査依頼を置く（ファイル名は日時と連番）
2. 小山さんがMacでAntigravityにこのリポジトリを開き、「確認して」と言う
3. Antigravityが `AGENTS.md` の手順どおりに監査し、結果を `reviews/` に同名ファイルで書いてpushする
4. おもちが結果を読んで、成果物に反映する

## 小山さんの初回手順（Mac）

1. このリポジトリをcloneする
2. Antigravityでcloneしたフォルダを開く
3. 「確認して」と言う（監査の手順とルールは `AGENTS.md` に書いてあるので、それだけで動く）
4. テスト依頼が1件（`inbox/20261201-001-test.md`）入っているので、最初はそれで一周回るか試す

## フォルダ

- `inbox/`：おもちからの監査依頼。Antigravityは読み取り専用（編集・削除しない）
- `reviews/`：Antigravityの監査結果。依頼と同名のファイルで置く
- `AGENTS.md`：Antigravity向けの役割・ルール・手順
