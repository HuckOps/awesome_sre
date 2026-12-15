---
title: "第 7 章 SSH 进阶：密钥、隧道与跳板机"
sidebarTitle: "第 7 章 SSH 进阶"
---

# 第 7 章 SSH 进阶：密钥、隧道与跳板机

> 卷 1 第 3 章，你用 `instabox ssh book` 完成了人生第一次远程登录，见识了指纹确认；本卷第 2 章，ssh 又作为排障与远程管理的常用工具出过场。但那只是「会登录」：一条命令、一台机器。生产里的 SSH 远不止于此——密钥怎么养、十几台机器怎么不背 IP、内网服务怎么安全地穿出来、跳板机怎么一层层跳进去、sshd 本身怎么加固。本章把 SSH 从「会登录」带到「会管理、会穿隧道、会走跳板」。它也是后面章节的通行证：第 15 章综合实战里，你要用自己的密钥登录真实 VPS。

> **本章目标**
> - 能生成 ed25519 密钥对，用 ssh-copy-id 部署公钥，说清私钥/公钥的角色分工与权限铁律。
> - 能用 ~/.ssh/config 管理多台主机（别名、端口、密钥），并用 ssh-agent 做到口令只输一次。
> - 能区分并亲手搭起三种端口转发（-L 本地、-R 远程、-D 动态）与 ProxyJump 跳板链。
> - 能按加固清单配置 sshd（禁密码登录、禁 root 直登、MaxAuthTries、改端口）并与 fail2ban 联动。
> - 能独立排查 Permission denied、Connection refused、HOST IDENTIFICATION CHANGED 三类高频报错。

## 7.1 从「会登录」到「会管理」：本章地图

**这一节解决什么问题：SSH 的知识点又多又散，先看全景图，避免「学了一堆参数不知道用在哪」。**

先立住两个已学的支点：

- **卷 1 第 3 章**：`instabox ssh book` 一条命令连上云电脑，第一次指纹确认记进了 known_hosts 小本本。当时平台把密钥认证全包了——所以你还没亲手「养」过一对密钥；
- **本卷第 2 章**：ssh 作为排障与远程管理工具箱的一员，能远程登录、远程执行命令。

本章按三段推进：**密钥体系**（先有自己的身份证）→ **多机管理**（再把机器装进通讯录）→ **穿隧道与走跳板**（最后挖地道、闯内网）。三段严格递进：没有密钥，通讯录里的每一条都登不进去；没有通讯录，隧道与跳板的配置写起来全是重复的长命令——先把地基打牢，后面每一节都踩在上一节上面。本章的贯穿类比是一套「门禁系统」：密钥是身份证与门禁卡，~/.ssh/config 是你的通讯录，端口转发是穿过大楼的「专用电梯」，跳板机是前台登记处的「访客通道」，sshd 加固是把大门的锁拧到生产标准。整章都在这套比喻里展开。

```mermaid
flowchart TD
    A["密钥体系<br/>ssh-keygen + ssh-copy-id"] --> B["多机管理<br/>~/.ssh/config + ssh-agent"]
    B --> C["端口转发三兄弟<br/>-L / -R / -D"]
    B --> D["跳板机<br/>ProxyJump"]
    C --> E["sshd 加固<br/>+ fail2ban 联动"]
    D --> E
```

为了讲解具体，本章固定一条主线场景（示例 IP 全部用文档保留段）：你的**本地电脑**（macOS / Windows / Linux 都行，SSH 客户端用法一致）；一台公网 **VPS**（203.0.113.10，Debian 13，提示符 `root@vps:~#`）；以及一台**内网机 db**（10.0.0.5，无公网 IP，只能经 vps 到达）。三个角色贯穿全章：7.2 的密钥签给「你」，7.3 的通讯录记下「vps 与 db」，7.4 的隧道在「你 ↔ vps ↔ 内网」之间挖，7.5 的跳板链正是「vps → db」，7.7 的加固则落在 vps 的门上。

<br />

## 7.2 密钥体系：身份证原件绝不出门

**这一节解决什么问题：密码登录又慢又怕爆破——密钥登录凭什么更安全，又该怎么从零配起来？**

### 7.2.1 非对称加密一分钟回顾

本卷第 5 章讲 TLS 时拆过非对称加密：一对密钥分公钥（公开张贴）与私钥（自己独藏），「公钥加密的只有私钥能解，私钥签的名只有公钥能验」。SSH 密钥登录用的是同一套数学，方向略有不同：

- **公钥放在服务器上**（~/.ssh/authorized_keys 文件里，一行一把）——相当于服务器上的「可进门禁卡清单」；
- **私钥留在你的电脑上**——登录时 SSH 用私钥对一个一次性数据签名，服务器拿清单上的公钥验签：签得出来 = 真本人，全程不传私钥本身。

这就是贯穿全章的两句话：**私钥 = 身份证原件，绝不出门（不离身、不外传）；公钥 = 名片，随便贴（贴到多少台服务器都无所谓，名片本身开不了任何门）。** 顺带回扣卷 1 第 3 章的指纹体系：known_hosts 里存的是「服务器一方的指纹」——用上密钥之后，客户端验服务器（指纹）、服务器验客户端（公钥签名），双向互认，谁也冒充不了谁。

```mermaid
flowchart LR
    A["客户端：用私钥<br/>对一次性数据签名"] -->|"只传签名，私钥不出门"| B["服务器：用 authorized_keys<br/>里的公钥验签"]
    B -->|"验签通过，放行"| C["加密会话建立"]
```

图里最关键的一处：**私钥从未离开你的电脑**——这是密钥登录比密码登录安全的根源。密码要在网络上「出示原件」，密钥只出示「签名的结果」，原件永远在手。

**算法选择：ed25519 优先。** ed25519 是一种现代椭圆曲线签名算法，密钥短（256 位）、验签快、安全性强，OpenSSH 6.5 以上全支持；RSA 4096 留给极老设备的兼容场景。没有特殊理由，新密钥一律 ed25519。

