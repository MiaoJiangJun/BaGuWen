## 一、用户模式（User）、系统模式（System）、管理模式（SVC）

这三种是 ARM 的**特权模式家族**，区别在于"权限大小"和"使用场合"。ARM 的设计思想是：**越靠近硬件的模式权限越大，普通程序权限最小，出错时能被限制住**。

### 1. 用户模式（User Mode）——"平民模式"

```
CPSR[4:0] = 10000
```

- **唯一一种非特权模式**（unprivileged）。运行在这里的程序**不能直接操作硬件**：
  - 不能读写某些寄存器（如协处理器 CP15、内存管理单元 MMU）
  - 不能执行 `msr/mrs` 改 CPSR 里的控制位
  - 不能访问被保护的内存区域（配合 MMU 的页表权限位）
- 用途：运行普通的应用程序。比如 Linux 用户态的 `hello` 程序就跑在这个模式。
- 如果用户程序想读文件、想申请内存，怎么办？它没权限直接做，只能执行 **`swi` 指令（软件中断）** → CPU 自动切入 SVC 模式 → 由操作系统内核代劳 → 做完再切回 User。这就是 Linux 系统调用的底层原理。

> 类比：User 模式像是公司里的普通员工，要用公章、要动服务器机房，必须填申请单（swi），由管理员（内核）代办。

### 2. 管理模式（SVC Mode）——"管理员模式"

```
CPSR[4:0] = 10011
```

- **全特权模式**，能访问所有资源、所有指令。
- **复位（上电/按复位键）后 CPU 默认进入的模式**，也就是说 U-Boot 从头到尾几乎都在 SVC 模式下运行——它要初始化硬件、配置内存控制器、设置页表开 MMU，这些都必须在 SVC 里做。
- 也是**系统调用（swi）的目标模式**：用户程序一 swi，就跳到这里由内核处理。

> 类比：SVC 模式就是机房管理员，手握所有钥匙。上电开机时第一个"醒来"的也是管理员。

### 3. 系统模式（System Mode）——"拥有管理员权限、但不干活的人"

```
CPSR[4:0] = 11111
```

这是最特别的一个模式：**特权级和 SVC 完全一样，但它不是由异常进入的，也不是异常处理模式**。

关键区别在于两点：

| | SVC | System |
|---|---|---|
| 权限 | 完全特权 | 完全特权（一样） |
| 进入方式 | 复位、swi 指令 | **只能由软件主动切换**（改 CPSR 模式位） |
| 有无 SPSR | 有（SPSR_svc） | **没有 SPSR** |
| 典型用途 | 异常处理、内核初始化 | 运行需要特权但不想当"异常"的任务 |

**SPSR** 是"保存的程序状态寄存器"——每种异常模式都有一个，进入异常时硬件自动把旧 CPSR 存进去，用于异常返回时恢复。System 模式没有 SPSR，因为它**不是异常模式**，不存在"异常返回"的概念。

System 模式存在的意义（典型场景）：
- **运行操作系统的某些特权任务**，比如 Linux 里线程在 kernel space 执行、但处于进程上下文时，就可能处于 System 模式——它有特权，但用的是进程的地址空间和寄存器组（和 User 共用 r0~r14），不像 SVC 那样是"异常上下文"。
- 有些场合需要特权权限，但不想占用/污染 SVC 的 banked 寄存器组，就用 System。

### 三种模式的关系图

```
      权限高 ┌─────────────────┐
             │  SVC  (异常进入, 有SPSR) │
             │  System (软切换, 无SPSR) │ ← 完全特权，能碰硬件
             ├─────────────────┤
             │  User (无特权)   │ ← 只能跑应用，碰硬件要走 swi → SVC
             └─────────────────┘
      权限低
```

一句话记忆：**User 干不了坏事，SVC 是开机默认+干所有脏活累活的，System 是有同样权限但走"正常流程"而不是"异常流程"的特权模式**。

---

## 二、快速中断（FIQ）和普通外部中断（IRQ）的区别

