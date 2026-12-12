---
type: Article
title: "第 6 章 コマンドを実行してイベントを生成する"
description: "Zettai Kotlin FP 版の第 6 章。利用者の意図を sealed command として表し、現在状態から immutable event を決定する関数型ステートマシンを TDD で作る。"
tags: [article, zettai, kotlin, functional-programming, command, event, state-machine]
status: draft
generated: { by: openai-codex/gpt-5, at: 2026-10-31T05:09:20Z }
---

# 第 6 章 コマンドを実行してイベントを生成する

前章では、保存済みのイベントから現在状態を導出しました。しかし、イベントを作っていたのはテストだけです。この章では利用者の意図をコマンドにし、コマンドと現在状態から新しいイベントを決めます。

## 新しい ToDo リストの作成

最初の要求は、新しいリストを作ることです。同じ名前のリストがすでにあれば拒否しなければなりません。項目の追加、項目の状態変更も Hub の command entry point へ集めます。この章で作るのは domain と application の部分で、公開済みの HTTP route はリストを読む GET だけのままです。

できる操作だけでなく、次の拒否もテストから書きました。

- 既存リストの再作成
- 存在しないリストへの項目追加
- 存在しない項目の状態変更
- 許されない状態遷移

成功例だけなら、すべての操作を許す実装でも Green になります。拒否例は、ドメインの境界を決めるテストです。

## コマンドを使って状態を変更する

利用者の意図を closed な型で表します。

```kotlin
sealed interface ToDoListCommand {
    val user: User
    val listName: ListName
}
```

```kotlin
data class CreateToDoList(
    override val user: User,
    override val listName: ListName,
) : ToDoListCommand

data class AddToDoItem(
    override val user: User,
    override val listName: ListName,
    val item: ToDoItem,
) : ToDoListCommand

data class ChangeItemStatus(
    override val user: User,
    override val listName: ListName,
    val description: String,
    val newStatus: ToDoStatus,
) : ToDoListCommand
```

コマンドとイベントは似ていますが、時制と責務が違います。

| | コマンド | イベント |
| :--- | :--- | :--- |
| 意味 | これから行いたい意図 | すでに起きた事実 |
| 名前 | `CreateToDoList` | `ListCreated` |
| 拒否 | できる | しない |
| 保存 | 原則として保存しない | 履歴として保存する |

コマンドは検証され、この章の handler では成功したときだけ 1 件のイベントになります。一般には 1 コマンドから 0 件以上へ拡張できます。イベントは replay の入力なので、適用時に同じ業務判断を繰り返しません。

## 状態とイベントによるドメインのモデリング

状態変更を実装する前に、4 × 4 の遷移表を決めました。

| 現在 | → Todo | → InProgress | → Done | → Blocked |
| :--- | :---: | :---: | :---: | :---: |
| Todo | 拒否 | 許可 | 許可 | 拒否 |
| InProgress | 拒否 | 拒否 | 許可 | 許可 |
| Done | 拒否 | 拒否 | 拒否 | 拒否 |
| Blocked | 拒否 | 許可 | 拒否 | 拒否 |

16 組のうち許可は 5 組、拒否は 11 組です。表をそのまま値へ移します。

`Done` からは戻せません。誤って完了した場合も履歴を書き換えず、別の description で新しい項目を作る業務規則とします。これは Zettai の規則であり、ToDo アプリ一般の規則ではありません。`Todo` から `Blocked` へ直接移せないのは、まだ着手していない項目を「妨げられている」とは扱わず、まず `InProgress` にするためです。

```kotlin
private val allowedTransitions = mapOf(
    ToDoStatus.Todo to setOf(ToDoStatus.InProgress, ToDoStatus.Done),
    ToDoStatus.InProgress to setOf(ToDoStatus.Done, ToDoStatus.Blocked),
    ToDoStatus.Done to emptySet(),
    ToDoStatus.Blocked to setOf(ToDoStatus.InProgress),
)

fun ToDoStatus.canTransitionTo(next: ToDoStatus): Boolean =
    next in allowedTransitions.getValue(this)
```

