# 2686V/2686VFX オペレーションマニュアル

<p align="center">
  <img alt="2686Vロゴ" src="images/logo.png" width="25%">
</p>

<p align="right">
(C)2026 CYROSS
</p>

## <font color="red">注意とお詫び</font>

### v1.2.6 以前をご利用の皆様へ(2026.03.15)

- v1.3.0 で破壊的な変更が行われたため、**v1.2.6以前に作成されたプリセットを読み込んだ際、OPNA/OPN/OPM/OPZX3のLFOの設定が正常に反映ません**。恐れ入りますが、一旦読み込んだ後に、改めてLFOの設定のほど、よろしくお願いいたします。

### v0.7.0 以前をご利用の皆様へ(2026.03.07)

- v1.0.0 で破壊的な変更が行われたため、**v0.7.0以前に作成されたプリセットを読み込んだ際、アルゴリズム・フィードバックが反映されません**。恐れ入りますが、一旦読み込んだ後に、改めてアルゴリズム・フィードバックの設定のほど、よろしくお願いいたします。

## 目次

<details>
<summary>目次</summary>

- 概要
  - [はじめに](/2686V-2686VFX-Operation-manual.md#はじめに)
  - [対応機種](/2686V-2686VFX-Operation-manual.md#対象機種)
  - [プラグイン規格](/2686V-2686VFX-Operation-manual.md#プラグイン規格)
  - [プラグインバージョン](/2686V-2686VFX-Operation-manual.md#プラグインバージョン)
  - [動作確認済みDAW](/2686V-2686VFX-Operation-manual.md#動作確認済みDAW)
  - [構成](/2686V-2686VFX-Operation-manual.md#構成)
  - [インストール方法](/2686V-2686VFX-Operation-manual.md#インストール方法)
  - [アンインストール方法](/2686V-2686VFX-Operation-manual.md#アンインストール方法)
  - [起動方法](/2686V-2686VFX-Operation-manual.md#起動方法)
  - [ライセンス](/2686V-2686VFX-Operation-manual.md#ライセンス)
  - [禁止事項](/2686V-2686VFX-Operation-manual.md#禁止事項)
  - [免責事項](/2686V-2686VFX-Operation-manual.md#免責事項)
  - [利用許諾](/2686V-2686VFX-Operation-manual.md#利用許諾)
  - [商標について](/2686V-2686VFX-Operation-manual.md#商標について)
- [画面構成](/ui-structure.md)
- [どの音源が鳴るのか](/where-sounds.md)
- [音の流れ](/sound-flow.md)
- 音源タブ
  - [OPNAタブ](/sound-tab(01)-OPNA.md)
  - [OPNタブ](/sound-tab(02)-OPN.md)
  - [OPLタブ](/sound-tab(03)-OPL.md)
  - [OPL3タブ](/sound-tab(04)-OPL3.md)
  - [OPMタブ](/sound-tab(05)-OPM.md)
  - [OPZX3タブ](/sound-tab(06)-OPZX3.md)
  - [SSGタブ](/sound-tab(07)-SSG.md)
  - [WAVETABLEタブ](/sound-tab(08)-WAVETABLE.md)
  - [RHYTHMタブ](/sound-tab(09)-RHYTHM.md)
  - [ADPCMタブ](/sound-tab(10)-ADPCM.md)
  - [BEEPタブ](/sound-tab(11)-BEEP.md)
- その他タブ
  - [FXタブ](/alt-tab(01)-FX.md)
  - [PRESETタブ](/alt-tab(02)-PRESET.md)
  - [SETTINGSタブ](/alt-tab(03)-SETTINGS.md)
  - [ABOUTタブ](/alt-tab(04)-ABOUT.md)
- [2686VFX](/2686VFX.md)
- [MML仕様](/MML-spec.md)
- [更新履歴](/release-notes.md)
- [参考文献](/references.md)

</details>

## はじめに

- 本プラグインは、80年代～90年代のFM音源やPSG音源などを楽しめるように、当方のつたない技術とAI(Gemini3Pro)の協力によって作られたVSTです。
- ただし、100％の再現は諦めており、「なるべく当時の音源で鳴らしたいという願望が形になった」というスタンスで展開しております(そのため、「Noise On Note」モードや、「OPZX3」といったオリジナルの機能・音源も存在しています)。

## 対象機種

- Windows 10以降(64ビットのみ)
- Intel系のみ
  - Arm非対応

## プラグイン規格

- VST3(バージョン3.8)

## プラグインバージョン

- 最新は v1.3.2 です。

## 動作確認済みDAW

- Steinberg Cubase Pro 15 (Windows)
- Image-Line FL Studio 2025 V25.2.4 (Windows)

## 構成

- 本プラグインは、以下のファイルで構成されています。

```plaintext
- 2686V.vst3 : シンセプラグイン「2686V」
- 2686VFX.vst3 : エフェクトプラグイン「2686V」
- 2686V.exe : 2686V のスタンドアロンプログラム
- Readme.md : 簡易ドキュメント
- COPYINF.txt : GPLv3ライセンス条項
- Assets : アセットファイルフォルダ
  - 2686V
    - Presets                 : 初期プリセットファイルフォルダ
      - OPLL Roms             : OPLLのROMプリセット音色(ご利用に関しては、必ず「"OPLL Roms" フォルダ内のプリセットに関して」をご確認ください！)
      - SSG Drums             : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイルのもとになったプリセットファイル群
      - WT Samples            : 波形メモリの参考用プリセットファイル群
      - SSG RHYTHM Sample.xml : リズム音源サンプル用のプリセットです。
      - Tekitou PSG.xml       : 適当に作った、参考用PSGプリセットです。
    - Resources               : リソースファイル(**フォルダ名や中のファイルは絶対に変更・編集・削除しないでください！**)
    - Samples                 : 初期サンプル(音声)ファイルフォルダ
      - Noise Close HiHat.wav : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
      - Noise Open HiHat.wav  : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
      - Noise Snare.wav       : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
      - SSG Cymbal.wav        : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
      - SSG Kick.wav          : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
      - SSG Perc.wav          : "SSG RHYTHM Sample.xml" で使用するドラムサンプルファイル
    - sample_bg.png : サンプル用壁紙
```

### 添付のプリセットファイルについて

- `OPLL Roms` フォルダ内プリセット以外の添付のプリセットファイルは、全て **無断転載厳禁** でお願いいたします(作品へのご利用・改変は自由です)。

#### `OPLL Roms` フォルダ内のプリセットに関して

- `OPLL Roms` フォルダ内のプリセットに関しましては、Plogue の David 氏が GitHub 上で公開されている `Copyright free OPLL(x) ROM patches` のパッチデータを参考にしています。
- これらのパッチデータは、`CC BY-SA` の元で公開されていますので、これらのプリセットにつきまては、`CC BY-SA 4.0` の下で再配布・再利用が可能です。
  - [CC-BY SA 4.0 (English)](https://creativecommons.org/licenses/by-sa/4.0/deed.en)
  - [CC-BY SA 4.0 (日本語)](https://creativecommons.org/licenses/by-sa/4.0/deed.ja)

### 添付のサンプルファイルについて

- 添付のサンプルファイルは、全て **無断転載厳禁** でお願いいたします(作品へのご利用・改変は自由です)。

### 添付プリセット・サンプルのご利用について

- 添付プリセット・サンプル(特に明記されているもの以外)のご利用に関して、著者への事前申請や著作権表記は必要ございませんが、**一度ご連絡をいただくと著者が喜びます**ので、是非ご連絡のほど、よろしくお願いいたします。

## インストール方法

- アーカイブファイルを展開すると、「構成」で示したファイルが作成されますので、以下のように操作します。

### 2686V.vst3, 2686VFX.vst3

- VST3フォルダ内にコピーします
  - VST3フォルダは大体以下の場所にあります
    - `C:\Program Files\Common Files\VST3`
  - **VST3フォルダ内へのコピーには管理者権限が必要です**

### Assetsフォルダ

- `Assets`フォルダの直下に `2686V` フォルダがありますので、このファイルを**ドキュメントフォルダの直下**に**必ず**コピーしてください

### 2686V.exe

- 適当なフォルダにコピーしてください
- 以上で、インストールは完了です。
- あとは、DAWを立ち上げればプラグインを検知して利用可能となります。
 
## アンインストール方法

- VST3フォルダ内にある2686V.vst3, 2686VFX.vst3を削除すればアンインストールは完了です。
 
## 起動方法

### 2686V.vst3・2686VFX.vst3

- DAWを立ち上げて、トラックやエフェクト枠に「2686V」「2686VFX」を差し込んでください。
- 詳細な立ち上げ方は、DAWの使用に則ってください。

### 2686V.exe

- エクスプローラーで「2686V.exe」をダブルクリックしてください。

## ライセンス

- 2686V.vst3と2686VFX.vst3には GPLv3 (GNU General Public License v3) が適用されます。
- そのため、本ファイルを再配布するとき、以下のGithubのリンクを添付する必要があります。

https://github.com/cyross/2686V_2686VFX

```PlainText
Copyright (C) 2026 CYROSS

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version
This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program; if not, see <http://www.gnu.org/licenses>. 

Additional permission under GNU GPL version 3 section 7

If you modify this Program, or any covered work, by linking or combining it with 2686V/2686VFX (or a modified version of that library), containing parts covered by the terms of MIT, the licensors of this Program grant you additional permission to convey the resulting work. {Corresponding Source for a non-source form of such a combination shall include the source code for the parts of 2686V/2686VFX used as well as that of the covered work.}
```

## 禁止事項

- 本ソフトウェア、または本ソフトウェアに含まれる素材ファイル等を、著作者を偽って再配布すること、および著作者の許諾なく商用製品として販売することを禁じます（GPLv3の規定に基づく著作権表示の改変・削除は認められません）。

## 利用許諾

- 本ソフトウェアを使用して制作された楽曲・効果音等の音声作品については、商用・非商用を問わず、ロイヤリティフリー（無料）で自由にご利用いただけます。 本ソフトウェアを利用して生成・創作された作品の著作権は、その作品の制作者（利用者ご本人）に帰属します。

## 免責事項

- 本ソフトウェアは現状のまま提供されます。 本ソフトウェアを利用したことによって生じた、いかなる損害、不利益、トラブル等について、著者は一切の責任を負わないものとします。

## 商標について

- VST is a trademark of Steinberg Media Technologies GmbH.
