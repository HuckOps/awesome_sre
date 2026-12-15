---
title: "第 5 章 HTTPS 与 TLS：加密通道是怎么建起来的"
sidebarTitle: "第 5 章 HTTPS 与 TLS"
---

# 第 5 章 HTTPS 与 TLS：加密通道是怎么建起来的

> 第 4 章把 HTTP 的请求与响应拆到了字段级，但有个致命前提没解决：这些报文全是**明文**——路上谁都能看、能改、能冒充。本章讲怎么给这层「裸奔」的对话套上加密信封：HTTPS（HyperText Transfer Protocol Secure，安全的 HTTP）与它的地基 **TLS（Transport Layer Security，传输层安全协议）**。你会亲手看一次 TLS 握手、拆一张证书、在云电脑上生成自签证书并跑通本机 HTTPS——第 15 章综合实战在 VPS 上签发正式证书时，全靠本章的地基。

## 5.1 HTTP 裸奔的三大危险：一个咖啡店的故事

**这一节解决什么问题：HTTP 为什么必须加密？先看一次真实的「事故现场」，再给三种危险逐一命名。**

小王带着笔记本在咖啡店连上公共 Wi-Fi，登录了公司后台。他不知道的是，同一家店里坐着一个「老 M」——一个连着同一个 Wi-Fi、开着抓包工具的人。接下来发生的三件事，对应 HTTP 明文世界的三大危险：

- **窃听（eavesdropping）**：HTTP 报文不加密，老 M 在链路上能原样看到小王的账号、密码、Cookie——小票上的所有内容，路人都能读。就像外卖小票不用信封装着，骑手路上看一遍、快递站看一遍。
- **篡改（tampering）**：老 M 还能改。把小王请求里的收款账户改成自己的、往响应的网页里插一段恶意脚本——他改完原样转发，小王和服务器都毫不知情。小票上的字，谁捡到谁就能改。
- **冒充（impersonation）**：最狠的一种。老 M 伪造一个和公司后台一模一样的假站点，通过 DNS 劫持或 ARP 欺骗把小王的流量引到自己这里——小王以为在和总部通话，其实对面是骗子。你根本不知道电话线那头是谁。

把三种危险画成一张图（以最典型的**中间人攻击**为例）：

```mermaid
flowchart LR
    A["你（咖啡店顾客）"] -->|"HTTP 明文：账号、密码"| E["同网攻击者「老 M」<br/>（中间人）"]
    E -->|"原样转发，顺便抄一份、改一笔"| S["你要访问的网站"]
    E -.->|"必要时冒充网站本人"| A
```

三个术语合起来有个大名：**中间人攻击（MITM，Man-In-The-Middle）**——攻击者插在你和服务器之间，看你的、改你的、装成你要找的人。老 M 的三种手法在生产世界的对应物，每个 SRE 都该认识：

- 窃听的现代化身：开放 Wi-Fi 上的抓包、运营商/代理链路上的明文审计、被入侵的内网镜像口——**只要明文，处处可听**；
- 篡改的现代化身：ISP 注入广告、被劫持的下载站换安装包、网页里被插入的挖矿脚本——「内容还是那个内容，但已经不是你发的那个」；
- 冒充的现代化身：假 Wi-Fi 热点（攻击者自己起个「Free WiFi」）、DNS 劫持到假站点、钓鱼邮件里的假链接——**名字看着对，人不一定对**。

**HTTPS** 的答案是在 HTTP 与 TCP 之间垫一层 TLS：HTTP 报文先加密成密文，再交给 TCP 传输。于是三大危险各有一道对策——**加密（防窃听）、完整性校验（防篡改）、身份认证（防冒充）**。TLS 的前身叫 **SSL（Secure Sockets Layer，安全套接字层）**，所以行业里至今习惯说「SSL 证书」，其实今天用的都是 TLS（主流为 TLS 1.2 / 1.3）。

HTTP 与 HTTPS 的日常对照，一张表收住：

| 维度 | HTTP | HTTPS |
| --- | --- | --- |
| URL 前缀 | `http://` | `https://` |
| 默认端口 | 80 | 443 |
| 报文 | 明文，路上可读可改 | 密文（TLS 记录层） |
| 身份 | 不验证，谁应答算谁的 | 证书验证服务器身份 |
| 浏览器标识 | 「不安全」提示 | 小锁图标 |

天下没有免费的午餐：HTTPS 的代价是握手延迟（5.9 节）、加解密 CPU、以及一整套**证书管理**（申请、部署、续期、监控）——最后这项正是 SRE 的活，也是本章 5.4-5.7 节的主战场。

> **SRE 贴士**：故事里的教训写进日常习惯——公共 Wi-Fi 上不登录后台、不跑运维操作；确需操作，先连公司 VPN。服务器侧的对策更根本：**所有对外站点一律强制 HTTPS**（卷 1 第 17 章 17.17 节的 `return 301 https://...` 就是它的落地），明文 HTTP 只留健康检查这类不敏感的本机探活。

<br />

## 5.2 两把钥匙的故事：对称与非对称加密

**这一节解决什么问题：加密说起来一句话，「钥匙怎么安全地交给对方」却是千年难题——TLS 怎么把两条路各用其长？**

### 5.2.1 对称加密：两人一把钥匙

**对称加密（symmetric encryption）**：加密和解密用**同一把钥匙**。代表算法是 **AES（Advanced Encryption Standard，高级加密标准）**——速度快，适合加密大量数据。

外卖类比：你和小王共用一把带锁的饭盒，饭盒上锁送出去、钥匙开锁取菜。快是快，但有个致命的前置难题——**钥匙怎么先给到对方？** 第一次见面之前，你们之间没有任何安全信道；把钥匙随第一份外卖寄过去，路上就会被老 M 截下复制（这就是经典的「密钥分发问题」）。

### 5.2.2 非对称加密：带锁的开放信箱