两者都是外部设备打断 CPU 的机制，核心区别在于：**响应速度**。FIQ 是为"快"字而生的。

### 硬件层面的 5 大区别

| 对比项 | IRQ | FIQ |
|---|---|---|
| **向量地址** | 0x0000_0018 | 0x0000_001C（紧挨着 IRQ） |
| **独立寄存器数量** | 只有 r13、r14、SPSR | r8~r14、SPSR **共 7 个**都独立 |
| **屏蔽位** | CPSR 的 I 位（bit7） | CPSR 的 F 位（bit6）——**互相独立** |
| **优先级** | 低 | **高：能打断 IRQ** |
| **典型用途** | 串口、定时器、GPIO 等一般外设 | 对实时性要求极高的场合（如音频流、DMA 完成） |

### 1. 寄存器独立的数量不同（最本质的区别）

前面说过，异常模式有私有的 banked 寄存器。IRQ 只私有了 r13/r14，意味着中断服务程序**必须先把 r0~r12 压栈**才能用这些寄存器——压栈要花时间。

FIQ 私有 r8~r12 + r13/r14 + SPSR，服务程序可以直接往 r8~r12 里放数据**而不用保存任何东西**：

```asm
@ IRQ 服务程序：要先花一堆指令保存现场
irq_handler:
    stmfd sp!, {r0-r12, lr}   @ 13个寄存器压栈，慢！

@ FIQ 服务程序：几乎零成本开场
fiq_handler:
    @ r8~r12 直接就是我的，不用保存
    ldr   r8, [r9]            @ r9 事先就指着数据缓冲区
    ...
    subs  pc, lr, #4          @ 返回
```

FIQ 处理程序可以短小精悍到只有几条指令，这就是"快"的底气。

### 2. 向量位置相邻，可连续执行

IRQ 向量在 0x18，FIQ 在 0x1C。因为 FIQ 是最高优先级的中断，**它之后的向量表位置不会再被更高优先级打断**，所以可以直接把 FIQ 处理程序**从 0x1C 开始顺序写下去**（不用跳转），省一次跳转指令的时间。0x1C 之后放程序，直到 0x20（下一段向量）为止。

### 3. 嵌套关系：FIQ 能打断 IRQ，反过来不行

```
时序：  正常程序 ──IRQ──→ IRQ服务 ──FIQ来了!──→ FIQ服务 ──返回──→ IRQ服务 ──返回──→ 正常程序
        （SVC/USER）    （IRQ模式）            （FIQ模式）          （IRQ模式）        （SVC）
```

- FIQ 打断 IRQ：IRQ 模式的 CPSR 被存进 SPSR_irq，切 FIQ 模式处理，完了 `subs pc, lr, #4` 恢复回 IRQ 模式继续。
- IRQ **不能**打断 FIQ：因为 FIQ 的 F 位一旦置位，同时会屏蔽 IRQ（ARM 规定：进入 FIQ 时硬件自动把 I 位也置 1）。处理 FIQ 时连 IRQ 都进不来，保证 FIQ 独吞 CPU。

这些都是 **ARM 处理器的工作模式（Processor Modes）**。ARM 为了处理"正常程序"和"突发事件"，设计了 7 种模式，每种模式有自己的一套寄存器（叫**分组寄存器 banked registers**），尤其是有自己独立的栈指针 r13。前面那段 `stack_setup` 代码里留的 IRQ/FIQ/abort 栈空间，就是给这些模式用的。

## ARM 的 7 种模式

| 模式 | 缩写 | 进入方式 | 用途 |
|---|---|---|---|
| 用户模式 | User | 系统正常状态 | 运行普通应用程序（唯一非特权模式） |
| 系统模式 | System | 由软件切换 | 运行特权操作系统任务 |
| 管理模式 | SVC | 复位 / 执行 SWI 指令 | 操作系统内核、U-Boot 大部分时间的运行模式 |
| **快速中断模式** | **FIQ** | 发生 FIQ 中断 | 响应快速中断 |
| **外部中断模式** | **IRQ** | 发生 IRQ 中断 | 响应普通外设中断 |
| **中止模式** | **Abort** | 内存访问失败 | 处理访存异常（prefetch/data abort） |
| 未定义模式 | Undef | 执行未定义指令 | 处理非法指令 |

