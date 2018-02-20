# GitHub への push

### 前提

GitHub に鍵を登録しておく必要がある。

```
// リモートの指定
$ git remote add origin git@github.com:ao-log/tech-memo.git

// リモートが空でない場合は、pull しておく
$ git pull origin master

// push
$ git push -u origin master
```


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

# diff

```
// インデックスとの差分（まだ、git add していないもの）
$ git diff

// パスを付与するとそのパスのファイルのみが対象となる
$ git diff [PATH]

// 最新コミットと git add したものの差分
$ git diff --cached

// 最新コミットとの差分
$ git diff HEAD
```

##### 便利なオプション

|オプション|説明|
|---|---|
|--name-only|ファイル名のみ|

##### コミット間の差分

```
// 指定したコミットとの差分
$ git diff [COMMIT]

// 最新コミットと、その一つ前のコミット間の差分
$ git diff HEAD HEAD^

// 2 つのコミット間の差分
$ git diff [COMMIT1] [COMMIT2]
```

# .gitignore

指定したファイルが無視されない場合、既にインデックスに登録、コミットされている。
その場合は、次のコマンドで　　Git のワーキングツリーから除外する。

```
$ git rm --cached -r [PATH]
```

##### 参考

[git diff を徹底攻略！よく使う便利オプションまとめ、完全版。](http://www-creators.com/archives/755)


