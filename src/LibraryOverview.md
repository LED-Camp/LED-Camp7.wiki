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

- .hファイル/その他

|ファイル名|概要|
|----------|----|
|CommonDefine.h|各種定数など|
|Makefile|ビルドスクリプト|
|UserDefine.h|筐体固有のセンサの入力値やモータの出力誤差を修正するためのもの|
|bh1745nuc_reg.h|カラーセンサに搭載されているレジスタのアドレス定義?|
