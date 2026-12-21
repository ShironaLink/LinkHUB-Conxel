# Conxel（コンクセル）

画素の一つ一つに、色だけでなく「どの部品か・前か後ろか・どう動くか」を持たせる、絵の表し方。
AI が図形（SVG）ではなく画素の単位で絵を描き、人と AI が同じキャンバスに描き足していける。

[絵に描き足す](app/samples/)　・　[動きを動画で見る](media/)　・　[作品を開く](works/)　・　[仕組みを読む](paper/)　・　[発表スライド](slides/)

<details>
<summary>English · Get started with Conxel</summary>

Conxel stores each pixel’s color, the part it belongs to, its layer order and how it moves. In the [goldfish demo](media/videos/night_swimmer_layers.mp4), you can see the sky behind the fish when their layer is hidden.

- **Paint** — [Add a layer to the sample painting](app/samples/) or [explore two layered works](works/).
- **Animate** — [Download the free Windows ZIP](https://github.com/ShironaLink/LinkHUB-Conxel/releases/download/genshi-conxel-trial-20261221/GENSHI_Conxel_win_trial_20261221.zip) and follow the [video-to-model guide](GENSHI.md). The package includes Conxel, Conxel Paint and the GENSHI trial for noncommercial use.
- **Explore** — Browse the [video clips](media/), [research summary](paper/) and [exhibition slides](slides/).

For commercial use of the official tools, see the [GENSHI set on BOOTH](https://linkhub.booth.pm/items/9459342). The [usage guide](LICENSE_POLICY_JA.md) explains the terms for the tools, reference materials and independent implementations in Japanese.

</details>

## コンクセル本体と GENSHI の体験版

[**Windows 無料版をダウンロード（ZIP）**](https://github.com/ShironaLink/LinkHUB-Conxel/releases/download/genshi-conxel-trial-20261221/GENSHI_Conxel_win_trial_20261221.zip)　｜　[使い方と製品版との違い](GENSHI.md)　｜　[リリース情報・SHA-256](https://github.com/ShironaLink/LinkHUB-Conxel/releases/tag/genshi-conxel-trial-20261221)

「お試し幻姿（β）」と、BOOTH 版と同じコンクセル本体・ペイントを収録しています。ZIP 全体を展開して、WebGPU が有効な Chrome または Edge で `GENSHI/Conxel/index.html` を開きます。手元の動画からパーツと動きを取り込み、出力した `.inx` を `GENSHI/genshi.exe` で編集できます。

無料版は非商用向けです。収益化や受託制作などを始める前に [BOOTH の GENSHI セット](https://linkhub.booth.pm/items/9459342)をご購入ください。

## まず触る：コンクセル・ペイント

`app/index.html` を新しい Chrome / Edge で開くだけで動きます（ネット接続・サーバー不要）。
人が描いた絵に、AI が書いたコードで層を描き足し、また人が編集できます。同梱の `app/ai-draw.js` は、星を一つ描き足す Node.js のサンプルです。
使い方は [app/README.md](app/README.md)。

<!-- GitHub Pages を有効にしたら、ここにブラウザで試せるリンクを置く -->

## 動作環境と計算負荷

**VRAM 8 GB の GeForce RTX 2080 SUPER で動作を確認しました。** 必要な VRAM の下限は測定していません。Windows 版 Chrome で GPU アクセラレーションをオフにした場合も、次の操作がオフラインでできました。

- [『夜を泳ぐ』](works/night_swimmer/viewer.html)（25層）と[『灯をつなぐ』](works/akari/viewer.html)（30層）で、層を隠して元に戻す
- [コンクセル・ペイント](app/README.md)で 1440 × 1080 ピクセルの作例（31層）に層を追加し、描画・取り消し・やり直しを行う

ペイントと作例ビューアーは、保存された画素を層の順に重ねて表示します。**描画や表示のたびに生成 AI の推論を行う必要はありません。** 解像度や層数が増えると、メモリ使用量や描画の負荷は増えます。LLM でコードを生成したり、画像・動画を AI で生成したりする場合の計算資源は、使うモデルやサービスによって異なります。

## コンクセルとは（論文的な説明）

[paper/README.md](paper/README.md) — 発想、研究で分かった事、限界、展望（読みやすい版）。
[paper/conxel_paper.md](paper/conxel_paper.md) — 技術報告（表現の形式、検証の原則、実験の数値）。

## 発表スライド

[slides/](slides/) — 展示会で使った15枚（PDF とブラウザ版）。

## 動画と作品

研究と作品の動画は [media/](media/)、コンクセルで描いた絵（ブラウザで層を操作できる）は [works/](works/)。

## ライセンス

**創作は自由に。商用利用にはライセンス。技術の発展はすべての人に。**
詳しい方針は [LICENSE_POLICY_JA.md](LICENSE_POLICY_JA.md) にあります。

| 使い方 | GitHub無料版 | BOOTH商用版 |
| --- | :---: | :---: |
| 自分のキャラクターを作って動かす | ○ | ○ |
| 非商用の研究・学習に使う | ○ | ○ |
| 趣味の作品をSNSに投稿する、収益化せずに配信する | ○ | ○ |
| 動画や配信で広告収入・投げ銭・会員収入を得る | × | ○ |
| モデルを販売する、制作やリギングを有償で請け負う | × | ○ |
| 企業や個人事業の業務・広告・販促に使う | × | ○ |
| LinkHUB独自の実装を流用した別のソフトを販売する | × | × |

- ソフトウェア: [LinkHUB 非商用ライセンス 1.0](LICENSE)。商用利用には、始める前に BOOTH で GENSHI セットを購入してください。
- 論文・解説・図版・動画・作品データ・スライド（`paper/` `media/` `works/` `slides/`）: [CC BY-NC 4.0](media/LICENSE.md)。これらの資料そのものの商用利用は許諾していません。
共有していただく場合は、このページを紹介してください。

### コンクセルの理論からアプリを開発する方へ

理論をもとに独自にコードを書き、独自に実装したアプリは、商用・非商用を問わず自由に開発・配布・販売できます。GENSHI と競合する製品も含みます。申請・購入・ロイヤリティは要りません。
表示は任意ですが、「このアプリについて」やクレジットに紹介として次の一文を添えていただけるとうれしいです。

> コンクセル（概郭素 / Conxel）原案・提唱　LinkHUB

### そのほか

- 配り直しや改変物の配布はできません。LinkHUB の著作権表示とライセンス表記は残してください。
- 「LinkHUB」「Conxel」の名前を、公式であるかのように使う権利は含みません。
- 第三者の著作物には、それぞれのライセンスが適用されます。
