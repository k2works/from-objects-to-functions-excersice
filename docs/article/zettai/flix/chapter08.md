---
type: Article
title: "第 8 章 ファンクタを使ってイベントを射影する"
description: "Zettai 連載 Flix 版の第 8 章。イベントを、状態ではなく画面向けの行へ畳み込む。状態への適用と射影で食い違っていた規則を共有し、射影が再生した状態の数え直しと一致することを全パターンで確かめる。読み取り専用の QueryHub で CQRS に到達する。"
tags: [article, zettai, flix, projection, cqrs, functor, chapter]
status: draft
generated: { by: anthropic/claude-sonnet-5-5, at: 2026-11-02T23:00:00Z }
---

# 第 8 章 ファンクタを使ってイベントを射影する

前章で失敗を型に載せました。この章では、表示のしかたを見直します。

きっかけは困りごとです。**ドメインの状態と、画面が欲しい形が違う**のです。

後の章で書き換わったコードのブロックには、この章を書いた時点のコミットを示してあります。

## イベントを射影する

第 5 章から、状態を `ToDoListState` という 1 つの型で持ってきました。コマンドを判断するとき、この形は都合がよいです。「同名のリストがすでにあるか」「その項目は今どの状態か」を判断する情報がそろっています。

### 画面が欲しいものは違う

利用者に「リストの一覧」を見せたいとします。画面に出したいのは、たとえばこうです。

| リスト名 | 項目数 | 完了 |
| :--- | :--- | :--- |
| book | 3 | 1 |
| shop | 5 | 5 |

`ToDoListState` から作れます。ただし画面ごとに状態から読み替えるコードを書くと、同じような変換が散らばります。そして**状態を持つ理由が 2 つ混ざります**。

| 状態を持つ理由 | 必要な形 |
| :--- | :--- |
| 業務ルールを判断する（コマンド側） | 判断に必要な情報がそろっている形 |
| 画面に見せる（クエリ側） | 表示したい形 |

1 つの型で両方を満たそうとすると、どちらにも最適でない形になります。

### 表示用のモデルを別に作る

表示のためのモデルを別に持ちます。

```flix
    pub enum ToDoListRow(ListName, Int32, Int32) with Eq, ToString
```

リスト名、項目数、完了数です。この行を、どこから作るか。**イベントから作ります。**

### 第 5 章と同じ形

第 5 章の `replayFrom` を思い出してください。

```flix
    pub def replayFrom(initial: ToDoListState, events: List[ToDoListEvent]): ToDoListState =
        List.foldLeft(Domain.Events.apply, initial, events)
```

射影も同じ `foldLeft` です。

```flix
    pub def projectFrom(user: User, events: List[ToDoListEvent]): List[ToDoListRow] =
        events
            |> List.filter(e -> owner(e) == user)
            |> List.foldLeft(step, Map#{})
            |> Map.toList
            |> List.map(toRow)
```

**違うのは畳み込む先だけです。** 同じイベントの列を、状態ではなく行へ畳み込みます。状態を上書きしていたら、あとから別の形が欲しくなったときに作り直せません。イベントが残っているので、いくつでも射影を作れます。

### 射影を実装する

畳み込みの途中経過は、リスト名から項目の列への対応です。

```flix
    def step(lists: Lists, event: ToDoListEvent): Lists =
        match event {
            case ToDoListEvent.ListCreated(_, name) => Map.insert(name, Nil, lists)
            case ToDoListEvent.ItemAdded(_, name, item) =>
                match Map.get(name, lists) {
                    case Some(items) => Map.insert(name, items ::: item :: Nil, lists)
                    case None        => lists
                }
            case ToDoListEvent.ItemStatusChanged(_, name, description, status) =>
                match Map.get(name, lists) {
                    case Some(items) => Map.insert(name, Domain.changeStatus(items, description, status), lists)
                    case None        => lists
                }
        }
```

作成されていないリストへの `ItemAdded` は無視します。最後に、各リストの項目数と完了数を数えて行にします。

```flix
    def toRow(entry: (ListName, List[ToDoItem])): ToDoListRow =
        match entry {
            case (name, items) => ToDoListRow.ToDoListRow(name, List.length(items), List.count(isDone, items))
        }
```

