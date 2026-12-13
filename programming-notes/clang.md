# C语言基本语法综述

以下示例采用C17标准。每个包含`main`的代码块都是一个独立程序，假设源文件名为`main.c`：

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o main
./main
```

## 基本数据类型

**变量与数据类型**

定义变量的常用写法是`类型 变量名 = 初始值;`。例如，`int score = 85;`定义了一个整型变量。若初始值不应再改变，可用`const`限定类型，如`const int pass_line = 60;`。

| 类别 | 类型 | 写法示例 | 用途 |
| --- | --- | --- | --- |
| 整型 | `short`、`int`、`long`、`long long` | `int score = 85;` | 保存不同范围的整数 |
| 无符号整型 | `unsigned int`、`unsigned long`等 | `unsigned int count = 10U;` | 保存非负整数 |
| 浮点型 | `float`、`double`、`long double` | `float rate = 0.5f;`、`double pi = 3.14159;` | 表示带小数的数值 |
| 字符型 | `char`、`signed char`、`unsigned char` | `char grade = 'A';` | 保存字符或单个字节的数据 |
| 布尔型 | `_Bool`、`bool` | `bool passed = true;` | 表示真假，C17中使用`bool`、`true`和`false`需包含`<stdbool.h>` |
| 空类型 | `void` | `void print_menu(void);` | 函数名前的`void`表示无返回值，括号内的`void`表示无参数 |

`sizeof`返回类型或对象占用的字节数，结果类型为`size_t`。`sizeof(char)`恒为1，其他类型的大小可能因平台而异。

```c
#include <stdio.h>

int main(void) {
    int score = 85;
    printf("%zu\n", sizeof(char));  // 查看类型的大小，输出1
    printf("%zu\n", sizeof score);  // 查看变量的大小，与sizeof(int)相同
    return 0;
}
```

**类型转换**

| 转换方式 | 写法 | 说明 |
| --- | --- | --- |
| 隐式转换 | `175 / 2.0` | `2.0`是`double`，整数`175`自动转换为`double`后再相除 |
| 强制转换 | `(double)total / count` | 用`(目标类型)表达式`显式转换类型，这里先把`total`转为`double` |

两个整数相除时，结果向零截断。要保留小数部分，应在除法之前将至少一个操作数转换为浮点型。

```c
#include <stdio.h>

int main(void) {
    int total = 175, count = 2;
    double a = total / count;          // 先做整数除法，再把87转换为87.0
    double b = (double)total / count;  // 先转换，再做浮点除法
    printf("%.1f %.1f\n", a, b);       // 87.0 87.5
    return 0;
}
```

**常用运算符**

| 类别 | 运算符 | 示例 |
| --- | --- | --- |
| 算术 | `+`、`-`、`*`、`/`、`%` | `n % 2`取整数除以2的余数 |
| 赋值 | `=`、`+=`、`-=`、`*=`、`/=` | `sum += x`将`x`累加到`sum` |
| 自增、自减 | `++`、`--` | `++i`先递增再取值，`i++`取递增前的值 |
| 比较 | `==`、`!=`、`<`、`<=`、`>`、`>=` | `a == b`判断相等，`a = b`执行赋值 |
| 逻辑 | `&&`、`\|\|`、`!` | `x >= 0 && x <= 100`判断范围 |
| 按位 | `&`、`\|`、`^`、`~`、`<<`、`>>` | `1U << 3`得到8 |
| 条件 | `? :` | `a > b ? a : b`取较大值 |

下面用比较和逻辑运算符判断成绩是否有效，再用条件运算符选择输出内容：

```c
#include <stdbool.h>
#include <stdio.h>

int main(void) {
    int score = 85;
    bool valid = score >= 0 && score <= 100;
    puts(valid ? "Valid" : "Invalid");  // Valid
    return 0;
}
```

## 程序控制结构

**顺序结构**

程序按语句出现的顺序依次执行。例如，先给笔试和面试成绩赋值，再计算平均分，最后输出结果。

```c
#include <stdio.h>

