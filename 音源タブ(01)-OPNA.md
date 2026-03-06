# 音源タブ(01) OPNA


・このタブは、PC-9801シリーズの「PC-9801-86」や、PC-8801シリーズの「サウンドボードII」、セガ・メガドライブ(OPN2)などでおなじみ、「YM2608」のFM音源部分をシミュレート＋拡張させたものです。
・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_ncliwuepd49o)」の「[OPNA](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_bfzr684nnst0)」をご参照ください。
 
メイングループ
 

・ビットクラッシャー、アルゴリズム、フィードバック、LFOを設定できます。
・OPNA実機と違い、ここでAMとPMを指定します。
・フィードバックは「FB0」と「FB2」に分かれており、好きなアルゴリズムでそれぞれのフィードバックを掛けることができます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[OPNA Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_7hg9kr5ss3j5)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[OPNA Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_ko7zzlr4jp4x)をご参照ください。
ALGORITHM/FEEDBACKカテゴリ
※実機とは違い、どのアルゴリズムでもOP0/OP2にフィードバックを掛けることができます。

・「ALG」では、アルゴリズムを選択できます。
・詳細は、[OPNA Algorithm](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_h0uhjce6lsvi)をご参照ください。

・「FB0」では、OP0に掛けるフィードバックを選択できます。
・詳細は、[OPNA Feedback0](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_aevg00nvn1bw)をご参照ください。

・「FB2」では、OP2に掛けるフィードバックを選択できます。
・詳細は、[OPNA Feedback2](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_ah5v942y17np)をご参照ください。
 
LFOカテゴリ
※実機とは違い、LFOは全体とオペレータ単位でそれぞれ独自に係数を設定できます。

・「L.FREQ」では、LFOの速度を設定できます。
・詳細は、[OPNA LFO Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_zf9xocme2vjt)をご参照ください。

・「L.PM-EN」では、ピッチ変調が掛かります。
・詳細は、[OPNA LFO PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_xgn6p9a3gaib)をご参照ください。

・「L.PMS」では、ピッチ変調周期を選択できます。
・詳細は、[OPNA LFO PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_zan6qsbqztwn)をご参照ください。

・「L.AN-EN」では、振幅変調が掛かります。
・詳細は、[OPNA LFO AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_5ezefftfwfu2)をご参照ください。

・「L.AMS」では、振幅変調周期を選択できます。
・詳細は、[OPNA LFO AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_sr32ga56lsqk)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_7dftpd5oura5)をご参照ください。

 
オペレーターグループ
 

・ここでは、オペレーター単位で係数を指定できます。
 
PARMETERSカテゴリ
・「MUL」では、オペレータへの増幅倍率を指定します。
・詳細は、[OPNA OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_c52e6slqa68u)をご参照ください。

・「DT」では、出力する周波数をずらす割合を指定します。
・詳細は、[OPNA OPn DT](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_sv2yh0pyw4sc)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を設定します。
・詳細は、[OPNA OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_c52e6slqa68u)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を設定します。
・詳細は、[OPNA OPn DR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_af5zepzdip3g)をご参照ください。

・「SR」では、SLに達成してからの減衰率を設定します。
・詳細は、[OPNA OPn SR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_berab62vrr74)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[OPNA OPn SL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_vyrh5bp1fvb1)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[OPNA OPn RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_jsjuzvr3xala)をご参照ください。

・「TL」では、最大出力量を設定します。
・詳細は、[OPNA OPn TL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_zuabfprw1t7)をご参照ください。

・「KS」では、キーが高くなるほど音に変化をつける割合を指定します。
・詳細は、[OPNA OPn KS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_jhpdap85yp1r)をご参照ください。
SHAPEカテゴリ
・「SENV」では、エンベロープに掛ける波形を指定します。
・詳細は、[OPNA OPn SE](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_a1sd08w11u6b)をご参照ください。

・「SEFREQ」では波形を流す速さを指定します。
・詳細は、[OPNA OPn SSG Env Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_29iva9qcxzzt)をご参照ください。
 
LFOカテゴリ
※実機とは違い、振幅変調の速さはオペレータ毎に掛けられます。
※実機とは違い、オペレータ単位でのピッチ変調が掛けられます。

・「PM-EN」をONにすると、ピッチ変調が掛かります。
・詳細は、[OPNA OPn PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_s4b3ghr4kj23)をご参照ください。

・「PMS」では、ピッチ変調の周期を指定します。
・詳細は、[OPNA OPn PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_si1vq8sb1zfy)をご参照ください。

・「AM-EN」をONにすると、振幅変調が掛かります。
・詳細は、[OPNA OPn AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_pquhh646kpt1)をご参照ください。

・「AMS」では、振幅変調の周期を指定します。
・詳細は、[OPNA OPn AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_jnjtfmo56dpf)をご参照ください。
FIXカテゴリ
・「FIX」をONにすると、効果音モード(固定周波数出力)ができます。
・詳細は、[OPNA OPn FIX](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_xfnwn456hfmj)をご参照ください。

・「FFREQ」では、効果音モードでの周波数を指定できます。
・「Freq → 0Hz」ボタンをクリックすると、FFREQの値を0.0にできます。
・「Freq → 4400Hz」ボタンをクリックすると、FFREQの値を440.0にできます。
・詳細は、[OPNA OPn FREQ](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_rvglcvr5u747)をご参照ください。
MASKカテゴリ
・「MASK」チェックをONにすると、このオペレータの出力がマスクされます
　(値が0.0になります)。
・詳細は、[OPNA OPn MASK](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_tp5sy21dcrt)をご参照ください。
MMLカテゴリ
・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
・詳細は、[MML仕様](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2801%29-OPNA/_edit#_ot86vngrx5ow)をご参照ください。