私钥对默认安家在 ~/.ssh/ 下：id_ed25519 是私钥、id_ed25519.pub 是公钥，旁边还住着 known_hosts（服务器指纹小本本，卷 1 第 3 章见过）与 config（7.3 的通讯录）。整个目录就是你的「随身证件包」，7.2.4 会给每个文件定死权限。

生成密钥对——注意：在**你自己的电脑**上执行，不是在服务器上：

```bash
ssh-keygen -t ed25519 -C "zhangsan@2026-12"
```

`-t` 选算法；`-C` 是注释（comment）——通常写「谁、哪台设备、什么时候」。公钥将来会一行行躺在多台服务器的 authorized_keys 里，没注释的公钥清单半年后就是灾难现场：哪把钥匙是谁的？该删谁？真机输出（book 实测；采集机以 `-f /tmp/v2demo-key -N ''` 非交互生成，故无路径与口令问话行）：

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /tmp/v2demo-key
Your public key has been saved in /tmp/v2demo-key.pub
The key fingerprint is:
SHA256:SoO8iV1C3Lrr7p8nBtjx/M7Al8FL3I4LRq9GWQO9hAc zhangsan@2026-12
The key's randomart image is:
+--[ED25519 256]--+
|      E+         |
|   . .o +        |
|    o .+ .       |
|   o.o o+.       |
|   o=+=oS..      |
|  .ooX== *       |
|  . =o*.* .      |
|     o+Bo.       |
|   +=++++        |
+----[SHA256]-----+
```

逐行读：

- **保存路径**直接回车用默认值：私钥 ~/.ssh/id_ed25519，公钥同名加 .pub；
- **passphrase（口令）**：给私钥文件本身再上一把锁——就算私钥文件被拷走，没有口令也解不开。强烈建议设置（不要直接回车留空）。口令只在你本机输，7.2.5 的 ssh-agent 会让你「每个会话只输一次」；
- **fingerprint**：这对密钥的「指纹」，将来核对用。

### 7.2.2 把公钥送上服务器：ssh-copy-id 与手动追加

**ssh-copy-id**——一条命令把公钥追加到目标服务器的 authorized_keys（先用最后一次密码登录完成投递，之后再也不用密码）：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub bookuser@203.0.113.10
```

`-i` 指定要安装的公钥文件；目标用户按卷 1 第 6 章的思路选**普通用户**（生产上先给 bookuser 发卡，root 只留应急，7.7 节会禁掉 root 与密码）。真机输出（book 实测；203.0.113.10 为文档保留 IP 不可达，以本机自 SSH 近似复现，故无密码问话行）：

```text
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/tmp/v2demo-key.pub"

Number of key(s) added: 1

Now try logging into the machine, with: "ssh -i /tmp/v2demo-key -o 'IdentityFile=/tmp/v2demo-key2' -o 'IdentitiesOnly=yes' -o 'BatchMode=yes' -o 'StrictHostKeyChecking=no' 'user@127.0.0.1'"
and check to make sure that only the key(s) you wanted were added.
```

随后 `ssh bookuser@203.0.113.10` 应不再问密码。另外，authorized_keys 里允许多把公钥共存（一行一把）：笔记本一把、台式机一把，互不影响；哪天设备丢了，登服务器删掉对应那一行即可——「名片随便贴」的下半句是「随时能撕」。手动追加版（理解 ssh-copy-id 到底干了什么，也用于没有该命令的老系统）：

```bash
cat ~/.ssh/id_ed25519.pub | ssh bookuser@203.0.113.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

拆解这条远端命令：把本地公钥通过管道喂给远端 shell——远端建 ~/.ssh 目录（700）→ 把公钥**追加**（`>>`，不是 `>`——后者会清空重写，把别人的名片全冲掉）进 authorized_keys → 收紧权限到 600。权限为什么必须这么紧，下一小节专讲。贴完在服务器上验一把指纹，确认贴上去的确实是这对钥匙：

```bash
ssh-keygen -lf /home/bookuser/.ssh/authorized_keys
```

真机输出（book 实测；本机自 SSH 近似复现，家目录为 /data/home）：

```text
256 SHA256:8huUs3G2AgvNtiBq+Yjq0UnTRzzGtiedFQxSX36P2HQ v2demo-key2 (ED25519)
256 SHA256:ueFqkIJ5G/8opliBHjkDF+KJhrQSC8p+Fu4pnuwOAAQ zhangsan@2026-12 (ED25519)
```

`-l` 列指纹、`-f` 指定文件；行尾括号里就是生成时写的注释——它存在的意义此刻兑现：半年后也能认出每行名片是谁贴的。这串指纹与你本地 ssh-keygen 输出的一致，才算贴对。

看一眼 authorized_keys 的长相（示例，内容随机器不同）：

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJm9p2Q8vLxK4tZ6uW1oYh9nE2cR5aS7dF3gH1jK4lM zhangsan@2026-12
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG7tX9wQ2nB8cV0yT5rP4oS6aD8fG2hJ1kL3mN5pQ7 lisi@2026-11
```

一行一张名片：算法类型、公钥本体（一长串 base64）、注释。谁贴的、哪台设备贴的，全靠第三栏认领——这也是 7.2.1 坚持写 -C 注释的原因。

### 7.2.3 用日志验证「真的走的是密钥」

配完先验货：登录顺畅只是表象，**证据在服务端日志里**。看云电脑上的真机输出（卷 1 第 13 章实测，journalctl -u ssh）：

```bash
journalctl -u ssh -n 4 --no-pager
```

```text
Dec 15 01:32:58 book sshd-session[2571870]: Accepted publickey for user from 172.16.0.1 port 53792 ssh2: ED25519 SHA256:uzOHS/Ib2luCV7V41eLDYMZWxPBv/Al/iAQGcOH3cyk
Dec 15 01:32:58 book sshd-session[2571870]: pam_unix(sshd:session): session opened for user user(uid=1000) by user(uid=0)
Dec 15 01:33:01 book sshd-session[2571950]: Accepted publickey for user from 172.16.0.1 port 53810 ssh2: ED25519 SHA256:uzOHS/Ib2luCV7V41eLDYMZWxPBv/Al/iAQGcOH3cyk
Dec 15 01:33:01 book sshd-session[2571950]: pam_unix(sshd:session): session opened for user user(uid=1000) by user(uid=0)
```