**非对称加密（asymmetric encryption）**：一把钥匙拆成一对——**公钥（public key）**和**私钥（private key）**。公钥公开给全世界，私钥自己藏好；用公钥加密的内容，只有私钥能解开。代表算法是 **RSA**（三位发明人 Rivest、Shamir、Adleman 姓名缩写）。

外卖类比：一个**带锁的开放信箱**挂在门店门口，投信口敞开（公钥人人可用），但信箱只有店主手里那把钥匙能打开（私钥）。任何人都能往里投信，只有店主读得到——「把东西安全交给对方」这个难题被绕开了：不需要提前送钥匙。

代价是**慢**：非对称运算比对称慢几个数量级，拿它加密整页网页、整段视频，性能吃不消。

两种加密的分工一张表看清：

| 维度 | 对称加密（AES） | 非对称加密（RSA 等） |
| --- | --- | --- |
| 钥匙数 | 一把，双方共用 | 一对，公钥 + 私钥 |
| 速度 | 快（千倍级） | 慢 |
| 钥匙分发 | 难（先有鸡还是先有蛋） | 容易（公钥随便发） |
| TLS 里的岗位 | 加密全部业务数据 | 握手时传「会话密钥」、证书签名 |

### 5.2.3 混合加密：TLS 的真实做法

两条路各有一个死穴（对称分发难、非对称跑得慢），TLS 的做法是**各取所长**：

| 阶段 | 用哪把钥匙 | 干什么 | 为什么 |
| --- | --- | --- | --- |
| 握手阶段（一次性） | 非对称（证书里的公钥） | 商定出「会话密钥」 | 解决「钥匙怎么给」 |
| 通信阶段（全程） | 对称（会话密钥） | 加密所有 HTTP 报文 | 快，扛得住大流量 |

一句话：**用非对称把对称钥匙安全地送过去，再用对称钥匙高速通话**。第 4 章外卖话术翻译一下：先打一个慢但安全的电话谈好「今天用几号饭盒」，然后整场饭局都用这只饭盒高速传菜。5.3 节就把这场电话的全程拆开看。

> **SRE 贴士**：这条「混合架构」的思路在运维领域处处可见——「用贵的、慢的但安全的通道换一次信任，之后走快的通道」。SSH 密钥登录、Ansible 的控制通道，都是同一个配方。另外切记：**永远不要自己发明加密**，也不要在业务里手搓 RSA/AES——直接用 TLS（HTTPS、TLS 数据库连接）这类被全世界审了二十年的现成方案，本身就该是安全基线的一部分。

<br />

## 5.3 TLS 握手：一条加密通道的诞生（TLS 1.2 主线）

**这一节解决什么问题：浏览器敲下 https:// 到页面出来之间，那「一闪而过」的握手到底谈了什么？看懂它，证书报错、握手变慢才有得排。**

**TLS 握手（handshake）**就是在正式通话前谈妥三件事：用什么版本和算法（点单）、确认服务器身份（验证书）、商定会话密钥（发钥匙）。以 TLS 1.2 为主线，全过程如下：

```mermaid
sequenceDiagram
    participant C as 客户端（浏览器）
    participant S as 服务器（nginx）
    C->>S: ① ClientHello：支持的 TLS 版本、套件、随机数
    S->>C: ② ServerHello：选定版本与套件、随机数
    S->>C: ③ Certificate：证书链（内含公钥，5.4 节拆解）
    C->>C: ④ 验证证书：签发链、域名、有效期
    C->>S: ⑤ 预主密钥（用证书公钥加密）+ Finished
    S->>C: ⑥ Finished：双方各自算出同一把会话密钥
    Note over C,S: 之后的应用数据全部用会话密钥（对称）加密
```

逐条翻译成外卖话：

- **① ClientHello**：顾客报需求——「我会 TLS 1.3/1.2，会这些算法，这是我的随机数」。报的这串「版本 + 算法组合」术语叫**密码套件（Cipher Suite）**——一对协商结果形如 `TLS_AES_256_GCM_SHA384`，读法是「TLS 协议 + AES-256 加密 + GCM 认证模式 + SHA384 校验」，认识结构即可，不用背；
- **② ServerHello**：门店拍板——「就按 TLS 1.2 + 某套件来，这也是我的随机数」。**两边各出一个随机数**不是仪式感：密钥材料由双方随机数共同推导，任何一方事先预测不了最终密钥，老 M 重放旧握手录音也套不出新密钥；
- **③ Certificate**：门店亮出**证书（certificate）**——一张由权威机构盖章的「身份证明」，里面带着公钥；
- **④ 验证证书**：顾客核对证书，三查缺一不可；三查任何一查不过，浏览器立刻弹「不安全」，握手终止。单拎出来背：
  1. **签发者是否可信**——能否追溯到信任库里的根 CA（5.4 节链条）；
  2. **域名是否对得上**——证书 SAN 里有没有我访问的这个域名（5.5 节 SAN）；
  3. **是否在有效期内**——当前时刻须落在 Not Before 与 Not After 之间（5.5 节 Validity）；
- **⑤⑥ 密钥交换与收尾**：客户端生成预主密钥，用证书里的公钥加密发过去——路上只有持有私钥的服务器能解（老 M 抄了也没用）；双方再结合两个随机数各自算出**同一把会话密钥**，互发 Finished 验证收货。此后所有 HTTP 报文都装进对称加密的饭盒里。

注意一个精妙点：**证书里的公钥只用于「送钥匙」，不用于加密业务数据**——这正是 5.2.3 混合加密的落地。

握手在命令行里也看得见：4.9.1 节 `curl -v` 的 `*` 旁白行里，「SSL connection using …」「ALPN: server accepted h2」这类行就是握手的现场直播——连接层问题（连不上、证书报错、版本谈不拢）全部盯 `*` 行；而 `%{time_appconnect}` 与 `%{time_connect}` 的差值就是握手耗时（见 5.9 节）。

再把 TLS 握手和第 1 章的 TCP 握手叠加起来看，一次 HTTPS 请求前的时间轴：

