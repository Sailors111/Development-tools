# C/C++语法知识笔记

> 本文系统整理 C 与 C++ 核心语法知识，分为两大部分：第一部分围绕 C 语言（C11/C17）讲解面向过程编程与内存底层机制，第二部分围绕 C++（C++11/17）讲解面向对象、模板、输入输出流以及 STL 与常用标准库。各章节均采用“核心知识讲解 + 代码样例”的方式编写，便于系统学习与查阅。

## 目录

- [第一部分：C语言语法](#第一部分c语言语法)
  - [1. C语言基础](#1-c语言基础)
  - [2. 数组](#2-数组)
  - [3. 函数](#3-函数)
  - [4. 指针](#4-指针)
  - [5. 结构体](#5-结构体)
  - [6. 常用库函数](#6-常用库函数)
  - [7. 文件操作](#7-文件操作)
- [第二部分：C++语法](#第二部分c语法)
  - [8. 面向对象基础](#8-面向对象基础)
  - [9. 继承](#9-继承)
  - [10. 多态](#10-多态)
  - [11. 模板](#11-模板)
  - [12. 输入输出流](#12-输入输出流)
  - [13. STL与常用标准库](#13-stl与常用标准库)

---

## 第一部分：C语言语法

### 1. C语言基础

#### 1.1 程序结构与编译流程

C 语言是一门静态类型、面向过程的编译型语言。源代码不能直接运行，需要经过编译工具链的四个阶段才能变成可执行文件：

1. **预处理（Preprocessing）**：处理 `#include`、`#define`、`#ifdef` 等以 `#` 开头的指令，完成头文件展开、宏替换和条件编译。
2. **编译（Compilation）**：对预处理后的代码进行词法、语法、语义分析及优化，生成汇编代码。
3. **汇编（Assembly）**：将汇编代码翻译成机器指令，生成目标文件（`.o` / `.obj`）。
4. **链接（Linking）**：将多个目标文件与标准库/第三方库合并，解析函数和变量的符号地址，生成最终可执行文件。

每个独立运行的 C 程序都必须有且仅有一个 `main` 函数作为入口。`main` 返回 `0` 表示程序正常结束，返回非零值通常表示异常退出。

```c
#include <stdio.h>  // 引入标准输入输出库声明

// argc: 命令行参数个数；argv: 参数字符串数组
int main(int argc, char *argv[]) {
    printf("Hello, C! 程序名: %s, 参数个数: %d\n", argv[0], argc);
    return 0;
}
```

```bash
# 常用编译命令：指定 C17 标准并开启常见警告
gcc -std=c17 -Wall -Wextra main.c -o main
./main arg1 arg2
```

#### 1.2 数据类型、变量与常量

变量本质上是内存中一块带名字和类型的存储空间。类型决定了两件事：**占用多少字节**以及**如何解释这段二进制位**。

| 类别         | 常用类型                                                                                                    | 典型大小（64位 Linux） | 说明                                                                    |
| ------------ | ----------------------------------------------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------------- |
| 字符型       | `char` / `unsigned char`                                                                                | 1 字节                 | 既可存 ASCII 字符，也是最小整型                                         |
| 整型         | `short` / `int` / `long` / `long long`                                                              | 2 / 4 / 8 / 8 字节     | 可加 `unsigned` 表示无符号数；`long` 在 Windows 64位下通常为 4 字节 |
| 固定宽度整型 | `int8_t`、`uint8_t` / `int16_t`、`uint16_t` / `int32_t`、`uint32_t` / `int64_t`、`uint64_t` | 1 / 2 / 4 / 8 字节     | 位于 `<stdint.h>`，跨平台长度确定                                     |
| 浮点型       | `float` / `double`                                                                                      | 4 / 8 字节             | IEEE 754 浮点表示；日常计算优先用 `double`                            |
| 布尔型       | `_Bool`（`<stdbool.h>` 提供 `bool`/`true`/`false`）                                               | 1 字节                 | 仅保存 `0` 或 `1`                                                   |
| 无类型       | `void`                                                                                                    | —                     | 表示函数无返回值、无参数，或配合 `void *` 表示通用指针                |

**关键概念与注意点：**

- **字面量后缀**：浮点字面量默认是 `double`（加 `f` 为 `float`）；大整数字面量可加 `U`（无符号）、`L`、`LL` 后缀，例如 `10000000000LL`。
- **`sizeof` 运算符**：在编译期计算类型或表达式占用的字节数（变长数组除外），结果类型为无符号整型 `size_t`，打印时应使用 `%zu`。
- **类型转换**：
  - **隐式转换**：不同类型混算时会发生整型提升和算术转换（如 `int` 与 `double` 运算转为 `double`）。需要特别警惕**有符号数与无符号数混算**：有符号负数会被转换成极大的无符号正数，导致比较结果出乎意料。
  - **显式强转**：使用 `(目标类型)表达式` 主动转换，例如 `(double)a / b` 避免整除截断。
- **常量表示**：
  - `#define PI 3.14159`：预处理阶段的纯文本替换，无类型、不占运行期内存、不遵循作用域规则。
  - `const double pi = 3.14159;`：具有明确类型和作用域的只读变量（在 C 语言中不能用作数组定长维度，但在指针参数与防误改场景更安全）。

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

#define MAX_LEN 100

int main(void) {
    const double tax_rate = 0.08;
    int32_t count = 7;
    bool ok = true;

    double avg1 = count / 2;           // 整数除法先得 3，再转 double -> 3.0
    double avg2 = (double)count / 2;   // 强转后按浮点除法计算 -> 3.5

    printf("sizeof(int)=%zu, sizeof(double)=%zu\n", sizeof(int), sizeof(double));
    printf("avg1=%.1f, avg2=%.1f, ok=%d, tax=%.2f\n", avg1, avg2, ok, tax_rate);
    return 0;
}
```

#### 1.3 运算符与表达式

C 语言的运算符丰富且简洁，理解求值规则能避免大量隐蔽 Bug：

- **算术运算符（`+ - * / %`）**：整数相除向零截断（`-7 / 2 == -3`）；取模 `%` 仅适用于整数，结果符号与被除数一致（`-7 % 2 == -1`）。
- **关系与逻辑运算符（`== != < > <= >=`、`&& || !`）**：关系/逻辑结果只返回 `1`（真）或 `0`（假）。`&&` 和 `||` 具有**短路求值**特性——左操作数已经能决定整体真假时，右操作数根本不会执行，常用来做空指针防御（如 `p != NULL && *p > 0`）。
- **位运算符（`& | ^ ~ << >>`）**：直接操作整数二进制位，常用于标志位管理、掩码提取与底层硬件交互。注意：对负数左移或移位位数大于等于类型位宽属于未定义行为。
- **自增与自减（`++`、`--`）**：前置（`++i`）先自增再返回新值；后置（`i++`）先返回旧值再自增。切勿在同一条表达式里对同一变量多次自增（如 `i++ + ++i`），其求值顺序未定义。
- **条件（三目）运算符**：`cond ? expr1 : expr2`，适合简单的二选一表达式。
- **优先级原则**：单目运算符 > 算术 > 移位 > 关系 > 位运算 > 逻辑 > 条件 > 赋值 > 逗号。**位运算符（如 `&`）的优先级低于比较运算符（`==`）**，因此判断奇偶必须写 `(x & 1) == 0`，而不是 `x & 1 == 0`。不确定优先级时一律加括号。

```c
#include <stdio.h>

int main(void) {
    int a = 5;
    int b = a++;       // b = 5, a 变为 6
    int c = ++a;       // a 先变为 7, c = 7

    int flags = 0x05;  // 二进制 0101
    flags |= (1 << 1); // 将第 1 位置 1 -> 0x07 (二进制 0111)
    flags &= ~(1 << 2);// 将第 2 位清 0 -> 0x03 (二进制 0011)
    int is_odd = (a & 1) == 1;

    int x = 0;
    if (x != 0 && 10 / x > 1) { // x != 0 为假，短路跳过 10 / x，不会除零崩溃
        printf("ok\n");
    }

    int max_val = (b > c) ? b : c;
    printf("a=%d b=%d c=%d flags=%d is_odd=%d max=%d\n", a, b, c, flags, is_odd, max_val);
    return 0;
}
```

#### 1.4 流程控制语句

程序默认自上而下顺序执行，流程控制语句用于实现分支选择与重复迭代：

- **`if / else if / else`**：C 语言中任何非零值都被视为“真”，只有 `0` 为“假”。建议无论分支体是一行还是多行都加上 `{}`，避免悬空 `else` 问题。
- **`switch / case`**：适用于基于单个**整型或枚举表达式**的多路等值分支。每个 `case` 标签后必须使用常量表达式；执行匹配后会继续向下“贯穿（fall-through）”，直到遇到 `break` 或 `switch` 结束，因此通常每个分支末尾都要写 `break`。
- **三种循环对比**：
  - `for (初始化; 条件; 步进)`：迭代次数明确、需要循环计数器时首选（C99 起支持在 `for` 内声明循环变量）。
  - `while (条件)`：先判断条件再执行，适合循环次数未知的场景（如读文件、链表遍历）。
  - `do { ... } while (条件);`：先执行一次再判断，适合“至少执行一次”的交互菜单或校验循环。
- **跳转控制**：`break` 跳出当前所在的最内层循环或 `switch`；`continue` 跳过本轮循环剩余语句直接进入下一轮；`goto` 可直接跳转到同函数内的标签，日常应避免滥用，仅在多层嵌套循环跳出或集中释放资源时谨慎使用。

```c
#include <stdio.h>

int main(void) {
    int op = 2;
    switch (op) {
        case 1:
            printf("新建\n");
            break;
        case 2:
            printf("保存\n");
            break;
        default:
            printf("无效选项\n");
            break;
    }

    // 计算 1~10 中所有奇数的和，遇到 9 时提前结束
    int sum = 0;
    for (int i = 1; i <= 10; i++) {
        if (i == 9) {
            break;
        }
        if (i % 2 == 0) {
            continue;
        }
        sum += i;
    }
    printf("sum = %d\n", sum); // 1 + 3 + 5 + 7 = 16
    return 0;
}
```

#### 1.5 基础格式化输入输出

`<stdio.h>` 提供了 `printf`（格式化输出到标准输出）和 `scanf`（从标准输入格式化读取）。

| 格式说明符          | `printf` 对应类型                    | `scanf` 对应类型                         | 说明                                             |
| ------------------- | -------------------------------------- | ------------------------------------------ | ------------------------------------------------ |
| `%d` / `%u`     | `int` / `unsigned int`             | `int *` / `unsigned int *`             | 十进制有符号/无符号整数                          |
| `%lld` / `%llu` | `long long` / `unsigned long long` | `long long *` / `unsigned long long *` | 64 位整数                                        |
| `%f`              | `float` 或 `double`                | **`float *`**                      | `printf` 中 `float` 会默认提升为 `double`  |
| `%lf`             | `double`（C99 起允许）               | **`double *`**                     | `scanf` 读 `double` **必须**用 `%lf` |
| `%c` / `%s`     | 字符 / 字符串                          | `char *` / `char *`                    | `%s` 遇空白符停止，不检查缓冲区上限            |
| `%zu` / `%p`    | `size_t` / `void *`                | `size_t *` / `void **`                 | 打印大小与内存地址                               |

**使用要点：**

- `scanf` 需要修改外部变量的值，因此必须传入变量地址（`&x`）；数组名本身可退化为地址，故 `%s` 直接传数组名即可，且建议指定最大读取宽度（如 `%31s`）防止缓冲区溢出。
- `scanf` 读取 `%d`、`%lf`、`%s` 时会自动跳过前导空白符（空格、Tab、回车），但 **`%c` 不会跳过空白符** ，容易误读上一次输入留下的 `'\n'`。在 `%c` 前加一个空格（`" %c"`）即可跳过所有前导空白。
- `scanf` 返回成功匹配的变量个数，遇到文件结束返回 `EOF`，循环读多组数据时可写 `while (scanf("%d", &x) == 1)`。

```c
#include <stdio.h>

int main(void) {
    int age = 0;
    double score = 0.0;
    char grade = '\0';

    // 例如输入: 20 93.5 A
    if (scanf("%d %lf %c", &age, &score, &grade) == 3) {
        printf("age=%d, score=%.2f, grade=%c\n", age, score, grade);
    }
    return 0;
}
```

#### 1.6 预处理指令

预处理器在编译之前按行扫描源码，执行文本级操作：

- **文件包含 `#include`**：`#include <xxx.h>` 优先在系统标准库目录查找；`#include "xxx.h"` 优先在当前源文件所在目录查找，再查系统目录。
- **宏定义 `#define`**：带参宏本质上是文本替换，不会做类型检查，也不会先求值再传参。因此**每个参数以及整个替换体都必须用括号包裹**，并避免向宏传入带副作用的实参（如 `SQUARE(i++)` 会导致 `i++` 被执行两次）。
- **条件编译与头文件保护**：多文件项目中同一个头文件可能被间接包含多次，使用 `#ifndef / #define / #endif`（Include Guard）可以防止结构体、类型等重复定义报错。

```c
#ifndef MATH_UTILS_H
#define MATH_UTILS_H

#define SQUARE(x) ((x) * (x))  // 不加括号时 SQUARE(1 + 2) 会展开成 1 + 2 * 1 + 2

#ifdef DEBUG
    #define LOG_INT(v) printf("[DEBUG] %s = %d\n", #v, (v))
#else
    #define LOG_INT(v) ((void)0)
#endif

#endif
```

---

### 2. 数组

#### 2.1 一维数组的定义、内存布局与初始化

数组用于存放一组**类型相同、数量固定**的数据。在内存中，数组的所有元素紧挨着**连续存放**，假设首元素地址为 `base`，每个元素占 `S` 字节，那么第 `i` 个元素（下标从 `0` 开始）的地址就是 `base + i * S`，因此数组支持 $O(1)$ 随机访问。

**初始化与边界规则：**

- **初始化方式**：
  - 完全初始化：`int a[4] = {10, 20, 30, 40};`
  - 部分初始化：`int b[5] = {1, 2};`——未显式赋值的剩余元素会被自动初始化为 `0`（因此 `int zero[100] = {0};` 是最常见的清零写法）。
  - 省略长度：`int c[] = {1, 2, 3};`——编译器自动根据初始化列表元素个数推导长度为 `3`。
- **未初始化的区别**：函数内部定义的局部数组如果不初始化，内容是内存残留的随机垃圾值；全局数组或 `static` 静态数组默认全为 `0`。
- **越界风险**：C 语言为了性能**不做数组下标越界检查**。长度为 `N` 的数组有效下标是 `0` 到 `N - 1`，访问 `a[N]` 或 `a[-1]` 会破坏相邻内存或引发段错误（Segmentation Fault）。
- **长度计算**：在定义数组的同一作用域内，可用 `sizeof(a) / sizeof(a[0])` 计算元素个数；但一旦数组作为参数传入函数，它会退化为指针，该公式将不再有效。

```c
#include <stdio.h>

int main(void) {
    int scores[5] = {88, 92, 76}; // 后两个元素自动补 0
    size_t n = sizeof(scores) / sizeof(scores[0]);

    int sum = 0;
    for (size_t i = 0; i < n; i++) {
        sum += scores[i];
    }
    printf("元素个数=%zu, 总和=%d\n", n, sum);
    return 0;
}
```

#### 2.2 二维数组与多维数组

二维数组常用于表示矩阵或表格，语法形式为 `类型 数组名[行数][列数]`。从本质上说，C 语言的二维数组是 **“元素为一维数组的数组”** ，在内存中按 **行优先（Row-major）** 顺序连续展开——第 0 行全部元素紧接着第 1 行全部元素。

- **初始化**：可以按行用嵌套花括号分组，也可以平铺按行顺序填充；不足部分同样自动补 `0`。
- **维度省略规则**：初始化时**第一维（行数）可以省略**，由编译器推算，但**第二维及以后的列数绝不可省略**，因为编译器需要知道每行有多少列，才能算出 `mat[i][j]` 的内存偏移量 `i * cols + j`。
- **遍历效率**：因为按行连续存放，嵌套循环时**外层遍历行、内层遍历列**能更好利用 CPU 缓存（空间局部性）。

```c
#include <stdio.h>

int main(void) {
    int mat[][3] = {
        {1, 2, 3},
        {4, 5}       // mat[1][2] 自动补 0
    };
    size_t rows = sizeof(mat) / sizeof(mat[0]);
    size_t cols = sizeof(mat[0]) / sizeof(mat[0][0]);

    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            printf("%d ", mat[i][j]);
        }
        printf("\n");
    }
    return 0;
}
```

#### 2.3 字符数组与 C 风格字符串

C 语言没有内置的字符串类型，所谓“C 字符串”实质上是**以空字符 `'\0'`（ASCII 码为 `0`）结尾的 `char` 数组**。所有标准字符串函数（如 `printf("%s")`、`strlen`、`strcpy`）都依靠扫描到 `'\0'` 来判断字符串结束；如果字符数组末尾漏掉 `'\0'`，字符串函数就会一直越界往后读内存。

**两个高频易混点：**

1. **字符数组 vs 字符串字面量指针**：
   - `char s1[] = "hello";`：在栈上开辟 6 字节数组并将 `"hello\0"` 拷贝进去，**内容可以修改**（如 `s1[0] = 'H'`）。
   - `const char *s2 = "hello";`：`s2` 只是一个指针，指向位于只读常量区的字符串字面量，**严禁修改其内容**（修改会触发未定义行为/崩溃），因此建议始终加上 `const`。
2. **`sizeof` vs `strlen`**：
   - `sizeof(s1)` 返回整个数组占用的字节数（包含结尾 `'\0'` 及未使用的缓冲区空间）。
   - `strlen(s1)`（位于 `<string.h>`）运行期逐字节计数，返回第一个 `'\0'` 之前的有效字符数。
3. **安全读入整行**：`scanf("%s", buf)` 遇到空格就会截断，且极易溢出；标准推荐用 `fgets(buf, sizeof(buf), stdin)` 按行安全读取（注意 `fgets` 会把换行符 `'\n'` 一并读入缓冲区，可按需手动替换为 `'\0'`）。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char word[16] = "hello";
    const char *readonly = "world";

    word[0] = 'H'; // 合法：字符数组可修改
    // readonly[0] = 'W'; // 错误：不能修改字符串字面量

    printf("word=%s, sizeof=%zu, strlen=%zu\n", word, sizeof(word), strlen(word));
    printf("readonly=%s\n", readonly);

    // 安全读取含空格的一行输入
    char line[64];
    if (fgets(line, sizeof(line), stdin) != NULL) {
        line[strcspn(line, "\n")] = '\0'; // 去掉末尾可能存在的换行符
        printf("读入行: [%s]\n", line);
    }
    return 0;
}
```

---

### 3. 函数

#### 3.1 函数的声明、定义与调用

函数是将特定逻辑封装成独立单元的基本手段，由**返回类型、函数名、形参列表、函数体**组成。

- **声明（函数原型）与定义分离**：编译器按从上到下的顺序分析代码。如果函数定义在调用点之后，或分散在多个 `.c` 文件中，就需要先写函数声明（通常放在 `.h` 头文件中）告诉编译器函数签名，再在 `.c` 文件中提供函数体定义。无参数函数在 C 中建议写作 `void foo(void)`（写空括号 `foo()` 在旧标准中表示参数列表未指定）。
- **调用栈帧机制**：每调用一次函数，系统在调用栈（Stack）上为其分配一块栈帧，用来存放形参、局部变量与返回地址；函数 `return` 返回后，栈帧自动销毁，其中的普通局部变量也随之失效。

```c
#include <stdio.h>

// 函数声明（原型）
int add(int a, int b);

int main(void) {
    int res = add(12, 30);
    printf("res = %d\n", res);
    return 0;
}

// 函数定义
int add(int a, int b) {
    return a + b;
}
```

#### 3.2 参数传递机制

C 语言中的参数传递**严格只有值传递（Pass by Value）**——调用函数时，实参的值会被复制一份存入形参中，函数内对形参的修改不会影响外部实参。

如果希望函数内部修改外部变量的值，需要把**外部变量的地址**作为值传进去（即用指针作为形参），在函数内通过解引用 `*p` 间接修改原变量。这种技巧常被称为“模拟址传递”。如果函数只需要读取指针指向的数据而不修改它，应使用 `const` 修饰形参。

```c
#include <stdio.h>

// 值传递：仅交换形参副本，无法改变外部变量
void swap_wrong(int a, int b) {
    int tmp = a;
    a = b;
    b = tmp;
}

// 传入地址：通过指针修改调用者的数据
void swap_ok(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int main(void) {
    int x = 3, y = 8;
    swap_wrong(x, y);
    printf("swap_wrong 后: x=%d, y=%d\n", x, y); // 3, 8

    swap_ok(&x, &y);
    printf("swap_ok 后:    x=%d, y=%d\n", x, y); // 8, 3
    return 0;
}
```

#### 3.3 数组作为函数参数

数组作为实参传入函数时，不会拷贝整个数组，而是发生**数组退化（Array Decay）**：数组名自动退化为指向首元素的指针。因此：

- 形参写成 `int arr[]`、`int arr[10]` 与 `int *arr` 在编译器看来**完全等价**。
- 函数内部无法再通过 `sizeof(arr)` 得知原数组长度（`sizeof(arr)` 得到的是指针本身的大小，如 8 字节），所以**必须额外显式传入数组长度 `size_t n`**。
- 二维数组传参时，第一维可省略，但**列数必须保留**（`int mat[][3]` 等价于数组指针 `int (*mat)[3]`）。

```c
#include <stdio.h>

int find_max(const int arr[], size_t n) {
    int max_val = arr[0];
    for (size_t i = 1; i < n; i++) {
        if (arr[i] > max_val) {
            max_val = arr[i];
        }
    }
    return max_val;
}

int sum_matrix(int mat[][3], size_t rows) {
    int total = 0;
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < 3; j++) {
            total += mat[i][j];
        }
    }
    return total;
}

int main(void) {
    int a[] = {4, 19, 7, 12};
    int m[2][3] = {{1, 2, 3}, {4, 5, 6}};
    printf("max=%d, mat_sum=%d\n", find_max(a, 4), sum_matrix(m, 2));
    return 0;
}
```

#### 3.4 作用域、生命周期与 `static`

理解变量和函数的可见范围（作用域）与存在时间（生命周期），是组织多文件项目的基础：

| 类别                       | 存储区域            | 作用域                                         | 生命周期                               |
| -------------------------- | ------------------- | ---------------------------------------------- | -------------------------------------- |
| 普通局部变量（`auto`）   | 栈区                | 定义它的 `{}` 代码块内                       | 进入代码块创建，离开即销毁             |
| `static` 局部变量        | 静态存储区          | 定义它的 `{}` 代码块内                       | 整个程序运行期，**仅初始化一次** |
| 普通全局变量               | 静态存储区          | 整个程序（其他文件用 `extern` 声明即可访问） | 整个程序运行期                         |
| `static` 全局变量 / 函数 | 静态存储区 / 代码区 | **仅限当前源文件**（内部链接）           | 整个程序运行期                         |

```c
#include <stdio.h>

// 仅当前源文件可见的内部辅助函数
static int next_id(void) {
    static int id = 0; // 只在首次进入时初始化为 0，后续调用保留上次结果
    return ++id;
}

int main(void) {
    printf("%d %d %d\n", next_id(), next_id(), next_id()); // 输出: 1 2 3
    return 0;
}
```

#### 3.5 递归函数

函数直接或间接调用自身称为递归。编写正确的递归必须满足两个条件：

1. **终止条件（基例，Base Case）**：规模足够小时直接返回结果，不再递归。
2. **收敛递推关系**：每次递归调用必须把问题规模严格缩小，逐步逼近终止条件。

每次递归都会压入新的栈帧，若递归层数过深会导致**栈溢出（Stack Overflow）**，且像朴素斐波那契递归存在大量重复子问题（指数级耗时），工程中需根据场景改写为迭代或配合记忆化优化。

```c
#include <stdio.h>

// 递归求阶乘 n!
unsigned long long factorial(unsigned int n) {
    if (n <= 1) {
        return 1; // 终止条件
    }
    return n * factorial(n - 1); // 向基例收敛
}

// 欧几里得算法递归求最大公约数
int gcd(int a, int b) {
    return (b == 0) ? a : gcd(b, a % b);
}

int main(void) {
    printf("5! = %llu, gcd(48, 18) = %d\n", factorial(5), gcd(48, 18));
    return 0;
}
```

#### 3.6 函数指针与回调机制

函数编译后同样位于内存（代码区）中，函数名在表达式中会自动转为该函数的入口地址。**函数指针**用来保存函数地址，它允许把“算法策略/比较规则”作为参数传递给另一个函数，即 **回调函数（Callback）** 机制（如标准库 `qsort`）。

声明语法为 `返回类型 (*指针名)(形参类型列表)`，括号不可省略（否则 `int *f(int)` 会被解析成返回 `int *` 的函数）。通常用 `typedef` 为函数指针起别名以提高可读性。

```c
#include <stdio.h>

typedef int (*BinaryOp)(int, int);

int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

// 将函数指针作为回调参数传入
int compute(int x, int y, BinaryOp op) {
    return op(x, y);
}

int main(void) {
    printf("add: %d\n", compute(6, 7, add));
    printf("mul: %d\n", compute(6, 7, mul));
    return 0;
}
```

---

### 4. 指针

#### 4.1 指针的本质与基本操作

计算机内存按字节编址，每个字节都有唯一编号（地址）。**指针就是专门用来存放内存地址的变量**。声明 `int *p = &x;` 包含三层含义：

1. `p` 本身是一个变量（在 64 位系统下占 8 字节），存的是变量 `x` 的首地址。
2. `&` 是取地址运算符，`*`（在表达式中）是解引用运算符，通过 `*p` 可以读写 `p` 指向的那个对象。
3. 指针前的类型（如 `int`）至关重要——它告诉编译器**解引用时读写几个字节**，以及**指针做加减运算时的步长**。

**必须严防两类危险指针：**

- **野指针**：声明后未初始化的指针，里面存着随机地址，解引用极易崩溃或破坏内存。若暂无指向目标，应初始化为 `NULL`。
- **悬空指针**：指针指向的对象已经销毁（例如返回了局部变量的指针，或 `free` 释放后未置空），继续访问属于未定义行为。

```c
#include <stdio.h>

int main(void) {
    int val = 42;
    int *p = &val;   // p 保存 val 的地址

    printf("val地址=%p, p的值=%p, *p=%d\n", (void *)&val, (void *)p, *p);
    *p = 100;        // 通过指针修改 val
    printf("修改后 val=%d\n", val);

    int *empty = NULL;
    if (empty != NULL) { // 解引用前检查空指针
        printf("%d\n", *empty);
    }
    return 0;
}
```

#### 4.2 指针运算与数组的关系

指针支持有限的算术运算，其步长以指向元素的类型为基准：

- `p + k` 向前偏移 **`k * sizeof(*p)` 字节**（例如 `int *p` 执行 `p + 1` 地址实际加 4）。
- 指向同一数组元素的两个指针相减 `p2 - p1`，得到的是它们之间相隔的**元素个数**（类型为 `ptrdiff_t`）。

**数组名与指针的联系和区别：**

- 在大多数表达式中，数组名 `a` 退化为指向首元素的指针 `&a[0]`，下标运算 `a[i]` 在语言定义上严格等价于 `*(a + i)`。
- 但数组名**不是指针变量**：不能对数组名赋值（`a++` 非法）；且在 `sizeof(a)`（整个数组大小）和 `&a`（类型为指向整个数组的指针 `int (*)[N]`）中数组名不会退化。

**易混区分：指针数组 vs 数组指针**（下标 `[]` 优先级高于 `*`）：

- `int *arr[3]`：**指针数组**，本质是数组，里面存放 3 个 `int *` 指针（如 `char *argv[]`）。
- `int (*p)[3]`：**数组指针**，本质是指针，指向一个包含 3 个 `int` 的一维数组（常用于指向二维数组的某一行）。

```c
#include <stdio.h>

int main(void) {
    int a[4] = {10, 20, 30, 40};
    // 用指针半开区间 [begin, end) 遍历数组
    for (int *p = a; p < a + 4; p++) {
        printf("%d ", *p);
    }
    printf("\n");

    // 数组指针指向二维数组的行
    int mat[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int (*row_ptr)[3] = mat;       // 指向第 0 行
    printf("mat[1][2] = %d\n", (*(row_ptr + 1))[2]); // 6
    return 0;
}
```

#### 4.3 `const` 指针与 `void *` 通用指针

区分 `const` 修饰的是指针指向的数据还是指针本身，只需看 **`const` 出现在 `*` 的左侧还是右侧**：

| 写法                                      | 名称               | 能否修改 `*p`（数据） | 能否修改 `p`（指向） | 典型用途               |
| ----------------------------------------- | ------------------ | ----------------------- | ---------------------- | ---------------------- |
| `const int *p`（等价 `int const *p`） | 指向常量的指针     | 不能                    | 能                     | 函数只读参数（最常用） |
| `int *const p`                          | 指针常量           | 能                      | 不能                   | 固定绑定某一对象       |
| `const int *const p`                    | 指向常量的指针常量 | 不能                    | 不能                   | 完全只读绑定           |

**`void *` 通用指针**：可以隐式接收任何对象类型的指针地址，用于编写类型无关的底层接口（如 `malloc`、`memcpy`、`qsort`）。但由于编译器不知道它指向的数据占多少字节，**不能对 `void *` 直接解引用或做指针算术**，使用前必须强转回具体类型的指针。

```c
#include <stdio.h>

void print_value(const void *ptr, char type) {
    if (type == 'i') {
        printf("%d\n", *(const int *)ptr);
    } else if (type == 'd') {
        printf("%.2f\n", *(const double *)ptr);
    }
}

int main(void) {
    int x = 10, y = 20;
    const int *p1 = &x;      // 不能 *p1 = 30，但可以 p1 = &y
    p1 = &y;

    int *const p2 = &x;      // 可以 *p2 = 30，但不能 p2 = &y
    *p2 = 30;

    double d = 3.14;
    print_value(p1, 'i');    // 20
    print_value(&d, 'd');    // 3.14
    return 0;
}
```

#### 4.4 多级指针

指针变量自身也占用内存、也有地址，指向指针的指针称为**二级指针**（`int **pp`）。

核心应用场景是：**当函数需要修改外部某个一级指针本身的指向时**（因为 C 是值传递，只传 `int *p` 只能改 `*p`，改不了 `p` 本身）。例如在函数内为外部指针动态分配内存，或修改单链表的头指针。

```c
#include <stdio.h>
#include <stdlib.h>

// 通过二级指针把新分配的堆地址写回调用者的指针变量
int alloc_ints(int **out_ptr, size_t n) {
    int *buf = malloc(n * sizeof(int));
    if (buf == NULL) {
        return -1;
    }
    for (size_t i = 0; i < n; i++) {
        buf[i] = (int)(i + 1) * 10;
    }
    *out_ptr = buf;
    return 0;
}

int main(void) {
    int *arr = NULL;
    if (alloc_ints(&arr, 3) == 0) {
        printf("%d %d %d\n", arr[0], arr[1], arr[2]);
        free(arr);
        arr = NULL;
    }
    return 0;
}
```

#### 4.5 动态内存管理（堆区）

程序运行时的内存大致可分为四块：**代码区**（指令与常量）、**全局/静态区**（全局与静态变量）、**栈区**（局部变量，空间较小、自动回收）、**堆区**（空间大，由程序员手动申请与释放）。

当数据大小在运行期才能确定，或数据的生命周期需要跨越函数调用时，必须使用 `<stdlib.h>` 提供的堆内存管理函数：

| 函数                                          | 作用                                       | 注意点                                                                           |
| --------------------------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------- |
| `void *malloc(size_t size)`                 | 分配 `size` 字节未初始化内存             | 失败返回 `NULL`，内存内容为随机值                                              |
| `void *calloc(size_t n, size_t size)`       | 分配 `n * size` 字节并**全部清零** | 适合需要初始全零的数组                                                           |
| `void *realloc(void *ptr, size_t new_size)` | 调整已分配块大小（可能搬迁并拷贝原数据）   | **必须用临时指针接返回值**，避免失败返回 `NULL` 时覆盖原指针导致内存泄漏 |
| `void free(void *ptr)`                      | 释放堆内存（`free(NULL)` 安全无操作）    | 释放后立即置 `ptr = NULL` 防止悬空指针                                         |

**四大经典堆内存错误**：内存泄漏（申请未释放）、悬空指针（释放后继续读写）、重复释放（同一块内存 `free` 两次）、堆越界（写入超出申请范围，破坏堆管理元数据）。

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    size_t n = 4;
    int *p = calloc(n, sizeof(int)); // 分配 4 个 int 并清零
    if (p == NULL) {
        return EXIT_FAILURE;
    }
    for (size_t i = 0; i < n; i++) {
        p[i] = (int)(i + 1);
    }

    // 安全扩容到 8 个 int
    size_t new_n = 8;
    int *tmp = realloc(p, new_n * sizeof(int));
    if (tmp == NULL) {
        free(p); // 扩容失败时原内存依然有效，记得释放
        return EXIT_FAILURE;
    }
    p = tmp;
    for (size_t i = n; i < new_n; i++) {
        p[i] = (int)(i + 1);
    }

    for (size_t i = 0; i < new_n; i++) {
        printf("%d ", p[i]);
    }
    printf("\n");

    free(p);
    p = NULL; // 防悬空
    return 0;
}
```

---

### 5. 结构体

#### 5.1 结构体的定义、初始化与访问

数组要求所有元素类型一致，而现实中的实体（如学生、坐标点、数据包）往往由多种不同类型属性组成。 **结构体（`struct`）** 允许把多个不同类型的成员打包成一个新的自定义复合类型。

- **类型名简化**：在 C 语言中，单独定义 `struct Point { ... };` 后声明变量必须带 `struct` 关键字（`struct Point p;`）；通常配合 `typedef` 起别名，使其像内置类型一样直接使用。
- **初始化**：支持按声明顺序初始化，也支持 C99 **指定成员初始化**（如 `{.y = 20, .x = 10}`），未指定的成员自动补 `0`。
- **成员访问**：普通结构体变量用点运算符 `.`（`p.x`）；结构体指针用箭头运算符 `->`（`ptr->x` 等价于 `(*ptr).x`）。
- **整体操作**：同类型结构体之间**可以直接用 `=` 整体赋值**（按字节拷贝所有成员），但**不能直接用 `==` 判等**（结构体内部可能含有未初始化的填充字节，需逐成员比较）。

```c
#include <stdio.h>

typedef struct {
    int id;
    char name[32];
    double score;
} Student;

int main(void) {
    Student s1 = {.id = 1001, .name = "Alice", .score = 95.5};
    Student s2 = s1; // 结构体整体赋值

    Student *ptr = &s2;
    ptr->score = 98.0; // 等价于 (*ptr).score = 98.0

    printf("s1: %d %s %.1f\n", s1.id, s1.name, s1.score);
    printf("s2: %d %s %.1f\n", ptr->id, ptr->name, ptr->score);
    return 0;
}
```

#### 5.2 结构体数组与结构体传参

结构体数组常用于存储批量同类记录。当结构体作为函数参数传递时，如果直接按值传递，每次调用都会把整个结构体拷贝一份压栈，结构较大时开销明显且无法修改外部对象。因此工程中的通行做法是：**传递结构体指针**；若函数只读不改，则声明为 `const StructType *`。

```c
#include <stdio.h>

typedef struct {
    char name[16];
    int score;
} Record;

void print_record(const Record *r) {
    printf("%s: %d\n", r->name, r->score);
}

void add_bonus(Record *r, int bonus) {
    r->score += bonus;
}

int main(void) {
    Record list[2] = {{"Tom", 80}, {"Jerry", 90}};
    add_bonus(&list[0], 5);
    for (size_t i = 0; i < 2; i++) {
        print_record(&list[i]);
    }
    return 0;
}
```

#### 5.3 结构体内存对齐

结构体占用的总字节数**往往大于各成员大小之和**。这是因为现代 CPU 按字长对齐地址读取内存效率最高（部分架构甚至不允许非对齐访问），编译器会在成员之间及结构体末尾自动插入**填充字节（Padding）**。

**两条核心对齐规则（以默认对齐为例）：**

1. **成员偏移对齐**：每个成员相对于结构体首地址的偏移量，必须是该成员自身对齐数（通常为 `sizeof(成员)`）的整数倍。
2. **整体大小对齐**：结构体总大小必须是所有成员中**最大对齐数**的整数倍。

因此，**将成员按类型大小从大到小（或从小到大）集中排列**，可以有效减少填充字节，节省内存。

```c
#include <stdio.h>
#include <stddef.h>

// 偏移: a@0 (1B) + 3B填充 + b@4 (4B) + c@8 (1B) + 3B尾部填充 => 共 12 字节
struct LooseLayout {
    char a;
    int  b;
    char c;
};

// 偏移: b@0 (4B) + a@4 (1B) + c@5 (1B) + 2B尾部填充 => 共 8 字节
struct CompactLayout {
    int  b;
    char a;
    char c;
};

int main(void) {
    printf("LooseLayout   size=%zu (b offset=%zu)\n",
           sizeof(struct LooseLayout), offsetof(struct LooseLayout, b));
    printf("CompactLayout size=%zu (c offset=%zu)\n",
           sizeof(struct CompactLayout), offsetof(struct CompactLayout, c));
    return 0;
}
```

#### 5.4 自引用结构体

结构体不能直接包含自身类型的实体成员（否则大小无穷大，无法编译），但可以包含**指向自身类型的指针**（因为指针大小固定）。这是构建链表、二叉树、图等动态数据结构的基础。

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next; // 此时 typedef 别名尚未生效，必须写 struct Node *
} Node;

Node *push_front(Node *head, int val) {
    Node *node = malloc(sizeof(Node));
    if (node == NULL) return head;
    node->data = val;
    node->next = head;
    return node;
}

int main(void) {
    Node *head = NULL;
    head = push_front(head, 10);
    head = push_front(head, 20);
    head = push_front(head, 30);

    for (Node *cur = head; cur != NULL; cur = cur->next) {
        printf("%d -> ", cur->data);
    }
    printf("NULL\n");

    // 逐节点释放内存
    while (head != NULL) {
        Node *next = head->next;
        free(head);
        head = next;
    }
    return 0;
}
```

#### 5.5 联合体（`union`）与枚举（`enum`）

- **联合体（共用体 `union`）**：语法类似结构体，但**所有成员共享同一块内存起始地址**，总大小至少等于最大成员的大小（并满足对齐）。同一时刻只应读取最近一次写入的那个成员。典型用途：节省互斥字段的内存、网络协议/硬件寄存器多视角解析、检测机器字节序（大小端）。
- **枚举（`enum`）**：给一组离散的整型常量赋予可读名称。默认首项为 `0`，后续依次加 `1`，也可以手动指定任意整数值。常用于状态码、菜单选项与状态机。

```c
#include <stdio.h>
#include <stdint.h>

union EndianCheck {
    uint32_t word;
    uint8_t  bytes[4];
};

enum HttpStatus {
    HTTP_OK = 200,
    HTTP_NOT_FOUND = 404,
    HTTP_SERVER_ERR = 500
};

int main(void) {
    union EndianCheck ec;
    ec.word = 0x01020304;
    // 低地址存放低位字节 0x04 为小端序（Little-Endian）
    printf("最低地址字节: 0x%02x (%s端序)\n",
           ec.bytes[0], ec.bytes[0] == 0x04 ? "小" : "大");

    enum HttpStatus st = HTTP_OK;
    printf("status = %d\n", st);
    return 0;
}
```

---

### 6. 常用库函数

#### 6.1 C 标准库头文件地图

| 头文件                          | 核心职责                                   | 高频代表                                                                 |
| ------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------ |
| `<stdio.h>`                   | 标准输入输出、文件流                       | `printf`, `scanf`, `fgets`, `fopen`, `fread`                   |
| `<string.h>`                  | C 字符串与原始内存块操作                   | `strlen`, `strcpy`, `strcmp`, `memset`, `memcpy`, `memmove`  |
| `<stdlib.h>`                  | 堆内存、数值转换、随机数、排序与退出       | `malloc`, `free`, `strtol`, `rand`, `qsort`, `abs`, `exit` |
| `<ctype.h>`                   | 单字符分类判断与大小写转换                 | `isalpha`, `isdigit`, `isspace`, `tolower`, `toupper`          |
| `<math.h>`                    | 常用数学运算（Linux GCC 常需链接 `-lm`） | `sqrt`, `pow`, `fabs`, `ceil`, `floor`, `round`, `log`     |
| `<time.h>`                    | 时间获取与随机数种子                       | `time`, `clock`                                                      |
| `<limits.h>` / `<stdint.h>` | 整型极值与固定宽度整型                     | `INT_MAX`, `INT_MIN`, `int64_t`                                    |
| `<assert.h>`                  | 调试期断言检查                             | `assert`                                                               |

#### 6.2 字符串与内存操作（`<string.h>`）

`<string.h>` 中的函数分为两大阵营：**`str*` 系列**面向以 `'\0'` 结尾的字符串，**`mem*` 系列**按指定字节数操作任意类型的内存块。

**常用字符串函数：**

- `strlen(s)`：返回不含 `'\0'` 的字符长度，时间复杂度 $O(n)$，循环条件中避免重复调用 `strlen(s)`。
- `strcpy(dst, src)` / `strncpy(dst, src, n)`：拷贝字符串，调用者需保证 `dst` 容量充足；注意 `strncpy` 在源串长度 $\ge n$ 时**不会自动补 `'\0'`**，需要手动置 `dst[n - 1] = '\0'`。
- `strcat(dst, src)` / `strncat(dst, src, n)`：将 `src` 追加到 `dst` 末尾。
- `strcmp(a, b)` / `strncmp(a, b, n)`：按无符号字符字典序比较。**相等返回 `0`**，`a < b` 返回负值，`a > b` 返回正值（切忌写成 `if (strcmp(a, b))` 来判断相等）。
- `strchr(s, ch)` / `strstr(s, sub)`：查找字符或子串首次出现的位置，找到返回指向该位置的指针，找不到返回 `NULL`。

**常用内存块函数：**

- `memset(ptr, val, bytes)`：将从 `ptr` 开始的 `bytes` 个**字节**全部设为 `(unsigned char)val`。**经典坑**：因为按字节填充，用它初始化 `int` 数组时只适合填 `0`（每字节 `0x00`）或 `-1`（每字节 `0xFF`，补码恰为 `-1`）；填 `1` 会得到 `0x01010101`（即 `16843009`）而非 `1`。
- `memcpy(dst, src, bytes)`：高速拷贝字节块，但要求源区与目标区**不能重叠**。
- `memmove(dst, src, bytes)`：支持源区与目标区**重叠**的安全拷贝（如数组内部元素整体右移）。
- `memcmp(a, b, bytes)`：逐字节比较两段内存。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char buf[32] = "hello";
    strcat(buf, ", world");
    printf("buf=%s, len=%zu\n", buf, strlen(buf));

    if (strcmp(buf, "hello, world") == 0) {
        char *pos = strstr(buf, "world");
        if (pos != NULL) {
            printf("找到子串，下标=%td\n", pos - buf);
        }
    }

    int nums[5];
    memset(nums, 0, sizeof(nums)); // 整块清零
    int src[5] = {1, 2, 3, 4, 5};
    memcpy(nums, src, sizeof(src));
    // 重叠移动：把 nums[0..2] 移动到 nums[1..3]
    memmove(nums + 1, nums, 3 * sizeof(int));
    printf("memmove 后: %d %d %d %d %d\n", nums[0], nums[1], nums[2], nums[3], nums[4]);
    return 0;
}
```

#### 6.3 字符分类与数学函数（`<ctype.h>`、`<math.h>`）

- **`<ctype.h>`**：提供 `isalpha`（字母）、`isdigit`（数字）、`isalnum`（字母或数字）、`isspace`（空白符）、`tolower`/`toupper`（大小写转换）。规范要求传入 `EOF` 或无符号字符值，因此传 `char` 变量时建议强转为 `(unsigned char)c`，防止负值字符引发未定义行为。
- **`<math.h>`**：提供 `sqrt`、`pow`、`fabs`（浮点绝对值；整型绝对值用 `<stdlib.h>` 中的 `abs`/`llabs`）、`ceil`（向上取整）、`floor`（向下取整）、`round`（四舍五入）等。

```c
#include <stdio.h>
#include <ctype.h>
#include <math.h>

int main(void) {
    char s[] = "C17 Note 42";
    int digits = 0;
    for (size_t i = 0; s[i] != '\0'; i++) {
        unsigned char ch = (unsigned char)s[i];
        if (isdigit(ch)) {
            digits++;
        } else if (islower(ch)) {
            s[i] = (char)toupper(ch);
        }
    }
    printf("转大写: %s, 数字个数: %d\n", s, digits);
    printf("sqrt(2)=%.4f, ceil(2.3)=%.0f, fabs(-3.5)=%.1f\n",
           sqrt(2.0), ceil(2.3), fabs(-3.5));
    return 0;
}
```

#### 6.4 通用工具与 `qsort`（`<stdlib.h>`、`<time.h>`）

- **字符串转数值**：`atoi("123")` 无法区分转换失败与合法的 `0`，推荐用 `strtol` / `strtod`，可以通过结束指针 `endptr` 检查是否合法转换。
- **伪随机数**：程序启动时调用一次 `srand((unsigned)time(NULL))` 设置种子，之后用 `rand()` 获取 `[0, RAND_MAX]` 伪随机整数；映射到闭区间 `[L, R]` 常用 `L + rand() % (R - L + 1)`。
- **通用排序 `qsort`**：原型为 `void qsort(void *base, size_t n, size_t elem_size, int (*cmp)(const void *, const void *))`。比较函数返回负值表示 `*a` 排在 `*b` 前面，返回正值表示排在后面，返回 `0` 表示相等。比较两个整数时推荐写 **`(x > y) - (x < y)`**，避免 `x - y` 发生有符号整型溢出。

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

// 升序比较器：用关系表达式差值防整数溢出
int cmp_int_asc(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y);
}

int main(void) {
    // 1. 字符串安全转整数
    char *end = NULL;
    long val = strtol("2026abc", &end, 10);
    printf("解析数值=%ld, 剩余字符=%s\n", val, end);

    // 2. 生成 [1, 100] 随机整数
    srand((unsigned)time(NULL));
    int r = 1 + rand() % 100;
    printf("随机数=%d\n", r);

    // 3. qsort 排序
    int arr[] = {30, -5, 12, 8, 12};
    size_t n = sizeof(arr) / sizeof(arr[0]);
    qsort(arr, n, sizeof(arr[0]), cmp_int_asc);
    for (size_t i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    return 0;
}
```

---

### 7. 文件操作

#### 7.1 文件流概念与打开/关闭

C 语言把外部文件抽象为统一的字节流，通过 `<stdio.h>` 中的 `FILE *` 指针管理内部缓冲区、当前读写位置和错误状态。程序启动时自动打开三个标准流：`stdin`（标准输入）、`stdout`（标准输出）、`stderr`（标准错误）。

文件操作的标准生命周期为：**打开（`fopen`）→ 判空检查 → 读写操作 → 关闭（`fclose`）**。若忘记 `fclose`，输出缓冲区中的数据可能尚未刷入磁盘，同时会造成操作系统文件描述符泄漏。

| 模式                           | 含义                     | 文件不存在时          | 文件已存在时                             |
| ------------------------------ | ------------------------ | --------------------- | ---------------------------------------- |
| `"r"`                        | 只读文本                 | 打开失败返回 `NULL` | 从文件头开始读                           |
| `"w"`                        | 只写文本                 | 创建新文件            | **清空原有全部内容**               |
| `"a"`                        | 追加写入文本             | 创建新文件            | 在文件末尾继续写                         |
| `"r+"`                       | 读写文本                 | 打开失败返回 `NULL` | 保留原内容，从头开始                     |
| `"w+"`                       | 读写文本                 | 创建新文件            | 清空原有全部内容                         |
| `"rb"` / `"wb"` / `"ab"` | 二进制只读 / 只写 / 追加 | 同上                  | 不做换行符（`\n` ↔ `\r\n`）自动转换 |

#### 7.2 文本文件读写

文本文件按可读字符存储，主要有三种粒度的读写接口：

- **字符级**：`fgetc(fp)` / `fputc(ch, fp)`。**重点**：接收 `fgetc` 返回值的变量必须是 **`int`** 而非 `char`，这样才能可靠区分 `EOF`（通常为 `-1`）与有效字节 `0xFF`。
- **行级**：`fgets(buf, size, fp)` / `fputs(str, fp)`，适合逐行读取日志和配置文件。
- **格式化级**：`fscanf(fp, ...)` / `fprintf(fp, ...)`，类似 `scanf`/`printf`，适合规整的表格/数值文本。

**避坑：不要写 `while (!feof(fp))`！** `feof(fp)` 只有在某次读操作**尝试越过文件末尾失败之后**才会变成真，用它作循环条件会导致文件最后一行被错误地处理两遍。正确写法是直接检查读函数的返回值（如 `fgets(...) != NULL`、`fscanf(...) == 字段数`、`fgetc(fp) != EOF`）。

```c
#include <stdio.h>

int main(void) {
    // 1. 写入文本文件
    FILE *out = fopen("scores.txt", "w");
    if (out == NULL) {
        perror("fopen write failed");
        return 1;
    }
    fprintf(out, "Alice 95\nBob 88\n");
    fclose(out);

    // 2. 逐行读取文本文件
    FILE *in = fopen("scores.txt", "r");
    if (in == NULL) {
        perror("fopen read failed");
        return 1;
    }
    char line[128];
    while (fgets(line, sizeof(line), in) != NULL) {
        printf("读取: %s", line);
    }
    fclose(in);
    return 0;
}
```

#### 7.3 二进制文件读写

文本读写需要把数字转换成十进制字符（例如 `double` 会损失精度且占空间），而**二进制读写**直接把内存中的原始字节原样写入磁盘或读回内存，速度快、体积紧凑且保真。

- `size_t fwrite(const void *ptr, size_t elem_size, size_t count, FILE *fp);`
- `size_t fread(void *ptr, size_t elem_size, size_t count, FILE *fp);`

两者返回值都是**实际成功读写的数据项个数**（而非字节数），调用后应与期望的 `count` 核对。打开二进制文件时务必加 `"b"` 标志（如 `"wb"`、`"rb"`），以保证在 Windows 平台上不会误把字节 `0x0A` 转换成 `0x0D 0x0A`。

```c
#include <stdio.h>

typedef struct {
    int id;
    double score;
} Item;

int main(void) {
    Item data[2] = {{1, 91.5}, {2, 87.25}};

    FILE *fp = fopen("items.bin", "wb");
    if (fp == NULL) {
        perror("fopen wb");
        return 1;
    }
    fwrite(data, sizeof(Item), 2, fp);
    fclose(fp);

    Item loaded[2] = {0};
    fp = fopen("items.bin", "rb");
    if (fp == NULL) {
        perror("fopen rb");
        return 1;
    }
    size_t n = fread(loaded, sizeof(Item), 2, fp);
    fclose(fp);

    for (size_t i = 0; i < n; i++) {
        printf("id=%d, score=%.2f\n", loaded[i].id, loaded[i].score);
    }
    return 0;
}
```

#### 7.4 文件随机定位与错误检测

每个打开的流内部维护一个“文件位置指针”，顺序读写会自动推进它，也可以手动跳转实现随机访问：

- `int fseek(FILE *fp, long offset, int origin)`：移动位置指针，`origin` 可选 `SEEK_SET`（文件开头）、`SEEK_CUR`（当前位置）、`SEEK_END`（文件末尾）。
- `long ftell(FILE *fp)`：返回当前位置距离文件开头的字节偏移量（结合 `fseek(fp, 0, SEEK_END)` 可测算文件字节大小）。
- `void rewind(FILE *fp)`：将位置指针重置到文件开头并清除错误标志。
- **状态检测**：当读函数返回 `NULL` 或 `EOF` 时，用 `feof(fp)` 判断是否正常到达文件尾，用 `ferror(fp)` 判断是否发生了真正的 IO 读写错误；`fflush(fp)` 用于强制将输出缓冲区内容立即刷写到磁盘。

```c
#include <stdio.h>

typedef struct {
    int id;
    double score;
} Item;

int main(void) {
    FILE *fp = fopen("items.bin", "rb");
    if (fp == NULL) {
        perror("fopen");
        return 1;
    }

    // 1. 获取文件总字节数
    fseek(fp, 0, SEEK_END);
    long file_size = ftell(fp);
    printf("文件大小: %ld 字节\n", file_size);

    // 2. 直接定位到第 2 条记录（下标 1）并读取
    fseek(fp, (long)(1 * sizeof(Item)), SEEK_SET);
    Item second;
    if (fread(&second, sizeof(Item), 1, fp) == 1) {
        printf("第2条记录: id=%d, score=%.2f\n", second.id, second.score);
    } else if (ferror(fp)) {
        perror("fread error");
    }

    fclose(fp);
    return 0;
}
```

---

## 第二部分：C++语法

### 8. 面向对象基础

#### 8.1 从 C 到 C++ 的关键基础语法

C++ 在兼容大部分 C 语法的基础上，引入了一批支撑面向对象与现代编程的基础特性：

- **命名空间（`namespace`）**：把标识符划分到不同逻辑空间，避免大型项目中的全局命名冲突。标准库全部位于 `std` 命名空间内，使用作用域解析运算符 `::` 访问（如 `std::cout`）。在 `.h` 头文件中应避免写 `using namespace std;`，防止污染所有包含该头文件的代码。
- **函数重载与默认参数**：同一作用域内允许多个函数同名，只要**形参列表（个数、类型或顺序）不同**即可（仅返回类型不同无法构成重载）。默认参数必须**从右向左连续设置**，且若声明与定义分离，默认参数通常只写在声明处。
- **`new` / `delete` 与 `nullptr`**：`new` 不仅分配堆内存，还会**自动调用对象的构造函数**；`delete` 会先**调用析构函数**再释放内存（这是它与 `malloc`/`free` 的本质区别）。单个对象配对 `new` / `delete`，动态数组必须配对 `new[]` / `delete[]`。空指针统一使用类型安全的 `nullptr` 替代 `NULL`。
- **类型推导 `auto`**：由编译器根据初始化表达式在编译期自动推导出变量类型，常用于简化复杂的迭代器或容器类型书写。

```cpp
#include <iostream>

namespace math_ext {
    int add(int a, int b, int c = 0) { return a + b + c; }
    double add(double a, double b)   { return a + b; }
}

int main() {
    auto sum1 = math_ext::add(1, 2);        // 推导出 int -> 3
    auto sum2 = math_ext::add(1.5, 2.5);    // 重载匹配 double -> 4.0
    std::cout << sum1 << ", " << sum2 << '\n';

    int *arr = new int[3]{10, 20, 30};
    std::cout << arr[0] << ' ' << arr[2] << '\n';
    delete[] arr;
    arr = nullptr;
    return 0;
}
```

#### 8.2 引用（Reference）

**引用**是 C++ 引入的核心概念，本质上是为已存在的变量起一个**别名（Alias）**——对引用的读写与操作原变量完全等价，不产生额外的对象拷贝（底层通常由编译器借助常量指针实现，但语法更安全简洁）。

**左值引用的三条硬规则：**

1. **定义时必须初始化**：不能先声明再绑定（`int &r;` 非法）。
2. **不能为空**：引用必须绑定到合法对象，不存在“空引用”。
3. **一旦绑定不可改绑**：后续对引用执行 `r = y;` 是在修改所绑定变量的值，而不是让 `r` 改指 `y`。

**引用与指针对比：**

| 对比维度     | 引用（`T &`）                | 指针（`T *`）                        |
| ------------ | ------------------------------ | -------------------------------------- |
| 初始化要求   | 声明时必须绑定已有对象         | 可以不初始化或初始化为 `nullptr`     |
| 能否重新指向 | 不能                           | 可以随时指向其他同类型对象             |
| 访问语法     | 直接使用，无需解引用           | 需通过 `*p` / `p->` 显式解引用     |
| 多级嵌套     | 无“引用的引用”               | 支持二级及多级指针（`T **`）         |
| 典型用途     | 函数参数、返回值、范围 `for` | 可选空目标、动态数据结构、C 接口互操作 |

**高频用法与注意点：**

- **常量引用（`const T &`）**：函数传参时最常用的写法，既避免大对象（如 `std::string`、`std::vector`）的值拷贝开销，又防止函数内部误修改实参；同时 **`const T &` 可以绑定字面量、临时对象以及隐式转换产生的临时值**（普通非 `const` 左值引用不能绑定临时值）。
- **引用作函数返回值**：允许函数调用直接出现在赋值号左侧或支持链式调用（如 `vec[i] = 10;`、`cout << a << b;`）。**严禁返回局部变量的引用**——函数返回后局部变量栈帧已销毁，返回其引用会形成**悬空引用**（未定义行为）。
- **右值引用（`T &&`）与 `std::move`（C++11 简介）**：能取地址、有名字的持久对象通常是**左值**；字面量或即将销毁的临时对象通常是**右值**。右值引用允许识别临时对象并直接“窃取”其内部堆资源（移动语义），避免无谓深拷贝；`std::move(x)` 并不搬运数据，只是把左值 `x` 强制转换为右值引用以触发移动操作（移动后的原对象仍可析构/重新赋值，但不再依赖其旧值）。

```cpp
#include <iostream>
#include <string>
#include <utility>

// 1. 普通引用传参：直接修改调用者的变量
void swap_val(int &a, int &b) {
    int tmp = a;
    a = b;
    b = tmp;
}

// 2. const 引用传参：零拷贝 + 只读保护 + 可接收字面量/临时对象
void print_info(const std::string &text) {
    std::cout << "内容=[" << text << "], 长度=" << text.size() << '\n';
}

// 3. 返回引用：外部对象生命周期长于函数，可作为左值赋值
int &at_slot(int arr[], size_t idx) {
    return arr[idx];
}

int main() {
    int x = 3, y = 9;
    swap_val(x, y);
    std::cout << "swap 后: x=" << x << ", y=" << y << '\n';

    print_info("Hello Reference"); // 字面量隐式构造临时 string，绑定到 const string &

    int nums[3] = {10, 20, 30};
    at_slot(nums, 1) = 99;         // 通过返回的引用直接修改数组元素
    std::cout << "nums[1]=" << nums[1] << '\n';

    // 4. std::move 触发移动语义，将 s1 内部缓冲区直接转移给 s2
    std::string s1 = "a very long string resource";
    std::string s2 = std::move(s1);
    std::cout << "s2=" << s2 << '\n';
    return 0;
}
```

#### 8.3 类、对象与封装

面向对象编程（OOP）围绕**封装、继承、多态**三大特性展开：

- **类（Class）与对象（Object）**：类是抽象的数据蓝图，描述一类事物有哪些属性（成员变量）和行为（成员函数）；对象是根据类在内存中创建出来的具体实例。
- **封装与访问限定符**：将内部数据隐藏起来，只对外暴露安全可控的接口，防止外部随意破坏对象内部不变式。
  - `public`：类内外均可访问（对外接口）。
  - `private`：仅类内部（及友元）可访问（数据成员默认应放此处）。
  - `protected`：类内部和派生类可访问，类外不可访问。
  - 在 C++ 中，`class` 与 `struct` 唯一的语法区别就是默认访问权限与默认继承方式不同：`class` 默认为 `private`，`struct` 默认为 `public`。
- **`this` 指针**：每个非静态成员函数都会隐式接收一个指向当前调用对象的指针 `ClassName *const this`，用于区分同名的形参和成员变量，或支持返回 `*this` 实现链式调用。

```cpp
#include <iostream>
#include <string>

class BankAccount {
private:
    std::string owner_;
    double balance_ = 0.0; // 类内默认成员初始值（C++11）

public:
    BankAccount(const std::string &owner, double init)
        : owner_(owner), balance_(init >= 0 ? init : 0.0) {}

    // 返回自身引用支持链式调用
    BankAccount &deposit(double amount) {
        if (amount > 0) {
            this->balance_ += amount;
        }
        return *this;
    }

    bool withdraw(double amount) {
        if (amount <= 0 || amount > balance_) {
            return false;
        }
        balance_ -= amount;
        return true;
    }

    double balance() const { return balance_; }
};

int main() {
    BankAccount acc("Alice", 100.0);
    acc.deposit(50.0).deposit(25.0);
    acc.withdraw(40.0);
    std::cout << "当前余额: " << acc.balance() << '\n'; // 135
    return 0;
}
```

#### 8.4 构造函数、初始化列表与析构函数

对象从诞生到消亡由两类特殊成员函数自动管理：

- **构造函数**：与类同名、无返回类型，在创建对象时自动调用，负责把对象初始化为合法状态。
  - 若类未声明任何构造函数，编译器会自动合成一个默认无参构造函数；但**一旦你定义了任何带参构造函数，编译器将不再自动生成默认构造函数**（如需保留可显式写 `ClassName() = default;`）。
  - 单参数构造函数可能被编译器拿来做隐式类型转换，如果不希望意外转换，应加上 `explicit` 修饰。
- **成员初始化列表（`: m1(v1), m2(v2)`）**：在进入构造函数体之前直接初始化成员，避免“先默认构造再赋值”的额外开销。对于 **`const` 成员、引用成员、没有默认构造函数的类类型成员**，**必须**使用初始化列表。需要注意：**成员实际初始化顺序严格按照它们在类中的声明顺序，与初始化列表的书写顺序无关**。
- **析构函数（`~ClassName()`）**：无参数、无返回值、不可重载，在对象生命周期结束（栈对象离开作用域或堆对象被 `delete`）时自动调用，用于释放堆内存、关闭文件或解锁。这就是 C++ 最核心的 **RAII（资源获取即初始化）**思想：把资源的生命周期绑定到栈对象的生命周期上。

```cpp
#include <iostream>
#include <string>

class Logger {
private:
    const int id_;
    std::string tag_;

public:
    explicit Logger(int id, std::string tag = "INFO")
        : id_(id), tag_(std::move(tag)) { // const 成员必须放初始化列表
        std::cout << "[构造] Logger #" << id_ << " (" << tag_ << ")\n";
    }

    ~Logger() {
        std::cout << "[析构] Logger #" << id_ << '\n';
    }
};

int main() {
    Logger a(1, "MAIN");
    {
        Logger b(2, "INNER");
    } // b 离开作用域立刻自动析构
    std::cout << "内层块结束\n";
    return 0; // a 在 main 返回前析构
}
```

#### 8.5 拷贝构造、拷贝赋值与深浅拷贝

当用一个已有对象初始化新对象（`T b = a;`、`T b(a);` 或按值传参/返回）时，调用**拷贝构造函数** `T(const T &other)`；当把一个已有对象赋给另一个已经存在的对象（`b = a;`）时，调用**拷贝赋值运算符** `T &operator=(const T &other)`。

- **浅拷贝陷阱**：编译器默认合成的拷贝构造和拷贝赋值只是**逐成员直接复制**。如果类内部持有指向堆内存的裸指针，浅拷贝会让两个对象的指针指向同一块堆内存——不仅修改一方会影响另一方，在两个对象先后析构时更会对同一块内存执行两次 `delete`（Double Free 崩溃）。
- **深拷贝与三/五法则**：管理裸资源的类需要手动实现深拷贝（重新分配独立堆内存并复制内容），且拷贝赋值必须处理**自赋值**（`a = a`）。经验上遵循**三/五法则**：如果一个类需要自定义析构函数，通常也需要自定义拷贝构造与拷贝赋值（以及 C++11 的移动构造与移动赋值），或者直接用 `= delete` 禁止拷贝；而在现代 C++ 中，更推荐**零法则**——直接用 `std::vector`、`std::string`、智能指针管理资源，无需手写析构与拷贝。

```cpp
#include <algorithm>
#include <iostream>

class IntBuffer {
private:
    size_t size_;
    int *data_;

public:
    explicit IntBuffer(size_t n) : size_(n), data_(new int[n]()) {}

    // 深拷贝构造
    IntBuffer(const IntBuffer &other)
        : size_(other.size_), data_(new int[other.size_]) {
        std::copy(other.data_, other.data_ + size_, data_);
    }

    // 深拷贝赋值（先分配新内存再释放旧内存，异常安全且天然防自赋值破坏）
    IntBuffer &operator=(const IntBuffer &other) {
        if (this == &other) {
            return *this;
        }
        int *new_data = new int[other.size_];
        std::copy(other.data_, other.data_ + other.size_, new_data);
        delete[] data_;
        data_ = new_data;
        size_ = other.size_;
        return *this;
    }

    ~IntBuffer() { delete[] data_; }

    int &operator[](size_t i) { return data_[i]; }
    size_t size() const { return size_; }
};

int main() {
    IntBuffer b1(3);
    b1[0] = 42;
    IntBuffer b2 = b1; // 深拷贝，拥有独立内存
    b2[0] = 99;
    std::cout << "b1[0]=" << b1[0] << ", b2[0]=" << b2[0] << '\n'; // 42, 99
    return 0;
}
```

#### 8.6 `const` 成员、`static` 成员、友元与运算符重载

- **`const` 成员函数**：在函数参数列表末尾加 `const`（如 `int size() const;`），本质上是把隐含的 `this` 指针类型变为 `const T *const`，承诺不修改对象成员。**`const` 对象或 `const` 引用只能调用 `const` 成员函数**，因此所有只读接口都应标注 `const`。
- **`static` 成员**：静态成员变量属于**整个类**而非单个实例，所有对象共享同一份数据（传统写法需在类外单独定义，C++17 起可在类内用 `inline static` 直接初始化）；静态成员函数没有 `this` 指针，只能访问静态成员，可通过 `类名::函数名()` 直接调用。
- **友元（`friend`）**：打破封装限制，允许指定的外部函数或类访问当前类的 `private` 成员。友元关系是**单向且不可传递**的，最典型用途是重载流输出运算符 `operator<<`。
- **运算符重载**：把 `+`、`==`、`<<` 等运算符赋予自定义类型的语义，本质是名为 `operator@` 的函数。其中二元运算符若左操作数不是当前类对象（例如 `std::cout << v` 左操作数是 `std::ostream`），就必须写成非成员函数（常声明为友元）。

```cpp
#include <iostream>

class Vec2 {
private:
    double x_, y_;
    inline static int count_ = 0; // C++17 类内静态成员初始化

public:
    Vec2(double x = 0, double y = 0) : x_(x), y_(y) { ++count_; }
    ~Vec2() { --count_; }

    Vec2 operator+(const Vec2 &rhs) const {
        return Vec2(x_ + rhs.x_, y_ + rhs.y_);
    }

    static int alive_count() { return count_; }

    // 友元重载输出流运算符
    friend std::ostream &operator<<(std::ostream &os, const Vec2 &v) {
        return os << '(' << v.x_ << ", " << v.y_ << ')';
    }
};

int main() {
    Vec2 a(1.5, 2.0), b(3.0, -0.5);
    Vec2 c = a + b;
    std::cout << c << ", 当前存活对象数: " << Vec2::alive_count() << '\n';
    return 0;
}
```

---

### 9. 继承

#### 9.1 继承的概念与基本语法

继承允许在一个已有类（**基类 / 父类**）的基础上创建新类（**派生类 / 子类**），派生类自动复用基类的成员，并可以添加自身特有的属性和行为。

从设计语义上，公有继承表达的是 **"is-a"（是一个）** 关系（例如 `Dog` 是一个 `Animal`）。在内存模型上，一个派生类对象内部完整包含了一个**基类子对象**，后面紧跟着派生类自己新增的成员变量。

```cpp
#include <iostream>
#include <string>

class Animal {
protected:
    std::string name_;

public:
    explicit Animal(std::string name) : name_(std::move(name)) {}
    void eat() const { std::cout << name_ << " 正在进食\n"; }
};

class Dog : public Animal {
private:
    std::string breed_;

public:
    Dog(std::string name, std::string breed)
        : Animal(std::move(name)), breed_(std::move(breed)) {}

    void bark() const {
        std::cout << breed_ << " " << name_ << ": 汪汪!\n";
    }
};

int main() {
    Dog d("旺财", "柴犬");
    d.eat();  // 复用基类成员函数
    d.bark(); // 派生类扩展函数
    return 0;
}
```

#### 9.2 三种继承方式与访问权限

继承语法为 `class Derived : 继承方式 Base`，继承方式决定了基类成员在派生类中的最高可见度（相当于做一次权限“取更严格者”）：

| 基类中的原权限 | `public` 继承（最常用） | `protected` 继承     | `private` 继承       |
| -------------- | ------------------------- | ---------------------- | ---------------------- |
| `public`     | `public`                | `protected`          | `private`            |
| `protected`  | `protected`             | `protected`          | `private`            |
| `private`    | **不可直接访问**    | **不可直接访问** | **不可直接访问** |

**核心规律：**

- 基类的 `private` 成员依然会被派生类继承并占用对象内存，只是语法上**派生类内部也不能直接访问**，必须通过基类提供的 `public`/`protected` 接口间接操作。
- 实际工程中绝大多数情况都使用 **`public` 继承**；如果只是想复用某个类的实现而不具备 "is-a" 关系，通常优先采用 **组合（把该类作为成员变量）** 而非 `private` 继承。

#### 9.3 派生类的构造与析构顺序

因为派生类依赖基类子对象，对象的初始化与销毁遵循严格对称的顺序：

- **构造顺序**：**基类构造函数 → 派生类成员对象构造函数（按声明顺序）→ 派生类自身构造函数体**。
- **析构顺序**：与构造严格相反——**派生类自身析构体 → 派生类成员对象析构 → 基类析构**。

如果基类没有默认无参构造函数，派生类**必须**在构造函数的初始化列表中显式调用基类的带参构造函数（如 `: Base(arg)`）。基类的构造、析构与赋值运算符不会被派生类自动当作普通成员继承（C++11 可用 `using Base::Base;` 显式继承基类构造函数）。

```cpp
#include <iostream>

class Base {
public:
    Base()  { std::cout << "1. Base 构造\n"; }
    ~Base() { std::cout << "6. Base 析构\n"; }
};

class Member {
public:
    Member()  { std::cout << "2. Member 构造\n"; }
    ~Member() { std::cout << "5. Member 析构\n"; }
};

class Derived : public Base {
private:
    Member m_;
public:
    Derived()  { std::cout << "3. Derived 构造\n"; }
    ~Derived() { std::cout << "4. Derived 析构\n"; }
};

int main() {
    Derived d;
    return 0; // 输出顺序严格为 1 -> 2 -> 3 -> 4 -> 5 -> 6
}
```

#### 9.4 同名隐藏与对象切片

- **同名隐藏（Name Hiding）**：如果派生类定义了与基类**同名的成员函数（即使参数列表不同！）**，编译器在做名字查找时找到派生类作用域就会停下，**基类中所有同名重载版本都会被隐藏**，不会跨类自动形成重载。若想访问被隐藏的基类版本，需使用 `Base::func(...)` 显式限定，或在派生类内写 `using Base::func;` 将基类同名函数引入派生类作用域。
- **向上转型与对象切片（Object Slicing）**：公有继承下，派生类对象可以隐式转换为基类指针 `Base *` 或基类引用 `Base &`（安全）。但如果直接**按值赋给基类对象**（`Base b = derived;`），派生类新增的成员会被“切掉”丢弃，只剩下基类部分——这也是为什么动态多态必须依靠**指针或引用**而不能按值传递基类对象。

```cpp
#include <iostream>

class Base {
public:
    void show() const      { std::cout << "Base::show()\n"; }
    void show(int x) const { std::cout << "Base::show(" << x << ")\n"; }
};

class Derived : public Base {
public:
    using Base::show; // 若去掉此行，d.show() 和 d.show(1) 都会因同名隐藏报错
    void show(const char *s) const { std::cout << "Derived::show(" << s << ")\n"; }
};

int main() {
    Derived d;
    d.show();
    d.show(42);
    d.show("hi");
    return 0;
}
```

#### 9.5 多重继承与菱形继承（虚继承）

C++ 允许一个派生类同时继承多个基类（`class D : public B, public C`）。但如果 `B` 和 `C` 又共同继承自同一个基类 `A`，就会形成**菱形继承**（`A ← B, C ← D`）：

- **问题**：`D` 对象内部会包含**两份独立的 `A` 子对象**，既浪费空间，又会导致访问 `d.a_val` 时出现二义性（编译器不知道访问 `B::a_val` 还是 `C::a_val`）。
- **解决方案——虚继承**：在中间层 `B` 和 `C` 继承 `A` 时加上 `virtual` 关键字（`virtual public A`）。虚继承保证最终派生类 `D` 中**只共享唯一一份 `A` 子对象**；并且为了避免重复初始化，**虚基类 `A` 由最底层的派生类 `D` 直接在初始化列表中负责构造**。
- **工程建议**：多重继承容易增加维护复杂度，日常仅推荐“单实现继承 + 多个纯虚接口类”的组合模式。

```cpp
#include <iostream>

class Device {
public:
    int id_;
    explicit Device(int id) : id_(id) {}
};

// 虚继承：使下游派生类共享同一份 Device 子对象
class Printer : virtual public Device {
public:
    explicit Printer(int id) : Device(id) {}
};

class Scanner : virtual public Device {
public:
    explicit Scanner(int id) : Device(id) {}
};

class AllInOne : public Printer, public Scanner {
public:
    // 最派生类直接负责初始化虚基类 Device
    explicit AllInOne(int id) : Device(id), Printer(id), Scanner(id) {}
};

int main() {
    AllInOne aio(777);
    std::cout << "唯一设备 ID: " << aio.id_ << '\n'; // 无二义性
    return 0;
}
```

---

### 10. 多态

#### 10.1 静态多态与动态多态

多态（Polymorphism）的字面意思是“多种形态”，即**用同一套调用接口，根据对象类型的不同执行不同的具体行为**。C++ 中的多态分为两类：

| 类型               | 绑定时机         | 实现机制                                    | 特点                                         |
| ------------------ | ---------------- | ------------------------------------------- | -------------------------------------------- |
| **静态多态** | 编译期（早绑定） | 函数重载、运算符重载、模板                  | 无运行期额外开销，要求编译期已知具体类型     |
| **动态多态** | 运行期（晚绑定） | 继承 + 虚函数（`virtual`）+ 基类指针/引用 | 运行期根据实际对象动态派发，极利于扩展新子类 |

#### 10.2 虚函数与重写（`virtual`、`override`、`final`）

实现运行期动态多态必须同时满足三个条件：

1. 存在公有继承关系；
2. 基类将成员函数声明为 `virtual`，派生类对其进行**重写（Override）**（函数名、参数列表、`const` 修饰完全一致，返回类型相同或为协变指针/引用）；
3. 通过**基类的指针或引用**来调用该虚函数。

**三个高频易混概念辨析：**

- **重载（Overload）**：同一作用域内，函数名相同、参数列表不同。
- **隐藏（Hide）**：基类与派生类中函数名相同，但基类不是虚函数（或参数列表不同），派生类遮蔽基类同名函数。
- **重写/覆盖（Override）**：基类与派生类中，基类函数为 `virtual` 且两者函数签名完全一致，实现动态派发。

**C++11 推荐修饰符：**

- `override`：标在派生类重写函数末尾，让编译器强制校验它是否真的重写了基类虚函数——万一函数名拼错或少写 `const`，立刻编译报错，防止悄悄退化成“隐藏”。
- `final`：加在虚函数末尾禁止子类继续重写；加在类名后（`class Leaf final : public Base`）禁止该类被继承。

```cpp
#include <iostream>

class Animal {
public:
    virtual void speak() const { std::cout << "...\n"; }
    virtual ~Animal() = default; // 多态基类必须有虚析构
};

class Cat : public Animal {
public:
    void speak() const override { std::cout << "喵喵\n"; }
};

class Dog final : public Animal { // 禁止再继承 Dog
public:
    void speak() const override { std::cout << "汪汪\n"; }
};

void make_sound(const Animal &a) { // 通过基类引用触发动态绑定
    a.speak();
}

int main() {
    Cat c;
    Dog d;
    make_sound(c); // 喵喵
    make_sound(d); // 汪汪
    return 0;
}
```

#### 10.3 虚析构函数的重要性

多态代码中经常用基类指针指向堆上创建的派生类对象（如 `Base *p = new Derived();`），最后通过 `delete p;` 释放。

如果基类的析构函数**不是**虚函数，编译器在 `delete p;` 时只会根据指针静态类型 `Base *` 调用 `~Base()`，**派生类的析构函数 `~Derived()` 完全不会被执行**，导致派生类持有的堆内存、文件句柄等资源直接泄漏（且标准规定属于未定义行为）。

**黄金准则**：只要一个类可能被用作多态基类（通常只要包含任何虚函数），就**必须把析构函数声明为 `virtual`**（`virtual ~Base() = default;`）。

```cpp
#include <iostream>

class Base {
public:
    virtual ~Base() { std::cout << "Base 析构\n"; }
};

class Derived : public Base {
private:
    int *buf_;
public:
    Derived() : buf_(new int[100]) {}
    ~Derived() override {
        delete[] buf_;
        std::cout << "Derived 析构（堆内存已释放）\n";
    }
};

int main() {
    Base *p = new Derived();
    delete p; // 先调 ~Derived()，再调 ~Base()
    return 0;
}
```

#### 10.4 纯虚函数与抽象类

有时基类本身只是一个抽象概念（如“图形 `Shape`”），无法给出有意义的默认实现（无法计算通用图形的面积）。此时可以在虚函数声明末尾写 `= 0`，将其定义为**纯虚函数**：

- 包含至少一个纯虚函数的类称为**抽象类（Abstract Class）**。
- 抽象类**不能直接实例化对象**，只能作为基类指针或引用类型使用。
- 派生类必须实现基类的全部纯虚函数才能成为可实例化的具体类；否则该派生类依然是抽象类。
- 仅包含纯虚函数和虚析构函数的类，在设计上即扮演 **接口（Interface）** 角色。

```cpp
#include <iostream>

class Shape {
public:
    virtual double area() const = 0; // 纯虚函数：强制子类实现
    virtual ~Shape() = default;
};

class Circle : public Shape {
private:
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.1415926 * r_ * r_; }
};

class Rect : public Shape {
private:
    double w_, h_;
public:
    Rect(double w, double h) : w_(w), h_(h) {}
    double area() const override { return w_ * h_; }
};

int main() {
    // Shape s; // 编译报错：抽象类不能实例化
    Circle c(2.0);
    Rect r(3.0, 4.0);
    const Shape *shapes[] = {&c, &r};

    for (const Shape *s : shapes) {
        std::cout << "area = " << s->area() << '\n';
    }
    return 0;
}
```

#### 10.5 虚函数底层原理简介（`vtable` 与 `vptr`）

主流 C++ 编译器通过 **虚函数表（`vtable`）**和**虚表指针（`vptr`）** 实现运行期动态绑定：

1. **每个包含虚函数的类**在编译期生成一张全局唯一的虚函数表（函数指针数组），按声明顺序存放该类各个虚函数的入口地址；若派生类重写了某个虚函数，其虚表对应槽位就替换为派生类的新函数地址。
2. **每个对象实例内部**（通常在对象内存起始处）隐藏一个 `vptr` 指针，在构造函数执行期间被自动设置成指向所属类的 `vtable`。
3. 通过 `base_ptr->func()` 调用虚函数时，程序在运行期沿 `base_ptr -> vptr -> vtable[slot]` 找到真正的函数地址再跳转执行。

**由此可直接推出几个常见结论：**

- 包含虚函数的类，其对象大小至少会多出一个指针的开销（64 位下多 8 字节）。
- **构造函数不能是虚函数**（对象尚未构造完成时，`vptr` 尚未就绪）；**静态成员函数不能是虚函数**（没有 `this` 指针，无法访问 `vptr`）。
- 不要在构造函数或析构函数里调用虚函数——此时对象处于基类构造/析构阶段，不会动态派发到尚未构造或已经销毁的派生类版本。

---

### 11. 模板

#### 11.1 模板的概念与泛型编程思想

在编写通用数据结构（如动态数组、栈）或通用算法（如排序、求最大值）时，逻辑往往与具体数据类型无关。如果为 `int`、`double`、`std::string` 分别手写重复代码，维护成本极高。

**模板（Template）**允许把**类型（甚至编译期常量）本身作为参数**，即“参数化类型”，这是 C++ **泛型编程（Generic Programming）** 与 STL 的基石。

- **编译期实例化（Instantiation）**：模板本身只是一份“代码蓝图”，不会直接生成机器码；只有当你在代码中用具体类型（如 `int` 或 `double`）使用模板时，编译器才会在**编译期**按需生成一份该类型专属的函数或类代码。
- **静态多态**：模板实现的是编译期多态，相比虚函数动态多态**没有任何运行期查表开销**，但过度实例化不同类型会略微增加编译时间与可执行文件体积。

#### 11.2 函数模板

函数模板使用 `template <typename T>`（这里的 `typename` 与 `class` 关键字完全等价）声明类型参数：

- **自动类型推导**：调用 `my_max(3, 5)` 时，编译器根据实参类型自动推导出 `T = int`。但自动推导**不会做常规的隐式类型转换**——例如 `my_max(3, 4.5)` 会因两个实参推导出的 `T` 冲突而报错，此时需要**显式指定模板实参** `my_max<double>(3, 4.5)`，或使用多个模板参数 `template <typename T1, typename T2>`。
- **与普通函数重载的优先级**：当同名普通函数与函数模板同时存在且都能精确匹配时，编译器**优先选择普通函数**；若想强制调用模板版本，可写空尖括号 `func<>(a, b)`。

```cpp
#include <iostream>

// 单类型参数函数模板
template <typename T>
T my_max(const T &a, const T &b) {
    return (a < b) ? b : a;
}

// 多类型参数函数模板（C++14 起可用 auto 自动推导返回类型）
template <typename T1, typename T2>
auto add_mixed(const T1 &a, const T2 &b) {
    return a + b;
}

int main() {
    std::cout << my_max(10, 25) << '\n';          // 自动推导 T = int
    std::cout << my_max<double>(3, 4.5) << '\n';  // 显式指定 T = double，3 隐式转为 3.0
    std::cout << add_mixed(2, 3.5) << '\n';       // 推导为 double -> 5.5
    return 0;
}
```

#### 11.3 类模板与非类型模板参数

类模板用于定义与元素类型无关的通用容器或封装类（如 `std::vector<T>`、`std::pair<T1, T2>`）：

- **显式指定类型参数**：实例化类模板时通常需要显式写出模板参数列表，例如 `FixedStack<int, 8> st;`（C++17 引入了类模板参数推导 CTAD，可在有构造函数实参时省略）。
- **非类型模板参数（Non-type Template Parameter）**：模板参数不仅可以是类型，也可以是**编译期常量值**（如整数、`size_t`），常用来在编译期确定数组容量（如标准库 `std::array<T, N>`）。
- **默认模板参数与类外成员定义**：类模板支持为参数设置默认值（从右向左）；在类外定义类模板的成员函数时，必须重新带上 `template <...>` 模板头并写出完整类名限定 `ClassName<参数>::函数名`。

```cpp
#include <cstddef>
#include <iostream>
#include <stdexcept>

// T 为类型模板参数，Capacity 为非类型模板参数（带默认值）
template <typename T, size_t Capacity = 16>
class FixedStack {
private:
    T data_[Capacity];
    size_t top_ = 0;

public:
    bool empty() const { return top_ == 0; }
    size_t size() const { return top_; }

    void push(const T &val); // 类内声明，类外定义示范
    void pop() {
        if (empty()) throw std::out_of_range("stack is empty");
        --top_;
    }
    const T &top() const {
        if (empty()) throw std::out_of_range("stack is empty");
        return data_[top_ - 1];
    }
};

// 类模板成员函数在类外定义必须带模板头与完整类型限定
template <typename T, size_t Capacity>
void FixedStack<T, Capacity>::push(const T &val) {
    if (top_ >= Capacity) throw std::overflow_error("stack is full");
    data_[top_++] = val;
}

int main() {
    FixedStack<int, 4> st;
    st.push(10);
    st.push(20);
    std::cout << "size=" << st.size() << ", top=" << st.top() << '\n';
    st.pop();
    std::cout << "pop 后 top=" << st.top() << '\n';
    return 0;
}
```

#### 11.4 模板特化（全特化与偏特化）

通用模板对绝大多数类型都有效，但个别类型可能需要定制化行为（例如指针类型、C 字符串 `const char *` 或特殊优化类型），此时可以使用**模板特化（Specialization）**：

- **全特化（Full Specialization）**：为**所有**模板参数指定具体类型，语法以 `template <>` 开头。类模板和函数模板都支持全特化（但实际工程中，对函数模板更推荐直接写**普通函数重载**来代替全特化，规则更直观）。
- **偏特化（Partial Specialization）**：只固定其中一部分模板参数，或把类型进一步限定为某种模式（如指针 `T *`、引用 `T &`、`const T`）。**只有类模板支持偏特化**，函数模板不支持偏特化。
- **匹配优先级**：全特化 > 偏特化 > 主模板（通用版本）。

```cpp
#include <iostream>

// 1. 主模板（通用版本）
template <typename T>
struct TypeInfo {
    static const char *desc() { return "通用类型"; }
};

// 2. 全特化：针对 int 定制
template <>
struct TypeInfo<int> {
    static const char *desc() { return "32位整型 int"; }
};

// 3. 偏特化：针对所有指针类型 T* 定制
template <typename T>
struct TypeInfo<T *> {
    static const char *desc() { return "指针类型"; }
};

int main() {
    std::cout << TypeInfo<double>::desc() << '\n'; // 通用类型
    std::cout << TypeInfo<int>::desc() << '\n';    // 32位整型 int
    std::cout << TypeInfo<int *>::desc() << '\n';  // 指针类型
    return 0;
}
```

#### 11.5 模板代码组织与常见注意点

- **为什么模板定义通常直接写在头文件中（`.h` / `.hpp`）**：普通函数可以把声明放 `.h`、定义放 `.cpp` 分别编译再链接；但模板在被调用时才实例化，编译器编译调用者的 `.cpp` 时**必须能看到模板的完整实现体**。如果把模板实现藏在另一个 `.cpp` 中，往往会导致链接期报 `undefined reference` 错误。
- **编译期类型约束**：如果不小心把不支持 `*` 运算的类型传入数学模板，编译器可能吐出很长的报错栈。配合 `<type_traits>` 与 `static_assert`（以及 C++20 的 `concept`）可以在模板入口提前给出清晰可读的编译期错误提示。

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
T square(T x) {
    static_assert(std::is_arithmetic_v<T>, "square() 仅支持整型或浮点型参数");
    return x * x;
}

int main() {
    std::cout << square(5) << ", " << square(2.5) << '\n';
    // square("abc"); // 编译期立刻触发清晰断言报错
    return 0;
}
```

---

### 12. 输入输出流

#### 12.1 C++ 输入输出流体系与标准流对象

C++ 将输入输出建模为面向对象的字节流类层次：基类 `ios` 管理流状态与格式标志；`istream`（输入流）与 `ostream`（输出流）分别重载了提取符 `>>` 与插入符 `<<`；文件流 `<fstream>` 与字符串流 `<sstream>` 继承自它们，因此**学会一套 `<<` / `>>` 用法就能统一操作控制台、文件和字符串**，且完全类型安全、可为自定义类重载扩展。

`<iostream>` 预定义了四个标准流对象：

- `std::cin`：标准输入（通常为键盘）。
- `std::cout`：标准输出（带缓冲）。
- `std::cerr`：标准错误（**无缓冲**，立即输出，适合报错信息）。
- `std::clog`：标准日志（带缓冲，输出到错误流）。

**高效 IO 技巧（算法题/大数据量读写常用）：**

- 默认情况下 `cin`/`cout` 与 C 的 `scanf`/`printf` 保持同步，且 `cin` 绑定了 `cout`（每次读前自动刷新 `cout`），导致速度较慢。加上 `std::ios::sync_with_stdio(false); std::cin.tie(nullptr);` 可大幅提速，但**开启后切勿再混用 `scanf`/`printf`**。
- 优先用 `'\n'` 换行，避免频繁使用 `std::endl`（`endl` 除换行外还会强制刷新缓冲区，影响性能）。

#### 12.2 控制台读写、整行读取与流状态

- **`>>` 提取规则**：自动跳过前导空白符（空格、Tab、换行），读到下一个空白符为止。
- **整行读取 `std::getline(std::cin, str)`**：读取包括空格在内的整行内容，直到遇到 `'\n'`（会消费掉 `'\n'` 但不存入 `str`）。
- **经典混用坑**：先执行 `cin >> n;` 再紧跟 `getline(cin, line);` 时，`cin >> n` 会把数字后面的 `'\n'` 留在输入缓冲区，导致紧接着的 `getline` 瞬间读到空行。解决方法是在 `getline` 前用 `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');` 清掉该行残留字符（或使用 `std::cin >> std::ws` 跳过前导空白）。
- **流状态标志**：流内部维护四个状态——`good()`（正常）、`eof()`（遇到文件结束）、`fail()`（格式不匹配等逻辑失败）、`bad()`（严重硬件/系统故障）。表达式 `while (cin >> x)` 会自动检查流是否有效；若遇到非法输入导致 `fail`，需先调用 `cin.clear()` 复位状态标志，再 `cin.ignore(...)` 丢弃错误字符。

```cpp
#include <iostream>
#include <limits>
#include <string>

int main() {
    int n = 0;
    std::string line;

    if (std::cin >> n) {
        // 丢弃数字所在行剩余的字符（包括换行符）
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
        if (std::getline(std::cin, line)) {
            std::cout << "n=" << n << ", line=[" << line << "]\n";
        }
    }
    return 0;
}
```

#### 12.3 输出格式控制（`<iomanip>`）

通过向输出流插入“流操纵符（Manipulators）”可以精细控制数字精度、对齐、宽度和进制：

| 操纵符                                     | 作用                                                           | 持续性                               |
| ------------------------------------------ | -------------------------------------------------------------- | ------------------------------------ |
| `std::fixed` / `std::scientific`       | 定点小数 / 科学计数法显示                                      | 持久生效，直到改回                   |
| `std::setprecision(n)`                   | 配合 `fixed` 表示小数点后保留 `n` 位；单独用表示总有效位数 | 持久生效                             |
| `std::setw(n)`                           | 设置最小字段宽度                                               | **仅对紧接着的下一次输出生效** |
| `std::setfill(ch)`                       | 设置空白填充字符（默认空格）                                   | 持久生效                             |
| `std::left` / `std::right`             | 左对齐 / 右对齐                                                | 持久生效                             |
| `std::dec` / `std::hex` / `std::oct` | 十进制 / 十六进制 / 八进制输出整数                             | 持久生效                             |
| `std::boolalpha`                         | 将布尔值输出为 `true`/`false` 而非 `1`/`0`             | 持久生效                             |

```cpp
#include <iomanip>
#include <iostream>

int main() {
    double pi = 3.1415926;
    std::cout << std::fixed << std::setprecision(3) << pi << '\n'; // 3.142

    // 表格对齐与补零
    std::cout << std::left << std::setw(10) << "Item"
              << std::right << std::setw(8) << "Price" << '\n';
    std::cout << std::setfill('0') << std::setw(5) << 42 << '\n';  // 00042

    // 进制与布尔文本
    std::cout << std::hex << std::showbase << 255 << std::dec << '\n'; // 0xff
    std::cout << std::boolalpha << true << '\n';                       // true
    return 0;
}
```

#### 12.4 文件流（`<fstream>`）

`<fstream>` 提供三个核心类：`std::ifstream`（读文件）、`std::ofstream`（写文件）、`std::fstream`（读写文件）。借助 RAII，文件流对象离开作用域时析构函数会自动刷新并关闭文件，但打开后仍需检查是否成功（`if (!fin)` 或 `fin.is_open()`）。

常见打开模式（可用按位或 `|` 组合）：`ios::in`（读）、`ios::out`（写）、`ios::app`（追加到末尾）、`ios::trunc`（清空原内容）、`ios::binary`（二进制模式）。

```cpp
#include <fstream>
#include <iostream>
#include <string>

int main() {
    // 1. 文本写入（ofstream 默认包含 ios::out | ios::trunc）
    {
        std::ofstream fout("notes.txt");
        if (!fout) {
            std::cerr << "无法打开文件写入\n";
            return 1;
        }
        fout << "C++ IO Stream\n" << 2026 << '\n';
    } // 离开作用域自动关闭

    // 2. 逐行读取文本
    std::ifstream fin("notes.txt");
    if (!fin) {
        std::cerr << "无法打开文件读取\n";
        return 1;
    }
    std::string line;
    while (std::getline(fin, line)) {
        std::cout << line << '\n';
    }

    // 3. 二进制读写（使用 read / write）
    int nums[3] = {10, 20, 30};
    std::ofstream bout("data.bin", std::ios::binary);
    bout.write(reinterpret_cast<const char *>(nums), sizeof(nums));
    bout.close();

    int loaded[3] = {};
    std::ifstream bin("data.bin", std::ios::binary);
    bin.read(reinterpret_cast<char *>(loaded), sizeof(loaded));
    std::cout << loaded[0] << ' ' << loaded[1] << ' ' << loaded[2] << '\n';
    return 0;
}
```

#### 12.5 字符串流（`<sstream>`）

字符串流将内存中的 `std::string` 当作流来操作，分为 `std::istringstream`（从字符串解析）、`std::ostringstream`（格式化拼接成字符串）和 `std::stringstream`（双向）。它非常擅长**按空格/分隔符拆分一行文本**和**把多种数据类型格式化拼装成字符串**。

```cpp
#include <iostream>
#include <sstream>
#include <string>
#include <vector>

int main() {
    // 1. 按空格解析一行未知个数的整数
    std::string input = "10 20 35 40";
    std::istringstream iss(input);
    int x = 0, sum = 0;
    while (iss >> x) {
        sum += x;
    }
    std::cout << "sum = " << sum << '\n'; // 105

    // 2. 按逗号切分 CSV 字段
    std::string csv = "Alice,20,CS";
    std::istringstream csv_stream(csv);
    std::string token;
    std::vector<std::string> fields;
    while (std::getline(csv_stream, token, ',')) {
        fields.push_back(token);
    }

    // 3. 格式化拼接为字符串
    std::ostringstream oss;
    oss << "姓名=" << fields[0] << ", 年龄=" << fields[1] << ", 专业=" << fields[2];
    std::string report = oss.str();
    std::cout << report << '\n';
    return 0;
}
```

---

### 13. STL与常用标准库

#### 13.1 STL 核心架构与设计思想

STL（Standard Template Library，标准模板库）基于 C++ 模板泛型编程构建，核心思想是**将数据结构（容器）与通用操作（算法）彻底解耦**，中间通过 **迭代器（Iterator）** 连接——同一套 `std::find` 或 `std::sort` 只需编写一次，就能作用于所有满足迭代器要求的容器。

**STL 六大组件：**

1. **容器（Containers）**：存放数据的通用数据结构（如 `vector`、`map`、`unordered_set`）。
2. **迭代器（Iterators）**：泛化的“指针”，统一遍历与访问容器元素的方式。所有区间统一遵循**左闭右开 `[begin, end)`** 约定：`end()` 指向尾元素的下一个哨兵位置，当 `begin() == end()` 时区间为空。
3. **算法（Algorithms）**：位于 `<algorithm>`、`<numeric>` 的通用函数模板（排序、查找、去重、累加等）。
4. **函数对象 / 仿函数（Functors）**：重载了 `operator()` 的类对象（如 `std::greater<int>`），现代 C++ 中常配合 **Lambda 表达式**使用。
5. **适配器（Adapters）**：对已有容器或接口进行二次封装改变语义（如 `stack`、`queue`、`priority_queue`）。
6. **空间配置器（Allocators）**：负责底层内存分配与对象构造，日常使用默认配置即可。

#### 13.2 常用容器全景选型表

| 分类       | 容器                                  | 底层结构             | 随机访问 | 头部/尾部增删            | 中间增删               | 查找复杂度                     | 是否有序               |
| ---------- | ------------------------------------- | -------------------- | -------- | ------------------------ | ---------------------- | ------------------------------ | ---------------------- |
| 序列式     | `vector`                            | 动态连续数组         | $O(1)$ | $O(n)$ / 均摊 $O(1)$ | $O(n)$               | $O(n)$                       | 按插入顺序             |
| 序列式     | `deque`                             | 分段连续数组         | $O(1)$ | 均摊 $O(1)$ / $O(1)$ | $O(n)$               | $O(n)$                       | 按插入顺序             |
| 序列式     | `list`                              | 双向链表             | 不支持   | $O(1)$ / $O(1)$      | $O(1)$（已有迭代器） | $O(n)$                       | 按插入顺序             |
| 序列式     | `array`                             | 固定大小栈数组       | $O(1)$ | 不支持                   | 不支持                 | $O(n)$                       | 按下标顺序             |
| 有序关联式 | `set` / `multiset`                | 红黑树               | 不支持   | —                       | $O(\log n)$          | $O(\log n)$                  | **按键自动升序** |
| 有序关联式 | `map` / `multimap`                | 红黑树               | 不支持   | —                       | $O(\log n)$          | $O(\log n)$                  | **按键自动升序** |
| 无序关联式 | `unordered_set` / `unordered_map` | 哈希表               | 不支持   | —                       | 均摊 $O(1)$          | 均摊 $O(1)$（最坏 $O(n)$） | 无序                   |
| 容器适配器 | `stack` / `queue`                 | 默认封装 `deque`   | 不支持   | 仅顶/队首尾 $O(1)$     | 不支持                 | 不支持                         | LIFO / FIFO            |
| 容器适配器 | `priority_queue`                    | 默认 `vector` 建堆 | 不支持   | 入堆/出堆 $O(\log n)$  | 不支持                 | 堆顶 $O(1)$                  | 堆序（默认大根堆）     |

#### 13.3 序列式容器（`vector`、`string`、`deque`、`list`）

- **`std::vector`**（最常用默认首选容器）：
  - 区分两个大小：`size()` 是当前元素个数，`capacity()` 是已分配的连续缓冲区容量。当 `push_back` 超过容量时，会重新分配一块更大的连续内存（通常 1.5~2 倍）并搬迁原元素，这会导致之前保存的所有迭代器、指针和引用**全部失效**。
  - 若提前知道大致数量，调用 `v.reserve(n)` 预留容量可避免多次扩容拷贝；使用 `emplace_back(args...)` 可直接在容器尾部就地构造对象。
  - `v[i]` 不做越界检查（高性能），`v.at(i)` 越界会抛出 `std::out_of_range` 异常。
- **`std::string`**（`<string>`）：专用于字符序列，支持 `+=` 拼接、`substr(pos, len)` 取子串、`find(sub)` 查找（找不到返回 `std::string::npos`）、`std::to_string` 与 `std::stoi`/`std::stoll` 互转数值，且 `c_str()` 可无缝转为 C 字符串。
- **`std::deque` 与 `std::list`**：需要频繁在**头尾两端**增删且要随机访问时选 `deque`（如单调队列）；需要频繁在**中间任意位置**插入删除且不能让已有元素迭代器失效时选 `list`。

```cpp
#include <iostream>
#include <string>
#include <vector>

int main() {
    // 1. vector 基本用法与二维矩阵初始化（3 行 4 列初值为 0）
    std::vector<int> v;
    v.reserve(10);
    v.push_back(10);
    v.emplace_back(20);
    v.push_back(30);
    v.pop_back();

    std::vector<std::vector<int>> grid(3, std::vector<int>(4, 0));
    grid[1][2] = 7;

    // 2. string 常用操作
    std::string s = "hello_cpp_stl";
    size_t pos = s.find("cpp");
    if (pos != std::string::npos) {
        std::cout << "子串: " << s.substr(pos, 3) << '\n'; // cpp
    }
    int num = std::stoi("12345");
    std::cout << "v.size=" << v.size() << ", num+1=" << (num + 1) << '\n';
    return 0;
}
```

#### 13.4 关联式与无序容器（`map`、`unordered_map`、`set`）

- **选型原则**：
  - 需要按键有序遍历、查前驱/后继或范围查询（`lower_bound` / `upper_bound`）→ 选 `map` / `set`。
  - 只关心快速查重、存在性判断或键值计数，不在乎遍历顺序 → 选 `unordered_map` / `unordered_set`（均摊 $O(1)$）。
- **高频避坑点**：
  1. **`map[key]` 的隐式插入副作用**：访问 `mp[key]` 时，如果 `key` 不存在，会自动插入一个默认构造的值（如 `int` 为 `0`）并返回其引用！做**只读查询**时应使用 `mp.find(key) != mp.end()` 或 `mp.count(key)`。
  2. **`multiset::erase` 陷阱**：`ms.erase(val)` 会删除**所有**值等于 `val` 的元素；如果只想删掉其中一个副本，应先找到迭代器再按迭代器删：`if (auto it = ms.find(val); it != ms.end()) ms.erase(it);`。
  3. **自定义键类型**：放进 `set`/`map` 需要提供 `<` 比较规则；放进 `unordered_set`/`unordered_map` 需要提供 `==` 和哈希函数对象。

```cpp
#include <iostream>
#include <set>
#include <string>
#include <unordered_map>
#include <vector>

int main() {
    // 1. unordered_map 词频统计
    std::vector<std::string> words = {"apple", "banana", "apple", "pear", "apple"};
    std::unordered_map<std::string, int> freq;
    for (const auto &w : words) {
        freq[w]++; // 不存在时自动初始化为 0 再自增
    }

    // 只读查询避免误插入
    if (auto it = freq.find("orange"); it == freq.end()) {
        std::cout << "orange 未出现\n";
    }

    // C++17 结构化绑定遍历键值对
    for (const auto &[word, cnt] : freq) {
        std::cout << word << ": " << cnt << '\n';
    }

    // 2. set 自动去重升序 + lower_bound 范围查找
    std::set<int> s = {5, 1, 8, 5, 3}; // 内部为 {1, 3, 5, 8}
    auto it = s.lower_bound(4);        // 第一个 >= 4 的元素 -> 5
    if (it != s.end()) {
        std::cout << "first >= 4 is " << *it << '\n';
    }
    return 0;
}
```

#### 13.5 容器适配器（`stack`、`queue`、`priority_queue`）

适配器限制了底层容器的访问接口以强化特定数据结构语义，因此**不提供迭代器**，也不能直接用范围 `for` 遍历：

- **`std::stack<T>`**（`<stack>`）：后进先出（LIFO），核心接口 `push`、`pop`（**无返回值**，须先 `top()` 取值再 `pop()`）、`top`、`empty`、`size`。
- **`std::queue<T>`**（`<queue>`）：先进先出（FIFO），核心接口 `push`、`pop`、`front`、`back`、`empty`、`size`。
- **`std::priority_queue<T, Container, Compare>`**（`<queue>`）：基于二叉堆实现，**默认是大根堆**（`top()` 为最大元素）。要改为**小根堆**，需显式传入 `std::greater<T>`：`std::priority_queue<int, std::vector<int>, std::greater<int>>`。

```cpp
#include <functional>
#include <iostream>
#include <queue>
#include <stack>
#include <vector>

int main() {
    std::stack<int> st;
    st.push(1);
    st.push(2);
    std::cout << "stack top=" << st.top() << '\n'; // 2
    st.pop();

    std::queue<int> q;
    q.push(10);
    q.push(20);
    std::cout << "queue front=" << q.front() << '\n'; // 10
    q.pop();

    // 默认大根堆
    std::priority_queue<int> max_heap;
    for (int x : {4, 1, 9, 3}) max_heap.push(x);
    std::cout << "max_heap top=" << max_heap.top() << '\n'; // 9

    // 小根堆
    std::priority_queue<int, std::vector<int>, std::greater<int>> min_heap;
    for (int x : {4, 1, 9, 3}) min_heap.push(x);
    std::cout << "min_heap top=" << min_heap.top() << '\n'; // 1
    return 0;
}
```

#### 13.6 迭代器与范围 `for` 循环

迭代器按能力强弱分级，决定了容器能配合哪些算法：

- **随机访问迭代器**（`vector`、`deque`、`array`、`string`）：支持 `it + n`、`it1 - it2`、`it1 < it2`，因此可以传给 `std::sort`。
- **双向迭代器**（`list`、`set`、`map`）：仅支持 `++it` 和 `--it`，不能做 `it + 3`，因此 `list` 不能调用 `std::sort`，而要使用成员函数 `lst.sort()`。
- **只读与反向迭代器**：`cbegin()`/`cend()` 返回只读迭代器；`rbegin()`/`rend()` 用于逆序遍历。
- **边遍历边删除（防止迭代器失效）**：删除元素会使指向被删元素的迭代器失效，正确写法是利用 `erase` 返回的**下一个有效迭代器**继续循环：`it = v.erase(it);`（未删除时才 `++it`）。
- **范围 `for`（C++11）**：只读遍历大对象写 `for (const auto &x : c)`，需原地修改元素写 `for (auto &x : c)`，简单基础类型可直接 `for (auto x : c)`。

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v = {1, 2, 3, 4, 5, 6};

    // 安全地边遍历边删除所有偶数
    for (auto it = v.begin(); it != v.end(); ) {
        if (*it % 2 == 0) {
            it = v.erase(it); // 接收指向下一个元素的有效迭代器
        } else {
            ++it;
        }
    }

    for (const auto &x : v) {
        std::cout << x << ' '; // 1 3 5
    }
    std::cout << '\n';
    return 0;
}
```

#### 13.7 常用算法与 Lambda 表达式

STL 算法大多位于 `<algorithm>`（数值累加在 `<numeric>`），它们接收迭代器区间 `[first, last)`，不直接操作容器本身（因此算法无法改变容器实际 `size`，删除类算法需配合容器 `erase`）。

**Lambda 表达式（C++11）** 用于就地定义匿名函数对象，与 STL 算法搭配极为顺手，基本语法为：

`[捕获列表](参数列表) -> 返回类型 { 函数体 }`（返回类型通常可自动推导省略）

- 捕获列表控制如何使用外层局部变量：`[]` 不捕获、`[x]` 按值捕获 `x`、`[&x]` 按引用捕获 `x`、`[=]` 默认按值捕获全部、`[&]` 默认按引用捕获全部。

**高频算法速查：**

| 类别       | 常用算法                                                                         | 要点说明                                                                                                             |
| ---------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| 排序与重排 | `sort`、`stable_sort`、`nth_element`、`reverse`                          | `sort` 要求随机访问迭代器；自定义比较器必须满足**严格弱序**（相等时必须返回 `false`，不可写 `<=`）       |
| 二分查找   | `lower_bound`、`upper_bound`、`binary_search`                              | **要求区间已按相同规则有序**；`lower_bound` 找首个 `>= x`，`upper_bound` 找首个 `> x`                  |
| 查找与统计 | `find`、`find_if`、`count`、`count_if`、`min_element`、`max_element` | 找不到时返回 `end()` 迭代器                                                                                        |
| 去重与删除 | `unique`、`remove`、`remove_if`                                            | 仅把保留元素前移并返回新逻辑尾迭代器，需配合 `v.erase(new_end, v.end())` 真正缩容（**Erase-Remove 惯用法**） |
| 数值与排列 | `accumulate`（`<numeric>`）、`next_permutation`                            | `accumulate` 的**初始值类型决定累加类型**（防溢出应传 `0LL`）                                              |

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <string>
#include <vector>

struct Student {
    std::string name;
    int score;
};

int main() {
    // 1. Lambda 自定义排序：按分数降序，同分按姓名字典序升序
    std::vector<Student> stu = {{"Bob", 90}, {"Alice", 95}, {"Cindy", 90}};
    std::sort(stu.begin(), stu.end(), [](const Student &a, const Student &b) {
        if (a.score != b.score) return a.score > b.score;
        return a.name < b.name;
    });
    for (const auto &s : stu) {
        std::cout << s.name << '(' << s.score << ") ";
    }
    std::cout << '\n';

    // 2. 经典排序 + 去重（sort + unique + erase）
    std::vector<int> nums = {4, 2, 7, 2, 4, 9, 1};
    std::sort(nums.begin(), nums.end());
    nums.erase(std::unique(nums.begin(), nums.end()), nums.end()); // {1, 2, 4, 7, 9}

    // 3. 有序区间二分查找
    auto lb = std::lower_bound(nums.begin(), nums.end(), 4);
    std::cout << "第一个 >= 4 的下标: " << (lb - nums.begin()) << '\n';

    // 4. 统计与防溢出求和
    int threshold = 4;
    auto big_cnt = std::count_if(nums.begin(), nums.end(),
                                 [threshold](int x) { return x >= threshold; });
    long long total = std::accumulate(nums.begin(), nums.end(), 0LL);
    std::cout << ">=4 个数=" << big_cnt << ", 总和=" << total << '\n';
    return 0;
}
```

#### 13.8 智能指针（`<memory>`）

智能指针位于 `<memory>` 头文件，严格来说属于 C++11 **标准库内存管理工具**（并非经典 STL 六大组件），因在工程中频繁与 STL 容器和多态对象配合使用，常与 STL 一并掌握。

智能指针的本质是结合了 **RAII + 类模板 + 运算符重载（`*`、`->`）** 的句柄类：它接管堆上动态分配对象的生命周期，在智能指针离开作用域时由析构函数自动释放底层内存，从而根治手写 `new`/`delete` 带来的内存泄漏、提前 `return` 或异常抛出忘释放、重复释放等问题。

| 智能指针               | 所有权语义                                             | 能否拷贝                        | 开销                          | 推荐创建方式与典型场景                                                                                 |
| ---------------------- | ------------------------------------------------------ | ------------------------------- | ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| `std::unique_ptr<T>` | **独占所有权**（同一时刻仅一个指针拥有对象）     | 不可拷贝，可 `std::move` 转移 | 与裸指针几乎零额外开销        | `std::make_unique<T>(...)`（C++14）；**默认首选**，替代绝大多数裸 `new`                      |
| `std::shared_ptr<T>` | **共享所有权**（内部维护强引用计数，归零时释放） | 可拷贝、可赋值（计数加减）      | 额外控制块 + 原子引用计数开销 | `std::make_shared<T>(...)`；多处共享同一堆对象且生命周期不确定时使用                                 |
| `std::weak_ptr<T>`   | **弱观察者**（不拥有对象，不增加强引用计数）     | 可从 `shared_ptr` 构造/拷贝   | 依赖 `shared_ptr` 的控制块  | 专门用于**打破 `shared_ptr` 循环引用**；访问前必须 `lock()` 提升为临时 `shared_ptr` 并判空 |

**关键最佳实践与常见坑：**

1. **优先用 `make_unique` / `make_shared`**：既避免代码里出现裸 `new`，又保证异常安全；其中 `make_shared` 还能把对象本体和引用计数控制块合并成一次堆分配，性能更好。
2. **禁止用同一个裸指针构造多个独立的 `shared_ptr`**：`int *raw = new int(1); shared_ptr<int> p1(raw), p2(raw);` 会创建两套互不知情的引用计数，最终触发重复释放崩溃。
3. **用 `weak_ptr` 打破双向循环引用**：如果对象 `A` 持有指向 `B` 的 `shared_ptr`，同时 `B` 也持有指向 `A` 的 `shared_ptr`，离开外部作用域后两者的引用计数永远保持为 `1`，永远不会析构（内存泄漏）。把其中反向的一边改为 `weak_ptr` 即可彻底解决。

**样例一：`unique_ptr` 独占管理与 STL 多态容器**

```cpp
#include <iostream>
#include <memory>
#include <utility>
#include <vector>

class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.1415926 * r_ * r_; }
};

class Rect : public Shape {
    double w_, h_;
public:
    Rect(double w, double h) : w_(w), h_(h) {}
    double area() const override { return w_ * h_; }
};

int main() {
    // 用 vector<unique_ptr<Base>> 安全管理一组多态对象，无需手动 delete
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(2.0));

    auto rect = std::make_unique<Rect>(3.0, 4.0);
    shapes.push_back(std::move(rect)); // 独占所有权转移，转移后 rect 变为 nullptr

    for (const auto &s : shapes) {
        std::cout << "area = " << s->area() << '\n';
    }
    return 0; // shapes 销毁时自动依次调用子类析构函数释放所有对象
}
```

**样例二：`shared_ptr` 引用计数与 `weak_ptr` 打破循环引用**

```cpp
#include <iostream>
#include <memory>
#include <string>

struct Node {
    std::string name;
    std::shared_ptr<Node> next; // 强引用指向后继
    std::weak_ptr<Node> prev;   // 弱引用指回前驱，避免循环引用导致内存泄漏

    explicit Node(std::string n) : name(std::move(n)) {}
    ~Node() { std::cout << "[析构] Node " << name << '\n'; }
};

int main() {
    auto a = std::make_shared<Node>("A");
    auto b = std::make_shared<Node>("B");

    a->next = b; // b 强引用计数变为 2
    b->prev = a; // weak_ptr 不增加强引用计数，a 计数仍为 1

    std::cout << "a.use_count=" << a.use_count()
              << ", b.use_count=" << b.use_count() << '\n';

    // 通过 weak_ptr 访问目标前必须 lock() 检查对象是否仍存活
    if (auto p = b->prev.lock()) {
        std::cout << "B 的前驱是: " << p->name << '\n';
    }
    return 0; // 离开作用域后 A、B 均可正常析构
}
```
