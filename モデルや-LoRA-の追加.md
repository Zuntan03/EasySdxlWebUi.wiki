EasySdxlWebUi にモデルや LoRA を追加し、メタ情報を付与したり、モデルや LoRA を更新したりします。

## Hugging Face などからモデルや LoRA を追加

Hugging Face や Mega などから手動でダウンロードしたモデルや LoRA は、モデルは `SdxlWebUi/Model/` 以下に、LoRA は `SdxlWebUi/Lora/` 以下に置くことで利用できます。  
お好みのサブフォルダの中に置くこともできます。

**`Download/` 以下にはモデルや多数の LoRA を Hugging Face などからダウンロードする bat ファイルがありますのでご利用ください。**  

bat でダウンロードできるモデル

- [SwampMachine](https://civitai.com/models/286574)
- [ebara_pony_1](https://huggingface.co/tsukihara/xl_model)
- [7th Anime XL](https://huggingface.co/syaimu/7th_Layer_XL)
- [RumbleXL](https://civitai.com/models/296650)
- [Zipang XL](https://huggingface.co/deadman44/SDXL_Photoreal_Merged_Models)

bat でダウンロードできる LoRA 集

- [nashikone Animagine](https://huggingface.co/nashikone/iroiroLoRA/blob/main/Animagine-xl_3.0/Animagine-xl_3.0_LoRAReadme.txt)
- [nashikone Pony](https://huggingface.co/nashikone/iroiroLoRA/blob/main/PonyDiffusionV6XL/ponyDiffusionV6XL_LoRAReadme%20.txt)
- [月須和・那々](https://note.com/2vxpswa7/n/n046c3e928f1e)
- [MayonakaManic](https://huggingface.co/MayonakaManic/LoRA/tree/main/LECO)
- [PonyXL Notes](https://rentry.org/ponyxl_loras_n_stuff)

**`DownloadAll.bat` はすべてをダウンロードしますが、大量のストレージを消費しますのでご注意ください（数百GB オーダー）。**

## Civitai からモデルや LoRA を追加

### Civitai Helper への API キーの登録

多くのモデルや LoRA が集まる [Civitai](https://civitai.com/) ではログインしないとダウンロードできないモノが増えており、これらを Civitai Helper で扱うために API キーの登録が必要になります。  
「API キー」は仰々しく見えますが、ようは Civitai Helper で Civitai にログインするような設定です。

公式の画像付き API キー設定説明（英語）は[こちら](https://github.com/zixaphir/Stable-Diffusion-Webui-Civitai-Helper/wiki/Civitai-API-Key)。

1. 右上のアカウントアイコンをクリックして、`Account Settings` を選びます。
1. 下の方にある `API Keys` の `Add API Key` をクリックします。
1. `Web UI` などの適当な名前を入力して、`Save` で API キーを作成します。
1. 作成した 32桁英数字のキーをコピーします。
	- このキーは Civitai のパスワードのように大切に扱ってください。
	- もしキーが漏洩した場合は、`Account Settings` の `API Keys` でキーを削除します。
1. **`SdWebUi/config.json` に `ch_civiai_api_key` を下記のように追加して保存し、SdxlWebUi を再起動します。**
	- Web UI の `設定` の `Civitai Helper` にある `API key for authenticating with Civitai.` でも設定できますが、forge と a1111 で設定が共有されず、環境の再構築時にキーをバックアップと再設定が必要になります。

`SdWebUi/config.json:` XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX をあなたの API キーに置き換えます。
```
{
    "your_config": "your_config_value",
    "ch_civiai_api_key": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "end_of_config": 0
}
```

### Civitai Helper によるモデルや LoRA のダウンロード

Civitai で気になるモデルや LoRA を見つけたら、Civitai Helper でダウンロードします。  
例としてログインしないとダウンロードできない [Js2Prony](https://civitai.com/models/280321) を、Civitai Helper でダウンロードします。

1. Web ブラウザの URL 欄から `https://civitai.com/models/280321` をコピーします。
1. `Civitai Helper` タブの `Download Model` の `Civitai URL` に貼り付けて `Get Model info by Civitai Url` をクリックします。
1. モデル情報が取得できたら必要に応じて設定を変更してから `Download Model` します。
	- モデルに複数のバージョンがある場合は、`Model Version`でバージョンを選択します。
	- 保存先のフォルダを変更したい場合は、`Sub-folder` で選択します（お好みのサブフォルダに置けます）。
	- ファイル名を変更して保存したい場合は、`Rename Model` で指定します。
1. モデルのダウンロードと共に、サンプル画像やそのプロンプトなどのメタ情報も一緒にダウンロードされます。  
問題なくダウンロードができていれば、API キーも正常に設定できています。

![](./img/MLAD/DownloadModel.png)

### ダウンロード済みのモデルや LoRA のメタ情報をダウンロード

モデルや LoRA を Civitai から手動でダウンロードしたり、同じものを Hugging Face などから別途ダウンロードしていた場合は、サンプル画像やそのプロンプトといったメタ情報がありません。  
`Civitai Helper` タブの `Scan Models for Civitai` で `Scan` すると、これらのメタ情報をダウンロードできます。  

### モデルや LoRA の更新版がないかを確認する

`Civitai Helper` タブの `Check models' new version` で `Check New Version from Civitai` すると、モデルや LoRA の新バージョンがリリースされていないかを確認できます。

### モデルと LoRA 作者の Civitai リンク

[作者ランキング](https://civitai.com/leaderboard/overall)

モデル

- Animagine 系
	- [anima_pencil-XL](https://civitai.com/models/261336)
	- [AnimaVivid](https://civitai.com/models/309248)

- Pony 系
	- [AutismMix_pony](https://civitai.com/models/288584)
	- [Js2Prony](https://civitai.com/models/280321)
	- [Pony Diffusion for Anime](https://civitai.com/models/315596)
	- [MomoiroPony](https://civitai.com/models/316882)
	- [real pony](https://civitai.com/models/365041)
	- [Copycat](https://civitai.com/models/316174)
	- [copycat-PVC](https://civitai.com/models/392715)
	- [7th anime XL-Pony A](https://civitai.com/models/395554)

LoRA

- [ayasesuki](https://civitai.com/user/ayasesuki/models?sort=Newest&period=AllTime)
- [yanaginaginagi872](https://civitai.com/user/yanaginaginagi872/models?sort=Newest&period=AllTime)
- [RedRayz](https://civitai.com/user/RedRayz/models?sort=Newest&period=AllTime)
- [nuko_masshigura](https://civitai.com/user/nuko_masshigura/models?sort=Newest&period=AllTime)
- [markwatkin](https://civitai.com/user/markwatkin/models?sort=Newest&period=AllTime)
- [kusikatu](https://civitai.com/user/kusikatu/models?sort=Newest&period=AllTime)
- [doll774](https://civitai.com/user/doll774/models?sort=Newest&period=AllTime)
- [markwatkin](https://civitai.com/user/18bain_aiart/models?sort=Newest&period=AllTime)
- [K4gtuTi](https://civitai.com/user/K4gtuTi/models?sort=Newest&period=AllTime)
- [am7coffeelove](https://civitai.com/user/am7coffeelove/models?sort=Newest&period=AllTime)
- [10zen](https://civitai.com/user/10zen/models?sort=Newest&period=AllTime)
- [FA770](https://civitai.com/user/FA770/models?sort=Newest&period=AllTime)
- [meiyouzhuya](https://civitai.com/user/meiyouzhuya/models?sort=Newest&period=AllTime)
- [phi_light](https://civitai.com/user/phi_light/models?sort=Newest&period=AllTime)
- [Styles for Pony Diffusion V6 XL (Not Artists styles)](https://civitai.com/models/264290)
