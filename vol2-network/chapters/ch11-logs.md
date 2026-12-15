---
title: "第 11 章 日志管理进阶：从单机到集中"
sidebarTitle: "第 11 章 日志管理"
---

# 第 11 章 日志管理进阶：从单机到集中

> 卷1 第 15 章你已经会了单机日志的基本功：journalctl 查案、logger 打点、logrotate 轮转。但那只是「一个人管一台机器」的手艺。本章回答日志运维的三个终极问题——日志**存哪**、**存多久**、**怎么集中查**，并把「磁盘被日志悄悄吃满」这类经典事故的防线一次布好。学完这章，你管十台机器也能像管一台一样从容。

> **本章目标**
> - 能读懂 rsyslog 的 facility × priority 规则语法，知道 Debian 13 下规则放在 `/etc/rsyslog.d/`，改规则前会用 `rsyslogd -N1` 校验语法。
> - 能把 journal 从「重启即丢」切到持久化，并用 `--disk-usage` 与 `SystemMaxUse` 管住它的磁盘水位。
> - 能配置客户端到服务端的远程日志（`@@` 走 514/TCP），并用一条 `logger -n` 命令完成端到端验证。
> - 能为日志量失控布置三道闸（应用降级别、轮转上限、监控水位），并讲清 copytruncate 与 reload 两种轮转方式的差别。

---

## 11.1 日志运维三问：存哪、存多久、怎么集中查

**这一节解决什么问题：单机日志学完了，为什么还要一章「进阶」？** 因为生产的日志问题从来不是「怎么看」，而是三个更朴素的问题——**存哪**（落在哪个文件、哪台机器）、**存多久**（什么时候被轮走删掉）、**怎么集中查**（几十台机器的日志去哪一起搜）。卷1 第 15 章解决的是「一台机器上怎么看」，本章解决「一群机器上怎么管」。

先诚实地丈量一下现状。卷1 第 15 章结尾说过：单机日志的尽头是 journal + `/var/log` + logrotate 自给自足；一旦机器多起来，逐台 SSH 翻日志就是石器时代。这在本卷自己身上就会应验：第 9 章讲负载均衡时，一次用户请求会打到任意一台后端——它的 access log 落在哪台机器全看负载均衡的心情。出事想问「10:00 到 10:05 之间 `/api/list` 都发生了什么」，你得登三五台机器各 grep 一遍，再手工把结果按时间拼起来——拼的时候别忘了第 10 章的教训：各机器时间还得先对齐。机器少时这套「人肉联邦查询」勉强能用；机器到几十台，光是「登完所有机器」就要半小时，故障早结束了。

集中化的答案提前预告一句：把所有机器的日志实时汇到一处，一个入口检索全部——卷 5《可观测性》会正式展开 Loki、ELK 这类集中日志平台；本章给你的是它们脚下那层地基：**本机日志规范地落盘、规范地轮转、规范地往中央送**。地基本章打，高楼卷 5 盖。

按三问把本章地图排开：

| 三问 | 本章答案 | 小节 |
| --- | --- | --- |
| 存哪 | rsyslog 规则决定落盘路径；journal 持久化 | 11.2 / 11.3 |
| 怎么集中 | 远程日志：客户端推、服务端收 | 11.4 |
| 存多久 | logrotate 轮转与保留上限；三道闸防打满 | 11.5 / 11.6 |

<br />

## 11.2 rsyslog：系统日志的总收发室

**这一节解决什么问题：一堆程序都在写日志，谁决定「哪条日志进哪个文件」？** 答案是 rsyslog——它值班时，你才能在固定的文件里找到固定的日志。

**rsyslog（Rocket-fast system for log processing，高速日志处理系统）**是经典的 syslog 体系在现代 Linux 上的实现，角色是系统日志的「总收发室」：本机各个程序把日志投到统一入口（`/dev/log` 套接字或 journald），rsyslog 按规则分拣，投进 `/var/log/` 下的各个信箱（文件）；它还能把信再转发给远程的收发室——这就是 11.4 集中日志的机制本体。类比一套公司里的「总收发室」：rsyslog 是一位懂分拣规矩的收发室大爷，facility 是寄件人部门，priority 是加急程度，配置规则就是分拣手册——这些概念下文逐一登场。

```mermaid
flowchart LR
    A["本机程序<br/>sshd / cron / 应用"] -->|"统一入口"| R["rsyslogd<br/>总收发室"]
    B["远端机器<br/>客户端"] -->|"@@ 514/TCP"| R
    R -->|"按规则分拣"| F["本地文件<br/>/var/log/ 下各信箱"]
    R -->|"继续转发"| S["集中日志服务器"]
```

先装上它——卷1 第 15 章说过，Debian 13 默认只带 journald、不带 rsyslog，`apt install rsyslog` 即可（卷1 第 10 章的流程）。装完 `/var/log/` 下会多出 syslog、auth.log 这些传统信箱，用老办法验收：

```bash
systemctl is-active rsyslog && ls /var/log/
```

真机输出（book 实测；rsyslog 8.2504.0 装入即 active；auth.log 尚未出现——该文件要等第一条认证日志写入时才生成；/var/log 另有本机既有的 nginx/letsencrypt/chrony 等条目）：

```text
active
alternatives.log
apt
btmp
chrony
dpkg.log
fail2ban.log
fontconfig.log
heartbeat.log
journal
kern.log
lastlog
letsencrypt
nginx
private
README
runit
syslog
ufw.log
wtmp
wtmp.db
```

`active` 说明收发室开张；信箱文件立即可见。装完后两套收集者并存不冲突：journald 收它的二进制 journal（`journalctl` 查），rsyslog 收传统文本文件（grep 查）—— Debian 上 rsyslog 默认还会把 journal 里的内容转发成文本落盘，两边账本同步，习惯哪边查哪边。

