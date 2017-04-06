# ①インストール

```
sudo gem install bundler
```

# ②設定

## 初期化

```
cd  <プロジェクト名>.codeproj
bundle init
```

## Gemfileの編集

```
source "https://rubygems.org"
gem 'cocoapods', '0.39.0'
```

## CocoaPods のインストール

```
bundle install --path vendor/bundle
```

## Pod Update
```
bundle exec pod update
```