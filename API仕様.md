RunPluginビルトイン関数を用いて、他のKodiアドオンから、ウェブページの部分を指定して、画像ファイル、テキストファイルを出力できます。
[音声合成ハンドラ](http://kodiful.com/tts/)がインストールされている場合は、ウェブページの部分を指定して抽出したテキストを音声合成してWAVファイルとして出力できます。

### API仕様

音声合成ハンドラのアドオンIDおよび引数は以下の通りです。

|アドオンID|
|:---|
|script.handler.chrome|

|引数名|内容|指定しない場合|
|:---|:---|:---|
|action|files（固定文字列）|省略不可|
|url|情報を取得するウェブページのURL|省略不可|
|xpath|ウェブページの部分を指定するXPATH|//html|
|imgfile|指定したウェブページの部分を画像として格納するファイルの絶対パス|ファイル出力されません|
|txtfile|指定したウェブページの部分から抽出したテキストを格納するファイルの絶対パス|ファイル出力されません|
|wavfile|指定したウェブページの部分から抽出したテキストを音声合成したWAVファイルの絶対パス（※1）|ファイル出力されません|

※1 ウェブページから抽出したテキストを音声合成してWAVファイルとして出力する場合は、[音声合成ハンドラ](http://kodiful.com/tts/)をインストールしてください。

### ファイル出力の確認

ファイル出力の完了を待って次の処理を実行するために、以下のように出力ファイルの有無を確認してください。

<pre>
# 京浜急行線の運行情報を音声合成してWAVFILEに出力
url = "http://unkou.keikyu.co.jp"
xpath = "//div[contains(@class,'unko-panel'][1]"
values = {'action':'files', 'url':url, 'xpath':xpath, 'wavfile':WAVFILE}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.chrome/?%s)' % (postdata))
# WAVFILEの生成を確認
while not os.path.exists(WAVFILE):
  sleep(0.1)
# 出力されたWAVFILEを再生
xbmc.executebuiltin('PlayMedia(%s)' % WAVFILE)
</pre>