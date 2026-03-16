# OPZX3タブ

<p align="center">
  <img alt="OPZX3タブ全景" src="images/ui/2686V_opzx3.png" width="50%">
</p>

- このタブでは、既存の音源のFM音源部分をマッシュアップした、独自のFM音源規格「**OPZX3**」をもとに実装しています。
- OPZX3のOPは「YM2414」(OPZ)基準です。
- アルゴリズムは「YMF271-F」(OPX)基準です。  
  - 4OPだけにとどまらず、2OPや3OPを使用したアルゴリズムを選択できます。
- プリセット波形と一部のアルゴリズムはYMU762(MA-3)基準です。  
  - 実際は、YMU762の波形がそのまま採用されているYMF825(SD-1)の波形をシミュレートしたものです。
  - さらに、オリジナルの波形を多数追加いたしました。
- 波形は、プリセットだけではなく音声ファイルを利用できます。  
  - YMF271-F(OPX)の外部メモリによるPCMデータ波形機能に則ったものです。
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。  
  - SETTINGタブでON/OFFを切り替えられます。

# メイングループ

<p align="center">
  <img alt="OPZX3タブ・メイングループ" src="images/ui/2686V_opzx3_main.png" width="25%">
</p>

- ここでは、音源全体に関わる係数を設定できます。

## PRESETカテゴリ

- このカテゴリでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

## QUALITYカテゴリ

### BIT

| オートメーション名 | OPZX3\_BIT |
| :---: | :---: |
| 値の範囲 | **1 ～ 5** |
| 初期値 | **5** |

- 内部で処理しているビット深度を指定します。  
- 選択できる値は以下のとおりです。

| 2686V値 | 内部ビット深度 |
| :---: | :---: |
| 1 | 4bit(16 steps) |
| 2 | 5bit(32 steps) |
| 3 | 6bit(64 steps) |
| 4 | 8bit(256 steps) |
| 5 | Raw |

### RATE

| オートメーション名 | OPZX3\_RATE |
| :---: | :---: |
| 値の範囲 | **1 ～ 7** |
| 初期値 | **2**  |

- 内部で処理しているサンプリングレートを指定します。  
- 選択できる値は以下のとおりです。

| 2686V値 | 内部再生レート |
| :---: | :---: |
| 1 | 96kHz |
| 2 | 55.5kHz |
| 3 | 48kHz |
| 4 | 44.1kHz |
| 5 | 22.5kHz |
| 6 | 16kHz |
| 7 | 8kHz |

### ALGORITHM/FEEDBACKカテゴリ

### ALG

| オートメーション名 | OPZX3\_ALG |
| :---: | :---: |
| 値の範囲 | **0 ～ 27**  |
| 初期値 | **15** |

- アルゴリズムを選択できます。  
- 選択できるアルゴリズムは以下のとおりです。

