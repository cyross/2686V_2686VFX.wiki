・このタブは、ファミコンディスクシステムやゲームボーイ、KONAMI VRC VIなどで使われた波形メモリをシミュレート＋拡張したものです。
・各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_ncliwuepd49o)」の「[WAVETABLE](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_vmghtm4i07tb)」をご参照ください。
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[WT Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_96vzn1f8b3gk)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[WT Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_k177bp3st1vi)をご参照ください。
PARAMETERSカテゴリ
・「Level」では、波形メモリの音量を設定できます。
・詳細は、[WT Level](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_i69xkpemislg)をご参照ください。

・「Form」では、プリセットの波形を選択できます。
・「8: Custom(Draw)」では、波形メモリの内容をカスタムできます(カスタム波形メモリ)。
・詳細は、[WT Waveform](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_sfmiuir3ktmo)をご参照ください。

・「Size」では、カスタムメモリ波形のサンプル数を選択できます。
・どれを選んでも周期は同じです。
・詳細は、[WT Sample Size](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_g2xfk2ine2ph)をご参照ください。
 
MODULATIONカテゴリ
・「Mod」をONにすると、波形メモリへの変調が効くようになります。
・詳細は、[WT Mod Enable](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_imter4na21zc)をご参照ください。

・「Depth」では、変調大きさを指定できます。
・詳細は、[WT Mod Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_ynmlvnejqx0h)をご参照ください。

・「Speed」では、変調の速さを指定できます。
・詳細は、[WT Mod Speed](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_ytyog4vu3rpz)をご参照ください。
ADSRカテゴリ
・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[WT AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_6mom6jwv1kwu)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[WT DR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_gz4e9ap059x8)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[WT SL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_9sr6r2mstuz1)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[WT RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_jcq5k67s3t3)をご参照ください。
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_7dftpd5oura5)をご参照ください。
 
カスタム波形グループ

 
(32サンプルの場合)

 
(64サンプルの場合)

・カスタム波形では、各スライダーをホバーすると、設定できる値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。

・各スライダーにはそれぞれの数値を指定の値に設定できるボタンが5種類あります。
　・赤：値を1.0にします
　・黄：値を0.5にします
　・緑：値を0.0にします
　・シアン：値を-0.5にします
　・青：値を-1.0にします

・画面下部には、すべてのスライダーの値を一斉に変えることができるボタンが3種類
　あります。
　・緑：すべて0.0にします
　・赤：すべて1.0にします
　・青：すべて-1.0にします

・32サンプルの詳細は[WT Custom32 n](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_3aagxvgz6qlh)をご参照ください。
・64サンプルの詳細は[WT Custom64 n](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2808%29-WAVETABLE/_edit#_5ok8peoy2kdy)をご参照ください。