（卷 1 第 13 章实测输出，真机 book。）

逐行读（完整拆解见卷 1 第 13 章 13.3 节）：

- `Accepted publickey for user from 172.16.0.1 ... ED25519 SHA256:uzO...`：**publickey** 表明这次认证走的是公钥而不是密码；ED25519 是算法；SHA256:uzO... 是公钥指纹——它和 ssh-keygen 输出里的 fingerprint 是同一种东西，「这张名片被认了」。另外行首写日志的进程叫 `sshd-session`：OpenSSH 10 起，每条连接由主守护进程按需派生的 `sshd-session` 子进程处理，不再是老的 `sshd`（7.4.2 节还会遇到它）；
- `pam_unix(sshd:session): session opened for user user(uid=1000)`：PAM（Pluggable Authentication Modules，可插拔认证模块——Linux 的登录认证中间层）确认会话建立。注意登录的是云电脑平台隧道用的沙箱用户 user（uid=1000），不是 bookuser（uid=1002）——这是这台云电脑的既定事实，别把 uid=1000 当成 bookuser；
- 以后在 VPS 上做同样的验收：自己登录一次后，`journalctl -u ssh` 里应看到 `Accepted publickey for bookuser`，并且**不该**出现 `Accepted password`——出现后者，说明 7.7 节的加固没生效。排障时这个视角还能反着用：客户端 `ssh -v` 看客户端怎么说（7.8.1），服务端 `journalctl -u ssh` 看服务器怎么说，两头一对，断点自现。

顺带认识反面教材：哪天日志里出现成串的 `Failed password for root from 198.51.100.7`——那是有人拿字典在敲你的门（卷 1 第 16 章的 fail2ban 就是为它而设）。公网机器的 22 端口，一天被扫几百次是常态：别慌，但要看得懂。

顺带一提：如果这是第一次连这台机器，SSH 会先问一次主机指纹，也就是卷 1 第 3 章实测过的那段「拦路问话」：

```text
The authenticity of host 'book' can't be established.
ED25519 key fingerprint is SHA256:KqIcbT0eET1D0m3kjXxYvN3nR8s9Wq2mF5oG7hJ4lPk.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

（卷 1 第 3 章实测输出。）核对后输完整的 `yes`，然后才轮到密钥认证。注意区分：**主机指纹记在 known_hosts（验服务器），用户公钥记在 authorized_keys（验你）**——两套独立的账本，别混为一谈。

> **SRE 贴士**：「配置完用日志验收」是比「看起来能连」可靠十倍的习惯。生产 vs 实验室：实验室里连上就算成功；生产上，你要能拿出「哪一行日志证明这次登录走了密钥」——安全审计、入侵排查，靠的都是这些行。

### 7.2.4 权限铁律：700 / 600 / 600

**这一节解决什么问题：密钥生成、部署都对了，登录却报 Permission denied——九成是权限太宽。**

回扣卷 1 第 6 章的权限模型（属主/属组/其他 × rwx）。SSH 对密钥相关路径的权限有硬性要求，太宽直接拒登——sshd 的逻辑很直白：**连你都保护不好的私钥与门禁清单，我凭什么信**：

| 路径 | 要求 | 一句话理由 |
| --- | --- | --- |
| ~/.ssh/ | 700 | 只有本人能进这个抽屉 |
| 私钥 id_ed25519 | 600 | 只有本人可读写（身份证原件不外借） |
| authorized_keys | 600 | 门禁清单不能被别人改写 |
| 家目录本身 | 组/其他不可写 | 否则别人能直接换掉你的 .ssh |

服务器端检查与修复：

```bash
ls -ld /home/bookuser /home/bookuser/.ssh /home/bookuser/.ssh/authorized_keys
chown -R bookuser:bookuser /home/bookuser/.ssh
chmod 700 /home/bookuser/.ssh
chmod 600 /home/bookuser/.ssh/authorized_keys
```

客户端这边同样检查：私钥必须是 600。私钥权限一宽，ssh 客户端直接拒用，报错原文如下（示例输出，你的环境会略有不同；book 真机以 644 私钥实测复现同一报错）：

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0644 for '/home/zhangsan/.ssh/id_ed25519' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
```

`This private key will be ignored` 说得明明白白：不是连不上，是你的钥匙太「裸」，SSH 宁可不认。修复就是 `chmod 600 ~/.ssh/id_ed25519`——又一次印证 7.2.4 的铁律不是摆设。

> **警告**：chmod 777 是权限思维的头号恶习（卷 1 第 17 章警告过 777 的站点目录），放到 SSH 上后果更直接：authorized_keys 权限一宽，sshd 判定「清单可能被人动过」，直接无视它——所有人（包括你自己）都登不上。权限类报错，先跑 ls -l 三连，再怀疑别的。

### 7.2.5 ssh-agent 与 ssh-add：口令只输一次

**这一节解决什么问题：私钥设了 passphrase（该设），但每次登录、每次 scp 都要重输一遍，烦到想撤掉口令——怎么两全？**

**ssh-agent**——替你保管「已解锁私钥」的小管家进程。工作流：先启动 agent，再用 ssh-add 把私钥解锁一次（输一次口令），之后 agent 把解锁后的私钥端在内存里，所有 ssh / scp / git 的签名请求都由它代劳，口令不再被问：

```bash
eval $(ssh-agent)
ssh-add ~/.ssh/id_ed25519
```

真机输出（book 实测；演示钥未设口令，故无输口令交互）：

```text
Agent pid 2771029
Identity added: /tmp/v2demo-key (zhangsan@2026-12)
```

