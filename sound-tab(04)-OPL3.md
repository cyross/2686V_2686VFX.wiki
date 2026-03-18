# OPL3タブ

<p align="center">
  <img alt="OPL3タブ全景" src="images/ui/2686V_opl3.png" width="50%">
</p>

- このタブは、Sound Blaster Pro2 や Sound Blaster 16 などでおなじみ、「**OPL3**」のFM音源部分をシミュレート＋拡張したものです。  
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。  
  - SETTINGタブでON/OFFを切り替えられます。  

# メイングループ


<p align="center">
  <img alt="OPL3タブ・メイングループ" src="images/ui/2686V_opl3_main.png" width="20%">
</p>

- ここでは、音源全体に関わる係数を設定できます。

## PRESETカテゴリ

- このカテゴリでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

## QUALITYカテゴリ

※実機とは違い、ビット深度とサンプリングレートを設定できます。

### BIT

| オートメーション名 | OPZX3\_BIT |
| :---: | :---: |
| 値の範囲 | **1 ～ 6** |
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
| 6 | 7bit(128 steps) |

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

## ALGORITHM/FEEDBACKカテゴリ

### ALG

アルゴリズムを選択できます。  

**詳細仕様**

| オートメーション名 | OPL3\_ALG |
| :---: | :---: |
| 値の範囲 | **0 ～ 3**  |
| 初期値 | **3** |

- モジュレーションを掛ける経路を選択します。  

<details>
<summary>選択できるアルゴリズムの詳細は、こちらをクリックしてください</summary>

<p align="center">
  <table>
    <thead>
      <tr>
        <th align="center">2686V値</th>
        <th align="center">表記</th>
        <th align="center">アルゴリズム</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center">00</td>
        <td align="center">&lt;OPL3-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">&lt;OPL3-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">&lt;OPL3-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">&lt;OPL3-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_03.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### FB1

| オートメーション名 | OPL\_FB1 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1に掛けるフィードバックを選択できます。  
- **<font color="blue">※アルゴリズムの構成にかかわらず、常時 OP1 の出力に FB1 の値が反映されます！</font>**

### FB3

| オートメーション名 | OPL\_FB3 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP3に掛けるフィードバックを選択できます。  
- **<font color="blue">※アルゴリズムの構成にかかわらず、常時 OP3 の出力に FB3 の値が反映されます！</font>**

## INITIALIZEカテゴリ

### Init Lfo : OPL ボタン

- 各OPのLFO設定をOPL準拠にします。

- AMS: 3.7Hz
- AMD: 4.8dB
- PMS: 6.4Hz
- PMD: 14Cent

### Init Lfo : OPLL ボタン

- 各OPのLFO設定をOPLL準拠にします。

- AMS: 6.06Hz
- AMD: 1.2dB
- PMS: 6.06Hz
- PMD: 13.7Cent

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

<p align="center">
  <img alt="パラメータグループ" src="images/ui/2686V_opl3_params.png" width="20%">
</p>
- ここでは、オペレーター単位で係数を指定できます。

## PARMETERSカテゴリ

### MUL

| オートメーション名 | OPL3\_OP(1-4)\_MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

- オペレータへの増幅倍率を指定します。  
- 1～15の場合は、1倍～15倍になります。
- 0の場合は半分になります。

### RG-EN

| オートメーション名 | OPNA\_OP(1-4)\_RG\_EN |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると、エンベロープの設定がレジスタ入力モードになります。
- OFFの時は、従来通りのエンベロープ入力になります。
- 0.5～1でON、0～0.5でOFFになります

### RAR

| オートメーション名 | OPL3\_OP(1-4)\_RAR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのARです。
- キーを押して最大音量に達するまでの時間を指定します。  
- 値が大きくなるほど立ち上がりが早くなります。

### RDR

| オートメーション名 | OPL3\_OP(1-4)\_RDR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **0** |

- レジスタモードでのDRです。
- 最大音量に達してからRD1Lに到達するまでの時間を指定します。  
- 値が大きくなるほど時間がかかります。

### RSL

| オートメーション名 | OPL3\_OP(1-4)\_RSL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのSLです。
- キーを離すまで鳴らし続ける音量の割合を指定します。  
- エンベロープがRD1Rを経て、音量がサスティン状態になったときの大きさ  
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

### RRR

| オートメーション名 | OPL3\_OP(1-4)\_RRR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのRRです。
- キーを離してから音が消えるまでの時間を指定します。  
- 0が最速で、値が大きくなるほど時間が大きくなります。

### RTL

| オートメーション名 | OPL3\_OP(1-4)\_RTL |
| :---: | :---: |
| 値の範囲 | **0 ～ 63** |
| 初期値 | **0** |

- 最大出力量を設定します。  
- 0がエンベロープそのままで、63でほぼ無音になります。

### AR

| オートメーション名 | OPL3\_OP(1-4)\_AR |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.03** |