テストは代表例ではなく全 16 組を走査し、許可数が 5 であることも確認します。状態を追加したのに表やテストの列を追加し忘れる、といった穴を見つけやすくなります。

成功した状態変更は、新しいイベントになります。

```kotlin
data class ItemStatusChanged(
    override val user: User,
    override val listName: ListName,
    val description: String,
    val newStatus: ToDoStatus,
) : ToDoListEvent
```

`apply` は元の状態を書き換えず、対象項目を `copy` した新しい状態を返します。テストでは適用前と適用後を同時に保持し、古い値が変化していないことを確認しました。

## 関数型ステートマシンを記述する

関数型ステートマシンの中心は、コマンドと現在状態を受け取ってイベントを返す純粋関数です。

```kotlin
fun handle(
    command: ToDoListCommand,
    state: ToDoListState,
): Either<ZettaiError, List<ToDoListEvent>> =
    either {
        when (command) {
            is CreateToDoList -> {
                ensure(state.listFor(command.user, command.listName) == null) {
                    ListAlreadyExists(command.user, command.listName)
                }
                listOf(ListCreated(command.user, command.listName))
            }

            is AddToDoItem -> {
                ensureNotNull(state.listFor(command.user, command.listName)) {
                    ListNotFound(command.user, command.listName)
                }
                listOf(ItemAdded(command.user, command.listName, command.item))
            }

            is ChangeItemStatus -> {
                val list = ensureNotNull(state.listFor(command.user, command.listName)) {
                    ListNotFound(command.user, command.listName)
                }
                val item = ensureNotNull(
                    list.items.firstOrNull { it.description == command.description },
                ) {
                    ItemNotFound(command.user, command.listName, command.description)
                }
                ensure(item.status.canTransitionTo(command.newStatus)) {
                    InvalidTransition(command.description, item.status, command.newStatus)
                }
                listOf(
                    ItemStatusChanged(
                        command.user,
                        command.listName,
                        command.description,
                        command.newStatus,
                    ),
                )
            }
        }
    }
```

`either { }` の中で `ensure` の条件が偽になると、渡した error で計算を打ち切り、関数は `Left` を返します。`ensureNotNull` も同じように打ち切りますが、値が null でなければその値を返すので、`val list = ensureNotNull(...)` と受け取れます。最後の式まで到達したときだけ、その値が `Right` になります。仕組みは次章で説明します。

状態変更では、リスト、項目、遷移規則の順に検証します。この章では description を項目の識別子とみなし、同じ description の項目を重複して追加する場合は扱いません。handler は重複を拒否しないので、重複したときは最初の項目だけが状態変更の対象になります。

この関数は clock、database、HTTP を見ません。失敗時にも例外や副作用を起こさず、型付きの値を返します。成功時のイベントを保存する責務は application layer に残します。

### 既存 Kotlin 版との違い

既存 Kotlin 版の第 6 章は、拒否を空の event list で表し、第 7 章で自作の `Outcome` に置き換えます。Kotlin FP 版は Arrow を最初から使えるので、この章から `Either` で返します。

| | 既存 Kotlin 版（第 6 章） | Kotlin FP 版 |
| :--- | :--- | :--- |
| 拒否の表し方 | 空の `List<ToDoListEvent>` | `Left(ZettaiError)` |
| 拒否の理由 | 失われる | error type と値で残る |
| 検証の書き方 | `if` と早期 return | Raise DSL の `ensure` / `ensureNotNull` |

空の list は「何も起きなかった」と「拒否した」を区別できません。既存 Kotlin 版はこの問題を第 7 章で解きますが、FP 版では第 7 章を「なぜ `Either` でよいのか」を法則から確かめる章にします。

## ハブと接続する

Hub は driving port と driven port の間をつなぎます。port は interface ではなく suspend function type です。

```kotlin
typealias ToDoListFetcher =
    suspend (User, ListName) -> Either<ZettaiError, ToDoList>

typealias StateFetcher = suspend () -> ToDoListState

typealias EventPersister = suspend (List<ToDoListEvent>) -> Unit
```

