### クラスの使い方

以下のクラスを題材に基本的な使い方をおさえていく。[Pythonチュートリアル](https://docs.python.jp/3/tutorial/classes.html#class-objects)の例を参考にしつつ。

なお、**属性**という言葉は、ドットに続く名前全てに対して使う。

```python
class MyClass:
    """A simple example class"""
    value = "sample value"

    def function(self):
        return 'hello world'
```

```python
# インスタンス化。
>>> x = MyClass()

# 属性の値を確認。属性用にセッター、ゲッターを使わず、パブリックな属性とした方が属性を直感的に扱える。
>>> print(x.value)
sample value

# 例えば、属性の更新はセッターを介さずにこうするだけで良い。
>>> x.value = "update"
>>> print(x.value)
update

# 属性を追加することもできる。
>>> x.add_value = "add"
print(x.add_value)

# 属性の情報は __dict__ に保存されている。
>>> print(x.__dict__)
{'value': 'update', 'add_value': 'add'}

# 関数の呼び出し。
>>> print(x.function())
hello world

# この呼び出し方も等価。
>>>print(MyClass.function(x))
hello world

# docstring は __doc__ に格納されている。
>>> print(x.__doc__)
A simple example class
```

### property

```python
class PositiveValue:
    def __init__(self, value):
        self.value = value
        
    @property
    def value(self):
        return self._value
    
    @value.setter
    def value(self, value):
        if value <= 0:
            raise ValueError
        self._value = value
```

```python
# インスタンス作成。ただし、-1 なので ValueError を送出
>>> a = PositiveValue(-1)
ValueError                                Traceback (most recent call last)

# インスタンス作成。
a = PositiveValue(10)

# 負の数値を代入すると、ValueError を送出。
a.value = -10
```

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
