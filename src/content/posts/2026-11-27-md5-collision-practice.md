---
title: "MD5 碰撞实战：同哈希、不同行为的可执行文件与 Python 脚本"
description: "从找数组偏移、切前缀、插碰撞块，到把二进制藏进 Python 注释里——手把手复现两个 MD5 相同、行为不同的程序，并给出防御清单。"
pubDate: 2026-11-27
tags: ["密码学", "MD5", "碰撞", "逆向"]
draft: false
---

# MD5 碰撞实战：同哈希、不同行为的可执行文件与 Python 脚本

上一篇讲了原理：一段前缀之后接 128 字节的 `P` 或 `Q`，MD5 相同。这一篇讲怎么把它变成"两个看起来一样、跑起来不一样"的文件。

## 一、先想清楚：碰撞能改什么

碰撞块只改那 128 字节，前缀和后面的内容必须完全一致。所以能改的只有"块覆盖到的那一小段数据"。

于是思路很自然：

1. 找到程序里**控制行为**的那段数据（数组、标志位、字符串）；
2. 把碰撞块塞进去，让两个版本在那段数据上不同；
3. 其余字节保持不变，保证文件还是合法的可执行文件 / 合法的源码。

## 二、可执行文件：让两个程序一个 benign 一个 malicious

实验里的程序大致是：

```c
#define LENGTH 400
unsigned char X[LENGTH] = { "AAA..." };   // 400 个 'A'
unsigned char Y[LENGTH] = { "AAA..." };   // 400 个 'A'

int main() {
    int i;
    for (i = 0; i < LENGTH; i++)
        if (X[i] != Y[i]) break;
    if (i == LENGTH) printf("Executing benign code... \n");
    else             printf("Executing malicious code... \n");
}
```

只要 `X` 和 `Y` 有一个字节不同，就走 malicious 分支。

所以构造方法：

- 在 `X` 数组里偏移 `k` 的位置放碰撞块；
- 在 `Y` 数组里**同样的偏移 `k`** 也放一块；
- 版本一（a1）：两处都放 `P` → 两个数组逐字节相同 → benign；
- 版本二（a2）：`X` 放 `Q`、`Y` 放 `P` → 某一位不同 → malicious。

关键点：**两块相距 128 字节，且 P/Q 在同一位置碰撞**，所以 MD5 不变；而两处内容一个相同一个不同，行为就分开了。

### 怎么找偏移

先编译，再从 ELF 里量：

```bash
gcc task4.c -o task4
```

- 用 `nm` / `readelf` 拿数组虚拟地址和 `.data` 的文件偏移；
- 或者直接在 `hex`/`xxd` 里找那一长串 `41 41 41`。

本实验里：

- `.data` 的虚拟地址 `0x4000`，文件偏移 `0x3000`；
- `X` 在虚拟地址 `0x4020` → 文件偏移 `0x3020`；
- `Y` 在虚拟地址 `0x41c0` → 文件偏移 `0x31c0`。

碰撞块要求前缀是 64 字节的倍数，`0x3020` 不是，往后挪到 `0x3040`（12352）：块就覆盖 `X[32..159]`。`Y` 的对应位置是 `0x31e0`，即 `Y[32..159]`。

### 切与拼

```bash
X=12352
Y=$((X + 128 + 1))

head -c $X  task4 > prefix
tail -c +$Y task4 > suffix

md5collgen -p prefix -o t1.bin t2.bin
tail -c 128 t1.bin > P
tail -c 128 t2.bin > Q
```

`suffix` 从 `0x30c0` 开始，`Y[32]`（`0x31e0`）在 suffix 里的偏移就是 `288`：

```bash
U=288
V=$((U + 128 + 1))
head -c $U suffix > suffix_1
tail -c +$V suffix > suffix_2
```

拼回去：

```bash
cat prefix P suffix_1 P suffix_2 > a1.out
cat prefix Q suffix_1 P suffix_2 > a2.out
chmod +x a1.out a2.out
```

验证：

```bash
md5sum a1.out a2.out       # 相同
./a1.out                   # Executing benign code...
./a2.out                   # Executing malicious code...
```

