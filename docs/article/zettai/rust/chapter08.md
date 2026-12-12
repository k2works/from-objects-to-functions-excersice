---
type: Article
title: "第 8 章 ファンクタを使ってイベントを射影する"
description: "Zettai 連載 Rust 版の第 8 章。同じイベントから別の形を作り、コマンド側とクエリ側を型で分ける。2 対象が約束で守った CQRS の境界を、コンパイラが肩代わりする。検出率が期待値から 1.8σ ずれた話も書く。"
tags: [article, zettai, rust, chapter]
status: draft
generated: { by: claude-code/claude-opus-5, at: 2026-09-29T04:27:13Z }
---

# 第 8 章 ファンクタを使ってイベントを射影する

第 5 章で、イベントを畳み込んで `ToDoList` を作りました。

**同じイベントから、別の形も作れます。** 一覧に出したいのは「リスト名と件数」だけで、項目の中身は要りません。

## イベントを射影する

クエリのための型を作ります。

```rust
pub struct ListSummary {
    pub list_name: String,
    pub item_count: usize,
}
```

**項目の中身を持ちません。** 一覧を出すのに全部を読み込まなくてよくなります。

作り方は第 5 章とまったく同じです。イベント 1 つを「状態から状態への関数」にして、畳み込みます。

```rust
pub fn summary_transform_for(event: ToDoListEvent) -> SummaryTransform {
    match event {
        ToDoListEvent::ListCreated { list_name } => Box::new(move |_previous| ListSummary {
            list_name: list_name.0.clone(),
            item_count: 0,
        }),
        ToDoListEvent::ItemAdded { .. } => Box::new(|summary| ListSummary {
            item_count: summary.item_count + 1,
            ..summary
        }),
    }
}
```

**`ItemAdded` が項目の中身を見ていません。** 数えるだけです。同じイベントでも、**射影先が違えば見るところが違います**。

第 5 章で `Box<dyn Fn>` に揃えた形（[ADR-030](../../../adr/ADR-030-functional-di-shape.md)）が、そのまま 2 つめの射影でも使えました。**書き方を考え直す必要がありませんでした。**

## ファンクタに対するクエリの実行

一覧を返す入れ物に `map` を持たせます。

```rust
    pub fn map(self, f: impl Fn(ListSummary) -> ListSummary) -> Summaries {
        Summaries(self.0.into_iter().map(f).collect())
    }
```

**中身は `Iterator::map` に任せています。** 書いているのは「包み直す」ところだけです。

| 対象 | この節で書いたもの |
| :--- | :--- |
| Kotlin | `Functor` を自作した |
| なでしこ3 | `射影写像` を書いた |
| **Rust** | **包み直すだけ。中身は言語にある** |

第 7 章と同じ形です。**言語が与えるほど、書くものが減ります。**

## ファンクタの観点から考察する

法則を確かめます。第 7 章では `Result` で確かめました。**今度は別の入れ物です。**

ファンクタの主張は「**入れ物が変わっても法則は同じ**」なので、**2 つ確かめて初めて主張が立ちます**。1 つでは、その入れ物の性質かもしれません。

### つまずき: 検出率が 1.8σ ずれた

例によって壊して数えます。**件数がちょうど 2 のときだけ変換を飛ばす**ようにしました。

```text
隠れた欠陥の検出 61 / 200
```

計算はこうです。

```text
p = P(件数 == 2) = 1/4 = 0.25
期待値 = 200 × 0.25 = 50
σ = √(200 × 0.25 × 0.75) = 6.12
```

**61 は期待値から 1.8σ 上です。** 第 7 章では 50 / 200 でぴったり一致していたので、**生成器が偏っているのではないか**と疑いました。

種を 20 通り変えて数え直しました。

```text
20 種の「件数 2」の回数: [55, 52, 38, 53, 47, 46, 40, 49, 58, 53, 47, 61, 59, 61, 49, 37, 49, 50, 56, 42]
平均 50.1（理論 50）
```

**偏っていませんでした。** この種でたまたま上に出ただけです。

**これがしきい値に 4σ 取ってある理由です。** 1.8σ は 20 回まわせば何度か出ます。なでしこ3 版はしきい値を 1.58σ に置いて、**CI が確率 5.7% で落ちていました**。

疑って確かめたのは無駄ではありませんでした。**「ずれた」と「間違っている」は別物で、区別するには数え直すしかありません。**

## コマンドクエリ責務分離 (CQRS)

コマンド側とクエリ側で、変換の型が違います。

