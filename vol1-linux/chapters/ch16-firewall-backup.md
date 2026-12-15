---
title: "第 16 章 防火墙与数据备份"
sidebarTitle: "第 16 章 防火墙与备份"
---

# 第 16 章 防火墙与数据备份

> 前面几章我们把系统内部——用户、权限、进程、包、磁盘、网络——都捋了一遍。但一台服务器终究要暴露在网络里，暴露就意味着被攻击的风险；与此同时，磁盘会坏、人会手误、服务会被删。这一章讲两件防护性的工作：**防火墙**挡在门外，阻挡不必要的流量；**备份**挡在门内，确保坏了之后还能把数据捡回来。这两项都是 SRE 的“安全网”，没有它们，系统跑得再快，一次事故就可能清零。本章所有命令都可以在你的 InstaBox 云电脑上亲手敲一遍，敲过才算学会。

> **本章目标**
> - 能解释防火墙的“默认拒绝、最小暴露面”原则，并用 ufw 在云电脑上配置一套可用的规则集。
> - 能说明 nftables / iptables 三代关系，并读懂 `nft list ruleset` 的输出。
> - 能用 fail2ban 为 sshd 配置防暴力破解 jail，并查看封禁状态。
> - 能说清 3-2-1 备份原则，并用 tar + rsync 写一套可验证的备份脚本，做一次真恢复演练。
> - 能区分 instabox 快照与文件备份，知道两者各自适合的场景。

## 16.1 防火墙为什么存在：默认拒绝与最小暴露面

这一节解决一个问题：为什么服务器不能“端口全开、谁都能连”，以及“默认拒绝”为什么是安全配置的第一原则。

防火墙（Firewall，术语表里的定义是“控制网络流量进出的安全系统”）的核心理念只有一句话：**默认拒绝一切，只放行明确允许的。**

把云电脑想象成一栋办公楼，防火墙就是门卫：没有门卫时，任何人可以走进任何房间；有了门卫，只有登记在册、且目的明确的人才能进对应的房间。SRE 在运维时常说“暴露面（Attack Surface）”——一台机器开放的端口越多、允许的来源 IP 范围越宽，暴露面越大，被攻击的概率就越高。最小暴露面原则就是：只开业务必须的端口，只允许必须的来源，其余全部丢弃。

> **SRE 贴士**：防火墙不是“装上就万事大吉”。规则写错，自己会被关在门外；规则太宽，攻击者有机可乘。改防火墙规则时，永远保留一条已知可用的出口（比如你当前的 SSH 会话），不要在还没验证新规则前删掉旧规则。

### 16.1.1 三代防火墙：netfilter / iptables / nftables

先解释两个后面反复出现的词：

- **包过滤（packet filtering）**：防火墙的本职工作。网络传输的基本单位是“包（packet）”——数据被切成的一个个小块，每块都带着源地址、目的地址、端口等信息。包过滤就是逐个检查这些块，决定“放行”还是“丢弃”。
- **规则（rule）**：一条条“如果……就……”的判断语句，比如“目的端口是 22 的包，放行”。

Linux 内核（kernel，操作系统的核心，第 9 章见过的那个“大管家”）里真正做包过滤的是 **netfilter**——它是内核提供的一套框架，本身没有命令行界面，用户要通过前端工具来写规则。历史上经历了三代：

| 代际 | 工具 | 特点 | 现状 |
| --- | --- | --- | --- |
| 第一代 | ipchains | 早期 Linux 无状态防火墙 | 已淘汰 |
| 第二代 | iptables | 有状态过滤，链/表/规则概念，广泛使用 | 仍在维护，新发行版逐步退出 |
| 第三代 | nftables | 取代 iptables，语法更统一，性能更好 | Debian 13 默认前端 |

表里“无状态/有状态”值得一提：**无状态**防火墙每个包单独判断，认不出“这个包是不是我主动请求的回包”；**有状态**防火墙记住每条连接（第 12 章讲过的 TCP 连接），你主动发出的请求，回包自动放行——这是现代防火墙的基本能力。

Debian 13 默认安装的是 **nftables**。`iptables` 命令在 nftables 兼容层下仍可用，但底层已走 nftables。本书不深入 iptables 古老语法，重点讲 ufw（简单易用）和 nft 基础（看懂规则）。

> **SRE 贴士**：生产服务器上不要同时用 ufw 和 iptables/nft 手写规则，两套工具互相覆盖会导致规则冲突、排障困难。选一种、统一用。

