[<- 1.ハードウェア構成](https://github.com/LED-Camp/LED-Camp7/wiki/Specification)&emsp;
[3. API概要 ->](https://github.com/LED-Camp/LED-Camp7/wiki/LibraryOverview)
# LED-Tank内のディレクトリ構造
```tree
LED-Camp7/
      ├ code/
      ├ hardware/
      │      ├ 3DModel/
      │      └ 回路図/
      ├ model/
      └ template/
 ```
- *`code`/ : LEDTankのメインルーチンと各種APIのプログラムを配置
- `hardware/` : LEDTankパーツの3Dプリンタのモデルや回路図などを格納
- `model/` : Astahで記述したクラス図や状態遷移図のデータを配置
- *`template/` : Astahによって自動生成するコードのテンプレートを配置

`hardware/`は置き場所に困ったから3DModelや回路図のデータを置いているにすぎません。
`model/` も近くに置いておいた方がいいかなというような感じなのであんまりプログラムと関わりはありません。
主に*印のついているディレクトリがLEDTankのソフト部分に関わるところとなります。