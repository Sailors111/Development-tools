# Verilog 与 SystemVerilog 语法速查手册

> 定位：以 **Verilog-2001 可综合设计语法** 为主，同步对照 **SystemVerilog 可综合扩展**（标记 `[SV]`），最后简要汇总用于仿真的 **不可综合验证语法**。

## 目录

- [第一部分：可综合设计语法（Verilog 为主 + SystemVerilog 扩展）](#第一部分可综合设计语法verilog-为主--systemverilog-扩展)
  - [1. 模块结构与端口](#1-模块结构与端口)
  - [2. 数据类型与数组](#2-数据类型与数组)
  - [3. 常量、参数与位宽规则](#3-常量参数与位宽规则)
  - [4. 运算符、拼接与切片](#4-运算符拼接与切片)
  - [5. 连续赋值与过程块](#5-连续赋值与过程块)
  - [6. 阻塞赋值与非阻塞赋值](#6-阻塞赋值与非阻塞赋值)
  - [7. 分支与循环语句](#7-分支与循环语句)
  - [8. 常见可综合电路写法（组合 / 时序 / FSM / 存储器）](#8-常见可综合电路写法组合--时序--fsm--存储器)
  - [9. 生成块与模块例化](#9-生成块与模块例化)
  - [10. 函数、包与接口](#10-函数包与接口)
  - [11. 预处理指令](#11-预处理指令)
- [第二部分：不可综合验证语法简述（仿真与 SystemVerilog）](#第二部分不可综合验证语法简述仿真与-systemverilog)
  - [12. 基础仿真构造与系统任务](#12-基础仿真构造与系统任务)
  - [13. SystemVerilog 验证常用语法](#13-systemverilog-验证常用语法)
  - [14. 严禁写入可综合 RTL 的语法清单](#14-严禁写入可综合-rtl-的语法清单)

---

# 第一部分：可综合设计语法（Verilog 为主 + SystemVerilog 扩展）

## 1. 模块结构与端口

### 1.1 模块定义（ANSI 风格）

Verilog-2001 推荐使用 ANSI 风格，将参数、端口方向、类型与位宽直接写在模块头部：

```verilog
module adder #(
    parameter WIDTH = 8
) (
    input  wire             clk,
    input  wire             rst_n,
    input  wire [WIDTH-1:0] a,
    input  wire [WIDTH-1:0] b,
    output reg  [WIDTH-1:0] sum,
    output wire             carry
);
    // 内部信号声明与逻辑描述
endmodule
```

- 端口方向有三种：`input`（输入）、`output`（输出）、`inout`（双向三态，通常仅用于芯片顶层 IO Pad）。
- 端口连接规则：
  - `input` 端口在模块内部默认是 `wire`（只能读，不能在 `always` 中被赋值）。
  - `output` 端口若由 `assign` 或子模块驱动，声明为 `output wire`；若在 `always` 块内赋值，声明为 `output reg`。
- 注释：`//` 单行注释，`/* ... */` 多行注释（不可嵌套）。

### 1.2 SystemVerilog 端口写法 `[SV]`

SystemVerilog 允许在模块端口直接使用 `logic`、自定义结构体/枚举以及 `interface`：

```systemverilog
module adder_sv #(
    parameter int WIDTH = 8
) (
    input  logic             clk,
    input  logic             rst_n,
    input  logic [WIDTH-1:0] a,
    input  logic [WIDTH-1:0] b,
    output logic [WIDTH-1:0] sum
);
    // sum 既可用于 assign，也可用于 always_comb / always_ff（但同一信号只能有一个驱动源）
endmodule
```

---

## 2. 数据类型与数组

### 2.1 wire 与 reg（Verilog）

| 类型 | 驱动方式 | 对应硬件 |
|---|---|---|
| `wire` | `assign` 连续赋值或子模块输出端口驱动 | 物理连线 / 组合逻辑节点 |
| `reg` | 在 `always` 过程块内赋值 | 取决于敏感列表：**不等于寄存器**（时序块综合为触发器，组合块综合为组合逻辑） |
| `integer` | 32 位有符号整数变量 | 可综合 RTL 中仅推荐作 `for` 循环索引 |

```verilog
wire        en;            // 1 位无符号线网
wire [7:0]  din;           // 8 位无符号向量，MSB=7，LSB=0
reg  [31:0] pc;            // 32 位无符号变量
reg  signed [15:0] delta;  // 16 位有符号补码变量
```

- 向量默认**无符号**；带符号运算必须显式声明 `signed`。
- `inout` 三态双向线网仅在顶层 IO 使用，内部逻辑应改为独立读写总线 + 多路选择器。

### 2.2 logic、bit、enum 与 struct `[SV]`

- **`logic`**：四态（`0`/`1`/`x`/`z`）单驱动变量，可统一替代绝大多数 `reg` 和单驱动 `wire`；工具会自动检查是否被多个过程块多重驱动。多驱动总线仍须用 `wire`。
- **`enum`（枚举）**：常用于定义状态机状态，显式指定底层类型与位宽以利综合。

```systemverilog
typedef enum logic [1:0] {
    S_IDLE = 2'd0,
    S_RUN  = 2'd1,
    S_DONE = 2'd2
} state_t;

state_t cur_state, nxt_state;
```

- **`struct packed`（打包结构体）**：所有成员按声明顺序紧密拼接为一个连续位向量，可直接作为端口、寄存器或整体赋值，极适合处理器流水线寄存器和总线数据包。

```systemverilog
typedef struct packed {
    logic        valid;
    logic [31:0] pc;
    logic [31:0] inst;
} fetch_pkt_t;

fetch_pkt_t pkt;
assign pkt.valid = 1'b1;
```

- **`union packed`（打包联合体）**：成员必须等宽且均为 packed 类型，共享同一段位向量（如按字段解码与按整字访问同一指令）。

### 2.3 数组与 Packed / Unpacked 维度

- **Verilog 一维存储器数组**：位宽写在变量名**左**侧，深度写在变量名**右**侧：

```verilog
reg [31:0] mem [0:255];   // 256 个 32 位字（不可整数组直接赋给另一数组）
wire [7:0] b = mem[3][7:0];
```

- **SystemVerilog 合并/非合并维度 `[SV]`**：
  - 名称**左侧**为 **Packed（合并）维度**：连续位布局，支持整体切片、赋值、比较与作为端口传递。
  - 名称**右侧**为 **Unpacked（非合并）维度**：用于存储器阵列和实例分组，支持数组字面量 `'{...}` 整体赋值。

```systemverilog
logic [3:0][7:0] word_bytes;        // 合并维度：共 32 位，word_bytes[0] 取低 8 位，整体可做位运算
logic [31:0]     rf [0:31];         // 32 个 32 位寄存器（右侧为非合并维度）
logic [7:0]      mat [0:3][0:3];    // 二维非合并数组
```

---

## 3. 常量、参数与位宽规则

### 3.1 数值字面量

格式：`<位宽>'[s|S]<进制><数值>`（下划线 `_` 仅作视觉分隔，无语义）。

| 进制符号 | 进制 | 示例 |
|---|---|---|
| `b` / `B` | 二进制 | `4'b1010`、`8'b0000_1111` |
| `o` / `O` | 八进制 | `12'o705` |
| `d` / `D` | 十进制 | `8'd255`、`8'sd-5`（有符号 -5） |
| `h` / `H` | 十六进制 | `32'hDEAD_BEEF` |

- 四态值中可出现 `x`（未知）和 `z`（高阻，可用 `?` 书写于 `casez`）；可综合设计中仅在特定 `default` 无关项或顶层三态输出中使用，不要依赖硬件里存在真实 `x`/`z` 电平。
- **未指定位宽的整数**（如 `0`、`1`、`'hFF`）默认按 **32 位有符号整数** 处理，在拼接 `{a, 0}` 中会导致意外拼入 32 个 0，务必显式标注位宽（如 `{a, 1'b0}`）。
- **SystemVerilog 自适应填充字面量 `[SV]`**：`'0`（全 0）、`'1`（全 1）、`'x`、`'z`，自动按左侧目标位宽扩展，可替代 `32'b0` / `{WIDTH{1'b1}}`。

### 3.2 parameter 与 localparam

```verilog
parameter  WIDTH = 32;            // 模块对外可配置参数，实例化时通过 #(...) 覆盖
localparam DEPTH = 1 << 4;        // 模块内部局部常量，不可被外部覆盖
localparam ADDR_W = $clog2(DEPTH);// $clog2 为可综合系统函数，向上取整求 log2（此处为 4）
```

- SystemVerilog 允许显式标注参数类型：`parameter int WIDTH = 32`、`parameter type T = logic [7:0]`（类型参数化）。

### 3.3 位宽与符号推导规则（高频易错点）

1. **表达式位宽**：
   - **上下文决定（Context-determined）**：`+`、`-`、`&`、`|`、`^`、`?:` 等运算按“左值及所有操作数中的最大位宽”统一扩展后再计算。例如 `wire [8:0] sum = a + b;`（`a`、`b` 为 8 位）会先扩成 9 位再加，保留进位；而 `wire [7:0] sum = a + b;` 则丢弃第 9 位进位。
   - **自决定（Self-determined）**：拼接 `{...}` 内部每一项、关系比较两侧、移位右操作数各自独立决定位宽，不受外部左值宽度影响。
2. **有符号与无符号混用**：
   - 只要一个表达式中**存在任意一个无符号操作数**，整个表达式都会退化为**无符号运算**（包括带负号常量，如 `a + (-1)` 若未标 `signed` 也会按无符号算）。
   - 对已声明 `signed` 的向量做部分切片（如 `s[7:0]`）或拼接（如 `{s1, s2}`），**结果变为无符号**！需显式用 `$signed(...)` 转回有符号。
3. **显式类型/位宽转换**：
   - Verilog：`$signed(expr)`、`$unsigned(expr)`。
   - SystemVerilog `[SV]`：`WIDTH'(expr)`（显式截断/扩展位宽）、`signed'(expr)`、`unsigned'(expr)`、`type_t'(expr)`。

---

## 4. 运算符、拼接与切片

### 4.1 常用可综合运算符

| 类别 | 运算符 | 说明与综合注意点 |
|---|---|---|
| 算术 | `+` `-` `*` `/` `%` | `+`/`-` 综合为加法器；`*` 综合为乘法器/DSP；**`/` 和 `%` 仅在除数为 2 的幂常量时廉价，一般非常量除法代价极高** |
| 关系 | `<` `<=` `>` `>=` | 返回 1 位 `0`/`1`；含 `x`/`z` 时仿真返回 `x` |
| 相等 | `==` `!=` | 逻辑相等（可综合）；`===`/`!==` 仅用于仿真，不可综合 |
| 逻辑 | `!` `&&` `\|\|` | 针对真假条件，返回 1 位 `0`/`1` |
| 按位 | `~` `&` `\|` `^` `~^` | 逐位运算，结果宽度等于操作数宽度 |
| 归约 | `&a` `~&a` `\|a` `~\|a` `^a` `~^a` | 单目运算符，对向量所有位做折叠运算返回 1 位（如 `\|a` 判断非零，`^a` 求奇偶校验） |
| 移位 | `<<` `>>` `<<<` `>>>` | `<<`/`>>` 为逻辑移位（补 0）；`>>>` 仅当左操作数为 **`signed`** 时才执行算术右移（补符号位），否则仍补 0 |
| 条件 | `cond ? a : b` | 综合为 2 选 1 MUX |
| 拼接 | `{a, b}` `{N{a}}` | 纯连线重排，零硬件门开销；重复次数 `N` 须为常量 |

### 4.2 切片与索引位片选取

```verilog
wire [31:0] data;
wire        bit0   = data[0];          // 单比特选取
wire [7:0]  byte1  = data[15:8];       // 固定常量区间切片（范围两端必须都是常量）

// Verilog-2001 索引位片选取（Indexed Part-Select）：基址可为变量，宽度必须为常量！
wire [1:0]  idx;
wire [7:0]  sel_b  = data[idx*8 +: 8]; // 从 idx*8 向上取 8 位：等价于 data[idx*8 + 7 : idx*8]
wire [7:0]  sel_b2 = data[31 - idx*8 -: 8]; // 从基址向下取 8 位
```

- 符号扩展惯用法：`wire signed [15:0] ext = {{8{a[7]}}, a};`（将 8 位有符号数 `a` 符号扩展至 16 位）。

---

## 5. 连续赋值与过程块

### 5.1 连续赋值 assign

用于描述纯组合逻辑连线，右侧任意信号变化即实时更新左侧 `wire`（或 `[SV]` `logic`）：

```verilog
assign y   = sel ? a : b;
assign sum = a + b;
```

- 多个 `assign` 语句彼此**完全并行**，书写先后顺序无关。

### 5.2 过程块 always（Verilog）

| 写法 | 用途 | 说明 |
|---|---|---|
| `always @(*)` | 组合逻辑 | 自动推导敏感列表，禁止手写不完整敏感表 |
| `always @(posedge clk)` | 同步时序逻辑 / 同步复位 | 仅在时钟上升沿采样 |
| `always @(posedge clk or negedge rst_n)` | 异步低有效复位时序逻辑 | 复位沿也必须列入敏感列表 |

- 同一信号绝对不能在多个 `always` 块（或 `assign` 与 `always`）中同时被赋值，否则造成**多重驱动（Multi-driver）**冲突。
- 块内语句超过一条时必须用 `begin ... end` 包裹。

### 5.3 SystemVerilog 专用过程块 `[SV]`

SystemVerilog 将模糊的 `always` 拆为三个语义明确的关键字，综合与 Lint 工具会做更严格的静态检查：

- **`always_comb`**：纯组合逻辑。相比 `always @(*)`，它还会将内部调用的函数所读信号纳入敏感列表、仿真 t=0 时刻自动触发一次，且禁止其他过程块驱动同一变量，并在漏赋值产生 Latch 时给出告警。
- **`always_ff @(posedge clk or negedge rst_n)`**：触发器时序逻辑。工具强制检查块内只描述可综合触发器结构。
- **`always_latch`**：显式声明有意设计的锁存器（极少用于普通 RTL，仅在特殊低功耗/时钟门控场景使用）。

```systemverilog
always_comb begin
    y = a & b;
end

always_ff @(posedge clk or negedge rst_n) begin
    if (!rst_n) q <= '0;
    else        q <= d;
end
```

---

## 6. 阻塞赋值与非阻塞赋值

| 赋值符号 | 名称 | 执行语义 | 适用场景 |
|---|---|---|---|
| `=` | 阻塞赋值（Blocking） | 立即求值并立即更新左值，后续语句立刻读到新值 | **组合逻辑**（`always @(*)` / `always_comb`） |
| `<=` | 非阻塞赋值（Non-blocking） | 本拍统一先读取所有右侧旧值，时钟沿末并发更新全部左值 | **时序逻辑**（`always @(posedge clk)` / `always_ff`） |

```verilog
// 正确：两级流水寄存器（使用 <=，每拍传递一级）
always @(posedge clk) begin
    stage1 <= din;
    stage2 <= stage1;   // 读取的是本拍上升沿前的旧 stage1，生成两个串联触发器
end

// 错误：时序块中误用 = 会导致 stage2 直接拿到 din，只剩一个有效触发器且易引发仿真竞争
```

**核心铁律**
1. 组合逻辑块一律用 `=`；时序逻辑块一律用 `<=`。
2. 同一个 `always` 块中**不要混用** `=` 和 `<=`（唯一的常见例外是在时序块内部定义纯局部临时中间变量计算后再 `<=` 给寄存器，初学者仍建议拆成独立组合块更清晰）。

---

## 7. 分支与循环语句

### 7.1 if-else

综合为**带优先级的级联多路选择器**（靠前的条件优先级最高，条件链过长会拉长关键路径）：

```verilog
always @(*) begin
    if (req[0])      grant = 2'd0;
    else if (req[1]) grant = 2'd1;
    else             grant = 2'd2;
end
```

### 7.2 case / casez / unique case / case inside

- **`case`**：各分支默认并行比较（综合为扁平 MUX）；组合逻辑中若未覆盖全部输入或缺少 `default` 会推断出非预期 **Latch**。
- **`casez`**：把 `z` 或 `?` 当作通配符，常用于带优先级的解码器或优先编码器。**避免使用 `casex`**（会把仿真中的未知态 `x` 误当通配符匹配，掩盖复位/未初始化 Bug）。

```verilog
always @(*) begin
    casez (req)
        4'b1???: idx = 2'd3;
        4'b01??: idx = 2'd2;
        4'b001?: idx = 2'd1;
        default: idx = 2'd0;
    endcase
end
```

- **SystemVerilog 增强 `[SV]`**：
  - `unique case (sel)`：向综合器声明各分支互斥且全覆盖（并行无优先级 MUX），仿真时若多分支同时命中或无分支命中会报错。
  - `priority case (sel)`：显式声明按顺序优先匹配，且仿真检查是否漏覆盖。
  - `case (expr) inside`：支持 `?` 通配符（**不把 `x` 当通配符**，彻底替代 `casez`/`casex`）及区间 `[lo:hi]` 匹配：

```systemverilog
always_comb begin
    unique case (opcode) inside
        4'b1???:    out = 2'd3;
        [4'd4:4'd7]: out = 2'd2;
        default:    out = 2'd0;
    endcase
end
```

### 7.3 for 循环（过程块内）

可综合 `for` 循环的**循环边界必须能在编译/综合阶段静态确定**；综合器会将其**完全空间展开（Unroll）**为并行的组合电路或寄存器组，而非按时钟逐次迭代：

```verilog
integer i;
always @(*) begin
    for (i = 0; i < 8; i = i + 1) begin
        rev[i] = din[7 - i];
    end
end
```

- SystemVerilog `[SV]` 允许直接在循环头声明局部索引变量并支持 `i++`：`for (int i = 0; i < 8; i++)`。
- `while`、`repeat`、`forever` 循环通常不可综合（除非边界完全静态常量，工程中可综合代码一律只用 `for`）。

---

## 8. 常见可综合电路写法（组合 / 时序 / FSM / 存储器）

### 8.1 组合逻辑防 Latch 写法

组合逻辑块中，所有分支必须对所有输出变量完整赋值。最稳妥的习惯是在块首给出**默认赋值**：

```verilog
always @(*) begin
    valid_out = 1'b0;      // 块首兜底默认值，彻底杜绝隐式 Latch
    data_out  = 8'd0;
    if (en) begin
        valid_out = 1'b1;
        data_out  = data_in;
    end
end
```

### 8.2 时序逻辑复位与使能

```verilog
// 异步低有效复位 + 同步使能
always @(posedge clk or negedge rst_n) begin
    if (!rst_n)
        q <= 8'd0;
    else if (en)
        q <= d;
    // 时序逻辑省略 else 表示保持原值（综合为带使能的触发器），不会产生 Latch
end

// 同步高有效复位（敏感列表只有 posedge clk）
always @(posedge clk) begin
    if (rst) q <= 8'd0;
    else     q <= d;
end
```

### 8.3 三段式有限状态机（FSM）

最规范的可综合状态机风格：状态转移时序、次态组合、输出寄存器化分离，避免输出毛刺：

```verilog
localparam [1:0] S_IDLE = 2'd0, S_RUN = 2'd1, S_DONE = 2'd2;
reg [1:0] cur_state, nxt_state;

// 1. 状态寄存器（时序）
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) cur_state <= S_IDLE;
    else        cur_state <= nxt_state;
end

// 2. 次态逻辑（组合）
always @(*) begin
    nxt_state = cur_state;
    case (cur_state)
        S_IDLE: if (start) nxt_state = S_RUN;
        S_RUN:  if (done)  nxt_state = S_DONE;
        S_DONE:            nxt_state = S_IDLE;
        default:           nxt_state = S_IDLE;
    endcase
end

// 3. 寄存输出（时序，依据 nxt_state 或 cur_state 输出）
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) busy <= 1'b0;
    else        busy <= (nxt_state == S_RUN);
end
```

### 8.4 可综合存储器（SRAM / BRAM 推断模板）

FPGA 块 RAM（BRAM）通常要求**同步读**且**不对整个存储器数组做复位**（否则只能综合成大量触发器）：

```verilog
reg [31:0] mem [0:255];
reg [31:0] rdata;

always @(posedge clk) begin
    if (we)
        mem[waddr] <= wdata;   // 同步写
    rdata <= mem[raddr];       // 同步读（推断为 BRAM）；若用 assign rdata = mem[raddr] 则推断为分布式 RAM
end
```

---

## 9. 生成块与模块例化

### 9.1 generate（结构化硬件生成）

`generate` 在编译展开（Elaboration）阶段根据参数静态生成模块实例、连线或 `always` 块，支持 `for`、`if`、`case` 三种形式（Verilog-2001 建议始终给每个 `generate` 块命名，便于波形与层次路径引用）：

```verilog
genvar i;
generate
    // 1. generate-for：批量例化或生成并行硬件
    for (i = 0; i < N; i = i + 1) begin : gen_lane
        assign out[i] = in[i] & mask[i];
    end

    // 2. generate-if：按参数静态裁剪/切换硬件实现
    if (USE_FAST_MUL) begin : gen_fast
        fast_mul u_mul (.a(a), .b(b), .p(p));
    end else begin : gen_iter
        iter_mul u_mul (.a(a), .b(b), .p(p));
    end
endgenerate
```

- SystemVerilog `[SV]` 允许省略 `generate` / `endgenerate` 关键字，直接写 `for (genvar i = 0; i < N; i++) begin : gen_lane ... end`。

### 9.2 模块例化与端口连接

工程中务必使用**按名称连接**，禁止位置连接（端口顺序改动时极易错连）：

```verilog
adder #(
    .WIDTH (16)
) u_adder (
    .clk   (clk),
    .rst_n (rst_n),
    .a     (op_a),
    .b     (op_b),
    .sum   (res),
    .carry ()          // 显式悬空未使用的输出端口
);
```

- **SystemVerilog 简洁连接 `[SV]`**：
  - `.port`：当前作用域存在同名同宽信号时，`.clk` 等价于 `.clk(clk)`。
  - `.*`：自动连接所有同名同宽端口，同时允许显式覆盖个别不同名端口：

```systemverilog
adder_sv #(.WIDTH(16)) u_adder (
    .a   (op_a),
    .sum (res),
    .*                 // 自动匹配 clk、rst_n、b 等其余同名端口
);
```

---

## 10. 函数、包与接口

### 10.1 可综合 function

用于复用纯组合计算逻辑；不能包含任何延时、事件控制（`@`），也不能调用 `task`：

```verilog
function automatic [7:0] bit_reverse(input [7:0] x);
    integer k;
    begin
        for (k = 0; k < 8; k = k + 1)
            bit_reverse[k] = x[7 - k];
    end
endfunction
```

- 强烈推荐加 `automatic`（Verilog-2001）：每次调用拥有独立局部存储，避免多处并行调用共享静态局部变量导致综合/仿真不一致。
- `task` 可含无延时组合语句，但在纯可综合 RTL 中极少使用（通常仅用于验证）。

### 10.2 package 与 import `[SV]`

替代传统的 `` `include `` 头文件共享全局常量、枚举、结构体和纯函数，避免宏命名空间污染与重复编译：

```systemverilog
package cpu_pkg;
    localparam int XLEN = 32;
    typedef enum logic [1:0] { ALU_ADD, ALU_SUB, ALU_AND, ALU_OR } alu_op_t;
endpackage

module alu import cpu_pkg::*; (
    input  logic [XLEN-1:0] a, b,
    input  alu_op_t         op,
    output logic [XLEN-1:0] y
);
    // ...
endmodule
```

### 10.3 interface 与 modport `[SV]`

将成组总线信号打包为接口，并**必须通过 `modport` 明确主从双方的端口方向**才能用于综合：

```systemverilog
interface valid_ready_if #(parameter int DW = 32);
    logic          valid;
    logic          ready;
    logic [DW-1:0] data;

    modport master (output valid, data, input  ready);
    modport slave  (input  valid, data, output ready);
endinterface

module producer (
    input logic clk,
    valid_ready_if.master bus
);
    assign bus.valid = 1'b1;
endmodule
```

---

## 11. 预处理指令

在编译/综合前做纯文本预处理，指令前带反引号 `` ` ``：

| 指令 | 作用 | 示例 |
|---|---|---|
| `` `define `` / `` `undef `` | 定义 / 取消全局文本宏（常量优先用 `localparam`/`package`） | `` `define DATA_W 32 ``（引用写 `` `DATA_W ``） |
| `` `ifdef `` / `` `ifndef `` / `` `elsif `` / `` `else `` / `` `endif `` | 条件编译（如切换 FPGA/ASIC 或调试开关） | `` `ifdef FPGA ... `endif `` |
| `` `include `` | 原样插入另一文件内容（注意防止头文件重复包含） | `` `include "defs.vh" `` |
| `` `default_nettype none `` | **强烈建议加在文件头**：禁止未声明信号被隐式当作 1 位 `wire`，捕获拼写错误（文件尾恢复 `` `default_nettype wire ``） | `` `default_nettype none `` |

---

# 第二部分：不可综合验证语法简述（仿真与 SystemVerilog）

> 以下语法**仅用于仿真、Testbench 激励生成与功能验证**，综合工具会忽略或直接报错，严禁混入可综合 RTL 代码。

## 12. 基础仿真构造与系统任务

### 12.1 initial、时间精度与延时控制

```verilog
`timescale 1ns / 1ps        // 仿真时间单位 1ns，时间精度 1ps

module tb_demo;
    reg clk = 0;
    always #5 clk = ~clk;   // 生成周期 10ns（100MHz）的仿真时钟

    initial begin           // 仅在仿真 t=0 启动执行一次
        $dumpfile("wave.vcd");
        $dumpvars(0, tb_demo);
        #100;               // 延时 100ns
        $display("[%0t] simulation done", $time);
        $finish;            // 结束仿真
    end
endmodule
```

- 常见事件与延时等待：`#10`（延时）、`@(posedge clk)`（等待时钟沿）、`wait (ready == 1'b1)`（电平等待）。
- 常见系统任务：
  - 打印：`$display`（自动换行）、`$write`（不换行）、`$monitor`（变量变化自动打印）、`$strobe`（时间片末打印非阻塞更新后的值）。
  - 控制：`$finish`（退出仿真）、`$stop`（暂停进入交互调试）、`$fatal` / `$error` / `$warning` `[SV]`。
  - 文件加载与随机：`$readmemh("init.hex", mem)` / `$readmemb`（初始化仿真存储器）、`$random` / `$urandom_range(max, min)` `[SV]`。

---

## 13. SystemVerilog 验证常用语法

SystemVerilog 扩展了大量面向现代验证（尤其是 UVM）的高级特性，全部属于不可综合语法：

| 类别 | 关键语法 | 用途简述 |
|---|---|---|
| 动态容器 | 动态数组 `int d[]`、队列 `int q[$]`、关联数组 `int aa[string]`、`string` | 构造参考模型、记分板（Scoreboard）与事务队列 |
| 面向对象 | `class` / `extends` / `virtual` / `new()` | 封装事务（Transaction）、Driver、Monitor 与验证组件 |
| 随机约束 | `rand` / `randc`、`constraint { ... }`、`obj.randomize()` | 受约束随机激励生成，提高边界场景覆盖率 |
| 并发与同步 | `fork ... join` / `join_any` / `join_none`、`mailbox`、`semaphore`、`event` | 多线程并发驱动激励与组件间通信 |
| 时序同步 | `clocking cb @(posedge clk);` | 在 `interface` 中消除 Testbench 与 DUT 之间的采样竞争 |
| 断言 SVA | `property` / `sequence` / `assert property (@(posedge clk) req \|-> ##[1:4] ack);` | 形式化描述时序协议并在仿真中实时监测违例 |
| 功能覆盖率 | `covergroup` / `coverpoint` / `cross` | 量化统计测试激励对状态、边界与组合场景的覆盖程度 |
| 外部接口 | `import "DPI-C" function ...` | 直接调用 C/C++ 参考模型（如 Spike/NEMU）做联合仿真比对 |

---

## 14. 严禁写入可综合 RTL 的语法清单

| 语法 | 不可综合原因 / 风险 | 可综合替代方案 |
|---|---|---|
| `initial` 块 | ASIC 硬件无通用上电初始化语义（仅部分 FPGA 支持局部 ROM/BRAM 初值） | 显式同步/异步复位逻辑 |
| `#delay` 延时 | 实际电路延迟由物理工艺与布局布线决定，综合器直接忽略 | 计数器或流水线寄存器拍数控制 |
| `real` / `realtime` | 浮点数无直接标准综合映射 | 定点数向量或专用浮点 IP 核 |
| `===` / `!==` | 四态全等比较依赖仿真态 `x`/`z` | `==` / `!=` |
| `casex` | 将 `x` 视作通配符，造成前后仿真不一致 | `case` / `casez` / `[SV]` `case inside` |
| 动态边界 `for`/`while`/`forever` | 硬件资源必须在编译期固定，无法动态展开 | 静态常量边界 `for` 或状态机分拍迭代 |
| `fork ... join` / `class` / 队列 / `mailbox` | 纯软件事件调度与动态堆内存模型 | 模块并行例化、硬件 FIFO |
| `$display` / `$finish` / SVA 断言 | 仅仿真期运行（如需保留调试语句，须用 `` `ifndef SYNTHESIS ... `endif `` 包裹） | 综合编译宏隔离 |
