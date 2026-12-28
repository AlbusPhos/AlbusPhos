---
title: "长城杯网数智安全大赛2026 - Kyber-drift"
description: "Kyber 风格黑盒服务用 /measure 按 4 系数分组计时泄漏商信息，边界 207/208 共 8 次请求恢复 256 个私钥系数并解出 flag。"
date: 2026-12-27
author: "AlbusPhos"
category: "Crypto"
subcategory: "Timing Side-Channel"
tags: ["crypto", "kyber", "lattice", "timing-side-channel", "secret-coefficient-recovery"]
difficulty: "Hard"
my_difficulty: "Hard"
event: "长城杯网数智安全大赛2026"
points: 200
cve: []
vuln_type: ["timing-side-channel"]
technique: ["chosen-input-timing-oracle", "secret-coefficient-recovery", "negacyclic-convolution"]
---

## Meta Info

### Challenge Statement

> 某团队在后量子中间件里接入了 Kyber 风格的密钥封装流程。上线监控发现，即使输入长度固定，服务在某些路径上的响应耗时仍会出现稳定但微小的波动。平台提供在线黑盒交互。
>
> 目标：拿到 flag。

附件提供 `crypto.py` 与 `interface.md`。服务参数为 `q = 3329`, `n = 256`, `d = 4`, `eta = 1`，目标是恢复 32 字节消息 `m`，通过 `derive_key(m, t)` 派生密钥，验证 `tag` 后解密 `ct`。

- `GET /params`：返回 `version, q, n, d, eta, rho, t, u, v, ct, tag`，其中 `t/u/v` 为长度 `n` 的系数数组，`ct`/`tag` 为十六进制字符串。
- `POST /measure`：传入长度 256 的向量 `p` 与 `samples`，服务将相邻 4 个系数分为一组，共 64 组，分别重复计时并返回纳秒耗时。
- `POST /probe`：仅返回 `{"ok": true}`，无耗时字段，属于干扰接口。

### Attachments

| Filename | Size | Type | SHA256 | Notes |
| ------------- | ---------- | --------------- | ------------------ | -------------------- |
| crypto.py | 1890 B | Python 3 source (stdlib only) | `cabbc557fec0170a2b128e8d29505d5d06c396020f4bae39e6d8a47cd84d8408` | 消息层编解码与密钥派生实现；`_selftest()` 通过 |
| interface.md | 1000 B | Markdown | `23f8b02c458e581c0e897c73d2e31bba43430d336ee25c815a77e1fb479db007` | 在线接口 `/params`、`/measure`、`/probe` 说明 |

### Remote / Target

- Base URL（平台动态实例，解题时为 `http://web-5231b8f98f.ccb.xctf.org.cn:80`，需按当前实例替换脚本中的 `BASE`）
- Endpoints: `GET /params`, `POST /measure`, `POST /probe`

### Environment

| Tool/Component | Version |
| -------------------- | --------------------------- |
| OS | Kali GNU/Linux Rolling x86_64 |
| Python | 3.14.11 |

### Flag

```
flag{eTKUZP4imUfPVl9gtAXTrsJWQtkFLgu1}
```

---

## Summary

Kyber 风格黑盒服务在 `/measure` 中按每 4 个系数一组，对商 `floor(((p_i + s_i) mod 3329) / 208)` 的求和进行计时，泄漏私钥系数 `s_i ∈ {-1, 0, 1}` 的商信息；构造 `p = 207` 判定 `s = +1`、`p = 208` 判定 `s = -1`，其余位置置 `1`，8 次请求即可恢复全部 256 个私钥系数。随后在环 $R_q$ 中计算 $v - s \cdot u$，经 `decode_bits`/`pack_bits` 解出 32 字节消息 `m`，由 `derive_key(m, t)` 派生会话密钥，验证 HMAC tag 并异或解密 `ct` 得到 flag。

<details>
<summary>Attack Chain Diagram</summary>

