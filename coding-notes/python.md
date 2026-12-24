# Python语法知识笔记

> 本文系统整理 Python（基于 Python 3.10+）核心语法与工程实践知识，分为两大部分：第一部分系统讲解语言基础、内置数据结构、函数、面向对象、异常与文件/模块系统；第二部分深入讲解迭代器与生成器、装饰器、类型标注、常用标准库、虚拟环境依赖管理以及高频隐蔽坑。各章节均采用“核心知识讲解 + 代码样例”的方式编写，便于系统学习与查阅。

## 目录

- [第一部分：Python核心语法](#第一部分python核心语法)
  - [1. Python基础](#1-python基础)
  - [2. 内置数据结构](#2-内置数据结构)
  - [3. 函数](#3-函数)
  - [4. 面向对象编程](#4-面向对象编程)
  - [5. 异常、文件操作与模块系统](#5-异常文件操作与模块系统)
- [第二部分：Python进阶特性与工程实践](#第二部分python进阶特性与工程实践)
  - [6. 迭代器、生成器与装饰器](#6-迭代器生成器与装饰器)
  - [7. 类型标注（Type Hints）](#7-类型标注type-hints)
  - [8. 日常开发常用标准库](#8-日常开发常用标准库)
  - [9. 虚拟环境与项目依赖管理](#9-虚拟环境与项目依赖管理)
  - [10. 高频隐蔽坑与排障速查](#10-高频隐蔽坑与排障速查)

---

## 第一部分：Python核心语法

### 1. Python基础

#### 1.1 语言特性与代码规范

Python 是一门**解释型、动态强类型**的高级编程语言：

- **动态类型 vs 强类型**：
  - **动态**：变量不需要提前声明类型，同一个变量名可以在不同时刻绑定不同类型的值（类型属于对象本身，而非变量名）。
  - **强类型**：Python 不会随意做隐式跨类型转换——例如 `"10" + 5` 会直接抛出 `TypeError`，必须显式写 `int("10") + 5` 或 `"10" + str(5)`。
- **缩进即代码块**：Python 不用 `{}` 包裹代码块，而是强制使用一致的缩进（PEP 8 标准为 **4 个空格**，切勿混用 Tab 与空格）。
- **PEP 8 命名约定**：变量与函数用蛇形命名（`snake_case`），常量全大写（`MAX_RETRIES`），类名用大驼峰（`PascalCase`）。

```python
# 单行注释：计算矩形面积并格式化输出
def calc_area(width: float, height: float) -> float:
    """文档字符串（Docstring）：计算矩形面积。"""
    return width * height


MAX_LIMIT = 100
rect_area = calc_area(4.5, 2.0)
print(f"面积={rect_area}, 是否超限={rect_area > MAX_LIMIT}")
```

#### 1.2 变量、对象引用与基本数据类型

理解 Python 内存模型只需记住一句话：**一切皆对象，变量名只是贴在对象上的“引用标签”，而不是 C 语言里那块固定内存盒子**。执行 `b = a` 并不是拷贝数据，只是给同一个对象多贴了一张叫 `b` 的标签。

**常见基本数据类型与可变性：**

| 类型 | 示例 | 是否可变 | 核心特点 |
|---|---|---|---|
| `int` | `42`, `1_000_000` | 不可变 | **任意精度大整数**，永不溢出；下划线 `_` 可作视觉分隔符 |
| `float` | `3.14`, `1e-5` | 不可变 | IEEE 754 双精度浮点；精确金额计算应使用 `decimal.Decimal` |
| `bool` | `True`, `False` | 不可变 | `int` 的子类（`True == 1`, `False == 0`） |
| `str` | `"hello"`, `'py'` | 不可变 | Unicode 字符序列，任何“修改”都会生成新字符串对象 |
| `bytes` | `b"abc"` | 不可变 | 原始字节序列，用于网络协议与二进制文件读写 |
| `NoneType` | `None` | 不可变 | 全局唯一空值单例对象，表示“无值/缺失” |

**关键辨析：`==` 与 `is`**：

- `==` 比较两个对象的**值是否相等**（调用 `__eq__`）。
- `is` 比较两个变量是否指向**内存中的同一个对象**（即 `id(a) == id(b)`）。
- CPython 对小整数（`-5`~`256`）和部分短字符串做了驻留缓存，这会让 `a is b` 偶然为 `True` 而产生误导。**原则：除 `x is None` / `x is not None` 外，常规相等比较一律用 `==`。**

```python
# 1. 不可变对象重新赋值会绑定到新对象
x = 10
y = x
x = x + 1
print(f"x={x}, y={y}")  # x=11, y=10

# 2. == 比较值，is 比较对象身份（内存地址）
a = [1, 2, 3]
b = [1, 2, 3]
c = a
print(a == b, a is b, a is c)  # True False True

# 3. 判空规范写法
result = None
if result is None:
    print("当前无结果")
```

#### 1.3 字符串操作与格式化

字符串 `str` 是不可变的 Unicode 序列，支持正向（从 `0` 开始）与负向（`-1` 为最后一个字符）索引，以及极其强大的**切片语法 `s[start:stop:step]`**（**左闭右开**，越界切片不会报错而是自动截断）。

- **f-string（格式化字符串字面量，首选）**：`f"{expr:格式说明}"`，支持表达式求值、浮点精度（`.2f`）、千位分隔（`,`)、填充对齐（`<`左/`>`右/`^`居中）以及调试打印 `f"{val=}"`。
- **原始字符串 `r"..."`**：关闭反斜杠 `\` 转义，编写正则表达式和 Windows 路径时必用。
- **高频字符串方法**：`strip()`（去首尾空白）、`split(sep)`（按分隔符拆分列表）、`sep.join(iterable)`（高效拼接字符串列表，优于在循环里用 `+=`）、`replace()`、`startswith()`/`endswith()`。

```python
text = "  Python 3.10+ Note  "
clean = text.strip()
print(clean[0:6], clean[-4:], clean[::-1][:4])  # Python Note etoN

# 高效拆分与拼接
parts = "apple,banana,cherry".split(",")
joined = " | ".join(parts)
print(joined)  # apple | banana | cherry

# f-string 格式化与调试语法
pi = 3.1415926
count = 1234567
print(f"pi={pi:.3f}, count={count:,}, tag={'OK':>6}, 调试: {len(parts)=}")

# 原始字符串避免反斜杠被转义
pattern = r"\d{4}-\d{2}-\d{2}"
print(pattern)
```

#### 1.4 运算符与流程控制

- **除法区别**：`/` 永远执行真除法返回 `float`（`7 / 2 == 3.5`）；`//` 执行向下取整除（`-7 // 2 == -4`，注意与 C 的向零截断不同）；`**` 为幂运算。
- **链式比较**：Python 原生支持数学风格的连续比较，如 `0 <= score <= 100`，清晰且只对中间变量求值一次。
- **真值测试（Truthiness）**：`if` 和 `while` 中不需要写 `len(lst) > 0`。Python 中 `False`、`None`、`0`、`0.0`、空字符串 `""`、空容器（`[]`、`()`、`{}`、`set()`）均判定为假，其余默认判定为真。
- **循环与迭代工具**：
  - 遍历序列不要手写 `for i in range(len(items)):`；需要下标时用 `enumerate(items, start=0)`，并行遍历多个序列用 `zip(xs, ys)`。
  - **`for ... else` / `while ... else`**：`else` 分支仅在循环**正常结束且未触发 `break`** 时执行，非常适合“查找目标，全部遍历完仍未找到”的场景。
- **结构化模式匹配 `match / case`（Python 3.10+）**：比 C 的 `switch` 强大得多，支持解构序列/字典、守卫条件 `if`，且不会自动贯穿（无需 `break`），`_` 为默认通配分支。

```python
# 1. 链式比较与三目表达式
score = 85
level = "优秀" if 90 <= score <= 100 else ("良好" if 80 <= score < 90 else "其他")

# 2. enumerate / zip / for-else
names = ["Alice", "Bob", "Cindy"]
scores = [92, 78, 88]
for idx, (name, sc) in enumerate(zip(names, scores), start=1):
    if sc < 60:
        print(f"第 {idx} 位 {name} 不及格")
        break
else:
    print(f"全员及格，示例评级: {level}")

# 3. Python 3.10+ match-case 结构化匹配
def handle_command(cmd: list[str]) -> str:
    match cmd:
        case ["quit"]:
            return "退出程序"
        case ["move", dx, dy]:
            return f"移动到 ({dx}, {dy})"
        case _:
            return "未知命令"


print(handle_command(["move", "10", "20"]))
```

---

### 2. 内置数据结构

#### 2.1 四大内置容器全景对比

Python 内置的四种核心容器覆盖了日常开发 90% 以上的数据组织需求：

| 容器 | 字面量语法 | 有序性 | 可变性 | 元素要求 | 成员查找 `x in c` | 典型用途 |
|---|---|---|---|---|---|---|
| `list`（列表） | `[1, 2, 3]` | 有序 | **可变** | 任意对象 | $O(n)$ | 动态序列、栈、按顺序收集数据 |
| `tuple`（元组） | `(1, 2, 3)` | 有序 | **不可变** | 任意对象 | $O(n)$ | 固定记录、函数多返回值、作字典键 |
| `dict`（字典） | `{"a": 1}` | 保持插入顺序（3.7+） | **可变** | **键必须可哈希** | 均摊 $O(1)$ | 键值映射、配置表、分组计数 |
| `set`（集合） | `{1, 2, 3}` | 无序 | **可变** | **元素必须可哈希** | 均摊 $O(1)$ | 快速去重、成员判重、集合交并差 |

> **什么是“可哈希（Hashable）”？** 生命周期内哈希值固定不变的对象（通常是不可变类型：`int`、`float`、`str`、`bytes`、仅含不可变元素的 `tuple`）。`list`、`dict`、`set` 是可变容器，不可作为字典的键或集合的元素。

#### 2.2 列表（`list`）与元组（`tuple`）

- **`list` 核心操作**：尾部 `append(x)` / `extend(iterable)` / `pop()` 均为均摊 $O(1)$；头部 `insert(0, x)` / `pop(0)` 为 $O(n)$（需频繁操作两端时改用 `collections.deque`）。
- **`lst.sort()` vs `sorted(iterable)`**：`lst.sort()` **原地修改列表并返回 `None`**（切忌写 `a = a.sort()`）；`sorted()` 不改原对象，适用于任意可迭代对象并返回新列表。两者均支持 `key=` 提取排序键与 `reverse=True` 降序。
- **`tuple` 注意点**：单元素元组**必须带尾部逗号** `(42,)`，否则 `(42)` 会被解析成带括号的整数 `42`。空元组为 `()`。
- **序列解包与星号表达式**：支持把任意可迭代对象优雅拆包到多个变量，用 `*middle` 吸收中间不定长元素，`_` 占位忽略不关心的值。

```python
nums = [3, 1, 4, 1, 5]
nums.append(9)
sorted_copy = sorted(nums, reverse=True)  # 原 nums 不变
print("原列表:", nums, "降序副本:", sorted_copy)

# 按自定义 key 排序：按字符串长度升序
words = ["python", "c", "verilog", "go"]
words.sort(key=len)
print("按长度排序:", words)

# 单元素元组与星号解包
single = (42,)
first, *middle, last = [10, 20, 30, 40, 50]
print(type(single).__name__, first, middle, last)  # tuple 10 [20, 30, 40] 50
```

#### 2.3 字典（`dict`）与集合（`set`）

- **安全访问字典**：直接用 `d[key]` 在键不存在时会抛出 `KeyError`。读操作推荐 `d.get(key, default)`；若键不存在需要同时写入默认容器（如分组列表），可用 `d.setdefault(key, []).append(val)` 或 `collections.defaultdict`。
- **字典遍历与合并**：遍历键值对用 `for k, v in d.items():`；Python 3.9+ 支持用 `merged = d1 | d2` 合并生成新字典（右侧覆盖左侧同名键），`d1 |= d2` 原地更新。
- **空集合陷阱**：`{}` 创建的是**空字典**而非空集合！创建空集合必须写 **`set()`**。
- **集合运算**：支持 `|`（并集）、`&`（交集）、`-`（差集）、`^`（对称差集），表达力极强。

```python
config = {"host": "localhost", "port": 8080}
timeout = config.get("timeout", 30)  # 键不存在时安全返回默认值 30
merged = config | {"port": 9090, "debug": True}

for k, v in merged.items():
    print(f"{k}={v}", end="  ")
print(f"(timeout={timeout})")

# 集合去重与集合运算
a = {"py", "cpp", "verilog"}
b = {"py", "rust", "verilog"}
print("交集:", a & b, "仅在a中:", a - b)
```

#### 2.4 推导式与浅拷贝/深拷贝

- **推导式（Comprehensions）**：Python 最具代表性的声明式语法，比手动建空列表再循环 `append` 更简洁高效：
  - 列表推导式：`[expr for x in iterable if cond]`
  - 字典推导式：`{k: v for k, v in items if cond}`
  - 集合推导式：`{expr for x in iterable}`
  - 避免超过两层的嵌套推导式，可读性变差时老实拆成普通 `for` 循环。
- **赋值 vs 浅拷贝 vs 深拷贝**：
  - **直接赋值**（`b = a`）：不创建新容器，只是多了一个指向同一对象的引用。
  - **浅拷贝**（`a.copy()`、`a[:]`、`list(a)`、`copy.copy(a)`）：创建新的外层容器，但**内层嵌套的子对象依然共享同一引用**！修改内层列表会同时影响原对象。
  - **深拷贝**（`copy.deepcopy(a)`）：递归克隆所有层级的嵌套可变对象，彻底隔离。

```python
import copy

# 1. 列表与字典推导式
evens_sq = [x * x for x in range(8) if x % 2 == 0]
word_lens = {w: len(w) for w in ["cat", "python", "ai"]}
print(evens_sq, word_lens)

# 2. 浅拷贝 vs 深拷贝
origin = [[1, 2], [3, 4]]
shallow = origin.copy()
deep = copy.deepcopy(origin)

shallow[0].append(99)  # 会连带修改 origin[0]！
deep[1].append(88)     # 完全隔离，不影响 origin
print("origin:", origin, "deep:", deep)
```

---

### 3. 函数

#### 3.1 函数定义、参数传递与五类形参

Python 的参数传递机制称为**按对象引用传递（Pass by Object Reference / Call by Sharing）**：形参拿到的是实参对象的引用。因此：

- 如果传入的是**不可变对象**（如 `int`、`str`、`tuple`），函数内对形参重新赋值只会改变局部变量指向，不影响外部。
- 如果传入的是**可变对象**（如 `list`、`dict`），函数内对其**原地修改**（如 `.append()`）会直接反映到调用者的对象上。

**形参定义顺序规则**：`位置参数 → 默认参数 → *args → 仅限关键字参数 → **kwargs`

- `*args`：收集多余的任意位置参数，在函数内打包为 **`tuple`**。
- `**kwargs`：收集多余的任意关键字参数，在函数内打包为 **`dict`**。
- 单独的 `*` 分隔符：强制它右侧的参数调用时**必须以 `name=value` 关键字形式传入**，防止布尔开关等参数按位置传错。
- **调用端解包**：调用函数时写 `func(*seq, **mapping)` 可把序列和字典反向拆包传入。

```python
def build_url(host: str, *segments: str, https: bool = True, **query: str) -> str:
    scheme = "https" if https else "http"
    path = "/".join(segments)
    url = f"{scheme}://{host}/{path}"
    if query:
        qs = "&".join(f"{k}={v}" for k, v in query.items())
        url = f"{url}?{qs}"
    return url


print(build_url("api.example.com", "v1", "users", page="2", sort="asc"))

# 反向解包传参
segs = ["v2", "items"]
params = {"limit": "20"}
print(build_url("api.example.com", *segs, https=False, **params))
```

#### 3.2 高频坑：可变默认参数

这是 Python 初学者甚至老手最常踩的经典坑：**函数默认参数表达式只在 `def` 执行（函数定义）时求值一次，而不是每次调用函数时重新创建**。

如果把默认参数写成 `def append_item(x, buf=[]):`，那么所有不传 `buf` 的调用都会**共享并不断累积污染同一个列表对象**。

**标准写法**：将默认值设为 `None`，在函数体内判断 `if buf is None: buf = []`。

```python
def add_item(x: int, buf: list[int] | None = None) -> list[int]:
    if buf is None:
        buf = []
    buf.append(x)
    return buf


print(add_item(1))  # [1]
print(add_item(2))  # [2]（独立新列表，互不污染）
```

#### 3.3 作用域（LEGB）、闭包与 Lambda

Python 查找变量名遵循 **LEGB 规则**，按由内到外顺序依次搜索：

1. **L（Local）**：当前函数内部局部作用域。
2. **E（Enclosing）**：外层嵌套函数的非局部作用域（构成**闭包**的基础）。
3. **G（Global）**：当前模块（`.py` 文件）顶层全局作用域。
4. **B（Built-in）**：Python 内置命名空间（如 `len`、`int`、`print`）。

如果在函数内要**重新绑定**外层变量而非仅读取，需显式声明 `nonlocal x`（修改外层函数变量）或 `global x`（修改模块全局变量，日常尽量少用）。

- **Lambda 表达式**：`lambda 参数: 单个表达式`，适合作为 `sorted(key=...)`、`filter` 等高阶函数的简短回调；超过一行或需要复用时一律用 `def`。
- **高频坑——循环内闭包晚绑定（Late Binding）**：闭包捕获的是外层变量的**引用而非定义瞬间的快照值**。在 `for i in range(3)` 里创建 `[lambda: i for i in range(3)]`，循环结束后 `i` 变为 `2`，调用所有函数返回的都是 `2`！**标准解法**：用默认参数 `lambda i=i: i` 在定义瞬间冻结当次迭代值。

```python
# 1. 闭包与 nonlocal 实现独立状态计数器
def make_counter(start: int = 0):
    count = start

    def inc(step: int = 1) -> int:
        nonlocal count
        count += step
        return count

    return inc


c = make_counter(10)
print(c(), c(5))  # 11 16

# 2. 避免循环闭包晚绑定：使用默认参数冻结当前 i
funcs = [lambda i=i: i * 10 for i in range(4)]
print([f() for f in funcs])  # [0, 10, 20, 30]
```

---

### 4. 面向对象编程

#### 4.1 类、实例、`self` 与三种方法

- **`__init__` 与 `self`**：`__init__(self, ...)` 是实例初始化方法（类似 C++ 构造函数）；`self` 显式指向当前实例对象本身（类似 C++ 隐含的 `this`），调用 `obj.method(x)` 时 Python 自动把 `obj` 作为第一参数传入。
- **实例属性 vs 类属性**：写在 `__init__` 中挂在 `self.x` 上的是每个实例独有的**实例属性**；直接写在 `class` 块内的是所有实例共享的**类属性**（切忌把可变列表当作类属性并在实例上修改，否则全类实例串数据）。
- **访问控制约定**：Python 没有强制编译期 `private`，靠命名约定沟通：
  - `_internal`（单下划线）：约定为内部实现细节，外部请勿直接依赖。
  - `__secret`（双下划线前缀）：触发名称改写（Name Mangling，变为 `_ClassName__secret`），主要用于防止子类无意覆盖父类关键内部属性。
- **三种方法对比**：
  - **普通实例方法**：首参 `self`，操作具体实例状态。
  - **`@classmethod`（类方法）**：首参 `cls`（类本身），常用于编写**备选工厂构造器**（如 `from_string`），且对子类继承友好。
  - **`@staticmethod`（静态方法）**：无 `self` 也无 `cls`，本质上是逻辑上归属该类的普通工具函数。

```python
class BankAccount:
    bank_name = "PyBank"  # 类属性：所有实例共享

    def __init__(self, owner: str, balance: float = 0.0) -> None:
        self.owner = owner          # 实例属性
        self._balance = balance     # 单下划线：约定内部属性

    def deposit(self, amount: float) -> None:
        if amount > 0:
            self._balance += amount

    @classmethod
    def from_record(cls, record: str) -> "BankAccount":
        owner, bal = record.split(":")
        return cls(owner, float(bal))

    @staticmethod
    def is_valid_amount(amount: float) -> bool:
        return amount > 0


acc = BankAccount.from_record("Alice:100.5")
acc.deposit(49.5)
print(acc.bank_name, acc.owner, acc._balance, BankAccount.is_valid_amount(-5))
```

#### 4.2 属性封装（`@property`）与数据类（`@dataclass`）

- **`@property`**：把无参方法伪装成普通属性访问，配合 `@prop.setter` 可以在赋值时无缝加入合法性校验，既保持简洁的 `obj.temp = 25` 读写风格（不用写繁琐的 Java/C++ 式 `get_temp`/`set_temp`），又具备完整的封装保护。
- **`@dataclass`（标准库 `dataclasses`）**：专门用于定义主要承载数据的类。加上装饰器后自动生成 `__init__`、`__repr__`、`__eq__`（可选 `frozen=True` 生成不可变且可哈希对象），大幅消除样板代码。注意：dataclass 中给字段设可变默认值（如列表）必须用 `field(default_factory=list)`。

```python
from dataclasses import dataclass, field


class Temperature:
    def __init__(self, celsius: float) -> None:
        self.celsius = celsius  # 触发 setter 校验

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, value: float) -> None:
        if value < -273.15:
            raise ValueError("温度不能低于绝对零度")
        self._celsius = value

    @property
    def fahrenheit(self) -> float:  # 只读计算属性
        return self._celsius * 9 / 5 + 32


@dataclass
class TaskItem:
    title: str
    priority: int = 1
    tags: list[str] = field(default_factory=list)


t = Temperature(25.0)
item = TaskItem("整理笔记", tags=["python"])
print(f"{t.celsius}°C = {t.fahrenheit}°F | {item}")
```

#### 4.3 继承、多态与鸭子类型

- **继承与 `super()`**：语法为 `class Child(Parent):`。在子类重写方法或 `__init__` 中，统一使用 `super().method(...)` 调用父类实现（Python 支持多重继承，按 C3 线性化算法计算方法解析顺序 **MRO**，可用 `ClassName.__mro__` 查看）。
- **鸭子类型（Duck Typing）**：与 C++ 强依赖基类虚函数表实现多态不同，Python 崇尚“如果它走起来像鸭子、叫起来像鸭子，那它就是鸭子”——函数**不要求参数继承自同一个基类**，只要对象实现了所需的方法（如 `.area()` 或 `.read()`）即可自然多态工作。
- **抽象基类（`abc.ABC`）**：当框架确实需要强制约束子类必须实现某些接口时，可继承 `abc.ABC` 并标记 `@abstractmethod`，未实现全部抽象方法的子类在实例化时立即报错。

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def area(self) -> float:
        ...


class Circle(Shape):
    def __init__(self, r: float) -> None:
        self.r = r

    def area(self) -> float:
        return math.pi * self.r * self.r


class Rect:  # 未继承 Shape，但实现了同名 area() —— 鸭子类型
    def __init__(self, w: float, h: float) -> None:
        self.w = w
        self.h = h

    def area(self) -> float:
        return self.w * self.h


for s in [Circle(2.0), Rect(3.0, 4.0)]:
    print(f"{type(s).__name__} area = {s.area():.2f}")
```

#### 4.4 常用魔术方法（Dunder Methods）

Python 中的内置操作（`print`、`len`、`+`、`[]`、`in`、`==`）全部通过双下划线魔术方法实现，让自定义类表现得与内置类型一样自然：

| 魔术方法 | 对应语法 | 说明 |
|---|---|---|
| `__repr__` / `__str__` | `repr(x)` / `print(x)` | `__repr__` 面向开发者调试；`__str__` 面向用户展示（未实现 `__str__` 时自动回退到 `__repr__`） |
| `__len__` / `__getitem__` / `__contains__` | `len(x)` / `x[i]` / `v in x` | 让自定义类支持容器协议与迭代 |
| `__eq__` / `__lt__` | `==` / `<` | 支持判等与排序（配合 `@functools.total_ordering` 补全其余比较运算） |
| `__add__` 等 | `a + b` | 运算符重载 |
| `__call__` | `obj(args)` | 让对象像函数一样可直接被调用 |

```python
class Vec2:
    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y

    def __repr__(self) -> str:
        return f"Vec2(x={self.x}, y={self.y})"

    def __add__(self, other: "Vec2") -> "Vec2":
        return Vec2(self.x + other.x, self.y + other.y)

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Vec2):
            return NotImplemented
        return self.x == other.x and self.y == other.y


v = Vec2(1, 2) + Vec2(3, 4)
print(v, v == Vec2(4, 6))  # Vec2(x=4, y=6) True
```

---

### 5. 异常、文件操作与模块系统

#### 5.1 异常处理机制

Python 提倡 **EAFP（请求原谅比请求许可更容易）** 风格：优先尝试执行操作，再用 `try/except` 优雅处理异常，而不是写满层层前置检查。

- **完整四段结构**：
  - `try`：放置可能出错的核心逻辑（范围越小越好）。
  - `except SpecificError as e`：**只捕获明确能处理的异常类型**，严禁写裸 `except:`（会连 `KeyboardInterrupt` Ctrl+C 和 `SystemExit` 一起吞掉）。
  - `else`：仅当 `try` 块**没有抛出任何异常**时执行。
  - `finally`：**无论是否发生异常（甚至中途 `return`）都会执行**，常用于兜底清理。
- **抛出与自定义异常**：自定义业务异常应继承 `Exception`；重新包装异常时写 `raise ConfigError("...") from e` 以保留完整原始堆栈链路。

```python
class ParseConfigError(Exception):
    """自定义配置解析异常。"""


def parse_port(raw: str) -> int:
    try:
        port = int(raw)
    except ValueError as exc:
        raise ParseConfigError(f"非法端口号: {raw!r}") from exc
    else:
        if not (1 <= port <= 65535):
            raise ParseConfigError(f"端口超出范围: {port}")
        return port


for sample in ["8080", "abc"]:
    try:
        print("解析成功:", parse_port(sample))
    except ParseConfigError as err:
        print("捕获错误:", err)
```

#### 5.2 文件读写与上下文管理器 `with`

手动 `f = open(...)` 再 `f.close()` 一旦中途抛异常就会导致文件句柄泄漏。Python 用 **`with` 上下文管理器**实现类似 C++ RAII 的自动资源回收——离开 `with` 块时无论正常结束还是发生异常，都会自动调用 `__exit__` 关闭文件、释放锁或回滚事务。

- **编码必写 `encoding="utf-8"`**：Windows 下默认编码可能是 GBK/cp936，而 Linux 默认 UTF-8，读写文本（尤其含中文）**务必显式写 `encoding="utf-8"`**。
- **流式逐行读取**：处理大文件切勿直接 `f.read()` 或 `f.readlines()` 全量塞进内存，而应直接迭代文件对象 `for line in f:`。
- **自定义上下文管理器**：除在类里实现 `__enter__`/`__exit__` 外，更轻量的写法是用 `@contextlib.contextmanager` 配合 `try ... yield ... finally`。

```python
from contextlib import contextmanager
from pathlib import Path
import tempfile


@contextmanager
def managed_note(path: Path):
    f = path.open("w", encoding="utf-8")
    try:
        yield f
    finally:
        f.close()


with tempfile.TemporaryDirectory() as tmp:
    file_path = Path(tmp) / "demo.txt"
    with managed_note(file_path) as out:
        out.write("第一行：Python\n第二行：上下文管理器\n")

    with file_path.open("r", encoding="utf-8") as inp:
        for line_no, line in enumerate(inp, start=1):
            print(f"L{line_no}: {line.rstrip()}")
```

#### 5.3 模块、包与脚本运行机制

- **模块与包**：一个 `.py` 文件就是一个**模块（Module）**；包含多个模块（通常带 `__init__.py`）的目录构成一个**包（Package）**。
- **`if __name__ == "__main__":`**：每个模块都有内置变量 `__name__`。当文件被直接运行（`python app.py`）时，`__name__` 等于 `"__main__"`；当它被别的模块 `import` 时，`__name__` 是模块名。把主入口逻辑放进该分支，可以避免文件被导入时意外执行脚本主流程。
- **模块查找顺序（`sys.path`）**：Python 按以下顺序查找 `import` 目标：**当前脚本所在目录 → 环境变量 `PYTHONPATH` → 当前解释器对应的标准库与 `site-packages`**。
- **两类高频导入报错排查**：
  1. **`ModuleNotFoundError`**：先执行 `which python` 和 `python -m pip list`，九成情况是装包用的 `pip` 与运行脚本的 `python` 不在同一个虚拟环境（推荐统一用 `python -m pip install ...`）。
  2. **`attempted relative import with no known parent package`**：不要直接 `python pkg/sub.py` 运行包内子文件，应在包的上一级目录使用模块方式运行：

```bash
python -m pkg.sub
```

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"


if __name__ == "__main__":
    # 仅直接运行本脚本时执行，被其他文件 import 时不会触发
    print(greet("Python Module"))
```

---

## 第二部分：Python进阶特性与工程实践

### 6. 迭代器、生成器与装饰器

#### 6.1 可迭代对象与迭代器

Python 的 `for x in obj:` 之所以能统一遍历列表、字符串、字典、文件甚至数据库游标，靠的是简洁的**迭代器协议**：

- **可迭代对象（Iterable）**：实现了 `__iter__()`（返回迭代器）的对象，如 `list`、`dict`、`str`，可反复多次遍历。
- **迭代器（Iterator）**：同时实现了 `__iter__()`（返回自身）和 `__next__()`（返回下一个元素，耗尽时抛 `StopIteration`）的对象。迭代器是**一次性消费、惰性按需产出**的，遍历完一次就会枯竭（如 `zip`、`map`、文件对象与生成器）。

```python
items = [10, 20, 30]
it = iter(items)            # 从可迭代对象获取迭代器
print(next(it), next(it))   # 10 20
print(next(it, "已耗尽"))   # 30
print(next(it, "已耗尽"))   # 已耗尽（指定默认值可避免抛 StopIteration）
```

#### 6.2 生成器（`yield`）与惰性求值

手动写带 `__iter__`/`__next__` 的类比较繁琐；只要在函数里使用 **`yield`**，该函数就自动变成**生成器函数**：

- 调用生成器函数时不会立刻执行函数体，而是返回一个生成器对象。
- 每次 `next()` 或 `for` 迭代推进到下一个 `yield` 产出值并**挂起当前全部局部变量状态**，下次迭代再从断点继续执行。
- **生成器表达式**：把列表推导式的方括号换成圆括号 `(x * x for x in range(10**6))`，几乎不占内存，可直接传给 `sum(...)`、`any(...)`、`all(...)`。
- **核心优势**：极其适合搭建**流式数据处理管道**（逐行读 GB 级日志 → 过滤 → 提取），内存中同一时刻只驻留一行数据。

```python
from collections.abc import Iterator


def read_error_lines(lines: list[str]) -> Iterator[str]:
    """惰性过滤错误日志，不一次性构建中间列表。"""
    for line in lines:
        if "ERROR" in line:
            yield line.strip()


raw_logs = ["INFO ok\n", "ERROR disk full\n", "INFO retry\n", "ERROR timeout\n"]
err_gen = read_error_lines(raw_logs)
print("错误列表:", list(err_gen))

# 生成器表达式直接喂给 sum，零中间列表开销
total = sum(x * x for x in range(1, 6))
print("1..5 平方和:", total)
```

#### 6.3 装饰器（`@decorator`）

装饰器允许在**不修改原函数内部代码**的前提下，为函数或类统一附加横切功能（计时、日志、权限校验、结果缓存、失败重试）。写法 `@dec` 放在 `def f():` 上方，本质就是 **`f = dec(f)`** 的语法糖。

- **务必加 `@functools.wraps(func)`**：在包装函数 `wrapper` 上加上 `@wraps(func)`，可以把原函数的 `__name__`、`__doc__` 与类型签名保留下来，避免调试堆栈和文档工具看到的全是 `wrapper`。
- **高频内置与标准库装饰器**：`@property`、`@staticmethod`、`@classmethod`、`@dataclass`、`@functools.lru_cache(maxsize=128)`（自动记忆化缓存，写递归 DP 神器）。

```python
from functools import lru_cache, wraps
import time


def log_call(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        t0 = time.perf_counter()
        res = func(*args, **kwargs)
        cost_ms = (time.perf_counter() - t0) * 1000
        print(f"[CALL] {func.__name__}{args} -> {res} ({cost_ms:.3f} ms)")
        return res

    return wrapper


@lru_cache(maxsize=None)
def fib(n: int) -> int:
    return n if n <= 1 else fib(n - 1) + fib(n - 2)


@log_call
def compute_fib(n: int) -> int:
    return fib(n)


compute_fib(30)
```

---

### 7. 类型标注（Type Hints）

#### 7.1 类型标注的定位与现代语法

Python 从 3.5 引入类型标注，并在 3.9/3.10 大幅简化了写法：

- **运行期默认不强制检查**：类型标注不会降低运行性能，也**不会在运行期阻止传入错误类型**；它的核心价值在于让读代码的人一眼看懂数据结构、让 IDE 提供精准补全，以及配合 **`mypy` / `pyright`** 在运行前静态发现潜在 Bug。
- **Python 3.10+ 现代写法（取代老式 `typing.List`/`Optional`/`Union`）**：
  - 内置容器直接写泛型：`list[int]`、`dict[str, float]`、`set[str]`、`tuple[int, str]`（变长元组写 `tuple[int, ...]`）。
  - 联合类型与可选值直接用 `|`：`int | str`、`Path | None`。

#### 7.2 函数签名、泛型与 `Protocol`

| 常用类型工具（`typing` / `collections.abc`） | 用途 | 示例 |
|---|---|---|
| `Callable[[Arg1, Arg2], Ret]` | 标注回调函数或可调用对象 | `Callable[[int, int], int]` |
| `Sequence[T]` / `Mapping[K, V]` / `Iterable[T]` | 函数参数尽量标抽象协议，兼容更宽的输入类型 | `def avg(xs: Sequence[float]) -> float` |
| `TypeVar` | 定义泛型函数/类，保持输入与输出类型一致 | `T = TypeVar("T")` |
| `Literal[...]` | 限定参数只能取指定的若干常量值 | `Literal["r", "w", "a"]` |
| `TypedDict` | 为结构固定的字典字段标注各自类型 | JSON 配置、API 响应结构 |
| `Protocol` | **静态鸭子类型**：不要求显式继承，只要类具备同名方法即满足类型检查 | 替代繁重的抽象基类 |

```python
from collections.abc import Callable, Iterable
from typing import Literal, Protocol, TypeVar

T = TypeVar("T")


class HasLength(Protocol):
    def __len__(self) -> int: ...


def first_match(items: Iterable[T], pred: Callable[[T], bool]) -> T | None:
    for item in items:
        if pred(item):
            return item
    return None


def open_mode_desc(mode: Literal["r", "w", "a"]) -> str:
    return {"r": "只读", "w": "覆盖写", "a": "追加"}[mode]


def total_len(objs: list[HasLength]) -> int:
    return sum(len(o) for o in objs)


print(first_match([3, 7, 12, 19], lambda x: x > 10))  # 12
print(open_mode_desc("r"), total_len(["abc", [1, 2], {"k": 1}]))  # 只读 6
```

---

### 8. 日常开发常用标准库

#### 8.1 常用标准库选型地图

Python 素有“自带电池（Batteries Included）”之称，编写自动化工具与日常脚本时，大多数需求直接用标准库即可完成：

| 模块 | 典型用途 | 核心要点 |
|---|---|---|
| `pathlib` | 路径拼接、目录遍历、读写文本 | 用 `Path("dir") / "a.txt"` 全面替代老式 `os.path` |
| `subprocess` | 调用外部命令与编译/系统工具链 | 统一用 `subprocess.run([...], check=True, text=True)`；避免随意开 `shell=True` |
| `argparse` | 解析命令行参数与子命令 | 自动生成 `--help` 帮助与类型转换校验 |
| `json` / `csv` / `tomllib` | 读写结构化数据与配置 | `tomllib` 自 Python 3.11 内置，用于读取 `pyproject.toml` 等 TOML 文件 |
| `re` | 正则匹配与日志字段提取 | 表达式前加原始前缀 `r"..."`，高频复用先 `re.compile()` |
| `logging` | 分级日志输出与落盘 | 支持 DEBUG/INFO/WARNING/ERROR 级别控制，优于散落的 `print` |
| `collections` / `itertools` | 高效计数、双端队列、惰性组合 | `Counter`、`defaultdict`、`deque`、`islice`、`chain` |
| `datetime` | 日期时间解析与差值计算 | 使用 `datetime.now()`、`timedelta` 与 `isoformat()` |

#### 8.2 路径与文件操作（`pathlib`）

`pathlib.Path` 把文件系统路径封装成跨平台对象，重载了 `/` 运算符做路径拼接，并提供 `.name`（文件名）、`.stem`（去扩展名）、`.suffix`（扩展名）、`.parent`（父目录）、`.glob("*.py")`（通配查找）、`.rglob(...)`（递归查找）等直观接口。

```python
from pathlib import Path
import tempfile

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    sub = root / "logs" / "2026"
    sub.mkdir(parents=True, exist_ok=True)

    target = sub / "app.log"
    target.write_text("ok\nwarn\n", encoding="utf-8")

    found = [p.name for p in root.rglob("*.log")]
    print(f"stem={target.stem}, suffix={target.suffix}, found={found}")
```

#### 8.3 外部命令与命令行参数（`subprocess`、`argparse`）

- **`subprocess.run` 最佳实践**：
  - 始终传入**参数列表**（`["git", "status", "-s"]`）而非拼接字符串 + `shell=True`，既避免空格/引号转义灾难，也彻底防止命令注入漏洞。
  - `capture_output=True, text=True` 直接把标准输出/错误解码成字符串；`check=True` 在外部命令返回非零退出码时自动抛出 `CalledProcessError`。
- **`argparse`**：几行代码即可给脚本加上规范的命令行参数解析、默认值、类型转换和 `--help` 文档。

```python
import argparse
import subprocess
import sys

# 1. 安全调用外部子进程
proc = subprocess.run(
    [sys.executable, "-c", "print('hello from subprocess')"],
    check=True,
    capture_output=True,
    text=True,
)
print("子进程输出:", proc.stdout.strip())

# 2. 解析命令行参数（此处传演示列表，实际脚本调用 parser.parse_args() 即可）
parser = argparse.ArgumentParser(description="示例脚本参数解析")
parser.add_argument("input_file", help="输入文件路径")
parser.add_argument("-n", "--limit", type=int, default=10, help="最多处理行数")
parser.add_argument("--verbose", action="store_true", help="输出详细日志")

args = parser.parse_args(["data.txt", "--limit", "50", "--verbose"])
print(f"file={args.input_file}, limit={args.limit}, verbose={args.verbose}")
```

#### 8.4 结构化数据与正则（`json`、`csv`、`re`）

- **`json`**：`json.dumps(obj, ensure_ascii=False, indent=2)` 生成可读中文 JSON 字符串；`json.loads(text)` 解析回字典/列表（读写文件用 `json.dump` / `json.load`）。
- **`csv`**：优先用 `csv.DictReader` / `csv.DictWriter` 按表头字段名访问列；打开 CSV 文件时按官方文档规范加 `newline=""`。
- **`re`**：`re.search` 查找首个匹配，`re.findall` 提取所有匹配，`re.sub` 正则替换；命名分组 `(?P<name>...)` 能让日志解析代码非常易读。

```python
import csv
import io
import json
import re

# 1. JSON 序列化与反序列化
payload = {"project": "笔记", "tags": ["c", "python"]}
text = json.dumps(payload, ensure_ascii=False)
restored = json.loads(text)
print("JSON:", restored["project"], restored["tags"])

# 2. CSV 按字段名解析
csv_buf = io.StringIO("name,score\nAlice,95\nBob,88\n")
rows = list(csv.DictReader(csv_buf))
print("CSV:", rows)

# 3. 正则命名分组提取日志字段
log_line = "2026-12-24 [ERROR] code=503 msg=timeout"
m = re.search(r"\[(?P<level>\w+)\]\s+code=(?P<code>\d+)\s+msg=(?P<msg>\w+)", log_line)
if m:
    print("正则提取:", m.groupdict())
```

#### 8.5 日志与高效集合工具（`logging`、`collections`、`itertools`）

- **`logging`**：在工程脚本里用 `logging.basicConfig(level=logging.INFO, format=...)` 统一管理日志级别与格式，上线时改一个 level 就能全局静音调试信息，远胜满屏临时 `print`。
- **`collections`**：
  - `Counter`：一行完成词频统计与 Top-K（`.most_common(k)`）。
  - `defaultdict(list)` / `defaultdict(int)`：自动为缺失键初始化默认工厂值，分组聚合极爽。
  - `deque(maxlen=N)`：双向 $O(1)$ 队列与定长滑动窗口。

```python
from collections import Counter, defaultdict, deque
import logging

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
logging.info("开始统计数据")

words = ["apple", "banana", "apple", "pear", "apple", "banana"]
print("Top2 词频:", Counter(words).most_common(2))

# 按首字母分组
grouped: dict[str, list[str]] = defaultdict(list)
for w in words:
    grouped[w[0]].append(w)
print("按首字母分组:", dict(grouped))

# 定长双端队列（自动淘汰最旧元素）
window = deque(maxlen=3)
for x in [1, 2, 3, 4, 5]:
    window.append(x)
print("最近3个元素:", list(window))  # [3, 4, 5]
```

---

### 9. 虚拟环境与项目依赖管理

#### 9.1 为什么必须用虚拟环境与工具对比

不同项目依赖的第三方库版本往往互相冲突（如 A 项目要 `numpy 1.x`，B 项目要 `numpy 2.x`），而且现代 Linux 发行版（遵循 PEP 668）通常会直接拒绝向系统 Python 全局 `pip install`。因此，**每个项目或工具集合都应放在独立的虚拟环境中**。

| 工具 | 定位 | 适用场景 |
|---|---|---|
| `venv` | Python 标准库内置 | 轻量脚本、无额外安装依赖 |
| `uv` | 现代高速一体化工具（替代 `venv` + `pip`） | **日常主力推荐**：建环境、解析依赖、装包速度极快，还支持管理 Python 版本 |
| `conda` | 跨语言包与环境管理 | 需要管理非 Python 二进制底层依赖（如 CUDA、科学计算、老旧服务器环境） |

#### 9.2 常用命令速查

**使用 `venv`（标准库内置）：**

```bash
python3 -m venv .venv          # 在当前目录创建虚拟环境
source .venv/bin/activate      # Linux/macOS 激活（退出执行 deactivate）
python -m pip install -r requirements.txt
python -m pip freeze > requirements.txt  # 导出当前环境精确依赖
```

**使用 `uv`（现代高速主力）：**

```bash
uv venv                        # 默认创建 .venv
uv pip install -r requirements.txt
uv run script.py               # 自动在项目虚拟环境中运行脚本
uv run --with pyyaml script.py # 临时带指定依赖运行单文件脚本，不污染任何环境
```

**使用 `conda`：**

```bash
conda create -n myenv python=3.12
conda activate myenv
conda deactivate
```

#### 9.3 `requirements.txt` 与 `pyproject.toml`

- **`requirements.txt`**：逐行记录包名与版本约束（如 `requests>=2.31,<3.0`），结构简单，常见于轻量脚本仓库或生产锁定清单。
- **`pyproject.toml`**：现代 Python 项目唯一官方标准配置文件（PEP 621），集中声明项目元信息、运行时依赖（`dependencies`）、开发测试可选依赖以及 `ruff` / `pytest` / `mypy` 等工具配置：

```toml
[project]
name = "my-tool"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = [
    "requests>=2.31",
    "pyyaml>=6.0",
]

[project.optional-dependencies]
dev = ["pytest>=8.0", "ruff>=0.6"]
```

---

### 10. 高频隐蔽坑与排障速查

把日常读码、写脚本和排障中最容易踩的隐蔽陷阱集中整理如下：

| 坑点 | 典型现象 / 根因 | 正确做法 |
|---|---|---|
| **可变默认参数** | `def f(buf=[])` 在函数定义时仅求值一次，多次调用共享同一列表 | 默认设为 `None`，函数内 `if buf is None: buf = []` |
| **浅拷贝共享嵌套引用** | `b = a.copy()` 或 `a[:]` 只复制最外层，修改内层列表会串改原数据 | 嵌套可变结构使用 `copy.deepcopy(a)` |
| **循环内闭包晚绑定** | `[lambda: i for i in range(3)]` 调用全返回 `2` | 用默认参数冻结当次值：`lambda i=i: i` |
| **`is` 与 `==` 混用** | `is` 比较内存地址，大整数或动态字符串可能返回 `False` | 除 `is None` / `is not None` 外，值比较一律用 `==` |
| **遍历列表时原地删除** | `for x in lst: if cond: lst.remove(x)` 会跳过紧邻的下一个元素 | 用列表推导式生成新列表 `[x for x in lst if not cond]` |
| **二维列表乘号初始化** | `grid = [[0] * 3] * 3` 让三行指向**同一行列表**，改一格整列全变 | 用推导式逐行新建：`[[0] * 3 for _ in range(3)]` |
| **浮点数二进制误差** | `0.1 + 0.2 == 0.3` 结果为 `False`（实际为 `0.30000000000000004`） | 浮点判等用 `math.isclose(a, b)`；财务计算用 `decimal.Decimal` |
| **文本编码差异** | Windows 默认 GBK 与 Linux 默认 UTF-8 冲突导致 `UnicodeDecodeError` | 读写文本一律显式写 `encoding="utf-8"` |
| **装了包仍 `ModuleNotFoundError`** | `pip` 与 `python` 指向不同虚拟环境 | 检查 `which python`，统一执行 `python -m pip install ...` |

```python
import math

# 1. 二维列表正确初始化（避免 [[0]*3]*3 共享同一行引用）
grid = [[0] * 3 for _ in range(3)]
grid[0][0] = 1
print("独立二维数组:", grid)  # [[1, 0, 0], [0, 0, 0], [0, 0, 0]]

# 2. 安全过滤元素（不要在遍历原列表时原地 remove）
nums = [1, 2, 3, 4, 5, 6]
odds = [x for x in nums if x % 2 != 0]
print("过滤偶数后:", odds)

# 3. 浮点数安全判等
print("0.1 + 0.2 ≈ 0.3:", math.isclose(0.1 + 0.2, 0.3))
```
