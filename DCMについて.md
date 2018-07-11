# DCMについて

Dialogue Context Manager を略してDCMと呼んでいます。

npm モジュールとして提供されます。
シナリオデータを予め投入しておき、対話エンジンからの出力をDCMに入力します。
DCMは入力とシナリオデータを比較し、もっとも適合する応答を選択します。
最近の対話情報を一定期間記憶し、応答選択の参考情報とします。

## 必要なもの

* Redis
* nodejs (8.11.x)

## バージョン

DCM は継続的に開発されているため仕様が変更される可能性があります。
シナリオ処理を担う部分であるため、仕様変更によって既存のシナリオが想定通りに動作しなくなる恐れがあります。
これを防ぐために、DCMのバージョンを指定して利用されることをおすすめしております。


## コーディングに際して

DCMを組み込んだコードの作り方は [DCMのリポジトリ](https://github.com/Nextremer/minarai-sawachi-dcm) の `README.md` をご参照ください。


## シナリオの構造

DCMで使用するシナリオ(ConditionMap)の例は以下です。

https://raw.githubusercontent.com/Nextremer/minarai-sawachi-dcm/master/test/fixtures/filling.json

```json
[
  {
    "topic": "order_cake",
    "target": "-",
    "variation": "?",
    "size": "=",
    "number": "=",
    "actionId": "ask_variation"
  },
  {
    "topic": "order_cake",
    "target": "-",
    "variation": "=",
    "size": "?",
    "number": "=",
    "actionId": "ask_size"
  },
  {
    "topic": "order_cake",
    "target": "-",
    "variation": "=",
    "size": "=",
    "number": "?",
    "actionId": "ask_howmany"
  },
  {
    "topic": "order_cake",
    "target": "-",
    "variation": "*",
    "size": "*",
    "number": "*",
    "actionId": "purchase"
  }
]
```

`topic`, `target`, `actionId` は必須キーです。
その他の `variation` や `size`, `number` は任意ですが `ConditionMap` を通して一様に定義してください。
これらは `DialogueContextManager` のコンストラクタに渡すオブジェクトの `extraSlotKeys` に配列で定義することで評価対象になります。
上の例では `extraSlotKeys: ["variation", "size", "number"]` です。

`actionId` はアプリケーションが取るべき動作を示します。アプリケーションはこの `actionId` に応じて任意の処理を実装します。
返答文章を構築するために、外部APIを利用したりデータベースにアクセスしたりします。


### オペレータ

DCMのConditionMapでは以下のオペレータが使用可能です。

* `-`
* `=`
* `*`
* `?`

以下のオペレータの名称は仮称です。


#### 無視オペレータ `-`

入力値の当該スロットに値が有っても無くても、無視します。
より具体的には、ConditionMapの候補の選出では無視オペレータのあるスロットは存在しないものとして扱われ、最終の選出での点数付けでは 0点として評価されます。


#### 無視オペレータ(延命) `=`

基本的には無視オペレータ `-` と同様の動作をします。
最終的に選出された条件に `=` が含まれている場合、該当する入力スロットの値の寿命を回復します。
スロットの値の寿命は対話を経る毎に寿命が減っていき、寿命を迎えると値は削除されます (忘却される)。


#### 任意値オペレータ `*`

入力値の当該スロットに、何か値が入っていれば加点されます。
ただし、値が空である場合と `-` である場合を除きます。


#### 空きオペレータ `?`

入力値の当該スロットが空であるときに加点されます。
スロットフィリングを行う際に使用します。