| 2686V値 | アルゴリズム | コード |
| :---: | :---: | :---: |
| 0 | ![OPX-00](images/alg/ALG_OPZX3_00.png) | OPX-00 |
| 1 | ![OPX-01](images/alg/ALG_OPZX3_01.png) | OPX-01 |
| 2 | ![OPX-02](images/alg/ALG_OPZX3_02.png) | OPX-02 |
| 3 | ![OPX-03](images/alg/ALG_OPZX3_03.png) | OPX-03 |
| 4 | ![OPX-04](images/alg/ALG_OPZX3_04.png) | OPX-04 |
| 5 | ![OPX-05](images/alg/ALG_OPZX3_05.png) | OPX-05 |
| 6 | ![OPX-06](images/alg/ALG_OPZX3_06.png) | OPX-06 |
| 7 | ![OPX-07](images/alg/ALG_OPZX3_07.png) | OPX-07 |
| 8 | ![OPX-08](images/alg/ALG_OPZX3_08.png) | OPX-08 |
| 9 | ![OPX-09](images/alg/ALG_OPZX3_09.png) | OPX-09 |
| 10 | ![OPX-10](images/alg/ALG_OPZX3_10.png) | OPX-10 |
| 11 | ![OPX-11](images/alg/ALG_OPZX3_11.png) | OPX-11 |
| 12 | ![OPX-12](images/alg/ALG_OPZX3_12.png) | OPX-12 |
| 13 | ![OPX-13](images/alg/ALG_OPZX3_13.png) | OPX-13 |
| 14 | ![OPX-14](images/alg/ALG_OPZX3_14.png) | OPX-14 |
| 15 | ![OPX-15](images/alg/ALG_OPZX3_15.png) | OPX-15 |
| 16 | ![OPX-16](images/alg/ALG_OPZX3_16.png) | OPX-16 |
| 17 | ![OPX-17](images/alg/ALG_OPZX3_17.png) | OPX-17 |
| 18 | ![OPX-18](images/alg/ALG_OPZX3_18.png) | OPX-18 |
| 19 | ![OPX-19](images/alg/ALG_OPZX3_19.png) | OPX-19 |
| 20 | ![OPX-20](images/alg/ALG_OPZX3_20.png) | OPX-20 |
| 21 | ![OPX-21](images/alg/ALG_OPZX3_21.png) | OPX-21 |
| 22 | ![OPX-22](images/alg/ALG_OPZX3_22.png) | OPX-22 |
| 23 | ![OPX-23](images/alg/ALG_OPZX3_23.png) | OPX-23 |
| 24 | ![OPX-24](images/alg/ALG_OPZX3_24.png) | OPX-24 |
| 25 | ![OPX-25](images/alg/ALG_OPZX3_25.png) | OPX-25 |
| 26 | ![OPX-26](images/alg/ALG_OPZX3_26.png) | OPX-26 |
| 27 | ![OPX-27](images/alg/ALG_OPZX3_27.png) | OPX-27 |
| 28 | ![MA3-0](images/alg/ALG_OPZX3_28.png) | MA3-0 |
| 29 | ![MA3-1](images/alg/ALG_OPZX3_29.png) | MA3-1 |
| 30 | ![MA3-2](images/alg/ALG_OPZX3_30.png) | MA3-2 |
| 31 | ![MA3-3](images/alg/ALG_OPZX3_31.png) | MA3-3 |
| 32 | ![MA3-4](images/alg/ALG_OPZX3_32.png) | MA3-4 |
| 33 | ![MA3-5](images/alg/ALG_OPZX3_33.png) | MA3-5 |
| 34 | ![MA3-6](images/alg/ALG_OPZX3_34.png) | MA3-6 |
| 35 | ![MA3-7](images/alg/ALG_OPZX3_35.png) | MA3-7 |

**・※基本的には、アルゴリズムの構成にかかわらず、常時FB1/FB3の値が反映されます！**

### FB1/2

| オートメーション名 | OPZX3\_FB1 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1に掛けるフィードバックを選択できます。  
- アルゴリズム(01/05/07/11/17/21/25)では、OP2 の出力が OP1 へフィードバックされます。

### FB3

| オートメーション名 | OPZX3\_FB3 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP3に掛けるフィードバックを選択できます。  
- アルゴリズムによっては、FB3の値が無効になります。

## LFOカテゴリ

### FREQ

| オートメーション名 | OPZX3\_LFO\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.1 ～16383.0** |
| 初期値 | **5.0** |

- LFOの周期を設定できます。  
- 単位は `Hz` です。

### S.Dly

| オートメーション名 | OPZX3\_LFO\_SYNC\_DELAY |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5000.0** |
| 初期値 | **0.0** |

- キーを押してから変調が掛かるまでの時間を設定します。
- ディレイ期間中はLFOが掛かりません。
- ディレイが終了するときに、周期がリセットされてLFOが掛かり始めます。
- 0.0のを指定した時は、キーを押すタイミングに依存しません。
- 1.0を指定した時は、キーを押した瞬間に周期がリセットされてLFOが掛かり始めます。

### ASMRT

| オートメーション名 | OPZX3\_LFO\_ASMRT |
| :---: | :---: |
| 値の範囲 | **0.005 ～ 0.5** |
| 初期値 | **0.005** |

- 振幅変調の滑らかさを指定します。  
- 0.05が一番なめらかになります。
- 0.1ぐらいにして、エッジな効果得るのも有効です。

### PM-EN

| オートメーション名 | OPZX3\_LFO\_PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにするとピッチ変調が掛かります。  
- 0.5～1でON、0～0.5でOFFになります

### P.SHAPE