```text
コマンド側: Box<dyn Fn(ToDoList) -> ToDoList>
クエリ側:   Box<dyn Fn(ListSummary) -> ListSummary>
```

**混ぜると止まります。** わざと書いて確かめました。

```text
error[E0308]: mismatched types
   expected `Box<dyn Fn(ListSummary) -> ListSummary>`,
      found `Box<dyn Fn(ToDoList) -> ToDoList>`
```

2 対象はここを**約束で守りました**。命名（`コマンド〜` / `クエリ〜`）と置き場所で分け、混ぜても動いてしまいます。

これは第 3 章の境界と同じ構図です。**2 対象が検査や約束で守ったものを、型が肩代わりします。**

ただし第 6 章で見たように、**型が守る範囲には境目があります**。ここで守られているのは「違う型を渡さない」ことだけで、「**クエリ側でコマンドを実行しない**」ことは守られていません。それは呼ぶ側の書き方の問題で、型には現れません。

| 何を守るか | 守るもの |
| :--- | :--- |
| 違う型の変換を渡さない | **コンパイラ** |
| クエリ側から状態を変えない | **書く人** |

## まとめ

- **同じイベントから別の形を作りました。** 射影先が違えば、同じイベントでも見るところが違います
- **第 5 章の形（`Box<dyn Fn>` に揃える）がそのまま使えました。** 2 つめの射影で書き方を考え直す必要がありませんでした
- **`map` は包み直すだけでした。** 中身は `Iterator::map` です。Kotlin 版は `Functor` を自作しました
- **ファンクタ則を 2 つめの入れ物で確かめました。** 「入れ物が変わっても同じ」が主張なので、1 つでは足りません
- **検出率が 1.8σ ずれ、生成器を疑って数え直しました。** 種 20 通りの平均は 50.1 で、偏りではありませんでした。**「ずれた」と「間違っている」は別物です**
- **CQRS の境界を型が守りました。** 2 対象は約束で守っています
- **ただし守る範囲には境目があります。** 「違う型を渡さない」は守られ、「クエリ側から状態を変えない」は守られません

次の章で永続化します。**`async` を採らなかった判断が、そこで試されます。**

## 演習問題

書籍『Kotlinによる関数型プログラミング入門』8.6 節の演習問題です。テーマは遅延シーケンスと射影です。

- 問題文は書籍の要約です。書籍のシグネチャとテストコードは Kotlin で書かれているので、Rust に置き換えて載せています（`todo!()` の箇所が演習で書く部分です）
- 開始点とヒントは、書籍のコードリポジトリの演習フォルダにあります（Kotlin）
- 「※」は、書き起こしで読み取れなかった箇所や、書籍のコードと本文が食い違う箇所の注記です
- 各演習の末尾の「解答例」は折りたたんであり、クリックすると開きます。まず自分で解いてから開いてください

### 演習 8.1: 遅延計算機

- 遅延評価の演習です。書籍は Kotlin の `Sequence` を使います。Rust ではイテレータが遅延評価です。
- 2 つの正の整数の間にあるすべての奇数について、その二乗の和を求めます。書籍には、次のような for ループによる非関数型の実装が載っています。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```rust
fn is_odd(n: u64) -> bool {
    n % 2 != 0
}

fn sum_of_odd_squares(numbers: std::ops::RangeInclusive<u64>) -> u64 {
    let mut tot = 0;
    for i in numbers {
        if is_odd(i) {
            tot += i * i;
        }
    }
    tot
}
```

- これを、いったん `Vec` に集めてから計算する形で書き直すと、とても遅くなったり、メモリが足りなくなったりします。代わりにイテレータ（`filter`・`map`・`sum`）で実装し直してください。
- 3 つの実装（for ループ、`Vec`、イテレータ）の性能を比べてもよいでしょう。書籍は for ループが最速になりやすいと書いていますが、Rust ではイテレータもループと同じ程度に速くなることが多いので、測って確かめてください。

※ `sumOfOddSquares` の宣言行は書籍の写真の上端で切れており、引数リストが読めませんでした。本体の `numbers` から、範囲を表す引数があると考えられます。ここでは範囲を受け取る形にしています。

<details markdown="1">
<summary>解答例</summary>

