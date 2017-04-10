# 目次
[1. 導入](#section1)<br>
[2. プログラム設計の範囲](#section2) <br>
[3. 戦略的設計について](#section3)<br>
[4. アーキテクチャの選定](#section4)<br>
[5. プログラム設計の進め方](#section5)<br>

# <a name="section1"> 1. 導入
設計を大別して下記の2つに分類する。

・仕様の設計<br>
・ソースコードの設計

## ⅰ.仕様の設計
ユーザから見た画面や動作、導線、使う時にどう動作すべきか決めることを指す。<br>
つまり、ソフトウェアの振る舞いを設計する。

## ⅱ. ソースコードの設計
仕様を実現するために、どのようにソースコードを実装していくか方針を決めることを指す。<br>

# <a name="section2"> 2. プログラム設計の範囲
ここでは、ソースコードの設計のガイドラインを記載するものとする。<br>
以降、プログラム設計と呼ぶ。<br>

プログラム設計には、下記の2つのレベルがある。<br><br>

・戦略的設計<br>
・戦術的設計<br>

## ⅰ. 戦略的設計
責務の観点から考えられるクラス設計を行う。<br>
具体的には、クラス名やその責務、そのクラスと協調するクラスを決めることを指す。<br>

## ⅱ. 戦術的設計
戦略的設計をもとに、メソッド（パラメタ）、フィードル変数等の詳細な情報を決めることを指す。<br><br>

なお、弊社ではプログラム設計を戦略的設計までに留め、戦術的設計まで実施しないこととする。<br>
但し、コーディング時にメソッドにはコメントを記載すること <br>

```
    /// ◯◯を生成するメソッド
    ///
    /// - Parameter parameter: ◯◯◯
    /// - Returns: ◯◯◯
    func create(parameter: String) -> String{
        return ""
    }

```

# <a name="section3">  3. 戦略的設計について
戦略的設計で設計することは、下記の3点とする。

| No. | 設計内容 | 説明 |
|---|---|---|
|1.|クラス名 |-|
|2.|責務 |そのクラスがすべき仕事|
|3.|協調クラス|そのクラスが責務を果たすために協調するクラス|

なお、プログラム設計は正確であって、精密でなくてもよい。


# <a name="section4"> 4. アーキテクチャの設定
アーキテクチャの選定は、チーム規模やメンバーのスキルセットによって判断すること。

## ⅰ.Model-View-Controller(MVC)
Appleのアーキテクチャ(MVC)

https://developer.apple.com/library/content/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html

## ⅱ.Model-View-ViewModel(MVVM)
https://www.objc.io/issues/13-architecture/mvvm/

```
├─ Models
├─ ViewModels
├─ Views
├─ Controllers 
```

## ⅲ.The Clean Architecture
http://blog.tai2.net/the_clean_architecture.html

```
├─ Data
├─ Domain
├─ Presentation 
├─ Util
```

# <a name="section5">  5. プログラム設計の進め方
アーキテクチャの選定後、下位レイヤーから順に設計していくこと。<br>

例）MVCを採用した場合<br>
Molde　→ ViewController → Viewの順で設計を進める。　<br><br>

複数のクラスと協調するクラスを作成または、変更を加える場合は、<br>
担当者間でコミニュケーションをとること。<br>

また、クラス図を作成し、影響範囲を十分に調査した上で進めること。<br>
継承関係のあるクラスは、デグレードを起こしやすいので注意が必要。
