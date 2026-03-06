・このタブでは、既存の音源のFM音源部分をマッシュアップした、独自のFM音源規格「OPZX3」をもとに実装しています。

・OPZX3のOPは「YM2414」(OPZ)基準です。

・アルゴリズムは「YMF271-F」(OPX)基準です。
　・4OPだけにとどまらず、2OPや3OPを使用したアルゴリズムを選択できます。

・プリセット波形はYMU762(MA-3)基準です。
　・実際は、YMU762の波形がそのまま採用されているYMF825(SD-1)の波形をシミュレートしたものです。

・波形は、プリセットだけではなく音声ファイルを利用できます。
　・YMF271-F(OPX)の外部メモリによるPCMデータ波形機能に則ったものです。

・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。

・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_ncliwuepd49o)」の「[OPZX3](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_9wzueabv7hn7)」をご参照ください
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[OPZX3 Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_9ikjaf5bvxh5)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[OPZX3 Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_iumf6vkj7q4w)をご参照ください。
ALGORITHM/FEEDBACKカテゴリ
・「ALG」では、アルゴリズムを選択できます。
・詳細は、[OPZX3 Algorithm](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_dkbwk3j7jle)をご参照ください。

・「FB0」では、OP0に掛けるフィードバックを選択できます。
・詳細は、[OPZX3 Feedback0](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_6phsx4g849qe)をご参照ください。
 
LFOカテゴリ
・「L.FREQ」では、LFOの速度を設定できます。
・詳細は、[OPZX3 LFO Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_52u3y9fq2qm)をご参照ください。

・「L.PM-EN」では、ピッチ変調が掛かります。
・詳細は、[OPZX3 LFO PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_hxo71kog43nx)をご参照ください。

・「L.PMS」では、ピッチ変調周期を選択できます。
・詳細は、[OPZX3 LFO PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_du9falrcdqyk)をご参照ください。

・「L.PMD」では、ピッチ変調量を設定できます。
・詳細は、[OPZX3 LFO PMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_skipcvrvz2qc)をご参照ください。

・「L.AM-EN」では、振幅変調が掛かります。
・詳細は、[OPZX3 LFO AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_iwdvzqxan89c)をご参照ください。

・「L.AMS」では、振幅変調周期を選択できます。
・詳細は、[OPZX3 LFO AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_iaay6h4guku4)をご参照ください。

・「L.AMD」では、振幅変調量を設定できます。
・詳細は、[OPZX3 LFO AMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_m55puu75mj5j)をご参照ください。

MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_7dftpd5oura5)をご参照ください。


 
オペレーターグループ

 

・ここでは、オペレーター単位で係数を指定できます。
 
PARMETERSカテゴリ
・「MUL」では、オペレータへの増幅倍率を指定します。
・詳細は、[OPZX3 OPn MUL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_iyqkvuhpid1p)をご参照ください。

・「DT1」では、出力する周波数をずらす割合を指定します。
・詳細は、[OPZX3 OPn DT1](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_z3k43eux8rgd)をご参照ください。

・「DT2」では、出力する周波数を大きくずらす割合を指定します。
・詳細は、[OPZX3 OPn DT2](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_eqtas8p8461w)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[OPZX3 OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_899mqbbfr324)をご参照ください。

・「D1R」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[OPZX3 OPn D1R](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_xqfbup4zclcv)をご参照ください。

・「D1L」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[OPZX3 OPn D1L](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_gyrwzz6n1isg)をご参照ください。

・「D2R」では、SLに達成してからの減衰率を設定します。
・詳細は、[OPZX3 OPn D2R](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_cmrwosziet3w)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[OPZX3 OPn RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_kvnc2737pmsb)をご参照ください。

・「TL」では、最大出力量を設定します。
・詳細は、[OPZX3 OPn TL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_gyik33egjfq0)をご参照ください。

・「KS」では、キーが高くなるほど音に変化をつける割合を指定します。
・詳細は、[OPZX3 OPn KS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_4ix7b2s464uj)をご参照ください。
 
SHAPEカテゴリ
・「WS」では、音色の波形を指定します。
・「29: PCM(Audio) File」を選択すると、音声ファイルを波形として使います。
・詳細は、[OPZX3 OPn WS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_scqvzb570tnr)をご参照ください。

・「PCM」ボタンをクリックすると、波形として使用する音声ファイルを選択できます。
・「WS」で鳴らす周期はキーを押したときの周波数、「FIX」のチェックを入れたときは「FFREQ」値に影響します。。
・そのため、PCMファイルを鳴らす時には、なるべく「FIX」のチェックを入れて、「FFREQ」の値を1.0にしてください。すると、通常の音声ファイルの速さで再生されます。

・「PCM」の隣のテキストボックスには、割り当てられた音声ファイル名が入ります。
・未選択の時やアンロードされた時は、「(Empty)」と表示されます。

・「X」ボタンをクリックすると、音声ファイルの割り当てを解除します。
・読み込まれた音声ファイルの内容は消去されます(アンロードします)。
・実際の音声ファイルは削除されません。
LFOカテゴリ
・「PM-EN」をONにすると、ピッチ変調をかけられます。
・詳細は、[OPZX3 OPn PM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_v28fp0arripv)をご参照ください。

・「PMS」では、ピッチ変調の周期を指定します。
・詳細は、[OPZX3 OPn PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_7bamlc6bf0zl)をご参照ください。

・「AM-EN」をONにすると、振幅変調をかけられます。
・詳細は、[OPZX3 OPn AM-EN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_7bo4bemla9in)をご参照ください。

・「AMS」では、振幅変調の周期を指定します。
・詳細は、[OPZX3 OPn AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_u2pj3qg63erg)をご参照ください。
FIXカテゴリ
・「FIX」をONにすると、効果音モード(固定周波数出力)ができます。
・詳細は、[OPZX3 OPn FIX](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_ciettir5f1j)をご参照ください。

・「FFREQ」では、効果音モードでの周波数を指定できます。
・「Freq → 0Hz」ボタンをクリックすると、FFREQの値を0.0にできます。
・「Freq → 0.5Hz」ボタンをクリックすると、FFREQの値を0.5にできます。
・「Freq → 1Hz」ボタンをクリックすると、FFREQの値を1.0にできます。
・「Freq → 2Hz」ボタンをクリックすると、FFREQの値を2.0にできます。
・「Freq → 4400Hz」ボタンをクリックすると、FFREQの値を440.0にできます。
・詳細は、[OPZX3 OPn FREQ](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_mrf1oek4m39)をご参照ください。
MASKカテゴリ
・「MASK」チェックをONにすると、このオペレータの出力がマスクされます
　(値が0.0になります)。
・詳細は、[OPZX3 OPn MASK](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_w1umggamh18u)をご参照ください。
MMLカテゴリ
・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
・詳細は、[MML仕様](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2806%29-OPZX3/_edit#_ot86vngrx5ow)をご参照ください。