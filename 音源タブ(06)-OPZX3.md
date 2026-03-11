![alt](images/tabs/2686V_OPZX3.png)

・このタブでは、既存の音源のFM音源部分をマッシュアップした、独自のFM音源規格「**OPZX3**」をもとに実装しています。

・OPZX3のOPは「YM2414」(OPZ)基準です。

・アルゴリズムは「YMF271-F」(OPX)基準です。  
　・4OPだけにとどまらず、2OPや3OPを使用したアルゴリズムを選択できます。

・プリセット波形と一部のアルゴリズムはYMU762(MA-3)基準です。  
　・実際は、YMU762の波形がそのまま採用されているYMF825(SD-1)の波形をシミュレートしたものです。
　・さらに、オリジナルの波形を多数追加いたしました。

・波形は、プリセットだけではなく音声ファイルを利用できます。  
　・YMF271-F(OPX)の外部メモリによるPCMデータ波形機能に則ったものです。

・一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。  
　・SETTINGタブでON/OFFを切り替えられます。

# メイングループ

![alt](images/tabs/2686V_OPZX3_main.png)

・ここでは、音源全体に関わる係数を設定できます。

## QUALITYカテゴリ

### BIT

内部で処理しているビット深度を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_BIT |
| :---: | :---: |
| 値の範囲 | **1 ～ 5** |
| 初期値 | **5** |

・内部ビット深度  
・選択できる値は以下

| 2686V値 | 内部ビット深度 | 2686V値 | 内部ビット深度 |
| :---: | :---: | :---: | :---: |
| 1 | 4bit(16 steps) | 4 | 8bit(256 steps) |
| 2 | 5bit(32 steps) | 5 | Raw |
| 3 | 6bit(64 steps) |  |  |

### RATE

内部で処理しているサンプリングレートを指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_RATE |
| :---: | :---: |
| 値の範囲 | **1 ～ 7** |
| 初期値 | **2**  |

・内部ビットレート  
・選択できる値は以下

| 2686V値 | 内部再生レート | 2686V値 | 内部再生レート |
| :---: | :---: | :---: | :---: |
| 1 | 96kHz | 5 | 22.5kHz |
| 2 | 55.5kHz | 6 | 16kHz |
| 3 | 48kHz | 7 | 8kHz |
| 4 | 44.1kHz |  |  |

### ALGORITHM/FEEDBACKカテゴリ

### ALG

アルゴリズムを選択できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_ALG |
| :---: | :---: |
| 値の範囲 | **0 ～ 27**  |
| 初期値 | **15** |

・アルゴリズム  
・選択できるアルゴリズムは以下を参照

| 2686V値 | アルゴリズム | コード |
| :---: | :---: | :---: |
| 0 | ![alt](images/alg/ALG_OPZX3_00.png) | OPX-00 |
| 1 | ![alt](images/alg/ALG_OPZX3_01.png) | OPX-01 |
| 2 | ![alt](images/alg/ALG_OPZX3_02.png) | OPX-02 |
| 3 | ![alt](images/alg/ALG_OPZX3_03.png) | OPX-03 |
| 4 | ![alt](images/alg/ALG_OPZX3_04.png) | OPX-04 |
| 5 | ![alt](images/alg/ALG_OPZX3_05.png) | OPX-05 |
| 6 | ![alt](images/alg/ALG_OPZX3_06.png) | OPX-06 |
| 7 | ![alt](images/alg/ALG_OPZX3_07.png) | OPX-07 |
| 8 | ![alt](images/alg/ALG_OPZX3_08.png) | OPX-08 |
| 9 | ![alt](images/alg/ALG_OPZX3_09.png) | OPX-09 |
| 10 | ![alt](images/alg/ALG_OPZX3_10.png) | OPX-10 |
| 11 | ![alt](images/alg/ALG_OPZX3_11.png) | OPX-11 |
| 12 | ![alt](images/alg/ALG_OPZX3_12.png) | OPX-12 |
| 13 | ![alt](images/alg/ALG_OPZX3_13.png) | OPX-13 |
| 14 | ![alt](images/alg/ALG_OPZX3_14.png) | OPX-14 |
| 15 | ![alt](images/alg/ALG_OPZX3_15.png) | OPX-15 |
| 16 | ![alt](images/alg/ALG_OPZX3_16.png) | OPX-16 |
| 17 | ![alt](images/alg/ALG_OPZX3_17.png) | OPX-17 |
| 18 | ![alt](images/alg/ALG_OPZX3_18.png) | OPX-18 |
| 19 | ![alt](images/alg/ALG_OPZX3_19.png) | OPX-19 |
| 20 | ![alt](images/alg/ALG_OPZX3_20.png) | OPX-20 |
| 21 | ![alt](images/alg/ALG_OPZX3_21.png) | OPX-21 |
| 22 | ![alt](images/alg/ALG_OPZX3_22.png) | OPX-22 |
| 23 | ![alt](images/alg/ALG_OPZX3_23.png) | OPX-23 |
| 24 | ![alt](images/alg/ALG_OPZX3_24.png) | OPX-24 |
| 25 | ![alt](images/alg/ALG_OPZX3_25.png) | OPX-25 |
| 26 | ![alt](images/alg/ALG_OPZX3_26.png) | OPX-26 |
| 27 | ![alt](images/alg/ALG_OPZX3_27.png) | OPX-27 |
| 28 | ![alt](images/alg/ALG_OPZX3_28.png) | MA3-0 |
| 29 | ![alt](images/alg/ALG_OPZX3_29.png) | MA3-1 |
| 30 | ![alt](images/alg/ALG_OPZX3_30.png) | MA3-2 |
| 31 | ![alt](images/alg/ALG_OPZX3_31.png) | MA3-3 |
| 32 | ![alt](images/alg/ALG_OPZX3_32.png) | MA3-4 |
| 33 | ![alt](images/alg/ALG_OPZX3_33.png) | MA3-5 |
| 34 | ![alt](images/alg/ALG_OPZX3_34.png) | MA3-6 |
| 35 | ![alt](images/alg/ALG_OPZX3_35.png) | MA3-7 |

