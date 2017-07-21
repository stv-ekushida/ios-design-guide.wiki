# fork関連

## forkしてきたリポジトリをCloneする
```
git clone <forkしてきた自分のリポジトリ名>
```
## オリジナルリポジトリ(upstream)を設定する
```
git remote add upstream <オリジナルのリポジトリ名>
```

## オリジナル(upstream)の変更を取り込む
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