## 为什么要分模式？

核心原因是**突发事件会打断正常程序**，打断时必须有一套独立的环境来保存现场，不能破坏被中断程序的运行状态。所以 ARM 给每种异常模式都**复制（bank）了一套物理寄存器**：

```
普通模式:  r13(SP)  r14(LR)  r15(PC)  r0~r12  CPSR
IRQ模式:   r13_irq  r14_irq          r0~r12  CPSR/SPSR_irq   ← 独立的一套！
FIQ模式:   r13_fiq  r14_fiq  r8~r12  CPSR/SPSR_fiq          ← 独立的一套！
Abort模式: r13_abt  r14_abt          CPSR/SPSR_abt          ← 独立的一套！
```

CPU 一进入某种模式，r13、r14 自动切换成该模式私有的那份。所以**每种模式都必须有自己独立的栈**，这就是 `stack_setup` 要分别预留空间的原因——它们彼此不能共用同一个 SP。

## IRQ 和 FIQ：两种中断模式

当外设（如定时器、串口收到数据）请求 CPU 处理时，会通过中断控制器发出中断信号，CPU 被打断：

- **IRQ（普通中断）**：优先级较低，进入 IRQ 模式。大多数外设中断都走这条路。它只有 r13、r14、SPSR 是独立的，r0~r12 和普通模式共用，所以进中断前要先把 r0~r12 压栈保存。
- **FIQ（快速中断）**：优先级更高，**可以打断 IRQ**。除了 r13/r14，它连 r8~r12 都是独立的，现场几乎不用保存就能直接处理，所以"快"。适合对实时性要求极高的场合（如 DMA 传输完成）。

举个例子：U-Boot 串口收到一个字符 → 串口控制器拉高中断线 → CPU 完成当前指令后自动：
1. 切到 IRQ 模式
2. 把返回地址存入 **r14_irq**，当前状态存入 **SPSR_irq**
3. 跳到中断向量表（地址 0x18 处）执行中断服务程序
4. 服务程序用 **r13_irq（IRQ 栈）** 保存现场、处理数据
5. 处理完恢复现场，返回被打断的程序

## Abort：访存"出错"模式

Abort 不是中断，是**异常（exception）**——CPU 发现自己犯了错：

- **Prefetch Abort（取指中止）**：取指令时访问了非法/不存在的内存地址（比如在地址 0x0 没映射代码却去执行）。
- **Data Abort（数据中止）**：读写数据时出问题，比如访问了没初始化/没映射的地址、往只读的 Flash 地址写数据、访问了权限不允许的区域。

进入 Abort 模式后，CPU 用 **r13_abt / r14_abt** 保存现场，跳转到向量表 0x10 处的处理程序。通常处理程序会打印出错地址和信息然后挂起（U-Boot 里常见 `"### ERROR ### Please RESET the board ###"`）。

前面代码里那 **12 字节**就是给这个模式应急压栈用的：Abort 处理一开始要在 r13_abt 上压入几个关键寄存器，如果连这点栈都没留，处理程序自己就会再次出错，陷入死循环。

## 模式切换的硬件机制

每种模式对应 CPSR（当前程序状态寄存器）的低 5 位（模式位 M[4:0]）：

```
CPSR[4:0] = 10000  User     10001  FIQ
            10010  IRQ      10011  SVC
            10111  Abort    11011  Undef
            11111  System
```

- **异常发生时**（中断、abort、复位等）：硬件自动改 CPSR 的模式位 → 切换模式 → 使用新模式的寄存器组 → 跳到对应的向量地址。
- **软件切换**（普通模式间）：用 `msr cpsr_c, #0xD2` 之类的指令直接改模式位（如 U-Boot 初始化 IRQ 栈时临时切到 IRQ 模式设置 r13_irq，再切回来）。

