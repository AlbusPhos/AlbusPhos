---
title: "长城杯网数智安全大赛2026 - Keeper"
description: "keeper 以调试器看守 ward，经 INT3 hypercall 进入三层栈式 VM 校验序列号；反推可逆 PRF E 与 ARX 网络解出 flag。"
date: 2026-12-27
author: "AlbusPhos"
category: "Reverse"
subcategory: "Windows Debugger & VM Reverse"
tags: ["reverse", "windows", "debugger", "anti-debug", "vm-obfuscation", "unicorn", "z3", "arx", "feistel"]
difficulty: "Hard"
my_difficulty: "Insane"
event: "长城杯网数智安全大赛2026"
points: 506.35
solves: 1419
first_blood: false
cve: []
vuln_type: []
technique: ["debugger-hypercall-analysis", "custom-vm-reversing", "state-peeling", "z3-symbolic-replay", "arx-inversion"]
---

## Meta Info

### Challenge Statement

> 附件是两个程序：keeper.exe 负责启动并看守 ward.exe，ward.exe 负责读入序列号。请从附件中找出能通过校验的序列号（32 个十六进制字符），程序会给出 flag。
>
> 答案提交：提交程序给出的 flag 串，格式 flag{...}。

最终序列号：`FB3639F552EC442F8D108337D2F01CE4`

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `keeper.exe` | 434688 B | PE32+ executable (console, x86-64, 5 sections) | `c1d69faeffefffce9f0e7407f735b0525dca026b1aeb9615a3d21ca2d5849ab1` | 看守器 + 调试器 + 校验服务端；ImageBase `0x140000000`，入口 `0x140009430` |
| `ward.exe` | 147968 B | PE32+ executable (console, x86-64, 5 sections) | `272aa9eab529de71d3f011beed230edad138735fc1a20640f1ec21255a1d8931` | 前台输入程序；ImageBase `0x140000000`，入口 `0x1400014e0` |

### Local Verification

在真实 Windows 11 x64 环境运行原版程序，向 `keeper.exe` 输入序列号 `FB3639F552EC442F8D108337D2F01CE4`：

```text
serial: flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| file | 5.47 |
| Python | 3.14.11 |
| Unicorn Engine (Python) | 2.1.4 |
| Z3 (Python) | 4.13.3 |
| Wine | 11.0 |

> 最终权威验证环境为真实 Windows 11 x64（原版未修改样本）；Wine 仅用于动态调试路径分析。

### Flag

```
flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

---

## Summary