行の並びは、リスト名の昇順です。Flix の `Map` が、キーの順序で並べて持つためです。

### 規則を共有して食い違いを直す

射影を書くとき、状態の `apply` と射影の両方に「項目の状態を変える」規則が要ることに気づきました。ところが、第 6 章で書いた実装を確かめると、**食い違い**がありました。

- コマンドの `handle` は、説明が一致する項目のうち**最初の 1 件**で、遷移が許されるかを確かめる
- 状態の `apply` は、説明が一致する**すべての項目**の状態を変える

同じ説明の項目が 2 つあると、先頭の項目で遷移を確かめたのに、2 つ目の項目まで変わってしまいます。第 6 章のテストは、同じ説明の項目が 1 つしかない場合だけでした。

テストを先に書くと、本物の Red になりました。

```flix
    @Test
    def aStatusChangeAppliesOnlyToTheFirstItemWithThatDescription(): Unit \ Assert = {
        use Domain.Events.ToDoListEvent.ItemStatusChanged;
        let events = List#{
            ListCreated(uberto(), book()),
            ItemAdded(uberto(), book(), Domain.todo("a")),
            ItemAdded(uberto(), book(), Domain.todo("a")),
            ItemStatusChanged(uberto(), book(), "a", Domain.ToDoStatus.Done)
        };
        let state = List.foldLeft(Domain.Events.apply, Domain.Events.empty(), events);
        Assert.assertEq(
            expected = Some(ToDoList.ToDoList(book(), List#{
                Domain.ToDoItem.ToDoItem("a", Domain.ToDoStatus.Done),
                Domain.todo("a")
            })),
            Domain.Events.listFor(state, uberto(), book())
        )
    }
```

規則を小さな関数に抜き出し、状態の適用と射影の両方がそれを呼ぶようにしました。

```flix
    pub def changeStatus(items: List[ToDoItem], description: String, status: ToDoStatus): List[ToDoItem] =
        match items {
            case Nil => Nil
            case ToDoItem.ToDoItem(d, _) :: rest if d == description => ToDoItem.ToDoItem(d, status) :: rest
            case item :: rest => item :: changeStatus(rest, description, status)
        }
```

それでも、畳み込みの骨格は、状態と射影で 2 か所に残ります。2 つが一致することは、あとで全パターンのテストにします。

## ファンクタに対するクエリの実行

射影した結果を、画面向けの別の値に変換することを考えます。取り出した行に `map` をかけます。

この章の時点では、読み出しは失敗しません。第 9 章でデータベースから読むようになると、読み出しが失敗しうるようになり、クエリの結果は `Result[ZettaiError, List[ToDoListRow]]` になります。第 7 章の `Result` の中に `List` が入る形です。その二重の文脈でも `map` の法則が保たれることを、先に確かめておきます。

```flix
    type alias QueryResult = Result[ZettaiError, List[ToDoListRow]]
```

`Result.map` で中の `List` を取り出し、さらに `List.map` で各行を変換します。`map` が二重になります。

```flix
    def mapRows(f: ToDoListRow -> b, result: Result[ZettaiError, List[ToDoListRow]]): Result[ZettaiError, List[b]] =
        Result.map(rows -> List.map(f, rows), result)
```

### 同じ法則が成り立つ

第 7 章で確かめた恒等則と合成則を、この二重の `map` で確かめます。成功の値は、射影の全パターン（長さ 2 まで）から作った行の列、失敗は 2 種類です。

```flix
    @Test
    def theNestedMapPreservesIdentity(): Unit \ Assert =
        List.forEach(r -> Assert.assertEq(expected = r, mapRows(row -> row, r)), results())
```

```flix
    @Test
    def theNestedMapComposes(): Unit \ Assert =
        List.forEach(r ->
            List.forEach(f ->
                List.forEach(g ->
                    Assert.assertEq(
                        expected = mapRows(row -> g(f(row)), r),
                        Result.map(values -> List.map(g, values), mapRows(f, r))),
                    intToText()),
                rowToInt()),
            results())
```

失敗は、二重の層をそのまま通り抜けます。

