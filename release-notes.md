# 更新履歴

<details>
<summary>v2.0.1</summary>

## 機能追加

- 【GLOBAL】パラメータグラフ
  - OPNA/OPN/OPL/OPL3/OPM/OPZX7: 各オペレータグループに設置
    - カーブモードではエンベロープが不完全
  - SSG/WT/RHYTHM/ADPCM/BEEP: メイングループに設置
    - カーブモードではエンベロープが不完全
  - ADVANCED: パラメータ毎に設置
    - この画面では、パラメータグラフからの変更も可
- 【GLOBAL】OPTIONALカテゴリー
- 【OPL3】アルゴリズム追加
- 【GUI】仕切り線

## 仕様変更

- 【GLOBAL】Master Volume の初期値を 0.0dB に変更
- 【GLOBAL】ヘッドルームゲイン の初期値を 0.5 に変更
- 【GLOBAL】ピッチエンベロープのレベルを -2400 ～ 2400 から -4800 ～ 4800 に変更
- 【GLOBAL】FMのSL/D1LとSsgSwEnvのSTL,L1～L5の初期値を変更
- 【GLOBAL】Rate系パラメータの最低値・初期値を0.001に変更(レジスタモードを除く)
- 【GLOBAL】アルゴリズム図の置き換え
- 【OPZX7】実数モードの TL の初期値を 1.0fに変更
- 【CURVE】kの値の範囲を -50.0 ～ 50.0 に変更
- 【OPZX7】Rrの値の最大値を 31 に変更(v2.0.0の記載漏れ)
- 【GUI】ウインドウサイズの調整(縦方向)
  - パラメータグラフ対応のため
- 【GUI】WT,RHYTHMのサイズ調整(縦方向)
- 【GUI】リアルタイムプレビュー切替ボタン位置を固定
- 【GUI】PRESETとSETTINGSの説明を日本語に変更

## 修正

- 【OPZX7】rgEn が反映されていなかっため修正
- 【GLOBAL】エンベロープのRate系の時間がが無限大になるバグを修正(最短0.001秒、最長5秒)
- 【GLOBAL】キーオン時に初期化漏れがあったため修正
- 【FM】Feedbackが十分に効いていないバグを修正
- 他、細かいバグの修正

</details>

<details>
<summary>v2.0.0</summary>

## 機能追加

- 【GLOBAL】アンドゥ・リドゥ
  - SETTINGSタブで履歴消去可能
- 【GLOBAL】各タブのパラメータリセット
- 【FM】パラメータ値をクリップボードにコピー
- 【OPNA】【OPN】【OPM】【OPZX7】Async/Syncボタン
- 【OPNA】【OPM】Pan
- 【OPM】SyncDelay, AMS-EN
- 【OPZX7】オペレータ上のSUS, XOF, Panpot
- 【OPZX7】オペレータ波形として波形メモリ(`.wf`)が利用可能に
- 【OPZX7】細かいMul(Ratio)設定
  - OPZ仕様準拠
  - Mul=21のときに有効
- 【FM】【SSG】【WT】【ADPCM】【RHYTHM】【BEEP】ピッチエンベロープ
  - FMでは、各オペレータに適応
  - 各オペレータに、ピッチエンベロープのEnableスイッチを追加
- 【SSG】【WT】【ADPCM】【BEEP】マルチプル・デチューン
  - OPZX7のマルチプル・デチューンを適応
- 【FM】【SSG】【WT】【ADPCM】【BEEP】SSGソフトウェアエンベロープ(FMP7のエンベロープ定義(拡張)ベース)
  - FMP7のSSGエンベロープ命令をベースに開発
  - ステップ数指定可能
  - 指定ステップ間のループ(繰り返し回数指定可能)
  - FMでは、各オペレータに適応
    - 各オペレータに、エンベロープのEnableスイッチを追加
