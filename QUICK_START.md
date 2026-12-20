# 一つの場面で試す

Claude Code を使う場合はリポジトリを取得し、そのディレクトリで起動します。

```sh
git clone https://github.com/nwiizo/ai-story-forge.git
cd ai-story-forge
claude
```

コマンドは会話への入力です。シェルでは実行しません。
ほかのチャットでは、[再開メモ](story-template/RESUME.md)の依頼文と草稿を一緒に渡せます。

## 草稿から続きを選ぶ

次のブロックを一度に入力します。自分の作品を用意する必要はありません。

```text
/story resume "最後の手紙" --pov 明日香

一場　閉館の音楽が鳴り始めた。司書の明日香は返却本から封筒を抜いた。宛名はこすれて読めない。封はしてある。
二場　図書館を出た藤は、退職届を入れた封筒がないことに気づいた。図書館に電話をかけた。「さっき返した本に、封筒を挟んだままでした。藤といいます」

明日香が電話を取ったところから再開します。閉館前に持ち主を確かめたいです。
```

1. 藤から明日香に伝わった内容に「退職届」が含まれていないかを確かめます。明日香が中身を言い当てる案は見送ります。
2. 一案を選び「返した本の題名を聞くことにします。藤の返事の直前まで書いてください」のように返します。
3. 本文を採用したら、次の場面に必要な変化だけをメモに移します。[記入例](story-template/examples/viewpoint-switch.md)も参照できます。

`--pov` を省くと、再開メモで指定した人物、草稿の最後の視点人物の順でたどります。
草稿とメモの同じ時点の事実が食い違ったら、どちらから再開するかを先に決めます。

## 人物を作り、物語を組み立てる

`/character new` で人物の望みを決めます。まだ迷っていたら `/character motivate` で動機を比べます。
[人物設定](character-template/CHARACTER.md)に譲れない価値観、ふだんの反応、今の仕草を一つずつ書き、名前と一緒に会話へ貼ります。

- `/character develop 明日香` で選択の代償を探り、`/character dialogue 明日香` で本人に話しかけます。
- `/story new` または `/story theme "忘れ物と秘密"` から、主人公の望みを試す状況を作ります。
- `/story plot "最後の手紙"` で骨組みを作り、`/story scene "最後の手紙" 2` で転機を設計します。`structure` も `plot` と同じ手順です。
- 草稿ができたら `/story analyze "最後の手紙"` で前後のつながりを読み直します。長編に広げるなら `expand` を使います。

## 台詞と場面を書く

`/dialogue conflict 明日香 藤 --mood 緊張 --purpose "持ち主を確かめる" --length 2 --subtext` は二往復の例です。
発話数を指定する場合は「台詞だけで四発話」と添えます。初対面は `first-meet`、告白は `confession`、雑談は `casual`、秘密を明かす場面は `revelation` です。

地の文も必要なら `/scene dialogue 明日香 緊張 400` と入力し、場面の目的を添えます。
動きは `action`、感情の変化は `emotion`、場面転換は `transition`、決断の瞬間は `climax` を使います。

## 改稿する

人物設定と行動の食い違いを調べるなら `/character check 明日香` に両方を添えます。
`/quality` では一場面を `scene`、全体を `story`、人物を `character`、会話を `dialogue` で指定します。

- `/quality scene 電話 --fix` に直したい段落を添えると、一箇所の修正案が返ります。
- `/quality story "最後の手紙" --detail` では五つの観点から読みます。
- `/quality dialogue 電話 --compare` には「初稿」「改稿」と明記した二つの文章を添えます。

自分の作品で使うときは[保存方法](WORKSPACE_GUIDE.md)を確認してください。