Rust の範囲とイテレータは最初から遅延評価です。`filter`・`map`・`sum` をつなぐと、途中の `Vec` を作りません。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```rust
fn sum_of_odd_squares_lazy(numbers: std::ops::RangeInclusive<u64>) -> u64 {
    numbers.filter(|&i| is_odd(i)).map(|i| i * i).sum()
}

fn sum_of_odd_squares_vec(numbers: std::ops::RangeInclusive<u64>) -> u64 {
    let all: Vec<u64> = numbers.collect();
    let odds: Vec<u64> = all.into_iter().filter(|&i| is_odd(i)).collect();
    odds.iter().map(|i| i * i).sum()
}
```

`std::time::Instant::now()` と `elapsed()` で 3 つを比べると、遅延版は for ループとほぼ同じ速さになり、`Vec` 版だけが途中のメモリを使います。

</details>

### 演習 8.2: ステートフルな関数

- `NextFunction` を作ります。書籍は Kotlin の呼び出し可能なクラスにしています。Rust では `&mut self` を取るメソッド `call` にします。呼び出すたびにリストの次の要素を返す、ステートフルな関数として働きます。
- ここでの「ステートフル」は、呼び出しをまたいで自分の状態（リスト内の現在位置）を覚えていることです。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```rust
pub struct NextFunction<T> {
    list: Vec<T>,
    // 呼び出しをまたいで覚えておく状態をここに足す
}

impl<T: Clone> NextFunction<T> {
    pub fn new(list: Vec<T>) -> Self {
        todo!()
    }

    pub fn call(&mut self) -> Option<T> {
        todo!()
    }
}
```

- 次のように使えるように実装してください。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```rust
let names = vec!["Ann", "Bob", "Charlie", "Dorothy"];
let mut next_name = NextFunction::new(names);
assert_eq!(next_name.call(), Some("Ann"));
assert_eq!(next_name.call(), Some("Bob"));
assert_eq!(next_name.call(), Some("Charlie"));
assert_eq!(next_name.call(), Some("Dorothy"));
assert_eq!(next_name.call(), None);
```

※ 書籍の Kotlin コードでは `invoke()` の戻り値が `T` になっていますが、テストでは最後に `null` を返すため `T?` にする必要があります。ここでは最初から `Option<T>` にしています。

<details markdown="1">
<summary>解答例</summary>

次に返す位置を構造体のフィールドに持ち、`call` で進めます。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```rust
pub struct NextFunction<T> {
    list: Vec<T>,
    index: usize,
}

impl<T: Clone> NextFunction<T> {
    pub fn new(list: Vec<T>) -> Self {
        NextFunction { list, index: 0 }
    }

    pub fn call(&mut self) -> Option<T> {
        let next = self.list.get(self.index).cloned();
        self.index += 1;
        next
    }
}
```

</details>

### 演習 8.3: エレベータの射影

- 第 6 章の演習のエレベータの続きです。複数のエレベータが同時に動いている前提で、各エレベータの現在の状態を追う射影を作ります。
- 射影の行は、次のような形になります。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```rust
pub struct ElevatorProjectionRow {
    pub elevator_id: u32,
    pub floor: i32,
    pub state: ElevatorState,
}
```

- エレベータのイベントに ID を含めるように変え、そのイベントを処理して射影を作ります。射影はエレベータごとに 1 行を持ち、Zettai と同じ形に従います。
- イベントの永続化は要りません。次のインタフェースを実装すれば十分です。

<!-- code-check: ignore 演習問題（未実装の出発点。サンプル実装には無い） -->

```rust
pub trait ElevatorProjection {
    fn all_rows(&self) -> Vec<ElevatorProjectionRow>;
    fn get_row(&self, elevator_id: u32) -> Option<ElevatorProjectionRow>;
}
```

- 射影が期待どおりに動くことを確かめるユニットテストを追加します。

※ 書籍の Kotlin コードの `interface ElevatorProjection: {` には、余分なコロンが付いています。

<details markdown="1">
<summary>解答例</summary>

イベントにエレベータの ID を持たせ、射影は ID ごとの行を更新します。トレイトのメソッドは `&self` を取るので、行と読んだ位置は `RefCell` と `Cell` に入れます。まだ読んでいないイベントだけを処理する形は Zettai の射影と同じです。

<!-- code-check: ignore 演習問題の解答例（サンプル実装には無い） -->