```text
t0 -> t1 : TCP 三次握手（第 1 章）            ≈ 1 RTT
t1 -> t2 : TLS 1.2 握手（本章六步）           ≈ 2 RTT
t2 -> t3 : 发送 HTTP 请求报文（第 4 章）      ≈ 1 RTT
t3      : 浏览器收到首字节（4.9.2 的 starttransfer）
```

对照第 4 章 4.9.2 的计时模板：`connect − namelookup` 对应第一段，`appconnect − connect` 对应第二段，`starttransfer − appconnect` 对应第三段——两章的知识在这一刻合流。TLS 1.3 把第二段压到 1 RTT，这就是「TLS 1.3 更快」的量化含义。

**TLS 1.3 的改进**（一段带过）：把上面的来回从 2-RTT 压缩到 **1-RTT**（握手消息合并、 key exchange 前置），还支持 0-RTT 恢复；同时砍掉一大批老旧不安全算法（RSA 密钥交换、CBC 套件等），握手更快也更安全。生产上 `ssl_protocols` 只保留 TLS 1.2/1.3 即可（5.10 节）。

> **SRE 贴士**：握手开销是可以量化的——4.9.2 节计时模板里的 `%{time_appconnect}` 就是「TLS 握手完成」的时刻，`appconnect − connect` 就是纯握手耗时。健康站点这个差值应在几十毫秒级；如果你的 HTTPS 站点比 HTTP 明明慢了一截，先看这一段。

<br />

## 5.4 证书链与信任锚：公证处盖章体系

**这一节解决什么问题：一张证书凭什么可信？浏览器怎么知道「这章不是老 M 自己刻的」？**

5.3 节的三查里最难的是第一查——**签发者是否可信**。门店自己印一张「我是真总部」的卡片毫无说服力，必须有个双方都信的第三方来作保。这个第三方叫 **CA（Certificate Authority，证书颁发机构）**，体系如下：

- **根 CA（Root CA）**：公证界的「最高院」。它的证书**自签名**（自己给自己盖章），不靠别人作保，靠的是**预装**——操作系统和浏览器出厂自带一份「受信任的根证书清单」，即**信任库（trust store）**。这就是**信任锚（trust anchor）**：信任链的起点，不证自明。
- **中间 CA（Intermediate CA）**：根 CA 平时深藏密钥不下场签发，而是授权给一批中间机构。类比公证体系：**总公证处的章盖在「分处执照」上，授权分处代办**。
- **站点证书**：中间 CA 验证「你确实拥有 book.example.com」之后，给你的站点盖章签发。验证「你确实拥有」的办法（Domain Validation）通常是往域名下放一个指定内容的文件，或查一条指定值的 DNS 记录——Let's Encrypt 走的就是这类自动验证，所以能免费、自动、批量签发。

为什么根 CA 不亲自下场签发？**风险隔离**：签发服务器被入侵一次，整个信任体系崩塌。根 CA 的私钥离线封存（甚至放在不联网的机房里），日常签发交给中间 CA——中间证书万一出事，可以吊销重签，根岿然不动。与之配套的还有**吊销（revocation）**机制：证书丢了私钥、签发错了，CA 可以宣布「这个编号作废」，浏览器查 CRL/OCSP 名单核对——认识这两个名词即可，实践中吊销检查并不总是可靠，这也是「证书过期前主动轮换」比「依赖吊销」更靠谱的原因。

逐级签名的过程就像**逐级公证**：根公证处给分处盖章（签发中间证书），分处给你的站点盖章（签发站点证书）。浏览器验证时沿着章一路往上查：你的章有效吗 → 分处的章是根盖的吗 → 根在不在我的信任库里——全程走通才放行：

```mermaid
flowchart TD
    A["根 CA 证书<br/>（自签名，预装在系统与浏览器信任库里）"] -->|"为中间 CA 签发证书（盖章）"| B["中间 CA 证书"]
    B -->|"为站点签发证书（盖章）"| C["站点证书<br/>SAN: book.example.com"]
    C -->|"握手时随 ServerHello 下发"| D["浏览器逐级验章<br/>命中信任库即放行"]
```

所以卷 1 第 17 章 17.17 节那两个文件现在能说清了：nginx 配置里 `ssl_certificate` 指向的 `fullchain.pem` 是**整条链**（站点证书 + 中间证书）——只发站点证书不发中间证书，浏览器追不到根，部分客户端就会报「证书链不完整」（5.10 节速查表有它）；`privkey.pem` 是私钥，与证书配对，5.7 节会单独强调它的权限。

信任库就在你的机器上，可以亲眼看看：系统级的在 `/etc/ssl/certs/`（Debian 里一堆按指纹命名的链接，指向真身），浏览器的在「设置 → 隐私与安全 → 证书管理」里。往信任库里**装一张根证书**（内网自建 CA、公司代理都会让你装），就是「把某个公证处请进自家信任名单」——装之前想清楚它签什么你都信。

> **SRE 贴士**：排障时记住「链条完整性」这个概念：`openssl s_client` 的输出里如果 Verification 状态是 `unable to get local issuer certificate`，多半是服务器没发中间证书，而不是证书本身坏了——去 nginx 配置里把 `fullchain.pem`（而非 `cert.pem`）配全。

<br />

## 5.5 证书内容拆解：一张证书上写了什么

**这一节解决什么问题：拿到一张证书，怎么读？Subject、SAN、有效期、签名算法这些字段各管什么？**

命令三段式。这条命令**干什么**：把 PEM 格式的证书文件（`-----BEGIN CERTIFICATE-----` 包着的那种）解码成人话——`-text` 以文本形式打印全部内容，`-noout` 表示不额外输出证书原文本身：

```bash
openssl x509 -in cert.pem -text -noout
```

顺带认识证书文件的长相（PEM 格式，Base64 编码的文本文件，随便一个编辑器都能打开）。真机输出（book 实测，`head -4` 取前 4 行——正是 5.7 节将生成的那张 `book.example.com` 自签证书）：