- 【SSG】【WT】LFO
- 【WT】波形メモリのインポート・エクスポート(テキストファイルでの入出力)
- 【WT】【ADPCM】ADSRバイパス
- 【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】ADSRにSTL(スタートレベル)を追加
- 【WT】段階形式によるカスタム波形の描画(16段階、32段階、64段階, 128段階, 256段階)
  - +と-の2種類があるが、これは+側と-側とで段階が違うことから、パターンを選択するひつようがあるため
- 【RHYTHM】ベロシティ対応
- 【GUI】基本パラメータ以外の表示・非表示切替
  - カテゴリラベルをクリックすると切り替え可能
- 【GLOBAL】ADVANCEDタブ
  - カーブ設定(変化量の詳細設定)

## 機能削除・廃止

- 【GLOBAL】2686VFX
  - 2686Vに開発リソースを集中するため
- 【FX】FXタブ
  - FXの常時表示化のため
- 【FX】FXのRetro Bit Crusher、Retro LFO、Soft Clipper
  - もともと、2686VFX用に用意していたため
- 【FM】Feedback2
  - アルゴリズムによってFBをかけるオペレータを変えるようにした
- 【FM】【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】余分な音量調整
- 【FM】【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】各種エンベロープの「-】0.0」「-】0.03」ボタン
- 【GUI】一部カテゴリ表記

## 仕様変更

- 【OPZX7】OPZX3 → OPZX7
  - MA-7のFMオペレータ仕様を反映したため
- 【FX】FXを常設表示化
- 【FM】FMオペレーターのADSR・TLをRGモードのみに一本化
  - OPZX7を除く
- 【FM】【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】各種エンベロープの最長時間を5秒に統一
- 【FM】【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】AR／RRの下限を0.0に統一
- 【RHYTHM】RRのみからADSRへ変更
- 【OPNA】【OPN】【OPM】【OPZX7】シンクディレイを整数化
  - OPMは 0～127、それ以外は 0～255
- 【OPM】LFO周期(スピード)を整数化
- 【OPZX7】LFOのSpeedを200から50に変更
- 【OPZX7】MULを22段階に変更
  - MA-7準拠
  - MUL=21のときはRatioを使用
- 【OPZX7】DTを15段階に変更
  - MA-7準拠
- 【OPZX7】TLを63段階に変更
  - MA-7準拠
- 【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】ベロシティ対応
- 【GUI】タブの機能ごとの色分け対応
- 【GUI】システムタブをテキスト表示に変更
- 【GUI】プリセット名表示部分の体裁

## 修正

- 【FM】【SSG】【WT】【RHYTHM】【ADPCM】【BEEP】DRが0(レジスタモードのときは最大値)のときに音がすぐに止まるバグを修正
- 【OPNA】【OPN】N88LFOのAMD/AMSを大きくするとブツブツ音になる不具合を修正
- 【WT】雑音が乗る不具合を修正
- 【RHYTHM】OneShotを外してキーを押し続けると、繰り返し時にその音を重ねるバグを修正
- 【GUI】トグルボタンのUI表示を変更(×→塗りつぶし)
- 【GUI】UIのフォントサイズ変更(小さく)
- 【GUI】コンボボックスとドロップダウンのフォントサイズを大きく
- 【GUI】テキストボタンのフォントサイズを大きく
- 【GUI】UIテキストの統一化
- 他、細かいバグの修正

</details>

<details>
<summary>v1.3.2</summary>

- 【2686V】OPLのOP2側のアルゴリズムが反映されていないバグを修正
- 【2686V】プリセットのコメント編集欄で改行が効いていなかったバグを修正
- 【2686V】プリセットテーブルの行をホバーするとコメントが表示される機能を追加
  - 1行128文字/3行を超えると `...` で詰める
- 【2686V】プリセットのコメントを2048文字→4096文字に拡大
- 【2686V】添付プリセットの追加

</details>

<details>
<summary>v1.3.1</summary>

