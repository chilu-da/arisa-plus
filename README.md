# ArisaPlus

会話、天気、地図などの画面を備えたAIアシスタントのHTML試作です。CordovaのAndroid設定も保存しています。

## 制作状況

未完成。ブラウザの画面とローカル機能が中心です。外部AIへの接続設定とAndroidビルドの検証が残っています。

## 動作環境

ブラウザ。Androidにビルドする場合はNode.js、Cordova CLI、Android SDKとJDKが必要です。

## 実行方法

ブラウザでは次のコマンドを実行し、http://127.0.0.1:8000 を開きます。

```sh
python -m http.server --bind 127.0.0.1 --directory www 8000
```

Cordova CLIとSDKを構成済みの環境では、リポジトリ直下で `cordova platform add android@14.0.1`、`cordova build android` を試せます。

## 制約と残作業

Googleの外部AI APIを使うには専用のバックエンド経由の設定が必要です。ブラウザ配布版にはAPIキーを含めていません。位置情報や音声の動作はブラウザの許可と対応状況に依存します。
