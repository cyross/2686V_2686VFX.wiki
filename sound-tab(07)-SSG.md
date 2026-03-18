# SSGタブ

<p align="center">
  <img alt="SSGタブ全景" src="images/ui/2686V_ssg.png" width="50%">
</p>

- このタブは、YM2303やYM2608の**SSG部分**や、ファミコンなどで使われた**PSG**をシミュレート＋拡張したものです。  
- 各パラメーターのうち、スライダーのノブをホバーすると、設定できる値の範囲が分かります。  
  - SETTINGタブでON/OFFを切り替えられます。  

# メイングループ

<p align="center">
  <img alt="SSGタブ・メイングループ" src="images/ui/2686V_ssg_main.png" width="25%">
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

## ADSRカテゴリ

### Bypass ADSR

| オートメーション名 | SSG\_ADSR\_BYPASS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ADSRエンベロープの効果をバイパスします。  
- 0.5～1でON、0～0.5でOFFになります。

### AR

キーを押して最大音量に達するまでの時間を指定します。  

**詳細仕様**

| オートメーション名 | SSG\_AR |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.03** |

- キーを押して最大音量に達するまでの時間を指定します。  
- 単位は秒です。
- 0.03が最速です。

### DR

| オートメーション名 | SSG\_DR |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してからSLに到達するまでの時間を指定します。  
- 単位は秒です。
- 0.0が最速です。

### SL

| オートメーション名 | SSG\_SL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- キーを離すまで鳴らし続ける音量の割合を指定します。  
- エンベロープがDRを経て、音量がサスティン状態になったときの大きです。
- 0.0がアタック時の音量と同じで、1.0だとほぼ無音になります。

### RR

| オートメーション名 | SSG\_RR |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.03** |

- キーを離してから音が消えるまでの時間を指定します。  
- 単位は秒です。
- 0.03が最速です。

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

# ボイスグループ

<p align="center">
  <img alt="ボイスグループ" src="images/ui/2686V_ssg_voice.png">
</p>

- ここでは、出力音に関わる係数を設定できます。

## SHAPEカテゴリ

### Form

出力する波形を選択できます。  

**詳細仕様**

| オートメーション名 | SSG\_WAVEFORM |
| :---: | :---: |
| 値の範囲 | **0 ～ 1** |
| 初期値 | **0** |

- SSGの原波形  
- 選択できる波形は以下の表を参照

| 2686V値 | 原波形 |
| :---: | :---: |
| 0 | パルス波・矩形波 |
| 1 | 三角波・鋸波 |

## TONEカテゴリ

### Tone

矩形波・三角波・鋸波の音量を設定できます。  

**詳細仕様**

| オートメーション名 | SSG\_LEVEL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- 原波形による再生量

## NOISEカテゴリ

### Noise

ノイズの音量を設定できます。  

**詳細仕様**

| オートメーション名 | SSG\_NOISE |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- ノイズの再生量

### Freq

ノイズの周波数を設定できます。  

**詳細仕様**

| オートメーション名 | SSG\_NOISE\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 30000.0** |
| 初期値 | **12000.0** |

- ノイズの周波数

### Noise On Note

ONにすると、「Freq」をベースに、キーを押したときの高さの割合でノイズの周波数を変化させられます。  

**詳細仕様**

| オートメーション名 | SSG\_NOISE\_ON\_NOTE |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- SSG Mpose Freqを基準に、MIDIキーを押すと、そのキーに対する周波数比でノイズ周波数が変わる  
- A4(440Hz)で1.0倍とする  
- 0.5～1でON、0～0.5でOFFになる

### MIXカテゴリ

### Mix

矩形波・三角波・鋸波とノイズの出力割合を変えられます。  

- 0.0ですべて矩形波・三角波・鋸波となり、1.0ですべてノイズとなります。  
- 「Tone」ボタンをクリックすると、Mixが0.0になります。  
- 「Mix」ボタンをクリックすると、Mixが0.5になります。  
- 「Noise」ボタンをクリックすると、Mixが1.0になります。  

**詳細仕様**

| オートメーション名 | SSG\_MIX |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- トーンとノイズのミックス度合い  
- 0.0ですべてトーン、1.0で全てノイズになる

# デューティ比グループ(1)

<p align="center">
  <img alt="デューティ比グループ(1)" src="images/ui/2686V_ssg_duty_preset.png">
</p>

- ここでは、矩形波のデューティ比に関わる係数を設定できます。  
- 「Model」欄で **0** が選択されているときの表示です。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_MODE |
| :---: | :---: |
| 値の範囲 | **0 ～ 1** |
| 初期値 | **0** |

- デューティ比を指定にするか自由設定にするかのフラグ  
- 1の時は指定デューティ比(SSG Duty Presetの値に依る)、0の時は SSG Duty Var の値で再生する

## PARMETERSカテゴリ

### Preset

デューティ比を選択できます。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_PRESET |
| :---: | :---: |
| 値の範囲 | **0 ～ 8** |
| 初期値 | **0** |

- 規定の矩形波のデューティ比リスト  


<details>
<summary>選択できるデューティ比の詳細は、こちらをクリックしてください</summary>