- 【2686V】プリセットテーブルのMode欄が、最後に編集したものと違うバグを修正
- 【2686V】プリセットをロードした時、確実にMode欄のタブに移動するように修正
- 【2686V】FM音源タブのスライダーを右クリックしたときの挙動を廃止
- 【2686V】スライダーでドラッグできるボタンを左ボタンに制限
- 【2686V】OPNA/OPN/OPL/OPL3/OPM/OPZX3タブで1～4(OPLは1～2)キー(テンキーも可)を押すと、それぞれのオペレータのMMLダイアログを表示する機能を追加
- 【2686V】MMLダイアログの編集中にEnterキーを押すと、OKボタンのクリックと同じ効果を得るように対応
- 【2686V】MML(従来モード)の「RAR」「RDR」「RSR」「RRR」「RD1R」「RD2R」を廃止
- 【2686V】MMLの「VIB」「MUL」「EGTYPE」「TL」「DT1」「DT2」にエイリアスを追加
  - VIB: VB, PM
  - MUL: ML
  - EGTYPE: ET
  - TL: O, OL
  - DT1: DT, DTO
  - DT2: DTT
- 【2686V】MMLの書式で、「:」で区切らなくても解析できるようにロジック修正
  - `DR:6` -】 `DR6` or `DR+6`
  - `DT2:2` -】 `DT2+2`
  - `DT1:-3` -】 `DT1-3`
- 【2686V】WAVETABLEで、カスタム波形の設定量を0.1単位にするキーを Alt(Option)キーに変更

</details>

<details>
<summary>v1.3.0</summary>

- 【2686V】【2686VFX】リファクタリング
  - case文のストラテジーパターン化
- 【2686V】SE(OPNA/OPZX3)のエンベロープバグ修正
- 【2686V】SSG-HwEnvのエンベロープバグ修正
- 【2686V】波形メモリに128ステップを追加
- 【2686V】【2686VFX】各行のサイズ調整
- 【2686V】OPNAタブの表示バグ修正
- 【2686V】OPMタブのLFOを実機に合わせる
- 【2686V】OPNAタブのHW LFOを実機に合わせる
- 【2686V】OPNA/OPNタブにソフトウェアLFO(N88BASIC基準)を追加
- 【2686V】OPZX3タブのLFO設定を大幅に見直し
- 【2686V】WAVETABLEのカスタム波形の大幅アップデート
  - カスタム波形の視認性を向上
  - カスタム波形に「256ステップ」を追加
  - カスタム波形の描画ロジックを高速化
  - カスタム波形のスライダーを廃止
  - カスタム波形のスライダー下にあったボタン群を廃止
  - カスタム波形部の下に「Smooth Waveform」ボタンを追加
  - Shift/Ctrl(Command)修飾きーによる値入力補正
- ウインドウの高さを変更
  - OPZX3のパラメータグループが収まらなくなったため

</details>

<details>
<summary>v1.2.6</summary>

- 【2686V】【2686VFX】パニックボタンの追加
- 【2686V】OPL3の波形を見直し
  - 03の名前を修正
  - 07の波形を実機に近いものに置き換え
  - 従来の07とLog SawをEXとして追加
- 【2686V】OPZX3の波形を追加
  - OPZ(TX81Z)の説明書をベースに追加
  - さらに、尖鋭波形のアイデアをGeminiに聞いたときに教えてもらった波形も追加

</details>

<details>
<summary>v1.2.5</summary>

- 【2686V】【2686VFX】画面レイアウトの調整
- 【2686V】RHYTHM,ADPCMからMonophonicトグルボタンを削除
  - RHYTHMはPolyphonicのみ、ADPCMはMonophonicのみの仕様のため
- 【2686V】AR,RR(従来モード)の最小値を0.03から0.00に変更
- 【2686V】AR,RR(従来モード)を 0.00, 0.03 にするボタンを追加
- 【2686V】【2686V】タブオーダーの見直し
- 【2686V】WTカスタム波形の値を +0.1, +0.01, -0.01, -0.1 するボタンを追加

