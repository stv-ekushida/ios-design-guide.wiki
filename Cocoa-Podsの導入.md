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