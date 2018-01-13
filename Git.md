
# GitHub への push

### 前提

GitHub に鍵を登録しておく必要がある。

```
# リモートの指定
$ git remote add origin git@github.com:ao-log/tech-memo.git

# リモートが空でない場合は、pull しておく
$ git pull origin master

# push
$ git push -u origin master
```

ブランチも切り替わる
$ git checkout -b "modify-README"

ブランチを作成するだけ
$ git checkout "modify-README"

# branch

```
// branch の一覧
$ git branch

// branch 切り替え
$ git checkout master

// マージ
$ git merge [ブランチ名]

// branch の削除
$ git branch -d [ブランチ名]
```





