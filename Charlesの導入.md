# Charles

## 環境構築
### インストール

#### ①下記よりインストールする。
https://www.charlesproxy.com/download/

#### ②MacをWi-Fiに接続する。
#### ③Charlesを起動し、ダイアログが表示されたら、「Grant Privileges」を選択する。
#### ④「Install」を選択する。
#### ⑤メニューから 「Proxy」 -> 「SSL Proxying Settings」を選択する。
#### ⑥「Add」を選択し、Hostに*と入力後、「OK」ボタンを押下する。

### Macの設定
#### ①メニュー -> Help -> SSL Proxying -> Install Charles Root Certificate より証明書をインストールする。

### iPhoneの設定
#### ①メニュー -> Help -> Local IP Addressを選択し、MacのIPアドレスを調べる。
#### ②iPhoneをMacと同じWi-Fiに接続する。
#### ③WifiのHTTPプロキシの設定にて、サーバにMacのIPアドレス、ポートに8888を入力する。
#### ④Charles側で以下のダイアログが表示されるので Allow を選択する。
#### ⑤以下URLにアクセスし、プロファイルをインストールする。
http://www.charlesproxy.com/getssl

