・このタブは、YM2303やYM2608の**SSG部分**や、ファミコンなどで使われた**PSG**をシミュレート＋拡張したものです。  
・各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。  
　・SETTINGタブでON/OFFを切り替えられます。  
・係数の詳細は、「[パラメータと解説](#パラメータと解説)」の「[SSG](#ssg)」をご参照ください

## 

## メイングループ

![][image27]

・ここでは、音源全体に関わる係数を設定できます。

### QUALITYカテゴリ

※実機とは違い、ビット深度とサンプリングレートを設定できます。

・「BIT」では、内部で処理しているビット深度を指定します。  
・詳細は、[SSG Bit Depth](#ssg-bit-depth)をご参照ください。

・「RATE」では、内部で処理しているサンプリングレートを指定します。  
・詳細は、[SSG Rate](#ssg-rate)をご参照ください。

### ADSRカテゴリ

・「Bypass ADSR」では、ADSRエンベロープの効果をバイパスします。  
・詳細は、[SSG ADSR Bypass](#ssg-adsr-bypass)をご参照ください。

・「AR」では、キーを押して最大音量に達するまでの時間を指定します。  
・詳細は、[SSG AR](#ssg-ar)をご参照ください。

・「DR」では、最大音量に達してからSLに到達するまでの時間を指定します。  
・詳細は、[SSG DR](#ssg-dr)をご参照ください。

・「SL」では、キーを離すまで鳴らし続ける音量の割合を指定します。  
・詳細は、[SSG SL](#ssg-sl)をご参照ください。

・「RR」では、キーを離してから音が消えるまでの時間を指定します。  
・詳細は、[SSG RR](#ssg-rr)をご参照ください。

### 

### MASTER VOLUMEカテゴリ

・全音源共通の音量を設定します。  
・-60dB から 6dB まで設定します。  
・詳細は、[マスターボリューム](#マスターボリューム)をご参照ください。

## 

## ボイスグループ

![][image28]

・ここでは、出力音に関わる係数を設定できます。

### SHAPEカテゴリ

・「Form」では、出力する波形を選択できます。  
・詳細は、[SSG Waveform](#ssg-waveform)をご参照ください。

### TONEカテゴリ

・「Tone」では矩形波・三角波・鋸波の音量を設定できます。  
・詳細は、[SSG Tone](#ssg-tone)をご参照ください。

### NOISEカテゴリ

・「Noise」では、ノイズの音量を設定できます。  
・詳細は、[SSG Noise](#ssg-noise)をご参照ください。

・「Freq」では、ノイズの周波数を設定できます。  
・詳細は、[SSG Noise Freq](#ssg-noise-freq)をご参照ください。

・「Noise On Note」をONにすると、「Freq」をベースに、キーを押したときの高さの割合でノイズの周波数を変化させられます。  
・詳細は、[SSG Noise On Note](#ssg-noise-on-note)をご参照ください。

### MIXカテゴリ

・「Mix」では、矩形波・三角波・鋸波とノイズの出力割合を変えられます。  
・0.0ですべて矩形波・三角波・鋸波となり、1.0ですべてノイズとなります。  
・「Tone」ボタンをクリックすると、Mixが0.0になります。  
・「Mix」ボタンをクリックすると、Mixが0.5になります。  
・「Noise」ボタンをクリックすると、Mixが1.0になります。  
・詳細は、[SSG Tone/Noise Mix](#ssg-tone/noise-mix)をご参照ください。

## デューティ比グループ(1)

![][image29]

・ここでは、矩形波のデューティ比に関わる係数を設定できます。  
・「Model」欄で **0** が選択されているときの表示です。  
・詳細は、[SSG Duty Mode](#ssg-duty-mode)をご参照ください。

### PARMETERSカテゴリ

・「Preset」では、デューティ比を選択できます。  
・詳細は、[SSG Duty Preset](#ssg-duty-preset)をご参照ください。

### INVERTカテゴリ

・「Invert Phrase」をONにすると位相が逆転します。  
・デューティ比が「1:3(25%)」のとき、「Invert Phrase」がONだとデューティ比は75%になります。  
・詳細は、[SSG Duty Invert](#ssg-duty-invert)をご参照ください。

## 

## デューティ比グループ(2)

![][image30]

・ここでは、矩形波のデューティ比に関わる係数を設定できます。  
・「Model」欄で **1** が選択されているときの表示です。  
・詳細は、[SSG Duty Mode](#ssg-duty-mode)をご参照ください。

### PARMETERSカテゴリ

・「Ratio」で、デューティ比を指定します。  
・単位は**％**です。  
・詳細は、[SSG Duty Var](#ssg-duty-var)をご参照ください。

### INVERTカテゴリ

・「Invert Phrase」をONにすると位相が逆転します。  
・デューティ比が0.25のとき、「Invert Phrase」がONだとデューティ比は0.75になります。  
・詳細は、[SSG Duty Invert](#ssg-duty-invert)をご参照ください。

## 

## 三角波グループ(1)

![][image31]

・ここでは、三角波に関わる係数を設定できます。  
・「Key Track」のチェックが**ON**の時の表示です。  
・詳細は、[SSG Triangle Key Track](#ssg-triangle-key-track)をご参照ください。

### PARMETERSカテゴリ

(省略)

### PEAKカテゴリ

・「Peak」は、周期中のピークの位置を設定できます。  
・この値が0.0か1.0の時は鋸波になります。  
・詳細は、[SSG Triangle Peak](#ssg-triangle-peak)をご参照ください。

## 三角波グループ(2)

![][image32]

・ここでは、三角波に関わる係数を設定できます。  
・「Key Track」のチェックが**OFF**の時の表示です。  
・詳細は、[SSG Triangle Key Track](#ssg-triangle-key-track)をご参照ください。

### PARMETERSカテゴリ

・「Freq」では三角波の周期を設定できます。  
・詳細は、[SSG Tri Manual Freq](#ssg-tri-manual-freq)をご参照ください。

### PEAKカテゴリ

・「Peak」は、周期中のピークの位置を設定できます。  
・この値が0.0か1.0の時は鋸波になります。  
・詳細は、[SSG Triangle Peak](#ssg-triangle-peak)をご参照ください。

## ハードウェアエンベロープグループ

![][image33]

・波形に変調を掛けられます。

### PARMETERSカテゴリ

・「Enable HW Env」をONにすると、波形への変調が効くようになります。  
・詳細は、[SSG HW Env Enable](#ssg-hw-env-enable)をご参照ください。

・「Shape」で波形を選べます。  
・詳細は、[SSG Env Shape](#ssg-env-shape)をご参照ください。

・「Period」では、波形の周期を設定できます。  
・値が大きくなるほど周期が**短く**なります。  
・詳細は、[SSG Env Period](#ssg-env-period)をご参照ください。
