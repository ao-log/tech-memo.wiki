## 環境構築の初回

```
$ docker search anaconda
NAME                                       DESCRIPTION                                     STARS               OFFICIAL            AUTOMATED
continuumio/anaconda                       Powerful and flexible python distribution       163                                     [OK]
continuumio/anaconda3                      Powerful and flexible python distribution       133                                     [OK]
rothnic/anaconda-notebook                                                                  13                                      [OK]
drunkar/anaconda-tensorflow-gpu            anaconda-tensorflow-gpu                         9                                       [OK]
born2data/anaconda                         IPython 3 Notebook and Terminal + Anaconda      5                                       [OK]
...
```

```
$ cat Dockerfile 
FROM continuumio/anaconda3
WORKDIR /work
CMD ["/bin/sh", "-c", "jupyter notebook --no-browser --port=8888 --ip=0.0.0.0 --allow-root"]
```

```
$ cat docker-compose.yml 
version: '3'
services:
    anaconda:
        build: .
        volumes:
            - ./work:/work/
        ports:
            - "8888:8888"
```

```
$ docker-compose up
```

初回起動時は、token でアクセスする必要あり。
起動時に画面に表示される。見逃した場合は、下記コマンドで確認できる。

```
$ docker-compose logs
```

Docker Compose 環境なので、IP アドレスは下記の通りとなる。もしくは画面上に token を入力。

http://192.168.99.100:8888?token=xxxx

## パッケージ管理

```
# export
$ docker-compose exec anaconda conda env export -n root > workspace/env.yaml

# yaml の内容に更新
$ docker-compose exec anaconda conda env update --file /workspace/env.yaml
```

## Python の実行

```
$ docker-compose exec anaconda python --version
Python 3.6.3 :: Anaconda, Inc.
```

## パッケージ追加時

```
// コンテナの停止
$ docker-compose stop anaconda

// コンテナ削除　　（イメージは削除されない)
$ docker-compose rm anaconda

// Dockerfile を編集
$ vi Dockerfile

// イメージのリビルド
$ docker-compose build

// 起動 (Jupyter notebook は再び token アクセスを求められる)
$ docker-compose up
```
