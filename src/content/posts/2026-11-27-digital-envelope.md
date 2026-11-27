---
title: "数字信封：RSA + AES + 签名，把文件安全送到对面"
description: "对称算法解决性能、非对称算法解决密钥分发、摘要和签名解决完整性与身份——数字信封的完整流程、可运行代码，以及它挡不住的那些攻击。"
pubDate: 2026-11-27
tags: ["密码学", "数字信封", "RSA", "AES"]
draft: false
---

# 数字信封：用 RSA + AES + 签名安全地传一个文件

## 一、先看两个尴尬

对称加密（AES）快，但收发双方得先有同一把密钥——**密钥怎么送过去**？链路上有人盯着，送密钥本身就是个问题。

非对称加密（RSA）解决了密钥分发：公钥随便公开，私钥自己留着。但它慢，而且一次能加密的数据量受模长限制（2048 位 RSA 一次只能塞两百多字节），拿它加密整个文件不现实。

数字信封就是把这俩拼起来：**用 AES 加密正文，用 RSA 加密那把 AES 密钥**。再叠一层数字签名，保证"内容没被改、确实是某人发的"。

## 二、完整流程

发送方 A 要给接收方 B 发文件：

1. 随机生成一把对称密钥 `K`（比如 16 字节）；
2. 用 `K` 把明文 `M` 加密成密文 `C`；
3. 用 **B 的公钥** 把 `K` 加密成 `K'`；
4. 对 `M` 求摘要，用 **A 的私钥** 签名得到 `S`；
5. 把 `C`、`K'`、`S` 一起发出去。

接收方 B 反过来：

1. 用 **B 的私钥** 解 `K'`，得到 `K`；
2. 用 `K` 解 `C`，得到 `M`；
3. 用 **A 的公钥** 验证 `S` 与 `M` 的摘要是否一致。

一句话记：**对称密钥管正文，非对称密钥管密钥和签名；加密用对方公钥，解密用自己私钥；签名用自己私钥，验签用对方公钥。**

## 三、Python 实现（pycryptodome）

```python
from Crypto.Cipher import AES, PKCS1_v1_5
from Crypto.PublicKey import RSA
from Crypto.Hash import SHA256
from Crypto.Signature import pkcs1_15
from Crypto.Util.Padding import pad, unpad
from Crypto.Random import get_random_bytes
import base64

class RSATool:
    def encrypt(self, src, dst, pub_path):
        pub = RSA.import_key(open(pub_path, "rb").read())
        data = open(src, "rb").read()
        open(dst, "wb").write(PKCS1_v1_5.new(pub).encrypt(data))

    def decrypt(self, src, dst, pri_path):
        pri = RSA.import_key(open(pri_path, "rb").read())
        data = open(src, "rb").read()
        sentinel = get_random_bytes(32)          # 解密失败时的哨兵
        plain = PKCS1_v1_5.new(pri).decrypt(data, sentinel)
        if plain is sentinel:
            raise ValueError("RSA 解密失败：密文与私钥不匹配")
        open(dst, "wb").write(plain)

class AESTool:
    def __init__(self, key: bytes):
        assert len(key) in (16, 24, 32)
        self.key = key

    def encrypt(self, text: bytes) -> str:
        iv = get_random_bytes(16)
        ct = AES.new(self.key, AES.MODE_CBC, iv).encrypt(pad(text, 16))
        return base64.b64encode(iv + ct).decode()

    def decrypt(self, b64: str) -> bytes:
        raw = base64.b64decode(b64.strip())
        iv, ct = raw[:16], raw[16:]
        return unpad(AES.new(self.key, AES.MODE_CBC, iv).decrypt(ct), 16)

class SignTool:
    def sign(self, src, pri_path, sig_path):
        pri = RSA.import_key(open(pri_path, "rb").read())
        h = SHA256.new(open(src, "rb").read())
        open(sig_path, "wb").write(pkcs1_15.new(pri).sign(h))

    def verify(self, src, pub_path, sig_path) -> bool:
        pub = RSA.import_key(open(pub_path, "rb").read())
        h = SHA256.new(open(src, "rb").read())
        try:
            pkcs1_15.new(pub).verify(h, open(sig_path, "rb").read())
            return True
        except (ValueError, TypeError):
            return False
```

注意几个细节：

- **CBC 的 IV 要随机**，并且随密文一起传（这里拼在密文前面）；
- **签名针对的是文件原始字节**，不是"看起来一样的内容"——行尾差一个 `\r` 就会验签失败；
- RSA 解密失败时 `PKCS1_v1_5` 返回的是哨兵值而不是抛异常，必须自己判一下。

## 四、这套方案能挡住什么，挡不住什么

挡住：

- 链路上的被动窃听（密文看不懂）；
- 内容被篡改（摘要对不上）；
- 发送方抵赖（签名只有他能做）。

挡不住：

- **公钥没有认证**：中间人把 B 的公钥换成自己的，就变成"跟中间人通信"。必须靠 CA 证书或可信渠道分发公钥；
- **CBC 只管机密性不管完整性**：密文被改了照样能解出乱码，所以要么"先加密再 MAC"，要么用 AEAD（GCM）；
- **重放**：把旧密文原样再发一遍，接收方仍然会收。需要时间戳、序号或挑战应答；
- **私钥泄露**：私钥明文躺在磁盘上，等于全盘皆输。

## 五、小结

数字信封不是一种"算法"，而是一种**组合方式**：用对称算法解决性能，用非对称算法解决密钥分发，用摘要和签名解决完整性与身份。理解它，比背下来"先 AES 再 RSA"重要得多。