**・※基本的には、アルゴリズムの構成にかかわらず、常時FB1/FB3の値が反映されます！**

### FB1/2

OP1に掛けるフィードバックを選択できます。  

・アルゴリズム(01/05/07/11/17/21/25)では、OP2 の出力が OP1 へフィードバックされます。

**詳細仕様**

| オートメーション名 | OPZX3\_FB1 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

・基本的にはOP1向けのフィードバック  
・アルゴリズムによっては、OP1-\>OP2の結果に対して、OP1へフィードバックが掛かる

### FB3

OP3に掛けるフィードバックを選択できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_FB3 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

・OP3向けのフィードバック  
・アルゴリズムによっては、FB3の値が無効になる

## LFOカテゴリ

### L.FREQ

LFOの速度を設定できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.1 ～200.0** |
| 初期値 | **5.0** |

・LFO周波数(Hz)

### L.PM-EN

ピッチ変調が掛かります。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・LFOで位相(ピッチ)変調をさせるフラグ  
・0.5～1でON、0～0.5でOFFになる

### L.PMS

ピッチ変調周期を選択できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_PMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **6** |

・LFO位相変調度制御  
・値と変化量の対応リストは以下

| 2686V値 | 変化量 | 備考 |
| :---: | ----- | ----- |
| 0 | ±0セント |  |
| 1 | ±5セント |  |
| 2 | ±10セント |  |
| 3 | ±20セント |  |
| 4 | ±50セント |  |
| 5 | ±100セント | 半音 |
| 6 | ±400セント | 長3度 |
| 7 | ±700セント | 完全5度 |

### L.PMD

ピッチ変調量を設定できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_PMD |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

・LFO位相変動深度

### L.AM-EN

振幅変調が掛かります。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・LFOでの振幅(音量)変化をさせるフラグ  
・0.5～1でON、0～0.5でOFFになる
### L.AMS

振幅変調周期を選択できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_AMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

・LFO振幅変調度制御

### L.AMD

振幅変調量を設定できます。  

**詳細仕様**

| オートメーション名 | OPZX3\_LFO\_AMD |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

・LFO振幅変動深度

## MASTER VOLUMEカテゴリ

### M.Vol

・全音源共通の音量を設定します。  
・-60dB から 6dB まで設定します。  

**詳細仕様**

| オートメーション名 | MASTER\_VOL |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **\-3.0** |

・全音源に掛かる音量  
・単位はdb

# オペレーターグループ

![alt](images/tabs/2686V_OPZX3_params.png)

・ここでは、オペレーター単位で係数を指定できます。

## PARMETERSカテゴリ

### MUL

オペレータへの増幅倍率を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

・エンベロープへの増幅倍率  
・与える値と倍率の表を以下に示す

| 2686V値 | レジスタ値 | 変化幅 |
| :---: | :---: | :---: |
| 0 | 0 | 0.5倍 |
| 1 | 1 | 1倍 |
| 2 | 2 | 2倍 |
| : | : | : |
| 14 | 14 | 14倍 |
| 15 | 15 | 15倍 |

### DT1

出力する周波数をずらす割合を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_DT |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

