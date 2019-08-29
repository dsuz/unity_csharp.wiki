# パッケージをインポートする

[CSharp.unitypackage](https://github.com/dsuz/unity_csharp/raw/master/unitypackages/CSharp.unitypackage) をプロジェクトにインポートすると、サンプル スクリプトとそれを実行するシーンがセットアップされる。

シーン内の GameObject にサンプルスクリプトが追加されているので、実行したいスクリプトが追加されている GameObject を有効にしてシーンを実行すると、スクリプトが実行される。

# Unity でスクリプトを実行する (Unity)

Unity で C# スクリプトを動かすためには、そのスクリプトをスクリプト コンポーネントとして GameObject に追加（アタッチ）しなければならない。

スクリプト コンポーネントを GameObject に追加するには、以下の条件を満たす必要がある。

1. クラス名がアセット名と一致している (case-sensitive)
2. クラスが MonoBehaviour クラスを継承している
3. スクリプト内に文法的な間違いがないこと

![](https://user-images.githubusercontent.com/4126881/63347897-15829900-c393-11e9-8cf6-f8146c740363.png)

上記 1. 2. の条件は「新規に C# スクリプトアセットを作って、その場で名前を付ける」と、自動的に満たされる。ただし、後からアセット名を変える時は、C# のクラス名も変える必要がある。そうしないと「スクリプト コンポーネントが GameObject に追加できなくなる」ので注意すること。

## 備考

「クラス」「継承」は C# 及びオブジェクト指向プログラミングの概念であるが、<u>今のところは</u>言葉を知っておけばよい。細かいことは理解してなくてもよい。作ったプログラムが動かない、アタッチできない時の対処方法として知っておくこと。

# Start() と Update() (Unity)

Start() と Update() には以下の意味がある。

- Start() - ここに何か命令を書き、スクリプト コンポーネントを GameObject に追加してシーンを実行すると、ここに書いた命令が<u>一度だけ</u>実行される。正確には、「スクリプト コンポーネントが追加されたオブジェクトがシーンに生成された時に一度だけ実行される」。つまり、プレハブアセットを Instantiate() を使ってシーンに生成した時も実行される。
- Update() - ここに何か命令を書き、スクリプト コンポーネントを GameObject に追加してシーンを実行すると、ここに書いた命令が各フレーム一回ずつ実行される。各フレームではシーン内の全ての GameObject に追加されたスクリプト コンポーネントの Update が実行され、画面の描画が更新される。

Start() や Update() は<u>関数</u>であるが、このような特殊な機能を持つ関数は他にもある。どんなものがあるかは以下のリファレンスのメッセージの項を参照せよ。

- [MonoBehaviour - Unity スクリプト リファレンス](https://docs.unity3d.com/ja/current/ScriptReference/MonoBehaviour.html)

# 変数(variable)・型(type) (C#)

変数はある値 (value) を入れておくための入れ物である。型とはその値の種類である。最も基本的な型には以下がある。

1. string
2. int
3. float
4. bool

型はこれ「だけ」ではない。[組み込み型の一覧表 (C# リファレンス)](https://docs.microsoft.com/ja-jp/dotnet/csharp/language-reference/keywords/built-in-types-table) の周辺などを見ると膨大にある。これらを一覧から全て覚えるのは無理なので、具体的な例から少しずつ覚えていきましょう。

Unity でよく使うものには以下がある。

1. Vector2, Vector3
2. Transform
3. Rigidbody, Rigidbody2D
4. Collider, Collision, Collider2D, Collision2D
5. GameObject

もちろん Unity の型もこれだけではなく、[スクリプト リファレンス](https://docs.unity3d.com/ja/current/ScriptReference/index.html) を見ると膨大にある。これらも具体的な例から少しずつ覚えましょう。

# using（using ステートメント）(C#)

上記の型について、型の名前は実はもっと長い。例えば [Transform](https://docs.unity3d.com/ja/current/ScriptReference/Transform.html) は本当は UnityEngine.Transform である。しかし、Unity で C# スクリプト アセットを作ると勝手に `using UnityEngine;` とステートメントが追加される。このステートメントを書いておくと、型の名前に UnityEngine を保管してくれる。このため、Transform はわざわざ UnityEngine.Transform と書かなくても、Transform と書くだけで、自動的に UnityEngine.Transform と（コンパイラによって）解釈される。

Unity を使っていて、最初に using を使わなければならないのは UI を操作するスクリプトを書く時である。UI の Text や Button（これらも型である）の名前はそれぞれ UnityEngine.UI.Text, UnityEngine.UI.Button であり、UnityEngine の外にある。このため、`using UnityEngine.UI;` をスクリプトの先頭部分に追加してやることになる。using を使わなくても UnityEngine.UI.Text と完全な名前を書いてやってもよいが、それはあまりやらない。

UnityEngine.* というのを<u>名前空間(namespace)</u>と呼び、UnityEngine.UI 以外にもたくさんの名前空間がある。[スクリプト リファレンス](https://docs.unity3d.com/ja/current/ScriptReference/index.html) を見るとそれらの一覧があるが、これらも具体的な例から少しずつ覚えていきましょう。よく使うものには以下のものがあります。

- UnityEngine.UI - キャラクターの移動経路を計算し、自動的に移動させたりするときに使う
- UnityEngine.Events - 「何かをしたら、何かが起きる」ということを自分で定義して作る時に使う

# 配列(array) (C#)

配列は複数の値を格納するための入れ物である。値は任意の型を指定できるが、一つの配列に格納されている複数の値は全て同じ型でなければならない。例えば int の配列 { 1, 2, 3 } ということはできるが、{ 1, "a", 0.1 } というような「複数の異なる型の値を一つの配列に格納することはできない。

配列の各要素を参照・操作するには添字 (index) を指定してアクセスする。例えば配列変数 intArray = { 1, 2, 3 } の２番目の要素を操作したい時は、intArray[1] と指定する。<u>添字は 0 から始まる</u>ことに注意すること。

また、配列変数 intArray に対して intArray.Length と Length <u>プロパティ</u>を参照すると、配列の<u>要素数</u>を取得することができる。なお、配列に格納されている一つ一つの値を<u>要素 (element)</u> と言う。

## 練習

Scene の Array ゲームオブジェクトを有効にしてシーンを実行し、ArraySample コンポーネントの挙動を確認せよ。その後、ArraySample のコードを参考にして、ArraySample の Start() 内に以下を実行するコードを追加せよ。

1. 文字列 (string) 型の配列 stringArrary を { "apple", "orange", "banana" } という内容で宣言する
2. stringArray を操作して banana という文字列を Console に出力する
3. stringArray の要素 "orange" を "kiwi" に入れ替える
4. stringArray を操作して kiwi という文字列を Console に出力する

## 備考

配列は後から要素を増減させたりすることができない。配列の機能を拡張して要素の追加・削除などができる List というものもある。こちらもゲームプログラミングでは頻繁に使われる。

# 制御構文 (control flow) (C#)

C# で使う主な制御構文には以下の２つがある

1. 条件判定
2. 繰り返し

## 条件判定（分岐）

条件判定には大まかに分けて if と switch がある。以下のキーワードを使う。

1. if
   - else if 
   - else
2. switch
   - case
   - break
   - default

まずは if 文を覚えましょう。switch を使うと効率的に書ける場合もあるが、なくても if 文だけで書くことはできます。他の人の書いたコードに switch が出てきた時に、それを見て「どういう時に switch を使うとよいか」を考え、最終的に両方使えるようになればよいです。

## 繰り返し（ループ）

繰り返し処理は以下の４つがある。以下のキーワードを使う。

1. for
2. foreach
3. while
4. do ~ while
5. break

for, foreach は最低限覚えましょう。

## 練習

Scene の Control Flow ゲームオブジェクトを有効にしてシーンを実行し、ControlFlow コンポーネントの挙動を確認せよ。その後、ControlFlow のコードを参考にして、ControlFlow の Start() 内に以下を実行するコードを追加せよ。

- 20 未満の奇数を Console に出力する
- for と if を使うこと
- 10行以内で記述すること

# デバッグ実行 (Visual Studio)

Unity と Visual Studio 等の IDE（統合開発環境、Integrated Development Environment）を組み合わせるとデバッグ実行することができる。デバッグ実行では以下のようなことができる。

1. コードの任意の場所（ブレークポイント）で実行を一時停止することができる
2. 一時停止している時には変数の値を見ることができる
3. 一時停止した後に、一行ずつ実行したり、関数の終わりまで実行したりできる（ステップ実行）
4. 一定の条件を満たした時のみ実行を一時停止させることができる（条件付きブレークポイント）（※）やや高度

デバッグ実行は以下のようにして始めることができる。

1. Visual Studio のコードの左側をクリックして[ブレークポイントを設定する](https://docs.microsoft.com/ja-jp/visualstudio/debugger/using-breakpoints)
2. Visual Studio の「Unity にアタッチ」ボタンをクリックしてデバッグ実行を開始する（「Unity にアタッチ」ボタンがない場合は備考を参照せよ）
3. シーンを実行する
4. コードの実行がブレークポイントを設定した場所に到達すると、実行が一時停止して Visual Studio のウィンドウがアクティブになる

## 備考

- デバッグ実行については公式のドキュメントがないので、「unity visual studio デバッグ実行」などで検索して使い方を調べること
- Visual Studio に「Unity にアタッチ」ボタンがない場合は、Visual Studio のセットアップが正しく完了していない
  - 主な原因は Visual Studio に Unity プラグインがインストールされていない場合であり、この時は[プラグインをインストール](https://qiita.com/tenmihi/items/678808a363713c644c8c)すればよい
  
  - Unity 2017 + Visual Studio 2019 など、Unity と Visual Studio のバージョンによってはデバッグ実行ができない組み合わせがある
  
  - バージョンによる使用可否は以下の通り
  
    - | Visual Studio/Unity | 2017 | 2018.2 | 2018.4 | 2019 |
      | :-: |:-: |:-: |:-: | :-: |
      | 2017                | 〇   | 〇     | 〇     | 〇   |
      | 2019                | ×    | ×      | 〇     | 〇   |
  
- Unity を使っている時は、Visual Studio で「ビルド」をしないこと
  - Visual Studio ではコードを保存するだけでよい
  - コードのコンパイルはコードを更新して Unity に戻った時、自動的に行われる
  - コードは Visual Studio ではなく Unity によってコンパイルされ、プロジェクトの下の /Library フォルダにコンパイルしたファイルが置かれる
    - つまり Library フォルダは削除しても自動生成され、プロジェクトを送る時などは必要ない（むしろ「送らない」）
- コードを開かずに Visual Studio で Unity のプロジェクトを開きたい時は、メニューから Assets > Open C# Project で開ける

# var（暗黙的な型）(C#)

いちいち型を指定しなくても明らかな場合は、型名を var と指定することで自動的に（暗黙的に）指定することができる。

例）

```c#
Vector2[] v2Array = { Vector2.up, Vector2.down, Vector2.right, Vector2.left };

foreach (var v2 in v2Array)	// 暗黙的な型指定
{
	Debug.Log(v2);
}
```

暗黙的 (implicit) の反対は明示的 (explicit) という。

# インデント (C#)

C# では、以下のインデント ルールがある。

1. 波括弧を開く ({) 時に Tab キーひとつぶん字下げする
2. 波括弧を閉じる (}) 時に Tab キーひとつぶん字下げを戻す

これにより、以下のようにコードが読みやすくなる。

![](https://user-images.githubusercontent.com/4126881/63370674-aff7d200-c3bd-11e9-8996-035822a03eea.png)

Tab キーとは Q キーの左、Caps キーの上にあるキーの事である。また、字下げを戻すときは Shift + Tab キーを押す。

Visual Studio のメニューから 編集 > 詳細 > ドキュメントのフォーマット を選ぶことで、C# のインデント ルールで自動的に整形してくれる。

C# のインデント ルールと C/C++ のインデント ルールは少し異なる。プログラミング言語ごとにインデント ルールが異なることは知っておきましょう。

Visual Studio はコード入力中にインデントを自動的に調整してくれるので、上手に使いましょう。これが上手く使えずにインデントを乱してしまった時でも、必ずインデント ルールを守ってコードを書きましょう。

# 関数（メソッド）(C#)

処理をひとまとまりにしたもの。以下の言葉・キーワードを覚えましょう。

1. void, return
2. 戻り値がある場合は関数に戻り値の型を指定し、return で値を戻す
3. 引数 (parameter)
4. オーバーロード

関数とメソッドは C# においては同じ意味である。

# メンバ変数 (C#)

関数の外側に宣言されている変数のこと。フィールドともいう。関数内に宣言されている変数を明示的に言いたい時はローカル変数と呼ぶ。ローカル変数は関数を抜けると保持していた値は保持されなくなる（破棄される、解放される）。一方、メンバ変数は、そのスクリプト コンポーネントが追加されている GameObject が存在している限り値を保持する。ゲームオブジェクトが破棄されるとメンバ変数に保持されていた値も破棄される。

# プロパティ (C#)

プロパティとは「資産」という意味だが、プログラミングでは「その変数が持っているデータからいろいろな値を取り出す」時に使う。値をセットすることもある。

代表的なものに以下がある。

- string 型の変数に入っている文字の数（文字列の長さ、文字列長）- string.Length
- Vector3, Vector2 型の変数のスカラー量 - Vector2.magnitude
- 配列変数の長さ - array.Length

上記の Vector2.magnitude のように、「メンバ変数に保持されている値から計算してプロパティとして取り出す」こともある。このため、「引数なし public 関数」と同じ機能を提供することがある。

# アクセス修飾子 (C#)

- public - 外部から呼び出すことができるようになる
- private - 内部からのみ呼び出すことができる

public/private を指定しない場合は、private になる。

# [SerializeField] (Unity)

[~~] の ~~ に特定の名前を指定することで、<u>属性 (attribute)</u>を指定することができる。

[SerializeField] を（private な）メンバ変数に指定することで、そのメンバ変数を Inspector から指定することができるようになる。メンバ変数に [SerializeField] を指定する以外にも、メンバ変数を public にすることでもその変数を Inspector から指定できるようになる。

## 属性 (attribute) (C#)

属性自体は C# の機能である。C# で使える組み込みの属性については [共通属性 (C#)](https://docs.microsoft.com/ja-jp/dotnet/csharp/programming-guide/concepts/attributes/common-attributes) に一覧がある。ただし最初はほとんど使わない。

Unity で使える属性は [UnityのAttribute（属性）についてまとめてメモる。](http://tsubakit1.hateblo.jp/entry/2015/01/03/203843) に一覧があるが、こちらも必要な時に学べばよい。

- 参考: [属性 - Unity チュートリアル](https://unity3d.com/jp/learn/tutorials/topics/scripting/attributes)

# クラス (C#)

クラスはデータの塊である。よく「データのひな型」と表現される。また、そのメンバ（プロパティ・関数）を通じてデータを、あるいはそのデータを処理した結果を受け取ることができる。

なお、前述した「メンバ変数」の「メンバ」とは、「クラスの」メンバである。関数もクラスのメンバであり、「メンバ関数」と呼ぶこともある。関数をメソッドと呼ぶ場合は、メンバメソッドとは呼ばない。メソッドは「メンバ関数」と同義である。

クラスと似たものに「構造体 (structure)」があるが、今のところは区別しなくてよい。

なお、Unity でよく使われるクラスには以下がある。

- GameObject
- Transform
- Rigidbody, Rigidbody2D

上記の「型」の説明で登場したものである。

なお、Vector2, Vector3 はクラスではなく構造体であるが、今のところは特に意識せずクラスと同様に使えばよい。

# インスタンス (C#)

クラス（や構造体）の値のこと。新しくクラス（や構造体）の値を作る時（初期化時）は、<u>new キーワード</u>を使う。

int, float, bool, string 等の「組み込みの値型」に対しては new キーワードは必要ない。

## 備考

クラスについて、コンストラクタなど C# の分野ではもっと学ぶ事があるが、単純なゲームを作っている間はとりあえず必要はない。データ構造が複雑なゲームを作る時には必要になってくる。

# 名前付け規則

C# には名前付け規則がある。基本的なルールとして以下を知っておきましょう。

- 関数名は先頭を大文字にする
- プロパティ名は先頭を大文字にする
- クラス名は先頭を大文字にする
- 変数名は先頭を小文字にする
- 名前は単語の区切りで先頭を大文字にする
  - 例: 先頭の値を取得する関数を getfirstvalue と名付けたい場合、get first value であるため単語の区切りを大文字にして GetFirstValue と名付ける

# Debug.Log() (Unity)

# GameObject.Find() (Unity)

# GetComponent() (Unity)

# 当たり判定 (Unity)

- 衝突判定
  - OnCollisionEnter
  - OnCollisionStay
  - OnColisionExit
- 接触判定
  - OnTriggerEnter
  - OnTriggerStay
  - OnTriggerExit

# Rigidbody コンポーネント (Unity)

# Instantiate() (Unity)

# エラー

- 実行時エラー（ランタイムエラー）
- コンパイルエラー

# プレハブ (Unity)

# 参考書

| 書名                                                  | プログラミング<br />特化度 | 難易度 | 索引<br />充実度 | 特徴                                                         |
| ----------------------------------------------------- | -------------------------- | ------ | ---------------- | ------------------------------------------------------------ |
| スラスラ読める Unity C# ふりがなプログラミング        | 5                          | 2      | 1                | 英語にふりがなが振ってあるので英語が苦手な人にはよい         |
| Unity の教科書                                        | 3                          | 4      | 3                | 広い範囲がカバーされている                                   |
| Unity 入門                                            | 1                          | 3      | 3                | 最も有名ではあるが、プログラミングはあまりカバーしていない   |
| Unity の寺子屋                                        | 1                          | 4      | 3                |                                                              |
| 見てわかる Unity 2017 C# スクリプト超入門             | 5                          | 4      | 4                | Unity の C# プログラミングについては最も詳しい               |
| 小学生がスラスラ読める すごいゲームプログラミング入門 | 1                          | 3      | 2                | 英語にふりがなが振ってあるので英語が苦手な人にはよい<br />Unity の日本語版を使っているので要注意 |

# リンク

- [Scripting - Unity チュートリアル](https://unity3d.com/jp/learn/tutorials/s/scripting) - 日本語字幕付き動画