# Python 基础知识点（前端开发者视角）

## 目录
1. [与 JavaScript 对比](#与-javascript-对比)
2. [基础语法](#基础语法)
3. [数据结构](#数据结构)
4. [函数与面向对象](#函数与面向对象)
5. [常用模块](#常用模块)
6. [异步编程](#异步编程)
7. [常见面试题](#常见面试题)

---

## 与 JavaScript 对比

### 核心差异

| 特性 | Python | JavaScript |
|------|--------|------------|
| 类型系统 | 动态强类型 | 动态弱类型 |
| 变量声明 | 无需声明关键字 | let/const/var |
| 代码块 | 缩进 | 大括号 {} |
| 分号 | 不需要 | 可选 |
| this | 无（用 self 约定） | 有，绑定规则复杂 |
| 异步 | asyncio/await | Promise/async-await |
| 包管理 | pip + requirements.txt | npm + package.json |
| 运行环境 | 解释器 | 浏览器/Node.js |

### 类型系统对比

```python
# Python - 强类型
"1" + 1  # TypeError: can only concatenate str to str
int("1") + 1  # 2 - 需要显式转换
```

```javascript
// JavaScript - 弱类型
"1" + 1  // "11" - 隐式转换
Number("1") + 1  // 2
```

---

## 基础语法

### 变量与基本类型

```python
# 变量赋值
name = "Alice"        # 字符串
age = 25              # 整数
height = 1.68         # 浮点数
is_student = True     # 布尔值（首字母大写）
nothing = None        # 空值

# 类型检查
type(name)  # <class 'str'>
isinstance(age, int)  # True

# 多变量赋值
a, b, c = 1, 2, 3
x = y = z = 0

# 交换变量
a, b = b, a
```

### 字符串

```python
# 字符串定义
s1 = 'hello'
s2 = "world"
s3 = '''多行
字符串'''

# 字符串操作
s = "Hello, World!"
s.lower()           # "hello, world!"
s.upper()           # "HELLO, WORLD!"
s.split(", ")       # ["Hello", "World!"]
"-".join(["a", "b"])  # "a-b"
s.replace("World", "Python")  # "Hello, Python!"
s.startswith("Hello")  # True
s.endswith("!")       # True

# 格式化
name = "Alice"
age = 25
# f-string (推荐，Python 3.6+)
f"My name is {name}, age {age}"
# format 方法
"My name is {}, age {}".format(name, age)
# 老式格式化
"My name is %s, age %d" % (name, age)

# 字符串切片
s = "Hello"
s[0]      # "H"
s[-1]     # "o"
s[1:4]    # "ell"
s[::2]    # "Hlo" - 步长
s[::-1]   # "olleH" - 反转
```

### 条件与循环

```python
# 条件语句
score = 85
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C")

# 三元表达式
result = "pass" if score >= 60 else "fail"

# for 循环
for i in range(5):      # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 10, 2):  # 1, 3, 5, 7, 9
    print(i)

fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(fruit)

# 带索引遍历
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# while 循环
count = 0
while count < 5:
    print(count)
    count += 1

# 列表推导式
squares = [x**2 for x in range(10)]
evens = [x for x in range(10) if x % 2 == 0]

# 字典推导式
word_lengths = {word: len(word) for word in fruits}
```

---

## 数据结构

### 列表 (List) - 类似 JavaScript Array

```python
# 创建列表
lst = [1, 2, 3, 4, 5]
empty = []
from_list = list(range(5))

# 访问元素
lst[0]     # 1
lst[-1]    # 5 - 最后一个元素
lst[1:3]   # [2, 3] - 切片

# 修改
lst[0] = 10
lst.append(6)           # 末尾添加
lst.insert(0, 0)        # 指定位置插入
lst.extend([7, 8])      # 扩展
lst.remove(3)           # 删除值为 3 的元素
lst.pop()               # 删除并返回最后一个
lst.pop(0)              # 删除并返回指定索引

# 查找
lst.index(2)            # 返回索引
2 in lst                # True

# 排序
lst.sort()              # 原地排序
lst.sort(reverse=True)  # 降序
sorted_lst = sorted(lst)  # 返回新列表

# 其他操作
len(lst)                # 长度
lst.count(2)            # 计数
lst.reverse()           # 反转
lst.copy()              # 浅拷贝
```

### 元组 (Tuple) - 不可变列表

```python
# 创建
t = (1, 2, 3)
single = (1,)           # 单元素元组需要逗号
empty = ()

# 解构
a, b, c = t
first, *rest = (1, 2, 3, 4)  # first=1, rest=[2,3,4]

# 不可变
# t[0] = 10  # TypeError

# 用途：函数返回多值、字典键、不可变数据
def get_point():
    return (10, 20)

x, y = get_point()
```

### 字典 (Dict) - 类似 JavaScript Object

```python
# 创建
person = {
    "name": "Alice",
    "age": 25,
    "city": "Beijing"
}
empty = {}
from_pairs = dict([("a", 1), ("b", 2)])

# 访问
person["name"]           # "Alice"
person.get("name")       # "Alice"
person.get("job", "N/A") # "N/A" - 默认值

# 修改
person["age"] = 26
person["job"] = "Engineer"  # 添加新键
person.update({"age": 27, "hobby": "reading"})

# 删除
del person["city"]
age = person.pop("age")  # 删除并返回
person.clear()           # 清空

# 遍历
for key in person:
    print(key)

for key, value in person.items():
    print(f"{key}: {value}")

for value in person.values():
    print(value)

# 其他操作
person.keys()            # dict_keys(['name', 'age'])
person.values()          # dict_values(['Alice', 25])
"name" in person         # True
```

### 集合 (Set) - 无序不重复

```python
# 创建
s = {1, 2, 3}
empty = set()            # 注意：{} 是空字典！
from_list = set([1, 2, 2, 3])  # {1, 2, 3}

# 操作
s.add(4)                 # 添加
s.remove(1)              # 删除（不存在会报错）
s.discard(1)             # 删除（不存在不报错）

# 集合运算
a = {1, 2, 3}
b = {2, 3, 4}
a | b                    # 并集 {1, 2, 3, 4}
a & b                    # 交集 {2, 3}
a - b                    # 差集 {1}
a ^ b                    # 对称差 {1, 4}

# 去重
lst = [1, 1, 2, 2, 3]
unique = list(set(lst))  # [1, 2, 3]
```

---

## 函数与面向对象

### 函数

```python
# 定义函数
def greet(name):
    return f"Hello, {name}!"

# 默认参数
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

# 关键字参数
greet(name="Alice", greeting="Hi")

# *args 和 **kwargs
def func(*args, **kwargs):
    print(args)    # 位置参数元组
    print(kwargs)  # 关键字参数字典

func(1, 2, 3, a=4, b=5)
# args = (1, 2, 3)
# kwargs = {'a': 4, 'b': 5}

# 多返回值
def min_max(lst):
    return min(lst), max(lst)

minimum, maximum = min_max([1, 2, 3, 4])

# Lambda 表达式
square = lambda x: x ** 2
add = lambda a, b: a + b

# 高阶函数
numbers = [1, 2, 3, 4, 5]
squares = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))

# 装饰器
def timer(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        print(f"Time: {time.time() - start}")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)

# 等价于 slow_function = timer(slow_function)
```

### 类与对象

```python
# 定义类
class Person:
    # 类属性
    species = "Human"

    # 初始化方法
    def __init__(self, name, age):
        # 实例属性
        self.name = name
        self.age = age

    # 实例方法
    def greet(self):
        return f"Hello, I'm {self.name}"

    # 类方法
    @classmethod
    def from_birth_year(cls, name, birth_year):
        return cls(name, 2024 - birth_year)

    # 静态方法
    @staticmethod
    def is_adult(age):
        return age >= 18

    # 属性 getter
    @property
    def info(self):
        return f"{self.name}, {self.age} years old"

# 继承
class Student(Person):
    def __init__(self, name, age, school):
        super().__init__(name, age)
        self.school = school

    def greet(self):
        return f"Hello, I'm {self.name} from {self.school}"

# 使用
p = Person("Alice", 25)
print(p.greet())           # "Hello, I'm Alice"
print(p.info)              # 属性访问方式
print(Person.species)      # 类属性

s = Student("Bob", 20, "MIT")
print(s.greet())           # "Hello, I'm Bob from MIT"

# 特殊方法（魔术方法）
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

v1 = Vector(1, 2)
v2 = Vector(3, 4)
v3 = v1 + v2  # Vector(4, 6)
```

---

## 常用模块

### 文件操作

```python
# 读取文件
with open("file.txt", "r") as f:
    content = f.read()        # 全部读取
    # 或逐行读取
    for line in f:
        print(line.strip())

# 写入文件
with open("file.txt", "w") as f:
    f.write("Hello, World!")

# 追加
with open("file.txt", "a") as f:
    f.write("\nNew line")

# JSON
import json

data = {"name": "Alice", "age": 25}

# 序列化
json_str = json.dumps(data)
with open("data.json", "w") as f:
    json.dump(data, f)

# 反序列化
data = json.loads(json_str)
with open("data.json", "r") as f:
    data = json.load(f)
```

### 常用内置模块

```python
# os - 操作系统接口
import os
os.getcwd()              # 当前目录
os.listdir(".")          # 列出目录
os.path.join("a", "b")   # 路径拼接
os.path.exists("file.txt")  # 文件是否存在

# datetime - 日期时间
from datetime import datetime, timedelta
now = datetime.now()
now.strftime("%Y-%m-%d %H:%M:%S")
tomorrow = now + timedelta(days=1)

# collections - 高级数据结构
from collections import Counter, defaultdict, deque

# Counter - 计数器
words = ["apple", "banana", "apple", "orange"]
counter = Counter(words)  # Counter({'apple': 2, 'banana': 1, 'orange': 1})

# defaultdict - 默认值字典
d = defaultdict(list)
d["fruits"].append("apple")  # 不需要检查 key 是否存在

# deque - 双端队列
q = deque([1, 2, 3])
q.appendleft(0)
q.pop()

# itertools - 迭代工具
from itertools import chain, combinations

list(chain([1, 2], [3, 4]))  # [1, 2, 3, 4]
list(combinations([1, 2, 3], 2))  # [(1,2), (1,3), (2,3)]

# functools - 函数工具
from functools import reduce, lru_cache

reduce(lambda x, y: x + y, [1, 2, 3, 4])  # 10

@lru_cache(maxsize=128)
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
```

---

## 异步编程

### async/await

```python
import asyncio

# 定义异步函数
async def fetch_data(url):
    print(f"Fetching {url}")
    await asyncio.sleep(1)  # 模拟 IO
    return f"Data from {url}"

# 并发执行
async def main():
    # 方式1: gather
    results = await asyncio.gather(
        fetch_data("url1"),
        fetch_data("url2"),
        fetch_data("url3")
    )

    # 方式2: create_task
    task1 = asyncio.create_task(fetch_data("url1"))
    task2 = asyncio.create_task(fetch_data("url2"))
    result1 = await task1
    result2 = await task2

# 运行
asyncio.run(main())
```

### aiohttp - 异步 HTTP 客户端

```python
import aiohttp
import asyncio

async def fetch(session, url):
    async with session.get(url) as response:
        return await response.text()

async def main():
    async with aiohttp.ClientSession() as session:
        html = await fetch(session, "https://example.com")
        print(html)

asyncio.run(main())
```

---

## 常见面试题

### 1. Python 的可变和不可变类型？

**不可变：** int, float, str, tuple
**可变：** list, dict, set

```python
# 不可变 - 修改会创建新对象
a = 1
b = a
a = 2
print(b)  # 1

# 可变 - 修改影响所有引用
lst1 = [1, 2, 3]
lst2 = lst1
lst1.append(4)
print(lst2)  # [1, 2, 3, 4]

# 浅拷贝 vs 深拷贝
import copy
lst = [[1, 2], [3, 4]]
shallow = copy.copy(lst)       # 浅拷贝
deep = copy.deepcopy(lst)      # 深拷贝
lst[0][0] = 'x'
# shallow[0] = ['x', 2]
# deep[0] = [1, 2]
```

### 2. `__init__` 和 `__new__` 的区别？

- `__new__`: 创建对象实例（构造方法）
- `__init__`: 初始化对象实例

```python
class Singleton:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

# 单例模式
s1 = Singleton()
s2 = Singleton()
print(s1 is s2)  # True
```

### 3. 列表推导式 vs 生成器表达式？

```python
# 列表推导式 - 一次性生成所有元素
squares = [x**2 for x in range(1000000)]  # 占用大量内存

# 生成器表达式 - 懒加载，节省内存
squares_gen = (x**2 for x in range(1000000))  # 几乎不占内存

# 迭代时才计算
for square in squares_gen:
    print(square)
```

### 4. Python 的垃圾回收机制？

1. **引用计数** - 主要机制，引用为0时回收
2. **标记清除** - 解决循环引用
3. **分代回收** - 提高效率

```python
import gc

# 手动触发
gc.collect()

# 查看引用计数
import sys
a = []
sys.getrefcount(a)  # 2 (a本身 + getrefcount的参数)
```

### 5. 装饰器的作用？

- 不修改原函数代码的情况下，扩展函数功能
- 常用于日志、计时、权限校验、缓存等

```python
def log(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@log
def add(a, b):
    return a + b

# 带参数的装饰器
def repeat(n):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(n):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}")
```

### 6. `*args` 和 `**kwargs` 的作用？

```python
def func(*args, **kwargs):
    print(args)    # 位置参数，打包成元组
    print(kwargs)  # 关键字参数，打包成字典

func(1, 2, 3, a=4, b=5)
# args = (1, 2, 3)
# kwargs = {'a': 4, 'b': 5}

# 解包
lst = [1, 2, 3]
d = {'a': 4, 'b': 5}
func(*lst, **d)  # 等同于 func(1, 2, 3, a=4, b=5)
```

### 7. 深拷贝和浅拷贝的区别？

```python
import copy

lst = [[1, 2], [3, 4]]

# 浅拷贝 - 只拷贝第一层
shallow = copy.copy(lst)
shallow[0] = [5, 6]    # 不影响原列表
shallow[0][0] = 'x'    # 修改前会影响原列表

# 深拷贝 - 递归拷贝所有层
deep = copy.deepcopy(lst)
deep[0][0] = 'x'       # 不影响原列表
```

### 8. Python 的 GIL 是什么？

**GIL (Global Interpreter Lock)** - 全局解释器锁，确保同一时刻只有一个线程执行 Python 字节码。

**影响：**
- CPU 密集型任务：多线程无法利用多核
- IO 密集型任务：影响不大，IO 期间会释放 GIL

**解决方案：**
- 使用多进程 (multiprocessing)
- 使用协程 (asyncio)
- 使用 C 扩展

```python
from multiprocessing import Pool

def cpu_intensive(n):
    return sum(i * i for i in range(n))

if __name__ == '__main__':
    with Pool(4) as p:
        results = p.map(cpu_intensive, [10**6] * 4)
```

### 9. Python 如何实现单例模式？

```python
# 方式1: 模块级别（推荐）
# singleton.py
class Singleton:
    pass
instance = Singleton()

# 使用
from singleton import instance

# 方式2: 装饰器
def singleton(cls):
    instances = {}
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance

@singleton
class Database:
    pass

# 方式3: __new__ 方法
class Singleton:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
```

### 10. 迭代器和生成器的区别？

```python
# 迭代器 - 实现 __iter__ 和 __next__
class Counter:
    def __init__(self, n):
        self.n = n
        self.i = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.i < self.n:
            self.i += 1
            return self.i
        raise StopIteration

# 生成器 - 使用 yield
def counter(n):
    i = 0
    while i < n:
        i += 1
        yield i

# 生成器更简洁，自动实现迭代器协议
```

---

## 快速对比表

| 操作 | JavaScript | Python |
|------|------------|--------|
| 变量声明 | let/const/var | 直接赋值 |
| 打印 | console.log() | print() |
| 字符串格式化 | `${var}` | f"{var}" |
| 数组/列表 | [1, 2, 3] | [1, 2, 3] |
| 对象/字典 | {key: val} | {"key": val} 或 {key: val} |
| 函数 | function/=> | def |
| 类 | class | class |
| 异步 | async/await | async/await |
| 模块导入 | import/export | import/from import |
| 空值 | null/undefined | None |
| 布尔 | true/false | True/False |
