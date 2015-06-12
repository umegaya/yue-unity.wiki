### 概要
- サーバーを利用しないで、UnityEditor１つだけでマルチプレイを開発する
- 開発のコストや速度上大きなメリットがあることがモチベーション
 - サーバーを用意するコストがない
 - 開発スタッフの、サーバーを使った開発の学習コストがない
 - イテレーションの速さ
 - デバッグのしやすさ
 - etc...
- サーバーとクライアントで同じコードを使うためにluaでマルチプレイのロジックを記述する
- 幾つかの特有の概念を用いて、ウェブ側のゲームプレイ用に作ったデータを直接マルチプレイ側でも利用する
- 以下のようなイテレーションを回す
 - 開発
 - クライアントでの動作確認
 - luaスクリプトをレポジトリにpushする。サーバーは勝手にdeployされる
 - remoteモードで動作確認



### Unity側の対応について
- 以下のようなGameObjectが配置される、Unity用のシーンを作成する
```
                    enter and                choose one               
                  send command               session and              
                               ┌───────────┐  render it               
                         ┌─────┤  Session  │                          
                         │     └───────────┘                          
  ┌────────────────┐     │                          ┌────────────────┐
  │                ◀─────┘     ┌───────────┐        │                │
  │                │     ┌─────┤  Session  │   ┌────┤                │
  │   GameField    ◀─────┘     └───────────┘   │    │     Viewer     │
  │                │                           │    │                │
  │                ◀─────┐         ....        │    │                │
  └────────────────┘     │                     │    └────────────────┘
                         │     ┌───────────┐   │                      
┌────────────────────┐   └─────┤  Session  ◀───┘                      
│   NetworkManager   │         └───────────┘                          
└────────────────────┘                                                
 handling connection if needed                                        
```

