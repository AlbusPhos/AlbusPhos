---
title: "长城杯网数智安全大赛2026 - Resonance Lattice"
description: "8 纪元哈希回执链与 3 类自定义 VM：逐层解 SPN、Feistel、CVP 格、模 251³ 求根与 syndrome MITM，恢复 64 字节输入。"
date: 2026-12-27
author: "AlbusPhos"
category: "Reverse"
subcategory: "Multi-Epoch VM & Lattice"
tags: ["reverse", "linux", "elf", "vm", "fork", "lattice", "lll", "bkz", "gf-2-8", "mitm", "feistel"]
difficulty: "Hard"
my_difficulty: "Insane"
event: "长城杯网数智安全大赛2026"
points: 587.78
solves: 1148
first_blood: false
cve: []
vuln_type: []
technique: ["multi-epoch-hash-chain", "custom-vm-reversing", "gf-spn-inversion", "cvp-lattice-attack", "hensel-lifting", "meet-in-the-middle", "syndrome-decoding"]
---

## Meta Info

### Challenge Statement

> 附件包含题目程序。请获取 flag。

`LATTICE_SPEC.log` 给出交互与公平性说明：程序从 stdin 读取一行恰好 128 个十六进制字符（64 字节），分成 8 个严格串联的校验纪元；二进制 `.text` 整体参与记录密钥派生，不能修改任何指令字节；每个纪元密钥同时绑定前序回执帧与跨进程探针摘要；记录表隐藏在只读数据中（64 KiB 固定区域，表头为正文长度 + SHA-256 前 8 字节）；记录中不含任何期望输入明文或密文。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `challenge` | 890912 B | ELF 64-bit LSB executable, x86-64, statically linked, stripped | `bec88173babfebe18466bf9ad150fe49eb76dceda9bc75d94b27b9e9c600d840` | 题目程序；`_start=0x404340`，`main=0x403040` |
| `LATTICE_SPEC.log` | 1984 B | UTF-8 text | `4930bde28f2b47c65be0d7d079492fc89253d71209c96b0ec1d93f92e3989018` | 交互格式、公平性与记录表定位说明 |

### Remote / Target

- 容器 TCP 服务：`pwn-5d6c4edd23.ccb.xctf.org.cn:9999`（`socat EXEC:/challenge`，与本地执行语义一致）
- 本地环境没有 `/flag`，完整输入通过全部校验后程序会进入 `/flag` 打开分支并失败，输出 `Verify Failed`；远端服务在同样输入下返回 `flag{5yfXGuVmu7XPuTJ0bJFqIUZSlMwarR61}`。

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| Python | 3.14.11 |
| fpylll | 0.6.4 |
| GDB | 17.1 |
| GCC (`cc`) | 16.2.0 |
| OpenSSL | 3.6.5 |

### Flag

```
flag{5yfXGuVmu7XPuTJ0bJFqIUZSlMwarR61}
```

---

## Summary