### 11.2.1 分拣的两个维度：facility × priority

rsyslog 给每条日志打两个标签，规则就是拿这两个标签做匹配（卷1 第 15 章 15.8.2 见过初版，这里收全）：

**facility（类别）——谁写的**，常用值如下：

| facility | 来源 |
| --- | --- |
| auth / authpriv | 认证授权：登录、sudo（authpriv 更私密） |
| kern | 内核 |
| daemon | 各类守护进程 |
| cron | 定时任务 |
| mail | 邮件系统 |
| user | 默认类别，普通程序 |
| local0～local7 | 留给管理员自定义的八块自留地 |

**priority（级别，也称 severity）——多严重**，从重到轻八档：

| priority | 含义 |
| --- | --- |
| emerg | 系统不可用，最高级别 |
| alert | 必须立即处理 |
| crit | 危急 |
| err | 出错了 |
| warning | 有隐患 |
| notice | 正常但值得注意 |
| info | 一般信息 |
| debug | 调试细节，最琐碎 |

两个维度相交，构成一张「收发室分拣矩阵」——每行一个 facility，每列一种匹配写法：

| facility ↓ ／ 写法 → | `.debug`（全收） | `.info`（info 及以上） | `.err`（err 及以上） | `.none`（全排除） |
| --- | --- | --- | --- | --- |
| auth,authpriv | 全部 8 档 | info～emerg | err～emerg | 一条不收 |
| cron | 全部 8 档 | info～emerg | err～emerg | 一条不收 |
| kern | 全部 8 档 | info～emerg | err～emerg | 一条不收 |
| daemon | 全部 8 档 | info～emerg | err～emerg | 一条不收 |

facility 记忆法：想一想「信是谁寄的」——login 的事找 auth、内核的事找 kern、定时任务找 cron，部门名和业务一一对应；拿不准的程序默认落 user 或 daemon。priority 记忆法：想象医院分诊台——emerg 是抢救室、crit/err 是急诊、warning 是黄灯提醒、info 是日常问诊、debug 是医生自己记的笔记。分诊逻辑「往上兼容」：挂了急诊号的病人自然也包括抢救。

注意每行的格子读法完全一样——这正是 priority 的精髓：**它是「≥」阈值，不是枚举**。`.info` 的意思是「info 及更严重的都收」，`.debug` 才是真正的全收；想要「只收 debug 一档」，写 `*.=debug`（等号表示「仅此级别」）。

### 11.2.2 规则语法：逐行读一条经典规则

看一条传统系统里最经典的分拣规则（示例，用于拆解语法）：

```text
*.info;mail.none;authpriv.none      /var/log/messages
```

逐个 token 拆：

- `*.info`：所有 facility（`*`）的 info 及以上——矩阵里的「宽口径」，打底。
- `;`：分隔多条选择器，规则是「依次叠加」。
- `mail.none`：但邮件类的**一条都不要**——`.none` 是排除符，把宽口径挖了个洞。
- `authpriv.none`：认证类同样排除——太敏感，不进大杂烩文件。
- `/var/log/messages`：剩下的全部投进这个信箱。

一句话读整条：**「除邮件和认证外，所有 info 及以上的日志都进 /var/log/messages」**。再练两眼，把读法固化（示例规则）：

```text
auth,authpriv.*        /var/log/auth.log
*.=debug               /var/log/debug.log
kern.*                 -/var/log/kern.log
```

<!-- 示例输出：章节示意规则（rsyslog 分拣规则解读演示），非真机输出 -->

- 第一行：auth 与 authpriv 两个部门的**全部级别**（逗号连接同级 facility）单独进认证账本。
- 第二行：所有部门**仅 debug 一档**（等号收紧范围）进调试账本——debug 与 info 分家，排障时各取所需。
- 第三行：内核消息全量进 kern.log，文件名前的 `-` 表示异步落盘（先攒缓冲再写盘，日志洪峰时不拖累内核）。

把常用符号收进一张速查表：

| 符号 | 含义 | 例子 |
| --- | --- | --- |
| `*` | 所有 facility 或所有级别 | `*.*` 全收 |
| `;` | 组合多条选择器 | `*.info;mail.none` |
| `,` | 同一级别下列多个 facility | `auth,authpriv.*` |
| `.none` | 排除该 facility | `mail.none` 邮件一条不收 |
| `=` | 仅此级别 | `*.=debug` 只收 debug |
| `!` | 反选（此后排除） | `*.info;!mail` 排除邮件 |
| `-`（文件前） | 异步落盘，先缓冲 | `-/var/log/syslog` |

`*`、`;`、`, `.none`、`-` 认全，天下的 rsyslog 规则都能读；`=` 和 `!` 用得少，读到眼熟即可。

Debian 13 的现实是：`/etc/rsyslog.conf` 主文件里只有模块加载和一句 `include(file="/etc/rsyslog.d/*.conf")`，真正的分拣规则放在 `/etc/rsyslog.d/50-default.conf`。真机输出（book 实测；trixie 的 rsyslog 8.2504 实际并无 50-default.conf——默认分拣规则内联在主文件 /etc/rsyslog.conf 的 50-62 行，rsyslog.d/ 下仅有发行版自带的 20-ufw.conf；下面先列 rsyslog.d 实况，再列主文件中与上述示例对应的三条规则，语义与上面的逐行读法一致）：

```text
total 16
drwxr-xr-x  2 root root 4096 Dec 15 10:57 .
drwxr-xr-x 87 root root 4096 Dec 15 10:57 ..
-rw-r--r--  1 root root   97 Dec 15 10:57 10-myapp.conf
-rw-r--r--  1 root root  314 May 16  2023 20-ufw.conf
---
###############

