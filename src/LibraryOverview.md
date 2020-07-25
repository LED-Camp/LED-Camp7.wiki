[<- 2. ディレクトリ構造](https://github.com/LED-Camp/LED-Camp7/wiki/DirectoryStructure)&emsp;
[4. 処理のタイミングや流れ ->](https://github.com/LED-Camp/LED-Camp7/wiki/Sequence)
# API概要
## 依存関係

```tree
main
├ Controller
│   ├ ColorSensor
│   │   └ bh1745nuc
│   ├ LineSensor
│   ├ Position
│   ├ RangingSensor
│   └ TwinWheelDriver
│        └ Motor
├ Event
│   └ Controller
│          ├ ...
│           ...
└ LEDTank
     └ Controller
           ├ ...
            ...
```

## プログラムとその簡単な説明
以下のプログラムに付随する.hは変数や関数が定義されているだけなので説明は割愛します。
- .cpp/.cファイル

|ファイル名|概要|
|----------|----|
|*ColorSensor.cpp|カラーセンサの値を返却。|
|Controller.cpp|*印のWrapperモジュール。各種モジュールの全体統括。|
|Event.cpp|Controllerで管理している各種センサの状態などを監視し、変化によってイベントフラグを立てる。|
|LEDTank.cpp|有限状態機械。Eventモジュールによって各種イベントを検知するとTankの状態を変化させる。状態によってモータの出力を変化させる。|
|*LineSensor.cpp|白黒センサの値を返却。|
|Motor.cpp|モータ一つに対して、PWMパルスを送信。|
|*Position.cpp|左右のエンコーダの回転数から実際に移動した距離や回転角度を返却。|
|*RangingSensor.cpp|距離センサの値を返却。|
|*TwinWheelDriver.cpp|Motorモジュールを使用して左右のモータの回転速度を制御し、前進、後退、回転など、Motorよりも抽象度が高い制御を行う。|
|bh1745nuc.c|ベンダ公開のカラーセンサモジュールライブラリ。|
|main.cpp|メインルーティン。|
|vl53l0x_api.c|距離センサのライブラリ(ライセンスの関係上gitで公開できなかったのでローカルに各自コピーしてくる必要あり)|
|vl53l0x_platform.c|距離センサのライブラリ(ライセンスの関係上gitで公開できなかったのでローカルに各自コピーしてくる必要あり)|

- .hファイル/その他

|ファイル名|概要|
|----------|----|
|CommonDefine.h|各種定数など|
|Makefile|ビルドスクリプト|
|UserDefine.h|筐体固有のセンサの入力値やモータの出力誤差を修正するためのもの|
|bh1745nuc_reg.h|カラーセンサに搭載されているレジスタのアドレス定義?|
|vl53l0x_api.h|距離センサのライブラリヘッダ(ライセンスの関係上gitで公開できなかったのでローカルに各自コピーしてくる必要あり)|
|vl53l0x_platform.h|距離センサのライブラリヘッダ(ライセンスの関係上gitで公開できなかったのでローカルに各自コピーしてくる必要あり)|

Astahによって生成されるファイルは`LEDTank.cpp`, `LEDTank.h`, `main.cpp`,です(後述[5. Astah生成コードの概要と関連性](https://github.com/LED-Camp/LED-Camp7/wiki/AboutAstahCode))。
それ以外のファイルは事前に用意しておいたものを使用します。

## API説明
基本的にはController.hを見てもらえれば、ざっとどんなAPIが存在するのか把握できるかと思います。
|関数名|引数|戻り値|概要|
|-------|------|--------|-----|
|positionReset|void|void|エンコーダで計測した移動距離と回転角度を0.0に初期化する。|
|getPosition| float* distance, float* angle|void|エンコーダで計測した移動距離と回転角度を引数のポインタに格納する。|
|changeDriveMode|Mode mode, int pwmDuty|void|mode(FORWARD, BACKWARD, CW, CCW)とduty比からモータを回転方向や回転速度などを変更する。|
|getRanging|void|float|距離センサの値を取得する。|
|getColorValue|uint16_t* red, uint16_t* green, uint16_t* blue, uint16_t* clear|void|カラーセンサで取得したRGBC値を引数のポインタに格納する。|
|getColor|uint16_t red, uint16_t green, uint16_t blue, uint16_t* color|void|引数で指定したRGB値から判定される色情報をポインタ(color)に格納する。|
|detectBlack|boot* left, vool* center, bool* right|void|左、中央、右に配置されたラインセンサの値(0=白, 1=黒)を読み取りそれぞれ引数のポインタに値を格納する。|
