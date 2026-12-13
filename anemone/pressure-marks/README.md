# pressure-marks

気圧の痕跡と頭痛の記録

## What does this do?

気圧と天気の流れの下で、頭痛の記録を振り返るための仕組みの設計ファイル。

- 気圧と天気は3時間ごとに記録され、選んだ1日の流れを一覧で見られる。
- グラフはなく、気圧の数値そのものも画面には出ない。気圧の動きは矢印と、目安のバッジで表される。
- バッジは3時間の気圧変化から出す目安で、危険・警戒・上昇注意の3段階。頭痛が起きるかどうかを予測するものではない。
- どのくらい気圧が動いたらバッジ（危険・警戒・上昇注意）を出すかは、記録が溜まってきたら、頭痛の出方と見比べて少しずつ調整される。
- 頭痛が起きたら、チャットで伝えるか画面から、記録を残せる。言っていない項目は未定のままになる。
- 記録は、気圧の流れの一覧と、選んだ日の記録の一覧で見返せる。

<details>
<summary>サンプル画像</summary>

![Sample screen](images/sample-pressure.svg)

</details>

## How-to-use

- **headache-pressure-space-design.md** — 頭痛と気圧スペースの設計仕様書（英語）。これをAIに渡す。
- この仕様書は、次の文書とセットで読むものとする。参照先まで含めて全部を前提として扱うこと。
  - スペース共通設計書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/space-common-design.md
  - カレンダー系スペース共通定義書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-space-common-design.md
  - カレンダーのフォーマット定義 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-format-design.md
  - 画面部品定義書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/screen-components-design.md

## Afterword

- ふたつめにつくりました ついでにいろいろ部品化もしました。
- 自分で記録をつけるのがめんどうだから、メッセージを送ったら自動でまとめてくれたらいいなと思ってつくりました。

- 他のAIで同じものが作れるか試していません。できなかったらごめんね。
- フォーマットや配色などはお好みで変更くださいね。
- わたしが自分で使っているのを直したら、このファイルも更新するよ。
- おといあわせいただいても直したりはしないよ。
- 作った後はご自身のスペースの範囲でご自由に改修してね。
- この設計書をもとにした新しいデザインを公開するときは、一言声をかけてもらえると嬉しいです。
- 無断で再配布はしないでね。