`challenge` 是静态链接、stripped、非 PIE 的 ELF64 程序，读取 128 个十六进制字符（64 字节）输入后按 8 个严格串联的校验纪元处理。程序在 `.rodata` 中隐藏了 16 条加密记录（每个纪元 A/B 各一条）、两个目标 worker 表 `T1/T2`，通过 10 个 `pipe2` 与 5 个 `fork` 子进程通信：子进程 0/3 运行位压缩寄存器 VM（Role A），1/4 运行块式栈 VM（Role B），2 运行 RV32 风格 VM（Role C）。每条记录密钥由 `.text` 哈希、前序回执帧、已恢复输入前缀与 phase1 probe 摘要链式派生（phase2 probe 生成下一回执），并用每条记录独立的 ChaCha20-like 流密码与 HMAC 认证，因此必须按 Epoch 0→7 顺序逐层 peel。8 层约束依次为 GF(2^8) SPN、12 轮 Feistel、模 2897 带误差线性系统（42 维 CVP 格）、可逆 64-bit 变换 + 整除计数、模 251³ 多项式根 + 24-bit 穷举、80-bit 乘法泄漏 MITM、GF(2) 奇偶校验 + 低重量 syndrome MITM、双 64-bit 精确子集和（34 维 CVP 格）；最终拼出 64 字节输入并通过动态校验，远端返回 flag。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["输入 128 hex -> 64B，按 8 字节分 8 纪元"] --> B["隐藏记录表 16 条: 每纪元 A/B 加密记录"]
    B --> C["5 个 fork worker: Role A/B/C 三类自定义 VM"]
    C --> D["逐纪元 peel: text hash + 前回执 + probe 摘要 -> 记录 key/HMAC"]
    D --> E["Epoch 0..7 分别解 SPN / Feistel / CVP / 64b逆 / 251^3 / MITM / syndrome / 子集和"]
    E --> F["拼出 64B 输入 -> 全 8 纪元 probe status=0 + 最终 chain 校验相等"]
    F --> G["远端 /challenge 返回 flag"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file challenge
challenge: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, for GNU/Linux 4.4.0, stripped
$ sha256sum challenge
bec88173babfebe18466bf9ad150fe49eb76dceda9bc75d94b27b9e9c600d840  challenge
```

- 非 PIE、静态链接、stripped；`_start = 0x404340`，`main = 0x403040`；`.text` 范围 `[0x4010c0, 0x48aaad)`，大小 `0x899ed`，`.text` SHA-256 为 `c9e3e76dddc5acfe421cf007a08ddbe47b218dc10471bbbe0c8a964afbee850f`。
- 程序读取 `/proc/self/status` 检查 `TracerPid`（`0x4030fe..0x40318a`），并设置 `alarm(20)`。
- 记录表位于 `.rodata`：文件偏移 `0x8b2a0`、VA `0x48b2a0`、正文长度 `30109 (0x759d)`、正文 SHA-256 前 8 字节 `7b6859241e36716e`、正文起始 VA `0x48b2b0`、记录数 16。
- 记录格式 `salt[16] || nonce[12] || len_le32 || tag[16] || ciphertext[len]`；16 条密文长度依次为 `160, 829, 113, 1055, 216, 6856, 113, 525, 216, 578, 160, 1032, 113, 16084, 216, 1075`，成对组成 8 个校验纪元（A=`record[2i]`，B=`record[2i+1]`）。
- 目标工作进程表 `T1 = [2, 3, 4, 0, 1, 2, 3, 4]`（phase1 目标 worker）、`T2 = [0, 1, 2, 3, 4, 2, 0, 1]`（phase2/op4 目标 worker）；worker 角色为 child 0/3 → Role A（位压缩 VM），child 1/4 → Role B（块式栈 VM），child 2 → Role C（RV32 风格 VM）。
- 主程序通过 10 个 `pipe2` 与 5 个 `fork` 子进程通信，协议为 48 字节请求头 + 若干 48 字节数据块，回复固定 48 字节：`magic=0x5a17c0de`、`digest_len=0x20`、`status=0/1`、`digest[32]`。

### Decision Reasoning

基于以上信息的方向判断：

- `.text` 哈希参与每条记录密钥派生，且记录密钥还链式绑定前序回执帧和探针摘要 → 不能 patch 二进制或跳过纪元，必须按顺序完整复现每个纪元的解密、探针和回执链。
- 16 条记录成对组成 8 纪元，每纪元 A/B 记录使用不同 Role/VM 但相同的记录层格式 → 先完整还原记录表解析、ChaCha20-like 流密码与密钥派生，再分别模拟三类 VM，最后针对每个纪元的具体约束选择解法。
- 5 个 worker 中 Role A/B/C 各有明确指令集和输出 digest，且 probe 返回状态与 32 字节 digest 会成为下一记录密钥材料 → 必须忠实模拟 VM（特别是 Role B 的 seed 解析细节与 Role C 的 `x2=0xfff0`），不能只靠静态概念。
- 8 个纪元分别绑定 8 字节输入块，但部分块存在非唯一解（如 Epoch 1 的 Feistel 左半、Epoch 4 的 B 高 24 bit、Epoch 6 的 `(input[48], input[54])`） → 下一纪元的 HMAC tag/receipt 恰好充当 oracle，可在小空间内穷举过滤直到唯一。

---

## Workflow

### Step 1: 记录加密与密钥链

#### 自定义 ChaCha20 类流密码（`0x404910`）

函数签名 `stream_xor(uint8_t key[32], uint8_t nonce[12], uint8_t *buf, uint32_t len, uint32_t mode)`，其中 `mode = epoch & 3`。状态为 16 个 LE `u32`：

```text
S[0] = ((mode + 1) * 0x9e3779b9) ^ 0x243f6a88
S[1] = 0x85a308d3
S[2] = 0x13198a2e
S[3] = 0x03707344
S[4..11] = key 的 8 个 LE u32
S[12] = 64B 块计数器，从 0 开始
S[13..15] = nonce 的 3 个 LE u32
```

每个 mode 参数：

| mode | 双轮数 | 旋转常数 `(r0,r1,r2,r3)` |
|---:|---:|---|
| 0 | 6 | `(16, 12, 8, 7)` |
| 1 | 8 | `(15, 11, 9, 5)` |
| 2 | 10 | `(13, 17, 7, 11)` |
| 3 | 12 | `(11, 19, 5, 13)` |

每双轮执行标准 ChaCha 的 4 个列 QR 和 4 个对角 QR；最后 `state += initial_state`，按 16 个 LE `u32` 序列化，与明/密文按 64 字节块异或。

#### 每条记录的密钥与认证

对 epoch `i = 0..7`：

```text
code_hash = SHA256(.text)
for epoch i = 0..7:
    if i == 0:
        prev_ctx = B.salt || 0^16
    else:
        prev_ctx = receipt[i-1]

    // A 记录
    h = SHA256(code_hash || prev_ctx || A.salt)
    assert HMAC_SHA256(h, A.ct)[:16] == A.tag
    A_pt = stream_xor(h, A.nonce, A.ct, len(A.ct), i & 3)

    // 探针 phase1
    P1 = probe(T1[i], op=1, epoch=i, input64 || A_pt, ctx=prev_ctx)

    // B 记录
    if i == 0:
        g = SHA256(code_hash || B.salt)
    else:
        g = SHA256(code_hash || input[:8*i] || receipt[i-1] || P1 || B.salt)

    assert HMAC_SHA256(g, B.ct)[:16] == B.tag
    B_pt = stream_xor(g, B.nonce, B.ct, len(B.ct), i & 3)

    // 探针 phase2
    P2 = probe(T2[i], op=1, epoch=i, input64 || B_pt, ctx=prev_ctx)

    receipt[i] = SHA256(b"R5" || bytes([i]) || P2)
```

若 `i < 7`，还会由 `P2` 和 64 字节 `input` 派生 `seed`，通过 `op=4` 把 `seed` 混入目标 worker 的 8 个 `u64` 状态并更新 `chain`。最终阶段收集 5 个 worker 的 `op=3` 状态摘要聚合出 `s`，并检查：

```python
expected = splitmix64_finalize(chain ^ s ^ u64le(receipt[6][:8]))
actual   = u64le(B7_plaintext[-8:])
assert expected == actual
```

> 只有全部 8 个纪元的 A/B probe 状态均成功且最终 chain 校验相等，程序才会打开 `/flag`；`.text` 哈希、前序 receipt、已恢复输入前缀与 phase1/phase2 probe 摘要共同构成逐层认证链。

---

### Step 2: 三种 VM

#### Role A：位压缩寄存器 VM（child 0 / 3）

程序头：

```c
struct role_a_prog {
    uint64_t K;          // 指令流混淆 key
    uint32_t nbits;      // bitstream 位数
    uint32_t data_len;   // 复制到 VM 内存 0x400 的数据长度
    uint8_t  bitstream[ceil(nbits/8)];
    uint8_t  data[data_len];
};
```

- 16 个 64-bit 寄存器 `r0..r15`；16-bit 地址空间，`mem[0..0x3f]=input64`、`mem[0x40..0x5f]=ctx32`、`mem[0x60..0x63]=epoch`、`mem[0x400:]=data`。
- 指令每条 13 bit 起：5-bit opcode + 4-bit a + 4-bit b；扩展立即数类型 2 bit + 8/16/32/64-bit 值；opcode 经过 `splitmix64(K ^ bitpos ^ ctr*C1)` 偏置混淆。
- 29 条指令：`MOVI/MOV/ADD/SUB/XOR/AND/OR/SHL/SHR/MUL/MOD/ROL/LD8/ST8/JMP/JNZ/JZ/CMPLT/CMPEQ/ADDI/XORI/ANDI/GFMUL1B/OUT/HALT/GFMUL1D/NOP/LD64/LD32`。
- `HALT` 成功条件 `r[a] == 0`，成功时返回 32 字节 `OUT` 缓冲；最多执行 8192 条指令。

#### Role B：块式栈 VM（child 1 / 4）

程序头：`seed u64 || prog_len u32 || data_len u32 || program[prog_len] || data[data_len]`。

- VM 内存 `0xc000` 字节：`mem[0..0x3f]=input64`、`mem[0x40..0x5f]=ctx32`、`mem[0x60]=epoch`、`mem[0x400:]=data`。
- 程序按块组织，每块前 4 字节为校验和；块内原始字节通过随块变化的 256 字节 S-box 解码为操作码。
- 25 条栈式操作码：`PUSH_IMM/ADD/SUB/XOR/MUL/MOD/DUP/SWAP/DROP/LOAD64/STORE64/JMP/JZ/JNZ/HALT/OUT8/ROL32/AND/OR/SHL/SHR/LOAD8/STORE8/MULHI/NOT`。
- `HALT` 成功条件：栈空或栈顶为 0；成功时返回 32 字节输出缓冲。
- **关键解析细节**：校验和初值与块结束后的 seed 更新始终使用原始 `seed`，只有每块 S-box 的 seed 链式更新为 `finalize(seed ^ hash_low32)`。

#### Role C：RV32 风格 VM（child 2）

程序头：`code_len u32 || aux_len u32 || code[code_len] || aux[aux_len]`，`code` 复制到 bank0 `@0x00000000`，`aux` 复制到 bank1 `@0x80000100`。bank1 frame：`0x80000000..0x8000003f` 为 `input64`、`0x80000040..0x8000005f` 为 `ctx32`、`0x80000060..0x80000063` 为 `epoch`、`0x80000100..` 为 `aux`。

- 初始寄存器全 0，但 `x2 / sp` 被初始化为 `0xfff0`（`0x409287`）。
- 特殊 MMIO：`0xf000000c..0xf000000f` 按字节 OR 到 poison 累加器（最终必须为 0）；`0xf0000010` 为 halt 标志；`0xf0000100..0xf000011f` 为 32 字节 digest 输出。
- 单次执行上限 `0x2000` 条指令；成功要求 `halt!=0 && error==0 && poison==0 && steps!=0x2000`。

---

### Step 3: 逐纪元求解

#### Epoch 0

- **A0（record 0，Role C，160B）**：读取 `ctx` 和自身 32 字节表，计算

```text
P1[k] = ctx[(7*k)&31] ^ table[k] ^ ((3*ctx[k] + 11) & 0xff)
```

不读取 `input`，必定成功：`P1_0 = 1f0335899d9ab0aa7c2f5142f7229b704a3e5229b9499b211f9bd5cb8b8ff8a6`。

- **B0（record 1，Role A，829B）**：对 `input[0:8]` 做 GF(2^8)/poly `0x1b` 上的 SPN：

```text
S[i] = SBOX[input[i] ^ D[0x100+i]]
T[k] = D[0x108+k] ^ XOR_i gf_mul(S[i], D[0x120+8k+i])
U[k] = SBOX[T[k] ^ D[0x110+k]]
V[k] = D[0x118+k] ^ XOR_i gf_mul(U[i], D[0x160+8k+i])
require V == D[0x1a0..0x1a7]
```

SBOX 为置换，两个矩阵均可逆，逆解唯一：

```text
input[0:8] = 7d42126ff8d8291b
P2_0 = 37f9f1cb5720d3affc070346d1c4ba483e75a3b6cd0ccb457edf97f66fe0116a
receipt_0 = 68846269b6435893a1d03ae0fbf6c6d6c472eeaf6a291c144b87b40dc5739354
```

#### Epoch 1

- **A1（record 2，Role A，113B）**：只依赖 `ctx=receipt_0`，不约束输入：

```text
P1_1 = 4300000000780000000000000000000000000000000000000000008d00006a00
```

- **B1（record 3，Role B，1055B）**：12 轮 32-bit Feistel。VM 约束只检查最终右半部分 `B_final == 0x1fbbb886`，左侧 `A_final` 仍自由；数据区 `mem[0x530]` 存放预期值 `0x30ffdc7b`。取 `A_final = 0x30ffdc7b` 反推 12 轮 Feistel，得到：

```text
input[8:16] = 939426ae4a818a2b
```

该候选随后能通过 B2 的 HMAC tag，确认无误：

```text
P2_1 = 6809724d2a08b8eccdfdda9a411fc630ab1186f7cbb90b5eaf9df2ec69c07688
receipt_1 = 1ae163af090aaa1db9eb1138b508bcafc8b04c1e55edd145da2135bfe3fc8d19
```

> 若只取 `A_final = 0` 会得到另一个候选 `b5b1f08bd81e2e43`，它虽然能通过 B1 的 Feistel 检查，但无法通过 B2 的 HMAC tag——这是本题的一个陷阱。

#### Epoch 2

- **A2（record 4，Role B，216B）**：只依赖 `ctx=receipt_1`：

```text
P1_2 = 9e085e23a347bc2f6d0044024d4b14b4d36aff091779da9624cf0a29563d50a8
```

- **B2（record 5，Role C，6856B）**：从 `ctx=receipt_1` 派生 32 个权重 `st[t]`；将 `input[16:24]` 视为 32 个 2-bit 数字 `d_t ∈ {0,1,2,3}`；`aux` 中给出 10 行系数 `C[i][t]` 和 10 个目标 `target[i]`，模数 `p = 0xb51 = 2897`；要求每行满足

```text
sum_t C[i][t] * d_t == target[i] + delta_i  (mod p),   |delta_i| <= 4
```

这是带小误差的模线性系统，未知量为 32 个四进制数字（64 bit），10 个方程约提供 115 bit 约束。求解构造 42 维 CVP 格：

- 每个数字 `d_t` 的基向量在自身坐标取 `2S`，后 10 维取 `R * C[i][t]`；
- 后 10 个方程添加 `R * p` 的对角基向量；
- 目标向量为 `[3S]*32 + [R * target[i]]`；
- 取 `S=1, R=1`，对格做 LLL + BKZ(block_size=20) + Babai 最近向量。

得到唯一数字向量，还原输入：

```text
input[16:24] = 5138717b000f5439
P2_2 = 92445fad65876238b1362da3fe5c4e754f1789dda6c8db9281971a5d321924f0
receipt_2 = 76f41a5eef881249ecd07d4f1cbb4e60b5b2c395c61fc92ac4b88117406acd5a
```

> 把 32 个四进制数字拆成 64 个二进制位的 74 维格反而不容易直接命中；直接使用 32 个 `0..3` 数字的 42 维 CVP 格，一次 BKZ-20 即可恢复。

#### Epoch 3

- **A3（record 6，Role A，113B）**：

```text
P1_3 = 9e000000001e000000000000000000000000000000000000000000210000b000
```

- **B3（record 7，Role A，525B）**：令 `M = u64le(input[24:32])`，数据区包含 28 个 `u64` 和 1 个 `u64` 目标。程序检查：28 个 `u64` 中恰好有 18 个能被 `M` 整除；且以下变换结果等于目标 `0x7188f63091cc153f`：

```text
x = M + 0x9e3779b97f4a7c15
x = x * 0xbf58476d1ce4e5b9
x ^= x >> 31
x = rol64(x, 17)
x = x * 0x94d049bb133111eb
x ^= x >> 29
x += 0xd1b54a32d192ed03
require x == 0x7188f63091cc153f
```

所有步骤均可逆，反推得到：

```text
M = 0x000000bcace29afb
input[24:32] = fb9ae2acbc000000
P2_3 = a3169ea3635a67d39159143b904b55d305e0adf8ffacddedf25d5e11d95b232d
receipt_3 = 556199c07f3d56f920ed97dc7a78e6ff3c1a170b88009906ada4ff1df01f7596
```

#### Epoch 4

- **A4（record 8，Role B，216B）**：

```text
P1_4 = 558983757c1bc99aa9c1e651d1e19d6cfb5dbaf01db37a2477d605e9cf4382e9
```

- **B4（record 9，Role B，578B）**：令 `A = u32le(input[32:36])`、`B = u32le(input[36:40])`；数据区常数 `d0=0x99c685, d1=0x77e036, d2=0x2f33d9, d3=0xb4a9f7, d4=0x675bb7, d5=0xf14a83=251^3`。程序计算：

```text
x = (A^2 + d0*A + d1) mod d5
g(A) = (x^2 + d2*A*x + d3*A + d4) mod d5
```

要求：

1. `g(A) == 0 (mod d5)`，在模 `251^3` 上解多项式得唯一根 `A = 0x000afb7c`；
2. `((A XOR B) & 0xff) == input[0] = 0x7d`，因此 `B & 0xff = 0x7c ^ 0x7d = 0x01`。

`B` 的高 24 bit 仍有 `2^24` 种可能。B4 的成功 digest 为：

```text
out[i] = mask[i] ^ byte(A, i&3) ^ byte(B, (i+1)&3) ^ receipt_3[i&31]
```

B4 digest 经 `receipt_4 = SHA256("R5" || 0x04 || P2_4)` 后直接决定 A5 记录密钥，因此用 A5 的 HMAC tag 作 oracle。使用 OpenMP + OpenSSL SHA-NI 对 `B` 高 24 bit 并行穷举，快速命中：

```text
B = 0x00b96901
input[32:40] = 7cfb0a000169b900
P2_4 = 61917975fc734380da1a58ac0a73ef6ad2a57630b6e6108c91fee28678efe5dd
receipt_4 = d7ae5788fa506d894bb416b9bde94f5f3a82470972c87b697f5e60f86fcb752a
```

#### Epoch 5

- **A5（record 10，Role C，160B）**：与 A0 相同的小型 RV32 digest 程序，只依赖 `ctx=receipt_4`：

```text
P1_5 = 98b78f2bbb30de747057afb1aacd728c77db372cad5517a46f995f44774bbf6b
```

- **B5（record 11，Role C，1032B）**：令 `A = u32le(input[40:44])`、`B = u32le(input[44:48])`；程序最后强制 `B = A ^ u32le(input[8:12]) = A ^ 0xae269493`。同时，对 `aux` 中 16 个 128-bit 字 `W_j`，要求：

```text
((W_j * A) >> 48) & (2^80 - 1) == T_j    (j = 0..15)
```

第一组方程已经唯一确定 32-bit 的 `A`。把 `A = a0 + 2^16*a1`，对 `a0,a1` 各 2^16 枚举做 meet-in-the-middle：令 `W = W_0 mod 2^128`、`T = T_0`（80 bit），条件等价于存在 `r < 2^32` 使 `W*A mod 2^128 = (T << 48) + r`；按高 80 bit 建立 `a1` 哈希表，再枚举 `a0` 查询即可 `O(2^16)` 求出：

```text
A = 0x6b23b778
B = 0xc50523eb
input[40:48] = 78b7236beb2305c5
P2_5 = 82bfea874b011fca066d0a3a5abc24d69f08c764fdfdf78409643584db021a13
receipt_5 = 461703218581e97f74b1071201766adc50c004afb43d210ab65f6c5bb36231d4
```

#### Epoch 6

- **A6（record 12，Role A，113B）**：

```text
P1_6 = 5f000000008e000000000000000000000000000000000000000000c400009200
```

- **B6（record 13，Role A，16084B）**：程序很大，但核心只使用 `M = u64le(input[48:56])`：

1. 对 64 个数据 qword `R_i`，计算 `parity(R_i & M) == rhs_i`（`i=0..63`）；
2. 统计不满足的方程数 `r14`，只有 `r14 < 12` 才不增加失败计数；
3. 之后数据区的大量 GF(2^8) 运算与 M 无关，是干扰/结构验证；
4. 最终 32 字节 digest 只额外依赖 `input[48]` 和 `input[54]`：`out[0]` 只随 `input[54]` 异或变化，`out[1..31]` 只随 `input[48]` 异或变化。

`receipt_6` 决定 epoch 7 的 A7 记录密钥与 HMAC tag，因此先对 `(input[48], input[54])` 的 256×256 种组合穷举，用 A7 HMAC tag 过滤得唯一一对 `input[48]=0x83`、`input[54]=0xb7`，此时：

```text
receipt_6 = 6c9cd76e2b4e394afefb3be12b986043b8e72004fc5295736723ceeab8f1ea42
```

A7（record 14，Role B，216B）只依赖 `receipt_6`，输出：

```text
P1_7 = 5536916319ac9ee3b5dc2d3104fc173880c788f3fdd43f16ffa105676ded0fc4
```

此时 `input[48:56]` 仍剩 48 个自由 bit。B6 的 64×64 奇偶矩阵秩为 63：恰好满足全部 64 个方程的两个解是干扰项，A7 tag 均不通过；真正输入满足“错误权重 < 12”，固定 `input[48]`/`input[54]` 后，自由 48 bit 中约有 1416 万个候选。B7 记录密钥直接依赖完整 `input[48:56]`，因此用 B7 的 tag 作为最终过滤：

1. 将 64 个错误位置拆成两半（各 32 位），用 MITM 枚举所有权重 ≤11 且满足 16-bit syndrome 的错误模式；
2. 对每个错误模式通过预计算的 48×64 线性映射还原 `M`；
3. 计算 B7 记录密钥并 ChaCha 解密 B7 第一块，先检查 Role B 头 `prog_len/data_len` 是否满足 `16 + N + M <= 1075`；
4. 头检查通过后再计算完整 HMAC-SHA256 校验 B7 tag。

该搜索在 8 线程下约 0.05s 命中：

```text
M = 0x81b7a66eb49bd083
input[48:56] = 83d09bb46ea6b781
P2_6 = 519e9332bb1e03c62e502c232d83e8501a296281fb98ecf9e5b578905ff74895
```

#### Epoch 7

- **A7（record 14，Role B，216B）**：见上，`P1_7 = 5536916319ac9ee3b5dc2d3104fc173880c788f3fdd43f16ffa105676ded0fc4`。
- **B7（record 15，Role B，1075B）**：解密后头部为 `seed / prog_len=491 / data_len=568`。数据区包含两组各 32 个 `u64`：

```text
A_i = data[0x00 + 8*i]
B_i = data[0x100 + 8*i]
T0  = data[0x200] = 0x54ed44a4ef58d4ed
T1  = data[0x208] = 0x5e0257090ef9365a
```

B7 把 `input[56:64]` 视为 32 个 2-bit 数字 `d_i ∈ {0,1,2,3}`，检查精确整数子集和：

```text
sum_{i=0..31} A_i * d_i == T0
sum_{i=0..31} B_i * d_i == T1
```

所有 `A_i,B_i` 约 57 bit，最大和小于 `2^64`，不存在模 `2^64` 回绕。构造 34 维 CVP 格：前 32 行 `S*e_i` 加上最后两维的 `W*A_i` 和 `W*B_i`；后 2 行最后两维分别放 `W*2^64`；目标向量 `[S]*32 + [W*T0, W*T1]`；取 `S=1,W=1`，做 LLL + BKZ(20) + Babai，一次归约得唯一数字向量：

```text
d = [3,1,3,1,2,1,3,0,3,3,2,3,3,3,3,3,2,0,3,2,0,0,3,3,2,2,3,1,0,0,0,1]
W = sum d_i << (2*i) = 0x407af0b2ffef3677
input[56:64] = 7736efffb2f07a40
```

B7 的 probe 返回 `status=0`，digest 全 0（输出循环在此程序控制流下不执行，但父进程只关心状态和最终校验）。最终校验中：

```text
chain = 0xdcafa6d7064f9802
expected = 0x180b4266152bc26d
actual   = 0x180b4266152bc26d   // B7 明文最后 8 字节
```

两者相等，全部 8 个纪元的 A/B probe 状态均为 `status=0`。

---

### Step 4: 动态验证与提交

本地环境没有 `/flag`，完整输入通过所有校验后程序会进入 `/flag` 打开分支并失败，最终打印 `Verify Failed`。使用 GDB 在程序阻塞于 `read(0)` 后再 attach，可绕过启动前的 `TracerPid` 检查。对最终输入动态跟踪得到：

```text
epoch 0..7 A probe status = 0
epoch 0..7 B probe status = 0
FINAL cmp expected=0x180b4266152bc26d actual=0x180b4266152bc26d eq=True
```

将同一输入发送到远端 `pwn-5d6c4edd23.ccb.xctf.org.cn:9999`，服务返回：

```text
flag{5yfXGuVmu7XPuTJ0bJFqIUZSlMwarR61}
```

平台提交结果（HTTP 200）：

```json
{
  "code": "AD-000000",
  "data": {
    "is_pass": true,
    "is_duplicate": false,
    "score": 943.5
  }
}
```

---

### Complete Solution

最终 64 字节输入（128 个十六进制字符）：

```text
7d42126ff8d8291b939426ae4a818a2b5138717b000f5439fb9ae2acbc0000007cfb0a000169b90078b7236beb2305c583d09bb46ea6b7817736efffb2f07a40
```

分块：

```text
input[ 0: 8] = 7d42126ff8d8291b
input[ 8:16] = 939426ae4a818a2b
input[16:24] = 5138717b000f5439
input[24:32] = fb9ae2acbc000000
input[32:40] = 7cfb0a000169b900
input[40:48] = 78b7236beb2305c5
input[48:56] = 83d09bb46ea6b781
input[56:64] = 7736efffb2f07a40
```

Flag：

```text
flag{5yfXGuVmu7XPuTJ0bJFqIUZSlMwarR61}
```

#### Execution Result

```text
FINAL cmp expected=0x180b4266152bc26d actual=0x180b4266152bc26d eq=True
remote pwn-5d6c4edd23.ccb.xctf.org.cn:9999 -> flag{5yfXGuVmu7XPuTJ0bJFqIUZSlMwarR61}
```

---

## Reflection

本题把 8 个独立校验纪元串成哈希/回执链，每层使用不同的校验原语：

- Epoch 0：GF(2^8) SPN 逆置换
- Epoch 1：12 轮 Feistel 逆向 + 数据区隐藏目标
- Epoch 2：模 2897 的带误差线性系统（42 维 CVP 格）
- Epoch 3：可逆 64-bit 变换 + 整除计数
- Epoch 4：模 251³ 的多项式求根 + 24-bit 并行穷举
- Epoch 5：80-bit 乘法泄漏的 16+16 bit MITM
- Epoch 6：GF(2) 奇偶校验码 + 低重量 syndrome MITM + 记录 HMAC oracle
- Epoch 7：双 64-bit 精确子集和（34 维 CVP 格）

关键经验与踩坑：

1. **`.text` 哈希参与密钥派生，不能 patch**：任意指令字节改动都会让后续记录无法通过认证；同时记录密钥链还绑定前序 receipt、已恢复输入前缀与 phase1/phase2 probe 摘要，必须严格按 Epoch 0→7 顺序完整复现。
2. **VM 解析细节决定成败**：Role B 的校验和初值与块结束后的 seed 更新始终使用原始 `seed`，只有每块 S-box 的 seed 链式更新为 `finalize(seed ^ hash_low32)`；Role C 初始 `x2/sp = 0xfff0`，漏掉该初始化会直接模拟失败。
3. **非唯一解要借下一层 HMAC oracle 过滤**：Epoch 1 的 Feistel 若取 `A_final=0` 会得到可通过本层但无法通过 B2 tag 的假候选；Epoch 4 的 B 高 24 bit、Epoch 6 的 `(input[48],input[54])` 同样用后续记录 HMAC tag 作 oracle 才唯一。
4. **格维数选择有讲究**：Epoch 2 把 32 个四进制数字拆成 64 个二进制位的 74 维格反而不易命中，直接用 32 个 `0..3` 数字的 42 维 CVP 格一次 BKZ-20 即可恢复；Epoch 7 是双 64-bit 精确子集和（无回绕），34 维 CVP 格同样优于暴力。
5. **利用 80-bit 乘法泄漏做 MITM**：Epoch 5 把 32-bit 未知数拆成两个 16-bit 半段，按 128-bit 乘高 80 bit 建表/查询，`O(2^16)` 即可恢复。
6. **动态验证注意反调试与本地缺 flag**：启动前会读取 `TracerPid` 并检查，GDB 需在程序阻塞于 `read(0)` 后再 attach；本地无 `/flag` 时完整输入仍打印 `Verify Failed`，需看最终 cmp 是否相等或发往远端服务。
7. **零和平衡项与隐藏记录表**：规格说明指出校验字节码中成对的 `x ^= mask(r); ...; x ^= mask(r)` 在合法输入下净贡献恒为零，仅用于增加静态噪声；记录表隐藏于 `.rodata` 的 64 KiB 固定区，可用表头 `u64 len + u64 sha256_prefix` 定位并校验整张表。理解了这两点可避免被静态噪声误导。
