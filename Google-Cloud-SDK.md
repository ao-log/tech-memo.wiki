清書したものはQiitaで公開。





# Cloud SDK のインストール

基本的には公式の手順を参照のこと。
https://cloud.google.com/sdk/docs/quickstarts?hl=ja

# 利用できるコンポーネント

公式ページに書いてある通りなのですが、次のツールがデフォルトで用意されています。
* gcloud
* bq
* gsutil

[公式：Google Cloud SDK](https://cloud.google.com/sdk/docs/overview?hl=ja)

現在のコンポーネントインストール状況を確認するには、次のコマンドを実行します。
```$ gcloud components list```

例えば、kubectl をインストールするには、次のコマンドを実行します。
```$ gcloud components install kubectl```


# gcloud コマンド

https://cloud.google.com/sdk/gcloud/reference/

## gcloud 環境設定、認証周り

```
$ gcloud compute instances list --format=json
```

$ gcloud projects create プロジェクト名
$ gcloud config set project プロジェクト名


```
# アカウント、プロジェクト、リージョンなどの情報を表示
$ gcloud config list

# アクティブなアカウントの表示
$ gcloud auth list

# アクセストークンの表示
$ gcloud auth application-default print-access-token

# プロジェクト一覧の表示
$ gcloud projects list
```

## gcloud compute

インスタンス関連

```
# インスタンスの一覧
$ gcloud compute instances list

# インスタンスの起動
$ gcloud compute instances start インスタンス名

# インスタンスへの ssh
$ gcloud compute ssh インスタンス名

# インスタンスの停止
$ gcloud compute instances stop インスタンス名

# リージョンごとの利用状況
$ gcloud compute regions list
```

ネットワークに関連する設定の情報取得

```
# ファイアウォールルール
$ gcloud compute firewall-rules list

# サブネット一覧
$ gcloud compute networks subnets list
```

イメージ作成に関連する情報取得

```
# 利用可能なインスタンスの一覧
$ gcloud compute images list

# 利用可能なマシンタイプの一覧
$ gcloud compute machine-types list
```