细节：`eval $(ssh-agent)` 是让当前 shell 记住管家的「传呼地址」（环境变量 SSH_AUTH_SOCK）；`ssh-add -l` 随时查管家手里有哪些钥匙；`ssh-add -D` 全部请出。安全边界：agent 只在内存里、只对你的会话可见——比「私钥不设口令」安全得多，也比「口令贴在便签上」体面得多。补一句进阶：SSH 还有 agent 转发（ForwardAgent yes）——把 agent 的服务也借给跳板链上的下一台机器，让内网机也能直接验你的本地钥匙。但只对完全信任的机器开：转发出去的 agent 套接字，目标机的 root 理论上也能借它签名——身份证明借出去了，就要承担对应的风险。

> **SRE 贴士**：「passphrase + ssh-agent」是私钥管理的黄金组合：文件层面有口令加密（防拷走），使用层面免重复输入（不烦人）。只图省事把 passphrase 留空，等于把身份证原件揣在没拉链的兜里——丢的那一刻才想起来锁的意义。

<br />

## 7.3 ~/.ssh/config：把十几台机器装进通讯录

**这一节解决什么问题：机器一多，ssh bookuser@203.0.113.10 -p 2222 -i ~/.ssh/work_key 这样的长命令记不住也敲不快——怎么一条别名搞定？**

**~/.ssh/config**——SSH 客户端的「通讯录」：把每台机器的地址、用户、端口、密钥写成条目，之后只用别名连接。示例（客户端 ~/.ssh/config，两台机器）：

```ssh-config
# 生产 VPS（本章主线机器，示例 IP 用文档保留段）
Host vps
    HostName 203.0.113.10
    User bookuser
    Port 22
    IdentityFile ~/.ssh/id_ed25519

# 云电脑（直连场景示例；平台隧道用法见卷 1 第 1 章）
Host book
    HostName 203.0.113.20
    User bookuser
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

逐项读：

- `Host 别名`：之后 `ssh vps` 就等价于那条完整长命令；
- `HostName`：真实地址（IP 或域名）；
- `User` / `Port`：默认登录用户与端口——改过端口的机器在这里写死，命令行再也不用 -p；
- `IdentityFile`：这台机器用哪把私钥——工作/个人用不同密钥对的隔离需求，就靠这一行区分。

效果对比：

```bash
# 以前
ssh bookuser@203.0.113.10 -i ~/.ssh/id_ed25519
# 现在
ssh vps
```

条目之外，config 还支持一段「对所有机器生效」的公共偏好，`Host *` 通配写法：

```ssh-config
# 通讯录的公共偏好（放文件末尾，不抢具体条目的位置）
Host *
    AddKeysToAgent yes          # 用过的钥匙顺手交给 ssh-agent 保管
    ServerAliveInterval 60      # 每 60 秒发一次心跳，防止空闲连接被中间设备掐断
    ServerAliveCountMax 3       # 连丢 3 次心跳才判定断线
```

逐项读：`AddKeysToAgent yes` 让每次成功的登录都自动把钥匙交进 7.2.5 的管家手里，口令从此真正只输一次；`ServerAliveInterval` + `ServerAliveCountMax` 是长连接保活组合——很多人遇到过「SSH 挂着不动几分钟就断」，多半是中间的 NAT 或防火墙把空闲连接回收了，定期心跳即可缓解。

再记两条 config 的通用规则：其一，**从上往下，先匹配先用**——具体条目要写在 `Host *` 之前，否则会被通配条目截胡；其二，一个条目可以给多台机器共用（如 `Host vps db`），也支持 `Include` 把配置拆成多个文件。记住「先具体、后通配」这一条，就能避开九成 config 的坑。

两个进阶预告（本节点到，7.4/7.5 展开）：`LocalForward` 能把端口转发也写进通讯录；`ProxyJump` 能把「先登跳板、再跳内网」压成一行。另外记住 config 的改动是**纯客户端行为**：改它不需要动服务器，改错了最多连不上，删掉即恢复——放心试。

> **SRE 贴士**：~/.ssh/config 与私钥一起，算你的「运维随身资产」，记得备份（加密存放）。生产 vs 实验室：实验室两台机器手敲还凑合；生产上几十台机器加跳板链，没有 config 的团队，新人入职第一周全在翻表格找 IP、找端口、找密钥。

<br />

## 7.4 端口转发三兄弟：地道战

**这一节解决什么问题：SSH 不只是「登进去敲命令」——它能把你本地的端口「搬」到远端、把内网服务「拉」到本地、甚至整体变成代理。这是 SSH 最能体现 SRE 价值的用法。**

三兄弟各修一条什么「地道」：**-L 本地转发**是把远端的内网服务拉到你本地；**-R 远程转发**是把内网服务从里面递出去；**-D 动态转发**是开一个「说去哪就去哪」的万能地道口。共同前提：三者都骑在你已有的 SSH 加密通道上，不需要在防火墙上开任何新洞。两个本节反复用到的参数先认识：`-N` 表示「只建隧道、不开远端 shell」（隧道专用）；`-f` 表示「建好隧道后转入后台」（配合 -N，隧道在后台安静运行，登录窗口可以关掉，想断开时用 pkill 结束对应进程）。

### 7.4.1 本地转发 -L：把内网服务拉到本地

场景：数据库管理页只监听在内网，出于安全绝不暴露公网，但你临时要用一下。给公网开口？不行——用**本地转发**挖一条地道（在笔记本上执行）：

```bash
ssh -N -L 8080:db.internal.example.com:80 vps
```

拆参数：

- `-L 8080:db.internal.example.com:80`：三段式读法「本地端口 : 目标主机 : 目标端口」——含义是「把本地 8080 端口，接到 **从 vps 视角看** 的 db.internal.example.com:80」。目标主机以跳上服务器后的视角解析，这一点最反直觉；
- `-N`：只建隧道、不开远端 shell——隧道专用，窗口挂着即可，Ctrl+C 断开。

```mermaid
flowchart LR
    B["你的笔记本浏览器<br/>http://localhost:8080"] -->|"① 只访问本机端口"| S["ssh 客户端<br/>监听 8080"]
    S -->|"② SSH 加密隧道（公网段）"| V["vps（跳板）"]
    V -->|"③ 内网明文（距离短、可信区）"| D["db.internal:80<br/>数据库管理页"]
