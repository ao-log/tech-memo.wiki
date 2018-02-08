# virtualenv の導入

### 下記方法の利点

* pyenv が不要
* 大元の Python 環境を汚さず、早速 virtualenv に切り出していること。

```
$ brew install python3

$ pip3 install virtualenv

$ virtualenv --python=/usr/local/bin/python3 --no-site-packages vpy3.6.4
```

# 参考

[Qiita:MacにPython3をインストールし環境構築【決定版】](https://qiita.com/7110/items/1aa5968022373e99ae28)
