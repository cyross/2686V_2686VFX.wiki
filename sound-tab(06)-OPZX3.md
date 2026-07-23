# OPZX7Sタブ

<p align="center">
  <img alt="OPZX7Sタブ全景" src="images/ui/2686V_opzx7.png" width="50%">
</p>

- このタブでは、既存の音源のFM音源部分をマッシュアップした、独自のFM音源規格「**OPZX7S**」をもとに実装しています。
- 「**YM2414**」(OPZ)、「**YMF271-F**」(OPX)、「**YMU786**」(MA-7)、「**YM2128**」(OPS)の要素を盛り込んでいます。
- アルゴリズムは、OPX、MA-7、OPS とオリジナルアルゴリズムを組み合わせたものです。
  - 1OP～6OPを使用したアルゴリズムを選択できます。
- MA-7 のADSRエンベロープ、パンポットを採用しています。
- オペレータパラメータは、OPZ、MA-7、OPS を組み合わせたものです。
  - MUL は、 MA-7 準拠の20種類と、 OPZ 準拠の細かい設定が可能です。
  - DT は、 MA-7 準拠です。
  - MA-7 にあった、 SUS と XOF を搭載しています。
  - KS は、MA-7,OPZ,OPSのものを選択できます。
  - エンベロープは、整数(ハードウェア準拠)と実数での指定が可能です。
- プリセット波形波形は MA-7・OPZ に加えて、オリジナル波形を利用できます。
  - 実際は、YMF825(SD-1)の波形をシミュレートしたものです。
  - さらに、オリジナルの波形を多数追加いたしました。
- 波形として、音声ファイルを利用できます。
  - OPX の外部メモリによるPCMデータ波形機能に則ったものです。
- 波形として、波形メモリファイル( `.wt`, `.wt2` )を利用できます。
  - MA-7 の波形メモリを使用する機能に則ったものです。
- 以下のオリジナルの機能を備えています。
  - OPNA/OPN/OPM にあった効果音モード
  - OPNA にあった SSGハードウェアエンベロープ
  - チャンネル・オペレータ単位で独立したLFO
  - オペレータ単位のピッチエンベロープ
    - 各ステップで指定できるピッチの範囲は -4800セント～4800セントです。
  - オペレータ単位のSSGソフトウェアエンベロープ
    - FMP7の仕様に、ループ機能を備えたもの
  - 11ステップに拡張したSSGソフトウェアエンベロープ
  - 11ステップのSSGソフトウェアピッチエンベロープ
    - 各ステップで指定できるピッチの範囲は -4800セント～4800セントです。
- 一部スライダーのノブにマウスカーソルを合わせると、設定値の範囲が分かります。
  - SETTINGタブでON/OFFを切り替えられます。

## オートメーション名に付与されるプリセット

| 種別 | 名称 |
| :---: | :---: |
| プリセット | `OPZX7 ...` |
| プリセット(オペレーター) | `OPZX7 Op(1～6) ...` |

## メイングループ

- ここでは、音源全体に関わる係数を設定できます。

### PRESET

- このでは、プリセット名が表示されます。
- 初期状態では、 `Init Preset` と表示されます。
- `PRESET` タブでプリセット名を変更すると、その内容で反映されます。

### QUALITY

#### Bit

| オートメーション名 | OPZX7 Bit |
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

| オートメーション名 | OPZX7 Rate |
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