```text
-----BEGIN CERTIFICATE-----
MIIDFzCCAf+gAwIBAgIUZw/hGTjxYZKw6rrOXwtuqVXesJcwDQYJKoZIhvcNAQEL
BQAwGzEZMBcGA1UEAwwQYm9vay5leGFtcGxlLmNvbTAeFw0yNjEyMTUxMDA1NTla
Fw0yNzEyMTUxMDA1NTlaMBsxGTAXBgNVBAMMEGJvb2suZXhhbXBsZS5jb20wggEi
```

实战里还会撞见一串后缀名，一张表分清（它们多数是同一种东西的不同叫法）：

| 后缀 | 是什么 | 备注 |
| --- | --- | --- |
| `.pem` | PEM 编码的证书或私钥，容器格式 | 最常见，`fullchain.pem`/`privkey.pem` 都是它 |
| `.crt` / `.cer` | 证书本体 | 常是 PEM，也可能是二进制 DER |
| `.key` | 私钥 | 权限 600，命根子（5.7 节） |
| `.csr` | 签发请求（Certificate Signing Request） | 「盖章申请单」：自带公钥与域名信息，交 CA 换证书 |

真机输出（book 实测，节选）——读的是一张 `CN=book.example.com` 的自签证书：Issuer 与 Subject 相同，扩展段只有最基本的三项（扩展里的 `Basic Constraints: critical` 标着 `CA:TRUE`，这是 `openssl req -x509` 的默认；其后的签名值本体从略）。字段名与排版和正式证书完全一致，序列号、日期等数值随证书而变：

```text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            67:0f:e1:19:38:f1:61:92:b0:ea:ba:ce:5f:0b:6e:a9:55:de:b0:97
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=book.example.com
        Validity
            Not Before: Dec 15 10:05:59 2026 GMT
            Not After : Dec 15 10:05:59 2027 GMT
        Subject: CN=book.example.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:b0:7f:49:a3:49:53:5e:dc:81:05:d2:f4:38:6e:
                    50:3e:07:d0:73:74:1b:24:ba:f3:2e:f1:34:1f:3a:
                    d7:4f:c7:07:c6:b7:da:83:10:c9:36:2f:9a:10:d7:
                    ca:0f:5c:7e:7f:2a:ac:b2:84:26:a9:78:25:33:83:
                    e4:4e:b4:e9:b1:32:61:9d:c8:e7:eb:aa:d2:fb:57:
                    a3:65:b9:6f:ce:f6:2f:e9:95:b1:ff:42:1e:d8:24:
                    0b:dc:d4:26:e3:f9:a6:e4:8d:ec:f0:f5:77:00:bd:
                    41:29:b7:93:ec:9f:2b:c5:3e:92:95:5a:e3:49:e6:
                    03:aa:eb:ca:d5:a9:1d:96:51:07:a4:59:ad:88:69:
                    e7:6d:e0:5d:dc:00:b2:f8:20:25:9f:78:ff:a3:d2:
                    40:40:93:fb:07:65:5a:bc:dc:13:74:0d:eb:b2:f5:
                    b8:e8:1d:3c:0f:56:0b:3d:4b:85:ad:ed:68:a8:b7:
                    7d:a4:6c:d8:c9:49:cf:10:05:7b:1b:57:fd:ce:56:
                    51:76:e8:f3:ee:97:c3:0e:59:63:2e:b2:89:98:82:
                    44:3e:50:8d:75:11:96:5f:c1:ad:b8:92:6a:98:26:
                    c5:d1:77:4e:3b:93:36:d1:fa:b4:66:e4:7d:34:93:
                    02:f2:17:27:56:92:3f:43:99:c9:8f:c9:28:1d:3e:
                    2e:35
                Exponent: 65537 (0x10001)
        X509v3 extensions:
            X509v3 Subject Key Identifier: 
                84:0B:A3:F2:C4:E7:BF:4B:A8:0F:D8:30:3F:E0:98:FB:FD:03:EF:5C
            X509v3 Authority Key Identifier: 
                84:0B:A3:F2:C4:E7:BF:4B:A8:0F:D8:30:3F:E0:98:FB:FD:03:EF:5C
            X509v3 Basic Constraints: critical
                CA:TRUE
```

逐段解读（对照 5.4 节的公证体系）：

- **Version / Serial Number**：证书格式版本与序列号——公证处的「证书编号」，CA 靠它吊销与追溯；
- **Signature Algorithm**：用什么算法做的「盖章」动作（sha256WithRSAEncryption 最常见）；
- **Issuer**：**签发者**——谁的章。本例是自签，Issuer 就是持证人自己（`CN=book.example.com`）；若是 Let's Encrypt 签发的正式证书，这里会是 `CN=E5` 一类的中间 CA——5.4 节链条里的「分处」；
- **Validity（Not Before / Not After）**：**有效期**。注意是 UTC 时区的绝对时刻——5.10 节「服务器时钟不对导致证书『未生效』」的伏笔就埋在这两行；
- **Subject**：**持证人**，`CN`（Common Name，通用名称）是主域名。自签证书有个显著特征：Issuer 和 Subject 长得一模一样（自己给自己盖章）；
- **Subject Public Key Info**：随证书公布的公钥（2048 位 RSA）——5.3 节第 ⑤ 步加密预主密钥用的就是它；
- **X509v3 Subject Alternative Name（SAN）**：**主体备用名称**——这张证书「保」的所有域名清单（本例输出里没有它：`req -x509` 不带 `-addext` 时不生成 SAN，5.7 节会特意用 `-addext` 把 SAN 补进实验证书）。现代浏览器只认 SAN，不再看 CN；一张证书多域名（`book.example.com` 与 `www.book.example.com`）甚至通配符（`*.example.com`）都写在 SAN 里。申请证书时域名漏写了 SAN，就是 5.10 节「域名不匹配」报错的直接来源；
- **X509v3 Key Usage**：这把钥匙允许干什么（签名、加密封装），critical 表示违反即报错（本例输出同样未含，正式 CA 签发的证书必带）。

