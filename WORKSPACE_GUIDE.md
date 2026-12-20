# 作品を分けて保存する

## 一作品につき一つのフォルダを使う

このリポジトリのルートで、作品用の場所とメモを用意します。既存のファイルはそのまま残します。

```sh
mkdir -p "my-stories/最後の手紙" my-characters
cp -n story-template/RESUME.md "my-stories/最後の手紙/RESUME.md"
cp -n character-template/CHARACTER.md my-characters/明日香.character.md
```

`my-stories/最後の手紙/story.md` をエディタで開き、採用した本文を保存します。
構成の検討には [物語構築シート](story-template/STORY.md) を使い、草稿とは別の `outline.md` に置くと読み分けやすくなります。

```text
my-stories/最後の手紙/
├── story.md
├── RESUME.md
├── outline.md
└── scenes/
my-characters/明日香.character.md
```

## 再開するとき

`/story resume "最後の手紙"` はその作品の `story.md` と、あれば `RESUME.md` を参照します。
題名にはフォルダ名を一つだけ使います。空白を含む題名は引用符で囲みます。視点を切り替えるときは `--pov 明日香` のように添えます。

ファイルを読めない環境や章ごとに分けた作品では、該当する段落と必要なメモだけを会話に貼ってください。
ほかのコマンドにも、推敲する場面や人物設定など、扱いたい文章を添えます。
本文案と追記案は会話に表示されます。選んだ部分だけを手元のファイルに移してください。

## 公開前に確認する

`my-stories/` と `my-characters/` はそれぞれ直下の案内用 `README.md` を除き、未追跡の作品を Git の対象から外します。
追跡済みのファイルや強制追加したファイルは対象外です。次のコマンドで、除外規則とコミット予定のファイル名を確認できます。

```sh
git check-ignore -v "my-stories/最後の手紙/story.md" my-characters/明日香.character.md
git diff --cached --name-only
```

Git の除外設定は、AI に渡す文章や端末上のアクセス権を制限しません。公開できない原稿を扱うときは、利用環境のデータの扱いを確認し、作品は別途バックアップしてください。
公開用の見本は `story-template/examples/` と `character-template/examples/` に置きます。
