---
# Python ABC

---
### Python: 优雅而健壮的编程语言

- 高级

- 易学易读易维护

- 兼顾解释性和编译性的优点

- 面向对象

- 一些函数化编程的结构

- 高效快速，扩展库众多
---

- 动态语言

```python
>>> a = 1
>>> a = 'asdf'
```

- 强类型语言

```python
>>> a = '1'
>>> a + 2
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: cannot concatenate 'str' and 'int' objects
```

- 一切皆对象
  - 变量名只是一个名字，它指向一个对象
  - 赋值操作其实是绑定操作

```python
>>> (1).__class__
int
```

---



- python

- ipython

- help()

- docstring

```python
>>> help(list)

Help on class list in module __builtin__:

class list(object)
 |  list() -> new empty list
 |  list(iterable) -> new list initialized from iterable's items
 |
 |  Methods defined here:
 |
 |  __add__(...)
 |      x.__add__(y) <==> x+y
 |
 |  __contains__(...)
 |      x.__contains__(y) <==> y in x
 |
```
---

# Data Structures
---
## 数值

- int: `100` , `0x3e`

- long
    - 并不是C或者其他编译类型语言的长整型

```python
>>> import sys

>>> sys.maxint
>>> 9223372036854775807

>>> sys.maxint+1
>>> 9223372036854775808L

>>> 999999 ** 9
>>> 999991000035999916000125999874000083999964000008999999L
```

- float: `1.1`

- complex: `(9+3j)`
---

## 数值运算

- 除法

```python
>>> 5 / 2
2
>>> 5.0 / 2
2.5

>>> from __future__ import division
>>> 5 / 2
2.5
>>> 5 // 2
2
```

- 其他运算
---

## String

- 字符串是不可变的

```python
>>> s = 'python'
>>> s[0]
'p'
>>> s[0] = 'c' # TypeError
```


- 字符串的切片和成员操作

```python
>>> s = 'hello douban'
>>> s[1:5]
'ello'
>>> s[:5]
'hello'
>>> s[-6:]
'douban'

>>> 'dou' in s
True
>>> 'yah' in s
False
```
---

## String

- 字符串的连接与格式化

```python
>>> print '哈' * 5
哈哈哈哈哈

>>> '<span class="' + 'red' + '">' + 'button' + '</span>'
'<span class="red">button</span>'

>>> '<span class="%s">%s</span>' % ('red', 'button')
'<span class="red">button</span>'

>>> '{2}-{0}-{1}'.format('1', '4', '2013')
'2013-1-4'

>>> '{}:{}:{day}'.format(2009, 4, day='Sunday') # python 2.7
'2009:4:Sunday'

>>> coord = (3, 5)
>>> 'X: {0[0]};  Y: {0[1]}'.format(coord)
'X: 3;  Y: 5'

>>> coord = {'latitude': '37.24N', 'longitude': '-115.81W'}
>>> 'Target: {latitude}, {longitude}'.format(**coord)
'Target: 37.24N, -115.81W'
```
---

## String

- 字符串的连接与格式化

```python
# 不好:

s = ''
for i in seq:
    s += chr(i)

# 好:

''.join(chr(i) for i in seq)
```
---

## String

- str:

 - `'douban.com'`
 - `'\xe8\xb1\x86\xe7\x93\xa3'`

- unicode

 - `u'\u8c46\u74e3'`

- 转换

```python
>>> '豆瓣'
'\xe8\xb1\x86\xe7\x93\xa3'

>>> '豆瓣'.decode('utf8')
u'\u8c46\u74e3'

>>> u'\u8c46\u74e3'.encode('utf8')
'\xe8\xb1\x86\xe7\x93\xa3'
```
---


## 字符串的方法

### find, index, rfind, rindex, count
### startswith, endswith, isalpha, isdigit, isalnum, islower, isupper, isspace
### encode, decode, lower, upper, strip, lstrip, rstrip, replace
### split, rsplit, splitlines
### join

