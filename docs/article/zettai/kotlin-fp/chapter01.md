---
type: Article
title: "第 1 章 新しいアプリケーションを準備する"
description: "Zettai Kotlin FP 版の第 1 章。JDK 25 の実行環境を用意し、純粋関数、参照透過性、式本体関数、val を Kotest の TDD から導く。"
tags: [article, zettai, kotlin, arrow, functional-programming]
status: draft
generated: { by: openai-codex/gpt-5, at: 2026-10-30T00:00:00Z }
---

# 第 1 章 新しいアプリケーションを準備する

この連載では ToDo リストアプリケーション **Zettai** を一から作りながら、functional core と effectful shell の境界を探ります。既存 Kotlin 版が関数型の道具を自前で組み立てるのに対し、この版は Kotlin の標準機能、Arrow、kotlinx.coroutines を使います。

## サンプルアプリケーションを定義する

題材には、状態、外部システム、業務ルールがあり、それでいて短く説明できる大きさが必要です。小さすぎれば設計上の判断が現れず、大きすぎれば関数型設計へ入る前に本題が埋もれます。

Zettai では、変更しやすさを次の分離で確かめます。

- 計算は、入力から出力を返す純粋関数に置く
- 失敗は例外ではなく値にする
- HTTP、時刻、データベースなどの effect は境界に置く
- 境界の内側は、同じ入力なら同じ出力になるよう保つ

## Zettai: イノベーティブな ToDo リストアプリケーション

Zettai は複数の ToDo リストと、その中の項目を扱います。項目には説明、任意の期限、状態があります。後の章では HTTP と PostgreSQL を加えますが、ドメインの計算までそれらへ依存させません。

最初の例は単語の得点です。文字数を返すだけの関数ですが、関数型コードの重要な性質をすべて観察できます。

```kotlin
fun wordScore(word: String): Int = word.length
```

同じ文字列には常に同じ整数を返し、外部状態を読み書きしません。`wordScore("Kotlin")` はいつでも `6` へ置き換えられます。この置き換えでプログラムの意味が変わらない性質を **参照透過性** と呼びます。

## テストに開発をガイドさせる

この連載では Red → Green → Refactor の順序を固定します。

1. 望む振る舞いをテストに書く
2. 未実装による失敗を確認する
3. 通すための最小実装を書く
4. green のまま名前と構造を整える

Unit 1 でも、プロダクションコードを置く前に次のテストを実行し、`wordScore` が未解決でコンパイルに失敗する Red を確認しました。

```kotlin
test("純粋関数は同じ入力に同じ出力を返す") {
    wordScore("Kotlin") shouldBe 6
    wordScore("Kotlin") shouldBe 6
}
```

テストの 2 行は値として同じです。現在時刻や乱数へ隠れて依存する関数なら、この単純さは失われます。

## プロジェクトをセットアップする

実行環境は JDK 25 に固定します。Gradle 自体を JDK 25 で実行できるのは Gradle 9.1.0 以降なので、Wrapper は 9.7.0、Kotlin は 2.4.21 を採用しました。ローカルの JVM toolchain と CI 設定も 25 です。

```bash
nix develop .#kotlin-fp
cd apps/kotlin-fp/zettai
bash ./gradlew check
```

Nix を使わない場合は `java -version` が 25 を示すこと、`docker version` で daemon に接続できることを先に確認してください。初回実行では Gradle の依存関係と PostgreSQL image を取得するため、ネットワーク接続が必要です。Windows では `gradlew.bat check` を使います。

依存バージョンは `gradle/libs.versions.toml` に集めます。Unit 1 では Arrow Core / Fx、kotlinx.coroutines、Kotest、Cucumber、Testcontainers PostgreSQL、http4k の共存を実際の `check` で確認しました。

品質ゲートには次を含めています。

- Kotest による純粋関数、`Either`、`suspend` 関数のテスト
- 同じ Gherkin scenario を domain / HTTP の 2 経路で動かす Cucumber テスト
- 動的な接続情報だけで PostgreSQL へ接続する Testcontainers 結合テスト
- 同期 http4k handler が effectful boundary を呼ぶ位置のスパイク

