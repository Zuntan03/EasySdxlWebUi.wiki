# インストール手順

一昔前のゲーミング PC など、そこそこの GPU を搭載した Widows PC で動作します。  
25GB程度のストレージ領域が必要です。  
未成年の方は利用しないでください。

1. [Install-EasySdxlWebUi-forge.bat](https://github.com/Zuntan03/EasySdxlWebUi/raw/main/SdxlWebUi/setup/Install-EasySdxlWebUi-forge.bat) を右クリックから保存して、インストール先のフォルダで実行します。  
 **インストール先のフォルダは、スペースを含まない英数字のみの浅いパス (`C:\EasySdxlWebUi\` など) にしてください。**
	- **`WindowsによってPCが保護されました` と表示されたら、`詳細表示` から `実行` します。**
	- a1111 版を先にインストールしたい場合は [Install-EasySdxlWebUi-a1111.bat](https://github.com/Zuntan03/EasySdxlWebUi/raw/main/SdxlWebUi/setup/Install-EasySdxlWebUi-a1111.bat) をご利用ください。
		- どちらを先にインストールしても、forge と a1111 の両方をインストールできます。
2. ファイルの配布元を `Ctrl+Click` で確認して、問題がなければ `y` を入力します。
3. しばらく待ってインストールが終わると、Web ブラウザに Stable Diffusion web UI が表示されます。
	- **次回以降は `SdxlWebUi-forge.bat` で Stable Diffusion web UI を起動できます。**  
	**また、`SdxlWebUi-Update-forge.bat` で SdxlWebUi を更新できます。**
	- **ブラウザの自動起動でまれに操作不能となる不具合があります。**  
**`SdxlWebUi-(forge|a1111)-DisableAutoLaunch.bat` で起動し、[http://localhost:7860/](http://localhost:7860/) をブックマークして手動で開くことで回避できます。**

**インストールが完了したら、[Animagine で最初の画像生成](Animagine-%E3%81%A7%E6%9C%80%E5%88%9D%E3%81%AE%E7%94%BB%E5%83%8F%E7%94%9F%E6%88%90) に進みます。**

forge版でなくAUTOMATIC1111版を先にインストールしたい場合は [Install-EasySdxlWebUi-a1111.bat](https://github.com/Zuntan03/EasySdxlWebUi/raw/main/SdxlWebUi/setup/Install-EasySdxlWebUi-a1111.bat) でインストールします。  

# すでにご利用中の Stable Diffusion Web UI からモデルや LoRA などを共有する

Stable Diffusion Web UI をすでにご利用の方は、モデルや LoRA などを既存の環境から共有することができます。  

`SdxlWebUi/` の各リソースフォルダにある `Link-Drag&DropFolder.bat` に、既存の環境のリソースフォルダをドラッグ＆ドロップすることで、シンボリックリンクを貼ってモデルや LoRA などを共有します。

**リンク後のフォルダ名が長くて UI に表示できない場合は、リンクフォルダ名を短い名前に変更してください。**  
例）`Model/Stable-diffusion/` > `Model/S/` や `Model/1.5`

|`Link-Drag&DropFolder.bat` のある<br>`SdxlWebUi/` のフォルダ|bat にドラッグ＆ドロップする<br>既存 Web UI 環境のフォルダ|
|--:|:--|
|`Model/`|`models/Stable-diffusion/`|
|`Lora/`|`models/Lora/`|
|`Vae/`|`models/VAE/`|
|`Embedding/`|`embeddings/`|
|`Upscaler/`|`models/ESRGAN/`|
|`ControlNet/`|`models/ControlNet/`|
|`Wildcard/`|`extensions/sd-dynamic-prompts/wildcards/`|
|`EasyPromptSelector/`|`extensions/sdweb-easy-prompt-selector/tags/`|

# トラブルシューティング

- アバストなどのウィルスチェックソフトが有効だと、インストールに失敗する場合があります。
- Windows PC の管理者権限がないと、インストールに失敗する場合があります。
- プロキシ環境などでインストールに失敗する場合は、[Git for Windows](https://gitforwindows.org/) と [Python 3.10.6](https://www.python.org/ftp/python/3.10.6/python-3.10.6-amd64.exe)(要 3.10.x) を[パスを通してインストール](https://github.com/Zuntan03/SdWebUiTutorial/blob/main/_/doc/SdWebUiInstall/SdWebUiInstall.md#git-for-windows-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)してから、最初から EasySdxlWebUi をインストールし直してください。
- VPN を有効にしているとインストールに失敗することがあるようです。
