[<- 3. 処理のタイミングや流れ](https://github.com/LED-Camp/LED-Camp7/wiki/Sequence)&emsp;
[Home ->](https://github.com/LED-Camp/LED-Camp7/wiki/Home)

Astahから生成するコードは`main.cpp`, `LED-Tank.cpp` , `LED-Tank.h`の3ファイルになります。
予めAstah用のtemplateファイルを用意しておき、templateファイルとクラス図、状態遷移図からコンパイル可能なcppファイルを生成します。
以下、自動生成されたコードの一部と実際の状態遷移図を元に解説していきます。
# Astah生成コードに関して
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

ちなみにこの状態遷移図は実際にLED-Camp7の「モデル駆動開発(実践編)」のセッションで行った例題です。LED-Tankの正面に箱を設置している状況から、箱に近づき、箱を黒いエリア(図では青だけど)まで押し、元の位置に帰ってくる動作となります。

(当日資料の一部)
![](./img/example.png)

PUSH状態からRETURN状態への遷移を見てみましょう。

イベントとしてはラインセンサ(白黒を検知する)が黒を検知(センサの値が1を検出)するとPUSH状態からRETURN状態へ遷移しています。PUSHからRETURNまでの処理の流れとしては
1. デューティ比70%で前進するコマンドを呼ぶ(PUSH, entry)
2. 前進しながらエンコーダの値を読み取る(PUSH, do)
3. イベントを検知(黒エリア到達)
4. 停止するコマンドを呼んで1秒待機(PUSH, exit)
5. デューティ比80%で後退するコマンドを呼ぶ(RETURN, entry)
6. 後退しながらエンコーダの値を読み取る(RETURN, do)
7. イベントを検知(元の位置に帰還)
8. STOP状態へ

という風な流れになっています。これをコードで確認してみましょう。
`doTransition`関数の状態CLOSE(CASE_CLOSE)中でPUSH状態に変化させた直後の`//entry`以下からスタートしています(1)。
そして次のサイクル以降で`execState`関数の状態PUSH(CASE_PUSH)の処理が行われます(2)。

`doTransition`関数の状態PUSH(CASE_PUSH)中のif文に着目してください。ここがイベントを検出するところになります。`execState`で処理を継続し、1サイクルごとにこのif文の条件に当てはまるかどうかをチェックしています。状態PUSHのif文の条件部分に状態遷移図の矢印の条件が出現していることがわかると思います。ifの条件に当てはまったら(3)`//exit`以下の退場動作を行い(4)、状態の更新作業を行います。`//action`の直下で状態をRETURN状態に変化させ, RETURN状態のentry(入場動作)を実行します(5)。
そして同様にして次のサイクル以降はRETURN状態の処理(6,7,8)に入る。。。という流れになります。

まとめると、execState関数は状態遷移図の`do`の部分を、doTransionは状態遷移図の`entry`, `exit`, 矢印のイベント検知を行っています。