| オートメーション名 | OPZX3\_LFO\_PG\_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- PM側のLFOの波形を選択します。
- 選択できる波形は以下の通りです。

| 2686V値 | 波形 |
| :---: | ----- |
| 0 | Sine |
| 1 | Saw Up |
| 2 | Saw Down |
| 3 | Square |
| 4 | Triangle |
| 5 | Sample & Hold |
| 6 | Saw Down & One Shot |
| 7 | Triangle & One Shot |

### PMD

| オートメーション名 | OPZX3\_LFO\_PMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかなピッチ変調量を指定できます。  

### PMS

| オートメーション名 | OPZX3\_LFO\_PMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細なピッチ変調周期を指定できます。  

### AM-EN

| オートメーション名 | OPZX3\_LFO\_AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- 振幅変調が掛かります。  
- 0.5～1でON、0～0.5でOFFになります。

### A.SHAPE

| オートメーション名 | OPZX3\_LFO\_EG\_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- AM側のLFOの波形を選択します。
- 選択できる波形は以下の通りです。

| 2686V値 | 波形 |
| :---: | ----- |
| 0 | Sine |
| 1 | Saw Up |
| 2 | Saw Down |
| 3 | Square |
| 4 | Triangle |
| 5 | Sample & Hold |
| 6 | Saw Down & One Shot |
| 7 | Triangle & One Shot |

### AMD

| オートメーション名 | OPZX3\_LFO\_AMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかな振幅変調量を設定できます。  

### AMS

| オートメーション名 | OPZX3\_LFO\_AMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細な振幅変調量を指定できます。  

## MASTER VOLUMEカテゴリ

### M.Vol

| オートメーション名 | MASTER\_VOL |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **\-3.0** |

- 全音源共通の音量を設定します。 
- -60dB から 6dB まで設定します。

## MONO/POLYカテゴリ

### MonoPhonic

| オートメーション名 | MONO_MODE |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると単音演奏(モノフォニック)になります。  
- OFFにすると和音演奏(ポリフォニック)になります。  
- 0.5～1でON、0～0.5でOFFになります

# オペレーターグループ

![alt](images/ui/2686V_opzx3_params_rgm.png)

- ここでは、オペレーター単位で係数を指定できます。

## PARMETERSカテゴリ

### MUL

| オートメーション名 | OPZX3\_OP(1-4)\_MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

オペレータへの増幅倍率を指定します。  
- 与える値と倍率は、以下の表をご参照ください。

| 2686V値 | レジスタ値 | 変化幅 |
| :---: | :---: | :---: |
| 0 | 0 | 0.5倍 |
| 1 | 1 | 1倍 |
| 2 | 2 | 2倍 |
| : | : | : |
| 14 | 14 | 14倍 |
| 15 | 15 | 15倍 |

### DT1

| オートメーション名 | OPZX3\_OP(1-4)\_DT |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- 出力する周波数をずらす割合を指定します。  
- 与える値と変化幅の関係は以下の表をご参照ください。

| 2686V値 | レジスタ値 | 変化幅 |
| :---: | :---: | :---: |
| 0 | 0 | ±0%(変更なし) |
| 1 | \-3 | \-0.45% |
| 2 | \-2 | \-0.25% |
| 3 | \-1 | \-0.1% |
| 4 | 0 | ±0%(変更なし) |
| 5 | 1 | \+0.1% |
| 6 | 2 | \+0.25% |
| 7 | 3 | \+0.45% |

### DT2

| オートメーション名 | OPZX3\_OP(1-4)\_DT2 |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- 出力する周波数を大きくずらす割合を指定します。  
- 与える値と変化幅の関係は以下の表をご参照ください。

| 2686V値 | 変化幅 |
| :---: | :---: |
| 0 | x1.0(変更なし) |
| 1 | x1.41(600セント増幅) |
| 2 | x1.58(780セント増幅) |
| 3 | x1.78(950セント増幅) |

### RG-EN

| オートメーション名 | OPZX3\_OP(1-4)\_RG\_EN |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると、エンベロープの設定がレジスタ入力モードになります。
- OFFの時は、従来通りのエンベロープ入力になります。
- 0.5～1でON、0～0.5でOFFになります

![alt](images/ui/2686V_opzx3_params.png)

(RG-ENをOFFにした時のオペレーターグループ)

