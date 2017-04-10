## インストール
```
brew install swiftlint
```

## Run Scriptに下記を設定する

```
if which swiftlint >/dev/null; then
  swiftlint
else
  echo "SwiftLint does not exist, download from https://github.com/realm/SwiftLint"
fi
```

## ルールを設定する
.swiftlint.ymlにルールを設定する

