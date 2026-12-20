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

| 対象 | ライセンス | 営利利用 |
|---|---|---|
| コード（`app/` ほか） | [PolyForm Noncommercial 1.0.0](LICENSE) | 不可 |
| 動画・画像・作品データ・スライド（`media/` `works/` `slides/`） | [CC BY-NC 4.0](media/LICENSE.md) | 不可 |
| 論文の本文（`paper/`） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) | 可（表示が必要） |

### コンクセルの方法を、自分で実装して使う場合

論文に書いた考え方・方法を読んで、このリポジトリのコードを使わずに独自に実装し、自分のアプリや作品に使うことは、営利目的を含めて自由です。
その際は「Conxel（コンクセル）/ ProjectLinkHUB」の名前を、アプリの説明やクレジットに出してください。

### そのほか

- 配り直すときは [NOTICE](NOTICE) を残してください。
- 「LinkHUB」「Conxel」の名前を、公式であるかのように使う権利は含みません。
- このリポジトリのコードや作品を営利で使いたい場合は、ProjectLinkHUB に相談してください。
- 2026年12月20日の公開直後の短い期間、コードは Apache License 2.0、作品は CC BY 4.0 で公開されていました。現在のライセンスは上の表のとおりです。
