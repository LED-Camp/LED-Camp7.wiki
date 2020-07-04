[<- 2. API概要](https://github.com/LED-Camp/LED-Camp7/wiki/LibraryOverview)&emsp;
[4. Astah生成コードの概要と関連性 ->](https://github.com/LED-Camp/LED-Camp7/wiki/AboutAstahCode)
## 処理の流れ
LED-Tankは大別すると「初期化パート」, 「メインループ」, 「終了パート」の3つに別れています。
### 初期化パート
その名の通り、動作に必要なモジュールの初期化処理を行います。
LED-Tankでは状態ごとの処理を行う「LED-Tank」モジュールとイベントハンドリングを行う「Event」モジュールがトップレベルで動作します。そして「LED-Tank」と「Event」は「Controller」モジュールを使用して処理を継続していきます。そのため「LED-Tank」と「Event」クラスのコンストラクタでは「Controller」のインスタンスを渡しておきます。
### メインループ
### 終了パート

![](./img/sequence.png)


