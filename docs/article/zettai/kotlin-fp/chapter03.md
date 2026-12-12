---
type: Article
title: "第 3 章 ドメインの定義とテスト"
description: "Zettai Kotlin FP 版の第 3 章。Gherkin と Cucumber を使い、同じ受入シナリオを domain と HTTP の 2 経路で実行してドメインとインフラストラクチャを分離する。"
tags: [article, zettai, kotlin, functional-programming, cucumber, gherkin]
status: draft
generated: { by: openai-codex/gpt-5, at: 2026-10-30T05:25:22Z }
---

# 第 3 章 ドメインの定義とテスト

第 2 章のテストは HTTP の縦串をよく確かめますが、URL、status、HTML まで知っています。この章では「ユーザーが自分の ToDo リストを見られる」という業務の言葉を中心に戻します。

## 受け入れテストを改善する

業務の期待を Gherkin で書きます。

```gherkin
シナリオ: ToDo リストの項目を見る
  前提 ユーザー "uberto" がリスト "book" に次の項目を持っている
    | write chapter |
    | publish book  |
  もし ユーザーがリスト "book" を見る
  ならば 項目は次のとおりである
    | write chapter |
    | publish book  |
```

feature には業務の振る舞いだけがあります。domain / HTTP の実行マトリクスは step definitions が担当し、URL や status とともに feature から取り除きます。これでインフラの変更と業務仕様の変更を区別できます。DataTable を使うため、カンマを含む項目も 1 つの値として表せます。

## 高階関数を使う

テストが使う操作を、ドメインの型だけで定義します。

```kotlin
data class ZettaiActions(
    val name: String,
    val setUp: (User, ToDoList) -> Unit,
    val getToDoList: (User, ListName) -> List<ToDoItem>?,
)
```

`ZettaiActions` は関数値を保持する test adapter の契約です。constructor は関数を受け取る高階関数であり、継承ではなく値の差し替えで経路を組み立てます。プロダクションコードの DI コンテナではありません。

domain 経路は `web` を通らず、functional core の取得関数を直接呼びます。

```kotlin
fun domainActions(): ZettaiActions {
    val lists = mutableMapOf<User, List<ToDoList>>()
    return ZettaiActions(
        name = "domain",
        setUp = lists::add,
        getToDoList = { user, listName -> findToDoList(lists, user, listName)?.items },
    )
}
```

HTTP 経路は実際のパスを組み立てて `HttpHandler` を呼び、HTML から項目を読み戻します。両者の戻り値は同じ `List<ToDoItem>?` です。

## ドメインとインフラストラクチャの分離

2 つの経路は、同じ契約の別実装です。

```plantuml
@startuml
title 同じシナリオを通る 2 つの経路
component "Gherkin scenario" as Feature
component "Cucumber steps" as Steps
component "ZettaiActions\n(function values)" as ZettaiActions
component "domainActions()" as DomainActions
component "httpActions()" as HttpActions
component "functional core" as Core
component "http4k adapter" as Http

Feature --> Steps
Steps --> ZettaiActions
DomainActions --> ZettaiActions : creates
HttpActions --> ZettaiActions : creates
DomainActions --> Core
HttpActions --> Http
Http --> Core
@enduml
```

domain 経路だけが失敗すれば、ドメインの振る舞いに問題があります。HTTP 経路だけが失敗すれば、パス変換、status、HTML のどこかに問題があります。両方を同じ期待で実行することで、adapter が業務判断を追加していないことを検証できます。

2 経路の組み立てと反復は step definitions に閉じ込めます。

```kotlin
private val actionPaths = listOf(domainActions(), httpActions())
```

各 step は `actionPaths` の両方へ同じ値を渡します。プロダクションコードにも Gherkin feature にも Cucumber の経路名は入りません。テストの実行方法をドメイン設計と業務仕様へ漏らさないためです。

## ドメインからテストを駆動する

step definitions は Gherkin の文字列を値型へ変換します。

```kotlin
val descriptions = items.asLists().flatten().filterNotNull()
val list = ToDoList(ListName(listName), descriptions.map { ToDoItem(it) })
actionPaths.forEach { it.setUp(owner, list) }
```

以後の検証は `String` ではなく `ToDoItem` のリスト同士で行います。HTTP 経路だけが HTML という外部表現を扱い、step definitions と domain 経路はドメインの値を扱います。

各 scenario で step definitions と action が新しく作られるため、可変のテストデータはシナリオ間で共有されません。順序に依存するテストを避けるため、状態の寿命も実行単位に合わせます。

## Gherkin を Cucumber で実行する

