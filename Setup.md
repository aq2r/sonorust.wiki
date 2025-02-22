## Bot アカウントの用意

Bot アカウントを用意します。 (各自調べてBotアカウントを作成してください。)

Intents はすべて ON にしておいてください。

<img src="./images/setup/Intents.png" />

## アプリの起動

### Token の入力

先ほど作成した Bot のトークンを入力します。

<img src="./images/setup/Token.png" />

### Read limit の入力

最大で何文字まで読むかを指定します。

Style-Bert-VITS2 `server_fastapi.py` の場合は Sbv2 側でも設定を変える必要があります。

<img src="./images/setup/read_limit.png" />

### Wav Read limit の入力

/wav コマンドで最大何文字まで受け付けるか入力します。

特に使用しない場合デフォルトで大丈夫です。

<sub>v2.2.0で追加</sub>


### Fastread limit の入力

/server コマンドから長い文字の時に素早く読み上げる機能をONにしているとき、

素早く読み上げるようになる文字数を指定します。

<sub>v2.3.0で追加</sub>

### Default Model の指定

デフォルトでどの名前のモデルを使用するか指定します。

特に指定しない場合は None のままで大丈夫です。

<img src="./images/setup/default_model.png" />

### Prefix の指定

Bot のコマンドのプレフィックスを指定します。

<img src="./images/setup/prefix.png" />

### 言語の指定

Bot の言語を選択します。

Bot のヘルプコマンドや応答が指定した言語になります。

<img src="./images/setup/language.png" />

### 推論ライブラリの指定

`litagin02/Style-Bert-VITS2`

`tuna2134/sbv2-api`

読み上げ音声の推論にどちらを使用するか選択します。

<img src="./images/setup/library.png" />

### `litagin02/Style-Bert-VITS2` を選択した場合

#### SBV2 server_fastapi の自動起動設定

アプリ起動時にSbv2 api を自動起動するか選択します。 (Windowsのみ対応)

yes を選択した場合は Sbv2 のパスを入力します。

<img src="./images/setup/sbv2_autostart.png" />

#### host と port の設定

Sbv2 api の url を設定します。

Sbv2 側で変更していない場合、そのままで大丈夫です。

<img src="./images/setup/host_port.png" />

#### 推論言語の指定

Sbv2 の推論にどの言語を使用するか指定します。

Jp-Extra の場合は Ja を選んでください。

<img src="./images/setup/infer_lang.png" />

### `tuna2134/sbv2-api` を選択した場合

#### Sbv2 ファイルの指定

.sbv2 ファイルがあるパスを指定します。

モデルファイルがない場合は Bot を開始できずエラーになるので注意してください。

<img src="./images/setup/sbv2file.png" />

#### モデルロード数の指定

最大でモデルをいくつ読み込むか指定します。

読み込むモデル数を少なくすることでメモリ消費量を抑えることができますが、

指定した数以上のモデルがロードされた場合、読み込み直しに時間がかかります。

またBot起動中は sbv2 ファイルを移動させたりなどした場合は `/reload` コマンドを使用してください。

<img src="./images/setup/model_loadcount.png" />

#### 推論 Device の指定

推論に cpu を使用するか cuda (gpu) を使用するか指定します。

cuda を使用する場合は Cudnn 9 などが必要になるかもしれません。

<img src="./images/setup/device.png" />

#### 必要なモデルのダウンロード

その後必要なモデルや OnnxRuntime のダウンロードなどが行われます。

<img src="./images/setup/model_download.png" />

#

これで初期設定と起動は完了です。