</details>

<details>
<summary>v1.2.0</summary>

- 【2686V】OPL タブに OPLL 対応を追加
  - PMS/PMD/AMS/AMD に OPLL の値を設定するボタンを追加
  - LFO設定を OPL / OPLL に即時に切り替え
- 【2686V】OPL タブに `SUS` パラメータを追加
- 【2686V】各タブにプリセット名を表示する機能を追加
- 【2686V】OPNA/OPN/OPL/OPL3/OPM/OPZX3/SSG/WAVETABLE/RHYTHM/ADPCMのビット深度に「 `7ビット` 」を追加
- 【2686V】FM音源タブにアルゴリズムを図示する機能を追加
  - 添付ファイルにアルゴリズム図の画像ファイルを追加
- 【2686V】リリース中にキーを押したときの音の鳴らせ方を変更
- 【2686V】モノフォニックモードを追加
  - モノフォニックモードとポリフォニックモードを切り替え可能
- 【2686V】PRESETタブを拡張
  - メタデータ部分にファイルパスを表示
  - プリセットテーブルのカラムからファイル名を削除
  - メタデータに `GENRE` (ジャンル)を追加
    - プリセットテーブルのカラムに GENRE を追加
    - クリップボードへのコピーにも対応
  - プリセットファイルを指定可能に変更
    - 保存時にファイル選択ダイアログを表示
  - `Save Preset As` ボタンを追加
- 【2686V】FM音源の設定に依って、無駄に残響音が鳴る問題を軽減
- MacOSビルド対応
  - 拝領したパッチを適応

</details>

<details>
<summary>v1.1.0</summary>

- 【2686V】レジスタモードを搭載
  - 各OPに「RG-EN」トグルボタンを追加(通常:ON)
  - 実機のレジスタに応じた値を入力可能
    - 各パラメータの計算方法にレジスタモード専用のものを追加
  - MMLも、レジスタモードに応じて値の反映先を変更

</details>

<details>
<summary>v1.0.1</summary>

- 【2686V】MMLの対応範囲を追加
  - `AM`,`VIB`,`EGTYPE`,`KS`,`KSR`,`KSL`

</details>

<details>
<summary>v1.0.0</summary>

- 【2686V】【2686VFX】パラメータ間の間隔を調整
- 【2686V】【2686VFX】パラメータ欄の高さを変更
- 【2686V】OPZX3のアルゴリズムとして、MA-3のアルゴリズムを追加
- 【2686V】OPM/OPZX3にFB2を追加
- 【2686V】OPZX3/RYTHM/ADPCMに再生オフセットと再生長の割合設定を追加
- 【2686V】OPNA/OPN/OPL/OPL3/OPM/OPZX3のアルゴリズム表記を変更
- 【2686V】OPZX3で、アルゴリズムに依る未使用OPを非活性化
- 【2686V】 **※破壊的変更** 各FM音源のアルゴリズムのオートメーション名の末尾を `_ALGORITHM` から、 `_ALG` に変更
- 【2686V】 **※破壊的変更** 各FM音源のフィードバックのオートメーション名の末尾を `_FEEDBACK` / `_FEEDBACK2` から、 `_FB1` / `_FB3` に変更
- 【2686V】OPNA/OPN/OPL/OPL3/OPM/OPZX3のフィードバック表記を `FB1`、`FB1/2`、`FB3` に変更
- 【2686V】OPZX3で、MA-3系アルゴリズムを使用した時に想定外の波形になっていた問題を修正
- 【2686V】OPZX3で利用できる波形を大幅増加
  - v0.7.0でオミットした波形も再利用
- Wikiをマニュアルとして利用開始
- 他、細かな修正

</details>

<details>
<summary>v0.7.0</summary>

