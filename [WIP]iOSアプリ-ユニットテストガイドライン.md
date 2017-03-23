# 目次
・1.[目的](#section1)<br>
・2.[方針](#section2)<br>
・3.[ディレクトリ構成](#section3)<br>
・4.[命名規則](#section4)<br>
・5.[ツール](#section5)<br>
・6.[テストメソッドの粒度](#section6)<br>
・7.[テストメソッドの構成](#section7)<br>
・8.[外部依存のあるテスト](#section8)<br>
・9.[その他](#section9)<br>

# <a name="section1"> 1.目的
ソフトウエアの品質を高めることを目的とする。<br><br>

#### ポイント
・前提条件が作れないテストケースを確認できる<br>
・前提条件が作りづらいテストケースを確認できる<br>
・再現しづらいテストケースを確認できる<br>

### 役割
・テスト対象が期待する結果を把握できる<br>
・プログラム修正による影響範囲を特定できる<br>

#  <a name="section2"> 2. 方針
ユニットテストは、メソッド単位ではなく、機能ブロック単位に行うこと。<br>
機能ブロック単位に、正常系、異常系、組み合わせの動作パターンを検証し、<br>
不具合がないことを確認すること。

## テストの種類

| 種類 | 説明 |
|---|---|
|機能確認テスト | 1つの機能ブロックが機能仕様どおりに動作することを確認するテスト |
|制御フローテスト | 命令や分岐のすべてが実行されることを確認するテスト |

### ①機能確認テスト
機能確認テストでは、同値クラステスト、境界値テストを実施すること。<br>
なお、処理の順番を意識したテストを実施すること。

| 観点 |対応の可否|補足説明 |
|---|:---:|---|
|基本機能 | ◯ | |
|状態遷移 | ◯ | |
|画面遷移 | - |結合テストにて実施する |
|設定保持/変更/反映 | ◯ | |
|表示 | - |結合テストにて実施する |
|ユーザインターフェース | - |結合テストにて実施する |
|セキュリティ | ◯ | |

### ②制御フローテスト
・命令網羅テスト(C0)<br>
・条件網羅テスト(C1)<br>

※コードカバレージ１００%は、目指さない。<br>
C0のコードカバレージは、[XCodeの機能](https://developer.apple.com/jp/documentation/ToolsLanguages/Conceptual/Xcode_Overview/CheckingCodeCoverage/CheckingCodeCoverage.html)を利用すること。

#  <a name="section3"> 3. ディレクトリ構成
プロダクトコードと同一のディレクトリ構成とする。

例）MVCの場合

```
├─ Models
├─ Views
├─ Controllers 
├─ Utils
├─ Helpers
├─ Extensions
├─ Others

```

なお、外部依存関係の少ないModels、Utils、Helpers、Extensionsは、<br>
必ずユニットテストを実施するものとする。<br>
それ以外のディレクトリは、プロジェクト方針に従うものとする。

# <a name="section4"> 4. 命名規則

## ①クラス名
クラス名は、下記の通りとする。<br>

```
<プロダクトコードのクラス名>Tests
```

例)<br>
テスト対象クラス：PhotoSearchAPIの場合<br>

```
PhotoSearchAPITests
```

## ②メソッド名

メソッド名は、下記の通りとする。<br>

```
test_<テスト対象メソッド名>_<期待する振る舞い/結果>_<前提条件>
```

例）<br>
・テスト対象メソッド名：fetch<br>				
・期待する結果：1件以上の写真が見つかること<br>				
・前提条件：「東京」というキーワードで検索した場合<br>

```
test_fetch_photoFoundOverOne_whenKeywordForTokyo	
```	

(※)期待される例外には、cannotという接頭語をつけること。<br>

例）<br>

```
test_fetch_cannotPhotoFoundZero_whenKeywordForNoTarget	
```

# <a name="section5"> 5. ツール
ユニットテストは、XCodeに標準搭載されているXCTestを利用すること。

### ライブラリ
原則、XCTestの利用を推奨するが、プロジェクト方針により、ライブラリの利用も可とする。

#### 参考
[・Quick](https://github.com/Quick/Quick)<br>
[・GHUnit](https://github.com/gh-unit/gh-unit)<br>
[・OCMoc](https://github.com/erikdoe/ocmock)<br>

# <a name="section6"> 6. テストメソッドの粒度
原則、1つのテストメソッドで1つの条件をテストすること。<br>
複数のアサーションを設定すると、失敗したアサート以降の処理が実行されないため。<br>

### 良い例

```
   TBD
```

### 悪い例

```
   TBD
```

# <a name="section7"> 7. テストメソッドの構成
テストメソッドは、setUp　→ test◯◯ → tearDownの流れで実施すること。<br>

クラス内共通の前処理はsetUp、後処理はtearDownで行うものとし、<br>
他のテストに副作用のないようにすること<br>

なお、個別テスト内のテストメソッドの構成は、Four Phase Testに準拠するものとする。

| フェーズ | 説明 |
|---|---|
|Setup|前処理|
|Exercise|実行|
|Verify|検証|
|TearDown|後処理 |

```
import XCTest
@testable import SampleProject

class PhotoSearchAPITests: XCTestCase {

    override func setUp() {
        super.setUp()

        // 1. Setup（クラス内共通）
    }

    override func tearDown() {
        super.tearDown()
        // 4. TearDown（クラス内共通）
    }

    func test_fetch_200OK_whenKeywordForTokyo() {

        // 1.Setup（クラス個別処理）
        // 2.Exercise
        // 3.Verify
        // 4.TearDown（クラス個別処理）
    }
}

```

#  <a name="section8"> 8.外部依存のあるテスト
外部依存のあるクラスやメソッドのテストは、テストダブルに準拠するものとする。<br>
なお、同期処理のテストは、ダミーオブジェクトまたは、テストスタブを利用するものとする。<br>
また、非同期処理のテストは、テストスパイを利用するものとする。

| パターン | 同期/非同期 | 間接入力 | 間接出力 | 補足説明 |
|---|---|:---:|:---:|---|
|ダミーオブジェクト | 同期 | ◯ | - | どんな入力値に対しても静的データを返す |
|テストスタブ | 同期 | ◯ | - | 入力値に対応する静的データを返す |
|テストスパイ | 非同期 | - | ◯ | 予め期待する値を間接出力に設定し、その値を返す |
|モックオブジェクト | 非同期 | - | ◯ | 予め期待する値を間接出力に設定し、その値を返す<br> なお、検証はモックオブジェクト内で行う|
|フェイクオブジェクト | 同期/非同期 | ◯ | ◯ |プロダクトコードの簡易版メソッド。 |

## ①テストスタブの例

```
    //TBD
```

## ②テストスパイの例
写真検索APIに検索キーワードを入力し、検索結果を確認するテスト

### SUT

```
import XCTest
@testable import sample_project

class PhotoSearchAPITests: XCTestCase {

    let api = PhotoSearchAPI()
    let loadable = SpyPhotoSearchAPI()

    override func setUp() {
        super.setUp()
        api.loadable = loadable
    }

    override func tearDown() {
        super.tearDown()
        api.loadable = nil
    }

    /// 「Swift」で検索したときの1件以上のデータが取得できることを確認する
    /// check: items.count > 0
    func test_fetch_200OK_WhenKeywordSwift() {

        // 1.Setup
        let exp = expectation(description: "「Swift」で検索したときのテスト")
        loadable.asyncExpectation = exp

        // 2. Exercise
        api.fetch(title: "Swift", page: 1)

        // 3. Verify
        waitForExpectations(timeout: 1) { error in
            if let error = error {
                XCTFail("waitForExpectationsエラー: \(error)")
            }

            if let result = self.loadable.result {

                switch result {
                case .normal(let result) :
                    XCTAssertNotNil(result)
                    XCTAssertTrue(result.items.count > 0)

                case .error(let error) :
                    XCTFail(error.localizedDescription)

                default:
                    XCTFail("")
                }
            }
        }
    }
}
```

### DOC

```
import XCTest
@testable import sample_project

final class SpyPhotoSearchAPI: PhotoSearchLoadable {

    var result: PhotoSearchStatus?
    var asyncExpectation: XCTestExpectation?

    func setResult(result: PhotoSearchStatus) {

        guard let expectation = asyncExpectation else {
            XCTFail("")
            return
        }

        self.result = result
        expectation.fulfill()
    }
}
```

# <a name="section9"> 9.その他			

## ①その他のルール
・テストクラスとプロダクションコードは分離しましょう。<br>
・複数のテストケースで利用する機能は、ヘルパーやユーティリティを使いましょう。<br>

## ②用語集

| 用語 | 説明 |
|---|---|
| SUT | テスト対象を指す(System Under Test) |
| DOC | 依存するコンポーネントを指す (Depended-On Component) |
