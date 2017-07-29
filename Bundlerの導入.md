## ①インストール

```
sudo gem install bundler -n /usr/local/bin cocoapods
```

## ②設定

### 初期化

```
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