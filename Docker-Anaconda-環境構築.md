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

```
anaconda_1  | [I 03:31:50.118 NotebookApp] The Jupyter Notebook is running at: http://0.0.0.0:8888/?token=xxxx
```

Docker Compose 環境なので、IP アドレスは下記の通りとなる。

http://192.168.99.100:8888?token=xxxx

## Python の実行

```
$ docker-compose run --rm anaconda python --version
Python 3.6.3 :: Anaconda, Inc.
```

## パッケージ追加時

```
$ docker-compose build
```
