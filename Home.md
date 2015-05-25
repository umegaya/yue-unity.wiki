Welcome to the yue-unity wiki!



#### ゴール
- このゲームの開発において、
 - リアルタイムサーバーのコードをゲームの仕様追加程度で修正する必要がないようにしたい。
 - クライアントでの動作確認によって、サーバーでの動作を保証したい。
  つまり、クライアントで動くように処理を書いたらサーバー側で関数の不足などによって動かなかった。みたいなことを無くしたい。 

そのための守れそうなルールを決定したい。


#### どういう性質が必要か
- スクリプトで利用される関数、データ構造はすべてスクリプトで定義されている


#### スクリプト内で利用するデータ構造は一種のDSLを用いて定義する
 - 利用可能なデータ構造はclassとして宣言される必要がある。
``` lua
  class.Hoge:ExtendsThis [[
   type1 varname1;
   type2 varname2; 
   ... 
  ]]
``` 
 - type1, type2, ...は型、varname1, varname2, ...は変数名
 - 継承も可能
  
#### DSLで利用可能なデータ構造について
- class内でprimitiveとして利用可能な型は以下の４つ
 - double
 - int
 - string
 - bool
- さらにclass/primitiveから合成される以下のような型がclass内で利用可能
 - primitive/classのlist
 - primitiveをキーに持ち、primitive,class,list,dictionaryを値にもつdictionary(再帰的定義)
- list/dictionaryに対しては以下の操作が可能
 - add/remove/getという関数の呼び出し. 要素の追加/削除/取得に対応する
 - iter()による要素のスキャン

#### DSLの変数名について
 - JSONのキー名を変数名にする必要がある。それによって自動でデータがバインドされる
 
#### JSONデータの構造について
- 文字列のキーに対して、任意のJSONオブジェクトの配列を値にもつJSONオブジェクト
``` lua
eg) 
{
 "CategoryName1" : [
  {"Id":"id1", "Attr1":Data11, "Attr2":Data12, ...},
  {"Id":"id2", "Attr1":Data21, "Attr2":Data22, ...},
  ...
 ],
 "CategoryName2" : [
  ...
 ],
 ...
}
```
- 幾つかのキーは特別な意味を持つ
 - Id : この値によって固定データを指定する(vaultのGetFixData, factoryのCreate)
 - TypeClass : 固定データの構造を宣言しているクラス名
 - Class : factory(後述)でオブジェクトを生成するために利用されるクラス名
 - Script : factory(後述)で生成されたオブジェクトの振る舞いを記述したスクリプト名
 

#### vault
- JSONとして表現されたゲーム内固定データのうち、戦闘で利用するものをスクリプトから参照できるようにするために以下のようなステップが必要。
 - 固定データの構造を定義するclass宣言を上記のルールに基づいて作成する
 - 定義した構造をデータのどの部分からどのようにして初期化するかの指定(初期化された構造をvaultと呼ぶ)
``` lua
  eg)
  class.CategoryName1 [[
  	int Attr1;
	int Attr2;
  ]]
  class.vault(class.CategoryName1, "CategoryName1")
```
 - 上記例ではCategoryName1のvaultはdata["CategoryName1"]をつかって初期化され、グローバルな変数名CategoryName1Vaultがあたえられる
``` lua
-- 初期化、利用の例
local data = [[
{
 "CategoryName1" : [
  {"Id":"id1", "Attr1":Data11, "Attr2":Data12, ...},
  {"Id":"id2", "Attr1":Data21, "Attr2":Data22, ...},
  ...
 ],
 "CategoryName2" : [
  ...
 ],
 ...
}
]]
  class.InitFixData(data)
  local d1 = CategoryName1Vault.GetFixData("id1").Attr1 -- Data11
  local d2 = CategoryName1Vault.GetFixData("id2").Attr2 -- Data22
````


#### factory
- 固定データを参照しつつ、スクリプト内で変動するデータをもつクラスを手軽に作成する仕組み
- factoryを作成したいCategoryのvaultを作成した上で
``` lua
  class.CategoryName1Object [[
  	CategoryName1 Type;
  	int Data1;
	int Data2;
  ]]
  class.factory(class.CategoryName1Object, "CategoryName1")
```
  とする。 Typeというデータは必ず宣言し、さらに対応する固定データのオブジェクト型である必要がある
  
``` lua
  local o = CategoryName1Factory.Create("id1") -- create with CategoryName1Vault.GetFixData("id1")
```
  のようにして新規オブジェクトが初期化される。