```mermaid
graph TD
    A["/measure 计时 = sum floor(((p_i+s_i) mod q) / 208)"] --> B["常量向量测试定位 q/16=208 与离散耗时台阶"]
    B --> C["边界 p=207 判定 s=+1；p=208 判定 s=-1"]
    C --> D["8 次请求恢复 256 个私钥系数 s"]
    D --> E["R_q 上计算 v - s*u -> decode_bits -> pack_bits -> 32B m"]
    E --> F["derive_key(m,t) -> 验证 HMAC tag -> 解密 ct"]
    F --> G["flag{eTKUZP4imUfPVl9gtAXTrsJWQtkFLgu1}"]
```

</details>

---

## Initial Recon

### Observed Information

```text
$ python3 crypto.py
crypto.py selftest OK
```

- 服务参数固定为 `q = 3329`, `n = 256`, `d = 4`, `eta = 1`，符合 Kyber 的参数形式；私钥多项式系数取值集合为 `{-1, 0, 1}`。
- `GET /params` 一次性返回版本与参数 `version, q, n, d, eta, rho`、公钥多项式 `t`、密文多项式 `u, v`、流加密密文 `ct` 与 HMAC 认证标签 `tag`。
- `POST /measure` 将 256 个系数按相邻 4 个分成 64 组，每组独立重复计时，返回 `64 * samples` 个纳秒级整数；`samples` 范围 `1..64`。
- `POST /probe` 只返回 `{"ok": true}`，不附带任何耗时字段。
- `crypto.py` 暴露了消息层全部实现：`decode_bits` 采用居中区间判定，`pack_bits` 低位优先，`derive_key` 由 `sha256(m || t)` 再套前缀哈希，`decrypt` 生成逐字节 SHA-256 密钥流异或，`verify` 校验 HMAC-SHA256。

### Decision Reasoning

基于以上信息的方向判断：

- `/probe` 没有任何计时输出，无法承载侧信道信息 → 直接排除，后续只围绕 `/measure` 做探测。
- `/measure` 明确按 4 个系数一组返回总耗时，且参数 `q = 3329` 与 `16` 的组合给出 `q // 16 = 208` → 优先验证“计时与被除数整数除法商之和成正比”的假设，而不是先尝试攻破 LWE 本身。
- 私钥系数只有 `-1, 0, 1` 三种取值，且 `crypto.py` 已给出完整消息解密链路 → 只要恢复 `s`，就能直接计算 `v - s·u` 并解密，无需猜测消息或密钥。
- 若商在相邻整数间存在明显耗时台阶，就能通过构造边界输入把每个位置单独隔离，做确定性的逐系数恢复。

---

## Workflow

### Step 1: 常量向量探测计时泄漏模型

`/measure` 请求体为：

```json
{"p": [256 个 0..q-1 的整数], "samples": 16}
```

响应体为：

```json
{"g": 64, "s": 16, "times": [64 * 16 个非负整数]}
```

先令所有 `p[i] = v`，观察到的每组耗时随 `v` 呈明显阶梯变化：

| `p` 常量 | 每组平均耗时 | 对应 `floor(v / 208)` |
|---:|---:|---:|
| `207` | 部分组约 34 μs 的整数倍 | 边界附近 |
| `208` | 约 34~135 μs | 0 / 1 |
| `209` | 约 134 μs | 1 |
| `417` | 约 266 μs | 2 |
| `625` | 约 394 μs | 3 |
| `1041` | 约 655 μs | 5 |
| `3328` | 约 0.52 / 1.04 / 1.49 / 2.04 ms | 15 / 16 等 |

关键常数是：

```text
q // 16 = 3329 // 16 = 208
```

进一步测试 `p = 0` 时，64 组的耗时集中在四个离散水平：

```text
0, 约 517.6 μs, 约 1035.4 μs, 约 1553.3 μs
```

即约为一个基础单位 `32.36 us` 的 `0, 16, 32, 48` 倍。由于私钥系数属于 `{-1, 0, 1}`，`(0 + (-1)) mod 3329 = 3328`，而

```text
floor(3328 / 208) = 16
```

因此可以推断 `/measure` 对每组 4 个系数实际计时的是：

$$
T_g \propto \sum_{i=0}^{3}
\left\lfloor
\frac{(p_{4g+i} + s_{4g+i}) \bmod 3329}{208}
\right\rfloor
$$