```kotlin
data class ToDoListHub(
    val getList: ToDoListFetcher,
    val execute: suspend (ToDoListCommand) -> Either<ZettaiError, List<ToDoListEvent>>,
)
```

constructor function は、判定に成功した場合だけイベントを保存します。

```kotlin
fun todoListHub(
    fetchList: ToDoListFetcher,
    fetchState: StateFetcher,
    persist: EventPersister,
): ToDoListHub =
    ToDoListHub(
        getList = fetchList,
        execute = { command ->
            either {
                val events = handle(command, fetchState()).bind()
                persist(events)
                events
            }
        },
    )
```

`bind()` が `Left` を受け取ると、その場で同じ失敗を返し、`persist` には到達しません。テストでは成功時に 1 回だけ保存されること、拒否時には保存されないことを確認しています。

Kotlin の末尾 lambda は最後の parameter に束縛されます。parameter を 3 つに増やしたので、前章までの `todoListHub { ... }` という呼び出しは `fetchList` ではなく `persist` に渡る形になり、型が合わずに compile error になります。呼び出し側は `fetchList = { ... }` と名前付き引数を使います。小さな function type でも、引数順は API の一部です。

command を実行する Hub では `fetchState` と `persist` を必須にします。空状態と no-op persister を既定値にすると、配線漏れでも成功を返しながら event を失うためです。

in-memory adapter も同じ port を実装します。外部から受け取った collection と保存 batch は copy し、後から可変参照を変更されても状態が変わらないことをテストしました。この章の store は単一実行用であり、並行 command の atomicity は保証しません。PostgreSQL への永続化と、command 全体の transaction boundary は後の章で扱います。

```kotlin
data class InMemoryEventStore(
    val fetchState: StateFetcher,
    val persist: EventPersister,
)
```

## コマンドとイベントを深く知る

全体の一方向の流れは次のとおりです。

```plantuml
@startuml
title コマンドからイベントと状態へ

rectangle "driving adapter" as driving
rectangle "ToDoListHub" as hub
rectangle "handle(command, state)" as handle
database "event store" as store
rectangle "replay / apply" as replay

driving --> hub : Command
hub --> handle : Command + State
handle --> hub : Either<Error, Events>
hub --> store : Events（成功時だけ）
store --> replay : Event list
replay --> hub : State
@enduml
```

コマンドは状態を直接変更しません。純粋な `handle` がイベントを決め、そのイベントを保存し、必要なときに `replay` が状態へ畳み込みます。この分離には型とコードが増える代償があります。一方、業務上の拒否判断、保存する事実、現在状態の導出が混ざりません。

## まとめ

- 利用者の意図を三つの sealed command で表しました。
- 4 × 4 の遷移表を先に決め、全 16 組をテストしました。
- `handle(command, state)` を副作用のない関数型ステートマシンにしました。
- 成功は immutable event、拒否は `Either.Left` として返しました。
- Hub は成功したイベントだけを driven port へ保存します。
- in-memory adapter の可変 alias を境界で切りました。

次章では、この章ですでに登場した `Either` と四つの error type に焦点を当てます。なぜ `null` や空 list よりも情報を失わず、どう合成できるのかを法則から確かめます。

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』6.8 節の演習問題です。テーマは関数型プログラミングにおける有限ステートマシンです。

- 問題文は要点をまとめた要約です。シグネチャとテストコードは書籍から書き起こしました（書籍のコードは Arrow を使わない Kotlin です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 6.1: ステートマシンとしてエレベータをモデル化する

- エレベータを表す単純なステートマシンを実装します。コマンドと状態を定義してください。
  - コマンド：エレベータを呼ぶボタン、エレベータ内の階指定ボタンなど、ユーザの操作を表します（例：`CallElevator`）。
  - 状態：「x 階でドアが開いている」「y 階へ移動中」のような形です（例：`ElevatorTraveling`、`ElevatorWaitingAtFloor`）。
- この段階ではイベントを使わず、現在の状態を保存するだけにします。
- コマンドハンドラは、状態（例：`ElevatorTraveling`）とコマンドを受け取り、新しい状態（例：`ElevatorWaitingAtFloor`）を返す関数です。
- コマンドが期待どおりに動くことを確かめるテストを書きます。

