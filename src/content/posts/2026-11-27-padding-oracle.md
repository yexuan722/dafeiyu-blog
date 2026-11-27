---
title: "Padding Oracle：一个错误提示如何泄露整段明文"
description: "CBC 的填充校验变成一个可以无限次询问的布尔函数，明文就被一个字节一个字节挤出来了。原理、最小实现与防御。"
pubDate: 2026-11-27
tags: ["密码学", "AES", "CBC", "侧信道"]
draft: false
---

# Padding Oracle：一个错误提示如何泄露整段明文

## 一、CBC 与填充

CBC 模式把明文切成 16 字节一块，加密时：

```
C[i] = E(P[i] XOR C[i-1])      # C[-1] 是 IV
```

解密时反过来：

```
P[i] = D(C[i]) XOR C[i-1]
```

分组加密要求明文长度是块大小的整数倍，不够就补——这就是 **PKCS#5/PKCS#7 填充**：缺 `n` 个字节，就补 `n` 个值为 `n` 的字节。缺 5 个补 `05 05 05 05 05`，正好整块则补一整块 `10`（十六进制，即 16 个 `0x10`）。

解密方收到数据后先解填充，填充不合法就报错。**"填充对不对"这个二值信息，就是 Oracle。**

## 二、Oracle 为什么致命

攻击者控制密文，服务端只回"填充正确 / 填充错误"。看起来什么也没泄露，实际上每次询问都能确认一个字节的中间值 `D(C[i])`。

以最后一个块为例，攻击者构造 `C'[i-1]` 发过去：

1. 令 `C'[i-1][15] = g`，枚举 `g = 0..255`；
2. 当服务端说"填充正确"，说明解出来的最后一个字节是 `0x01`；
3. 于是 `D(C[i])[15] = g XOR 0x01`；
4. 明文最后一位就是 `D(C[i])[15] XOR C[i-1][15]`。

拿到一个字节后，把已知位置凑成 `0x02 0x02`，再爆破倒数第二位；接着 `0x03 0x03 0x03`……一块 16 字节最多 16×256 次询问，就能整块还原。多块就从后往前逐块做。

## 三、最小可运行实现

```python
from binascii import hexlify, unhexlify

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def attack(oracle, raw, bs=16):
    """oracle: 接收 bytes，返回 True/False（填充是否合法）"""
    blocks = [raw[i:i+bs] for i in range(0, len(raw), bs)]
    plain = b""

    for idx in range(1, len(blocks)):
        prev, target = blocks[idx-1], blocks[idx]
        inter = bytearray(bs)          # D(target)
        cands = []

        # 末字节先用 0x01 试探，可能撞上多解，收集候选
        for g in range(256):
            forged = bytearray(prev)
            forged[-1] = g
            if oracle(bytes(forged) + target):
                cands.append(g)
                if len(cands) >= 2:
                    break

        for g in cands:
            inter[-1] = g ^ 0x01
            ok = True
            for pad in range(2, bs + 1):
                forged = bytearray(prev)
                for k in range(bs - pad + 1, bs):
                    forged[k] = inter[k] ^ pad
                hit = None
                for guess in range(256):
                    forged[bs - pad] = guess
                    if oracle(bytes(forged) + target):
                        hit = guess
                        break
                if hit is None:
                    ok = False
                    break
                inter[bs - pad] = hit ^ pad
            if ok:
                plain += xor(inter, prev)
                break
    return plain
```

跑一遍大约 `2000 × 块数` 次询问。真实实验环境里，一个三块的密文要几分钟。

## 四、真实世界的影子

- **POODLE（2014）**：SSL 3.0 的 CBC 填充实现有缺陷，攻击者能借此还原 Cookie；
- **Lucky 13、BEAST**：都是围绕 CBC + MAC 的侧信道；
- 各类 Web 框架"解密失败"提示不一致，也会构成 Oracle。

## 五、怎么防

1. **加密和认证一起做**：先加密再对密文做 MAC（Encrypt-then-MAC），或者直接用 AES-GCM 这类 AEAD；
2. **错误信息统一**：解密失败、填充错误、MAC 错误对外一律"请求无效"，别给攻击者区分的机会；
3. **常量时间比较**：MAC 比对用 `hmac.compare_digest`，别用 `==`；
4. **别自己实现填充**，用成熟的库。

## 六、一句话总结

Padding Oracle 的本质是**把"解密是否成功"变成了一个可以无限次询问的布尔函数**。密码学里很多攻击都是这样：不正面破解算法，而是从实现泄露的那一点点信息里，一个字节一个字节地把秘密挤出来。