## 串起来看

回到你前面那段 `stack_setup`，现在就能理解全貌了：

```
0x33F8_0000
    U-Boot 代码 ←── CPU 在 SVC 模式运行主流程
  CFG_MALLOC_LEN    堆
  gd 结构
  IRQ 栈 (r13_irq)  ←── 串口/定时器等外设中断时用
  FIQ 栈 (r13_fiq)  ←── 高优先级快速中断用
  12 字节           ←── Abort 异常时 r13_abt 的应急栈
  sp (r13_svc)      ←── 主程序（SVC 模式）的日常栈
```

ARM 的设计思想就是：**每种"身份"（正常执行/被打断/出错了）都有自己独立的一套寄存器和栈**，互不干扰，出问题时能干净地保存现场、处理完再恢复。

# U-Boot 中 gd (global_data) 的构成

## 1. 定义位置

gd 对应的结构体是 `gd_t`（`typedef struct global_data gd_t;`），定义在：

```
include/asm-generic/global_data.h
```

声明与寄存器绑定通过宏完成：

```c
#define DECLARE_GLOBAL_DATA_PTR register volatile gd_t *gd asm("r9")
```

## 2. gd 存放在哪里

为了尽早可用（此时 BSS 可能还没清、malloc 也没初始化），gd 被**放在固定的 CPU 寄存器**里：

| 架构 | 寄存器 |
|------|--------|
| ARM (32位) | **r9** |
| ARM64 | x18 |
| PowerPC | r3 |
| MIPS | k0/k1 |
| x86 | 全局变量（无多余寄存器） |

`DECLARE_GLOBAL_DATA_PTR` 宏在需要访问 gd 的 C 文件头部声明一次即可直接使用 `gd->xxx`。

## 3. 主要成员（按功能分类）

以较新的 U-Boot 版本为例（不同版本字段略有差异）：

**重定位相关**
```c
struct global_data {
    bd_t *bd;                    // 板级信息结构体指针
    unsigned long flags;         // 全局标志位 GD_FLG_*
    unsigned long relocated_ram_top;  // RAM 顶部（重定位后）
    unsigned long relocaddr;     // U-Boot 重定位到 RAM 的起始地址
    unsigned long start_addr_sp; // 重定位后的栈指针
    struct global_data *new_gd;  // 重定位后 gd 的新地址
```

**时钟与速率**
```c
    unsigned int baudrate;       // 串口波特率
    unsigned long cpu_clk;       // CPU 时钟 (Hz)
    unsigned long bus_clk;       // 总线时钟
    unsigned long mem_clk;       // 内存时钟
    unsigned long pci_clk;       // PCI 时钟（如果定义了 CONFIG_PCI）
```

**内存布局**
```c
    phys_size_t ram_size;        // 物理内存大小
    phys_size_t initrd_start;    // initrd 起始物理地址
    phys_size_t initrd_end;
    phys_size_t initrd_size;
    unsigned long loer_end;
```

**设备树 FDT**
```c
    unsigned long fdt_blob;      // 设备树地址（没有则为 NULL）
    const void *fdt_blobp;
    void *new_fdt;               // 重定位后的新 FDT 地址
    unsigned long fdt_size;
    const char *default_fdt_path;
```

**早期 malloc 堆**
```c
    char *malloc_base;           // 早期 malloc 堆起始地址
    char *malloc_limit;          // 堆结束地址
    char *malloc_ptr;            // 当前分配指针
```

**驱动模型 DM**
```c
    struct list_head uclass_root;      // uclass 链表头
    int dm_root_ofnode_f;
    struct devres_stats devres;
    struct udevice *cur_serial_dev;    // 当前串口设备
    unsigned int open;                 // 打开的设备计数
```

**内存管理 lmb（Logical Memory Block）**
```c
    struct lmb lmb;              // 内存块预留/可用区域记录
```

