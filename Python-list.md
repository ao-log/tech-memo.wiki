### リストの長さ

```python
>>> s = 'supercalifragilisticexpialidocious'
>>> len(s)
34
```

### リストのコピー



```python
>>> a = ["a", "b", "c", "d", "e"]

# コピーされない（参照のみ渡している）
>>> b = a
# コピーされる
>>> c = a[:]

# リスト a の内容を更新。
>>> a[1] = "update"

# リスト a の内容になっている。
>>> print("b=%s" % b)
b=['a', 'update', 'c', 'd', 'e']
# こちらは更新されていない。
>>> print("c=%s" % c)
c=['a', 'b', 'c', 'd', 'e']
```

### range

リストではない。イテラブルなオブジェクト。

```
>>> print(range(5))
range(0, 5)

# リスト化するには、関数　list() を使う。
>>> print(list(range(5)))
[0, 1, 2, 3, 4]

# イテラブルなので、指定回数　 for 文を回す場合はリスト化しなくて良い。
>>> for i in range(5):
... print(i)
0
1
2
3
4
```

### リスト操作

```python
>>> fruits = ['orange', 'apple', 'pear', 'banana', 'kiwi', 'apple', 'banana']

# リストの末尾に追加
>>> fruits.append('grape')

# リストの末尾の要素を取り出し
>>> fruits.pop()

# ソート（破壊的）
>>> fruits.sort()
```

### キュー

```python
>>> from collections import deque

>>> queue = deque(["one", "two", "three"])

# 末尾に追加
>>> queue.append("four")

# 先頭の要素を取り出し
>>> queue.popleft()

# 末尾の要素を取り出し
>>> queue.pop()
```

### リスト内包表記

```
>>> squares = [x**2 for x in range(10)]
>>> print(squares)
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```