※ 書籍の写真では 1 行目の右端（「コマンドと状態を定義する必要があります」付近）が一部切れていましたが、文意は読み取れました。

<details markdown="1">
<summary>解答例</summary>

状態とコマンドをシールドインタフェースで表し、コマンドハンドラは「状態 × コマンド → 新しい状態」の関数にします。到着はセンサーから届くコマンドとして扱いました。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
sealed interface ElevatorCommand
data class CallElevator(val floor: Int) : ElevatorCommand
data class SelectFloor(val floor: Int) : ElevatorCommand
data object ArriveAtDestination : ElevatorCommand

sealed interface ElevatorState
data class WaitingAtFloor(val floor: Int) : ElevatorState
data class Traveling(val from: Int, val to: Int) : ElevatorState

fun handle(state: ElevatorState, command: ElevatorCommand): ElevatorState = when (state) {
    is WaitingAtFloor -> when (command) {
        is CallElevator -> moveOrStay(state.floor, command.floor)
        is SelectFloor -> moveOrStay(state.floor, command.floor)
        ArriveAtDestination -> state
    }
    is Traveling -> if (command == ArriveAtDestination) WaitingAtFloor(state.to) else state
}

private fun moveOrStay(current: Int, target: Int): ElevatorState =
    if (current == target) WaitingAtFloor(current) else Traveling(current, target)

class ElevatorStateMachineTest {
    @Test
    fun `calling the elevator makes it travel`() {
        expectThat(handle(WaitingAtFloor(0), CallElevator(3))).isEqualTo(Traveling(0, 3))
    }

    @Test
    fun `calls while traveling are ignored`() {
        expectThat(handle(Traveling(0, 3), SelectFloor(5))).isEqualTo(Traveling(0, 3))
    }

    @Test
    fun `a full trip ends waiting at the selected floor`() {
        val commands = listOf(CallElevator(3), ArriveAtDestination, SelectFloor(1), ArriveAtDestination)
        val initial: ElevatorState = WaitingAtFloor(0)
        expectThat(commands.fold(initial, ::handle)).isEqualTo(WaitingAtFloor(1))
    }
}
```

</details>

### 演習 6.2: イベントを使用してエレベータの状態を保持する

- 演習 6.1 に続けて、状態の変化を表すイベント（例：「ボタンが押された」「エレベータが別の階へ移動した」）を追加します。
- Zettai と同じ形（イベントを畳み込んで現在の状態を決め、コマンドハンドラがイベントを生成する）で、コマンドハンドラを実装します。

<details markdown="1">
<summary>解答例</summary>

演習 6.1 の状態とコマンドはそのまま使い、イベントを足します。状態はイベントを畳み込んで求め、コマンドハンドラは状態を見てイベントを返します。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
sealed interface ElevatorEvent
data class ButtonPressed(val floor: Int) : ElevatorEvent
data class ElevatorDeparted(val from: Int, val to: Int) : ElevatorEvent
data class ElevatorArrived(val floor: Int) : ElevatorEvent

fun ElevatorState.combine(event: ElevatorEvent): ElevatorState = when (event) {
    is ButtonPressed -> this
    is ElevatorDeparted -> Traveling(event.from, event.to)
    is ElevatorArrived -> WaitingAtFloor(event.floor)
}

fun List<ElevatorEvent>.toState(): ElevatorState =
    fold(WaitingAtFloor(0) as ElevatorState) { state, event -> state.combine(event) }

fun handleCommand(events: List<ElevatorEvent>, command: ElevatorCommand): List<ElevatorEvent> =
    when (val state = events.toState()) {
        is WaitingAtFloor -> when (command) {
            is CallElevator -> listOf(ButtonPressed(command.floor)) + departure(state.floor, command.floor)
            is SelectFloor -> listOf(ButtonPressed(command.floor)) + departure(state.floor, command.floor)
            ArriveAtDestination -> emptyList()
        }
        is Traveling ->
            if (command == ArriveAtDestination) listOf(ElevatorArrived(state.to)) else emptyList()
    }

private fun departure(current: Int, target: Int): List<ElevatorEvent> =
    if (current == target) emptyList() else listOf(ElevatorDeparted(current, target))

class ElevatorEventsTest {
    @Test
    fun `commands produce events and events rebuild the state`() {
        val events = listOf(CallElevator(3), ArriveAtDestination)
            .fold(emptyList<ElevatorEvent>()) { history, command -> history + handleCommand(history, command) }
        expectThat(events).isEqualTo(
            listOf(ButtonPressed(3), ElevatorDeparted(0, 3), ElevatorArrived(3))
        )
        expectThat(events.toState()).isEqualTo(WaitingAtFloor(3))
    }
}
```