---

## 容器
### tuple: `(1000001, 'ahbei')` , `(1,)`
### list: `[1, 2, 3, 4, 5]`
### dict: `{'CEO': 'ahbei', 'Team Members': ['brant', 'hongqn', ...]}`
### set: `set([1, 2, 3])`
---

## list
- 切片
- `append` , `insert` , `pop`, `remove`, `reverse` , `sort`
- `index` , `count` (没有find)
- 使用 `list` 模拟栈操作

```python
>>> stack = [3, 4, 5]
>>> stack.append(6)
>>> stack.append(7)
>>> stack
[3, 4, 5, 6, 7]
>>> stack.pop()
7
```

- 使用`list.insert`模拟队列不如 `collections.deque`

```python
>>> from collections import deque
>>> queue = deque(["Eric", "John", "Michael"])
>>> queue.append("Terry") # Terry arrives
>>> queue.popleft() # The first to arrive now leaves
'Eric'
```
---
## list

- 改变一个可变对象的方法，通常没有返回值

```python
>>> li = ['n', 'b', 'a']
>>> li.sort()
>>> li.reverse()
>>>

# 与不可变对象比较:
>>> 'This is it.\n'.strip().upper()
'THIS IS IT.'

# 如果想要返回:
>>> sorted(li)
['a', 'b', 'n']
```
---
## FP tools for list

### filter

```python
>>> def f(x): return x % 2 != 0 and x % 3 != 0
>>> filter(f, range(2, 25))
[5, 7, 11, 13, 17, 19, 23]
```

### map

```python
>>> seq = range(8)
>>> def add(x, y): return x+y
>>> map(add, seq, seq)
[0, 2, 4, 6, 8, 10, 12, 14]
```
---
## 列表解析
### A.