既存 Kotlin 版は DDT を Pesticide で実行します。Kotlin FP 版はユーザー指定に従い、Gherkin と Cucumber を使います。ライブラリの目的は違いますが、ここで守りたい性質は同じです。

- シナリオは業務の言葉で記述する。
- 実行経路の詳細を scenario から分離する。
- 1 つの期待を domain / HTTP の双方で実行する。

Cucumber は業務 scenario を 1 回実行し、step definitions が各操作を domain / HTTP の両方へ適用します。検証時は `withClue` に経路名を渡すため、失敗した経路を識別できます。

```text
RunCucumberTest > ToDo リストを見る > ToDo リストの項目を見る PASSED
```

この選択では Pesticide の actor DSL を再現しません。Cucumber が持つ feature、step definitions、scenario lifecycle をそのまま使い、Zettai 固有なのは小さな `ZettaiActions` 契約と 2 つの adapter だけにします。

## まとめ

- HTTP 詳細を feature から除き、業務の言葉で受入仕様を書きました。
- `ZettaiActions` を境に domain / HTTP の実行方法を差し替えました。
- 同じ業務 scenario の各操作を 2 経路へ適用し、adapter が振る舞いを変えないことを確かめました。
- 経路選択と可変なテスト状態を test code に閉じ込めました。
- Pesticide の DSL を移植せず、Cucumber の標準的な構造へ委ねました。

次章では、取得関数を渡すだけだった依存関係を発展させ、ドメインと adapter のモデリングを進めます。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』3.7 節の演習問題です。テーマは DDT（ドメイン駆動テスト）と高階関数です。

- 問題文は要点をまとめた要約です。シグネチャとテストコードは書籍から書き起こしました（書籍のコードは Arrow を使わない Kotlin です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

> **本連載の実装との対応**: 本連載の Kotlin FP 版は、受け入れテストを Pesticide ではなく Gherkin と Cucumber で書いています（第 3 章）。演習 3.1・3.2 のシナリオは、Gherkin の feature と step 定義で書いても構いません。

### 演習 3.1: キャッシャーの DDT

- Pesticide の Web サイトの説明を参考に、`DomainOnly` の DDT を作ります。
- 視点は「客がセルフレジで食品を何点か追加し、合計金額が正しいかを確かめる」です。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
enum class Item { carrot, milk }
interface CashierActions : DdtActions<DdtProtocol> {
    fun setupPrices(prices: Map<Item, Double>)
    fun totalFor(actorName: String): Double
    fun addItem(actorName: String, qty: Int, item: Item)
}
class CashierDDT : DomainDrivenTest<CashierActions>(allActions) {
    val alice by NamedActor(::Customer)
    @DDT
    fun `customer can buy an item`() = ddtScenario {
        val prices = mapOf(carrot to 2.0, milk to 5.0)
        setUp {
            setupPrices(prices)
        }.thenPlay(
            alice.`can add #qty #item`(3, carrot),
            alice.`can add #qty #item`(1, milk),
            alice.`check total is #total`(11.0)
        )
    }
}
```

<details markdown="1">
<summary>解答例</summary>

アクター、ドメインだけで動く操作、テスト対象のレジの 3 つを用意します。ステップ名の `#qty` などは、`step` に渡した引数で置き換わります。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
data class Customer(override val name: String) : DdtActor<CashierActions>() {
    fun `can add #qty #item`(qty: Int, item: Item) =
        step(qty, item) { addItem(name, qty, item) }

    fun `check total is #total`(total: Double) =
        step(total) { expectThat(totalFor(name)).isEqualTo(total) }
}

class DomainOnlyCashierActions : CashierActions {
    override val protocol: DdtProtocol = DomainOnly
    private var cashier = Cashier()

    override fun prepare(): DomainSetUp {
        cashier = Cashier()
        return Ready
    }

    override fun tearDown(): CashierActions = this

    override fun setupPrices(prices: Map<Item, Double>) = cashier.setPrices(prices)
    override fun addItem(actorName: String, qty: Int, item: Item) = cashier.add(actorName, qty, item)
    override fun totalFor(actorName: String): Double = cashier.totalFor(actorName)
}

val allActions = listOf(DomainOnlyCashierActions())

class Cashier {
    private var prices: Map<Item, Double> = emptyMap()
    private val carts = mutableMapOf<String, Map<Item, Int>>()

    fun setPrices(newPrices: Map<Item, Double>) {
        prices = newPrices
    }

    fun add(customer: String, qty: Int, item: Item) {
        val cart = carts[customer].orEmpty()
        carts[customer] = cart + (item to (cart[item] ?: 0) + qty)
    }