另外留意 Let's Encrypt 证书的有效期只有 90 天——不是小气，而是设计哲学：**有效期越短，泄露的证书作废得越快，且逼着所有人把续期自动化**（certbot 定时续期，见 5.10 节贴士）。手工管 90 天的证书是灾难，自动化管它才是正确姿势。

> **SRE 贴士**：拿到陌生证书先看三行——Issuer（谁签的）、Validity（何时过期）、SAN（保了哪些域名）。三行看完，这张证书的「户口」就清楚了；这也是抄录巡检记录的固定格式。

不看全部内容、只要到期时间，还有更短的写法（对本地文件；`-subject` 顺带确认是哪张证书）：

```bash
openssl x509 -in /etc/nginx/ssl/book.crt -noout -enddate -subject
```

```text
notAfter=Dec 15 10:05:59 2027 GMT
subject=CN=book.example.com
```

它与 5.6 节「远程查对方证书」的 `-enddate` 一脉相承：本地文件用 `x509 -in`，线上站点用 `s_client | x509`——两条路都通向 `notAfter`。

<br />

## 5.6 openssl s_client：亲手看一次握手

**这一节解决什么问题：不想写代码、不抓包，能不能命令行直接验证「某站点的 HTTPS 是否正常、证书是谁签的」？**

命令三段式。这条命令**干什么**：临时扮演一个 TLS 客户端，连到 `example.com` 的 443 端口完成一次真实握手，把握手结果与对方证书打印出来——`-brief` 只输出关键摘要；末尾的 `</dev/null` 让它在握手后立即收 stdin（否则会挂住等输入，Ctrl+C 退出）：

```bash
openssl s_client -connect example.com:443 -brief </dev/null
```

真机输出（book 实测；这台采集机没有 IPv6 出口，直连域名会先卡在 v6 地址上，实测时加 `-4` 强制走 IPv4——数值随站点与时间变化，生产中换成你自己的域名）：

```text
Connecting to 104.20.23.154
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=example.com
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification: OK
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```

逐行读：

- `CONNECTION ESTABLISHED`：TCP + TLS 全部握手完成——第 1 章的连接层与本章的加密层都通了；
- `Protocol version` / `Ciphersuite`：双方协商出的 TLS 版本与算法套件——「按哪版规矩、用哪套算法」的最终决定，正是 5.3 节 ①② 步的产出；
- `Peer certificate: CN=...`：对方证书持证人的一行版——5.5 节拆解的 Subject 字段；想连签发者一起看，去掉 `-brief`（或加 `-showcerts`）拿全景；
- `Verification: OK`：**验章通过**。如果这行变成 `Verification error: self-signed certificate` 或 `unable to get local issuer certificate`，对应 5.10 节速查表的两类故障。

`-brief` 是摘要模式；想看全景还有两个变体：`-showcerts` 会把服务器发来的**整条证书链**全部打印（配合重定向能存成文件，再喂给 5.5 节的 `openssl x509 -text -noout` 慢慢拆解），不加 `-brief` 则能看到每一步握手消息的原文——排「协商失败」类问题时是显微镜。

还有一个小参数提前认识：`-servername`（显式指定 SNI）。第 4.5.1 节说过 Host 头决定「这台机器上的哪个站点」，HTTPS 下对应的就是 SNI——`openssl s_client -connect 203.0.113.10:443 -servername book.example.com` 可以「用 IP 连接、却按域名要证书」，正是 4.5.1 节 `-H "Host: ..."` 的 TLS 版姊妹招。第 8 章配多证书站点时，它是验证 SNI 分发是否正确的标尺。

这个命令在运维手里的高频用法是**查证书到期时间**（一行，巡检脚本的地基）。真机输出（book 实测，同样加 `-4` 强制 IPv4）：

```bash
echo | openssl s_client -connect example.com:443 2>/dev/null | openssl x509 -noout -enddate
```

```text
notAfter=Feb 22 23:53:08 2027 GMT
```

s_client 顺带还是网络排障的好帮手，连接阶段的报错会分叉出三种命运：`Connection refused` = 端口没人听（第 2 章的 ss 该上场了）；`Connection timed out` = 路不通或防火墙丢弃（第 1 章的分层视角）；连接成功但 `Verification` 报错 = 网络通、证书有问题（本章）。**一次 s_client，把「网络通不通、加密通不通」两层同时测掉**——这正是第 2 章「先分层再下钻」口诀的 TLS 版。

> **警告**：`curl -k`（跳过证书校验）与 openssl 的 `-no_check` 只许在实验室用。生产脚本里带上它们，等于亲手把「冒充」这道门拆了——老 M 伪造的假站点会畅通无阻地拿到你的密码和 Cookie。正确的做法是把自签根证书装进信任库，或换可信 CA 签发。

<br />

## 5.7 自签证书实验：在云电脑上完整跑通 HTTPS

**这一节解决什么问题：没有域名、没有公网 443，能不能把 HTTPS 的完整链路亲手搭一遍？可以——自签证书就是本章的实验器材。**

先说清实验定位（对照卷 1 第 17 章 17.17 节的「彩排」）：**签发方是我们自己**（自签，self-signed），而不是可信 CA，所以浏览器会弹「不安全」——这是实验的预期行为，不是故障。**平台限制 443 无法对外发布**（免费档端口发布限 1024-65535，443 被卡住），但**本机 `curl -k https://127.0.0.1` 可以完整验证**——加密、握手、证书校验一条不少，缺的只是「外网可达」这一步，那一留给第 15 章的 VPS 综合实战（Let's Encrypt 正式签发）。

**第 1 步：一条命令生成自签证书与私钥**。这条命令**干什么**：`-x509` 自签模式、`-newkey rsa:2048` 新生成 2048 位 RSA 密钥、`-nodes` 私钥**不**加密存储（No DES，免去 nginx 每次启动输密码）、`-days 365` 有效期一年、`-subj` 免交互填主题、`-addext` 补充 SAN（多域名/IP 都写进去）：

