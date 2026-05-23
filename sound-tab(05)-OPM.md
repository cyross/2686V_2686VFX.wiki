# OPMタブ

<p align="center">
  <img alt="OPMタブ全景" src="images/ui/2686V_opm.png" width="50%">
</p>

- このタブは、Sharp X1 や Sharp X68000などでおなじみ、「**YM2151**」のFM音源部分をシミュレート＋拡張したものです。
- 以下のオリジナルの機能を備えています。
  - オペレータ単位のピッチエンベロープ
  - オペレータ単位のSSGソフトウェアエンベロープ
    - FMP7の仕様に、ループ機能を備えたもの
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
  - SETTINGタブでON/OFFを切り替えられます。

# メイングループ

<p align="center">
  <img alt="OPMタブ・メイングループ" src="images/ui/2686V_opm_main.png" width="20%">
</p>

- ここでは、音源全体に関わる係数を設定できます。

## PRESET

- このでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

## QUALITY

※実機とは違い、ビット深度とサンプリングレートを設定できます。

### Bit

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

### Rate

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

## ALGORITHM/FEEDBACK

### Alg

| オートメーション名 | OPM  Algorithm |
| :---: | :---: |
| 値の範囲 | **0 ～ 7**  |
| 初期値 | **7**  |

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
        <td align="center">0</td>
        <td align="center">&lt;OPM-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">&lt;OPM-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">&lt;OPM-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">&lt;OPM-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_03.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">&lt;OPM-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">&lt;OPM-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">&lt;OPM-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_06.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">&lt;OPM-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPNA_OPN_OPM_07.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Fb

| オートメーション名 | OPM Feedback |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1(ALG=2 のときは OP3) に掛けるフィードバックを選択できます。

## PAN

### Pan

出力する音の定位を指定します。

| オートメーション名 | OPNA Pan |
| :---: | :---: |
| 値の範囲 | **-1 ～ 1** |
| 初期値 | **0(C)** |

- 再生のパンポット
- -1 で左(L)、0 で中間(C)、1 で右(R)へ定位
- 「L」ボタンをクリックすると、-1 になります。
- 「C」ボタンをクリックすると、0 になります。
- 「R」ボタンをクリックすると、1 になります。

## HW LFO

### Freq

| オートメーション名 | OPM LFO Freq |
| :---: | :---: |
| 値の範囲 | **0 ～ 255** |
| 初期値 | **0** |

- LFOの周期を設定できます。

### As Ratio

| オートメーション名 | OPM LFO AM Smooth Rate |
| :---: | :---: |
| 値の範囲 | **0.005 ～ 0.5** |
| 初期値 | **0.005** |

- 振幅変調の滑らかさを指定します。
- 0.05が一番なめらかになります。
- 0.1ぐらいにして、エッジな効果得るのも有効です。

### Delay

| オートメーション名 | OPM LFO Sync Delay |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- キーを押してから変調が掛かるまでの時間を設定します。
- ディレイ期間中はLFOが掛かりません。
- ディレイが終了するときに、周期がリセットされてLFOが掛かり始めます。
- 0 を指定した時は、キーを押すタイミングに依存しません。
- 1 を指定した時は、キーを押した瞬間に周期がリセットされてLFOが掛かり始めます。
- 「Async」ボタンをクリックすると、Delay が 0 になります。
- 「Sync」ボタンをクリックすると、Delay が 1 になります。

### PM Enable

| オートメーション名 | OPM LFO PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにするとピッチ変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります

### P.Shape

| オートメーション名 | OPM LFO PM Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- PMに掛ける波形を選択します。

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
        <td align="center">Noise</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Pms

| オートメーション名 | OPM LFO PMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **6** |

- LFO位相変調度制御
- 値と変化量の対応リストは以下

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

### Pmd

| オートメーション名 | OPM LFO PMD |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- LFO位相変動深度

### AM Enable

| オートメーション名 | OPM LFO AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- LFOでの振幅(音量)変化をさせるフラグ
- 0.5～1でON、0～0.5でOFFになる

### A.SHAPE

| オートメーション名 | OPM LFO EG_SHAPE |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- AMに掛ける波形を選択します。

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
        <td align="center">Saw Down</td>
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
        <td align="center">Noise</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Ams

| オートメーション名 | OPM LFO AMS |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- LFO振幅感度制御

### Amd

| オートメーション名 | OPM LFO AMD |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- LFO振幅深度

## MONO/POLY

### MonoPhonic

| オートメーション名 | Monophony Mode |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると単音演奏(モノフォニック)になります。
- OFFにすると和音演奏(ポリフォニック)になります。
- 0.5～1でON、0～0.5でOFFになります

## MASTER VOLUME

### M.Vol

| オートメーション名 | Master Vol |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **\-3.0** |

- 全音源共通の音量を設定します。 
- -60dB から 6dB まで設定します。

# オペレーターグループ

<p align="center">
  <img alt="パラメータグループ" src="images/ui/2686V_opm_params.png" width="20%">
</p>

- ここでは、オペレーター単位で係数を指定できます。

## 基本パラメータ

### Mul

| オートメーション名 | OPM Op(1-4) Mul |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

- オペレータへの増幅倍率を指定します。
- 1～15の場合は、1倍～15倍になります。
- 0の場合は半分になります。

### Dt1

| オートメーション名 | OPM Op(1-4) Dt1 |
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

### Dt2

| オートメーション名 | OPM Op(1-4) Dt2 |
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

### Ar

| オートメーション名 | OPM Op(1-4) Register Mode AR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **31** |

- キーを押して最大音量に達するまでの時間を指定します。
- 値が大きくなるほど立ち上がりが早くなります。

### D1r

| オートメーション名 | OPM Op(1-4) Register Mode D1R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- 最大音量に達してからD1lに到達するまでの時間を指定します。
- 値が大きくなるほど時間がかかります。

### D1l

| オートメーション名 | OPM Op(1-4) Register Mode D1L |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離すまで鳴らし続ける音量の割合を指定します。
- エンベロープがD1rを経て、音量がサスティン状態になったときの大きさ
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

### D2r

| オートメーション名 | OPM Op(1-4) Register Mode D2R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- D1lに達成してからの減衰率を設定します。
- 0のときは持続音、値が大きくなると減衰量が上がります。
- D2rでの減衰中にキーリリースされた場合、その段階でRrによる減衰に入ります。

### Rr

| オートメーション名 | OPM Op(1-4) Register Mode RR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離してから音が消えるまでの時間を指定します。
- 0が最速で、値が大きくなるほど時間が大きくなります。

### Tl

| オートメーション名 | OPM Op(1-4) Register Mode TL |
| :---: | :---: |
| 値の範囲 | **0 ～ 127** |
| 初期値 | **0** |

- 最大出力量を設定します。
- 0が入力レベルそのままで、127でほぼ無音になります。

### Ks

| オートメーション名 | OPM Op(1-4) KS |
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

## FIX

### Enable

| オートメーション名 | OPM Op(1-4) Fix Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、効果音モード(固定周波数出力)ができます。
- 0.5～1でON、0～0.5でOFFになります。

### Freq

| オートメーション名 | OPM Op(1-4) Fix Freq |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

効果音モードでの周波数を指定できます。

- 「Freq → 0Hz」ボタンをクリックすると、Freq の値を0.0にできます。
- 「Freq → 4400Hz」ボタンをクリックすると、Freq の値を440.0にできます。

## MASK

### Mask

| オートメーション名 | OPM Op(1-4) Mask |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。
- 0.5～1でON、0～0.5でOFFになります。

### MML

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
- 詳細は、[MML仕様](MML-spec)をご参照ください。
