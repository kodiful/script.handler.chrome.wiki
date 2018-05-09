RunPluginビルトイン関数を用いて、他のKodiアドオンから音声合成ハンドラを利用できます。
以下は _hello_ を音声合成して発話する簡単な実行例です。

<pre>
xbmc.executebuiltin('RunPlugin(plugin://script.handler.chrome/?text=hello)')
</pre>

### API仕様

音声合成ハンドラのアドオンIDおよび引数は以下の通りです。

|アドオンID|
|:---|
|script.handler.chrome|

|引数名|内容|指定しない場合|
|:---|:---|:---|
|url|情報を取得するページのURL|必須|
|xpath|ページの部分を指定するXPATH|//html|
|image_file|指定したページの部分を画像として格納するファイルの絶対パス|ファイル出力されません|
|text_file|指定したページの部分から抽出したテキストを格納するファイルの絶対パス|ファイル出力されません|
|wav_file|指定したページの部分から抽出したテキストの音声合成結果の出力先とするファイルの絶対パス|ファイル出力されません|


### ファイル出力の確認

ファイル出力の完了を待って次の処理を実行するために、以下のように出力ファイルの有無を確認してください。

<pre>
# Yahoo! Japanトップページから今日の天気を音声合成してWAVFILEに出力
url = "http://www.yahoo.co.jp/"
xpath = "//div[@id='pbwTd'][1]"
values = {'url':url, 'xpath':xpath, 'wav_file':WAVFILE}
postdata = urllib.urlencode(values)
xbmc.executebuiltin('RunPlugin(plugin://script.handler.chrome/?%s)' % (postdata))
# WAVFILEの生成を確認
while not os.path.exists(WAVFILE):
  sleep(0.1)
# 出力されたWAVFILEを再生
xbmc.executebuiltin('PlayMedia(%s)' % WAVFILE)
</pre>