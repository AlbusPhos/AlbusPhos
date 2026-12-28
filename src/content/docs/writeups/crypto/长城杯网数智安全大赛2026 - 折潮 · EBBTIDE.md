---
title: "长城杯网数智安全大赛2026 - 折潮 · EBBTIDE"
description: "六阶段密码与 VM 链：CSV 差分隐写、ACD 双簇恢复、LWE/HNP 格攻击、LPN 与多类 VM 校验，最终解出 AES-CBC 归档 flag。"
date: 2026-12-27
author: "AlbusPhos"
category: "Crypto"
subcategory: "Lattice Cryptanalysis & VM Chain"
tags: ["crypto", "lattice", "lwe", "hnp", "lpn", "acd", "crt", "vm", "wasm", "chacha20", "aes"]
difficulty: "Hard"
my_difficulty: "Insane"
event: "长城杯网数智安全大赛2026"
points: 516.53
solves: 1384
first_blood: false
cve: []
vuln_type: []
technique: ["acd-gcd-clustering", "small-secret-lwe-embedding", "hnp-lattice", "difference-hnp", "lpn-gf2-elimination", "crt-embedding-lattice", "vm-reverse-engineering", "chacha20-decryption", "aes-cbc-decryption"]
---

## Meta Info

### Challenge Statement

> 北岸水文站退役观测员留下三把锁 A/B/C 的水位观测日志、带双簇相关坏点的校准样本、六阶段严格串联的记录（LWE Gate 与 vault2.bin–vault6.bin）及最终归档包 archive.enc，并附带一个去符号校验工具 tide_verify。日志中混有仪器故障帧；校准样本包含真假两个自洽记录簇；tide_verify 内部将自身完整可执行代码段（[__executable_start, etext)）的 SHA-256 混入全部阶段密钥与回执派生，并在六阶段校验中依次使用内联栈 VM、RV32IM、TIDE VM、位流寄存器 VM、wasm32 与加密线程码 VM。请从公开附件与 tide_verify 出发，按序复原全部秘密并解出归档中的 flag，也可通过 `./tide_verify <attachments_dir> <solution_file>` 本地自验。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| `README.txt` | 382 B | Text | `babe80746e99d2b236dc4679f2f6c59994feb1ca39b02ba031e521c46ed957fe` | 题目简要说明 |
| `params.json` | 1050 B | JSON | `7216406bf02562dabda1c2209b55103930b745af400edb7d7bc9fc446d34781e` | 锁定义、calibration binding 目标值、ACD 记录哈希 |
| `logbook.txt` | 4432 B | Text | `e169e98c8aba36ac296a1f85dbd98c77c225e479b58904f0af1aca35d6bf87a5` | 完整规则、receipt/vault 说明与 solution.txt 格式 |
| `A_north.csv` | 38509 B | CSV | `04e1311bec3fc58e39ac7f65bd35dfd4b57889f2de55a64404e6facc7ed78d4e` | Lock A north 水位日志（3600 行） |
| `A_south.csv` | 38507 B | CSV | `bc300f0fdf6f9bbbac6da7253ce8a2143ca75d8c59d83aee5976d84afade5ae2` | Lock A south 水位日志（反转 contact，3600 行） |
| `A_tailrace.csv` | 38506 B | CSV | `4ac07339158b4524d73b972653fb8266a1df96bce9443588777826607b9cab12` | Lock A tailrace 水位日志（3600 行） |
| `B_north.csv` | 38508 B | CSV | `0708e93cc986ad58bb95b9d59d8d45c53fb8b996d2ccad190372253c24045c93` | Lock B north 水位日志（3600 行） |
| `B_south.csv` | 38508 B | CSV | `88b584bd363c01c0bfb519c2030882c7252583123e2851c1debdd74bfb3f193f` | Lock B south 水位日志（反转 contact，3600 行） |
| `B_tailrace.csv` | 38506 B | CSV | `d1484b0c3615e4e066775eb237f43535b268f82cccd7900a3278835a36ae0fe4` | Lock B tailrace 水位日志（3600 行） |
| `C_north.csv` | 38506 B | CSV | `0e76c7d9db3e354fc1c9e8d9a63e977f1c59bddadb1d0b99ce57b4394dcd48e7` | Lock C north 水位日志（3600 行） |
| `C_south.csv` | 38506 B | CSV | `4a81059e9708b1682347d82d9fa1e9a6d84b3bbc66a02fea9e505c84adc481dd` | Lock C south 水位日志（反转 contact，3600 行） |
| `C_tailrace.csv` | 38506 B | CSV | `3eaa885893fc76d84dab952842f2732df4680daea5e3dfb1579f465a088f6f32` | Lock C tailrace 水位日志（3600 行） |
| `acd_A.json` | 7821 B | JSON | `38afd8dcfe05f5adf5e92d74b952621f53ec02f5cb6f1143c648b73b8ffae830` | 48 条 512-bit ACD 样本（双簇） |
| `acd_B.json` | 7821 B | JSON | `ce6cd10d62ee05abaa1eac093a16489daff55b1a9e036910202c113b59b8851a` | 48 条 512-bit ACD 样本（双簇） |
| `acd_C.json` | 7822 B | JSON | `ed8fc4ef2e95a024e529c4958a5936f8b8b96950a6112b397b94b80cb0034f5b` | 48 条 512-bit ACD 样本（双簇） |
| `lwe_gate.json` | 665 B | JSON | `f930d5487165c9c6903903dc54074c82462235abb5d0a3d2de5052db1f1eb0b3` | 56 行 q=2897 观测向量 b 与行承诺 |
| `vault2.bin` | 11916 B | Binary | `4d600c84844156886506f4e1e8e058bf6cacaa5dd8a19a4dd717e9ee58858ab0` | Stage 2 密封记录（ChaCha20 + HMAC-SHA256） |
| `vault3.bin` | 26269 B | Binary | `a349e24a41014c12ef83dd328f6e19fc8f89ec3ac0387565baa098b8950b90e6` | Stage 3 密封记录（ChaCha20 + HMAC-SHA256） |
| `vault4.bin` | 2796 B | Binary | `3acb40d34bc0477584d71f05517b18bc3766787b31437513a0a2c5e7c18c91ef` | Stage 4 密封记录（ChaCha20 + HMAC-SHA256） |
| `vault5.bin` | 8935 B | Binary | `4a6892cfb29fe0b50da27b6edf09acc1aa5b255e00055939228a7c6c3ddf2275` | Stage 5 密封记录（ChaCha20 + HMAC-SHA256） |
| `vault6.bin` | 45404 B | Binary | `db8d95bfdd1a3173db753ffef045ceaeca9009d533f43788a74b990c279fbadc` | Stage 6 密封记录（ChaCha20 + HMAC-SHA256） |
| `archive.enc` | 64 B | Binary | `6c794024d2488073c69b49efbbfd9aa83260c059f12844cc8dcc1e5134896ce6` | AES-128-CBC 归档密文 + HMAC tag |
| `tide_verify` | 55632 B | ELF 64-bit PIE | `53e66245268c2cc7e3c65b0e39a21bc6eb28388d228b4bb937308efbc51ffc6e` | 去符号校验器；其代码段哈希参与全部 KDF，不可修改 |

### Local Verification

```bash
./tide_verify . solution.txt
# flag{8d8e4ba3-ea89-4234-b81a-91fc46d85cec}
# exit code 0
```

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| Python | 3.14.11 |
| fpylll | 0.6.4 |
| Python cryptography | 48.0.1 |
| wasm2wat (WABT) | 1.0.42 |
| file | 5.47 |

### Flag

```text
flag{8d8e4ba3-ea89-4234-b81a-91fc46d85cec}
```

---

## Summary