**日志 log**
```c
    ulong log_buf;               // 日志缓冲区地址
    ulong log_buf_size;
    int log_fmt;                 // 日志输出格式
```

**镜像/固件加载**
```c
    ulong image_start;           // 镜像起始地址（如 FIT image）
    ulong image_len;
    char *image_buf;
```

**其他**
```c
    ulong save_addr;             // 保存数据的地址（bootm 用）
    ulong save_size;
    ulong irq_sp;                // IRQ 栈指针
    unsigned long reset_status;  // 复位状态
    unsigned long bitmask;       // 事件/位掩码（如 last_stage）
    char *uart_buf;              // UART 发送缓冲区
    const void *bloblist;        // 启动时传入的镜像列表
    int tee_mmc_fixup;           // TEE MMC 修复标记
};
```

## 4. flags 常用标志位（include/asm-generic/global_data.h）

```c
#define GD_FLG_RELOC          (1 << 0)  // 已重定位到 RAM
#define GD_FLG_DEVINIT        (1 << 1)  // 设备已初始化
#define GD_FLG_SILENT         (1 << 2)  // 静默模式
#define GD_FLG_POSTFAIL       (1 << 3)  // POST 自检失败
#define GD_FLG_POSTSTOP       (1 << 4)  // POST 失败后停止
#define GD_FLG_LOGINIT        (1 << 5)  // 日志已初始化
#define GD_FLG_DISABLE_CONSOLE (1 << 6) // 控制台已禁用
#define GD_FLG_ENV_READY      (1 << 7)  // 环境变量可用
#define GD_FLG_SERIAL_READY   (1 << 8)  // 串口驱动已就绪
#define GD_FLG_DM_PRE_RELOC   (1 << 9)  // 重定位前已初始化 DM
#define GD_FLG_MALLOC_F       (1 << 10) // 早期 malloc 已初始化
#define GD_FLG_SKIP_LL_INIT   (1 << 11) // 跳过低层初始化（热复位时）
#define GD_FLG_VIDEO_READY    (1 << 12) // 视频/帧缓冲就绪
```

## 5. 初始化时机

gd 的生命周期大致是：

1. **汇编启动阶段**（如 `arch/arm/lib/crt0.S` 的 `_start`）：在 SRAM/片上内存中为 gd 预留空间，并设置寄存器（ARM 是 r9）指向它；
2. **board_init_f()**：板级前置初始化，填充 `bd`、时钟、内存大小、FDT 地址、`malloc_base` 等；
3. **relocate_code()**：把 U-Boot 镜像搬到 `relocaddr`，gd 本身也搬到 `new_gd`，r9 更新指向新地址，并置 `GD_FLG_RELOC`；
4. **board_init_r()**：重定位后的 C 环境，完成 DM、环境变量、控制台、日志等初始化。

## 总结

gd 是 U-Boot 启动全程唯一的"全局信息中心"，用一个寄存器指针快速访问，核心内容包括：**板级信息 bd、重定位地址、内存布局、FDT、时钟、早期 malloc 堆、DM 驱动模型链表、lmb 内存预留、日志缓冲**等。它使得在 BSS 清零、堆初始化之前的汇编/早期 C 阶段，就有地方安全地存取全局状态。

# i.MX6ULL 平台 U-Boot 整体启动流程

i.MX6ULL 是 Cortex-A7（ARMv7）架构，和 S3C2440（ARM9）最大的区别是：**现代 U-Boot 采用了 SPL 两级启动结构**，Flash 上存放的是符合 NXP 启动镜像格式的文件。下面按从上电到引导内核的完整顺序梳理。

## 一、总体架构：三个阶段

