# Lab10　CS:APP Bomb Lab 第一关

实验九里，你在 `bomb.c` 中读到了 `phase_1(input);`。现在轮到你真正运行并调试它：在 x86-64 Kali 中用 GDB 调试课程提供的 `bomb`，找出能让第一关正常返回的一行输入，并用自己的调试记录解释原因。

在动手调试之前，先确认两件事：**可执行文件 `bomb` 的整体结构是什么**，以及**这个 C 程序怎样从键盘或文件里读入文字**。最后以 GDB 中成功输出第一关通过提示 `Phase 1 defused. How about the next one?` 作为本实验的通关标志。

## 一、先看懂 `bomb.c` 的结构与两种输入方式

### 1.1 `bomb` 与 `bomb.c` 的关系及大体结构

课程仓库的 `homework/Lab10/` 目录下提供了两个文件：

- `bomb`：已经编译好的 Linux x86-64 可执行程序（CS:APP 官方 Bomb Lab 自学版），可以直接在 Kali 中运行和调试。
- `bomb.c`：与实验九相同的主程序 C 源码（中文注释版）。

可执行文件 `bomb` 由 `bomb.c`（以及它通过 `#include "phases.h"` 和 `#include "support.h"` 引入、但未公开源码的关卡实现文件）共同编译链接生成。因此可以直接读 `bomb.c` 看懂主框架，但看不到 `phase_1` 内部的 C 代码——这正是必须用 GDB 反汇编 `phase_1` 的原因。

`bomb.c` 主框架分为三段：

1. **确定输入来源（`main` 开头）**：根据命令行参数个数 `argc` 决定从键盘还是从文件读，结果保存在 `infile` 里。
2. **初始化并打印欢迎语**：调用 `initialize_bomb()`，随后打印两行欢迎语。
3. **六个阶段依次推进**：第一关在 `bomb.c` 中就是下面四行：

```c
input = read_line();             /* 读入一行。 */
phase_1(input);                  /* 用这一行输入运行第一阶段。 */
phase_defused();                 /* 记录通过。 */
printf("Phase 1 defused. How about the next one?\n");
```

一旦第一关通过、打印完提示，程序会立刻继续执行下一行 `input = read_line();` 准备接收第二关输入。如果 `phase_1(input)` 判定输入不对，它会在函数内部直接引爆炸弹并结束程序，永远不会返回到 `main` 执行后面的 `printf`。

### 1.2 C 程序怎样从键盘或文件读入文字

`bomb` 支持两种把外部文字送进程序的方式，对应 `bomb.c` 开头的 `if / else if`：

#### 方式一：从键盘输入（标准输入 `stdin`）

直接启动程序、后面不加参数（GDB 里直接 `run`），此时 `argc == 1`，执行 `infile = stdin;`。程序打印欢迎语后执行 `input = read_line();` 时**停住等待敲键盘**，此时既没有 Kali 提示符也没有 `(gdb)` 提示符。输入一行字符并按回车后，整行文字被读进内存，末尾自动补 `'\0'`，首字符地址赋给 `input`，随后进入 `phase_1(input)`。

#### 方式二：从文件读取（命令行参数 + `fopen`）

在程序名后跟一个文件名（GDB 里是 `run answers.txt`），此时 `argc == 2`，执行 `infile = fopen(argv[1], "r")` 以只读方式打开文本文件。执行 `read_line()` 时**不会停下来等键盘**，而是自动读取文件第一行交给 `phase_1(input)`。当文件只有一行时，第一关通过后第二关再次调用 `read_line()` 发现已读到文件末尾，程序会自动切回键盘等待第二行输入。

| 启动方式（GDB 中） | `argc` | `argv[1]` | `infile` 指向 | `read_line()` 从哪里读第一行 |
| :--- | :--- | :--- | :--- | :--- |
| `run` | `1` | 无 | `stdin` | 停下来等你从键盘输入并按回车 |
| `run answers.txt` | `2` | `"answers.txt"` | 打开的 `answers.txt` | 自动读取文件第一行；文件读完后切回键盘 |

## 二、让程序停在第一关

将课程仓库中的 `homework/Lab10/bomb` 复制到 Kali 的个人工作目录 `~/Lab10/`（`bomb.c` 一并复制方便对照）。在存放 `bomb` 的目录打开终端执行：

```bash
uname -m
chmod +x bomb
gdb -q ./bomb
```

第一条命令显示 `x86_64`。进入 GDB 后执行：

```gdb
set disassembly-flavor intel
break phase_1
run
```

此时使用**方式一（键盘输入）**：欢迎语出现后，光标停在空行等待输入，不会出现 `(gdb)` 提示符。输入一行易辨认的测试文字（如 `test123`）并按回车。程序先通过 `read_line()` 把这行文字读入内存，紧接着调用 `phase_1(input)` 并命中设好的断点，屏幕重新出现 `(gdb)` 提示符。用 `disassemble phase_1` 查看第一关的机器指令，找出它调用的比较函数，以及比较函数返回后决定走向的条件跳转指令。

## 三、推断并验证输入

### 3.1 观察参数与分支，推断通关文字

`disassemble phase_1` 得到的第一关指令如下：

