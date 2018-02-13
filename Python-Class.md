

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

# 参考

[Python言語リファレンス:データモデル](https://docs.python.jp/3/reference/datamodel.html#special-method-names)

[Python言語リファレンス:関数定義](https://docs.python.jp/3/reference/compound_stmts.html#function-definitions)

[Python標準ライブラリ:組み込み関数](https://docs.python.jp/3/library/functions.html)