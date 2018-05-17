## Kodiアドオン：Chromeハンドラ

Chromeハンドラは、Google Chrome（ウェブブラウザ）を、外部プログラムとして設定したChromeDriverを介してコントロールすることで、ウェブのコンテンツやサービスを利用するためのアドオンです。
他のKodiアドオンとの接続については[API仕様](API仕様)をご覧ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定](5.アドオン設定#chromedriverのパス)でChromeDriverのパスを設定してください。

ウェブページから抽出したテキストを音声合成してWAVファイルとして出力する場合は、[音声合成ハンドラ](http://kodiful.com/tts/)をインストールしてください。

### 表示するウェブコンテンツの設定

メイン画面の項目に、ウェブページのURLと表示部分のXPATHを以下の手順で設定することで、指定した部分のテキストや画像を表示します。

1. [アドオン設定](5.アドオン設定)で、ページのURLを直接指定する、もしくはウェブ検索]から表示するページを選択する。


