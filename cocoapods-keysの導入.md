# cocoapods-keys
## ①インストール

```
sudo gem install cocoapods-keys
```
## ②設定
### 1).env ファイルを作成する

```:.env
Secretkey="secretValue"
PrivateKey="privateValue"
```
### 2) Podfileファイルを作成する

```
plugin 'cocoapods-keys', {
  :project => "プロジェクト名",
  :keys => [
    "Secretkey",
    "PrivateKey"
]}
```

### 3) pod installする