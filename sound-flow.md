# 音の流れ

本プラグインでは、以下の流れで音声を作成しております

## 全体の流れ

### 2686V

```PlainText
<MIDI Input> -> 
　[ <音源タブ内処理> -> <ヘッドルーム確保> -> <FXタブ内処理> ] ->
　　<Audio Output>
```
### 2686VFX

```PlainText
<Audio Input>  -> [ <FXタブ内処理> ] -> <Audio Output>
```

## エフェクトの流れ

エフェクトは、以下のように処理されます。

```PlainText
<Audio Input>  -> [ <Filter> -> <Software LFO(Retro LFO)> ->
　<Tremolo> -> <Vibrator> -> <Modern Bit Crusher> ->
　　<Retro Bit Crusher> -> <Delay> -> <Reverb> -> <Soft Clipper>
　　　 ] -> <Audio Output>
```
