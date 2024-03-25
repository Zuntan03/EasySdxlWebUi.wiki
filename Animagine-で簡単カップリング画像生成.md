
[Animagine XL 3.1](https://huggingface.co/cagliostrolab/animagine-xl-3.1) で [大幅に増えた組み込みキャラ](https://github.com/Zuntan03/EasySdxlWebUi/wiki/Animagine-%E5%85%A8%E3%82%AD%E3%83%A3%E3%83%A9%E7%94%BB%E5%83%8F%E3%81%AE%E7%94%9F%E6%88%90) の同作品カップリング画像を、プロンプトだけで簡単に生成します。

![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/All.webp)

## 生成方法

`2girls, キャラ名A, キャラ名B, 作品名, masterpiece, best quality, very aesthetic, absurdres, <lora:lcm-animagine-3:1> その他のプロンプト…`

通常の Animagine のプロンプトルールでは  
`1girl, キャラ名, 作品名, …`  
とするところを  
`2girls, キャラ名A, キャラ名B, 作品名, …`  
とします。

`2girls` の部分はキャラに合わせて `2boys` や `1boy and 1girl` に変更してください。  
`2boys` でキャラが女性化して困るなら、`male focus` を付け足します。

キャラプロンプトの次には定型のクォリティタグや LCM LoRA 定義を付け足しています。  

最後にどのような画像にしたいかのプロンプトを付け足します。  
長いプロンプトを付け足すと、キャラの再現度が落ちることがあるようです。

例えば `playing guitar` を添えると次のようになります。

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kon-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kon-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kon-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kon-3.png)|
|-|-|-|-|

プロンプト以外の生成パラメータは [Animagine XL 3.1 ボタンセットの `LCM 設定`](https://github.com/Zuntan03/EasySdxlWebUi/wiki/Animagine-%E5%85%A8%E3%82%AD%E3%83%A3%E3%83%A9%E7%94%BB%E5%83%8F%E3%81%AE%E7%94%9F%E6%88%90#%E7%94%BB%E5%83%8F%E3%81%AE%E7%94%9F%E6%88%90) を元にしており、通常の Animagine XL の画像生成と変わりません。

![](./img/ACUP/Settings.png)

- 2キャラを並べるために `幅` を `1152` に増やしています。
- ポジティブプロンプトはキャラプロンプトに `LCM 設定` の `masterpiece, best quality, very aesthetic, absurdres, <lora:lcm-animagine-3:1>` に加えて、変化を出すために次のプロンプトのどれかを付け加えています。
	- `spring`, `summer`, `autumn`, `winter`, `bed`, `classroom`, `Shibuya street`, `shopping mall`, ` `
	- `{@spring|…|}` の表記は [Dynamic Prompt を前から順に選びます](https://github.com/adieyal/sd-dynamic-prompts/blob/main/docs/SYNTAX.md#cyclical-sampler)。
- バッチサイズを `9` にしていますが、`1` でも問題ありません。
	- アップスケールや ADetalier のために後で再生成したい場合は、再現が楽な `1` のほうが良いかもしれません。
- NSFW を抑えるために、ネガティブプロンプトの先頭に `nsfw` を入れています。  
ネガティブに `nsfw` を入れずに、通常のプロンプトに `[Rating] expl` を入れると反転します。


好みに合わせてプロンプトの組み換えやパラメータの調整をしてください。

## 注意点

- キャラを必ず書き分けられるわけではありませんが、手間のかからない生成手法の中では高打率です。
	- 領域を指定しないため、構図を制限しません。
	- インペイントによる書き分けのような、加工の手間がありません。
- キャラのサイズ差は、`size difference` を添えたりしつつもガチャになります。
- 3キャラ以上はガチャになります。
- 組み込みキャラの中でも再現度合いに差があります。
	- キャラの影響力の強さや相性により、キャラの混ざりやすさが異なります。
	- 精度を高めたい方は、プロンプトでの補助や LoRA や拡張機能の利用も検討ください。

## 生成サンプル

画像には生成情報が含まれていますので、WebUI の `PNG内の情報を表示` でパラメータを確認できます。  
サンプル画像は加工もアップスケールも ADetailer もナシですので、品質向上の余地があります。

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/majo-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/majo-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/majo-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/majo-3.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/sao.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/fullmetal.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/s_gate.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/one_punch.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/konosuba-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/konosuba-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/konosuba-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/konosuba-3.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/rezero-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/rezero-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/rezero-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/rezero-3.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/monogatari-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/monogatari-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/lyco-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/lyco-1.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kobeni-0.png)|
|-|-|-|-|
|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-3.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-4.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/musyoku-5.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kobeni-1.png)|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/frieren-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/frieren-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/frieren-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/chainsaw-0.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/getou-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/getou-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/getou-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/getou-3.png)|
|-|-|-|-|
|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/jujutu-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/jujutu-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/jujutu-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/jujutu-3.png)|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yamada-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yamada-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yamada-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yamada-3.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/cyber-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/cyber-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/cyber-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/cyber-3.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/onimai.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/code_geass.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/berserk.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/death_note.png)|
|-|-|-|-|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hayasaka-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hayasaka-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hayasaka-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/railgun-0.png)|
|-|-|-|-|
|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kaguya-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kaguya-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/kaguya-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/railgun-1.png)|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/dami-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/dami-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/dami-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/dami-3.png)|
|-|-|-|-|
|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yoru-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yoru-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yoru-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/yoru-3.png)|

|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-0.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-1.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-2.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-3.png)|
|-|-|-|-|
|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-4.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-5.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-6.png)|![](https://yyy.wpx.jp/EasySdxlWebUi/ACUP/hero-7.png)|