### 16.1.2 ufw：最简单的防火墙前端

这一节解决一个问题：不想背 nftables 语法，怎么用几条好记的命令把防火墙配起来。

ufw（Uncomplicated Firewall，“不复杂的防火墙”）是 Ubuntu / Debian 上最常用的防火墙管理工具，它把复杂的 nftables 规则封装成几条好记的命令。现在就可以在你的云电脑上跟着敲——下面的演示顺序就是安全顺序，照着敲不会把自己锁在门外。

**第一步：安装**：

```bash
apt install -y ufw
```

**第二步：查看当前状态**——这条命令干什么：问一句“防火墙现在开着吗”：

```bash
ufw status
```

```text
Status: inactive
```

inactive（未激活）表示防火墙尚未启用，所有端口都是敞开的。对云电脑来说，平台层已有安全组兜底，但实例内仍建议配置——多一道门卫，多一分安全。

**第三步：设定基础策略——默认拒绝入站，默认允许出站**：

```bash
ufw default deny incoming
ufw default allow outgoing
```

这两行的意思：incoming（入站，别人来连你）一律拒绝，除非后面明确放行；outgoing（出站，你主动连别人，比如 apt 下载软件包）一律允许。方向别搞反：出站全禁，连 `apt update` 都跑不了。

**第四步：放行 SSH（22/tcp）**——在默认拒绝生效之前，先给自己留门：

```bash
ufw allow OpenSSH
```

`OpenSSH` 是 ufw 自带的应用配置档（定义在 /etc/ufw/applications.d/ 里），等价于放行 22/tcp。用名字的好处是好记，不容易把端口号敲错。

**第五步：放行 HTTP（80/tcp）**——为第 17 章要部署的 Web 服务提前开门：

```bash
ufw allow 80/tcp
```

**第六步（进阶）：只允许特定网段访问**（例如只允许 10.0.0.0/8 内网访问数据库端口 3306）：

```bash
ufw allow from 10.0.0.0/8 to any port 3306
```

读法：从 10.0.0.0/8 这个网段来的、访问本机任意地址 3306 端口的包，放行；其他来源访问 3306，走默认拒绝。数据库这类敏感服务就该这样只对内网开门。

**第七步（进阶）：限制 SSH 连接频率**（防暴力破解——同一 IP 每 30 秒最多 6 次新连接，超出直接丢弃）：

```bash
ufw limit OpenSSH
```

**第八步：启用防火墙**：

```bash
ufw enable
```

启用时会提示“命令可能中断现有 SSH 连接”，输入 `y` 确认。别慌——你已经先放行了 22/tcp，现有连接不会断。启用后查看完整状态：

