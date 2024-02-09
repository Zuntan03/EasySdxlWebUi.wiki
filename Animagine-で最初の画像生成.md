Animagine XL 3.0 はイラスト表現に強い SDXL モデルです。  
まずは手順に沿ってサンプル画像を生成してみましょう。

SdxlWebUi が起動していない場合は、インストール先の `SdxlWebUi-forge.bat` をダブルクリックして起動します。

![Setting](./img/AFG/Setting.png)


1. 画面左上の `Stable Diffusionのcheckpoint` で `animagine-xl-3.0.safetensors` を選択します。
	- すぐ横の `SD VAE` が `Automatic` か `None` であることも確認しておきます。
1. 画面右上の `生成` ボタンの下にある `タグを選択` をクリックしてタグの選択欄を表示して、`Animagine XL 3.0` を選びます。
1. タグの選択欄の下に表示されたボタンから、`LCM forge 設定` をクリックします。
	:::note info
	違い
	:::
1. `生成` ボタン左のプロンプト入力欄が画像のようになっていることを確認します。

----

1. 画面右側の `生成ボタン` の下にあるスタイル選択欄で `Animagine Sample:` で始まる Animagine 公式サンプルか、`Animagine SFW Gacha` を選択します。
2. すぐ上の `クリップボードボタン` で左側のプロンプト欄にスタイルが適用されます。
	- 先にプロンプトを入力していた場合は、`ゴミ箱ボタン` で先にプロンプト欄をクリアしておきます。
3. `生成ボタン` で画像を生成します。
	- `ImageViewer.bat` を実行すると、生成画像をお好みのサイズでプレビューできます。
4. `ゴミ箱ボタン` でプロンプトを削除して、別のスタイルを選んで生成することもできます。
	- スタイル選択欄でスタイルを選択しているだけで、スタイルのプロンプトが生成に適用されます。  
	プロンプト欄とスタイル選択欄でのプロンプト二重適用にご注意ください。

プロンプトへの応答性が高まった影響か、ランダムなガチャプロンプトで絵が崩れやすい印象です。  
が、当たりの破壊力も高まっています。


Geforce RTX 3060 12GB にて、アップスケールと ADetailer 込みで 25秒程度で生成できています。  
生成時間が長い場合は `NVIDIA コントロール パネル` で `CUDA - Sysmem Fall Back Policy` を `Prefer No Sysmem Fallback` にする ([日本語記事](https://news.mynavi.jp/article/20231101-2808224/), [公式英語サポート](https://nvidia.custhelp.com/app/answers/detail/a_id/5490/~/system-memory-fallback-for-stable-diffusion)) ことで、改善する可能性があります。

## Animagine のルール

[Animagine 公式](https://cagliostrolab.net/posts/animagine-xl-v3-release) で紹介されているルールです。  
起動時の設定やスタイルは、LCM 使用で設定済みです。

### プロンプト

![Prompting Guide](https://cagliostrolab.net/_astro/prompting-guide.c7755659_1Ko3PW.webp)
- プロンプトの最初に 1girl か 1boy、キャラ名、作品名と並べます。
	- `__animagine/character__` で公式のキャラリストからランダム指定ができます。
- プロンプトの真ん中で色々指定します。
	- 手の姿勢は `waving`, `double v`, `v`, `pointing at viewer`, `hands up`, `rabbit pose`, `shushing`, `index finger raised` などで指定できます。
	- 絵の年代は `newest`, `early`, `mid`, `late`, `oldest` で指定できます。
- プロンプトの末尾に `masterpiece, best quality` のクオリティタグを入れます。
	- SFW のつもりなのに NSFW が出てしまう場合は `rating: general` を追加します。
	- NSFW の場合は `nsfw` や `rating: sensitive` と共にプロンプト前半に入れてもよいかもしれません。
- ネガティブプロンプトには `lowres, bad anatomy, bad hands, text, error, missing fingers, extra digit, fewer digits, cropped, worst quality, low quality, normal quality, jpeg artifacts, signature, watermark, username, blurry, artist name` を指定します。
	- SWF の場合は先頭に `nsfw` や `rating: sensitive` を追加します。

### パラメータ

- 画像サイズの幅と高さは　SDXL では `1024`x`1024`, `1152`x`896`, `1216`x`832`, `1344`x`768`, `1536`x`640` のいずれかから選びます。
	- 幅と高さは入れ替えられますので、`896`x`1152`, `832`x`1216`, `768`x`1344`, `640`x`1536` からも選べます。
	- [Animagine 作者のおすすめサイズ](https://huggingface.co/Linaqruf/animagine-xl#how-to-use)は `768`x`1344`, `915`x`1144`, `1024`x`1024`, `1182`x`886`, `1254`x`836`, `1365`x`768`, `1564`x`670` です。  
	ただし、1.5倍アップスケールで半端なサイズになります。
- `高解像度補助`: `有効`
	- アップスケール倍率: `1.5`（`2.0` も可能だが `1.5` が無難な印象）
- `Enable Adetailer`: `有効`
- `Enable Tiled VAE`: `有効`

- LCM LoRA `<lora:lcm-animagine-3:1>` を使う場合（手元調査）
	- サンプリング方法: `LCM`
	- サンプリングステップ数: `6`
	- 高解像度でのステップ数: `4`
	- CFG スケール: `1.65`

- LCM LoRA を使わない場合
	- 外出や寝る前などに、`停止するまで生成を続ける` を仕込む際にでも。
	- サンプリング方法: `Euler a` が作者推奨
	- サンプリングステップ数: `28` あたり
	- 高解像度でのステップ数: `14` あたり
	- CFG スケール: `(5~) 7`