```flix
    @Test
    def aFailureFlowsThroughBothLayersUntouched(): Unit \ Assert = {
        let failure: QueryResult = Err(ZettaiError.ListNotFound(User.User("uberto"), ListName.ListName("book")));
        Assert.assertEq(expected = failure, mapRows(row -> row, failure))
    }
```

これらのテストは、書いた時点ですでに通りました。確かめているのは標準の `map` の性質で、新しく作った実装ではないからです。**Red を確認できないテストは、何かを確かめる前に、確かめる対象が実装でないことを自覚しておく必要があります。** ここでは、重ねても法則が保たれるという事実を、あとの章の前提として固定する意味で残しました。

## ファンクタの観点から考察する

ここまでで、`map` が出てくる型が並びました。

| 型 | `map` の意味 | 章 |
| :--- | :--- | :--- |
| `List[a]` | 各要素に適用する | 標準ライブラリ |
| `Result[e, a]` | 成功なら適用し、失敗はそのまま流す | 7 |
| `Result[e, List[a]]` | 成功なら各要素に適用する | 8 |

どれも恒等則と合成則を満たします。ファンクタを 2 つ重ねても、法則は保たれます。重ねた `map` を 1 回にまとめられるのは、この法則があるからです。

Kotlin 版は、`ToDoListProjection` に自作の `map` を持たせ、その法則を確かめました。Flix 版では、ファンクタ自体を作りません。標準の `List.map` と `Result.map` に委ね、確かめるのは「重ねても法則が保たれる」ことと、「射影の結果が再生した状態と一致する」ことです。

一致は、全パターンで確かめます。2 人の利用者、1 つのリスト、1 つの項目、2 つの状態から作った起こりうるイベント 8 種類を、長さ 4 まで並べます。

```flix
    @Test
    def theProjectionMatchesTheCountsOfTheReplayedState(): Unit \ Assert =
        List.forEach(events ->
            List.forEach(user ->
                Assert.assertEq(expected = rowsFromState(user, events), Domain.Queries.Projection.projectFrom(user, events)),
                List#{uberto(), alice()}),
            Gen.projectionListsUpTo(4))
```

`rowsFromState` は、イベントを再生した状態から、行を数え直したものです。

```flix
    def rowsFromState(user: User, events: List[ToDoListEvent]): List[ToDoListRow] = {
        let state = Domain.Events.Replay.replayFrom(Domain.Events.empty(), events);
        match Domain.Events.listFor(state, user, book()) {
            case None => Nil
            case Some(Domain.ToDoList.ToDoList(name, items)) =>
                List#{ToDoListRow.ToDoListRow(
                    name,
                    List.length(items),
                    List.count(item -> match item { case Domain.ToDoItem.ToDoItem(_, s) => s == ToDoStatus.Done }, items)
                )}
        }
    }
```

このテストが本当に食い違いを検出できるのか、射影の規則を壊して確かめました。`Domain.changeStatus` を使わず、「同じ説明の項目すべてを変える」処理に書き換えると、このテストと、同じ説明の項目の個別テストの 2 本が落ちました。元に戻すと、すべて通ります。

## コマンドクエリ責務分離(CQRS)

ここまでで、書く側と読む側が分かれました。

- 書く側: コマンドを受け取り、状態を見て、イベントを追記する（第 6 章の `CommandHub`）
- 読む側: イベントを、画面向けの行に畳み込む（この章の `QueryHub`）

読む側の入口は、読み取り専用です。

<!-- code-check: ignore この章を書いた時点のコード（コミット 37daacd）。第 9 章で EventStore と QueryHub の戻り値を Result に変えた -->
```flix
    pub type alias QueryHub[ef: Eff] = {
        listRows = User -> List[ToDoListRow] \ ef
    }
```

<!-- code-check: ignore この章を書いた時点のコード（コミット 37daacd）。第 9 章で EventStore と QueryHub の戻り値を Result に変えた -->
```flix
    pub def queryHub(store: EventStore[ef]): QueryHub[ef] = {
        listRows = user -> Domain.Queries.Projection.projectFrom(user, store#load())
    }
```

