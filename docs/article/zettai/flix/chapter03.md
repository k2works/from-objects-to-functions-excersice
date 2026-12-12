---
type: Article
title: "第 3 章 ドメインの定義とテスト"
description: "Zettai 連載 Flix 版の第 3 章。受け入れテストを業務の言葉の関数として書き、関数値のレコードで domain と HTTP の 2 経路に差し替える。Cucumber を採らなかった判断と、純粋な関数を IO の枠に入れるときの明示的な宣言を記録する。"
tags: [article, zettai, flix, acceptance-test, chapter]
status: draft
generated: { by: anthropic/claude-sonnet-5-5, at: 2026-11-02T16:30:00Z }
---

# 第 3 章 ドメインの定義とテスト

第 2 章のテストは HTTP の縦串をよく確かめますが、URL、ステータス、HTML まで知っています。この章では「ユーザーが自分の ToDo リストを見られる」という業務の言葉を中心に戻します。

後の章で書き換わったコードのブロックには、この章を書いた時点のコミットを示してあります。

## 受け入れテストを改善する

業務の期待を、経路を知らない関数として書きます。Gherkin の「前提・もし・ならば」に相当するものを、関数の名前と本体で表します。

<!-- code-check: ignore この章を書いた時点のコード（コミット 7d2dd0f）。第 4 章で ToDoItem と Http.route の型が変わった -->
```flix
    pub def seeTheItemsOfAList(actions: ZettaiActions): Unit \ {Assert, IO} = {
        let found = actions#getToDoList(User.User("uberto"), ListName.ListName("book"));
        check(actions, Some(List#{
            ToDoItem.ToDoItem("write chapter"),
            ToDoItem.ToDoItem("publish book"),
            ToDoItem.ToDoItem("read <today> & \"FP\"")
        }), found)
    }
```

この関数には URL も、ステータスも、HTML も出てきません。あるのは「ユーザー `uberto` のリスト `book` を見る」と「項目は次のとおり」だけです。インフラの変更と業務仕様の変更を、これで区別できます。項目には `<` や `&` を含むものを入れてあります。エスケープの往復も、ここで一緒に確かめます。

存在しないリストのシナリオも同じ形です。

```flix
    pub def aMissingListIsNotFound(actions: ZettaiActions): Unit \ {Assert, IO} = {
        let found = actions#getToDoList(User.User("uberto"), ListName.ListName("missing"));
        check(actions, None, found)
    }
```

## 高階関数を使う

シナリオが使う操作を、ドメインの型だけで定義します。

```flix
    pub type alias ZettaiActions = {
        name = String,
        getToDoList = (User, ListName) -> Option[List[ToDoItem]] \ IO,
        close = Unit -> Unit \ IO
    }
```

`ZettaiActions` は関数値を持つレコードです。継承ではなく、値の差し替えで経路を組み立てます。プロダクションコードの DI コンテナではなく、テストのための契約です。

`getToDoList` の戻り値は `Option[List[ToDoItem]]` で、`String` や HTML ではありません。シナリオはドメインの値だけを扱います。

## ドメインとインフラストラクチャの分離

2 つの経路は、同じ型の別実装です。

domain 経路は、HTTP を通らずに functional core の検索関数を直接呼びます。

```flix
    pub def domainActions(lists: Map[User, List[ToDoList]]): ZettaiActions = {
        name = "domain",
        getToDoList = (user, listName) ->
            inIO(Domain.findToDoList(lists, user, listName)
                |> Option.map(l -> match l { case ToDoList.ToDoList(_, items) => items })),
        close = () -> inIO(())
    }
```

HTTP 経路は、実際のサーバーを起動してパスを組み立て、返ってきた HTML から項目を読み戻します。

