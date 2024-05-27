
ControlNet の [Kataragi_inpaint](https://twitter.com/redraw_0/status/1794565370088399328) と [anytest_v3](https://twitter.com/nana_tsukisuwa/status/1793674601412833589) で画像の一部分を書き換えます。

![](./img/CNIP/4char_upsc.webp)

## 部分書き換えの生成設定

![](./img/CNIP/Generate.png)

- 書き換え内容に合わせてプロンプトを設定します。
- 『[Forge を高速な安定版として利用する](https://github.com/Zuntan03/EasySdxlWebUi/wiki/Forge-%E3%82%92%E9%AB%98%E9%80%9F%E3%81%AA%E5%AE%89%E5%AE%9A%E7%89%88%E3%81%A8%E3%81%97%E3%81%A6%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B)』の Hyper-SD CFGスケール 1 高速設定です。

## ControlNet inpaint の設定

指定した部分だけを書き換えるための、ControlNet inpaint の設定です。

![](./img/CNIP/CnInpaint.png)

- 元画像にマスクを設定します。
    - Alt+ホイールで画像を拡大縮小でき、Ctrl+ホイールでペンの太さを変更できます。
- プリプロセッサを `inpaint_only+lama` にすると [LamaCleaner のように](https://x.com/Zuntan03/status/1660197068143747077)マスク部分が削除されます。
- `Ending Control Step` は `0.2~0.3` あたりを設定します。
    - LoRA 利用時など、コントロールが甘い場合に高めに設定します。

## ControlNet anytest の設定

書き換えで構図を縛って打率を上げるための、ControlNet anytest の設定です。

![](./img/CNIP/CnAnytest.png)

- anytest_v3 の dim8 を `Ending Control Step: 0.2~0.3` あたりで使用します。
    - LoRA 利用時など、コントロールが甘い場合に高めに設定します。
- anytest_v3 の _an_ が Animagine 系用、_pn_ が Pony 系用です。

### anytest の効果

バッチ 9 生成での打率確認です。上が anytest ありで、下がなしです。

![](./img/CNIP/AnytestH.webp)

## anytest でのアップスケール

生成した画像を anytest で書き換えアップスケールします。

画像比較: [アウラ](https://imgsli.com/MjY3NTU4), [アクア](https://imgsli.com/MjY3NTYw), [めぐみん](https://imgsli.com/MjY3NTYy), [マルシル](https://imgsli.com/MjY3NTYz)

![](./img/CNIP/img2imgPrompt.png)

- `DeepBooru` でのプロンプト生成や、元画像のプロンプトや LoRA でプロンプトを整えます。
    - アップスケール時にプロンプトの内容に沿った書き換えが起こります。

![](./img/CNIP/img2img.png)

- 書き換え量を増やしたい場合は `変形(latent アップスケール)` を選びます。

![](./img/CNIP/img2imgCn.png)

- anytest_v3 の _an_ が Animagine 系用、_pn_ が Pony 系用です。

## アップスケール結果

|元画像|2倍アップスケール|
|:--:|:--:|
|![](./img/CNIP/4char.webp)|![](./img/CNIP/4char.webp)|