#
# Log anything besides private authentication messages to a single log file
#
*.*;auth,authpriv.none		-/var/log/syslog

#
# Log commonly used facilities to their own log file
#
auth,authpriv.*			/var/log/auth.log
cron.*				-/var/log/cron.log
kern.*				-/var/log/kern.log
```

三行连读：认证日志全量进 `auth.log`（敏感日志单独记账，审计好找）；除认证外的**全部**日志进 `syslog`（注意 `*.*` 是真正的全量，且文件名前的 `-` 表示异步落盘）；cron 的流水单独留档。以后自己加规则，就在 `/etc/rsyslog.d/` 下新建一个 `.conf` 文件（比如 `10-myapp.conf`），别去动 `50-default.conf`——它属于发行版，升级可能被覆盖。

给你的应用立户（book 实测：写入 `/etc/rsyslog.d/10-myapp.conf`，随后 `rsyslogd -N1` 校验、`systemctl restart rsyslog`）：把第 13 章那个 heartbeat 服务的状态事件单独记账——

```text
# myapp: local1 facility dedicated mailbox (chapter 11.2 example)
local1.*    /var/log/myapp.log
rsyslogd: version 8.2504.0, config validation run (level 1), master config /etc/rsyslog.conf
rsyslogd: End of config validation run. Bye.
```

真机输出（book 实测；用卷1 第 15 章的 `logger -p local1.info "myapp first entry via local1"` 打点后，专属信箱收到一条，时间戳为 rsyslog 8 默认的 ISO 格式）：

```text
2026-12-15T10:57:25.625753+00:00 book root: myapp first entry via local1
```

配合卷1 第 15 章的 `logger -p local1.info "..."`（脚本里打点用 local1），你的应用日志就有了专属信箱——和系统日志、其他应用互不搅扰。这八个 local0～local7 自留地怎么分配没有国家标准，团队内部定好一张分配表并写进文档即可，混乱的分配比不用还糟。

> **警告**：**改 rsyslog 规则，先校验语法再重启**。rsyslog 对语法错误零容忍，一条坏规则能让整个收发室罢工——重启后日志一条不落盘，而且你往往毫无察觉（服务停了没人看日志就很正常，对吧）。标准流程：`rsyslogd -N1`（-N1 即「只校验配置，第 1 号语法检查」）确认 `OK` 后，再 `systemctl restart rsyslog`。生产上这是不可省略的一步。

<br />

## 11.3 journal 持久化与限额：别让重启吃掉证据

**这一节解决什么问题：journald 的日志默认可能「重启即丢」，怎么让它落盘、怎么不让它反过来吃满磁盘。** 一收一放，两个方向都要管。

journald 的落盘行为由 `Storage` 参数决定，取值三档：

| 取值 | 行为 |
| --- | --- |
| auto（默认） | `/var/log/journal` 目录**存在**就持久化，不存在就 volatile |
| volatile | 只存内存（/run），重启即丢 |
| persistent | 强制持久化 |

为什么强调这件事？因为不少精简系统、云镜像、容器里压根没有 `/var/log/journal` 这个目录——默认的 auto 落到 volatile 一侧，效果就是**重启即丢**：昨天那次崩溃的现场，今天开机就蒸发了。卷1 第 15 章列 book 的 `/var/log` 时能看到 `journal` 目录，说明这台机器已是持久态，算幸运；但「会不会判断、会不会补齐」必须会。判断方法两条：`ls /var/log/journal` 看目录（有一串十六进制子目录即持久），或 `journalctl --list-boots`（能列出**多次**开机记录即持久，只有一条 `-0` 就是易失）。

补齐三步走。第一步建目录；第二步在 `/etc/systemd/journald.conf` 的 `[Journal]` 段写明 `Storage=persistent`（auto 其实也行，写明更防手贱删目录）；第三步重启 journald。真机输出（book 实测；grep 两参数均为注释态——注释值即默认值，且 `/var/log/journal` 目录已存在，本机的 auto 已是持久态，无需三步补齐）：

```text
20:#Storage=auto
27:#SystemMaxUse=
/var/log/journal
```

```bash
mkdir -p /var/log/journal
systemctl restart systemd-journald
```

判断是否生效，跑 `journalctl --list-boots`。真机输出（book 实测；持久化已生效，但机器自 2026-10-30 起未重启过，故只有一条 0 号记录——「多行即持久」这条判据在本机要结合 `/var/log/journal` 目录一起看）：

```text
IDX BOOT ID                          FIRST ENTRY                 LAST ENTRY
  0 f12de3523acc358b16b3f26c2900dc64 Fri 2026-10-30 03:55:55 UTC Tue 2026-12-15 10:57:25 UTC