```bash
mkdir -p /etc/nginx/ssl
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout /etc/nginx/ssl/book.key -out /etc/nginx/ssl/book.crt \
  -subj "/CN=book.example.com" \
  -addext "subjectAltName=DNS:book.example.com,DNS:localhost,IP:127.0.0.1"
```

SAN 里特意写了 `localhost` 和 `IP:127.0.0.1`——这样连「域名匹配」这一查都能通过，实验报错就纯粹只剩「信任链」一查，问题隔离得干干净净。几个参数的取舍也值得说一句：RSA 用 2048 位是当下性价比与安全性的平衡点（1024 已不安全，4096 更慢收益小）；`-nodes` 免去私钥口令，让 nginx 重启不需要人守着输密码——代价是私钥文件本身要靠文件权限保护（第 2 步马上做）；`-days 365` 是自签证书的常见选择，反正是实验，到期重生成一次还能顺手复习全流程。

**第 2 步：锁死私钥权限**。私钥泄露 = 这张证书作废 + 可能被冒充，按卷 1 第 6 章的权限观收到最小：

```bash
chmod 600 /etc/nginx/ssl/book.key
chmod 644 /etc/nginx/ssl/book.crt
ls -l /etc/nginx/ssl/
```

真机输出（book 实测；文件大小随密钥而异，权限数字是重点）：

```text
total 8
-rw-r--r-- 1 root root 1196 Dec 15 10:05 book.crt
-rw------- 1 root root 1704 Dec 15 10:05 book.key
```

私钥 600（只有 root 能读），证书 644（公开信息，本来就要发给全世界）。反差正是 5.2 节的钥匙观：**公钥随便给，私钥锁进保险柜**。

> **警告**：私钥（`.key` 文件）是整个 TLS 体系的「命根子」：**权限必须 600**，且**永远不能进 git 仓库、不能贴日志、不能发群里**。私钥一旦泄露，攻击者就能解密握手流量、冒充你的站点——唯一的补救是立刻作废重签（生产上还要走证书吊销流程）。备份可以做、要做，但备份副本同样按 600 管理——丢备份和丢私钥是同一件事。

**第 3 步：nginx 挂上 443**。新建 `/etc/nginx/sites-available/book-443.conf`（照卷 1 第 17 章的体例：available 放本体，enabled 放链接）：

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name book.example.com;

    ssl_certificate     /etc/nginx/ssl/book.crt;
    ssl_certificate_key /etc/nginx/ssl/book.key;
    ssl_protocols       TLSv1.2 TLSv1.3;

    root /srv/www;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

要点：`listen 443 ssl` 开启 TLS（对应 5.3 节服务端的 ②③ 步）；`ssl_certificate` / `ssl_certificate_key` 指向刚生成的证书与私钥；`ssl_protocols` 只留 TLS 1.2/1.3（禁用已知不安全的旧版本）。对照 5.3 节的握手六步：这十几行配置做完，nginx 就有了在 ②③ 步「拍板版本 + 亮证书」的资格，第 ⑤ 步解密预主密钥用的私钥就是 `ssl_certificate_key` 那个文件。启用并生效：

```bash
ln -s /etc/nginx/sites-available/book-443.conf /etc/nginx/sites-enabled/book-443.conf
nginx -t
systemctl reload nginx
```

`nginx -t` 的输出在卷 1 第 17 章实测过（`syntax is ok` / `test is successful` 两行），照例先验证语法再 reload。443 属于特权端口，本机 nginx 以 root 起主进程，监听没有障碍；本机回环流量不经过 ufw 入站规则，也无需再放行。

**第 4 步：本机验证 HTTPS 通了**。真机输出（book 实测；`Content-Length` 取决于站点根目录当时的 index.html——book 机上是 94，不必与卷 1 第 17 章的 321 对上）：

```bash
curl -kI https://127.0.0.1/
```

```text
HTTP/1.1 200 OK
Server: nginx
Date: Tue, 15 Dec 2026 10:09:58 GMT
Content-Type: text/html
Content-Length: 94
Last-Modified: Sun, 06 Dec 2026 02:11:32 GMT
Connection: keep-alive
ETag: "6b14c454-5e"
Accept-Ranges: bytes
```

顺手用 5.5 节的 x509 读一读自己刚生成的证书，验证 SAN 与有效期真的按参数写进去了。真机输出（book 实测，节选）：

```bash
openssl x509 -in /etc/nginx/ssl/book.crt -text -noout | grep -E 'Issuer:|Subject:|DNS:|Not '
```

```text
        Issuer: CN=book.example.com
            Not Before: Dec 15 10:05:59 2026 GMT
            Not After : Dec 15 10:05:59 2027 GMT
        Subject: CN=book.example.com
                DNS:book.example.com, DNS:localhost, IP Address:127.0.0.1
```

注意 Issuer 和 Subject **一模一样**——这就是 5.5 节说的自签特征：自己给自己盖章。有效期 365 天与 `-days 365` 对上了，SAN 三项与 `-addext` 对上了——一条命令的每个参数都在证书里留了痕。

**第 5 步：看看不带 `-k` 会发生什么**。真机输出（book 实测）：

```bash
curl -I https://127.0.0.1/
```

```text
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the webpage mentioned above.
```

退出码 60，curl 拒绝继续——这正是 5.3 节第 ④ 步「签发者不可信」的现场：**证书本身加密、格式都没问题，问题只在「盖章的人不在信任库里」**。再用 5.6 节的 s_client 看本机，同一件事的另一种说法（示例输出，节选）：

```bash
openssl s_client -connect 127.0.0.1:443 -brief </dev/null
```

