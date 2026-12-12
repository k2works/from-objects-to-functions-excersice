---
type: Article
title: "第 2 章 関数を使って HTTP を扱う"
description: "Zettai 連載 Scala 版の第 2 章。http4s の HttpRoutes と Ember で HTTP のウォーキングスケルトンを通し、IO を実行する境界と Resource による後始末を確かめる。"
tags: [article, zettai, scala, cats-effect, http4s, chapter]
status: draft
generated: { by: anthropic/claude-sonnet-5-5, at: 2026-11-02T20:00:00Z }
---

# 第 2 章 関数を使って HTTP を扱う

この章では、`GET /todo/uberto/book` が HTML を返す最小の縦串を通します。HTTP サーバーは http4s の Ember で起動します。

Flix 版は JDK の `HttpServer` を Java 相互運用で呼び、効果の保証が切れる境界を記録しました。Scala 版では、HTTP サーバーも Scala のライブラリで、`IO` と `Resource` で扱えます。**境界は Java との間ではなく、`IO` を実行する場所に現れます。**

## プロジェクトのキックオフ

最初の到達点は `GET /todo/uberto/book` です。`uberto` の `book` リストがあれば項目を HTML で返し、なければ `404 Not Found` を返します。作成、更新、データベースはまだ扱いません。

この薄い縦串はウォーキングスケルトンです。HTTP、ドメイン、表示の接続を早く確かめ、後の章で安全に太くできる骨格を作ります。

まず外側から受入テストを書きました。サーバーを起動して本物の HTTP で叩きます。

```scala
  test("実際のサーバーを起動して、HTTP でリストを読む") {
    val resources =
      for
        server <- Server.start(ZettaiRoutes.routes(hub), port"0")
        client <- EmberClientBuilder.default[IO].build
      yield (server, client)

    resources.use { case (server, client) =>
      val base = s"http://127.0.0.1:${server.address.getPort}"
      for
        found   <- client.get(s"$base/todo/uberto/book")(r => r.as[String].map(b => (r.status, b)))
        missing <- client.get(s"$base/todo/uberto/missing")(r => IO.pure(r.status))
      yield
        assertEquals(found._1, Status.Ok)
        assert(found._2.contains("<li>write &lt;chapter&gt;</li>"))
        assertEquals(missing, Status.NotFound)
    }
  }
```

`Server` はまだ存在しないため、コンパイルが失敗します。これを Red とし、テストを通すのに必要なものだけを足します（パスは省略しています）。

```bash
[error] -- [E006] Not Found Error: src/test/scala/zettai/ServerSuite.scala:17:18
[error] 17 |        server <- Server.start(ZettaiRoutes.routes(hub), port"0")
```

ポート `0` は OS に空きポートを選ばせる指定です。固定ポートを使わないので、テストが他のプロセスと衝突しません。

`Resource` は、サーバーとクライアントの起動と停止を 1 つの値にまとめます。`use` の中でだけ使え、抜けるときに（失敗しても）必ず止まります。Flix 版では、サーバーを止める `JdkServer.stop` を呼び忘れない規律が必要でした。ここでは型が後始末を担います。

## 関数型で HTML ページを提供する

HTTP を関数として見ると、リクエストを受けてレスポンスを返す関数です。http4s の `HttpRoutes[IO]` は、リクエストに対して**応答を返すかもしれない**関数で、`IO` の中で動きます。

この関数をサーバーから切り離して書けば、サーバーを起動せずに検証できます。テストを先に書きます。

```scala
  private val app = ZettaiRoutes.routes(hub).orNotFound

  private def get(path: String): IO[Response[IO]] =
    app.run(Request[IO](Method.GET, Uri.unsafeFromString(path)))

  test("リストを HTML で返す") {
    for
      response <- get("/todo/uberto/book")
      body     <- response.as[String]
    yield
      assertEquals(response.status, Status.Ok)
      assert(body.contains("<li>write chapter</li>"))
  }
```