| オートメーション名 | OPZX7 Algorithm |
| :---: | :---: |
| 値の範囲 | **0 ～ 27**  |
| 初期値 | **15** |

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
        <td align="center">&lt;OPX-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">&lt;OPX-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">&lt;OPX-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">&lt;OPX-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_03.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">&lt;OPX-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">&lt;OPX-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">&lt;OPX-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_06.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">&lt;OPX-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_07.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">&lt;OPX-08&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_08.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">09</td>
        <td align="center">&lt;OPX-09&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_09.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">10</td>
        <td align="center">&lt;OPX-10&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_10.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">11</td>
        <td align="center">&lt;OPX-11&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_11.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">12</td>
        <td align="center">&lt;OPX-12&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_12.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">13</td>
        <td align="center">&lt;OPX-13&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_13.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">14</td>
        <td align="center">&lt;OPX-14&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_14.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">15</td>
        <td align="center">&lt;OPX-15&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_15.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">16</td>
        <td align="center">&lt;OPX-16&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_16.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">17</td>
        <td align="center">&lt;OPX-17&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_17.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">18</td>
        <td align="center">&lt;OPX-18&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_18.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">19</td>
        <td align="center">&lt;OPX-19&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_19.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">20</td>
        <td align="center">&lt;OPX-20&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_20.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">21</td>
        <td align="center">&lt;OPX-21&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_21.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">22</td>
        <td align="center">&lt;OPX-22&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_22.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">23</td>
        <td align="center">&lt;OPX-23&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_23.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">24</td>
        <td align="center">&lt;OPX-24&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_24.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">25</td>
        <td align="center">&lt;OPX-25&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_25.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">26</td>
        <td align="center">&lt;OPX-26&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_26.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">27</td>
        <td align="center">&lt;OPX-27&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_27.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">28</td>
        <td align="center">&lt;MA3-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_28.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">29</td>
        <td align="center">&lt;MA3-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_29.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">30</td>
        <td align="center">&lt;MA3-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_30.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">31</td>
        <td align="center">&lt;MA3-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_31.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">32</td>
        <td align="center">&lt;MA3-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_32.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">33</td>
        <td align="center">&lt;MA3-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_33.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">34</td>
        <td align="center">&lt;MA3-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_34.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">35</td>
        <td align="center">&lt;MA3-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX7_35.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

#### Fb

| オートメーション名 | OPZX7 Feedback |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- フィードバックを選択できます。
- **<font color="blue">※アルゴリズム 01/05/07/11/17/21/25 では、OP2 の出力が OP1 へフィードバックされます(その際、FB1 の値が使われます)が、それ以外のアルゴリズムでは、OP1/OP3 の出力に Fb の値が反映されます！</font>**

### PANPOT

#### Enable

| オートメーション名 | OPZX7 Panpot Eable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにするとパンが機能します。
- 0.5～1でON、0～0.5でOFFになります

#### Pan

出力する音の定位を指定します。

| オートメーション名 | OPZX7 Panpot |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **15(C)** |

- 再生のパンポット
- 0 で左(L)、15 で中間(C)、31 で右(R)へ定位
- 「L」ボタンをクリックすると、0 になります。
- 「C」ボタンをクリックすると、15 になります。
- 「R」ボタンをクリックすると、31 になります。

### LFO

#### Freq

| オートメーション名 | OPZX7 LFO Freq |
| :---: | :---: |
| 値の範囲 | **0.1 ～50.0** |
| 初期値 | **5.0** |

- LFOの周期を設定できます。
- 単位は `Hz` です。

#### Delay

| オートメーション名 | OPZX7 LFO Sync Delay |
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

#### ASMRT

| オートメーション名 | OPZX7 LFO AM Smooth Rate |
| :---: | :---: |
| 値の範囲 | **0.005 ～ 0.5** |
| 初期値 | **0.005** |

- 振幅変調の滑らかさを指定します。
- 0.05が一番なめらかになります。
- 0.1ぐらいにして、エッジな効果得るのも有効です。

#### PM Enable

| オートメーション名 | OPZX7 LFO PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにするとピッチ変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります

#### P.SHAPE

| オートメーション名 | OPZX7 LFO PM Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- PM側のLFOの波形を選択します。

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
        <td align="center">Sine</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Saw Up</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Saw Down</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Square</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Triangle</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Sample & Hold</td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Saw Down & One Shot</td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Triangle & One Shot</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

#### Pmd

| オートメーション名 | OPZX7 LFO PMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかなピッチ変調量を指定できます。

#### Pms

| オートメーション名 | OPZX7 LFO PMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細なピッチ変調周期を指定できます。

#### AM Enable

| オートメーション名 | OPZX7 LFO AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- 振幅変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります。

#### A.Shape

