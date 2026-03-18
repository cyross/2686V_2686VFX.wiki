# FXタブ

<p align="center">
  <img alt="FXタブ全景" src="images/ui/2686V_fx.png" width="50%">
</p>

- このタブでは、音源タブから出力された音声にエフェクトを充てられます。  
- 利用できるエフェクトは以下の8種類です。  
  - フィルター  
  - トレモロ  
  - ビブラート  
  - ディレイ  
  - リバーブ  
  - ソフトクリッパー(tanH)  
  - モダンビットクラッシャー  
  - レトロビットクラッシャー(音源タブにあるものと同等です)  
  - ソフトウェアLFO(レトロLFO)  
- 各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。  
  - SETTINGタブでON/OFFを切り替えられます。  

## メイングループ

<p align="center">
  <img alt="FXタブ・メイングループ" src="images/ui/2686V_fx_main.png" width="25%">
</p>

- バイパスとメインボリュームの設定ができます。

### BYPASSカテゴリ

#### M.Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、すべてのエフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになります。

</details>

### MASTER VOLUMEカテゴリ

#### M.Vol

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | MASTER\_VOL |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **\-3.0** |

- 全音源共通の音量を設定します。  
- -60dB から 6dB まで設定します。  

</details>

## Filterグループ

<p align="center">
  <img alt="Filterグループ" src="images/ui/2686V_fx_filter.png">
</p>

- ローパス・ハイパス・バンドパスフィルターが利用できます。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_FIL\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Type

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_FIL\_TYPE |
| :---: | :---: |
| 値の範囲 | **1 ～ 3** |
| 初期値 | **1** |

- フィルターの形式(HPF,LPF,BPF)を選択できます。  
- 選択できる値は以下をご参照ください。

| 2686V値 | 内部ビット深度 |
| :---: | :---: |
| 1 | LPF |
| 2 | HPF |
| 3 | BPF |

</details>

#### Cutoff

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_FIL\_FREQ |
| :---: | :---: |
| 値の範囲 | **20.0 ～ 20000.0** |
| 初期値 | **20000.0** |

- 対象の周波数の閾値を指定します。  

</details>


#### Q

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_FIL\_Q |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 10.0** |
| 初期値 | **0.707** |

- フィルターでカットさせるときの尖鋭度を指定します。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_FIL\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Tremoloグループ

<p align="center">
  <img alt="Tremoloグループ" src="images/ui/2686V_fx_tremolo.png">
</p>

- 音量を細かく変動させる(反復させる)効果を得られます(LFOのAMと原理は同じです)。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_TRM\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Rate

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_TRM\_RATE |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 20.0** |
| 初期値 | **5.0** |

- 変動率を指定します。  

</details>

#### Depth

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_TRM\_DEPTH |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.5**  |

- 変動量を指定します。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 |  FX\_TRM\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Vibratoグループ

<p align="center">
  <img alt="Vibratoグループ" src="images/ui/2686V_fx_vibrato.png">
</p>

- 音程が揺らぐ効果を得られます(LFOのPMと原理は同じです)。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_VIB\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Rate

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_VIB\_RATE |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 10.0** |
| 初期値 | **2.0** |

- 変動率を指定します。  

</details>

#### Depth

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_VIB\_DEPTH |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.5**  |

- 内部で処理しているサンプリングレートを指定します。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_VIB\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Modern Bit Crusherグループ

<p align="center">
  <img alt="Modern Bit Crusherグループ" src="images/ui/2686V_fx_mbc.png">
</p>

- 細かい設定ができるビットクラッシャーです。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_MBC\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Bit

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_MBC\_BITS |
| :---: | :---: |
| 値の範囲 | **2.0 ～ 24.0** |
| 初期値 | **24.0** |

- 内部で処理しているビット深度を指定します。  
- 2.0(2ビット)から24.0(24ビット)まで小数点単位で設定できます。

</details>

#### Rate

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_MBC\_RATE |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 50.0** |
| 初期値 | **1.0** |

- 内部で処理しているサンプリングレートを指定します。  
- 1.0で一番高レートです。

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_MBC\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

### Delayグループ