・エンベロープの周波数に揺らぎを与える振幅幅  
・エンベロープ周波数に指定の値を加える方式  
・与える値と変化幅の表を以下に示す

| 2686V値 | レジスタ値 | 変化幅 | 2686V値 | レジスタ値 | 変化幅 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | ±0%(変更なし) | 4 | 0 | ±0%(変更なし) |
| 1 | \-3 | \-0.45% | 5 | 1 | \+0.1% |
| 2 | \-2 | \-0.25% | 6 | 2 | \+0.25% |
| 3 | \-1 | \-0.1% | 7 | 3 | \+0.45% |

### DT2

出力する周波数を大きくずらす割合を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_DT2 |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

・DTに加えて、さらに揺らぎを与える振幅値

| 2686V値 | 変化幅 | 2686V値 | 変化幅 |
| :---: | :---: | :---: | :---: |
| 0 | x1.0(変更なし) | 2 | x1.58(780セント増幅) |
| 1 | x1.41(600セント増幅) | 3 | x1.78(950セント増幅) |

### AR

キーを押して最大音量に達するまでの時間を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_AR |
| :---: | :---: |
| 値の範囲 | **0.03 ～ 5.0** |
| 初期値 | **0.03** |

・エンベロープの立ち上がりの速さ  
・単位は秒  
・0.03が最速

### D1R

最大音量に達してからSLに到達するまでの時間を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_D1R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

・エンベロープがD1Lに達成するまでの速さ  
・単位は秒  
・0.0が最速

### D1L

キーを離すまで鳴らし続ける音量の割合を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_D1L |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

・エンベロープがD1R/RD1Rを経て、音量がサスティン状態になったときの大きさ  
・0.0がアタック時の音量と同じで、1.0だとほぼ無音になる

### D2R

SLに達成してからの減衰率を設定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_D2R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 10.0** |
| 初期値 | **0.0** |

・D1Lから減衰して0になるまでの速さ  
・単位は秒  
・0.0のときは変化なし(持続音)、10.0のときは最速  
・D2Rでの減衰中にキーリリースされた場合、その段階でRRによる減衰に入る

### RR

キーを離してから音が消えるまでの時間を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_RR |
| :---: | :---: |
| 値の範囲 | **0.03 ～ 5.0** |
| 初期値 | **0.03** |

・キーを離してからの、エンベロープの減衰の速さ  
・単位は秒  
・0.03が最速

### TL

最大出力量を設定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_TL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

・エンベロープ出力レベルの減衰量  
・0.0がエンベロープそのままで、1.0でほぼ無音

### KS

キーが高くなるほど音に変化をつける割合を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_KS |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

・音が高くなるほどエンベロープの変化速度を速める係数

| 2686V値 | 変化量 |
| :---: | :---: |
| 0 | OFF(1倍) |
| 1 | Weak(1.5倍) |
| 2 | Mid(3倍) |
| 3 | Strong(6倍) |

### SHAPEカテゴリ

### WS

音色の波形を指定します。  

・「29: PCM(Audio) File」を選択すると、音声ファイルを波形として使います。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_WS |
| :---: | :---: |
| 値の範囲 | **0 ～ 28** |
| 初期値 | **0** |

・オペレータで発生させる原波形を選択  
・選択できる波形は以下を参照