int main(void) {
    int written = 80;
    int interview = 90;
    double score = (written + interview) / 2.0;
    printf("%.1f\n", score);  // 85.0
    return 0;
}
```

**选择结构**

选择结构根据条件或表达式的值决定执行哪个分支。`if`适合判断范围或组合条件，`switch`适合匹配多个离散的整数值。

| 关键字或组合 | 常用写法 | 作用 |
| --- | --- | --- |
| `if` | `if (条件) { ... }` | 条件为真（非0）时执行该分支 |
| `else if` | `else if (条件) { ... }` | 前面的条件都为假时，继续判断下一个条件 |
| `else` | `else { ... }` | 前面的条件都为假（0）时执行该分支 |
| `switch` | `switch (表达式) { ... }` | 根据整数表达式的值选择分支 |
| `case` | `case 常量表达式:` | 标记与指定整数常量值匹配的分支入口 |
| `default` | `default:` | 没有匹配的`case`时从此处开始执行，可省略 |
| `break` | `break;` | 退出最近一层`switch`或循环，避免继续执行后续分支 |

下面分别用`if`和`switch`判断成绩等级，假设分数为0到100之间的整数：

```c
#include <stdio.h>

int main(void) {
    int score = 85;

    if (score >= 90) {
        puts("A");
    } else if (score >= 80) {
        puts("B");
    } else {
        puts("C");
    }

    switch (score / 10) {
        case 10:
        case 9:
            puts("A");
            break;
        case 8:
            puts("B");
            break;
        default:
            puts("C");
    }
    return 0;
}
```

两种写法都输出`B`。`case 10:`和`case 9:`之间没有`break`，因此100分和90到99分共用同一段代码，均输出`A`。

**循环结构**

| 语句                         | 执行顺序                                       | 适用场景           |
| ---------------------------- | ---------------------------------------------- | ------------------ |
| `for (初始化; 条件; 更新)` | 初始化一次，每轮先判断，再执行循环体，最后更新 | 遍历数组、计数     |
| `while (条件)`             | 先判断，再执行循环体                           | 处理数量未知的输入 |
| `do { ... } while (条件);` | 先执行循环体，再判断，至少执行一次             | 重复显示菜单       |

下面三种写法都计算1到5的和：

```c
#include <stdio.h>

int main(void) {
    int a = 0, b = 0, c = 0;
    for (int i = 1; i <= 5; ++i) {
        a += i;
    }

    int j = 1;
    while (j <= 5) {
        b += j;
        ++j;
    }

    int k = 1;
    do {
        c += k;
        ++k;
    } while (k <= 5);

    printf("%d %d %d\n", a, b, c);  // 15 15 15
    return 0;
}
```

`break`退出最近一层循环或`switch`；`continue`跳过本轮循环剩余的语句。在`for`循环中，`continue`之后仍会执行更新表达式。

## 数组

数组连续存放相同类型的元素。长度为`n`的数组下标从0到`n - 1`，访问越界会导致未定义行为。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    int scores[] = {80, 90, 85};
    size_t n = sizeof scores / sizeof scores[0];
    int sum = 0;
    for (size_t i = 0; i < n; ++i) {
        sum += scores[i];
    }
    printf("%.1f\n", (double)sum / n);  // 85.0

    int matrix[2][3] = {{1, 2, 3}, {4, 5, 6}};
    printf("%d\n", matrix[1][2]);       // 6，第2行第3列

    char name[8] = "Ada";
    printf("%zu %zu\n", sizeof name, strlen(name));  // 8 3
    return 0;
}
```

- `int a[5] = {1, 2};`只显式给出前两个元素，剩余元素初始化为0。`int a[5] = {0};`将所有元素置零。
- `'A'`是字符常量，`"A"`是包含`'A'`和结束符`'\0'`的字符串字面量。
- `sizeof name`得到整个数组的字节数；`strlen(name)`统计首个`'\0'`之前的字节数，不包含结束符。
- 字符串内容用`strcmp(a, b) == 0`判断是否相等。`a == b`比较的是指针值。

## 函数

函数原型声明返回类型、函数名和参数类型；函数定义给出具体实现。调用前应让编译器看到声明或定义。

```c
#include <stdio.h>

int sum(const int a[], size_t n);  // 声明

int main(void) {
    int scores[] = {80, 90, 85};
    size_t n = sizeof scores / sizeof scores[0];
    printf("%d\n", sum(scores, n));  // 调用，输出255
    return 0;
}

int sum(const int a[], size_t n) {  // 定义
    int total = 0;
    for (size_t i = 0; i < n; ++i) {
        total += a[i];
    }
    return total;
}
```

