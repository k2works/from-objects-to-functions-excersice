# Zettai Kotlin FP 版

既存の Kotlin 版と同じ ToDo リストアプリケーションを、Kotlin の関数、Arrow、kotlinx.coroutines を使って作ります。自前の関数型抽象を組み立てる代わりにライブラリへ委ねると、設計判断がどう変わるかを比較します。

## 公開済み

1. [第 1 章 新しいアプリケーションを準備する](chapter01.md)
2. [第 2 章 関数を使って HTTP を扱う](chapter02.md)
3. [第 3 章 ドメインの定義とテスト](chapter03.md)
4. [第 4 章 ドメインとアダプタのモデリング](chapter04.md)
5. [第 5 章 イベントで状態を変更する](chapter05.md)
6. [第 6 章 コマンドを実行してイベントを生成する](chapter06.md)
7. [第 7 章 関数型手法によるエラーハンドリング](chapter07.md)
8. [第 8 章 ファンクタを使ってイベントを射影する](chapter08.md)
9. [第 9 章 モナドによる安全なデータ永続化](chapter09.md)
10. [第 10 章 コンテキストを読み込み、コマンドを処理する](chapter10.md)
11. [第 11 章 アプリカティブによるデータバリデーション](chapter11.md)
12. [第 12 章 監視と関数型 JSON](chapter12.md)
13. [第 13 章 関数型アーキテクチャの設計](chapter13.md)

**第 1〜12 章の末尾には、書籍『Kotlinによる関数型プログラミング入門』の演習問題を載せています。** 問題文は要約です。書籍のコードは Kotlin のまま載せ、Arrow との対応を各章の「本連載の実装との対応」で示しています。各演習には解答例を付けました。解答例は折りたたんであり、「解答例」をクリックすると開きます。

## 実行方法

JDK 25 と Docker daemon が必要です。Docker は `check` に含まれる Testcontainers PostgreSQL テストで使います。

```bash
nix develop .#kotlin-fp
cd apps/kotlin-fp/zettai
bash ./gradlew check
```

Windows PowerShell では project root から次を実行します。

```powershell
cd apps/kotlin-fp/zettai
.\gradlew.bat check
```

第 9 章から、`check` は PostgreSQL の結合テストを含みます。`docker version` で Client と Server の両方が表示される状態にしてください。Windows と macOS では Docker Desktop を起動しておきます。Docker を使えない場合は、PostgreSQL に触れない範囲のテストに絞って実行できます。コマンドは [第 9 章](chapter09.md) にあります。
