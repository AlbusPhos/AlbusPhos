---
title: "长城杯网数智安全大赛2026 - Vault"
description: "自解密 PE64 + 异常反调试 + VEH/int3 流式字节码 VM：最高字节不变量逐轮 Z3 逆推 16 轮 128 位状态机，得序列号与 flag。"
date: 2026-12-27
author: "AlbusPhos"
category: "Reverse"
subcategory: "Self-Decrypting PE & Custom VM"
tags: ["reverse", "windows", "pe", "tls-callback", "anti-debug", "veh", "vm-obfuscation", "z3", "sat"]
difficulty: "Hard"
my_difficulty: "Insane"
event: "长城杯网数智安全大赛2026"
points: 524.45
solves: 1357
first_blood: false
cve: []
vuln_type: []
technique: ["tls-callback-analysis", "runtime-code-decryption", "vectored-exception-handling", "custom-vm-reversing", "z3-symbolic-inversion", "sat-bitblast"]
---

## Meta Info

### Challenge Statement

> Vault 是一批离线设备共用的许可证校验程序（附件 vault.exe）。请从附件中找出能通过校验的序列号，程序会给出 flag。
>
> 答案提交：提交程序给出的 flag 串，格式 flag{...}，花括号内是 32 个十六进制字符。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `Vault.zip` | 110298 B | Zip archive (1 file) | `e6c1f4f21df8c0f0c3265f08dc6f26f1bf06ec25492f124e7a74e90b7ca69a96` | 压缩包内仅包含 `vault.exe` |
| `vault.exe` | 183296 B | PE32+ executable (console, x86-64, 5 sections) | `6fd3dc48b9fd5eb66d5c800dadc91a6cea55fc42ab3ab1c976b12d8661aad833` | ImageBase `0x140000000`，EntryPoint `0x1400040a0`，MSVC 19.43 |

### Remote / Target

离线 Windows 控制台程序。在真实 Windows 11 x64 环境中运行未修改的 `vault.exe` 并输入序列号 `VJ4D6LRCUEAXX64B`，实际输出：

```text
serial: flag{e25fb1e14a146622bee3c9512b473d24}
EXIT=0
```

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| Python | 3.14.11 |
| Z3 (Python) | 4.13.3 |
| file | 5.47 |
| Wine | 11.0 |
| GDB | 17.1 |

> 本地 Wine 下未修改二进制会因程序自身的反调试/环境检查在进入 VM 前拒绝输入（即使序列号正确也会输出 `Invalid serial.`）；真实 Windows 11 验证为权威结果。

### Flag

```
flag{e25fb1e14a146622bee3c9512b473d24}
```

---

## Summary

