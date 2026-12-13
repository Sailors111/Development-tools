# C语言语法速查

[基础语法](#基础语法) · [字符串函数](#字符串函数) · [输入输出](#输入输出) · [文件操作](#文件操作) · [内存操作](#内存操作)

采用C17标准。每个示例可单独编译：`gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o main`。

| 想做什么 | 常用函数 | 头文件 |
| --- | --- | --- |
| 比较、查找、拆分字符串 | `strcmp`、`strchr`、`strstr`、`strtok` | `<string.h>` |
| 将字符串转为数字 | `strtol`、`strtod` | `<stdlib.h>` |
| 读一行、解析字段、格式化输出 | `fgets`、`sscanf`、`snprintf` | `<stdio.h>` |
| 打开、读写、定位、关闭文件 | `fopen`、`fread`、`fwrite`、`fseek`、`fclose` | `<stdio.h>` |
| 申请、扩容、释放内存 | `malloc`、`calloc`、`realloc`、`free` | `<stdlib.h>` |
| 填充、复制、比较字节 | `memset`、`memcpy`、`memmove`、`memcmp` | `<string.h>` |

## 基础语法

**变量与数据类型**

| 类别 | 常用写法 | 要点 |
| --- | --- | --- |
| 整型 | `int n = 10;`、`long long sum = 0LL;` | 按取值范围选用`short`、`int`、`long`、`long long` |
| 无符号整型 | `unsigned int count = 10U;` | 只表示非负整数，注意减法可能回绕 |
| 浮点型 | `float rate = 0.5f;`、`double pi = 3.14;` | 浮点常量默认是`double`，后缀`f`和`L`分别表示`float`和`long double` |
| 字符与字符串 | `char ch = 'A';`、`char s[] = "A";` | `s`含两个字节：`'A'`和`'\0'` |
| 布尔型 | `bool ok = true;` | C17需包含`<stdbool.h>`；条件中0为假，非0为真 |
| 空类型 | `void reset(void);` | 前一个`void`表示无返回值，后一个表示无参数 |
| 限定与存储 | `const int max = 100;`、`static int calls;` | `const`限定只读；局部`static`变量在多次调用间保留值 |
| 类型转换 | `(double)sum / n` | `175 / 2`为87，`(double)175 / 2`为87.5 |
| 字节数 | `size_t bytes = sizeof(int);` | `sizeof`返回`size_t`，`sizeof(char)`恒为1 |

**常用运算符**

| 类别 | 运算符 | 示例 |
| --- | --- | --- |
| 算术与赋值 | `+`、`-`、`*`、`/`、`%`、`=`、`+=`、`-=` | `sum += n % 10;`累加个位数 |
| 自增、自减 | `++`、`--` | `++i`取递增后的值，`i++`取递增前的值 |
| 比较与逻辑 | `==`、`!=`、`<`、`<=`、`>`、`>=`、`&&`、`\|\|`、`!` | `x >= 0 && x <= 100` |
| 按位 | `&`、`\|`、`^`、`~`、`<<`、`>>` | `1U << 3`得到8 |
| 条件 | `? :` | `a > b ? a : b`取较大值 |

**程序控制结构**

| 结构 | 写法 | 执行规则 |
| --- | --- | --- |
| 顺序 | `int x = 1; x += 2;` | 按语句顺序执行 |
| 选择 | `if (条件) { ... } else if (条件) { ... } else { ... }` | 执行首个条件为真的分支，否则执行可选的`else` |
| 选择 | `switch (x) { case 1: ... break; default: ... }` | 按整数值匹配`case`；没有`break`等跳转时继续向下执行 |
| 循环 | `for (int i = 0; i < n; ++i) { ... }` | 初始化一次，每轮判断条件、执行循环体、更新变量 |
| 循环 | `while (条件) { ... }`、`do { ... } while (条件);` | 前者先判断，后者至少执行一次 |
| 跳转 | `break;`、`continue;`、`return x;` | 分别退出最近的循环或`switch`、跳过本轮剩余语句、从函数返回 |

**数组、函数、指针与结构体**

| 用途 | 写法 | 要点 |
| --- | --- | --- |
| 初始化数组 | `int a[5] = {1, 2};` | 其余元素为0，有效下标为0到4 |
| 访问二维数组 | `int m[2][3] = {0};` | `m[1][2]`是第2行第3列 |
| 计算元素个数 | `sizeof a / sizeof a[0]` | `a`必须是数组，不能是指针 |
| 声明函数 | `int sum(const int a[], size_t n);` | 数组形参调整为指针，长度单独传入 |
| 取地址与解引用 | `int *p = &x; *p = 3;` | C按值传参，要修改调用者的变量可传其地址 |
| 指针运算 | `int *p = a;` | `p + 1`指向下一个元素，`*(p + 1)`等价于`a[1]` |
| 指针限定 | `const int *p`、`int *const p = &x;` | 前者不能通过`p`修改对象，后者不能改变`p`的指向 |
| 结构体 | `typedef struct { int id; } Student;` | 对象用`s.id`，指针用`ptr->id`，等价于`(*ptr).id` |

## 字符串函数

**长度、比较与查找：`<string.h>`**

C字符串以`'\0'`结尾。对于`char s[16] = "Ada";`，`sizeof s`是缓冲区容量16，`strlen(s)`是内容长度3，存储这个字符串至少需要4字节。UTF-8文本的字节数不一定等于字符数。

| 调用 | 作用 | 返回值或示例 |
| --- | --- | --- |
| `strlen(s)` | 统计首个`'\0'`之前的字节数 | `size_t`，不含结束符 |
| `strcmp(a, b)` | 按字节比较两个字符串 | 小于、等于、大于分别返回负数、0、正数；判断内容相等用`strcmp(a, b) == 0` |
| `strncmp(a, b, n)` | 最多比较前`n`字节 | `strncmp("main.c", "main", 4) == 0` |
| `strchr(s, c)`、`strrchr(s, c)` | 查找字符`c`首次、末次出现的位置 | 返回指向该字符的指针，找不到返回`NULL` |
| `strstr(s, sub)` | 查找子串`sub`首次出现的位置 | 返回指向匹配起点的指针，找不到返回`NULL` |
| `strspn(s, set)` | 统计开头连续属于`set`的字节数 | `strspn("123abc", "0123456789")`为3 |
| `strcspn(s, set)` | 统计开头连续不属于`set`的字节数 | 若没有遇到集合中的字符，返回`strlen(s)` |

**复制、拼接与拆分：`<string.h>`**

`dst`表示可写的目标数组，`src`表示源字符串。拼接前，`dst`必须已经包含以`'\0'`结尾的字符串。下面四个复制、拼接函数都返回`dst`，要求目标空间足够且源和目标不重叠。

| 调用 | 会写入多少 | 容易混淆的地方 |
| --- | --- | --- |
| `strcpy(dst, src)` | 复制`strlen(src) + 1`字节 | 包括末尾的`'\0'`，不检查容量 |
| `strncpy(dst, src, n)` | 写满`n`字节，源较短时补零 | 若源长度不小于`n`，不会自动补结束符 |
| `strcat(dst, src)` | 从`dst`原结束符处追加`src`及其结束符 | 总容量至少为`strlen(dst) + strlen(src) + 1` |
| `strncat(dst, src, n)` | 最多追加`n`个内容字节，再写一个结束符 | `n`是最多追加的长度，不是整个目标数组的容量 |

- **拼接并检查截断**：用`snprintf(dst, sizeof dst, "%s%s", a, b)`，返回值的判断见[输入输出](#输入输出)。
- **逐段拆分**：首次调用`strtok(s, ",;")`，之后用`strtok(NULL, ",;")`，没有下一段时返回`NULL`。它会修改原数组、跳过连续分隔符，不能传字符串字面量。

**示例：** 从路径中提取文件名，判断扩展名是否为`.c`。查找函数返回的是原字符串中的位置，无需另行分配或释放。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    const char *path = "src/main.c";
    const char *slash = strrchr(path, '/');
    const char *name = slash ? slash + 1 : path;
    const char *ext = strrchr(name, '.');
    if (ext && strcmp(ext, ".c") == 0) {
        puts(name);  // main.c
    }
    return 0;
}
```

**字符串转数字：`<stdlib.h>`**

| 调用 | 参数 | 返回值 |
| --- | --- | --- |
| `strtol(s, &end, base)` | `base`为进制，常用10；`end`指向首个未转换的字符 | 转换后的`long` |
| `strtod(s, &end)` | `s`为待转换字符串，`end`记录停止位置 | 转换后的`double` |

需要区分合法的0、无效输入和越界时，优先用`strtol`而非`atoi`。下面只接受能完整转换为`long`的十进制整数：

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    const char *s = "1024";
    char *end;
    errno = 0;
    long n = strtol(s, &end, 10);
    if (end == s || *end != '\0' || errno == ERANGE) {
        return 1;  // 没有数字、存在多余字符或结果超出范围
    }
    printf("%ld\n", n);  // 1024
    return 0;
}
```

## 输入输出

**按输入来源和输出目标选函数：`<stdio.h>`**

| 场景 | 调用示例 | 返回值与注意事项 |
| --- | --- | --- |
| 标准输入 | `scanf("%d", &n)` | 返回成功赋值的项数；匹配失败可返回0，首次转换前输入结束或读取失败返回`EOF` |
| 标准输出 | `printf("%d\n", n)` | 返回输出字符数，出错返回负值 |
| 从字符串解析 | `sscanf(line, "%d %d", &x, &y)` | 与`scanf`的返回规则相同，读取两个整数时检查`== 2` |
| 写入字符数组 | `snprintf(buf, cap, "%s:%d", name, n)` | `cap`包括结束符空间；返回未截断时所需的内容长度，不含结束符，出错返回负值 |
| 读写单个字符 | `getchar()`、`putchar(ch)` | 成功返回字符值；读取结束或读写失败返回`EOF`。用`int`接收读取结果 |
| 读取一行 | `fgets(buf, sizeof buf, stdin)` | 最多读入`sizeof buf - 1`字节，保留读到的换行符，成功补`'\0'`并返回`buf`；未读到数据就结束或出错时返回`NULL` |
| 输出一行 | `puts(s)` | 输出字符串并追加换行，成功返回非负值，出错返回`EOF` |

**格式说明符**

| 变量声明 | `printf`格式 | `scanf`格式 | `scanf`参数 |
| --- | --- | --- | --- |
| `int n;` | `%d` | `%d` | `&n` |
| `unsigned int n;` | `%u` | `%u` | `&n` |
| `long n;`、`long long n;` | `%ld`、`%lld` | `%ld`、`%lld` | `&n` |
| `size_t n;` | `%zu` | `%zu` | `&n` |
| `float x;` | `%f` | `%f` | `&x` |
| `double x;` | `%f` | `%lf` | `&x` |
| `long double x;` | `%Lf` | `%Lf` | `&x` |
| `char ch;` | `%c` | `%c` | `&ch` |
| `char name[20];` | `%s` | `%19s` | `name` |

- **输出格式**：`%.2f`保留两位小数，`%04d`表示宽度至少为4、不足补零，`%%`输出百分号。
- **读取单词**：`%19s`遇到空白就停止，最多读取19个字节，给`'\0'`留一个位置。`%c`不跳过空白，`" %c"`会先跳过空白。
- **读取整行**：`scanf`可能留下换行符，导致紧随其后的`fgets`只读到换行。可以先用`fgets`读一行，再用`sscanf`解析字段。若缓冲区已满且未读到换行，行的剩余部分可能还在输入流中。

**示例：** 读取含空格的姓名，去掉行尾换行符，再拼接问候语。输入`Ada Lovelace`，输出`Hello, Ada Lovelace!`。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char name[64], msg[80];
    if (fgets(name, sizeof name, stdin) == NULL) {
        return 1;
    }
    name[strcspn(name, "\r\n")] = '\0';

    int n = snprintf(msg, sizeof msg, "Hello, %s!", name);
    if (n < 0 || (size_t)n >= sizeof msg) {
        return 1;  // 格式化出错或输出被截断
    }
    puts(msg);
    return 0;
}
```

## 文件操作

**打开与关闭：`<stdio.h>`**

`FILE *fp = fopen("data.txt", "r");`打开文件，失败返回`NULL`。调用`fclose(fp)`关闭已打开的流，成功返回0，失败返回`EOF`。写入错误可能在关闭时才报告。

| 模式 | 允许的操作 | 文件不存在时 | 文件已存在时 |
| --- | --- | --- | --- |
| `"r"` | 只读 | 打开失败 | 从开头读取 |
| `"w"` | 只写 | 创建 | **清空原内容** |
| `"a"` | 追加 | 创建 | 每次写入文件末尾 |
| `"r+"` | 读写 | 打开失败 | 保留原内容，从开头开始 |
| `"w+"` | 读写 | 创建 | **清空原内容** |
| `"a+"` | 读和追加 | 创建 | 保留原内容，每次写入文件末尾 |

二进制模式加`b`，例如`"rb"`或`"wb"`。读写模式下，从写切换到读前先用`fflush`或定位函数；从读切换到写前先定位，除非上次读取已遇到文件末尾。

**按字符、文本或二进制块读写**

| 读取 | 写入 | 参数与返回值 |
| --- | --- | --- |
| `fgetc(fp)` | `fputc(ch, fp)` | 成功返回字符值；用`int`接收，检查`EOF` |
| `fgets(buf, cap, fp)` | `fputs(s, fp)` | 读取成功返回`buf`，结束或出错返回`NULL`；写入不自动换行，失败返回`EOF` |
| `fscanf(fp, "%d", &n)` | `fprintf(fp, "%d\n", n)` | 读取检查成功赋值的项数；写入返回字符数，出错返回负值 |
| `fread(buf, size, count, fp)` | `fwrite(buf, size, count, fp)` | `size`是每个元素的字节数，`count`是元素个数，返回完整读写的元素个数 |

例如，`fread(buf, 1, sizeof buf, fp)`按字节读取，返回读到的字节数，**不会自动补`'\0'`**。`fwrite(buf, 1, n, fp)`应检查返回值是否等于`n`。

**定位与状态**

| 调用 | 作用及返回值 |
| --- | --- |
| `fseek(fp, offset, origin)` | 相对`SEEK_SET`（开头）、`SEEK_CUR`（当前位置）或`SEEK_END`（末尾）定位，成功返回0。文本流宜用偏移0，或用`ftell`保存的位置配合`SEEK_SET` |
| `ftell(fp)` | 返回当前位置，失败返回`-1L` |
| `rewind(fp)` | 回到开头并清除错误和结束标志，无返回值 |
| `fflush(fp)` | 将待输出的数据交给底层环境，成功返回0，失败返回`EOF`。不能用`fflush(stdin)`清理标准输入 |
| `feof(fp)`、`ferror(fp)` | 分别检查结束标志、错误标志，标志已设置时返回非0 |
| `clearerr(fp)` | 清除结束和错误标志，不改变文件位置 |

**示例：** 用`tmpfile()`创建临时文件，写入两行后从头读取。用读取函数的返回值控制循环，退出后再检查`ferror`，不要用`while (!feof(fp))`预测下一次读取。

```c
#include <stdio.h>

