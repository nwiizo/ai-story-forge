# AI Story Forge

[![Version](https://img.shields.io/badge/version-0.1.1-blue.svg)](https://github.com/nwiizo/ai-story-forge/releases/tag/v0.1.1)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

小説の続きを書くとき、前の章で読者に明かした秘密を、主人公がうっかり口にしてしまうことがあります。
AI Story Forge は、人物が何を望み、いつ何を知ったかを原稿に戻って確かめるための日本語のテンプレートと Claude Code のコマンド集です。

## v0.1.1 で視点を戻す

司書の明日香が返却本から封筒を拾います。次の場面で、読者は差出人の藤が退職届をなくしたと知ります。
藤が電話で「さっき返した本に、封筒を挟んだままでした」と伝えたところで、明日香に視点を戻します。

```text
/story resume "最後の手紙" --pov 明日香
```

明日香は中身を知りません。返した本の題名を尋ねるか、封筒の特徴を聞くか。
二案から選ぶと、本文案と次回のための追記案が別々に返ります。
[草稿と応答の例](story-template/examples/viewpoint-switch.md)で、実際に試せます。

## 始め方

- **Claude Code を使う場合**　このリポジトリを開き、[クイックスタート](QUICK_START.md) の例を試します。コマンドは利用中のモデルを使います。
- **ほかのチャットを使う場合**　直前の段落と[再開メモ](story-template/RESUME.md)の依頼文を会話に貼ります。以前の六項目のメモも使えます。

## 書いている途中で迷ったら

| やりたいこと | Claude Code での例 | 参考にする資料 |
| --- | --- | --- |
| この人がなぜそうしたかを確かめる | `/character check 明日香` | [人物設定の三層](character-template/CHARACTER.md)・[動機の例](character-template/motivation-list.md) |
| 結末から重要な場面を選ぶ | `/story plot "最後の手紙"` | [物語の骨組み](story-template/STORY.md) |
| 前の段落から場面を移す | `/scene transition 明日香 静か` | [描写の手がかり](story-template/techniques.md) |
| 二人の本音を隠して会話を書く | `/dialogue conflict 明日香 藤 --subtext` | [台詞の指定方法](QUICK_START.md#台詞と場面を書く) |
| 読者がつまずく一文を直す | `/quality scene 電話 --fix` | [五つの観点](quality-check/checklist.md)・[よくある問題](quality-check/common-problems.md) |

[作品の置き場所と保存方法](WORKSPACE_GUIDE.md) ・ [人物用の依頼文](character-template/character-prompts.md) ・ [物語用の依頼文](story-template/story-prompts.md) ・ [長い原稿の扱い](resources/constraints.md)

## コマンドを改良する

[評価用の原稿と結果](evaluation/README.md)には、同じモデルで v0.1.0 と v0.1.1 の応答を比べた記録があります。
[ロードマップ](ROADMAP.md) では、前の章を直したときに後の台詞への影響を確かめる手順を次の課題にしています。

不具合や提案は [Issues](https://github.com/nwiizo/ai-story-forge/issues) へ。未公開の原稿は架空の短い例に置き換えてください。

[MIT ライセンス](LICENSE)