- `return 表达式;`返回结果并结束函数。返回类型为`void`的函数可用`return;`提前结束。
- 形参中的`const int a[]`会调整为`const int *a`。函数内的`sizeof a`得到的是指针大小，因此数组长度由调用者传入。
- 普通局部变量每次进入所在代码块时重新创建，未初始化时不能直接读取。`static`局部变量在多次调用之间保留其值。

## 指针与引用

指针保存地址。`&x`取得变量`x`的地址，`int *p = &x;`定义指向`x`的指针，`*p`访问该地址上的整数。

**C没有C++的引用类型，函数参数均按值传递。** 要让函数修改调用者的变量，可以把变量的地址传进去。下面的`a`和`b`是地址的副本，`*a`和`*b`访问的是原来的`x`和`y`。

```c
#include <stdio.h>

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main(void) {
    int x = 3, y = 5;
    swap(&x, &y);
    printf("%d %d\n", x, y);  // 5 3
    return 0;
}
```

| 写法                   | 含义                                                                  |
| ---------------------- | --------------------------------------------------------------------- |
| `int *p = NULL;`     | 空指针，不指向有效对象，不能解引用                                    |
| `const int *p = &x;` | 不能通过`p`修改`x`，但可改变`p`的指向                           |
| `int *const p = &x;` | 不能改变`p`的指向，但可通过`*p`修改`x`                          |
| `int **pp = &p;`     | 若`p`为`int *`，则`pp`指向指针变量`p`，可通过`*pp`修改`p` |

对数组`int a[3] = {10, 20, 30};`，令`int *p = a;`，则`p + 1`指向第二个元素，`*(p + 1)`与`a[1]`等价。`p + 3`可作为遍历的结束位置，但不能解引用。

## 结构体

`struct`将不同类型的成员组合成一个对象。`typedef`可为结构体类型定义别名。使用`.`访问对象的成员，使用`->`通过指针访问成员。

```c
#include <stdio.h>

typedef struct {
    int id;
    char name[20];
    double score;
} Student;

int main(void) {
    Student s = {.id = 1, .name = "Ada", .score = 85.0};
    Student *p = &s;
    p->score += 5.0;  // 等价于 (*p).score += 5.0
    printf("%d %s %.1f\n", s.id, s.name, s.score);  // 1 Ada 90.0
    return 0;
}
```

同类型的结构体可以直接赋值。`Student copy = s;`会复制包括`name`数组在内的所有成员。如果某个成员是指针，复制的是地址，不会另外复制它指向的数据。

## 输入输出

**printf与scanf**

`<stdio.h>`中的`printf`按照格式字符串输出值，`scanf`按照格式字符串读取数据并写入指定地址。

| 数据类型                | `printf`输出    | `scanf`输入     | 输入参数示例 |
| ----------------------- | ----------------- | ----------------- | ------------ |
| `int`                 | `%d`            | `%d`            | `&n`       |
| `unsigned int`        | `%u`            | `%u`            | `&count`   |
| `long`、`long long` | `%ld`、`%lld` | `%ld`、`%lld` | `&total`   |
| `size_t`              | `%zu`           | `%zu`           | `&size`    |
| `float`               | `%f`            | `%f`            | `&rate`    |
| `double`              | `%f`            | `%lf`           | `&score`   |
| `char`                | `%c`            | `%c`            | `&ch`      |
| `char name[20]`       | `%s`            | `%19s`          | `name`     |

```c
#include <stdio.h>

int main(void) {
    char name[20];
    double score;
    if (scanf("%19s %lf", name, &score) != 2) {
        return 1;
    }
    printf("%s: %.2f\n", name, score);  // 输入Ada 87.5，输出Ada: 87.50
    return 0;
}
```

- `printf`成功时返回输出的字符数，失败时返回负值。`%.2f`保留两位小数，`%%`输出一个百分号。
- `scanf`返回成功匹配并赋值的项数。上例要读两个值，因此检查返回值是否为2。若首次转换前就遇到输入结束或读取错误，则返回`EOF`。
- `%19s`最多读取19个非空白字符，给结束符`'\0'`留一个字节。读取包含空格的一整行可用`fgets(name, sizeof name, stdin)`，缓冲区足够时也会读入换行符。
- `%c`不跳过空白字符。若希望忽略前面的空格或换行，可用`scanf(" %c", &ch)`。

