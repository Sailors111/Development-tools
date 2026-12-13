# C语言语法与常用函数速查手册

> **适用对象：** 具有 C 语言基础，需要快速回顾语法、查阅常用函数、进行 Linux 系统开发和底层工程开发的人员。
>
> **参考标准：** C11 / C17，兼顾常见 GCC 编译环境。
>
> **使用方式：** 本文档以速查为主，不追求完整的语言理论讲解，重点整理常用语法、标准库函数、典型代码片段和易错点。

---

# 目录

1. [C语言基本结构](#1-c语言基本结构)
2. [基本数据类型与变量](#2-基本数据类型与变量)
3. [运算符与表达式](#3-运算符与表达式)
4. [流程控制语句](#4-流程控制语句)
5. [数组](#5-数组)
6. [字符串](#6-字符串)
7. [指针](#7-指针)
8. [函数](#8-函数)
9. [结构体、联合体与枚举](#9-结构体联合体与枚举)
10. [内存管理](#10-内存管理)
11. [预处理指令与宏](#11-预处理指令与宏)
12. [常用标准库函数](#12-常用标准库函数)
13. [文件操作](#13-文件操作)
14. [位运算](#14-位运算)
15. [常见数据结构实现](#15-常见数据结构实现)
16. [C语言编译与调试](#16-c语言编译与调试)
17. [常见易错点](#17-常见易错点)
18. [常用代码模板](#18-常用代码模板)

---

# 1. C语言基本结构

## 1.1 一个完整的 C 程序

```c
#include <stdio.h>

int main(void) {
    printf("Hello World!\n");

    return 0;
}
```

基本组成：

| 组成部分 | 作用 |
|---|---|
| `#include` | 引入头文件 |
| `main()` | 程序入口函数 |
| `{}` | 代码块 |
| `printf()` | 标准输出函数 |
| `return 0` | 正常结束程序 |

## 1.2 头文件

常用头文件：

| 头文件 | 主要功能 |
|---|---|
| `stdio.h` | 输入输出、文件操作 |
| `stdlib.h` | 内存管理、动态分配、排序、随机数 |
| `string.h` | 字符串和内存操作 |
| `math.h` | 数学计算 |
| `stdbool.h` | 布尔类型 |
| `stdint.h` | 固定宽度整数类型 |
| `stddef.h` | `size_t`、`NULL`、`ptrdiff_t` |
| `limits.h` | 整数类型取值范围 |
| `float.h` | 浮点类型取值范围 |
| `time.h` | 时间处理 |
| `ctype.h` | 字符分类和转换 |
| `assert.h` | 断言 |
| `errno.h` | 错误码 |
| `inttypes.h` | 固定宽度整数的格式化输入输出 |

## 1.3 注释

```c
// 单行注释

/*
 * 多行注释
 */
```

---

# 2. 基本数据类型与变量

## 2.1 基本数据类型

| 类型 | 说明 | 常见大小 |
|---|---|---|
| `char` | 字符类型 | 1 字节 |
| `short` | 短整型 | 通常 2 字节 |
| `int` | 整型 | 通常 4 字节 |
| `long` | 长整型 | 依平台而定 |
| `long long` | 长长整型 | 通常 8 字节 |
| `float` | 单精度浮点数 | 通常 4 字节 |
| `double` | 双精度浮点数 | 通常 8 字节 |
| `long double` | 扩展精度浮点数 | 依平台而定 |
| `_Bool` | 布尔类型 | 依实现而定 |

注意：表中大小是常见情况，不是所有平台都必须如此。C 语言规定 `sizeof(char) == 1`，但一个字节不一定是 8 bit。

## 2.2 固定宽度整数

推荐在需要明确数据位宽时使用 `stdint.h`。

```c
#include <stdint.h>

int8_t   a;   // 8 位有符号整数
uint8_t  b;   // 8 位无符号整数

int16_t  c;   // 16 位有符号整数
uint16_t d;   // 16 位无符号整数

int32_t  e;   // 32 位有符号整数
uint32_t f;   // 32 位无符号整数

int64_t  g;   // 64 位有符号整数
uint64_t h;   // 64 位无符号整数
```

常见别名：

```c
size_t       size;
ptrdiff_t    diff;
int_least32_t x;
uint_fast32_t y;
```

在计算机体系结构相关工作中，`uint32_t`、`uint64_t` 等类型尤其常见。

## 2.3 变量定义与初始化

```c
int a = 10;

int b;
b = 20;

int c = a + b;
```

常量：

```c
const int MAX_SIZE = 100;
```

注意：`const` 表示通过该对象的这个访问路径不能修改其值，不意味着该对象一定具有编译期常量表达式属性。

## 2.4 类型转换

隐式转换：

```c
int a = 10;
double b = a;
```

显式转换：

```c
double x = 3.14;
int y = (int)x;
```

结果：

```text
y = 3
```

注意：浮点数转整数会向零截断，不是四舍五入。

## 2.5 sizeof 运算符

```c
int a;

printf("%zu\n", sizeof(a));
printf("%zu\n", sizeof(int));
```

`sizeof` 返回类型为 `size_t`，通常使用 `%zu` 输出。

获取数组长度：

```c
int arr[] = {1, 2, 3, 4, 5};

int len = sizeof(arr) / sizeof(arr[0]);
```

注意：该方法只适用于当前作用域内真正的数组，数组作为函数参数时会退化为指针。

---

# 3. 运算符与表达式

## 3.1 算术运算符

| 运算符 | 含义 |
|---|---|
| `+` | 加 |
| `-` | 减 |
| `*` | 乘 |
| `/` | 除 |
| `%` | 取模 |
| `++` | 自增 |
| `--` | 自减 |

```c
int a = 10;
int b = 3;

printf("%d\n", a / b);  // 3
printf("%d\n", a % b);  // 1
```

整数除法会丢弃小数部分。

## 3.2 比较运算符

```c
==    // 等于
!=    // 不等于
>     // 大于
<     // 小于
>=    // 大于等于
<=    // 小于等于
```

比较表达式结果为整数 0 或 1。

## 3.3 逻辑运算符

```c
&&    // 逻辑与
||    // 逻辑或
!     // 逻辑非
```

```c
if (a > 0 && b > 0) {
    printf("Both positive\n");
}
```

注意：`&&` 和 `||` 具有短路求值特性。

## 3.4 赋值运算符

```c
a += 1;
a -= 1;
a *= 2;
a /= 2;
a %= 2;
```

## 3.5 三目运算符

```c
int max = (a > b) ? a : b;
```

格式：

```c
条件 ? 表达式1 : 表达式2;
```

## 3.6 运算符优先级

常用优先级从高到低：

| 运算符 | 说明 |
|---|---|
| `()` `[]` `.` `->` | 括号、数组、成员访问 |
| `++` `--` `!` `~` `*` `&` | 单目运算 |
| `*` `/` `%` | 乘除模 |
| `+` `-` | 加减 |
| `<<` `>>` | 移位 |
| `<` `<=` `>` `>=` | 关系比较 |
| `==` `!=` | 相等比较 |
| `&` | 按位与 |
| `^` | 按位异或 |
| `\|` | 按位或 |
| `&&` | 逻辑与 |
| `\|\|` | 逻辑或 |
| `?:` | 三目运算 |
| `=` `+=` 等 | 赋值 |
| `,` | 逗号运算符 |

实际编程中，复杂表达式建议主动使用括号，不要依赖记忆优先级。

---

# 4. 流程控制语句

## 4.1 if-else

```c
if (condition) {
    // ...
} else if (condition2) {
    // ...
} else {
    // ...
}
```

## 4.2 switch-case

```c
switch (value) {
    case 0:
        printf("Zero\n");
        break;

    case 1:
        printf("One\n");
        break;

    default:
        printf("Other\n");
        break;
}
```

注意：如果没有 `break`，会继续执行后续 case，形成贯穿行为。

## 4.3 for 循环

```c
for (int i = 0; i < 10; i++) {
    printf("%d\n", i);
}
```

## 4.4 while 循环

```c
int i = 0;

while (i < 10) {
    printf("%d\n", i);
    i++;
}
```

## 4.5 do-while

```c
int i = 0;

do {
    printf("%d\n", i);
    i++;
} while (i < 10);
```

至少执行一次循环体。

## 4.6 break 和 continue

```c
break;       // 退出最近一层循环或 switch
continue;    // 跳过本次循环剩余部分
```

---

# 5. 数组

## 5.1 一维数组

```c
int arr[5] = {1, 2, 3, 4, 5};

int a[5] = {0};  // 全部元素初始化为 0
```

访问：

```c
printf("%d\n", arr[0]);

arr[1] = 100;
```

数组下标从 0 开始。

## 5.2 二维数组

```c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

printf("%d\n", matrix[1][2]);  // 6
```

C 语言二维数组采用行优先存储。

## 5.3 数组遍历

```c
int arr[] = {1, 2, 3, 4, 5};

int len = sizeof(arr) / sizeof(arr[0]);

for (int i = 0; i < len; i++) {
    printf("%d ", arr[i]);
}
```

## 5.4 数组与指针

数组名在多数表达式中会转换为指向首元素的指针。

```c
int arr[3] = {10, 20, 30};

int *p = arr;

printf("%d\n", *p);       // 10
printf("%d\n", *(p + 1)); // 20
printf("%d\n", p[2]);     // 30
```

注意：数组名不是普通的可修改指针变量，不能执行 `arr++`。

---

# 6. 字符串

## 6.1 字符串定义

C 语言没有独立的字符串类型，字符串本质上是以 `'\0'` 结尾的字符数组。

```c
char str1[] = "Hello";

char str2[10] = "World";

const char *str3 = "C Language";
```

内存示意：

```text
H e l l o \0
```

## 6.2 字符串输入输出

```c
#include <stdio.h>

char str[100];

fgets(str, sizeof(str), stdin);

printf("%s", str);
```

推荐使用 `fgets` 读取一行字符串，避免 `gets`（已从 C 标准中移除）。

## 6.3 常用字符串函数

头文件：

```c
#include <string.h>
```

| 函数 | 作用 |
|---|---|
| `strlen(s)` | 获取字符串长度，不包括 `'\0'` |
| `strcpy(dst, src)` | 复制字符串 |
| `strncpy(dst, src, n)` | 最多复制 n 个字符，但不保证总是补 `'\0'` |
| `strcat(dst, src)` | 拼接字符串 |
| `strncat(dst, src, n)` | 最多追加 n 个字符 |
| `strcmp(a, b)` | 比较字符串 |
| `strncmp(a, b, n)` | 比较前 n 个字符 |
| `strchr(s, c)` | 查找字符首次出现位置 |
| `strrchr(s, c)` | 查找字符最后出现位置 |
| `strstr(s, sub)` | 查找子字符串 |
| `strtok(s, delim)` | 按分隔符切分字符串 |

### strlen

```c
char str[] = "Hello";

printf("%zu\n", strlen(str));  // 5
```

### strcpy

```c
char src[] = "Hello";
char dst[20];

strcpy(dst, src);
```

目标数组必须具有足够的空间。

### strcmp

```c
if (strcmp(str1, str2) == 0) {
    printf("Equal\n");
}
```

返回值：

- 小于 0：第一个字符串按字典序小于第二个。
- 等于 0：两个字符串相等。
- 大于 0：第一个字符串按字典序大于第二个。

### strstr

```c
char str[] = "Hello World";

char *p = strstr(str, "World");

if (p != NULL) {
    printf("Found: %s\n", p);
}
```

### strtok

```c
char str[] = "apple,banana,orange";

char *token = strtok(str, ",");

while (token != NULL) {
    printf("%s\n", token);
    token = strtok(NULL, ",");
}
```

注意：`strtok` 会修改原字符串，且内部使用状态，不适合无保护地并发调用。

---

# 7. 指针

指针是 C 语言最重要的概念之一。

## 7.1 指针定义

指针变量存储的是对象的内存地址。

```c
int a = 10;

int *p = &a;
```

含义：

| 表达式 | 含义 |
|---|---|
| `a` | 变量的值 |
| `&a` | 变量 a 的地址 |
| `p` | 指针中保存的地址 |
| `*p` | 指针指向对象的值 |

示意：

```text
a = 10

p ---------> a
             10
```

## 7.2 指针解引用

```c
int a = 10;
int *p = &a;

printf("%d\n", *p);  // 10

*p = 20;

printf("%d\n", a);   // 20
```

通过指针可以修改其指向的对象。

## 7.3 空指针

```c
int *p = NULL;

if (p != NULL) {
    printf("%d\n", *p);
}
```

不要解引用空指针。

## 7.4 指针与数组

```c
int arr[] = {10, 20, 30};

int *p = arr;

printf("%d\n", *p);      // 10
printf("%d\n", *(p+1));  // 20
printf("%d\n", p[2]);    // 30
```

等价关系：

```c
arr[i] == *(arr + i)
```

## 7.5 指针运算

```c
int arr[] = {10, 20, 30};

int *p = arr;

p++;  // 移动到下一个 int 元素
p--;  // 移动到上一个 int 元素
```

指针加 1 并不是地址增加 1 字节，而是增加所指向类型的大小。

例如，若 `sizeof(int) == 4`，则 `p + 1` 通常向后移动 4 字节。

指针运算必须保持在同一个数组对象及其尾后位置范围内。

## 7.6 指针与函数

通过指针实现函数参数修改：

```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(void) {
    int x = 10;
    int y = 20;

    swap(&x, &y);

    return 0;
}
```

C 语言函数参数始终是按值传递的。传递指针时，复制的是地址值，因此可以通过该地址修改原对象。

## 7.7 二级指针

```c
int a = 10;

int *p = &a;

int **pp = &p;
```

关系：

```text
pp ---> p ---> a
              10
```

访问：

```c
printf("%d\n", **pp);  // 10
```

二级指针常用于：

- 修改指针变量本身。
- 动态二维数组。
- 链表头节点修改。
- 函数返回动态分配的内存地址。

## 7.8 const 与指针

这是非常容易混淆的内容。

```c
const int *p1;
```

指向常量的指针：

- 不能通过 `p1` 修改所指对象。
- 可以修改 `p1` 指向的位置。

```c
int *const p2 = &a;
```

常量指针：

- 不能修改 `p2` 指向的位置。
- 可以通过 `p2` 修改所指对象。

```c
const int *const p3 = &a;
```

两者都不能修改。

记忆方法：

- `const` 在 `*` 左边：限制所指对象。
- `const` 在 `*` 右边：限制指针本身。

---

# 8. 函数

## 8.1 函数定义

```c
int add(int a, int b) {
    return a + b;
}
```

## 8.2 函数声明

```c
int add(int a, int b);
```

通常将函数声明放在头文件中，将函数定义放在 `.c` 文件中。

## 8.3 函数参数

```c
void print_value(int x) {
    printf("%d\n", x);
}
```

C 语言采用值传递。

## 8.4 函数指针

函数也有地址，可以使用函数指针保存函数地址。

```c
int add(int a, int b) {
    return a + b;
}

int main(void) {
    int (*func)(int, int) = add;

    printf("%d\n", func(10, 20));

    return 0;
}
```

函数指针常用于：

- 回调函数。
- 状态机。
- 驱动程序接口。
- 算法策略切换。
- 操作系统和底层系统开发。

## 8.5 static 函数

```c
static void helper(void) {
    // ...
}
```

在文件作用域定义的 `static` 函数具有内部链接，只能在当前翻译单元中使用。

## 8.6 递归函数

```c
int factorial(int n) {
    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

注意递归终止条件，避免无限递归导致栈溢出。

---

# 9. 结构体、联合体与枚举

## 9.1 结构体 struct

结构体用于将不同类型的数据组合在一起。

```c
struct Student {
    int id;
    char name[50];
    float score;
};
```

使用：

```c
struct Student s1 = {1, "Tom", 90.5};

printf("%d\n", s1.id);
printf("%s\n", s1.name);
```

## 9.2 typedef

为类型定义别名：

```c
typedef struct {
    int x;
    int y;
} Point;

Point p = {10, 20};
```

常见于工程代码中。

## 9.3 结构体指针

```c
Point p = {10, 20};

Point *ptr = &p;

printf("%d\n", ptr->x);
printf("%d\n", (*ptr).y);
```

`ptr->x` 等价于 `(*ptr).x`。

## 9.4 结构体内存对齐

```c
struct A {
    char a;
    int b;
    char c;
};
```

结构体的大小可能大于所有成员大小之和。

原因是编译器可能在成员之间以及结构体末尾添加填充字节，以满足对齐要求。

查看大小：

```c
printf("%zu\n", sizeof(struct A));
```

查看成员偏移：

```c
#include <stddef.h>

printf("%zu\n", offsetof(struct A, b));
```

注意：结构体具体布局与 ABI、编译器和平台有关。

## 9.5 联合体 union

联合体的所有成员共享同一块存储空间。

```c
union Data {
    int i;
    float f;
    char c;
};
```

使用：

```c
union Data data;

data.i = 10;
```

联合体常用于：

- 节省存储空间。
- 多种数据格式复用。
- 底层数据表示。
- 协议解析。

读取与最后写入成员不一致的其他成员时，需要注意 C 标准的相关规则及实现差异。

## 9.6 枚举 enum

```c
enum State {
    IDLE,
    RUNNING,
    STOPPED
};
```

默认从 0 开始递增。

```c
enum State state = RUNNING;
```

指定值：

```c
enum State {
    IDLE = 0,
    RUNNING = 1,
    STOPPED = 2
};
```

---

# 10. 内存管理

C 语言允许程序员手动管理动态内存。

头文件：

```c
#include <stdlib.h>
```

## 10.1 malloc

分配指定大小的内存，不进行初始化。

```c
int *p = malloc(10 * sizeof(int));

if (p == NULL) {
    return 1;
}
```

## 10.2 calloc

分配内存并将所有字节初始化为 0。

```c
int *p = calloc(10, sizeof(int));
```

## 10.3 realloc

调整已有动态内存块的大小。

```c
int *temp = realloc(p, 20 * sizeof(int));

if (temp != NULL) {
    p = temp;
} else {
    // 原来的 p 仍然有效，需要按原大小管理
}
```

注意：不要直接写 `p = realloc(p, ...)`，否则分配失败时可能丢失原地址。

## 10.4 free

释放动态内存。

```c
free(p);
p = NULL;
```

## 10.5 动态数组

```c
int n = 100;

int *arr = malloc(n * sizeof(int));

if (arr == NULL) {
    return 1;
}

for (int i = 0; i < n; i++) {
    arr[i] = i;
}

free(arr);
arr = NULL;
```

## 10.6 常见内存错误

| 错误 | 含义 |
|---|---|
| 内存泄漏 | 分配的内存没有释放 |
| 野指针 | 指向无效对象的指针 |
| 空指针解引用 | 使用 NULL 指针访问内存 |
| 越界访问 | 访问数组或内存块范围之外 |
| 重复释放 | 对同一块内存重复 free |
| Use After Free | 释放内存后继续使用 |
| 未初始化读取 | 读取未正确初始化的对象 |

基本原则：

1. 每次动态分配都要考虑释放时机。
2. 释放后不要继续使用旧指针。
3. 分配内存后检查返回值。
4. 保证数组访问不越界。
5. 明确每块内存的所有权和生命周期。

---

# 11. 预处理指令与宏

预处理器在正式编译之前处理源代码。

## 11.1 #include

```c
#include <stdio.h>
#include "my_header.h"
```

通常：

- `<...>`：查找系统头文件。
- `"..."`：通常优先查找当前文件附近的头文件，再查找配置的头文件目录。

## 11.2 #define

```c
#define MAX_SIZE 100

#define SQUARE(x) ((x) * (x))
```

使用：

```c
int x = SQUARE(5);
```

宏只是文本替换，不具备普通函数的类型检查和参数求值语义。

注意避免：

```c
#define SQUARE(x) x * x
```

传入 `SQUARE(1 + 2)` 时会产生意外结果。

即使增加括号，`SQUARE(i++)` 仍可能多次求值，因此简单操作优先考虑内联函数或普通函数。

## 11.3 条件编译

```c
#ifdef DEBUG
    printf("Debug mode\n");
#endif
```

```c
#ifndef MAX_SIZE
#define MAX_SIZE 100
#endif
```

## 11.4 头文件保护

```c
#ifndef MY_HEADER_H
#define MY_HEADER_H

void hello(void);

#endif
```

避免头文件被重复包含造成重复声明或定义问题。

---

# 12. 常用标准库函数

本节是日常开发中最值得频繁查阅的部分。

## 12.1 stdio.h：输入输出

| 函数 | 功能 |
|---|---|
| `printf()` | 格式化输出 |
| `scanf()` | 格式化输入 |
| `sprintf()` | 格式化写入字符串 |
| `snprintf()` | 有长度限制的格式化输出 |
| `fprintf()` | 格式化输出到文件流 |
| `fscanf()` | 从文件流格式化读取 |
| `fgets()` | 读取一行字符串 |
| `fputs()` | 写入字符串 |
| `getchar()` | 读取一个字符 |
| `putchar()` | 输出一个字符 |
| `puts()` | 输出字符串并换行 |

常见格式化符：

| 格式符 | 对应类型 |
|---|---|
| `%d` | int |
| `%u` | unsigned int |
| `%ld` | long |
| `%lld` | long long |
| `%f` | printf 中的 double |
| `%c` | char |
| `%s` | 字符串 |
| `%p` | 指针 |
| `%zu` | size_t |
| `%x` | 十六进制 |
| `%o` | 八进制 |
| `%%` | 百分号 |

注意：`printf` 中 `%f` 对应 `double`；`scanf` 中读取 `float` 使用 `%f`，读取 `double` 使用 `%lf`。

## 12.2 stdlib.h：通用工具函数

| 函数 | 功能 |
|---|---|
| `malloc()` | 动态分配内存 |
| `calloc()` | 分配并清零字节 |
| `realloc()` | 调整内存大小 |
| `free()` | 释放内存 |
| `atoi()` | 字符串转整数 |
| `strtol()` | 字符串转长整型 |
| `strtod()` | 字符串转 double |
| `rand()` | 生成伪随机数 |
| `srand()` | 设置随机数种子 |
| `qsort()` | 快速排序接口 |
| `bsearch()` | 二分查找接口 |
| `exit()` | 终止程序 |
| `abs()` | 整数绝对值 |

推荐使用 `strtol` 替代 `atoi`，因为它可以检测转换错误。

### qsort 排序

```c
#include <stdlib.h>

int cmp(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;

    return (x > y) - (x < y);
}

int main(void) {
    int arr[] = {5, 2, 8, 1, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    qsort(arr, n, sizeof(int), cmp);

    return 0;
}
```

比较函数返回负数、零、正数，分别表示小于、相等、大于。

不要简单使用 `return x - y`，因为可能发生整数溢出。

## 12.3 string.h：字符串和内存操作

| 函数 | 功能 |
|---|---|
| `strlen()` | 获取字符串长度 |
| `strcpy()` | 字符串复制 |
| `strncpy()` | 限长字符串复制 |
| `strcat()` | 字符串拼接 |
| `strcmp()` | 字符串比较 |
| `strchr()` | 查找字符 |
| `strstr()` | 查找子字符串 |
| `memcpy()` | 内存复制，不允许重叠 |
| `memmove()` | 内存移动，允许重叠 |
| `memset()` | 按字节填充内存 |
| `memcmp()` | 比较内存区域 |

### memcpy

```c
int src[] = {1, 2, 3, 4};
int dst[4];

memcpy(dst, src, sizeof(src));
```

### memset

```c
int arr[10];

memset(arr, 0, sizeof(arr));
```

注意：`memset` 按字节填充，不是对每个元素赋值。

例如：

```c
memset(arr, 1, sizeof(arr));
```

并不意味着所有 `int` 元素都等于 1。

## 12.4 math.h：数学函数

| 函数 | 功能 |
|---|---|
| `sqrt(x)` | 平方根 |
| `pow(x, y)` | x 的 y 次方 |
| `fabs(x)` | 浮点数绝对值 |
| `ceil(x)` | 向上取整 |
| `floor(x)` | 向下取整 |
| `round(x)` | 舍入到最近整数 |
| `sin(x)` | 正弦 |
| `cos(x)` | 余弦 |
| `log(x)` | 自然对数 |
| `log10(x)` | 常用对数 |
| `exp(x)` | 指数函数 |

使用：

```c
#include <math.h>

double x = sqrt(25.0);
```

GCC 编译时通常需要链接数学库：

```bash
gcc main.c -o main -lm
```

## 12.5 ctype.h：字符处理

| 函数 | 功能 |
|---|---|
| `isalpha()` | 是否为字母 |
| `isdigit()` | 是否为数字 |
| `isalnum()` | 是否为字母或数字 |
| `isspace()` | 是否为空白字符 |
| `islower()` | 是否为小写字母 |
| `isupper()` | 是否为大写字母 |
| `tolower()` | 转小写 |
| `toupper()` | 转大写 |

示例：

```c
#include <ctype.h>

char c = 'a';

c = (char)toupper((unsigned char)c);
```

传入这些函数的参数应当是 `EOF` 或可表示为 `unsigned char` 的值。

## 12.6 time.h：时间处理

```c
#include <time.h>

time_t now = time(NULL);

printf("%s", ctime(&now));
```

获取运行时间：

```c
clock_t start = clock();

/* 执行任务 */

clock_t end = clock();

double elapsed = (double)(end - start) / CLOCKS_PER_SEC;

printf("Time: %f seconds\n", elapsed);
```

注意：`clock()` 测量的是进程消耗的处理器时间，不等同于实际墙钟时间。

在 Linux 中需要准确测量运行耗时，可以考虑 `clock_gettime()`。

## 12.7 assert.h：断言

```c
#include <assert.h>

int x = 10;

assert(x > 0);
```

条件不成立时，程序会输出诊断信息并终止。

常用于开发阶段检查程序状态。

定义 `NDEBUG` 时，`assert` 会被禁用。

## 12.8 stdint.h：固定宽度整数

```c
#include <stdint.h>

uint8_t a = 0xFF;
uint32_t b = 100;
uint64_t c = 1000;
```

对于需要明确位宽的硬件相关数据，优先考虑这些类型。

---

# 13. 文件操作

文件操作主要通过 `stdio.h` 完成。

## 13.1 打开文件

```c
FILE *fp = fopen("data.txt", "r");

if (fp == NULL) {
    perror("fopen");
    return 1;
}
```

常见模式：

| 模式 | 含义 |
|---|---|
| `"r"` | 只读，文件必须存在 |
| `"w"` | 只写，不存在则创建，存在则清空 |
| `"a"` | 追加写入 |
| `"r+"` | 读写，文件必须存在 |
| `"w+"` | 读写，创建或清空 |
| `"a+"` | 读写，写入追加到文件末尾 |
| `"rb"` | 二进制只读 |
| `"wb"` | 二进制只写 |

## 13.2 读取文本文件

```c
FILE *fp = fopen("data.txt", "r");

if (fp == NULL) {
    return 1;
}

char buffer[256];

while (fgets(buffer, sizeof(buffer), fp) != NULL) {
    printf("%s", buffer);
}

fclose(fp);
```

## 13.3 写入文本文件

```c
FILE *fp = fopen("output.txt", "w");

if (fp == NULL) {
    return 1;
}

fprintf(fp, "Hello World!\n");

fclose(fp);
```

## 13.4 二进制读写

```c
int arr[] = {1, 2, 3, 4};

FILE *fp = fopen("data.bin", "wb");

if (fp == NULL) {
    return 1;
}

fwrite(arr, sizeof(int), 4, fp);

fclose(fp);
```

读取：

```c
int arr[4];

FILE *fp = fopen("data.bin", "rb");

if (fp == NULL) {
    return 1;
}

size_t count = fread(arr, sizeof(int), 4, fp);

fclose(fp);
```

注意：二进制文件直接保存结构体或整数时，需要考虑字节序、数据宽度、结构体填充和跨平台兼容性。

## 13.5 文件定位

```c
fseek(fp, 0, SEEK_SET);   // 文件开头
fseek(fp, 0, SEEK_CUR);   // 当前位置
fseek(fp, 0, SEEK_END);   // 文件末尾

long pos = ftell(fp);     // 获取位置

rewind(fp);               // 回到开头
```

---

# 14. 位运算

位运算在计算机体系结构、硬件控制、协议解析和底层开发中非常重要。

## 14.1 基本位运算符

| 运算符 | 名称 | 说明 |
|---|---|---|
| `&` | 按位与 | 两位均为 1，结果才为 1 |
| `\|` | 按位或 | 两位有一个为 1，结果为 1 |
| `^` | 按位异或 | 两位不同，结果为 1 |
| `~` | 按位取反 | 每一位取反 |
| `<<` | 左移 | 向高位移动 |
| `>>` | 右移 | 向低位移动 |

## 14.2 按位与

```c
unsigned int a = 0b1100;
unsigned int b = 0b1010;

unsigned int c = a & b;

// c = 0b1000
```

## 14.3 按位或

```c
unsigned int c = a | b;

// c = 0b1110
```

## 14.4 按位异或

```c
unsigned int c = a ^ b;

// c = 0b0110
```

## 14.5 位掩码操作

### 检查第 n 位是否为 1

```c
if ((x & (1u << n)) != 0) {
    // 第 n 位为 1
}
```

### 将第 n 位置 1

```c
x |= (1u << n);
```

### 将第 n 位置 0

```c
x &= ~(1u << n);
```

### 翻转第 n 位

```c
x ^= (1u << n);
```

### 提取低 n 位

```c
x & ((1u << n) - 1)
```

注意：当 `n` 等于或超过整数类型的位宽时，移位行为可能未定义。实际工程中应使用合适宽度的无符号类型，并确保移位量合法。

## 14.6 常用位运算技巧

判断是否为 2 的幂：

```c
int is_power_of_two(unsigned int x) {
    return x != 0 && (x & (x - 1)) == 0;
}
```

获取最低位的 1：

```c
unsigned int lowbit(unsigned int x) {
    return x & (~x + 1);
}
```

清除最低位的 1：

```c
x &= (x - 1);
```

交换两个整数的位模式：

```c
a ^= b;
b ^= a;
a ^= b;
```

注意：异或交换需要保证两个操作数不是同一个存储位置，且实际工程中使用临时变量通常更清晰。

---

# 15. 常见数据结构实现

## 15.1 链表

```c
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;
```

创建节点：

```c
Node *create_node(int value) {
    Node *node = malloc(sizeof(Node));

    if (node == NULL) {
        return NULL;
    }

    node->data = value;
    node->next = NULL;

    return node;
}
```

遍历：

```c
Node *p = head;

while (p != NULL) {
    printf("%d ", p->data);
    p = p->next;
}
```

释放：

```c
while (head != NULL) {
    Node *temp = head;
    head = head->next;
    free(temp);
}
```

## 15.2 栈

栈遵循 LIFO：后进先出。

常用操作：

- `push`：入栈。
- `pop`：出栈。
- `top`：获取栈顶元素。

## 15.3 队列

队列遵循 FIFO：先进先出。

常用操作：

- `enqueue`：入队。
- `dequeue`：出队。
- `front`：获取队首元素。

## 15.4 环形队列

环形队列常用于缓冲区管理。

```c
#define SIZE 8

int queue[SIZE];

int head = 0;
int tail = 0;
```

更新下标：

```c
tail = (tail + 1) % SIZE;
head = (head + 1) % SIZE;
```

注意：还需要明确空队列和满队列的区分方式，例如预留一个空槽位或额外维护元素数量。

---

# 16. C语言编译与调试

## 16.1 GCC 编译

基本编译：

```bash
gcc main.c -o main
```

指定标准：

```bash
gcc -std=c11 main.c -o main
```

开启警告：

```bash
gcc -Wall -Wextra main.c -o main
```

调试版本：

```bash
gcc -g main.c -o main
```

优化版本：

```bash
gcc -O2 main.c -o main
```

推荐的基础编译命令：

```bash
gcc -std=c11 -Wall -Wextra -g main.c -o main
```

## 16.2 分离编译

项目：

```text
project/
├── main.c
├── add.c
└── add.h
```

编译：

```bash
gcc -c main.c -o main.o
gcc -c add.c -o add.o

gcc main.o add.o -o app
```

其中：

- `-c`：只编译，不链接。
- `.o`：目标文件。
- 最后一步：链接生成可执行文件。

## 16.3 GDB 调试

启动：

```bash
gdb ./main
```

常用命令：

| 命令 | 作用 |
|---|---|
| `run` | 运行程序 |
| `break main` | 在 main 处设置断点 |
| `break file.c:10` | 在指定行设置断点 |
| `next` | 执行下一行，不进入函数 |
| `step` | 执行下一行，进入函数 |
| `continue` | 继续运行 |
| `print x` | 查看变量 |
| `info locals` | 查看局部变量 |
| `backtrace` | 查看调用栈 |
| `list` | 查看源码 |
| `quit` | 退出 |

## 16.4 AddressSanitizer

检测常见内存问题：

```bash
gcc -g -fsanitize=address -fno-omit-frame-pointer main.c -o main
```

运行：

```bash
./main
```

可以帮助发现：

- 堆缓冲区越界。
- 栈缓冲区越界。
- Use After Free。
- Double Free。
- 部分内存泄漏问题。

---

# 17. 常见易错点

| 易错点 | 说明 |
|---|---|
| `=` 和 `==` 混淆 | 一个是赋值，一个是比较 |
| 数组越界 | C 不会自动检查数组下标 |
| 指针未初始化 | 指针可能指向无效地址 |
| 忘记 free | 造成内存泄漏 |
| 字符串没有 `\0` | 可能导致越界读取 |
| `sizeof` 和 `strlen` 混淆 | 前者获取对象大小，后者获取字符串长度 |
| `memset` 误用 | 按字节填充，不是按元素赋值 |
| `strncpy` 误用 | 不保证目标字符串一定以 `\0` 结尾 |
| 忘记 switch 的 break | 可能发生贯穿执行 |
| 整数溢出 | 有符号整数溢出在 C 中属于未定义行为 |
| 格式化符错误 | 可能造成未定义行为 |
| 使用已释放指针 | Use After Free |
| 误认为数组就是指针 | 数组与指针有区别 |
| `malloc` 不检查返回值 | 分配失败时可能解引用空指针 |

## 17.1 数组和指针的区别

```c
int arr[10];

int *p = arr;
```

数组：

- 具有固定的数组类型和大小。
- 不能整体赋值。
- 在大多数表达式中转换为指向首元素的指针。

指针：

- 是一个独立的变量。
- 保存地址。
- 可以改变指向的位置。

## 17.2 栈和堆

| 对比 | 栈 | 堆 |
|---|---|---|
| 分配方式 | 通常由编译器和运行时管理 | 通常通过 malloc 等函数管理 |
| 生命周期 | 受作用域和对象生命周期约束 | 由程序显式管理 |
| 速度 | 通常较快 | 通常有额外管理开销 |
| 典型用途 | 局部变量、函数调用信息 | 动态数组、链表、动态对象 |

注意：这是常见实现模型，C 标准本身并不强制要求所有自动存储对象都必须位于硬件栈上。

## 17.3 未定义行为（Undefined Behavior）

以下行为需要特别避免：

```c
int a = 2147483647;
a = a + 1;       // 若 int 为 32 位有符号类型，会发生有符号溢出
```

```c
int arr[5];
arr[10] = 1;     // 越界访问
```

```c
int *p = NULL;
*p = 10;         // 空指针解引用
```

```c
int *p = malloc(sizeof(int));
free(p);
*p = 10;         // Use After Free
```

未定义行为意味着 C 标准不对程序结果作出保证，不能简单认为它一定会报错或产生某个固定结果。

---

# 18. 常用代码模板

## 18.1 输入整数

```c
int x;

if (scanf("%d", &x) != 1) {
    return 1;
}
```

## 18.2 数组求和

```c
int sum = 0;

for (int i = 0; i < n; i++) {
    sum += arr[i];
}
```

## 18.3 求最大值

```c
int max = arr[0];

for (int i = 1; i < n; i++) {
    if (arr[i] > max) {
        max = arr[i];
    }
}
```

## 18.4 交换两个整数

```c
void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}
```

## 18.5 动态申请二维数组

```c
int rows = 10;
int cols = 20;

int (*matrix)[cols] = malloc(rows * sizeof(*matrix));

if (matrix == NULL) {
    return 1;
}

/* 使用 matrix[i][j] */

free(matrix);
```

这里使用了 C99 的变长数组类型作为指针所指向的行类型，要求 `cols` 是有效的正整数。

## 18.6 读取文件并逐行处理

```c
FILE *fp = fopen("data.txt", "r");

if (fp == NULL) {
    perror("fopen");
    return 1;
}

char buffer[1024];

while (fgets(buffer, sizeof(buffer), fp) != NULL) {
    // 处理每一行
    printf("%s", buffer);
}

if (ferror(fp)) {
    perror("读取文件失败");
}

fclose(fp);
```

## 18.7 读取命令行参数

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("argc = %d\n", argc);

    for (int i = 0; i < argc; i++) {
        printf("argv[%d] = %s\n", i, argv[i]);
    }

    return 0;
}
```

运行：

```bash
./main hello world
```

---

# 附录 A：常用函数快速索引

| 需求 | 函数 |
|---|---|
| 输出内容 | `printf` |
| 读取输入 | `scanf` |
| 读取一行 | `fgets` |
| 字符串长度 | `strlen` |
| 字符串比较 | `strcmp` |
| 字符串复制 | `strcpy` |
| 字符串查找 | `strstr` |
| 内存复制 | `memcpy` |
| 内存移动 | `memmove` |
| 内存填充 | `memset` |
| 动态分配 | `malloc` |
| 动态清零分配 | `calloc` |
| 调整内存 | `realloc` |
| 释放内存 | `free` |
| 排序 | `qsort` |
| 二分查找 | `bsearch` |
| 整数转换 | `strtol` |
| 平方根 | `sqrt` |
| 绝对值 | `abs` / `fabs` |
| 文件打开 | `fopen` |
| 文件关闭 | `fclose` |
| 文件读取 | `fread` / `fgets` |
| 文件写入 | `fwrite` / `fprintf` |
| 时间获取 | `time` / `clock` |
| 断言检查 | `assert` |

# 附录 B：推荐的学习与查阅资源

1. **cppreference - C language**  
   https://en.cppreference.com/w/c

2. **GNU C Library Documentation**  
   https://www.gnu.org/software/libc/manual/

3. **GCC Documentation**  
   https://gcc.gnu.org/onlinedocs/

4. **Linux man-pages**  
   https://man7.org/linux/man-pages/

5. **The C Programming Language**  
   Brian W. Kernighan、Dennis M. Ritchie 著，经典 C 语言教材。

---

# 附录 C：面向底层开发的重点复习清单

如果学习 C 语言的目的不仅是完成算法题，而是为了阅读系统代码、编写模拟器、分析处理器性能和进行底层开发，建议重点掌握：

| 优先级 | 内容 | 重要程度 |
|---|---|---|
| 1 | 指针与指针运算 | 极高 |
| 2 | 数组与字符串 | 极高 |
| 3 | 结构体与内存对齐 | 极高 |
| 4 | 动态内存管理 | 极高 |
| 5 | 位运算与位掩码 | 极高 |
| 6 | 函数指针与回调 | 高 |
| 7 | 文件读写与二进制数据处理 | 高 |
| 8 | 预处理器与宏 | 高 |
| 9 | 多文件编译与链接 | 高 |
| 10 | 调试与内存错误排查 | 高 |
| 11 | 标准库函数 | 高 |
| 12 | 复杂声明与类型限定符 | 中高 |

**学习建议：**

对于已经有 C 语言基础的人，不必重新从变量、循环等基础知识开始学习。建议重点复习指针、内存、结构体、位运算、文件操作和多文件工程组织。

这些知识在阅读 C/C++ 模拟器、操作系统、编译器以及处理器相关工程代码时，具有很高的实用价值。