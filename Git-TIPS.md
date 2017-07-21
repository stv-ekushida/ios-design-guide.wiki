# fork関連

## forkしてきたリポジトリをCloneする
```
git clone <自分のリポジトリ名>
```
## オリジナルのリポジトリを設定する(upstream)
```
git remote add upstream <オリジナルのリポジトリ名>
```

## オリジナルの変更を取り込む
```
git fetch upstream
git merge upstreaem/develop  or git merge upstream/master
```

# その他

## PRを自分のローカルにもってくる
```
git fetch origin pull/<Isuue番号>/head:<ブランチ名>
```

## リモートのブランチをローカルにもってくる
```
git checkout -b <ブランチ名> origin/<ブランチ名>
```