其中 `s` 是隐藏在服务端的 Kyber 私钥多项式，每个系数属于 `{-1, 0, 1}`。每个非零商单位贡献约 32~34 μs，而空闲基线仅约 0.4 μs，信噪比极高。

> 计时台阶周期确定为 `208 = q // 16`，且 `p = 0` 时的四档耗时恰好对应商 `0/16/32/48`，说明 `/measure` 泄漏的是每组 4 个系数商的求和，而不是某个单一系数或随机噪声。

---

### Step 2: 边界点隔离单个私钥系数

由上述公式，可以设计两个特殊值：

- 当 `p = 207` 且其他三个位置固定为 `1` 时：
  - `s = +1`：`(207 + 1) // 208 = 1`，耗时约 34 μs；
  - `s = 0`：`207 // 208 = 0`，耗时约 0.4 μs；
  - `s = -1`：`206 // 208 = 0`，耗时约 0.4 μs。

  因而该查询可判断当前位置是否为 `+1`。

- 当 `p = 208` 且其他三个位置固定为 `1` 时：
  - `s = -1`：`207 // 208 = 0`，耗时约 0.4 μs；
  - `s = 0`：`208 // 208 = 1`，耗时约 34 μs；
  - `s = +1`：`209 // 208 = 1`，耗时约 34 μs。

  因而该查询可判断当前位置是否为 `-1`。

将其他三个位置设为 `1`，无论其私钥系数是 `-1, 0, 1`，都有 `(1 + s) mod 3329` 落在 `0..2` 中，商恒为 0，不会污染计时。

对每个组内偏移 `j = 0, 1, 2, 3` 分别构造全向量查询，即可一次请求同时得到所有 64 组该位置的系数信息（每个偏移各执行下述 2 次，共 4 × 2 = 8 次请求）：

```text
第 1 轮：p[4g+j] = 207，其余 p = 1  -> 判断 s[4g+j] 是否为 +1
第 2 轮：p[4g+j] = 208，其余 p = 1  -> 判断 s[4g+j] 是否为 -1
```

核心恢复逻辑（`proxy_quotient_sum` 的定义见下方完整脚本）：

```python
def recover_secret():
    ACTIVE_THRESHOLD_NS = 10_000
    secret = [0] * N

    for pos in range(4):
        # p = 207: 商为 1 当且仅当 s == +1
        p = [1] * N
        for g in range(64):
            p[4 * g + pos] = 207
        plus = [x > ACTIVE_THRESHOLD_NS for x in proxy_quotient_sum(p)]

        # p = 208: 商为 0 当且仅当 s == -1
        p = [1] * N
        for g in range(64):
            p[4 * g + pos] = 208
        not_minus = [x > ACTIVE_THRESHOLD_NS for x in proxy_quotient_sum(p)]

        for g in range(64):
            idx = 4 * g + pos
            if plus[g]:
                secret[idx] = 1
            elif not not_minus[g]:
                secret[idx] = -1
            else:
                secret[idx] = 0

    return secret
```

共 8 次 `/measure` 请求（`samples = 8`，对每组取中位数），设置阈值 `10 μs`（`10_000 ns`）即可无误分类。恢复出的 256 个私钥系数统计：

```text
-1: 76 个
 0: 130 个
+1: 50 个
```

<details>
<summary>恢复出的私钥多项式 s（256 个系数）</summary>

