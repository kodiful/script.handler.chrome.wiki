## Kodiアドオン：Chromeハンドラ

Chromeハンドラは、Google Chrome（ウェブブラウザ）を、外部プログラムとして設定したChromeDriverを介してコントロールすることで、Kodiアドオンからウェブのコンテンツやサービスを利用するためのアドオンです。
Kodiアドオンとの接続については[API仕様](API仕様)をご覧ください。

### 外部プログラムのインストール

事前に[Google Chrome](https://www.google.com/chrome/)、[ChromeDriver](http://chromedriver.chromium.org/downloads)をインストールしてください。
インストール後、[アドオン設定画面](3.アドオン設定（その他）#chromedriverのパス)でChromeDriverのパスを設定してください。

ウェブページから抽出したテキストを音声合成してWAVファイルとして出力する場合は、[音声合成ハンドラ](http://kodiful.com/tts/)をインストールしてください。