・このタブは、YM2608のADPCM部分をシミュレート＋拡張したものです。
・サンプラーのように、音声ファイルを読み込み、押したキーの高さで再生できます。
・各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_ncliwuepd49o)」の「[ADPCM](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_4r67n764ixn)」をご参照ください
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「Bit」では、内部で処理しているビット深度を指定します。
・詳細は、[ADPCM Bit](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_a0cr1n4yq5ie)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[ADPCM Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_a5kzppt3q7ys)をご参照ください。
PARAMETERSカテゴリ
・「Level」では、ADPCMの音量を設定できます。
・詳細は、[ADPCM Level](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_970csbodqpz7)をご参照ください。

・「Loop」チェックをONにすると、キーを押し続けたときにループ再生できます。
・OFFにすると、ワンショット再生になります。
・詳細は、[ADPCM Loop](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_ila50ahc23y1)をご参照ください。
PANカテゴリ
・「Pan」では、出力する音の定位を指定します。
・「L」ボタンで左(0.0)に、「R」ボタンで右(1.0)に、「C」ボタンで真ん中(0.5)に定位します。
・詳細は、[ADPCM Pan](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_cymu0v9itanc)をご参照ください。
 
ADSRカテゴリ
・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[ADPCM Attack](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_ij4v2k2gbzvn)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[ADPCM Decay](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_ihup78ohrvp5)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[ADPCM Sastain](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_tll5i4vu7dyj)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[ADPCM Relase](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_3g5h38vxt4lu)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2810%29-ADPCM/_edit#_7dftpd5oura5)をご参照ください。

 
音声ファイルグループ

 

・ここでは、音源ファイルのロードなどができます。

・「Load」ボタンをクリックすると、パッドに割り当てる音声ファイルを選択できます。
・音声ファイルを選択すると、その音声ファイルのデータを読み込み(ロードし)ます。

・「Load」の隣のテキストボックスには、割り当てられた音声ファイル名が入ります。
・未選択の時やアンロードされた時は、「(Empty)」と表示されます。

・「X」ボタンをクリックすると、音声ファイルの割り当てを解除します。
・読み込まれた音声ファイルの内容は消去されます(アンロードします)。
・実際の音声ファイルは削除されません。