`app.run` はネットワークを使わず、`Request` を渡して `IO[Response]` を受け取ります。このテストでも `IO` は作っただけでは動かず、`CatsEffectSuite` が実行します。

HTML の生成は、副作用のない関数です。特殊文字をエスケープします。

```scala
  def escape(text: String): String =
    text
      .replace("&", "&amp;")
      .replace("<", "&lt;")
      .replace(">", "&gt;")
      .replace("\"", "&quot;")
```

```scala
  def render(list: ToDoList): String =
    val lis = list.items.map(renderItem).mkString
    s"<html><body><h1>Zettai</h1><h2>${escape(list.name.name)}</h2><ul>$lis</ul></body></html>"
```

ルートは、パスのパターンで `Hub` に問い合わせ、見つかれば HTML を返します。

<!-- code-check: ignore この章を書いた時点のコード（コミット 6c4d383）。第 7 章で Hub.getList の戻り値を Either に変えた -->
```scala
  def routes(hub: Hub): HttpRoutes[IO] =
    HttpRoutes.of[IO] {
      case GET -> Root / "todo" / user / list =>
        hub.getList(User(user), ListName(list)).flatMap {
          case Some(found) => Ok(Html.render(found)).map(_.withContentType(html))
          case None        => NotFound()
        }
    }
```

`GET` 以外のメソッドや知らないパスは、どのパターンにも合わないので `404` になります。Flix 版は `405` を返しましたが、http4s は一致しないものを `404` にします。`405` が必要なら、第 7 章のエラーの扱いで足します。

## Zettai の開発を始める

題材のドメインは、不変のデータで表します。Scala 3 の `case class` と `enum` を使います。

```scala
final case class User(name: String)

final case class ListName(name: String)

enum ToDoStatus:
  case Todo, InProgress, Done, Blocked

final case class ToDoItem(description: String, status: ToDoStatus)
```

```scala
final case class ToDoList(name: ListName, items: List[ToDoItem])
```

`User` と `ListName` は、どちらも `String` を包んだだけの型です。**包むことで、利用者名とリスト名の取り違えをコンパイラが止めます。** Kotlin 版の value class、Flix 版の 1 引数の `enum` に当たります。

見つける関数は純粋です。

```scala
  def findToDoList(lists: Map[User, List[ToDoList]], user: User, name: ListName): Option[ToDoList] =
    lists.get(user).flatMap(_.find(_.name == name))
```

## 矢印で設計する

読み取りの依存を、関数を持つ値として渡します。`Hub` は「利用者とリスト名から、リストを探す `IO`」を持つだけの値です。

<!-- code-check: ignore この章を書いた時点のコード（コミット 6c4d383）。第 7 章で Hub.getList の戻り値を Either に変えた -->
```scala
final case class Hub(getList: (User, ListName) => IO[Option[ToDoList]])
```

メモリ上の実装は、純粋な `findToDoList` を `IO.pure` で包みます。

<!-- code-check: ignore この章を書いた時点のコード（コミット 6c4d383）。第 7 章で Hub.getList の戻り値を Either に変えた -->
```scala
  def inMemory(lists: Map[User, List[ToDoList]]): Hub =
    Hub((user, name) => IO.pure(Domain.findToDoList(lists, user, name)))
```

`IO.pure` は、すでに計算済みの値を `IO` に入れます。第 9 章では、同じ `Hub` を PostgreSQL に問い合わせる実装に差し替えます。`IO` を返す型にしておくのは、そのためです。

### IO を実行する境界

サーバーの起動は `Resource` に閉じ込めます。

```scala
  def start(routes: HttpRoutes[IO], port: Port): Resource[IO, Http4sServer] =
    EmberServerBuilder
      .default[IO]
      .withHost(host"127.0.0.1")
      .withPort(port)
      .withHttpApp(routes.orNotFound)
      .build
```