### RAR

| オートメーション名 | OPZX3\_OP(1-4)\_RAR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **31** |

- レジスタモードでのARです。
- キーを押して最大音量に達するまでの時間を指定します。  
- 値が大きくなるほど立ち上がりが早くなります。

### RD1R

| オートメーション名 | OPZX3\_OP(1-4)\_RD1R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- レジスタモードでのD1Rです。
- 最大音量に達してからRD1Lに到達するまでの時間を指定します。  
- 値が大きくなるほど時間がかかります。

### RD1L

| オートメーション名 | OPZX3\_OP(1-4)\_RD1L |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのD1Lです。
- キーを離すまで鳴らし続ける音量の割合を指定します。  
- エンベロープがRD1Rを経て、音量がサスティン状態になったときの大きさ  
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

### RD2R

| オートメーション名 | OPZX3\_OP(1-4)\_RD2R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- レジスタモードでのD1Rです。
- SLに達成してからの減衰率を設定します。  
- 0のときは持続音、値が大きくなると減衰量が上がります。
- RD2Rでの減衰中にキーリリースされた場合、その段階でRRRによる減衰に入ります。

### RRR

| オートメーション名 | OPZX3\_OP(1-4)\_RRR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのRRです。
- キーを離してから音が消えるまでの時間を指定します。  
- 0が最速で、値が大きくなるほど時間が大きくなります。

### RTL

| オートメーション名 | OPZX3\_OP(1-4)\_RTL |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- 最大出力量を設定します。  
- 0がエンベロープそのままで、127でほぼ無音になります。

### AR

| オートメーション名 | OPZX3\_OP(1-4)\_AR |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.03** |

- キーを押して最大音量に達するまでの時間を設定します。  
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

### D1R

| オートメーション名 | OPZX3\_OP(1-4)\_D1R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してからSLに到達するまでの時間を設定します。  
- 単位は秒です。
- 0.0が最速です。

### D2R

| オートメーション名 | OPZX3\_OP(1-4)\_D2R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 10.0** |
| 初期値 | **0.0** |

- SLに達成してからの減衰率を設定します。  
- 単位は秒です。
- 0.0のときは持続音で、値が大きくなると減衰が速くなります。
- SRでの減衰中にキーリリースされた場合、その段階でRRによる減衰に入ります。

### D1L

| オートメーション名 | OPZX3\_OP(1-4)\_D1L |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- キーを離すまで鳴らし続ける音量の割合を指定します。  
- 0.0がアタック時の音量と同じで、1.0だとほぼ無音になります。

### RR

| オートメーション名 | OPZX3\_OP(1-4)\_RR |
| :---: | :---: |
| 値の範囲 | **0.03 ～ 5.0** |
| 初期値 | **0.03** |

- キーを離してから音が消えるまでの時間を指定します。  
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

### TL

| オートメーション名 | OPZX3\_OP(1-4)\_TL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 最大出力量を設定します。  
- 0.0がエンベロープそのままで、1.0でほぼ無音です。

### KS

| オートメーション名 | OPZX3\_OP(1-4)\_KS |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- キーが高くなるほど音に変化をつける割合を指定します。  
- 変化量は以下の表をご参照ください。

| 2686V値 | 変化量 |
| :---: | :---: |
| 0 | OFF(1倍) |
| 1 | Weak(1.5倍) |
| 2 | Mid(3倍) |
| 3 | Strong(6倍) |

### P.OFFSET

| オートメーション名 | OPZX3\_OP(1-4)\_PHASE_OFFSET |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 360.0** |
| 初期値 | **0.0** |

- 波形の位相にオフセットを掛けます。  
- 範囲は1周期の間です。
- 単位は度です。

### SHAPEカテゴリ

### WS

| オートメーション名 | OPZX3\_OP(1-4)\_WS |
| :---: | :---: |
| 値の範囲 | **0 ～ 28** |
| 初期値 | **0** |