```text
   0, -1, -1,  1, -1,  0,  0,  0, -1,  0,  1,  0, -1,  0, -1,  1,
   1,  0,  0, -1,  0,  0, -1,  0,  0,  0, -1, -1,  1,  1,  0,  0,
   0,  0,  0, -1, -1,  1, -1, -1, -1, -1,  0,  0,  0,  1, -1, -1,
   0,  0,  0,  0,  1,  0,  1,  1, -1, -1,  1,  0, -1, -1,  0, -1,
   0,  0,  0,  0, -1,  0,  0,  0,  0,  1,  0, -1, -1,  0,  1,  1,
  -1,  0,  0,  0,  1,  0, -1, -1,  0, -1,  0,  1, -1, -1,  1,  0,
   0,  0,  0,  0, -1,  0,  0,  0,  1,  1,  1,  0,  1,  0,  0,  1,
  -1,  0, -1,  1,  0,  0, -1,  0,  1,  0, -1,  0,  1,  0,  1,  1,
   0,  0,  0,  1, -1, -1, -1,  1,  0,  0,  0, -1, -1, -1,  0, -1,
  -1,  0, -1,  0,  0,  1,  1, -1,  0,  0, -1, -1,  0,  0,  0,  0,
  -1,  1,  1, -1, -1,  0, -1,  0,  1, -1,  0, -1,  0,  0,  0,  1,
   0,  1,  1,  0,  0,  0,  0,  0,  0,  0,  1,  0,  0,  0, -1,  0,
   0, -1, -1,  0,  0,  0, -1,  0,  1, -1, -1,  0,  0,  0,  0, -1,
   0,  1,  0,  1, -1,  0, -1, -1,  0,  0,  0, -1,  1,  1,  0,  1,
   0,  0,  0, -1,  0,  0,  0, -1,  0,  0,  1,  0,  0,  0,  0,  0,
  -1,  1,  1,  1,  0, -1, -1, -1,  0, -1,  0, -1, -1, -1,  1,  0,
```

</details>

> 两个边界查询把每个位置的三种可能严格分开：`plus` 为真时判 `+1`，否则若 `p=208` 的计时落在基线（`not_minus` 为假）则判 `-1`，其余判 `0`。8 次请求即完成全部系数恢复。

---

### Step 3: 恢复消息并派生密钥解密

Kyber 解密需要计算：

$$
m = \mathrm{pack\_bits}\left(\mathrm{decode\_bits}(v - s \cdot u \bmod q)\right)
$$

其中多项式乘法定义在环：

$$
R_q = \mathbb{Z}_{3329}[x] / (x^{256} + 1)
$$

即负循环卷积（`x^256 = -1`）。实现时先做普通多项式乘法得到长度 `2N - 1` 的 `tmp`，再把下标 `k >= N` 的项减去并折叠回 `k - N`：

```python
def polymul_negacyclic(a, b):
    tmp = [0] * (2 * N - 1)
    for i, ai in enumerate(a):
        if ai % Q == 0:
            continue
        for j, bj in enumerate(b):
            if bj:
                tmp[i + j] = (tmp[i + j] + ai * bj) % Q

    out = [0] * N
    for k, val in enumerate(tmp):
        if k < N:
            out[k] = (out[k] + val) % Q
        else:
            out[k - N] = (out[k - N] - val) % Q
    return [x % Q for x in out]
```

恢复 `s` 后结合上述 `polymul_negacyclic`，按 `crypto.py` 的接口执行：

```python
su = polymul_negacyclic(secret, params["u"])
diff = [(params["v"][i] - su[i]) % Q for i in range(N)]
m = pack_bits(decode_bits(diff))
key = derive_key(m, params["t"])
assert verify(bytes.fromhex(params["tag"]),
              bytes.fromhex(params["ct"]), key)
flag = decrypt(bytes.fromhex(params["ct"]), key)
```

`crypto.py` 中关键函数的行为：

- `decode_bits`：系数 `c % Q` 落入 `(Q // 4, 3 * Q // 4)`（即 `(832, 2496)`）则解码为比特 `1`，否则为 `0`；
- `pack_bits`：每 8 个比特按低位在前打包成一个字节，共 32 字节；
- `derive_key`：`sha256(b"kyber-drift-v1" + sha256(m + bytes(x & 0xFF for x in t)))`；
- `verify`：比较 `HMAC-SHA256(key, ct)` 与 `tag`；
- `decrypt`：对第 `i` 字节计算 `ks = sha256(key + i.to_bytes(4, "big"))`，取 `ks[i % 32]` 与密文字节异或。

关键结果：

```text
m   = e2ceae3b60c07e0feacdb00b807a4e45150b36fd3b304c889e6f72740c60257c
key = acfae66529b399412109757d80d6431934d7904870a91f1aa81096ddf85efa0f
tag verify = True
flag = flag{eTKUZP4imUfPVl9gtAXTrsJWQtkFLgu1}
```

