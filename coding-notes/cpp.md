# Modern C++核心笔记

> 面向C++17/20日常读码、选型、避坑与编译排障，不收录标准库API明细。

## 目录

- [1. 常用标准库设施选型](#1-常用标准库设施选型)
- [2. 读懂Modern C++的关键语法](#2-读懂modern-c的关键语法)
- [3. 高频易错与未定义行为](#3-高频易错与未定义行为)
- [4. C与C++交互边界](#4-c与c交互边界)
- [5. 编译、链接与常见报错排查](#5-编译链接与常见报错排查)
- [6. 常用编译选项、Sanitizer与CMake速查](#6-常用编译选项sanitizer与cmake速查)

---

## 1. 常用标准库设施选型

现代C++日常开发优先直接使用STL、`<string>`、`<fstream>`和智能指针，不需要回退到C风格字符串与裸`malloc`/`free`。

### 1.1 字符串与文件

| 场景 | 首选设施 | 说明与注意点 |
|---|---|---|
| 拥有并修改字符串 | `std::string` | 自动管理内存，可安全返回与拼接 |
| 只读传参、子串切片 | `std::string_view` | 零拷贝只读视图（指针+长度）；**不保证以`'\0'`结尾**，且不能比底层字符串活得更久 |
| 文本与二进制文件读写 | `<fstream>`（`ifstream`/`ofstream`） | 遵循RAII，离开作用域自动关闭文件 |
| 路径拼接、遍历、判存在 | `std::filesystem` | 跨平台路径操作，替代手拼字符串与平台API |

### 1.2 容器选型

| 容器 | 特点与典型复杂度 | 适用场景 |
|---|---|---|
| `std::vector` | 连续内存、尾部摊还O(1)、缓存友好 | **默认首选顺序容器** |
| `std::array` | 编译期定长、栈上分配、零额外开销 | 长度固定的小数组，替代C风格数组`T a[N]` |
| `std::span`（C++20） | 连续内存的非拥有视图（类似`string_view`） | 函数统一接收`vector`/`array`/原生数组，避免拷贝 |
| `std::unordered_map` / `unordered_set` | 哈希表，平均O(1)查找与插入 | 绝大多数键值映射与去重场景 |
| `std::map` / `set` | 红黑树，O(log n)，按键有序 | 需要按序遍历或范围查询（`lower_bound`） |
| `std::deque` | 双端O(1)增删 | 队列、滑动窗口 |

### 1.3 资源所有权与常用类型工具

- **RAII（资源获取即初始化）**：将内存、文件句柄、互斥锁封装在对象生命周期里，由析构函数自动释放。
- **智能指针**：
  - `std::unique_ptr`（配合`std::make_unique`）：独占所有权、几乎零开销，**动态对象默认首选**。
  - `std::shared_ptr`（配合`std::make_shared`）：共享所有权，内部维护引用计数，按需使用。
  - `std::weak_ptr`：不增加引用计数，用于打破`shared_ptr`循环引用或安全观察对象是否仍存活。
- **常用现代类型**：
  - `std::optional<T>`：明确表达“可能有值，也可能无值”，替代`-1`/`nullptr`魔法值。
  - `std::variant<A, B, ...>`：类型安全的联合体，替代容易踩坑的C风格`union`。
  - 结构化绑定：`for (const auto& [k, v] : mp)`，直接拆包`pair`/`tuple`/简单结构体。

---

## 2. 读懂Modern C++的关键语法

### 2.1 `auto`与引用组合

`auto`默认按**值拷贝**推导，并会丢弃顶层`const`和引用属性：

```cpp
for (auto x : vec)        // 拷贝每个元素，大对象开销高
for (const auto& x : vec) // 只读引用遍历，最常用
for (auto& x : vec)       // 可修改引用遍历
```

### 2.2 `const`与`constexpr`

- `const`：表示“运行期不可修改”，值可以在运行时才确定。
- `constexpr`：表示“**具备在编译期求值的能力**”，适合替代宏常量和编译期计算函数。

### 2.3 左值、右值与`std::move`

- **左值**：有持久内存地址、可取地址的具名对象；**右值**：临时值或即将销毁的对象。
- **`std::move(x)`本身不搬运任何数据**，它只是把`x`强制转换为右值引用（`T&&`），告诉编译器“这个对象的资源可以被偷走”。真正的资源转移发生在移动构造函数或移动赋值运算符中。
- 对象被移走后仍处于“有效但未指定状态”——可以销毁或重新赋值，不要再依赖它原来的内容。

### 2.4 Lambda表达式

基本形式：`[捕获列表](参数列表) -> 返回类型 { 函数体 }`（返回类型通常可省略）。

| 捕获写法 | 含义 | 注意点 |
|---|---|---|
| `[]` | 不捕获外部变量 | 最安全 |
| `[=]` | 按值捕获用到的外部变量 | 拷贝一份快照 |
| `[&]` | 按引用捕获用到的外部变量 | 若Lambda会离开当前作用域后才执行（如存进回调/线程），**极易悬垂引用** |
| `[x, &y]` | 显式分别指定值捕获与引用捕获 | 复杂场景推荐显式列出 |

### 2.5 `using`别名与模板速读

- `using IdMap = std::unordered_map<std::string, int>;`：比`typedef`更易读，且支持模板别名。
- 读到`template <typename T>`时把它理解为编译期按具体类型展开的代码蓝图；C++20中的`requires`子句（Concepts）用于约束模板参数必须满足的条件，目的是让报错更清晰。

---

## 3. 高频易错与未定义行为

### 3.1 悬垂引用与迭代器失效

- **返回局部变量的引用或指针**：函数退出后栈帧销毁，访问即未定义行为。
- **`std::string_view`绑定临时对象**：

```cpp
std::string_view sv = std::string("hello") + " world"; // 错误：临时string立即销毁，sv悬垂
```

- **`vector`扩容导致失效**：向`std::vector`执行`push_back`/`emplace_back`若触发重新分配内存，此前保存的指向其元素的**指针、引用和迭代器全部失效**。

### 3.2 有符号与无符号混算

STL容器的`.size()`返回无符号类型`size_t`。当容器为空时，`v.size() - 1`不会等于`-1`，而是下溢成一个极大的正数：

```cpp
// 错误：v为空时条件永远成立
for (size_t i = 0; i < v.size() - 1; ++i) { ... }

// 正确：把减法挪成加法，或先判断非空
for (size_t i = 0; i + 1 < v.size(); ++i) { ... }
```

### 3.3 对象切片（Object Slicing）

如果函数参数按值接收基类对象（`void f(Base b)`），传入派生类时派生类独有的成员会被切掉，多态也失效。需要多态时应传基类引用（`const Base&`）或指针。

### 3.4 常见未定义行为（UB）清单

C++编译器会假定程序不含UB并据此做激进优化，一旦触发，现象可能完全违背直觉：

- 数组或`vector`下标越界（`operator[]`不做边界检查，调试可用`.at()`）。
- 解引用空指针或已释放的悬垂指针。
- **有符号整数溢出**（无符号溢出按模回绕，有符号溢出是UB）。
- 读取未初始化的局部变量。
- 多线程无同步保护地并发读写同一内存（至少一方为写）。

---

## 4. C与C++交互边界

- **`extern "C"`**：C++支持函数重载，编译器会对函数名做名称修饰（Name Mangling）。当C++代码需要调用纯C编译的库，或向外部工具（例如SystemVerilog的DPI-C）导出C接口时，必须用`extern "C"`关闭名称修饰：

```cpp
extern "C" {
    int ref_add(int a, int b);
}
```

- **头文件习惯**：用`#pragma once`（或`#ifndef`宏）防止重复包含；不要在头文件全局作用域写`using namespace std;`，以免污染所有包含它的源文件。

---

## 5. 编译、链接与常见报错排查

### 5.1 构建四阶段与报错定位

源码变成可执行文件经过四个阶段：**预处理（展开宏与头文件）→ 编译（生成汇编）→ 汇编（生成目标文件`.o`）→ 链接（合并多个`.o`与库）**。

| 阶段 | 典型报错关键词 | 常见原因 |
|---|---|---|
| 编译期 | `was not declared`、`no matching function` | 少`#include`、拼写错误、参数类型不匹配、头文件循环包含 |
| 链接期 | `undefined reference to ...` | 只有声明没有定义、漏把对应`.cpp`加入构建、漏链库（`-lxxx`）或库顺序不对、C/C++混链漏写`extern "C"` |
| 链接期 | `multiple definition of ...` | 在头文件里直接写了非`inline`的函数或全局变量定义，被多个`.cpp`包含（违反ODR单一定义原则） |
| 运行期 | `error while loading shared libraries` | 动态库`.so`不在系统默认搜索路径，需检查`ldd`、`rpath`或`LD_LIBRARY_PATH` |

### 5.2 静态库与动态库

- **静态库（`.a`）**：链接时把用到的目标代码直接打包进可执行文件，部署独立但体积大。
- **动态库（`.so`）**：运行期加载，节省体积且便于独立升级；可用`ldd ./app`查看程序依赖哪些动态库及是否找到。

---

## 6. 常用编译选项、Sanitizer与CMake速查

### 6.1 GCC/Clang常用编译选项

| 选项 | 作用 |
|---|---|
| `-std=c++20` | 指定C++标准版本（或`-std=c++17`） |
| `-O2` / `-O0` | 常用发布优化级别 / 关闭优化方便调试 |
| `-g` | 生成调试符号（供GDB和Sanitizer显示文件名与行号） |
| `-Wall -Wextra -Wconversion` | 打开常用告警与隐式类型转换告警 |
| `-I<dir>` / `-L<dir>` / `-l<name>` | 指定头文件搜索目录 / 库搜索目录 / 链接库`lib<name>.so`或`.a` |

### 6.2 Sanitizer快速抓内存与UB问题

遇到段错误、结果飘忽或怀疑内存越界时，先用Sanitizer编译再跑一遍，往往能直接指出精确代码行：

```bash
g++ -std=c++20 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer main.cpp -o app
./app
```

- `address`（ASan）：捕获堆/栈/全局越界、释放后使用（Use-After-Free）与内存泄漏。
- `undefined`（UBSan）：捕获有符号溢出、空指针解引用、非法移位等未定义行为。

### 6.3 看懂现代CMake最小结构

现代CMake围绕**Target**组织依赖，核心是`target_*`命令：

```cmake
cmake_minimum_required(VERSION 3.20)
project(demo LANGUAGES CXX)

add_executable(app src/main.cpp src/util.cpp)
target_compile_features(app PRIVATE cxx_std_20)
target_include_directories(app PRIVATE include)
target_link_libraries(app PRIVATE fmt::fmt)
```

- **`PRIVATE` / `PUBLIC` / `INTERFACE`**：用于控制头文件目录、编译选项或链接库是否向外传递——`PRIVATE`仅当前目标自己用，`PUBLIC`自己用且传给依赖它的目标，`INTERFACE`仅传给依赖它的目标（常见于纯头文件库）。
- 标准配置与构建命令：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
```