| オートメーション名 | OPZX7 LFO AM Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- AM側のLFOの波形を選択します。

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
        <td align="center">Sine</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Saw Up</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Saw Down</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Square</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Triangle</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Sample & Hold</td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Saw Down & One Shot</td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Triangle & One Shot</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

#### Amd

| オートメーション名 | OPZX7 LFO AMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかな振幅変調量を設定できます。

#### Ams

| オートメーション名 | OPZX7 LFO AMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細な振幅変調量を指定できます。

### MONO/POLY

#### MonoPhonic

| オートメーション名 | Monophony Mode |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると単音演奏(モノフォニック)になります。
- OFFにすると和音演奏(ポリフォニック)になります。
- 0.5～1でON、0～0.5でOFFになります

### MASTER VOLUME

#### M.Vol

| オートメーション名 | Master Vol |
| :---: | :---: |
| 値の範囲 | **\-60.0 ～ 6.0** |
| 初期値 | **0.0** |

- 全音源共通の音量を設定します。
- -60dB から 6dB まで設定します。

## オペレーターグループ

- ここでは、オペレーター単位で係数を指定できます。

### 基本パラメータ

#### Mul

| オートメーション名 | OPZX7 Op(1-4) MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 21** |
| 初期値 | **2** |

- オペレータへの増幅倍率を指定します。
- 値が 21 のときは、後述の MUL RATIO を使用します。

| 2686V値・レジスタ値 | 倍率 |
| :---: | :---: |
| 0 | 0.5x |
| 1 | 0.881x |
| 2 | 1.0x |
| 3 | 1.414x |
| 4 | 1.496x |
| 5 | 1.581x |
| 6 | 1.781x |
| 7 | 2.0x |
| 8 | 3.0x |
| 9 | 4.0x |
| 10 | 5.0x |
| 11 | 6.0x |
| 12 | 7.0x |
| 13 | 8.0x |
| 14 | 9.0x |
| 15 | 10.0x |
| 16 | 11.0x |
| 17 | 12.0x |
| 18 | 13.0x |
| 19 | 14.0x |
| 20 | 15.0x |
| 21 | MUL RATIO |

#### M.Ratio

| オートメーション名 | OPZX7 Op(1-4) MUL Ratio |
| :---: | :---: |
| 値の範囲 | **0.50 ～ 27.57** |
| 初期値 | **1.0** |

- OPZ で使用される倍率設定です。
- MUL が 21 のときのみ有効になります。

#### Dt1

| オートメーション名 | OPZX7 Op(1-4) DT1 |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **0** |

- 出力する周波数をずらす割合を指定します。
- 与える値と変化幅の関係は以下の表をご参照ください。

| 2686V値・レジスタ値 | 変化幅 |
| :---: | :---: |
| 0 | ±0%(変更なし) |
| 1 | \-0.8119% |
| 2 | \-0.696% |
| 3 | \-0.579% |
| 4 | \-0.463% |
| 5 | \-0.347% |
| 6 | \-0.231% |
| 7 | \-0.116% |
| 8 | ±0%(変更なし) |
| 9 | \+0.116% |
| 10 | \+0.231% |
| 11 | \+0.347% |
| 12 | \+0.463% |
| 13 | \+0.579% |
| 14 | \+0.696% |
| 15 | \+0.8119% |

#### Dt2

| オートメーション名 | OPZX7 Op(1-4) DT2 |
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

#### Register Mode

| オートメーション名 | OPZX7 Op(1-4) Register Mode Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0(ON)** |

- ONにすると、エンベロープの設定がレジスタ入力モードになります。
- OFFの時は、従来通りのエンベロープ入力になります。
- 0.5～1でON、0～0.5でOFFになります

#### Ar

| オートメーション名 | OPZX7 Op(1-4) Register Mode AR |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **31** |

- キーを押して最大音量に達するまでの時間を指定します。
- 値が大きくなるほど立ち上がりが早くなります。

#### D1r

| オートメーション名 | OPZX7 Op(1-4) Register Mode D1R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- 最大音量に達してからD1lに到達するまでの時間を指定します。
- 値が大きくなるほど時間がかかります。

#### D1l