`vault.exe` 是 MSVC 编译的 PE64 控制台程序：TLS 回调先根据 blob1 计算固定密钥 `K` 与环境相关值 `CB40`；随后通过 `TLS/PEB/KUSER_SHARED_DATA`、除零异常 + 线程上下文检查等反调试手段生成解密因子，自解密 `0x140019540..0x14001ad20` 代码区，再调用其中的 `0x14001a730` 校验 16 字节序列号。校验器把 `B1/B2` 表映射后的字符送入一个由流式字节码加密 + VEH `int3` 驱动的自定义 VM；VM 实际是一个 16 轮 128 位状态机 `(r3, r7)`，每轮插入一个合法字母表字符并做可逆混合，最终要求 `r3/r7` 命中固定目标。利用 `B1..B8` 的常量性和每轮 `B_i` 最高字节不变量，可以从目标状态逐轮唯一逆推 16 个插入字节，再映射回 `VJ4D6LRCUEAXX64B`，由 `Mix` 输出 flag；同一结果也通过了全局 Z3、CNF/SAT、三角字节逆推等多条独立路线以及真实 Windows 11 验证。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["TLS 回调: 根据 blob1 计算 K 与 CB40"] --> B["异常/线程上下文反调试 + 自解密代码区 0x140019540..0x14001ad20"]
    B --> C["输入清洗为 16 字节 -> 调用 0x14001a730 校验器"]
    C --> D["Blob1 流式解密 -> 自定义 VM (REMAP/HASH/VEH int3)"]
    D --> E["B1/B2 表映射字符 -> 16 轮 128 位状态机 (r3,r7)"]
    E --> F["最高字节不变量 + 逐轮 Z3 逆推 -> 16 个插入字节 s_i"]
    F --> G["B2^{-1} + B1^{-1} -> serial VJ4D6LRCUEAXX64B"]
    G --> H["Mix(K, q0, q1) -> flag{e25fb1e1...3d24}"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file vault.exe
vault.exe: PE32+ executable for MS Windows 6.00 (console), x86-64, 5 sections
```

- SHA-256：`6fd3dc48b9fd5eb66d5c800dadc91a6cea55fc42ab3ab1c976b12d8661aad833`；ImageBase `0x140000000`，EntryPoint `0x1400040a0`，入口是静态 CRT 启动代码，在 `0x14000402b` 调用真正 `main @ 0x1400016a0`。
- 节区：`.text` VA `0x1000` / Raw `0x1a200`；`.rdata` VA `0x1c000` / Raw `0x10000`；`.data` VA `0x2c000` / Raw `0xc00`；`.pdata` VA `0x2f000` / Raw `0x1800`；`.fptable` VA `0x31000` / Raw `0x200`。
- 关键字符串：`serial: `、`Invalid serial.`、`flag{%016llx%016llx}`、`vault_no_such_module.dll`。
- 程序行为：读取一行输入并过滤/大写化，要求最终保存恰好 16 字节；调用位于运行期解密代码区中的 `0x14001a730`；通过后用 `Mix` 对输入的两个 64 位小端字做变换，输出 `flag{%016llx%016llx}`。
- 序列号没有明文出现在二进制中；校验逻辑被包在自解密代码、反调试与自定义 VM 内。
- 关键中间值：`K = 0xde265dadcce037ba`（全局 `0x14002cb48`）；Wine 下实测 `CB40 = 0x31f37572a6854d12`；Blob1 VA `0x14001c4b0` / len `0x3b58` / 解密校验和 `0x311530aae9ab2697`；Blob2 VA `0x140020010` / len `0xff0` / 解密校验和 `0xa14677268c66f5cd`。
- VM 初始状态 `(A0=r3,B0=r7) = (0x9ad0a01e2ffa83ce, 0x47b696878ffd0184)`；目标 `(A16,B16) = (0xdf2dd4908790554a, 0x718cbbb2b968c74c)`。
- 32 字符字母表（按 B1 值 0..31）为 `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`（Crockford Base32 风格，无 `I/O/0/1`）。

### Decision Reasoning

基于以上信息的方向判断：

- `main`、TLS 回调与解密区入口都在运行期动态行为里，直接静态看 `.text` 只能看到部分代码 → 先从 TLS 回调和 `0x140001490` 还原 `K`、`CB40` 与反调试条件，再在运行时 dump 解密区做静态分析。
- `0x14001a730` 校验器内部受反调试/环境检查影响且 VM 字节码流式加密，静态反汇编难以直接读懂 VM 程序 → 用 Wine 保持进程停在 `serial:` 后 dump 内存，结合动态 trace 记录每条实际执行指令的 handler 与寄存器变化。
- 输入被限制为 16 个字节，且只有 32 字符字母表中的字符会映射到 32 个不同插入字节（有效熵 `2^80` 而非 128 bit）；VM 前缀控制流与输入无关，每轮混合全部可逆 → 不需要暴力搜索，只需从已知的最终 `(A16,B16)` 反向求解。
- 每轮插入新字节时会丢弃 `r7` 的最高 8 bit；但 `B1..B8` 以及每个轮边界 `B_i` 的最高字节是常量（对任意输入成立），因此每轮逆推唯一确定，可用 Z3 逐轮反推而不是 16 轮一起爆。

---

## Workflow

### Step 1: 程序主流程与保护层

`main`（`0x1400016a0`）的核心调用关系：

```c
BOOL b1 = sub_140001CF0();          // 大型环境/反调试检查，返回 bool
BOOL b2 = sub_140001490();          // 解密 0x140019540..0x14001ad20 代码区
if (b1 != 0) {
    if (sub_1400024B0() == 0)
        b1 = 0;
}

print("serial: ");
read_and_parse_serial(serial16);    // 恰好 16 个字节

if (b1 == 0 || b2 == 0) {
    print("Invalid serial.");
    return 1;
}

if (!sub_14001A730(serial16,
                   *(uint64_t*)0x14002cb40,   // CB40
                   *(uint64_t*)0x14002cb48,   // K
                   (void*)0x14001c4b0,        // blob1
                   0x3b58,
                   (void*)0x140020010,        // blob2
                   0xff0)) {
    print("Invalid serial.");
    return 1;
}

// 计算并打印 flag
```

#### TLS 回调与全局密钥 `K` / `CB40`

TLS 回调位于 `0x140001010`（TLS Directory 的 `AddressOfCallBacks` 指向 `0x14001c3d8`）：

```asm
140001010: sub rsp, 0x28
140001014: cmp edx, 1                 ; DLL_PROCESS_ATTACH
140001017: jne 0x140001044
140001019: call 0x140001060           ; 计算 K 和 CB40
14000101e: mov ecx, [0x14002d5e0]     ; TLS index
140001024: mov [0x14002cb40], rax     ; 保存 CB40
14000102b: mov rax, gs:[0x58]         ; ThreadLocalStoragePointer
140001034: mov edx, 4
140001039: mov rax, [rax + rcx*8]
14000103d: mov dword [rdx + rax], 0x5a17  ; TLS 槽标记
```

`0x140001060` 根据 blob1 计算固定密钥 `K`：

```text
r8 = 0x3b58                     // 15192，即 blob1 长度
for i = 0 .. (0x3b58/8)-1:
    r8 = (r8 ^ QWORD[0x14001c4b0 + 8*i]) * (2*i + 1)
K = r8
```

结果 `K = [0x14002cb48] = 0xde265dadcce037ba`。随后继续混合 `PEB+0x2`（`BeingDebugged`）、`PEB+0xbc`（`NtGlobalFlag`）、`KUSER_SHARED_DATA` 的 `0x7ffe026c`，以及 `GetSystemInfo` 返回的页大小与处理器架构，得到环境相关值 `CB40` 写入 `[0x14002cb40]`；Wine 下实测：

```text
CB40 = [0x14002cb40] = 0x31f37572a6854d12
[0x14002cb50] = 0x31f37572a6854d12
```

#### 异常驱动的反调试 `0x140001200`

`0x140001490` 在解密代码区之前调用 `0x140001200`，用“除零异常 + 线程上下文检查”生成解密密钥的一部分：

- `0x140001a30` 故意执行 `div ecx`（`ecx = 0`）触发 `EXCEPTION_INT_DIVIDE_BY_ZERO`（`0xc0000094`）；函数 `.pdata` 带有自定义异常处理器（`0x14001ad30`），将异常码写入栈变量并跳回 `0x140001a57`，返回 `0xc0000094c0000094`。
- 以 `CREATE_SUSPENDED` 创建起始地址 `0x140001000` 的线程；调用 `GetThreadContext` 检查 `Context.Rcx == 0x140001000`、`Context.Rdx == thread_parameter`、`Context.Rip != 0`、`Context.Rsp != 0`、`GetThreadContext` 成功，并拼成 5-bit mask。
- 将 `Context.R12` 设为 `(K ^ (K<<21)) ^ 0xce0c34a2459988a4`，`Context.R13` 设为上述 mask；`SetThreadContext` 后恢复线程。线程入口 `0x140001000` 跳到 `0x140001c90`：

```asm
140001c90: imul eax, edx, 0x83
140001c96: add  eax, r8d
140001c99: ret
```

因此线程退出码为 `low32(R12)*0x83 + R13d`；再用 `WaitForSingleObject` / `GetExitCodeThread` 取退出码，并结合 `CloseHandle(0)` 后的 `GetLastError`（正常为 `6`）和 `LoadLibraryA("vault_no_such_module.dll")` 后的 `GetLastError`（正常为 `126`），一起送入 `Mix` 得到返回值。

> 若调试器/注入改变线程上下文、错误码或模块加载行为，返回值与后续解密密钥都会改变，代码区无法正确解密。

#### 自解密代码区 `0x140001490`

解密范围：起始 VA `0x140019540`（注意 `0x140019530` 处先 `add rsi, 0x10`），结束 VA `0x14001ad20`，长度 `0x17e0`。

1. 调用 `0x140001a70` 对整个 PE 的可执行/只读节（`.text`、`.rdata`、`.pdata`，跳过可写节 `.data`、`.fptable`）做双链哈希，排除待解密区和 IAT `0x1c000..0x1c340`：

```text
rbx = (K ^ (K<<8)) ^ 0x8d2743c13e4486bb
rdi = (K ^ (K<<10)) ^ 0xac091fb6b5abd80d
对每个 64-bit qword v：
    rbx = Mix(v ^ rbx)
    rdi = Mix(ror64(v, 32) ^ rdi)
```

2. 读取 `0x14001ad20()` 返回的期望哈希：

```asm
14001ad20: mov rax, 0xb064fee7ac73a077
14001ad2a: ret
```

3. 调用 `0x140001200`，并将返回值与上述两个哈希混合作为流密钥基值。
4. `VirtualProtect` 把 `0x140019540..0x14001ad20` 改为可写。
5. 逐 qword 异或流密钥：

```text
C = (K ^ (K<<10)) ^ 0xac091fb6b5abd80d
for i = 0 .. 0x17e0/8 - 1:
    qword[i] ^= Mix(C * i + base_key)
```

6. 对解密后的代码区做字节哈希：

```text
h = (K ^ (K<<8)) ^ 0x8d2743c13e4486bb
M = (K ^ (K<<9)) ^ 0x7171a56fd0d07993
for b in decrypted_bytes:
    h = (h ^ b) * M
```

要求 `h == 0xb064fee7ac73a077`。

7. 成功后把解密后的区域复制到堆缓冲区：`[0x14002e6e8] = heap copy`，`[0x14002e6f8] = 0x140019540`，`[0x14002e6f0] = 0x14001ad20`。

> 踩坑：最初离线计算哈希时误把解密区起点当成 `0x140019530`，导致解出的字节流与期望哈希不一致；`0x1400014cc` 有 `add rsi, 0x10`，真正起点是 `0x140019540`。

#### 运行期转储代码区

无需静态破解自解密算法，直接在 Wine 运行时拿解密后的内存：

1. 启动 `WINEDEBUG=-all wine ./vault.exe`，保持 stdin 管道不关闭，使程序阻塞在 `serial: ` 提示；
2. Wine 首次启动可能拉起 `wineboot`、`winemenubuilder` 等服务进程，需轮询 `/proc/[0-9]*/maps`，找到真正映射了 `vault.exe` 的进程；
3. 打开 `/proc/<pid>/mem`，从 `0x140000000` 读取 `0x32000` 字节保存为内存镜像；
4. 用镜像 `[0x19540:0x1ad20]` 回填原始 PE 的 `.text` 副本（文件偏移 `RVA - 0xC00`，即 `VA - 0x140000c00`），得到可静态反汇编的副本（仅反汇编用，不要直接运行）。

实测关键值：

```text
[0x14002e6e8] = heap copy # 解密代码区堆副本
[0x14002e6f0] = 0x14001ad20
[0x14002e6f8] = 0x140019540
[0x14002cb40] = 0x31f37572a6854d12
[0x14002cb48] = 0xde265dadcce037ba
[0x14002cb50] = 0x31f37572a6854d12
[0x140020008] = 0x00003b58
[0x14002000c] = 0x00000ff0
```

解密后的区域开头为正常 x64 代码：

```text
0x140019540: 48 89 5c 24 08 57 48 83 ec 20 48 8b 05 ...
```

---

### Step 2: 输入解析与 Flag 计算

`main` 先把输入读到栈缓冲区，再逐字符处理：

```c
stored[16];
count = 0;
for (each byte ch in input, until NUL):
    if (ch <= 0x2d && ((0x200100002600ULL >> ch) & 1))
        continue;                       // 忽略字符
    if (ch >= 'a' && ch <= 'z')
        ch -= 0x20;                     // 转大写
    if (count >= 16)
        goto invalid;
    stored[count++] = ch;
if (count != 16)
    goto invalid;
```

过滤掩码 `0x200100002600` 的置位 bit 对应 `\t`(9)、`\n`(10)、`\r`(13)、空格(32)、`-`(45)。因此输入可以带空格或短横线分隔，但最终保存必须是 16 个非过滤字节；解析代码**不检查**这 16 字节是否为十六进制数字，真正合法字符集由 VM 的 `B1` 表决定。

Flag 计算公式（`0x1400017e5` 附近）：

```python
MASK = (1 << 64) - 1
K = 0xde265dadcce037ba

q0 = int.from_bytes(serial[0:8],  'little')
q1 = int.from_bytes(serial[8:16], 'little')

A = mix((K ^ (K << 24)) ^ q0 ^ 0x0df74aa333b9eb59)
B = mix(A ^ q1)

arg1 = (K ^ (K << 25)) ^ A ^ 0xb02906ce3abea26f
arg2 = (K ^ (K << 26)) ^ B ^ 0xb54a095e0817777f

flag = "flag{%016x%016x}" % (arg1 & MASK, arg2 & MASK)
```

`mix` 是 `0x1400018d0` / `0x140019fe0` 的同一个 64 位双射：

```python
MASK = (1 << 64) - 1
def u64(x): return x & MASK
def rol(x, n):
    n &= 63
    return ((x << n) | (x >> (64 - n))) & MASK if n else x & MASK

K = 0xde265dadcce037ba

def mix(x):
    k = K
    r8 = u64(x)

    sh = (((k ^ 2) * 2) ^ k) & 0x3f
    r8 = u64(r8 ^ (r8 >> sh))

    r8 = u64(r8 * ((k ^ u64(k << 5)) ^ 0x8583dd7fdfc0b673))

    sh = (((k ^ u64(k << 4)) & 0xffffffff) ^ 0xfffffff5) & 0x3f
    if sh:
        r8 = rol(r8, sh)

    sh = (((k ^ u64(k << 2)) ^ 3) & 0x3f)
    r8 = u64(r8 ^ (r8 >> sh))

    r8 = u64(r8 * ((k ^ u64(k << 6)) ^ 0x7fe7cebf06c68303))

    sh = (((k ^ u64(k << 3)) ^ 0x1d) & 0x3f)
    r8 = u64(r8 ^ (r8 >> sh))

    return u64(r8 ^ (k ^ u64(k << 7)) ^ 0x97dc2a34078a7127)
```

对恢复出的序列号 `VJ4D6LRCUEAXX64B`：

```text
q0 = 0x43524c3644344a56   # "VJ4D6LR" little-endian
q1 = 0x4234365858414555   # "CUEAXX64" little-endian
A    = 0xd7c92aedc84af3f7
B    = 0x62bc1d7c07b07de1
arg1 = 0xe25fb1e14a146622
arg2 = 0xbee3c9512b473d24
flag = flag{e25fb1e14a146622bee3c9512b473d24}
```

---

### Step 3: 自定义 VM — 字节码解密、状态与 Handler

#### 字节码解密器 `0x140019cc0`

`0x140019cc0(rcx=blob, edx=size, r8=key_material, r9=out_ctx)`：要求 `size >= 0x10` 且 `size % 8 == 0`；`n = size / 8`；逐 qword 解密：

```text
K2 = [0x14002d5a0] = K
C  = (K2 ^ (K2 << 10)) ^ 0xac091fb6b5abd80d
plain[i] = cipher[i] ^ Mix(C * i + key_material)
```

校验末尾 qword：

```text
h = (K2 ^ (K2 << 8)) ^ 0x8d2743c13e4486bb
M = (K2 ^ (K2 << 9)) ^ 0x7171a56fd0d07993
for i = 0 .. n-2:
    h = (h ^ plain[i]) * M
require h == plain[n-1]
```

成功后将 `{plain, plain, count=n-1}` 写入 `out_ctx`。

- **Blob1（正式校验字节码）**：VA `0x14001c4b0`，len `0x3b58`，`n = 1899`，`count = 1898 (0x76a)`，`key_material = Mix(K ^ (K<<16) ^ CB40 ^ 0x44f1ad5511b7ea33)`；Wine 下实测 `key_material = 0x27f2fe86de8a1b08`，`checksum = 0x311530aae9ab2697`（`== plain[1898]`）。
- **Blob2（反调试陷阱字节码）**：VA `0x140020010`，len `0xff0`，`n = 510`，`count = 509`，`key_material = K ^ (K<<23) ^ 0x9d25381b4e150c2e`（直接作为 r8，无外层 Mix），`checksum = 0xa14677268c66f5cd`。Blob2 校验和也是对的，但它是诱饵程序：不读取输入序列号，直接走到固定失败状态（`r6` 被置全 1 后 CHECK 失败）；只有 `[0x14002d59c] != 0`（反调试/环境检查失败）时 `0x14001a730` 才走 blob2 分支。

#### VM 状态与指令解码 `0x14001a0e0`

VM 状态结构共 `0x70` 字节：

| 偏移 | 字段 | 说明 |
|---:|---|---|
| `0x00..0x3f` | `r0..r7` | 8 个通用 64-bit 寄存器 |
| `0x40` | `r8` | INT 计数；`k = r8 & 3` |
| `0x48` | `r9` | 取指计数器 `fetch` |
| `0x50` | `key` | 指令流解密密钥，同时被 HASH handler 更新 |
| `0x58` | `flag` | dword；ADDXOR 时选择 ADD 还是 XOR |
| `0x5c` | `arg16` | handler 16 写入，VEH 读取作为 INT 的目标寄存器号 |
| `0x60` | `jump_flag` | 条件/无条件跳转是否发生 |
| `0x64` | `jump_target` | 跳转目标 PC（dword） |
| `0x68` | `stop_flag` | 停止执行 |
| `0x6c` | `result_flag` | CHECK 成功标志 |

初始化：`r0..r7 = 0`，`r8 = 0`，`r9 = 0`，`flag = 0`，`state.key = K ^ (K << 11) ^ 0x47ba357c512c67b0`；16 字节序列号复制到全局 `0x14002d490`（LD_SER 从这里按字节读取）。每执行一条指令：

```python
C = (K ^ (K << 10)) ^ 0xac091fb6b5abd80d

ks   = mix(C * fetch + state.key)
word = blob[pc] ^ ks

op = word & 0x1f
a0 = (word >> 16) & 7
a1 = (word >> 24) & 7
a2 = (word >> 32) & 0xffffffff

fetch += 1
pc    += 1
```

`pc` 是字节码 qword 索引，正常每条指令 `+1`；`fetch` 只用于生成流密钥，每条实际执行指令都会 `+1`；`state.key` 会被 HASH handler 修改，因此指令流是“按执行顺序流式加密”的，不能只凭静态 PC 线性解密，必须按实际 trace 回放。分支目标 `target = Mix(K ^ a2 ^ (K << 12) ^ 0xd1536b308f71ed36) % count`（`count = 1898`）。解释器大循环：取指解码 → 调用 `handler_table[op](state,&args)` → 若 `jump_flag` 则 `pc=jump_target` 并清标志 → 若 `stop_flag` 退出 → 最终仅当 `stop_flag && result_flag` 返回 1。

#### Handler 表与语义

原始 handler 表位于 `0x14002d3c0`，初始化时复制到运行期表 `0x14002d2c0`，并把 23..31 填成 `0x140019900`。VM 字节码还会通过 REMAP 在运行期改写表项，因此静态 opcode 数值不可直接信，必须看动态 trace 中实际调用的 handler 地址。

| opcode | handler 地址 | 助记符 | 语义 |
|---:|---:|---|---|
| 0 | `0x140019ad0` | `MOVI` | `r[a0] = a2` |
| 1 | `0x140019ae0` | `ORHI` | `r[a0] |= (uint64)a2 << 32` |
| 2 | `0x140019ab0` | `LD_SER` | `r[a0] = serial_byte[r[a1] & 0xff]` |
| 3 | `0x1400198c0` | `ADD` | `r[a0] += r[a1]` |
| 4 | `0x140019c40` | `SUB` | `r[a0] -= r[a1]` |
| 5 | `0x140019b30` | `MUL` | `r[a0] *= r[a1]` |
| 6 | `0x140019ca0` | `XOR` | `r[a0] ^= r[a1]` |
| 7 | `0x1400198e0` | `AND` | `r[a0] &= r[a1]` |
| 8 | `0x140019b50` | `OR` | `r[a0] |= r[a1]` |
| 9 | `0x140019c00` | `SHL` | `r[a0] <<= r[a1] & 0x3f` |
| 10 | `0x140019c20` | `SHR` | `r[a0] >>= r[a1] & 0x3f` |
| 11 | `0x140019b70` | `ROL` | `r[a0] = rol64(r[a0], r[a1] & 0x3f)` |
| 12 | `0x140019b90` | `ROR` | `r[a0] = ror64(r[a0], r[a1] & 0x3f)` |
| 13 | `0x140019b20` | `MOV` | `r[a0] = r[a1]` |
| 14 | `0x140019b00` | `ADDXOR` | 若 `state.flag != 0` 则 `r[a0]+=r[a1]`，否则 `r[a0]^=r[a1]` |
| 15 | `0x140019c60` | `LD_MEM` | `idx=r[a1]&0xff`；`buf=a2&1 ? B2 : B1`；`r[a0]=buf[idx]` |
| 16 | `0x140019c90` | `INT` | 触发 `int3`，由 VEH 执行变换 |
| 17 | `0x140019910` | `HASH` | `state.key = Mix(r[a0] ^ state.key)` |
| 18 | `0x140019980` | `JE` | 若 `r[a0]==r[a1]`，跳转到 `target` |
| 19 | `0x140019a40` | `JNE` | 若 `r[a0]!=r[a1]`，跳转到 `target` |
| 20 | `0x1400199f0` | `JMP` | 无条件跳转到 `target` |
| 21 | `0x140019bb0` | `REMAP` | `handler_table[r[a0]&0x1f] = orig_table[(r[a1]&0x1f) < 23 ? r[a1]&0x1f : 23]` |
| 22 | `0x140019930` | `CHECK` | 成功校验与停止 |
| 23..31 | `0x140019900` | `FAIL` | `r6 |= 1; stop_flag = 1` |

#### Handler 16：`int3` 驱动的特殊变换

`0x140019c90`：`mov eax,[rdx]; mov [rcx+0x5c],eax; int3; ret`，把 `a0` 写入 `state.arg16` 后触发断点。VEH `0x14001a570` 捕获 `EXCEPTION_BREAKPOINT (0x80000003)`，确认 RIP 指向预期 `CC` 后：

1. `RIP += 1` 跳过 `int3`；
2. 取 `k = state.r8 & 3`，`idx = state.arg16`；
3. 计算：

```text
v = Mix(k + (K ^ (K<<14) ^ 0x2da1f7580779a78b)) ^ r[idx]
r[idx] = v * (K ^ (K<<15) ^ 0xfd698011a86cec31)  mod 2^64
```

4. `state.r8 += 1`，`state.flag = state.r8 & 1`，返回 `EXCEPTION_CONTINUE_EXECUTION (-1)`。

因此 handler 16 净效果是可逆变换 `INT(x,k) = (x ^ INT_C[k]) * INT_M mod 2^64`：

```text
INT_C[k] = Mix(k + (K ^ (K<<14) ^ 0x2da1f7580779a78b))
INT_M    = K ^ (K<<15) ^ 0xfd698011a86cec31 = 0x0d993bcc7f51db8b  # 奇数，可逆
INT_C[0] = 0x767d52956fd5017f
INT_C[1] = 0xe31f9d72bbdfcfa3
INT_C[2] = 0x03dbaa0d0d40442b
INT_C[3] = 0x9e40925dafa2b8ce
```

状态寄存器上使用 INT 的情况：Round 7 `r3`（k=0）、Round 10 `r3`（k=1）、Round 12 `r3`（k=3）、Round 15 `r7`（k=1）；其他轮中还有不 taint `r3/r7` 的 INT 指令用于混淆/更新 VM 密钥计数器，不参与输入状态。

#### Handler 22：CHECK

```c
if ((DWORD)r6 != 0) { stop_flag = 1; return; }
h = state.key;
if ((h >> 32) != a2) { stop_flag = 1; return; }
if ((h & 7) != a0) { stop_flag = 1; return; }
if (((h >> 3) & 7) != a1) { stop_flag = 1; return; }
result_flag = 1;
stop_flag = 1;
```

#### B1 / B2 表与 32 字符字母表

`0x140019540` 初始化两个 256 项 qword 表：`B1` 位于 `[0x14002d480]`，`B2` 位于 `[0x14002d488]`。

- **B1** 先填 `0xff`，然后写入映射：`'2'..'9'` (ASCII 50..57) → 24..31；`'A'..'H'` (65..72) → 0..7；`'J'..'N'` (74..78) → 8..12；`'P'..'Z'` (80..90) → 13..23；对应小写字母同值；`0/1/I/O/i/o` 等 → `0xff`。按 B1 值 0..31 排序的字母表：

```text
ABCDEFGHJKLMNPQRSTUVWXYZ23456789
```

`I`、`O`、`0`、`1` 被排除，是 Crockford Base32 风格的 32 字符许可证字母表。`main` 已先把小写转大写，所以实际进入 VM 的合法字符都是大写。
- **B2** 初始为 `0..255`，再确定性 Fisher–Yates 洗牌：

```python
MASK = (1 << 64) - 1
B2 = list(range(256))
seed = K ^ (K << 13) ^ 0xfda7207f20e05cae
C    = (K ^ (K << 10)) ^ 0xac091fb6b5abd80d

r11 = 0x7f8
ebx = 0x100
while r11 >= 8:
    seed = (seed + C) & MASK
    idx = mix(seed) % ebx
    ebx -= 1
    B2[r11 // 8], B2[idx] = B2[idx], B2[r11 // 8]
    r11 -= 8
```

关键值：`B2[0..31] = 05 42 c3 87 49 2c 64 5e 13 59 fb a9 dc af dd b9 8f db ca cc bc e9 41 8c 8d 75 92 4e 02 89 f4 72`，`B2[255] = 0x5f`。B2 是 0..255 置换；B2[255] 是所有非法字符（B1=>`0xff`）共同映射到的值。

输入映射：`LD_SER -> r1=serial[i]`，`LD_MEM(B1) -> r1=B1[serial[i]]`，`LD_MEM(B2) -> r1=B2[B1[serial[i]]] = s_i`。合法字母表每个字符映射到 32 个不同字节 `B2[0..31]`，其他字符映射到 `0x5f`；有效输入熵为 `32^16 = 2^80`，这是符号求解能快速收敛的关键前提。

#### 成功条件

固定前缀最后 `pc=1665`（`fetch=1312`）处有一条实际执行指令 `JE r6, 0`，其中 `r6 = (0xdf2dd4908790554a ^ r3) | (0x718cbbb2b968c74c ^ r7)`。因此：

```text
r6 == 0  <=>  r3 == 0xdf2dd4908790554a 且 r7 == 0x718cbbb2b968c74c
```

该 JE 目标为 `pc=1683`（`fetch=1313`），目标地址解码出的指令正好是 `CHECK`：`a0=3`、`a1=7`、`a2=0x3d81d23d`、`state.key=0x3d81d23d888a14bb`，且 `key>>32==a2`、`key&7==3`、`(key>>3)&7==7`。所以只要 `r3/r7` 命中目标，`r6==0` 让 JE 跳到 `CHECK`，CHECK 将 `result_flag` 置 1 并停止循环，`0x14001a0e0` 返回 1；不跳转则只会走到失败 CHECK/FAIL。

---

### Step 4: 16 轮 128 位状态机

VM 前导段（`fetch 0..185`）完成 handler 表 REMAP/初始化后，把 `r3/r7` 置为：

```text
A0 = r3 = 0x9ad0a01e2ffa83ce
B0 = r7 = 0x47b696878ffd0184
```

真正 16 轮从第一次 `LD_SER`（`fetch=186`，`pc=186`）开始。每轮：

1. 取一个输入字符 `c_i`，计算 `s_i = B2[B1[c_i]]`；
2. 做 128 位左移 8 bit，丢弃 `B` 的最高字节：

```python
U = ((B << 8) | (A >> 56)) & MASK
V = ((A << 8) | s_i) & MASK
```

3. 状态置为 `(r3,r7)=(V,U)`，再按该轮固定的可逆操作 `F_i` 混合；
4. 16 轮结束后在 `fetch=1312` 检查 `A16 = r3 == 0xdf2dd4908790554a`、`B16 = r7 == 0x718cbbb2b968c74c`。

定义辅助函数：

```python
MASK = (1 << 64) - 1
def b2low(x):      return (x & ~0xff) | B2[x & 0xff]
def INT(x, k):     return ((x ^ INT_C[k & 3]) * INT_M) & MASK
def xsr(x, n):     return (x ^ (x >> n)) & MASK
def xsl(x, n):     return (x ^ ((x << n) & MASK)) & MASK
```

`ROUNDS[i]` 是对 `(r3,r7)=(V,U)` 按顺序执行的操作表：

```python
ROUNDS = [
    # Round 0
    [('xor','r3',0xad7b715afc355578), ('xor','r7',0xd97e9013200e8d77),
     ('xor','r7',0xb1a7a2e2edc457d1), ('xor','r3',0x96c1979cbc2b256d),
     ('xor_shr','r3',23), ('xor','r3',0x12e38b5f3f30b922)],

    # Round 1
    [('b2low','r7'), ('xor_shr','r3',28), ('xor_shr','r3',41),
     ('xor','r7',0xdbbca7f61ba6a05f)],

    # Round 2
    [('b2low','r7'), ('b2low','r7'), ('b2low','r3'),
     ('xor_shr','r3',44), ('xor_shr','r7',43)],

    # Round 3
    [('xor_shr','r7',45), ('b2low','r3'), ('xor','r3',0x36765dbad2fd67b0),
     ('b2low','r7'), ('xor_shr','r3',35)],

    # Round 4
    [('xor_shr','r7',17), ('xor_shr','r3',20), ('xor','r3',0xe84d9dbcee071e1c)],

    # Round 5
    [('xor','r7',0x9172f39e0f64e818), ('xor','r3',0x9025ea89bd51920b),
     ('b2low','r3'), ('xor_shr','r7',44), ('b2low','r7'), ('xor_shr','r3',35)],

    # Round 6
    [('xor_shr','r3',9), ('xor','r7',0xa7088c297d6e4774),
     ('b2low','r7'), ('xor_shr_other','r3','r7',27),
     ('xor_shr','r7',45), ('b2low','r7')],

    # Round 7
    [('xor','r7',0xd3fe08481744ea39), ('mul','r3',0x6f138faf9d62f5b7),
     ('xor_r','r3','r7'), ('int','r3',0)],

    # Round 8
    [('rol','r3',38), ('xor_shl','r3',36), ('add','r3',0x73d94c051dac44b6),
     ('mul','r3',0x01c2ecb67a0b056d), ('b2low','r3')],

    # Round 9
    [('sub','r3',0xf7c88179f3f9eed7), ('xor','r3',0x9f8f242f0cc128f4),
     ('mul','r3',0x25e324f997a3fab7), ('rol','r3',8)],

    # Round 10
    [('xor_shr_other','r3','r7',28), ('int','r3',1), ('b2low','r3'),
     ('add','r3',0xacd5f54f52113d8d), ('xor_shr','r7',20), ('xor_shr','r3',14)],

    # Round 11
    [('b2low','r3'), ('xor_shr','r7',47), ('xor_shr','r3',8),
     ('b2low','r3'), ('b2low','r7')],

    # Round 12
    [('mul','r3',0xa5adf243173ae031), ('int','r3',3), ('xor_r','r3','r7'),
     ('xor_shr','r3',5), ('b2low','r7'), ('xor_shr_other','r3','r7',1)],

    # Round 13
    [('ror','r3',54), ('xor','r3',0x6c55ccebe1eddf62),
     ('xor','r3',0x354d08a62ab3447e), ('xor_shr','r3',45),
     ('sub','r3',0x5b60dbb285a38176), ('xor_r','r3','r7')],

    # Round 14
    [('sub','r3',0x753dfb23b8750d2c), ('xor_r','r3','r7'),
     ('mul','r3',0x587bda20643e0c57), ('xor_shr','r3',16)],

    # Round 15
    [('xor_shr','r7',43), ('int','r7',1), ('xor_r','r3','r7'),
     ('mul','r3',0x9a514f76bdcc0c6b), ('mul','r7',0x36dc3db7909267d5)],
]
```

其中 `xor_shr_other(dst,src,n)` 表示 `dst ^= src >> n`，`xor_r` 表示 `dst ^= src`；所有运算在 64-bit 无符号模 `2^64` 下进行。所有 `F_i` 都是双射（乘法常数均为奇数；xorshift、旋转、异或常数、B2 低字节替换、INT 都可逆）。

#### 轮边界状态与 B1..B8 常量

用任意合法输入跑完整 trace，记录每轮结束后 `(A_i,B_i)`：

| 轮结束 | `A_i = r3`（示例输入） | `B_i = r7` |
|---:|---|---|
| 0 | `0xf9f97260b05cd41d` | `0xde4fb57e30cb5e3c` |
| 1 | `0xf97260bfcb8eaf6a` | `0x9409d9c6d0f89ca9` |
| 2 | `0x7260bfcb8ea84c6d` | `0x09d9c6d0f89d9212` |
| 3 | `0x56c99634706838e6` | `0xd9c6d0f89d94dc55` |
| 4 | `0x21dba555e578fe0d` | `0xc6d09bf5e8929f38` |
| 5 | `0x4b80bf6cccdf885d` | `0x41e906769dffce94` |
| 6 | `0x80ff33737838cfbc` | `0x4e0efab482a2a3ce` |
| 7 | `0x4f0ffe35e54b3643` | `0xdd04bccab5e724b9` |

其中 `B1..B8` 与输入符号无关，是常量：

```text
B1 = 0xde4fb57e30cb5e3c
B2 = 0x9409d9c6d0f89ca9
B3 = 0x09d9c6d0f89d9212
B4 = 0xd9c6d0f89d94dc55
B5 = 0xc6d09bf5e8929f38
B6 = 0x41e906769dffce94
B7 = 0x4e0efab482a2a3ce
B8 = 0xdd04bccab5e724b9
```

原因：Round 0..7 中 `r7` 新值主要来自 `B<<8 | A>>56` 以及低字节 B2 替换/xorshift/常量异或，不会把当前输入符号引入 `r7` 高位；同时 `A` 最高字节在这些轮保持常量。Round 8..14 中 `r7` 没有整字乘法/INT，只有右移 xorshift（`>=8`，不改变最高字节）、低字节 B2 替换和常量异或，因此 `B8` 的各个字节会随每轮左移逐字节向上传递，在 Round 14 结束前都保持常量。

#### 轮边界最高字节不变量

同理，状态 `B_i`（`B0` 为初始状态，`B_i` 为 Round `i-1` 结束后的 `r7`）的最高字节对任何输入都恒定：

| 状态 | B0 | B1 | B2 | B3 | B4 | B5 | B6 | B7 | B8 | B9 | B10 | B11 | B12 | B13 | B14 | B15 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `top8(B_i)` | `47` | `de` | `94` | `09` | `d9` | `c6` | `41` | `4e` | `dd` | `04` | `bc` | `ca` | `b5` | `eb` | `8f` | `e7` |

对 200 组随机合法字母表序列号和 50 组随机任意可打印字节输入验证，所有 `B_i` 最高字节均与上表完全一致。Round 15 是例外：它的 `INT(r7)` 和 `mul r7` 会让 `r7` 高位依赖输入，但目标 `B16 = 0x718cbbb2b968c74c` 完全已知。

---

### Step 5: 已验证求解路径

以下路径都独立得到同一结果并通过自写 VM 模拟器与真实 Windows 11 验证：

| 路径 | 核心方法 | 结果/耗时 |
|---|---|---|
| A（主路径） | 最高字节不变量 + 逐轮 Z3 逆推 | 约 3.66s 求完 16 轮 |
| B1 | 16 个 5-bit 符号 + 平衡 ITE 查表 + Z3 | 约 4s |
| B2 | 手写 16 轮 Clean Model + Z3 QF_BV | 36.28s |
| B3 | Trace 回放 + 32 值约束 + Z3 | 约 92s |
| C | 5-bit 符号建模 + bit-blast 为 CNF + SAT | 多个 SAT 求解器 17.72s~55.24s |
| D | `B1..B8` 常量 + 三角字节逆推 | 0.20s |
| E | 符号 IR 提取 + 清理轮函数模型 | 得到同一序列号 |
| 验证 1 | Wine 下补丁反调试后跑原 PE | 原 PE 输出正确 flag |
| 验证 2 | 真实 Windows 11 VM 运行原 PE | 输出正确 flag，EXIT=0 |

#### 路径 A：最高字节不变量 + 逐轮逆推（主路径）

核心思想：每轮输出状态 `X_{i+1}=(A_{i+1},B_{i+1})` 已知时，轮内混合 `F_i` 是双射；插入阶段会丢弃 `B_i` 的最高字节，逆转一轮时唯一缺少 8 bit 信息；但 Step 4 已证明第 0..15 轮输入状态 `B_i` 的最高字节是常量，所以逐轮逆推每一轮都唯一确定，无需搜索。

实现：以 dummy 序列号 `0123456789ABCDEF` 运行 VM（其中非字母表字符经 B1/B2 映射为 `0x5f`，仅用于取 trace），记录完整 trace（`fi`、handler 地址、`a0/a1/a2`、ADDXOR 静态 flag、INT 前 `r8` 计数、轮起点 `LD_SER+3` 后未污染寄存器快照）；16 轮切片边界为：

```text
ends = [239, 316, 392, 455, 526, 610, 691, 741, 803, 866, 936, 1018, 1094, 1153, 1233, 1257]
```

具体值回放对每轮验证与真实 VM 输出逐位一致（包括插入字节）。随后在 `solve_backward.py` 中对第 `r` 轮（从 15 倒序到 0）建立符号变量 `x3,x7`（轮前 64 位状态）与 `s8`（该轮插入字节 8-bit）：初始化寄存器快照，令 `r1=ZeroExt(56,s8)`、`r3=x3`、`r7=x7`，按该轮实际 handler trace 逐条执行（常数保持 Python int，遇到符号运算转 Z3 64-bit bitvector，`LD_MEM` 符号索引用 256 项平衡 ITE/mux 查 B2，ADDXOR 使用 trace 中静态 flag，INT 使用 trace 记录的 `r8` 计数，HASH/REMAP/分支不影响通用寄存器可跳过）；约束 `regs[3] == A_{r+1}`、`regs[7] == B_{r+1}`，`r>0` 时加 `Extract(63,56,x7)==top8(B_r)`，`r==0` 时加 `x3==A0` 且 `x7==B0` 作强校验，解出唯一 `(x3,x7,s8)` 并更新上一轮状态继续逆推。实测输出：

```text
[target] round 15: S=0x42  old3=0x01381cfd02fa4d6e old7=0xe7aacbb04f26f3f1
[target] round 14: S=0x92  old3=0xf1afef1314fffaab old7=0x8fe7aacbb04f26f3
...
[target] round  1: S=0x13  old3=0xf9f97260b05cd48e old7=0xde4fb57e30cb5e3c
[target] round  0: S=0xcc  old3=0x9ad0a01e2ffa83ce old7=0x47b696878ffd0184
[target] final old state: 0x9ad0a01e2ffa83ce 0x47b696878ffd0184
MAPPED SERIAL: VJ4D6LRCUEAXX64B
```

最终逆推出的 16 个插入字节：

```text
s = [0xcc, 0x13, 0x92, 0x87, 0x02, 0xfb, 0xb9, 0xc3,
     0xca, 0x49, 0x05, 0xe9, 0xe9, 0x02, 0x92, 0x42]
```

按 `B2` 逆置换和 `B1` 逆映射得到：

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `s_i` | `cc` | `13` | `92` | `87` | `02` | `fb` | `b9` | `c3` | `ca` | `49` | `05` | `e9` | `e9` | `02` | `92` | `42` |
| `B1` 符号 | 19 | 8 | 26 | 3 | 28 | 10 | 15 | 2 | 18 | 4 | 0 | 21 | 21 | 28 | 26 | 1 |
| 字符 | `V` | `J` | `4` | `D` | `6` | `L` | `R` | `C` | `U` | `E` | `A` | `X` | `X` | `6` | `4` | `B` |

dummy 完整 16 轮回放约 3.02s，target 逆推约 3.66s；单轮 Z3 求解在 0.006s~0.78s 之间。

#### 路径 B：全局 Z3 符号模型（3 个独立实现）

共同思路：前 1312 条 VM 指令控制流与输入序列号无关（污点分析证实 `fi=1312` 前无 tainted branch / tainted HASH / tainted REMAP）；把 16 个输入字符建模为 16 个 5-bit 符号 `t_i ∈ [0,31]`，令 `s_i=B2[t_i]`；用符号执行回放固定前缀（或清理后的 16 轮模型），约束最终 `r3==0xdf2dd4908790554a`、`r7==0x718cbbb2b968c74c`；B2 符号索引查表用 256 项平衡 ITE/mux 树，避免 Z3 Array Store 链爆炸；未污染寄存器/常量全部折叠成具体整数。

- **B1**：16 个 5-bit 符号变量，固定前缀 trace 回放，Z3 约 4 秒返回 `sat`，输出符号序列 `[19, 8, 26, 3, 28, 10, 15, 2, 18, 4, 0, 21, 21, 28, 26, 1]` → `VJ4D6LRCUEAXX64B`。
- **B2**：手工整理 16 轮 Clean Model + Z3 QF_BV，不依赖 VM trace；输入 16 个 8-bit 符号 `t_i` 约束 `ULT(t_i,32)`，`s_i=B2[t_i]` 用 32 项 ITE 链，轮内 `b2low` 用 256 项 ITE 链；约 36.28 秒返回 `sat` 与同一符号序列。
- **B3**：Trace 回放 + 32 值约束，16 个 8-bit 插入字节每个约束 `Or(b_i==B2[0],...,B2[31])`，1323 条 trace 为模板，Z3 约 92 秒返回 `sat`；独立实现的 forward/inverse 16 轮模型对 50 组随机合法序列号与 VM trace 逐位一致，对 `inv_round(F_round(x))` 100 次随机测试全部通过。

#### 路径 C：Bit-blast 为 CNF + 多个 SAT 求解器

输入建模为 16 个 5-bit 符号，符号映射用平衡 mux；对固定 VM 前缀做常量折叠后直接 bit-blast 约束 `r3==0xdf2dd4908790554a`、`r7==0x718cbbb2b968c74c`。产物 CNF 规模 **28,108 个变量 / 198,506 个子句**；多个 SAT 求解器独立求解全部得到同一序列号：

| 求解器 | 用时 |
|---|---:|
| MergeSat3 | 17.72s |
| CaDiCaL195 | 29.44s |
| Kissat404 | 30.90s |
| Glucose42 | 32.91s |
| MiniSat22 | 55.24s |

每个求解器日志都包含 `serial: b'VJ4D6LRCUEAXX64B'`、`trace regs3=0xdf2dd4908790554a r7=0x718cbbb2b968c74c`、`vm.run res=1 stop=1 key=0x3d81d23d888a14bb`。

#### 路径 D：三角字节逆推（`B1..B8` 常量，最快）

每轮状态拆为 `v4=(B<<8)|(A>>56)`（丢弃 B 最高字节）、`v6=(A<<8)|s_i`，`A'=F_i(v4,v6)`，`B'=G_i(v4)`；每个 `F_i` 对 `v6` 可逆、`G_i` 对 `v4` 可逆，一轮逆向唯一自由度是丢弃的 `B_i` 最高字节 `f_i`。前 8 轮 `B1..B8` 均为常量，尤其 `B8=0xdd04bccab5e724b9`。从目标 `(T3,T7)` 逆推时，自由字节 `f8..f15` 以三角形式决定 `B8` 各字节：

| `B8` 字节 | 依赖自由字节 |
|---|---|
| byte 7 | `f8` |
| byte 6 | `f9` |
| byte 5 | `f10` |
| byte 4 | `f11` |
| byte 3 | `f12` |
| byte 2 | `f11, f13` |
| byte 1 | `f11, f12, f14` |
| byte 0 | `f12, f13, f15` |

对 `f8..f15` 逐个做 256-way 搜索，每次只匹配 `B8` 的一个字节且唯一确定：`f8=0xdd, f9=0x04, f10=0xbc, f11=0xca, f12=0xb5, f13=0xeb, f14=0x8f, f15=0xe7`，正好等于 Step 4 不变量中的 `top8(B8)..top8(B15)`。得到 `f8..f15` 后反推出 `s8..s15` 和 `A8`；再用常量 `B1..B8` 对第 7..0 轮确定性逆变换恢复 `s0..s7` 和 `A0`，检查 `A0==0x9ad0a01e2ffa83ce`。运行结果：

```text
serial = VJ4D6LRCUEAXX64B
vm.run res = 1 fetch = 1314 stop = 1
flag = flag{e25fb1e14a146622bee3c9512b473d24}
```

纯 CPU 用时约 0.20s，是纯 CPU 最短路线。

#### 路径 E：符号 IR 提取 + 清理轮函数模型

对固定前缀做符号 IR 提取得到 285 个符号操作；按 `LD_SER` 将 trace 切成 16 轮并为每轮建立干净表达式，手写清理后的 `round_fn(i,A,B,x)` 与 `final_from_state`；对 `ABCDEFGHJKLMNPQR`、`23456789ABCDEFGH`、`ZZZZZZZZZZZZZZZZ`、`0123456789ABCDEF` 等测试序列号比对模型输出与 VM trace `r3/r7` 全部匹配。反演最后一轮：

```text
t10 = r7_target * inv(0x36dc3db7909267d5)
t11 = r3_target * inv(0x9a514f76bdcc0c6b)
V15 = t11 ^ t10
t9  = t10 * inv(0x0d993bcc7f51db8b)
t8  = t9 ^ 0xe31f9d72bbdfcfa3
U15 = inv_xor_shr(t8, 43)
A15 = (V15 >> 8) | ((U15 & 0xff) << 56)
B15_low56 = U15 >> 8
x15 = V15 & 0xff
```

对真实目标求得 `x15=0x42`，在 `B2[0..31]` 中（`B2[1]=0x42`，对应字符 `B`），与路径 A 的 Round 15 结果一致，独立得到 `VJ4D6LRCUEAXX64B`。

#### 验证路径：Wine 补丁 vs 真实 Windows 11

本地 Wine 下未修改 `vault.exe` 即使输入正确序列号也打印 `Invalid serial.`：main 中 `ebx`（`0x140001cf0` 返回值）与 `esi`（`0x140001490` 返回值）的环境门，以及 `0x14001a730` 内的 `0x140019e20`、`0x140002620` 反调试在 Wine 下失败。若必须用 Wine 验证，可在进程内补丁（不改磁盘文件）：

1. 启动 Wine 进程，轮询 `/proc/pid/maps` 找到映射目标 PE 的进程；
2. 打开 `/proc/pid/mem`，等待 `[0x14002e6e8]` 非零（代码区解密完成）；
3. 通过 `gdb -p <pid>` 写入：`0x14000178e..0x14000179d` 连续 16 字节 NOP（跳过 main 中 `test ebx,ebx; je invalid; test esi,esi; je invalid` 门）；`0x140019e20 -> 31 c0 c3`（`xor eax,eax; ret`，返回 0）；`0x140002620 -> b8 01 00 00 00 c3`（`mov eax,1; ret`，返回 1）；
4. detach 后向 stdin 写 `VJ4D6LRCUEAXX64B\n`，原 PE 输出正确 flag 并退出 0。

仅 NOP `0x1400017df` 不够，因为 Wine 下拒绝发生在更早的 `ebx/esi` 环境门。该路径适合无 Windows 虚拟机时验证，但不能替代真实 Windows 验证。

在真实 Windows 11 x64 上运行未修改的原版 `vault.exe`，输入 `VJ4D6LRCUEAXX64B`：

```text
serial: flag{e25fb1e14a146622bee3c9512b473d24}
EXIT=0
```

---

### Complete Solution

最终序列号与十六进制表示：

```text
VJ4D6LRCUEAXX64B
564a3444364c52435545415858363442
```

Flag：

```text
flag{e25fb1e14a146622bee3c9512b473d24}
```

#### Execution Result

自写 VM 模拟器对 `VJ4D6LRCUEAXX64B` 的输出：

```text
res   = 1
stop  = 1
fetch = 1314 pc = 1684
r3    = 0xdf2dd4908790554a
r7    = 0x718cbbb2b968c74c
```

真实 Windows 11 x64 运行原版 `vault.exe`：

```text
serial: flag{e25fb1e14a146622bee3c9512b473d24}
EXIT=0
```

#### 关键地址速查

| 地址 | 说明 |
|---:|---|
| `0x140001010` | TLS 回调 |
| `0x140001060` | 计算 K / CB40 |
| `0x140001200` | 异常/线程上下文反调试，生成解密密钥因子 |
| `0x140001490` | 解密 `0x140019540..0x14001ad20` |
| `0x140001a70` | PE 节区哈希（排除解密区与 IAT） |
| `0x140001cf0` | 大型环境/反调试检查（返回 bool） |
| `0x140002620` | VM 入口中的环境检查（正常返回非零） |
| `0x1400016a0` | main |
| `0x140019540` | B1/B2 初始化、解密区起点 |
| `0x140019cc0` | Blob 解密 + 校验和 |
| `0x140019e20` | 调试器/PEB/线程上下文/堆副本完整性检查 |
| `0x14001a0e0` | VM 解释器 |
| `0x14001a570` | VEH，处理 handler 16 的 `int3` |
| `0x14001a730` | checker 总入口（反调试 + 解密 Blob + 调 VM） |
| `0x14001ad20` | 返回期望解密哈希 `0xb064fee7ac73a077` |
| `0x14002cb40` | CB40 |
| `0x14002cb48` | K |
| `0x14002d480` | B1 表（256 qword） |
| `0x14002d488` | B2 表（256 qword） |
| `0x14002d2c0` | 运行期 handler 表（32 项） |
| `0x14002d3c0` | 原始 handler 表（24 项） |
| `0x14002d5a0` | VM 使用的全局 K |
| `0x14002e6e8` | 解密代码区堆副本 |
| `0x14002e6f0` | 解密区结束 VA |
| `0x14002e6f8` | 解密区起始 VA |

#### 关键常量

```text
K            = 0xde265dadcce037ba
CB40 (Wine)  = 0x31f37572a6854d12
C_MIX        = 0xac091fb6b5abd80d
C_HASH1      = 0x8d2743c13e4486bb
C_POST_MUL   = 0x7171a56fd0d07993

blob1 key_material = Mix(K ^ (K<<16) ^ CB40 ^ 0x44f1ad5511b7ea33)
                   = 0x27f2fe86de8a1b08
blob1 checksum     = 0x311530aae9ab2697

blob2 key_material = K ^ (K<<23) ^ 0x9d25381b4e150c2e
blob2 checksum     = 0xa14677268c66f5cd

VM init key  = K ^ (K<<11) ^ 0x47ba357c512c67b0
Initial A0   = 0x9ad0a01e2ffa83ce
Initial B0   = 0x47b696878ffd0184
Target  A16  = 0xdf2dd4908790554a
Target  B16  = 0x718cbbb2b968c74c

INT_M        = 0x0d993bcc7f51db8b
INT_C[0]     = 0x767d52956fd5017f
INT_C[1]     = 0xe31f9d72bbdfcfa3
INT_C[2]     = 0x03dbaa0d0d40442b
INT_C[3]     = 0x9e40925dafa2b8ce

B2[0..31] =
  0x05,0x42,0xc3,0x87,0x49,0x2c,0x64,0x5e,
  0x13,0x59,0xfb,0xa9,0xdc,0xaf,0xdd,0xb9,
  0x8f,0xdb,0xca,0xcc,0xbc,0xe9,0x41,0x8c,
  0x8d,0x75,0x92,0x4e,0x02,0x89,0xf4,0x72
B2[255] = 0x5f
```

---

## Reflection

本题是“运行期自解密 + 异常驱动反调试 + 流式加密字节码 VM + 128 位状态机”的典型组合。真正的突破口不是硬逆 VM 解释器，而是发现状态机每轮只丢弃 8 bit、且被丢弃字节的高位具有可验证的不变量，从而把 16 轮整体求解降为 16 次单轮逆推。

主要踩坑与经验：

1. **解密区起点是 `0x140019540`，不是 `0x140019530`**：`0x140001490` 取到 `0x140019530` 后执行 `add rsi, 0x10`；离线计算 PE 哈希和流加密范围时必须用真实起点，否则解密后哈希不匹配。
2. **不要用静态 opcode 数值理解 VM**：字节码开头大量 REMAP 指令会改写 handler 表，且指令流使用随 HASH 变化的 `state.key` 流式解密；正确方式是先用运行期 trace 记录每条实际执行指令的 handler 地址与寄存器变化，再按 handler 语义回放。
3. **`B2` 符号查表要用平衡 mux**：最初全局 Z3 尝试（16 个原始 8-bit 字符 + 16 轮 + 256 项 Array）在 180 秒后返回 `unknown`；把输入约束到 B1 的 32 字符字母表、用 5-bit 符号代替 128-bit 原始输入、把 B2 查表改成平衡 ITE 树并做常量折叠后，Z3 在数秒到数十秒内即可求解。
4. **字母表顺序必须按 B1 值逆映射**：B1 值 0..31 对应 `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`，不要随手用 `23456789ABCDEFGH...` 格式化符号序列，否则同一个符号序列会打印成完全不同的字符串。
5. **本地 Wine 的 `Invalid serial.` 不一定是序列号错误**：程序在进入 VM 前有 TLS/PEB/线程上下文/反调试检查，Wine 下可能触发短路或 blob2 陷阱；真实 Windows 11 未修改二进制可正常接受正确序列号。若必须用 Wine 验证，需要在进程内同时 patch `ebx/esi` 门及 `0x140019e20`/`0x140002620`。
6. **Blob2 是陷阱，不是第二条校验路径**：Blob2 解密校验和正确，但其 VM 程序不读输入序列号，始终走失败 CHECK；只有反调试标志 `[0x14002d59c]` 被置位时才会使用它。
7. **本题的结构性弱点**：合法输入字母表只有 32 字符（80 bit 有效熵）；`fi=1312` 前无输入相关控制流；`B1..B8` 与输入无关；`B0..B15` 最高字节恒定；各轮混合基本都是可逆运算，只有插入阶段 8 bit 截断是唯一信息损失。