```
┌─────────────────────────────────────────────────────────────┐
│ 阶段0：Boot ROM（芯片内部固化，96KB，不可修改）                    │
│   上电 → 根据 BOOT_MODE[1:0] 引脚选择启动设备                    │
│   从 SD/eMMC/NAND/QSPI 读取 SPL 到片内 RAM（OCRAM）并运行        │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 阶段1：SPL（u-boot-spl.bin，约 60~100KB）                       │
│   核心任务只有一件：初始化 DDR！                                  │
│   然后从启动设备把完整的 U-Boot（u-boot.img）读进 DDR 并跳转      │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 阶段2：U-Boot 主体（u-boot.img，约 300~500KB）                   │
│   初始化大部分外设（串口、MMC、以太网、环境变量……）               │
│   执行 bootcmd → 加载 zImage 和设备树 → 启动 Linux 内核          │
└─────────────────────────────────────────────────────────────┘
```

**为什么要拆成两级？** 因为 i.MX6ULL 上电时 DDR 还没初始化，而完整 U-Boot 太大（几百 KB）放不进片内 128KB 的 OCRAM。所以先让一个"精简版"（SPL，只含 DDR 初始化必需的代码）跑起来把 DDR 点亮，再加载"完整版"。

## 二、阶段0：Boot ROM 做什么

芯片内部的 Boot ROM 固化在 0x0000_0000 区域，流程完全由 NXP 写死：

1. 读取 `BOOT_MODE[1:0]` 引脚 + `BOOT_CFG[15:0]` 引脚（由开发板拨码开关决定），确定启动设备优先级：SD 卡 / eMMC / NAND / QSPI Flash / USB 串行下载模式。
2. 从选定设备读取**启动镜像头**（IVT + DCD，下面讲）。
3. 把 SPL 复制到 **OCRAM（0x0090_0000，128KB）**，校验通过就跳转到入口地址执行。

**注意：Boot ROM 只负责"加载 SPL"，之后所有的事情都是 U-Boot 的代码。** 如果 Boot ROM 找不到合法镜像（比如 SD 卡没插、镜像烧错偏移），芯片就进入 USB 下载模式（配合 NXP 的 mfgtools 或 uuu 工具烧录）。

## 三、镜像格式：IVT 和 DCD（i.MX 特有）

烧到 SD 卡上的不是裸的 bin 文件，而是 **`u-boot.imx`**（mkimage 工具生成），结构如下：

```
SD 卡偏移 0x400（1KB）处：
┌──────────────────────────────────────┐
│ IVT（Image Vector Table，镜像向量表）   │ ← Boot ROM 找的就是它
│   - 入口地址（entry）                  │
│   - DCD 地址、Boot Data 地址等         │
├──────────────────────────────────────┤
│ Boot Data（镜像大小、加载地址）          │
├──────────────────────────────────────┤
│ DCD（Device Configuration Data）      │ ← 关键！
│   一大串"地址+数据"对，Boot ROM 会按它   │
│   预先配置 CCM（时钟）和 IOMUX，       │
│   为加载 SPL 做好准备                  │
├──────────────────────────────────────┤
│ 实际的 SPL / U-Boot 代码和数据          │
└──────────────────────────────────────┘
```

**DCD 是 i.MX 系列的特色**：Boot ROM 一上电就照 DCD 把时钟、引脚复用先配好。相当于把一部分"底层初始化"提前到了 ROM 阶段，这是 S3C2440 上没有的概念（2440 的 lowlevel_init 全是自己做的）。

## 四、阶段1：SPL 的详细流程

SPL 从 `arch/arm/mach-imx/splash?` 不，入口是 `arch/arm/cpu/armv7/start.S` 的 `_start`，链接地址在 OCRAM（`CONFIG_SYS_TEXT_BASE = 0x00908000`）。

```
_start（arch/arm/cpu/armv7/start.S）
  │
  ├─ reset → 设置异常向量、关中断、CPU 初始化（cp15、L1 cache）
  │
  ├─ lowlevel_init（board 级，mx6ull 上是 weak，实际由 SPL 板级代码实现）
  │     配置 UART、时钟、GPIO 基础状态
  │
  ├─ spl_early_init / board_init_f
  │
  ├─ ★ ddr_init（drivers/ddr/fsl/ 下，mx6ull 用 freescale DDR 控制器驱动）
  │     ├─ 设置 DDR3 的时序参数（从板级头文件 mx6ull_evk.h 读取配置）
  │     ├─ ★ 执行 DDR 校准（calibration，读写测试调整 DLL 延迟）
  │     └─ 完成后 DDR 可用：0x8000_0000 起
  │
  ├─ spl_load_image：再次访问 SD/eMMC，把 u-boot.img 读进 DDR 的
  │     0x8780_0000（CONFIG_SYS_TEXT_BASE，见下）
  │
  └─ jump_to_image_no_args → 跳转 0x8780_0000，控制权交给 U-Boot 主体
```

