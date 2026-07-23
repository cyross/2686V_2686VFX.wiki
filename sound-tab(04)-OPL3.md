# OPL3タブ

<p align="center">
  <img alt="OPL3タブ全景" src="images/ui/2686V_opl3.png" width="50%">
</p>

- このタブは、Sound Blaster Pro2 や Sound Blaster 16 などでおなじみ、「**OPL3**」のFM音源部分をシミュレート＋拡張したものです。
- 以下のオリジナルの機能を備えています。
  - オペレータ単位のピッチエンベロープ
  - オペレータ単位のSSGソフトウェアエンベロープ
    - FMP7の仕様に、ループ機能を備えたもの
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
  - SETTINGタブでON/OFFを切り替えられます。

## オートメーション名に付与されるプリセット

| 種別 | 名称 |
| :---: | :---: |
| プリセット | `OPL3 ...` |
| プリセット(オペレーター) | `OPL3 Op(1～4) ...` |

## メイングループ

- ここでは、音源全体に関わる係数を設定できます。

### PRESET

- このでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

### QUALITY

※実機とは違い、ビット深度とサンプリングレートを設定できます。

#### Bit

| オートメーション名 | OPL3 Bit |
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

#### Rate

| オートメーション名 | OPL3 Rate |
| :---: | :---: |
| 値の範囲 | **1 ～ 13** |
| 初期値 | **2**  |

- 内部で処理しているサンプリングレートを指定します。
- 選択できる値は以下のとおりです。

| 2686V値 | 内部再生レート |
| :---: | :---: |
| 1 | 96kHz |
| 2 | 55.5kHz |
| 3 | 49.7kHz |
| 4 | 48kHz |
| 5 | 44.1kHz |
| 6 | 22.5kHz |
| 7 | 16kHz |
| 8 | 12kHz |
| 9 | 11kHz |
| 10 | 8kHz |
| 11 | 5.5kHz |
| 12 | 4kHz |
| 13 | 2kHz |

### ALGORITHM/FEEDBACK

#### Alg

| オートメーション名 | OPL3 Algorithm |
| :---: | :---: |
| 値の範囲 | **0 ～ 6** |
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
      <tr>
        <td align="center">04</td>
        <td align="center">&lt;OPL3-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">&lt;OPL3-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">&lt;OPL3-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPL3_06.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

#### Fb

| オートメーション名 | OPL3 Feedback |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1に掛けるフィードバックを選択できます。

### MASTER VOLUME

#### M.Vol

| オートメーション名 | Master Vol |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **0.0** |

- 全音源共通の音量を設定します。 
- -60dB から 6dB まで設定します。

### MONO/POLY

#### MonoPhonic

| オートメーション名 | Monophony Mode |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると単音演奏(モノフォニック)になります。
- OFFにすると和音演奏(ポリフォニック)になります。
- 0.5～1でON、0～0.5でOFFになります

## オペレーターグループ

- ここでは、オペレーター単位で係数を指定できます。

### 基本パラメータ

#### Mul

| オートメーション名 | OPL3 Op(1-4) MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

- オペレータへの増幅倍率を指定します。
- 1～15の場合は、1倍～15倍になります。
- 0の場合は半分になります。

#### Ar

| オートメーション名 | OPL3 Op(1-4) Register Mode AR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのARです。
- キーを押して最大音量に達するまでの時間を指定します。
- 値が大きくなるほど立ち上がりが早くなります。

#### Dr

| オートメーション名 | OPL3 Op(1-4) Register Mode DR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **0** |

- レジスタモードでのDRです。
- 最大音量に達してからRD1Lに到達するまでの時間を指定します。
- 値が大きくなるほど時間がかかります。

#### Sl

| オートメーション名 | OPL3 Op(1-4) Register Mode SL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのSLです。
- キーを離すまで鳴らし続ける音量の割合を指定します。
- エンベロープがRD1Rを経て、音量がサスティン状態になったときの大きさ
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

#### Rr

| オートメーション名 | OPL3 Op(1-4) Register Mode RR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- レジスタモードでのRRです。
- キーを離してから音が消えるまでの時間を指定します。
- 0が最速で、値が大きくなるほど時間が大きくなります。

#### Tl

| オートメーション名 | OPL3 Op(1-4) Register Mode TL |
| :---: | :---: |
| 値の範囲 | **0 ～ 63** |
| 初期値 | **0** |

- 最大出力量を設定します。
- 0が入力レベルそのままで、63でほぼ無音になります。

#### EgType

| オートメーション名 | OPL3 Op(1-4) EG Type |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ディケイが終了し、サスティン時に入ったときの減衰を指定します。
- ONにすると、サスティン時の減衰は起こりません(持続音)。
- OFFにすると、サスティン時にRRの値による減衰が起こります(減衰音)
- 0.5～1でON、0～0.5でOFFになります。

#### Ksr

| オートメーション名 | OPL3 Op(1-4) KSR |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- これがONになると、音が高くなるにつれて、エンベロープの**変化速度**にオフセットが掛かります。
- オフセットは、OPNA/OPNなどで使われるKSに3(Strong)相当です。
- 0.5～1でON、0～0.5でOFFになります。

#### Ksl

| オートメーション名 | OPL3 Op(1-4) KSL |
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

### SHAPE

#### Eg

| オートメーション名 | OPL3 Op(1-4) EG Shape |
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

### PITCH ENV

- 時間に応じて音の高さを変えられるエンベロープです。
- オペレーター事に設定できます。

#### Enable

| オートメーション名 | OPL3 Op(1-4) PitchEnv Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチエンベロープが有効化されます。
- 0.5～1でON、0～0.5でOFFになります。

#### Ar