- 【2686V】UI修正(各設定のカテゴリ表示など)
- 【2686V】OPL/OPL3にPMS/PMD/AMS/PMS追加
- マニュアル内容の整理整頓

</details>

<details>
<summary>v0.6.0</summary>

- 【2686V】【2686VFX】FXタブに「Software LFO」を追加
- 【2686V】プリセットのスキャンの範囲をサブディレクトリにも拡大
- 【2686V】UI修正(各設定のカテゴリ表示など)

</details>

<details>
<summary>v0.5.0</summary>

- 【2686V】SSGとWSのバグを修正
- 【2686V】BEEPに固定波形モードを追加

</details>

<details>
<summary>v0.4.0</summary>

- 【2686V】FM音源部分のバグを駆逐
  - 設定やキーを押す強さによってノイズが乗る問題を解消
- 【2686V】(OPL/OPM/OPZX3)LFOのパラメータを全OP対象・各OP対象で切り分け
- 【2686V】(OPM/OPZX3)全体LFOのパラメータにPMDとAMDを追加
- 【2686V】(OPZX3)PCMロード時の再生速度を調整
- 【2686V】DT/DT1の表記を-3～3に変更
  - 内部では 0～7 のまま
- 【2686V】MMLボタンを押した際にフォーカスがテキストボックスに移るように対応
- 【2686V】【2686VFX】FXタブに2つのエフェクトを追加
  - Filter
  - SoftClipper(tanH)
- 【2686VFX】波形プレビューを追加
- 【2686V】波形プレビューをどのタブでも有効化
- 【2686V】波形プレビューを標準で表示するように変更
- 【2686V】PRESETタブのカラムに `Last Modified` (最終更新日時)を追加
- 【2686V】`BEEP` タブの追加
- オペレーションマニュアルのPDF化
- 軽微バグ修正

</details>

<details>
<summary>v0.3.0</summary>

- 音声出力のバグを多数修正
  - 特にリズム音源とADPCM
- 【2686V】波形プレビューを2種類追加
- 【2686V】仮想MIDIキーボード追加
- 【2686V】プリセットタブに検索を追加
- ABOUTのUIを調整
- ロゴを追加
- マニュアル修正
- 軽微バグ修正

</details>

<details>
<summary>v0.2.0</summary>

- 【2686V】OPM/OPZX3 のパラメータ設定から Feedback2 を削除
- 【2686V】OPZX3 のアルゴリズム見直し
- 【2686V】OPZX3 の各OPに任意のPCMファイルをロードする機能を追加(WSの拡張機能扱い)
- 【2686V】カスタム波形メモリに以下の機能を追加
- 波形メモリ編集画面をホバー・ドラッグすると、その値をツールチップ表示
- 各スライダーに-1.0, -0.5,  0.0,  0.5,  1.0に変更するボタンを追加
- 全スライダーに-1.0,  1.0  に変更するボタンを追加
- Master Volumeの初期値を -3.0dB に変更
- リファクタリング第2弾
- 大幅なモジュール化
- 定数・構造体の分離
- 一部パラメータの設定バグを修正
- マニュアル修正
- 軽微バグ修正

</details>

<details>
<summary>v0.1.0</summary>

- 【2686V】SSGにNoise On Noteモードを追加
- 【2686V】SSGのNoise Freqの範囲を 0 ～ 30000 に変更
- 全体的なUIの変更・コンパクト化
- 一部パラメータの設定バグを修正
- リファクタリング第1弾
- マニュアル修正
- 軽微バグ修正

</details>

<details>
<summary>v0.0.3</summary>

- [2686V]プリセットのメタデータにコメント機能追加
- [2686V]プリセットのメタデータに長さ制限追加
- [2686V]スタンドアロン版同梱

</details>

<details>
<summary>v0.0.2</summary>

- [2686V]ヘッドルーム設定追加

</details>

<details>
<summary>v0.0.1</summary>

- [2686V]初版
- [2686VFX]初版

</details>
