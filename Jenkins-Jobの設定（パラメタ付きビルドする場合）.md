## ①ビルドのパラメタ化
ビルドのパラメータ化にチェックし、下記の項目を指定する<br>
可変にしたい値があれば、随時追加する

##### ・ビルドするブランチを指定する

<img width="500" alt="2017-08-20 10 30 36" src="https://user-images.githubusercontent.com/9479568/29491385-540dc93a-8595-11e7-97ea-7df1e1f99777.png">

##### ・ipaのファイル名を指定する

<img width="500" alt="2017-08-20 10 30 44" src="https://user-images.githubusercontent.com/9479568/29491387-55a97898-8595-11e7-96e5-d7747279147a.png">

##### ・リリースノートを指定する

<img width="500" alt="2017-08-20 10 30 52" src="https://user-images.githubusercontent.com/9479568/29491388-57320338-8595-11e7-96a0-7071b6f38053.png">

## ②ソースコード管理
リポジトリのURLとビルド対象のブランチを指定する<br>

<img width="500" alt="2017-08-20 10 31 11" src="https://user-images.githubusercontent.com/9479568/29491316-1ce6c8dc-8593-11e7-9eae-7395060c47d3.png">

## ③ビルド

### ■シェルの実行
Podfileがある場合は、pod installする

<img width="500" alt="jenkins-" src="https://user-images.githubusercontent.com/9479568/29491334-bd8d38f2-8593-11e7-86c8-45b6370e7d9a.png">

### ■XCode

##### ・General build settings

<img width="500" alt="2017-08-20 10 41 34" src="https://user-images.githubusercontent.com/9479568/29491351-31e359b6-8594-11e7-8e9f-0d26d76221ee.png">

##### ・Code signing & OS X keychain options
Team IDは、iPhone Distribution: Eiji Kushida (UE5DCQPTRB)のUE5DCQPTRBの部分

<img width="500" alt="jenkins-xcode2" src="https://user-images.githubusercontent.com/9479568/29491365-6f0578d8-8594-11e7-962f-59b3a3a20ccc.png">

##### ・Advanced Xcode build options

<img width="500" alt="jenkins-xcode3" src="https://user-images.githubusercontent.com/9479568/29491373-a4af5db4-8594-11e7-90f6-aaf020155c4d.png">

## ④ビルド後の処理

### ■Uplodat To Deploygate
https://deploygate.com/settingsよりAPI Keyとユーザ名を設定する

<img width="500" alt="2017-08-20 10 47 01" src="https://user-images.githubusercontent.com/9479568/29491380-f2e1e9b6-8594-11e7-9e4d-69ef3a11ca15.png">