```text
Connecting to 127.0.0.1
Can't use SSL_get_servername
depth=0 CN=book.example.com
verify error:num=18:self-signed certificate
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=book.example.com
Hash used: SHA256
Signature type: rsa_pss_rsae_sha256
Verification error: self-signed certificate
Negotiated TLS1.3 group: X25519MLKEM768
DONE
```

`Verification error: self-signed certificate` 与 curl 的退出码 60 互为印证：**握手本身成功（CONNECTION ESTABLISHED，加密能力没有问题），卡死在信任链这一查**。两种工具报同一个错的不同措辞，值班时遇到任何一个都能立刻对号。

**浏览器为什么会弹「不安全」？** 浏览器做的正是同样的三查：自签证书的 Issuer 不在信任库里，第一查「签发者是否可信」失败，于是弹出 `NET::ERR_CERT_AUTHORITY_INVALID` 一类警告。注意措辞——「不安全」指**无法确认对面身份**，不等于「这次连接已被破解」；但正确姿势也绝不是无脑点「继续访问」，而是：实验环境点继续无妨，**生产站点必须换可信 CA 签发**（第 15 章综合实战落 Let's Encrypt）。

实验做完，对照一张「实验室 vs 生产」的表收束（第 15 章综合实战会照右列正式落地）：

| 维度 | 本章自签实验 | 生产 HTTPS（第 15 章） |
| --- | --- | --- |
| 签发者 | 自己（Issuer = Subject） | 可信 CA（Let's Encrypt 等） |
| 浏览器 | 弹「不安全」，需点继续或 curl -k | 小锁图标，直接放行 |
| 域名 | 任意写（含 127.0.0.1） | 必须公网可解析、验证归属 |
| 端口 | 仅本机 127.0.0.1:443 可达 | 公网 80/443，HTTP 301 跳 HTTPS |
| 续期 | 到期手工重新生成 | certbot 定时自动续期 |

验收本节实验的小清单：`ls -l /etc/nginx/ssl/` 私钥 600 → `nginx -t` 两行 ok → `curl -kI` 拿到 200 与响应头（book 实测 Content-Length 94，随站点文件而异）→ 去掉 `-k` 得到退出码 60 → s_client 看到自签 Verification error。五条全过，HTTPS 链路就算亲手打通了。

> **SRE 贴士（生产 vs 实验室）**：自签证书的合法用途是内网实验、本机联调、服务间内部通信；一旦面向用户，一律上可信 CA（Let's Encrypt 免费且自动续期）。反过来也别走极端——内网机器间的 TLS 同样值得做（「内网就明文」是老 M 们最爱的假设）。

<br />

## 5.8 SNI：一个 IP 挂多个 HTTPS 站点的关键

**这一节解决什么问题：第 4 章说一台 nginx 靠 Host 头分站点——可 HTTPS 下 Host 头是加密的，握手时根本还没发，nginx 靠什么挑证书？**

靠 **SNI（Server Name Indication，服务器名称指示）**：客户端在 TLS 握手**最开头**（ClientHello 里）就明文带上「我要访问的域名」，nginx 据此挑选对应的证书发过去。类比写字楼前台：访客一进门先报「找哪家公司」（SNI），前台才好把对应公司的「营业执照复印件」（证书）递出去——总不能等访客进了公司（发出加密的 Host 头）再问找谁。

SNI 与 Host 这对搭档的分工，一张表说清（第 8 章反代多站点的主角二人组）：

| | SNI | Host 头 |
| --- | --- | --- |
| 出场时机 | TLS 握手第一句话（明文） | HTTP 请求头（已加密） |
| 携带内容 | 域名 | 域名（可带端口） |
| 谁来读 | nginx 的 TLS 层（挑证书） | nginx 的 HTTP 层（挑 server 块） |
| 挂多少个 HTTPS 站点 | 决定「发哪张证书」 | 决定「进哪个站点」 |

代价是 SNI 本身是明文（访客报的公司名路人听得见），于是出现了「访问了哪个域名」可被旁观的小信息泄露；新协议族（ECH，Encrypted Client Hello）正在补这个洞，认识即可。对你更重要的是工程面：**每个 HTTPS 站点一个 server 块、各配各的证书，nginx 按 SNI 分发**——第 8 章反向代理多站点时，SNI 与 Host 这对搭档会正式登场。验证手段 5.6 节已经备好：`s_client -servername` 指哪个域名，就该收到哪张证书，收错就是 server 块或证书配歪了。

<br />

## 5.9 TLS 的性能账：握手开销与两条缓解路

**这一节解决什么问题：都说 HTTPS 比 HTTP 慢，到底慢在哪？SRE 手里有哪些不牺牲安全的省钱招？**

慢在**握手**：TLS 1.2 握手要在 TCP 三次握手之上再加 1-2 个往返（5.3 节的 ①→⑥），外加一对非对称运算的 CPU 开销。量级感受：RTT 30ms 的链路，TLS 1.2 全新连接约多花 60-90ms 才能发第一个字节——4.9.2 节计时模板里 `appconnect − connect` 那一段就是它。省法有二：

- **会话复用（session resumption）**：老熟客免重复登记——双方把上次协商的「会话参数」缓存下来，下次握手直接复用（实现有 session ID 与 session ticket 两派，认识名字即可；TLS 1.3 还支持 0-RTT），省掉大半往返；
- **keep-alive 长连接**：4.5.3 节的「电话别挂」在 HTTPS 下更值钱——连接保得越久，昂贵的握手摊销得越薄。卷 1 第 17 章那行 `keepalive_timeout 65`，就是这件事的 nginx 落地。

另外 TLS 1.3 的 1-RTT 本身就比 1.2 少一个往返。结论一句话：**HTTPS 的性能税在主流配置下已经很小，且永远不该为省这点税放弃加密**。

给监控加一个观察位：如果 `time_appconnect − time_connect` 突然从几十毫秒涨到几百毫秒，优先怀疑证书链过长、OCSP 校验拖慢、或 CA 响应慢——TLS 的性能问题也有自己的「分层定位法」，而证据源就是第 4 章 4.9.2 那张计时模板。