| オートメーション名 | OPZX7 Op(1-4) Register Mode D1L |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離すまで鳴らし続ける音量の割合を指定します。
- エンベロープがD1rを経て、音量がサスティン状態になったときの大きさ
- 0がアタック時の音量と同じで、15だとほぼ無音になります。

#### D2r

| オートメーション名 | OPZX7 Op(1-4) Register Mode D2R |
| :---: | :---: |
| 値の範囲 | **0 ～ 31** |
| 初期値 | **0** |

- D1lに達成してからの減衰率を設定します。
- 0のときは持続音、値が大きくなると減衰量が上がります。
- D2rでの減衰中にキーリリースされた場合、その段階でRrによる減衰に入ります。

#### Rr

| オートメーション名 | OPZX7 Op(1-4) Register Mode RR |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **15** |

- キーを離してから音が消えるまでの時間を指定します。
- 0が最速で、値が大きくなるほど時間が大きくなります。

#### Tl

| オートメーション名 | OPZX7 Op(1-4) Register Mode TL |
| :---: | :---: |
| 値の範囲 | **0 ～ 63** |
| 初期値 | **0** |

- 最大出力量を設定します。
- 0が入力レベルそのままで、63でほぼ無音になります。

#### Ar(実数)

| オートメーション名 | OPZX7 Op(1-4) AR |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.03** |

- キーを押して最大音量に達するまでの時間を設定します。
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

#### D1r(実数)

| オートメーション名 | OPZX7 Op(1-4) D1R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してからSLに到達するまでの時間を設定します。
- 単位は秒です。
- 0.0が最速です。

#### D2r(実数)

| オートメーション名 | OPZX7 Op(1-4) D2R |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 10.0** |
| 初期値 | **0.0** |

- SLに達成してからの減衰率を設定します。
- 単位は秒です。
- 0.0のときは持続音で、値が大きくなると減衰が速くなります。
- SRでの減衰中にキーリリースされた場合、その段階でRRによる減衰に入ります。

#### D1l(実数)

| オートメーション名 | OPZX7 Op(1-4) D1L |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **1.0** |

- キーを離すまで鳴らし続ける音量の割合を指定します。
- 0.0がアタック時の音量と同じで、1.0だとほぼ無音になります。

#### Rr(実数)

| オートメーション名 | OPZX7 Op(1-4) RR |
| :---: | :---: |
| 値の範囲 | **0.03 ～ 5.0** |
| 初期値 | **0.03** |

- キーを離してから音が消えるまでの時間を指定します。
- 単位は秒です。
- 0.00が最速ですが、音の突然の変化によるノイズを抑えるため、初期値は0.03にしています。

#### Tl(実数)

| オートメーション名 | OPZX7 Op(1-4) TL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 最大出力量を設定します。
- 0.0が入力レベルそのままで、1.0でほぼ無音です。

#### Ks

| オートメーション名 | OPZX7 Op(1-4) KS |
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

#### Sus

| オートメーション名 | OPZX7 Op(1-4) SUS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- これが ON になると、リリースレートがRRの値に関わらず一定となります。
- Sus が ON のときは Rr=5 の時の値(実数のときは 1.5秒)で減衰、OFF のときは従来の Rr の値で減衰します。
- 0.5～1でON、0～0.5でOFFになります。

#### Xof

| オートメーション名 | OPZX7 Op(1-4) XOF |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- これが ON になると、Rrの値に関わらず、キーオフ時点でのレベルを維持します。
- **そのため、キャリアーにこれを ON にすると音が鳴りっぱなしになります。**
- 0.5～1でON、0～0.5でOFFになります。

### PHASE

#### P.OFFSET

| オートメーション名 | OPZX7 Op(1-4) PHASE_OFFSET |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 360.0** |
| 初期値 | **0.0** |

- 波形の位相にオフセットを掛けます。
- 範囲は1周期の間です。
- 単位は度です。

### WAVE SHAPE

#### W.Shape

| オートメーション名 | OPZX7 Op(1-4) WS |
| :---: | :---: |
| 値の範囲 | **0 ～ 28** |
| 初期値 | **0** |