- キーを押して最大音量に達するまでの時間を設定します。  
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

### DR

| オートメーション名 | OPL3\_OP(1-4)\_DR |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してからSLに到達するまでの時間を設定します。  
- 単位は秒です。
- 0.0が最速です。

### SL

| オートメーション名 | OPL3\_OP(1-4)\_SL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- キーを離すまで鳴らし続ける音量の割合を指定します。  
- 0.0がアタック時の音量と同じで、1.0だとほぼ無音になります。

### RR

| オートメーション名 | OPL3\_OP(1-4)\_RR |
| :---: | :---: |
| 値の範囲 | **0.03 ～ 5.0** |
| 初期値 | **0.03** |

- キーを離してから音が消えるまでの時間を指定します。  
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

### TL

| オートメーション名 | OPL3\_OP(1-4)\_TL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 最大出力量を設定します。  
- 0.0がエンベロープそのままで、1.0でほぼ無音です。

### EGTYPE

| オートメーション名 | OPL3\_OP(1-4)\_EG\_TYPE |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ディケイが終了し、サスティン時に入ったときの減衰を指定します。
- ONにすると、サスティン時の減衰は起こりません(持続音)。  
- OFFにすると、サスティン時にRRの値による減衰が起こります(減衰音)
- 0.5～1でON、0～0.5でOFFになります。

### KSR

| オートメーション名 | OPL3\_OP(1-4)\_KSR |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- これがONになると、音が高くなるにつれて、エンベロープの**変化速度**にオフセットが掛かります。
- オフセットは、OPNA/OPNなどで使われるKSに3(Strong)相当です。  
- 0.5～1でON、0～0.5でOFFになります。

### KSL

| オートメーション名 | OPL3\_OP(1-4)\_KSL |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- キーが高くなるほど音に変化をつける割合を指定します。  
- 変化量は以下をご参照ください。

| 2686V値 | 変化量 |
| :---: | :---: |
| 0 | OFF(1倍) |
| 1 | Weak(1.5倍) |
| 2 | Mid(3倍) |
| 3 | Strong(6倍) |

## SHAPEカテゴリ

### EG

音色の波形を指定します。  

**詳細仕様**

| オートメーション名 | OPL3\_OP(1-4)\_EG |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0**  |

- ADSRの代わりにかけるエンベロープの形状  

<details>
<summary>選択できる波形の詳細は、こちらをクリックしてください</summary>

<p align="center">
  <table>
    <thead>
      <tr>
        <th align="center">2686V値</th>
        <th align="center">波形</th>
        <th align="center">波形図</th>
        <th align="center">備考</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center">00</td>
        <td align="center">Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_00.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Half Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_01.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_02.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Pulse Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_03.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Alt Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_04.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Alt Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_05.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Square</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_06.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Derived Square</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_07.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">[EX01]Round Square</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_08.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">09</td>
        <td align="center">[EX02]Log Saw</td>
        <td align="center">
          <img alt="WS" src="images/opl3_eg/OPL3_EG_09.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
    </tbody>
  </table>
</p>

</details>

## LFOカテゴリ

### AM

| オートメーション名 | OPL\_OP(1-2)\_AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、オペレータの波形に振幅変調(LFO)が掛かります。  
- 0.5～1でON、0～0.5でOFFになります

### AMS

| オートメーション名 | OPL\_OP(1-2)\_AMS |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 20.0** |
| 初期値 | **3.7** |

- 振幅変調の周期を指定します。 
- `->3.7Hz` ボタンをクリックすると、値が `3.7` になります。

### AMD

| オートメーション名 | OPL\_OP(1-2)\_AMD |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 10.0** |
| 初期値 | **1.0** |

- 振幅変調量を指定します。  
- `->1dB` ボタンをクリックすると、値が `1` になります。
- `->4.8dB` ボタンをクリックすると、値は `4.8` になります。

### PM

| オートメーション名 | OPL\_OP(1-2)\_VIB |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、オペレータへのピッチ変調(LFO)が掛かります。  
- 0.5～1でON、0～0.5でOFFになります

### PMS

| オートメーション名 | OPL\_OP(1-2)\_PMS |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 20.0** |
| 初期値 | **6.4** |

- ピッチ変調の周期を指定します。  
- `->6.4Hz` ボタンをクリックすると、値が `6.4` になります。

### PMD

| オートメーション名 | OPL\_OP(1-2)\_PMD |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 100.0** |
| 初期値 | **7.0** |

- ピッチ変調量を指定します。  
- `->7cent` ボタンをクリックすると、値が `7` になります。
- `->14cent` ボタンをクリックすると、値は `14` になります。

## MASKカテゴリ

### MASK

| オートメーション名 | OPL3\_OP(1-4)\_MASK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。  
- 0.5～1でON、0～0.5でOFFになります。

### MMLカテゴリ

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。  
- 詳細は、[MML仕様](/MML-spec.md)をご参照ください。