<p align="center">
  <table>
    <thead>
      <tr>
        <th align="center">2686V値</th>
        <th align="center">デューティ比</th>
        <th align="center">比率</th>
        <th align="center">分数</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center">00</td>
        <td align="center">1:1</td>
        <td align="center">0.5</td>
        <td align="center">1/2</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">7:9</td>
        <td align="center">0.4375</td>
        <td align="center">7/16</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">3:5</td>
        <td align="center">0.375</td>
        <td align="center">3/8</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">5:11</td>
        <td align="center">0.3125</td>
        <td align="center">5/16</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">1:3</td>
        <td align="center">0.25</td>
        <td align="center">1/4</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">1:4</td>
        <td align="center">0.2</td>
        <td align="center">1/5</td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">3:13</td>
        <td align="center">0.1875</td>
        <td align="center">3/16</td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">1:7</td>
        <td align="center">0.125</td>
        <td align="center">1/8</td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">1:15</td>
        <td align="center">0.0625</td>
        <td align="center">1/16</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

## INVERTカテゴリ

### Invert Phrase

ONにすると位相が逆転します。  

- デューティ比が「1:3(25%)」のとき、「Invert Phrase」がONだとデューティ比は75%になります。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_INV |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- パルス波の位相を逆転させるフラグ  
- 0.5～1でON、0～0.5でOFFになる

# デューティ比グループ(2)

<p align="center">
  <img alt="デューティ比グループ(2)" src="images/ui/2686V_ssg_duty_ratio.png">
</p>

- ここでは、矩形波のデューティ比に関わる係数を設定できます。  
- 「Model」欄で **1** が選択されているときの表示です。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_MODE |
| :---: | :---: |
| 値の範囲 | **0 ～ 1** |
| 初期値 | **0** |

- デューティ比を指定にするか自由設定にするかのフラグ  
- 1の時は指定デューティ比(SSG Duty Presetの値に依る)、0の時は SSG Duty Var の値で再生する

## PARMETERSカテゴリ

### Ratio

デューティ比を指定します。  

- 単位は**％**です。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_VAR |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 0.5** |
| 初期値 | **0.5** |

- SSG Duty Mode が OFF の時のデューティ比

## INVERTカテゴリ

### Invert Phrase

ONにすると位相が逆転します。  

- デューティ比が0.25のとき、「Invert Phrase」がONだとデューティ比は0.75になります。  

**詳細仕様**

| オートメーション名 | SSG\_DUTY\_INV |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- パルス波の位相を逆転させるフラグ  
- 0.5～1でON、0～0.5でOFFになる

# 三角波グループ(1)

<p align="center">
  <img alt="三角波グループ(1)" src="images/ui/2686V_ssg_tri_ktp.png">
</p>

- ここでは、三角波に関わる係数を設定できます。  
- 「Key Track」のチェックが**ON**の時の表示です。  

**詳細仕様**

| オートメーション名 | SSG\_TRI\_KEYTRK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- 三角波の形状を押しているキーに追随させるか固定させるかのフラグ  
- ONの時は、SSG Tri Manual Freqで指定した周波数で再生する  
- 0.5～1でON、0～0.5でOFFになる

## PARMETERSカテゴリ

(省略)

## PEAKカテゴリ

### Peak

周期中のピークの位置を設定できます。  

- この値が0.0か1.0の時は鋸波になります。  

**詳細仕様**

| オートメーション名 | SSG\_TRI\_PEAK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.5** |

- 三角波の周期内の頂点位置  
- 0.0か1.0を指定すると鋸波になる

# 三角波グループ(2)

<p align="center">
  <img alt="三角波グループ(2)" src="images/ui/2686V_ssg_tri_freq.png">
</p>

- ここでは、三角波に関わる係数を設定できます。  
- 「Key Track」のチェックが**OFF**の時の表示です。  

**詳細仕様**

| オートメーション名 | SSG\_TRI\_KEYTRK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- 三角波の形状を押しているキーに追随させるか固定させるかのフラグ  
- ONの時は、SSG Tri Manual Freqで指定した周波数で再生する  
- 0.5～1でON、0～0.5でOFFになる

## PARMETERSカテゴリ

### Freq

三角波の周期を設定できます。  

**詳細仕様**

| オートメーション名 | SSG\_TRI\_FREQ |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

- SSG Triangle Key TrackがOFFの時に再生させる三角波の周期  
- 単位はHz

## PEAKカテゴリ

### Peak

周期中のピークの位置を設定できます。  

- この値が0.0か1.0の時は鋸波になります。  

**詳細仕様**

| オートメーション名 | SSG\_TRI\_PEAK |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.5** |

- 三角波の周期内の頂点位置  
- 0.0か1.0を指定すると鋸波になる

# ハードウェアエンベロープグループ

<p align="center">
  <img alt="ハードウェアエンベロープグループ" src="images/ui/2686V_ssg_hwenv.png">
</p>

- 波形に変調を掛けられます。

## PARMETERSカテゴリ

### Enable HW Env

ONにすると、波形への変調が効くようになります。  

**詳細仕様**

| オートメーション名 | SSG\_ENV\_ENABLE |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ハードウェアエンベロープの有効化フラグ  
- 0.5～1でON、0～0.5でOFFになる

### Shape

波形を選べます。  

**詳細仕様**

| オートメーション名 | SSG\_ENV\_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- ハードウェアエンベロープの形状  

<details>
<summary>選択できる波形の詳細は、こちらをクリックしてください</summary>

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
        <td align="center">Normal</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Saw Down</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Saw Down & Hold</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Triangle</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_03.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Alternative Saw Down & Hold</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Saw Up</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Saw Up & Hold</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_06.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Triangle Invert</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_07.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">Alternative Saw Up & Hold</td>
        <td align="center">
          <img alt="SE" src="images/se/SEFREQ_08.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Period

波形の周期を設定できます。  

- 値が大きくなるほど周期が**短く**なります。  

**詳細仕様**

| オートメーション名 | SSG\_ENV\_PERIOD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 200.0** |
| 初期値 | **1.0** |

- ハードウェアエンベロープの周期  
- 単位はHz