</details>

### 演習 6.3: 故障状態を追加する

- エレベータのステートマシンに「故障中」の状態を追加します。
- 「エレベータ故障」イベントと、「エレベータを修理する」コマンドが必要です。
- イベント・状態・コマンドがすべて一貫して動くことを確かめるテストを書きます。

<details markdown="1">
<summary>解答例</summary>

シールド型に状態・イベント・コマンドを 1 つずつ足すと、`when` が網羅していない箇所をコンパイラが教えてくれます。演習 6.1・6.2 の定義に、次の差分を加えます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
// 状態・イベント・コマンドに追加する
data class OutOfOrder(val floor: Int) : ElevatorState
data class ElevatorBroke(val floor: Int) : ElevatorEvent
data class ElevatorRepaired(val floor: Int) : ElevatorEvent
data object ReportBreakdown : ElevatorCommand
data object RepairElevator : ElevatorCommand

// combine に追加する分岐
is ElevatorBroke -> OutOfOrder(event.floor)
is ElevatorRepaired -> WaitingAtFloor(event.floor)

// handleCommand に追加する分岐（WaitingAtFloor と Traveling の中では、
// ReportBreakdown -> listOf(ElevatorBroke(現在の階))、RepairElevator -> emptyList() を足す）
is OutOfOrder ->
    if (command == RepairElevator) listOf(ElevatorRepaired(state.floor)) else emptyList()
```

テストでは「故障中はどのコマンドも無視される」「修理すると同じ階で待機に戻る」「イベント列から求めた状態とコマンドの結果が一致する」を確かめます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```kotlin
@Test
fun `a broken elevator ignores calls until repaired`() {
    val history = listOf(ElevatorBroke(2))
    expectThat(history.toState()).isEqualTo(OutOfOrder(2))
    expectThat(handleCommand(history, CallElevator(5))).isEqualTo(emptyList())
    val repaired = history + handleCommand(history, RepairElevator)
    expectThat(repaired.toState()).isEqualTo(WaitingAtFloor(2))
}
```

</details>

## この章で書いたコード

- コマンド: `apps/kotlin-fp/zettai/zettai-step4-command-errors/src/main/kotlin/zettai/domain/commands/ToDoListCommand.kt`
- ステートマシン: `apps/kotlin-fp/zettai/zettai-step4-command-errors/src/main/kotlin/zettai/domain/commands/CommandHandler.kt`
- 遷移規則: `apps/kotlin-fp/zettai/zettai-step4-command-errors/src/main/kotlin/zettai/domain/ToDoStatusTransition.kt`
- Hub: `apps/kotlin-fp/zettai/zettai-step4-command-errors/src/main/kotlin/zettai/application/ToDoListHub.kt`
- adapter: `apps/kotlin-fp/zettai/zettai-step4-command-errors/src/main/kotlin/zettai/adapter/inmemory/InMemoryAdapters.kt`

`apps/kotlin-fp/zettai/` で第 6・7 章の module test を実行できます。

Unix / Nix shell:

```text
bash ./gradlew :zettai-step4-command-errors:test
```

Windows PowerShell:

```text
.\gradlew.bat :zettai-step4-command-errors:test
```

## 参照

- Uberto Barbini『From Objects to Functions』第 6 章
- Michał Płachta『Grokking Functional Programming』Kotlin 版。immutable data と副作用を境界へ押し出す構成を参照しました