`QueryHub` のレコードには、コマンドを実行するフィールドがありません。**読む側から書く操作を呼ぶことは、型として書けません。** `QueryHub` に `execute` を呼ぼうとすると、コンパイルが次のように拒否します。

```bash
>> Unable to unify the types: '(  )' and '( execute = ToDoListCommand -> t1 \ e0 | r2 )'.
```

`QueryHub` の型 `{ listRows = ... }` に、`execute` が無いという意味です。

2 つの入口は、同じイベントストアを、別々の窓から見ます。

<!-- code-check: ignore この章を書いた時点のコード（コミット 37daacd）。第 9 章で EventStore と QueryHub の戻り値を Result に変えた -->
```flix
    def rowsAfter(commands: List[Domain.Commands.ToDoListCommand]): List[ToDoListRow] = {
        region rc {
            let store = Application.EventStore.inMemory(rc);
            let commandHub = Application.CommandHub.commandHub(store);
            let queryHub = Application.QueryHub.queryHub(store);
            List.forEach(c -> { let _ = commandHub#execute(c); () }, commands);
            queryHub#listRows(uberto())
        }
    }
```

書いた結果は、読む側から見えます。拒否されたコマンドは、読む側にも現れません。

<!-- code-check: ignore この章を書いた時点のコード（コミット 37daacd）。第 9 章で EventStore と QueryHub の戻り値を Result に変えた -->
```flix
    @Test
    def aRejectedCommandDoesNotShowUpInTheRows(): Unit \ Assert =
        Assert.assertEq(
            expected = List#{ToDoListRow.ToDoListRow(book(), 0, 0)},
            rowsAfter(List#{CreateToDoList(uberto(), book()), CreateToDoList(uberto(), book())})
        )
```

2 度目の作成は拒否されるので、行は 1 つのままです。

この分離で得たものは、**表示の都合で、業務の判断を壊さない**ことです。画面に別の列が欲しくなったら、`ToDoListRow` と `projectFrom` だけを変えます。コマンドの判断や、状態の型には触れません。

一方で、この版の `QueryHub` は、呼ぶたびにイベントを頭から畳み込み直します。イベントが増えると、読み取りが遅くなります。畳み込んだ結果を保存しておく仕組みは、この章では作っていません。永続化を扱う第 9 章で、改めて考えます。

## まとめ

- 状態を判断のための形、行を表示のための形として分け、行をイベントから畳み込みました。
- 状態への適用と射影の間にあった「同じ説明の項目」の扱いの食い違いを、テストで見つけ、共有する関数 `Domain.changeStatus` に直しました。
- `Result` と `List` を重ねた `map` が、恒等則と合成則を保つことを確かめました。
- 射影の結果が、再生した状態から数え直した行と一致することを、起こりうるイベント列の全パターンで確かめました。規則を壊すと検出できることも確かめました。
- 読み取り専用の `QueryHub` を `CommandHub` と並べ、型として書く側と読む側を分けました。
- `flix test` は 79 本が通ります。

次章では、イベントストアをデータベースに替えます。JDBC を Java 相互運用で呼び、**効果の保証が切れる場所**がもう 1 つ増えます。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』8.6 節の演習問題です。テーマは遅延シーケンスと射影です。

- 問題文は書籍の要約です。書籍のシグネチャとテストコードは Kotlin で書かれているので、Flix に置き換えて載せています（`???` の箇所が演習で書く部分です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります（Kotlin）
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 8.1: 遅延計算機

- 遅延評価の演習です。書籍は Kotlin の `Sequence` を使います。Flix では `DelayList` や `Iterator` が遅延評価です。
- 2 つの正の整数の間にあるすべての奇数について、その二乗の和を求めます。書籍には、次のような for ループによる非関数型の実装が載っています（Flix では、可変の参照 `Ref` を region の中で使って同じ形にしています）。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
def isOdd(n: Int64): Bool = Int64.remainder(n, 2i64) != 0i64