| 2686V値 | 変化量 | 波形図 | 備考 |
| :---: | :---: | :---: | :---: |
| 00 | Sine | ![](images/opzx3_ws/opzx3_ws_00.png) |  |
| 01 | Half Sine | ![](images/opzx3_ws/opzx3_ws_01.png) |  |
| 02 | Abs Sine | ![](images/opzx3_ws/opzx3_ws_02.png) |  |
| 03 | Quadra Abs Half Sin | ![](images/opzx3_ws/opzx3_ws_03.png) |  |
| 04 | Alt Sine | ![](images/opzx3_ws/opzx3_ws_04.png) |  |
| 05 | Alt Abs Sine | ![](images/opzx3_ws/opzx3_ws_05.png) |  |
| 06 | Square | ![](images/opzx3_ws/opzx3_ws_06.png) |  |
| 07 | Log Saw | ![](images/opzx3_ws/opzx3_ws_07.png) |  |
| 08 | Pudding Sine | ![](images/opzx3_ws/opzx3_ws_08.png) |  |
| 09 | Half Pudding Sine | ![](images/opzx3_ws/opzx3_ws_09.png) |  |
| 10 | Abs Pudding Sine | ![](images/opzx3_ws/opzx3_ws_10.png) |  |
| 11 | Quad Abs Pudding Sine | ![](images/opzx3_ws/opzx3_ws_11.png) |  |
| 12 | Mini Alt Sine | ![](images/opzx3_ws/opzx3_ws_12.png) |  |
| 13 | Mini Alt Abs Sine | ![](images/opzx3_ws/opzx3_ws_13.png) |  |
| 14 | Half Square | ![](images/opzx3_ws/opzx3_ws_14.png) |  |
| 15 | \--- |  | MA-3では波形メモリのため省略 |
| 16 | Triangle | ![](images/opzx3_ws/opzx3_ws_16.png) |  |
| 17 | Half Triangle | ![](images/opzx3_ws/opzx3_ws_17.png) |  |
| 18 | Abs Triangle | ![](images/opzx3_ws/opzx3_ws_18.png) |  |
| 19 | Quad Abs Triangle | ![](images/opzx3_ws/opzx3_ws_19.png) |  |
| 20 | Alt Triangle | ![](images/opzx3_ws/opzx3_ws_20.png) |  |
| 21 | Alt Abs Triangle | ![](images/opzx3_ws/opzx3_ws_21.png) |  |
| 22 | Quad Half Square | ![](images/opzx3_ws/opzx3_ws_22.png) |  |
| 23 | \--- |  | MA-3では波形メモリのため省略 |
| 24 | Diagram | ![](images/opzx3_ws/opzx3_ws_24.png) |  |
| 25 | Half Diagram | ![](images/opzx3_ws/opzx3_ws_25.png) |  |
| 26 | Abs Half Saw Up | ![](images/opzx3_ws/opzx3_ws_26.png) |  |
| 27 | Quad Abs Half Saw Up | ![](images/opzx3_ws/opzx3_ws_27.png) |  |
| 28 | Alt Diagram | ![](images/opzx3_ws/opzx3_ws_28.png) |  |
| 29 | Alt Quad Abs Half Saw Up | ![](images/opzx3_ws/opzx3_ws_29.png) |  |
| 30 | Quad Square | ![](images/opzx3_ws/opzx3_ws_30.png) |  |
| 31 | PCM(Audio) File |  | 任意の音声ファイルを波形として利用 |
| 32 | [EX000]Alternating Abs Sine | ![](images/opzx3_ws/opzx3_ws_32.png) |  |
| 33 | [EX001]Derived Square | ![](images/opzx3_ws/opzx3_ws_33.png) |  |
| 34 | [EX002]Saw Down | ![](images/opzx3_ws/opzx3_ws_34.png) |  |
| 35 | [EX003]Saw Up | ![](images/opzx3_ws/opzx3_ws_35.png) |  |
| 36 | [EX004]Saw + Sine | ![](images/opzx3_ws/opzx3_ws_36.png) |  |
| 37 | [EX005]Pulse 25% | ![](images/opzx3_ws/opzx3_ws_37.png) |  |
| 38 | [EX006]Pulse 12.5% | ![](images/opzx3_ws/opzx3_ws_38.png) |  |
| 39 | [EX007]Pulse 6.25% | ![](images/opzx3_ws/opzx3_ws_39.png) |  |
| 40 | [EX008]Round Square | ![](images/opzx3_ws/opzx3_ws_40.png) |  |
| 41 | [EX009]Impulse Train | ![](images/opzx3_ws/opzx3_ws_41.png) |  |
| 42 | [EX010]Comb / Multi-pulse | ![](images/opzx3_ws/opzx3_ws_42.png) |  |
| 43 | [EX011]Resonant Saw (Low) | ![](images/opzx3_ws/opzx3_ws_43.png) |  |
| 44 | [EX012]Resonant Saw (High) | ![](images/opzx3_ws/opzx3_ws_44.png) |  |
| 45 | [EX013]Resonant Triangle | ![](images/opzx3_ws/opzx3_ws_45.png) |  |
| 46 | [EX014]Bulb Sine | ![](images/opzx3_ws/opzx3_ws_46.png) |  |
| 47 | [EX015]Double Hump | ![](images/opzx3_ws/opzx3_ws_47.png) |  |
| 48 | [EX016]Pseudo Voice Formant 1 | ![](images/opzx3_ws/opzx3_ws_48.png) |  |
| 49 | [EX017]Pseudo Voice Formant 2 | ![](images/opzx3_ws/opzx3_ws_49.png) |  |
| 50 | [EX018]Metallic 1 | ![](images/opzx3_ws/opzx3_ws_50.png) |  |
| 51 | [EX019]Metallic 2 | ![](images/opzx3_ws/opzx3_ws_51.png) |  |
| 52 | [EX020]Noise-Like | ![](images/opzx3_ws/opzx3_ws_52.png) |  |
| 53 | [EX021]PD Resonance | ![](images/opzx3_ws/opzx3_ws_53.png) |  |
| 54 | [EX022]PD Resonance High | ![](images/opzx3_ws/opzx3_ws_54.png) |  |
| 55 | [EX023]4-Step Sine | ![](images/opzx3_ws/opzx3_ws_55.png) |  |
| 56 | [EX024]8-Step Sine | ![](images/opzx3_ws/opzx3_ws_56.png) |  |
| 57 | [EX025]Wavefolded Sine (Soft) | ![](images/opzx3_ws/opzx3_ws_57.png) |  |
| 58 | [EX026]Wavefolded Sine (Hard) | ![](images/opzx3_ws/opzx3_ws_58.png) |  |
| 59 | [EX027]Bitwise XOR Fractal | ![](images/opzx3_ws/opzx3_ws_59.png) |  |
| 60 | [EX028]Bitwise AND Texture | ![](images/opzx3_ws/opzx3_ws_60.png) |  |
| 61 | [EX029]Self-Modulated Sine(FB=1) | ![](images/opzx3_ws/opzx3_ws_61.png) |  |
| 62 | [EX030]Self-Modulated Sine(FB=2) | ![](images/opzx3_ws/opzx3_ws_62.png) |  |

