# Verilog与SystemVerilog语法知识笔记

> 本文系统整理 Verilog 与 SystemVerilog 核心语法知识，分为两大部分及工程参考附录：第一部分围绕 Verilog-2001 讲解硬件描述思维、组合/时序可综合建模、模块组织与基础 Testbench 仿真；第二部分围绕 SystemVerilog（IEEE 1800）讲解现代可综合 RTL 增强语法，以及面向对象、并发同步、随机化、覆盖率、断言与 DPI-C 等验证特性；附录A与附录B收录工程开发中高频手写的 Verilog-2001 常用组合与时序逻辑模块。各章节均采用“核心知识讲解 + 代码样例”的方式编写，便于系统学习与查阅。

## 目录

- [第一部分：Verilog语法](#第一部分verilog语法)
  - [1. Verilog基础](#1-verilog基础)
  - [2. 组合逻辑与过程块](#2-组合逻辑与过程块)
  - [3. 时序逻辑与常见硬件结构](#3-时序逻辑与常见硬件结构)
  - [4. 模块层次、生成块与函数](#4-模块层次生成块与函数)
  - [5. 不可综合语法与基础仿真](#5-不可综合语法与基础仿真)
- [第二部分：SystemVerilog语法](#第二部分systemverilog语法)
  - [6. SV数据类型与自定义类型](#6-sv数据类型与自定义类型)
  - [7. SV过程块、分支增强与模块组织](#7-sv过程块分支增强与模块组织)
  - [8. SV面向对象编程](#8-sv面向对象编程)
  - [9. SV并发进程、同步通信与时序控制](#9-sv并发进程同步通信与时序控制)
  - [10. SV随机化、功能覆盖率、断言与DPI-C](#10-sv随机化功能覆盖率断言与dpi-c)
- [附录A：常用组合逻辑模块](#附录a常用组合逻辑模块)
  - [A.1 参数化MUX与独热MUX](#a1-参数化mux与独热mux)
  - [A.2 参数化DEMUX与独热DEMUX（数据分配器）](#a2-参数化demux与独热demux数据分配器)
  - [A.3 二进制与独热码互转](#a3-二进制与独热码互转)
  - [A.4 参数化优先编码器与前导零检测](#a4-参数化优先编码器与前导零检测)
  - [A.5 固定优先级仲裁器](#a5-固定优先级仲裁器)
  - [A.6 二进制码与格雷码互转](#a6-二进制码与格雷码互转)
  - [A.7 常用数据位操作原语（位反转与饱和截断）](#a7-常用数据位操作原语位反转与饱和截断)
- [附录B：常用时序逻辑模块](#附录b常用时序逻辑模块)
  - [B.1 异步复位同步释放复位桥](#b1-异步复位同步释放复位桥)
  - [B.2 边沿检测器与参数化打拍延迟链](#b2-边沿检测器与参数化打拍延迟链)
  - [B.3 跨时钟域单比特同步器与脉冲同步器](#b3-跨时钟域单比特同步器与脉冲同步器)
  - [B.4 轮询仲裁器](#b4-轮询仲裁器)
  - [B.5 Valid-Ready握手流水级（Skid Buffer）](#b5-valid-ready握手流水级skid-buffer)
  - [B.6 整数时钟分频器与使能脉冲发生器](#b6-整数时钟分频器与使能脉冲发生器)
  - [B.7 同步FIFO](#b7-同步fifo)
  - [B.8 异步FIFO](#b8-异步fifo)

---

## 第一部分：Verilog语法

### 1. Verilog基础

#### 1.1 硬件描述语言思维与模块结构

初学者从 C/C++ 转向 Verilog 时，最关键的观念转变是：**Verilog 描述的是真实并行运行的硬件电路，而不是按 CPU 指令逐条执行的软件程序**。

- **并发性**：模块内部的每条连续赋值（`assign`）、每个过程块（`always`）以及每个子模块实例在硬件上都是**同时存在、并行工作**的，它们在代码中的书写先后顺序不影响电路连接关系。
- **仿真（Simulation）与综合（Synthesis）**：
  - **仿真**：在计算机上通过事件驱动仿真器（如 Icarus Verilog、Verilator、VCS）模拟电路随时间的波形变化，用于验证功能正确性。
  - **综合**：将**可综合子集**的 RTL（寄存器传输级）代码翻译成底层门级网表（触发器、查找表 LUT、多路选择器 MUX、BRAM 等），用于 FPGA 烧录或 ASIC 流片。
- **基本单元 `module`**：模块相当于硬件芯片或功能子电路，对外暴露端口列表（`input` / `output` / `inout`），内部描述电路结构。Verilog-2001 推荐使用 ANSI 风格直接在端口列表声明方向、类型与位宽。

```verilog
// 4 位带进位加法器：展示 Verilog-2001 模块基本结构
module adder4 (
    input  wire [3:0] a,
    input  wire [3:0] b,
    input  wire       cin,
    output wire [3:0] sum,
    output wire       cout
);
    // 并行数据流描述：最高位自动承载进位
    assign {cout, sum} = a + b + cin;
endmodule
```

#### 1.2 四态逻辑与基本数据类型

为了精确模拟数字电路在真实物理世界中的电平与故障状态，Verilog 信号采用**四态逻辑（4-state）**：

- `0`：低电平（逻辑假）
- `1`：高电平（逻辑真）
- `x` / `X`：未知态（未初始化的寄存器、多驱动冲突或非法运算产生）
- `z` / `Z`：高阻态（浮空/断开状态，常见于三态总线）

**Verilog 常用数据类型对比：**

| 类型                           | 驱动方式                              | 对应硬件与核心注意点                                                                           |
| ------------------------------ | ------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `wire`（线网）               | `assign` 连续赋值或子模块输出连接   | 表示物理连线或组合逻辑节点，**没有存储能力**；默认未声明信号会被隐式推断为 1 位 `wire` |
| `reg`（变量）                | `always` / `initial` 过程块内赋值 | **`reg` 不等于硬件寄存器！** 在时序块中综合为触发器，在组合块中综合为纯组合逻辑        |
| `integer`                    | 过程块内赋值                          | 32 位有符号整型，在可综合 RTL 中通常仅用作 `for` 循环索引                                    |
| `parameter` / `localparam` | 编译期常量                            | 参数化位宽与深度，不占用运行期硬件存储                                                         |

**向量、符号与数组规则：**

- **标量与向量**：默认声明 1 位标量（如 `wire en;`）；多位向量写作 `[MSB:LSB]`（习惯高位在左，如 `wire [7:0] data;`）。
- **默认无符号**：`wire` 和 `reg` 默认都是**无符号数**；要做补码有符号运算必须显式加 `signed`（如 `reg signed [7:0] offset;`）。
- **数组（存储器）**：在变量名右侧加维度声明数组，例如 `reg [31:0] mem [0:255];` 表示深度为 256、每项宽 32 位的存储器。
- **`inout` 端口**：表示双向三态口，仅用于芯片顶层 IO Pad，模块内部总线应统一拆成独立读写信号加多路选择器。

```verilog
module data_types_demo (
    input  wire        clk,
    input  wire        we,
    input  wire [3:0]  addr,
    input  wire [15:0] wdata,
    output reg  [15:0] rdata
);
    // 向量与有符号数声明
    wire signed [7:0] temp_c = -8'sd10;
    reg  [15:0]       mem [0:15]; // 16 个 16 位存储单元

    always @(posedge clk) begin
        if (we) begin
            mem[addr] <= wdata;
        end
        rdata <= mem[addr] + {{8{temp_c[7]}}, temp_c};
    end
endmodule
```

#### 1.3 数值字面量与常量

Verilog 整数常量完整格式为 **`<位宽>'[s]<进制><数值>`**，其中下划线 `_` 仅用于提升可读性（编译器忽略）：

- 进制符：`b`/`B`（二进制）、`o`/`O`（八进制）、`d`/`D`（十进制）、`h`/`H`（十六进制）。
- 符号标志：`s`/`S` 表示有符号数，例如 `8'sd-5` 或 `-8'sd5`（均表示 8 位补码 `8'hFB`）。
- **位宽不匹配规则**：书写位数不足时，高位默认补 `0`（若最高位是 `x` 或 `z` 则向高位扩展 `x`/`z`）；书写位数超出时，直接截断丢弃高位。
- **高频坑——未指定位宽的整数**：直接写 `0`、`1`、`'hFF` 而不写位宽时，Verilog 默认按 **32 位有符号整数**处理！在位拼接中写 `{a, 0}` 会把 32 个 `0` 拼进去而不是 1 个 `0`，因此在拼接和算术中**务必显式标明位宽**（如 `{a, 1'b0}`、`8'd0`）。

**`parameter` 与 `localparam` 的区别：**

- `parameter`：模块对外暴露的可配置参数，父模块例化时可以通过 `#(...)` 覆盖。
- `localparam`：模块内部私有常量（常由 `parameter` 推导计算，如地址位宽），**不允许**外部例化时修改，防止破坏内部约束。

```verilog
module const_demo #(
    parameter DEPTH = 16,
    parameter WIDTH = 8
) (
    input  wire [WIDTH-1:0] din,
    output wire [WIDTH:0]   padded_out
);
    localparam [WIDTH-1:0] MASK = 8'h0F;
    localparam             ADDR_W = $clog2(DEPTH); // 由外部参数派生的内部常量

    // 显式指定 1'b0 位宽，避免拼接时变成 32 位 0
    assign padded_out = {1'b0, (din & MASK)} + {{(WIDTH + 1 - ADDR_W){1'b0}}, ADDR_W[ADDR_W-1:0]};
endmodule
```

#### 1.4 运算符、位宽推导与符号规则

Verilog 运算符大多与 C 类似，但新增了几类面向硬件位级操作的专属运算符，且**位宽与符号规则是 RTL 读码和排错的重灾区**。

| 类别               | 运算符                                            | 核心特点与注意点                                                                                                |
| ------------------ | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| 按位 vs 逻辑       | `& \| ^ ~` vs `&& \|\| !`                        | 按位运算逐位输出同宽向量；逻辑运算永远输出 1 位（遇 `x` 可能输出 `x`）                                      |
| 缩减运算符（单目） | `&a`、`\|a`、`^a`、`~&a`、`~\|a`、`~^a` | 对单个向量的**所有位**做累积运算，输出 1 位（如 `&a` 判全 1，`\|a` 判非零，`^a` 求奇偶校验）         |
| 相等比较           | `==` / `!=` vs `===` / `!==`              | `==` 遇到 `x`/`z` 返回 **`x`**；`===` 四态全等比较，仅用于仿真不可综合                          |
| 移位运算           | `<<`、`>>` vs `<<<`、`>>>`                | 逻辑右移 `>>` 恒补 `0`；**算术右移 `>>>` 仅在左操作数为有符号上下文时补符号位**，否则与 `>>` 无异 |
| 拼接与复制         | `{a, b}`、`{N{a}}`                            | `N` 必须是编译期常量；常用于高位补零与符号扩展                                                                |
| 索引位片           | `vec[base +: W]`、`vec[base -: W]`            | Verilog-2001 特性：**基址 `base` 可为运行期变量，宽度 `W` 必须为编译期常量**                          |

**两条必须牢记的表达式推导规则：**

1. **表达式位宽推导**：
   - **上下文决定（Context-determined）**：`+`、`-`、`&`、`|`、`^`、`?:` 等运算按 **“左值与所有操作数中的最大位宽”** 统一先扩展再运算。例如 `a`、`b` 均为 8 位时，`wire [8:0] sum = a + b;` 会把 `a`、`b` 先扩成 9 位相加从而保留进位；但 `wire [7:0] sum = a + b;` 只按 8 位相加丢弃进位。
   - **自决定（Self-determined）**：拼接 `{...}` 内的每一项、关系比较（`<`/`==`）的两侧、移位右侧偏移量各自独立决定位宽，不受外部左值宽度影响。
2. **有符号与无符号混算陷阱**：
   - 只要表达式中**混入任意一个无符号操作数**，整个表达式都会退化为**无符号运算**（常见于把 `signed` 信号与无符号常量 `4'd1` 相加——正确写法应是 `4'sd1`）。
   - 对 `signed` 向量做**部分切片**（如 `s[7:0]`）或**拼接**（如 `{s1, s2}`），**结果永远变成无符号**！需要继续做有符号运算时，必须用 `$signed(...)` 显式转回。

```verilog
module bit_width_and_sign (
    input  wire        [31:0] word_in,
    input  wire        [1:0]  byte_idx,
    input  wire signed [7:0]  s_a,
    input  wire signed [7:0]  s_b,
    output wire        [7:0]  sel_byte,
    output wire        [8:0]  u_sum,
    output wire signed [8:0]  s_sum,
    output wire signed [15:0] s_ext,
    output wire               all_ones
);
    // 1. 索引位片：根据可变下标 byte_idx 取出对应字节（宽 8 为常量）
    assign sel_byte = word_in[byte_idx * 8 +: 8];

    // 2. 上下文决定位宽：左侧 9 位，自动保留相加进位
    assign u_sum = word_in[7:0] + word_in[15:8];

    // 3. 两侧均为 signed，先符号扩展到 9 位再相加
    assign s_sum = s_a + s_b;

    // 4. 手动符号扩展：复制符号位 8 次拼接低 8 位，再用 $signed 保持有符号属性
    assign s_ext = $signed({{8{s_a[7]}}, s_a});

    // 5. 缩减与：判断 sel_byte 是否全为 1（8'hFF）
    assign all_ones = &sel_byte;
endmodule
```

---

### 2. 组合逻辑与过程块

组合逻辑电路的特点是：**输出在任意时刻仅取决于当前输入**，不含时钟和记忆状态。Verilog 中有两种描述组合逻辑的方式：连续赋值 `assign` 和组合过程块 `always @(*)`。

#### 2.1 连续赋值 `assign` 与数据流建模

`assign` 用于驱动 `wire` 线网，表达持续生效的电气连接关系——只要右侧表达式中任意信号发生变化，左侧输出就立即重新计算。

- **适用场景**：简单的门级逻辑、加法/比较、二选一多路选择器（`sel ? a : b`）、信号位拼接与拆包。
- **严禁多重驱动**：同一个 `wire` 不能被两条 `assign` 语句同时驱动（否则综合报错，仿真产生冲突 `x` 态）。

```verilog
module mux4_assign (
    input  wire [1:0] sel,
    input  wire [7:0] d0,
    input  wire [7:0] d1,
    input  wire [7:0] d2,
    input  wire [7:0] d3,
    output wire [7:0] y
);
    // 嵌套三目运算符实现 4 选 1 多路选择器
    assign y = (sel == 2'd0) ? d0 :
               (sel == 2'd1) ? d1 :
               (sel == 2'd2) ? d2 : d3;
endmodule
```

#### 2.2 过程块 `always @(*)` 与阻塞赋值 `=`

当组合逻辑包含复杂分支（多路译码、ALU 运算、优先级仲裁）时，使用过程块 `always` 可读性远高于层层嵌套的三目运算符。

- **敏感列表 `always @(*)`**：Verilog-2001 引入 `@(*)`（等价于 `@*`），由编译器自动将块内**所有被读取的信号**加入敏感列表，彻底避免了手动列举敏感信号时遗漏某个输入导致“仿真不触发、综合却有连线”（前后仿不一致）的经典问题。
- **组合逻辑一律使用阻塞赋值 `=`**：在过程块内按书写顺序立即求值并更新，后面的语句立刻读取到新值，正好对应组合逻辑信号逐级传递的语义。
- **过程块左侧必须是 `reg`**：即便它综合出来是纯组合门电路，Verilog 语法也要求 `always` 内被赋值的信号声明为 `reg`。

```verilog
module alu_comb (
    input  wire [1:0] op,
    input  wire [7:0] a,
    input  wire [7:0] b,
    output reg  [7:0] result,
    output reg        zero
);
    always @(*) begin
        case (op)
            2'b00:   result = a + b;
            2'b01:   result = a - b;
            2'b10:   result = a & b;
            2'b11:   result = a | b;
            default: result = 8'd0;
        endcase
        // 阻塞赋值立即生效，这里直接读取刚算好的 result
        zero = (result == 8'd0);
    end
endmodule
```

#### 2.3 条件分支 `if-else` 与 `case`

`if-else` 和 `case` 虽然都能描述多分支选择，但在硬件综合结构上有明显差异：

| 语法                        | 综合出的典型硬件结构                       | 适用场景                                                                       |
| --------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------ |
| `if ... else if ... else` | **带优先级的级联 MUX 链**            | 优先级编码器、条件存在明确先后次序（分支过深会拉长关键路径）                   |
| `case`                    | **并行多路选择器（Parallel MUX）**   | 互斥条件（如操作码译码、状态机跳转），延时更均衡                               |
| `casez`                   | 支持 `z` 或 `?` 作不关心通配符的译码器 | 掩码匹配、带通配符的指令译码或优先级编码                                       |
| `casex`                   | 将 `x`、`z`、`?` 全当通配符          | **工程中严格禁用！** 它会把仿真里的未知态 `x` 误判为匹配，掩盖致命 Bug |

```verilog
// 用 casez 实现 4 位高位优先编码器（'?' 表示无关位）
module priority_enc4 (
    input  wire [3:0] req,
    output reg  [1:0] idx,
    output reg        valid
);
    always @(*) begin
        valid = 1'b1;
        casez (req)
            4'b1???: idx = 2'd3;
            4'b01??: idx = 2'd2;
            4'b001?: idx = 2'd1;
            4'b0001: idx = 2'd0;
            default: begin
                idx   = 2'd0;
                valid = 1'b0;
            end
        endcase
    end
endmodule
```

#### 2.4 锁存器（Latch）成因与防 Latch 规范

**锁存器（Latch）**是一种电平敏感的存储单元，在同步数字电路（尤其是 FPGA）中会破坏静态时序分析（STA）、引入毛刺传播，因此**组合逻辑必须避免意外推断出 Latch**。

- **为什么会产生意外 Latch？** 当 `always @(*)` 组合块中存在某条执行路径**没有给某个输出变量赋值**时，硬件为了“保持该输出上一次的值”，综合器只能被迫插入一个 Latch。常见诱因包括：`if` 缺少 `else`、`case` 未列举全部情况且缺少 `default`、只在某几个分支里给部分输出赋值。
- **防 Latch 黄金写法**：在 `always @(*)` 块的最开头，**先给块内所有被赋值的输出信号赋一个安全的默认值**，随后再在 `if`/`case` 中按需覆写。这样无论走哪条分支，每个输出都必然被赋予确定值，从根源上杜绝 Latch。

```verilog
module latch_free_decoder (
    input  wire       en,
    input  wire [1:0] mode,
    output reg        wr_en,
    output reg  [7:0] ctrl_val
);
    always @(*) begin
        // 块首兜底默认值：覆盖所有未显式赋值的分支
        wr_en    = 1'b0;
        ctrl_val = 8'h00;

        if (en) begin
            case (mode)
                2'd0: ctrl_val = 8'h11;
                2'd1: begin
                    wr_en    = 1'b1;
                    ctrl_val = 8'h22;
                end
                2'd2: ctrl_val = 8'h33;
                default: ; // 已有兜底值，无需重复赋值
            endcase
        end
    end
endmodule
```

---

### 3. 时序逻辑与常见硬件结构

时序逻辑的核心元件是**边沿触发的 D 触发器（Flip-Flop）**，它只在时钟上升沿（`posedge clk`）或下降沿（`negedge clk`）采样输入并更新状态，从而把庞大的电路切分成节拍清晰的流水级。

#### 3.1 时钟触发与非阻塞赋值 `<=`

理解阻塞赋值（`=`）与非阻塞赋值（`<=`）的区别，是写对 Verilog 时序逻辑的核心：

| 对比维度       | 阻塞赋值 `=`                                                           | 非阻塞赋值 `<=`                                                          |
| -------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| 执行方式       | 立刻计算右侧并**立刻更新**左侧，阻塞后续语句                       | 先统一计算块内所有右侧旧值，在当前仿真时间步末尾**并发更新**所有左侧 |
| 适用块         | 组合逻辑 `always @(*)`                                                 | 时序逻辑 `always @(posedge clk ...)`                                     |
| 多级寄存器行为 | 若用于时序块会导致前级新值“穿透”到后级，综合成单级寄存器或造成仿真竞争 | 准确建模寄存器在时钟沿同时采样上一拍旧值的硬件行为                         |

**铁律**：**组合逻辑全用 `=`，时序逻辑全用 `<=`，同一个 `always` 块内绝不混用 `=` 和 `<=`**，且同一信号只能在一个 `always` 块中被赋值。

```verilog
// 三级移位寄存器：展示非阻塞赋值在每个时钟上升沿同步向后传递一拍
module shift_reg3 (
    input  wire       clk,
    input  wire [7:0] din,
    output reg  [7:0] dout
);
    reg [7:0] stage1;
    reg [7:0] stage2;

    always @(posedge clk) begin
        stage1 <= din;
        stage2 <= stage1; // 读取的是本拍时钟沿之前的旧 stage1
        dout   <= stage2; // 读取的是本拍时钟沿之前的旧 stage2
    end
endmodule
```

#### 3.2 同步复位与异步复位

上电后芯片内部触发器处于未知态，需要复位信号将状态机、计数器与控制寄存器拉回已知初始状态（纯数据通路寄存器常无需复位以节省面积与布线）：

- **同步复位**：复位信号只在时钟有效沿生效，敏感列表**只写 `posedge clk`**。优点是抗复位毛刺、完全符合同步时序分析；缺点是复位期间必须有时钟脉冲。
- **异步复位**：复位有效沿一旦到来立即清零，敏感列表**必须同时写入时钟沿和复位沿**（例如 `always @(posedge clk or negedge rst_n)`）。优点是无时钟也能立即复位；缺点是复位撤离（释放）若离时钟沿过近可能引发亚稳态（工程中常用“异步复位、同步释放”复位桥解决）。
- **重要澄清**：在时序 `always` 块中，`if (en) q <= d;` 省略 `else` 表达的是“使能无效时触发器保持当前值”（带使能端的触发器），**不会产生 Latch**！

```verilog
module reset_styles (
    input  wire       clk,
    input  wire       rst_n,   // 异步低有效复位
    input  wire       sync_rst,// 同步高有效复位
    input  wire       en,
    input  wire [7:0] d,
    output reg  [7:0] q_async,
    output reg  [7:0] q_sync
);
    // 1. 异步低有效复位 + 使能（省 else 综合为带 CE 的触发器，不会出 Latch）
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            q_async <= 8'd0;
        end else if (en) begin
            q_async <= d;
        end
    end

    // 2. 同步高有效复位（敏感列表仅含 posedge clk）
    always @(posedge clk) begin
        if (sync_rst) begin
            q_sync <= 8'd0;
        end else if (en) begin
            q_sync <= d;
        end
    end
endmodule
```

#### 3.3 有限状态机（FSM）设计

有限状态机是控制通路的核心模型：

- **Moore 型状态机**：输出仅取决于当前状态，天然无输入毛刺，时序更规整。
- **Mealy 型状态机**：输出同时取决于当前状态和当前输入，响应更快（少一拍延迟），但输入毛刺可能直接传到输出。
- **三段式 FSM（工程推荐标准写法）**：
  1. **第一段（时序块）**：状态寄存器仅负责同步更新 `cur_state <= nxt_state`。
  2. **第二段（组合块）**：根据 `cur_state` 和输入计算次态 `nxt_state`（块首默认 `nxt_state = cur_state` 防 Latch）。
  3. **第三段（时序块）**：根据 `nxt_state`（或 `cur_state`）寄存输出，既无组合毛刺又优化了输出路径时序。

```verilog
module simple_fsm (
    input  wire clk,
    input  wire rst_n,
    input  wire start,
    input  wire done,
    output reg  busy,
    output reg  finish_pulse
);
    localparam [1:0] S_IDLE = 2'd0;
    localparam [1:0] S_RUN  = 2'd1;
    localparam [1:0] S_DONE = 2'd2;

    reg [1:0] cur_state;
    reg [1:0] nxt_state;

    // 1. 状态寄存器
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cur_state <= S_IDLE;
        end else begin
            cur_state <= nxt_state;
        end
    end

    // 2. 次态组合逻辑
    always @(*) begin
        nxt_state = cur_state;
        case (cur_state)
            S_IDLE:  if (start) nxt_state = S_RUN;
            S_RUN:   if (done)  nxt_state = S_DONE;
            S_DONE:             nxt_state = S_IDLE;
            default:            nxt_state = S_IDLE;
        endcase
    end

    // 3. 寄存输出（用 nxt_state 提前一拍打拍，使输出与状态严格对齐且无毛刺）
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            busy         <= 1'b0;
            finish_pulse <= 1'b0;
        end else begin
            busy         <= (nxt_state == S_RUN);
            finish_pulse <= (nxt_state == S_DONE);
        end
    end
endmodule
```

#### 3.4 存储器（BRAM / SRAM）推断模板

在 FPGA 中，大容量存储阵列通常映射到专用块 RAM（BRAM）。要让综合工具正确推断出 BRAM 而不是用海量触发器拼凑，必须遵守两条硬性约束：

1. **采用同步读**：读出数据放在 `always @(posedge clk)` 里打一拍输出（若用 `assign rdata = mem[raddr];` 异步组合读，通常会推断为基于 LUT 的分布式 RAM，仅适合小容量寄存器堆）。
2. **不要对整个 `mem` 数组写复位循环**：真实硬核 BRAM 没有一键清零全部单元的异步复位端，一旦写复位循环，综合器会被迫退化成触发器阵列，面积暴增。

```verilog
// 简单双端口同步 RAM（Write-First / Read-First 行为可按器件手册微调）
module simple_dpram #(
    parameter DATA_W = 32,
    parameter ADDR_W = 8
) (
    input  wire              clk,
    input  wire              we,
    input  wire [ADDR_W-1:0] waddr,
    input  wire [DATA_W-1:0] wdata,
    input  wire [ADDR_W-1:0] raddr,
    output reg  [DATA_W-1:0] rdata
);
    localparam DEPTH = (1 << ADDR_W);
    reg [DATA_W-1:0] mem [0:DEPTH-1];

    always @(posedge clk) begin
        if (we) begin
            mem[waddr] <= wdata; // 同步写
        end
        rdata <= mem[raddr];     // 同步读：标准 BRAM 推断模板
    end
endmodule
```

---

### 4. 模块层次、生成块与函数

大型数字系统由数百个功能模块自顶向下逐层搭建而成，参数化、生成块与函数是消除重复代码的关键机制。

#### 4.1 模块参数化与层次化例化

- **参数覆盖 `#(...)`**：在例化子模块时通过 `#(.PARAM_NAME(VALUE))` 定制该实例的位宽、深度或特性开关。
- **端口连接规范**：**始终使用按名称连接（`.端口名(外部信号)`）**，严禁按位置顺序连接，避免子模块增删端口后悄无声息地接错线。未使用的输出端口可显式悬空 `.unused_out()` 表明是有意为之。
- **位宽自动推导 `$clog2(N)`**：可综合系统函数，计算 $\lceil \log_2 N \rceil$ ，常用于根据存储深度自动算出地址位宽（注意当 `N == 1` 时 `$clog2(1) == 0`，极端边界需做 `DEPTH > 1 ? $clog2(DEPTH) : 1` 保护）。

```verilog
module counter #(
    parameter WIDTH = 8
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire             en,
    output reg  [WIDTH-1:0] cnt,
    output wire             overflow
);
    assign overflow = en && (&cnt);

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt <= {WIDTH{1'b0}};
        end else if (en) begin
            cnt <= cnt + {{(WIDTH-1){1'b0}}, 1'b1};
        end
    end
endmodule

// 顶层模块：按名称连接并覆盖子模块参数
module top_counter (
    input  wire        clk,
    input  wire        rst_n,
    input  wire        en,
    output wire [11:0] count_out
);
    counter #(
        .WIDTH (12)
    ) u_cnt12 (
        .clk      (clk),
        .rst_n    (rst_n),
        .en       (en),
        .cnt      (count_out),
        .overflow () // 显式悬空未用输出
    );
endmodule
```

#### 4.2 可综合循环 `for` 与生成块 `generate`

初学者容易把硬件里的 `for` 误解成软件里的“逐拍循环”。实际上在可综合 RTL 中，所有循环都是**编译期空间展开（Spatial Unrolling）**：

- **过程块内 `for`**：用于对同一向量或数组的多个元素重复描述相似逻辑；**循环次数必须是编译期常量**，综合器把循环体复制 $N$ 份铺成并行电路。
- **生成块 `generate`**：用于模块级结构生成——包括 `generate for`（批量复制例化子模块或 `assign`/`always` 块，索引必须用 `genvar`）和 `generate if` / `generate case`（按参数条件裁剪硬件结构）。
- **命名块规范**：`generate for` 的 `begin ... end` **必须**给代码块命名（如 `begin : gen_lane`），以便仿真波形与层次路径引用（如 `gen_lane[0].u_cell`）。

```verilog
module lane_mask #(
    parameter N      = 4,
    parameter INVERT = 0
) (
    input  wire [N-1:0] in_vec,
    input  wire [N-1:0] mask,
    output wire [N-1:0] out_vec
);
    genvar i;
    generate
        for (i = 0; i < N; i = i + 1) begin : gen_lane
            if (INVERT) begin : gen_inv
                assign out_vec[i] = ~(in_vec[i] & mask[i]);
            end else begin : gen_norm
                assign out_vec[i] = in_vec[i] & mask[i];
            end
        end
    endgenerate
endmodule
```

#### 4.3 `function` 与 `task`

Verilog 提供两类子程序用于代码复用，但二者定位截然不同：

| 对比维度      | `function`（函数）                                          | `task`（任务）                                                |
| ------------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| 时序/延时控制 | **不允许**包含 `#`、`@`、`wait`（零仿真时间完成） | 允许包含延时与事件控制（可跨多个时钟周期）                      |
| 返回值与端口  | 有单个返回值（赋给函数名），只能有 `input`                  | 无返回值，可有任意 `input`/`output`/`inout`               |
| 典型用途      | **可综合纯组合逻辑复用**（如位反转、CRC、字节统计）     | 主要用于 **Testbench 封装激励时序**（如模拟总线读写事务） |

**要点**：Verilog-2001 默认函数内部局部变量是 **静态共享（static）** 的，若多处同时调用可能互相干扰；强烈建议声明为 **`function automatic`**，使每次调用拥有独立栈变量（递归函数更是必须加 `automatic`）。

```verilog
module popcount8 (
    input  wire [7:0] din,
    output wire [3:0] ones_cnt
);
    // 可综合自动函数：统计 8 位向量中 '1' 的个数
    function automatic [3:0] calc_popcount;
        input [7:0] v;
        integer k;
        begin
            calc_popcount = 4'd0;
            for (k = 0; k < 8; k = k + 1) begin
                calc_popcount = calc_popcount + {3'd0, v[k]};
            end
        end
    endfunction

    assign ones_cnt = calc_popcount(din);
endmodule
```

#### 4.4 编译预处理与代码规范

Verilog 预处理指令以反引号 `` ` `` 开头，在编译前执行全局文本替换：

- `` `define `` / `` `undef ``：定义文本宏；因为宏没有作用域限制、容易污染后续编译文件，**常量优先用 `localparam` 而非 `` `define ``**。
- `` `ifdef `` / `` `ifndef `` / `` `else `` / `` `endif ``：条件编译。常见工业约定是用 `` `ifndef SYNTHESIS ... `endif `` 包裹仅用于仿真调试的打印语句，防止综合工具报错。
- `` `include "defs.vh" ``：原样插入头文件内容。
- `` `timescale 1ns / 1ps ``：设置当前文件的时间单位（`#5` 代表 5ns）与仿真精度（最小时间步长 1ps）。
- `` `default_nettype none ``：放在文件开头，禁止工具把拼写错误的未声明信号悄悄推断为 1 位 `wire`；文件末尾写 `` `default_nettype wire `` 恢复，避免影响工程中其他第三方文件。

```verilog
`default_nettype none

module guard_demo (
    input  wire       clk,
    input  wire [7:0] din,
    output reg  [7:0] dout
);
    always @(posedge clk) begin
        dout <= din;
`ifndef SYNTHESIS
        if (din === 8'hFF) begin
            $display("[%0t] Debug: din reached 0xFF", $time);
        end
`endif
    end
endmodule

`default_nettype wire
```

---

### 5. 不可综合语法与基础仿真

#### 5.1 可综合子集与不可综合语法清单

并非所有合法的 Verilog 语法都能映射成物理电路。明确“可综合 RTL”与“仅仿真语法”的边界，是避免设计在综合阶段大面积返工的前提：

| 语法                                                      | 不可综合原因或风险                                                                                    | 可综合替代方案                                       |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `initial` 块                                            | ASIC 硬件不存在通用的“上电瞬间执行一段代码”机制（部分 FPGA 虽支持 BRAM/寄存器初值，但不具可移植性） | 显式同步复位或异步复位电路                           |
| `#delay` 延时                                           | 真实门级和走线延迟由工艺与布局布线决定，综合器直接忽略                                                | 计数器定时或流水线寄存打拍                           |
| `real` / `realtime`                                   | IEEE 浮点数无直接标准门级映射                                                                         | 定点数向量或专用浮点运算 IP                          |
| `===` / `!==`                                         | 四态全等依赖真实电路中不存在的仿真态 `x`/`z`                                                      | 普通逻辑相等 `==` / `!=`                         |
| `casex`                                                 | 将未知态 `x` 视作通配符，造成前后仿严重不一致                                                       | `case` / `casez`（或在 SV 中用 `case inside`） |
| 动态边界 `for`、`while`、`forever`、`repeat`      | 硬件资源规模必须在编译期完全固定                                                                      | 静态常量边界 `for` 或状态机分拍迭代                |
| 非常量除法 `/` 与取模 `%`                             | 虽部分工具可综合，但面积与关键路径延迟极其庞大                                                        | 2 的幂次用移位/掩码；通用除法用多周期迭代除法器      |
| `$display`、`$finish`、`$readmemh`（非 ROM 初始化） | 纯仿真宿主环境交互任务                                                                                | 用 `` `ifndef SYNTHESIS `` 隔离                      |

#### 5.2 Testbench 基础结构与激励驱动

**测试平台（Testbench）**是一个**没有端口的顶层模块**，负责：例化被测设计（DUT，Design Under Test）→ 产生时钟与复位 → 施加激励输入 → 自动校验输出并在结束时调用 `$finish`。

- **输入用 `reg`，输出用 `wire`**：在 Testbench 中，连到 DUT `input` 的信号要在 `initial`/`always` 里驱动，因此声明为 `reg`；连到 DUT `output` 的信号由 DUT 驱动，因此声明为 `wire`。
- **时钟与激励节拍避坑**：激励尽量在时钟下降沿（`@(negedge clk)`）或时钟上升沿后极小偏移更新，避免与 DUT 在 `posedge clk` 采样发生零时刻竞争冒险。

#### 5.3 常用系统任务

| 系统任务                                                                                                                                        | 作用与核心区别                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `$display(...)`                                                                                                                               | 立即按格式化字符串打印并自动换行（类似 C 的 `printf`）                                                   |
| `$write(...)`                        | 与 `$display` 相同但不自动换行                                                                      |                                                                                                            |
| `$strobe(...)`                                                                                                                                | 在**当前仿真时间步的最末尾**（所有非阻塞 `<=` 更新完成后）打印，适合查看时序寄存器更新后的真实新值 |
| `$monitor(...)`                                                                                                                               | 注册持续监听，只要参数列表里任意信号变化就自动打印（全局同时仅生效最后一次调用）                           |
| `$readmemh` / `$readmemb`                                                                                                                   | 从十六进制/二进制文本文件批量加载数据到存储器数组                                                          |
| `$dumpfile` / `$dumpvars`                                                                                                                   | 导出 VCD 波形文件，供 GTKWave 等工具查看波形                                                               |
| `$time` / `$finish` / `$stop`                                      | 获取当前仿真时间；`$finish` 退出仿真，`$stop` 暂停进入交互调试 |                                                                                                            |

```verilog
`timescale 1ns / 1ps

module tb_adder4;
    reg  [3:0] a;
    reg  [3:0] b;
    reg        cin;
    wire [3:0] sum;
    wire       cout;

    // 复用第 1 章的 adder4（独立仿真时一并编译）
    adder4 u_dut (
        .a    (a),
        .b    (b),
        .cin  (cin),
        .sum  (sum),
        .cout (cout)
    );

    // 封装一次带自检的测试任务
    task check_add;
        input [3:0] ta;
        input [3:0] tb;
        input       tcin;
        reg   [4:0] expected;
        begin
            a   = ta;
            b   = tb;
            cin = tcin;
            #10; // 等待组合逻辑稳定
            expected = ta + tb + tcin;
            if ({cout, sum} !== expected) begin
                $display("[FAIL] %0d + %0d + %0d: got %0d, exp %0d",
                         ta, tb, tcin, {cout, sum}, expected);
            end else begin
                $display("[PASS] %0d + %0d + %0d = %0d", ta, tb, tcin, {cout, sum});
            end
        end
    endtask

    initial begin
        $dumpfile("tb_adder4.vcd");
        $dumpvars(0, tb_adder4);

        check_add(4'd3,  4'd5,  1'b0);
        check_add(4'd15, 4'd1,  1'b0);
        check_add(4'd15, 4'd15, 1'b1);
        $finish;
    end
endmodule
```

#### 5.4 常见 RTL 仿真与综合排错速查

| 问题现象                 | 典型根因                                                                   | 排查方向                                                   |
| ------------------------ | -------------------------------------------------------------------------- | ---------------------------------------------------------- |
| 综合或 Lint 报意外 Latch | `always @(*)` 中 `if`/`case` 存在漏赋值路径                          | 块首为全部输出赋安全默认值，补齐 `else` / `default`    |
| 多重驱动（Multi-driver） | 同一信号在两个 `always` 块赋值，或被 `assign` 与 `always` 同时驱动   | 将该信号的所有驱动归拢到单个块内                           |
| 前后仿不一致             | 误用 `casex`、时序块混用 `=` 与 `<=`、手动写敏感列表漏信号           | 禁用 `casex`、严格用 `always @(*)` 并区分 `=`/`<=` |
| 波形全 `x` 或分支异常  | 忘记复位、对未初始化寄存器运算、用 `==` 比较含 `x` 信号导致走 `else` | 沿波形反查首个出现 `x` 的源头寄存器与复位释放时序        |
| 面积或资源暴增           | 对大 `mem` 数组写复位循环、非常量除法 `/`、未满足 BRAM 同步读模板      | 移除存储器数组复位，改用标准同步读模板                     |

---

## 第二部分：SystemVerilog语法

SystemVerilog（IEEE 1800）是 Verilog 的超集，同时沿着两个方向做了大幅演进：一方面用更安全、更简洁的强类型与过程块语法升级了**可综合 RTL 设计**；另一方面引入面向对象、并发同步、约束随机化、覆盖率与断言，构建起现代芯片**功能验证**的工业标准体系。

### 6. SV数据类型与自定义类型

#### 6.1 `logic`、二态类型与自适应填充

SystemVerilog 解决了传统 Verilog 中 `wire` 与 `reg` 概念混淆的痛点，并引入贴近 C/C++ 的二态整型以提升仿真速度：

| 类型                                            | 状态数              | 默认符号与位宽             | 核心用途与注意点                                                                                                  |
| ----------------------------------------------- | ------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `logic`                                       | 四态（`0/1/x/z`） | 无符号，可指定位宽         | **可综合 RTL 默认首选**：同时替代 `reg` 和单驱动 `wire`；**自动禁止多重驱动**，编译期立刻暴露误连 |
| `wire`                                        | 四态                | 无符号                     | 仅在确实需要多驱动（如芯片顶层 `inout` 三态总线）时使用                                                         |
| `bit`                                         | 二态（`0/1`）     | 无符号，可指定位宽         | 仿真更快、内存更小；但会把未知态 `x` 静默转成 `0`，**RTL 数据通路慎用**                                 |
| `byte` / `shortint` / `int` / `longint` | 二态                | 有符号 8 / 16 / 32 / 64 位 | 常用于 `for` 循环计数、参数计算以及验证代码中的软件变量（可加 `unsigned`）                                    |

**自适应填充字面量**：SV 新增 `'0`、`'1`、`'x`、`'z`（不带位宽前缀，注意与 Verilog 的 `1'b0` 区别），编译器会**自动按左侧目标位宽填满每一位**，再也不必手写 `{WIDTH{1'b0}}` 或担心位宽修改时漏改常量宽度。

```systemverilog
module sv_types_demo #(
    parameter int WIDTH = 16
) (
    input  logic             clk,
    input  logic             rst_n,
    input  logic [WIDTH-1:0] din,
    output logic [WIDTH-1:0] dout
);
    // logic 既可用在 assign 中，也可用在 always_ff 中
    logic [WIDTH-1:0] inv_din;
    assign inv_din = ~din;

    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            dout <= '0; // 自动按 WIDTH 位宽填满 0
        end else begin
            dout <= inv_din;
        end
    end
endmodule
```

#### 6.2 枚举类型（`enum`）

在传统 Verilog 中，状态机状态靠一堆 `localparam` 整数表示，波形工具只能看到 `0`、`1`、`2`，而且把非法整数赋给状态变量编译器也不会拦住。SV 的 **`enum`（枚举）** 彻底解决了这两个问题：

- **波形可读性**：仿真波形直接显示枚举名（如 `S_IDLE`、`S_RUN`），大幅提升调试效率。
- **强类型检查**：必须显式指定底层位宽与类型（如 `typedef enum logic [1:0] { ... } state_t;`）；不能将普通整数直接赋给枚举变量，需通过静态强转 `state_t'(val)`。
- **内建遍历方法**：仿真中常用 `.first()`、`.last()`、`.next()`、`.prev()`、`.num()` 以及 `.name()`（返回枚举名字符串，方便打印日志）。

```systemverilog
module enum_fsm_demo (
    input  logic clk,
    input  logic rst_n,
    input  logic start,
    output logic active
);
    typedef enum logic [1:0] {
        S_IDLE = 2'd0,
        S_WORK = 2'd1,
        S_DONE = 2'd2
    } state_t;

    state_t cur_st, nxt_st;

    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) cur_st <= S_IDLE;
        else        cur_st <= nxt_st;
    end

    always_comb begin
        nxt_st = cur_st;
        unique case (cur_st)
            S_IDLE: if (start) nxt_st = S_WORK;
            S_WORK:            nxt_st = S_DONE;
            S_DONE:            nxt_st = S_IDLE;
            default:           nxt_st = S_IDLE;
        endcase
        active = (cur_st == S_WORK);
    end
endmodule
```

#### 6.3 结构体（`struct`）与联合体（`union`）

SV 结构体把语义相关的成组信号打包成一个复合类型，极大减少流水线级间寄存器与模块端口的“信号爆炸”：

- **`struct packed`（合并结构体，可综合首选）**：所有成员按声明顺序紧密拼接成一段**连续的位向量**（首成员在高位，末成员在低位），所有成员必须是定宽四态/二态整型或嵌套的 `packed` 类型。它可以直接做端口、整体比较、切片、移位和 `assign`/`always_ff` 整体打拍。
- **`struct`（默认非合并 Unpacked 结构体）**：成员之间不保证连续位布局，可以包含 `string`、动态数组等任意类型，多用于验证代码。
- **结构体赋值模式 `'{...}`**：既可按位置初始化（`'{1'b1, 32'h0, 32'h13}`），也支持**按字段名初始化**（`'{valid: 1'b1, default: '0}`），清晰且抗字段增删。
- **`union packed`（合并联合体）**：所有成员共享同一段连续比特位（要求各成员总位宽一致），非常适合用不同指令格式（如 RISC-V 的 R/I/S 型）解析同一条 32 位机器码。

```systemverilog
module struct_pipe_demo (
    input  logic        clk,
    input  logic        rst_n,
    input  logic        in_valid,
    input  logic [31:0] in_pc,
    input  logic [31:0] in_inst,
    output logic        out_valid,
    output logic [31:0] out_pc,
    output logic [31:0] out_inst
);
    typedef struct packed {
        logic        valid;
        logic [31:0] pc;
        logic [31:0] inst;
    } fetch_pkt_t;

    fetch_pkt_t s1_pkt, s2_pkt;

    // 打包组合信号（按字段名赋值）
    always_comb begin
        s1_pkt = '{valid: in_valid, pc: in_pc, inst: in_inst};
    end

    // 整包打一拍，无需逐字段写复位和赋值
    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) s2_pkt <= '0;
        else        s2_pkt <= s1_pkt;
    end

    assign out_valid = s2_pkt.valid;
    assign out_pc    = s2_pkt.pc;
    assign out_inst  = s2_pkt.inst;
endmodule
```

#### 6.4 数组分类：Packed/Unpacked 与验证动态数组

读懂 SystemVerilog 数组声明只需抓住一条分界线——**变量名的左右两侧**：

- **名称左侧（Packed 合并维度）**：硬件上的连续位向量布局，支持整体算术/位运算、整体赋值和直接作为端口。例如 `logic [3:0][7:0] word;` 共 32 位，`word[0]` 是最低字节 `word[7:0]`。
- **名称右侧（Unpacked 非合并维度）**：对应存储器阵列或实例数组，支持 `'{...}` 数组字面量赋值与 `foreach (arr[i])` 遍历。

在 **验证环境（不可综合）** 中，SV 还提供了三类类似 C++ STL 的动态容器数组：

| 数组类型      | 声明语法            | 底层特征与类比                                               | 常用内建操作                                                   |
| ------------- | ------------------- | ------------------------------------------------------------ | -------------------------------------------------------------- |
| 定长数组      | `int a[4];`       | 编译期固定大小（可综合）                                     | `$size(a)`、`foreach`                                      |
| 动态数组      | `int d[];`        | 运行期动态 `new[n]` 分配连续内存（类比动态大小数组）       | `d = new[8]`、`d.size()`、`d.delete()`                   |
| 队列（Queue） | `int q[$];`       | 头尾高效增删的变长序列（类比 `std::deque`）                | `push_back`、`pop_front`、`insert`、`delete`、`size` |
| 关联数组      | `int aa[string];` | 稀疏哈希/树映射表（类比 `std::map`，适合超大地址空间建模） | `exists(k)`、`delete(k)`、`first`/`next`、`num()`    |

```systemverilog
// 1. 可综合 Packed / Unpacked 数组对比
module array_dims_demo (
    input  logic [3:0][7:0] word_bytes, // Packed：32 位连续向量，按 4 个字节索引
    input  logic [1:0]      sel,
    output logic [7:0]      byte_out
);
    // Unpacked：4 个 8 位元素
    logic [7:0] table_u [0:3] = '{8'h10, 8'h20, 8'h30, 8'h40};
    assign byte_out = word_bytes[sel] ^ table_u[sel];
endmodule
```

```systemverilog
// 2. 验证用动态数组、队列与关联数组
module sv_containers_tb;
    initial begin
        int dyn[];
        int q[$];
        int mem_model[int]; // 以 32 位地址为键的稀疏存储器模型

        dyn = new[3];
        dyn = '{10, 20, 30};

        q.push_back(100);
        q.push_back(200);
        q.push_front(50);

        mem_model[32'h8000_0000] = 32'hDEAD_BEEF;

        $display("dyn.size=%0d, q.pop_front=%0d, exists=%0b",
                 dyn.size(), q.pop_front(), mem_model.exists(32'h8000_0000));
        $finish;
    end
endmodule
```

---

### 7. SV过程块、分支增强与模块组织

#### 7.1 专用过程块：`always_comb`、`always_ff`、`always_latch`

传统 Verilog 所有逻辑都挤在通用 `always` 里，工具很难判断设计者到底想写组合逻辑、触发器还是锁存器。SystemVerilog 把三类硬件意图显式拆开，让仿真器、Lint 与综合器都能提前做严格检查：

| 过程块                           | 设计意图       | 相比传统 `always` 的核心增强                                                                                                                                          |
| -------------------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `always_comb`                  | 纯组合逻辑     | 1. 在 `t=0` 时刻自动执行一次初始化；2. 自动把**块内调用的函数中读取的信号**也纳入敏感列表；3. 禁止其他块再驱动同一变量；漏分支推断出 Latch 时综合/Lint 立刻告警 |
| `always_ff @(posedge clk ...)` | 边沿触发寄存器 | 强制要求敏感列表为边沿事件；禁止块内出现延时；检查多重驱动                                                                                                              |
| `always_latch`                 | 显式锁存器     | 明确告知工具“此处有意设计锁存器”（如时钟门控单元），未出现锁存行为反而告警                                                                                            |

#### 7.2 分支修饰与集合匹配：`unique`/`priority` 与 `case ... inside`

- **`unique case` / `unique if`**：向综合器和仿真器声明各分支**互斥且已全覆盖**（综合器可放心生成并行无优先级 MUX）。与老旧不安全的综合注释 `// synopsys full_case parallel_case` 不同，`unique` 会在**仿真期实时检查**——如果同时命中多个分支或全部未命中，仿真器直接报错警告，避免前后仿不一致。
- **`priority case` / `priority if`**：允许分支重叠（按书写顺序取首个匹配），但要求至少命中一个分支（否则仿真报错）。
- **`case (expr) inside`**：现代 SV 替代 `casez` 的最佳实践！
  1. 只把分支标签里的 `?` 当作无关通配符，**绝不把待测表达式 `expr` 里的 `x`/`z` 当通配符**（彻底杜绝 `casex`/`casez` 误吞未知态的风险）。
  2. 原生支持离散集合与闭区间 `[lo:hi]` 匹配，代码极其简洁。

```systemverilog
module sv_case_inside_demo (
    input  logic [7:0] code,
    output logic [1:0] category
);
    always_comb begin
        unique case (code) inside
            [8'h00 : 8'h3F]: category = 2'd0; // 区间匹配
            8'b01??_????:    category = 2'd1; // 通配符匹配（仅右侧 '?' 生效）
            8'h80, 8'h81:    category = 2'd2; // 枚举多个值
            default:         category = 2'd3;
        endcase
    end
endmodule
```

#### 7.3 包（`package`）与端口连接简写

- **包（`package`）**：传统 Verilog 用 `` `include `` 共享常量和宏，本质是暴力文本粘贴，极易引发重复定义和编译顺序依赖。SV 的 `package` 提供独立的命名空间，用来集中存放跨模块共享的 `localparam`、`typedef`（枚举、结构体）和纯函数，通过 `import my_pkg::*;` 或显式限定 `my_pkg::pkt_t` 引入，干净、模块化且完全可综合。
- **端口连接简写**：例化端口众多的子模块时，SV 提供两种省力且安全的简写：
  - `.port`：当子模块端口名与外部同名同宽信号一致时，`.clk(clk)` 可简写为 `.clk`。
  - `.*`：自动按名称连接 **其余所有** 同名信号（要求位宽匹配，显式写出的端口优先级更高）。

```systemverilog
package bus_pkg;
    localparam int DATA_W = 32;
    typedef struct packed {
        logic              valid;
        logic [DATA_W-1:0] data;
    } bus_word_t;
endpackage

module bus_reg (
    input  logic               clk,
    input  logic               rst_n,
    input  bus_pkg::bus_word_t din,
    output bus_pkg::bus_word_t dout
);
    always_ff @(posedge clk or negedge rst_n) begin
        if (!rst_n) dout <= '0;
        else        dout <= din;
    end
endmodule

module bus_top
    import bus_pkg::*; // 在模块端口列表前导入包，使端口也能直接使用包内类型
(
    input  logic      clk,
    input  logic      rst_n,
    input  bus_word_t din,
    output bus_word_t dout
);
    // .* 自动连接全部同名端口（clk、rst_n、din、dout）
    bus_reg u_reg (.*);
endmodule
```

#### 7.4 接口（`interface`）与 `modport`

当两个模块通过 AXI、APB、Valid-Ready 等多信号总线互联时，逐个声明十几根端口线既繁琐又容易接反方向。**`interface`** 把整组总线信号封装成一个可复用的连接体：

- **`modport` 规定端口方向**：接口内部的信号本身没有方向，在可综合 RTL 中必须通过 `modport` 为主设备（Master/Producer）和从设备（Slave/Consumer）分别声明 `input`/`output` 方向。
- **优势**：增删总线字段只需修改 `interface` 定义一处，无需层层修改中间模块的全部端口列表；同时 `interface` 还能直接内置协议检查断言（SVA），实现“信号到哪、检查跟到哪”。

```systemverilog
interface valid_ready_if #(parameter int W = 32) (input logic clk, input logic rst_n);
    logic         valid;
    logic         ready;
    logic [W-1:0] data;

    // 为发送端与接收端分别限定端口方向
    modport producer (
        input  clk, rst_n, ready,
        output valid, data
    );
    modport consumer (
        input  clk, rst_n, valid, data,
        output ready
    );
endinterface

module vr_consumer #(parameter int W = 32) (
    valid_ready_if.consumer bus,
    output logic [W-1:0]    last_data
);
    assign bus.ready = 1'b1;

    always_ff @(posedge bus.clk or negedge bus.rst_n) begin
        if (!bus.rst_n) begin
            last_data <= '0;
        end else if (bus.valid && bus.ready) begin
            last_data <= bus.data;
        end
    end
endmodule
```

---

### 8. SV面向对象编程

从本章开始进入 SystemVerilog 的**验证与建模特性**（不可综合，仅用于 Testbench 与 UVM 验证平台）。具备 C++ 面向对象基础后，SV 的类机制非常容易上手，重点在于把握它与 C++ 的几处关键差异。

#### 8.1 类（`class`）、对象与句柄

- **硬件 `module` vs 验证 `class`**：`module` 在编译展开阶段静态创建，整个仿真期间固定存在；`class` 是运行期通过 `new()` 动态在堆上创建的对象，适合表达源源不断产生和消亡的数据包（Transaction）、激励生成器（Generator）、驱动器（Driver）和记分板（Scoreboard）。
- **句柄（Handle）语义与垃圾回收**：SV 中声明 `Packet p;` 得到的不是对象本体，而是类似指针的**对象句柄**（默认值为 `null`），调用 `p = new();` 后才分配对象。SV **内置自动垃圾回收（GC）**，当没有任何句柄指向该对象时自动回收内存，无需手写 `delete`。
- **赋值、浅拷贝与深拷贝**：
  - `p2 = p1;`：**句柄赋值**，两者指向**同一个对象**。
  - `p2 = new p1;`：**浅拷贝**，创建新对象并复制所有直接成员（但内嵌子对象成员仍共享句柄）。
  - 自定义 `copy()` 方法：**深拷贝**，递归复制内嵌子对象，确保彻底独立。
- **封装与静态成员**：支持 `local`（相当于 C++ `private`）、`protected`（类内与子类可见，默认全部成员为公有），以及 `static` 类共享属性/方法和 `this` 句柄。

```systemverilog
class Packet;
    local int id_;
    bit [31:0] addr;
    bit [31:0] data;
    static int total_cnt = 0;

    function new(bit [31:0] init_addr = 32'h0, bit [31:0] init_data = 32'h0);
        this.addr = init_addr;
        this.data = init_data;
        this.id_  = ++total_cnt;
    endfunction

    function int get_id();
        return id_;
    endfunction

    function Packet clone();
        Packet cp = new(this.addr, this.data);
        return cp;
    endfunction

    function void display(string tag = "");
        $display("[%s] Packet#%0d addr=0x%08h data=0x%08h", tag, id_, addr, data);
    endfunction
endclass

module sv_class_tb;
    initial begin
        automatic Packet p1 = new(32'h1000, 32'hABCD);
        automatic Packet p2 = p1.clone(); // 深拷贝生成独立对象
        p2.data = 32'h1234;

        p1.display("P1");
        p2.display("P2");
        $display("累计创建对象数: %0d", Packet::total_cnt);
        $finish;
    end
endmodule
```

#### 8.2 继承、多态与虚方法

SV 采用**单继承**模型（`class Derived extends Base;`），完整支持基于 `virtual` 方法的运行期多态：

- **`super` 关键字**：子类中通过 `super.new(...)` 调用父类构造函数（若父类 `new` 需要参数，必须在子类 `new` 第一行显式调用），通过 `super.method()` 复用父类被重写的方法。
- **虚方法（`virtual function` / `virtual task`）**：与 C++ 一样，不加 `virtual` 时通过基类句柄调用方法会按静态类型绑定到基类版本；加上 `virtual` 后根据运行期实际对象类型动态派发到子类实现。
- **向下转型 `$cast(derived_h, base_h)`**：将基类句柄安全转换为子类句柄，运行期检查真实类型是否匹配，返回 `1` 表示成功、`0` 表示失败。
- **抽象类与纯虚方法**：用 `virtual class Base;` 定义抽象类（不可直接 `new()`），用 `pure virtual function ...;` 强制所有具体子类必须实现该接口。

```systemverilog
virtual class BaseTxn;
    bit [31:0] addr;
    function new(bit [31:0] a);
        addr = a;
    endfunction
    pure virtual function string describe();
endclass

class ReadTxn extends BaseTxn;
    function new(bit [31:0] a);
        super.new(a);
    endfunction
    virtual function string describe();
        return $sformatf("READ  @ 0x%08h", addr);
    endfunction
endclass

class WriteTxn extends BaseTxn;
    bit [31:0] wdata;
    function new(bit [31:0] a, bit [31:0] d);
        super.new(a);
        wdata = d;
    endfunction
    virtual function string describe();
        return $sformatf("WRITE @ 0x%08h <= 0x%08h", addr, wdata);
    endfunction
endclass

module sv_poly_tb;
    initial begin
        BaseTxn q[$]; // 基类句柄队列存放异构子类事务
        automatic ReadTxn  r = new(32'h0004);
        automatic WriteTxn w = new(32'h0008, 32'h55AA);
        q.push_back(r);
        q.push_back(w);

        foreach (q[i]) begin
            $display("%s", q[i].describe()); // 动态多态派发
        end
        $finish;
    end
endmodule
```

#### 8.3 参数化类

参数化类相当于 C++ 的类模板，支持**值参数**和**类型参数（`type T = int`）**。UVM 验证框架中的 `uvm_driver #(REQ)`、`uvm_sequencer #(REQ)` 以及标准库 `mailbox #(T)` 全部基于参数化类构建。

```systemverilog
class SimpleFifo #(type T = int, int MAX_DEPTH = 16);
    local T items_[$];

    function bit push(T val);
        if (items_.size() >= MAX_DEPTH) return 1'b0;
        items_.push_back(val);
        return 1'b1;
    endfunction

    function bit pop(output T val);
        if (items_.size() == 0) return 1'b0;
        val = items_.pop_front();
        return 1'b1;
    endfunction
endclass

module sv_param_class_tb;
    initial begin
        automatic SimpleFifo #(string, 4) msg_q = new();
        string out;
        void'(msg_q.push("REQ_0"));
        void'(msg_q.push("REQ_1"));
        while (msg_q.pop(out)) begin
            $display("pop: %s", out);
        end
        $finish;
    end
endmodule
```

---

### 9. SV并发进程、同步通信与时序控制

在验证平台中，驱动器（Driver）、监视器（Monitor）、参考模型和超时看门狗必须**同时并行运行**并安全交换事务数据。

#### 9.1 并发块：`fork ... join` / `join_any` / `join_none`

`fork` 把内部每条语句（或每个 `begin ... end` 块）启动为一个独立的并发子进程，结束关键字决定父进程何时继续向下执行：

| 结束关键字    | 父进程等待策略                           | 典型应用场景                                                                                              |
| ------------- | ---------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `join`      | 等待**全部**子进程结束才继续       | 同时跑完多个独立通道激励再统一汇总                                                                        |
| `join_any`  | 只要**任意一个**子进程结束就继续   | **超时保护（Timeout）**：业务任务与 `#TIMEOUT` 并行，先到者触发，随后 `disable fork` 杀掉另一个 |
| `join_none` | **完全不等待**，立即继续执行父进程 | 后台常驻启动 Monitor、Driver 守护进程                                                                     |

**经典高频坑——循环中 `fork ... join_none` 捕获循环变量**：
由于 `join_none` 在当前循环迭代期间并不立刻运行子进程，如果直接在 `for (int i = 0; i < 3; i++)` 中启动 `fork`，等子进程真正开始调度时循环早就跑完了，所有子进程读到的 `i` 全是 `3`！**正确解法**：在循环体开头声明 `automatic int idx = i;` 为每次迭代冻结一份独立副本。

```systemverilog
module sv_fork_tb;
    initial begin
        // 1. 循环内正确捕获迭代变量
        for (int i = 0; i < 3; i++) begin
            automatic int idx = i; // 每次迭代分配独立副本
            fork
                begin
                    #((idx + 1) * 5);
                    $display("[%0t] worker %0d done", $time, idx);
                end
            join_none
        end
        wait fork; // 等待上述所有后台子进程结束

        // 2. fork ... join_any + disable fork 实现超时保护
        fork
            begin : job
                #50;
                $display("[%0t] job finished", $time);
            end
            begin : timeout_guard
                #20;
                $display("[%0t] TIMEOUT!", $time);
            end
        join_any
        disable fork; // 终止未完成的另一条分支
        $finish;
    end
endmodule
```

#### 9.2 线程间同步与通信

| 机制             | 本质                 | 核心方法与典型用途                                                                                                                                                             |
| ---------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `event`        | 轻量级事件通知信号   | `-> ev;` 触发，`@ev`（边沿等待，易漏同拍触发）或 `wait(ev.triggered)`（电平检测，同时间步内安全）                                                                        |
| `semaphore`    | 计数信号量（钥匙池） | `new(n)`、`get(k)`（阻塞申请）、`try_get(k)`、`put(k)`（归还）；用于**共享总线/资源的互斥访问**                                                                  |
| `mailbox #(T)` | 线程安全 FIFO 邮箱   | `new(bound)`（0 表示无限容量）、`put(item)`、`get(item)`、`peek(item)`、`try_get`；用于 **Generator → Driver、Monitor → Scoreboard** 的生产者-消费者解耦通信 |

```systemverilog
module sv_ipc_tb;
    mailbox #(int) mbx = new(4); // 参数化有界邮箱，容量 4
    semaphore      bus_lock = new(1);

    initial begin
        fork
            // 生产者：连续投递 3 笔事务
            begin
                for (int i = 1; i <= 3; i++) begin
                    mbx.put(i * 10);
                    $display("[%0t] Producer put %0d", $time, i * 10);
                end
            end
            // 消费者：阻塞取出并借助信号量独占共享资源
            begin
                int val;
                repeat (3) begin
                    mbx.get(val);
                    bus_lock.get(1);
                    #5;
                    $display("[%0t] Consumer got %0d", $time, val);
                    bus_lock.put(1);
                end
            end
        join
        $finish;
    end
endmodule
```

#### 9.3 时钟块（`clocking`）与 `program`

在复杂 Testbench 中，如果测试代码与 DUT 都在 `posedge clk` 瞬间同时读写同一信号，仿真器调度先后不确定就会引发**竞争冒险（Race Condition）**。

- **`clocking cb @(posedge clk);`**：通常写在 `interface` 内部，统一声明采样偏移与驱动偏移：
  - `default input #1step output #0;`（常见默认约定）：`input` 在时钟沿之前的稳定区域（Preponed 区）采样 DUT 输出；`output` 在时钟沿之后的非阻塞/NBA 之后驱动 DUT 输入，从而彻底隔离竞争。
  - 在测试代码里使用 `@(vif.cb)` 等待时钟沿、用 `vif.cb.req <= 1'b1;` 同步驱动信号、读 `vif.cb.ack` 获取干净采样值。
- **`program` 块**：历史上用于在仿真调度表的 Reactive 区域运行测试代码以与 Active 区的 DUT 分离；现代 UVM 工程普遍已直接用 `module` + `clocking` 块替代 `program` 以避免不必要的调度复杂性。

```systemverilog
interface handshake_if (input logic clk);
    logic req;
    logic ack;

    clocking cb @(posedge clk);
        default input #1step output #1ns;
        output req;
        input  ack;
    endclocking
endinterface
```

---

### 10. SV随机化、功能覆盖率、断言与DPI-C

#### 10.1 受约束随机验证（CRV）

手工编写定向用例（Directed Test）只能测到工程师提前想到的边界场景，极易漏掉复杂并发组合 Bug。**受约束随机验证（Constrained-Random Verification）** 让求解器在合法协议约束下自动生成成千上万组随机激励，大幅提升缺陷检出率：

- **`rand` 与 `randc`**：`rand` 每次调用 `obj.randomize()` 独立随机抽取；`randc` 表示循环随机，在把所有合法取值各遍历一遍之前不会重复（类似不放回抽牌）。
- **`constraint` 约束块**：声明必须同时满足的布尔关系，常用语法：
  - 范围集合：`addr inside {[32'h0000:32'h0FFF], 32'h2000};`
  - 权重分布：`burst_len dist {1 := 50, [2:4] := 30, 8 := 20};`（`:=` 每项同权，`:/` 区间均分权重）
  - 条件蕴含：`is_write -> (wstrb != 4'b0);`
  - `solve a before b;`：控制随机变量的联合概率分布顺序，不影响解空间。
- **内联约束与钩子**：调用 `pkt.randomize() with { addr < 32'h100; }` 可在不改类定义的前提下临时追加约束；务必检查 `randomize()` 返回值（返回 `0` 表示约束冲突无解）。`pre_randomize()` 和 `post_randomize()` 会在随机化前后自动回调（例如在 `post_randomize` 中计算 CRC 校验码）。

```systemverilog
class BusReq;
    rand  bit        is_write;
    rand  bit [15:0] addr;
    randc bit [1:0]  burst_len; // 循环遍历 0..3 不重复
    bit       [7:0]  checksum;

    constraint c_valid {
        addr[1:0] == 2'b00;                   // 4 字节对齐
        addr inside {[16'h0000 : 16'h0FFF]};  // 合法地址区间
        is_write dist {0 := 60, 1 := 40};     // 读写比例 6:4
        (burst_len == 2'd3) -> (addr <= 16'h0FF0);
    }

    function void post_randomize();
        checksum = addr[15:8] ^ addr[7:0] ^ {6'd0, burst_len};
    endfunction
endclass
```

#### 10.2 功能覆盖率（Functional Coverage）

随机测试跑了一万拍，怎么知道“该测的功能点是否真的全测到了”？答案是**功能覆盖率**——它从设计规格（Spec）出发，显式统计状态、指令、边界值及其交叉组合被命中了多少百分比：

- **`covergroup`**：覆盖率收集容器，可按事件自动触发采样（`@(posedge clk)`），也可在事务完成时手动调用 `cg.sample()`。
- **`coverpoint` 与 `bins`**：监控单个变量或表达式，把取值划分为若干关注仓（`bins`）；可用 `ignore_bins` 忽略无关值，用 `illegal_bins` 标记绝不该出现的非法状态。
- **`cross`**：对两个或多个 `coverpoint` 做笛卡尔积交叉覆盖（例如“写操作 × 4 种突发长度”的所有组合）。

```systemverilog
class BusCoverage;
    bit       is_write;
    bit [1:0] burst_len;

    covergroup cg_bus;
        cp_rw: coverpoint is_write {
            bins rd = {1'b0};
            bins wr = {1'b1};
        }
        cp_len: coverpoint burst_len {
            bins single = {2'd0};
            bins multi  = {[2'd1 : 2'd3]};
        }
        // 交叉覆盖：确保读/写分别覆盖 single 和 multi 突发
        cx_rw_len: cross cp_rw, cp_len;
    endgroup

    function new();
        cg_bus = new();
    endfunction

    function void sample_txn(bit wr, bit [1:0] len);
        is_write  = wr;
        burst_len = len;
        cg_bus.sample();
    endfunction
endclass
```

#### 10.3 SystemVerilog 断言（SVA）

断言用于把接口协议和内部设计不变式直接写成可执行的检查规则，一旦违例就在故障发生的**第一拍**原地报警，极大缩短波形排查时间：

- **立即断言（Immediate Assertion）**：写在过程块内，像 `if` 一样在执行到该行时立刻检查组合条件（如 `assert (cnt <= MAX) else $error("overflow");`）。
- **并发断言（Concurrent Assertion）**：基于时钟周期跨多拍持续监视时序协议，由 `sequence`（时序序列）和 `property`（属性）组成。
- **核心时序算子**：
  - `|->`（**交叠蕴含**）：先行条件成立的**同一拍**，后续条件必须成立。
  - `|=>`（**非交叠蕴含**）：先行条件成立的**下一拍**，后续条件必须成立（等价于 `|-> ##1`）。
  - `##n` / `##[m:n]`：延迟精确 `n` 拍，或延迟 `m` 到 `n` 拍内任意一拍。
  - 边沿与历史函数：`$rose(sig)`（上升沿）、`$fell(sig)`（下降沿）、`$stable(sig)`（与上一拍相同）、`$past(sig, n)`（`n` 拍前的值）、`$onehot0(vec)`（最多一位为 1）。
  - `disable iff (!rst_n)`：复位期间屏蔽断言检查，防止复位态误报。

```systemverilog
module req_ack_checker (
    input logic        clk,
    input logic        rst_n,
    input logic        req,
    input logic        ack,
    input logic [31:0] req_data
);
    // 协议 1：req 拉高后，必须在 1~4 拍内收到 ack
    property p_req_to_ack;
        @(posedge clk) disable iff (!rst_n)
        $rose(req) |-> ##[1:4] ack;
    endproperty
    a_req_to_ack: assert property (p_req_to_ack)
        else $error("[%0t] Protocol violation: req without ack in 1..4 cycles", $time);

    // 协议 2：握手未完成前（req=1 且 ack=0），下一拍 req 与 req_data 必须保持稳定
    property p_req_hold;
        @(posedge clk) disable iff (!rst_n)
        (req && !ack) |=> (req && $stable(req_data));
    endproperty
    a_req_hold: assert property (p_req_hold)
        else $error("[%0t] Protocol violation: req/data changed before ack", $time);
endmodule
```

#### 10.4 DPI-C 跨语言接口

**DPI-C（Direct Programming Interface）** 允许 SystemVerilog 与 C/C++ 代码直接互相调用函数，无需编写繁琐的旧式 VPI/PLI 胶水代码。在 CPU 核与加速器验证中（例如让 RTL 仿真逐条指令与 C/C++ 参考模型 Spike/NEMU 做差分比对 DiffTest），DPI-C 是最核心的桥梁。

- **`import "DPI-C"`**：在 SV 侧声明并直接调用 C/C++ 实现的函数（C++ 侧需加 `extern "C"` 避免符号名修饰）。
- **`export "DPI-C"`**：把 SV 中的函数/任务暴露给 C 侧反向调用。
- **常用类型映射**：SV 的 `byte` / `int` / `longint` / `string` / `chandle` 直接对应 C 的 `char` / `int` / `long long` / `const char *` / `void *`；四态向量（`logic [31:0]`）对应 `<svdpi.h>` 中的 `svLogicVecVal`。

```systemverilog
// SystemVerilog 侧：导入并调用 C 参考模型函数
module dpi_difftest_tb;
    import "DPI-C" function int c_ref_add(input int a, input int b);

    initial begin
        automatic int got     = 17 + 25;
        automatic int ref_val = c_ref_add(17, 25);
        if (got != ref_val) begin
            $fatal(1, "DiffTest mismatch: rtl=%0d ref=%0d", got, ref_val);
        end
        $display("DiffTest PASS: %0d == %0d", got, ref_val);
        $finish;
    end
endmodule
```

```c
// C/C++ 侧参考模型实现（C++ 文件中请加上 extern "C"）
int c_ref_add(int a, int b) {
    return a + b;
}
```

---

## 附录A：常用组合逻辑模块

> 附录A与附录B收录工程开发中高频手写、可参数化复用的Verilog-2001可综合模块。日常RTL设计中，基础加减法（`+`/`-`）、数值比较（`>`/`==`/`<`）、常规移位（`<<`/`>>`/`>>>`）与奇偶校验（`^data`）应直接采用行为级运算符交由综合器自动映射；基础4选1 MUX、简单译码/优先编码、D触发器、三段式FSM与同步双口RAM模板见正文第2~4章。

### A.1 参数化MUX与独热MUX

**基本原理**

- **参数化N选1多路选择器** 将 $N$ 路位宽为 $W$ 的输入拍平拼接为单条总线，按 $S$ 位选择信号 `sel` 索引对应数据片段。循环遍历并在块首赋安全默认值，即使 $N < 2^S$ 也不会发生越界或综合出锁存器。
- **独热码多路选择器（One-Hot MUX）** 使用至多1位为`1`的独热选择信号 `sel_oh` 对各路数据按位与后再按位或（AND-OR树）。相比级联选择链，各路延迟均衡，且 `sel_oh` 全`0`时自然输出全`0`，在处理器与总线互联中应用广泛。

**Verilog实现**

```verilog
module param_mux #(
    parameter WIDTH = 8,
    parameter N     = 4,
    parameter SEL_W = 2
) (
    input  wire [N*WIDTH-1:0] din_flat,
    input  wire [SEL_W-1:0]   sel,
    output reg  [WIDTH-1:0]   dout
);
    integer i;

    always @(*) begin
        dout = {WIDTH{1'b0}};
        for (i = 0; i < N; i = i + 1) begin
            if (sel == i[SEL_W-1:0]) begin
                dout = din_flat[i*WIDTH +: WIDTH];
            end
        end
    end
endmodule

module onehot_mux #(
    parameter WIDTH = 8,
    parameter N     = 4
) (
    input  wire [N*WIDTH-1:0] din_flat,
    input  wire [N-1:0]       sel_oh,
    output reg  [WIDTH-1:0]   dout
);
    integer i;

    always @(*) begin
        dout = {WIDTH{1'b0}};
        for (i = 0; i < N; i = i + 1) begin
            dout = dout | ({WIDTH{sel_oh[i]}} & din_flat[i*WIDTH +: WIDTH]);
        end
    end
endmodule
```

### A.2 参数化DEMUX与独热DEMUX（数据分配器）

**基本原理**

**数据分配器（解复用器，Demultiplexer / DEMUX）** 执行多路选择器的逆操作，将1路位宽为 $W$ 的输入数据按选择信号路由至 $N$ 路输出中的指定通道，未选通通道输出全`0`（常用于多Bank写数据分发与流式通道路由）：

- **参数化1对N数据分配器** 根据使能 `en` 与 $S$ 位选择信号 `sel` 将输入 `din` 路由到对应输出位片。块首对输出向量整体清零，使 `en` 无效或 $N < 2^S$ 时越界选择均安全输出全`0`，避免综合出锁存器。
- **独热码数据分配器（One-Hot DEMUX）** 直接使用独热选择信号 `sel_oh` 对每路输出做单级按位与门控，省去二进制译码器延迟；`sel_oh` 全`0`时自然关断全部通道，若允许多个选通位同时为`1`还可扩展为多播分发。

**Verilog实现**

```verilog
module param_demux #(
    parameter WIDTH = 8,
    parameter N     = 4,
    parameter SEL_W = 2
) (
    input  wire               en,
    input  wire [WIDTH-1:0]   din,
    input  wire [SEL_W-1:0]   sel,
    output reg  [N*WIDTH-1:0] dout_flat
);
    integer i;

    always @(*) begin
        dout_flat = {(N*WIDTH){1'b0}};
        if (en) begin
            for (i = 0; i < N; i = i + 1) begin
                if (sel == i[SEL_W-1:0]) begin
                    dout_flat[i*WIDTH +: WIDTH] = din;
                end
            end
        end
    end
endmodule

module onehot_demux #(
    parameter WIDTH = 8,
    parameter N     = 4
) (
    input  wire [WIDTH-1:0]   din,
    input  wire [N-1:0]       sel_oh,
    output wire [N*WIDTH-1:0] dout_flat
);
    genvar i;
    generate
        for (i = 0; i < N; i = i + 1) begin : gen_ch
            assign dout_flat[i*WIDTH +: WIDTH] = {WIDTH{sel_oh[i]}} & din;
        end
    endgenerate
endmodule
```

### A.3 二进制与独热码互转

**基本原理**

- **二进制转独热码（译码器）** 在使能 `en` 有效时将 `1` 左移 `bin` 位，输出仅有第 `bin` 位为`1`的独热向量，常用于片选与写使能译码。
- **独热码转二进制（编码器）** 假设输入 `oh` 至多1位有效，将每个有效位的下标直接按位或聚合，即可综合为无优先级链的并行或门树；同时输出 `valid = |oh` 以区分全`0`输入与第0位有效。

**Verilog实现**

```verilog
module bin2onehot #(
    parameter BIN_W = 3,
    parameter OH_W  = 8
) (
    input  wire             en,
    input  wire [BIN_W-1:0] bin,
    output wire [OH_W-1:0]  oh
);
    assign oh = en ? ({{(OH_W-1){1'b0}}, 1'b1} << bin) : {OH_W{1'b0}};
endmodule

module onehot2bin #(
    parameter OH_W  = 8,
    parameter BIN_W = 3
) (
    input  wire [OH_W-1:0]  oh,
    output reg  [BIN_W-1:0] bin,
    output wire             valid
);
    integer i;

    always @(*) begin
        bin = {BIN_W{1'b0}};
        for (i = 0; i < OH_W; i = i + 1) begin
            bin = bin | ({BIN_W{oh[i]}} & i[BIN_W-1:0]);
        end
    end

    assign valid = |oh;
endmodule
```

### A.4 参数化优先编码器与前导零检测

**基本原理**

- **参数化优先编码器** 从多路并发有效位中提取最高优先级位的索引。采用从低位向高位遍历的阻塞赋值结构，高位有效时会覆盖低位结果，配合 `valid = |din` 区分全`0`输入。
- **前导零检测（CLZ）** 统计 $W$ 位输入向量从最高位起连续`0`的个数，范围覆盖 $0 \sim W$ （因此输出位宽 $M$ 需满足 $2^M > W$ ，分别对应参数 `CNT_W` 与 `IN_W` ），常用于浮点规格化与位图查找。

**Verilog实现**

```verilog
module priority_encoder_msb #(
    parameter IN_W  = 8,
    parameter IDX_W = 3
) (
    input  wire [IN_W-1:0]  din,
    output reg  [IDX_W-1:0] idx,
    output wire             valid
);
    integer i;

    always @(*) begin
        idx = {IDX_W{1'b0}};
        for (i = 0; i < IN_W; i = i + 1) begin
            if (din[i]) begin
                idx = i[IDX_W-1:0];
            end
        end
    end

    assign valid = |din;
endmodule

module clz #(
    parameter IN_W  = 8,
    parameter CNT_W = 4 // 需满足 2^CNT_W > IN_W，覆盖 0..IN_W
) (
    input  wire [IN_W-1:0]  din,
    output reg  [CNT_W-1:0] cnt
);
    localparam integer MAX_IDX = IN_W - 1;
    integer i;
    reg     found;

    always @(*) begin
        cnt   = IN_W[CNT_W-1:0];
        found = 1'b0;
        for (i = IN_W - 1; i >= 0; i = i - 1) begin
            if (!found && din[i]) begin
                cnt   = MAX_IDX[CNT_W-1:0] - i[CNT_W-1:0];
                found = 1'b1;
            end
        end
    end
endmodule
```

### A.5 固定优先级仲裁器

**基本原理**

**固定优先级仲裁器** 从多路请求向量 `req` 中按固定顺序选出唯一一路输出独热授权 `grant`。设最低位 `req[0]` 优先级最高时，利用二进制补码性质：

$$
\text{grant} = \text{req} \land (\sim \text{req} + 1)
$$

`~req + 1` 会将最低有效`1`位及其以下位进位恢复，而将该位以上全部保持取反；与原 `req` 按位与后恰好仅保留最低位`1`。若需最高位优先，只需对输入输出执行位反转。

**Verilog实现**

```verilog
module fixed_priority_arbiter #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] req,
    output wire [WIDTH-1:0] grant
);
    localparam [WIDTH-1:0] ONE = {{(WIDTH-1){1'b0}}, 1'b1};

    assign grant = req & (~req + ONE);
endmodule
```

### A.6 二进制码与格雷码互转

**基本原理**

**二进制码与格雷码转换器** 用于在普通二进制计数与相邻仅翻转1比特的格雷码之间互转，是异步FIFO等跨时钟域指针传输的基础模块：

- **二进制转格雷码** ：最高位不变，其余位与高一位异或，即 $G = B \oplus (B \gg 1)$ 。
- **格雷码转二进制** ：最高位不变，其余位由更高一位与当前格雷码位逐级异或还原，展开为高位前缀异或：

$$
B_i = B_{i+1} \oplus G_i = \bigoplus_{k=i}^{W-1} G_k
$$

**Verilog实现**

```verilog
module bin2gray #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] bin,
    output wire [WIDTH-1:0] gray
);
    assign gray = bin ^ (bin >> 1);
endmodule

module gray2bin #(
    parameter WIDTH = 4
) (
    input  wire [WIDTH-1:0] gray,
    output wire [WIDTH-1:0] bin
);
    genvar i;
    generate
        for (i = 0; i < WIDTH; i = i + 1) begin : gen_g2b
            assign bin[i] = ^gray[WIDTH-1:i];
        end
    endgenerate
endmodule
```

### A.7 常用数据位操作原语（位反转与饱和截断）

**基本原理**

- **位反转（Bit Reverse）** 在编译期通过 `generate for` 将高低位重新连线，不消耗逻辑门与组合延迟，常用于MSB/LSB优先序转换、CRC与FFT地址倒序。
- **有符号饱和截断（Signed Saturation）** 在将宽位宽补码截断为 $K$ 位窄位宽（对应参数 `OUT_W` ）时避免正负卷绕（Wrap-around）。若被截去的高位与保留符号位 `din[IN_W-1 : OUT_W-1]` 全为`0`或全为`1`，说明数值未超出目标范围 $[-2^{K-1}, 2^{K-1}-1]$ ，直接截断输出；否则按原符号位钳位至最大正值或最小负值。

**Verilog实现**

```verilog
module bit_reverse #(
    parameter WIDTH = 8
) (
    input  wire [WIDTH-1:0] din,
    output wire [WIDTH-1:0] dout
);
    genvar i;
    generate
        for (i = 0; i < WIDTH; i = i + 1) begin : gen_rev
            assign dout[i] = din[WIDTH-1-i];
        end
    endgenerate
endmodule

module signed_saturate #(
    parameter IN_W  = 12,
    parameter OUT_W = 8 // 要求 IN_W > OUT_W >= 2
) (
    input  wire [IN_W-1:0]  din,
    output wire [OUT_W-1:0] dout
);
    localparam [OUT_W-1:0] MAX_POS = {1'b0, {(OUT_W-1){1'b1}}};
    localparam [OUT_W-1:0] MIN_NEG = {1'b1, {(OUT_W-1){1'b0}}};

    wire all_zero = ~(|din[IN_W-1 : OUT_W-1]);
    wire all_one  =  (&din[IN_W-1 : OUT_W-1]);
    wire overflow = !(all_zero || all_one);

    assign dout = overflow ? (din[IN_W-1] ? MIN_NEG : MAX_POS) : din[OUT_W-1:0];
endmodule
```

---

## 附录B：常用时序逻辑模块

### B.1 异步复位同步释放复位桥

**基本原理**

**异步复位同步释放复位桥** 结合了异步复位与同步复位的优点：外部低有效复位 `arst_n` 拉低时，内部移位链立刻异步清零，保证无时钟时系统也能立即进入复位态；当 `arst_n` 撤离拉高时，经至少两级触发器打入`1`，使 `sync_rst_n` 在 `clk` 上升沿同步释放，避免复位撤离时刻违背恢复/移除时间（Recovery/Removal）导致部分触发器进入亚稳态。

**Verilog实现**

```verilog
module reset_sync #(
    parameter STAGES = 2 // 建议 >= 2
) (
    input  wire clk,
    input  wire arst_n,     // 外部异步低有效复位
    output wire sync_rst_n  // 同步释放后的低有效复位
);
    reg [STAGES-1:0] rst_pipe;

    always @(posedge clk or negedge arst_n) begin
        if (!arst_n) begin
            rst_pipe <= {STAGES{1'b0}};
        end else begin
            rst_pipe <= {rst_pipe[STAGES-2:0], 1'b1};
        end
    end

    assign sync_rst_n = rst_pipe[STAGES-1];
endmodule
```

### B.2 边沿检测器与参数化打拍延迟链

**基本原理**

- **边沿检测器** 用1级触发器缓存同域输入信号 `sig_in` 的上一拍值 `sig_d`，通过组合比较当前值与上一拍值在跳变当拍产生单周期脉冲（若信号来自异步域，需先经两级同步器再输入本模块）。
- **参数化打拍延迟链** 通过 `generate` 与寄存器数组将数据延后固定 `STAGES` 拍输出，常用于流水线控制信号对齐与多周期路径时序平衡；当 `STAGES == 0` 时自动退化为直通连线。

**Verilog实现**

```verilog
module edge_detector (
    input  wire clk,
    input  wire rst_n,
    input  wire sig_in,
    output wire pos_edge,
    output wire neg_edge,
    output wire any_edge
);
    reg sig_d;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            sig_d <= 1'b0;
        end else begin
            sig_d <= sig_in;
        end
    end

    assign pos_edge =  sig_in & ~sig_d;
    assign neg_edge = ~sig_in &  sig_d;
    assign any_edge =  sig_in ^  sig_d;
endmodule

module delay_pipe #(
    parameter WIDTH  = 8,
    parameter STAGES = 3
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire             en,
    input  wire [WIDTH-1:0] din,
    output wire [WIDTH-1:0] dout
);
    generate
        if (STAGES == 0) begin : gen_bypass
            assign dout = din;
        end else begin : gen_pipe
            reg [WIDTH-1:0] pipe [0:STAGES-1];
            integer i;

            always @(posedge clk or negedge rst_n) begin
                if (!rst_n) begin
                    for (i = 0; i < STAGES; i = i + 1) begin
                        pipe[i] <= {WIDTH{1'b0}};
                    end
                end else if (en) begin
                    pipe[0] <= din;
                    for (i = 1; i < STAGES; i = i + 1) begin
                        pipe[i] <= pipe[i-1];
                    end
                end
            end

            assign dout = pipe[STAGES-1];
        end
    endgenerate
endmodule
```

### B.3 跨时钟域单比特同步器与脉冲同步器

**基本原理**

- **两级触发器同步器（2-FF Synchronizer）** 在目标时钟域串联两级触发器，为第一级触发器留出完整1个时钟周期供亚稳态收敛，适用于单比特慢变控制信号或格雷码（不可直接用于普通多比特二进制总线）。
- **翻转法脉冲同步器（Toggle Pulse Synchronizer）** 解决快时钟域单周期窄脉冲跨入慢时钟域时容易被漏采的问题：源域每收到1个脉冲即翻转寄存器 `src_toggle` 的电平，目的域经两级同步后再打一拍做异或边沿检测，从而稳定还原出单周期脉冲。工程约束是源域相邻两次脉冲间隔需大于目的域约2~3个时钟周期。

**Verilog实现**

```verilog
module sync_2ff #(
    parameter WIDTH = 1
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [WIDTH-1:0] din,
    output wire [WIDTH-1:0] dout
);
    reg [WIDTH-1:0] sync_stage1;
    reg [WIDTH-1:0] sync_stage2;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            sync_stage1 <= {WIDTH{1'b0}};
            sync_stage2 <= {WIDTH{1'b0}};
        end else begin
            sync_stage1 <= din;
            sync_stage2 <= sync_stage1;
        end
    end

    assign dout = sync_stage2;
endmodule

module pulse_sync (
    input  wire src_clk,
    input  wire src_rst_n,
    input  wire src_pulse,
    input  wire dst_clk,
    input  wire dst_rst_n,
    output wire dst_pulse
);
    reg src_toggle;
    reg dst_sync1;
    reg dst_sync2;
    reg dst_sync3;

    always @(posedge src_clk or negedge src_rst_n) begin
        if (!src_rst_n) begin
            src_toggle <= 1'b0;
        end else if (src_pulse) begin
            src_toggle <= ~src_toggle;
        end
    end

    always @(posedge dst_clk or negedge dst_rst_n) begin
        if (!dst_rst_n) begin
            dst_sync1 <= 1'b0;
            dst_sync2 <= 1'b0;
            dst_sync3 <= 1'b0;
        end else begin
            dst_sync1 <= src_toggle;
            dst_sync2 <= dst_sync1;
            dst_sync3 <= dst_sync2;
        end
    end

    assign dst_pulse = dst_sync2 ^ dst_sync3;
endmodule
```

### B.4 轮询仲裁器

**基本原理**

**轮询仲裁器（Round-Robin Arbiter）** 在每次授权后动态旋转优先级，避免固定优先级导致低优先级请求长期饥饿。掩码法维护屏蔽寄存器 `mask`（遮蔽上次胜出者及其更低位）：本拍先对 `req & mask` 执行最低位固定优先级仲裁，若掩码后无请求则回卷至原始 `req` 仲裁；一旦发生授权，更新 `mask <= ~((grant - 1) | grant)` ，使下次从上次胜出者的更高一位开始轮询。

**Verilog实现**

```verilog
module rr_arbiter #(
    parameter WIDTH = 4
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [WIDTH-1:0] req,
    output wire [WIDTH-1:0] grant
);
    localparam [WIDTH-1:0] ONE = {{(WIDTH-1){1'b0}}, 1'b1};

    reg  [WIDTH-1:0] mask;
    wire [WIDTH-1:0] masked_req;
    wire [WIDTH-1:0] masked_grant;
    wire [WIDTH-1:0] raw_grant;

    assign masked_req   = req & mask;
    assign masked_grant = masked_req & (~masked_req + ONE);
    assign raw_grant    = req & (~req + ONE);
    assign grant        = (|masked_req) ? masked_grant : raw_grant;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            mask <= {WIDTH{1'b1}};
        end else if (|grant) begin
            mask <= ~((grant - ONE) | grant);
        end
    end
endmodule
```

### B.5 Valid-Ready握手流水级（Skid Buffer）

**基本原理**

**Valid-Ready握手流水级（Skid Buffer / Register Slice）** 用于在流式握手接口（如AXI、TileLink或处理器流水线级间）中同时打断前向 `valid`/`data` 与反向 `ready` 组合时序路径，且保持每拍1笔数据的满吞吐率。其内部包含主输出寄存器 `out` 与旁路暂存槽 `skid`：

- `s_ready = !skid_valid` 由寄存器直接驱动，彻底隔离下游 `m_ready` 的组合反压路径。
- 当主输出被下游反压（`m_valid && !m_ready`）且上游本拍发来新数据时，数据暂存入 `skid` 槽并拉低 `s_ready`；下游恢复接收后，优先将 `skid` 槽数据送入主输出并立刻重新释放 `s_ready`。

**Verilog实现**

```verilog
module skid_buffer #(
    parameter DATA_W = 32
) (
    input  wire              clk,
    input  wire              rst_n,

    input  wire              s_valid,
    output wire              s_ready,
    input  wire [DATA_W-1:0] s_data,

    output wire              m_valid,
    input  wire              m_ready,
    output wire [DATA_W-1:0] m_data
);
    reg              out_valid;
    reg [DATA_W-1:0] out_data;
    reg              skid_valid;
    reg [DATA_W-1:0] skid_data;

    assign s_ready = !skid_valid;
    assign m_valid = out_valid;
    assign m_data  = out_data;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            out_valid  <= 1'b0;
            out_data   <= {DATA_W{1'b0}};
            skid_valid <= 1'b0;
            skid_data  <= {DATA_W{1'b0}};
        end else if (!skid_valid) begin
            // 正常态：s_ready 为高
            if (out_valid && !m_ready) begin
                // 下游反压：若上游握手进来新数据，则暂存到 skid 槽
                if (s_valid) begin
                    skid_valid <= 1'b1;
                    skid_data  <= s_data;
                end
            end else begin
                // 主输出空或本拍被下游消费：直接装载新数据
                out_valid <= s_valid;
                if (s_valid) begin
                    out_data <= s_data;
                end
            end
        end else begin
            // 满载态：s_ready 为低，等待下游消费主输出
            if (m_ready) begin
                out_valid  <= 1'b1;
                out_data   <= skid_data;
                skid_valid <= 1'b0;
            end
        end
    end
endmodule
```

### B.6 整数时钟分频器与使能脉冲发生器

**基本原理**

**整数分频与使能脉冲** 用于从高频主时钟衍生低频节拍。在FPGA与ASIC同步设计中， **优先采用单周期时钟使能脉冲（Clock Enable / Tick）** 在原时钟域控制慢速逻辑，以避免逻辑生成时钟带来的时钟树偏斜与静态时序分析复杂性；仅在接口确实需要对外输出低频时钟（如SPI/I2C串行时钟）时使用分频器：

- **使能脉冲发生器** ：计数器从 $0$ 计至 $N - 1$ 回零（ $N$ 对应参数 `DIV` ），在计满当拍输出1个主时钟周期高脉冲 `tick`。
- **50%占空比偶分频** ：每计满 $N/2$ 拍翻转一次输出时钟。
- **50%占空比奇分频** （ $N \ge 3$ ）：上升沿生成高电平持续 $(N-1)/2$ 拍的脉冲 `clk_p`，下降沿将其延迟半拍得 `clk_n`，二者相或 `clk_p | clk_n` 即得高低电平各占 $N/2$ 拍的对称时钟。

**Verilog实现**

```verilog
module clk_en_gen #(
    parameter DIV   = 10, // 要求 DIV >= 2
    parameter WIDTH = 4
) (
    input  wire clk,
    input  wire rst_n,
    output reg  tick
);
    localparam integer MAX_VAL = DIV - 1;
    reg [WIDTH-1:0] cnt;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt  <= {WIDTH{1'b0}};
            tick <= 1'b0;
        end else if (cnt == MAX_VAL[WIDTH-1:0]) begin
            cnt  <= {WIDTH{1'b0}};
            tick <= 1'b1;
        end else begin
            cnt  <= cnt + {{(WIDTH-1){1'b0}}, 1'b1};
            tick <= 1'b0;
        end
    end
endmodule

module clk_div_even #(
    parameter DIV   = 4, // 要求为大于等于 2 的偶数
    parameter WIDTH = 2
) (
    input  wire clk,
    input  wire rst_n,
    output reg  clk_out
);
    localparam integer HALF_MAX = (DIV / 2) - 1;
    reg [WIDTH-1:0] cnt;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt     <= {WIDTH{1'b0}};
            clk_out <= 1'b0;
        end else if (cnt == HALF_MAX[WIDTH-1:0]) begin
            cnt     <= {WIDTH{1'b0}};
            clk_out <= ~clk_out;
        end else begin
            cnt <= cnt + {{(WIDTH-1){1'b0}}, 1'b1};
        end
    end
endmodule

module clk_div_odd #(
    parameter DIV   = 5, // 要求为大于等于 3 的奇数
    parameter WIDTH = 3
) (
    input  wire clk,
    input  wire rst_n,
    output wire clk_out
);
    localparam integer MAX_VAL = DIV - 1;
    localparam integer HALF    = (DIV - 1) / 2;

    reg [WIDTH-1:0] cnt;
    reg             clk_p;
    reg             clk_n;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt   <= {WIDTH{1'b0}};
            clk_p <= 1'b0;
        end else begin
            cnt   <= (cnt == MAX_VAL[WIDTH-1:0]) ? {WIDTH{1'b0}} : (cnt + {{(WIDTH-1){1'b0}}, 1'b1});
            clk_p <= (cnt < HALF[WIDTH-1:0]);
        end
    end

    always @(negedge clk or negedge rst_n) begin
        if (!rst_n) begin
            clk_n <= 1'b0;
        end else begin
            clk_n <= clk_p;
        end
    end

    assign clk_out = clk_p | clk_n;
endmodule
```

### B.7 同步FIFO

**基本原理**

**同步FIFO** 在单一时钟域内实现先入先出弹性数据缓冲。当地址位宽为 $M$ （对应参数 `ADDR_W` ）、深度为 $2^M$ 时，将读写指针扩展1位至 $M + 1$ 位，最高位作为折返圈数标志：

- **判空** ：`w_ptr == r_ptr`（折返位与地址位全相等）。
- **判满** ：`w_ptr[ADDR_W] != r_ptr[ADDR_W]` 且低位地址相等（写指针领先读指针整一圈）。

下面采用标准同步读（`rd_en` 握手后下一拍 `dout` 有效，易于推断BRAM）；若小深度FIFO需要首字直通（FWFT），可将读端改为组合输出 `assign dout = mem[r_ptr[ADDR_W-1:0]];` 。

**Verilog实现**

```verilog
module sync_fifo #(
    parameter DATA_W = 8,
    parameter ADDR_W = 4
) (
    input  wire              clk,
    input  wire              rst_n,
    input  wire              wr_en,
    input  wire [DATA_W-1:0] din,
    input  wire              rd_en,
    output reg  [DATA_W-1:0] dout,
    output wire              full,
    output wire              empty
);
    localparam DEPTH = (1 << ADDR_W);
    localparam [ADDR_W:0] ONE = {{ADDR_W{1'b0}}, 1'b1};

    reg [DATA_W-1:0] mem [0:DEPTH-1];
    reg [ADDR_W:0]   w_ptr;
    reg [ADDR_W:0]   r_ptr;

    wire w_fire = wr_en && !full;
    wire r_fire = rd_en && !empty;

    assign empty = (w_ptr == r_ptr);
    assign full  = (w_ptr[ADDR_W] != r_ptr[ADDR_W]) &&
                   (w_ptr[ADDR_W-1:0] == r_ptr[ADDR_W-1:0]);

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            w_ptr <= {(ADDR_W+1){1'b0}};
        end else if (w_fire) begin
            mem[w_ptr[ADDR_W-1:0]] <= din;
            w_ptr                  <= w_ptr + ONE;
        end
    end

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            r_ptr <= {(ADDR_W+1){1'b0}};
            dout  <= {DATA_W{1'b0}};
        end else if (r_fire) begin
            dout  <= mem[r_ptr[ADDR_W-1:0]];
            r_ptr <= r_ptr + ONE;
        end
    end
endmodule
```

### B.8 异步FIFO

**基本原理**

**异步FIFO** 用于读写处于不同时钟域的多比特数据流跨时钟域缓冲，深度需为2的幂次（且 `ADDR_W >= 2` ）。读写指针各自扩展1位，先转为格雷码再经两级触发器同步到对方时钟域，保证指针每次递增仅翻转1比特：

- **读域判空** ：读指针次态格雷码与同步后的写指针格雷码完全相等（ `rgray_next == wgray_sync2` ）。
- **写域判满** ：写指针次态格雷码的最高两位与同步后的读指针格雷码均取反、其余低位相等（ `wgray_next == {~rgray_sync2[ADDR_W:ADDR_W-1], rgray_sync2[ADDR_W-2:0]}` ）。
- 两级同步延迟会使空满标志趋于保守（可能短暂“假满”或“假空”），但能严格保证不发生上溢或下溢。

**Verilog实现**

```verilog
module async_fifo #(
    parameter DATA_W = 8,
    parameter ADDR_W = 4 // 要求 ADDR_W >= 2
) (
    input  wire              wclk,
    input  wire              wrst_n,
    input  wire              wr_en,
    input  wire [DATA_W-1:0] din,
    output reg               wfull,

    input  wire              rclk,
    input  wire              rrst_n,
    input  wire              rd_en,
    output reg  [DATA_W-1:0] dout,
    output reg               rempty
);
    localparam DEPTH = (1 << ADDR_W);
    localparam [ADDR_W:0] ONE = {{ADDR_W{1'b0}}, 1'b1};

    reg [DATA_W-1:0] mem [0:DEPTH-1];

    // 写时钟域指针与同步寄存器
    reg  [ADDR_W:0] wbin;
    reg  [ADDR_W:0] wgray;
    reg  [ADDR_W:0] rgray_sync1;
    reg  [ADDR_W:0] rgray_sync2;

    wire [ADDR_W:0] wbin_next;
    wire [ADDR_W:0] wgray_next;
    wire            wfull_next;

    // 读时钟域指针与同步寄存器
    reg  [ADDR_W:0] rbin;
    reg  [ADDR_W:0] rgray;
    reg  [ADDR_W:0] wgray_sync1;
    reg  [ADDR_W:0] wgray_sync2;

    wire [ADDR_W:0] rbin_next;
    wire [ADDR_W:0] rgray_next;
    wire            rempty_next;

    // ---------------- 写时钟域 ----------------
    assign wbin_next  = wbin + ((wr_en && !wfull) ? ONE : {(ADDR_W+1){1'b0}});
    assign wgray_next = wbin_next ^ (wbin_next >> 1);
    assign wfull_next = (wgray_next == {~rgray_sync2[ADDR_W:ADDR_W-1], rgray_sync2[ADDR_W-2:0]});

    always @(posedge wclk) begin
        if (wr_en && !wfull) begin
            mem[wbin[ADDR_W-1:0]] <= din;
        end
    end

    always @(posedge wclk or negedge wrst_n) begin
        if (!wrst_n) begin
            wbin        <= {(ADDR_W+1){1'b0}};
            wgray       <= {(ADDR_W+1){1'b0}};
            wfull       <= 1'b0;
            rgray_sync1 <= {(ADDR_W+1){1'b0}};
            rgray_sync2 <= {(ADDR_W+1){1'b0}};
        end else begin
            wbin        <= wbin_next;
            wgray       <= wgray_next;
            wfull       <= wfull_next;
            rgray_sync1 <= rgray;
            rgray_sync2 <= rgray_sync1;
        end
    end

    // ---------------- 读时钟域 ----------------
    assign rbin_next   = rbin + ((rd_en && !rempty) ? ONE : {(ADDR_W+1){1'b0}});
    assign rgray_next  = rbin_next ^ (rbin_next >> 1);
    assign rempty_next = (rgray_next == wgray_sync2);

    always @(posedge rclk or negedge rrst_n) begin
        if (!rrst_n) begin
            rbin        <= {(ADDR_W+1){1'b0}};
            rgray       <= {(ADDR_W+1){1'b0}};
            rempty      <= 1'b1;
            dout        <= {DATA_W{1'b0}};
            wgray_sync1 <= {(ADDR_W+1){1'b0}};
            wgray_sync2 <= {(ADDR_W+1){1'b0}};
        end else begin
            if (rd_en && !rempty) begin
                dout <= mem[rbin[ADDR_W-1:0]];
            end
            rbin        <= rbin_next;
            rgray       <= rgray_next;
            rempty      <= rempty_next;
            wgray_sync1 <= wgray;
            wgray_sync2 <= wgray_sync1;
        end
    end
endmodule
```
