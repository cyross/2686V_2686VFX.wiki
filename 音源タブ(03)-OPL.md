・このタブは、MSXのFM-PACの「YM2413」やMSX-Audioの「Y8950」、KONAMIの「VRC-7」などでおなじみ、「OPL」系音源のFM音源部分をシミュレート＋拡張したものです。
・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_ncliwuepd49o)」の「[OPL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_jduxiveizz73)」をご参照ください。
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[OPL Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_u3mofknset8n)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[OPL Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_85t1xa7rnli8)をご参照ください。
ALGORITHM/FEEDBACKカテゴリ
・「ALG」では、アルゴリズムを選択できます。
・詳細は、[OPL Algorithm](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_n426a7qqcjtv)をご参照ください。

・「FB0」では、OP0に掛けるフィードバックを選択できます。
・詳細は、[OPL Feedback0](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_t8ow73trmc11)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_7dftpd5oura5)をご参照ください。

 
オペレーターグループ
 

・ここでは、オペレーター単位で係数を指定できます。
 
PARMETERSカテゴリ
・「MUL」では、オペレータへの増幅倍率を指定します。
・詳細は、[OPL OPn MUL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_xyaw6nyd5cne)をご参照ください。

・「DT」では、出力する周波数をずらす割合を指定します。
・詳細は、[OPL OPn DT](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_jzm72ptd5hd7)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[OPL OPn AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_x5fivkuki6c3)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[OPL OPn DR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_lw16hga4jcen)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[OPL OPn SL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_wascy6bw9jkr)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[OPL OPn RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_3dwrww9mwkbx)をご参照ください。

・「TL」では、最大出力量を設定します。
・詳細は、[OPL OPn TL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_nw0ks7nspfzc)をご参照ください。

・「EGTYPE」をONにすると、キーを押したときにRRと同じ割合で減衰します。
・詳細は、[OPL OPn EG_TYP](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_5ais7sbqnczj)をご参照ください。

・「KSR」をONにすると、キーが高くなるほど音に変化をつけます。
・詳細は、[OPL OPn KSR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_wpa7pdcwd671)をご参照ください。

・「KSL」では、キーが高くなるほど音に変化をつける割合を指定します。
　・詳細は、[OPL OPn KSL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_6tba7zfs7ytp)をご参照ください。
 
SHAPEカテゴリ
・「EG」では、音色の波形を指定します。
・詳細は、[OPL OPn EG](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_tolg69wa3hzk)をご参照ください。
LFOカテゴリ
・「AM」をONにすると、オペレータの波形に振幅変調(LFO)が掛かります。
・詳細は、[OPL OPn AM](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_g1obbuq08tad)をご参照ください。

・「AMS」では、ピッチ変調の周期を指定します。
・詳細は、[OPL OPn AMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_9vexksxhe184)をご参照ください。

・「AMD」では、ピッチ変調量を指定します。
・詳細は、[OPL OPn AMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_79bxffouuanl)をご参照ください。

・「PM」をONにすると、オペレータへのピッチ変調(LFO)が掛かります。
・詳細は、[OPL OPn VIB](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_r98on0i6kko2)をご参照ください。

・「PMS」では、ピッチ変調の周期を指定します。
・詳細は、[OPL OPn PMS](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_pbqpiwg7530a)をご参照ください。

・「PMD」では、ピッチ変調量を指定します。
・詳細は、[OPL OPn PMD](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_6h2ck82prtgg)をご参照ください。
MASKカテゴリ
・「MASK」チェックをONにすると、このオペレータの出力がマスクされます
　(値が0.0になります)。
・詳細は、[OPL OPn MASK](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_gnn8b7iq1qyi)をご参照ください。
MMLカテゴリ
・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
・詳細は、[MML仕様](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2803%29-OPL/_edit#_ot86vngrx5ow)をご参照ください。