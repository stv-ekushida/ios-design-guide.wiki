# 目次
1. [導入](#section1)
2. [ライブラリ](#section2)
3. [アーキテクチャ](#section3)
4. [コーディングスタイル](#section4)
5. [セキュリティ](#section5)
6. [ビルド](#section6)
7. [解析](#section7)
8. [ツール](#section8)

# <a name="section1"> 1.導入
## ⅰ.ヒューマンインタフェースガイドライン
AppleがiOSアプリ開発者向けに公開しているガイドラインに準拠する。

[・HIG](https://developer.apple.com/ios/human-interface-guidelines/overview/design-principles/)

## ⅱ.プロジェクトのセットアップ
### ①UIについて
#### 1)UIは、ストーリーボード(Storyboard)を利用すること。
　UIとロジックを切り離し、ソースコードはロジックに専念するため

#### 2)ストーリーボードは、1画面1ファイル作成する。
　ストーリーボードは、複雑なXML形式のため、バージョン管理で競合が発生しやすい。<BR>
　そのため、競合の発生頻度を減らすために、1画面1ファイル作成する。<BR>
　なお、ストーリーボード名、storyboard identifierは、クラス名と同名とする。

例）Swiftの場合

    ├─ SampleViewController.swift
    ├─ SampleViewController.storyboard

```swift:SampleViewController.swift
class SampleViewController: UIViewController {

	    // storyboard identifierは、クラス名と同名
	    static var identifier: String {
	        get {
	            return String(describing: self)
	        }
	    }
    }
}
```

### ②ファイル管理
#### 1).gitignore を用意する。
　不要なファイル（ユーザ設定や一時ファイル）をリポジトリに保存されないようにする。

[・swift-gitignore](https://github.com/github/gitignore/blob/master/Swift.gitignore) <br>
[・objc-gitignore](https://github.com/github/gitignore/blob/master/Objective-C.gitignore)

例).gitignore

```
# Xcode
#
# gitignore contributors: remember to update Global/Xcode.gitignore, Objective-C.gitignore & Swift.gitignore


## Build generated
build/
DerivedData/


## Various settings
*.pbxuser
!default.pbxuser
*.mode1v3
!default.mode1v3
*.mode2v3
!default.mode2v3
*.perspectivev3
!default.perspectivev3
xcuserdata/


## Other
*.moved-aside
*.xcuserstate


## Obj-C/Swift specific
*.hmap
*.ipa
*.dSYM.zip
*.dSYM


## Playgrounds
timeline.xctimeline
playground.xcworkspace


# Swift Package Manager
#
# Add this line if you want to avoid checking in source code from Swift Package Manager dependencies.
# Packages/
.build/


# CocoaPods
#
# We recommend against adding the Pods directory to your .gitignore. However
# you should judge for yourself, the pros and cons are mentioned at:
# https://guides.cocoapods.org/using/using-cocoapods.html#should-i-check-the-pods-directory-into-source-control
#
# Pods/


# cocoapods-keys
.env


# Carthage
#
# Add this line if you want to avoid checking in source code from Carthage dependencies.
# Carthage/Checkouts


Carthage/Build


# fastlane
#
# It is recommended to not store the screenshots in the git repo. Instead, use fastlane to re-generate the
# screenshots whenever they are needed.
# For more information about the recommended setup visit:
# https://github.com/fastlane/fastlane/blob/master/fastlane/docs/Gitignore.md


fastlane/report.xml
fastlane/Preview.html
fastlane/screenshots
fastlane/test_output
```

#### 2)ブランチ
[git-flow](http://nvie.com/posts/a-successful-git-branching-model/)モデルに準拠する。

#### 3) コメント
gitのコメントは、変更種別、変更内容および、Issue/Backlog番号が分かるように入力する。

| 変更種別 | 説明 |
|---|---|
|バグ修正|Fix + [修正内容] + (Issue番号)|
|機能追加|Add + [追加内容] + (Issue番号)|
|機能変更|Update + [変更内容] + (Issue番号)|
|ファイル削除|Remove + [削除ファイル] + (Issue番号)|
|リネーム|[以前の名前] to [現在の名前] + (Issue番号)|

### ③ライブラリ管理
ライブラリは、Cocoa Podsまたは、Carthageを利用する。<br>
どちらを利用するか、または共存するかは個別のプロジェクト方針に従う。

#### 1) Cocoa Pods
##### インストール方法

```
sudo gem install cocoapods
```

##### PodFileの導入
プロジェクトのフォルダへ移動して、以下を実行する。<br>
実行後、Podfileが自動生成される。

```
pod init
```

##### 各種ライブラリのインストール
Podfileにライブラリを追加し、下記を実行する。<br>
ライブラリのインストール後、`.xcproject` の代わりに<br>
 `.xcworkspace` ファイルを開く必要がある。

```
pod install
```

##### 各種ライブラリの更新

```
pod update
```

※なお、プロジェクトごとに CocoaPodsのバージョンを合わせる場合は、<br>
Bundlerを利用すること。

##### Bundler
###### インストール

```
sudo gem install bundler
```

###### 初期化

```
cd  <プロジェクト名>.codeproj
bundle init
```

###### Gemfileの編集

```
source "https://rubygems.org"
gem 'cocoapods', '0.39.0'
```

###### CocoaPods のインストール
bundle install --path vendor/bundle

###### Pod Update
bundle exec pod update

##### ライブラリバージョンの指定
Podfileに追加したライブラリは、バージョンを指定すること。

```Podfile
platform :ios, '9.0'
use_frameworks!

target 'Sample' do
pod 'Alamofire', '4.4'
end
```

#### 2) Carthage

##### インストール

```
brew install carthage
```

##### ビルド

```
carthage update --platform iOS
```

##### RunScriptの設定
/usr/local/bin/carthage copy-frameworks

##### InputFile
$(SRCROOT)/Carthage/Build/iOS/<ライブラリ名>

## ⅲ.プロジェクトの構成
MVCにより下記のようなディレクトリ構成を維持する。

    ├─ Models
    ├─ Views
    ├─ Controllers 
    ├─ Utils
    ├─ Helpers
    ├─ Extensions
    ├─ Others

XCodeと実際のディレクトリ構成に差がでないように、<br>
「synx」コマンドで同一ディレクトリ構成を保つ。

#### インストール方法

```
gem install synx
```

#### 使い方

```
synx <プロジェクト名>.xcproject
```
 
### ① ローカライゼーション
ユーザが画面を通して目にする文字列は、`localizable.strings` に定義する。

### ② 定数
定数のスコープは限りなく狭くする。<br>
クラス内のみで利用する場合は、クラス内で定義すること。

アプリ全体で利用する定数は、`Constants.swift` ファイルで定義された構造体を使用する。

### ③ アセット
アイコンや起動画面等の画像は、Asset Catalog（.xcassets）で管理すること。<br>
画像ファイルの追加・削除・修正を行ってもプロジェクトファイルは変更されないため、<br>
gitでのコンフリクトを避けることができる。

# <a name="section2"> 2. ライブラリ
## ⅰ.AFNetworking / Alamofire
ネットワークのライブラリは、AFNetworkingまたは、Alamofireを利用する。

[・AFNetworking](https://github.com/AFNetworking/AFNetworking)<br>
[・Alamofire](https://github.com/Alamofire/Alamofire)

## ⅱ.Mantle / ObjectMapper
JSONデータのマッピングは、Mantleまたは、ObjectMapperを利用する。

[・Mantle](https://github.com/Mantle/Mantle)<br>
[・ObjectMapper](https://github.com/Hearst-DD/ObjectMapper)

## ⅲ.Realm/FMDB
データベースは、Realmまたは、FMDBを利用する。

[・Realm](https://github.com/realm/realm-cocoa)<br>
[・FMDB](https://github.com/ccgus/fmdb)

## ⅳ.SDWebImage/Kingfisher
ネットワークからの画像取得ライブラリは、SDWebImageまたはKingfisherを利用する。

[・SDWebImage](https://github.com/rs/SDWebImage)<br>
[・Kingfisher](https://github.com/onevcat/Kingfisher)

# <a name="section3"> 3. アーキテクチャ
アーキテクチャの選定は、チーム規模やメンバーのスキルセットによって判断すること。

## ⅰ.Model-View-Controller(MVC)
Appleのアーキテクチャ(MVC)

 https://developer.apple.com/library/content/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html

## ⅱ.Model-View-ViewModel(MVVM)
 https://www.objc.io/issues/13-architecture/mvvm/

    ├─ Models
    ├─ ViewModels
    ├─ Views
    ├─ Controllers 

## ⅲ.The Clean Architecture 
 http://blog.tai2.net/the_clean_architecture.html

    ├─ Data
    ├─ Domain
    ├─ Presentation 
    ├─ Util
 
## ⅳ.イベントパターン

| パターン | 説明 |
|---|---|
|デリゲーション|1対1の関係で値を返したいときに利用する。|
|クロージャー/<br>ブロック|1対1の関係で値を返したいときに利用する。 <BR>関連するコードを近づけて結合させたいときに利用する。|
|通知センター|1対多の関係でオブジェクトが複数のオブザーバーに対してイベントを発行するときに利用する。|
|KVO|1対多の関係で監視されたキーに対して明示的にイベントを発生するときに利用する。|

# <a name="section4">4. コーディングスタイル

## ⅰ.ネーミング
Apple の [Objective-C のためのコーディングガイドライン][cocoa-coding-guidelines] と<br>
 [Swift のための API 設計ガイドライン][swift-api-design-guidelines] を厳守する。

[・cocoa-coding-guidelines]( https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html)<br>
[・swift-api-design-guidelines](https://swift.org/documentation/api-design-guidelines/)

## ⅱ.コーディング規約
弊社の[Swiftコーディング規約]と[Objective-C コーディング規約]に準拠する。

[・Swiftコーディング規約](https://github.com/SmartTechVentures/swift-style-guide)<br>
[・Objective-C コーディング規約](https://github.com/SmartTechVentures/Objective-C-style-guide)

# <a name="section5">5. セキュリティ

## ⅰ.データ・ストレージ
ユーザ名や認証トークンなど、ユーザの個人情報を保存する場合は、<br>
NSUserDefaultsやCoreData等に保存してはいけない。<br>
このような慎重に扱うべくデータは、キーチェーンを利用する。(SSKeychain)

## ⅱ.ネットワーク
通信の内容が暗号化されるHTTPS接続の利用する。

## ⅲ.ログ
アプリを公開する前に、適切なログレベルを設定する。<br>
プロダクトビルドでは、ログを表示しないうようにする。

## ⅳ.UI
パスワード入力時にUITextFieldを利用する場合は、<br>
パスワードがクリアテキストで表示されるのを避けるため、<br>
secureTextEntryをtrueにしておく。

## ⅴ.センシティブな情報
センシティブな情報（API Key等）は、<br>
cocoapods-keysを利用して、プロジェクト環境から切り出して管理すること。<br>

### ①インストール

```
sudo gem install cocoapods-keys
```
### ②設定
#### 1).env ファイルを作成する

```:.env
Secretkey="secretValue"
PrivateKey="privateValue"
```
#### 2) Podfileファイルを作成する

```
plugin 'cocoapods-keys', {
  :project => "プロジェクト名",
  :keys => [
    "Secretkey",
    "PrivateKey"
]}
```

#### 3) pod installする

# <a name="section6"> 6. ビルド

## ⅰ.スキーム
スキームに推奨される命名規則は、MyApp[テスト環境]とする。

| テスト環境 | スキーム名 |
|---|---|
|開発環境|MyApp[Development] |
|ステージング環境|MyApp[Staging] |
|本番環境|MyApp[AppStore] |

### Info.plist名
Info.plist名は、下記のとおりとする。

| テスト環境 | ファイル名 |
|---|---|
|開発環境|MyApp-development.plist |
|ステージング環境|MyApp-staging.plist |
|本番環境|MyApp-appstore-Info.plist |

### マクロ名
マクロ名は、下記のとおりとする。

| テスト環境 | マクロ名 |
|---|---|
|開発環境|DEVELOPMENT |
|ステージング環境|STAGING |
|本番環境|- |

例） URLの向き先を変える場合の例

```
	var baseUrl: String {
        #if DEVELOPMENT
            return "https://dev-foo.bar.jp"
        #elseif STAGING
            return "https://stg-foo.bar.jp"
        #else
            return "https://prod-foo.bar.jp"
        #endif
    }
```    

# <a name="section7">7. 解析

## ⅰ. クラッシュログ
クラッシュログにアクセスするために、Fabric(Crashlytics)を利用すること。

[・Fabric](https://get.fabric.io/)

## ⅱ. アナリティクス
アプリのアクセス解析のために、Google Analyticsまたは、Firebaseを利用すること。

[・Google Analytics](https://www.google.com/intl/ja_jp/analytics/)<br>
[・Firebase](https://firebase.google.com/?hl=ja)

# <a name="section8">8. ツール

## ⅰ. Charles
https通信をキャプチャするツールです。

https://www.charlesproxy.com/download/latest-release/

## ⅱ. Deploygate
デプロイするツールです。

https://deploygate.com/dashboard?locale=ja

## ⅲ. DB Browser For SQLite
SQLite管理ツールです。

http://sqlitebrowser.org/

## ⅳ. Doxygen
ドキュメント自動生成ツールです。<br>
Objective-Cのみに対応しています。<br>
Swiftには対応していません。

http://www.doxygen.jp/

## ⅴ.simpholders
アプリ管理ツールです。<br>
アプリ内に保存したDBのパスを取得するときに便利です。

https://simpholders.com/