<br />

## 5.10 常见报错速查：四种最常撞的墙

**这一节解决什么问题：把本章所有可能的报错浓缩成一张值班速查表——见到报错，先对号入座再动手。**

| 报错（浏览器/curl/openssl 的样子） | 根因 | 处理 |
| --- | --- | --- |
| `certificate has expired` | Not After 已过——证书过期 | 续期（Let's Encrypt 配 certbot 自动续期）；用 5.6 的 `-enddate` 命令做到期巡检 |
| `hostname mismatch` / `SSL: no alternative certificate subject name matches` | 访问的域名不在证书 SAN 里 | 补齐 SAN 重新签发；检查是不是访问错域名、SNI 配错 server 块 |
| `self-signed certificate`（curl 退出码 60） | 签发者不在信任库（5.7 实验） | 实验用 `-k`；生产换可信 CA；内网自建体系则把根证书装进信任库 |
| `certificate is not yet valid` | 服务器（或本机）**时钟不对**——Not Before 还没到 | 先对时再谈证书：证书有效期是 UTC 绝对时刻，时钟跑偏几分钟都可能触发；时间同步专章见第 10 章 |
| `unable to get local issuer certificate` | 服务器没发中间证书（链条缺环，5.4 节） | nginx 配 `fullchain.pem` 而不是只有站点证书的 `cert.pem` |

五条里第四条最冤枉——证书明明 90 天后才过期，全站却报「未生效」。排查口诀：**先看服务器时钟（`date` 命令对比真实时间），再查证书本身**。这也顺手埋下第 10 章（时间同步）的伏笔：NTP 对不准，遭殃的不只是日志时间戳，还有 TLS、定时任务、分布式锁一整串。

把这张表和 4.9.1 的 `curl -v` 连起来用：报错最先出现在 `*` 旁白行——`* SSL certificate problem: self-signed certificate`（第三行）、`* SSL certificate problem: certificate has expired`（第一行）——所以排障路径是「curl -v / s_client 拿原文 → 对号上表 → 按处理列动手」，浏览器弹窗反而是信息量最少的那个。

> **SRE 贴士**：证书过期是最「低级却高发」的故障（每年都有大站栽在这）。两道保险：其一，把 5.6 的 `-enddate` 命令写进 cron 巡检，到期前 14 天开始告警（卷 1 第 15 章的定时任务套路）；其二，生产上用 certbot 的自动续期 timer，并定期 `certbot renew --dry-run` 演练。

> **SRE 贴士（生产 vs 实验室）**：`ssl_protocols` 只保留 `TLSv1.2 TLSv1.3`——TLS 1.0/1.1 已废弃，SSLv3 更是历史遗迹。实验室无所谓，生产上这是安全基线检查的必查项；同理还有禁用 RC4、3DES 等老旧套件。

<br />

## 本章小结

这一章把 HTTPS 的「小锁图标」拆成了可操作的运维知识：

- **三大危险三道对策**：窃听→加密、篡改→完整性校验、冒充→身份认证；中间人攻击（MITM）是三者的合体剧本。
- **混合加密**：非对称（公钥加密，解决「钥匙怎么送」）+ 对称（会话密钥，扛流量）——TLS 的地基。
- **TLS 1.2 握手六步**：ClientHello → ServerHello → Certificate → 验证书（三查：签发链、域名、有效期）→ 密钥交换 → Finished；TLS 1.3 压到 1-RTT。
- **证书链与信任锚**：根 CA 预装、中间 CA 授权、站点证书持证——公证处逐级盖章；nginx 要配 `fullchain.pem` 补全链条。
- **证书字段**：Issuer（谁签的）、Validity（何时过期，UTC 时刻）、SAN（保哪些域名）、公钥；`openssl x509 -text -noout` 逐段读。
- **两个 openssl 手法**：`s_client -brief` 看握手与验章结果；`s_client | openssl x509 -noout -enddate` 查到期时间。
- **自签实验闭环**：`openssl req -x509` 一条命令生成 → 私钥 600 → nginx `listen 443 ssl` → `curl -k` 本机验证 → 去掉 `-k` 看「不受信任」报错——平台 443 不能对外发布不碍事，协议链路一步不少。
- **SNI 与性能**：SNI 让一个 IP 挂多个 HTTPS 站点（与 Host 搭档，第 8 章见）；握手开销靠会话复用与 keep-alive 摊销。
- **报错速查**：过期、域名不匹配、自签不受信、时钟不对、链条缺环——先对号入座，再动手。

下一章预告：本章的证书都是「自己给自己盖章」，下一章继续和证书打交道——把手工实验升级为 certbot 自动签发、续期与证书运维的完整工作流。本章留在云电脑里的 443 server 块（book-443.conf）只是教学演示，练完可保留当练习环境、也可随手删去复原，不必当成长期配置养着；接上真实域名的生产证书链路，第 6 章见。

## 动手练习

1. **动手**：按 5.7 节在云电脑上完整跑一遍自签 HTTPS（生成 → 权限 → nginx 配置 → `curl -k` 验证），然后去掉 `-k` 再跑一次，把两种结果分别记录下来；再用 5.6 节的 `openssl s_client -connect 127.0.0.1:443 -brief </dev/null` 看本机握手的 Protocol version 与 Verification 两行，解释它们与 curl 报错的对应关系。
2. **概念**：用「公证处盖章」的类比，向一位非技术同事解释：为什么你的自签证书在浏览器里是「不安全」，而 Let's Encrypt 签的是「小锁」？中间人（老 M）想冒充你的站点，会被链条的哪一环挡住？
3. **思考**：用户报告「所有浏览器都提示证书未生效，不能访问」，但你用 5.6 节的命令查看证书，Not After 明明在 90 天之后。最可能的原因是什么？你会按什么顺序检查哪些东西？（提示：证书有效期是哪个时区的绝对时刻？服务器时钟谁管？——第 10 章见。）