<!-- code-check: ignore この章を書いた時点のコード（コミット 7d2dd0f）。第 4 章で ToDoItem と Http.route の型が変わった -->
```flix
    pub def httpActions(lists: Map[User, List[ToDoList]]): ZettaiActions \ IO = {
        let server = Web.JdkServer.start(0, request ->
            Web.Http.route((user, listName) -> Domain.findToDoList(lists, user, listName), request));
        let port = Web.JdkServer.port(server);
        {
            name = "http",
            getToDoList = (user, listName) -> {
                let User.User(u) = user;
                let ListName.ListName(l) = listName;
                let (status, body) = HttpTestClient.get(port, "/todo/${u}/${l}");
                if (status == 200) Some(HtmlReader.items(body)) else None
            },
            close = () -> Web.JdkServer.stop(server)
        }
    }
```

domain 経路だけが失敗すれば、ドメインの振る舞いに問題があります。HTTP 経路だけが失敗すれば、パス変換、ステータス、HTML のどこかに問題があります。両方を同じ期待で実行することで、アダプタが業務判断を追加していないことを検証できます。

### 純粋な関数を `IO` の枠に入れる

`domainActions` に `inIO` が出てきました。第 2 章で見たとおり、Flix は純粋な関数を、`IO` を期待する場所に渡すことを許しません。レコードの `getToDoList` は `\ IO` と宣言しているので、HTTP 経路は自然に収まりますが、domain 経路は純粋なままでは収まりません。

そこで、枠に入れる操作を名前の付いた補助関数にしました。

```flix
    def inIO(value: a): a \ IO = unchecked_cast(value as _ \ IO)
```

`unchecked_cast` は「コンパイラは確かめられないが、私が保証する」という宣言です。ここでは、純粋な値に `IO` の効果を**足す**だけなので、安全です。逆に、`IO` を持つ関数を純粋に見せかける向きは、嘘になるので使いません。使う場所がテストの 1 箇所に限られるよう、`Routes` の中に閉じ込めました。

### 同じシナリオをすべての経路で実行する

反復は `Routes.onEveryRoute` に閉じ込めます。

<!-- code-check: ignore この章を書いた時点のコード（コミット 7d2dd0f）。第 9 章で経路が 3 つになり、onEveryRoute を書き換えた -->
```flix
    pub def onEveryRoute(lists: Map[User, List[ToDoList]], scenario: ZettaiActions -> Unit \ {Assert, IO}): Unit \ {Assert, IO} = {
        let routes = domainActions(lists) :: httpActions(lists) :: Nil;
        List.forEach(actions -> {
            scenario(actions);
            actions#close()
        }, routes)
    }
```

テストは、データとシナリオを渡すだけです。

```flix
    @Test
    def seeTheItemsOfAList(): Unit \ {Assert, IO} =
        Routes.onEveryRoute(lists(), Scenarios.seeTheItemsOfAList)
```

プロダクションコードにも、シナリオにも、経路の名前は入りません。テストの実行方法を、ドメイン設計と業務仕様へ漏らさないためです。

## ドメインからテストを駆動する

HTTP 経路は、HTML という外部表現を扱います。読み戻す処理は、テスト側の小さな関数に閉じ込めました。

```flix
    pub def items(html: String): List[ToDoItem] =
        match String.splitOn(substr = "<li>", html) {
            case _ :: fragments => List.filterMap(itemOf, fragments)
            case Nil            => Nil
        }
```

この関数自体にもテストがあります。`Web.Html.render` が出力した HTML を `HtmlReader.items` が読み戻すと、元の項目に戻ることを確かめています。

<!-- code-check: ignore この章を書いた時点のコード（コミット 7d2dd0f）。第 4 章で ToDoItem と Http.route の型が変わった -->
```flix
    @Test
    def roundTripsWhatHtmlRenders(): Unit \ Assert = {
        let items = List#{ToDoItem.ToDoItem("a & b"), ToDoItem.ToDoItem("<i>c</i>")};
        let list = Domain.ToDoList.ToDoList(Domain.ListName.ListName("x"), items);
        Assert.assertEq(expected = items, HtmlReader.items(Web.Html.render(list)))
    }
```

以後の検証は、HTML の文字列ではなく `ToDoItem` のリスト同士で行います。

### 経路が失敗を絞り込む

