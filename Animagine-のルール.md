[Animagine 公式](https://cagliostrolab.net/posts/animagine-xl-v3-release) で紹介されているルールを SdxlWebUi 向けに調整したものです。  

## プロンプトのルール

![Prompting Guide](https://cagliostrolab.net/_astro/prompting-guide.c7755659_1Ko3PW.webp)
- プロンプトの最初に 1girl か 1boy、キャラ名、作品名と並べます。
	- `__animagine/character__` で公式のキャラリストからランダム指定ができます。
	<!-- スプレッドシート 3.1 -->
- プロンプトの真ん中で色々指定します。
	- 手の姿勢は `waving`, `double v`, `v`, `pointing at viewer`, `hands up`, `rabbit pose`, `shushing`, `index finger raised` などで指定できます。
	- 絵の年代は `newest`, `early`, `mid`, `late`, `oldest` で指定できます。
- プロンプトの末尾に `masterpiece, best quality` のクオリティタグを入れます。
	- SFW のつもりなのに NSFW が出てしまう場合は `rating: general` を追加します。
	- NSFW の場合は `nsfw` や `rating: sensitive` と共にプロンプト前半に入れてもよいかもしれません。
- ネガティブプロンプトには `lowres, bad anatomy, bad hands, text, error, missing fingers, extra digit, fewer digits, cropped, worst quality, low quality, normal quality, jpeg artifacts, signature, watermark, username, blurry, artist name` を指定します。
	- SWF の場合は先頭に `nsfw` や `rating: sensitive` を追加します。

Bing Copilotに `https://cagliostrolab.net/posts/animagine-xl-v3-release のルールを守って、～のプロンプトをX種類用意してください。` なんてことも。

![Bing](./img/ARL/Bing.png)

## パラメータのルール

- 画像サイズの幅と高さは　SDXL では `1024`x`1024`, `1152`x`896`, `1216`x`832`, `1344`x`768`, `1536`x`640` のいずれかから選びます。
	- 幅と高さは入れ替えられますので、`896`x`1152`, `832`x`1216`, `768`x`1344`, `640`x`1536` からも選べます。
	- [Animagine 作者のおすすめサイズ](https://huggingface.co/Linaqruf/animagine-xl#how-to-use)は `768`x`1344`, `915`x`1144`, `1024`x`1024`, `1182`x`886`, `1254`x`836`, `1365`x`768`, `1564`x`670` です。  
	ただし、1.5倍アップスケールで半端なサイズになります。
- `高解像度補助`: `有効`
	- アップスケール倍率: `1.5`（`2.0` も可能だが `1.5` が無難な印象）
- `Enable Adetailer`: `有効`
- （a1111 のみ）`Enable Tiled VAE`: `有効`

- LCM LoRA `<lora:lcm-animagine-3:1>` を使う場合（手元調査）
	- サンプリング方法: `LCM Karras`(forge), `LCM`(a1111)
	- サンプリングステップ数: `10`
	- 高解像度でのステップ数: `5`
	- CFG スケール: `1.5`

- LCM LoRA を使わない場合
	- サンプリング方法: `Euler a` が作者推奨
	- サンプリングステップ数: `28` あたり
	- 高解像度でのステップ数: `14` あたり
	- CFG スケール: `(5~) 7`
	- 外出や寝る前などに無限生成を仕込む際にどうぞ。
		- `生成` ボタン右クリックから `停止するまで生成を続ける` で無限に生成し続けます。