| オートメーション名 | OPL3 Op(1-4) PitchEnv Ar |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを押して Atl に達するまでの時間を指定します。
- 単位は秒です。

#### Dr

| オートメーション名 | OPL3 Op(1-4) PitchEnv Dr |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してから Ssl に到達するまでの時間を指定します。
- 単位は秒です。

#### Rr

| オートメーション名 | OPL3 Op(1-4) PitchEnv Rr |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを離してから Rll に達するまでの時間を指定します。
- 単位は秒です。

#### Stl

| オートメーション名 | OPL3 Op(1-4) PitchEnv Stl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押した瞬間のピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Atl

| オートメーション名 | OPL3 Op(1-4) PitchEnv Atl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押して、 Ar 秒経ったときのピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Ssl

| オートメーション名 | OPL3 Op(1-4) PitchEnv Ssl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押したまま変化がなくなったときのピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Rll

| オートメーション名 | OPL3 Op(1-4) PitchEnv Rll |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを離してから Rl 秒経ったときのピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

### SSG SW ENV

- FMP7のSSGエンベロープをもとに、新しい機能をもりこんだ振幅エンベロープです。
- このエンベロープでは、ステップ数を制限したり、繰り返しが可能となっています。
- オペレーター事に設定可能です。

#### Bypass

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv Bypass |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチエンベロープが有効化されます。
- 0.5～1でON、0～0.5でOFFになります。

#### Steps

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv Step |
| :---: | :---: |
| 値の範囲 | **0 ～ 5** |
| 初期値 | **5** |

- エンベロープを実行するポイントを指定します。
- Stepsのポイントに達するとサスティン状態になります。

#### Loop

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv Loop |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、Steps で指定したポイントへ達すると、Loop To で選んだポイントへ戻り、エンベロープを繰り返します。
- 0.5～1でON、0～0.5でOFFになります。

#### Loop To

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv Loop To |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- ループするときに戻るポイントです。
- ループに達するとき、レベルは Loop To で指定したポイントのレベルへ変化します。
  - ループが終了したときは、Steps のレベルへ変化し、サスティンします。

#### Loop Cnt

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv Loop Count |
| :---: | :---: |
| 値の範囲 | **0 ～ 200** |
| 初期値 | **0** |

- ループの繰り返し回数です。
- ループに達するとき、レベルは Loop To で指定したポイントのレベルへ変化します。
  - ループが終了したときは、Steps のレベルへ変化し、サスティンします。
- 0 のときは無限ループします。

#### Stl

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv STL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを押した瞬間のレベル補正値を指定します。

#### R1

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R1 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを押して L1 に達するまでの時間を指定します。
- 単位は秒です。

#### L1

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L1 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを押してから R1 秒後のレベル補正値を指定します。

#### R2

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R2 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L1 から L2 に達するまでの時間を指定します。
- 単位は秒です。

#### L2

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L2 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L1 に到達してから R2 秒後のレベル補正値を指定します。

#### R3

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R3 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L2 から L3 に達するまでの時間を指定します。
- 単位は秒です。

#### L3

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L3 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L2 に到達してから R3 秒後のレベル補正値を指定します。

#### R4

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R4 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L3 から L4 に達するまでの時間を指定します。
- 単位は秒です。

#### L4

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L4 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L3 に到達してから R4 秒後のレベル補正値を指定します。

#### R5

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R5 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L4 から L5 に達するまでの時間を指定します。
- 単位は秒です。

#### L5

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L5 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L4 に到達してから R5 秒後のレベル補正値を指定します。

#### R6

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv R6 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを離してから L6 に達するまでの時間を指定します。
- 単位は秒です。

#### L6

| オートメーション名 | OPL3 Op(1-4) SSG SwEnv L6 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを離してから R6 秒後のレベル補正値を指定します。

### LFO

#### Am

| オートメーション名 | OPL3 Op(1-4) LFO AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、オペレータの波形に振幅変調(LFO)が掛かります。
- 0.5～1でON、0～0.5でOFFになります

#### Ams

| オートメーション名 | OPL3 Op(1-4) LFO AMS |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 20.0** |
| 初期値 | **3.7** |

- 振幅変調の感度を指定します。
- `->3.7Hz` ボタンをクリックすると、値が `3.7` になります。

#### Amd

| オートメーション名 | OPL3 Op(1-4) LFO AMD |
| :---: | :---: |
| 値の範囲 | **0.1 ～ 10.0** |
| 初期値 | **1.0** |

- 振幅変調量を指定します。
- `->1dB` ボタンをクリックすると、値が `1` になります。
- `->4.8dB` ボタンをクリックすると、値は `4.8` になります。

#### Vib

| オートメーション名 | OPL3 Op(1-4) LFO PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、オペレータへのピッチ変調(LFO)が掛かります。
- 0.5～1でON、0～0.5でOFFになります

#### Pms

| オートメーション名 | OPL3 Op(1-4) LFO PMS |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 20.0** |
| 初期値 | **6.4** |

- ピッチ変調の感度を指定します。
- `->6.4Hz` ボタンをクリックすると、値が `6.4` になります。

#### Pmd

| オートメーション名 | OPL3 Op(1-4) LFO PMD |
| :---: | :---: |
| 値の範囲 | **1.0 ～ 100.0** |
| 初期値 | **7.0** |

- ピッチ変調量を指定します。
- `->7cent` ボタンをクリックすると、値が `7` になります。
- `->14cent` ボタンをクリックすると、値は `14` になります。

### MASK

#### Mask

| オートメーション名 | OPL3 Op(1-4) Mask |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。
- 0.5～1でON、0～0.5でOFFになります。

### MML

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
- 詳細は、[MML仕様](MML-spec)をご参照ください。