・「PCM」ボタンをクリックすると、波形として使用する音声ファイルを選択できます。  
・「WS」で鳴らす周期はキーを押したときの周波数、「FIX」のチェックを入れたときは「FFREQ」値に影響します。。  
・そのため、PCMファイルを鳴らす時には、なるべく「FIX」のチェックを入れて、「FFREQ」の値を1.0にしてください。すると、通常の音声ファイルの速さで再生されます。

・「PCM」の隣のテキストボックスには、割り当てられた音声ファイル名が入ります。  
・未選択の時やアンロードされた時は、「(Empty)」と表示されます。

・「X」ボタンをクリックすると、音声ファイルの割り当てを解除します。  
・読み込まれた音声ファイルの内容は消去されます(アンロードします)。  
・**実際の音声ファイルは削除されません。**

#### ※opzx3PcmPath(0～3)

・OPのPCM音声として割り当てた音声ファイルが保存されているパス  
・設定で示しているサンプルファイルディレクトリからの相対パス

## LFOカテゴリ

### PM-EN

ONにすると、ピッチ変調をかけられます。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_VIB |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・オペレーター単位のLFOで位相(ピッチ)変調をさせるフラグ  
・0.5～1でON、0～0.5でOFFになる

### PMS

ピッチ変調の周期を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_PMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **6** |

・オペレーター単位のLFO位相変調度制御  
・値と変化量の対応リストは以下

| 2686V値 | 変化量 | 備考 |
| :---: | ----- | ----- |
| 0 | ±0セント |  |
| 1 | ±5セント |  |
| 2 | ±10セント |  |
| 3 | ±20セント |  |
| 4 | ±50セント |  |
| 5 | ±100セント | 半音 |
| 6 | ±400セント | 長3度 |
| 7 | ±700セント | 完全5度 |

### AM-EN

ONにすると、振幅変調をかけられます。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・オペレーター単位のLFOでの振幅(音量)変化をさせるフラグ  
・0.5～1でON、0～0.5でOFFになる

### AMS

振幅変調の周期を指定します。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_AMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

・オペレーター単位のLFO振幅変調度制御

## FIXカテゴリ

### FIX

ONにすると、効果音モード(固定周波数出力)ができます。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_FIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・効果音モード(キーの音階に関係なく、一定の周波数でサイン波を出力)  
・0.5～1でON、0～0.5でOFFになる

### FFREQ

効果音モードでの周波数を指定できます。  

・「Freq → 0Hz」ボタンをクリックすると、FFREQの値を0.0にできます。  
・「Freq → 0.5Hz」ボタンをクリックすると、FFREQの値を0.5にできます。  
・「Freq → 1Hz」ボタンをクリックすると、FFREQの値を1.0にできます。  
・「Freq → 2Hz」ボタンをクリックすると、FFREQの値を2.0にできます。  
・「Freq → 4400Hz」ボタンをクリックすると、FFREQの値を440.0にできます。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

・FIXがONの時に出力する周波数

## MASKカテゴリ

### MASK

ONにすると、このオペレータの出力がマスクされます  
　(値が0.0になります)。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_MASK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

・オペレーターによる計算をマスクする(出力を0にする)  
・0.5～1でON、0～0.5でOFFになる

### MMLカテゴリ

・ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。  
・詳細は、[MML仕様](#mml仕様)をご参照ください。