<p align="center">
  <img alt="Delayグループ" src="images/ui/2686V_fx_delay.png">
</p>

- 元の音を遅延させて、山彦のような効果を利用できます。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_DLY\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Time

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_DLY\_TIME |
| :---: | :---: |
| 値の範囲 | **10.0 ～ 1000.0** |
| 初期値 | **375.0** |

- 遅延時間を設定します。  

</details>

#### FB

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_DLY\_FB |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 0.95** |
| 初期値 | **0.4** |

- ディレイの大きさを設定します。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_DLY\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Reverbグループ

<p align="center">
  <img alt="Reverbグループ" src="images/ui/2686V_fx_reverb.png">
</p>

- 残響音や反響音を与える効果を得られます。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RVB\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Size

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RVB\_SIZE |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 1.0** |
| 初期値 | **0.5** |

- 空間の物理的な大きさを指定します。  

</details>

#### Damp

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RVB\_DAMP |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 1.0** |
| 初期値 | **0.5** |

- 残響の減速度を指定します。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RVB\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Retro Bit Crusherグループ

<p align="center">
  <img alt="Retro Bit Crusherグループ" src="images/ui/2686V_fx_rbc.png">
</p>

- 音源タブにある「Bit」と「Rate」と同じです。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RBC\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### BIT

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | RHYTHM\_PAD\_n(0～7)\_MODE |
| :---: | :---: |
| 値の範囲 | **1 ～ 7** |
| 初期値 | **7** |

- 内部で処理しているビット深度を指定します。  
- 選択できる値は以下のとおりです。

| 2686V値 | 内部ビット深度 |
| :---: | :---: |
| 1 | Raw(32bit) |
| 2 | PCM 24bit |
| 3 | PCM 16bit |
| 4 | PCM 8bit |
| 5 | PCM 5bit |
| 6 | PCM 4bit |
| 7 | ADPCM 4bit |

</details>

#### RATE

<details>
<summary>詳細はここをクリックしてください</summary>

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

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RBC\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## Soft Clipperグループ

<p align="center">
  <img alt="Soft Clipperグループ" src="images/ui/2686V_fx_sc.png">
</p>

- tanHによるソフトクリッパーが利用できます。  
- ONとOFFはBYPASSで代用します。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_SCL\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_SCL\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>

## SoftwareLFO(Retro LFO)グループ

<p align="center">
  <img alt="SoftwareLFO(Retro LFO)グループ" src="images/ui/2686V_fx_sflo.png">
</p>

- 指定の波形やパラメータを使用して、ピッチと振幅へのLFOが利用できます。

### BYPASSカテゴリ

#### Bypass

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、エフェクト効果をバイパスできます。  
- 0.5～1でON、0～0.5でOFFになる

</details>

### PARAMETERSカテゴリ

#### Wave

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_WAVE |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **2** |

- LFOをかける波形を選択できます。  

| 2686V値 | 波形 |
| :---: | :---: |
| 0 | Saw |
| 1 | Square |
| 2 | Triangle |
| 3 | Noise |

</details>

#### Freq

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.1 ～100.0** |
| 初期値 | **5.0** |

- LFOの周期を指定できます。  

</details>

#### Pms

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_PMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 20.0** |
| 初期値 | **0.0** |

- ピッチ変動率を指定できます。  

</details>

#### Pmd

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_PMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 255.0** |
| 初期値 | **0.0** |

- ピッチ変動量を指定できます。  

</details>

#### Ams

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_AMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 20.0** |
| 初期値 | **0.0** |

- 振幅変動率を指定できます。  

</details>

#### Amd

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_AMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 255.0** |
| 初期値 | **0.0** |

- 振幅変動量を指定できます。  

</details>

### MIXカテゴリ

#### Mix

<details>
<summary>詳細はここをクリックしてください</summary>

| オートメーション名 | FX\_RLFO\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(Dry)** |

- エフェクトのかかり具合を設定できます。  
- 0.0でDry(0%)、1.0でWet(100%)になります。  
- 下部のボタンをクリックすることで、割合をDry/50%/Wetに設定ができます。  

</details>