- 音色の波形を指定します。  
- 「30: PCM(Audio) File」を選択すると、音声ファイルを波形として使います。  
- 選択できる波形は以下の表をご参照ください。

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
| 63 | [EX031]OPZ(TX81Z) W2 | ![](images/opzx3_ws/opzx3_ws_63.png) |  |
| 64 | [EX032]OPZ(TX81Z) W3 | ![](images/opzx3_ws/opzx3_ws_64.png) |  |
| 65 | [EX033]OPZ(TX81Z) W4 | ![](images/opzx3_ws/opzx3_ws_65.png) |  |
| 66 | [EX034]OPZ(TX81Z) W5 | ![](images/opzx3_ws/opzx3_ws_66.png) |  |
| 67 | [EX035]OPZ(TX81Z) W6 | ![](images/opzx3_ws/opzx3_ws_67.png) |  |
| 68 | [EX036]OPZ(TX81Z) W7 | ![](images/opzx3_ws/opzx3_ws_68.png) |  |
| 69 | [EX037]OPZ(TX81Z) W8 | ![](images/opzx3_ws/opzx3_ws_69.png) |  |
| 70 | [EX038]Cubic Triangle | ![](images/opzx3_ws/opzx3_ws_70.png) |  |
| 71 | [EX039]Inverse Circle | ![](images/opzx3_ws/opzx3_ws_71.png) |  |
| 72 | [EX040]Exponential Spike | ![](images/opzx3_ws/opzx3_ws_72.png) |  |

#### PCMファイルのロード

- WSを「30 PCM(Audio) File」にすると、任意の音声ファイルをFMの波形として利用できます。
- 「PCM」ボタンをクリックすると、波形として使用する音声ファイルを選択できます。  
- 「WS」で鳴らす周期は、「FIX」のチェックがオフの時、**C3キーを押したときが等速で再生**するようになります。高い音階のキーを押すと、そのぶん再生速度が上がります。
- 「FIX」のチェックを入れると、「FFREQ」値がそのまま再生速度(倍率)になります。  
  - 「FFREQ」の値を1.0にすると、等速で再生されます。
  - 2.0にすると倍速再生されます。
- 「PCM」の隣のテキストボックスには、割り当てられた音声ファイル名が入ります。  
- 未選択の時やアンロードされた時は、「(Empty)」と表示されます。
- 「X」ボタンをクリックすると、音声ファイルの割り当てを解除します。  
- 読み込まれた音声ファイルの内容は消去されます(アンロードします)。  
- **実際の音声ファイルは削除されません。**

#### ※opzx3PcmPath(0～3)

- OPのPCM音声として割り当てた音声ファイルが保存されているパス  
- 設定で示しているサンプルファイルディレクトリからの相対パス

### OFFSET

| オートメーション名 | OPZX3\_OP(1-4)\_PCM_OFFSET |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 2000.0** |
| 初期値 | **0.0** |

- ロードした音声ファイルの再生開始位置を指定します。  
- 単位はミリ秒(ms)です。

### RATIO

| オートメーション名 | OPZX3\_OP(1-4)\_PCM_RATIO |
| :---: | :---: |
| 値の範囲 | **0.05 ～ 1.00** |
| 初期値 | **1.0-** |

- ロードした音声ファイルの再生開始長を割合で指定します。  
- 開始位置はオフセットを指定したところです。

### SENV

| オートメーション名 | OPZX3\_OP(1-4)\_SE |
| :---: | :---: |
| 値の範囲 | **0 ～ 8** |
| 初期値 | **0** |

- SSGエンベロープに掛ける波形を指定します。  
- 選択できる波形は以下の表をご参照ください。

| 2686V値 | 波形 | 波形図  | 備考 |
| :---: | ----- | ----- | ----- |
| 0 | Normal | ![alt](images/se/SEFREQ_00.png) | 指定なし |
| 1 | Saw Down | ![alt](images/se/SEFREQ_01.png) |  |
| 2 | Saw Down & Hold | ![alt](images/se/SEFREQ_02.png) |  |
| 3 | Triangle | ![alt](images/se/SEFREQ_03.png) |  |
| 4 | Alternative Saw Down & Hold | ![alt](images/se/SEFREQ_04.png) |  |
| 5 | Saw Up | ![alt](images/se/SEFREQ_05.png) |  |
| 6 | Saw Up & Hold | ![alt](images/se/SEFREQ_06.png) |  |
| 7 | Triangle Invert | ![alt](images/se/SEFREQ_07.png) |  |
| 8 | Alternative Saw Up & Hold | ![alt](images/se/SEFREQ_08.png) |  |