**putchar与getchar**

`getchar()`从标准输入读取一个字符，`putchar(ch)`向标准输出写入一个字符。用`int`接收读取结果，才能区分普通字符和表示输入结束或出错的`EOF`。

```c
#include <stdio.h>

int main(void) {
    int ch;
    while ((ch = getchar()) != EOF) {
        if (putchar(ch) == EOF) {
            return 1;
        }
    }
    return ferror(stdin) ? 1 : 0;
}
```

这个程序会原样输出读入的内容。在Linux终端的空行按`Ctrl+D`可结束输入。

## 文件操作（FILE*）

`FILE *`是指向文件流对象的指针。`fopen(路径, 模式)`成功时返回文件指针，失败时返回`NULL`。操作结束后用`fclose`关闭文件流。

| 模式     | 允许的操作 | 文件不存在时 | 文件已存在时                 |
| -------- | ---------- | ------------ | ---------------------------- |
| `"r"`  | 读         | 打开失败     | 从开头读取                   |
| `"w"`  | 写         | 创建         | 清空原内容                   |
| `"a"`  | 追加       | 创建         | 每次写入文件末尾             |
| `"r+"` | 读写       | 打开失败     | 保留原内容                   |
| `"w+"` | 读写       | 创建         | 清空原内容                   |
| `"a+"` | 读和追加   | 创建         | 保留原内容，每次写入文件末尾 |

二进制文件在模式中加`b`，例如`"rb"`、`"wb"`。

| 常用调用                         | 作用与返回值                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| `fprintf(fp, "%d\n", n)`       | 格式化写入，失败时返回负值                                                                    |
| `fscanf(fp, "%d", &n)`         | 格式化读取，成功读入一个整数时返回1                                                           |
| `fgets(buf, sizeof buf, fp)`   | 读入一行或一行的一部分，成功时返回`buf`，未读到数据就到达文件末尾或读取出错时返回`NULL`   |
| `fputs(str, fp)`               | 写入字符串，不自动追加换行符，失败时返回`EOF`                                               |
| `fread(buf, size, count, fp)`  | 读取最多`count`个元素，每个`size`字节，返回完整读取的元素个数                             |
| `fwrite(buf, size, count, fp)` | 写入`count`个元素，每个`size`字节，返回成功写入的元素个数                                 |
| `fseek(fp, offset, origin)`    | 相对于`SEEK_SET`（开头）、`SEEK_CUR`（当前位置）或`SEEK_END`（末尾）调整位置，成功返回0 |
| `ftell(fp)`                    | 返回当前文件位置，失败返回`-1L`                                                             |
| `fclose(fp)`                   | 刷新待写入的数据并关闭文件流，成功返回0，失败返回`EOF`                                      |

下面的程序创建或**清空当前目录的`scores.txt`**，写入两行成绩，再将文件位置移回开头读取：

```c
#include <stdio.h>

int main(void) {
    FILE *fp = fopen("scores.txt", "w+");
    if (fp == NULL) {
        perror("scores.txt");
        return 1;
    }

    if (fprintf(fp, "Ada 90\nLin 85\n") < 0 || fseek(fp, 0, SEEK_SET) != 0) {
        fclose(fp);
        return 1;
    }

    char line[64];
    while (fgets(line, sizeof line, fp) != NULL) {
        fputs(line, stdout);
    }
    int read_failed = ferror(fp);
    int close_failed = fclose(fp);
    return (read_failed || close_failed) ? 1 : 0;
}
```

按读取函数的返回值控制循环，不要写`while (!feof(fp))`。读到最后一条记录时，文件结束标志可能尚未设置。读取停止后再用`ferror(fp)`判断是否发生了错误。

## 内存操作

**malloc、calloc、realloc与free**

这四个函数声明在`<stdlib.h>`中。`malloc`和`realloc`接收**总字节数**，`calloc`分别接收**元素个数和每个元素的字节数**。