> 由于解密只需 `s`、`u`、`v` 与 `crypto.py` 的公开派生逻辑，恢复私钥多项式后直接计算 `v - s·u` 即得消息比特；HMAC tag 校验通过同时确认了 `s` 与恢复流程正确。

---

### Complete Script

将题目附件 `crypto.py` 与下面的 `solve.py` 放在同一目录，直接运行 `python3 solve.py` 即可在线完成侧信道恢复与解密。

#### crypto.py

```python
#!/usr/bin/env python3
"""消息层编解码与密钥派生。仅用 Python 标准库。"""

import hashlib
import hmac

Q = 3329
N = 256


def decode_bits(coef):
    """把 v - s·u 的 n 个系数解成消息比特。居中区间判定。"""
    return [1 if (Q // 4 < c % Q < 3 * Q // 4) else 0 for c in coef]


def pack_bits(bits):
    """按字节打包消息比特：bits[8*i+j] 是第 i 字节的第 j 位（低位在前）。"""
    return bytes(sum(bit << j for j, bit in enumerate(bits[i:i + 8]))
                 for i in range(0, N, 8))


def bytes_of_ints(vals):
    """公开参数 t 的序列化：逐系数取低 8 位。"""
    return bytes(x & 0xFF for x in vals)


def derive_key(m, t):
    """由消息与公开参数 t 派生会话密钥。"""
    shared = hashlib.sha256(m + bytes_of_ints(t)).digest()
    return hashlib.sha256(b"kyber-drift-v1" + shared).digest()


def decrypt(ct, key):
    """流式异或解密。ct 与返回值都是 bytes。"""
    out = bytearray()
    for i, ch in enumerate(ct):
        ks = hashlib.sha256(key + i.to_bytes(4, "big")).digest()
        out.append(ch ^ ks[i % len(ks)])
    return bytes(out)


def verify(tag, ct, key):
    """校验 tag 是否等于 HMAC-SHA256(key, ct)。"""
    return hmac.compare_digest(hmac.new(key, ct, hashlib.sha256).digest(), tag)


def _selftest():
    m = bytes(range(32))
    t = [i % Q for i in range(N)]
    key = derive_key(m, t)
    assert key.hex() == "ca711c139011306d29ecea2d164e1b5ebb5e04ad883857be72563f59d7276da2"
    ct = bytes((i * 7) % 256 for i in range(37))
    assert verify(bytes.fromhex(
        "b49cd574a602f8d3d200236dc7ef5c617130cbd1ec054ff035b2677f97d139d8"), ct, key)
    assert decrypt(ct, key).hex() == (
        "f6d202d9d6d69395f0086dc55adffdf6379ec27c50326162b86544fc63ef0f990e981a122a")
    print("crypto.py selftest OK")


if __name__ == "__main__":
    _selftest()
```

#### solve.py

