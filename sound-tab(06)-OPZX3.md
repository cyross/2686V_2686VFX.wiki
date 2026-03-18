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
  <img alt="OPZX3タブ・メイングループ" src="images/ui/2686V_opzx3_main.png" width="20%">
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

### ALGORITHM/FEEDBACKカテゴリ

### ALG

| オートメーション名 | OPZX3\_ALG |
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
          <img alt="ALG" src="images/alg/ALG_OPZX3_00.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">&lt;OPX-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_01.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">&lt;OPX-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_02.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">&lt;OPX-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_03.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">&lt;OPX-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_04.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">&lt;OPX-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_05.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">&lt;OPX-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_06.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">&lt;OPX-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_07.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">&lt;OPX-08&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_08.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">09</td>
        <td align="center">&lt;OPX-09&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_09.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">10</td>
        <td align="center">&lt;OPX-10&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_10.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">11</td>
        <td align="center">&lt;OPX-11&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_11.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">12</td>
        <td align="center">&lt;OPX-12&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_12.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">13</td>
        <td align="center">&lt;OPX-13&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_13.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">14</td>
        <td align="center">&lt;OPX-14&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_14.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">15</td>
        <td align="center">&lt;OPX-15&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_15.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">16</td>
        <td align="center">&lt;OPX-16&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_16.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">17</td>
        <td align="center">&lt;OPX-17&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_17.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">18</td>
        <td align="center">&lt;OPX-18&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_18.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">19</td>
        <td align="center">&lt;OPX-19&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_19.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">20</td>
        <td align="center">&lt;OPX-20&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_20.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">21</td>
        <td align="center">&lt;OPX-21&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_21.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">22</td>
        <td align="center">&lt;OPX-22&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_22.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">23</td>
        <td align="center">&lt;OPX-23&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_23.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">24</td>
        <td align="center">&lt;OPX-24&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_24.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">25</td>
        <td align="center">&lt;OPX-25&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_25.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">26</td>
        <td align="center">&lt;OPX-26&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_26.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">27</td>
        <td align="center">&lt;OPX-27&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_27.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">28</td>
        <td align="center">&lt;MA3-00&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_28.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">29</td>
        <td align="center">&lt;MA3-01&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_29.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">30</td>
        <td align="center">&lt;MA3-02&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_30.png" width="50%">
          </td>
      </tr>
      <tr>
        <td align="center">31</td>
        <td align="center">&lt;MA3-03&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_31.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">32</td>
        <td align="center">&lt;MA3-04&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_32.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">33</td>
        <td align="center">&lt;MA3-05&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_33.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">34</td>
        <td align="center">&lt;MA3-06&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_34.png" width="50%">
        </td>
      </tr>
      <tr>
        <td align="center">35</td>
        <td align="center">&lt;MA3-07&gt;</td>
        <td align="center">
          <img alt="ALG" src="images/alg/ALG_OPZX3_35.png" width="50%">
        </td>
      </tr>
    </tbody>
  </table>
</p>

</details>

**・※基本的には、アルゴリズムの構成にかかわらず、常時FB1/FB3の値が反映されます！**

### FB1/2

| オートメーション名 | OPZX3\_FB1 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP1に掛けるフィードバックを選択できます。  
- **<font color="blue">※アルゴリズム 01/05/07/11/17/21/25 では、OP2 の出力が OP1 へフィードバックされます(その際、FB1 の値が使われます)が、それ以外のアルゴリズムでは、常時 OP1 の出力に FB1 の値が反映されます！</font>**

### FB3

| オートメーション名 | OPZX3\_FB3 |
| :---: | :---: |
| 値の範囲 | **0 ～ 7** |
| 初期値 | **0** |

- OP3に掛けるフィードバックを選択できます。  
- **<font color="blue">※アルゴリズム 01/05/07/11/17/21/25 では FB3 の値が無効になりますが、アルゴリズムの構成にかかわらず、常時 OP3 の出力に FB3 の値が反映されます！</font>**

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

<p align="center">
  <img alt="パラメータグループ" src="images/ui/2686V_opzx3_params.png" width="20%">
</p>

- ここでは、オペレーター単位で係数を指定できます。

## PARMETERSカテゴリ

### MUL

| オートメーション名 | OPZX3\_OP(1-4)\_MUL |
| :---: | :---: |
| 値の範囲 | **0 ～ 15** |
| 初期値 | **1** |

