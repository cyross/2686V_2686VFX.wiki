# PRESETタブ

<p align="center">
  <img alt="PRESETタブ全景" src="images/ui/2686V_preset.png" width="50%">
</p>

- このタブでは、プリセットの管理全般を執り行えます。

## プリセットパス

<p align="center">
  <img alt="PRESETタブ・プリセットパス" src="images/ui/2686V_preset_path.png">
</p>

- 現在参照しているプリセットファイルディレクトリです。  
- プリセットはサブディレクトリ内も検索します。  
- プリセットファイルディレクトリは、SETTINGSタブで変更できます。

## 検索ボックス(Search)

<p align="center">
  <img alt="PRESETタブ・検索ボックス" src="images/ui/2686V_preset_search.png" width="50%">
</p>

- プリセットの検索ができます。  
- 「Search」テキストボックスに文字列を記入すると、リストが更新されます。  
- テキストボックスの右側にある赤地の「X」ボタンで検索内容を消去できます。

## プリセットテーブル

<p align="center">
  <img alt="PRESETタブ・プリセットテーブル" src="images/ui/2686V_preset_table.png" width="50%">
</p>

- 読み込み・書き込みたいプリセットを選択できます。  
- リスト中のプリセットをクリックして、後述の「Load Preset」ボタンをクリックすると  
　プリセット情報を読み込めます。  
- リスト中のプリセットをダブルクリックしても同様の操作が可能です。

### コメントツールチップ

- プリセットテーブルの行をホバーする(少々ラグがあります)と、コメントがツールチップとして表示されます。

<p align="center">
  <img alt="PRESETタブ・コメント" src="images/ui/2686V_preset_tooltip.png">
</p>

- 長さや行数が一定数超過した際は詰めて表示されます。

<p align="center">
  <img alt="PRESETタブ・コメント" src="images/ui/2686V_preset_tooltip_length.png">
</p>

<p align="center">
  <img alt="PRESETタブ・コメント" src="images/ui/2686V_preset_tooltip_lines.png">
</p>


## メタデータボックス(Preset Info)

<p align="center">
  <img alt="PRESETタブ・メタデータボックス" src="images/ui/2686V_preset_meta.png" width="50%">
</p>

- プリセットリストテーブルにあるプリセットを選択した時、このエリアにその情報が記載されます。
- プリセットを保存する際、この情報をもとに記録されます。  
- プリセットファイル名は、**「Name」欄に記載されているもの+ .xml** となります。

## 操作ボタン

<p align="center">
  <img alt="PRESETタブ・操作ボタン" src="images/ui/2686V_preset_buttons.png" width="50%">
</p>

### Init Preset ボタン

- すべての音源・エフェクト・メタデータが全て初期値に戻ります。  
  - 実行前に確認のダイアログボックスが表示されます。

### Load Preset ボタン

- 選択したプリセットを、ファイルから読み込みます。  
  - リスト内のプリセットをダブルクリックしても同様です。

### Save Preset ボタン

- メタデータをもとに、音源・エフェクトの情報をXMLファイルに保存します。  
  - なお、同名のファイルが存在している場合、上書き確認のダイアログボックスが表示されます。

### Delete Preset ボタン

- 選択したプリセットファイルを削除します。  
  - 削除前に確認のダイアログボックスが表示されます  
  - 削除すると元に戻りません。

### Refresh Preset List ボタン

- プリセットリストボックスの内容を再作成します。

### Reflect Preset Info ボタン

- 選択したプリセットのメタデータを「メタデータボックス(Preset Info)」に転写します。プリセットを複製するときに便利です。

### Copy Preset Info to Clipboard ボタン

- クリップボードにプリセット情報が転載されます。  
- 転載される内容は以下です。

```PlainText
Preset Name: プリセット名  
Author: 作者  
Version: バージョン  
Comment: コメント  
Genre: ジャンル
Mode: モード(最後に開いた音源タブ名)
```

## 保存できる情報

- PRESETタブで保存する情報は以下となります。

```PlainText
- 以下のタブの全てのオートメーション値  
  - OPNA  
  - OPN  
  - OPL  
  - OPL3  
  - OPM  
  - OPZX3  
  - SSG  
  - WAVETABLE  
  - RHYTHM  
  - ADPCM  
  - BEEP  
  - FX  
- 音声ファイルパス  
  - SETTINGタブで設定しているADPCMファイル保存ディレクトリからの相対パス  
  - 保存対象のタブ  
　　・OPZX3  
　　・RHYTHM  
　　・ADPCM  
- メタデータ  
  - プリセット名  
　　・プリセットファイル名にもなる  
　　・最大512文字  
  - 作者名  
　　・最大128文字  
  - プリセットのバージョン  
　　・最大64文字  
  - コメント  
　　・最大2048文字
  - ジャンル
  　・最大128文字
```
