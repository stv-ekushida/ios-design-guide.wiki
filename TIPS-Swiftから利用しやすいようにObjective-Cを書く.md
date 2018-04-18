# Swiftから利用しやすいようにObjective-Cを書く

## １．Lightweight Generics
コレクション要素の型指定ができる。  
`クラス名<型 *> *`  
Obj-C側で要素の型が未指定（`id`型）の場合、Swiftでは`Any`型に変換される。  
→要素アクセスのたびにダウンキャストが必要になり冗長  

型指定するとSwiftにも指定が引き継がれ、対応する型の要素を持ったコレクションとなる。  
→キャスト不要

#### 型指定なし
##### Objective-C

```Objective-C
@property NSArray *array;
```

##### Swift

```Swift
// XcodeのGenerated Interfaceを利用して確認した値（以下同様）
// （↑jump bar 左端のボタンから）
open var array: [Any]!
```

#### 型指定あり
##### Objective-C

```Objective-C
@property NSArray<NSString *> *stringArray;
@property NSArray<NSNumber *> *numberArray;
```

##### Swift

```Swift
open var stringArray: [String]!
open var numberArray: [NSNumber]!
```

## ２．`__kindof`キーワード
特定の型のサブクラスであることを表現するためのキーワード。  
Lightweight Genericsでの型指定は指定した型しか許容しない。  
あるクラスのサブクラスのコレクションを定義する際に`__kindof`を使用する。

### 例

```Objective-C
@interface Fruits : NSObject
@end

@interface Apple : Fruits
@end

@interface Orange : Fruits
@end

@interface Dessert : NSObject
// Fruits型のサブクラス（Apple型やOrange型）の値を代入するとコンパイラに警告される
@property NSArray<Fruits *> *fruits;
@end
```

```Objective-C
@interface Fruits : NSObject
@end

@interface Apple : Fruits
@end

@interface Orange : Fruits
@end

@interface Dessert : NSObject
// Fruits型のサブクラス（Apple型やOrange型）代入を許容
@property NSArray<__kindof Fruits *> *fruits;
@end
```

## ３．null許容性アノテーション
メソッドの引数やプロパティがObjective-Cの`nil`やCポインタの`NULL`を取るかどうかを指定する。  

|名称|説明|Swiftインポート時の型|
|---|---|---|
|`nonnull` |プロパティがnilやNULLにならない |非オプショナル型 |
|`nullable` |プロパティがnilやNULLになる可能性がある |`Optional<Wrapped>`型 |
|`null_unspecified` |プロパティがnilやNULLかどうかわからない<br>デフォルト値 |`ImplicitlyUnwrappedOptional<Wrapped>`型 |
|`null_resettable` |プロパティは常に値を持っているが、nilの代入によってリセット可能 |`ImplicitlyUnwrappedOptional<Wrapped>`型 |

##### Objective-C

```Objective-C
@property (nonnull) id nonnullValue;
@property (nullable) id nullableValue;
@property (null_unspecified) id nullUnspecifiedValue;
@property (null_resettable) id nullResettableValue;
```

#### Swift

```Swift
open var nonnullValue: Any
open var nullableValue: Any?
open var nullUnspecifiedValue: Any!
open var nullResettableValue: Any!
```

### 特定の範囲への適用
同一ファイル内でひとつでもnull許容性の指定をすると、ファイル内の全てのメソッドの引数・戻り値、プロパティにnull強制を指定する必要がある。  
（指定が漏れるとコンパイラに警告される）
全てに設定していく手間を省くには`NS_ASSUME_NONNULL_BEGIN`マクロと`NS_ASSUME_NONNULL_END`マクロを利用する。  
これらに囲まれた領域の値は、自動的に`nonnull`となる。  
`nonull`以外の属性は明示的に指定する。

##### Objective-C

```Objective-C
NS_ASSUME_NONNULL_BEGIN
@property id nonnullValue;
@property id hoge;
@property id fuga;
@property (nullable) id nullableValue;
@property (null_unspecified) id nullUnspecifiedValue;
@property (null_resettable) id nullResettableValue;
NS_ASSUME_NONNULL_END
```

#### Swift

```Swift
open var nonnullValue: Any
open var hoge: Any
open var fuga: Any
open var nullableValue: Any?
open var nullUnspecifiedValue: Any!
open var nullResettableValue: Any!
```

## ４．id型をできるだけ利用しないようにする
### instancetypeの利用
自身と同じ型のインスタンスを返却する場合は`id`型ではなく`instancetype`を利用する。
戻り値を`id`型とした場合、戻り値は`Any`型の値となり、型の情報が失われる。   
戻り値を`instancetype`とした場合、戻り値はそのメソッドが属する型の値となり、Swiftから利用する際のダウンキャストが不要になる。  


### Lightweight Genericsの利用
`NSArray`、`NSSet`、`NSDictionary`などのObjective-Cのコレクションは、そのままでは要素が`Any`型としてSwiftにインポートされる。  
（`１．`参照）  
Lightweight Genericsを使うことにより要素の型もSwiftにインポートでき、Swiftから利用する際のダウンキャストが不要になる。  
様々な型が代入される可能性がある型でも、特定の型のサブクラスに限定できる場合は`__kindof`を利用する。

### プロトコルに準拠したid型の利用
Objective-Cで特定のプロトコルに準拠した任意の型を表現する場合は`id< プロトコル名 > `と記述する。  
これにより予期せぬ型の値の代入を予防できる。

## ５．Objective-Cはあくまで動的な言語であることに注意する
Lightweight Genericsやnull許容性アノテーションは、Objective-Cの実行コードに一切影響を与えない。  
コンパイラは型情報を持っているが、実行コード生成時にそれらの状況は消去される。  
つまり、コードに不整合がある場合にコンパイラが警告を出すが、ビルドは通り実行可能。

### 例

```
// Fruits.h
#import <Foundation/Foundation.h>

@interface Fruits : NSObject
- (nonnull instancetype)initWithName:(nonnull NSString *)name;
@end

// Fruits.m
#import "Fruits.h"

@implementation Fruits

// nonullを指定しているが、nilを返す
// 警告は出るが、実行可能
- (nonnull instancetype)initWithName:(nonnull NSString *)name {
  return nil;
}
@end

Bridging-Header.h
#import "Fruits.h"

main.swift
let apple = Fruits(name: "Apple")
print(apple) // 実行時エラー
```
