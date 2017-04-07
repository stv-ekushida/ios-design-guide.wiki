## ①インストール

```
sudo gem install bundler
```

## ②設定

### 初期化

```
cd  <プロジェクト名>.codeproj
bundle init
```

### Gemfileの編集

```
source "https://rubygems.org"
gem 'cocoapods', '0.39.0'
```

### CocoaPodsのインストール

```
bundle install --path vendor/bundle
```

### CocoaPodsの更新

```
bundle exec pod update
```