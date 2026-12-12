---
type: Article
title: "第 4 章 ドメインとアダプタのモデリング"
description: "Zettai Kotlin FP 版の第 4 章。小さな関数型と constructor function で依存を渡し、fetcher を差し替えた Hub を HTTP adapter から利用する。"
tags: [article, zettai, kotlin, functional-programming, dependency-injection]
status: draft
generated: { by: anthropic/claude-sonnet-5-5, at: 2026-10-31T05:57:53Z }
---

# 第 4 章 ドメインとアダプタのモデリング

第 3 章では、Cucumber の同じシナリオを domain / HTTP の 2 経路で実行しました。ただし、プロダクションコードで外部の取得方法を組み立てる場所はまだ 1 つの関数だけです。この章では、関数を値として渡す Kotlin の機能を使い、ドメインの操作と adapter の配線を分けます。

## ToDo リストを変更するための新しいストーリーを始める

これから ToDo リストの作成や項目追加へ進みます。その前に、読み取り側の依存関係を整理します。HTTP handler がデータの置き場所を知っていると、変更操作を加えるたびに web と storage の都合が絡みます。

必要な契約は「利用者とリスト名を受け取り、見つかればリストを返す」だけです。

```kotlin
typealias ToDoListFetcher = suspend (User, ListName) -> ToDoList?
```

interface を 1 つ作ることもできます。しかし、この契約には関数が 1 つしかありません。Kotlin の関数型なら、実装クラス、匿名クラス、mock framework を追加せず、必要な振る舞いだけを渡せます。

`suspend` は「必ず別 thread で動く」という意味ではありません。後の章で I/O を接続できる契約にしておき、現在の in-memory 実装は値を返すだけにします。同期 http4k と接続する `runBlocking` は web の最外周に残します。

## 関数型の「依存性の注入」を使う

アプリケーションが公開する操作を、関数プロパティを持つ値で表します。

```kotlin
data class ToDoListHub(
    val getList: ToDoListFetcher,
)
```

Hub を組み立てるのは constructor function です。

```kotlin
fun todoListHub(fetchList: ToDoListFetcher): ToDoListHub =
    ToDoListHub(getList = fetchList)
```

`todoListHub` は関数を受け取る関数なので、高階関数です。DI container が型を走査するのではなく、呼び出し側が依存を値として明示します。テストではラムダをそのまま渡せます。

```kotlin
val hub = todoListHub { actualUser, actualName ->
    if (actualUser == user && actualName == listName) expected else null
}
```

in-memory adapter も同じ契約を返します。実装は application ではなく `zettai.adapter.inmemory` に置き、外側から application の port を実装します。

```kotlin
fun inMemoryFetcher(lists: Map<User, List<ToDoList>>): ToDoListFetcher {
    val snapshot = lists
        .mapValues { (_, todoLists) ->
            todoLists.map { todoList ->
                todoList.copy(items = todoList.items.toList())
            }
        }
        .toMap()

    return { user, listName -> findToDoList(snapshot, user, listName) }
}
```

受け取った map と list は作成時に copy します。外側の `MutableMap` が後から変わっても、注入済み adapter の観測結果は変わりません。read-only 型を使うだけでなく、可変な参照を境界で切るところまでが immutable な設計です。

HTTP adapter は fetcher を直接受け取らず、Hub の操作を呼びます。

```kotlin
fun zettaiHttpApp(hub: ToDoListHub): HttpHandler = routes(
```

```kotlin
val todoList = runBlocking { hub.getList(user, listName) }
```

テストは、値を返す Hub と常に `null` を返す Hub を同じ HTTP adapter へ渡します。200 と 404 が切り替われば、web が storage の実装へ結合していないことを確認できます。

```plantuml
@startuml
component "HTTP adapter" as Http
component "ToDoListHub\n(function property)" as Hub
component "constructor function" as Constructor
component "in-memory fetcher" as Memory
component "test lambda" as Test

Http --> Hub : getList
Constructor --> Hub : creates
Memory --> Constructor : function value
Test --> Constructor : function value
@enduml
```

依存方向は `web -> application -> domain` と `adapter.inmemory -> application / domain` です。差し替えるのは Hub に渡す driven adapter（in-memory fetcher / test lambda）で、HTTP は同じ Hub を利用する driving adapter です。domain は http4k、coroutine runner、Hub を知りません。小さな関数契約が境界にあるため、内側の値と状態変換を外部 framework なしでテストできます。

## 関数型コードをデバックする

関数値を渡す設計では、呼び出し先のクラス名から処理を追う方法が使いにくく見えます。代わりに、関数の入力と出力を観測します。

```kotlin
hub.getList(user, listName) shouldBe expected
hub.getList(User("alice"), listName) shouldBe null
```

mock framework の呼び出し履歴を読む必要はありません。問題を三つの境界へ分けられます。