アプリケーションの入口は `IOApp` です。**`IO` を実行するのは、ここだけです。**

```scala
object Main extends IOApp:
```

<!-- code-check: ignore この章を書いた時点のコード（コミット 6c4d383）。公開後に、ポートを環境変数 ZETTAI_PORT で変えられるようにした -->
```scala
  def run(args: List[String]): IO[ExitCode] =
    val hub = Hub.inMemory(Map(User("uberto") -> List(sample)))
    Server.start(ZettaiRoutes.routes(hub), port"8080").useForever.as(ExitCode.Success)
```

`run` が返すのは「サーバーを起動して動かし続ける」という `IO` の値で、実行は `IOApp` が行います。

公開後に、ポートを環境変数 `ZETTAI_PORT` で変えられるようにしました（既定は 8080 番）。8080 番がすでに使われていると、`Address already in use` で起動に失敗するためです。値は起動の前に検査し、数字でなければ、サーバーを起動せずに終了します。ここから外のコードは、`IO` の値を組み立てるだけにします。

ただし、Scala の型は `IO` の外の副作用を止めません。ルートの中で `println` を呼んでも、コンパイルは通ります。保証が切れる場所は、Flix のような Java との境界ではなく、**`IO` を使わずに書けてしまう場所**です。この章のコードは、副作用を `IO` に入れる規律で守っています。

## ToDo リストをマップで提供する

最後に、本物のリストを `Map` で持つ `Hub` を作り、縦串を通します。

```scala
  private val hub = Hub.inMemory(Map(User("uberto") -> List(book)))
```

`sbt test` は 13 本が通ります（ドメイン 3、HTML 2、ルート 4、サーバー 1 に、第 1 章の 3 本）。

テストでは、ログ実装の SLF4J が見つからない警告が出ました。Ember が内部でログを使うためです。テストの依存に `slf4j-nop` を足して抑えました。本番のログは第 12 章で扱います。

## まとめ

この章では、http4s の Ember で HTTP のウォーキングスケルトンを通し、次を確認しました。

- ルートは `HttpRoutes[IO]` で、サーバーを起動せずにテストできる
- サーバーとクライアントの起動と停止は `Resource` に閉じ込められ、`use` を抜けると必ず止まる
- 依存は、関数を持つ値（`Hub`）として渡せる。実装は第 9 章で差し替える
- `IO` を実行するのは `IOApp` とテストの境界だけ。ただし `IO` を使わない副作用は、型では止められない
- http4s は、一致しないメソッドやパスを `404` にする

http4s の版は、Maven Central の最新が 1.0.0-M49 というマイルストーンでした。連載は**安定版の 0.23.38 を使います**。1.0 が安定版になったら、移行の影響を別に記録します。

次章では、HTTP を通る受入テストと、ドメインだけを通る受入テストを、同じシナリオで実行できるようにします。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』2.7 節の演習問題です。テーマは関数の組み合わせです。

- 問題文は書籍の要約です。書籍のシグネチャとテストコードは Kotlin で書かれているので、Scala 3 に置き換えて載せています（`???` の箇所が演習で書く部分です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります（Kotlin）
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 2.1: 関数をチェーンする

書籍の章の冒頭に出てきた、次のチェーンを読みやすくします。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```scala
val response = request
  .pipe(extractListData)
  .pipe(fetchListContent)
  .pipe(renderHtml)
  .pipe(createResponse)
```

書籍は Kotlin の中置関数でこれを書きます。Scala でも `infix` を付けた拡張メソッドで、同じように書けます（Scala の関数には標準で `andThen` がありますが、ここでは自分で定義します）。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```scala
val processFun = extractListData andThen
  fetchListContent andThen
  renderHtml andThen
  createResponse
```

`f andThen g` は `g(f(x))` と等価です。型エイリアスを使って定義し、`???` を実装に置き換えてください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```scala
type FUN[A, B] = A => B

extension [A, B](f: FUN[A, B])
  infix def andThen[C](other: FUN[B, C]): FUN[A, C] = ???
```