## 三、Python 脚本：把碰撞块藏进注释

`fastcoll` 会把 128 字节的块**直接接在 `.py` 文件末尾**。问题来了：Python 解析源码时，末尾突然冒出 128 字节二进制，必然语法错误。

三个约束，缺一不可：

1. **文件长度是 64 的整数倍**——否则工具用 `0x00` 补齐，而 Python 明确拒绝源码里的 NUL 字节（`source code cannot contain null bytes`）；
2. **最后一行以 `#` 开头且结尾不带换行**——这样追加的整段二进制都被当成注释；
3. **声明 `latin-1` 编码**——块里全是随机字节，按 UTF-8 解会报错，按 latin-1 解则任何字节都合法。

一个能跑的骨架：

```python
# -*- coding: latin-1 -*-
print(["GoodBye\n"*3, "HelloWorld\n"*3][__file__.endswith("1.py")], end="")
############################
```

前面两行 100 字节，最后一行 28 个 `#`，正好 128 字节，末尾没有换行。`fastcoll` 追加 128 字节后，文件变成 256 字节：

```bash
fastcoll -p task5.py -o out1.py out2.py
python3 out1.py     # HelloWorld ×3
python3 out2.py     # GoodBye ×3
md5sum out1.py out2.py   # 相同
```

这里有个运气成分：碰撞块里可能混进 `0x00`、`0x0A`（换行）、`0x0D`。`0x0A` 会提前结束注释，`0x00` 直接被 Python 拒绝。实测干净的概率每块约两成，两个都干净约 5%，所以**要循环重试**：改掉最后一行里的一个字符（长度不变），重新生成，直到两个文件都能跑。

```python
import subprocess, sys
h = chr(35) + " -*- coding: latin-1 -*-\n"
h += 'print(["GoodBye\\n"*3,"HelloWorld\\n"*3][__file__.endswith("1.py")],end="")\n'
for i in range(60):
    s = h + chr(35) + chr(65 + i % 26)
    s += chr(35) * (128 - len(s))
    open("task5.py", "wb").write(s.encode("latin-1"))
    subprocess.run(["fastcoll", "-p", "task5.py", "-o", "out1.py", "out2.py"],
                   stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    a = subprocess.run([sys.executable, "out1.py"], capture_output=True)
    b = subprocess.run([sys.executable, "out2.py"], capture_output=True)
    if a.returncode == 0 and b.returncode == 0 and a.stdout and b.stdout:
        print("OK after", i + 1, "tries")
        break
```

想更"贴题"一点，也可以在代码里读自身字节、比较碰撞块某一位（比如 `d[-5] > 100`）。但那个方向会随前缀变化，可能要反复对调分支；按文件名分支最稳，碰撞本身已经由 `md5sum` 证明了。

## 四、这套东西说明了什么

1. **"哈希相同"不能证明"文件相同"**。签名、校验、黑名单、取证，只要还在用 MD5，就存在被替换的空间。
2. **哈希不是加密**。它不提供机密性，只提供（曾经认为的）唯一性。
3. **攻击不一定需要算力**：MD5 是被数学结构打穿的，不是被 GPU 堆死的。

## 五、防御清单

- 用 SHA-256/SHA-3，别用 MD5、SHA-1；
- 完整性用 HMAC 或签名，而不是裸哈希；
- 签名要绑定上下文（用途、时间、身份），别只签一段裸摘要；
- 关键系统做"双哈希"过渡没有意义，直接换算法；
- 看到"MD5 一致所以安全"的说法，可以直接打个问号。

## 六、附：实验平台上的几个坑

- 平台自带的十六进制查看命令是 `hex`，不是 `xxd`；有的关卡两个都要跑；
- 改脚本必须用 `vi`，而且只能改虚线内的内容，否则报"不可修改虚线外的代码"；
- 改完一定要**重新跑脚本**再验证，直接用旧产物会得到莫名其妙的失败；
- `finish` 是操作检查器，缺哪一步它会点名，照着补就行。

---

> 本文仅用于课程实验与安全研究，所有碰撞实验都在授权的离线环境中完成。请勿用于伪造签名、篡改软件等非法用途。