Testcontainers は固定ポートや GitHub Actions の PostgreSQL service を使いません。container が公開する JDBC URL、ユーザー、パスワードをテストへ注入します。

## ユニットテストを関数型にする

純粋関数のテストには、共有する可変 fixture も mock も要りません。入力を用意して出力と比較するだけです。

失敗も値にすると同じ形でテストできます。Arrow の `Either` を使い、空の名前を `Left`、利用可能な名前を `Right` にします。

```kotlin
fun nonBlankName(name: String): Either<String, String> =
    if (name.isBlank()) "名前は空にできません".left() else name.right()
```

```kotlin
test("Either は失敗を値として返す") {
    nonBlankName("") shouldBe Either.Left("名前は空にできません")
    nonBlankName("仕事") shouldBe Either.Right("仕事")
}
```

`Either` を使ったから関数型になるわけではありません。重要なのは、関数の結果だけで成功と失敗を推論できることです。例外や共有状態という見えない経路を増やさないために使います。

`suspend` も同様です。非同期にするためではなく、effect を実行できる境界を型に表します。この段階では渡された関数を一度呼ぶだけです。

```kotlin
suspend fun loadGreeting(load: suspend () -> String): String = load()
```

テストは `runTest` の管理下で決定的に実行します。http4k の `HttpHandler` は同期 API なので、`runBlocking` は handler の境界 1 箇所に閉じ込めました。内側の関数からはブロッキングの都合が見えません。

`val` と式本体関数も目的ではなく手掛かりです。再代入を避け、関数全体を 1 つの式として読めるようにすると、入力と出力の対応が見えやすくなります。ただし式本体でも時刻を読めば不純です。純粋さは構文ではなく振る舞いで決まります。

## まとめ

この章では、JDK 25 のビルド基盤と最小の品質ゲートを作り、次を確認しました。

- 純粋関数は同じ入力に同じ出力を返し、参照透過である
- 式本体関数と `val` は、値の変換を読みやすくする
- Arrow `Either` により、失敗をテスト可能な値として扱える
- `suspend` の effect は境界へ押し出し、同期 HTTP との接続位置を 1 箇所にする
- Cucumber と Testcontainers も `./gradlew check` の一部として実行できる

次章では、純粋な core と HTTP shell を分けたまま、Zettai の最小の縦串を通します。

## 演習問題

原著『From Objects to Functions』の邦訳『Kotlinによる関数型プログラミング入門』（以下、書籍）1.7 節の演習問題です。テーマはユーザーストーリーとプロパティテストです。

- 問題文は要点をまとめた要約です。シグネチャとテストコードは書籍から書き起こしました（書籍のコードは Arrow を使わない Kotlin です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 1.1: 食料品のイベントストーミング

- 小さな食料品店で買い物をするときに起こりうる出来事を、付箋に書き出します（例：「客が入店した」「客が何かを尋ねた」）。
- 付箋をおおまかな時系列に並べ、関連するものをグループにまとめます。
- 各イベントを引き起こすもの（トリガー）を特定します。
- そのうえで、セルフレジのアプリケーションをどう設計するかを考えます。

<details markdown="1">
<summary>解答例</summary>

正解は 1 つではありません。ここでは一例を示します。

- 出来事（過去形で書きます）：客が入店した、かごを取った、商品をかごに入れた、商品を棚に戻した、店員に質問した、レジに並んだ、商品をスキャンした、割引が適用された、合計金額が表示された、支払いが済んだ、レシートを受け取った、退店した。
- グループ：入店と商品選び／会計／退店の 3 つに分けると、会計の出来事が 1 か所にまとまります。
- トリガー：客の操作（スキャン・支払い）、機器（スキャナ・決済端末）、店の決まり（プロモーション・タイムセール）。
- セルフレジの設計：客の操作をコマンド（商品をスキャンする・取り消す・支払う）にし、コマンドが出来事（商品がスキャンされた・割引が適用された・支払いが済んだ）を生みます。会計の状態（スキャン中・支払い待ち・支払い済み）は出来事を順に畳み込んで求めます。本連載の Zettai と同じ形です。

</details>

### 演習 1.2: TDD でディスカウント