本题由 `keeper.exe`（看守器/调试器/校验服务端）和 `ward.exe`（输入程序）两个 PE64 程序组成。`keeper.exe` 先启动带固定启动参数 `74d3158834bffad3` 的子副本，子副本以 `DEBUG_ONLY_THIS_PROCESS` 启动 `ward.exe`，捕获 `ward.exe` 的两个 `int3` hypercall：第一个进入核心校验器 `0x140005130`，第二个用派生的 `master` 计算并返回 flag 的两个 64-bit 半段。核心校验在运行时解密一个 0x920 字节自定义栈式 VM，跨 3 个阶段调用 82 次可逆 PRF helper E 与 8 次终态校验 helper F；通过枚举 Stage0 中唯一 1 字节 helper A 参数（256 选 1，唯一 `0x88`）、从 F 约束逐轮反向剥离 E/字节变换、恢复 16 字节最终状态，再逆初始 8 轮 pair-ARX 网络即可得到 32 位十六进制序列号，最终由 `0x140001db0` 的 ARX 混合生成 flag。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["keeper.exe 子副本以 DEBUG_ONLY_THIS_PROCESS 启动 ward.exe"] --> B["ward 读入/规范化序列号，触发两个 int3 stub"]
    B --> C["keeper 分发 hypercall -> 0x140005130 校验器"]
    C --> D["runtime 解密 0x920 字节栈式 VM，执行 3 个阶段"]
    D --> E["Stage0: 256 候选 helper A + F 约束反向剥离 -> S0..S5, S11=0x88"]
    E --> F["Stage1/2: 逆 PRF E 与字节变换 -> S6..S10, S11..S15"]
    F --> G["逆初始 8 轮 pair-ARX 网络 -> serial FB3639...1CE4"]
    G --> H["0x140001db0 ARX 混合 -> flag"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file keeper.exe ward.exe
keeper.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 5 sections
ward.exe:   PE32+ executable for MS Windows 6.00 (console), x86-64, 5 sections
```

- 两文件均由 MSVC 2022（19.43）编译，均只有 5 个节：`.text/.rdata/.data/.pdata/.fptable`，无导出、无资源、无 TLS。
- `keeper.exe` 的 `.rdata` 中 `0x24000..0x5c000` 是约 224 KB 的高熵 VM 字节码/期望表数据。
- 运行时 `keeper.exe` 会先以固定启动参数 `74d3158834bffad3` 再启动一个自身子副本，子副本以 `DEBUG_ONLY_THIS_PROCESS (2)` 启动同目录 `ward.exe` 并进入调试事件循环。
- `ward.exe` 要求 `IsDebuggerPresent()` 非 0（必须由 keeper 启动），读取一行序列号，过滤 `\t \n \r 空格 -` 并把 `a-z` 转大写，剩余必须恰好 32 个字符，然后调用两个 `int3` stub。
- `keeper.exe` 大量监控模块路径（要求来自 `\System32\`）、线程起始地址、调试寄存器、IAT、硬件断点、QPC 计时，并对自身/ward 的 `.text` 做哈希校验。
- 在 Linux/Wine 下运行 `keeper.exe` 时，`ward.exe` 在第一个 `int3` 后被 `DBG_EXCEPTION_NOT_HANDLED` 放回并退出；根因与受限 DACL 下 `hProcess/hThread` 句柄失效有关。

### Decision Reasoning

基于以上信息的方向判断：

- `ward.exe` 的 `IsDebuggerPresent` 检查和 `keeper.exe` 的带参数子进程/调试循环说明这不是普通的单进程验证 → 先静态还原两进程协议与 `int3` hypercall 分发，再定位 `keeper.exe` 中的真正校验函数 `0x140005130`。
- `keeper.exe` 在运行时才解密 VM 解释器区且带大量完整性检查 → 不应 patch 原文件硬改逻辑，而应静态分析解密算法或使用内存/Unicorn 模型还原 VM；Wine 下只适合验证协议与调试路径，最终必须在真实 Win11 上确认。
- VM 有 3 个阶段、82 次 helper E 与 8 次 helper F，且 helper E 被描述为可逆 keyed PRF → 与其爆破 32 位 hex 序列号，不如从 F 终态约束反推 E 输入，再逆初始 16 次 E 构成的 network 得到 4 个 32-bit 初始字。
- 多个独立求解路线（反向剥离、Z3 符号重放、VM lifting、动态插桩）可以互相校验，最终用原版 Win11 程序输出与平台提交结果作为权威结论。

---

## Workflow

### Step 1: 启动链、环境指纹与 `ward.exe` 的 INT3 hypercall

`keeper.exe` 的 `main @ 0x140002cb0` 先解析 ntdll API、做环境检查，然后进入 `0x140006820`：

- 初始 keeper 检查自身参数，若不是带该启动参数的子副本，则通过 `0x140007200` 再启动一个自身副本：

```text
"keeper.exe" 74d3158834bffad3
```

- 带该启动参数的子 keeper 才真正以 `DEBUG_ONLY_THIS_PROCESS (2)` 启动同目录 `ward.exe`，并进入调试事件循环。
- 子 keeper 使用带受限 DACL 的自定义 `SECURITY_ATTRIBUTES` 启动 ward，并监控模块路径、线程来源、调试寄存器、IAT、硬件断点与 QPC 计时；关键报错字符串包括 `keeper.exe: this machine is not one the serial check was made for (Windows 10/11 x64, not emulated).`、`ward.exe: a module from outside System32:` 等。

`0x140003ba0` 收集 8 个环境字段并逐项滚动哈希，期望值为：

```text
[0x1000, 0x9, 0x57, 0x8664, 0x0, 0x6, 0x1, 0x10000]
```

关键哈希值：

```text
env_hash       = 0x684ef9de16394e5f
keeper_text    = 0x18d8fc40ebe9cd29   # 排除 [0x1400216e0, 0x140022000)
ward_text      = 0x561ca791405dcb8b
S0             = env_hash ^ keeper_text ^ ward_text
               = 0x268aa20fbd8d48fd
master / h0    = 0x1fd64099015069f8
```

其中 `master` 由 `S0` 通过 `mix64` 派生，后续 VM 的 E/F helper、round key 和 flag 计算都依赖它。

#### `ward.exe` 输入与两个 INT3 stub

`ward.exe` 的 `main @ 0x140001010`：

1. 调用 `IsDebuggerPresent()`；必须非 0，否则打印 `ward.exe is started by keeper.exe.`，返回 2。
2. 打印 `serial: `，读取一行（最多 0x80 字节），过滤 `\t \n \r 空格 -` 并将 `a-z` 转大写；要求剩余恰好 32 个字符，否则打印 `Invalid serial.`，返回 1。
3. 调用第一个 INT3 stub `0x140016c80`：

```asm
mov r8, rdx                 ; r8 = 0x20
mov rdx, rcx                ; rdx = serial_buf
movabs rcx, 0x0f25c776423f3b9e
int3                        ; VA 0x140016c90
ret
```

keeper 返回 `rax == 1` 才继续。

4. 调用第二个 INT3 stub `0x140016ca0` 两次（`edx=0`、`edx=1`）：

```asm
xor r8d, r8d
mov rdx, rcx                ; index 0/1
movabs rcx, 0xa72a44d6831e5c21
int3                        ; VA 0x140016cb0
ret
```

两次返回值作为 flag 的两个 64-bit 半段；若全为 0 则走 invalid。

5. 打印：

```c
printf("flag{%016llx%016llx}\n", word0, word1);
```

#### keeper 调试循环与 hypercall 分发

子 keeper 的调试循环核心在 `0x1400031f7..0x140003505`：

- `CREATE_PROCESS_DEBUG_EVENT`：保存 `hProcess`、`hThread`、`lpBaseOfImage`、TEB 等全局；调用 `0x140002830` 读取 ward PE，定位 `.text`，扫描两个 INT3 stub 模板并记录地址（正常为 `0x140016c90` 与 `0x140016cb0`）。
- `LOAD_DLL_DEBUG_EVENT` / `CREATE_THREAD_DEBUG_EVENT`：检查路径与线程来源。
- `EXCEPTION_DEBUG_EVENT`：仅接受 `ExceptionCode == 0x80000003`，检查异常地址位于 ward 模块内、该地址字节为 `0xCC` 且等于已登记的两个 stub 地址之一；满足时调用 `0x140001010(exception_address)` 并 `ContinueDebugEvent(..., DBG_CONTINUE)`；第一个加载器初始断点被吞掉，之后未知断点交回 `DBG_EXCEPTION_NOT_HANDLED`。

`0x140001010` 是 INT3 服务分发器：

- 若 `ctx.Rcx == 0x0f25c776423f3b9e`：`ctx.Rdx` 为 ward 栈上的 32 字节序列号指针、`ctx.R8 == 0x20`，调用 `0x140005130(serial_ptr, 0x20, ...)`，返回值写回 `ctx.Rax`。
- 若 `ctx.Rcx == 0xa72a44d6831e5c21`：要求校验通过标志 `0x14006b940 == 1`，以 `master=0x1fd64099015069f8` 调用 `0x140001db0(master, index)`，返回值写回 `ctx.Rax`。
- 最终把 `ctx.Rip` 设为 `exception_address + 1` 跳过 `int3` 后 `SetThreadContext` 恢复执行。

> 两个进程通过 `int3` 异常构成“hypercall”：ward 只负责输入和最终打印，真正的序列号校验和 flag 生成都在 keeper 的调试器侧完成。

---

### Step 2: 核心校验器 `0x140005130` 与自定义 VM

校验器主要步骤：

1. 通过 `ReadProcessMemory` 读取 ward 的 32 字节序列号缓冲，确认指针位于 ward 栈范围。
2. 计算 `S0 = env_hash ^ keeper_hash ^ ward_hash = 0x268aa20fbd8d48fd`，再派生 `master = 0x1fd64099015069f8`。
3. 调用 `0x140005c70()` 解密 VM 解释器区 `[0x1400216e0, 0x140022000)`（0x920 字节）：用 `S0` 派生 48 字节 key 材料，通过 `VirtualProtect` 将区域改为 RW，用自定义 ARX keystream XOR 解密，校验解密后区域哈希为 `0xc0ab41ab26c15e07`；校验结束时再调用一次 `0x140005c70()` 重新加密。
4. 运行 3 个 VM 阶段（正常路径）：

| stage | 字节码 VA | qword 数 | 字节数 | E 索引范围 | F 次数 |
|---:|---|---:|---:|---|---:|
| 0 | `0x1400244e0` | `0x2767` | `0x13b38` | 0..51 | 3 |
| 1 | `0x140038020` | `0x809` | `0x4048` | 52..61 | 2 |
| 2 | `0x14003c070` | `0xa04` | `0x5020` | 62..81 | 3 |

5. 最终检查：三轮 VM 返回值均为 1；`state+0x90 == 0`；`state+0x8c == 0x52`（E helper 共 82 次）；`state+0x89..0x8b == [1, 6, 5]`（三阶段 helper A 次数）；ward/keeper 的 `.text` 哈希未变。
6. 全部通过后，把 32 字节序列号复制到 `0x140069b18`，置 `0x14006b940 = 1`，返回 1。

#### VM 状态对象与跨阶段持久化

VM 状态对象大小 `0x2f0`；调用形式为 `vm_run(state_obj, serial_ptr, bytecode_ptr, bytecode_qword_len, ws_ptr)`。关键字段：

| 偏移 | 含义 |
|---:|---|
| `+0x00..+0x2f` | 6 个 per-stage round key qword |
| `+0x30` | `master = 0x1fd64099015069f8` |
| `+0x38` | 当前 stage 索引（0/1/2） |
| `+0x40` | ws 索引掩码：stage0=`0`, stage1=`0x38`, stage2=`0x2f` |
| `+0x48` | serial 索引掩码：stage0=`0`, stage1=`0x1f`, stage2=`0x14` |
| `+0x50..+0x5f` | 运算方向/条件开关 dwords |
| `+0x60` | 阶段行为标志 |
| `+0x70..+0x80` | 三阶段 helper 演化状态（`0x70/0x78/0x80` 分别为 stage0/1/2 的 helper A accumulator） |
| `+0x88..+0x8b` | helper A 计数（校验 `+0x89..+0x8b = [1,6,5]`） |
| `+0x8c` | helper E 全局计数（最终 `0x52`） |
| `+0x90` | 错误/篡改标志 |
| `+0x94` | helper F 计数；**每个阶段开始时清零** |
| `+0x98` | `S0` |
| `+0xd0..+0x2cf` | 64 个 qword 的工作区 `ws[0..63]` |
| `+0x2d0..+0x2ef` | 32 字节序列号副本 |

**重要细节**：`state+0x94` 在每阶段开始时由 `0x140005666` 清零，因此 stage1/2 的 F 期望值按本轮局部 `g=0..` 计算；同时 `ws[]`、`state+0x70..+0x80` 和 `+0x88..+0x90` 跨阶段保留。

#### VM 解释器与指令集

解释器 `0x1400216e0..0x140022000` 是栈式 VM：32 项 64-bit 操作数栈、8 项调用栈、64 项工作区 `ws[]`，每 32 条指令调用一次 `0x140001ce0` 做反调试检查；字节码指令带链式滚动解码，操作码由 `0x140021f60` 的 32 项跳转表分派。核心语义：

| opcode | 语义 |
|---:|---|
| `0x00` | `SHL`（按 `state+0x54` 决定方向） |
| `0x02` | 解出并压入下一条 qword 立即数；PC += 2 |
| `0x03` | PICK |
| `0x06`/`0x07`/`0x0c`/`0x14`/`0x15`/`0x17` | SUB/OR/ADD/AND/MUL/XOR |
| `0x09` | HALT：弹栈顶 `& 1` 返回 |
| `0x0a`/`0x12`/`0x1b` | 从 `ws[(top ^ mask40) & 0x3f]` 读/写工作区 |
| `0x0b`/`0x0f`/`0x13`/`0x18`/`0x1c` | JMP/CALL/条件跳转/RET |
| `0x0d` | LT/GT（由 `state+0x60` 翻转） |
| `0x11` | 按 `(top ^ mask48) & 0x1f` 读取 serial 字节 |
| `0x16` | 另一方向移位 |
| `0x19`/`0x1d`/`0x1e`/`0x1f` | DROP / ROT3 / SWAP / DUP |
| `0x1a` | HELPER：弹 3 项 `(magic, a1, a2)` 调用 `0x1400015b0`，压回结果 |
| `0x01,0x04,0x05,0x08,0x0e,0x10` | 失败/非法 |

#### 六个 helper（magic A–F）

`0x1400015b0(obj, magic, a1, a2)`：

| 名称 | magic | 作用 |
|---|---|---|
| A | `0x1907221cbcb90249` | 每阶段限次计数；用 `a1 & 0xff` 更新该阶段 accumulator。成功返回 0；最终计数 `[1,6,5]`。 |
| B | `0x0b3159740f9881a8` | 调用 `0x140003a80(obj, stage+1)`，返回与 `a1` 相关的 64-bit hash。 |
| C | `0x8b4999725d563ce4` | 查表返回 4-bit 值（`& 0xf`）。 |
| D | `0x15135035cad05b3f` | 输入 `a1 & 0xf`，返回 ASCII `"0123456789ABCDEF"`，VM 用它线性搜索解码每个输入字符。 |
| E | `0x443a68d9b8308a85` | 核心可逆 PRF；要求 `a2 == obj[0x8c] < 0x52`，调用后 `obj[0x8c]++`。 |
| F | `0x7eda1962be73fa0c` | 校验 `(a1,a2)` 是否等于由 master/stage/`obj+0x94` 计算的期望对；不匹配置 `obj[0x90] |= 1`；`obj[0x94]++`。 |

各阶段调用结构（合法序列号实际运行统计）：

```text
stage0: D(解码 261 次) -> E×16 -> A×1, B×1, C×1 -> 12×(C×1 + E×3) -> F×3
        最终 rv=1, steps=54474, E 调用 52 次, state+0x8c=52

stage1: A×6, B×4 -> 10×(C×1 + E×1) -> F×2
        最终 rv=1, steps=6956, E 调用 10 次 (idx 52..61), state+0x8c=62

stage2: A×5, B×6 -> 10×(C×1 + E×2) -> F×3
        最终 rv=1, steps=11615, E 调用 20 次 (idx 62..81), state+0x8c=82
```

#### 公共常量与 `tail` / `mix64`

后续 helper E/F、round key 与 `master` 派生共用以下 64-bit 常量（除特别说明外运算均 mod 2^64）：

```text
K1   = 0xe7231f665968c88d
C2   = 0x4dc4e84a1c46f4db
K2   = 0x29d0cb2f095bd0a9
Q    = 0x4e148cd86aa377dd
P    = 0x8104ec2efad63ffd
STEP = 0x5cca4a39ea4311

mix64(y):
    prod = P * y                  # 128-bit 乘法
    h = hi64(prod) ^ lo64(prod)
    return h ^ (h >> 41)

tail(x) = mix64((((x >> 38) ^ x) * K2) ^ Q)
```

环境/代码文本哈希另外使用 `INIT=0x617da82e5b8369bf` 与 `C1=0x4d681dffe25cb1ca`；`master = 0x1fd64099015069f8` 由以下公式派生：

```text
master = tail((S0 ^ 0x7fe987048a88fc22) * K1 + C2)
```

#### 核心 helper E：可逆 keyed PRF

Helper E（`0x443a68d9b8308a85`，底层 `0x140003520`）输入 `(obj, E_magic, a1=x, a2=idx)`：

1. 按 `idx` 分类：`idx < 0x10 -> cat 0`；`0x10 <= idx < 0x34 -> cat 1`；`0x34 <= idx < 0x3e -> cat 2`；`idx >= 0x3e -> cat 3`。
2. `key1`（`fcn 0x140003a80(obj, cat)`）：

```text
TABLE3A = [
  0xce9bc63efe66c38e,
  0xa64f91c987666283,
  0x0f6af31fac344a04,
  0x52282fce1eb77558
]

cat == 0: u = master ^ TABLE3A[0]
cat > 0 : u = obj[0x68 + 8*cat] ^ TABLE3A[cat] ^ master

key1 = tail((u * K1 + C2) mod 2^64)
```

3. `key2 = tail(((idx * 0xffd0018fa60fed95 + 0xbd1b05562dc53207 + key1) * K1) mod 2^64)`。
4. 由 `key1` 构造 256 字节置换 `S = make_sbox(key1)`：

```text
ks = ((key1 ^ 0xfe393e7b650d9a55) * K1 + 0x4e21b294563137ec) mod 2^64
S = identity(0..255)
for j = 1..255:
    rem = tail(ks + (j-1) * STEP) mod (j+1)
    swap value j with value rem in S   # 对整个值域做值交换
```

5. 三轮字节置换/ARX 变换：

```text
r13  = (ROR64(key2 ^ 0x8e307b71bd56b899, 0x3c) | 1)
odd2 = (ROR64(key2 ^ 0x8efd7592fa5a3eb9, 0x36) | 1)

x = arg2 ^ ROL64(key2, ((idx % 3) * 5) & 63)

for r = 0, 1, 2:
    rot = (r * 0x1d - (idx % 3) * 0x1e + 0x16) & 0x3f
    rb  = ROL64(key2, rot) ^ x
    y   = apply_byte_sbox(S, rb)       # 每个字节查 S
    if r < 2:
        y = (y * r13) mod 2^64
        y = ((((y >> 56) ^ y) * odd2) + ROL64(key2, 8*(r+1))) mod 2^64
    x = y

return (key2 + x) mod 2^64
```

逆运算为：`x = out - key2`，逆序 `r=2,1,0`，先逆 `r<2` 的乘法/折叠，再应用 `S^{-1}` 和 XOR，最后 XOR 初始的 `ROL64(key2, ...)`。`S` 是双射，且 `x ^ (x >> 56)` 是 involution，所以 E 对 `arg2` 完全可逆。该正向/逆向实现与 Unicorn 直接调用 `0x1400015b0` 逐一验证（idx 覆盖 `0,5,15,16,22,51,52,61,62,70,81`），输出全部一致且逆运算能恢复原始 `arg2`。

#### Helper F 的期望对（已验证）

```text
e1 = tail(master*K1 + (offset+2*g)*STEP   + C2) ^ QWORD[F_table + 16*g]
e2 = tail(master*K1 + (offset+2*g+1)*STEP + C2) ^ QWORD[F_table + 16*g + 8]
```

其中 `tail` 使用前文公共常量与 `mix64` 定义。

其中 `offset = [0xa0,0xa8,0xb0]`，表基址 `[0x140024400, 0x140024430, 0x140024450]`。由于每阶段开始前 `state+0x94` 清零，正确的期望对为：

| stage | g | expected a1 | expected a2 |
|---|---:|---|---|
| 0 | 0 | `0xa94563e500ee6552` | `0x7df87ba42492cd45` |
| 0 | 1 | `0x0dfd2fa3c70c0de4` | `0x6ae8ab23a471501c` |
| 0 | 2 | `0x00000000007e1ee5` | `0x0000000000000000` |
| 1 | 0 | `0x63cffde77bc6645f` | `0x87da668b26f66557` |
| 1 | 1 | `0x0d83b7b8333136f0` | `0x1de619b08c910d57` |
| 2 | 0 | `0xf49f11dec5831ea9` | `0xb3ad03276749e804` |
| 2 | 1 | `0xe3e707b517889d7a` | `0x8d0dd767062bf536` |
| 2 | 2 | `0xc9682d44e4fdc8c5` | `0xa03ffa39a2be41e1` |

> 早期分析曾错误地把 stage1/2 的 `g` 按跨阶段连续值计算；实际 `0x140005130` 每阶段重置 `+0x94`，上表是直接调用 F helper 验证后的正确值。

---

### Step 3: 基础验证路线（Wine、Win11、Unicorn）

#### Wine 下的调试句柄问题与 ptrace 绕过

在 Linux/Wine 下运行原版 `keeper.exe` 时，ward 打印 `serial: ` 后执行 `int3 @ 0x140016c90`，keeper 却以 `DBG_EXCEPTION_NOT_HANDLED` 放回，ward 异常终止，退出码 3。根因：

1. keeper 以带受限 DACL 的自定义 `SECURITY_ATTRIBUTES` 启动 ward：当前用户对 ward 进程仅 `0x101001` 权限，对线程仅 `0x100801` 权限；只有 SYSTEM/Administrators 有全权限。
2. Wine 在该受限 DACL 下，`CREATE_PROCESS_DEBUG_EVENT` 提供的 `hProcess/hThread` 为 0；keeper 又关闭了 `CreateProcessW` 返回的 `PROCESS_INFORMATION.hProcess/hThread`；后续 `OpenProcess(PROCESS_ALL_ACCESS)` / `OpenThread(THREAD_ALL_ACCESS)` 被 DACL 拒绝（错误 5）。
3. `0x140002830` 无法读取 ward PE，stub 地址未登记，INT3 不被识别。

运行时绕过（不改磁盘样本）：在子 keeper 调用 `CreateProcessW(ward)` 返回后、关闭 `PROCESS_INFORMATION` 之前，用 `ptrace` 注入 trampoline 到 `0x140022600`，将 `[rsp+0x68]/[rsp+0x70]` 的有效 `hProcess/hThread` 写入 `0x14006b8e0/0x14006b8e8` 并跳过两次 `CloseHandle`；同时 NOP 掉 `0x140003282/0x14000328d` 两处覆写全局的写入。绕过结果：

```text
hProcess = 0x5c (有效)
hThread  = 0x60 (有效)
size     = 0x29000
stub1    = 0x140016c90
stub2    = 0x140016cb0
```

此时输入 32 个 `0`（或 32 个 `A`），ward 会从 exit 3 变成正常打印 `Invalid serial.`，证明 INT3 服务已被调用并进入 `0x140005130`。

> Wine bypass 虽然能触发 INT3 服务，但对正确最终序列号仍返回 `Invalid serial.`：Wine 下环境字段/哈希材料与真实 Win10/11 不一致，导致 VM 的 F 期望表不同。因此 Wine bypass 只用于验证 INT3 服务协议和调试路径，正确性必须用真实 Win11 验证。

#### 真实 Windows 11 验证（权威）

将原版 `keeper.exe`/`ward.exe` 复制到 Windows 11 x64 虚拟机同一目录，输入：

```text
FB3639F552EC442F8D108337D2F01CE4
```

原版程序未做任何补丁，实际输出：

```text
serial: flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

#### Unicorn / Python faithful VM 验证

对正确序列号运行完整 3 阶段 Python VM：

```text
=== stage 0 rv 1 steps 54474 fail None
  counters88: [0, 1, 0, 0, 52, ...] 90 0
  F:
   (0xa94563e500ee6552, 0x7df87ba42492cd45, 1)
   (0x0dfd2fa3c70c0de4, 0x6ae8ab23a471501c, 1)
   (0x00000000007e1ee5, 0x0000000000000000, 1)

=== stage 1 rv 1 steps 6956 fail None
  counters88: [0, 1, 6, 0, 62, ...] 90 0
  F:
   (0x63cffde77bc6645f, 0x87da668b26f66557, 1)
   (0x0d83b7b8333136f0, 0x1de619b08c910d57, 1)

=== stage 2 rv 1 steps 11615 fail None
  counters88: [0, 1, 6, 5, 82, ...] 90 0
  F:
   (0xf49f11dec5831ea9, 0xb3ad03276749e804, 1)
   (0xe3e707b517889d7a, 0x8d0dd767062bf536, 1)
   (0xc9682d44e4fdc8c5, 0xa03ffa39a2be41e1, 1)
```

`0x140001db0` 的 flag 变换经 Python 重实现与 Unicorn 实际执行对照一致：对最终序列号得到 `word0 = 0xa302c4dbc70614d9`、`word1 = 0x3aa8f20c7802ce8e`，拼接为 `flag{a302c4dbc70614d93aa8f20c7802ce8e}`。

---

### Step 4: 求解路线 E — 三轮状态反向剥离

最终 16 字节状态定义为：

```text
S[0..15] = b0 2f 0d 6f 48 c0 cb a0 99 a3 f5 88 e0 0c 53 da
X0 = 0x6f0d2fb0   Y0 = 0xa0cbc048
X1 = 0x88f5a399   Y1 = 0xda530ce0
```

Stage0 的 helper A 参数为 `S[11] = 0x88`；Stage1 的 6 次 helper A 参数依次为 `S[0..5]`；Stage2 的 5 次 helper A 参数依次为 `S[6..10]`。这是跨阶段交叉验证的关键。

#### Stage0：256 候选 helper A + 12 组反向剥离

Stage0 的 F 检查：

```text
F0 = (e0_11, ws3_11)
F1 = (ws6_11, ws8_11)
F2 = (ws9_11, 0)

e0_11   = 0xa94563e500ee6552
out3_11 = 0x7df87ba42492cd45
H_11    = 0x0dfd2fa3c70c0de4
```

`ws8/ws9` 是 H 顶部字节的移位寄存器，固定了前 11 组 H 的高字节：

```text
TOPS = [7e, 1e, e5, 6a, e8, ab, 23, a4, 71, 50, 1c]
```

Stage0 的 helper A 只有 1 次调用，参数为 1 字节 `b`。它按 helper A 规则更新 `obj+0x70`：

```text
rawA(b) = tail((((b ^ K0) * K1 + C2) mod 2^64))
# K0 = 初始 obj+0x70 值 = master ^ 0x6814410050b60242
```

`rawA` 影响 category-1 的 E key1。枚举 `b = 0..255`，对每个候选执行 Stage0 反向剥离，只有 `b = 0x88` 同时满足所有组一致性、F0/F1/F2 终态和 E16 前向校验。对应：

```text
key1_cat1 = 0x60da060182228d53
B_helper(0x88) = 0x7abb7182c7718887   # 与反向剥离得到的 A_0 一致
```

记第 g 组（g=0..11）三个 E 调用输出为 `e0_g,e1_g,e2_g`，共同输入为 `a_g`，E 索引为 `16+3g,17+3g,18+3g`。Stage0 后 6 组（g=6..11）的 `ws3` 递推：

```text
out3_g = fold20( (e1_g ^ ((out3_{g-1} << 8) | x_g)) + ROL64(e0_g, 11) )
fold20(X) = X ^ (X >> 20)
```

反向剥离关键步骤（用 `TOPS` 恢复高字节）：

```text
a_g    = E_{16+3g}^{-1}(e0_g)
e1_g   = E_{17+3g}(a_g)
e2_g   = E_{18+3g}(a_g)

X      = inv_fold20(out3_g)
Y      = ((X - ROL64(e0_g,11)) mod 2^64) ^ e1_g
out3_{g-1} = ((a_g & 0xff) << 56) | (Y >> 8)

Z      = H_g ^ e2_g
e0_{g-1} = ((Z & 0xff) << 56) | (a_g >> 8)
H_{g-1}  = (TOPS[g-1] << 56) | (Z >> 8)
```

在 `g=6` 的边界处进入前 6 组（g=0..5）反推：

```text
e0_5 = out3_5
# 对 g=5..0 依次反推：
Z       = H_g ^ e2_g
topA_g  = Z & 0xff
H_{g-1} = (TOPS[g-1] << 56) | (Z >> 8)   # g>0 时；g=0 时要求 Z>>8 == 0

X       = inv_fold11(A_{g+1})            # fold11(X)=X^(X<<11)
W1      = ((X - ROR64(e0_g,6)) mod 2^64) ^ e1_g
A_g     = (topA_g << 56) | (W1 >> 8)
# 若 g>0：
e0_{g-1} = ((W1 & 0xff) << 56) | (a_g >> 8)
```

`g=0` 还要求 `W1 & 0xff == 0` 并校验 `e0_0 == E16(a_0)`。唯一 `b=0x88` 候选的 Stage0 12 组中间值：

```text
g   a_g                e0_g                e1_g                e2_g                H_g                 out3_g
0   00000000000000c7   c46cf030ff8ea7fd   ad26ce4f806193ef   7e7525e471c2dbb2   7e7525e471c2dbc8   -
1   6cf030ff8ea7fd19   f8350393aa43f2aa   8e487dd4be5f0a32   6b1d0ad9f2f7e0d7   1e38eea8302c2892   -
2   350393aa43f2aa78   5f6eb6623b11efc3   ba7aae8e37e29f7b   ddedccccdfad9c33   e50364fcf3850e90   -
3   6eb6623b11efc349   2bbf5d981a45da02   52f59e8edf05353d   6980c5dc9f9ada68   6ae4392f1a944abd   -
4   bf5d981a45da023b   90d744b1ce44839c   aeb9c334cf0c4f73   0c7998cb990d163d   e840b7d10d47abb6   -
5   d744b1ce44839c8c   0c89ff69c9ffa751   3e81d4ebc2ea90f2   eb7231adfa3a04d9   abc5e0a0bd91b2f5   0c89ff69c9ffa751
6   c26710b6d20cff0c   fc6d1cb23ca43d6d   7a9743723d8d273d   e6c67f342e1fa2e8   2326df89bfad578e   5c4db9643fdfe852
7   6d1cb23ca43d6d5c   b80406c620942982   5402e9e756001f3a   82c155f9f68525d5   a41edc465bd2ab29   39f1bd4230d9b062
8   0406c62094298239   9978a38266b1b6ff   c88189ab2c97247f   6fea4c7351c4b24e   71360a28836f9bf6   fe58d1340f325b99
9   78a38266b1b6fffe   71eca3b663916e67   202e145194c03808   66845321d86f86ec   508e7ba2b7f47075   de1cde9aff396e24
10  eca3b663916e67de   708c069377028e4c   2721fa84228bdb0d   929023b35f5c228a   1ceb8104ab2c57fb   9c33f5f00f9b51d5
11  8c069377028e4c9c   a94563e500ee6552   612ca47bab7b37e6   e67c2b08eb5bf694   0dfd2fa3c70c0de4   7df87ba42492cd45
```

从 Stage0 字节变换逆运算得到 `S0..S5 = b0 2f 0d 6f 48 c0`，以及 helper A 直接得到 `S11 = 0x88`。

#### Stage1：反推 S6..S10

Stage1 的 6 次 helper A 参数为 `S0..S5 = [b0,2f,0d,6f,48,c0]`，E helper 的 category-2 key1 由 `state+0x78` 的 helper A accumulator 派生（共 10 次 E 调用，idx 52..61）：

```text
K_acc_s1 = 0x3cfeb142f370adb6
key1_s1  = 0xebfd71b1a9125845
```

Stage1 F 对：

```text
F0 = (0x63cffde77bc6645f, 0x87da668b26f66557)
F1 = (0x0d83b7b8333136f0, 0x1de619b08c910d57)
```

E 索引为 52..61。前 5 组使用 `f1blk(e) = e ^ ROL64(e,30) ^ (e * 0x8851a44c891bf5e3 mod 2^64)`；后 5 组使用 `f2blk(e) = e ^ ROL64(e,45) ^ (e * 0x671270f2ac1373f3 mod 2^64)`。从最终 F 状态出发按窗口偏移逐项逆 E 并检查 F0/F1，恢复出 10 个字节注入：

```text
x[0..9] = 36 13 ec e7 98 95 9d d9 37 a9
```

Stage1 每轮通过 C helper 返回值 `c_g` 选择状态字节 `S[6+c_g]`，再经过固定的 8-bit 双射；Z3 符号执行提取两段映射及索引顺序：

```text
ORDER1 = [10, 9, 7, 6, 8]     # x[0..4]
ORDER2 = [8, 10, 6, 7, 9]     # x[5..9]
```

对 `x[0..9]` 应用对应的逆映射，得到：

```text
S6..S10 = cb a0 99 a3 f5
```

#### Stage2：反推 S11..S15

Stage2 的 5 次 helper A 参数为 `S6..S10 = [cb,a0,99,a3,f5]`：

```text
K_acc_s2 = 0xc2643530103cc536
key1_s2  = 0x52074c7198cb8048
```

Stage2 F 对：

```text
F0 = (0xf49f11dec5831ea9, 0xb3ad03276749e804)
F1 = (0xe3e707b517889d7a, 0x8d0dd767062bf536)
F2 = (0xc9682d44e4fdc8c5, 0xa03ffa39a2be41e1)
```

E 索引为 62..81，10 轮、每轮 2 次 E。状态窗口使用两个累加器：

```text
KA = 0x4cd6ad94dae0128b
KB = 0x966123099c27d537

accA_fwd(w12,e,f) = ((w12 + ROL64(e,20)) ^ (f*KA) ^ ROL64(f,61)) mod 2^64
accB_fwd(w14,e,f) = (((w14 ^ ROL64(e,4)) + (f*KB)) ^ ROL64(e,18)) mod 2^64
```

从 F0/F1/F2 最终值反推窗口与 E 逆，得到 Stage2 的 10 个输入字节：

```text
x[0..9] = 04 0d 62 e0 a6 6a b2 5e cb 39
```

Stage2 C helper 返回值序列为 `C_ret = [4, 1, 2, 3, 0, 1, 2, 4, 3, 0]`；每轮由 C 返回值 `c_g` 选择状态字节 `S[11+c_g]`，前 5 轮经过固定 8-bit 双射 `FWD_A`，后 5 轮经过 `FWD_B`，索引映射为 `ORDER = 11 + C_ret`：

```text
ORDER = [15, 12, 13, 14, 11, 12, 13, 15, 14, 11]
```

逆变换并利用重复槽位交叉验证：

```text
S11..S15 = 88 e0 0c 53 da
```

其中 `S11 = 0x88` 与 Stage0 的 helper A 字节一致，三轮反推链路闭合。

#### 初始 16 次 E 调用：逆 8 轮 pair-ARX 网络

合并三轮恢复的 16 字节 `S = b0 2f 0d 6f 48 c0 cb a0 99 a3 f5 88 e0 0c 53 da`，记为 `X0=0x6f0d2fb0, Y0=0xa0cbc048, X1=0x88f5a399, Y1=0xda530ce0`。

Stage0 开头的 16 次 E 调用（E0..E15，均属 category 0，E key1 固定）是一个 8 轮交替更新网络：

- 初始 4 个 32-bit 字来自序列号的 4 个 little-endian 字：`w0,w1,w2,w3`；
- 初始 X 对 `(X0,X1) = (w0,w2)`，Y 对 `(Y0,Y1) = (w1,w3)`；
- 第 r 轮（r=0..7）只更新其中一个 pair，E 索引为该轮的 `2r, 2r+1`，且 E 的输入来自**另一个** pair：
  - r 偶数：以 Y 对 `(Y0,Y1)` 为 E 输入，更新 X 对 `(X0,X1)`；
  - r 奇数：以 X 对 `(X0,X1)` 为 E 输入，更新 Y 对 `(Y0,Y1)`；
  - 设本轮更新的 pair 为 `(a,c)`，另一 pair 为 `(pair0,pair1)`，计算：

```text
r_even = E_{2r}(pair0) & 0xffffffff
r_odd  = E_{2r+1}(pair1) & 0xffffffff
c' = ((c ^ r_odd) + r_even) mod 2^32
a' = ROL32(a ^ r_even, p_r) ^ ROR32(c', q_r)
```

  - 旋转表：

```text
r:     0   1   2   3   4   5   6   7
p_r:   1  23  13   3  25  15   5  27     # (1 - 10r) mod 32
q_r:   5  15  25   3  13  23   1  11     # (5 + 10r) mod 32
```

- 该更新对 `(a,c)` 完全可逆：

```text
old_c = ((c' - r_even) mod 2^32) ^ r_odd
old_a = ROR32(a' ^ ROR32(c', q_r), p_r) ^ r_even
```

按 r=7..0 依次逆推，得到初始 4 个字：

```text
w0 = 0xf53936fb
w1 = 0x2f44ec52
w2 = 0x3783108d
w3 = 0xe41cf0d2
```

按 little-endian 打包：`FB 36 39 F5 52 EC 44 2F 8D 10 83 37 D2 F0 1C E4`，即序列号：

```text
FB3639F552EC442F8D108337D2F01CE4
```

前向重放 8 轮验证：

```text
forward  (X0,X1,Y0,Y1) = [0x6f0d2fb0, 0x88f5a399, 0xa0cbc048, 0xda530ce0]
expected (X0,X1,Y0,Y1) = [0x6f0d2fb0, 0x88f5a399, 0xa0cbc048, 0xda530ce0]
# 按 (X0,Y0,X1,Y1) 打包的 state bytes = b02f0d6f48c0cba099a3f588e00c53da
```

路线 E 最终验证：真实 Win11 原版 keeper 输出 `serial: flag{a302c4dbc70614d93aa8f20c7802ce8e}`；三轮 Python VM 均 `rv=1`、所有 F 对返回 1、`state+0x90=0`、`state+0x8c=82`、helper A 计数 `[1,6,5]`；离线 `0x140001db0` 得到 `idx0=0xa302c4dbc70614d9`、`idx1=0x3aa8f20c7802ce8e`。

---

### Step 5: 路线 F 独立验证与其余路线 A–D 概览

路线 F 独立重写关键环节，与路线 E 得到完全一致的 serial 和 flag：

- 独立 Stage0 256-way peel：先计算 `rawA[0..255]` 表，对每个 `b` 执行完整 12 组剥离并检查 F 值、H 插入字节与 E16 前向一致性，唯一 survivor 同样为 `helper A byte = 0x88`，`key1_cat1 = 0x60da060182228d53`，`B_helper(0x88) = 0x7abb7182c7718887`。
- Stage2 字节变换的 Z3 符号重放：从 VM 指令 trace 出发，把 C helper 返回值/相关输入符号化为 8-bit/64-bit Z3 bitvector，逐条模拟栈机 opcode 得到写入 `ws[1]` 的表达式，并枚举 0..255 确认是双射；两段变换表达式为（下式中 `S` 表示该轮符号化的 8-bit 输入字节）：

```text
round 0..4 : 39 * Concat(31 + Concat(~S[4], S[3], ~S[2:1], S[0]),
                         Extract(7,5,159 + Concat(S[7:6], ~S[5:4],
                                                  S[3], ~S[2:1], S[0]))) mod 256

round 5..9 : 127 * Concat(49 + Concat(~S[6:3], S[2], ~S[1], S[0]),
                          Extract(7,7,177 + Concat(S[7], ~S[6:3],
                                                   S[2], ~S[1], S[0]))) mod 256
```

  对 `x[0..9] = 04 0d 62 e0 a6 6a b2 5e cb 39` 逆映射得到 `S11..S15 = 88 e0 0c 53 da`，重复索引解码一致且 `S11=0x88` 与 Stage0 交叉验证。
- Stage1 字节映射符号提取：`ORDER1 = [10,9,7,6,8]`、`ORDER2 = [8,10,6,7,9]`，`x[0..9] = 36 13 ec e7 98 95 9d d9 37 a9` → `S6..S10 = cb a0 99 a3 f5`。
- 初始网络独立逆推：按 r=7..0 执行 `invert_lane`，用 `Elow(idx,x)` 重算 E 低 32 位，得到 `w0..w3 = 0xf53936fb 0x2f44ec52 0x3783108d 0xe41cf0d2`，`SERIAL = FB3639F552EC442F8D108337D2F01CE4`，前向校验一致。

其余路线 A–D 也从不同角度独立完成端到端求解并均在真实 Win11 上验证通过，恢复出的 16 字节状态完全一致：

| 路线 | 核心独立手段 | 真实 Win11 |
|---|---|---:|
| A | 256 Hcat 枚举、字节流递推、分步求解、4-block Feistel 逆推 | 通过 |
| B | 程序化 VM lifting、符号求逆、双 lane Feistel | 通过 |
| C | 动态 bytecode 注入提取分段字节变换表、精确反推 | 通过 |
| D | 完整初段 Feistel、`xb`/Stage1/Stage2 字节变换公式还原 | 通过 |
| E | 三轮状态反向剥离、Stage2 窗口/累加器反推 | 通过 |
| F | 独立 Stage0 peel、Z3 符号重放、初始网络逆推 | 通过 |

六条路线一致恢复：

```text
16 字节状态: b0 2f 0d 6f 48 c0 cb a0 99 a3 f5 88 e0 0c 53 da
初始四字:    f53936fb 2f44ec52 3783108d e41cf0d2
Serial:      FB3639F552EC442F8D108337D2F01CE4
Flag:        flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

> 其余独立实现细节：
>
> - **路线 A 的 4-block Feistel**：`serial` 的 16 字节按 LE 组成 `[A,B,C,D]`，每块计算 `p=E[4k](B), q=E[4k+1](D)`，更新 `Cp=((C^lo32(q))+lo32(p)) mod 2^32`、`Ap=ROTL32(A^lo32(p),r1)^ROTL32(Cp,r2)`；再用 `r=E[4k+2](Ap), s=E[4k+3](Cp)` 计算 `Dp=((D^lo32(s))+lo32(r)) mod 2^32`、`Bp=ROTL32(B^lo32(r),r3)^ROTL32(Dp,r4)`；旋转常量 4 个 block 分别为 `(1,27,23,17)`、`(13,7,3,29)`、`(25,19,15,9)`、`(5,31,27,21)`。
> - **路线 D 的 Stage1/2 字节变换**：`T_A(x)=((ROR8(x,1)^0xB9)*0x59+0xEB)&0xff`、`T_B(x)=((ROL8(x,1)^0xDB)*0x39+0xED)&0xff`、`TA2(x)=(ROL8(((x^0x36)+0x9F)&0xff,3)*0x27)&0xff`、`TB2(x)=(ROL8(((x^0x7A)+0xB1)&0xff,1)*0x7F)&0xff`。
>
> 这些独立实现进一步排除了单一路径中的公式或工具误差。

---

### Step 6: 最终 Flag 生成与平台提交

`0x140001db0` 以 `master = 0x1fd64099015069f8` 和 `index = 0/1` 调用：

1. 由 master 派生四个 64-bit 常量：

```text
base = (master ^ 0xc1d1bcc12b6edd80) * K1
r11 = tail(base + 0x4e21b294563137ec) = 0xae89668b69c1f0c4
rbx = tail(base + 0x4e7e7cde901b7afd) = 0xabe15f3db33e9fe9
rsi = tail(base + 0x4edb4728ca05be0e) = 0xf29b1ec26462545b
r14 = tail(base + 0x4f38117303f0011f) = 0x5abd023dff9543a2
```

2. 解析 `0x140069b18` 的 32 个 hex 字符：前 16 个为 `n1`，后 16 个为 `n2`。
3. 执行 ARX 混合（全部为 64-bit 运算）：

```text
rcx = ROR64(r11 ^ n2, 0x2f) + n1
rdx = ROR64(rbx ^ rcx, 7) + n2
rax = ROR64(rsi ^ rdx, 0x2f); rcx += rax
rax = ROR64(r14 ^ rcx, 0x2f); rax += rdx
r11 = ROR64(r11 ^ rax, 0x1c); rdx = r11 + rcx
rbx = ROR64(rbx ^ rdx, 5);    rcx = rbx + rax
rsi = ROR64(rsi ^ rcx, 0x3d); r8  = rsi + rdx
r14 = ROR64(r14 ^ r8, 1);     rdx = r14 + rcx

index == 0 -> 返回 r8
index == 1 -> 返回 rdx
```

对合法序列号得到 `index 0 -> 0xa302c4dbc70614d9`、`index 1 -> 0x3aa8f20c7802ce8e`，因此 `ward.exe` 打印：

```text
flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

平台提交接口返回 `is_pass: true`、`score: 875.29`、`is_duplicate: false`：

```json
{
  "code": "AD-000000",
  "message": "",
  "detail": "",
  "timestamp": 1798316744.120265,
  "data": {
    "is_pass": true,
    "score": 875.29,
    "is_duplicate": false
  }
}
```

---

### Complete Solution

```text
Serial: FB3639F552EC442F8D108337D2F01CE4
Flag:   flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

#### Execution Result

```text
serial: flag{a302c4dbc70614d93aa8f20c7802ce8e}
```

---

## Reflection

本题把调试器反调试、双进程 hypercall、运行时自解密 VM、可逆 keyed PRF 与多阶段状态机组合在一起，难点不在单个算法，而在于坚持用可验证的约束反推，并让多条独立路线互相对账。

几个关键踩坑与纠偏：

1. **F 计数器每阶段清零**：`state+0x94` 由 `0x140005666` 在每个阶段开始前置 0。最早静态笔记曾把 stage1/2 的 F 期望按跨阶段 `g` 连续计算，得到错误期望对；后续通过实际调用 helper F 修正为 `g=0..` 并验证。
2. **helper E 的 category-1 密钥依赖 1 字节 accumulator**：Stage0 只有一个 helper A 调用，因此可以 256 路枚举，且每个候选都能用 E 逆函数快速检验，这是整题能够离线快速解出的关键。
3. **Wine 绕过不能作为正确性判据**：Wine 下 DACL/ptrace 绕过可以正常触发 INT3 服务并区分非法输入，但对正确序列号仍输出 `Invalid serial.`；原因是 Wine 的环境字段/哈希材料与真实 Win10/11 不一致，导致 VM 的 F 期望表不同，最终必须用真实 Win11 验证。
4. **不要混淆测试向量与答案**：`0123456789ABCDEF0123456789ABCDEF` 经 `0x140001db0` 会得到 `flag{86ff94ac07d73291c7458633d270d5c8}`，但该序列号没有通过校验，不是答案。
5. **跨阶段 `ws[]` 持久化**：Stage0 产生的 `ws[20..23]`、`ws[32..47]`、`state+0x70..+0x80`、`+0x88..+0x90` 会被 Stage1/2 继续使用；每阶段只重置部分字段（含 `+0x94`），不能把三个阶段当作完全独立函数。
6. **六条独立路线的交叉一致性**：A/B/C/D/E/F 使用不同的提升、枚举、反推与符号/动态方法，最终都给出同一 16 字节状态、同一初始四字、同一 serial 和 flag，且均在真实 Win11 上通过验证，排除了单一路径中的公式或工具误差。

从防护角度看，这类“看守器 + 自定义 VM + 运行时自解密 + 代码段哈希”的设计显著提高了纯静态分析成本，但可逆的 helper E 与可验证的终态 F 约束反而为逆向提供了精确的向后反推入口；确定性校验逻辑只要最终能还原，就仍然可以离线求逆。设计此类校验时应避免使用可逆且可观测的中间状态作为唯一信任来源，并考虑把关键校验移到服务端或引入不可离线复现的硬件/环境绑定。
