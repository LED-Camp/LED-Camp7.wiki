
# LED-Camp7版 たんくん概要 TOP PAGE
この Wiki は LED-Camp7 で使用された「たんくん」の各種APIを一つ一つ解説します。
また、「たんくん」の全体の処理の流れやタイミングについても記述しています。
最後にAstahによって生成されるコードの説明と、「たんくん」のAPIとの関連性も記述しています。
(なんかこのはじめに的な部分書くのむずいですね！まあいったん保留です。)
## 基本操作
### ビルドと実行
※この操作はRaspberryPi上でしか行えません。ローカルのコードはscpなどでディレクトリごとコピーしてください。
- 自走モードでのビルド。Astahコードを反映させる。
```
make 
```
- 実験モードでのビルド。十字キーで前進, 後退, 回転の操作を行い、各種センサーの値をターミナル上にトレース(後述ログの見方参照)。
```
make experiment
```
- 実行
```
./ledtank #自走モード
./ledtank_ex #実験モード
```
### ログの見方
以下のようなprintf関数が1サイクルごとに実行されます。

```
printf("distance=%f,angle=%f,ranging=%f,      color_r=%d, color_g=%d, color_b=%d, line_l=%d, line_c=%d, line_r=%d, color=%d\n",
        distance,   angle,   rangingDistance, red,        green,      blue,       left,      center,    right,     color);
```

- `distance` : 移動した距離
- `angle` : 回転角度
- `ranging` : 距離センサの値
- `color_r` : カラーセンサのR値
- `color_g` : カラーセンサのG値
- `color_b` : カラーセンサのB値
- `line_l` : 左ラインセンサ(白: 0, 黒: 1)
- `line_c` : 中央ラインセンサ(白: 0, 黒: 1)
- `line_r` : 右ラインセンサ(白: 0, 黒: 1)
- `color` : color_r, color_g, color_bの生値から判定した色

## 目次
1. [ディレクトリ構成](https://github.com/LED-Camp/LED-Camp7/wiki/DirectoryStructure)
2. [各ファイルの概要](https://github.com/LED-Camp/LED-Camp7/wiki/LibraryOverview)
3. [処理のタイミングや流れ](https://github.com/LED-Camp/LED-Camp7/wiki/Sequence)
4. [Astah生成コードの概要と関連性](https://github.com/LED-Camp/LED-Camp7/wiki/AboutAstahCode)

![](./img/top_image_LEDCamp7.jpg)
