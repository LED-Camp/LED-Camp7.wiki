[<- 4. 処理のタイミングや流れ](https://github.com/LED-Camp/LED-Camp7/wiki/Sequence)&emsp;
[Home ->](https://github.com/LED-Camp/LED-Camp7/wiki/Home)
# Astahによって生成されるコードの説明
Astahから生成するコードは`main.cpp`, `LED-Tank.cpp` , `LED-Tank.h`の3ファイルになります。
予めAstah用のtemplateファイルを用意しておき、templateファイルとクラス図、状態遷移図からコンパイル可能なcppファイルを生成します。
以下、自動生成されたコード(LED-Tank.cpp)の一部と実際の状態遷移図を元に解説していきます。
## Astahから実際に生成されるコード
```C
void LEDTank::execState(){
  switch(this->state){
  case STATE_STOP:
    rangingDistance=controller->getRanging();
    break;
  case STATE_CLOSE:
    controller->getPosition(&distance, &angle);
    rangingDistance=controller->getRanging();
    break;
  case STATE_PUSH:
    controller->detectBlack(&lineL,&lineC,&lineR);
    controller->getPosition(&distance, &angle);
    break;
  case STATE_RETURN:
    controller->getPosition(&distance, &angle);
    break;
  default:
    break;
  }
}

void LEDTank::doTransition(unsigned long event){
  this->_beforeState = this->state;
  switch(this->state){
  case _STATE_INITIAL:
    this->state = STATE_CLOSE;
    //entry
    controller->changeDriveMode(FORWARD, 70);
    printf("CLOSE\n");
    controller->positionReset();
    break;
  case STATE_STOP:
    break;
  case STATE_CLOSE:
    if(((event & E_CHANGE_RANGING) != 0) && (this->rangingDistance < 5.0)){
      // exit
      controller->changeDriveMode(STOP, 0);
      sleep(1);
      //action
      this->state = STATE_PUSH;
      //entry
      controller->changeDriveMode(FORWARD, 70);
      printf("PUSH\n");
    }
    break;
  case STATE_PUSH:
    if(((event & E_CHANGE_LINE) != 0) && (
                                          this->lineC == 1 &&
                                          this->lineL == 1 &&
                                          this->lineR == 1)){
      // exit
      controller->changeDriveMode(STOP, 0);
      sleep(1);
      //action
      this->state = STATE_RETURN;
      //entry
      controller->changeDriveMode(BACKWARD, 80);
      printf("RETURN\n");
    }
    break;
  case STATE_RETURN:
    if(((event & E_CHANGE_DISTANCE) != 0) && (this->distance < 0)){
      // exit

      //action
      this->state = STATE_STOP;
      //entry
      controller->changeDriveMode(STOP, 0);
      printf("STOP\n");
    }
    break;
  default:
    break;
  }
}
```
![](./img/state_machine.png)

### 状態遷移図と実際の動きを見比べてみる
この状態遷移図は実際にLED-Camp7の「モデル駆動開発(実践編)」のセッションで行った例題です。LED-Tankの正面に箱を設置している状況から、箱に近づき、箱を黒いエリア(図では青だけど)まで押し、元の位置に帰ってくる動作となります。

(当日資料の一部)
![](./img/example.png)
全ての動作をトレースすると記述量が膨大になるので、PUSH状態からRETURN状態への遷移に絞ってみてみます。

イベントとしてはラインセンサ(白黒を検知する)が黒を検知(センサの値が1を検出)するとPUSH状態からRETURN状態へ遷移しています。PUSHからRETURNまでの処理の流れとしては、

「前進しラインセンサが床の黒色を検知したら一旦停止」
1. デューティ比70%で前進するコマンドを呼ぶ(PUSH, entry)
2. 前進しながらエンコーダの値を読み取る(PUSH, do)
3. イベントを検知(黒エリア到達)
4. 停止するコマンドを呼んで1秒待機(PUSH, exit)
「エンコーダの値から進んだ分だけ後退」
5. デューティ比80%で後退するコマンドを呼ぶ(RETURN, entry)
6. 後退しながらエンコーダの値を読み取る(RETURN, do)
7. イベントを検知(元の位置に帰還)
8. STOP状態へ

という風な流れになっています。
### 実際のコードをみてみる
これをコードで確認してみましょう。
`doTransition`関数の状態CLOSE(CASE_CLOSE)中でPUSH状態に変化させた直後の`//entry`以下からスタートしています(1)。
そして次のサイクル以降で`execState`関数の状態PUSH(CASE_PUSH)の処理が行われます(2)。

`doTransition`関数の状態PUSH(CASE_PUSH)中のif文に着目してください。ここがイベントを検出するところになります。`execState`で処理を継続し、1サイクルごとにこのif文の条件に当てはまるかどうかをチェックしています。状態PUSHのif文の条件部分に状態遷移図の矢印の条件が出現していることがわかると思います。ifの条件に当てはまったら(3)`//exit`以下の退場動作を行い(4)、状態の更新作業を行います。`//action`の直下で状態をRETURN状態に変化させ, RETURN状態のentry(入場動作)を実行します(5)。
そして同様にして次のサイクル以降はRETURN状態の処理(6,7,8)に入る。。。という流れになります。

まとめると、execState関数は状態遷移図の`do`の部分を、doTransionは状態遷移図の`entry`, `exit`, 矢印のイベント検知を行っています。

## 自走モードと実験モードとの違いについて
実験モードとは開発中にセンサ類の動作確認を行うためのモードで、状態遷移図による自動運転ではなく操作者が自由にLED-Tankを操作できるモードです。
いままで自走モードの状態遷移図(コードではexecStateとdoTransition関数)の解説をしましたが、実験モードに当たるコードは以下の部分になります。
`#ifdef EXPERIMENTAL_USE` 〜 `#endif` の部分は`EXPERIMENTAL_USE`というマクロ定数が定義されていればその間にあるコードを読み取り、定義されていなかったら無視されます。EXPERIMENTAL_USEというマクロ定数が定義されているか否かで動的にLED-Tank.cppの状態遷移を自走モード用か実験モード用か変化させています。コンパイル時に`-D EXPERIMENTAL_USE` を指定することでマクロ定数の定義を行うことができ、実際どう使われているかは、Makefileを参照してください。
```C
#ifdef EXPERIMENTAL_USE
void LEDTank::execState_for_experiment(){
  controller->getPosition(&distance, &angle);
  switch(this->_state){
  case STATE_FORWARD:
    break;
  case STATE_INIT:
    break;
  case STATE_STOP:
    break;
  case STATE_BACKWARD:
    break;
  case STATE_LEFT:
    break;
  case STATE_RIGHT:
    break;
  default:
    break;
  }
}

//実験用ステートマシン

#define OUTPUT_ 80
void LEDTank::doTransition_for_experiment(unsigned long event){
  this->_beforeState = this->state;

  switch(this->state){
  case _STATE_INITIAL:
    this->state = STATE_STOP;

    //entry
    controller->reset();
    controller->changeDriveMode(STOP, 0);

    printf("STOP\n");

    break;
  case STATE_FORWARD:
    if(((event & E_DOWN) != 0) ){
      this->state = STATE_STOP;
      controller->changeDriveMode(STOP, OUTPUT_);
      printf("STOP\n");
    }
    else if(((event & E_LEFT) != 0) ){
      this->state = STATE_LEFT;
      controller->changeDriveMode(CW, OUTPUT_);
      printf("LEFT\n");
    }
    else if(((event & E_RIGHT) != 0) ){
      this->state = STATE_RIGHT;
      controller->changeDriveMode(CCW, OUTPUT_);
      printf("RIGHT\n");
    }
    break;
  case STATE_BACKWARD:
    if(((event & E_RIGHT) != 0) ){
      this->state = STATE_RIGHT;
      controller->changeDriveMode(CCW, OUTPUT_);
      printf("RIGHT\n");
    }
    else if(((event & E_LEFT) != 0) ){
      this->state = STATE_LEFT;
      controller->changeDriveMode(CW, OUTPUT_);
      printf("LEFT\n");
    }
    else if(((event & E_UP) != 0) ){
      this->state = STATE_STOP;
      controller->changeDriveMode(STOP, OUTPUT_);
      printf("STOP\n");
    }
    break;
  case STATE_LEFT:
    if(((event & E_DOWN) != 0) ){
      this->state = STATE_BACKWARD;
      controller->changeDriveMode(BACKWARD, OUTPUT_);
      printf("BACKWARD\n");
    }
    else if(((event & E_RIGHT) != 0) ){
      this->state = STATE_STOP;
      controller->changeDriveMode(STOP, OUTPUT_);
      printf("STOP\n");
    }
    break;
  case STATE_RIGHT:
    if(((event & E_DOWN) != 0) ){
      this->state = STATE_BACKWARD;
      controller->changeDriveMode(BACKWARD, OUTPUT_);
      printf("BACKWARD\n");
    }
    else if(((event & E_LEFT) != 0) ){
      this->state = STATE_STOP;
      controller->changeDriveMode(STOP, OUTPUT_);
      printf("STOP\n");
    }
    break;
  case STATE_STOP:
    if(((event & E_UP) != 0) ){
      this->state = STATE_FORWARD;
      controller->changeDriveMode(FORWARD, OUTPUT_);
      printf("FORWARD\n");
    }
    else if(((event & E_DOWN) != 0) ){
      this->state = STATE_BACKWARD;
      controller->changeDriveMode(BACKWARD, OUTPUT_);
      printf("BACKWARD\n");
    }
    else if(((event & E_RIGHT) != 0) ){
      this->state = STATE_RIGHT;
      controller->changeDriveMode(CCW, OUTPUT_);
      printf("RIGHT\n");
    }
    else if(((event & E_LEFT) != 0) ){
      this->state = STATE_LEFT;
      controller->changeDriveMode(CW, OUTPUT_);
      printf("LEFT\n");
    }
    break;
  default:
    break;
  }
}
#endif
```
doTransition関数をみてください。どの状態でも処理内容あまり変わりません。
十字キーが押されたかどうかのイベントフラグは
```
if((event & E_UP) != 0)
if((event & E_DOWN) != 0)
if((event & E_RIGHT) != 0)
if((event & E_LEFT) != 0)
```
これらのif文で行っています。
例えば今の状態がSTOP(停止)状態なら
- 押されたキーが↑なら前進(FORWARD)
- 押されたキーが↓なら後退(BACKWARD)
- 押されたキーが→なら反時計回り(CCW)
- 押されたキーが←なら時計回り(CW)

するようになります。
各種センサの値のログはEvent.cpp内に記述しています。