    fun totalFor(customer: String): Double =
        carts[customer].orEmpty().entries.sumOf { (item, qty) -> prices.getValue(item) * qty }
}
```

</details>

### 演習 3.2: ディスカウントの DDT

- 割引のロジックを確かめる DDT を追加します。
- `setUp` でプロモーション（例：ミルク 3 個で 2 個分の値段）を定義し、対象商品を買って割引後の合計を確かめるステップを足します。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
@DDT
fun `customer can benefit from 3x2 offer`() = ddtScenario {
    val prices = mapOf(carrot to 2.0, milk to 5.0)
    setUp {
        setupPrices(prices)
        setup3x2(milk)
    }.thenPlay(
        alice.`can add #qty #item`(3, carrot),
        alice.`can add #qty #item`(3, milk),
        alice.`check total is #total`(16.0)
    )
}
```

<details markdown="1">
<summary>解答例</summary>

`CashierActions` に `setup3x2` を足し、レジは対象の商品について 3 個ごとに 1 個分を引きます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
interface CashierActions : DdtActions<DdtProtocol> {
    fun setupPrices(prices: Map<Item, Double>)
    fun setup3x2(item: Item)
    fun totalFor(actorName: String): Double
    fun addItem(actorName: String, qty: Int, item: Item)
}

// DomainOnlyCashierActions に追加する
override fun setup3x2(item: Item) = cashier.add3x2(item)

// Cashier を次のように変える
class Cashier {
    private var prices: Map<Item, Double> = emptyMap()
    private var promotions: Set<Item> = emptySet()
    private val carts = mutableMapOf<String, Map<Item, Int>>()

    fun add3x2(item: Item) {
        promotions = promotions + item
    }

    fun totalFor(customer: String): Double =
        carts[customer].orEmpty().entries.sumOf { (item, qty) ->
            val paidQty = if (item in promotions) qty - qty / 3 else qty
            prices.getValue(item) * paidQty
        }
    // setPrices と add は演習 3.1 と同じ
}
```

</details>

### 演習 3.3: 結果としての関数

- 文字列を受け取り、「その文字列の指定位置の文字を返す関数」を返す関数を書きます。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
fun buildCharAtPos(s: String): (Int) -> Char = TODO()
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
val myCharAtPos = buildCharAtPos("Kotlin")
expectThat(myCharAtPos(0)).isEqualTo('K')
```

<details markdown="1">
<summary>解答例</summary>

引数 `s` を閉じ込めたラムダを返します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
fun buildCharAtPos(s: String): (Int) -> Char = { pos -> s[pos] }
```

</details>

### 演習 3.4: テンプレートエンジン

- 小さなテンプレートエンジンを作ります。次の 2 つの関数の `TODO()` を実装してください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
data class StringTag(val text: String)
infix fun String.tag(value: String): Pair<String, StringTag> = TODO()
fun renderTemplate(template: String, data: Map<String, StringTag> ) = TODO()
```

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```kotlin
val template = """
    Happy Birthday {name} {surname}!
    from {sender}.
""".trimIndent()
val data = mapOf("name" tag "Uberto",
        "surname" tag "Barbini",
        "sender" tag "PragProg")
val actual = renderTemplate(template, data)
val expected = """
    Happy Birthday Uberto Barbini!
    from PragProg.
""".trimIndent()
expectThat(actual).isEqualTo(expected)
```

<details markdown="1">
<summary>解答例</summary>

`tag` は組を作るだけです。`renderTemplate` はデータを順に畳み込み、`{キー}` を値に置き換えます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
data class StringTag(val text: String)

infix fun String.tag(value: String): Pair<String, StringTag> = this to StringTag(value)

fun renderTemplate(template: String, data: Map<String, StringTag>): String =
    data.entries.fold(template) { text, (key, tag) -> text.replace("{$key}", tag.text) }
```

</details>

## この章で書いたコード

- feature: `apps/kotlin-fp/zettai/zettai-step2-http-domain/src/test/resources/features/see_todo_list.feature`
- Cucumber steps: `apps/kotlin-fp/zettai/zettai-step2-http-domain/src/test/kotlin/zettai/acceptance/ZettaiSteps.kt`
- adapter 契約: `apps/kotlin-fp/zettai/zettai-step2-http-domain/src/test/kotlin/zettai/acceptance/ZettaiActions.kt`
- domain / HTTP adapter: `apps/kotlin-fp/zettai/zettai-step2-http-domain/src/test/kotlin/zettai/acceptance/ScenarioActions.kt`

## 参照

- Uberto Barbini『From Objects to Functions』第 3 章
- [Cucumber documentation](https://cucumber.io/docs/cucumber/)
