・このタブは、PC-9801シリーズの「PC-9801-26」などでおなじみ、「YM2203」のFM音源部分をシミュレート＋拡張したものです。
・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_ncliwuepd49o)」の「[OPN](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_nidgii9hazap)」をご参照ください。
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を選択します。
・詳細は、[OPN Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_uc04ploq4a5t)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを選択します。
・詳細は、[OPN Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_jq9dwgshjmp6)をご参照ください。
ALGORITHM/FEEDBACKカテゴリ
※実機とは違い、どのアルゴリズムでもOP0/OP2にフィードバックを掛けることができます。

・「ALG」では、アルゴリズムを選択します。
・詳細は、[OPN Algorithm](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_5jwfpc8g1fne)をご参照ください。

・「FB0」では、OP0に掛けるフィードバックを選択します。
・詳細は、[OPN Feedback0](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_o4lf3lp8atiz)をご参照ください。

・「FB2」では、OP2に掛けるフィードバックを選択します。
・詳細は、[OPN Feedback2](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_nqf6fet0609m)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_7dftpd5oura5)をご参照ください。
 
オペレーターグループ

 

・ここでは、オペレーター単位で係数を指定できます。
 
PARMETERSカテゴリ
・「MUL」では、オペレータへの増幅倍率を選択します。
・詳細は、[OPN OPn MUL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_wru80dxl1y21)をご参照ください。

・「DT」では、出力する周波数をずらす割合を選択します。
・詳細は、[OPN OPn DT](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_crw5lgowq39g)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[OPN OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_72q725wh9jky)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[OPN OPn DR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_lzfu654jb4cu)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[OPN OPn SL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_uoxf1gz8di6u)をご参照ください。

・「SR」では、SLに達成してからの減衰率を設定します。
・詳細は、[OPN OPn SR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_hi6azhb70lr8)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[OPN OPn RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_bgn97ius0jh3)をご参照ください。

・「TL」では、最大出力量を設定します。
・詳細は、[OPN OPn TL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_1zyeqxey6rso)をご参照ください。

・「KS」では、キーが高くなるほど音に変化をつける割合を選択します。
・詳細は、[OPN OPn KS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_vp4eldyd4pvz)をご参照ください。
 
FIXカテゴリ
・「FIX」をONにすると、効果音モード(固定周波数出力)になります。
・詳細は、[OPN OPn FIX](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_v72zcppzj574)をご参照ください。

・「FFREQ」では、効果音モードでの周波数を指定します。
・「Freq → 0Hz」ボタンをクリックすると、FFREQの値が0.0になります。
・「Freq → 4400Hz」ボタンをクリックすると、FFREQの値が440.0になります。
・詳細は、[OPN OPn FREQ](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_vrgi0wftmev7)をご参照ください。
MASKカテゴリ
・「MASK」チェックをONにすると、このオペレータの出力がマスクされます。
　(値が0.0になります)。
・詳細は、[OPN OPn MASK](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_1stwp6y4ya1u)をご参照ください。
MMLカテゴリ
・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
・詳細は、[MML仕様](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2802%29-OPN/_edit#_ot86vngrx5ow)をご参照ください。