```bash
ufw status verbose
```

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere                  
80/tcp                     ALLOW IN    Anywhere                  
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)             
80/tcp (v6)                ALLOW IN    Anywhere (v6)             
```

这份真实输出值得逐行读：

- `Status: active`：防火墙已启用。
- `Logging: on (low)`：日志级别为低，被拒的包会记录在案（排障时能查到“谁被拒了”）。
- `Default: deny (incoming), allow (outgoing), deny (routed)`：三条默认策略。前两条是我们刚设的；第三条 routed（转发）指“帮别的机器转发流量”的场景，本机不做路由器，保持默认拒绝即可。
- `New profiles: skip`：以后安装新软件自带的应用配置档时，不自动放行，仍需手动 `ufw allow`——这正是“默认拒绝”的延续。
- 规则列表里，`22/tcp (OpenSSH)` 表示 22 端口、来自 OpenSSH 应用配置档（所以用名字或端口号放行，显示出来都长这样）；带 `(v6)` 的两行是同一批规则的 IPv6 版本（第 12 章说过，IPv6 是地址更多的下一代 IP 协议）；`ALLOW IN` 即“允许入站”，来源 `Anywhere`（任何 IP）。

![ufw status verbose 查看防火墙规则](/vol1-linux/assets/ch16/01-ch16-ufw-status.png)

*图 16-1　`ufw status verbose` 真实输出：默认拒绝入站，只放行 22 与 80，一条条规则清清楚楚*

对照着数：入站只有 22 和 80 两扇门（IPv4/IPv6 各一份，共 4 行），出站全开。这张“准入名单”就是这台云电脑对外的全部暴露面。

**删除一条规则**：

```bash
ufw delete allow 80/tcp
```

**禁用防火墙**（恢复全部开放——仅排查问题时临时用，用完记得再 enable）：

```bash
ufw disable
```

小技巧：规则多了以后，`ufw status numbered` 会给每条规则显示编号，用 `ufw delete 编号` 删除更不容易删错。

> **SRE 贴士**：`allow OpenSSH` 和 `allow 22/tcp` 效果相同，verbose 输出里都显示为 `22/tcp (OpenSSH)`。团队协作时统一用一种写法，规则列表才不会出现“看着像两条、实际是一条”的重复项。

### 16.1.3 nft 基础：读懂底层规则

这一节解决一个问题：ufw 帮你把规则写进了内核，但内核里真正生效的是什么？学会看底层，排障时才不会被前端工具“骗”。

虽然日常用 ufw，但懂一点 nftables 能帮你读懂系统里到底生效了什么规则。

**列出当前所有规则集**：

```bash
nft list ruleset
```

输出节选（教学示例；真机上 ufw 生成的表更多、更长，但结构类似）：

```text
table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        iifname "lo" accept
        ct state established,related accept
        ip protocol icmp accept
        udp dport 53 accept
        tcp dport 22 accept
        tcp dport 80 accept
    }
    chain forward {
        type filter hook forward priority 0; policy drop;
    }
    chain output {
        type filter hook output priority 0; policy accept;
    }
}
```

三个名词先解释：**table（表）**是规则的容器；**chain（链）**是表里一组按顺序执行的规则；**hook（钩子）**标记这条链挂在网络流程的哪个关口——input 是“进本机的包”，output 是“从本机出去的包”，forward 是“路过本机去别处的包”。

逐段解读：

- `table inet filter`：一张过滤表，inet 表示同时处理 IPv4 和 IPv6。
- `chain input`：入站链，所有发给本机的包都经过这里。
- `policy drop`：默认策略是丢弃，不匹配任何规则的包直接扔掉——和 ufw 的 `deny (incoming)` 一个意思。
- `iifname "lo" accept`：回环接口（lo，本机自己跟自己说话用的虚拟网卡）上的包放行。
- `ct state established,related accept`：已经建立的连接和关联的包放行，这是有状态防火墙的关键——你主动发出的请求，回包会被自动放行（ct 即 conntrack，连接跟踪）。
- `tcp dport 22 accept`：目的端口 22（SSH）的包放行。
- `tcp dport 80 accept`：目的端口 80（HTTP）的包放行。

对照 16.1.2 的 ufw 输出，你会发现一一对应：`policy drop` 对应 `deny (incoming)`，两条 `tcp dport 22/80 accept` 对应两条 ALLOW IN。**前端工具换着用，内核里只有一份规则**。

> **警告**：**不要在只有 SSH 连接的机器上执行 `ufw default deny incoming` 而不先放行 22/tcp。** 规则生效后，你的 SSH 会话会立即断开，且无法重新连接，除非你有平台层的控制台（如 instabox 的网页 Computer 标签）能进机器修正。正确顺序是：先 `ufw allow OpenSSH`，再 `ufw default deny incoming`，最后 `ufw enable`。

> **SRE 贴士**：InstaBox 云电脑的 `instabox ssh` 走平台隧道，不是直接暴露的 22 端口。这意味着你在云电脑内部配 ufw 拦 SSH 端口，不会影响 `instabox ssh book` 的连接；但如果你在云电脑上装了 nginx 并监听 80 端口，想让外网读者访问，需要两步：(1) ufw 放行对应端口；(2) `instabox port publish` 把端口发布成公网 HTTPS 链接——注意平台只允许发布 1024～65535 的端口，80 这类特权端口发布不了，实践里是让 nginx 再监听一个 8081 这样的高位端口来发布（第 17 章实战就是这个做法）。缺一不可。

## 16.2 fail2ban：防暴力破解的第二道防线

这一节解决一个问题：防火墙按端口放行，可放行的端口（比如 22）上如果有人拿着密码字典一秒十次地试密码，怎么办？

防火墙按端口放行，但放行的端口上仍可能有人暴力尝试密码——这种“拿字典一个一个试密码”的攻击叫暴力破解（brute force）。fail2ban（Fail2Ban，名字直译“两次失败就封”）读取日志，发现某 IP 频繁失败登录，就自动把该 IP 加入防火墙黑名单封禁一段时间。它和防火墙是分工关系：防火墙管“哪些门开着”，fail2ban 管“在开着的门前盯着谁行为不轨”。

先认识一个词：**jail（监狱）**。fail2ban 把“监控某个服务 + 失败 N 次就封 IP”的整套配置叫做一个 jail，比如监控 SSH 的就叫 sshd jail。

**安装**：

```bash
apt install -y fail2ban
```

fail2ban 安装后自带默认配置 `/etc/fail2ban/jail.conf`，**不要直接改这个文件**（升级会被覆盖），正确做法是复制一份 `jail.local` 并只改你需要的部分：

```bash
cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

