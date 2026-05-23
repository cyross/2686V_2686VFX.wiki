# OPNタブ

<p align="center">
  <img alt="OPNタブ全景" src="images/ui/2686V_opn.png" width="50%">
</p>

- このタブは、PC-9801シリーズの「PC-9801-26」などでおなじみ、「**YM2203**」のFM音源部分をシミュレート＋拡張したものです。
- 以下のオリジナルの機能を備えています。
  - N88-BASIC仕様のLFO
  - オペレータ単位のピッチエンベロープ
  - オペレータ単位のSSGソフトウェアエンベロープ
    - FMP7の仕様に、ループ機能を備えたもの
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
  - SETTINGタブでON/OFFを切り替えられます。

# メイングループ

<p align="center">
  <img alt="OPNタブ・メイングループ" src="images/ui/2686V_opna_main.png" width="20%">
</p>

- ここでは、音源全体に関わる係数を設定できます。

## PRESET

- このでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

## QUALITY

※実機とは違い、ビット深度とサンプリングレートを設定できます。

### Bit

| オートメーション名 | OPN Bit |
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

### Rate

| オートメーション名 | OPN Rate |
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

## ALGORITHM/FEEDBACK

### Alg

| オートメーション名 | OPN Algorithm |
| :---: | :---: |
| 値の範囲 | **0 ～ 7**  |
| 初期値 | **0** |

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
        <td align="center">&lt;OPN-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">&lt;OPN-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">&lt;OPN-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">&lt;OPN-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_03.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">&lt;OPN-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">&lt;OPN-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">&lt;OPN-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_06.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">&lt;OPN-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_07.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Fb

| オートメーション名 | OPN  Feedback |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1(ALG=2 のときは OP3) に掛けるフィードバックを選択できます。

## N88 LFO

- N88BASICで使われていた「ソフトウェアLFO」を実現するためのパラメータ群です。

### Speed

| オートメーション名 | OPN N88 LFO Speed |
| :---: | :---: |
| 値の範囲 | **0 ～ 16383** |
| 初期値 | **0** |

- LFOの速度を設定します。

### Shape

| オートメーション名 | OPN N88 LFO Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 5** |
| 初期値 | **0** |

- LFOの波形を選択します。
- AM,PMともに同じ波形を利用します。

<details>
<summary>選択できる波形の詳細は、こちらをクリックしてください</summary>

<p align="center">
  <table>
    <thead>
      <tr>
        <th align="center">2686V値</th>
        <th align="center">波形</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td align="center">00</td>
        <td align="center">Saw Up</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Square</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Triangle</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Sample & Hold</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Saw Down & One Shot</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Triangle & One Shot</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### As Ratio

| オートメーション名 | OPN N88 LFO AM Smooth Rate |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 0.50** |
| 初期値 | **0.00** |

- 振幅変調の滑らかさを指定します。
- 0.05が一番なめらかになります。
- 0.1ぐらいにして、エッジな効果得るのも有効です。

### Delay

| オートメーション名 | OPN N88 LFO Sync Delay |
| :---: | :---: |
| 値の範囲 | **0 ～ 255** |
| 初期値 | **0** |

- キーを押してから変調が掛かるまでの時間を設定します。
- ディレイ期間中はLFOが掛かりません。
- ディレイが終了するときに、周期がリセットされてLFOが掛かり始めます。
- 0 を指定した時は、キーを押すタイミングに依存しません。
- 1 を指定した時は、キーを押した瞬間に周期がリセットされてLFOが掛かり始めます。
- 「Async」ボタンをクリックすると、Delay が 0 になります。
- 「Sync」ボタンをクリックすると、Delay が 1 になります。

### PM Enable

| オートメーション名 | OPN N88 LFO PM Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにするとピッチ変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります

### Pmd

| オートメーション名 | OPN N88 LFO PMD |
| :---: | :---: |
| 値の範囲 | **-127 ～ 127** |
| 初期値 | **0** |