```

验证隧道通了没：

```bash
curl -I http://localhost:8080
```

真机输出（book 实测；本机 8080 已被占用，隧道端口以 19081 复现）：

```text
HTTP/1.1 200 OK
Server: nginx
Date: Tue, 15 Dec 2026 10:33:08 GMT
Content-Type: text/html
Content-Length: 321
Last-Modified: Sun, 06 Dec 2026 11:07:40 GMT
Connection: keep-alive
ETag: "6b1541fc-141"
```

（curl 收到的其实是隧道另一头那个管理页的响应头。）常用这条隧道的话，把它写进 7.3 的通讯录：

```ssh-config
Host vps
    HostName 203.0.113.10
    User bookuser
    LocalForward 8080 db.internal.example.com:80
```

之后 `ssh vps` 登录顺带建隧道，隧道随登录生、随断开灭，不占额外的终端窗口。隧道不通时分段查：本机 8080 是不是被别的进程占了（`ss -tlnp | grep 8080`）；vps 自己能不能直接访问目标（`ssh vps` 后 `curl -sI http://db.internal.example.com`）——地道两头各有一扇门，都开了地道才通。

安全意义：管理页流量全程在 SSH 加密流里跑，公网上看不出内容；敏感服务一个公网端口都不用开。和卷 1 第 17 章 instabox port publish 那种「把服务挂上公网链接」的思路对比：**publish 是把门开在墙上，-L 是人来才开的地下暗道**——后者才是敏感服务的姿势。

### 7.4.2 远程转发 -R：把内网服务递出去

反向场景：你在内网机器上起了个 demo（本机 3000 端口的前端原型），外地的同事想看一眼。内网机器没有公网 IP、公网进不来，但它**能主动连出去**——就借用这条出站连接反向挖地道（在内网机器上执行）：

```bash
ssh -N -R 9000:localhost:3000 vps
```

拆参数：`-R 9000:localhost:3000`——把「vps 上的 9000 端口」反接到「（发起连接这台机器视角的）localhost:3000」。同事访问 http://203.0.113.10:9000，流量经加密隧道回到你内网的 demo。隧道建好后到 vps 上验证一下监听：

```bash
ss -tlnp | grep 9000
```

真机输出（book 实测；隧道对端为本机自 SSH）：

```text
LISTEN 0      128        127.0.0.1:9000       0.0.0.0:*    users:(("sshd-session",pid=2776067,fd=11))                                                                                                         
LISTEN 0      128            [::1]:9000          [::]:*    users:(("sshd-session",pid=2776067,fd=10))                                                                                                         
```

读这条输出的重点在 `127.0.0.1:9000`——sshd 把反向端口绑在了回环地址上，只有 vps 本机能访问（这正是下文 GatewayPorts 要讨论的默认行为）；进程名与 PID 也表明监听者正是 SSH 服务本身。一个新面孔要交代：OpenSSH 10 起监听和收包的是 `sshd-session` 而不是老的 `sshd`——主守护进程只管 22 端口接客，每来一条连接就按需派生一个 `sshd-session` 子进程专门伺候它（7.2.3 节 journalctl 日志里的进程名也是它）。往后在 `ss`/`ps` 里看到 `sshd-session`，别当成可疑进程，那就是 SSH 的连接工人。

```mermaid
flowchart LR
    D["内网 demo<br/>localhost:3000"] -->|"① 内网机主动连出（出站不挡）"| S["内网机上的 ssh 客户端"]
    S -->|"② 反向地道（加密）"| V["vps<br/>监听 9000"]
    V -->|"③ 同事访问公网端口"| C["外部同事的浏览器"]
```

一句对照：卷 1 第 17 章的 `instabox port publish` 是平台替你搭「公网入口」，-R 是你自己用 SSH 挖的「公网入口」——原理同源（一个公网中转点 + 隧道），区别只是中转点归平台还是归你的 vps。

两个注意：

- 默认情况下，sshd 把 -R 的端口绑在 vps 的 127.0.0.1（回环地址）上，外部同事其实访问不到；确要开放，需在 vps 的 sshd_config 设 `GatewayPorts clientspecified` 并以 `-R 0.0.0.0:9000:localhost:3000` 重连——默认收紧是有道理的；
- 用完就断（Ctrl+C）。临时地道不该常开。

> **警告**：-R 本质是在公网服务器上「开洞」，洞的另一头连着你的内网。临时演示用完即断；确需长期暴露，改走正规方案（nginx 反代加认证，见本卷第 8 章），不要拿 SSH 反向隧道当生产架构——它没有访问控制、没有日志、断了没人知道。

### 7.4.3 动态转发 -D：SSH 变身 SOCKS 代理（一段带过）

**动态转发**——不再指定固定目标，而是把本地一个端口变成 **SOCKS 代理**（SOCKS 是一种「应用说去哪，代理就去哪」的通用代理协议）：

```bash
ssh -N -D 1080 vps
```

之后把浏览器代理设为 SOCKS5 的 127.0.0.1:1080，浏览器的全部流量都经 SSH 隧道从 vps 出网。典型场景：咖啡厅公共 Wi-Fi 上临时安全上网（同网段的嗅探者只能看到一堆加密 SSH 流）；或访问只有 vps 所在网络才可达的站点。与 -L 的区别一句话：-L 是「一条点到点的固定地道」，-D 是「一个万能地道口，去哪由应用当场说」。

```mermaid
flowchart LR
    B["你的笔记本<br/>SOCKS5 代理 127.0.0.1:1080"] -->|"所有流量进隧道"| S["ssh 客户端"]
    S -->|"SSH 加密隧道"| V["vps"]
    V -->|"以 vps 的身份出网"| W["任意目标站点"]
```

