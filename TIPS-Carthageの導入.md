## ①インストール
```
brew install carthage
```

## ②ビルド
```
carthage update --platform iOS
```

## ③RunScriptの設定
/usr/local/bin/carthage copy-frameworks

## ④InputFile
$(SRCROOT)/Carthage/Build/iOS/<ライブラリ名>