- 音色の波形を指定します。
- 「30: PCM(Audio) File」を選択すると、音声ファイルを波形として使います。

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
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_00.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Half Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_01.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_02.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Quadra Abs Half Sin</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_03.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Alt Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_04.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Alt Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_05.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_06.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Log Saw</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_07.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_08.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">09</td>
        <td align="center">Half Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_09.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">10</td>
        <td align="center">Abs Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_10.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">11</td>
        <td align="center">Quad Abs Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_11.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">12</td>
        <td align="center">Mini Alt Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_12.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">13</td>
        <td align="center">Mini Alt Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_13.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">14</td>
        <td align="center">Half Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_14.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">15</td>
        <td align="center">★★ Wavetable File</td>
        <td align="center">
        </td>
        <td align="center">MA-3では波形メモリのため省略</td>
      </tr>
      <tr>
        <td align="center">16</td>
        <td align="center">Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_16.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">17</td>
        <td align="center">Half Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_17.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">18</td>
        <td align="center">Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_18.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">19</td>
        <td align="center">Quad Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_19.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">20</td>
        <td align="center">Alt Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_20.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">21</td>
        <td align="center">Alt Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_21.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">22</td>
        <td align="center">Quad Half Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_22.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">23</td>
        <td align="center">---</td>
        <td align="center">
        </td>
        <td align="center">MA-7では波形メモリでしたが、15番があるため欠番となっています</td>
      </tr>
      <tr>
        <td align="center">24</td>
        <td align="center">Diagram</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_24.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">25</td>
        <td align="center">Half Diagram</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_25.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">26</td>
        <td align="center">Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_26.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">27</td>
        <td align="center">Quad Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_27.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">28</td>
        <td align="center">Alt Diagram</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_28.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">29</td>
        <td align="center">Alt Quad Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_29.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">30</td>
        <td align="center">Quad Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_30.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">31</td>
        <td align="center">★★ PCM(Audio) File</td>
        <td align="center">
        </td>
        <td align="center">OPX の PCM 波形を利用できます。任意の音声ファイルを波形として使えます。</td>
      </tr>
      <tr>
        <td align="center">32</td>
        <td align="center">[EX000]Alternating Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_32.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">33</td>
        <td align="center">[EX001]Derived Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_33.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">34</td>
        <td align="center">[EX002]Saw Down</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_34.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">35</td>
        <td align="center">[EX003]Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_35.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">36</td>
        <td align="center">[EX004]Saw + Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_36.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">37</td>
        <td align="center">[EX005]Pulse 25%</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_37.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">38</td>
        <td align="center">[EX006]Pulse 12.5%</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_38.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">39</td>
        <td align="center">[EX007]Pulse 6.25%</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_39.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">40</td>
        <td align="center">[EX008]Round Square</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_40.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">41</td>
        <td align="center">[EX009]Impulse Train</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_41.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">42</td>
        <td align="center">[EX010]Comb / Multi-pulse</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_42.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">43</td>
        <td align="center">[EX011]Resonant Saw (Low)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_43.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">44</td>
        <td align="center">[EX012]Resonant Saw (High)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_44.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">45</td>
        <td align="center">[EX013]Resonant Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_45.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">46</td>
        <td align="center">[EX014]Bulb Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_46.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">47</td>
        <td align="center">Double Hump</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_47.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">48</td>
        <td align="center">[EX016]Pseudo Voice Formant 1</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_48.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">49</td>
        <td align="center">[EX017]Pseudo Voice Formant 2</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_49.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">50</td>
        <td align="center">[EX018]Metallic 1</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_50.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">51</td>
        <td align="center">[EX019]Metallic 2</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_51.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">52</td>
        <td align="center">[EX020]Noise-Like</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_52.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">53</td>
        <td align="center">[EX021]PD Resonance</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_53.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">54</td>
        <td align="center">[EX022]PD Resonance High</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_54.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">55</td>
        <td align="center">[EX023]4-Step Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_55.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">56</td>
        <td align="center">[EX024]8-Step Sine</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_56.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">57</td>
        <td align="center">[EX025]Wavefolded Sine (Soft)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_57.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">58</td>
        <td align="center">[EX026]Wavefolded Sine (Hard)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_58.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">59</td>
        <td align="center">[EX027]Bitwise XOR Fractal</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_59.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">60</td>
        <td align="center">[EX028]Bitwise AND Texture</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_60.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">61</td>
        <td align="center">[EX029]Self-Modulated Sine(FB=1)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_61.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">62</td>
        <td align="center">[EX030]Self-Modulated Sine(FB=2)</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_62.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">63</td>
        <td align="center">[EX031]OPZ(TX81Z) W2</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_63.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">64</td>
        <td align="center">[EX032]OPZ(TX81Z) W3</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_64.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">65</td>
        <td align="center">[EX033]OPZ(TX81Z) W4</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_65.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">66</td>
        <td align="center">[EX034]OPZ(TX81Z) W5</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_66.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">67</td>
        <td align="center">[EX035]OPZ(TX81Z) W6</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_67.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">68</td>
        <td align="center">[EX036]OPZ(TX81Z) W7</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_68.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">69</td>
        <td align="center">[EX037]OPZ(TX81Z) W8</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_69.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">70</td>
        <td align="center">[EX038]Cubic Triangle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_70.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">71</td>
        <td align="center">[EX039]Inverse Circle</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_71.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">72</td>
        <td align="center">[EX040]Exponential Spike</td>
        <td align="center">
          <img alt="WS" src="images/OPZX7_ws/OPZX7_ws_72.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
    </tbody>
  </table>