```asm
0x0000000000400ee0 <+0>:  sub  rsp,0x8
0x0000000000400ee4 <+4>:  mov  esi,0x402400
0x0000000000400ee9 <+9>:  call 0x401338 <strings_not_equal>
0x0000000000400eee <+14>: test eax,eax
0x0000000000400ef0 <+16>: je   0x400ef7 <phase_1+23>
0x0000000000400ef2 <+18>: call 0x40143a <explode_bomb>
0x0000000000400ef7 <+23>: add  rsp,0x8
0x0000000000400efb <+26>: ret
```

要点：

1. 实验九中观察参数寄存器时，是在调用比较函数**之前**查看 `rdi`、`rsi`：`rdi` 存放本人输入字符串的首地址，`rsi` 被 `mov esi,0x402400` 赋为对照字符串的地址。
2. `call strings_not_equal` 比较 `rdi` 与 `rsi` 两串，返回值放在 `eax` 里：两串相等时返回 `0`，不等返回非零。紧跟其后的 `test eax,eax` 根据 `eax` 是否为零设置零标志 ZF；`je 0x400ef7` 在 ZF=1（即 `eax == 0`，两串相等）时跳转，跳过 `call explode_bomb` 直接到 `ret` 正常返回 `main`；否则顺序执行 `call explode_bomb` 引爆炸弹。

因此，只要让本人输入与 `0x402400` 处的对照字符串完全一致，`strings_not_equal` 就返回 0，第一关正常返回。

### 3.2 写入 `answers.txt` 并用文件输入验证

得出判断后，采用**方式二（从文件读取）**验证：在 Kali 存放 `bomb` 的同一目录下新建纯文本文件 `answers.txt`，把推断出的一行文字原样写入第一行并保存。

```bash
printf '%s\n' '推断的文字' > answers.txt
cat answers.txt
```

注意：不要在文件里多加外层双引号，也不要在行首行尾多留空格，标点与大小写须与对照文字完全一致。

回到 GDB 会话，重新运行（若询问 `Start it from the beginning? (y or n)`，输入 `y`）：

```gdb
run answers.txt
```

这次程序自动读入 `answers.txt` 第一行，再次停在 `phase_1` 断点。用 `ni` 单步到比较函数返回之后、条件跳转之前，查看用来决定分支的寄存器读数和条件跳转指令，核对自己的预测（图 2），然后 `continue` 继续运行。

### 3.3 确认实验通关的样子

`continue` 之后，终端没有出现任何爆炸提示，而是紧接着打印 `bomb.c` 第 65 行的过关提示：

```text
Phase 1 defused. How about the next one?
```

看到这行字之后，终端光标停在下一行空白处，不会立刻退回 `(gdb)` 提示符——这是因 `answers.txt` 只有一行，第一关已拆解，程序正执行到第二关的 `read_line()`，切回键盘等第二关输入。看到 `Phase 1 defused. How about the next one?` 停在这里就是通关的完整画面（图 3）。截完图后按 `Ctrl+C` 回到 `(gdb)`，输入 `quit`（询问是否结束时输入 `y`）退出。

若 `answers.txt` 内容有误（大小写不对、漏标点或多了空格），`phase_1` 会跳进 `explode_bomb`，打印 `BOOM!!!` 和 `The bomb has blown up.` 后退出。这是本地自学版，引爆不扣分，重新核对 `answers.txt` 后再 `run answers.txt` 即可。

## 四、本人实验记录

姓名及 10 位学号：何健 2026010007

**判断依据**　本人输入字符串经 `read_line()` 读入后，其首地址存放在 `rdi` 寄存器；而 `phase_1` 通过 `mov esi,0x402400` 把位于 `.rodata` 段 `0x402400` 处的对照字符串地址放入 `rsi`，随后调用 `strings_not_equal` 比较这两串。观察反汇编可见比较函数返回后紧跟 `test eax,eax` 与 `je 0x400ef7`：当两串相等时 `strings_not_equal` 返回 0，`test` 使零标志 ZF=1，`je` 跳转越过 `call explode_bomb` 直接 `ret` 返回 `main`，从而打印过关提示。本次运行中本人写入 `answers.txt` 的文字与 `0x402400` 处的对照字符串完全一致，因此 `eax == 0`、`je` 成立，第一关正常返回而未触发爆炸。

**图 1　命中断点**　第一次从键盘输入测试文字后，截下你输入的测试文字和 GDB 停在 `phase_1` 的断点提示。

![输入测试文字后命中第一关断点](imgs/lab10_breakpoint.png)

**图 2　判断分支**　用 `run answers.txt` 重新运行。比较函数返回后，截下用于解释分支的一项实际读数，以及据此决定走向的条件跳转指令。

![比较后的实际读数与条件跳转](imgs/lab10_branch.png)

**图 3　验证通关**　截下 `continue` 命令和随后出现的第一关通关提示 `Phase 1 defused. How about the next one?`（不能包含 `BOOM!!!`）。

![继续运行后出现第一关通过提示](imgs/lab10_phase1.png)

## 五、提交

在个人目录中提交实验报告和三张截图。`bomb`、`bomb.c` 和 `answers.txt` 留在自己的实验环境，无需提交到个人目录。

```text
学号姓名/
└── Lab10/
    ├── Lab10.md
    └── imgs/
        ├── lab10_breakpoint.png
        ├── lab10_branch.png
        └── lab10_phase1.png
```

截图使用 PNG 格式，单张不超过 5 MB。提交前在 Markdown 预览中确认图片可见。PR 标题为 `[学号姓名]Lab10作业提交`。

截止时间为北京时间 **2026 年 12 月 4 日 24:00**（12 月 5 日 00:00）。
