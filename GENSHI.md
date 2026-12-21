# コンクセル ＋ お試し幻姿（GENSHI β）

Windows でコンクセル本体と GENSHI の体験版を非商用で無料で使えるセットです。コンクセルには Conxel Models、Conxel Motion v2、動画の取り込みと再構成、ペイントを収録しています。

[動画で見る　うさぎ娘のあいさつ](media/videos/usagi_greeting.mp4) ・ [コンクセル・ペイントの使い方](app/README.md)

<details>
<summary>English · From video to an animated model</summary>

1. Download and extract the [free Windows package](https://github.com/ShironaLink/LinkHUB-Conxel/releases/download/genshi-conxel-trial-20261221/GENSHI_Conxel_win_trial_20261221.zip). It includes Conxel, Conxel Paint and the GENSHI trial for noncommercial use.
2. Open `GENSHI/Conxel/index.html` in Chrome or Edge with WebGPU enabled. Select a video that plays in your browser.
3. Compare the original motion with the reconstructed layers. Check the eyes and mouth if detected. Overlapping arms, hair and faces can need manual corrections.
4. Choose **モデルを保存 .inx** (Save model). Open the resulting file in `GENSHI/genshi.exe`, switch to **Edit Animation**, select `Conxel_Replay` in **Animation List** and press ▶ in **Timeline**.

See the [commercial edition on BOOTH](https://linkhub.booth.pm/items/9459342) and the [usage guide](LICENSE_POLICY_JA.md) in Japanese before monetizing a project.

</details>

## はじめる

1. [Windows 無料版の ZIP](https://github.com/ShironaLink/LinkHUB-Conxel/releases/download/genshi-conxel-trial-20261221/GENSHI_Conxel_win_trial_20261221.zip) をダウンロードし、全体を展開します。
2. WebGPU が有効な Chrome または Edge で `GENSHI/Conxel/index.html` を開きます。手元の動画や画像を選びます。作例から始める場合は `GENSHI/Conxel/app/samples/ai-step1` の3ファイルを一緒に開きます。
3. 動画は観測したコマとモデルを見比べて調整できます。左右の目と口を検出できた場合は、各部位の開き具合を試せます。色や形から瞳を検出した場合は視線も調整できます。画面で部位を囲んで分け直したり、保存した層をペイントで描き直したりできます。
4. 「モデルを保存 .inx」を押し、`GENSHI/genshi.exe` で出力したファイルを開きます。「アニメーション編集」で「アニメーションリスト」の `Conxel_Replay` を選び、「タイムライン」の ▶ で再生します。パーツ分けした PSD から直接始めることもできます。

動画の読み込みはブラウザーが対応する形式に限ります。パーツ分けと追跡は推定です。各部位の位置や形の変化をコマごとに追跡し、必要に応じて部位ごとの差分を使います。つながった髪や体は一つの部位として残る場合があります。腕と顔が重なる場面や大きな姿勢変化では手作業の調整が必要な場合があります。設定と操作は `GENSHI/Conxel/README.txt`、リギングは `GENSHI/docs/MANUAL_JA.html` をご覧ください。

## 無料版と商用版の違い

| | GitHub 体験版 | BOOTH 商用版 |
| --- | --- | --- |
| GENSHI | お試し幻姿（2026年10月18日 β 版） | 幻姿（製品版） |
| PSD 取り込み・メッシュ・リギング・MCP 連携・.inx 保存 | 対応 | 対応 |
| 同梱パック | LinkHUB 既定・一様格子 | 左記 2 種と AI 分割 |
| コンクセル本体、ペイント、作例 | 同じ内容 | 同じ内容 |
| 収益化・受託・販売 | 不可 | 可 |

製品版で編集したファイルを旧版で開くときは、コピーを使ってください。

無料版で趣味の作品を公開したり、収益化せずに配信したりできます。収益化、モデル販売、有償での受託制作、業務や広告への利用を始める前に [BOOTH の GENSHI セット](https://linkhub.booth.pm/items/9459342)をご購入ください。購入後は同じモデルを使えます。作り直しやモデルごとの追加料金は不要です。購入前の商用利用には遡りません。

- 公式ソフトの利用条件は [LinkHUB 非商用ライセンス 1.0](https://github.com/ShironaLink/LinkHUB-Conxel/blob/main/LICENSE) と配布 ZIP の `EULA_JA.txt` で確認できます。上流コードと第三者の部品は、それぞれのライセンスに従います。
- 公式のソフトウェアやその改変版の再配布はできません。ご紹介の際は公式ページにリンクしてください。
- リポジトリの[論文・作品・動画・スライド](https://github.com/ShironaLink/LinkHUB-Conxel/blob/main/media/LICENSE.md)は CC BY-NC 4.0 です。商用版を購入しても、資料自体を販売したり有料教材へ転載したりする権利は含まれません。
- [公開理論](https://github.com/ShironaLink/LinkHUB-Conxel/tree/main/paper)を学び、自分でコードを書いて独自開発したアプリは、商用・非商用を問わず自由に公開・販売できます。申請・購入・ロイヤリティは不要です。原案・提唱者としての LinkHUB の表示は任意です。