- 厳密な TDD でレジのロジックを書きます。クラス `CashRegister` を作ります。
- コンストラクタで、その日の価格とプロモーションのリストを受け取ります。
  - 価格：品名から価格へのマップです。例 `[milk: 1.5, bread: 0.9]`
  - プロモーション：品名から割引へのマップです。例 `[milk: "3x2", eggs: "8x6"]`
  - プロモーションの種類は「MxN」の 1 種類だけです（N 個分の料金で M 個受け取れます）。
- 目標は、品物リストの合計を計算するメソッド `checkout` を実装することです。

```text
["milk","milk","milk"] tot price = 3.0
```

- テストには、固定値ではなくランダムな値を使ってみてください。

<details markdown="1">
<summary>解答例</summary>

品物を品名ごとに数え、プロモーションがあれば「M 個ごとに N 個分」で払う個数を求めます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
class CashRegister(
    private val prices: Map<String, Double>,
    private val promotions: Map<String, String>
) {
    fun checkout(items: List<String>): Double =
        items.groupingBy { it }.eachCount()
            .map { (item, qty) -> priceFor(item, qty) }
            .sum()

    private fun priceFor(item: String, qty: Int): Double {
        val unitPrice = prices[item] ?: error("unknown item: $item")
        val promotion = promotions[item] ?: return unitPrice * qty
        val (m, n) = promotion.split("x").map(String::toInt)
        val paidQty = (qty / m) * n + qty % m
        return unitPrice * paidQty
    }
}
```

テストでは個数を乱数で決め、期待値を「割引の定義」から計算します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
class CashRegisterTest {
    private val prices = mapOf("milk" to 1.5, "bread" to 0.9, "eggs" to 0.2)
    private val promotions = mapOf("milk" to "3x2", "eggs" to "8x6")
    private val register = CashRegister(prices, promotions)

    @Test
    fun `three milks cost two`() {
        expectThat(register.checkout(listOf("milk", "milk", "milk"))).isEqualTo(3.0)
    }

    @Test
    fun `items without promotion cost price times quantity`() {
        repeat(100) {
            val qty = Random.nextInt(0, 50)
            expectThat(register.checkout(List(qty) { "bread" })).isEqualTo(0.9 * qty)
        }
    }

    @Test
    fun `MxN promotion charges N for every M items`() {
        repeat(100) {
            val groups = Random.nextInt(0, 10)
            val rest = Random.nextInt(0, 3)
            val items = List(groups * 3 + rest) { "milk" }
            expectThat(register.checkout(items)).isEqualTo(1.5 * (groups * 2 + rest))
        }
    }
}
```

</details>

### 演習 1.3: 1 を加算するテスト

- 加算のテストをテストスイートに追加します。
- ある範囲内のランダムな整数を 2 つ用意し、小さい方に 1 を繰り返し加算すると、いずれ大きい方と等しくなることを確かめます（プロパティテスト）。

<details markdown="1">
<summary>解答例</summary>

小さい方から 1 ずつ増やす数列を作り、大きい方に届いた値を確かめます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
class AddOneTest {
    @Test
    fun `adding one repeatedly reaches the bigger number`() {
        repeat(100) {
            val a = Random.nextInt(0, 1000)
            val b = Random.nextInt(0, 1000)
            val (low, high) = minOf(a, b) to maxOf(a, b)
            val reached = generateSequence(low) { it + 1 }.first { it >= high }
            expectThat(reached).isEqualTo(high)
        }
    }
}
```

</details>

## この章で書いたコード

- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/main/kotlin/zettai/Foundation.kt`
- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/test/kotlin/zettai/FunctionalCoreTest.kt`
- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/test/kotlin/zettai/EffectBoundaryTest.kt`
- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/test/kotlin/zettai/PostgreSqlContainerTest.kt`
- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/test/kotlin/zettai/acceptance/FoundationSteps.kt`
- `apps/kotlin-fp/zettai/zettai-step1-foundation/src/test/resources/features/foundation.feature`

## 参照

- [Kotlin release process](https://kotlinlang.org/docs/releases.html)
- [Gradle Java compatibility](https://docs.gradle.org/current/userguide/compatibility.html)
- [Arrow](https://arrow-kt.io/)
- [Cucumber-JVM](https://cucumber.io/docs/installation/java/)
- [Testcontainers for Java](https://java.testcontainers.org/)