</p>

</details>

##### PCMファイルの扱い

###### PCMファイルのロード

- W.Shapeで「31 ★★ PCM(Audio) File」を選択すると、任意の音声ファイルをFMの波形として利用できます。
- 「PCM」ボタンをクリックすると、波形として使用する音声ファイルを選択できます。
- 音声が鳴る周期は、「FIX」のチェックがオフの時、**MIDIのC3キーを押したときが等速で再生**するようになります。高い音階のキーを押すと、そのぶん再生速度が上がります。
- 「FIX」のチェックを入れると、「FFREQ」値がそのまま再生速度(倍率)になります。
  - 「FFREQ」の値を1.0にすると、等速で再生されます。
  - 2.0にすると倍速再生されます。
- 「PCM」の隣のテキストボックスには、割り当てられたファイル名が入ります。
- 未選択の時やアンロードされた時は、「(Empty)」と表示されます。
- 「X」ボタンをクリックすると、ファイルの割り当てを解除します。
- 読み込まれたファイルの内容は消去されます(アンロードします)。
- **実際の音声ファイルは削除されません。**

###### ※OPZX7PcmPath(0～3)

- OPのPCM音声として割り当てた音声ファイルが保存されているパス
- 設定で示しているサンプルファイルディレクトリからの相対パス

##### 波形メモリファイルの扱い

###### 波形メモリファイルのロード

- W.Shapeで「15 ★★ Wavetable File」を選択すると、任意の波形メモリファイルをFMの波形として利用できます。
- 「WS」ボタンをクリックすると、波形として使用する波形メモリファイルを選択できます。
- 「WS」で鳴らす周期は、「FIX」のチェックがオフの時、**C3キーを押したときが等速で再生**するようになります。高い音階のキーを押すと、そのぶん再生速度が上がります。
- 「WS」の隣のテキストボックスには、割り当てられたファイル名が入ります。
- 未選択の時やアンロードされた時は、「(Empty)」と表示されます。
- 「X」ボタンをクリックすると、ファイルの割り当てを解除します。
- 読み込まれたファイルの内容は消去されます(アンロードします)。
- **実際のファイルは削除されません。**

###### ※OPZX7WtPath(0～3)

- OPの波形メモリファイルが保存されているパス
- 設定で示している波形メモリファイルディレクトリからの相対パス

#### Offset

| オートメーション名 | OPZX7 Op(1-4) PCM Offset |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 2000.0** |
| 初期値 | **0.0** |

- W.Shape として 「31 ★★ PCM(Audio) File」を選択するときのみ表示されます。
- ロードした音声ファイルの再生開始位置を指定します。
- 単位はミリ秒(ms)です。

#### Ratio