这是配置管理的通用套路：发行版给的默认文件保持原样，你的修改放进 `.local` 文件——升级只覆盖前者，你的定制安然无恙。

编辑 `jail.local`，找到 `[sshd]` 段，确保如下内容：

```ini
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
backend = %(sshd_backend)s
bantime = 1h
findtime = 10m
maxretry = 5
```

逐项解释：

- `enabled = true`：启用该 jail。
- `port = ssh`：监控 SSH 端口（`ssh` 是 22 端口在 /etc/services 里的名字，写 22 也一样）。
- `logpath`：日志来源路径模板。Debian 13 默认不装 rsyslog（第 15 章说过，传统文本日志已被 systemd journal 取代），/var/log/auth.log 通常不存在——所以真正的日志来源由下一行决定。
- `backend = %(sshd_backend)s`：日志后端。Debian 13 上这个变量默认取 systemd，即 fail2ban 直接读 systemd 的日志库 journal（journalctl 看到的内容），而不是文本文件。
- `bantime = 1h`：违规后封禁该 IP 1 小时。
- `findtime = 10m`：统计窗口——在 10 分钟内。
- `maxretry = 5`：失败达到 5 次，触发封禁。三行连读：**10 分钟内失败 5 次，封 1 小时**。

**重启 fail2ban 使配置生效**：

```bash
systemctl restart fail2ban
```

**先看总览——现在有几个 jail 在运行**：

```bash
fail2ban-client status
```

