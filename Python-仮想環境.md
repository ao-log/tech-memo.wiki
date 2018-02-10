基本原則として、システムにデフォルトでインストールされている Python にはパッケージ追加などの変更作業はしないようにする。仮想環境などに切り出してそちらに追加するようにする。理由は、システムが使用している Python に悪影響を与えることを避けるため。



# Python3.6 の venv を使用する方法

venv はバージョン 3.3 で追加された機能。3.3, 3.4 では pyvenv が推奨だったが 3.6 では非推奨となっている。3.5 からは venv が推奨。
こんな感じでバージョンによって事情が違うので、正確な情報を得る場合には、[公式ドキュメント](https://docs.python.org/ja/3.6/library/venv.html#module-venv) を見た方が良いです。

### 出来ること

* 仮想環境ごとに pip パッケージの管理を切り出せる

### 出来ないこと

* Python 自体のバージョン切り替え

### 使い方

```
// 環境名
$ python3 -m venv [仮想環境名]

// 環境の有効化
$ source [仮想環境名]/bin/activate
([仮想環境名]) $ python --version
Python 3.6.4

// 環境の無効化
([仮想環境名]) $ deactivate
```

# virtualenv を使用する方法

### 出来ること

* Python のバージョンを指定できる（既にインストールされているもののみ）
* 仮想環境ごとに pip パッケージの管理を切り出せる

### 使い方

```
// virtualenv をインストールする。
$ pip3 install virtualenv

// Python バージョンを指定して仮想環境を作る場合は --python で指定する。 最後の python2.7.14 は仮想環境名。任意の名前で良い。
$ virtualenv --python=/usr/local/bin/python2.7 python2.7.14
```


# Anaconda を利用する方法

インストール方法は [公式ドキュメント](https://docs.anaconda.com/anaconda/)参照のこと。
インストーラをダウンロードし、インストーラの指示に従うだけで入るはず。

### メリット

* データサイエンス系のパッケージや JupyterLab など便利なツール群が初めから入っている。
* conda コマンドで仮想環境を柔軟に作成できる。Python バージョンの指定も可能。

### デメリット

* Python だけでなく、Anaconda が内蔵している多数のコマンドへのパスが通ってしまう。


# macOS 上の Python 管理

### Python3 インストール

```
$ brew install python3
```


# 参考

[Python標準ライブラリ: venv](https://docs.python.org/ja/3.6/library/venv.html#module-venv)

[Pythonチュートリアル: 12. 仮想環境とパッケージ](https://docs.python.org/ja/3.6/tutorial/venv.html)

[Anaconda: Installation](https://docs.anaconda.com/anaconda/install/)

[Pythonの環境構築を自分なりに整理してみる](https://medium.com/@chezou/python%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%82%92%E8%87%AA%E5%88%86%E3%81%AA%E3%82%8A%E3%81%AB%E6%95%B4%E7%90%86%E3%81%97%E3%81%A6%E3%81%BF%E3%82%8B-dc8d8f2fe989)

[pyenvが必要かどうかフローチャート](https://qiita.com/shibukawa/items/0daab479a2fd2cb8a0e7)

