# Conxel（コンクセル）

画素の一つ一つに、色だけでなく「どの部品か・前か後ろか・どう動くか」を持たせる、絵の表し方。
AI が図形（SVG）ではなく画素の単位で絵を描き、人と AI が同じキャンバスに描き足していける。

## まず触る：コンクセル・ペイント

`app/index.html` を新しい Chrome / Edge で開くだけで動きます（ネット接続・サーバー不要）。
人が層を描き、`node app/ai-draw.js` で AI が層を描き足し、また人が描く、という往復ができます。
使い方は [app/README.md](app/README.md)。

<!-- GitHub Pages を有効にしたら、ここにブラウザで試せるリンクを置く -->

## コンクセルとは（論文的な説明）

[paper/README.md](paper/README.md) — 発想、研究で分かった事、限界、展望（読みやすい版）。
[paper/conxel_paper.md](paper/conxel_paper.md) — 技術報告（表現の形式、検証の原則、実験の数値）。

## 発表スライド

[slides/](slides/) — 展示会で使った15枚（PDF とブラウザ版）。

## 動画と作品

研究と作品の動画は [media/](media/)、コンクセルで描いた絵（ブラウザで層を操作できる）は [works/](works/)。

## ライセンス

コードは [Apache License 2.0](LICENSE)。配り直すときは [NOTICE](NOTICE) を残してください。
`media/` と `works/` の動画・画像・作品データは [CC BY 4.0](media/LICENSE.md)（表示：Conxel / ProjectLinkHUB）。
「LinkHUB」「Conxel」の名前を公式であるかのように使う権利は含みません。