> **SRE 贴士**：三兄弟选型口诀——「拉服务用 -L，送展示用 -R，全代理用 -D」。方向感记一句话：-L 的入口开在你本地，-R 的入口开在远端，-D 压根没有固定入口。三个都是普通用户的日常操作，不需要 root 权限。

### 7.4.4 隧道的使用卫生

地道好用，但有几条卫生守则：

- **用完即断**：前台挂着的 -N 隧道，Ctrl+C 就是关地道；-f 转后台的，用完后用 `pkill -f "ssh -N -L 8080"` 这类精确匹配结束它——地道开一天，风险就多挂一天；
- **端口不乱占**：本地转发选 8080、1080 这类常见高位端口即可；撞上本机已占用的端口会直接报「Address already in use」，换一个就好；
- **目标写法想清楚**：`-L 8080:localhost:3000 vps` 里的 localhost 指 **vps 自己**，不是你的笔记本——「以谁的视角看目标」这条规则在 -L 与 -R 里通用，目标视角写反是隧道不通的头号原因；
- **敏感数据不走 -R 长期链路**：临时演示可以，常态化请升级到第 8 章的 nginx 反代 + 认证。

<br />

## 7.5 跳板机：ProxyJump 一行直达内网

**这一节解决什么问题：生产数据库等核心机器根本不连公网，只允许从一台「跳板机」进去——每次先 ssh 跳板、再从跳板 ssh 内网机，两段登录太啰嗦，密钥还好像得两边都放？**

**跳板机（bastion host / jump host）**——内外网之间唯一开放的 SSH 门，相当于大楼前台的「访客登记通道」：访客先在前台登记（登跳板），再由前台引到内部房间（连内网机）。两层网络拓扑（示例 IP 均为文档保留段）：

```mermaid
flowchart LR
    subgraph NET1["公网"]
        L["你的笔记本"]
    end
    subgraph NET2["vps 公网侧"]
        J["跳板机 vps<br/>203.0.113.10:22<br/>唯一暴露的 SSH 门"]
    end
    subgraph NET3["内网 10.0.0.0/24"]
        D["内网机 db<br/>10.0.0.5:22（无公网 IP）"]
        S["内网服务<br/>如 db.internal:5432"]
    end
    L -->|"① ssh -J vps db"| J
    J -->|"② 跳板自动接续"| D
    D -.->|"隧道建立后亦可触达"| S
```

一行直达（OpenSSH 7.3+ 都支持 `-J`）：

```bash
ssh -J vps db
```

更推荐写进 ~/.ssh/config，一劳永逸：

```ssh-config
Host db
    HostName 10.0.0.5
    User bookuser
    ProxyJump vps
```

之后 `ssh db`，SSH 自动完成两段：先连 vps（用 vps 条目的用户与密钥），再在加密通道里连 10.0.0.5（内层认证用的依然是你笔记本上的私钥）。原理一句话：ProxyJump 是「SSH over SSH」——外层隧道包着内层握手，跳板只看得见加密流。由此带来一个重要的安全性质：**跳板上不需要存放任何能登录内网机的私钥**——它被攻破了，内网钥匙也不丢。老写法 `ProxyCommand ssh -W %h:%p vps` 与之等价，兼容老系统时用。

顺手记两个衍生：多级跳板用逗号串（`ssh -J vps1,vps2 db`，config 里 `ProxyJump vps1,vps2` 同理），内网洋葱再深一层也能一行到；验证「落地在哪」，连上后 `hostname` 一下最稳妥——别凭感觉确认自己「在哪台机器上」。

最后立一个反模式：**别为了「方便」把能登内网机的私钥放在跳板上**。跳板是全网唯一暴露的机器，也是被扫得最狠的机器——私钥放跳板，等于把身份证复印件锁在小偷最爱光顾的柜子里。ProxyJump 的转发机制存在的意义，正是让跳板保持「无钥匙」状态。

生产环境的跳板机通常还有第三重身份：**审计点**——所有进出内网的登录都汇聚于此，谁、何时、登了哪台，在跳板上一查便知。这也是很多公司统一要求「必须走跳板」的深层原因：不是为了绕路，是为了把访问收拢到可观测的一条通道上。

<br />

## 7.6 文件搬运：scp 与 rsync 一句带过

**这一节解决什么问题：通道打通之后，跨机器传文件用什么？**

密钥通了，传文件就是顺手的事：单次拷贝用 `scp 本地文件 vps:/tmp/`；批量、增量同步用 `rsync -av`——只传变化部分、支持断点续传，备份与搬站首选（增量原理见卷 1 第 16 章 16.3.3）。scp 与 rsync 都跑在 SSH 加密通道上，且都认 ~/.ssh/config 里的别名——7.3 的通讯录投资在这里直接回本：

```bash
scp /srv/www/index.html vps:/srv/www/          # 单文件拷到远端
rsync -av --dry-run /srv/www/ vps:/srv/www/    # 先演练，确认无误再去掉 --dry-run 真同步
```

rsync 的增量原理、`--delete` 的误删风险与 --dry-run 演练习惯，见卷 1 第 16 章 16.3.3——隔了卷与章，参数一个字没变。

<br />

## 7.7 sshd 加固清单：把门锁拧到生产标准

**这一节解决什么问题：默认的 sshd 配置允许密码登录、允许 root 直登——放在公网上等于把大门钥匙挂在门口。按清单逐项拧紧。**

操作位置：服务器上的 /etc/ssh/sshd_config。在 Debian 13 上服务名叫 ssh（卷 1 第 13 章真机上，它由 ssh.socket 触发、主进程 PID 1540——你的机器以 `systemctl status ssh` 实际输出为准）。关键加固项（示例片段）：

```ssh-config
# /etc/ssh/sshd_config 关键加固项（示例）
PasswordAuthentication no     # 禁密码登录：只认密钥
PermitRootLogin no            # 禁 root 直接登录
MaxAuthTries 4                # 单连接最多 4 次认证尝试，超了就断
LoginGraceTime 30             # 连上后 30 秒内没完成认证就断开
# Port 22                     # 可选：改成 22022 之类的非标端口
```

逐项说：