- ピッチ変調の深さを設定できます。

### Pms

| オートメーション名 | OPN N88 LFO PMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **0** |

- ピッチ変調の感度を設定できます。

### AN Enable

| オートメーション名 | OPN N88 LFO AM Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- 振幅変調を掛けます。
- 0.5～1でON、0～0.5でOFFになります。

### Amd

| オートメーション名 | OPN N88 LFO AMD |
| :---: | :---: |
| 値の範囲 | **-127 ～ 127** |
| 初期値 | **0** |

- 振幅変調の深さを設定できます。

## MASTER VOLUME

### M.Vol

| オートメーション名 | Master Vol |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **\-3.0** |

- 全音源共通の音量を設定します。
- -60dB から 6dB まで設定します。

## MONO/POLY

### MonoPhonic

| オートメーション名 | Monophony Mode |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると単音演奏(モノフォニック)になります。
- OFFにすると和音演奏(ポリフォニック)になります。
- 0.5～1でON、0～0.5でOFFになります

# オペレーターグループ

<p align="center">
  <img alt="パラメータグループ" src="images/ui/2686V_opn_params.png" width="20%">
</p>

- ここでは、オペレーター単位で係数を指定できます。

## 基本パラメータ

### MUL

| オートメーション名 | OPN Op(1-4) MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

- オペレータへの増幅倍率を指定します。
- 1～15の場合は、1倍～15倍になります。
- 0の場合は半分になります。

### DT

| オートメーション名 | OPN Op(1-4) DT |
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

### Ar

| オートメーション名 | OPN Op(1-4) Register Mode AR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **31** |

- キーを押して最大音量に達するまでの時間を指定します。
- 値が大きくなるほど立ち上がりが早くなります。

### Dr

| オートメーション名 | OPN Op(1-4) Register Mode DR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- 最大音量に達してからSlに到達するまでの時間を指定します。
- 値が大きくなるほど時間がかかります。

### Sl

| オートメーション名 | OPN Op(1-4) Register Mode SL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離すまで鳴らし続ける音量の割合を指定します。
- エンベロープがDrを経て、音量がサスティン状態になったときの大きさ
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

### Sr

| オートメーション名 | OPN Op(1-4) Register Mode SR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- Slに達成してからの減衰率を設定します。
- 0のときは持続音、値が大きくなると減衰量が上がります。
- Srでの減衰中にキーリリースされた場合、その段階でRrによる減衰に入ります。

### Rr

| オートメーション名 | OPN Op(1-4) Register Mode RR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離してから音が消えるまでの時間を指定します。
- 0が最速で、値が大きくなるほど時間が大きくなります。

### Tl

| オートメーション名 | OPN Op(1-4) Register Mode TL |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- 最大出力量を設定します。
- 0がエンベロープそのままで、127でほぼ無音になります。

### Ks

| オートメーション名 | OPN Op(1-4) KS |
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

## N88 LFO

### AMS

振幅変調周期を選択できます。

**詳細仕様**

| オートメーション名 | OPNA N88AMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **0** |

- 振幅変調の詳細な値を設定します。

## FIX

### Enable

| オートメーション名 | OPN Op(1-4) Fix Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、効果音モード(固定周波数出力)ができます。
- 0.5～1でON、0～0.5でOFFになります。

### Freq

| オートメーション名 | OPN Op(1-4) Fix Freq |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

効果音モードでの周波数を指定できます。

- 「Freq → 0Hz」ボタンをクリックすると、Freq の値を0.0にできます。
- 「Freq → 4400Hz」ボタンをクリックすると、Freq の値を440.0にできます。

## MASK

### Mask

| オートメーション名 | OPN Op(1-4) Mask |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。
- 0.5～1でON、0～0.5でOFFになります。

### MML

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
- 詳細は、[MML仕様](MML-spec)をご参照ください。
