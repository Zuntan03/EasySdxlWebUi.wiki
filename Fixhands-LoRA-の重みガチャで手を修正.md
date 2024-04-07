[Fixhands LoRA](https://huggingface.co/bdsqlsz/stable-diffusion-xl-anime-5.2) の重みガチャで手軽に手を修正する手法です。

|![](./img/FXHG/waving-suletta.webp)|![](./img/FXHG/double_v-bocchi.webp)|
|--|--|
|![](./img/FXHG/rabbit_pose-aqua.webp)|![](./img/FXHG/rabbit_pose-anya.webp)|
|![](./img/FXHG/pointing_at_viewer-bocchi.webp)|![](./img/FXHG/pointing_at_viewer-asuka.webp)|

## Fixhands LoRA の効果

日頃の利用環境に寄せるため、Animagine XL 3.1 で LCM を有効にして 1.5倍の高解像度補助 (HiresFix) をかけています。  
手を修正する効果が効きすぎる場合もありますが、重み調整込みの平均点としては手の描画を改善できることがあるように思えます。

|waving|double v|
|:--:|:--:|
|[![](./img/FXHG/waving-4k.webp)](./img/FXHG/waving.webp)|[![](./img/FXHG/double_v-4k.webp)](./img/FXHG/double_v.webp)|

|rabbit pose|pointing at viewer|
|:--:|:--:|
|[![](./img/FXHG/rabbit_pose-4k.webp)](./img/FXHG/rabbit_pose.webp)|[![](./img/FXHG/pointing_at_viewer-4k.webp)](./img/FXHG/pointing_at_viewer.webp)|


Fixhands LoRA は [Pony でも効くそうです](https://note.com/magic_speller/n/ndde562a20354)。

## Fixhands LoRA の重みガチャ

Fixhands Lora の重みを X/Y/Z plot で変更しつつ、ちょうどよい重みを探します。

1. 手を修正したい生成済み画像を `PNG内の情報を表示` タブで読み込んで `txt2imgに転送` し、同じ絵を `生成` できることを確認します。
1. プロンプトに Fixhands Lora を重み 1 で追加します。`<lora:Fixhands_anime_bdsqlsz_V1:1>`
	- Easy Prompt Selector の Fixhands ボタンも利用できます。  
		![](./img/FXHG/EasyPromptSelector.png)
	- **最初の生成時から `<lora:Fixhands_anime_bdsqlsz_V1:1>` を組み込んでおけば、Fixhands LoRA による絵の変更を意識せずに済みます。**  
	ですが、Fixhands LoRA を常に追加することで意図しない影響がでる場合があり、かつこれに気付けない可能性もあります。  
	**常に改善するわけではなく、手以外にも影響がありますので、崩れた手の描画を直したい場合にだけ利用するのが安全ですが、まぁお好みで。**
1. 画面左下の `スクリプト` から `X/Y/Z プロット` を選択します。  
	![](./img/FXHG/XyzPlot.png)
1. `X軸の種類` を `プロンプトの検索/置換` にします。
1. `X軸の値` に `bdsqlsz_V1:1>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.4>,bdsqlsz_V1:0.2>` を設定して生成します。
	- Easy Prompt Selector の Fixhands ボタンを利用した場合は、コメントからコピペできます。  
	![](./img/FXHG/Comment.png)
1. 生成した画像から手の描画がマシ、または修正しやすいものを選びます。
1. 指が 1本多いなどなら、`LamaCleaner(C|G)pu.bat` で修正します。
	- 『[モノを消すだけじゃない！Lama Cleaner の簡単で多様な高コスパ修正](https://twitter.com/Zuntan03/status/1660197068143747077)』

以下の画像では、参考用に元画像を左端に付け足しています。

![](./img/FXHG/waving-suletta-6.webp)  
![](./img/FXHG/double_v-bocchi-6.webp)  
![](./img/FXHG/rabbit_pose-aqua-6.webp)  
![](./img/FXHG/rabbit_pose-anya-6.webp)  
![](./img/FXHG/pointing_at_viewer-asuka-6.webp) 
![](./img/FXHG/pointing_at_viewer-bocchi-6.webp)  

### `X軸の値` のバリエーション

|バリエーション|`X軸の値`|
|--|--|
|0.2-1<br>(+0.2)|`bdsqlsz_V1:1>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.4>,bdsqlsz_V1:0.2>`|
|0.5-1<br>(+0.1)|`bdsqlsz_V1:1>,bdsqlsz_V1:0.9>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.7>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.5>`|
|0.5-1<br>(+0.05)|`bdsqlsz_V1:1>,bdsqlsz_V1:0.95>,bdsqlsz_V1:0.9>,bdsqlsz_V1:0.85>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.75>,bdsqlsz_V1:0.7>,bdsqlsz_V1:0.65>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.55>,bdsqlsz_V1:0.5>`|
|0.1-1<br>(+0.1)|`bdsqlsz_V1:1>,bdsqlsz_V1:0.9>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.7>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.5>,bdsqlsz_V1:0.4>,bdsqlsz_V1:0.3>,bdsqlsz_V1:0.2>,bdsqlsz_V1:0.1>`|
|0.1-1<br>(+0.05)|`bdsqlsz_V1:1>,bdsqlsz_V1:0.95>,bdsqlsz_V1:0.9>,bdsqlsz_V1:0.85>,bdsqlsz_V1:0.8>,bdsqlsz_V1:0.75>,bdsqlsz_V1:0.7>,bdsqlsz_V1:0.65>,bdsqlsz_V1:0.6>,bdsqlsz_V1:0.55>,bdsqlsz_V1:0.5>,bdsqlsz_V1:0.45>,bdsqlsz_V1:0.4>,bdsqlsz_V1:0.35>,bdsqlsz_V1:0.3>,bdsqlsz_V1:0.25>,bdsqlsz_V1:0.2>,bdsqlsz_V1:0.15>,bdsqlsz_V1:0.1>`|

いつものごとく完璧な手の修正方法ではありませんが、手軽な手の修正手法とかこんなんなんぼあってもいいですからね。
