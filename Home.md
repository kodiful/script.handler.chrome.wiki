## Kodiアドオン：Chromeハンドラ

音声合成ハンドラは、日本語音声合成ソフトウェア[OpenJTalk](http://open-jtalk.sourceforge.net)、および英仏独ほかの多言語音声合成ソフトウェア[eSpeak](http://espeak.sourceforge.net)を、さまざまなKodiアドオンから利用するためのアドオンです。
Kodiアドオンとの接続については[API仕様](API仕様)をご覧ください。

### 外部プログラムのインストール

事前に[OpenJTalk](http://open-jtalk.sourceforge.net)、[eSpeak](http://espeak.sourceforge.net)をインストールしてください。
macOSでは、それぞれ、
<pre>
brew install espeak
</pre>
<pre>
brew install open-jtalk
</pre>
でインストールできます。
インストール後、[アドオン設定画面](1.アドオン設定)で各音声合成ソフトウェアの実行ファイルのパスを設定してください。