int main(void) {
    FILE *fp = tmpfile();
    if (fp == NULL) {
        perror("tmpfile");
        return 1;
    }

    if (fprintf(fp, "Ada 90\nLin 85\n") < 0 || fseek(fp, 0, SEEK_SET) != 0) {
        fclose(fp);
        return 1;
    }

    char line[64];
    while (fgets(line, sizeof line, fp) != NULL) {
        if (fputs(line, stdout) == EOF) {
            fclose(fp);
            return 1;
        }
    }
    int read_failed = ferror(fp);
    int close_failed = fclose(fp);  // 关闭后临时文件自动删除
    return (read_failed || close_failed) ? 1 : 0;
}
```

## 内存操作

**动态内存分配：`<stdlib.h>`**

`malloc`和`realloc`接收**总字节数**，`calloc`分别接收**元素个数和每个元素的字节数**。

| 函数原型 | 参数说明 | 作用与返回值 |
| --- | --- | --- |
| `void *malloc(size_t size);` | `size`：申请的总字节数 | 分配连续内存，不初始化内容。成功返回首地址，失败返回`NULL` |
| `void *calloc(size_t nmemb, size_t size);` | `nmemb`：元素个数；`size`：单个元素的字节数 | 为数组分配内存，将所有位清零。成功返回首地址，失败返回`NULL` |
| `void *realloc(void *ptr, size_t size);` | `ptr`：原内存块的首地址或`NULL`；`size`：调整后的总字节数 | 调整内存块大小，成功返回新地址，可能与原地址相同。申请非零大小失败时返回`NULL`，原内存块仍有效 |
| `void free(void *ptr);` | `ptr`：尚未释放的动态内存块首地址或`NULL` | 释放内存，无返回值。`free(NULL)`不执行任何操作 |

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

**按字节操作内存：`<string.h>`**

下列函数操作已有的内存，长度`n`的单位是**字节**，遇到`'\0'`不会提前停止。复制`count`个数组元素时传入`count * sizeof a[0]`，并保证源和目标范围都有效。

| 函数原型 | 参数说明 | 作用与返回值 |
| --- | --- | --- |
| `void *memset(void *s, int c, size_t n);` | `s`：目标起点；`c`：填充值；`n`：字节数 | 将`c`转换为`unsigned char`后逐字节填充，返回`s` |
| `void *memcpy(void *restrict dest, const void *restrict src, size_t n);` | `dest`：目标起点；`src`：源起点；`n`：字节数 | 从`src`复制到`dest`，两段区域不能重叠，返回`dest` |
| `void *memmove(void *dest, const void *src, size_t n);` | `dest`：目标起点；`src`：源起点；`n`：字节数 | 从`src`复制到`dest`，允许两段区域重叠，返回`dest` |
| `int memcmp(const void *s1, const void *s2, size_t n);` | `s1`、`s2`：两段内存的起点；`n`：比较的字节数 | 按`unsigned char`逐字节比较。相同返回0，否则由首个不同字节决定结果为负或正 |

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