```

多行记录（-2、-1、0）说明历史开机的日志都在——持久化生效，`-b -1`（卷1 第 15 章的姿势）从此有账可查；若永远只有一行 `0`，就还是易失态。

落盘之后立刻管第二件事：**它占多少盘**。journal 是二进制+索引的活账本，会持续长大，不管就是下一个磁盘杀手。查账用：

```bash
journalctl --disk-usage
```

真机输出（book 实测；128M 与章节示例的 120M 同量级）：

```text
Archived and active journals take up 128M in the file system.
```

占 120M，听着不大？那是因为默认配置给 journal 划了上限（通常是所在文件系统的 10%）。更稳妥的做法是**白纸黑字写死上限**——就是上面配置里的 `SystemMaxUse=500M`：journal 超过 500M 就自动归档删除最旧的，永远不越线。改完记得 `systemctl restart systemd-journald` 生效。

journal 与 rsyslog 文件并存后，查日志到底找谁？一张分工表：

| 你要查什么 | 去哪 | 命令 |
| --- | --- | --- |
| 某个 systemd 服务的日志 | journal | `journalctl -u 服务名` |
| 按时间窗、按级别横切全系统 | journal | `journalctl --since -p err` |
| 传统文本、要 grep 到具体文件 | rsyslog 文件 | `grep 关键词 /var/log/syslog` |
| 给别人发的日志附件、给采集器消费 | rsyslog 文件 | 直接读文件 |

两套账本同源（rsyslog 的内容本就来自 journald 的转发），查哪个都对得上答案，差别只在姿势：journal 查得快（有索引），文本文件传得广（谁都能读）。这套「给日志划水位」的思路，和卷1 第 11 章 df 检查磁盘使用率是同一门功课：**磁盘的安全不是等满了再清，是让每个消费者都带着额度生活**。临时收缩也有命令（`journalctl --vacuum-size=300M`），但卷1 第 15 章警告过：vacuum 是不可逆删除，复盘没做完别用——根治靠配置，不靠事后删。

> **SRE 贴士**：判断 journal 是否持久，养成「三连」习惯：`ls /var/log/journal`、`journalctl --list-boots`、`journalctl --disk-usage`——分别回答「目录在不在」「历史够不够」「占盘多少」。接手新机器时跑一遍，30 秒知道这台机器的「记忆体质」，省得故障后才发现它记性只有一次开机。

<br />

## 11.4 远程日志：把全公司的流水账收到一处

**这一节解决什么问题：十台机器的日志，怎么不登机器就能一起查？** 答案是 rsyslog 的远程转发：每台机器（客户端）把自己的日志推给一台集中机器（服务端），服务端收齐所有机器的流水账。

机制在 11.2 的收发室图里已经画了：rsyslog 转发有两条通道——`@` 开头走 UDP、`@@` 开头走 TCP。记住口诀：**一个 @ 不可靠（UDP 尽力而为，丢了就丢了），两个 @ 才靠谱（TCP 不丢，日志审计认它）**。

### 11.4.1 服务端：开个 514 的收件窗口

约定俗成的端口是 **514**（syslog 协议的标准端口）。服务端要在 `/etc/rsyslog.d/` 下开收件窗口，新建 `/etc/rsyslog.d/30-remote.conf`。真机输出（book 实测；单机自转发演示给收件 input 追加了独立 ruleset——收到的报文只落盘、不再进默认规则集，否则 11.4.2 的 `*.*` 转发配置会把 514 收到的报文再转发回 514 造成消息回环；双机部署无此问题）：

```text
# imtcp server: listen TCP 514 (chapter 11.4.1 config)
# single-box demo: dedicated ruleset so received msgs are written only, not re-forwarded (loop guard)
module(load="imtcp")
input(type="imtcp" port="514" ruleset="remote")
ruleset(name="remote") {
    *.*    /var/log/syslog
}
rsyslogd: version 8.2504.0, config validation run (level 1), master config /etc/rsyslog.conf
rsyslogd: End of config validation run. Bye.
```

逐行读：`module(load="imtcp")` 装上「TCP 收件」这个扩展插件（im = input module，输入模块）；`input(type="imtcp" port="514")` 用它开一个 514 端口的收件窗口。之后 `rsyslogd -N1` 校验、`systemctl restart rsyslog`，服务端开始收件。两件配套小事别忘：其一，`ss -tulnp | grep 514` 确认端口真在监听（卷1 第 12 章的手法）。真机输出（book 实测；IPv4 与 IPv6 双栈各一行，均在 LISTEN——章节示例仅列了 IPv4 一行）：

```text
tcp   LISTEN 0      25           0.0.0.0:514       0.0.0.0:*    users:(("rsyslogd",pid=2788134,fd=6))                                                                                                              
tcp   LISTEN 0      25              [::]:514          [::]:*    users:(("rsyslogd",pid=2788134,fd=7))                                                                                                              
```

`LISTEN` 且 `0.0.0.0:514`（所有网卡都在收）即开张。其二，防火墙放行（卷1 第 16 章的手法：`ufw allow 514/tcp`），不然客户端永远敲不开门。

### 11.4.2 客户端：一行规则，全量外送

客户端同样在 `/etc/rsyslog.d/` 下加规则，新建 `/etc/rsyslog.d/30-forward.conf`。真机输出（book 实测；单机演示把服务端地址换成 `127.0.0.1:514`——示例 IP 203.0.113.20 为文档保留段）：

```text
# forward everything over TCP to the central log server (chapter 11.4.2; demo target = 127.0.0.1:514)
*.*    @@127.0.0.1:514
rsyslogd: version 8.2504.0, config validation run (level 1), master config /etc/rsyslog.conf
rsyslogd: End of config validation run. Bye.
```

`*.*` 读作「所有 facility 的所有级别」——全量外送，一个不留；`@@203.0.113.20:514` 是「经 TCP 发给 203.0.113.20 的 514 端口」（示例 IP 用文档保留段，换成你服务端的真实地址）。老规矩：`rsyslogd -N1` 校验通过，`systemctl restart rsyslog` 生效。

生产上还有两个加分项：其一，**配第二台日志服务器**——`*.* @@203.0.113.20:514` 下面再加一行 `*.* @@198.51.100.20:514`（示例），两台同时收，任何一台宕机账本不丢，思路和第 10 章的「多 NTP 上游」如出一辙；其二，客户端只管转发、不做复杂分拣——分拣逻辑集中在服务端做，规则改一处全集群生效，这正是「集中」的题中之义。

### 11.4.3 验证：一条命令打穿全链路

验证远程日志链路有一个神器姿势——`logger` 的 `-n` 参数**绕过本机 rsyslog，直接把一条日志发给远端**（卷1 第 15 章的 logger 在这里多长了一条腿）：

```bash
logger -n 203.0.113.20 -t demo "remote test from book"
```

这条命令干什么：以 demo 为标签，把一条测试消息直接经 syslog 协议发给 203.0.113.20——不经过本机配置，专测「网络 + 服务端收件」这一段。然后到服务端上 grep（卷1 第 7 章的手法）：

```bash
grep demo /var/log/syslog
```

真机输出（book 实测，单机自转发端到端三连——① 章节原命令 `logger -n 127.0.0.1 -t demo "remote test from book"` 直发后 grep 计数为 0：`logger -n` 默认走 UDP 514，而服务端只开了 imtcp(TCP)，UDP 报文静默进不了门；② 修正版 `logger -n 127.0.0.1 -T -P 514 -t demo "remote test from book"` 显式走 TCP：服务端收到，主机名 book 原样带到（util-linux 的 logger 不带 `-i` 时不附 PID，故无示例中 `demo[12345]` 的形态）；③ `logger -t demo "via local rsyslog"` 走本机 rsyslog → 30-forward.conf → 514：syslog 里本地投递、514 收件各落一条，端到端全通；末行 `wc -l` 守护确认无回环）：

```text
0
(0 = message lost: logger -n is UDP, imtcp is TCP-only)
---
2026-12-15T11:01:38.571244+00:00 book demo remote test from book
---
2026-12-15T10:58:56.664092+00:00 book demo: via local rsyslog
2026-12-15T10:58:56+00:00 book demo: via local rsyslog
---
721 /var/log/syslog
```

看到这行，链路打通：主机名 `book` 原样带到了服务端——收发室转信时连寄件人名片一起转交，所以服务端能认出每条日志来自哪台机器。注意 `-n` 只测了「直发」这一段；要测「客户端配置生效」的完整链路，去掉 `-n` 再发一条（`logger -t demo "via local rsyslog"`），它走本机 rsyslog、由 30-forward.conf 转出去，服务端同样能收到——两条都通，才算端到端验收。

转发不通时别瞎试，按链路分段查，每段一个判据：

1. 本机落盘：客户端 `logger -t demo` 后，本机 `/var/log/syslog` 里有没有？——没有，是本机 rsyslog 的问题，与远程无关。
2. 连接建立：客户端 `ss -tnp | grep 514`，到服务端的 TCP 连接在不在？——不在，查网络与防火墙。
3. 服务端窗口：服务端 `ss -tulnp | grep 514`，监听在不在？——不在，检查 imtcp 配置与 restart。
4. 防火墙放行：卷1 第 16 章的 `ufw status`，514/tcp 放行了没有？
5. 直发测试：`logger -n 服务端 -t demo test` 绕过客户端配置直发——通了就说明「网络+服务端」健康，问题锁定客户端配置。

第 2 章学的 tcpdump 也能上阵：`tcpdump -i eth0 port 514` 亲眼看日志包飞过网线。分段验证、每段一个判据——这套章法和卷1 第 15 章的「curl → ss → status → journalctl」一脉相承，只是对象换成了日志链路。

再交代一个「为什么选 TCP」的收尾问题。UDP 通道（单 @）不是不能用——它延迟低、开销小，日志这种「丢了不致命」的场景早期很流行；但集中日志的本职是**审计与复盘**，丢一条恰好关键的日志，整场复盘就可能跑偏，所以生产默认全走 TCP（@@）。至于「客户端发日志时服务端挂了怎么办」——TCP 模式下 rsyslog 会把发不出去的日志留在本地队列（默认内存+磁盘队列），服务端恢复后续传，这正是双 @ 的另一层保险。

> **SRE 贴士**：给远程日志在服务端单独立户，别和本机日志混在 syslog 里——常见做法是按来源主机分文件（`/var/log/remote/主机名.log`，rsyslog 的 template 能做到，进阶玩法查手册）。混着放的痛处：排查时「这条到底是本机的还是客户端的」全靠肉眼认主机名，机器一多必乱。本章演示为求直白走了默认信箱，生产上务必分户。

> **警告**：标准 syslog 协议**明文传输且不认证**——514 端口上的日志内容可被窃听，来源也可以被伪造（任何人都能往服务端灌假日志）。所以：514 只限内网使用，**严禁裸奔到公网**；跨机房传输要么上 rsyslog 的 TLS（RELP/gnutls 配置，进阶课题），要么套 VPN 隧道。安全日志（auth）走公网明文，等于把家门的钥匙串挂在门外。

<br />

## 11.5 logrotate 深入：fd、copytruncate 与 reload

**这一节解决一个看似玄学的问题：为什么日志切走了，老进程还在往「旧文件」里写？** 想通这一节，logrotate 就从「背配置」升级成「懂原理」。

卷1 第 15 章 15.11 已把 logrotate 的指令词条背过一遍（daily/rotate/compress/create/copytruncate…），本节补上它没讲透的那层：**为什么轮转后必须「通知」进程**。先明确轮转的两层目的：其一**省空间**——单个文件无限膨胀会让 grep 越来越慢、压缩备份无从下手，切成小块才好管理；其二**定寿命**——rotate N 决定「证据保留多久」，审计与合规对「日志至少留多久」有明确要求（多少天以你团队的规范为准，SRE 负责把规范翻译成 rotate 值）。想通这两层，配置里的每个数字都有了归属。先回顾一份带日期后缀的标准配置（示例配置）：

```conf
/data/home/logs/nginx/*.log {
    daily
    rotate 14
    maxsize 200M
    compress
    dateext
    missingok
    notifempty
    sharedscripts
    postrotate
        [ -f /run/nginx.pid ] && kill -USR1 $(cat /run/nginx.pid)
    endscript
}
```

新面孔两个：`dateext` 让切下来的旧文件带日期后缀（`access.log-20261215.gz`，比 `.1.gz` 直观）；`maxsize 200M` 表示「每日节奏照旧，但中途单文件超过 200M 时，下一次运行提前切」。它和 `size` 的区别容易混，一张表说清：

| 写法 | 节奏 | 行为 |
| --- | --- | --- |
| `daily` | 每天切一次 | 不管文件多大 |
| `daily` + `maxsize 200M` | 每天切，超限提前切 | 时间为主、大小兜底（常用） |
| `size 200M` | 只看大小不看时间 | 超 200M 就切，可能一周不切、也可能一天切多次 |

### 11.5.1 为什么切完要通知进程：fd 视角

轮转的默认动作是 `rename`——把 `access.log` 改名为 `access.log-20261215`。问题来了：**正在写日志的进程（nginx）手里的「笔」，指向的是文件本身，不是文件名。** 进程打开文件时拿到的是 **fd（file descriptor，文件描述符）**——可以理解为快递员手里那把「3 号柜钥匙」：它认柜子，不认柜子上的标签。你把 3 号柜的标签换成「昨日件」，快递员照样往这个柜子里投——于是改名后的 `access.log-20261215` 还在被老进程持续写入，而新建的空 `access.log`（`create` 指令的产物）无人问津，直到进程「重开文件」拿到新柜子的钥匙。

两种解法对应 logrotate 的两大流派：

| 流派 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| **通知大法**（create + 信号） | rename 后通知进程重开文件（nginx 收 USR1 信号重开日志） | 零丢失，新旧文件干净利落 | 要求进程支持信号/reload |
| **copytruncate** | 先复制内容到备份，再把原文件**清空** | 进程无感知，不需要任何支持 | 复制与清空之间的窗口里新写的内容会丢 |

`postrotate` 那段就是通知大法的现场：整组日志切完后（`sharedscripts` 保证通知只发一次而不是每个文件发一次），向 nginx 主进程发 `USR1` 信号——nginx 收到后重开所有日志文件，fd 换成新柜子的钥匙，旧文件从此安静，compress 可以放心压缩。这就是卷1 第 15 章配置里那行 `kill -USR1` 的完整意义，第 9 章《进程管理与系统监控》讲信号时埋的线在这里收口。

顺带分清两对近义词，别混着用：**USR1 与 reload**——`kill -USR1` 只让 nginx 重开日志文件，动静最小，logrotate 专用；`systemctl reload nginx` 重读的是**整套配置**（卷1 第 13 章 reload 的用法），日志重开只是附带效果，改了 nginx 配置才用它。**copytruncate 与 create**——前者动内容（复制后清空原文件，fd 不变），后者动名字（rename + 建新文件 + 通知进程换 fd），两派机制完全不同，配置里写哪个，取决于进程认不认信号。

想亲眼看一眼「fd 还指着旧文件」的现场也行：进程持续写日志时轮转却没有通知（或通知前的那一小会儿），`lsof | grep deleted` 能列出「文件名已被删除/改名、但 fd 还开着」的条目——那些名字后面标着 `(deleted)` 的行，就是被进程紧紧攥着的旧柜子。磁盘排障时看到大量 deleted 且体积巨大，多半就是「轮转没通知」或「日志文件被 rm 但进程还开着」，重启对应进程即可释放空间（卷1 第 11 章排障表里的经典条目）。

copytruncate 的适用判断也顺势清晰：**进程支持重开（nginx、多数现代服务）→ 通知大法；进程只顾埋头写、不认任何信号（祖传脚本）→ 只好 copytruncate，并接受丢窗口**。日志量越大，丢窗口越疼——第 15 章警告过它会让复盘时间线「断片」，现在你知道断片正是切在「复制完成到清空之间」的那一刀。

> **SRE 贴士**：写完 logrotate 配置，两步验收别省：`logrotate -d /etc/logrotate.d/你的配置`（-d 只演习不动手，检查逻辑）通过后，`logrotate -f`（force，立即真切一次）看结果——`ls -l` 新旧文件、`tail` 新文件确认进程已改投新柜子。轮转配置的错误往往要等文件涨大才暴露，主动强切一次等于提前排雷。

<br />

## 11.6 事故路径：日志是怎么把磁盘打满的

**这一节解决什么问题：磁盘被打满的众多嫌疑人里，日志为什么常年排第一？怎么提前布防？** 看一遍事故的完整路径，再沿路设三道闸。

事故路径通常长这样，按时间轴走一遍：

| 阶段 | 现场 | 每一步的旁观者 |
| --- | --- | --- |
| 第 1 周 | 应用发布新版本，某条日志写进了循环，每秒上千行 | 没人注意——日志嘛，多点就多点 |
| 第 1 周末 | 日志目录悄悄长到 30G，根分区使用率爬过 90% | 没有监控水位，没人叫人 |
| 第 2 周 | 磁盘 100%，数据库写不进、应用写不了临时文件 | 告警响了，但报的是「数据库错误」——错把并发症当病因 |
| 第 2 周 | 有人手忙脚乱 rm 大日志，发现空间没释放（进程还攥着 fd） | 没读过 11.5 的人经典卡壳 |
| 第 3 周 | 重启进程释放 fd、找到循环、修复、复盘 | 「早装水位告警就好了」 |

根分区的现实让这个故事格外扎心：卷1 第 11 章实测 book 的 `/` 只有 16G、已用 94%、仅剩 1017M——这种盘根本经不起任何「悄悄生长」。沿路设三道闸，每道拦在事故的不同环节：

| 道闸 | 拦在哪 | 手段 |
| --- | --- | --- |
| 闸一：应用降级别 | 源头——别生产这么多日志 | 生产环境日志级别 INFO 起步，debug 只在排障时临时开、用完就关 |
| 闸二：轮转上限 | 存储——就算多也别存这么多 | logrotate 的 `daily + maxsize + rotate N + compress` 算出目录体积上限；journal 用 `SystemMaxUse` 封顶 |
| 闸三：监控水位 | 告警——涨到危险线先叫人 | df 使用率监控（卷1 第 11 章），85% 预警、95% 告警（阈值为例） |

闸二值得算一笔账，让「上限」变成可验证的数：单文件上限 200M × 保留 14 份 × 日志两三个文件 ≈ 目录体积封顶 8G 左右——**配置写下去的那一刻，这个目录的寿命上限就定了**，不会再「无限生长」。压缩（compress）还能把这个数再砍去七八成。闸三的第 14 章（可用性监控）会正式接手：把 df 水位变成自动告警，三道闸才算有了一道全自动的。

三道闸装好后还有最后一步：**演练**。闸一演练——把测试应用日志级别调成 debug 跑一小时，确认你知道怎么降回来；闸二演练——灌一批测试日志，跑 `logrotate -f` 看上限是否真的兜住；闸三演练——（等第 14 章的监控系统就位后）手动把磁盘灌到 85%，确认告警真的响了。没经过演练的闸只是心理安慰，演练过的闸才是防线——这个道理和卷1 第 16 章「备份必须配恢复演练」一脉相承。

> **SRE 贴士（生产 vs 实验室）**：实验室里磁盘 94% 你可能无感——反正实验机，满了重建就是；生产上磁盘水位是 SRE 的「血压」，85% 就该检查、95% 就该动手。日志是水位上涨最常见的来水：接手任何系统，先跑一遍「日志三查」——`du -sh /var/log/*` 找大户（卷1 第 11 章的 du）、`journalctl --disk-usage` 查 journal、翻一遍 `/etc/logrotate.d/` 看轮转是否齐全。三查通过，磁盘半夜打满的概率就去了一半。

<br />

## 11.7 两个进阶话题：限速与结构化

**这一节解决什么问题：两个真实世界的高频现象——「日志莫名少了」和「日志能不能更好查」。** 前者是 journald 的自我保护，后者是通往集中日志时代的船票。

### 11.7.1 journald 限速：日志为什么「少了」

排障时你可能遇到：某服务明明在疯狂报错，journal 里却只有零星几条，「中间的报错呢」？先别怀疑人生，journald 有一套**限速（rate limit）**机制：同一个服务在时间窗口内（默认 30 秒）超过条数上限（默认 1 万条）后，多出来的直接丢弃，直到窗口重置——这是 journald 的自我保护，防止一个失控服务把日志系统拖垮。丢的时候它会在 journal 里留下一行「Suppressed N messages from …」的记录，看到这行就是限速砍的。

理解限速有两个正确姿势：其一，**排障时日志骤减，先查限速**（找 Suppressed 记录、看 `systemctl status` 里的丢弃计数），别把「被砍掉」当成「没发生」；其二，真要放开限速之前先想一层——**一个服务每秒打几千条日志，本身就是要修的问题**（11.6 的闸一），调高限速只是让洪水淹得更从容。相关参数在 `/etc/systemd/journald.conf` 的 `[Journal]` 段。真机输出（book 实测；两行均处注释态——注释值即默认值，与上面的示例一致）：

```text
25:#RateLimitIntervalSec=30s
26:#RateLimitBurst=10000
```

读法：30 秒窗口内每服务最多 1 万条，超出丢弃。要放开，把 Burst 调大或 Interval 调短，改完照例 `systemctl restart systemd-journald`。但请把它当「最后手段」——先修产生洪水的应用。

### 11.7.2 结构化日志：给日志装上字段

传统日志是一行「半自由文本」，机器好写、人好读，但**难检索**——想统计「哪些用户触发了 500」，得 grep 加各种文本切割（卷1 第 7 章的 cut/awk 手艺）。结构化日志换个思路：**每行日志就是一条 JSON 对象**，字段名值对写清楚。示例（示意格式，非真机输出）：

```json
{"time":"2026-12-15T03:20:11.123Z","level":"error","service":"book-web","user_id":1024,"path":"/api/list","status":500,"msg":"db timeout"}
```

<!-- 示例输出：章节示意格式（应用侧 JSON 行），非真机输出 -->

好处一眼可见：`level`、`user_id`、`status` 都是**可查询的字段**，不再需要文本切割；集中日志平台（Loki、ELK）对这种日志的支持也是一等公民——「按字段过滤、按字段聚合」的检索体验全建立在它上面。本卷不深入，记住三个抓手即可：journal 本身就是结构化的、nginx 的访问日志可以配置成 JSON 格式、应用日志从今天起可以尝试直接输出 JSON 行。

journal 的结构化随手就能验：`journalctl -u nginx -o json-pretty -n 1` 会把一条日志以 JSON 形式摊开——时间戳、PID、unit、消息全都是命名字段。真机输出（book 实测，节选；本机 nginx 的访问日志走文件不进 journal，`-u nginx` 取到的是 systemd 关于 nginx 任务的事件——JSON 摊开形态与上面说的一致：字段全是名字键值对）：

```text
{
	"SYSLOG_FACILITY" : "3",
	"TID" : "1",
	"INVOCATION_ID" : "740a8ef9a60d44c08e0f49a244f9acfd",
	"_SYSTEMD_UNIT" : "init.scope",
	"_SYSTEMD_SLICE" : "-.slice",
	"_BOOT_ID" : "f12de3523acc358b16b3f26c2900dc64",
	"PRIORITY" : "6",
	"_PID" : "1",
	"CODE_FUNC" : "job_emit_done_message",
	"_MACHINE_ID" : "5e5a8183e2032aa2f42f8bff0845fe40",
	"CODE_LINE" : "818",
	"_EXE" : "/usr/lib/systemd/systemd",
	"MESSAGE_ID" : "7b05ebc668384222baa8881179cfda54",
	"_UID" : "0",
	"_COMM" : "systemd",
	"_HOSTNAME" : "book",
	"__CURSOR" : "s=a9f031d4d7f34f52baadab8695753b91;i=d522;b=f12de3523acc358b16b3f26c2900dc64;m=3f70b8dc50;t=662a9dc50cbd6;x=8c076e8c797cdcae",
	"_CAP_EFFECTIVE" : "1ffffffffff",
	"_SELINUX_CONTEXT" : "kernel",
	"JOB_ID" : "463301",
	"SYSLOG_IDENTIFIER" : "systemd",
```

原来 journalctl 默认的「一行文本」只是 JSON 的展示形态——字段一直在，换个 `-o` 参数就交出来。应用侧同理，把 access log 配成 JSON 也只是一段配置的事（nginx 示例配置）：

```nginx
log_format json_combined escape=json
  '{"time":"$time_iso8601","remote_addr":"$remote_addr",'
  '"status":"$status","request":"$request","bytes":$body_bytes_sent}';
access_log /var/log/nginx/access.log json_combined;
```

<!-- 示例输出：章节示例配置（nginx log_format JSON），非真机输出 -->

逐行读：`log_format` 定义一个名叫 json_combined 的格式，`escape=json` 把值里的特殊字符转义成合法 JSON；格式串里 `$time_iso8601`、`$status` 这些是 nginx 内置变量，各字段一目了然；`access_log` 行指明用这个格式写日志。从此每一行 access log 都是 `jq`（JSON 命令行工具，卷 5 会正式介绍）和日志平台的「原生食物」。**字段化的日志，是卷 5 可观测性的入场券。**

> **SRE 贴士**：判断自己的日志「够不够格」有个朴素标准——不看内容看**能不能被程序消费**。`grep` 加 awk 能切是及格线，字段可直接查询是良好，带 trace 串联跨服务请求是优秀。写新服务时哪怕只做一件事：把日志从「一句话」改成「JSON 一行」，未来的你（和卷 5 的你）都会感谢现在的自己。

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 三问框架 | 存哪（规则+持久化）、存多久（轮转+上限）、怎么集中查（远程转发+集中平台） |
| rsyslog | 总收发室；facility（谁写的）×priority（多严重），priority 是「≥」阈值；`*.info;mail.none` 逐 token 读 |
| Debian 13 现实 | 主配置只管 include，规则在 `/etc/rsyslog.d/*.conf`；改前必 `rsyslogd -N1` 校验，改后 restart |
| journal 持久化 | auto/volatile/persistent 三档；`mkdir /var/log/journal` + `Storage=persistent` 落盘；`--disk-usage` 查账、`SystemMaxUse` 封顶 |
| 远程日志 | `@`=UDP、`@@`=TCP（514）；服务端 `imtcp` 收件、客户端 `*.* @@IP:514` 外送；`logger -n` 一条命令打穿链路验证 |
| logrotate | `daily+maxsize` 时间为主大小兜底；`dateext` 带日期；切走的是名字不是 fd——必须通知进程（USR1）或接受 copytruncate 的丢窗口 |
| 三道闸 | 应用降级别（源头）、轮转上限（存储）、监控水位（告警）；日志是磁盘打满的头号来水 |
| journald 限速 | 超限丢弃并留 Suppressed 记录；日志「骤减」先查限速，再修日志源头 |
| 结构化日志 | JSON 行让日志字段可查；journal/nginx/应用三处都能做；卷 5 可观测性的地基 |

下一章（第 12 章《云网络》）离开单机视角：机器在云上是怎么被「连线」的，虚拟网络、安全组与公网入口如何工作——那时你会发现，本章收日志用的那台「集中服务器」，在云上还有一整套网络话题等着你。

---

## 动手练习

在自己的云电脑上完成以下练习。本章练习会改动系统日志配置——每一步动手前先备份原文件（`cp 文件 文件.bak-$(date +%F)`），练完把改动收尾恢复，保持机器整洁。

**练习 1（动手）**：journal 体检与持久化——依次跑 `ls /var/log/journal`、`journalctl --list-boots`、`journalctl --disk-usage`，回答三问：这台机器的 journal 持久吗？记录了几个 boot？占盘多少、约占根分区百分之几（结合卷1 第 11 章的 df）？然后在 `/etc/systemd/journald.conf` 里设置 `SystemMaxUse=200M` 并重启 journald，用 `--disk-usage` 观察变化（若当前占用已超 200M，应能看到自动收缩）。

**练习 2（动手）**：单机双角色远程日志演练——没有第二台机器也能玩：安装 rsyslog，在 `/etc/rsyslog.d/30-remote.conf` 配置 imtcp 收件窗口（本机既当服务端），在 `/etc/rsyslog.d/30-forward.conf` 写 `*.* @@127.0.0.1:514`（本机也当客户端），restart 后 `logger -n 127.0.0.1 -t drill "hello remote"` 与 `logger -t drill "via local rsyslog"` 各发一条，到 `/var/log/syslog` 里 grep drill 验证两条都能收到。最后故意在配置里删半个引号，跑 `rsyslogd -N1` 亲眼看语法校验报错——体会「先校验再重启」这条警告的价值。

**练习 3（思考）**：一台 nginx 的 access log 每天涨 2G，根分区只剩 3G——请你给出完整处置方案：logrotate 怎么配（daily/maxsize/rotate/compress/dateext 各取什么值，目录体积上限算出来是多少）；为什么 `postrotate` 里必须发 USR1、用 copytruncate 会丢什么；对照 11.6 的三道闸，说明这道防线各自拦在哪个环节、以及第 14 章的监控应该盯哪个指标。