| オートメーション名 | OPZX7 Op(1-4) PCM Ratio |
| :---: | :---: |
| 値の範囲 | **0.05 ～ 1.00** |
| 初期値 | **1.0-** |

- W.Shape として 「31 ★★ PCM(Audio) File」を選択するときのみ表示されます。
- ロードした音声ファイルの再生開始長を割合で指定します。
- 開始位置はオフセットを指定したところです。

### SSG HW ENV

#### Env

| オートメーション名 | OPZX7 Op(1-4) SSG Env |
| :---: | :---: |
| 値の範囲 | **0 ～ 8** |
| 初期値 | **0** |

- SSGエンベロープに掛ける波形を指定します。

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

#### Freq

| オートメーション名 | OPZX7 Op(1-4) SSG Env Freq |
| :---: | :---: |
| 値の範囲 | **0.1 ～30.0** |
| 初期値 | **1.0** |

- SSGエンベロープを流す速さを指定します。
- 単位はHzです。

### PITCH ENV

- 時間に応じて音の高さを変えられるエンベロープです。
- オペレーター事に設定できます。

#### Enable

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチエンベロープが有効化されます。
- 0.5～1でON、0～0.5でOFFになります。

#### Ar

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Ar |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを押して Atl に達するまでの時間を指定します。
- 単位は秒です。

#### Dr

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Dr |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 5.0** |
| 初期値 | **0.0** |

- 最大音量に達してから Ssl に到達するまでの時間を指定します。
- 単位は秒です。

#### Rr

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Rr |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを離してから Rll に達するまでの時間を指定します。
- 単位は秒です。

#### Stl

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Stl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押した瞬間のピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Atl

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Atl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押して、 Ar 秒経ったときのピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Ssl

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Ssl |
| :---: | :---: |
| 値の範囲 | **-4800.0 ～ 4800.0** |
| 初期値 | **0.0** |

- キーを押したまま変化がなくなったときのピッチ変調を指定します。
- 単位はセントです。
- 値が大きくなるほど変化が激しくなります。

#### Rll

| オートメーション名 | OPZX7 Op(1-4) PitchEnv Rll |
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

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv Bypass |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチエンベロープが有効化されます。
- 0.5～1でON、0～0.5でOFFになります。

#### Steps

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv Step |
| :---: | :---: |
| 値の範囲 | **0 ～ 5** |
| 初期値 | **5** |

- エンベロープを実行するポイントを指定します。
- Stepsのポイントに達するとサスティン状態になります。

#### Loop

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv Loop |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、Steps で指定したポイントへ達すると、Loop To で選んだポイントへ戻り、エンベロープを繰り返します。
- 0.5～1でON、0～0.5でOFFになります。

#### Loop To

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv Loop To |
| :---: | :---: |
| 値の範囲 | **0 ～ 3** |
| 初期値 | **0** |

- ループするときに戻るポイントです。
- ループに達するとき、レベルは Loop To で指定したポイントのレベルへ変化します。
  - ループが終了したときは、Steps のレベルへ変化し、サスティンします。

#### Loop Cnt

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv Loop Count |
| :---: | :---: |
| 値の範囲 | **0 ～ 200** |
| 初期値 | **0** |

- ループの繰り返し回数です。
- ループに達するとき、レベルは Loop To で指定したポイントのレベルへ変化します。
  - ループが終了したときは、Steps のレベルへ変化し、サスティンします。
- 0 のときは無限ループします。

#### Stl

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv STL |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを押した瞬間のレベル補正値を指定します。

#### R1

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R1 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを押して L1 に達するまでの時間を指定します。
- 単位は秒です。

#### L1

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L1 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを押してから R1 秒後のレベル補正値を指定します。

#### R2

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R2 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L1 から L2 に達するまでの時間を指定します。
- 単位は秒です。

#### L2

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L2 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L1 に到達してから R2 秒後のレベル補正値を指定します。

#### R3

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R3 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L2 から L3 に達するまでの時間を指定します。
- 単位は秒です。

#### L3

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L3 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L2 に到達してから R3 秒後のレベル補正値を指定します。

#### R4

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R4 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L3 から L4 に達するまでの時間を指定します。
- 単位は秒です。

