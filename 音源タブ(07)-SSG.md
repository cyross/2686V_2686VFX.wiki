・このタブは、YM2303やYM2608のSSG部分や、ファミコンなどで使われたPSGをシミュレート＋拡張したものです。
・各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。
　・SETTINGタブでON/OFFを切り替えられます。
・係数の詳細は、「[パラメータと解説](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_ncliwuepd49o)」の「[SSG](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_gqz8esm0sysy)」をご参照ください
 
メイングループ

 

・ここでは、音源全体に関わる係数を設定できます。
QUALITYカテゴリ
※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。
・詳細は、[SSG Bit Depth](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_vv19jic0vz8p)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。
・詳細は、[SSG Rate](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_ii7zt83j6hx7)をご参照ください。
ADSRカテゴリ
・「Bypass ADSR」では、ADSRエンベロープの効果をバイパスします。
・詳細は、[SSG ADSR Bypass](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_sw0ne21viq3e)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。
・詳細は、[SSG AR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_z1jjx390neu4)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。
・詳細は、[SSG DR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_sora9jjpzw4t)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。
・詳細は、[SSG SL](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_bht0l0jp8mga)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。
・詳細は、[SSG RR](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_pa3v3vspenwt)をご参照ください。
 
MASTER VOLUMEカテゴリ
・全音源共通の音量を設定します。
・-60dB から 6dB まで設定します。
・詳細は、[マスターボリューム](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_7dftpd5oura5)をご参照ください。
 
ボイスグループ

 

・ここでは、出力音に関わる係数を設定できます。
SHAPEカテゴリ
・「Form」では、出力する波形を選択できます。
・詳細は、[SSG Waveform](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_y49yevo1lq35)をご参照ください。
TONEカテゴリ
・「Tone」では矩形波・三角波・鋸波の音量を設定できます。
・詳細は、[SSG Tone](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_4dufrut25ldm)をご参照ください。
NOISEカテゴリ
・「Noise」では、ノイズの音量を設定できます。
・詳細は、[SSG Noise](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_liv2ye9fpsei)をご参照ください。

・「Freq」では、ノイズの周波数を設定できます。
・詳細は、[SSG Noise Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_5wzcr7uuimuc)をご参照ください。

・「Noise On Note」をONにすると、「Freq」をベースに、キーを押したときの高さの割合でノイズの周波数を変化させられます。
・詳細は、[SSG Noise On Note](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_l32gucnqjoc9)をご参照ください。
MIXカテゴリ
・「Mix」では、矩形波・三角波・鋸波とノイズの出力割合を変えられます。
・0.0ですべて矩形波・三角波・鋸波となり、1.0ですべてノイズとなります。
・「Tone」ボタンをクリックすると、Mixが0.0になります。
・「Mix」ボタンをクリックすると、Mixが0.5になります。
・「Noise」ボタンをクリックすると、Mixが1.0になります。
・詳細は、[SSG Tone/Noise Mix](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_6rq47ac9dtue)をご参照ください。
デューティ比グループ(1)

 

・ここでは、矩形波のデューティ比に関わる係数を設定できます。
・「Model」欄で 0 が選択されているときの表示です。
・詳細は、[SSG Duty Mode](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_4uwkpzmy95jv)をご参照ください。
PARMETERSカテゴリ
・「Preset」では、デューティ比を選択できます。
・詳細は、[SSG Duty Preset](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_mrqyjn9un7dm)をご参照ください。

INVERTカテゴリ
・「Invert Phrase」をONにすると位相が逆転します。
・デューティ比が「1:3(25%)」のとき、「Invert Phrase」がONだとデューティ比は75%になります。
・詳細は、[SSG Duty Invert](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_buupjzws7bv0)をご参照ください。
 
デューティ比グループ(2)

 

・ここでは、矩形波のデューティ比に関わる係数を設定できます。
・「Model」欄で 1 が選択されているときの表示です。
・詳細は、[SSG Duty Mode](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_4uwkpzmy95jv)をご参照ください。
PARMETERSカテゴリ
・「Ratio」で、デューティ比を指定します。
・単位は％です。
・詳細は、[SSG Duty Var](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_qcf6s77qthsz)をご参照ください。
INVERTカテゴリ
・「Invert Phrase」をONにすると位相が逆転します。
・デューティ比が0.25のとき、「Invert Phrase」がONだとデューティ比は0.75になります。
・詳細は、[SSG Duty Invert](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_buupjzws7bv0)をご参照ください。
 
三角波グループ(1)

 

・ここでは、三角波に関わる係数を設定できます。
・「Key Track」のチェックがONの時の表示です。
・詳細は、[SSG Triangle Key Track](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_55g11rh4hhza)をご参照ください。
PARMETERSカテゴリ
(省略)
PEAKカテゴリ
・「Peak」は、周期中のピークの位置を設定できます。
・この値が0.0か1.0の時は鋸波になります。
・詳細は、[SSG Triangle Peak](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_52auzva8aate)をご参照ください。
三角波グループ(2)

 

・ここでは、三角波に関わる係数を設定できます。
・「Key Track」のチェックがOFFの時の表示です。
・詳細は、[SSG Triangle Key Track](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_55g11rh4hhza)をご参照ください。
PARMETERSカテゴリ
・「Freq」では三角波の周期を設定できます。
・詳細は、[SSG Tri Manual Freq](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_2zmvr3qgnnht)をご参照ください。
PEAKカテゴリ
・「Peak」は、周期中のピークの位置を設定できます。
・この値が0.0か1.0の時は鋸波になります。
・詳細は、[SSG Triangle Peak](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_52auzva8aate)をご参照ください。
ハードウェアエンベロープグループ

 

・波形に変調を掛けられます。
PARMETERSカテゴリ
・「Enable HW Env」をONにすると、波形への変調が効くようになります。
・詳細は、[SSG HW Env Enable](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_v5zlyrkbbusg)をご参照ください。

・「Shape」で波形を選べます。
・詳細は、[SSG Env Shape](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_t7eifhi6kyo7)をご参照ください。

・「Period」では、波形の周期を設定できます。
・値が大きくなるほど周期が短くなります。
・詳細は、[SSG Env Period](https://github.com/cyross/2686V_2686VFX/wiki/%E9%9F%B3%E6%BA%90%E3%82%BF%E3%83%96%2807%29-SSG/_edit#_uw2r66nk40ak)をご参照ください。