def sumOfOddSquares(lo: Int64, hi: Int64): Int64 = region rc {
    let tot = Ref.fresh(rc, 0i64);
    foreach (i <- Range.Range(lo, hi + 1i64)) {
        if (isOdd(i)) Ref.put(Ref.get(tot) + i * i, tot) else ()
    };
    Ref.get(tot)
}
```

- これを `List` で書き直すと、とても遅くなったり、メモリが足りなくなったりします。代わりに遅延評価（`DelayList` か `Iterator`）で実装し直してください。
- 3 つの実装（ループ、`List`、遅延評価）の性能を比べてもよいでしょう。ただし、ループがやはり最速になりやすい点に注意してください。

※ `sumOfOddSquares` の宣言行は書籍の写真の上端で切れており、引数リストが読めませんでした。本体の `numbers` から、範囲を表す引数があると考えられます。ここでは範囲の両端を受け取る形にしています。

<details markdown="1">
<summary>解答例</summary>

`DelayList` は要素を必要になるまで作らない、遅延評価のリストです。`filter`・`map`・合計を 1 要素ずつ流し、途中の `List` を作りません。標準の `range` は `Int32` を取るので、範囲は `Int32` で受け取り、二乗する前に `Int64` に広げます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
def sumOfOddSquaresLazy(lo: Int32, hi: Int32): Int64 =
    DelayList.range(lo, hi + 1)
        |> DelayList.map(Int32.toInt64)
        |> DelayList.filter(isOdd)
        |> DelayList.map(i -> i * i)
        |> DelayList.foldLeft((a, b) -> a + b, 0i64)

def sumOfOddSquaresList(lo: Int32, hi: Int32): Int64 =
    List.range(lo, hi + 1)
        |> List.map(Int32.toInt64)
        |> List.filter(isOdd)
        |> List.map(i -> i * i)
        |> List.foldLeft((a, b) -> a + b, 0i64)
```

時間を測るには `Time.Epoch.nanoseconds()` などを前後で呼びます。`List` 版だけが途中で大きなリストを作ります。

</details>

### 演習 8.2: ステートフルな関数

- `nextFunction` を作ります。書籍は Kotlin の呼び出し可能なクラスにしています。Flix では、region の中の `Ref` に状態を持たせた関数を返します。状態を持つことが、効果 `r` として型に出ます。呼び出すたびにリストの次の要素を返す、ステートフルな関数として働きます。
- ここでの「ステートフル」は、呼び出しをまたいで自分の状態（リスト内の現在位置）を覚えていることです。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
def nextFunction(rc: Region[r], list: List[t]): (Unit -> Option[t] \ r) \ r = ???
```

- 次のように使えるように実装してください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
region rc {
    let names = List#{"Ann", "Bob", "Charlie", "Dorothy"};
    let nextName = nextFunction(rc, names);
    Assert.assertEq(expected = Some("Ann"), nextName());
    Assert.assertEq(expected = Some("Bob"), nextName());
    Assert.assertEq(expected = Some("Charlie"), nextName());
    Assert.assertEq(expected = Some("Dorothy"), nextName());
    Assert.assertEq(expected = None, nextName())
}
```

※ 書籍の Kotlin コードでは `invoke()` の戻り値が `T` になっていますが、テストでは最後に `null` を返すため `T?` にする必要があります。ここでは最初から `Option[t]` にしています。

<details markdown="1">
<summary>解答例</summary>

次に返す位置を、領域 `rc` の中の `Ref` に持ちます。返す関数はその `Ref` を読み書きするので、効果 `r` を持ちます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
def nextFunction(rc: Region[r], list: List[t]): (Unit -> Option[t] \ r) \ r = {
    let index = Ref.fresh(rc, 0);
    () -> {
        let i = Ref.get(index);
        Ref.put(i + 1, index);
        List.nth(i, list)
    }
}
```

</details>

### 演習 8.3: エレベータの射影

- 第 6 章の演習のエレベータの続きです。複数のエレベータが同時に動いている前提で、各エレベータの現在の状態を追う射影を作ります。
- 射影の行は、次のような形になります。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
type alias ElevatorProjectionRow = {
    elevatorId = Int32,
    floor = Int32,
    state = ElevatorState
}
```

- エレベータのイベントに ID を含めるように変え、そのイベントを処理して射影を作ります。射影はエレベータごとに 1 行を持ち、Zettai と同じ形に従います。
- イベントの永続化は要りません。次のインタフェースを実装すれば十分です。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```flix
type alias ElevatorProjection = {
    allRows = Unit -> List[ElevatorProjectionRow],
    getRow = Int32 -> Option[ElevatorProjectionRow]
}
```