<details markdown="1">
<summary>解答例</summary>

`f` を先に呼び、その結果を `other` に渡す関数を返します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```scala
type FUN[A, B] = A => B

extension [A, B](f: FUN[A, B])
  infix def andThen[C](other: FUN[B, C]): FUN[A, C] = a => other(f(a))
```

</details>

### 演習 2.2: 関数型のスタック

- LIFO のスタック `FunStack` を作ります。関数型の原則に従い、不変にします。
- `push` は新しいスタックを返し、`pop` は「取り出した要素と新しいスタック」の組を返します。
- 次のテストが通るように実装してください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```scala
test("push into the stack") {
  val stack1 = FunStack[Char]()
  val stack2 = stack1.push('A')
  assertEquals(stack1.size, 0)
  assertEquals(stack2.size, 1)
}

test("push push pop") {
  val (b, stack) = FunStack[Char]()
    .push('A')
    .push('B')
    .pop()
  assertEquals(stack.size, 1)
  assertEquals(b, 'B')
}
```

<details markdown="1">
<summary>解答例</summary>

要素を不変のリストで持ち、操作のたびに新しいスタックを作ります。リストの先頭をスタックの上にすると、`push` と `pop` が定数時間になります。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```scala
final case class FunStack[T](private val elements: List[T] = Nil):
  def push(element: T): FunStack[T] = FunStack(element :: elements)
  def pop(): (T, FunStack[T]) = (elements.head, FunStack(elements.tail))
  def size: Int = elements.size
```

</details>

### 演習 2.3: 逆ポーランド記法の計算機

- 逆ポーランド記法（RPN、演算子がオペランドの後に来る記法）の計算機 `calc` を作ります。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```scala
calc("4 5 +") // 9.0
calc("6 2 /") // 3.0
calc("5 6 2 1 + / *") // 10.0
calc("2 5 * 4 + 3 2 * 1 + /") // 2.0
```

- アルゴリズム：トークンを左から順に読み、数値ならスタックに積みます。演算子なら 2 つ取り出して演算し、結果を積みます。
- 演習 2.2 の関数型スタックを出発点にするとよいでしょう。

<details markdown="1">
<summary>解答例</summary>

トークンをスタックに畳み込みます。演算子なら 2 つ取り出し、後から取り出した方を左辺にします。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```scala
val operations: Map[String, (Double, Double) => Double] =
  Map("+" -> (_ + _), "-" -> (_ - _), "*" -> (_ * _), "/" -> (_ / _))

def calc(expression: String): Double =
  expression.split(" ").foldLeft(FunStack[Double]())(step).pop()._1

private def step(stack: FunStack[Double], token: String): FunStack[Double] =
  operations.get(token) match
    case Some(operation) =>
      val (right, rest) = stack.pop()
      val (left, remaining) = rest.pop()
      remaining.push(operation(left, right))
    case None => stack.push(token.toDouble)
```

</details>

## この章で書いたコード

- `apps/scala/zettai/src/main/scala/zettai/domain/Domain.scala`
- `apps/scala/zettai/src/main/scala/zettai/web/Html.scala`
- `apps/scala/zettai/src/main/scala/zettai/application/Hub.scala`
- `apps/scala/zettai/src/main/scala/zettai/web/ZettaiRoutes.scala`
- `apps/scala/zettai/src/main/scala/zettai/web/Server.scala`
- `apps/scala/zettai/src/main/scala/zettai/app/Main.scala`
- `apps/scala/zettai/src/test/scala/zettai/web/ServerSuite.scala`
- `apps/scala/zettai/src/test/scala/zettai/web/ZettaiRoutesSuite.scala`

## 参照

- [http4s 公式ドキュメント](https://http4s.org/)
- [Cats Effect の Resource](https://typelevel.org/cats-effect/docs/std/resource)