- GameField
 - [Yue.GameField](https://github.com/umegaya/yue-unity/blob/master/lib/ScriptEngine/GameField.cs)を継承したクラスをbehaviorとしてもつ
 - ゲームのロジックを表現するスクリプト(後述)が実行される舞台を様々な手段で作成する
 - ロジックはローカルのluaVM上で実行されることもあるし、リモートのサーバー上で実行されることもあるが、その違いを隠蔽する

- Session
 - [Yue.Session](https://github.com/umegaya/yue-unity/blob/master/lib/ScriptEngine/Session.cs)を継承したクラスをbehaviorとしてもつ
 - GameFieldに参加している１プレイヤーを表す
 - そのプレイヤーから見えるGameFieldの情報の管理及びGameFieldに対してアクションを起こすための統一したインターフェイスで提供する
 - UnityEditor上で複数個作成されてもよい。その場合は１つのUnityEditor上でマルチプレイされているのと同じ状態になる

- Viewer
 - Sessionのうち１つを選んでそのSessionが保持しているGameFieldの情報をもとに描画を行う。
 - ユーザーからの入力をSessionを経由してGameFieldに送信する。 


#### ウェブ側のゲームプレイ用データの対応について
- 幾つかの前提が満たされている必要がある

1 jsonであり、以下のような構造を持つ。つまり、１つの巨大なオブジェクトであって、カテゴリーとよばれるそれのキーには、対応する値としてidとよばれるキーがあって、値がネストしたオブジェクトであるようなオブジェクトが対応している。以下のような感じ
```
{
 "DataCategory1":{
  "id1":{
   "key1":val1,
   ...
  },
  "id2":{
   "key2":[val21, val22],
   ...
  }
  ...
 },
 "DataCategoy2":{
  ...
 }
}
```

2 カテゴリーおよびidとよばれるキーに含まれる文字は一文字目が_とアルファベット、２文字目以降は１文字目に加えて数字が許される。

3 idに対応する値には最低でも以下のような値が指定されている。
```
 string(or int) Id; => カテゴリーに含まれるデータを一意に識別するためのid
 string Name; => データの名前。たとえばモンスターデータならモンスターの名前
 string Class; => このデータから作成されるオブジェクトの構造を定義している、スクリプト内で宣言されたクラスの名称(後述)
 string TypeClass; => このデータを格納するために使われる、スクリプト内で宣言されたクラスの名称(後述)
 string Script; => このデータによって作られたオブジェクトの動作を定義するスクリプトのパス。(StreamingAsset/LuaRootからの相対パス)
```


### スクリプト内のデータ構造について
- スクリプトはGameFieldを構成するオブジェクトを生成し、それらの相互作用を記述する。

- 大きく分けて以下のようなデータ構造がある。
 - Type : 上記のゲームプレイ用データ１つを表している、固定データオブジェクト。モンスターであれば最大HPや攻撃力、防御力、持っている特殊攻撃など。
 - Data : Typeから生成される変動するデータを保持しているデータオブジェクト。モンスターであれば、現在のHPなど。実際のロジックはこのデータに実装されたメソッドとして実現される。
 - Vault : あるカテゴリーに属する固定データに対応するTypeのDictionaryを保持しており、idからTypeを取得できる。
 - Factory : Vaultを使ってidからDataを生成する。
 - Field : １つのGameFieldが保持しているデータ全体を管理するオブジェクト。外部から与えられたデータを使って、Factoryを呼び出し必要なデータ(モンスターや地形、アイテムや目的)を生成する。またロジックを回すメインループも管理し、ユーザーからの入力も最初に受け取る。

#### Type/DataとDSL
- TypeやDataの構造は専用のDSLを使って宣言される。
```
require 'object.parentclass'

class.ClassName:ParentClassName [[
	type_name_1 variable_name_1;
	...
	type_name_N variable_name_N;
]]
```

- type_nameに許されるのはdouble/float/int/bool/stringと、すでに定義されているClassName、およびそれらをList<type_name>, Dictionary<key_type_name, value_type_name>としたもの。

- variable_nameは以下のルールがある
 - Type : ゲームプレイ用データに含まれるkey名のうちのいずれか。ゲームプレイ用データの対応する値によって初期化される。
 - Data : [ゲームプレイ用データの対応のルール2.](https://github.com/umegaya/yue-unity/wiki/MMOG%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%81%AE%E3%83%9E%E3%83%AB%E3%83%81%E3%83%97%E3%83%AC%E3%82%A4%E3%81%AE%E9%96%8B%E7%99%BA%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%A6%E3%82%A7%E3%83%96%E5%81%B4%E3%81%AE%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%97%E3%83%AC%E3%82%A4%E7%94%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%AF%BE%E5%BF%9C%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) に従うものであれば任意。

- すでに定義されたParentClassNameを継承することができる.上記の例にあるようにrequireを使ってParentClassNameの定義を先にimportしなければいけない。

#### Vault
- Vaultを宣言するには以下のようにする
```
class.vault(class.ObjectiveTypeBase, "Objectives")
```
- このようにすると、ゲームプレイ用データの"Objectives"というキーに対応したカテゴリーのデータが、ObjectiveTypeBaseとそれを継承したオブジェクトに格納される(データのキー名と同名の変数名があれば)
- 格納されたデータには以下のようにしてアクセスできる。つまり第２引数に指定した値にVaultというプリフィクスがつく
```
local hoge_objective_type = ObjectivesVault.Get("hoge")
```

#### Factory
- Factoryを宣言するには、第２引数の名前に対応したVaultを作った上で以下のようにする
```
class.factory(class.ObjectiveBase, "Objectives")
```
- このようにすると第２引数に指定した値にFactoryというプリフィクスがついたグローバル変数経由でFactoryにアクセスできる。
- Factoryでオブジェクトを生成するためには以下のようにする
```
local hoge_objective = ObjectivesFactory.Create("hoge");
hoge_objective.Type -- hoge_objective_typeが入っている。TypeはDSLで宣言されていなくてはならない
```

#### Field
- FieldもDSLで定義されるデータ構造の一つ
- ゲームのすべてのデータ構造が含まれている



### スクリプトとUnityEditorの入出力について
- input to script
 - Enter
 - SendCommand
- output from script
 - Play



### スクリプト開発の流れ
- ゲームに必要なデータ構造を洗い出す
- データ構造をDSLで宣言する
- Field classをDSLに宣言し、必要ならList/Dictionaryなどもつかって、上記で作成したデータ構造を組み合わせて定義する
- startup scriptをかく。サンプルの[startup.lua](https://github.com/umegaya/yue-unity-script/blob/master/startup.lua)を参照のこと
- field classにアタッチされるscriptを書く。[field_base.lua](https://github.com/umegaya/yue-unity-script/blob/master/fields/field_base.lua)を参照のこと
- 毎ループ処理されるField classのメインループを実装する。空っぽでどうぞ。
- 仕様に従って、各データ構造が持つべき処理をスクリプトに書いて、ゲームデータにスクリプト名を指定してアタッチしていく。
- ある程度メインループが本当に処理されるようになったら、描画に必要なデータを洗い出し、通知関数をつくる。[game_user.lua](https://github.com/umegaya/yue-unity-script/blob/master/users/game_user.lua)を参照のこと。
 - とくにinit_event（最初に描画側に送るイベント）が重要で、いかなる時もそのイベントだけでその瞬間の画面を生成できるようにしておくよう心がける
 - 他はenter_event/exit_event(オブジェクトが見えるところに追加/削除された)あたりが重要
- 描画側がイベントを受け取って正常に描画を更新できるよう通知関数を埋めていく
- １セッションでちゃんと動くようになったらインタレストを意識して通知の方法を変更していく
 - どの範囲に存在するユーザーが知るべきイベントなのか？
- 複数セッションを立ち上げて（１エディターで！）動作確認する