実際に HTTP 経路だけを壊して確かめました。`Web.Http.route` のパスの照合を `"todo"` から `"todos"` に変えると、受け入れテストは次のように落ちます。domain 経路は通ったままです。

```bash
TestAcceptance.seeTheItemsOfAList   FAIL  (Assertion failed: expected `(http, Some(ToDoItem(write chapter) :: ToDoItem(publish book) :: ToDoItem(read <today> & "FP") :: Nil))`, but got `(http, None)`)
```

失敗メッセージの先頭に `http` と出ています。シナリオ側で、経路の名前と結果を組にして比べているからです。

```flix
    def check(actions: ZettaiActions, expected: Option[List[ToDoItem]], actual: Option[List[ToDoItem]]): Unit \ Assert =
        Assert.assertEq(expected = (actions#name, expected), (actions#name, actual))
```

`Assert.assertEq` はメッセージを付けられないので、組にして比べる方法を採りました。

なお、この壊し方で落ちたのは受け入れテストだけではありません。第 2 章の `TestHttpApp.returnsTheListAsHtml` と `TestJdkServer.servesTheListOverRealHttp` も落ちました。受け入れテストが他のテストの代わりをするのではなく、重なりを持って守っています。

一方で、`Web.Html.render` から `&` のエスケープを外してみたときは、落ちたのはエスケープの単体テスト 1 本だけで、受け入れテストは通りました。`HtmlReader` の復元が対称に作ってあるので、往復すると元に戻ってしまうためです。**受け入れテストは、単体テストの代わりにはなりません。**

## DDT を関数値のレコードに変換する

既存の Kotlin 版は DDT を Pesticide で実行し、Kotlin FP 版は Gherkin と Cucumber を使いました。Flix 版は、どちらも使いません。関数値のレコードで経路を差し替えます。

判断の記録は [ADR-046](../../adr/ADR-046-flix-acceptance-by-record-of-functions.md) にあります。要点は次のとおりです。

- 必要なのは経路の差し替えで、Gherkin ではない
- Flix の標準の道具で足りる
- **Cucumber が使えないと確かめたわけではない。** Flix でアノテーション付きのクラスを定義する手段が、公式ドキュメントに見つからなかったので、試さずに採らなかった

試していないことは、試していないと書いておきます。

## まとめ

- 受け入れテストを、URL もステータスも出てこない業務の言葉の関数として書きました。
- `ZettaiActions` を関数値のレコードにし、domain と HTTP の 2 経路を差し替えました。
- 同じシナリオを両方の経路で実行し、HTTP 経路だけを壊すと失敗メッセージに `(http, None)` と経路名が出ることを確かめました。
- 純粋な関数を `IO` の枠に入れる操作を、`inIO` という名前の付いた 1 箇所に閉じ込めました。
- Cucumber は、試さずに採りませんでした。その事実を ADR に残しました。
- `flix test` は 21 本が通ります。

つまずきとして、レコードの一部のフィールドが純粋なままだと、効果の不一致 `Unable to unify the effect formulas: 'IO' and 'Pure'.` がレコード全体の位置で報告されます。最初は `getToDoList` だけを直しましたが、`close = () -> ()` も純粋なままだったため、エラーは消えませんでした。どのフィールドが原因かはエラーから読み取りにくいので、枠に入れる関数 `inIO` を先に作ってから、すべてのフィールドに使うのが近道でした。

次章では、取得関数を渡すだけだった依存関係を発展させ、ドメインとアダプタのモデリングを進めます。第 2 章の `\ ef` と、この章の `inIO` が、関数型 DI にどうつながるかを見ます。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』3.7 節の演習問題です。テーマは DDT（ドメイン駆動テスト）と高階関数です。

- 問題文は書籍の要約です。書籍のシグネチャとテストコードは Kotlin で書かれているので、Flix に置き換えて載せています（`???` の箇所が演習で書く部分です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります（Kotlin）
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 3.1: キャッシャーの DDT