### SEFREQ

| オートメーション名 | OPZX3\_OP(1-4)\_SEFREQ |
| :---: | :---: |
| 値の範囲 | **0.1 ～20.0** |
| 初期値 | **0.0** |

- SSGエンベロープを流す速さを指定します。  
- 単位はHzです。

## LFOカテゴリ

### FREQ

| オートメーション名 | OPZX3\_OP(1-4)\_LFO\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.1 ～16383.0** |
| 初期値 | **5.0** |

- LFOの周期を設定できます。  
- 単位は `Hz` です。

### S.Dly

| オートメーション名 | OPZX3\_OP(1-4)\_SYNC\_DELAY |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5000.0** |
| 初期値 | **0.0** |

- キーを押してから変調が掛かるまでの時間を設定します。
- ディレイ期間中はLFOが掛かりません。
- ディレイが終了するときに、周期がリセットされてLFOが掛かり始めます。
- 0.0のを指定した時は、キーを押すタイミングに依存しません。
- 1.0を指定した時は、キーを押した瞬間に周期がリセットされてLFOが掛かり始めます。

### PM-EN

| オートメーション名 | OPZX3\_OP(1-4)\_VIB |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチ変調が掛かります。  
- 0.5～1でON、0～0.5でOFFになります。

### P.SHAPE

| オートメーション名 | OPZX3\_OP(1-4)\_LFO\_PG\_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- PM側のLFOの波形を選択します。
- 選択できる波形は以下の通りです。

| 2686V値 | 波形 |
| :---: | ----- |
| 0 | Sine |
| 1 | Saw Up |
| 2 | Saw Down |
| 3 | Square |
| 4 | Triangle |
| 5 | Sample & Hold |
| 6 | Saw Down & One Shot |
| 7 | Triangle & One Shot |

### PMD

| オートメーション名 | OPZX3\_OP(1-4)\_PMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかなピッチ変調の周期を指定します。  

### PMS

| オートメーション名 | OPZX3\_OP(1-4)\_PMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細なピッチ変調の周期を指定します。  

### AM-EN

| オートメーション名 | OPZX3\_OP(1-4)\_AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- ONにすると、振幅変調が掛かります。  
- 0.5～1でON、0～0.5でOFFになります。

### A.SHAPE

| オートメーション名 | OPZX3\_OP(1-4)\_LFO\_EG\_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- AM側のLFOの波形を選択します。
- 選択できる波形は以下の通りです。

| 2686V値 | 波形 |
| :---: | ----- |
| 0 | Sine |
| 1 | Saw Up |
| 2 | Saw Down |
| 3 | Square |
| 4 | Triangle |
| 5 | Sample & Hold |
| 6 | Saw Down & One Shot |
| 7 | Triangle & One Shot |

### AMD

| オートメーション名 | OPZX3\_OP(1-4)\_AMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかな振幅変調量を指定します。  

### AMS

| オートメーション名 | OPZX3\_OP(1-4)\_AMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細な振幅変調量を指定します。  

## FIXカテゴリ

### FIX

| オートメーション名 | OPZX3\_OP(1-4)\_FIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、効果音モード(固定周波数出力)ができます。  
- 0.5～1でON、0～0.5でOFFになります。

### FREQ

| オートメーション名 | OPZX3\_OP(1-4)\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

効果音モードでの周波数を指定できます。  

- 「Freq → 0Hz」ボタンをクリックすると、FFREQの値を0.0にできます。  
- 「Freq → 0.5Hz」ボタンをクリックすると、FFREQの値を0.5にできます。  
- 「Freq → 1Hz」ボタンをクリックすると、FFREQの値を1.0にできます。  
- 「Freq → 2Hz」ボタンをクリックすると、FFREQの値を2.0にできます。  
- 「Freq → 4400Hz」ボタンをクリックすると、FFREQの値を440.0にできます。  

**詳細仕様**

| オートメーション名 | OPZX3\_OP(1-4)\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

- FIXがONの時に出力する周波数

## MASKカテゴリ

### MASK

| オートメーション名 | OPZX3\_OP(1-4)\_MASK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。  
- 0.5～1でON、0～0.5でOFFになります。


### MMLカテゴリ

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。  
- 詳細は、[MML仕様](#mml仕様)をご参照ください。