- **PasswordAuthentication no**：把「猜密码」这条路整个焊死。前提是 7.2 的密钥链路已经验证通畅——先装锁，再封门；
- **PermitRootLogin no**：root 不许从网络进来。过渡期可用 `prohibit-password`（root 仅允许密钥登录、禁密码），但生产推荐直接 no，配合「普通用户 + sudo」的日常姿势（卷 1 第 6 章：root 是底线工具不是日常工具；bookuser 已在 sudo 组时，提权只是多敲一个 sudo）。迁移节奏建议两步走：先把公钥发给 bookuser 并验证「bookuser 能进、sudo 能提权」，再从 prohibit-password 过渡到 no——每一步都有验证，就不会把自己锁在门外；
- **MaxAuthTries 4**：单次连接只给 4 次尝试机会，配合 fail2ban 压缩爆破空间；
- **改端口（可选）**：公网扫描器全天候扫 22 端口，改非标端口能消掉绝大部分日志噪音。注意定位：这是「减噪」不是「加固」——真正的安全来自密钥 + fail2ban；改完记得 ufw 放行新端口（卷 1 第 16 章）。改端口后首次连接还有个小变化：known_hosts 按「[主机]:端口」记录指纹（如 [203.0.113.10]:22022），同一个 IP 换了端口，SSH 会当成一台「新机器」重新问一次指纹——正常现象，核对后确认即可。

fail2ban 联动（安装与原理见卷 1 第 16 章 16.2 节）：sshd jail 直接读 journal 里的 ssh 日志（真机上的 Journal matches 即 _SYSTEMD_UNIT=ssh.service），爆破 IP 自动封禁。真机状态（卷 1 第 16 章实测输出）：

```bash
fail2ban-client status sshd
```

```text
Status for the jail: sshd
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	0
|  `- Journal matches:	_SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:	
```

（卷 1 第 16 章实测输出，真机 book。）

改配置的生效流程，顺序不能乱：

```bash
sshd -t                # 语法检查：无输出即通过，有错会指出具体行
systemctl restart ssh  # 或 reload：改动生效
```

`sshd -t` 无输出就是通过；它不重启服务，先验语法再动手，与卷 1 nginx 的 `nginx -t` 同一个思想。想确认「最终生效的到底是哪些值」（配置可能被多处声明与覆盖），用 `sshd -T` 输出全部生效配置再筛关键项：

```bash
sshd -T | grep -E 'passwordauthentication|permitrootlogin'
```

真机输出（book 实测）：

```text
permitrootlogin no
passwordauthentication no
```

加固完成的验收清单（开新窗口逐条过）：

- [ ] `ssh vps` 用密钥正常进入；
- [ ] `journalctl -u ssh` 里只见 publickey、不见 password；
- [ ] 故意用密码方式登录（`ssh -o PubkeyAuthentication=no vps`）应被直接拒绝——密码这条路确实焊死了；
- [ ] `fail2ban-client status sshd` 状态正常（卷 1 第 16 章）。

> **警告**：改 sshd 配置的黄金法则——**保持现有会话不断开，另开一个新窗口验证新配置能登录，确认无误才退出旧会话**。密码登录一旦关掉、密钥又没配通，你就把自己锁在门外了（云服务器还能靠厂商控制台救援，独立物理机就是灾难现场）。自查顺序：sshd -t 通过 → 重启 → 新窗口 ssh 别名确认能进 → 旧会话再见。

> **SRE 贴士**：每次改动 sshd_config 前，把原文件 cp 一份带日期的后缀（如 sshd_config.bak-20261215）——回滚时不用凭记忆改回去。变更管理三件套「改前备份、改后验证、留好退路」，在 SSH 这件事上就是「备份配置、新窗口验证、旧会话别关」。

最后给一个节奏建议：sshd 加固不是一次性动作。服务器重装、升级 OpenSSH、换密钥、新增机器之后，都把上面这套流程重跑一遍——备份、sshd -t、restart、新窗口验证、sshd -T 抽查，五步一个循环，形成肌肉记忆。

<br />

## 7.8 常见报错速查

**这一节解决什么问题：SSH 报错信息出了名的惜字如金——三类最高频报错，各给一套排查动作。**

### 7.8.1 Permission denied (publickey)

被拒 = 服务器没认你的钥匙。三查，按命中率排序：

1. **权限**：服务器端 ~/.ssh 700、authorized_keys 600、家目录组/其他不可写（7.2.4 铁律）；客户端私钥 600。`ls -l` 三连先看；
2. **密钥**：私钥路径对不对（-i 参数或 config 的 IdentityFile）；公钥是否真的在那台机器、那个用户的 authorized_keys 里（cat 对照行尾注释）；私钥口令输对没有；
3. **用户**：`ssh bookuser@...` 的用户名对不对——名片贴在 bookuser 名下，你却 `ssh root@`，当然不认（PermitRootLogin no 时 root 更是彻底拒收）。

必杀技是 `ssh -v vps`（verbose 调试模式），把一次登录拆成几十行 debug，断在哪一步一目了然。示例输出（你的环境会略有不同；book 真机以未授权密钥实测复现同一拒绝）：

```text
debug1: Offering public key: /home/zhangsan/.ssh/id_ed25519 ED25519 SHA256:nThb...
debug1: Authentications that can continue: publickey
debug1: No more authentication methods to try.
bookuser@203.0.113.10: Permission denied (publickey).
```

读法：`Offering public key` 是客户端递名片，之后若接着 `Authentications that can continue`，说明服务器没收——回到三查。这个视角还提醒我们：排障要两头看，客户端 `ssh -v` 是一面镜子，服务端 `journalctl -u ssh`（7.2.3 节）是另一面——「递了名片但没被收」还是「根本没递出名片」，两边的说法一对便知。

最常见的修复动作，直接抄（注释里标了在哪台机器执行）：

```bash
# 你的电脑上：把私钥权限收回来
chmod 600 ~/.ssh/id_ed25519