| 函数原型                                     | 参数说明                                                        | 作用与返回值                                                                                     |
| -------------------------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `void *malloc(size_t size);`               | `size`：申请的总字节数                                        | 分配连续内存，不初始化内容。成功返回首地址，失败返回`NULL`                                     |
| `void *calloc(size_t nmemb, size_t size);` | `nmemb`：元素个数；`size`：单个元素的字节数                 | 为数组分配内存，将所有位清零。成功返回首地址，失败返回`NULL`                                   |
| `void *realloc(void *ptr, size_t size);`   | `ptr`：原内存块的首地址或`NULL`；`size`：调整后的总字节数 | 调整内存块大小，成功返回新地址，可能与原地址相同。申请非零大小失败时返回`NULL`，原内存块仍有效 |
| `void free(void *ptr);`                    | `ptr`：尚未释放的动态内存块首地址或`NULL`                   | 释放内存，无返回值。`free(NULL)`不执行任何操作                                                 |

**分配与扩容**

- 给`n`个整数分配空间写作`int *p = malloc(n * sizeof *p);`。`sizeof *p`表示一个元素的大小，`sizeof p`表示指针本身的大小。C中无需强制转换`malloc`的返回值。
- 如果`n`来自外部输入，先检查数量是否合理。计算字节数前，用`n > SIZE_MAX / sizeof *p`判断乘积是否会溢出，`SIZE_MAX`定义在`<stdint.h>`中。
- `realloc`保留新旧大小中较小范围内的内容，扩展部分未初始化。用临时指针接收结果，成功后再更新原指针，旧指针及指向原块内部的指针均不再有效。
- `realloc(NULL, size)`等价于`malloc(size)`。不再需要空间时直接调用`free`，不要用`realloc(ptr, 0)`代替。释放后不能继续访问或重复释放。

**示例：** 先保存两名学生的成绩，再扩容加入第三名学生，最后用计数数组统计90分的人数。

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *scores = malloc(2 * sizeof *scores);
    if (scores == NULL) {
        return 1;
    }
    scores[0] = 90;
    scores[1] = 85;

    int *tmp = realloc(scores, 3 * sizeof *scores);
    if (tmp == NULL) {
        free(scores);  // 扩容失败，原内存仍由调用者释放
        return 1;
    }
    scores = tmp;
    scores[2] = 90;

    int *freq = calloc(101, sizeof *freq);  // 分数范围为0到100，计数初值均为0
    if (freq == NULL) {
        free(scores);
        return 1;
    }
    for (size_t i = 0; i < 3; ++i) {
        ++freq[scores[i]];
    }
    printf("%d\n", freq[90]);  // 2

    free(freq);
    free(scores);
    return 0;
}
```

**memset、memcpy、memmove与memcmp**

这四个函数声明在`<string.h>`中，操作的是已有的内存，长度`n`的单位都是**字节**。它们不会在遇到`'\0'`时提前停止。

| 函数原型                                                                   | 参数说明                                            | 作用与返回值                                                                 |
| -------------------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------- |
| `void *memset(void *s, int c, size_t n);`                                | `s`：目标起点；`c`：填充值；`n`：字节数       | 将`c`转换为`unsigned char`后逐字节填充，返回`s`                        |
| `void *memcpy(void *restrict dest, const void *restrict src, size_t n);` | `dest`：目标起点；`src`：源起点；`n`：字节数  | 从`src`复制到`dest`，两段区域不能重叠，返回`dest`                      |
| `void *memmove(void *dest, const void *src, size_t n);`                  | `dest`：目标起点；`src`：源起点；`n`：字节数  | 从`src`复制到`dest`，允许两段区域重叠，返回`dest`                      |
| `int memcmp(const void *s1, const void *s2, size_t n);`                  | `s1`、`s2`：两段内存的起点；`n`：比较的字节数 | 按`unsigned char`逐字节比较。相同返回0，否则由首个不同字节决定结果为负或正 |

**示例：** 在`"ABC"`前插入`'X'`。右移时源和目标属于同一数组且范围重叠，需要用`memmove`，并将结束符一起移动。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char buf[8];
    memset(buf, 0, sizeof buf);
    memcpy(buf, "ABC", 3);          // buf[3]仍为'\0'
    memmove(buf + 1, buf, 4);       // 右移'A'、'B'、'C'和'\0'
    buf[0] = 'X';

    if (memcmp(buf, "XABC", sizeof "XABC") == 0) {
        puts(buf);                  // XABC
    }
    return 0;
}
```

注意：`memset(a, 1, sizeof a)`把每个字节填成1，不能用来将`int`数组的每个元素设为1。结构体可能包含填充字节，判断成员值是否相等时应逐个比较成员。