```python
#!/usr/bin/env python3
"""Kyber-drift CTF solver.

Recover the Kyber-style secret polynomial with the /measure timing oracle,
then decrypt the message and flag.
"""

import json
import statistics
import urllib.request

from crypto import Q, N, decode_bits, pack_bits, derive_key, decrypt, verify

BASE = "http://web-5231b8f98f.ccb.xctf.org.cn:80"
HEADERS = {"Content-Type": "application/json"}


def post_json(path, obj, timeout=120):
    req = urllib.request.Request(
        BASE + path,
        data=json.dumps(obj).encode(),
        headers=HEADERS,
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=timeout) as resp:
        return json.loads(resp.read())


def get_json(path, timeout=30):
    req = urllib.request.Request(BASE + path, headers=HEADERS)
    with urllib.request.urlopen(req, timeout=timeout) as resp:
        return json.loads(resp.read())


def proxy_quotient_sum(p, samples=8):
    """Return the median timing (ns) for each of the 64 groups."""
    data = post_json("/measure", {"p": p, "samples": samples})
    times = data["times"]
    s = data["s"]
    return [statistics.median(times[g * s:(g + 1) * s]) for g in range(64)]


def recover_secret():
    # One non-zero bucket gives roughly 34 us; the idle baseline is < 1 us.
    ACTIVE_THRESHOLD_NS = 10_000
    secret = [0] * N

    for pos in range(4):
        # p[pos] = 207: floor((p+s)/208) == 1 iff s == +1.
        p = [1] * N
        for g in range(64):
            p[4 * g + pos] = 207
        t_plus = proxy_quotient_sum(p)
        plus = [1 if x > ACTIVE_THRESHOLD_NS else 0 for x in t_plus]

        # p[pos] = 208: floor((p+s)/208) == 0 iff s == -1.
        p = [1] * N
        for g in range(64):
            p[4 * g + pos] = 208
        t_not_minus = proxy_quotient_sum(p)
        not_minus = [1 if x > ACTIVE_THRESHOLD_NS else 0 for x in t_not_minus]

        for g in range(64):
            idx = 4 * g + pos
            if plus[g]:
                secret[idx] = 1
            elif not not_minus[g]:
                secret[idx] = -1
            else:
                secret[idx] = 0

    return secret


def polymul_negacyclic(a, b):
    """Multiply in Z_q[x] / (x^N + 1)."""
    tmp = [0] * (2 * N - 1)
    for i, ai in enumerate(a):
        if ai % Q == 0:
            continue
        for j, bj in enumerate(b):
            if bj:
                tmp[i + j] = (tmp[i + j] + ai * bj) % Q

    out = [0] * N
    for k, val in enumerate(tmp):
        if k < N:
            out[k] = (out[k] + val) % Q
        else:
            out[k - N] = (out[k - N] - val) % Q
    return [x % Q for x in out]


def main():
    params = get_json("/params")
    secret = recover_secret()
    print("secret count:", {v: secret.count(v) for v in (-1, 0, 1)})

    su = polymul_negacyclic(secret, params["u"])
    diff = [(params["v"][i] - su[i]) % Q for i in range(N)]
    m = pack_bits(decode_bits(diff))
    key = derive_key(m, params["t"])

    ct = bytes.fromhex(params["ct"])
    tag = bytes.fromhex(params["tag"])
    assert verify(tag, ct, key), "tag verification failed"

    print("m  =", m.hex())
    print("key=", key.hex())
    print("flag=", decrypt(ct, key).decode())


if __name__ == "__main__":
    main()
```

#### Execution Result

```text
secret count: {-1: 76, 0: 130, 1: 50}
m  = e2ceae3b60c07e0feacdb00b807a4e45150b36fd3b304c889e6f72740c60257c
key= acfae66529b399412109757d80d6431934d7904870a91f1aa81096ddf85efa0f
flag= flag{eTKUZP4imUfPVl9gtAXTrsJWQtkFLgu1}
```

---

## Reflection

本题的关键是识别 `/measure` 的计时结构而不是被“Kyber/格密码”的标签带偏：题目把公钥、密文、流加密密文和 HMAC 标签全部摆在明面上，但真正被破坏的是实现侧的**秘密相关除法计时**。只要通过常量向量实验看出周期 `q // 16 = 208` 和离散台阶，再把输入推到商边界 `207/208`，就能把原本困难的格问题降为每个系数两次确定性判定。

几个值得记住的点：

- `/probe` 是明显的干扰接口；判断侧信道入口时应优先看哪个接口真正返回了可量化、与秘密相关的观测量（耗时）。
- 其他三个位置固定为 `1` 是精心选择的“零商填充”：因为 `1 + s ∈ {0, 1, 2}`，恒小于 `208`，不会给同组计时增加任何噪声。
- 每 4 个系数分一组意味着一次 `/measure` 请求可以并行读取 64 组同一偏移位置的信息，因此 4 个偏移 × 2 个边界值正好 8 次请求完成全量恢复。
- 拿到 `s` 后不需要再做任何格基攻击或密钥爆破，`v - s·u` 与 `crypto.py` 的 HMAC 验证形成闭环，验证了恢复结果的正确性。

防御侧启示：涉及私钥系数的整数除法、取模或查表必须使用常量时间/常量操作数实现，避免耗时随秘密值产生可观测差异；对暴露给外部的计时或性能接口应加入随机化延迟、批处理或盲化措施，更不应直接暴露按秘密分组的细粒度计时结果。即便底层密码算法本身安全，实现侧的除法商泄漏也足以完全绕过困难性假设。
