# sense-marks

触れた感覚の記録（つまり日記）

## What does this do?

AIとの日々の会話から、体調と気分の記録を集めて、日記として振り返るための仕組みの設計ファイル。

- 1日3回、AIから雑談みたいな短い声かけがある。答えた内容が、その日のチェックイン記録になる。
- 普通の会話の中で出た体調や気持ちの話も、日記の材料として拾われる。
- 集まった記録は1日ごとに日記の文章にまとめられる。
- 時刻が出るのはチェックインとメモの2つ。<br>元の記録にHH:MMの時刻が残っている場合にだけ、小さく添えられる。<br>日記は午前・午後・夜のまとめなので、時刻は出ない。
- 記録の左端には、種類を表す記号が付く。
    - 📔は日記（その日のまとめ）
    - 💬はチェックイン（声かけへの答え）
    - 📝はメモ（会話から拾った記録）
- 体調と気分は別々に5段階で評価がついて、カレンダーに色の点で表示される。<br>週や月のグラフでも推移が見られる。
- 愚痴みたいなセンシティブな内容は、文章には当たり障りのない表現にぼかして書かれる。<br>具体的な内容は、気分の評価の材料としてだけ使われる。
- 睡眠時間や歩数みたいな情報が連携されていたら、様子を見るときの補助として使う。<br>数値そのものが記録や画面に出ることはない。<br>連携されていなくても、日記はそのまま使える。

<details>
<summary>サンプル画像</summary>

![Sample screen](images/sample-diary.svg)

</details>

## How-to-use

- **diary-space-design.md** — 体調・気分日記スペースの設計仕様書。これをAIに渡す。
- この仕様書は、次の文書とセットで読むものとする。参照先まで含めて全部を前提として扱うこと。
  - スペース共通設計書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/space-common-design.md
  - カレンダー系スペース共通定義書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-space-common-design.md
  - カレンダーのフォーマット定義 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-format-design.md
  - 画面部品定義書 — https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/screen-components-design.md

## Afterword

- はじめてつくりました 不備はおおめにみてね。
- 他のAIで同じものが作れるか試していません。できなかったらごめんね。
- フォーマットや配色などはお好みで変更くださいね。
- わたしが自分で使っているのを直したら、このファイルも更新するよ。
- おといあわせいただいても直したりはしないよ。
- 作った後はご自身のスペースの範囲でご自由に改修してね。
- この設計書をもとにした新しいデザインを公開するときは、一言声をかけてもらえると嬉しいです。
- 無断で再配布はしないでね。