1. constructor function へ意図した fetcher を渡したか。
2. Hub が受け取った `User` と `ListName` をそのまま fetcher へ渡したか。
3. HTTP adapter が Hub の結果を正しい status と HTML に変換したか。

それぞれを値の比較で確かめると、失敗の場所が狭くなります。`ToDoListHub` 自体は immutable な data class なので、デバッガで見ても「どの依存を持つか」がフィールドとして現れます。

package 境界もテストします。`zettai.domain` から `zettai.application`、`zettai.web`、http4k、coroutine、Arrow を import していないことを `check` に含めました。DI の図だけが正しくても、import が逆流すれば実装は正しくありません。

## 関数型ドメインモデリング

依存関係を整理したので、これから変更する値も太くします。ToDo 項目には期日と状態があります。

```kotlin
enum class ToDoStatus {
    Todo,
    InProgress,
    Done,
    Blocked,
}
```

```kotlin
data class ToDoItem(
    val description: String,
    val dueDate: LocalDate? = null,
    val status: ToDoStatus = ToDoStatus.Todo,
)
```

状態を `String` にすると、`"done"`、`"Done"`、`"DONE"` が別の値になります。enum なら、この章で許した有限個の状態以外は作れません。`dueDate` が nullable なのは、期日なしが正常な業務値だからです。一方、fetcher の nullable は「リストが見つからない」という結果であり、同じ `null` でも意味が違います。取得失敗の型は第 7 章で Arrow の typed error に置き換えます。

既定値を置いたため、これまでの `ToDoItem("write chapter")` はそのまま動きます。状態遷移の規則はまだ実装しません。第 6 章でコマンドを導入するまで、型に場所を作るだけに留めます。章の説明より先にドメインを完成させないためです。

## まとめ

- 1 操作だけの依存を `ToDoListFetcher` という関数型で表しました。
- 関数プロパティを持つ `ToDoListHub` を constructor function で組み立てました。
- in-memory / test fetcher を値として差し替え、同じ Hub を HTTP adapter へ接続しました。
- copy によって adapter 作成後の外部 mutation を切り離しました。
- `ToDoItem` に期日と有限状態を追加し、振る舞いの先回りは避けました。

次章では変更後の値を直接上書きせず、何が起きたかをイベントとして残します。イベント列を再帰と `fold` で状態へ畳み込み、関数合成に現れる法則を property test で確かめます。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』4.6 節の演習問題です。テーマは null 許容型と部分適用です。

- 問題文は要点をまとめた要約です。シグネチャとテストコードは書籍から書き起こしました（書籍のコードは Arrow を使わない Kotlin です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 4.1: 関数 discardUnless

- 述語（predicate）が true のときは値をそのまま返し、false のときは `null` を返す、汎用の高階関数を作ります。
  - 訳注：述語は、引数を 1 つ取り Boolean を返す関数です。ここでは型 `T` をレシーバにして、引数の代わりにしています。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
fun <T> T.discardUnless(predicate: T.() -> Boolean): T? =
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
val itemInProgress = ToDoItem("doing something",
                              status= ToDoStatus.InProgress)
val itemBlocked = ToDoItem("must do something",
                           status= ToDoStatus.Blocked)
expectThat(
    itemInProgress.discardUnless { status == ToDoStatus.InProgress }
).isEqualTo(itemInProgress)
expectThat(
    itemBlocked.discardUnless { status == ToDoStatus.InProgress }
).isEqualTo(null)
```

※ 書籍の本文には「true の場合に null を返す」とありますが、テストでは条件が true のとき元の値を返しています。ここではテストの振る舞いに合わせて要約しました。

<details markdown="1">
<summary>解答例</summary>

述語をレシーバ付きで呼び、結果で分けます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
fun <T> T.discardUnless(predicate: T.() -> Boolean): T? =
    if (predicate()) this else null
```

</details>

### 演習 4.2: null 許容型を返す関数のチェーン呼び出し

- null 許容型を返す関数をつなぐ `andUnlessNull` を実装します。途中の関数が `null` を返したら、後続の関数は呼ばずに `null` を返します。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
infix fun <A: Any, B: Any, C: Any> FUN<A, B?>.andUnlessNull(
    other: FUN<B, C?>): FUN<A, C?> = TODO()
val processUnlessNull = ::extractListData andUnlessNull
    ::fetchListContent andUnlessNull
    ::renderHtml andUnlessNull
    ::createResponse
fun fetchList(request: Request): Response = processUnlessNull(request)
    ?: Response(404, "Not found")
```

<details markdown="1">
<summary>解答例</summary>

前の関数の結果が `null` でなければ、`let` で次の関数に渡します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
infix fun <A : Any, B : Any, C : Any> FUN<A, B?>.andUnlessNull(
    other: FUN<B, C?>
): FUN<A, C?> = { a -> this(a)?.let(other) }
```

