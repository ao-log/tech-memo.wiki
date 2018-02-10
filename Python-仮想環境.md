



a

a
# virtualenv の導入

### 下記方法の利点

* pyenv が不要
* 大元の Python 環境を汚さず、早速 virtualenv に切り出していること。

```
$ brew install python3

$ pip3 install virtualenv

$ virtualenv --python=/usr/local/bin/python3 --no-site-packages vpy3.6.4
```

# Python3 の venv を使用する方法

### 出来ること

* 仮想環境ごとに pip パッケージの管理を切り出せる

### 出来ないこと

* Python 自体のバージョン切り替え

```
# 環境名(ここでは、python3.6.4 とした)
$ python3 -m venv python3.6.4

# 環境の有効化
$ source python3.6.4/bin/activate
(python3.6.4) $ python --version
Python 3.6.4

// 環境の無効化
(python3.6.4) $ deactivate
```

# 参考

[Python標準ライブラリ - venv](https://docs.python.org/ja/3.6/library/venv.html#module-venv)

[Pythonチュートリアル - 12. 仮想環境とパッケージ](https://docs.python.org/ja/3.6/tutorial/venv.html)

[Qiita:MacにPython3をインストールし環境構築【決定版】](https://qiita.com/7110/items/1aa5968022373e99ae28)
