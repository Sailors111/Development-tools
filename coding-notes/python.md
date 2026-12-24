# Python脚本核心笔记

> 面向Python 3.10+日常脚本运行、环境管理、读码与常见坑排查，不收录基础语法教程。

## 目录

- [1. 虚拟环境与依赖管理](#1-虚拟环境与依赖管理)
- [2. 模块导入与脚本运行机制](#2-模块导入与脚本运行机制)
- [3. 读懂Python脚本的常见特性](#3-读懂python脚本的常见特性)
- [4. 日常脚本常用标准库地图](#4-日常脚本常用标准库地图)
- [5. 高频隐蔽坑](#5-高频隐蔽坑)

---

## 1. 虚拟环境与依赖管理

不同项目依赖的库版本容易冲突，且现代Linux发行版通常禁止直接向系统Python全局`pip install`，因此每个项目或工具集合都应放在独立虚拟环境中。

### 1.1 常见环境工具对比

| 工具 | 定位 | 适用场景 |
|---|---|---|
| `venv` | Python标准库内置 | 轻量脚本、无额外安装需求 |
| `uv` | 现代高速一体工具（替代`venv`+`pip`） | 日常主力推荐，建环境与装包速度极快 |
| `conda` | 跨语言包与环境管理 | 需要管理非Python二进制依赖（如科学计算、旧服务器环境） |

### 1.2 常用命令速查

**使用`venv`：**

```bash
python3 -m venv .venv          # 创建虚拟环境
source .venv/bin/activate      # 激活（退出执行deactivate）
pip install -r requirements.txt
pip freeze > requirements.txt  # 导出当前环境依赖
```

**使用`uv`：**

```bash
uv venv                        # 默认创建.venv
uv pip install -r requirements.txt
uv run script.py               # 自动在项目虚拟环境中运行脚本
uv run --with pyyaml script.py # 临时带指定依赖运行单文件脚本，不污染环境
```

**使用`conda`：**

```bash
conda create -n myenv python=3.12
conda activate myenv
conda deactivate
```

### 1.3 `requirements.txt`与`pyproject.toml`

- `requirements.txt`：逐行记录包名与版本约束，常见于轻量脚本仓库。
- `pyproject.toml`：现代Python项目标准配置文件，统一声明项目元信息、依赖列表（`dependencies`）与格式化/检查工具配置。

---

## 2. 模块导入与脚本运行机制

### 2.1 `if __name__ == "__main__":`

一个`.py`文件既可以直接运行，也可以被别的文件`import`。直接运行时内置变量`__name__`为`"__main__"`，被导入时则是模块名。把入口调用放进这个分支里，可以防止文件被导入时意外执行主流程。

### 2.2 模块查找顺序与常见导入报错

Python按以下顺序查找`import`目标：**当前脚本所在目录 → 环境变量`PYTHONPATH` → 当前解释器对应的`site-packages`**。

- **报错`ModuleNotFoundError`**：先执行`which python`和`python -m pip list`，九成情况是装包用的`pip`与运行脚本用的`python`不在同一个虚拟环境（推荐统一用`python -m pip install ...`避免错位）。
- **包内相对导入报错（`attempted relative import with no known parent package`）**：不要直接`python pkg/sub.py`运行包内子文件，应在包外上一级目录用模块方式运行：

```bash
python -m pkg.sub
```

---

## 3. 读懂Python脚本的常见特性

### 3.1 切片与推导式

```python
nums = [0, 1, 2, 3, 4, 5]
nums[1:4]                      # [1, 2, 3]（左闭右开）
nums[::-1]                     # 反转副本 [5, 4, 3, 2, 1, 0]

evens = [x for x in nums if x % 2 == 0]
square_map = {x: x * x for x in range(4)}
```

### 3.2 解包`*`与`**`

- **序列解包**：`first, *middle, last = items`，`*middle`吸收中间剩余元素为列表。
- **函数参数**：`*args`接收任意数量位置参数（打包为元组）；`**kwargs`接收任意数量关键字参数（打包为字典）。调用函数时写`func(*lst, **cfg)`则是反向拆包传入。

### 3.3 上下文管理器`with`

确保离开代码块时自动清理资源（如关闭文件、释放锁），即使中途抛出异常也会执行清理：

```python
with open("data.txt", "r", encoding="utf-8") as f:
    text = f.read()
```

### 3.4 装饰器`@decorator`

写法`@dec`放在函数或类定义上方，本质上是`f = dec(f)`的语法糖，用来在不改原函数主体的前提下附加功能。常见内置与标准库装饰器：`@dataclass`、`@staticmethod`、`@property`、`@functools.lru_cache`。

### 3.5 生成器`yield`

函数里用`yield`替代`return`时会变成生成器，每次迭代才惰性计算并产出一个值，不会一次性把全部结果塞进内存，适合逐行流式处理大日志文件。

### 3.6 类型标注（Type Hints）

```python
from pathlib import Path

def count_lines(path: Path, ignore_blank: bool = True) -> int | None:
    ...
```

Python运行期默认**不强制校验**类型标注，它主要用来让读代码的人一眼看清输入输出结构，以及给编辑器和静态检查工具（如`mypy`/`pyright`）发现类型错误。

---

## 4. 日常脚本常用标准库地图

写通用自动化脚本时，大多数场景用标准库就够了，无需引入重型第三方依赖：

| 模块 | 典型用途 | 使用要点 |
|---|---|---|
| `pathlib` | 路径拼接、遍历、读写文本 | 用`Path("dir") / "a.txt"`代替手拼字符串，比老式`os.path`清晰得多 |
| `subprocess` | 调用外部命令与工具链 | 推荐`subprocess.run(["git", "status"], check=True, capture_output=True, text=True)`；避免随意开`shell=True` |
| `argparse` | 解析命令行参数 | 自动生成`--help`帮助与参数校验 |
| `json` / `csv` / `tomllib` | 读写结构化数据与配置 | `tomllib`自Python 3.11内置，只读TOML配置 |
| `re` | 正则匹配与日志提取 | 正则字符串加原始前缀`r"..."`避免反斜杠双重转义 |
| `logging` | 分级日志输出 | 方便控制INFO/DEBUG开关和落盘，优于散落的`print` |
| `dataclasses` | 定义纯数据结构 | 加`@dataclass`自动生成`__init__`、`__repr__`与比较方法 |

---

## 5. 高频隐蔽坑

1. **可变默认参数**：默认参数只在函数**定义时求值一次**。写成`def add(x, buf=[])`会导致多次调用共享同一个列表；正确写法是默认设为`None`，在函数体内初始化：

```python
def add(x: int, buf: list[int] | None = None) -> list[int]:
    if buf is None:
        buf = []
    buf.append(x)
    return buf
```

2. **浅拷贝与深拷贝**：对嵌套列表或字典执行`b = a.copy()`或`b = a[:]`只复制最外层容器，内层子对象仍然共享引用；需要彻底隔离时使用`copy.deepcopy(a)`。
3. **循环内闭包的晚绑定**：在`for`循环里创建`lambda`或嵌套函数引用循环变量`i`时，调用时取的是循环结束后的最终值；需要固定当次值时写成默认参数`lambda i=i: ...`。
4. **`is`与`==`混用**：`==`比较值是否相等，`is`比较是否为同一个内存对象。除`x is None`和`x is not None`外，常规相等判断一律用`==`。
5. **文本编码问题**：不同系统默认文件编码可能不一致，读写文本（尤其含中文）时显式写`encoding="utf-8"`。