- 第 3 章の `ZettaiActions` と同じ形（操作を関数値のレコードにし、シナリオはレコードだけを使う）で、ドメインだけを通す経路の DDT を作ります。書籍は Pesticide で書いています。
- 視点は「客がセルフレジで食品を何点か追加し、合計金額が正しいかを確かめる」です。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
enum Item with Eq, Order {
    case Carrot,
    case Milk
}

type alias CashierActions = {
    setupPrices = Map[Item, Float64] -> Unit \ IO,
    totalFor = String -> Float64 \ IO,
    addItem = (String, Int32, Item) -> Unit \ IO
}

def customerCanBuyAnItem(actions: CashierActions): Unit \ {Assert, IO} = {
    actions#setupPrices(Map#{Item.Carrot => 2.0, Item.Milk => 5.0});
    actions#addItem("alice", 3, Item.Carrot);
    actions#addItem("alice", 1, Item.Milk);
    Assert.assertEq(expected = 11.0, actions#totalFor("alice"))
}
```

<details markdown="1">
<summary>解答例</summary>

ドメインだけで動く操作を `CashierActions` のレコードとして作り、シナリオ関数に渡します。状態は領域の中の `Ref` に持たせ、本連載の `EventStore` と同じく、レコードの効果を引数 `ef` にしました（問題文の `IO` を置き換えます）。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
type alias CashierActions[ef: Eff] = {
    setupPrices = Map[Item, Float64] -> Unit \ ef,
    totalFor = String -> Float64 \ ef,
    addItem = (String, Int32, Item) -> Unit \ ef
}

def domainOnlyActions(rc: Region[r]): CashierActions[r] \ r = {
    let prices = Ref.fresh(rc, Map.empty());
    let carts = Ref.fresh(rc, Map.empty());
    {
        setupPrices = newPrices -> Ref.put(newPrices, prices),
        totalFor = name -> {
            let current = Ref.get(prices);
            Map.getWithDefault(name, Map.empty(), Ref.get(carts))
                |> Map.foldLeftWithKey((total, item, qty) ->
                    total + Map.getWithDefault(item, 0.0, current) * Int32.toFloat64(qty), 0.0)
        },
        addItem = (name, qty, item) -> {
            let all = Ref.get(carts);
            let cart = Map.getWithDefault(name, Map.empty(), all);
            Ref.put(Map.insert(name, Map.insertWith((a, b) -> a + b, item, qty, cart), all), carts)
        }
    }
}

def customerCanBuyAnItem(actions: CashierActions[ef]): Unit \ {Assert, ef} = {
    actions#setupPrices(Map#{Item.Carrot => 2.0, Item.Milk => 5.0});
    actions#addItem("alice", 3, Item.Carrot);
    actions#addItem("alice", 1, Item.Milk);
    Assert.assertEq(expected = 11.0, actions#totalFor("alice"))
}

@Test
def customerCanBuyAnItemDomainOnly(): Unit \ Assert = region rc {
    customerCanBuyAnItem(domainOnlyActions(rc))
}
```

</details>

### 演習 3.2: ディスカウントの DDT

- 割引のロジックを確かめる DDT を追加します。
- 準備の段階でプロモーション（例：ミルク 3 個で 2 個分の値段）を定義し、対象商品を買って割引後の合計を確かめるステップを足します。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
def customerCanBenefitFrom3x2Offer(actions: CashierActions): Unit \ {Assert, IO} = {
    actions#setupPrices(Map#{Item.Carrot => 2.0, Item.Milk => 5.0});
    actions#setup3x2(Item.Milk);
    actions#addItem("alice", 3, Item.Carrot);
    actions#addItem("alice", 3, Item.Milk);
    Assert.assertEq(expected = 16.0, actions#totalFor("alice"))
}
```

<details markdown="1">
<summary>解答例</summary>

`CashierActions` に `setup3x2` を足し、対象の商品について 3 個ごとに 1 個分を引きます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
type alias CashierActions[ef: Eff] = {
    setupPrices = Map[Item, Float64] -> Unit \ ef,
    setup3x2 = Item -> Unit \ ef,
    totalFor = String -> Float64 \ ef,
    addItem = (String, Int32, Item) -> Unit \ ef
}

def domainOnlyActions(rc: Region[r]): CashierActions[r] \ r = {
    let prices = Ref.fresh(rc, Map.empty());
    let promotions = Ref.fresh(rc, Set.empty());
    let carts = Ref.fresh(rc, Map.empty());
    {
        setupPrices = newPrices -> Ref.put(newPrices, prices),
        setup3x2 = item -> Ref.put(Set.insert(item, Ref.get(promotions)), promotions),
        totalFor = name -> {
            let current = Ref.get(prices);
            let offers = Ref.get(promotions);
            Map.getWithDefault(name, Map.empty(), Ref.get(carts))
                |> Map.foldLeftWithKey((total, item, qty) -> {
                    let paidQty = if (Set.memberOf(item, offers)) qty - qty / 3 else qty;
                    total + Map.getWithDefault(item, 0.0, current) * Int32.toFloat64(paidQty)
                }, 0.0)
        },
        addItem = (name, qty, item) -> {
            let all = Ref.get(carts);
            let cart = Map.getWithDefault(name, Map.empty(), all);
            Ref.put(Map.insert(name, Map.insertWith((a, b) -> a + b, item, qty, cart), all), carts)
        }
    }
}
```

</details>

### 演習 3.3: 結果としての関数

- 文字列を受け取り、「その文字列の指定位置の文字を返す関数」を返す関数を書きます。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
def buildCharAtPos(s: String): Int32 -> Char = ???
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
let myCharAtPos = buildCharAtPos("Flix");
Assert.assertEq(expected = 'F', myCharAtPos(0))
```

<details markdown="1">
<summary>解答例</summary>

引数 `s` を閉じ込めた関数を返します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
def buildCharAtPos(s: String): Int32 -> Char = pos -> String.charAt(pos, s)
```

</details>

### 演習 3.4: テンプレートエンジン

- 小さなテンプレートエンジンを作ります。次の 2 つの関数の `???` を実装してください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
enum StringTag with Eq {
    case StringTag(String)
}

def tag(key: String, value: String): (String, StringTag) = ???

def renderTemplate(template: String, data: Map[String, StringTag]): String = ???
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
let template = "Happy Birthday {name} {surname}!\nfrom {sender}.";
let data = List.toMap(List#{
    "name" `tag` "Uberto",
    "surname" `tag` "Barbini",
    "sender" `tag` "PragProg"
});
let actual = renderTemplate(template, data);
let expected = "Happy Birthday Uberto Barbini!\nfrom PragProg.";
Assert.assertEq(expected = expected, actual)
```

<details markdown="1">
<summary>解答例</summary>

`tag` は組を作るだけです。`renderTemplate` はデータを順に畳み込み、`{キー}` を値に置き換えます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
def tag(key: String, value: String): (String, StringTag) = (key, StringTag.StringTag(value))

def renderTemplate(template: String, data: Map[String, StringTag]): String =
    Map.foldLeftWithKey((text, key, stringTag) -> match stringTag {
        case StringTag.StringTag(value) => String.replace(src = "{${key}}", dst = value, text)
    }, template, data)
```

</details>

## この章で書いたコード

- 契約: `apps/flix/zettai/test/ZettaiActions.flix`
- シナリオ: `apps/flix/zettai/test/Scenarios.flix`
- 経路: `apps/flix/zettai/test/Routes.flix`
- HTML の読み戻し: `apps/flix/zettai/test/HtmlReader.flix`
- テスト: `apps/flix/zettai/test/TestAcceptance.flix`、`TestHtmlReader.flix`

## 参照

- Uberto Barbini『From Objects to Functions』第 3 章
- [ADR-046 Flix 版は受け入れテストの経路を関数値のレコードで差し替え、Cucumber を入れない](../../adr/ADR-046-flix-acceptance-by-record-of-functions.md)
