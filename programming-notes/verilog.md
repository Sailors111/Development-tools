# Verilog 语法与 RTL 设计速查手册

> **适用对象：** 具有 C 语言基础，了解数字电路基本概念，需要学习 Verilog、阅读 RTL 源码或进行数字电路设计的人员。
>
> **参考标准：** Verilog-2001，补充常用 SystemVerilog 语法。
>
> **学习目标：** 掌握 Verilog 基本语法、组合逻辑、时序逻辑、模块化设计、仿真与综合相关知识，能够阅读和编写基本 RTL 代码。
>
> **注意：** Verilog 是硬件描述语言（HDL），与 C 语言最大的区别在于：Verilog 描述的是硬件结构和硬件行为，而不是一系列由 CPU 顺序执行的软件指令。

---

# 目录

1. [Verilog 基本概念](#1-verilog-基本概念)
2. [模块与基本结构](#2-模块与基本结构)
3. [数据类型与变量](#3-数据类型与变量)
4. [常量与数值表示](#4-常量与数值表示)
5. [运算符与表达式](#5-运算符与表达式)
6. [位宽、拼接与切片](#6-位宽拼接与切片)
7. [连续赋值 assign](#7-连续赋值-assign)
8. [过程块 always](#8-过程块-always)
9. [阻塞赋值与非阻塞赋值](#9-阻塞赋值与非阻塞赋值)
10. [组合逻辑设计](#10-组合逻辑设计)
11. [时序逻辑设计](#11-时序逻辑设计)
12. [条件语句与循环语句](#12-条件语句与循环语句)
13. [模块实例化与参数化设计](#13-模块实例化与参数化设计)
14. [数组与存储器](#14-数组与存储器)
15. [有限状态机 FSM](#15-有限状态机-fsm)
16. [函数与任务](#16-函数与任务)
17. [预处理指令与宏](#17-预处理指令与宏)
18. [Testbench 与仿真](#18-testbench-与仿真)
19. [SystemVerilog 常用扩展](#19-systemverilog-常用扩展)
20. [常见易错点](#20-常见易错点)
21. [Verilog 与 C 语言的区别](#21-verilog-与-c-语言的区别)
22. [常用 RTL 代码模板](#22-常用-rtl-代码模板)
23. [常用语法速查表](#23-常用语法速查表)

---

# 1. Verilog 基本概念

## 1.1 Verilog 是什么？

Verilog 是一种硬件描述语言（Hardware Description Language，HDL），用于描述数字电路的结构和行为。

常见用途：

- 描述组合逻辑电路。
- 描述时序逻辑电路。
- 设计寄存器、计数器、状态机。
- 设计 CPU、Cache、总线等数字模块。
- 进行 RTL 仿真和综合。
- 生成 FPGA 或 ASIC 所需的硬件实现。

常见设计流程：

```text
Verilog / SystemVerilog 源码
          |
          v
       RTL 设计
          |
          v
       功能仿真
          |
          v
        逻辑综合
          |
          v
     门级网表生成
          |
          v
     静态时序分析
          |
          v
       物理实现
          |
          v
        芯片
```

## 1.2 RTL 是什么？

RTL：Register Transfer Level，寄存器传输级。

RTL 描述的是：

- 数据存储在哪里。
- 数据如何在寄存器之间传递。
- 在什么时钟条件下更新。
- 组合逻辑如何处理数据。

例如：

```verilog
always @(posedge clk) begin
    q <= d;
end
```

这段代码描述了一个 D 触发器：

- `clk` 上升沿到来时。
- 将输入 `d` 的值写入寄存器 `q`。
- 其他时间保持原值。

## 1.3 Verilog 的基本设计思想

软件程序：

```c
a = b + c;
d = a + e;
```

通常按照程序执行顺序完成计算。

Verilog：

```verilog
assign a = b + c;
assign d = a + e;
```

这两条连续赋值描述的是同时存在的组合逻辑关系。

可以理解为：

```text
b ----\
       ADD ---- a ----\
c ----/                ADD ---- d
e --------------------/
```

**Verilog 描述的是硬件，而不是简单地描述程序执行步骤。**

---

# 2. 模块与基本结构

## 2.1 module

Verilog 使用 `module` 定义一个硬件模块。

```verilog
module adder (
    input  wire [7:0] a,
    input  wire [7:0] b,
    output wire [8:0] sum
);

    assign sum = a + b;

endmodule
```

基本结构：

```verilog
module module_name (
    // 输入输出端口
);

    // 内部信号声明

    // 组合逻辑

    // 时序逻辑

    // 子模块实例化

endmodule
```

## 2.2 端口类型

常见端口声明：

```verilog
input  wire a;
output wire b;
output reg  c;

inout  wire io;
```

含义：

| 关键字 | 含义 |
|---|---|
| `input` | 输入端口 |
| `output` | 输出端口 |
| `inout` | 双向端口 |
| `wire` | 网络类型 |
| `reg` | 过程赋值变量类型 |

注意：

- Verilog-2001 中，`output reg` 常用于在 `always` 块中赋值的输出。
- `reg` 不代表一定综合为寄存器。
- 在 SystemVerilog 中，通常使用 `logic` 代替大部分 `reg` 声明。

## 2.3 多个输入输出端口

```verilog
module example (
    input  wire clk,
    input  wire rst_n,
    input  wire [31:0] data_in,
    output reg  [31:0] data_out,
    output wire valid
);
```

## 2.4 注释

```verilog
// 单行注释

/*
 * 多行注释
 */
```

## 2.5 模块结束

```verilog
endmodule
```

一个 `.v` 文件中可以包含多个模块定义，但工程中通常按模块组织文件。

---

# 3. 数据类型与变量

Verilog 与 C 语言的数据类型体系不同。

## 3.1 wire

`wire` 是网络类型，通常用于连接模块之间的信号以及表示连续驱动的组合逻辑信号。

```verilog
wire a;
wire b;
wire c;

assign c = a & b;
```

可以理解为一条硬件连接线。

特点：

- 通常由 `assign` 驱动。
- 可以连接模块的输入输出端口。
- 不通过过程赋值直接赋值。

## 3.2 reg

`reg` 是 Verilog 的变量类型，可以在 `always`、`initial` 等过程块中赋值。

```verilog
reg a;

always @(*) begin
    a = b & c;
end
```

注意：

**reg 不等于寄存器。**

例如：

```verilog
always @(*) begin
    y = a & b;
end
```

这里的 `y` 虽然声明为 `reg`，但由于组合逻辑完整赋值，综合结果通常是组合逻辑，而不是触发器。

而：

```verilog
always @(posedge clk) begin
    q <= d;
end
```

这里的 `q` 通常会综合为触发器。

## 3.3 integer

```verilog
integer i;

always @(*) begin
    for (i = 0; i < 8; i = i + 1) begin
        // ...
    end
end
```

`integer` 通常是 32 位有符号整数，常用于循环变量和测试代码。

在 RTL 中，循环变量也可以使用适当宽度的向量类型。

## 3.4 real

```verilog
real value;

initial begin
    value = 3.14;
end
```

`real` 用于仿真中的实数计算，一般不用于可综合 RTL。

## 3.5 向量

Verilog 支持多位宽信号：

```verilog
wire [7:0] data;
reg  [31:0] pc;
```

其中：

- `[7:0]` 表示 8 位。
- `[31:0]` 表示 32 位。

默认情况下，向量声明为无符号类型。

## 3.6 signed

声明有符号变量：

```verilog
reg signed [7:0] a;
wire signed [15:0] b;
```

无符号变量：

```verilog
reg [7:0] x;
```

注意：位向量默认是无符号的。

有符号数通常使用补码表示。

例如 8 位有符号数：

```text
0000_0101 = 5
1111_1011 = -5
```

## 3.7 tri

```verilog
tri [7:0] bus;
```

`tri` 是网络类型，通常用于具有多驱动源和三态特性的连接。

常见于总线建模。

## 3.8 SystemVerilog 的 logic

SystemVerilog：

```systemverilog
logic [31:0] data;
```

`logic` 是四态变量类型，能够表示：

- `0`
- `1`
- `X`
- `Z`

它可以替代很多传统 Verilog 中的 `reg` 声明。

但 `logic` 并不是任意情况下都能取代 `wire`。如果需要多个驱动源或显式网络解析行为，仍然需要使用网络类型，例如 `wire`。

---

# 4. 常量与数值表示

## 4.1 基本数值格式

Verilog 常量格式：

```verilog
位宽'进制数值
```

常见进制：

| 标记 | 含义 |
|---|---|
| `b` | 二进制 |
| `o` | 八进制 |
| `d` | 十进制 |
| `h` | 十六进制 |

例如：

```verilog
4'b1010
8'd255
8'hFF
12'o777
```

## 4.2 常见写法

```verilog
reg [7:0] a;

a = 8'b0000_1111;
a = 8'h0F;
a = 8'd15;
```

下划线仅用于提高可读性，不影响数值。

## 4.3 X 和 Z

```verilog
4'b10x1
4'bzzzz
```

含义：

- `X`：未知值。
- `Z`：高阻态。

在仿真中：

- X 可能表示未初始化或存在冲突的逻辑值。
- Z 常用于表示未驱动或三态状态。

注意：X 和 Z 是四态仿真模型的一部分，不应简单理解为实际芯片内部存在一个物理的 X 或 Z 电平。

## 4.4 位宽省略

```verilog
'0
'1
'x
'z
```

这是 SystemVerilog 常见的无尺寸单比特填充字面量写法，可按上下文宽度扩展。

传统写法：

```verilog
32'b0
32'hFFFFFFFF
```

## 4.5 参数 localparam

```verilog
parameter WIDTH = 32;

localparam DEPTH = 16;
```

`parameter` 可以在模块实例化时被覆盖。

`localparam` 是模块内部常量，不能通过实例化参数覆盖。

示例：

```verilog
module counter #(
    parameter WIDTH = 8
) (
    input wire clk,
    output reg [WIDTH-1:0] count
);

    always @(posedge clk) begin
        count <= count + 1'b1;
    end

endmodule
```

---

# 5. 运算符与表达式

## 5.1 算术运算符

| 运算符 | 含义 |
|---|---|
| `+` | 加 |
| `-` | 减 |
| `*` | 乘 |
| `/` | 除 |
| `%` | 取模 |

```verilog
assign sum = a + b;
assign diff = a - b;
assign mul = a * b;
```

注意：运算结果位宽需要仔细检查，不能简单假设加法结果一定自动增加一位。

## 5.2 关系运算符

```verilog
<   // 小于
>   // 大于
<=  // 小于等于
>=  // 大于等于
```

```verilog
assign lt = (a < b);
```

## 5.3 相等运算符

```verilog
==   // 逻辑相等
!=   // 逻辑不等
===  // 全等，包含 X/Z 比较
!==  // 非全等
```

区别：

- `==`、`!=`：如果比较结果受 X/Z 影响，可能产生 X。
- `===`、`!==`：逐位比较，包括 X 和 Z，结果始终为 0 或 1。

在 Testbench 中，`===` 很有用。

## 5.4 逻辑运算符

```verilog
&&   // 逻辑与
||   // 逻辑或
!    // 逻辑非
```

示例：

```verilog
assign valid = (a != 0) && (b != 0);
```

## 5.5 按位运算符

```verilog
&    // 按位与
|    // 按位或
^    // 按位异或
~    // 按位取反
^~   // 按位同或
~^   // 按位同或
```

示例：

```verilog
assign c = a & b;
```

## 5.6 归约运算符

归约运算符将一个向量压缩为一位结果。

```verilog
&a    // 归约与
|a    // 归约或
^a    // 归约异或
~&a   // 归约与非
~|a   // 归约或非
~^a   // 归约同或
```

例如：

```verilog
wire [3:0] a = 4'b1111;

wire all_one = &a;  // 1
wire any_one = |a;  // 1
```

常见用途：

- 检查向量是否全 1。
- 检查向量是否全 0。
- 奇偶校验。
- 统计逻辑条件。

## 5.7 移位运算符

```verilog
<<    // 逻辑左移
>>    // 逻辑右移
<<<   // 算术左移
>>>   // 算术右移
```

示例：

```verilog
assign a = b << 2;
assign c = b >> 2;
```

算术右移需要注意左操作数的有符号属性：

```verilog
reg signed [7:0] a;
wire signed [7:0] b;

assign b = a >>> 2;
```

对于负数，算术右移通常进行符号扩展。

## 5.8 条件运算符

```verilog
assign y = (sel == 1'b1) ? a : b;
```

等价于一个二选一多路选择器：

```text
a ----\
       MUX ---- y
b ----/
       |
      sel
```

## 5.9 拼接运算符

```verilog
{a, b}
```

例如：

```verilog
wire [3:0] a = 4'b1010;
wire [3:0] b = 4'b0101;

wire [7:0] c = {a, b};
```

结果：

```text
c = 1010_0101
```

## 5.10 重复拼接

```verilog
{4{1'b1}}
```

结果：

```text
1111
```

例如：

```verilog
wire [31:0] mask = {32{1'b1}};
```

常用于构造掩码。

---

# 6. 位宽、拼接与切片

这是阅读处理器 RTL 代码时非常重要的部分。

## 6.1 位宽定义

```verilog
reg [31:0] data;
```

位宽：

```text
31 - 0 + 1 = 32 bit
```

## 6.2 位选取

```verilog
data[0]
data[31]
```

获取单独一位。

## 6.3 部分选取

```verilog
data[7:0]
data[15:8]
data[31:16]
```

分别获取对应范围的位。

## 6.4 拼接

```verilog
wire [31:0] data;

assign data = {high, low};
```

如果 `high` 和 `low` 都是 16 位，则结果为 32 位。

## 6.5 位宽扩展

零扩展：

```verilog
wire [7:0] a;
wire [15:0] b;

assign b = {8'b0, a};
```

符号扩展：

```verilog
wire signed [7:0] a;
wire signed [15:0] b;

assign b = {{8{a[7]}}, a};
```

## 6.6 位宽截断

```verilog
wire [15:0] a;
wire [7:0] b;

assign b = a[7:0];
```

只保留低 8 位。

## 6.7 常见位操作

提取低 8 位：

```verilog
assign low = data[7:0];
```

提取高 8 位：

```verilog
assign high = data[15:8];
```

检查最低位：

```verilog
assign is_odd = data[0];
```

清除低 4 位：

```verilog
assign result = {data[31:4], 4'b0000};
```

构造全 1 掩码：

```verilog
assign mask = {WIDTH{1'b1}};
```

注意：

- Verilog-2001 的普通部分选取 `[msb:lsb]` 要求位选取范围是常量。
- SystemVerilog 支持 indexed part-select：

```systemverilog
data[start +: 8]  // 从 start 开始向高位取 8 位
data[start -: 8]  // 从 start 开始向低位取 8 位
```

---

# 7. 连续赋值 assign

## 7.1 基本用法

```verilog
wire a;
wire b;
wire c;

assign c = a & b;
```

`assign` 用于连续驱动网络类型信号。

当输入变化时，输出会根据表达式重新计算。

## 7.2 多个 assign

```verilog
assign sum = a + b;
assign carry = (sum < a);
assign zero = (sum == 0);
```

每条 assign 都描述一段持续存在的组合逻辑关系。

## 7.3 assign 与 always 的区别

`assign`：

```verilog
wire y;

assign y = a & b;
```

`always`：

```verilog
reg y;

always @(*) begin
    y = a & b;
end
```

两者都可以描述组合逻辑。

区别在于：

- `assign` 使用连续赋值。
- `always` 使用过程赋值。
- Verilog-2001 中，`assign` 左侧通常是 net 类型，`always` 左侧必须是 reg 类型。

SystemVerilog 可以使用 `logic` 配合 `always_comb` 等过程块。

---

# 8. 过程块 always

`always` 是 Verilog 中最重要的语法之一。

## 8.1 基本形式

```verilog
always @(敏感事件列表) begin
    // 过程语句
end
```

常见形式：

```verilog
always @(*) begin
    // 组合逻辑
end
```

```verilog
always @(posedge clk) begin
    // 时序逻辑
end
```

```verilog
always @(posedge clk or negedge rst_n) begin
    // 带异步复位的时序逻辑
end
```

## 8.2 敏感事件列表

| 写法 | 含义 |
|---|---|
| `posedge clk` | 时钟上升沿 |
| `negedge clk` | 时钟下降沿 |
| `posedge rst` | 复位上升沿 |
| `negedge rst_n` | 低有效复位下降沿 |
| `*` | 所有相关输入信号变化 |

## 8.3 组合逻辑

```verilog
always @(*) begin
    y = a & b;
end
```

## 8.4 时序逻辑

```verilog
always @(posedge clk) begin
    q <= d;
end
```

## 8.5 多个 always 块

```verilog
always @(posedge clk) begin
    q1 <= d1;
end

always @(posedge clk) begin
    q2 <= d2;
end
```

这两个 always 块描述两个独立的时序过程，仿真时按照事件调度机制运行，综合后通常形成两组独立的寄存器逻辑。

---

# 9. 阻塞赋值与非阻塞赋值

这是 Verilog 中最重要、最容易出错的知识点之一。

## 9.1 阻塞赋值

使用：

```verilog
=
```

示例：

```verilog
always @(*) begin
    a = b;
    c = a;
end
```

执行过程：

1. 先执行 `a = b`。
2. 再执行 `c = a`。
3. 因为 a 已经更新，所以 c 得到 b 的值。

阻塞赋值具有顺序执行的语义。

## 9.2 非阻塞赋值

使用：

```verilog
<=
```

示例：

```verilog
always @(posedge clk) begin
    a <= b;
    c <= a;
end
```

在同一个时钟沿：

- `a` 更新为原来的 `b`。
- `c` 更新为原来的 `a`。

所有非阻塞赋值的右侧表达式先求值，左侧更新安排在当前时间步的非阻塞赋值更新阶段。

这相当于两个级联寄存器：

```text
b ---> [Register A] ---> [Register C]
```

## 9.3 两者对比

| 对比 | 阻塞赋值 `=` | 非阻塞赋值 `<=` |
|---|---|---|
| 赋值效果 | 立即更新变量 | 安排在 NBA 阶段更新 |
| 执行特点 | 按过程顺序执行 | 同一过程内右侧先求值 |
| 常见用途 | 组合逻辑 | 时序逻辑 |
| 是否推荐用于时序寄存器 | 通常不推荐 | 推荐 |

## 9.4 推荐使用规则

组合逻辑：

```verilog
always @(*) begin
    y = a & b;
end
```

时序逻辑：

```verilog
always @(posedge clk) begin
    q <= d;
end
```

**记忆：组合逻辑通常使用 `=`，时序逻辑通常使用 `<=`。**

这是一条非常实用的 RTL 编码规范。

---

# 10. 组合逻辑设计

组合逻辑的输出只取决于当前输入，不保存历史状态。

## 10.1 与门

```verilog
module and_gate (
    input wire a,
    input wire b,
    output wire y
);

    assign y = a & b;

endmodule
```

## 10.2 多路选择器 MUX

```verilog
module mux2 (
    input wire a,
    input wire b,
    input wire sel,
    output wire y
);

    assign y = sel ? b : a;

endmodule
```

## 10.3 使用 always 描述 MUX

```verilog
module mux2 (
    input wire a,
    input wire b,
    input wire sel,
    output reg y
);

    always @(*) begin
        if (sel) begin
            y = b;
        end else begin
            y = a;
        end
    end

endmodule
```

## 10.4 优先编码器

```verilog
always @(*) begin
    if (in[3])
        out = 2'd3;
    else if (in[2])
        out = 2'd2;
    else if (in[1])
        out = 2'd1;
    else
        out = 2'd0;
end
```

## 10.5 组合逻辑必须完整赋值

错误示例：

```verilog
always @(*) begin
    if (enable)
        y = a;
end
```

当 `enable = 0` 时，y 没有被赋新值。

综合工具可能推断出锁存器（Latch）。

正确写法：

```verilog
always @(*) begin
    if (enable)
        y = a;
    else
        y = 0;
end
```

或者：

```verilog
always @(*) begin
    y = 0;

    if (enable)
        y = a;
end
```

## 10.6 锁存器 Latch

锁存器是一种电平敏感存储元件。

当使能条件成立时更新数据，不成立时保持原值。

例如：

```verilog
always @(*) begin
    if (enable)
        q = d;
end
```

这种代码可能综合出锁存器。

在普通组合逻辑设计中，通常应避免意外产生 Latch。

---

# 11. 时序逻辑设计

时序逻辑具有状态记忆能力，通常由时钟触发的寄存器实现。

## 11.1 D 触发器

```verilog
module dff (
    input wire clk,
    input wire d,
    output reg q
);

    always @(posedge clk) begin
        q <= d;
    end

endmodule
```

功能：

时钟上升沿到来时，q 更新为 d。

## 11.2 异步低有效复位

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        q <= 0;
    else
        q <= d;
end
```

特点：

- `rst_n = 0` 时，不需要等待时钟即可复位。
- `rst_n = 1` 时，正常响应时钟上升沿。

## 11.3 同步复位

```verilog
always @(posedge clk) begin
    if (!rst_n)
        q <= 0;
    else
        q <= d;
end
```

特点：

- 只有在时钟上升沿检查复位信号。
- 复位不会立即改变 q。

## 11.4 使能寄存器

```verilog
always @(posedge clk) begin
    if (enable)
        q <= d;
end
```

当 `enable = 0` 时，q 保持原值。

## 11.5 计数器

```verilog
reg [7:0] count;

always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        count <= 8'd0;
    else
        count <= count + 1'b1;
end
```

## 11.6 移位寄存器

```verilog
reg [7:0] shift_reg;

always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        shift_reg <= 8'b0;
    else
        shift_reg <= {shift_reg[6:0], 1'b0};
end
```

## 11.7 流水线寄存器

```verilog
reg [31:0] stage1;
reg [31:0] stage2;
reg [31:0] stage3;

always @(posedge clk) begin
    stage1 <= input_data;
    stage2 <= stage1;
    stage3 <= stage2;
end
```

每个时钟周期，数据向后推进一级。

---

# 12. 条件语句与循环语句

## 12.1 if-else

```verilog
always @(*) begin
    if (sel)
        y = a;
    else
        y = b;
end
```

## 12.2 case

```verilog
always @(*) begin
    case (sel)
        2'b00: y = a;
        2'b01: y = b;
        2'b10: y = c;
        2'b11: y = d;
        default: y = 0;
    endcase
end
```

注意：在组合逻辑中，应保证所有分支都对输出赋值。

## 12.3 casez 和 casex

```verilog
casez (sel)
    4'b1zzz: y = 1;
    4'b01zz: y = 2;
    default: y = 0;
endcase
```

- `casez`：将 Z 和 `?` 当作通配符。
- `casex`：将 X、Z 都当作通配符。

注意：`casex` 容易掩盖未知值问题，在 RTL 设计中应谨慎使用。

## 12.4 for 循环

```verilog
integer i;

always @(*) begin
    for (i = 0; i < 8; i = i + 1) begin
        data[i] = 1'b0;
    end
end
```

Verilog 的 `for` 循环在综合时通常需要能够静态展开。

它不意味着硬件中一定存在一个循环执行器。

## 12.5 generate

`generate` 用于生成硬件结构。

```verilog
genvar i;

generate
    for (i = 0; i < 4; i = i + 1) begin : GEN
        assign out[i] = in[i] & enable;
    end
endgenerate
```

这里会生成 4 组并行的逻辑连接。

与普通过程块中的 `for` 不同，generate 用于 elaboration 阶段生成硬件结构。

---

# 13. 模块实例化与参数化设计

## 13.1 模块实例化

假设有一个加法器：

```verilog
module adder (
    input wire [7:0] a,
    input wire [7:0] b,
    output wire [8:0] sum
);

    assign sum = a + b;

endmodule
```

顶层模块调用：

```verilog
module top (
    input wire [7:0] x,
    input wire [7:0] y,
    output wire [8:0] result
);

    adder u_adder (
        .a(x),
        .b(y),
        .sum(result)
    );

endmodule
```

格式：

```verilog
module_name instance_name (
    .port_name(signal_name)
);
```

其中：

- `module_name`：模块名称。
- `instance_name`：实例名称。
- `port_name`：子模块端口名称。
- `signal_name`：当前模块中的连接信号。

## 13.2 位置连接

```verilog
adder u_adder(x, y, result);
```

按端口声明顺序连接。

不推荐在大型项目中大量使用，因为容易接错端口。

## 13.3 参数化模块

```verilog
module register #(
    parameter WIDTH = 32
) (
    input wire clk,
    input wire [WIDTH-1:0] d,
    output reg [WIDTH-1:0] q
);

    always @(posedge clk) begin
        q <= d;
    end

endmodule
```

实例化时修改参数：

```verilog
register #(
    .WIDTH(64)
) u_register (
    .clk(clk),
    .d(data_in),
    .q(data_out)
);
```

## 13.4 localparam

```verilog
localparam DEPTH = 16;
localparam ADDR_WIDTH = 4;
```

适用于模块内部不希望被外部覆盖的参数。

## 13.5 多模块层次结构

```text
top
 |
 +---- fetch_unit
 |       |
 |       +---- icache
 |       |
 |       +---- predictor
 |
 +---- decode_unit
 |
 +---- execute_unit
```

大型处理器一般由多个层次的模块构成。

---

# 14. 数组与存储器

## 14.1 Verilog 数组

```verilog
reg [7:0] mem [0:15];
```

含义：

- 每个元素宽度为 8 bit。
- 一共有 16 个元素。
- 地址范围为 0 到 15。

访问：

```verilog
mem[0] = 8'h12;
mem[1] = 8'h34;
```

## 14.2 存储器读写

```verilog
reg [7:0] mem [0:255];

always @(posedge clk) begin
    if (we)
        mem[addr] <= wdata;
end

assign rdata = mem[addr];
```

这是一个示意性的同步写、异步读存储器描述。

具体能否推断为目标 RAM，需要结合综合工具、存储器 IP 和工艺支持。

## 14.3 同步读存储器

```verilog
always @(posedge clk) begin
    if (we)
        mem[addr] <= wdata;

    rdata <= mem[addr];
end
```

读取结果在时钟沿更新。

这里读到的是时钟沿更新前的存储器内容，读写同地址时的具体硬件行为还需根据目标存储器的读写模式确认。

## 14.4 多维数组

```verilog
reg [7:0] mem [0:3][0:7];
```

可以理解为：

- 4 行。
- 每行 8 个元素。
- 每个元素 8 bit。

## 14.5 Array 与 Packed Vector

Verilog 中需要区分：

```verilog
reg [31:0] data;
```

这是一个 32 位向量。

```verilog
reg [7:0] mem [0:15];
```

这是一个包含 16 个 8 位元素的数组。

SystemVerilog 还支持更丰富的 packed array 和 unpacked array 类型。

---

# 15. 有限状态机 FSM

FSM：Finite State Machine，有限状态机。

常用于：

- 总线控制。
- 请求与响应控制。
- Cache 控制。
- 流水线控制。
- 指令执行状态管理。

## 15.1 状态机基本结构

状态机通常包含：

1. 状态寄存器。
2. 次态组合逻辑。
3. 输出逻辑。

## 15.2 三段式状态机

```verilog
module fsm (
    input wire clk,
    input wire rst_n,
    input wire start,
    output reg done
);

    localparam IDLE = 2'd0;
    localparam BUSY = 2'd1;
    localparam DONE = 2'd2;

    reg [1:0] state;
    reg [1:0] next_state;

    // 第一段：状态寄存器
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            state <= IDLE;
        else
            state <= next_state;
    end

    // 第二段：次态逻辑
    always @(*) begin
        next_state = state;

        case (state)
            IDLE: begin
                if (start)
                    next_state = BUSY;
            end

            BUSY: begin
                next_state = DONE;
            end

            DONE: begin
                next_state = IDLE;
            end

            default: begin
                next_state = IDLE;
            end
        endcase
    end

    // 第三段：输出逻辑
    always @(*) begin
        done = 1'b0;

        case (state)
            DONE: done = 1'b1;
            default: done = 1'b0;
        endcase
    end

endmodule
```

## 15.3 Moore 状态机

输出只取决于当前状态。

```verilog
always @(*) begin
    case (state)
        IDLE: done = 1'b0;
        DONE: done = 1'b1;
        default: done = 1'b0;
    endcase
end
```

## 15.4 Mealy 状态机

输出取决于当前状态和输入。

```verilog
always @(*) begin
    if (state == BUSY && finish)
        done = 1'b1;
    else
        done = 1'b0;
end
```

## 15.5 状态编码

常见编码方式：

| 编码方式 | 特点 |
|---|---|
| 二进制编码 | 状态寄存器位数较少 |
| 独热编码 | 每个状态通常使用一个独立 bit |
| 格雷码 | 相邻状态之间通常只有一位变化 |

例如 4 个状态：

二进制：

```verilog
2'b00
2'b01
2'b10
2'b11
```

独热：

```verilog
4'b0001
4'b0010
4'b0100
4'b1000
```

状态编码会影响面积、时序和功耗，具体取决于目标工艺、综合工具和状态机结构。

---

# 16. 函数与任务

## 16.1 function

函数用于执行一定的计算并返回一个值。

```verilog
function [7:0] add;
    input [7:0] a;
    input [7:0] b;

    begin
        add = a + b;
    end
endfunction
```

使用：

```verilog
wire [7:0] result;

assign result = add(a, b);
```

SystemVerilog 可以使用更简洁的声明：

```systemverilog
function automatic logic [7:0] add(
    input logic [7:0] a,
    input logic [7:0] b
);
    return a + b;
endfunction
```

## 16.2 task

Task 可以包含多个过程语句，也可以通过输入输出参数传递数据。

```verilog
task display_data;
    input [7:0] data;

    begin
        $display("data = %h", data);
    end
endtask
```

使用：

```verilog
initial begin
    display_data(8'hAB);
end
```

## 16.3 function 与 task 对比

| 对比 | function | task |
|---|---|---|
| 返回值 | 返回一个函数值 | 无直接返回值，可通过输出参数返回 |
| 调用形式 | 表达式 | 过程语句 |
| 时间控制 | 传统 Verilog 函数不能包含时间控制 | 可以包含时间控制 |
| 常见用途 | 计算逻辑 | 仿真任务、复杂操作 |

注意：函数和任务都可以用于可综合设计，但其具体写法和功能受到综合工具支持范围的限制。

---

# 17. 预处理指令与宏

## 17.1 define

```verilog
`define DATA_WIDTH 32
```

使用：

```verilog
wire [`DATA_WIDTH-1:0] data;
```

注意：Verilog 宏使用反引号调用。

## 17.2 ifdef

```verilog
`ifdef DEBUG
    initial begin
        $display("Debug mode");
    end
`endif
```

## 17.3 ifndef

```verilog
`ifndef MY_MODULE_V
`define MY_MODULE_V

module my_module;
endmodule

`endif
```

## 17.4 include

```verilog
`include "defines.v"
```

用于引入其他 Verilog 源文件中的文本内容。

## 17.5 timescale

```verilog
`timescale 1ns/1ps
```

含义：

- 时间单位：1 ns。
- 时间精度：1 ps。

主要用于仿真时间单位和精度设置，不会直接决定真实芯片的工作时钟周期。

---

# 18. Testbench 与仿真

Testbench 用于验证 RTL 设计是否符合预期。

它通常不需要综合为硬件。

## 18.1 initial

```verilog
initial begin
    a = 0;
    b = 0;

    #10 a = 1;
    #10 b = 1;
end
```

`#10` 表示延迟 10 个仿真时间单位。

## 18.2 always 生成时钟

```verilog
reg clk = 0;

always #5 clk = ~clk;
```

在时间单位为 1 ns 时，时钟周期为 10 ns。

## 18.3 完整 Testbench 示例

被测模块：

```verilog
module adder (
    input wire [7:0] a,
    input wire [7:0] b,
    output wire [8:0] sum
);

    assign sum = a + b;

endmodule
```

Testbench：

```verilog
`timescale 1ns/1ps

module tb_adder;

    reg [7:0] a;
    reg [7:0] b;
    wire [8:0] sum;

    adder u_adder (
        .a(a),
        .b(b),
        .sum(sum)
    );

    initial begin
        a = 0;
        b = 0;

        #10;
        a = 8'd10;
        b = 8'd20;

        #10;
        $display("sum = %d", sum);

        #10;
        a = 8'd100;
        b = 8'd50;

        #10;
        $display("sum = %d", sum);

        #10;
        $finish;
    end

endmodule
```

## 18.4 常用系统任务

| 任务 | 功能 |
|---|---|
| `$display` | 输出信息并换行 |
| `$write` | 输出信息，不自动换行 |
| `$monitor` | 监控表达式变化并输出 |
| `$time` | 获取当前仿真时间 |
| `$finish` | 结束仿真 |
| `$stop` | 暂停仿真 |
| `$dumpfile` | 指定波形文件 |
| `$dumpvars` | 指定波形记录范围 |

## 18.5 波形生成

```verilog
initial begin
    $dumpfile("wave.vcd");
    $dumpvars(0, tb_adder);
end
```

使用 Icarus Verilog：

```bash
iverilog -g2012 -o sim adder.v tb_adder.v
vvp sim
```

查看波形：

```bash
gtkwave wave.vcd
```

## 18.6 断言式检查

简单检查：

```verilog
if (sum !== expected) begin
    $display("ERROR!");
    $finish;
end
```

SystemVerilog 还提供了更丰富的断言机制，例如：

```systemverilog
assert (sum == expected)
    else $error("Incorrect result");
```

---

# 19. SystemVerilog 常用扩展

SystemVerilog 是 Verilog 的扩展，广泛应用于现代 RTL 设计和验证。

## 19.1 logic

```systemverilog
logic [31:0] data;
```

用于替代很多传统 `reg` 声明。

## 19.2 always_comb

```systemverilog
always_comb begin
    y = a & b;
end
```

用于描述组合逻辑。

相较于传统 `always @(*)`，`always_comb` 具有更明确的组合逻辑语义，并能帮助工具检查一些遗漏赋值的问题。

## 19.3 always_ff

```systemverilog
always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        q <= 0;
    else
        q <= d;
end
```

用于描述触发器逻辑。

## 19.4 typedef enum

```systemverilog
typedef enum logic [1:0] {
    IDLE,
    BUSY,
    DONE
} state_t;

state_t state;
```

比传统 `localparam` 状态定义更加清晰。

## 19.5 typedef struct

```systemverilog
typedef struct packed {
    logic [31:0] pc;
    logic [31:0] inst;
    logic        valid;
} fetch_packet_t;
```

使用：

```systemverilog
fetch_packet_t packet;

assign packet.pc = pc;
assign packet.inst = inst;
assign packet.valid = valid;
```

`packed` 表示成员按照打包规则组成一个连续位向量。

这在处理器模块接口设计中非常常见。

## 19.6 interface

SystemVerilog 支持使用 interface 将多个相关信号封装起来。

```systemverilog
interface simple_bus;
    logic valid;
    logic ready;
    logic [31:0] data;
endinterface
```

模块可以通过 interface 连接，减少大量重复端口声明。

## 19.7 断言 SVA

```systemverilog
property req_eventually_ready;
    @(posedge clk)
    req |-> ##[1:5] ready;
endproperty

assert property (req_eventually_ready);
```

表示：在时钟采样点检测到 req 后，ready 应在后续指定的时钟范围内出现。

SVA 是功能验证和协议检查的重要工具。

---

# 20. 常见易错点

## 20.1 reg 不等于寄存器

```verilog
reg y;

always @(*) begin
    y = a & b;
end
```

这里通常综合为组合逻辑。

而：

```verilog
reg q;

always @(posedge clk) begin
    q <= d;
end
```

通常综合为触发器。

## 20.2 阻塞赋值与非阻塞赋值混淆

组合逻辑：

```verilog
always @(*) begin
    y = a + b;
end
```

时序逻辑：

```verilog
always @(posedge clk) begin
    q <= d;
end
```

## 20.3 组合逻辑遗漏赋值

错误：

```verilog
always @(*) begin
    if (enable)
        y = a;
end
```

可能推断出锁存器。

## 20.4 位宽不匹配

```verilog
reg [7:0] a;
reg [7:0] b;

wire [7:0] sum;

assign sum = a + b;
```

如果需要保留进位，应使用更宽的结果：

```verilog
wire [8:0] sum;

assign sum = {1'b0, a} + {1'b0, b};
```

## 20.5 有符号和无符号混用

```verilog
reg signed [7:0] a;
reg [7:0] b;
```

混合计算时要特别注意表达式的类型、符号扩展和比较结果。

建议：

- 明确声明 signed。
- 必要时显式类型转换。
- 对位宽进行明确扩展。
- 避免依赖隐式类型转换。

## 20.6 忘记 default

```verilog
always @(*) begin
    case (state)
        IDLE: y = 0;
        BUSY: y = 1;
        default: y = 0;
    endcase
end
```

组合逻辑尽量覆盖所有可能分支。

## 20.7 不正确的时钟使用

```verilog
always @(posedge clk)
```

通常是规范的时钟触发方式。

不要随意将普通数据逻辑信号作为时钟使用，否则可能引入时钟域、时序和综合问题。

## 20.8 在同一信号上多重驱动

```verilog
assign y = a;

always @(*) begin
    y = b;
end
```

这种写法会造成非法或不受支持的多重驱动。

一个信号应当有清晰的驱动来源。

## 20.9 把仿真代码误认为可综合代码

```verilog
initial begin
    #100;
    q = 1;
end
```

这类代码常用于 Testbench，通常不能直接作为通用 ASIC RTL 逻辑使用。

---

# 21. Verilog 与 C 语言的区别

对于具有 C 语言基础的开发人员，这部分尤其重要。

| 对比维度 | C 语言 | Verilog |
|---|---|---|
| 类型 | 编程语言 | 硬件描述语言 |
| 执行方式 | 由 CPU 执行程序 | 描述并发硬件 |
| 基本单位 | 函数、语句 | 模块、过程块、连续赋值 |
| 变量 | 软件变量 | 网络和硬件状态变量 |
| 并行性 | 通过线程等实现 | 天然描述并行硬件 |
| 赋值 | 通常按语句执行 | 分阻塞和非阻塞赋值 |
| 循环 | 运行时重复执行 | RTL 中通常需要静态展开 |
| 内存 | 软件地址空间 | 描述寄存器、RAM 等硬件资源 |
| 时间 | 由程序运行决定 | 可以显式描述时钟和仿真时间 |
| 编译结果 | 可执行程序 | 仿真模型或综合得到的硬件网表 |

## 21.1 C 语言中的变量与 Verilog 中的信号

C：

```c
int a = 10;
int b = 20;

int c = a + b;
```

Verilog：

```verilog
wire [7:0] a;
wire [7:0] b;
wire [8:0] c;

assign c = a + b;
```

C 中的变量用于存储程序执行过程中的数据。

Verilog 中的信号用于描述硬件之间的数据传输和逻辑关系。

## 21.2 C 语言中的 if 与 Verilog 中的 if

C：

```c
if (sel)
    y = a;
else
    y = b;
```

Verilog：

```verilog
always @(*) begin
    if (sel)
        y = a;
    else
        y = b;
end
```

Verilog 这段代码描述的是一个多路选择器，而不是 CPU 执行 if 语句。

## 21.3 C 语言中的 for 与 Verilog 中的 for

C：

```c
for (int i = 0; i < 8; i++) {
    arr[i] = 0;
}
```

Verilog：

```verilog
integer i;

always @(*) begin
    for (i = 0; i < 8; i = i + 1) begin
        arr[i] = 0;
    end
end
```

对于可综合 RTL，这种静态循环通常会被展开成多组并行硬件赋值。

## 21.4 最重要的思维转变

学习 Verilog 时，不要只问：

> 这段代码执行了什么？

还要问：

> 这段代码最终会综合成什么硬件？

例如：

```verilog
always @(posedge clk) begin
    q <= d;
end
```

应该想到 D 触发器。

```verilog
assign y = sel ? a : b;
```

应该想到 MUX。

```verilog
always @(*) begin
    y = a & b;
end
```

应该想到 AND 门。

---

# 22. 常用 RTL 代码模板

## 22.1 D 触发器

```verilog
always @(posedge clk) begin
    q <= d;
end
```

## 22.2 带异步复位的 D 触发器

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        q <= 0;
    else
        q <= d;
end
```

## 22.3 带使能的寄存器

```verilog
always @(posedge clk) begin
    if (enable)
        q <= d;
end
```

## 22.4 计数器

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        count <= 0;
    else if (enable)
        count <= count + 1'b1;
end
```

## 22.5 MUX

```verilog
assign y = sel ? a : b;
```

## 22.6 多路选择器

```verilog
always @(*) begin
    case (sel)
        2'b00: y = a;
        2'b01: y = b;
        2'b10: y = c;
        2'b11: y = d;
        default: y = 0;
    endcase
end
```

## 22.7 比较器

```verilog
assign eq = (a == b);
assign lt = (a < b);
assign gt = (a > b);
```

## 22.8 优先编码器

```verilog
always @(*) begin
    if (in[3])
        out = 2'd3;
    else if (in[2])
        out = 2'd2;
    else if (in[1])
        out = 2'd1;
    else
        out = 2'd0;
end
```

## 22.9 流水线

```verilog
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        stage1 <= 0;
        stage2 <= 0;
        stage3 <= 0;
    end else begin
        stage1 <= input_data;
        stage2 <= stage1;
        stage3 <= stage2;
    end
end
```

## 22.10 Valid-Ready 握手

```verilog
wire fire;

assign fire = valid && ready;

always @(posedge clk or negedge rst_n) begin
    if (!rst_n) begin
        valid_reg <= 1'b0;
    end else if (fire) begin
        valid_reg <= next_valid;
    end
end
```

这里 `fire` 表示当前周期握手成功。

注意：这是一个简化的控制示例，实际接口还需要根据具体协议定义 valid 的保持、清除和数据稳定规则。

---

# 23. 常用语法速查表

## 23.1 基本声明

| 语法 | 含义 |
|---|---|
| `wire a;` | 声明网络信号 |
| `reg a;` | 声明过程变量 |
| `reg [31:0] a;` | 声明 32 位向量 |
| `reg signed [31:0] a;` | 声明 32 位有符号向量 |
| `parameter WIDTH = 32;` | 声明可覆盖参数 |
| `localparam WIDTH = 32;` | 声明内部常量 |

## 23.2 赋值

| 语法 | 含义 |
|---|---|
| `assign a = b;` | 连续赋值 |
| `a = b;` | 阻塞赋值 |
| `a <= b;` | 非阻塞赋值 |

## 23.3 过程块

| 语法 | 含义 |
|---|---|
| `always @(*)` | 组合逻辑 |
| `always @(posedge clk)` | 时钟上升沿触发 |
| `always @(negedge clk)` | 时钟下降沿触发 |
| `always @(posedge clk or negedge rst_n)` | 带异步低有效复位 |
| `initial begin ... end` | 仿真初始化过程 |

## 23.4 位操作

| 语法 | 含义 |
|---|---|
| `a[0]` | 取第 0 位 |
| `a[7:0]` | 取低 8 位 |
| `{a,b}` | 拼接 |
| `{8{1'b1}}` | 重复拼接 |
| `a << 2` | 左移 |
| `a >> 2` | 逻辑右移 |
| `&a` | 归约与 |
| `|a` | 归约或 |
| `^a` | 归约异或 |

## 23.5 模块

| 语法 | 含义 |
|---|---|
| `module` | 定义模块 |
| `endmodule` | 结束模块 |
| `input` | 输入端口 |
| `output` | 输出端口 |
| `inout` | 双向端口 |
| `parameter` | 参数 |
| `localparam` | 局部参数 |
| `generate` | 生成硬件结构 |

## 23.6 SystemVerilog 常用关键字

| 语法 | 含义 |
|---|---|
| `logic` | 四态变量类型 |
| `always_comb` | 组合逻辑过程块 |
| `always_ff` | 时序逻辑过程块 |
| `typedef` | 类型定义 |
| `enum` | 枚举类型 |
| `struct` | 结构体 |
| `interface` | 接口封装 |
| `assert` | 断言 |

---

# 附录 A：推荐学习资源

1. **IEEE 1800 SystemVerilog Standard**
   - SystemVerilog 官方语言标准。
   - https://standards.ieee.org/

2. **IEEE 1364 Verilog Standard**
   - 传统 Verilog 语言标准。

3. **HDLBits**
   - 在线 Verilog 练习平台。
   - https://hdlbits.01xz.net/wiki/Main_Page

4. **EDA Playground**
   - 在线 RTL 编写与仿真平台。
   - https://www.edaplayground.com/

5. **Verilator**
   - 高性能 Verilog/SystemVerilog 仿真与编译工具。
   - https://verilator.org/

6. **Icarus Verilog**
   - 开源 Verilog 仿真工具。
   - https://steveicarus.github.io/iverilog/

7. **GTKWave**
   - 数字电路仿真波形查看工具。
   - https://gtkwave.sourceforge.net/

---

# 附录 B：面向处理器 RTL 开发的重点复习清单

如果学习 Verilog 的目标是阅读和设计 CPU、Cache、TLB、分支预测器、取指单元等处理器模块，建议按照以下优先级掌握。

| 优先级 | 知识点 | 重要程度 |
|---|---|---|
| 1 | wire、reg、logic | 极高 |
| 2 | always、assign | 极高 |
| 3 | 阻塞赋值与非阻塞赋值 | 极高 |
| 4 | 组合逻辑与时序逻辑 | 极高 |
| 5 | 位宽、拼接、切片、符号扩展 | 极高 |
| 6 | 模块实例化与参数化 | 极高 |
| 7 | FSM 状态机 | 极高 |
| 8 | 数组与存储器描述 | 极高 |
| 9 | Valid-Ready 握手 | 高 |
| 10 | 流水线寄存器 | 高 |
| 11 | generate 语句 | 高 |
| 12 | 函数与任务 | 中高 |
| 13 | Testbench 与波形分析 | 高 |
| 14 | SystemVerilog struct、enum、interface | 高 |
| 15 | SystemVerilog Assertions | 中高 |

## 推荐学习顺序

```text
Verilog 基本语法
       |
       v
数据类型与位宽
       |
       v
assign 与 always
       |
       v
组合逻辑与时序逻辑
       |
       v
阻塞赋值与非阻塞赋值
       |
       v
模块化设计与实例化
       |
       v
FSM、数组、流水线
       |
       v
Testbench 与仿真
       |
       v
SystemVerilog
       |
       v
阅读真实处理器 RTL 源码
```