```python
>>> squares = []
>>> for x in range(10):
...     squares.append(x ** 2)
>>> squares
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

### B.

```python
>>> squares = map(lambda x: x ** 2, range(10))
```

### C. (list Comprehension)

```python
>>> squares = [x ** 2 for x in range(10)]
```

---
## 列表解析: 多变量及过滤条件
### exam A: flatten a list

```python
>>> vec = [[1,2,3], [4,5,6], [7,8,9]]
>>> [num for elem in vec for num in elem]
[1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### exam B:

```python
>>> combs = []
>>> for x in [1,2,3]:
...     for y in [3,1,4]:
...         if x != y:
...             combs.append((x, y))
>>> combs
[(1, 3), (1, 4), (2, 3), (2, 1), (2, 4), (3, 1), (3, 4)]

# 可以这样写:
>>> [(x, y) for x in [1,2,3] for y in [3,1,4] if x != y]
```
---
### dict

```python
>>> dict([('sape', 4139), ('guido', 4127), ('jack', 4098)])
>>> dict(sape=4139, guido=4127, jack=4098)
{'sape': 4139, 'jack': 4098, 'guido': 4127}

# Dict Comprehensions
>>> {x: x ** 2 for x in (2, 4, 6)}
{2: 4, 4: 16, 6: 36}
```

- set: `d['name'] = 'Jim'`, `update`, `setdefault`
- delete: `del d['CEO']`, `pop`, `popitem`, `clear`
- get: `get`, `has_key` (deprecated), `keys`, `values`, `items`
- iter: `iterkeys`, `itervalues`, `iteritems`
- `copy`, `deepcopy`

```python
>>> Kid = {'h': '165', 'like': {'laptop': 'mac', 'book': []}}
>>> Kim = Kid.copy()
>>> Kim['like']['book'].append('LOTR')
>>> Kid['like']
{'laptop': 'mac', 'book': ['LOTR']}
```
---
## set

### set的修改:

`add`, `discard`, `remove`, `clear`, `copy`, `update`
### set的运算:

`union`(|), `difference`(-), `intersection`(*), `symmetric_difference`(^)
### 子集的判断:

`issubset`, `issuperset`, `&gt;`, `&lt;`
---
## tuple
- 元组是不可变类型

```python
# 不可赋值
>>> t = (1, 2)
>>> t[0] += 1
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: 'tuple' object does not support item assignment

# 可做dict的key
>>> d = {}
>>> d[['a']] = 1
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
TypeError: unhashable type: 'list'
>>> d[(1,2)] = 1
```

- mutable: list, dict, set, 类实例
- immutable: 数值类型, 字符串, tuple

---
## tuple

- 某种程度的可变

```python
>>> d = (1, ['A', 'B'])
>>> d[1].append('C')
>>> d
(1, ['A', 'B', 'C'])
```

- 单元素元组

```python
>>> type((1))
<type 'int'>
>>> type((1,))
<type 'tuple'>

>>> word = 'hello',
>>> len(word)
1
>>> word
('hello',)
```
---
## tuple

- Unpacking

```python
>>> result, = (1024,)
>>> result
1024

>>> a, b = b, a

# 注意，其他iterable也是可以unpack的
>>> a, b = range(2)
>>> a, b = xrange(2)
>>> a, b = (i for i in range(2))
>>> a, b = {"a":1, "b":2}
>>> a, b = {"a":1, "b":2}.iteritems()
```
---
## collections

Specialized container datatypes, providing
alternatives to Python’s general purpose built-in containers,
`dict`, `list`, `set`, and `tuple`.

### Counter

```python
>>> c = Counter(a=4, b=2, c=0, d=-2)
>>> d = Counter(a=1, b=2, c=3, d=4)
>>> list(c.elements())
['a', 'a', 'a', 'a', 'b', 'b']
>>> c.subtract(d)
>>> c
Counter({'a': 3, 'b': 0, 'c': -3, 'd': -6})

# An example:
>>> words = re.findall(r'\w+', open('hamlet.txt').read().lower())
>>> Counter(words).most_common(10)
[('the', 1143), ('and', 966), ('to', 762), ('of', 669), ('i', 631),
 ('you', 554),  ('a', 546), ('my', 514), ('hamlet', 471), ('in', 451)]
 ```
---
## collections
- OrderedDict

```python
>>> d = OrderedDict([('first', 1),
...                  ('second', 2),
...                  ('third', 3)])
>>> d.items()
[('first', 1), ('second', 2), ('third', 3)]
```

- deque
- defaultdict
- namedtuple

---

# 控制流
---
## 分支
- if...elif...else
- 悬挂问题

C:

```c
if (x > 0)
    if (y > 0)
        printf('both available!\n');
else
    printf('x not available!\n');
```

python:


```python
if x > 0:
    if y > 0:
        print 'both available!'
else:
    print 'x not available!'
```

---
## 分支

- `if(not)`通过计算bool()来判断，因此可以直接利用对象的bool()值


```python
toys = []
# if len(toys) == 0: 或者 if toys != [] 不好
if not toys:
    print "boring..."
```

- 三元操作 `x if condition else y`

```python
answer = 'yeah' if toys else 'no'
```

---
## 循环
- `while`
- `for i in ...`
- `break`, `continue`, `pass`, ...
- while和for都可以有else

```python
def find_cat(cat, boxes):
    for box in boxes:
        if box.isempty():
            continue
        elif cat in box:
            print "The cat is in", box
            break
    else:
        print "We have lost the cat."
```
---
## 循环
- Example A

```python
# 不好
for i in range(len(seq)):
    foo(seq[i], i)
# 好:
for i, item in enumerate(seq):
    foo(item, i)
```

- Example B

```python
# 不好:
for i in xrange(len(seq1)):
    foo(seq1[i], seq2[i])
# 好:
for i, j in zip(seq1, seq2):
    foo(i, j)

for i, j in itertools.izip(seq1, seq2):
    foo(i, j)
```

## 函数
- Example A

```python
def func():
    pass
    
```