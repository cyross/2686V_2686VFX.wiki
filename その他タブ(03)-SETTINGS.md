・その他設定を管理します。

・「Load Setting」でファイルに保存した設定を読み込んで反映させます

・「Save Setting」で設定をファイルに保存できます

・「Save Current Setting as Default」ボタンを押すと、現在の設定が次回プラグインを開いたときの設定となります。

・SETTINGタブで保存する情報は以下となります。

**・壁紙のファイルパス(絶対パス)**  
**・壁紙の表示モード**  
**・プリセットファイルの保存ディレクトリ(絶対パス)**  
**・ADPCMファイルの保存ディレクトリ(絶対パス)**  
**・音源パラメータのスライドホバーによる範囲表示制御フラグ**  
**・ヘッドルームを確保するかどうかのフラグ**  
**・ヘッドルーム確保時に使用するゲイン量**  
**・仮想MIDIキーボードの表示状態**

## 

## 壁紙

・「Wallpaper」で画像ファイルを指定すると、プラグインの背景を変えることができます。

・また、「Mode」コンボボックスで、画像の表示形態を変えることができます。

・例として、Adobe Fireflyで作成した以下の画像を使用します。

![alt](https://github.com/cyross/2686V-Operation-Manual/blob/main/Assets/img/wp/wp_sample0.png)

### 

### Stretch

![](https://github.com/cyross/2686V-Operation-Manual/blob/main/Assets/img/wp/wp_sample1.png)

・画像を画面に収まるように縦横ともに拡大・縮小させて表示します。

### Fill

![](https://github.com/cyross/2686V-Operation-Manual/blob/main/Assets/img/wp/wp_sample2.png)

・画像の縦横比を守りながら、拡大・縮小表示させます。  
　画像の比率によっては背景が被ることがあります。

### Fit

![](https://github.com/cyross/2686V-Operation-Manual/blob/main/Assets/img/wp/wp_sample3.png)

・「Fit」：「Fill」と同様ですが、逆に背景が見切れることがあります。  
・見切れた場所は、背景のブラー映像が後ろに表示されます。

### Original

![](https://github.com/cyross/2686V-Operation-Manual/blob/main/Assets/img/wp/wp_sample4.png)

・元の画像の解像度のまま、中心に貼り付けます。

## ヘッドルーム確保

・本プラグインで和音を鳴らしたりすると、大音量となったり非常にゆがんだ音になることがございます。  
・そのため、本プラグインでは、FXタブに通す前にヘッドルームを確保しています。  
・ヘッドルーム確保をOFFにすることはできますが、出力に対する利用者の健康などに対する問題は**自己責任**でお願いいたします！