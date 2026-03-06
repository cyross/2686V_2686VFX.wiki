・このタブは、Sharp X1 や Sharp X68000などでおなじみ、「YM2151」のFM音源部分をシミュレート＋拡張したものです。

・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。

・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_ncliwuepd49o)」の「[OPM](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_o1w6e86gyjuw)」をご参照ください
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[OPM Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_1uonzgtmksjn)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[OPM Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_36qse04hibu9)をご参照ください。
ALGORITHM/FEEDBACKカテゴリ
・「ALG」では、アルゴリズムを選択できます。
・詳細は、[OPM Algorithm](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_e45r04926l4a)をご参照ください。

・「FB0」では、OP0に掛けるフィードバックを選択できます。
・詳細は、[OPM Feedback0](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_pd3h0s6g36ad)をご参照ください。
 
LFOカテゴリ
・「L.FREQ」では、LFOの周期を設定できます。
・詳細は、[OPM LFO Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_i5y9z0ryzraf)をご参照ください。

・「L.PM-EN」では、ピッチ変調が掛かります。
・詳細は、[OPM LFO PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_o1uz39lkucmx)をご参照ください。

・「L.PMS」では、ピッチ変調周期を選択できます。
・詳細は、[OPM LFO PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_270r7ve50oj8)をご参照ください。

・「L.PMD」では、ピッチ変調量を設定できます。
・詳細は、[OPM LFO PMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_kvoskc76x8qq)をご参照ください。

・「L.AM-EN」では、振幅変調が掛かります。
・詳細は、[OPM LFO AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_pr5681xpgyxt)をご参照ください。

・「L.AMS」では、振幅変調周期を選択できます。
・詳細は、[OPM LFO AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_ch56r9d76od3)をご参照ください。

・「L.AMD」では、振幅変調量を設定できます。
・詳細は、[OPM LFO AMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_cisnlomk9xrm)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_7dftpd5oura5)をご参照ください。

 
オペレーターグループ

 

・ここでは、オペレーター単位で係数を指定できます。
 
PARMETERSカテゴリ
・「MUL」では、オペレータへの増幅倍率を指定します。
・詳細は、[OPM OPn MUL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_mo83298qw4qg)をご参照ください。

・「DT1」では、出力する周波数をずらす割合を指定します。
・詳細は、[OPM OPn DT1](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_4ov0y8dxkf6o)をご参照ください。

・「DT2」では、出力する周波数を大きくずらす割合を指定します。
・詳細は、[OPM OPn DT2](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_clu0tbheguco)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[OPM OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_wmjn5gn4jvs6)をご参照ください。

・「D1R」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[OPM OPn D1R](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_kdosr6xsj7vg)をご参照ください。

・「D1L」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[OPM OPn D1L](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_uem23hj7u9xp)をご参照ください。

・「D2R」では、SLに達成してからの減衰率を設定します。
・詳細は、[OPM OPn D2R](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_upvhe4w2wcz3)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[OPM OPn RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_oczo64pngw00)をご参照ください。

・「TL」では、最大出力量を設定します。
・詳細は、[OPM OPn TL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_kasb509x79h2)をご参照ください。

・「KS」では、キーが高くなるほど音に変化をつける割合を指定します。
・詳細は、[OPM OPn KS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_vwn8e9we3nfq)をご参照ください。
LFOカテゴリ
・「PM-EN」をONにすると、ピッチ変調をかけられます。
・詳細は、[OPM OPn PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_gkahwxkjbr16)をご参照ください。

・「PMS」では、ピッチ変調の周期を指定します。
・詳細は、[OPM OPn PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_llu5tpvpvr7b)をご参照ください。

・「AM-EN」をONにすると、振幅変調をかけられます。
・詳細は、[OPM OPn AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_8zwsqp679aie)をご参照ください。

・「AMS」では、振幅変調の周期を指定します。
・詳細は、[OPM OPn AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_vwsrkhsh3g5h)をご参照ください。
FIXカテゴリ
・「FIX」をONにすると、効果音モード(固定周波数出力)ができます。
・詳細は、[OPM OPn FIX](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_tc96j5paesnf)をご参照ください。

・「FFREQ」では、効果音モードでの周波数を指定できます。
・「Freq → 0Hz」ボタンをクリックすると、FFREQの値を0.0にできます。
・「Freq → 4400Hz」ボタンをクリックすると、FFREQの値を440.0にできます。
・詳細は、[OPM OPn FREQ](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_nb92b51dkn4r)をご参照ください。
MASKカテゴリ
・「MASK」チェックをONにすると、このオペレータの出力がマスクされます
　(値が0.0になります)。
・詳細は、[OPM OPn MASK](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_kamvb4s2c1u9)をご参照ください。
MMLカテゴリ
・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
・詳細は、[MML仕様](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2805%29-OPM/_edit#_ot86vngrx5ow)をご参照ください。