**SPL 的职责刻意压缩到最小**：不初始化串口以外的外设、不管环境变量、不进命令行。它的代码里有一句经典注释精神——"SPL 越小越好，因为它运行在只有 128KB 的片内 RAM 里"。

## 五、阶段2：U-Boot 主体的详细流程

这才是和你前面看的 S3C2440 代码（虽然文件结构完全不同，但思想一脉相承）对应的"大 U-Boot"。入口 `_start` 在 `arch/arm/cpu/armv7/start.S`，链接地址 0x8780_0000，此时已在 DDR 中运行。

### 5.1 汇编阶段（start.S）

```
_start
  │
  ├─ 设置异常向量表（_reset → vector）
  │
  ├─ cpu_init_cp15：关 MMU/TLB、L2 cache 初始化、branch prediction
  │
  ├─ cpu_init_crit → lowlevel_init（关看门狗、时钟基础配置）
  │
  └─ bl _main → 跳到 arch/arm/lib/crt0.S / SPL 外的 board_init_f
```

注意：**没有重定位！** 因为 SPL 已经把 U-Boot 加载到了正确的链接地址 0x8780_0000，代码从第一条指令起就在"正确的位置"运行。这和 S3C2440"从 0 地址跑再自己复制自己"完全不同。

### 5.2 `board_init_f()`（C 代码，还没用最终栈）

`common/board_f.c`，核心是 **`init_sequence_f[]` 函数指针数组**，逐个执行：

| 步骤 | 函数 | 干什么 |
|---|---|---|
| 1 | `arch_cpu_init` | i.MX6 芯片级初始化（时钟树 CCM 细化配置） |
| 2 | `board_early_init_f` | 板级早期初始化（EVK 上配 GPIO、引脚复用） |
| 3 | `timer_init` | ARM 全局定时器初始化（后续 delay/get_timer 的基础） |
| 4 | `serial_init` | 串口初始化（这就是为什么此时串口开始有输出） |
| 5 | `dram_init` | 设置 `gd->ram_size`（从 512MB 的 DDR 读出实际容量） |
| 6 | `setup_dest_addr` | 计算重定位目标：把 U-Boot 挪到 **DDR 顶端** |
| 7 | `reserve_*` 系列 | 规划内存布局：malloc 区、全局变量 gd、设备树 Blob 预留区、LCD framebuffer 预留区…… |
| 8 | `reloc_fdt` / `setup_reloc` | 算出重定位后各部分的地址 |

**这个阶段的关键产出是"内存规划"**。i.MX6ULL 经典布局（512MB DDR，0x8000_0000 ~ 0x9FFF_FFFF）：

```
0x9FFF_FFFF  ┌──────────────────┐ ← DDR 顶端
             │   重定位后的 U-Boot │  gd->relocaddr（从顶端往下）
             ├──────────────────┤
             │  设备树 Blob 预留区 │  （内核启动参数靠它传递）
             ├──────────────────┤
             │  malloc 堆区       │  64KB 级
             ├──────────────────┤
             │  gd 结构体         │
             ├──────────────────┤
             │  LCD 显存预留区    │  EVK 有屏幕时要预留 framebuffer
             └──────────────────┘
0x8780_0000  ┌──────────────────┐ ← U-Boot 主体当前位置（SPL 加载处）
             │  原始 U-Boot      │  运行完后这块可以被覆盖
0x8080_0000  ├──────────────────┤
             │  （留给 zImage）   │  bootcmd 把内核加载到 0x80800000
0x8300_0000  ├──────────────────┤
             │  （留给设备树 dtb）│  bootcmd 把 dtb 加载到 0x83000000
0x8000_0000  └──────────────────┘ ← DDR 起始
```