#### L4

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L4 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L3 に到達してから R4 秒後のレベル補正値を指定します。

#### R5

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R5 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- L4 から L5 に達するまでの時間を指定します。
- 単位は秒です。

#### L5

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L5 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- L4 に到達してから R5 秒後のレベル補正値を指定します。

#### R6

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv R6 |
| :---: | :---: |
| 値の範囲 | **0.00 ～ 5.0** |
| 初期値 | **0.00** |

- キーを離してから L6 に達するまでの時間を指定します。
- 単位は秒です。

#### L6

| オートメーション名 | OPZX7 Op(1-4) SSG SwEnv L6 |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- キーを離してから R6 秒後のレベル補正値を指定します。

### LFO

#### Freq

| オートメーション名 | OPZX7 Op(1-4) LFO Freq |
| :---: | :---: |
| 値の範囲 | **0.1 ～50.0** |
| 初期値 | **5.0** |

- LFOの周期を設定できます。
- 単位は `Hz` です。

#### Delay

| オートメーション名 | OPZX7 Op(1-4) LFO Sync Delay |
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

#### PM Enable

| オートメーション名 | OPZX7 Op(1-4) LFO PM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、ピッチ変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります。

#### P.Shape

| オートメーション名 | OPZX7 Op(1-4) LFO PM Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- PM側のLFOの波形を選択します。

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
        <td align="center">Sine</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Saw Up</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Saw Down</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Square</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Triangle</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Sample & Hold</td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Saw Down & One Shot</td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Triangle & One Shot</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

#### Pmd

| オートメーション名 | OPZX7 Op(1-4) LFO PMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかなピッチ変調の周期を指定します。

#### Pms

| オートメーション名 | OPZX7 Op(1-4) LFO PMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細なピッチ変調の周期を指定します。

#### AM Enable

| オートメーション名 | OPZX7 Op(1-4) LFO AM |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- ONにすると、振幅変調が掛かります。
- 0.5～1でON、0～0.5でOFFになります。

#### A.Shape

| オートメーション名 | OPZX7 Op(1-4) LFO AM Shape |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- AM側のLFOの波形を選択します。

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
        <td align="center">Sine</td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Saw Up</td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Saw Down</td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Square</td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Triangle</td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Sample & Hold</td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Saw Down & One Shot</td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Triangle & One Shot</td>
      </tr>
    </tbody>
  </table>
</p>

</details>

### Amd

| オートメーション名 | OPZX7 Op(1-4) LFO AMD |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 大まかな振幅変調量を指定します。

#### Ams

| オートメーション名 | OPZX7 Op(1-4) LFO AMS |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0** |

- 詳細な振幅変調量を指定します。

### FIX

#### Enable

| オートメーション名 | OPZX7 Op(1-4) Fix Enable |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- ONにすると、効果音モード(固定周波数出力)ができます。
- 0.5～1でON、0～0.5でOFFになります。

#### Freq

| オートメーション名 | OPZX7 Op(1-4) Fix Freq |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 8000.0** |
| 初期値 | **440.0** |

効果音モードでの周波数を指定できます。

- 「→ 0」ボタンをクリックすると、FFREQの値を0.0にできます。
- 「→ 0.5」ボタンをクリックすると、FFREQの値を0.5にできます。
- 「→ 1」ボタンをクリックすると、FFREQの値を1.0にできます。
- 「→ 2」ボタンをクリックすると、FFREQの値を2.0にできます。
- 「→ 440」ボタンをクリックすると、FFREQの値を440.0にできます。

### MASK

#### Mask

| オートメーション名 | OPZX7 Op(1-4) Mask |
| :---: | :---: |
| 値の範囲 | **0.0 ～ 1.0** |
| 初期値 | **0.0(OFF)** |

- チェックをONにすると、このオペレータの出力がマスクされます(値が0.0になります)。
- 0.5～1でON、0～0.5でOFFになります。

### MML

- ここでは、「MML」ボタンをクリックすることで、ダイアログに入力した内容が各パラメータに反映されます。
- 詳細は、[MML仕様](MML-spec)をご参照ください。