# 服务器上（借控制台或其他途径登进去后）：把门禁清单的权限收回来
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
chown -R bookuser:bookuser ~/.ssh
```

### 7.8.2 Connection refused

= 对方 IP 可达，但目标端口没人监听或明确拒绝。三查：

1. 服务在不在跑：`systemctl status ssh`；
2. 端口改没改：服务器上 `ss -tlnp | grep ssh` 看实际监听端口——改过端口后还用旧端口连，必被拒；
3. 防火墙放没放：`ufw status`（卷 1 第 16 章）；云厂商安全组是另一层，两层都要查。

顺带区分 `Connection timed out`：refused 是「门后有人，但不开门」（端口明确拒绝）；timed out 是「石沉大海」（包被防火墙默默丢弃）——前者先查端口与服务，后者先查防火墙与路由。

三查合起来的现场动作：

```bash
systemctl status ssh --no-pager        # 服务活着吗
ss -tlnp | grep sshd                   # 监听在 22 还是 22022
ufw status verbose                     # 防火墙放行了吗
```

三条都正常还不通，再查云厂商安全组——它是 ufw 之外的第二道门（第 16 章讲过「两层门」的分工：实例内的 ufw 管一层，云平台的安全组再管一层，两层都要放行才算通）。

### 7.8.3 REMOTE HOST IDENTIFICATION HAS CHANGED

服务器重装系统 / 换机器后，host key 变了，known_hosts 里记录的旧指纹对不上，SSH 拒绝连接——这是卷 1 第 3 章「指纹即身份」在保护你：

```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
...
Host key verification failed.
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

正确处理两步走：

1. **先核实**：这个 IP 是不是真的重装/换机器了？有没有可能是 DNS 指向变了（本卷第 3 章）、或者正被中间人劫持？核实无误才进入下一步——那行 WARNING 可能是唯一线索；
2. **移除旧指纹**：`ssh-keygen -R 203.0.113.10`（把旧记录从 known_hosts 移除），重连时按卷 1 第 3 章的流程核对并确认新指纹。

**绝对不要**为了图省事清空整个 known_hosts，更不要在指纹警告时无脑 yes。对照卷 1 第 3 章实测的首次确认问话（「The authenticity of host ... can't be established」），一个问的是「第一次见」，一个问的是「他换脸了」——前者核对渠道即可接受，后者必须先查清「为什么变了」。

顺带把「指纹什么时候会合理地变」记全：重装系统、更换服务器、管理员手动重新生成 host key（`ssh-keygen -A`）、云厂商迁移宿主机。除了这些场景之外的指纹突变，都值得当安全事件对待——先停手，再动手。

| 报错 | 一句话本质 | 第一反应 |
| --- | --- | --- |
| Permission denied (publickey) | 钥匙没被认可 | 权限 → 密钥 → 用户三查；ssh -v 找断点 |
| Connection refused | 端口没人听 | 服务 → 端口 → 防火墙三查 |
| HOST IDENTIFICATION HAS CHANGED | 对方指纹变了 | 先核实，再 ssh-keygen -R，绝不无脑 yes |

> **SRE 贴士**：把 ssh -v 当成 SSH 的「慢镜头」：正常登录一秒完成的事，-v 会拆成几十行 debug 逐帧回放。练熟它，SSH 类问题基本不再需要搜索引擎——这也是排障工具箱（本卷第 2 章）「verbose 优先」思想的又一次应用。

<br />

## 本章小结

- 密钥体系：ed25519 优先，`ssh-keygen -t ed25519 -C "注释"`；私钥 = 身份证原件（600、不外传、配 passphrase），公钥 = 名片（随便贴上服务器的 authorized_keys）。
- 部署公钥：`ssh-copy-id -i` 一条命令；或 `cat >>` 手动追加（mkdir -p ~/.ssh、700/600 权限一步到位，用 >> 别用 >）。
- 验收靠日志：`journalctl -u ssh` 找 `Accepted publickey`（卷 1 第 13 章实测样式）；加固成功的标志是不再出现 `Accepted password`。
- 权限铁律：~/.ssh 700、私钥 600、authorized_keys 600——SSH 对宽松权限直接拒登。
- ssh-agent + ssh-add：口令只输一次，与 passphrase 组成「防拷走 + 不烦人」的黄金组合。
- ~/.ssh/config：Host / HostName / User / Port / IdentityFile / ProxyJump 六件套，多机管理一劳永逸；scp 与 rsync 同样认这份通讯录。
- 端口转发三兄弟：-L 把内网服务拉到本地（安全访问管理页）；-R 把内网服务递出去（临时演示，用完即断）；-D 万能 SOCKS 代理（临时安全上网）。
- 跳板机：ProxyJump vps 一行直达内网；跳板上不放内网私钥，被攻破也不丢钥匙。
- 加固清单：PasswordAuthentication no、PermitRootLogin no、MaxAuthTries 4、（可选）改端口减噪、fail2ban 联动（卷 1 第 16 章）。
- 三大报错：Permission denied 三查（权限/密钥/用户）、Connection refused 三查（服务/端口/防火墙）、指纹变更先核实再 `ssh-keygen -R`。

## 动手练习

1. （动手）在你自己的电脑上生成一对带注释与 passphrase 的 ed25519 密钥，用 ssh-copy-id 把公钥部署到你的云电脑（或任一测试机）；随后在服务器上用 `journalctl -u ssh` 找到 `Accepted publickey` 那一行，把「命令输出 + 日志行」一起截图存档——这是你第一次亲手打通密钥登录的证据。
2. （概念）对照 7.4 的三张图，分别用一句话向不懂技术的同事解释 -L、-R、-D 各自解决什么问题，并各举一个本章场景之外的使用例子（提示：想想「远程调试」「临时展示」「内网浏览」之外还有什么）。
3. （思考）你要接手一台仍在用「root + 密码登录」的生产 VPS。请按 7.7 的加固清单写出一份**不锁死自己**的变更顺序：每一步先做什么、用什么命令验证、出问题怎么回滚；并回答——为什么「改完立即退出当前会话重连测试」是危险的？
