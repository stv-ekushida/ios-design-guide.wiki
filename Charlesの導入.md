# 環境構築
## インストール

①下記よりインストールする。<br>
https://www.charlesproxy.com/download/<br><br>

②MacをWi-Fiに接続する。<br>
③Charlesを起動し、ダイアログが表示されたら、「Grant Privileges」を選択する。<br>
④「Install」を選択する。<br>
⑤メニューから 「Proxy」 -> 「SSL Proxying Settings」を選択する。<br>
⑥「Add」を選択し、Hostに*と入力後、「OK」ボタンを押下する。<br>

## Macの設定
①メニュー -> 「Help」 -> 「SSL Proxying」 -> 「Install Charles Root Certificate」 より証明書をインストールする。<br>

## iPhoneの設定
①メニュー -> 「Help -> 「Local IP Address」を選択し、MacのIPアドレスを調べる。<br>
②iPhoneをMacと同じWi-Fiに接続する。<br>
③WifiのHTTPプロキシの設定にて、サーバにMacのIPアドレス、ポートに8888を入力する。<br>
④Charles側で以下のダイアログが表示されるので Allow を選択する。<br>
⑤以下URLにアクセスし、プロファイルをインストールする。<br>
http://www.charlesproxy.com/getssl