```text
Status
|- Number of jail:	1
`- Jail list:	sshd
```

1 个 jail，就是 sshd。（装完 fail2ban 默认只启用了 sshd 这一个 jail，其他服务如 nginx 的 jail 要在 jail.local 里逐个 `enabled = true`。）

**再看 sshd jail 的详细状态**：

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

逐段读这份真实输出：

- 上半部分是 **Filter（过滤器）**：负责从日志里“找坏人”。`Currently failed: 0` 和 `Total failed: 0` 表示当前统计窗口内、以及历史累计的失败次数都是 0——还没人来砸门。
- `Journal matches: _SYSTEMD_UNIT=ssh.service + _COMM=sshd`：这行是 Debian 13 的特色，也是“fail2ban 到底在读什么日志”的直接证据。它不是在读某个文件，而是给 systemd 日志库（journal）下了一个过滤条件：“只看由 ssh.service 这个服务单元产生、进程名为 sshd 的日志”——等价于你手动执行 `journalctl -u ssh`（第 15 章练过）。老教材里这里通常是一行 `File list: /var/log/auth.log`，那是 rsyslog 时代的写法；Debian 12 起默认没有这个文件，fail2ban（真机版本 1.1.0）也就改从 journal 取日志了。
- 下半部分是 **Actions（动作）**：负责“关人”。`Banned IP list:` 后面是空的，说明当前没有任何 IP 被封。

![fail2ban-client status sshd 查看 sshd 监狱](/vol1-linux/assets/ch16/02-ch16-fail2ban.png)

*图 16-2　`fail2ban-client status sshd` 真实输出：失败计数与封禁列表当前都是 0，说明还没有人触发封禁*

想亲眼看一次封禁长什么样？可以手动把一个测试 IP 塞进监狱（看完记得放出来）：

```bash
fail2ban-client set sshd banip 192.0.2.1     # 手动封禁一个测试 IP
fail2ban-client status sshd                   # 再看：Banned IP list 里就有它了
fail2ban-client set sshd unbanip 192.0.2.1    # 手动解封
```

（192.0.2.1 是专门留给文档示例的保留 IP，封它不影响任何人。）

> **SRE 贴士**：fail2ban 封禁是通过修改防火墙规则实现的（通常往 nftables/iptables 插入一条 DROP 规则）。如果你同时手动管理 ufw/nft 规则，fail2ban 插入的封禁规则可能和你的手动规则冲突。小规模环境下让 fail2ban 自行处理即可；大规模环境建议统一用配置管理工具下发防火墙策略。

## 16.3 备份：3-2-1 原则与 tar / rsync

这一节解决一个问题：防火墙挡得住陌生人，挡不住磁盘损坏、手误删库和勒索软件——数据坏了，怎么找回来？

防火墙挡在门外，备份挡在门内。无论防火墙多严，硬件故障、误操作、勒索软件都可能导致数据丢失。备份是最后一道防线，也是 SRE 的“后悔药”。

### 16.3.1 3-2-1 备份原则

**3-2-1 原则**是备份领域的经典经验法则，三个数字连读：

- **3** 份副本：1 份生产数据 + 2 份备份。
- **2** 种不同介质：比如一份在本地磁盘，一份在云存储或另一台机器。
- **1** 份异地副本：至少一份备份放在不同物理位置，防止机房火灾、水灾等场域级灾难。

类比记忆：工资卡里的钱（生产数据）、家里柜子里的现金（本地备份）、老家父母那儿的存折（异地备份）——三样同时在，才睡得着觉。

对个人开发者和小团队，做到“本地副本 + 云电脑快照 + 异地归档”已足够应对大部分事故。本节后面的 tar 和 rsync，就是“做副本”的两把常用工具。

### 16.3.2 tar：打包与压缩

这一节解决一个问题：把一堆文件变成“一个文件”才方便拷走、上传、存档——怎么打、怎么验、怎么拆？

tar（Tape ARchive，“磁带归档”，名字源于它诞生时备份介质还是磁带）是 Linux 最常用的打包工具。两个词先分清：**打包（归档，Archive）**是把多个文件合并成一个文件；**压缩**是把文件变小。tar 本身只负责前者，压缩由 `-z`（gzip）、`-J`（xz）、`--zstd` 等选项完成——所以 `.tar.gz` 的准确读法是“先打包、再压缩”。

常用选项：

| 选项 | 含义 |
| --- | --- |
| `-c` | create，创建新归档 |
| `-x` | extract，解包 |
| `-t` | list，列出归档内容不解包 |
| `-z` | 用 gzip 压缩/解压（后缀通常 `.tar.gz` 或 `.tgz`） |
| `-J` | 用 xz 压缩/解压（后缀 `.tar.xz`，压缩率更高但慢） |
| `--zstd` | 用 zstd 压缩（速度快，现代系统推荐） |
| `-v` | verbose，显示处理的文件 |
| `-f` | file，指定归档文件名（必须紧跟文件名） |
| `-C` | 切换到指定目录后再操作 |
| `--exclude` | 排除指定文件/目录 |

选项顺序有个小讲究：`-f` 后面必须紧跟归档文件名，所以约定俗成把 `-f 文件名` 放在选项串最后（`tar -czf 备份.tar.gz 要打包的目录`）。

**真机演练**：在你的云电脑上敲下面这一串（`&&` 表示前一条成功才执行下一条，第 14 章讲过），一口气完成“进目录 → 打包 → 看大小 → 验货 → 清理”五个动作：

```bash
cd /data/home && tar -czf /tmp/logs-backup.tar.gz logs && ls -lh /tmp/logs-backup.tar.gz && tar -tzf /tmp/logs-backup.tar.gz | head -4 && rm /tmp/logs-backup.tar.gz
```

```text
-rw-r--r-- 1 root root 585 Dec 15 01:33 /tmp/logs-backup.tar.gz
logs/
logs/access.log
```

输出怎么读：

- 第 1 行是 `ls -lh` 的输出：归档文件 /tmp/logs-backup.tar.gz 已生成，**585 字节**——原来的 logs 目录（里面是第 15 章分析过的那份 15 行 nginx 访问日志）经 gzip 压缩后就这么大，`-h` 让大小以人类可读的单位显示。
- 第 2、3 行是 `tar -tzf ... | head -4` 的输出：不解包、“隔袋点货”，列出归档里有什么——一个 `logs/` 目录和里面的 `logs/access.log`。**备份完先 `tar -t` 验货，是雷打不动的习惯**；最后 `rm` 把演示文件删掉，不留垃圾在 /tmp。

**扩展到整个演示目录**：真实备份通常打到 /data（持久盘）并带日期戳，方便区分新旧：

```bash
mkdir -p /data/backup
tar -czvf /data/backup/home-$(date +%F).tar.gz -C /data home
```

`$(date +%F)` 会展开成当天日期（如 2026-12-15），文件名形如 home-2026-12-15.tar.gz。`-C /data` 的意思是“先切换到 /data 再打包 home”，这样归档内部的路径以 `home/` 开头而不是 `/data/home/`——恢复时用 `-C 指定目录` 就能解到任意位置，不会被写死的绝对路径绑架。输出形如：

```text
home/
home/logs/
home/logs/access.log
```

顺带认识一个你迟早会遇到的提示：如果打包时写的是绝对路径（比如 `tar -czf x.tar.gz /data/home`），tar 会打印 `tar: Removing leading '/' from member names`。这不是报错，是 tar 好心提醒：它已把开头的 `/` 去掉，归档里存的是 `data/home/...` 这样的相对路径，免得你解包时一不小心覆盖系统原位置。用 `-C 目录 相对路径` 的写法从一开始就不会有这行提示。

**列出归档内容（不解包）**：

```bash
tar -tzf /data/backup/home-2026-12-15.tar.gz | head -20
```

**解包到指定目录**（先解到测试目录验货，别直接盖回原位置）：

```bash
mkdir -p /tmp/restore-test
tar -xzvf /data/backup/home-2026-12-15.tar.gz -C /tmp/restore-test
```

`-x` 与 `-c` 是一对反操作；`-C` 在解包时表示“解到这个目录里”。

### 16.3.3 rsync：增量同步与远程备份

这一节解决一个问题：tar 每次都是全量打包，数据一多，天天打全量包既慢又费空间——能不能只传“变了的”部分？

tar 每次都是全量打包，适合做定期快照；rsync（remote sync，远程同步）适合做增量同步——**增量（Incremental）**指只传输上次之后变化的部分。rsync 靠对比文件的大小和修改时间判断“哪个文件变了”，变了才传，没变的跳过，速度快、带宽省。

常用选项：

| 选项 | 含义 |
| --- | --- |
| `-a` | archive，归档模式（保留权限、时间戳、符号链接等，等价于 `-rlptgoD`） |
| `-v` | verbose，显示传输文件 |
| `-z` | 压缩传输 |
| `--progress` | 显示进度 |
| `-n` | dry-run，只演示不执行（改动前先看一遍） |
| `--delete` | 删除目标中源已不存在的文件（保持目标与源一致） |
| `--exclude` | 排除指定模式 |

**本地增量备份（演练用）**：

```bash
rsync -av --delete /data/home/ /data/backup/home-sync/
```

首次运行会拷贝全部文件，第二次只拷贝变化的——第二次的输出会短得多，列表里只有动过的文件，这就是“增量”的直观体现。

这里有个新手必踩的坑，值得单独说清：**源路径末尾的斜杠有特殊含义**。`/data/home/`（带斜杠）表示“把 home **里面的内容**同步到目标下”；`/data/home`（不带斜杠）表示“把 home **这个目录本身**同步到目标下”——后者会在目标里多套一层 `home-sync/home/`。两种都说得通，但混着用最容易翻车，建议统一带斜杠。

**模拟远程备份**（云电脑内部两个目录间，真实场景可替换为远程主机）：

```bash
rsync -avz --progress -n /data/home/ bookuser@127.0.0.1:/data/home/backup/
```

`-n` 参数让 rsync 只展示“会传输什么”，不实际传输。确认无误后去掉 `-n` 执行真传输。

> **警告**：`rsync --delete` 会删除目标目录中源已不存在的文件。如果源路径写错（比如把 `/data/home/` 写成 `/data/home` 少了斜杠，或者把源和目标搞反），可能误删除重要数据。执行前务必先用 `-n` 干跑一遍，核对输出文件列表再去掉 `-n`。

## 16.4 instabox 快照 vs 文件备份

这一节解决一个问题：云平台按钮一点就能“整机快照”，还需要 tar/rsync 吗？

InstaBox 云电脑提供“快照（snapshot）”功能，很多新手会把快照当备份。快照是“整机磁盘在某一时刻的完整镜像”，而文件备份是“挑出来的文件副本”。两者有本质区别：

| 比较项 | instabox 快照 | 文件备份（tar/rsync） |
| --- | --- | --- |
| 粒度 | 整机（系统盘 + /data 持久盘） | 文件/目录级别 |
| 恢复速度 | 快，秒级回到快照时的完整现场 | 较慢，需重新解包/同步文件 |
| 存储开销 | 大，每个快照占完整磁盘镜像空间 | 小，可增量、可压缩 |
| 跨机恢复 | 只能在 instabox 平台恢复 | 可拷贝到任意机器恢复 |
| 操作影响 | 保存前需停机，只存环境不存运行中进程内存 | 可在线进行，不影响运行 |
| 适合场景 | 系统级重大变更前（如升级内核、安装复杂软件栈） | 日常数据、代码、配置文件 |

**创建快照**：

```bash
instabox snapshot save book --name base
```

**从快照创建新机**：

```bash
instabox create --name job2 --snapshot base
```

快照的 5 个名额和 200 GB 总量上限意味着：不要每天都快照，适合在重大操作前做一次基准快照（base），日常数据靠 tar/rsync 备份。

> **SRE 贴士**：快照不是备份，备份也不是快照。快照适合“系统出问题时整机回滚”，备份适合“单个文件误删后找回”。生产环境两者都要有，且**必须定期做恢复演练**——没验证过的恢复等于没备份。

## 16.5 restic / borg 概念科普（加密去重备份）

这一节解决一个问题：tar 全量包存多了占空间、rsync 同步目录不加密——想要“专业级”的备份怎么办？

如果你需要更专业的备份方案，restic 和 borg 是两款现代备份工具，核心特性是：

- **加密**：备份内容加密后再上传，存储提供商无法读取。
- **去重（Deduplication）**：相同的数据块只存一份，多次备份只存增量变化部分，节省空间。
- **多目标**：可备份到本地目录、SFTP、S3、REST 服务器等。

安装 restic（Debian 13 软件源可用）：

```bash
apt install -y restic
```

restic 的世界里有三个词：**仓库（repository）**是存放备份的地方；每次 `restic backup` 会在仓库里生成一份**快照（snapshot）**，记录“这次备份了什么”；**去重**让 100 次备份里重复的文件块只占一份空间。

初始化一个本地备份仓库：

```bash
restic init --repo /data/backup/restic-repo
```

备份 /data/home：

```bash
restic backup /data/home --repo /data/backup/restic-repo
```

列出快照：

```bash
restic snapshots --repo /data/backup/restic-repo
```

这两款工具配合 cron 即可形成一套自动化、加密、去重的备份系统。本书不展开细节，知道有这类工具、会找文档即可。

## 16.6 备份脚本：自动化执行与验证

这一节解决一个问题：备份命令会敲了，但“人肉备份”忘性大——怎么让脚本替你天天备份、自动清旧，还能证明备份真的可用？

复用第 14 章《Shell 脚本入门》的脚本知识，写一个每日运行的备份脚本，把 /data/home 打包到 /data/backup，并保留最近 7 天。

```bash
cat > /data/home/backup.sh << 'EOF'
#!/bin/bash
set -euo pipefail