本题是一条由密码学与六类自定义虚拟机/校验程序串联起来的六阶段证据链：先用 `tide_verify` 代码段哈希得到全局 `kdf_text`，从 CSV 水位日志的差分标记恢复三把锁的 `gA/gB/gC`，用 ACD 双簇 GCD 聚类与 LLL 恢复模数候选并由 calibration binding 锁定 `(A0, B0, C1)`；随后依次解开 Stage 1 LWE Gate 的 `x`、vault2 的 HNP `d2` 与 LWE `x2`、vault3 的 LPN `mask` 与 LWE `x3`、vault4 的 LWE `x4`、vault5 的平方关系 `s5` 与 CRT 格 `x5`、vault6 的差分 HNP `d6` 与 LWE `x6`。从 Stage 3 起，每级的 verdict 与 secret 通过 receipt frame 链入后续密钥派生；最后用 `master2 + master6 + R6 + kdf_text` 派生 AES-128 key，并在 IV 派生中额外混入 `aA/aB/aC`，解密 `archive.enc`。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["tide_verify[0:0xa611] -> kdf_text"] --> B["CSV 水位差分标记 + 哈希掩码 -> gA/gB/gC"]
    B --> C["ACD 双簇 GCD + LLL -> 模数候选 -> calibration binding -> aA/aB/aC"]
    C --> D["Stage 1 LWE Gate -> x -> master2"]
    D --> E["vault2: HNP d2 + LWE x2 + RV32IM -> master3"]
    E --> F["vault3: LPN mask + LWE x3 + TIDE VM -> R3/master4"]
    F --> G["vault4: LWE x4 + BKZ + 位流寄存器 VM -> R4/master5"]
    G --> H["vault5: 251^3 平方关系 s5 + CRT 格 x5 + wasm32 -> R5/master6"]
    H --> I["vault6: 差分 HNP d6 + LWE x6 + 线程码 VM -> R6"]
    I --> J["AES-128-CBC 解密 archive.enc -> flag"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ file tide_verify
tide_verify: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 4.4.0, stripped
```

- 附件共 23 个原始文件：`params.json`、`logbook.txt`、`README.txt`、`lwe_gate.json`、9 份水位 CSV（A/B/C × north/south/tailrace）、3 份 ACD 样本 `acd_{A,B,C}.json`、5 个保险库 `vault2.bin`～`vault6.bin`、`archive.enc` 与 `tide_verify`。
- `logbook.txt` 完整说明了规则：代码段哈希 `kdf_text` 参与所有密钥与回执派生，**不能修改 `tide_verify` 任何指令字节**；`solution.txt` 为逐行 `key=value` 的明文提交文件，共 13 个字段（`aA/aB/aC/x/d2/x2/mask/x3/x4/s5/x5/d6/x6`）；Stage 3 起每级的 receipt frame 为 `SHAKE256(prev_key || label || le32(verdict) || stage_secret || kdf_text, 32)`。
- `params.json` 给出三把锁的 CSV 映射、ACD 文件和 calibration binding 目标值 `237d5195f3021862e9db36854dcf3e330ccca7242973c94e8b28f34085cf3a6e`，并列出三份 ACD 文件的 SHA-256。
- `lwe_gate.json` 只公开 56 行观测向量 `b`（`q = 2897`）与行承诺；采样矩阵 `A` 和行权重需从模数三元组派生的 `SALT_1` 展开。
- 5 个 vault 均为相同结构的密封记录；`archive.enc` 仅 64 字节；`./tide_verify . solution.txt` 可用最终 `solution.txt` 在本地直接得到 flag 且退出码为 0。

### Decision Reasoning

基于以上信息的方向判断：

- 校验器把自身代码段哈希混入每一级密钥 → 第一步必须固定 `kdf_text = SHA256(tide_verify[0:0xa611])`，全程只做静态分析与离线计算，绝不 patch 二进制。
- 日志规则、ACD binding 与 solution 字段之间存在严格的先后依赖 → 按“CSV 得到 `g` → ACD 得到模数候选并绑定唯一三元组 → Stage 1 恢复 `x` → 逐级解 vault”的线性顺序推进，每级用 HMAC tag 或 verdict 做离线自校验，避免把错误中间值带入下一层。
- vault2～vault6 每层都封装了不同 VM 的校验程序，且下一层坏行索引/误差界依赖上一层 verdict 或 secret → 只有先把上一级 secret 与 verdict 算对，才能正确派生下一级 KDF 与 VM 上下文，必须严格串行。
- `solution.txt` 的 13 个字段正好对应每级恢复的秘密 → 最终以 `tide_verify` 返回 flag 且退出码 0 作为整条链正确性的总验收。

---

## Workflow

### Step 1: 代码段哈希 `kdf_text` 与全局不可修改约束

`tide_verify` 把自身可执行代码段 `[__executable_start, etext)` 的 SHA-256 混入全部阶段密钥与回执派生，因此全程不能修改二进制。最终使用的 `kdf_text` 为：

```text
kdf_text = SHA256(tide_verify[0 : 0xa611])
         = 9edb5f7046d3573a0204f416fb92d38c01f8633e38ef12463d545ef015c808f3
```

这里的范围不是单纯 `.text`，而是 ELF 虚拟地址 `0` 到 `.fini` 结束的 `0xa611` 字节。

> 任何对 `tide_verify` 的修改（包括 patch 校验逻辑或附加调试器改写）都会改变 `kdf_text`，导致所有 key、receipt 与归档 MAC 全部失配；因此后续所有计算都在附件与独立分析脚本中完成。

### Step 2: 水位 CSV：步长、损坏帧与笔字 `g`

#### 步长与标记位置

对每条 CSV 的 `water_cm` 构造 out-of-band 指示序列：

```text
I[n] = 1  iff  water[n] < 21 or water[n] > 79
```

对自相关做峰值统计，所有 pen 的共同峰值在 lag `s = 5`：

```text
s = 5
```

正常 basin noise 在 25–75 cm，不会触发 out-of-band；隐藏的 mark 序列是等差采样。三个 station 的第一个 mark 位置（1-indexed seq）为：

| station | first seq | mark 数 | lock-word bits |
|---|---:|---:|---|
| north | 113 | 86 | 0..85 |
| south | 194 | 85 | 86..170 |
| tailrace | 196 | 85 | 171..255 |

#### 差分 bit、故障帧与笔字

每个 mark 按 `s = 5` 向前采样。水位 `> 50` 翻转当前 contact state，`<= 50` 不变；`water = 999.99` 为仪器故障帧，不翻转 state，但记录当前 local mark index。South 通道额外反转 contact。每个 mark 输出 `state xor invert` 作为 differential bit。

故障帧局部 mark index 的并集即：

```text
BAD_IDX = {4, 11, 13, 18, 19, 33, 43, 44}
```

每个 station 的 bit 串先与 label

```text
EBBTIDE/<lock>/<station>
```

的 SHA-256 前 16 字节（按大端 128-bit）取低 `nbits` 位异或，再放入 lock word 对应的 bit 区间。恢复出：

```text
gA = e1429560ada2632d927c69ebb0427f5b16b38c57a20c59e98eaba811cd3e93d7
gB = fed2f7381fb792e5d37d959654db3a580a609312652651c2f400c61bf42bfcf7
gC = 2a12f02298bc555a78b4a6b4be008a8f44e5b12e105fd3e21b0a679119461f7d
```

> `s=5` 是全部 pen 的 out-of-band 自相关唯一最大峰，且 `BAD_IDX` 会在 Stage 1 用于丢弃异常行，后续 ACD binding 也要用到 `gA/gB/gC`，因此这一步必须先把三把锁的 256-bit 笔字完整拼对。

### Step 3: ACD：模数候选与 calibration binding

每个 `acd_X.json` 有 48 条 512-bit 记录。两两做 GCD 后可以分成两个 24 条记录的簇，每簇所有记录共享一个 112-bit 因子 `d`。

把簇内记录除以 `d`：

```text
y_i = x_i / d
```

得到约 400-bit 的 `y_i = q_i * c + e_i`，其中 `c` 是 144–145-bit 因子，`|e_i| < 2^112`。对 24 个 `y_i` 构造同时逼近格：

```text
[ K, y_1, y_2, ..., y_23                 ]
[ 0, -y_0, 0, ..., 0                     ]
[ 0, 0, -y_0, ..., 0                     ]
...
```

取 `K = 2^112`，LLL 后从短向量恢复系数向量 `[q_i]`，再按加权平均 `c = round(Σ q_i y_i / Σ q_i^2)` 恢复因子 `c`。真实 256-bit 模数候选是：

```text
a = d * c
```

下文中 `be32(x)` 表示 32 字节（256-bit）大端定长编码，`be128` / `be64` 分别表示 16 / 8 字节大端，`le32` 表示 4 字节小端。

每个锁有两个候选，共 8 个三元组。按日志给出的 binding：

```text
SHA256("EBBTIDE/cal"
       || be32(gA) || be32(aA)
       || be32(gB) || be32(aB)
       || be32(gC) || be32(aC))
```

唯一命中

```text
237d5195f3021862e9db36854dcf3e330ccca7242973c94e8b28f34085cf3a6e
```

的三元组是 `(A0, B0, C1)`：

```text
aA = be16c29061c847575c6c0bbc5ecf575ea5033999bc9a52e826239fbdcc38c4b1
aB = 848290a2faf538c31689102b5f6cbf6a8a20359470d95a180775228233060845
aC = a73c8fac5b0f0d6dee861673618eb52e18c5288bc370fa9c2b485cbd16acb17f
```

> 单个 ACD 文件的两个簇各自都能自洽，所以不能只凭“某个簇能凑出因子”判断真假；必须把三把锁的候选组合代入全局 calibration binding，由唯一命中的哈希锁定真实模数三元组 `(A0, B0, C1)`。

### Step 4: Stage 1 — LWE Gate 恢复 `x`

#### 参数与派生

```text
SALT_1 = SHA256(be32(aA) || be32(aB) || be32(aC))[:16]
```

从 `SALT_1` 派生：

```text
A = SHAKE256(SALT_1 || "EBBTIDE/lwe1/A", 0xe00)
    按 little-endian u16 读取，再 mod 2897，得到 56 × 32 矩阵

W = SHAKE256(SALT_1 || "EBBTIDE/lwe1/W", 0x1c0)
    按 little-endian u64 读取，得到 56 个 row key
```

丢弃 `BAD_IDX` 对应的行，剩下 48 条 clean rows。将 clean rows 按 `W[row]` 升序排序，排序后位置 `pos` 的行权重为：

```text
w[row] = 1 << (pos // 6)
```

因此权重 `1,2,4,...,128` 各出现 6 次。损坏行权重取：

```text
w[row] = 1 << (W[row] & 7)
```

#### 约束与求解

未知向量：

```text
x_j ∈ [-2, 2], j = 0..31
```

对 clean row：

```text
e_i = centered_2897(b_i - A_i · x)
|e_i| <= 2 * w_i
```

内联栈 VM（`tide_verify` 中 `0x6e30`）还要求：

1. 48 条 clean rows 中，每个权重类恰好 6 行；
2. clean rows 满足 `|e_i| <= 2 w_i`；
3. `x_j ∈ [-2,2]`；
4. 对 `[e_0..e_55, x_0..x_31]` 做 FNV-1a（有符号值按 32-bit 二补码），结果必须为：

```text
0x9368cc31
```

按权重升序取前 24 条 clean rows（权重为 `1,2,4,8`），构造小秘密嵌入格：

```text
rows 0..m-1   : [ q * I_m         | 0      | 0 ]
rows m..m+n-1 : [ A 的列向量       | I_n    | 0 ]
最后一行        : [ -b_0..-b_{m-1} | 0      | K ]
```

其中 `m=24, n=32, K=64`。目标短向量是：

```text
[-e_0, ..., -e_{m-1}, x_0, ..., x_31, K]
```

LLL 很快找到候选，再代入全部 48 条 clean rows 校验，得到：

```text
x =
[-2, 1, -1, 2, 1, -2, 0, 0, -1, 0, -1, 1, 2, 1, -2, -2,
 0, 0, 1, 1, -1, 2, 2, 1, 0, -2, -2, 0, 1, 1, 0, 0]
```

在 `x` 字节表示中，按 `bytes(v & 0xff for v in x)` 写入后续 KDF。

> 这一层的 LWE 维度不高，但权重分配和 `BAD_IDX` 都来自前一步证据；求出 `x` 后必须用全部 48 行以及 FNV-1a 约束 `0x9368cc31` 复验，才能进入 vault2。

### Step 5: 通用保险库格式与主密钥/回执链

`vault2.bin`～`vault6.bin` 的结构均为：

```text
nonce[12] || ciphertext || tag[16]
```

给定当前 master seed `masterN`：

```text
K_N = SHA256("tide_vaultN/k" || masterN)
M_N = SHA256("tide_vaultN/m" || masterN)

tag16 = HMAC-SHA256(M_N, nonce || ciphertext)[:16]

plaintext = ChaCha20(K_N, counter=1, nonce12) XOR ciphertext
```

ChaCha20 是标准 RFC 8439 20 轮，初始 32-bit block counter 设为 `1`（不是 0）。`tide_verify` 内部只比较 HMAC 的前 16 字节与文件末尾 tag。

master 与 receipt 链：

```text
master2 = SHA256("tide_s2"
                 || be32(aA) || be32(aB) || be32(aC)
                 || bytes(x[32])
                 || kdf_text)

master3 = SHA256("tide_s3"
                 || master2
                 || be128(d2)
                 || bytes(x2[48])
                 || kdf_text)

R3 = SHAKE256(master3 || "EBBTIDE/R3" || le32(verdict3)
              || secret3 || kdf_text, 32)
master4 = SHA256("tide_s4" || master3 || R3 || kdf_text)

R4 = SHAKE256(master4 || "EBBTIDE/R4" || le32(verdict4)
              || bytes(x4[32]) || kdf_text, 32)
master5 = SHA256("tide_s5" || master4 || R4 || kdf_text)

R5 = SHAKE256(master5 || "EBBTIDE/R5" || le32(verdict5)
              || bytes(x5[32]) || kdf_text, 32)
master6 = SHA256("tide_s6" || master5 || R5 || kdf_text)

R6 = SHAKE256(master6 || "EBBTIDE/R6" || le32(verdict6)
              || bytes(x6[52]) || kdf_text, 32)
```

注意：不存在 `EBBTIDE/R2`，`master3` 直接混合 `master2 + d2 + x2`。

已恢复的主链值：

```text
master2 = 20838c36556265cb7c4dbe8f9040e3a25c9b04797bf26dfa47ae90c0f9022920
master3 = f02e2fa44da99c96a0b616f8226ec6a145839fe6e8525f4bdf9cc2b5e77c2aeb
master4 = dea379211dd943f3322c8afda57cb427b7f0384f01229cb279965657e839480c
master5 = 1d30463dfb04bba617922ee4235bde088ccf69bba7d713e848e18ae4cffd61ad
master6 = 42814d39ccc32ad49c879a94bb86db4fdefdae538443a907019919c99d215072
```

> vault 的 HMAC-SHA-256 覆盖完整的 `nonce || ciphertext`，只是校验时只比较输出前 16 字节与文件末尾 16 字节 tag；另外 ChaCha20 counter 从 `1` 开始。这两处细节若按常见写法实现会直接导致解密乱码；每解开一级都先用对应 `K_N/M_N` 校验 tag，再计算下一级 master。

### Step 6: Stage 2 — vault2（`d2`、`x2`、RV32IM）

使用 `master2` 解密 `vault2.bin`，得到 `EBV2` 明文。主要布局如下：

```text
0x000: "EBV2"
0x004: 16 字节范围值 0x7fffffffffffffffffffffffffffffff
0x014: u32 = 16（HNP 样本数）
0x018: 16 组 (X_i, Y_i)，每组两个 16 字节大端 uint128，共 0x200 字节
0x218: q = 0x7fffffff, n = 48, m = 56
0x224: 56×48 矩阵 A2（u32 LE，0x2a00 字节）
0x2c24: 56 个 u32 的 b2 向量
0x2d04: u32 payload 长度 = 360
0x2d08: 360 字节 RV32IM 检查程序
```

#### `d2` 的 HNP

模数 `M = 2^127 - 1`，`y_i = max(1, Y_i mod M)`。关系是：

```text
X_i * d2 ≡ y_i + e_i (mod M)
|e_i| <= 65536
```

这是标准 HNP。构造格：

```text
[ M*S*I_16   0       0 ]
[ X_i*S      1       0 ]
[ -y_i*S     0       K ]
```

其中 `S = 2^111, K = 2^127`。LLL 得到：

```text
d2 = 0x6c54bd1ea08d54ff108097b0a10a02a5
```

#### `x2` 的 LWE

RV32IM 程序（从 `vault2` payload 提取）按如下方式派生 `x2` 的误差界：

1. 将 16 个 HNP 小误差按 32-bit 数做 FNV-1a，得到状态 `H`；
2. 对 56 行逐次迭代 LCG：

```text
state = state * 0x41c64e6d + 0x3039 mod 2^32
r = (state >> 16) mod 5
bound = 2 << r   ∈ {2,4,8,16,32}
```

3. `x2` 满足 48 维 LWE（Stage 2 的 56 行全部参与约束，没有 bad-row 过滤）：

```text
q = 2^31 - 1
n = 48
m = 56
x2_j ∈ [-15, 15]
e_i = centered_q(b_i - A_i · x2)
|e_i| <= bound_i
```

用 105 维 LLL 小秘密嵌入格直接解出：

```text
x2 =
[1, 4, -9, -6, -5, -15, 12, -12, -5, 7, -11, -15, 6, -13, 9, 14,
 -11, 13, -3, -9, -13, -1, 7, 3, 15, -9, 7, -1, -10, -6, -11, 11,
 7, 0, 13, 9, -3, 4, -15, 8, -6, -9, 9, -1, -14, 9, 1, -9]
```

RV32IM 程序还验证了 HNP 误差、全部 56 行的 LWE 误差界和 `x2 ∈ [-15,15]`，全部通过。由 `d2` 与 `x2` 计算得到 `master3`，进入 vault3。

### Step 7: Stage 3 — vault3（`mask`、`x3`、TIDE 栈 VM）

使用 `master3` 解密 `vault3.bin`，明文为 `EBV3`。主要布局如下：

- `0x00`：`"EBV3"`，`0x04 u32 = 1024`，`0x08 u32 = 12`；
- `0x0c..0x300b`：1024 条 `(a_i, b_i, c_i)`（每条 12 字节，`c_i ∈ {0,1}`），用于 LPN；
- `0x300c`：`q = 2^31 - 1`, `n = 52`, `m = 60`；
- `0x3018`：60×52 u32 矩阵 `A3`；`0x60d8`：60 个 u32 的 `b3`；
- `0x61c8`：payload 长度 1205；`0x61cc`：5 字节指令的栈式 TIDE VM 程序（241 条指令）。

#### `mask` 的 LPN + 哈希约束

`mask` 为 64-bit，`mask_lo = low32(mask)`, `mask_hi = high32(mask)`。

约束 1：base-33 滚动哈希：

```text
h = 0
for byte in mask.to_bytes(8, "little"):
    h = (h * 33 + byte) mod 2^32
h == 0xd60accb6
```

约束 2：1024 条 LPN 奇偶校验：

```text
parity_i = (popcount(a_i & mask_lo) + popcount(b_i & mask_hi)) mod 2
mismatch = #{i : parity_i != c_i}
mismatch < 97
```

用随机选 64 行做 GF(2) 高斯消元 + 校验筛选，很快得到：

```text
mask = 0x2f6291cc8ff3eb1b
mismatch = 65
```

#### `x3` 的 LWE 与 VM 校验

VM 先通过 mask 计算 LCG 初始状态：

```text
s = 0x811c9dc5
for byte in mask.to_bytes(8, "little"):
    s = (s * 0x01000193 + byte) mod 2^32
state = s ^ 0x6e4a19d3
```

对 60 个误差逐个生成：

```text
state = state * 0x41c64e6d + 0x3039 mod 2^32
bound_i = 2 << ((state >> 16) mod 5)   ∈ {2,4,8,16,32}
```

LWE 约束：

```text
q = 2^31 - 1
n = 52
m = 60
x3_j ∈ [-15, 15]
e_i = centered_q(b3_i - A3_i · x3)
|e_i| <= bound_i
```

用 113 维格 LLL 解出：

```text
x3 =
[15, -2, 4, -8, 2, 5, 4, 10, 9, 7, 5, -8, 7, 12, -12, 1,
 -3, 4, 10, 6, 14, -6, 3, 7, -14, -5, -7, -5, -12, 1, -9, 9,
 0, 1, -1, -12, 3, -5, -1, 11, -13, -11, 4, 13, 0, 7, 1, 0,
 5, 10, -14, -6]
```

VM 额外检查：

```text
FNV1a_32([abs(e_i) for i in 0..59]) ^ mask_lo ^ mask_hi
    == 0xbc3a2fcf
```

因此：

```text
verdict3 = 0xbc3a2fcf
secret3  = be64(mask) || bytes(x3[52])   # 60 字节
```

并得到：

```text
R3 = 8135244e65bb623b6268dff5a6958e354164debb2f4716460e3dfba5d57113dd
```

### Step 8: Stage 4 — vault4（`x4`、位流寄存器 VM）

使用 `master4` 解密 `vault4.bin`，明文为 `EBV4`。布局如下：

```text
0x000: "EBV4"
0x004: q = 4099
0x008: n = 32
0x00c: m = 56
0x010: b4[56]（u32 LE，共 224 字节）
0x0f0: u32 payload 长度 = 2524
0x0f4: 位流寄存器 VM payload
```

派生：

```text
A4 = SHAKE256(master4 || "EBBTIDE/lwe4/A", 0xe00)
     按 u16 LE 读取 mod 4099，得到 56×32 矩阵

W4 = SHAKE256(master4 || "EBBTIDE/lwe4/W", 0x1c0)
     按 u64 LE 读取，得到 56 个 row key
```

坏行索引：

```text
p4idx = SHAKE256(le32(verdict3) || "EBBTIDE/p4idx", 0x30)
```

将输出按 u16 LE 读取，取 `idx % 56`，去重直到 8 个：

```text
坏行集合 D = {0, 2, 6, 21, 23, 33, 37, 38}
```

48 条 clean rows 按 `W4` 升序排序，位置 `pos` 的权重为 `1 << (pos // 6)`；坏行权重为 `1 << (W4[row] & 7)`。

`x4` 的 LWE：

```text
x4_j ∈ [-3, 3]
e_i = centered_4099(b4_i - A4_i · x4)
对 clean row：|e_i| <= 2 * w_i
```

这一层在 LLL 后还需要 BKZ（block size 20）才能把目标短向量从噪声向量中分离出来。恢复：

```text
x4 =
[1, 1, -1, 3, -3, -1, 0, 1, 3, 3, -3, 2, -3, -1, -1, 2,
 2, 3, -1, 2, 3, 3, 2, 2, -1, 0, -3, 2, -3, 0, 1, -1]
```

位流 VM 使用 MSB-first 位流，5-bit opcode，32 个 u32 寄存器，200 个 u32 内存：

```text
mem[0..55]    = residual[56]
mem[56..111]  = weight[56]
mem[112..167] = clean_flag[56]
mem[168..199] = x4[32]
```

它检查 clean rows 的 `|residual_i| <= 2 * weight_i` 和 `|x4_i| <= 3`，然后返回（负值按 32-bit 二补码）：

```text
FNV1a_32( (e_i, weight_i) for i=0..55 || x4[32] )
```

若任一约束失败则返回 0。恢复得到：

```text
verdict4 = 0x78de1314
```

并得到：

```text
R4 = 161fbf6d46a0fca2a76e591c362b1aa61d960a5ebecd50fc1d79f9d8ad665f1a
```

### Step 9: Stage 5 — vault5（`s5`、`x5`、wasm32）

使用 `master5` 解密 `vault5.bin`，明文为 `EBV5`。内容结构：

```text
0x004: 12 个 u32  H12[0..11]
0x034: 12 个 u64  H64[0..11]
0x094: 4 个 u64 常量：
         Cmod0 = 0x0195e1597e701931
         Cmod1 = 0x016a5814eb026b43
         Ctar0 = 0x00bac6c0f9a9d9b4
         Ctar1 = 0x00c5ad3509d71e49
0x0b4: 4 个 block，每个 block 32 个 u64：blk0, blk1, blk2, blk3
0x4b4: u32 wasm 长度 = 7699
0x4b8: 嵌入式 wasm32 模块
```

WASM 模块只有一个导出函数 `c`，使用一页内存。它使用非标准 i64 地址，`wasm2wat` 需要加 `--no-check` 才能反汇编。

从 12 个平方关系恢复 `s5`：

```text
(s5 + H12[i])^2 ≡ H64[i] (mod 251^3)
```

WASM 内部用 Hensel lifting 从 mod 251 提升到 mod 251^3（`251^3 = 15813251`）。直接枚举 `s5 ∈ [1,250]` 也只有一个解：

```text
s5 = 119
```

对应根：

```text
s5 + H12 = [187,149,321,361,339,333,132,261,262,290,271,233]
```

`x5` 的区间与两个模线性方程：先检查 `|x5[i]| <= |x4[i]| + 1`，WASM 检查两条线性同余：

```text
sum_i blk0[i]*x5[i] + blk2[i]*x4[i] ≡ Ctar0 (mod Cmod0)
sum_i blk1[i]*x5[i] + blk3[i]*x4[i] ≡ Ctar1 (mod Cmod1)
```

由于 `gcd(Cmod0, Cmod1) = 1`，用 CRT 将两个同余合并为模 `Cmod0*Cmod1`（约 114 bit）的单个线性同余，再构造 34 维嵌入格；LLL 直接找到满足全部区间约束的解：

```text
x5 =
[2, -1, 1, 0, -1, 0, 1, 0, -2, 1, 4, 2, 4, 2, 2, 2,
 1, 1, 0, 0, 3, -4, -2, -2, 0, 0, -2, -3, 3, 0, 0, 1]
```

verdict5：WASM 使用 64-bit FNV-1a 计算（`u64(x5[i])` 取 64-bit 二补码）：

```text
h = 0x811c9dc5
for i=0..11:
    h = (h ^ (H12[i] + s5)) * 0x01000193 mod 2^64
for i=0..31:
    h = (h ^ u64(x5[i])) * 0x01000193 mod 2^64

verdict5 = low32((h ^ s5) * 0x01000193 mod 2^64)
```

结果：

```text
verdict5 = 0x54e55f6a
R5       = 479bf2ca475a0f1f838241aa77f885f79d0a3164a4663a6fe80a3144a05f6921
```

### Step 10: Stage 6 — vault6（`d6`、`x6`、加密线程码 VM）

使用 `master6` 解密 `vault6.bin`，明文为 `EBV6`。结构：

```text
0x000: "EBV6"
0x004: 14 字节 info field = c4b1cca47ce470d583d86a834570
0x012: u32 = 16
0x016: 16 组 (A_i, B_i)，每个 16 字节大端 uint128，共 0x200 字节
0x216: q = 0x7fffffff, n = 52, m = 60
0x222: 60×52 矩阵 M
0x32e2: 60 个 u32 的 b 向量
0x33d2: payload 长度 = 32106
0x33d6: encrypted thread-code VM payload
```

#### info 检查与 `mismatch_count`

```text
seed8 = SHAKE256(R5 || "EBBTIDE/s6/info", 8)
      = 7645836ad89ed5cc
```

对该 seed，原生扩展函数 `0x8640(seed8)` 输出 14 字节（前 6 字节为固定前缀）：

```text
c4b1cca47ce4 || reversed(seed8)
= c4b1cca47ce4ccd59ed86a834576
```

与 vault6 存储的 14 字节：

```text
c4b1cca47ce470d583d86a834570
```

比较，共有 3 个字节不同（位置 6、8、13）：

```text
mismatch_count = 3
```

这个值会进入最终 verdict，而不是直接失败。

#### `d6` 的差分 HNP

`d6` 为 127-bit：

```text
0 <= d6 < 2^127
M = 2^127 - 1
C_i = (A_i * d6 - B_i) mod M
```

注意：单个 `C_i` 并不小，它们共享一个共同的大偏移；只有差值小：

```text
D_i = (C_i - C_0) mod M
```

主程序将 `D_i` 映射为 32-bit：

```text
z_i = low32(D_i)
if D_i >= 2^126:
    z_i = (z_i + 1) mod 2^32
```

线程 VM 要求（按有符号 32-bit 解释，含 `z_0 = 0`）：

```text
|z_i| <= 0x1ffff
```

因此需要解差分 HNP。对 `i = 1..15`：

```text
(A_i - A_0) * d6 ≡ (B_i - B_0) + e_i (mod M)
```

构造与 Stage 2 类似的 HNP 格，LLL 恢复：

```text
d6 = 0x5be6085eb251db2c8c443de4afefe725
```

映射为有符号 32-bit 后的最大差分误差：

```text
max_i |z_i| = 111586
```

对应的有符号 `z_0..z_15` 为：

```text
[0, -70743, -105014, -25631, -95261, -105127, -20957, -36430,
 -54654, -15048, -111586, -58471, 2089, -68230, -5529, -5179]
```

#### `x6` 的 LWE

先对 `z[0..15]` 做 FNV-1a 32-bit：

```text
FNV1a_32(z[0..15]) = 0xbce9a35e
```

与 `R5[28:32]` 的大端 32-bit `0xa05f6921` 异或作为 LCG 初始种子：

```text
state = 0xbce9a35e ^ 0xa05f6921 = 0x1cb6ca7f
```

对 `k = 0..59` 生成 bounds：

```text
state = state * 0x41c64e6d + 0x3039 mod 2^32
w_k = 1 << ((state >> 16) mod 5)    # 1,2,4,8,16
```

约束：

```text
q = 2^31 - 1
n = 52
m = 60
x6_j ∈ [-15, 15]
e_k = centered_q(b6_k - M_k · x6)
|e_k| <= 2 * w_k
```

用 113 维 LLL 解出：

```text
x6 =
[10, -4, 11, 11, -6, -5, -6, 13, 11, 0, -4, 0, 5, -14, -13, 13,
 1, 7, -2, -3, 11, -6, 3, 3, 14, -5, -15, 10, -15, 1, -2, -9,
 0, 14, 3, 15, 5, 7, -13, -9, 1, 15, 7, -9, 7, -9, 5, -6,
 -14, 3, -9, -5]
```

#### 249-dword verdict 与线程码 VM

规范 verdict 数组 `V` 共 249 个 dword：

```text
V[0..15]       = z[0..15]
V[16]          = mismatch_count = 3
V[17 + 2k]     = residual_k       (k = 0..59)
V[18 + 2k]     = weight_k         (k = 0..59)
V[137..188]    = x6[0..51]        (int32)
V[189..248]    = weight_0..59
```

其中负的 `z_i`、`residual_k`、`x6_j` 均按 32-bit 二补码参与 FNV-1a。
线程码 VM 还分别检查 `|z_i| <= 0x1ffff`、`|residual_k| <= 2*weight_k` 和 `|x6_j| <= 15`；
任一检查失败时输出 0。

计算：

```text
verdict6 = FNV1a_32(V) = 0xbac839af
```

加密线程码 VM：

- keystream：`SHAKE256(R5 || "EBBTIDE/evmks", 32106)`；
- 逐字节 XOR 解密 payload；
- 每条指令 3 字节；`dest = b0 & 0xf`, `opcode = b0 >> 4`；
- 共 10702 条指令；
- opcode 0: 立即数加载，1..7: add/sub/mul/xor/and/shl/shr；8: load，9: store，10: `reg[b2] >= reg[b1]`，11: `reg[b1] < reg[b2]`，12: abs，13: 输出 `reg[dest]` 并返回 1；
- 上下文内存 256 个 dword：

```text
[0..13]    = header14
[16..23]   = seed8
[32..47]   = z[0..15]
[48..107]  = residual[60]
[108..159] = x6[52]
[160..219] = weights[60]
```

VM 要求返回 1 且输出 `0xbac839af`，实际执行全部 10702 条指令后完全匹配。因此：

```text
verdict6 = 0xbac839af
secret6  = bytes(x6[i] & 0xff for i in 0..51)
R6       = 9dc10c24b3a052428fd0210ed277a14e34c15c974a554d118c173ec986e164f4
```

### Step 11: 最终归档解密

最终密钥与 IV：

```text
H_final = SHA256("tide_final"
                 || master2
                 || master6
                 || R6
                 || kdf_text)

        = 2a2a2183d4a79749b5b8f268a912ffaa77d29d739f6494879e776d025962f7d5
```

AES-128 key 为前 16 字节：

```text
AES_KEY = 2a2a2183d4a79749b5b8f268a912ffaa
```

IV 派生：

```text
H_iv = SHA256("tide_final_iv"
              || master2
              || master6
              || be32(aA) || be32(aB) || be32(aC)
              || kdf_text)

     = 573b8daa8c00b913708b9906d278ac82fd2e80899af5fbac15794fee22433a89
```

AES-CBC IV：

```text
AES_IV = 573b8daa8c00b913708b9906d278ac82
```

归档 MAC key：

```text
AR_MAC_KEY = SHA256("tide_ar_m" || AES_KEY)
           = f22418b76fdc2bbfce00d27aa59931f6a75a32d8d7481ba6d56d51f240d3b831
```

`archive.enc` 共 64 字节，布局为 `ciphertext[48] || tag[16]`。校验：

```text
HMAC-SHA256(AR_MAC_KEY, ciphertext)[:16]
    = 9bfa02353e06b59a8ccafd3eac29ced0
```

与文件末尾 tag 一致。使用 `AES-128-CBC(key=AES_KEY, iv=AES_IV)` 解密并去除 PKCS#7 填充（pad = 6），得到：

```text
flag{8d8e4ba3-ea89-4234-b81a-91fc46d85cec}
```

### Step 12: 本地自验

将全部恢复结果写入 `solution.txt` 后执行校验器：

```bash
./tide_verify . solution.txt
```

输出：

```text
flag{8d8e4ba3-ea89-4234-b81a-91fc46d85cec}
```

退出码为 `0`，说明六阶段校验、所有回执链与最终归档解密全部通过。

---

### Complete Solution

`solution.txt` 是题目要求的统一提交文件（逐行 `key=value`，大整数十六进制）：

```ini
aA=be16c29061c847575c6c0bbc5ecf575ea5033999bc9a52e826239fbdcc38c4b1
aB=848290a2faf538c31689102b5f6cbf6a8a20359470d95a180775228233060845
aC=a73c8fac5b0f0d6dee861673618eb52e18c5288bc370fa9c2b485cbd16acb17f
x=-2,1,-1,2,1,-2,0,0,-1,0,-1,1,2,1,-2,-2,0,0,1,1,-1,2,2,1,0,-2,-2,0,1,1,0,0
d2=6c54bd1ea08d54ff108097b0a10a02a5
x2=1,4,-9,-6,-5,-15,12,-12,-5,7,-11,-15,6,-13,9,14,-11,13,-3,-9,-13,-1,7,3,15,-9,7,-1,-10,-6,-11,11,7,0,13,9,-3,4,-15,8,-6,-9,9,-1,-14,9,1,-9
mask=2f6291cc8ff3eb1b
x3=15,-2,4,-8,2,5,4,10,9,7,5,-8,7,12,-12,1,-3,4,10,6,14,-6,3,7,-14,-5,-7,-5,-12,1,-9,9,0,1,-1,-12,3,-5,-1,11,-13,-11,4,13,0,7,1,0,5,10,-14,-6
x4=1,1,-1,3,-3,-1,0,1,3,3,-3,2,-3,-1,-1,2,2,3,-1,2,3,3,2,2,-1,0,-3,2,-3,0,1,-1
s5=119
x5=2,-1,1,0,-1,0,1,0,-2,1,4,2,4,2,2,2,1,1,0,0,3,-4,-2,-2,0,0,-2,-3,3,0,0,1
d6=5be6085eb251db2c8c443de4afefe725
x6=10,-4,11,11,-6,-5,-6,13,11,0,-4,0,5,-14,-13,13,1,7,-2,-3,11,-6,3,3,14,-5,-15,10,-15,1,-2,-9,0,14,3,15,5,7,-13,-9,1,15,7,-9,7,-9,5,-6,-14,3,-9,-5
```

#### Execution Result

```text
$ ./tide_verify . solution.txt
flag{8d8e4ba3-ea89-4234-b81a-91fc46d85cec}
$ echo $?
0
```

---

### Complete Script

下面给出完整的离线求解脚本 `ebbtide_solve.py`，只依赖题目原始附件以及 `fpylll`、`cryptography`。它会从 CSV、ACD 开始，依次恢复 `aA/aB/aC`、`x`、`d2/x2`、`mask/x3`、`x4`、`s5/x5`、`d6/x6`，计算所有 receipt，解密 `archive.enc`，并在当前目录写出 `solution.txt`。

```bash
pip install fpylll cryptography
python3 ebbtide_solve.py /path/to/attachments
# 再用原始校验器复验：
./tide_verify /path/to/attachments solution.txt
```

> 注意：脚本读取原始 `tide_verify` 的 `[0, 0xa611)` 计算 `kdf_text`，因此附件目录中的二进制不能是修改版。

#### ebbtide_solve.py

```python
#!/usr/bin/env python3
"""EBBTIDE offline full solver.

Usage:
    python3 ebbtide_solve.py <attachments_dir>

Dependencies:
    pip install fpylll cryptography

Requires the original, unmodified tide_verify in attachments_dir because its
code segment SHA-256 participates in every KDF/receipt.
"""
import csv
import hashlib
import hmac
import itertools
import json
import math
import random
import struct
import sys
from collections import Counter
from pathlib import Path

from cryptography.hazmat.primitives import padding
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from fpylll import BKZ, LLL, IntegerMatrix

MASK32 = 0xFFFFFFFF
MASK64 = 0xFFFFFFFFFFFFFFFF
P31 = (1 << 31) - 1
P127 = (1 << 127) - 1
FNV32_INIT = 0x811C9DC5
FNV32_PRIME = 0x01000193


def sha256(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()


def shake256(data: bytes, out_len: int) -> bytes:
    return hashlib.shake_256(data).digest(out_len)


def le32(x: int) -> bytes:
    return struct.pack("<I", x & MASK32)


def centered(v: int, q: int) -> int:
    v %= q
    return v - q if v > q // 2 else v


def fnv1a32(values) -> int:
    h = FNV32_INIT
    for v in values:
        h = ((h ^ (int(v) & MASK32)) * FNV32_PRIME) & MASK32
    return h


def decrypt_vault(path: Path, master: bytes, name: str) -> bytes:
    blob = path.read_bytes()
    nonce, ct, tag = blob[:12], blob[12:-16], blob[-16:]
    enc_key = sha256(name.encode() + b"/k" + master)
    mac_key = sha256(name.encode() + b"/m" + master)
    calc = hmac.new(mac_key, blob[:-16], hashlib.sha256).digest()[:16]
    assert hmac.compare_digest(calc, tag), f"{path.name}: HMAC mismatch"
    # cryptography's 16-byte ChaCha20 nonce = le32(counter) || nonce12
    dec = Cipher(algorithms.ChaCha20(enc_key, le32(1) + nonce), mode=None).decryptor()
    return dec.update(ct) + dec.finalize()


def receipt(prev_key: bytes, label: bytes, verdict: int, secret: bytes, kdf: bytes) -> bytes:
    assert len(label) == 10 and len(prev_key) == 32 and len(kdf) == 32
    return shake256(prev_key + label + le32(verdict) + secret + kdf, 32)


# ---------------------------------------------------------------------------
# Stage 0: CSV gauge pens -> gA/gB/gC, damaged mark indices
# ---------------------------------------------------------------------------
def decode_pens(base: Path):
    first = {"north": 113, "south": 194, "tailrace": 196}
    nbits = {"north": 86, "south": 85, "tailrace": 85}
    bitoff = {"north": 0, "south": 86, "tailrace": 171}
    invert = {"north": 0, "south": 1, "tailrace": 0}
    step = 5
    bad_idx = set()
    gauges = {}
    for lock in "ABC":
        word = 0
        for station in ("north", "south", "tailrace"):
            rows = list(csv.DictReader(open(base / f"{lock}_{station}.csv")))
            water = [None] + [float(r["water_cm"]) for r in rows]
            mask = int.from_bytes(
                sha256(f"EBBTIDE/{lock}/{station}".encode())[:16], "big"
            ) & ((1 << nbits[station]) - 1)
            state = 0
            bits = 0
            for k in range(nbits[station]):
                x = water[first[station] + step * k]
                if x > 510.0:          # fault frame 999.99: no state change
                    bad_idx.add(k)
                elif x > 50.0:
                    state ^= 1
                if state ^ invert[station]:
                    bits |= 1 << k
            bits ^= mask
            for k in range(nbits[station]):
                if (bits >> k) & 1:
                    word |= 1 << (bitoff[station] + k)
        gauges[lock] = word
    return gauges, bad_idx


# ---------------------------------------------------------------------------
# Stage 1: ACD two-cluster recovery + calibration binding
# ---------------------------------------------------------------------------
def solve_cluster(xs, p):
    idxs = [i for i, x in enumerate(xs) if x % p == 0]
    ys = [xs[i] // p for i in idxs]
    n = len(ys)
    y0 = ys[0]
    K = 1 << 112
    M = IntegerMatrix(n, n)
    M[0, 0] = K
    for i in range(1, n):
        M[0, i] = ys[i]
        M[i, i] = -y0
    LLL.reduction(M)
    best = None
    for r in range(n):
        v = [int(M[r, c]) for c in range(n)]
        if v[0] == 0 or v[0] % K:
            continue
        c0 = v[0] // K
        qs = [c0]
        ok = True
        for i in range(1, n):
            num = c0 * ys[i] - v[i]
            if num % y0:
                ok = False
                break
            qs.append(num // y0)
        if not ok:
            continue
        if sum(qs) < 0:
            qs = [-q for q in qs]
        if any(q <= 0 for q in qs):
            continue
        num = sum(q * y for q, y in zip(qs, ys))
        den = sum(q * q for q in qs)
        c = (num + den // 2) // den
        rems = [y - q * c for y, q in zip(ys, qs)]
        score = max(abs(e) for e in rems)
        if score < (1 << 112) and (best is None or score < best[0]):
            best = (score, c)
    assert best is not None
    return p * best[1]


def recover_acd_moduli(base: Path, gauges):
    params = json.load(open(base / "params.json"))
    target = params["calibration_binding"]["value"]
    candidates = {}
    for lock in "ABC":
        xs = [int(v) for v in json.load(open(base / f"acd_{lock}.json"))["xs"]]
        gcd_hist = Counter()
        for i, j in itertools.combinations(range(len(xs)), 2):
            g = math.gcd(xs[i], xs[j])
            if g > 1:
                gcd_hist[g] += 1
        divisors = [g for g, cnt in gcd_hist.most_common() if cnt > 200]
        assert len(divisors) == 2
        candidates[lock] = [solve_cluster(xs, p) for p in divisors]
    for combo in itertools.product(range(2), repeat=3):
        h = hashlib.sha256(b"EBBTIDE/cal")
        vals = {}
        for lock, ci in zip("ABC", combo):
            a = candidates[lock][ci]
            vals[lock] = a
            h.update(gauges[lock].to_bytes(32, "big"))
            h.update(a.to_bytes(32, "big"))
        if h.hexdigest() == target:
            return vals["A"], vals["B"], vals["C"]
    raise AssertionError("no calibration triple matched")


# ---------------------------------------------------------------------------
# Generic small-secret LWE embedding
# ---------------------------------------------------------------------------
def solve_small_secret_lwe(A, b, q, x_bound, bounds, *, K=64, use_bkz=False):
    """Solve b_i = A_i x + e_i (mod q), |x_j|<=x_bound, |e_i|<=bounds[i]."""
    m, n = len(A), len(A[0])
    dim = m + n + 1
    M = IntegerMatrix(dim, dim)
    for i in range(m):
        M[i, i] = q
    for j in range(n):
        for i in range(m):
            M[m + j, i] = A[i][j]
        M[m + j, m + j] = 1
    for i in range(m):
        M[m + n, i] = -b[i]
    M[m + n, m + n] = K
    LLL.reduction(M, delta=0.99)
    if use_bkz:
        BKZ.reduction(M, BKZ.Param(block_size=20, max_loops=4))
    for r in range(dim):
        v = [int(M[r, c]) for c in range(dim)]
        if abs(v[-1]) != K:
            continue
        sg = 1 if v[-1] > 0 else -1
        x = [sg * v[m + j] for j in range(n)]
        if not all(-x_bound <= z <= x_bound for z in x):
            continue
        errs = [centered(b[i] - sum(A[i][j] * x[j] for j in range(n)), q) for i in range(m)]
        if all(abs(errs[i]) <= bounds[i] for i in range(m)):
            return x, errs
    raise AssertionError("LWE solution not found")


# ---------------------------------------------------------------------------
# Stage 2: LWE gate x
# ---------------------------------------------------------------------------
def recover_x(base: Path, aA, aB, aC, bad_idx):
    q, n, m = 2897, 32, 56
    salt1 = sha256(
        aA.to_bytes(32, "big") + aB.to_bytes(32, "big") + aC.to_bytes(32, "big")
    )[:16]
    raw = shake256(salt1 + b"EBBTIDE/lwe1/A", m * n * 2)
    words = struct.unpack(f"<{m*n}H", raw)
    A = [[words[i * n + j] % q for j in range(n)] for i in range(m)]
    keys = struct.unpack("<56Q", shake256(salt1 + b"EBBTIDE/lwe1/W", 56 * 8))
    clean = [i for i in range(m) if i not in bad_idx]
    order = sorted(clean, key=lambda i: keys[i])
    weights = [0] * m
    for pos, row in enumerate(order):
        weights[row] = 1 << (pos // 6)
    for row in bad_idx:
        weights[row] = 1 << (keys[row] & 7)
    b = json.load(open(base / "lwe_gate.json"))["b"]
    # first 24 clean rows have weights 1,2,4,8
    used = order[:24]
    x, _ = solve_small_secret_lwe(
        [A[i] for i in used], [b[i] for i in used], q, 2, [2 * weights[i] for i in used], K=64
    )
    # full check incl. FNV VM value
    errs = [centered(b[i] - sum(A[i][j] * x[j] for j in range(n)), q) for i in range(m)]
    assert all(abs(errs[i]) <= 2 * weights[i] for i in clean)
    assert fnv1a32(errs + [v & MASK32 for v in x]) == 0x9368CC31
    return x


# ---------------------------------------------------------------------------
# Stage 3: vault2 -> d2 (HNP), x2 (LWE)
# ---------------------------------------------------------------------------
def recover_d2_x2(base: Path, master2: bytes):
    pt2 = decrypt_vault(base / "vault2.bin", master2, "tide_vault2")
    pairs = []
    for i in range(16):
        off = 0x18 + 32 * i
        pairs.append((int.from_bytes(pt2[off:off + 16], "big"),
                      int.from_bytes(pt2[off + 16:off + 32], "big")))
    X = [p[0] for p in pairs]
    Y = [p[1] for p in pairs]
    ys = [max(1, y % P127) for y in Y]
    S, K, dim = 1 << 111, 1 << 127, 18
    M = IntegerMatrix(dim, dim)
    for i in range(16):
        M[i, i] = P127 * S
    for i in range(16):
        M[16, i] = X[i] * S
    M[16, 16] = 1
    for i in range(16):
        M[17, i] = -ys[i] * S
    M[17, 17] = K
    LLL.reduction(M)
    d2 = None
    for r in range(dim):
        v = [int(M[r, c]) for c in range(dim)]
        if abs(v[17]) != K:
            continue
        sg = 1 if v[17] > 0 else -1
        cand = (v[16] * sg) % P127
        errs = [centered(X[i] * cand - ys[i], P127) for i in range(16)]
        if max(abs(e) for e in errs) <= 65536:
            d2, d2_errs = cand, errs
            break
    assert d2 is not None
    # RV32 stage-2 context: LCG weights for x2
    h = FNV32_INIT
    for e in d2_errs:
        h = ((h ^ (e & MASK32)) * FNV32_PRIME) & MASK32
    st = h
    bounds2 = []
    for _ in range(56):
        st = (st * 0x41C64E6D + 0x3039) & MASK32
        bounds2.append(2 << ((st >> 16) % 5))
    mat = pt2[0x224:0x224 + 56 * 48 * 4]
    b2 = list(struct.unpack_from("<56I", pt2, 0x2C24))
    A2 = [list(struct.unpack_from("<48I", mat, 48 * 4 * i)) for i in range(56)]
    x2, _ = solve_small_secret_lwe(A2, b2, P31, 15, bounds2, K=128)
    return d2, x2


# ---------------------------------------------------------------------------
# Stage 4: vault3 -> mask (LPN), x3 (LWE)
# ---------------------------------------------------------------------------
def solve_trial(rows, sel):
    full = (1 << 64) - 1
    basis = {}
    for idx in sel:
        row = rows[idx]
        coeff = row & full
        while coeff:
            p = coeff.bit_length() - 1
            if p in basis:
                row ^= basis[p]
                coeff = row & full
            else:
                basis[p] = row
                break
        else:
            if (row >> 64) & 1:
                return None
    if len(basis) < 64:
        return None
    x = 0
    for p in range(64):
        row = basis[p]
        rhs = (row >> 64) & 1
        lower = row & ((1 << p) - 1)
        bit = rhs ^ ((lower & x).bit_count() & 1)
        if bit:
            x |= 1 << p
    return x


def recover_mask_x3(base: Path, master3: bytes):
    pt3 = decrypt_vault(base / "vault3.bin", master3, "tide_vault3")
    recs = [struct.unpack_from("<III", pt3, 12 + 12 * i) for i in range(1024)]
    rows = [(a & MASK32) | ((b & MASK32) << 32) | ((c & 1) << 64) for a, b, c in recs]
    full = (1 << 64) - 1
    random.seed(1)
    mask = None
    for _ in range(20000):
        x = solve_trial(rows, random.sample(range(1024), 64))
        if x is None:
            continue
        h33 = 0
        for byte in x.to_bytes(8, "little"):
            h33 = (h33 * 33 + byte) & MASK32
        if h33 != 0xD60ACCB6:
            continue
        mism = sum((((rows[i] & full) & x).bit_count() & 1) != ((rows[i] >> 64) & 1)
                   for i in range(1024))
        if mism < 97:
            mask = x
            break
    assert mask is not None
    # TIDE VM bounds for x3
    s = FNV32_INIT
    for byte in mask.to_bytes(8, "little"):
        s = (s * FNV32_PRIME + byte) & MASK32
    st = s ^ 0x6E4A19D3
    bounds3 = []
    for _ in range(60):
        st = (st * 0x41C64E6D + 0x3039) & MASK32
        bounds3.append(2 << ((st >> 16) % 5))
    mat = pt3[0x3018:0x3018 + 60 * 52 * 4]
    b3 = list(struct.unpack_from("<60I", pt3, 0x60D8))
    A3 = [list(struct.unpack_from("<52I", mat, 52 * 4 * i)) for i in range(60)]
    x3, errs3 = solve_small_secret_lwe(A3, b3, P31, 15, bounds3, K=128)
    final3 = fnv1a32([abs(e) for e in errs3])
    final3 ^= mask & MASK32
    final3 ^= (mask >> 32) & MASK32
    assert final3 == 0xBC3A2FCF
    return mask, x3, final3


# ---------------------------------------------------------------------------
# Stage 5: vault4 -> x4 (LWE + bitstream VM)
# ---------------------------------------------------------------------------
def recover_x4(base: Path, master4: bytes, verdict3: int):
    pt4 = decrypt_vault(base / "vault4.bin", master4, "tide_vault4")
    q, n, m = 4099, 32, 56
    raw = shake256(master4 + b"EBBTIDE/lwe4/A", n * m * 2)
    words = struct.unpack(f"<{n*m}H", raw)
    A = [[words[i * n + j] % q for j in range(n)] for i in range(m)]
    keys = struct.unpack("<56Q", shake256(master4 + b"EBBTIDE/lwe4/W", 56 * 8))
    u16 = struct.unpack("<24H", shake256(le32(verdict3) + b"EBBTIDE/p4idx", 0x30))
    bad = []
    for w in u16:
        row = w % m
        if row not in bad:
            bad.append(row)
        if len(bad) == 8:
            break
    bad_set = set(bad)
    clean = [i for i in range(m) if i not in bad_set]
    order = sorted(clean, key=lambda i: keys[i])
    weights = [0] * m
    for pos, row in enumerate(order):
        weights[row] = 1 << (pos // 6)
    for row in bad:
        weights[row] = 1 << (keys[row] & 7)
    b = list(struct.unpack_from(f"<{m}I", pt4, 0x10))
    # first 24 clean rows: weights 1,2,4,8
    used = order[:24]
    x4, _ = solve_small_secret_lwe(
        [A[i] for i in used], [b[i] for i in used], q, 3,
        [2 * weights[i] for i in used], K=64, use_bkz=True
    )
    errs = [centered(b[i] - sum(A[i][j] * x4[j] for j in range(n)), q) for i in range(m)]
    assert all(abs(errs[i]) <= 2 * weights[i] for i in clean)
    # bitstream VM verdict = FNV1a32 over all 56 (residual,weight) pairs then x4
    flat = []
    for i in range(m):
        flat += [errs[i] & MASK32, weights[i] & MASK32]
    flat += [v & MASK32 for v in x4]
    verdict4 = fnv1a32(flat)
    assert verdict4 == 0x78DE1314
    return x4, verdict4


# ---------------------------------------------------------------------------
# Stage 6: vault5 -> s5, x5 (wasm32)
# ---------------------------------------------------------------------------
def recover_s5_x5(base: Path, master5: bytes, x4):
    pt5 = decrypt_vault(base / "vault5.bin", master5, "tide_vault5")
    H12 = list(struct.unpack_from("<12I", pt5, 0x04))
    H64 = list(struct.unpack_from("<12Q", pt5, 0x34))
    q0, q1, q2, q3 = struct.unpack_from("<4Q", pt5, 0x94)
    blocks = [list(struct.unpack_from("<32Q", pt5, 0xB4 + 0x100 * k)) for k in range(4)]
    B0, B1, B2, B3 = blocks
    mod251 = 251 ** 3
    s5_cands = [s for s in range(1, 251)
                if all(pow(s + H12[i], 2, mod251) == H64[i] % mod251 for i in range(12))]
    assert len(s5_cands) == 1
    s5 = s5_cands[0]
    rhs0 = (q2 - sum(B2[i] * x4[i] for i in range(32))) % q0
    rhs1 = (q3 - sum(B3[i] * x4[i] for i in range(32))) % q1
    assert math.gcd(q0, q1) == 1
    inv = pow(q0, -1, q1)
    mod_crt = q0 * q1
    rhs = (rhs0 + q0 * (((rhs1 - rhs0) * inv) % q1)) % mod_crt
    coeff = [(B0[i] + q0 * (((B1[i] - B0[i]) * inv) % q1)) % mod_crt for i in range(32)]
    lim = [abs(v) + 1 for v in x4]
    dim = 34
    M = IntegerMatrix(dim, dim)
    for i in range(32):
        M[i, i] = 1
        M[i, 32] = coeff[i]
    M[32, 32] = mod_crt
    M[33, 32] = -rhs
    M[33, 33] = 1
    LLL.reduction(M, delta=0.99)
    x5 = None
    for r in range(dim):
        v = [int(M[r, c]) for c in range(dim)]
        if abs(v[33]) != 1:
            continue
        sg = 1 if v[33] > 0 else -1
        cand = [sg * v[i] for i in range(32)]
        if not all(abs(cand[i]) <= lim[i] for i in range(32)):
            continue
        if (sum(B0[i] * cand[i] for i in range(32)) - rhs0) % q0:
            continue
        if (sum(B1[i] * cand[i] for i in range(32)) - rhs1) % q1:
            continue
        x5 = cand
        break
    assert x5 is not None
    h64 = FNV32_INIT
    for i in range(12):
        h64 = ((h64 ^ ((H12[i] + s5) & MASK64)) * FNV32_PRIME) & MASK64
    for v in x5:
        h64 = ((h64 ^ (v & MASK64)) * FNV32_PRIME) & MASK64
    verdict5 = (((h64 ^ s5) * FNV32_PRIME) & MASK64) & MASK32
    assert verdict5 == 0x54E55F6A
    return s5, x5, verdict5


# ---------------------------------------------------------------------------
# Stage 7: vault6 -> d6 (difference HNP), x6 (LWE), thread-code VM verdict
# ---------------------------------------------------------------------------
def recover_d6_x6(base: Path, master6: bytes, R5: bytes):
    pt6 = decrypt_vault(base / "vault6.bin", master6, "tide_vault6")
    A6, B6 = [], []
    for i in range(16):
        off = 0x16 + 32 * i
        A6.append(int.from_bytes(pt6[off:off + 16], "big"))
        B6.append(int.from_bytes(pt6[off + 16:off + 32], "big"))
    X = [(A6[i] - A6[0]) % P127 for i in range(1, 16)]
    Y = [(B6[i] - B6[0]) % P127 for i in range(1, 16)]
    S, K, dim = 1 << 111, 1 << 127, 17
    M = IntegerMatrix(dim, dim)
    for i in range(15):
        M[i, i] = P127 * S
    for i in range(15):
        M[15, i] = X[i] * S
    M[15, 15] = 1
    for i in range(15):
        M[16, i] = -Y[i] * S
    M[16, 16] = K
    LLL.reduction(M, delta=0.999)
    best = None
    for r in range(dim):
        v = [int(M[r, c]) for c in range(dim)]
        if abs(v[16]) != K:
            continue
        sg = 1 if v[16] > 0 else -1
        d6 = (v[15] * sg) % P127
        errs = [centered((A6[i] - A6[0]) * d6 - (B6[i] - B6[0]), P127)
                for i in range(1, 16)]
        mx = max(abs(e) for e in errs)
        if mx <= 0x1FFFF and (best is None or mx < best[0]):
            best = (mx, d6)
    assert best is not None
    d6 = best[1]
    # z[16] via C_i=(A_i*d6 - B_i mod M), D_i=(C_i-C_0) mod M
    C = [(A6[i] * d6 - (B6[i] % P127)) % P127 for i in range(16)]
    z_u32, z_signed = [], []
    for i in range(16):
        d = (C[i] - C[0]) % P127
        zi = (d & MASK32)
        if d >= (1 << 126):
            zi = (zi + 1) & MASK32
        z_u32.append(zi)
        z_signed.append(zi - (1 << 32) if zi >= (1 << 31) else zi)
    assert max(abs(v) for v in z_signed) <= 0x1FFFF
    hz = fnv1a32(z_u32)
    st = hz ^ int.from_bytes(R5[28:32], "big")
    weights = []
    for _ in range(60):
        st = (st * 0x41C64E6D + 0x3039) & MASK32
        weights.append(1 << ((st >> 16) % 5))
    mat = pt6[0x222:0x222 + 60 * 52 * 4]
    b6 = list(struct.unpack_from("<60I", pt6, 0x32E2))
    A6lwe = [list(struct.unpack_from("<52I", mat, 52 * 4 * i)) for i in range(60)]
    x6, errs6 = solve_small_secret_lwe(
        A6lwe, b6, P31, 15, [2 * w for w in weights], K=64
    )
    # f_8640(seed8) = first6 (fixed for this challenge seed) || reversed(seed8)
    seed8 = shake256(R5 + b"EBBTIDE/s6/info", 8)
    derived14 = bytes.fromhex("c4b1cca47ce4") + seed8[::-1]
    header14 = pt6[4:0x12]
    mismatch = sum(a != b for a, b in zip(header14, derived14))
    assert header14[:6] == derived14[:6] and mismatch == 3
    # canonical 249-dword verdict
    V = list(z_u32) + [mismatch]
    for i in range(60):
        V += [errs6[i] & MASK32, weights[i] & MASK32]
    V += [v & MASK32 for v in x6]
    V += [w & MASK32 for w in weights]
    verdict6 = fnv1a32(V)
    assert len(V) == 249 and verdict6 == 0xBAC839AF
    return d6, x6, verdict6


# ---------------------------------------------------------------------------
# Final archive decryption
# ---------------------------------------------------------------------------
def decrypt_archive(base: Path, aA, aB, aC, master2, master6, R6, kdf):
    H_final = sha256(b"tide_final" + master2 + master6 + R6 + kdf)
    H_iv = sha256(b"tide_final_iv" + master2 + master6
                  + aA.to_bytes(32, "big") + aB.to_bytes(32, "big") + aC.to_bytes(32, "big")
                  + kdf)
    key, iv = H_final[:16], H_iv[:16]
    mac_key = sha256(b"tide_ar_m" + key)
    blob = (base / "archive.enc").read_bytes()
    ct, tag = blob[:-16], blob[-16:]
    calc = hmac.new(mac_key, ct, hashlib.sha256).digest()[:16]
    assert hmac.compare_digest(calc, tag)
    dec = Cipher(algorithms.AES(key), modes.CBC(iv)).decryptor()
    padded = dec.update(ct) + dec.finalize()
    unpadder = padding.PKCS7(128).unpadder()
    return (unpadder.update(padded) + unpadder.finalize()).decode()


def main():
    base = Path(sys.argv[1] if len(sys.argv) > 1 else ".").resolve()
    kdf = sha256((base / "tide_verify").read_bytes()[:0xA611])
    gauges, bad_idx = decode_pens(base)
    print("[+] gauges decoded, BAD_IDX =", sorted(bad_idx))
    aA, aB, aC = recover_acd_moduli(base, gauges)
    print("[+] true moduli recovered")
    x = recover_x(base, aA, aB, aC, bad_idx)
    print("[+] x =", x)
    master2 = sha256(b"tide_s2" + aA.to_bytes(32, "big") + aB.to_bytes(32, "big")
                     + aC.to_bytes(32, "big") + bytes(v & 0xFF for v in x) + kdf)

    d2, x2 = recover_d2_x2(base, master2)
    print("[+] d2 =", hex(d2), " x2 =", x2)
    master3 = sha256(b"tide_s3" + master2 + d2.to_bytes(16, "big")
                     + bytes(v & 0xFF for v in x2) + kdf)

    mask, x3, verdict3 = recover_mask_x3(base, master3)
    print("[+] mask =", hex(mask), " x3 =", x3, " verdict3 =", hex(verdict3))
    R3 = receipt(master3, b"EBBTIDE/R3", verdict3, mask.to_bytes(8, "big")
                 + bytes(v & 0xFF for v in x3), kdf)
    master4 = sha256(b"tide_s4" + master3 + R3 + kdf)

    x4, verdict4 = recover_x4(base, master4, verdict3)
    print("[+] x4 =", x4, " verdict4 =", hex(verdict4))
    R4 = receipt(master4, b"EBBTIDE/R4", verdict4, bytes(v & 0xFF for v in x4), kdf)
    master5 = sha256(b"tide_s5" + master4 + R4 + kdf)

    s5, x5, verdict5 = recover_s5_x5(base, master5, x4)
    print("[+] s5 =", s5, " x5 =", x5, " verdict5 =", hex(verdict5))
    R5 = receipt(master5, b"EBBTIDE/R5", verdict5, bytes(v & 0xFF for v in x5), kdf)
    master6 = sha256(b"tide_s6" + master5 + R5 + kdf)

    d6, x6, verdict6 = recover_d6_x6(base, master6, R5)
    print("[+] d6 =", hex(d6), " x6 =", x6, " verdict6 =", hex(verdict6))
    R6 = receipt(master6, b"EBBTIDE/R6", verdict6, bytes(v & 0xFF for v in x6), kdf)

    flag = decrypt_archive(base, aA, aB, aC, master2, master6, R6, kdf)
    print("[+] FLAG:", flag)

    solution = [
        f"aA={aA:x}", f"aB={aB:x}", f"aC={aC:x}",
        "x=" + ",".join(map(str, x)),
        f"d2={d2:x}",
        "x2=" + ",".join(map(str, x2)),
        f"mask={mask:016x}",
        "x3=" + ",".join(map(str, x3)),
        "x4=" + ",".join(map(str, x4)),
        f"s5={s5}",
        "x5=" + ",".join(map(str, x5)),
        f"d6={d6:x}",
        "x6=" + ",".join(map(str, x6)),
    ]
    Path("solution.txt").write_text("\n".join(solution) + "\n")
    print("[+] wrote ./solution.txt")


if __name__ == "__main__":
    main()
```

---

## Reflection

这道题把“密码学分析”和“逆向多个自定义 VM”绑成严格串行的证据链：每一层的 secret/verdict 既是校验结果，也是下一层 KDF 或 VM 的输入，任何一步近似或偷懒都会让后续全部失配。

几个关键易错点：

1. **`kdf_text` 范围**：是 `[0,0xa611)`，不是仅 `.text`，且任何对二进制的修改都会导致整条链失败。
2. **CSV 是差分状态 + south 反转**：不是直接把 `water > 50` 当 bit；999.99 故障帧不改变状态，但会记录 mark index 进入 `BAD_IDX`。
3. **ACD 分组后要除以 112-bit 公共因子**，再恢复 144/145-bit 因子；真实模数是两者乘积，最终还要靠 calibration binding 在三锁组合中选唯一三元组。
4. **Stage 2 的 `x2` 误差界依赖 `d2`**：必须先解 `d2`，再用 HNP 小误差哈希初始化 LCG。
5. **Stage 3 的 `mask` 同时受 LPN 与 base-33 哈希约束**，随后影响 `x3` 误差界和 verdict；LPN 的 `mismatch = 65` 本身不是失败条件，只要小于 97 即可。
6. **Stage 4 的坏行索引使用 `verdict3`** 作为 SHAKE 输入；`x4` 的 LLL 需要 BKZ 才能稳定找到短向量。
7. **Stage 5 的 `x5` 区间是 `±(|x4|+1)`**，不是 `[-|x4|, |x4|+1]`；WASM 有两组模 `Cmod0/Cmod1` 的线性约束，需要 CRT 合并。
8. **Stage 6 的 HNP 是差分 HNP**：单个 `C_i` 不小，只有 `C_i - C_0` 小；并且 info `mismatch_count` 为 `3`，需计入 249-dword verdict。
9. **最后一层线程码 VM 的 keystream 输入是 `R5`**，不是 `master6`。
10. **最终 AES key/IV 的 KDF 同时混合 `master2` 与 `master6`**，不能只使用最后一级 master。

从防御与设计角度看，`kdf_text` 把校验器自身代码段绑定进所有密钥，能有效防止通过 patch 绕过检查；多层 VM 与每级 HMAC/receipt 也构成了强自校验，但反过来也说明：一旦某个自定义 VM 的上下文布局、行权重或回执公式分析错误，就会在后续阶段以“全链失配”的形式暴露。实际分析时最有效的策略是逐层离线复算校验值（HMAC tag、FNV verdict、receipt），不要等到最后一层才统一排查。
