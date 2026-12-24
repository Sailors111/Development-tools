# Verilog与SystemVerilog核心笔记

> 面向日常RTL阅读、审查与硬件设计，以Verilog-2001与SystemVerilog可综合子集为主，最后附仿真与验证代码速读。

## 目录

- [1. 数据类型与维度](#1-数据类型与维度)
- [2. 位宽、符号与切片规则](#2-位宽符号与切片规则)
- [3. 组合逻辑与时序逻辑](#3-组合逻辑与时序逻辑)
- [4. 常见可综合硬件结构](#4-常见可综合硬件结构)
- [5. 模块组织、例化与预处理](#5-模块组织例化与预处理)
- [6. 不可综合语法清单](#6-不可综合语法清单)
- [7. 仿真与SystemVerilog验证代码速读](#7-仿真与systemverilog验证代码速读)
- [8. 常见RTL问题速查](#8-常见rtl问题速查)

---

## 1. 数据类型与维度

### 1.1 `wire`、`reg`与`logic`

| 类型 | 驱动方式 | 对应硬件与注意点 |
|---|---|---|
| `wire` | `assign`或子模块输出驱动 | 物理连线或组合逻辑节点；多驱动总线必须用`wire` |
| `reg` | `always`过程块内赋值 | **不等于寄存器**：时序块综合为触发器，组合块综合为组合逻辑 |
| `logic`（SV） | `assign`、`always_*`或子模块输出 | 四态（`0`/`1`/`x`/`z`）单驱动变量，可替代绝大多数`reg`和单驱动`wire`，工具会自动检查多重驱动 |
| `integer`/`int` | 过程块内变量 | 可综合RTL中仅建议作`for`循环索引（`int`为SV二态32位有符号数） |

- 向量默认**无符号**；需要有符号补码运算时必须显式写`signed`。
- `inout`三态端口仅用于芯片顶层IO Pad，模块内部统一改为独立读写信号加多路选择器。

### 1.2 枚举与打包结构体（SV）

`enum`适合清晰定义状态机状态；`struct packed`将成员紧密拼成一段连续位向量，可直接作端口、寄存器或整体赋值，适合流水线寄存器和总线数据包：

```systemverilog
typedef enum logic [1:0] {
    S_IDLE = 2'd0,
    S_RUN  = 2'd1,
    S_DONE = 2'd2
} state_t;

typedef struct packed {
    logic        valid;
    logic [31:0] pc;
    logic [31:0] inst;
} fetch_pkt_t;
```

### 1.3 Packed与Unpacked维度

读SV数组声明时，以**变量名**为界区分两类维度：

- **名称左侧（Packed合并维度）**：连续位布局，支持整体切片、比较、位运算和端口传递。
- **名称右侧（Unpacked非合并维度）**：用于存储器阵列和实例分组，支持数组字面量`'{...}`整体赋值。

```systemverilog
logic [3:0][7:0] word_bytes;     // 合并维度：共32位，word_bytes[0]是低8位
logic [31:0]     rf [0:31];      // 非合并维度：32个32位寄存器
logic [7:0]      mat [0:3][0:3]; // 二维非合并数组
```

---

## 2. 位宽、符号与切片规则

这一节是读RTL代码时最容易看走眼的地方。

### 2.1 数值字面量与自适应填充

格式为`<位宽>'[s]<进制><数值>`（下划线`_`仅用于视觉分组），如`8'hFF`、`8'sd-5`。

- **未指定位宽的整数**（如`0`、`1`）默认按**32位有符号整数**处理。在拼接`{a, 0}`中会意外拼入32个0，务必显式标位宽（如`{a, 1'b0}`）。
- SV提供自适应填充字面量`'0`、`'1`、`'x`、`'z`，会自动按左侧目标位宽扩展，可替代`32'b0`或`{WIDTH{1'b1}}`。

### 2.2 表达式位宽推导

- **上下文决定（Context-determined）**：`+`、`-`、`&`、`|`、`^`、`?:`等运算按“左值与所有操作数中的最大位宽”统一扩展后再计算。例如`a`、`b`为8位时，`wire [8:0] sum = a + b;`会先扩成9位再相加并保留进位，而`wire [7:0] sum = a + b;`会丢弃进位。
- **自决定（Self-determined）**：拼接`{...}`内每一项、关系比较两侧、移位右操作数各自独立决定位宽，不受外部左值宽度影响。

### 2.3 有符号与无符号混算

- 只要表达式中**混入任意一个无符号操作数**，整个表达式都会退化为**无符号运算**。
- 对`signed`向量做**部分切片**（如`s[7:0]`）或**拼接**（如`{s1, s2}`），**结果会变成无符号**，需要时必须显式用`$signed(...)`或SV的`signed'(...)`转回。
- 算术右移`>>>`仅在左操作数为有符号上下文时补符号位，否则与逻辑右移`>>`一样补0。

### 2.4 切片、索引位片与符号扩展

```verilog
wire [31:0] data;
wire [7:0]  byte1 = data[15:8];           // 固定常量切片
wire [7:0]  sel_u = data[idx*8 +: 8];     // 索引位片：从idx*8向上取8位（基址可变，宽度必须常量）
wire [7:0]  sel_d = data[31 - idx*8 -: 8];// 从基址向下取8位

wire signed [15:0] sext = {{8{a[7]}}, a}; // 8位有符号数符号扩展到16位
```

---

## 3. 组合逻辑与时序逻辑

### 3.1 `assign`与过程块

| 写法 | 用途 | 要点 |
|---|---|---|
| `assign y = ...;` | 纯组合连线 | 多条`assign`彼此并行，书写顺序无关 |
| `always @(*)` / `always_comb`（SV） | 组合逻辑块 | `always_comb`还会检查多重驱动与漏赋值Latch，并将块内调用的函数读到的信号纳入敏感列表 |
| `always @(posedge clk ...)` / `always_ff`（SV） | 时序逻辑块 | 异步复位时复位沿也必须写进敏感列表；`always_ff`强制检查可综合触发器语义 |

- 同一信号不能在多个过程块（或`assign`与`always`）中同时赋值，否则会造成**多重驱动**。

### 3.2 阻塞赋值`=`与非阻塞赋值`<=`

- **组合逻辑一律用阻塞赋值`=`**：立即计算并更新，后续语句立刻看到新值。
- **时序逻辑一律用非阻塞赋值`<=`**：本拍统一先读取右侧旧值，时钟沿末并发更新左侧。
- 同一个`always`块内**不要混用**`=`和`<=`。

```systemverilog
// 两级流水寄存器：每拍向后传递一级
always_ff @(posedge clk) begin
    stage1 <= din;
    stage2 <= stage1; // 读取的是本拍上升沿前的旧stage1
end
```

### 3.3 分支语句与防Latch写法

- `if-else`综合为**带优先级的级联MUX**，分支过深会拉长关键路径。
- `case`默认按**并行MUX**综合；组合逻辑中未覆盖所有分支或缺`default`会推断出意外**Latch**。
- `casez`将`z`/`?`作为通配符；**禁用`casex`**，因为它会把仿真中的未知态`x`也当成通配符而掩盖Bug。
- SV推荐使用`unique case`（声明互斥且全覆盖，仿真会检查违例）和`case (...) inside`（仅把分支模式里的`?`作通配符，不把待测信号里的`x`当通配符，还支持`[lo:hi]`区间匹配）。

防止组合逻辑产生意外Latch最稳妥的写法是在**块首给所有输出赋默认值**：

```systemverilog
always_comb begin
    valid_out = 1'b0; // 块首兜底默认值
    data_out  = '0;
    if (en) begin
        valid_out = 1'b1;
        data_out  = data_in;
    end
end
```

---

## 4. 常见可综合硬件结构

### 4.1 同步复位与异步复位

时序块里省略`else`表示寄存器保持原值（带使能触发器），**不会产生Latch**：

```systemverilog
// 异步低有效复位 + 使能
always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n)  q <= '0;
    else if (en) q <= d;
end

// 同步高有效复位（敏感列表只有posedge clk）
always_ff @(posedge clk) begin
    if (rst) q <= '0;
    else     q <= d;
end
```

### 4.2 三段式有限状态机（FSM）

状态寄存器、次态组合逻辑、寄存输出分离，结构清晰且能避免输出毛刺：

```systemverilog
state_t cur_state, nxt_state;

// 1. 状态寄存器
always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) cur_state <= S_IDLE;
    else        cur_state <= nxt_state;
end

// 2. 次态组合逻辑
always_comb begin
    nxt_state = cur_state;
    unique case (cur_state)
        S_IDLE: if (start) nxt_state = S_RUN;
        S_RUN:  if (done)  nxt_state = S_DONE;
        S_DONE:            nxt_state = S_IDLE;
        default:           nxt_state = S_IDLE;
    endcase
end

// 3. 寄存输出
always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) busy <= 1'b0;
    else        busy <= (nxt_state == S_RUN);
end
```

### 4.3 存储器（BRAM/SRAM）推断模板

FPGA块RAM（BRAM）通常要求**同步读**，且**不能对整个数组做复位**（否则综合器会被迫用大量触发器实现）：

```systemverilog
logic [31:0] mem [0:255];
logic [31:0] rdata;

always_ff @(posedge clk) begin
    if (we)
        mem[waddr] <= wdata; // 同步写
    rdata <= mem[raddr];     // 同步读；若用assign读则推断为分布式RAM
end
```

### 4.4 可综合`for`与`generate`

- 过程块内的`for`循环**边界必须编译期静态确定**，综合器会将其**空间展开**为并行硬件，而非按时钟迭代。
- `generate`在编译展开（Elaboration）阶段按参数静态例化模块或裁剪逻辑；建议为每个块命名（如`begin : gen_lane`），方便看波形和层次路径：

```systemverilog
for (genvar i = 0; i < N; i++) begin : gen_lane
    assign out[i] = in[i] & mask[i];
end

if (USE_FAST_MUL) begin : gen_fast
    fast_mul u_mul (.a(a), .b(b), .p(p));
end else begin : gen_iter
    iter_mul u_mul (.a(a), .b(b), .p(p));
end
```

---

## 5. 模块组织、例化与预处理

### 5.1 参数与例化

- `parameter`用于模块对外可配置参数，`localparam`用于内部常量；计算地址位宽常用可综合系统函数`$clog2(DEPTH)`。
- 模块例化始终**按名称连接**，避免按位置连接错位。SV支持`.port`同名简写和`.*`自动连接其余同名同宽端口：

```systemverilog
adder_sv #(.WIDTH(16)) u_adder (
    .a     (op_a),
    .sum   (res),
    .carry (),  // 显式悬空未用输出
    .*          // 其余同名同宽端口自动连接
);
```

### 5.2 `function`、`package`与`interface`

- **可综合`function`**：用于复用纯组合逻辑，不能含延时或`@`事件控制；务必加`automatic`避免多处调用共享静态存储。
- **`package`（SV）**：集中放置跨模块共享的`localparam`、`typedef`和纯函数，通过`import pkg::*;`引入，比`` `include ``更干净，避免宏污染。
- **`interface`与`modport`（SV）**：把成组总线信号打包成接口；用于可综合RTL时必须通过`modport`明确主从端口方向。

### 5.3 关键预处理指令

- `` `default_nettype none ``：放在文件头可禁止未声明信号被隐式当作1位`wire`，尽早暴露拼写错误（文件尾写`` `default_nettype wire ``恢复，避免影响后续文件）。
- `` `ifndef SYNTHESIS ... `endif ``：包裹仅在仿真期运行的调试打印或断言，确保综合工具跳过。
- 常量优先用`localparam`或`package`，少用全局`` `define ``宏。

---

## 6. 不可综合语法清单

以下语法仅用于仿真与验证，严禁直接写入可综合RTL：

| 语法 | 不可综合原因或风险 | 可综合替代方案 |
|---|---|---|
| `initial`块 | ASIC硬件无通用上电初始化语义 | 显式同步或异步复位逻辑 |
| `#delay`延时 | 真实延迟由工艺和布局布线决定，综合直接忽略 | 计数器或流水线拍数控制 |
| `real` / `realtime` | 浮点数无直接标准综合映射 | 定点数向量或专用浮点IP |
| `===` / `!==` | 四态全等依赖仿真态`x`/`z` | `==` / `!=` |
| `casex` | 将`x`视作通配符，易造成前后仿不一致 | `case` / `casez` / SV `case inside` |
| 动态边界`for`/`while`/`forever` | 硬件资源必须在编译期固定 | 静态常量边界`for`或状态机分拍迭代 |
| `fork...join`、`class`、队列、`mailbox` | 属于软件动态调度与堆内存模型 | 模块并行例化、硬件FIFO |
| `$display`、`$finish`、SVA断言 | 仅仿真期执行 | 用`` `ifndef SYNTHESIS ``隔离 |

---

## 7. 仿真与SystemVerilog验证代码速读

阅读Testbench或验证环境代码时，掌握以下概念即可看懂主干逻辑。

### 7.1 基础仿真构造

- `` `timescale 1ns / 1ps ``：前面是时间单位（`#5`表示5ns），后面是仿真精度。
- `initial`在`t=0`只执行一次，常用于产生复位、激励和调用`$finish`结束仿真。
- 常用系统任务：`$display`（自动换行打印）、`$strobe`（时间片末打印非阻塞更新后的值）、`$readmemh`（十六进制加载存储器初值）、`$dumpfile`/`$dumpvars`（导出VCD波形）。

### 7.2 验证代码常见语法

| 语法 | 读代码时的理解要点 |
|---|---|
| `int d[]` / `int q[$]` / `int aa[string]` | 依次是动态数组、队列、关联数组（类似字典），常用于记分板和事务缓存 |
| `class` / `extends` / `virtual` / `new()` | 面向对象验证组件（如Transaction、Driver、Monitor） |
| `rand` / `constraint` / `randomize()` | 受约束随机激励生成，按约束条件自动生成测试数据 |
| `fork ... join` / `join_any` / `join_none` | 并发启动多个进程：分别表示全结束才继续、任一结束就继续、不等待直接继续 |
| `clocking cb @(posedge clk);` | 统一规定Testbench对DUT信号的采样与驱动时机，避免竞争 |
| `covergroup` / `coverpoint` / `cross` | 统计功能覆盖率，衡量测试用例覆盖了多少状态和组合 |

### 7.3 SVA断言与DPI-C速读

- **SVA时序断言**：用于检查总线或握手协议。读懂两个核心蕴含符号即可：
  - `a |-> b`（交叠蕴含）：`a`成立的**同一拍**，要求`b`成立。
  - `a |=> b`（非交叠蕴含）：`a`成立的**下一拍**，要求`b`成立（等价于`a |-> ##1 b`）。
  - `##[1:4]`表示延迟1到4拍，例如`assert property (@(posedge clk) req |-> ##[1:4] ack);`。
- **DPI-C**：`import "DPI-C" function int ref_step(input int x);`允许SV测试环境直接调用C/C++函数（如参考模型Spike/NEMU）进行联合仿真比对。

---

## 8. 常见RTL问题速查

| 问题现象 | 常见原因 | 排查方向 |
|---|---|---|
| 综合或Lint报意外Latch | 组合逻辑`if`/`case`存在未赋值路径 | 检查`always_comb`/`always @(*)`是否在块首给全部输出设默认值 |
| 多重驱动（Multi-driver） | 同一信号在两个`always`块中赋值，或同时被`assign`和`always`驱动 | 将所有驱动归拢到单个过程块；SV中优先用`logic`让编译器尽早报错 |
| 前后仿不一致 | 误用`casex`、时序块混用`=`与`<=`、组合逻辑敏感列表不完整 | 禁用`casex`；统一用`always_comb`/`always_ff`并严格区分`=`与`<=` |
| 仿真结果全`x`或异常跳转 | 复位遗漏、未初始化寄存器、用`==`比较含`x`信号导致走`else`分支 | 追踪波形中首个出现`x`的信号源头；核对复位极性与复位释放时序 |
| 面积或资源暴增 | 对大存储器数组写复位循环、非常量除法`/`或`%`、未推断出BRAM | 移除存储器整数组复位；将同步读改为符合BRAM模板；避免运行时非常量除法 |