BACKUP_DIR="/data/backup"
SOURCE_DIR="/data/home"
DATE=$(date +%F)
ARCHIVE="${BACKUP_DIR}/home-${DATE}.tar.gz"

mkdir -p "${BACKUP_DIR}"

# 打包（排除已有的备份文件，避免递归包含）
tar -czvf "${ARCHIVE}" -C /data home --exclude='home/backup'

# 保留最近 7 天，旧文件删除
find "${BACKUP_DIR}" -name "home-*.tar.gz" -mtime +7 -delete

echo "Backup completed: ${ARCHIVE}"
EOF

chmod +x /data/home/backup.sh
```

脚本里两个新面孔：`set -euo pipefail` 让任何一步出错就立刻停止（第 14 章讲过，防止“错上加错”）；`find ... -mtime +7 -delete` 找出修改时间超过 7 天的归档并删除，实现“自动清旧”。

手动运行一次验证：

```bash
/data/home/backup.sh
```

```text
home/
home/logs/
home/logs/access.log
home/backup.sh
Backup completed: /data/backup/home-2026-12-15.tar.gz
```

**做一次真恢复演练**：把归档解包到临时目录，核对关键文件是否完整：

```bash
mkdir -p /tmp/restore-test
tar -xzvf /data/backup/home-2026-12-15.tar.gz -C /tmp/restore-test
ls -l /tmp/restore-test/home/logs/access.log
```

如果 access.log 能正常列出（再用 `wc -l` 数一下行数更好），说明备份可用。**恢复演练要定期做**——备份脚本天天跑，不代表归档真的能解出来。

> **警告**：备份脚本里的 `set -euo pipefail` 和 `find ... -delete` 组合比较强力。`find -mtime +7 -delete` 会无条件删除 7 天前的归档，如果脚本路径或变量写错，可能误删非备份目录。测试阶段先把 `-delete` 改成 `-ls` 看一眼会删哪些文件，确认无误再恢复 `-delete`。

## 16.7 定时备份与 cron（预告）

这一节解决一个问题：备份脚本手动跑总会忘——谁在凌晨 3 点替你按回车？

第 15 章《定时任务与系统日志》已经详细讲过 cron，真机 root 的 crontab 里也已经有了一条凌晨 3 点的备份演示任务。这里只给一个 crontab 示例，每天凌晨 3 点运行备份脚本：

```bash
crontab -e
```

写入：

```cron
0 3 * * * /data/home/backup.sh >> /data/home/logs/backup.log 2>&1
```

五个时间位从左到右是“分 时 日 月 周”，`0 3 * * *` 即每天 03:00；`>> 日志 2>&1` 把标准输出和报错都追加进日志文件。

> **SRE 贴士**：cron 任务的输出默认会尝试发邮件给本地用户，而大多数服务器没有配置邮件系统，导致输出丢失。生产环境的 cron 任务必须把 stdout/stderr 重定向到日志文件（如上例的 `>> ... 2>&1`），否则排障时一片空白。

## 本章小结

| 知识点 | 关键命令/概念 |
| --- | --- |
| 默认拒绝策略 | `ufw default deny incoming` |
| 放行 SSH / HTTP | `ufw allow OpenSSH` / `ufw allow 80/tcp` |
| 查看底层规则 | `nft list ruleset` |
| 防暴力破解 | fail2ban + `jail.local` `[sshd]` |
| fail2ban 日志来源 | Debian 13 走 systemd journal（输出里的 `Journal matches` 行） |
| 3-2-1 备份原则 | 3 份副本、2 种介质、1 份异地 |
| 打包归档 | `tar -czvf 文件.tar.gz -C 目录 源` |
| 备份后验货 | `tar -tzf 归档` 列内容不解包 |
| 增量同步 | `rsync -av --delete 源/ 目标/` |
| 快照 vs 备份 | instabox snapshot 是整机；tar/rsync 是文件级 |
| 加密去重备份 | restic / borg |
| 恢复验证 | `tar -xzvf 归档 -C 测试目录`，核对关键文件 |

## 动手练习

1. 在云电脑上安装 ufw，配置“默认拒绝入站、默认允许出站”，放行 SSH（22/tcp）和 HTTP（80/tcp），启用防火墙并用 `ufw status verbose` 确认生效。
2. 用 `nft list ruleset` 查看 ufw 生成的底层规则，找出 `policy drop` 和 `tcp dport 22 accept` 两行。
3. 安装 fail2ban，复制 `jail.conf` 为 `jail.local`，开启 `[sshd]`，设置 `bantime = 1h`、`maxretry = 5`，重启后用 `fail2ban-client status sshd` 查看——注意输出里应出现 `Journal matches` 行。
4. 用 tar 把 /data/home 打包为带日期的 `.tar.gz` 归档，保存到 /data/backup，再用 `tar -tzf` 列出前 20 个文件。
5. 写一个备份脚本 `/data/home/backup.sh`（含 `set -euo pipefail`、7 天过期清理），手动运行一次，然后做一次真恢复演练：解包到 `/tmp/restore-test` 并核对 `logs/access.log` 存在。

> **参考答案**：
> 1. `apt install -y ufw && ufw default deny incoming && ufw default allow outgoing && ufw allow OpenSSH && ufw allow 80/tcp && ufw enable`，然后 `ufw status verbose` 应显示 `Status: active` 且 `Default: deny (incoming), allow (outgoing), deny (routed)`。
> 2. `nft list ruleset` 输出中应有 `table inet filter`、`chain input`、`policy drop;` 以及 `tcp dport 22 accept`。
> 3. `cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`，改 `[sshd]` 段，`systemctl restart fail2ban`，`fail2ban-client status sshd` 显示 Jail: sshd。
> 4. `tar -czvf /data/backup/home-$(date +%F).tar.gz -C /data home`，`tar -tzf /data/backup/home-*.tar.gz \| head -20` 列出 home/ 开头的文件。
> 5. 脚本如 16.6 节所示；运行后 `mkdir -p /tmp/restore-test && tar -xzvf /data/backup/home-*.tar.gz -C /tmp/restore-test && ls /tmp/restore-test/home/logs/access.log` 应能看到文件。
