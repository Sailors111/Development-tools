# C 标准库函数速查手册

> 环境约定：C11 / C17、Linux x86-64、glibc。仅收录 ISO C 标准库函数，并在“基本原理”中说明其在 Linux/glibc 下的底层实现与系统调用关系。

## 目录

- [1. 字符串函数](#1-字符串函数)
- [2. 内存操作函数](#2-内存操作函数)
- [3. 动态内存分配函数](#3-动态内存分配函数)
- [4. 文件操作函数](#4-文件操作函数)
- [5. 标准 I/O 函数](#5-标准-io-函数)
- [6. 通用工具、排序与进程环境函数](#6-通用工具排序与进程环境函数)
- [7. 字符分类与转换函数](#7-字符分类与转换函数)

---

## 1. 字符串函数

### 1.1 strlen

计算以 `'\0'` 结尾的字符串长度（不含末尾空字符）。

```c
#include <string.h>
size_t strlen(const char *s);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 以 `'\0'` 结尾的字符串首地址，不可为 `NULL` |
| 返回值 | `size_t` | 字符串内容字节数（不含末尾 `'\0'`） |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：从 `s` 开始按字节向高地址扫描，直到遇到首个 `'\0'`。glibc 通过 GNU IFUNC 在加载时自动绑定 SSE2/AVX2/AVX-512 向量汇编，一次并行检测 16～64 字节（并按页对齐避免跨入未映射页）。若字符串缺少 `'\0'` 导致越界访问未映射页，会触发 `SIGSEGV`。

---

### 1.2 strcmp

按字典序比较两个以 `'\0'` 结尾的字符串。

```c
#include <string.h>
int strcmp(const char *s1, const char *s2);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s1` | `const char *` | 第一个以 `'\0'` 结尾的字符串 |
| `s2` | `const char *` | 第二个以 `'\0'` 结尾的字符串 |
| 返回值 | `int` | 按 `unsigned char` 比较首个不同字节：`s1 < s2` 返回负数，相等返回 `0`，`s1 > s2` 返回正数 |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：同步扫描两串并利用 SIMD 向量比较，遇到首个不同字节或任一串结束符即停止。标准只保证返回值符号，不保证具体为 `-1` 或 `1`。

---

### 1.3 strncmp

按字典序比较两个字符串的前 `n` 个字节。

```c
#include <string.h>
int strncmp(const char *s1, const char *s2, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s1` | `const char *` | 第一个字符串 |
| `s2` | `const char *` | 第二个字符串 |
| `n` | `size_t` | 最多比较的字节数 |
| 返回值 | `int` | 前 `n` 字节内（或遇到 `'\0'` 前）首个不同字节的大小关系：负数、`0` 或正数 |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：带长度上限的字典序比较，遇 `'\0'` 或比满 `n` 字节即停；常用于前缀匹配和定长字段比较。

---

### 1.4 strcpy

将源字符串连同末尾的 `'\0'` 完整复制到目标缓冲区。

```c
#include <string.h>
char *strcpy(char *restrict dst, const char *restrict src);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `char *restrict` | 可写目标缓冲区，容量须 `>= strlen(src) + 1`，不得与 `src` 重叠 |
| `src` | `const char *restrict` | 以 `'\0'` 结尾的源字符串 |
| 返回值 | `char *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：将 `src` 的所有字节连同末尾 `'\0'` 一并复制到 `dst`（glibc 底层等价于探测长度加向量化拷贝）。不检查目标容量，存在缓冲区溢出风险。

---

### 1.5 strncpy

从源字符串向目标缓冲区严格写入 `n` 个字节（不足补 `'\0'`）。

```c
#include <string.h>
char *strncpy(char *restrict dst, const char *restrict src, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `char *restrict` | 可写目标缓冲区，至少 `n` 字节，不得与 `src` 重叠 |
| `src` | `const char *restrict` | 源字符串 |
| `n` | `size_t` | 严格写入到 `dst` 的总字节数 |
| 返回值 | `char *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：最多从 `src` 复制 `n` 字节。若 `src` 长度小于 `n`，剩余位置全部用 `'\0'` 补齐；若前 `n` 字节没有 `'\0'`，**结果不会自动补 `'\0'`**，调用者须手动封尾（更推荐用 `snprintf` 替代）。

---

### 1.6 strcat

将源字符串追加拼接到目标字符串的末尾。

```c
#include <string.h>
char *strcat(char *restrict dst, const char *restrict src);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `char *restrict` | 已有有效字符串的目标缓冲区，容量须 `>= strlen(dst) + strlen(src) + 1` |
| `src` | `const char *restrict` | 要追加的源字符串，不得与 `dst` 重叠 |
| 返回值 | `char *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：先执行一次类似 `strlen(dst)` 定位 `dst` 原有的 `'\0'`，再从该位置覆盖拷贝 `src` 及末尾 `'\0'`。在循环中反复调用会因重复扫描前缀退化为 `O(n²)`。

---

### 1.7 strncat

最多将源字符串的前 `n` 个字节追加到目标字符串末尾，并自动补写 `'\0'`。

```c
#include <string.h>
char *strncat(char *restrict dst, const char *restrict src, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `char *restrict` | 已有有效字符串的目标缓冲区 |
| `src` | `const char *restrict` | 追加的源字符串，不得与 `dst` 重叠 |
| `n` | `size_t` | 最多从 `src` 追加的内容字节数（不含末尾自动补上的 `'\0'`） |
| 返回值 | `char *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：找到 `dst` 的结束符后最多复制 `n` 字节，且**必然在末尾补写一个 `'\0'`**。因此最多写入 `n + 1` 字节，传入 `n` 时应为 `sizeof(dst) - strlen(dst) - 1`。

---

### 1.8 strchr

在字符串中从前向后查找指定字符首次出现的位置。

```c
#include <string.h>
char *strchr(const char *s, int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 待搜索字符串 |
| `c` | `int` | 目标字符（内部转换为 `unsigned char`，允许传 `'\0'` 定位结尾） |
| 返回值 | `char *` | 指向 `s` 中首次出现 `c` 的地址；未找到返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：使用 SIMD 向量指令并行同时探测目标字节 `c` 和终止符 `'\0'`。返回的是指向原串内部的指针，不分配新内存。

---

### 1.9 strrchr

在字符串中查找指定字符最后一次出现的位置。

```c
#include <string.h>
char *strrchr(const char *s, int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 待搜索字符串 |
| `c` | `int` | 目标字符（允许传 `'\0'`） |
| 返回值 | `char *` | 指向 `s` 中最后一次出现 `c` 的地址；未找到返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：扫描至串尾并记录最后一次命中位置，常用于按 `'/'` 或 `'.'` 提取文件名与扩展名。

---

### 1.10 strstr

在主串中查找指定子串首次出现的位置。

```c
#include <string.h>
char *strstr(const char *haystack, const char *needle);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `haystack` | `const char *` | 主串 |
| `needle` | `const char *` | 待查找子串 |
| 返回值 | `char *` | 首次匹配子串的首地址；`needle` 为空串返回 `haystack`；未找到返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：短子串走特化向量扫描；长子串在 glibc 中采用线性最坏时间复杂度 `O(n + m)` 的 Two-Way 字符串匹配算法，避免朴素回溯的 `O(n * m)` 退化。

---

### 1.11 strcspn

计算字符串开头连续不包含指定字符集中任一字符的长度。

```c
#include <string.h>
size_t strcspn(const char *s, const char *reject);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 待扫描字符串 |
| `reject` | `const char *` | 需避开的字符集合（以 `'\0'` 结尾） |
| 返回值 | `size_t` | `s` 开头连续不含 `reject` 中任意字符的字节数（均未命中则等于 `strlen(s)`） |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：构建 256 字节查找表（或在支持 SSE4.2 的 x86-64 上利用 `pcmpistri` 指令）检测字符命中，常用于 `line[strcspn(line, "\r\n")] = '\0'` 去除行尾换行。

---

### 1.12 strtok

按指定的分隔符集合将可写字符串依次切分为若干片段。

```c
#include <string.h>
char *strtok(char *restrict str, const char *restrict delim);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `str` | `char *restrict` | 首次调用传可写字符数组；后续调用传 `NULL` 继续切分 |
| `delim` | `const char *restrict` | 分隔符字符集合（连续分隔符会合并跳过） |
| 返回值 | `char *` | 当前非空片段首地址；无更多片段时返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：跳过前导分隔符，扫描到下一个分隔符时**直接原地将其改写为 `'\0'`**，并用函数内部静态指针记录下次扫描起点。因此不能传入只读字符串字面量，且不支持嵌套调用或多线程并发（多线程环境应改用 POSIX 的 `strtok_r`）。

---

### 1.13 strtol

将字符串按指定进制解析转换为 `long` 类型整数。

```c
#include <stdlib.h>
long strtol(const char *restrict nptr, char **restrict endptr, int base);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `nptr` | `const char *restrict` | 待解析字符串（自动跳过前导空白和可选正负号） |
| `endptr` | `char **restrict` | 若非 `NULL`，写回首个未参与转换的字符地址 |
| `base` | `int` | 进制 `2`～`36`，或 `0`（自动按 `0x`/`0`/十进制前缀识别） |
| 返回值 | `long` | 成功返回转换值；无有效数字返回 `0`（且 `*endptr == nptr`）；溢出返回 `LONG_MAX`/`LONG_MIN` 并设 `errno = ERANGE` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：按状态机跳过空白、解析符号与进制前缀并逐位做带溢出检查的累加。因合法 `0` 与错误返回值重合，调用前必须手动 `errno = 0`，随后检查 `endptr == nptr`、`*endptr != '\0'` 及 `errno == ERANGE`。

---

### 1.14 strtod

将字符串解析转换为 `double` 类型双精度浮点数。

```c
#include <stdlib.h>
double strtod(const char *restrict nptr, char **restrict endptr);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `nptr` | `const char *restrict` | 待解析浮点串（支持科学计数法、十六进制浮点、`inf`/`nan`） |
| `endptr` | `char **restrict` | 若非 `NULL`，写回停止解析处的字符地址 |
| 返回值 | `double` | 成功返回转换值；上溢返回 `±HUGE_VAL`、下溢可能返回 `0.0`，同时置 `errno = ERANGE` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：在用户态按当前 locale 的小数点规则做十进制到 IEEE 754 双精度浮点数的精确舍入转换（必要时启用多精度整数运算保证最近偶数舍入）。

---

## 2. 内存操作函数

### 2.1 memcpy

按指定字节数将源内存块高速复制到互不重叠的目标内存块。

```c
#include <string.h>
void *memcpy(void *restrict dst, const void *restrict src, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `void *restrict` | 目标内存首地址 |
| `src` | `const void *restrict` | 源内存首地址（**严禁与 `dst` 区间重叠**） |
| `n` | `size_t` | 复制的字节数（不因 `'\0'` 停止） |
| 返回值 | `void *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：glibc 通过 IFUNC 选择 AVX2/AVX-512 向量指令或 x86 `ERMS`（Enhanced `REP MOVSB`）高速搬运字节，大块时可能使用非临时存储指令（non-temporal store）避免污染 CPU 缓存。由于 `restrict` 假定无重叠，实现可能逆序或分块拷贝，重叠会破坏数据。

---

### 2.2 memmove

按指定字节数复制内存块，支持源区域与目标区域重叠。

```c
#include <string.h>
void *memmove(void *dst, const void *src, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `dst` | `void *` | 目标内存首地址 |
| `src` | `const void *` | 源内存首地址（**允许与 `dst` 区间重叠**） |
| `n` | `size_t` | 复制的字节数 |
| 返回值 | `void *` | 返回 `dst` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：在 glibc 中先比较地址范围；当 `dst > src` 且发生重叠时从高地址向低地址反向向量拷贝，否则走与 `memcpy` 相同的正向高速路径，性能几乎无额外损耗。

---

### 2.3 memset

用指定的单字节值填充一段连续内存区域。

```c
#include <string.h>
void *memset(void *s, int c, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `void *` | 目标内存首地址 |
| `c` | `int` | 填充字节值（截断为 `unsigned char` 后逐字节填充） |
| `n` | `size_t` | 填充的字节数 |
| 返回值 | `void *` | 返回 `s` |

**基本原理**
- **底层系统调用**：无（纯用户态 SIMD 填充）。
- **机制**：按字节重复写入（注意对 `int` 数组传 `1` 会得到 `0x01010101` 而非整数 `1`）。若对刚 `malloc` 分配的全新虚拟页执行 `memset`，首次写入会逐页触发内核**缺页异常（Page Fault）**，迫使内核真正分配并映射物理页框。

---

### 2.4 memcmp

按无符号字节逐位比较两块内存的前 `n` 个字节。

```c
#include <string.h>
int memcmp(const void *s1, const void *s2, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s1` | `const void *` | 第一块内存首地址 |
| `s2` | `const void *` | 第二块内存首地址 |
| `n` | `size_t` | 比较的字节数（遇 `'\0'` 不停止） |
| 返回值 | `int` | 按 `unsigned char` 比较首个不同字节：小于返回负数，全部相等返回 `0`，大于返回正数 |

**基本原理**
- **底层系统调用**：无（纯用户态 SIMD 比较）。
- **机制**：逐块比较原始内存字节。不能直接用于判断两个结构体是否相等，因为结构体对齐产生的填充字节（padding）内容未定义。

---

### 2.5 memchr

在指定长度的内存区域内查找某一字节值首次出现的位置。

```c
#include <string.h>
void *memchr(const void *s, int c, size_t n);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const void *` | 待搜索内存首地址 |
| `c` | `int` | 要查找的字节值（转换为 `unsigned char`） |
| `n` | `size_t` | 最多扫描的字节数 |
| 返回值 | `void *` | 首个匹配字节的地址；前 `n` 字节未找到返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态 SIMD 查找）。
- **机制**：不把 `'\0'` 当结束标志，严格扫描至多 `n` 字节，适用于二进制协议帧和含零字节的数据块搜索。

---

## 3. 动态内存分配函数

### 3.1 malloc

在堆上申请指定字节数的未初始化动态内存。

```c
#include <stdlib.h>
void *malloc(size_t size);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `size` | `size_t` | 请求分配的字节数（`0` 时行为由实现定义，glibc 返回一个唯一可 `free` 的小块指针） |
| 返回值 | `void *` | 成功返回满足最大基本对齐（x86-64 为 16 字节对齐）的未初始化内存首地址；失败返回 `NULL` 并设 `errno = ENOMEM` |

**基本原理**
- **底层系统调用**：按需触发 **`brk`**（小块扩展主堆，默认 `< 128 KiB`）或 **`mmap`**（大块匿名映射 `MAP_PRIVATE | MAP_ANONYMOUS`）。
- **机制**：glibc 的 `ptmalloc` 维护每线程 `tcache` 和多级 bin 空闲链表，常规请求只在用户态切分复用，不陷入内核。即使向内核申请了新空间，Linux 也采用**按需分页（Demand Paging）**，仅登记虚拟地址区间（VMA），直到首次访问触发缺页异常才分配物理页框。

---

### 3.2 calloc

在堆上为数组分配动态内存并将所有字节初始化为零。

```c
#include <stdlib.h>
void *calloc(size_t nmemb, size_t size);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `nmemb` | `size_t` | 元素个数 |
| `size` | `size_t` | 单个元素的字节数 |
| 返回值 | `void *` | 成功返回分配并**全位清零**的内存首地址；失败或 `nmemb * size` 溢出时返回 `NULL` 并设 `errno = ENOMEM` |

**基本原理**
- **底层系统调用**：同 `malloc`（按需触发 `brk` 或匿名 `mmap`）。
- **机制**：内置乘法溢出检查。当分配由内核全新匿名 `mmap` 提供的内存块时，由于 Linux 内核保证新匿名页全零，glibc 检查 `IS_MMAPPED` 标志后**直接跳过 `memset`**，既省拷贝开销又保留按需分页（未写入的页不占物理内存）；仅当复用旧堆块时才执行清零。

---

### 3.3 realloc

调整已分配动态内存块的大小，并保留原有有效数据。

```c
#include <stdlib.h>
void *realloc(void *ptr, size_t size);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `ptr` | `void *` | 先前由分配器返回的指针，或 `NULL`（等价 `malloc(size)`） |
| `size` | `size_t` | 调整后的新总字节数 |
| 返回值 | `void *` | 成功返回新块首地址（可能移动，保留 `min(旧, 新)` 字节数据，新增部分未初始化）；失败返回 `NULL` 且**原 `ptr` 仍有效** |

**基本原理**
- **底层系统调用**：堆内紧邻有空闲 chunk 时原地扩容（无系统调用）；`mmap` 分配的大块在 Linux 上调用 **`mremap`** 仅修改页表完成扩容（避免物理拷贝）；否则退化为 `malloc + memcpy + free`。
- **机制**：调用时必须先用临时变量接收返回值，避免失败时覆盖原指针造成内存泄漏；扩容成功后指向旧块内部的指针均已失效。

---

### 3.4 free

释放此前由动态内存分配函数申请的内存块。

```c
#include <stdlib.h>
void free(void *ptr);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `ptr` | `void *` | 尚未释放的分配块首地址，或 `NULL`（`free(NULL)` 安全无操作） |
| 返回值 | `void` | 无返回值 |

**基本原理**
- **底层系统调用**：堆内小块通常不触发系统调用（仅在堆顶积攒大块连续空闲时调用 **`brk`** 收缩或 **`madvise(MADV_DONTNEED)`** 归还物理页）；`mmap` 分配的大块直接调用 **`munmap`**。
- **机制**：`ptmalloc` 通过读取 `ptr` 前方 8 字节的 chunk 头获取大小与来源，小块放回 `tcache`/bin 供后续复用，因此释放后进程常驻内存（RSS）未必立刻下降。

---

## 4. 文件操作函数

> 本章收录以 `FILE *` 流对象和文件路径为核心的 C 标准文件操作函数（均声明于 `<stdio.h>`）。

### 4.1 fopen

按指定模式打开文件，并返回关联该文件的 `FILE *` 流指针。

```c
#include <stdio.h>
FILE *fopen(const char *restrict path, const char *restrict mode);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `path` | `const char *restrict` | 文件路径 |
| `mode` | `const char *restrict` | 打开模式：`"r"` 只读、`"w"` 清空/创建只写、`"a"` 追加、`"r+"`/`"w+"`/`"a+"` 读写（可加 `"b"` 二进制） |
| 返回值 | `FILE *` | 成功返回指向新流对象的指针；失败返回 `NULL` 并设置 `errno` |

**基本原理**
- **底层系统调用**：glibc 2.26+ 调用 **`openat(AT_FDCWD, path, flags, 0666)`**。
- **机制**：glibc 把 `mode` 映射为内核 `O_*` 标志（如 `"w"` → `O_WRONLY | O_CREAT | O_TRUNC`）陷入内核获取 `fd`，随后在用户态堆上分配 `FILE` 控制块；流缓冲区（通常 4 KiB）延迟到首次 I/O 时通过 `fstat` 判定文件/终端类型后分配。

---

### 4.2 fclose

刷新输出缓冲区、关闭 `FILE *` 文件流并释放相关资源。

```c
#include <stdio.h>
int fclose(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 已打开的文件流指针（调用后无论成败均不可再解引用） |
| 返回值 | `int` | 成功返回 `0`；失败返回 `EOF` 并设置 `errno` |

**基本原理**
- **底层系统调用**：有待写数据时先调 **`write`** 刷新用户态写缓冲，再调 **`close(fd)`** 关闭底层描述符。
- **机制**：释放用户态缓冲区与 `FILE` 结构体。注意 `fclose` 仅确保数据送入内核 Page Cache，不提供 `fsync` 级别的断电落盘保证；写入类文件务必检查 `fclose` 返回值，因为磁盘满等错误可能延迟到此步才暴露。

---

### 4.3 fflush

将输出流中尚未提交的用户态缓冲区数据立即写入底层系统。

```c
#include <stdio.h>
int fflush(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 待刷新的输出流；传 `NULL` 表示刷新当前进程全部打开的输出流 |
| 返回值 | `int` | 成功返回 `0`；失败返回 `EOF` 并设置 `errno` |

**基本原理**
- **底层系统调用**：调用 **`write`** 将用户态流缓冲区中累积的待写数据提交给内核 Page Cache。
- **机制**：仅跨越“用户态缓冲 → 内核页缓存”这一层边界，不触发磁盘刷盘。对输入流调用 `fflush(stdin)` 在标准 C 中属于未定义行为。

---

### 4.4 setvbuf

自定义指定 `FILE *` 文件流的缓冲模式与缓冲区大小。

```c
#include <stdio.h>
int setvbuf(FILE *restrict stream, char *restrict buf, int mode, size_t size);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *restrict` | 已打开且尚未执行任何 I/O 的流 |
| `buf` | `char *restrict` | 调用者提供的缓冲区；传 `NULL` 由库自动分配 |
| `mode` | `int` | `_IOFBF`（全缓冲）、`_IOLBF`（行缓冲）或 `_IONBF`（无缓冲） |
| `size` | `size_t` | 缓冲区字节数（`_IONBF` 时可传 `0`） |
| 返回值 | `int` | 成功返回 `0`；失败返回非 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态设置 `FILE` 结构体字段）。
- **机制**：覆盖 glibc 默认策略（普通文件默认全缓冲、连接终端的 `stdout` 行缓冲、`stderr` 无缓冲），控制何时触发底层 `read`/`write` 系统调用。

---

### 4.5 fgetc

从指定 `FILE *` 输入流中读取下一个字节。

```c
#include <stdio.h>
int fgetc(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 输入流 |
| 返回值 | `int` | 成功返回读到字节转 `unsigned char` 后的值（`0`～`255`）；遇 EOF 或出错返回 `EOF`（`-1`） |

**基本原理**
- **底层系统调用**：读缓冲非空时无系统调用；缓冲耗尽时调用 **`read`** 一次预读一整块（通常 4 KiB）进入用户态缓冲。
- **机制**：首次 `fgetc` 取走 1 字节后，内核文件偏移量会前进整块大小。必须用 `int` 而非 `char` 接收返回值，以区分字节 `0xFF` 与 `EOF`。

---

### 4.6 fputc

向指定 `FILE *` 输出流写入单个字节。

```c
#include <stdio.h>
int fputc(int c, FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | 待写出字符（内部转为 `unsigned char`） |
| `stream` | `FILE *` | 输出流 |
| 返回值 | `int` | 成功返回写出的无符号字符值；失败返回 `EOF` |

**基本原理**
- **底层系统调用**：缓冲未满时仅写入用户态 `FILE` 缓冲（无系统调用）；缓冲满、无缓冲或行缓冲遇到 `'\n'` 时调用 **`write`** 批量提交给内核。

---

### 4.7 fgets

从指定 `FILE *` 输入流安全读取一行文本（最多 `size - 1` 字节并自动补 `'\0'`）。

```c
#include <stdio.h>
char *fgets(char *restrict s, int size, FILE *restrict stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `char *restrict` | 接收缓冲区，至少 `size` 字节 |
| `size` | `int` | 缓冲区容量（最多读入 `size - 1` 字节，自动补 `'\0'`） |
| `stream` | `FILE *restrict` | 输入流（传 `stdin` 可安全替代已废弃的 `gets`） |
| 返回值 | `char *` | 成功返回 `s`（保留读到的 `'\n'`）；未读到字节即遇 EOF 或出错返回 `NULL` |

**基本原理**
- **底层系统调用**：基于用户态读缓冲，缓冲空时触发 **`read`**。
- **机制**：在流缓冲区内用 `memchr` 寻找 `'\n'` 并整段 `memcpy` 到 `s`，直到遇到换行、达到 `size - 1` 或 EOF，然后补写 `'\0'`。若单行超长，剩余字符留在流中由下次调用读取。

---

### 4.8 fputs

将字符串原样写入指定 `FILE *` 输出流（不自动追加换行符）。

```c
#include <stdio.h>
int fputs(const char *restrict s, FILE *restrict stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *restrict` | 以 `'\0'` 结尾的字符串（不输出 `'\0'`，不自动追加换行） |
| `stream` | `FILE *restrict` | 输出流 |
| 返回值 | `int` | 成功返回非负整数；失败返回 `EOF` |

**基本原理**
- **底层系统调用**：数据拷入流缓冲区，满时或触发行缓冲刷新条件时调用 **`write`**。
- **机制**：与 `puts` 不同，`fputs` 不会自动在末尾追加 `'\n'`。

---

### 4.9 fprintf

按格式控制串将数据格式化并写入指定 `FILE *` 输出流。

```c
#include <stdio.h>
int fprintf(FILE *restrict stream, const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *restrict` | 目标输出流（如文件流或 `stderr`） |
| `format` | `const char *restrict` | 格式控制串（含 `%d`、`%zu`、`%f`、`%s`、`%p` 等） |
| `...` | 可变参数 | 与格式串一一对应的待输出值（`float` 自动提升为 `double`） |
| 返回值 | `int` | 成功返回输出的字节数；发生输出或编码错误返回负值 |

**基本原理**
- **底层系统调用**：用户态解析格式串并写入流缓冲，按缓冲策略在满/刷新时调用 **`write`**。
- **机制**：glibc 内部对 `FILE` 加锁保证单次调用的线程原子性。严禁将外部不可信输入直接作为 `format` 参数传入。

---

### 4.10 fscanf

按格式控制串从指定 `FILE *` 输入流读取并解析数据。

```c
#include <stdio.h>
int fscanf(FILE *restrict stream, const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *restrict` | 源输入流 |
| `format` | `const char *restrict` | 格式控制串（读字符串应加宽度限制如 `%15s`；`double` 须用 `%lf`） |
| `...` | 可变参数 | 接收解析结果的变量地址（指针） |
| 返回值 | `int` | 成功赋值的输入项个数；首次转换前遇 EOF 或读取错误返回 `EOF` |

**基本原理**
- **底层系统调用**：从用户态读缓冲逐字节解析，缓冲空时调用 **`read`**。
- **机制**：匹配失败的字符会退回流缓冲中；循环中若不清理错误输入容易死循环，健壮解析通常推荐 `fgets` + `sscanf`/`strtol`。

---

### 4.11 fread

从指定 `FILE *` 输入流按固定元素大小批量读取二进制数据块。

```c
#include <stdio.h>
size_t fread(void *restrict ptr, size_t size, size_t nmemb, FILE *restrict stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `ptr` | `void *restrict` | 接收缓冲区，容量至少 `size * nmemb` 字节 |
| `size` | `size_t` | 单个元素的字节数 |
| `nmemb` | `size_t` | 期望读取的元素个数 |
| `stream` | `FILE *restrict` | 输入流 |
| 返回值 | `size_t` | 实际完整读取的**元素个数**（仅 `size == 1` 时等于字节数）；小于 `nmemb` 表示遇 EOF 或出错 |

**基本原理**
- **底层系统调用**：小块优先从 `FILE` 读缓冲拷贝，不足时调用 **`read`**；单次请求远大于流缓冲区时，glibc 会绕过用户态缓冲直接调 **`read`** 读入 `ptr` 以减少一次内存拷贝。
- **机制**：不追加 `'\0'`，适合二进制块读写。当文件剩余字节不足一个完整 `size` 时，该残缺元素不计入返回值。

---

### 4.12 fwrite

按固定元素大小向指定 `FILE *` 输出流批量写入二进制数据块。

```c
#include <stdio.h>
size_t fwrite(const void *restrict ptr, size_t size, size_t nmemb, FILE *restrict stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `ptr` | `const void *restrict` | 待写数据首地址 |
| `size` | `size_t` | 单个元素的字节数 |
| `nmemb` | `size_t` | 期望写入的元素个数 |
| `stream` | `FILE *restrict` | 输出流 |
| 返回值 | `size_t` | 实际完整写入的**元素个数**；小于 `nmemb` 表示发生写入错误 |

**基本原理**
- **底层系统调用**：小块攒入用户态写缓冲，满时调用 **`write`**；大块时先刷出旧缓冲再直接调 **`write`** 提交给内核 Page Cache。

---

### 4.13 fseek

将 `FILE *` 文件流的当前读写位置移动到相对于指定基准的偏移处。

```c
#include <stdio.h>
int fseek(FILE *stream, long offset, int whence);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 可定位的文件流（不可用于管道/套接字） |
| `offset` | `long` | 相对基准的字节偏移（可负） |
| `whence` | `int` | 基准：`SEEK_SET`（文件头）、`SEEK_CUR`（当前流位置）、`SEEK_END`（文件尾） |
| 返回值 | `int` | 成功返回 `0` 并清除 EOF 标志；失败返回 `-1` 并设置 `errno` |

**基本原理**
- **底层系统调用**：若有未刷出的写数据先调 **`write`**，再调用 **`lseek`** 移动内核 `struct file->f_pos`（若新位置仍落在当前读缓冲区间内，glibc 可纯用户态移动读指针以省去 `lseek`）。

---

### 4.14 ftell

获取 `FILE *` 文件流当前的逻辑读写偏移位置。

```c
#include <stdio.h>
long ftell(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 目标文件流 |
| 返回值 | `long` | 成功返回当前流的逻辑字节偏移；失败返回 `-1L` 并设置 `errno` |

**基本原理**
- **底层系统调用**：若流尚未缓存当前内核偏移，可能调用 **`lseek(fd, 0, SEEK_CUR)`** 同步基准位置。
- **机制**：返回的是流逻辑位置（内核偏移减去读缓冲未消费字节，或加上写缓冲未刷出字节），因而可能与内核偏移不同。

---

### 4.15 rewind

将 `FILE *` 文件流重置回文件开头，并同时清除 EOF 和错误标志。

```c
#include <stdio.h>
void rewind(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 目标文件流 |
| 返回值 | `void` | 无返回值 |

**基本原理**
- **底层系统调用**：内部等价于 `fseek(stream, 0L, SEEK_SET)`（按需触发 `write`/`lseek`）后再清除流内部错误与 EOF 标志位。
- **机制**：因无返回值无法获知定位是否失败，需要严格检错时应优先使用 `fseek` + `clearerr`。

---

### 4.16 feof

检测 `FILE *` 文件流是否已经触发文件结束（EOF）状态标志。

```c
#include <stdio.h>
int feof(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 目标文件流 |
| 返回值 | `int` | 流的 EOF 标志已置位返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态检查 `FILE->_flags` 位）。
- **机制**：只有当读操作真正越过文件尾失败后该标志才会置位，因此不可用 `while (!feof(fp))` 作循环条件，应在读取失败后再调用 `feof`/`ferror` 区分结束与错误。

---

### 4.17 ferror

检测 `FILE *` 文件流在先前的读写操作中是否发生过 I/O 错误。

```c
#include <stdio.h>
int ferror(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 目标文件流 |
| 返回值 | `int` | 流的 I/O 错误标志已置位返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态检查 `FILE->_flags` 位）。
- **机制**：底层 `read`/`write` 返回错误时由 glibc 设置该标志，会一直保持直到调用 `clearerr(stream)` 或 `rewind(stream)` 清除。

---

### 4.18 clearerr

清除 `FILE *` 文件流上已置位的 EOF 标志和 I/O 错误标志。

```c
#include <stdio.h>
void clearerr(FILE *stream);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `stream` | `FILE *` | 目标文件流 |
| 返回值 | `void` | 无返回值 |

**基本原理**
- **底层系统调用**：无（纯用户态清零 `FILE->_flags` 中对应的状态位）。
- **机制**：用于从已结束的流（如不断追加的日志文件或恢复后的终端流）中继续尝试读取。

---

### 4.19 remove

删除指定路径的文件或空目录。

```c
#include <stdio.h>
int remove(const char *pathname);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `pathname` | `const char *` | 待删除的文件或空目录路径 |
| 返回值 | `int` | 成功返回 `0`；失败返回 `-1` 并设置 `errno` |

**基本原理**
- **底层系统调用**：glibc 先调用 **`unlink`**；若因目标是目录返回 `EISDIR`，再自动改调 **`rmdir`**。
- **机制**：移除目录项并减少对应 `inode` 的硬链接计数；在 Linux 上若仍有进程打开该文件，磁盘空间会延迟到最后一个句柄释放后回收。

---

### 4.20 rename

重命名文件或目录，或将其移动到同一文件系统下的新路径。

```c
#include <stdio.h>
int rename(const char *oldpath, const char *newpath);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `oldpath` | `const char *` | 原路径 |
| `newpath` | `const char *` | 新路径（同一文件系统内目标若已存在会被原子覆盖） |
| 返回值 | `int` | 成功返回 `0`；失败返回 `-1` 并设置 `errno`（跨挂载点报 `EXDEV`） |

**基本原理**
- **底层系统调用**：对应 **`rename`**（或 `renameat`）。
- **机制**：在同一文件系统内只改写目录项而不搬动数据块，覆盖操作由内核保证原子性，常用于“先写临时文件再原子替换目标文件”的安全更新模式。

---

## 5. 标准 I/O 函数

> 本章收录直接面向标准输入输出流（`stdin` / `stdout` / `stderr`）及内存字符串格式化读写的常用函数（均声明于 `<stdio.h>`）。

### 5.1 printf

按格式控制串将数据格式化并输出到标准输出 `stdout`。

```c
#include <stdio.h>
int printf(const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `format` | `const char *restrict` | 格式控制串（如 `%d`、`%u`、`%ld`、`%zu`、`%f`、`%s`、`%p`） |
| `...` | 可变参数 | 与格式串依次匹配的待输出值（`float` 自动提升为 `double`） |
| 返回值 | `int` | 成功返回输出的字节数；发生错误返回负值 |

**基本原理**
- **底层系统调用**：内部等价于 `fprintf(stdout, ...)`，向 `stdout`（底层 fd `1`）用户态缓冲区写入；连接终端时遇 `'\n'` 触发 **`write(1, ...)`**（行缓冲），重定向到文件/管道后变为全缓冲（满 4 KiB 或程序正常退出时才刷新）。
- **机制**：严禁直接写 `printf(user_str)` 以防格式化字符串漏洞，应写 `printf("%s", user_str)`。

---

### 5.2 scanf

按格式控制串从标准输入 `stdin` 读取并解析数据。

```c
#include <stdio.h>
int scanf(const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `format` | `const char *restrict` | 格式控制串（读字符串应加宽度限制如 `%15s`；`double` 必须用 `%lf`，`float` 用 `%f`） |
| `...` | 可变参数 | 接收结果的变量地址（指针） |
| 返回值 | `int` | 成功赋值的输入项个数；首次转换前即遇 EOF 或读取错误返回 `EOF` |

**基本原理**
- **底层系统调用**：内部等价于 `fscanf(stdin, ...)`，读缓冲空时触发 **`read(0, ...)`**（终端下通常在用户按回车后由内核行规程交付一整行）。
- **机制**：`%s`、`%d` 等会自动跳过前导空白，而 `%c` 不会跳过空白（包括上一次留下的 `'\n'`）。遇到非法输入时坏字符会留在 `stdin` 缓冲区中。

---

### 5.3 putchar

向标准输出 `stdout` 写入单个字符。

```c
#include <stdio.h>
int putchar(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | 待输出字符（内部转换为 `unsigned char`） |
| 返回值 | `int` | 成功返回写出的无符号字符值；失败返回 `EOF` |

**基本原理**
- **底层系统调用**：等价于 `fputc(c, stdout)`，写入 `stdout` 用户态缓冲，仅在缓冲满或行缓冲遇到 `'\n'` 时触发 **`write(1, ...)`**。

---

### 5.4 getchar

从标准输入 `stdin` 读取下一个字符。

```c
#include <stdio.h>
int getchar(void);
```

| 项 | 类型 | 说明 |
|---|---|---|
| 参数 | `void` | 无参数 |
| 返回值 | `int` | 成功返回读到字节转 `unsigned char` 后的值（`0`～`255`）；遇 EOF 或出错返回 `EOF`（`-1`） |

**基本原理**
- **底层系统调用**：等价于 `fgetc(stdin)`，缓冲非空时直接从用户态缓冲取字节，空时调用 **`read(0, ...)`** 批量读取。必须用 `int` 接收返回值以正确判断 `EOF`。

---

### 5.5 puts

将字符串输出到标准输出 `stdout`，并自动在末尾追加一个换行符 `'\n'`。

```c
#include <stdio.h>
int puts(const char *s);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 以 `'\0'` 结尾的字符串（不输出 `'\0'`，自动追加 `'\n'`） |
| 返回值 | `int` | 成功返回非负整数；失败返回 `EOF` |

**基本原理**
- **底层系统调用**：写入 `stdout` 流缓冲；因末尾自带 `'\n'`，当 `stdout` 连接终端（行缓冲）时会立即触发 **`write(1, ...)`** 刷新输出。编译器常将无格式占位符且以 `\n` 结尾的 `printf("hello\n")` 自动优化为 `puts("hello")`。

---

### 5.6 gets

从标准输入 `stdin` 读取一整行直至换行符并丢弃 `'\n'`（**极度不安全，已在 C11 标准中彻底移除**）。

```c
#include <stdio.h>
char *gets(char *s);   // 仅作历史认知与避坑参考；C11 起已从标准库删除，请改用 fgets(s, sizeof(s), stdin)
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `char *` | 目标缓冲区（因无长度上限参数，超长输入必然导致缓冲区溢出） |
| 返回值 | `char *` | 成功返回 `s`（去掉了行尾 `'\n'` 并补 `'\0'`）；遇 EOF 或出错返回 `NULL` |

**基本原理**
- **底层系统调用**：历史上经由 `stdin` 缓冲调用 **`read(0, ...)`** 持续读取直至 `'\n'` 或 EOF。
- **机制与替代**：由于接口本身不接收缓冲区大小，无法防止栈溢出攻击，C11 正式废除、现代 glibc 头文件不再声明（强行链接会发出严厉警告）。实际代码应一律使用 `fgets(buf, sizeof(buf), stdin)` 配合 `buf[strcspn(buf, "\r\n")] = '\0'`。

---

### 5.7 snprintf

带容量上限地将格式化文本写入内存字符数组，并保证以 `'\0'` 结尾。

```c
#include <stdio.h>
int snprintf(char *restrict str, size_t size, const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `str` | `char *restrict` | 目标内存缓冲区（`size == 0` 时可传 `NULL` 仅测算所需长度） |
| `size` | `size_t` | 缓冲区总容量（含末尾自动写入的 `'\0'`） |
| `format` | `const char *restrict` | 格式控制串 |
| `...` | 可变参数 | 待格式化值 |
| 返回值 | `int` | 成功返回**空间足够时本应写入的内容字节数**（不含 `'\0'`）；若 `返回值 >= (int)size` 说明发生截断；错误返回负值 |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：复用了 `vfprintf` 格式化引擎并定向到内存缓冲区，绝不越界且在 `size > 0` 时必然封尾，是安全字符串格式化与拼接的首选。

---

### 5.8 sscanf

按格式控制串从内存字符串中解析并提取数据。

```c
#include <stdio.h>
int sscanf(const char *restrict str, const char *restrict format, ...);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `str` | `const char *restrict` | 待解析的内存字符串 |
| `format` | `const char *restrict` | 格式控制串（读字符串应加宽度限制如 `%15s`；`double` 须用 `%lf`） |
| `...` | 可变参数 | 接收解析结果的变量地址（指针） |
| 返回值 | `int` | 成功赋值的输入项个数；首次转换前即遇串尾或失败返回 `EOF` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：将内存字符串包装为只读伪 `FILE` 流逐字节解析；常配合 `fgets` 使用，先读整行再解析，避免坏输入卡死 `stdin`。

---

### 5.9 perror

将自定义前缀和当前 `errno` 对应的系统错误描述输出到标准错误流 `stderr`。

```c
#include <stdio.h>
void perror(const char *s);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `s` | `const char *` | 自定义前缀字符串（非空时输出 `"s: 错误信息\n"`；传 `NULL` 或 `""` 则仅输出错误信息） |
| 返回值 | `void` | 无返回值 |

**基本原理**
- **底层系统调用**：用户态读取线程局部变量 `errno` 并查表取得错误文本，写入默认无缓冲的 `stderr`，立即触发 **`write(2, ...)`**。调用前须避免执行其他会改写 `errno` 的函数。

---

## 6. 通用工具、排序与进程环境函数

### 6.1 qsort

使用用户提供的比较回调函数，对任意类型的连续数组进行原地排序。

```c
#include <stdlib.h>
void qsort(void *base, size_t nmemb, size_t size,
           int (*compar)(const void *, const void *));
```

| 项 | 类型 | 说明 |
|---|---|---|
| `base` | `void *` | 待排序数组首地址 |
| `nmemb` | `size_t` | 数组元素个数 |
| `size` | `size_t` | 单个元素的字节数 |
| `compar` | `int (*)(const void *, const void *)` | 比较回调，接收两个元素指针；前者小于/等于/大于后者时分别返回负数/`0`/正数 |
| 返回值 | `void` | 无返回值（原地排序，标准不保证稳定性） |

**基本原理**
- **底层系统调用**：常规走纯用户态（glibc 在内存充足时优先申请临时缓冲执行归并排序，必要时调用 `malloc` 触发 `brk`/`mmap`，内存不足或元素很大时回退为原地快速排序/堆排序）。
- **机制**：通过 `size` 手动按字节偏移定位元素并调用函数指针比较。比较两个 `int` 时推荐写 `(a > b) - (a < b)`，避免 `a - b` 发生有符号整数溢出。

---

### 6.2 bsearch

在已按相同规则排好序的数组中执行二分查找。

```c
#include <stdlib.h>
void *bsearch(const void *key, const void *base, size_t nmemb, size_t size,
              int (*compar)(const void *, const void *));
```

| 项 | 类型 | 说明 |
|---|---|---|
| `key` | `const void *` | 指向查找键对象的指针（始终作为 `compar` 的第 1 个参数传入） |
| `base` | `const void *` | 已排序数组首地址 |
| `nmemb` | `size_t` | 数组元素个数 |
| `size` | `size_t` | 单个元素的字节数 |
| `compar` | `int (*)(const void *, const void *)` | 与排序规则一致的比较回调函数 |
| 返回值 | `void *` | 指向匹配元素的指针（有重复元素时不保证返回哪一个）；未找到返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：在 `[0, nmemb)` 区间内执行 `O(log n)` 二分查找，每次取中点 `base + mid * size` 调用 `compar(key, elem)` 缩小范围。

---

### 6.3 exit

执行完整的 C 运行时正常终止流程并结束当前进程。

```c
#include <stdlib.h>
_Noreturn void exit(int status);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `status` | `int` | 进程退出状态码（常用 `EXIT_SUCCESS` 即 `0`、`EXIT_FAILURE` 即 `1`；Linux 下父进程仅取低 8 位 `status & 0xFF`） |
| 返回值 | 无 | 永不返回 |

**基本原理**
- **底层系统调用**：完成用户态收尾后调用 **`exit_group(status)`** 终止整个进程及其所有线程。
- **机制**：按顺序先逆序执行 `atexit` 注册的清理函数 → 刷新并关闭所有打开的 `FILE *` 标准 I/O 流（触发 `write`/`close`）→ 删除 `tmpfile` 创建的临时文件 → 陷入内核释放地址空间、fd 表并向父进程发送 `SIGCHLD`。

---

### 6.4 atexit

注册一个在进程正常退出（`exit` 或 `main` 返回）时自动调用的清理函数。

```c
#include <stdlib.h>
int atexit(void (*function)(void));
```

| 项 | 类型 | 说明 |
|---|---|---|
| `function` | `void (*)(void)` | 无参无返回值的回调函数指针 |
| 返回值 | `int` | 注册成功返回 `0`；失败返回非 `0` |

**基本原理**
- **底层系统调用**：无（仅在内部回调链表扩容时可能调用 `malloc`）。
- **机制**：glibc 将函数指针按后进先出（LIFO）压入退出处理器栈，进程正常退出时逆序逐一回调（标准保证至少支持注册 32 个）。注意若进程被 `abort`、`_exit` 或信号强杀，已注册的 `atexit` 回调不会执行。

---

### 6.5 abort

立即异常终止当前进程，并触发核心转储（core dump，若系统允许）。

```c
#include <stdlib.h>
_Noreturn void abort(void);
```

| 项 | 类型 | 说明 |
|---|---|---|
| 参数 | `void` | 无参数 |
| 返回值 | 无 | 永不返回 |

**基本原理**
- **底层系统调用**：解除 `SIGABRT` 屏蔽后调用 **`tgkill`** 向当前线程发送 **`SIGABRT`** 信号；若程序捕获了 `SIGABRT` 且从处理函数返回，glibc 会恢复其默认动作并再次触发，确保进程必定终止。
- **机制**：不会执行 `atexit` 回调，也不保证刷新标准 I/O 缓冲；`assert` 断言失败时底层调用的就是 `abort`。

---

### 6.6 getenv

按名称查询当前进程环境表中的环境变量值。

```c
#include <stdlib.h>
char *getenv(const char *name);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `name` | `const char *` | 环境变量名（不含 `'='`，如 `"PATH"`、`"HOME"`） |
| 返回值 | `char *` | 找到返回指向值字符串内部的指针（不得修改或 `free`）；未定义返回 `NULL` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：Linux 内核在 `execve` 启动进程时已把环境变量字符串表放到进程初始栈顶，并由启动代码设置全局指针 `char **environ`。`getenv` 线性遍历 `environ` 数组匹配 `"name="` 前缀并返回 `'='` 之后的地址。

---

### 6.7 system

通过系统默认 Shell 执行一条命令行字符串，并等待其执行结束。

```c
#include <stdlib.h>
int system(const char *command);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `command` | `const char *` | 要交给 `/bin/sh -c` 执行的命令字符串；传 `NULL` 用于检测命令解释器是否可用 |
| 返回值 | `int` | `command == NULL` 时非 `0` 表示有可用 Shell；否则返回类似 `waitpid` 的子进程终止状态（创建子进程失败返回 `-1`） |

**基本原理**
- **底层系统调用**：glibc 内部屏蔽 `SIGCHLD`、忽略 `SIGINT`/`SIGQUIT` → 调用 **`clone`**（`fork`）创建子进程 → 子进程调用 **`execve("/bin/sh", {"sh", "-c", command, NULL}, environ)`** → 父进程调用 **`wait4`**（`waitpid`）等待结束并恢复信号设置。
- **机制**：严禁将未经严格过滤的外部用户输入拼接进 `command`，极易造成命令注入漏洞。

---

### 6.8 rand

生成一个 `[0, RAND_MAX]` 范围内的伪随机整数。

```c
#include <stdlib.h>
int rand(void);
```

| 项 | 类型 | 说明 |
|---|---|---|
| 参数 | `void` | 无参数 |
| 返回值 | `int` | `[0, RAND_MAX]` 之间的伪随机整数（glibc 中 `RAND_MAX` 为 `2147483647`，即 `INT_MAX`） |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：glibc 默认维护一个 31 阶非线性加性反馈移位寄存器状态表（加内部锁保护），每次调用推进状态生成下一个值。默认种子为 `1`（每次运行序列相同）；算法可预测，**严禁用于密码学或安全令牌**（安全随机数在 Linux 下应走 `getrandom` 或 `/dev/urandom`）。

---

### 6.9 srand

设置 `rand` 伪随机数生成器的初始种子。

```c
#include <stdlib.h>
void srand(unsigned int seed);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `seed` | `unsigned int` | 随机数种子（常用 `(unsigned int)time(NULL)` 在程序启动时初始化一次） |
| 返回值 | `void` | 无返回值 |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：用 `seed` 重新初始化 glibc 内部的伪随机状态数组；相同种子必然产生完全一致的 `rand()` 序列（利于算法调试复现）。不要在循环内频繁调用 `srand(time(NULL))`，否则同一秒内会反复重置出相同数值。

---

## 7. 字符分类与转换函数

> 本章函数均声明于 `<ctype.h>`，纯用户态实现，**无任何系统调用**。
> **通用重要约定**：所有函数的参数类型均为 `int`，传入 `char` 变量前**必须先强转为 `(unsigned char)`**（例如 `isdigit((unsigned char)ch)`），因为普通 `char` 在 x86-64 上默认有符号，传入负值（除 `EOF` 外）属于未定义行为。

### 7.1 isdigit

判断给定字符是否为十进制数字（`'0'`～`'9'`）。

```c
#include <ctype.h>
int isdigit(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | 须为 `unsigned char` 取值范围（`0`～`255`）或 `EOF` |
| 返回值 | `int` | 是十进制数字返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：glibc 在当前 locale 结构中预存了一张 384 项的位掩码表（下标覆盖 `-128`～`255`），函数展开为一次数组查表与位与运算 `(__ctype_b[c] & _ISdigit)`，耗时约 1～2 个 CPU 周期且无分支预测惩罚。

---

### 7.2 isalpha

判断给定字符是否为字母（在默认 `"C"` locale 下为 `'A'`～`'Z'` 或 `'a'`～`'z'`）。

```c
#include <ctype.h>
int isalpha(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是字母返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：通过当前线程 locale 的 `__ctype_b` 分类表检测 `_ISalpha` 标志位；受 `setlocale` 影响。

---

### 7.3 isalnum

判断给定字符是否为字母或十进制数字（等价于 `isalpha(c) || isdigit(c)`）。

```c
#include <ctype.h>
int isalnum(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是字母或数字返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：直接查 `__ctype_b` 表的 `_ISalnum` 位掩码完成单次判定，常用于词法分析器识别标识符字符。

---

### 7.4 isspace

判断给定字符是否为空白字符。

```c
#include <ctype.h>
int isspace(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是空白字符返回非 `0`，否则返回 `0`（默认 `"C"` locale 含 `' '`、`'\t'`、`'\n'`、`'\r'`、`'\v'`、`'\f'`） |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：查 `__ctype_b` 表的 `_ISspace` 位掩码；`scanf`、`strtol` 等函数内部跳过前导空白时遵循的正是此规则。

---

### 7.5 isxdigit

判断给定字符是否为十六进制数字（`'0'`～`'9'`、`'a'`～`'f'`、`'A'`～`'F'`）。

```c
#include <ctype.h>
int isxdigit(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是十六进制数字返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：查 `__ctype_b` 表的 `_ISxdigit` 位掩码，一次查表即可覆盖三段不连续的 ASCII 区间。

---

### 7.6 isupper

判断给定字符是否为大写字母（默认 `"C"` locale 为 `'A'`～`'Z'`）。

```c
#include <ctype.h>
int isupper(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是大写字母返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：查 `__ctype_b` 表的 `_ISupper` 位掩码。

---

### 7.7 islower

判断给定字符是否为小写字母（默认 `"C"` locale 为 `'a'`～`'z'`）。

```c
#include <ctype.h>
int islower(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 是小写字母返回非 `0`，否则返回 `0` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：查 `__ctype_b` 表的 `_ISlower` 位掩码。

---

### 7.8 tolower

将大写字母转换为对应的小写字母，其他字符原样返回。

```c
#include <ctype.h>
int tolower(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 若 `c` 为大写字母则返回对应小写字符值，否则原样返回 `c` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：glibc 查线程 locale 的 `__ctype_tolower` 映射表直接返回目标字节值，无条件分支开销，比手写 `c + ('a' - 'A')` 更安全且不依赖 ASCII 编码连续性假设。

---

### 7.9 toupper

将小写字母转换为对应的大写字母，其他字符原样返回。

```c
#include <ctype.h>
int toupper(int c);
```

| 项 | 类型 | 说明 |
|---|---|---|
| `c` | `int` | `unsigned char` 取值范围或 `EOF` |
| 返回值 | `int` | 若 `c` 为小写字母则返回对应大写字符值，否则原样返回 `c` |

**基本原理**
- **底层系统调用**：无（纯用户态）。
- **机制**：查 `__ctype_toupper` 映射表直接返回对应大写字符值，同样需保证输入为 `(unsigned char)` 或 `EOF`。
