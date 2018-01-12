# fork関連

## 本家に追従する
git remote add upstream	 <オリジナルリポジトリ>

## forkしてきたリポジトリをCloneする
```
git clone <forkしてきた自分のリポジトリ名>
```
## オリジナルリポジトリを設定する
慣習的にupstreamとつけることが多い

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


## リモートのブランチをローカルにもってくる
```
git checkout -b <ブランチ名> origin/<ブランチ名>
```

メモ
git remote add mochizuki https://ghe.misosiru.io/daiki-mochizuki/rbd-iOS.git
//リモートリポジトリを確認する
git remote -v

//リポジトリを取得する
git fetch mochizuki

//Checkout
git checkout mochizuki/feature/AIRRB-11444

git branch -a

git checkout -b feature/AIRRB-9739_tap_blank_area

//バックマージ
git merge release/20171127


## 過去のタグを引っ張ってくる

git checkout -b 1.6.0 refs/tags/v1.6.0


##PRレビューが終了したら、 rebase -i でコミットを1つにまとめてから merge をするか GitHubの Squash and merge で merge をしてください。
git fetch -p upstream
git rebase -i upstream/develop
git push -f origin feature/[IssueKey]

## 空コミット
git commit --allow-empty -m “コメント”

## git diff ファイル名を表示
git diff ブランチ名  —name-only