```rust
use std::cell::{Cell, RefCell};
use std::collections::BTreeMap;

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ElevatorEvent {
    Departed { elevator_id: u32, from: i32, to: i32 },
    Arrived { elevator_id: u32, floor: i32 },
    Broke { elevator_id: u32, floor: i32 },
}

#[derive(Debug, Clone, Copy, PartialEq)]
pub enum ElevatorState {
    Waiting,
    Traveling,
    OutOfOrder,
}

#[derive(Debug, Clone, PartialEq)]
pub struct ElevatorProjectionRow {
    pub elevator_id: u32,
    pub floor: i32,
    pub state: ElevatorState,
}

pub struct InMemoryElevatorProjection {
    fetch_events: Box<dyn Fn() -> Vec<ElevatorEvent>>,
    rows: RefCell<BTreeMap<u32, ElevatorProjectionRow>>,
    processed: Cell<usize>,
}

impl InMemoryElevatorProjection {
    pub fn new(fetch_events: impl Fn() -> Vec<ElevatorEvent> + 'static) -> Self {
        InMemoryElevatorProjection {
            fetch_events: Box::new(fetch_events),
            rows: RefCell::new(BTreeMap::new()),
            processed: Cell::new(0),
        }
    }

    fn update(&self) {
        let events = (self.fetch_events)();
        let mut rows = self.rows.borrow_mut();
        for event in &events[self.processed.get()..] {
            let row = row_for(event);
            rows.insert(row.elevator_id, row);
        }
        self.processed.set(events.len());
    }
}

fn row_for(event: &ElevatorEvent) -> ElevatorProjectionRow {
    let (elevator_id, floor, state) = match *event {
        ElevatorEvent::Departed { elevator_id, from, .. } => (elevator_id, from, ElevatorState::Traveling),
        ElevatorEvent::Arrived { elevator_id, floor } => (elevator_id, floor, ElevatorState::Waiting),
        ElevatorEvent::Broke { elevator_id, floor } => (elevator_id, floor, ElevatorState::OutOfOrder),
    };
    ElevatorProjectionRow { elevator_id, floor, state }
}

impl ElevatorProjection for InMemoryElevatorProjection {
    fn all_rows(&self) -> Vec<ElevatorProjectionRow> {
        self.update();
        self.rows.borrow().values().cloned().collect()
    }

    fn get_row(&self, elevator_id: u32) -> Option<ElevatorProjectionRow> {
        self.update();
        self.rows.borrow().get(&elevator_id).cloned()
    }
}

#[test]
fn projection_keeps_one_row_per_elevator() {
    use std::rc::Rc;
    let events = Rc::new(RefCell::new(vec![
        ElevatorEvent::Departed { elevator_id: 1, from: 0, to: 4 },
        ElevatorEvent::Departed { elevator_id: 2, from: 0, to: 2 },
        ElevatorEvent::Arrived { elevator_id: 2, floor: 2 },
    ]));
    let source = Rc::clone(&events);
    let projection = InMemoryElevatorProjection::new(move || source.borrow().clone());
    assert_eq!(
        projection.all_rows(),
        vec![
            ElevatorProjectionRow { elevator_id: 1, floor: 0, state: ElevatorState::Traveling },
            ElevatorProjectionRow { elevator_id: 2, floor: 2, state: ElevatorState::Waiting },
        ]
    );

    events.borrow_mut().push(ElevatorEvent::Broke { elevator_id: 1, floor: 3 });
    assert_eq!(
        projection.get_row(1),
        Some(ElevatorProjectionRow { elevator_id: 1, floor: 3, state: ElevatorState::OutOfOrder })
    );
    assert_eq!(projection.get_row(3), None);
}
```

</details>

---

## この章で書いたコード

- 実装: `apps/rust/zettai/zettai-step3-domain/src/projection.rs`
- 性質テスト: `apps/rust/zettai/zettai-step3-domain/tests/projection_functor.rs`
- スパイク: `apps/rust/zettai/spikes/cqrs-boundary/`
- 制約の一覧: `apps/rust/zettai/README.md`

本文のコードは、上のファイルからの転記です。次の 3 種類だけは逐語の転記ではありません。

- コマンドの実行例と、その出力
- つまずきの説明のために、わざと壊したコード
- 比較のために引いた他言語のコード

## 参照

Uberto Barbini『From Objects to Functions』第 8 章。題材と章構成をこの本に拠っています。本連載のコードはすべて書き起こした自作実装で、原著のコードを転載したものではありません。

- [Zettai — Rust 版](index.md) / [第 7 章](chapter07.md) / [Kotlin 版の第 8 章](../kotlin/chapter08.md) / [なでしこ3 版の第 8 章](../nadesiko/chapter08.md)
- [ADR-017 性質テストの自作](../../../adr/ADR-017-own-property-testing.md) / [ADR-030 関数型 DI の形](../../../adr/ADR-030-functional-di-shape.md)
