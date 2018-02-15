

### classmethod, staticmethod

##### インスタンスメソッド

インスタンス化して初めて使えるメソッド

##### クラスメソッド

インスタンス化せずに使えるメソッド

```python
class Cat:
    @classmethod
    def meow(cls):
        print('nyaan')
```

```python
>>> Cat.meow()
nyaan
```

### __call__

```python
class Counter(object):
    def __init__(self):
        self.counter = 0

    def __call__(self):
        self.counter += 1
        return 0

c = Counter()
for i in range(5):
    c()

print(c.counter)
```


# 参考

[Python言語リファレンス:データモデル](https://docs.python.jp/3/reference/datamodel.html#special-method-names)

[Python言語リファレンス:関数定義](https://docs.python.jp/3/reference/compound_stmts.html#function-definitions)

[Python標準ライブラリ:組み込み関数](https://docs.python.jp/3/library/functions.html)

[Dive Into Python 3 日本語版](http://diveintopython3-ja.rdy.jp/special-method-names.html)