- オペレータへの増幅倍率を指定します。  
- 1～15の場合は、1倍～15倍になります。
- 0の場合は半分になります。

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
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_00.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">01</td>
        <td align="center">Half Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_01.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">02</td>
        <td align="center">Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_02.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">03</td>
        <td align="center">Quadra Abs Half Sin</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_03.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">04</td>
        <td align="center">Alt Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_04.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">05</td>
        <td align="center">Alt Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_05.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">06</td>
        <td align="center">Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_06.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">07</td>
        <td align="center">Log Saw</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_07.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">08</td>
        <td align="center">Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_08.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">09</td>
        <td align="center">Half Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_09.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">10</td>
        <td align="center">Abs Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_10.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">11</td>
        <td align="center">Quad Abs Pudding Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_11.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">12</td>
        <td align="center">Mini Alt Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_12.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">13</td>
        <td align="center">Mini Alt Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_13.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">14</td>
        <td align="center">Half Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_14.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">15</td>
        <td align="center">---</td>
        <td align="center">
        </td>
        <td align="center">MA-3では波形メモリのため省略</td>
      </tr>
      <tr>
        <td align="center">16</td>
        <td align="center">Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_16.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">17</td>
        <td align="center">Half Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_17.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">18</td>
        <td align="center">Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_18.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">19</td>
        <td align="center">Quad Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_19.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">20</td>
        <td align="center">Alt Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_20.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">21</td>
        <td align="center">Alt Abs Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_21.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">22</td>
        <td align="center">Quad Half Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_22.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">23</td>
        <td align="center">---</td>
        <td align="center">
        </td>
        <td align="center">MA-3では波形メモリのため省略</td>
      </tr>
      <tr>
        <td align="center">24</td>
        <td align="center">Diagram</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_24.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">25</td>
        <td align="center">Half Diagram</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_25.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">26</td>
        <td align="center">Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_26.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">27</td>
        <td align="center">Quad Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_27.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">28</td>
        <td align="center">Alt Diagram</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_28.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">29</td>
        <td align="center">Alt Quad Abs Half Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_29.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">30</td>
        <td align="center">Quad Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_30.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">31</td>
        <td align="center">PCM(Audio) File</td>
        <td align="center">
        </td>
        <td align="center">任意の音声ファイルを波形として利用</td>
      </tr>
      <tr>
        <td align="center">32</td>
        <td align="center">[EX000]Alternating Abs Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_32.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">33</td>
        <td align="center">[EX001]Derived Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_33.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">34</td>
        <td align="center">[EX002]Saw Down</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_34.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">35</td>
        <td align="center">[EX003]Saw Up</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_35.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">36</td>
        <td align="center">[EX004]Saw + Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_36.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">37</td>
        <td align="center">[EX005]Pulse 25%</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_37.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">38</td>
        <td align="center">[EX006]Pulse 12.5%</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_38.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">39</td>
        <td align="center">[EX007]Pulse 6.25%</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_39.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">40</td>
        <td align="center">[EX008]Round Square</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_40.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">41</td>
        <td align="center">[EX009]Impulse Train</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_41.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">42</td>
        <td align="center">[EX010]Comb / Multi-pulse</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_42.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">43</td>
        <td align="center">[EX011]Resonant Saw (Low)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_43.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">44</td>
        <td align="center">[EX012]Resonant Saw (High)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_44.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">45</td>
        <td align="center">[EX013]Resonant Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_45.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">46</td>
        <td align="center">[EX014]Bulb Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_46.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">47</td>
        <td align="center">Double Hump</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_47.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">48</td>
        <td align="center">[EX016]Pseudo Voice Formant 1</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_48.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">49</td>
        <td align="center">[EX017]Pseudo Voice Formant 2</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_49.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">50</td>
        <td align="center">[EX018]Metallic 1</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_50.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">51</td>
        <td align="center">[EX019]Metallic 2</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_51.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">52</td>
        <td align="center">[EX020]Noise-Like</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_52.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">53</td>
        <td align="center">[EX021]PD Resonance</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_53.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">54</td>
        <td align="center">[EX022]PD Resonance High</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_54.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">55</td>
        <td align="center">[EX023]4-Step Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_55.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">56</td>
        <td align="center">[EX024]8-Step Sine</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_56.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">57</td>
        <td align="center">[EX025]Wavefolded Sine (Soft)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_57.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">58</td>
        <td align="center">[EX026]Wavefolded Sine (Hard)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_58.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">59</td>
        <td align="center">[EX027]Bitwise XOR Fractal</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_59.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">60</td>
        <td align="center">[EX028]Bitwise AND Texture</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_60.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">61</td>
        <td align="center">[EX029]Self-Modulated Sine(FB=1)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_61.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">62</td>
        <td align="center">[EX030]Self-Modulated Sine(FB=2)</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_62.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">63</td>
        <td align="center">[EX031]OPZ(TX81Z) W2</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_63.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">64</td>
        <td align="center">[EX032]OPZ(TX81Z) W3</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_64.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">65</td>
        <td align="center">[EX033]OPZ(TX81Z) W4</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_65.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">66</td>
        <td align="center">[EX034]OPZ(TX81Z) W5</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_66.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">67</td>
        <td align="center">[EX035]OPZ(TX81Z) W6</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_67.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">68</td>
        <td align="center">[EX036]OPZ(TX81Z) W7</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_68.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">69</td>
        <td align="center">[EX037]OPZ(TX81Z) W8</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_69.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">70</td>
        <td align="center">[EX038]Cubic Triangle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_70.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">71</td>
        <td align="center">[EX039]Inverse Circle</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_71.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
      <tr>
        <td align="center">72</td>
        <td align="center">[EX040]Exponential Spike</td>
        <td align="center">
          <img alt="WS" src="images/opzx3_ws/opzx3_ws_72.png" width="100px" height="50px">
        </td>
        <td align="center"></td>
      </tr>
    </tbody>
  </table>
</p>

</details>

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
- 詳細は、[MML仕様](/MML-spec.md)をご参照ください。