</details>

### 演習 4.3: カリー化

- 2 引数の関数を「1 引数の関数を返す 1 引数の関数」に分ける `curry` を実装します。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
fun sum(num1: Int, num2: Int) = num1 + num2
fun strConcat(s1: String, s2: String) = "$s1 $s2"
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
val plus3Fn = ::sum.curry()(3)
expectThat(plus3Fn(4)).isEqualTo(7)
val starPrefixFn = ::strConcat.curry()("*")
expectThat(starPrefixFn("abc")).isEqualTo("* abc")
```

- 続いて、引数を順に適用する中置関数 `+++` を作ります。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
infix fun <A,B> ((A) -> B).`+++`(a: A): B
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
expectThat(curriedConcat `+++` "head" `+++` "tail")
    .isEqualTo("head tail")
val curriedSum = ::sum.curry()
expectThat(curriedSum `+++` 4 `+++` 5).isEqualTo(9)
```

- 同じ考え方で、3・4・5 引数の `curry` も定義できます。

<details markdown="1">
<summary>解答例</summary>

1 つ目の引数を受け取ると、2 つ目の引数を待つ関数を返します。`+++` はただの関数適用です。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
fun <A, B, C> ((A, B) -> C).curry(): (A) -> (B) -> C =
    { a -> { b -> this(a, b) } }

fun <A, B, C, D> ((A, B, C) -> D).curry(): (A) -> (B) -> (C) -> D =
    { a -> { b -> { c -> this(a, b, c) } } }

infix fun <A, B> ((A) -> B).`+++`(a: A): B = this(a)
```

テストの `curriedConcat` は `val curriedConcat = ::strConcat.curry()` です。

</details>

### 演習 4.4: 呼び出し可能なクラス

- Kotlin で部分適用をするなら、呼び出し可能なクラスを使うのが慣用的で簡単です。
- 受信者のファーストネームでパーソナライズした E メール本文を作るクラス `EmailTemplate` を完成させます。コンストラクタの `templateText` をテンプレートにして、`invoke` に渡された `Person` の情報から本文を作ります。演習 3.4 のテンプレートエンジンを使って構いません。
- 異なる人物に対してテンプレートが正しく適用されることを確かめるテストを書きます。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
class EmailTemplate(templateText: String): (Person) -> String {
    fun invoke(aPerson: Person): String = TODO()
}
```

※ 書籍の写真では `}` の位置が斜めに写っていて読み取りにくいため、`invoke` をクラス内に置く形で書き起こしました。書籍の表記どおり `override` は付いていません（Kotlin としてコンパイルするには `override` が必要です）。

<details markdown="1">
<summary>解答例</summary>

テンプレートの文字列をコンストラクタで受け取り、`invoke` で人物ごとの値を当てはめます。演習 3.4 の `tag` と `renderTemplate` を使います。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
data class Person(val firstName: String, val lastName: String)

class EmailTemplate(private val templateText: String) : (Person) -> String {
    override fun invoke(aPerson: Person): String =
        renderTemplate(
            templateText,
            mapOf("name" tag aPerson.firstName, "surname" tag aPerson.lastName)
        )
}

class EmailTemplateTest {
    @Test
    fun `template is personalised for each person`() {
        val template = EmailTemplate("Dear {name}, welcome!")
        expectThat(template(Person("Ann", "Smith"))).isEqualTo("Dear Ann, welcome!")
        expectThat(template(Person("Bob", "Jones"))).isEqualTo("Dear Bob, welcome!")
    }
}
```

</details>

## この章で書いたコード

- ドメイン値: `apps/kotlin-fp/zettai/zettai-step3-domain-events/src/main/kotlin/zettai/domain/ToDoList.kt`
- Hub: `apps/kotlin-fp/zettai/zettai-step3-domain-events/src/main/kotlin/zettai/application/ToDoListHub.kt`
- in-memory adapter: `apps/kotlin-fp/zettai/zettai-step3-domain-events/src/main/kotlin/zettai/adapter/inmemory/InMemoryToDoListFetcher.kt`
- HTTP adapter: `apps/kotlin-fp/zettai/zettai-step3-domain-events/src/main/kotlin/zettai/web/ZettaiHttpApp.kt`
- テスト: `apps/kotlin-fp/zettai/zettai-step3-domain-events/src/test/kotlin/zettai/`

## 参照

- Uberto Barbini『From Objects to Functions』第 4 章
- Michał Płachta『Grokking Functional Programming』Kotlin 版。関数を値として渡し、小さな純粋関数を合成する方針を参照しました
- [ADR-039 関数型 DI は suspend の関数型と constructor function にし、runBlocking は web の最外周に置く](../../../adr/ADR-039-suspend-function-ports.md)