### 5.3 重定位 + `board_init_r()`

`board_init_f` 返回后，汇编代码把自己复制到 DDR 顶端（`relocate_code`），清零 BSS，设置新 SP，然后调用 **`board_init_r()`**（`common/board_r.c`），核心是 **`init_sequence_r[]`**：

| 步骤 | 干什么 |
|---|---|
| `env_init` / `env_relocate` | 从 MMC FAT 分区或 RAW 偏移加载**环境变量**（bootcmd、bootargs、ipaddr 等，就是 `printenv` 看到的东西） |
| `serial_initialize` | 串口正式注册 |
| `mmc_initialize` / `stdio_add_devices` | SD/eMMC 驱动初始化（后续能 `fatload`） |
| `eth_initialize` | FEC 以太网控制器初始化（EVK 用 RMII PHY） |
| `stdio_init` | 标准 IO（串口控制台）就绪 |

此时串口上打印出你熟悉的：

```
U-Boot 2016.03-... (Oct 28 2026 - ...)
CPU:   Freescale i.MX6ULL rev1.1 ...
DRAM:  512 MiB
MMC:   FSL_SDHC: 0, FSL_SDHC: 1
Net:   FEC1
Hit any key to stop autoboot:  3
```

### 5.4 `main_loop`：启动内核

倒计时内无按键 → 执行 `bootcmd`。EVK 默认的 bootcmd 逻辑等价于：

```bash
load mmc 0:1 0x80800000 zImage          # 从 SD 卡 FAT 分区读内核
load mmc 0:1 0x83000000 imx6ull-14x14-evk.dtb   # 读设备树
bootz 0x80800000 - 0x83000000           # 启动（无 initrd，- 占位）
```

`bootz` 做的事：校验 zImage 头 → **准备启动参数**（`bootargs` 命令行 + 设备树 + 内存信息写入 r0/r1/r2）→ 关中断、关缓存、关 MMU → 跳转到 zImage 入口 → **Linux 内核接管**。

## 六、和 S3C2440 老 U-Boot 的对照

| 环节 | S3C2440（U-Boot 1.1.6，无 SPL） | i.MX6ULL（U-Boot 2016+，SPL） |
|---|---|---|
| 上电后第一段代码 | Nor Flash/Nand 前 4KB 里的自己 | Boot ROM（芯片固化） |
| DDR 初始化 | `lowlevel_init` 手算寄存器 | SPL 里的 DDR 驱动（含校准） |
| U-Boot 在哪里运行 | 先 Flash 0 地址，自己复制到 SDRAM | SPL 加载到 DDR 0x8780_0000 |
| 是否需要自复制 | 需要（重定位） | 不需要（SPL 已放对位置） |
| 镜像格式 | 裸 u-boot.bin | u-boot.imx（IVT+DCD 头） |
| 启动参数传递 | ATAGS（r2 指向参数列表） | 设备树 dtb（r2 指向 dtb） |
| 初始化框架 | start.S 手写 | init_sequence_f[] / init_sequence_r[] 数组驱动 |

## 七、一句话总结

**i.MX6ULL 的启动链条是：Boot ROM 按拨码开关从 SD 卡读出带 IVT/DCD 头的 SPL 到片内 RAM → SPL 初始化 DDR3 后把完整 U-Boot 加载到 DDR 的 0x8780_0000 → U-Boot 规划内存布局、初始化外设、加载环境变量 → 执行 bootcmd 把 zImage 和设备树读进 DDR → bootz 跳转，Linux 内核接管。** 相比 S3C2440"一把梭"的单级启动，SPL 结构把"点亮 DDR"这个最小任务独立出来，使 U-Boot 主体可以从容地做丰富的驱动和命令行功能。