- 射影が期待どおりに動くことを確かめるユニットテストを追加します。

※ 書籍の Kotlin コードの `interface ElevatorProjection: {` には、余分なコロンが付いています。

<details markdown="1">
<summary>解答例</summary>

イベントにエレベータの ID を持たせ、射影は ID ごとの行を更新します。射影はレコードの関数にし、行と読んだ位置は領域の中の `Ref` に持ちます。レコードには等しさが定義されていないので、テストでは行を組に直して比べます。まだ読んでいないイベントだけを処理する形は Zettai の射影と同じです。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```flix
enum ElevatorState with Eq, ToString {
    case Waiting,
    case Traveling,
    case OutOfOrder
}

enum ElevatorEvent {
    case Departed(Int32, Int32, Int32),
    case Arrived(Int32, Int32),
    case Broke(Int32, Int32)
}

type alias ElevatorProjection[ef: Eff] = {
    allRows = Unit -> List[ElevatorProjectionRow] \ ef,
    getRow = Int32 -> Option[ElevatorProjectionRow] \ ef
}

def rowFor(event: ElevatorEvent): ElevatorProjectionRow = match event {
    case ElevatorEvent.Departed(id, origin, _) => { elevatorId = id, floor = origin, state = ElevatorState.Traveling }
    case ElevatorEvent.Arrived(id, floor)    => { elevatorId = id, floor = floor, state = ElevatorState.Waiting }
    case ElevatorEvent.Broke(id, floor)      => { elevatorId = id, floor = floor, state = ElevatorState.OutOfOrder }
}

def inMemoryProjection(rc: Region[r], fetchEvents: Unit -> List[ElevatorEvent] \ r): ElevatorProjection[r] \ r = {
    let rows = Ref.fresh(rc, Map.empty());
    let processed = Ref.fresh(rc, 0);
    let update = () -> {
        let events = fetchEvents();
        let newRows = List.drop(Ref.get(processed), events)
            |> List.map(rowFor)
            |> List.foldLeft((acc, row) -> Map.insert(row#elevatorId, row, acc), Ref.get(rows));
        Ref.put(newRows, rows);
        Ref.put(List.length(events), processed)
    };
    {
        allRows = () -> { update(); Map.valuesOf(Ref.get(rows)) },
        getRow = id -> { update(); Map.get(id, Ref.get(rows)) }
    }
}

@Test
def projectionKeepsOneRowPerElevator(): Unit \ Assert = region rc {
    let events = Ref.fresh(rc, List#{
        ElevatorEvent.Departed(1, 0, 4), ElevatorEvent.Departed(2, 0, 2), ElevatorEvent.Arrived(2, 2)
    });
    let projection = inMemoryProjection(rc, () -> Ref.get(events));
    let asTuple = row -> (row#elevatorId, row#floor, row#state);
    Assert.assertEq(expected = List#{(1, 0, ElevatorState.Traveling), (2, 2, ElevatorState.Waiting)},
        List.map(asTuple, projection#allRows()));

    Ref.put(Ref.get(events) ::: List#{ElevatorEvent.Broke(1, 3)}, events);
    Assert.assertEq(expected = Some((1, 3, ElevatorState.OutOfOrder)), Option.map(asTuple, projection#getRow(1)));
    Assert.assertEq(expected = None, Option.map(asTuple, projection#getRow(3)))
}
```

</details>

## この章で書いたコード

- 射影: `apps/flix/zettai/src/Domain.Queries.Projection.flix`
- 読み取り専用の入口: `apps/flix/zettai/src/Application.QueryHub.flix`
- 共有する規則: `apps/flix/zettai/src/Domain.flix`
- テスト: `apps/flix/zettai/test/TestProjection.flix`、`TestQueryHub.flix`、`TestQueryFunctor.flix`、`TestEvents.flix`

## 参照

- Uberto Barbini『From Objects to Functions』第 8 章
- [Flix 公式ドキュメント](https://doc.flix.dev/)
