---
title: "第 4 章 常用计算机专业英语"
sidebarTitle: "第 4 章 专业英语"
---
# 第 4 章 常用计算机专业英语

> **这一章解决什么问题**：运维面对的一切资料——报错、文档、日志、面试题——几乎全是英文。词汇量不够，不是"去背雅思"能解决的：技术英语有自己的一套高频词。这章把它们分类打包，读完读 `man` 手册和报错信息不再心虚。

## 4.1 为什么英语是运维的硬技能

三个现实：

1. **报错是英文的**：`Permission denied`、`No such file or directory`——看懂报错 = 排障快一半。
2. **一手文档是英文的**：中文教程有滞后和转译失真，官方文档永远最新最准。
3. **命令本身就是英文缩写**：`ls` = **l**i**s**t，`pwd` = **p**rint **w**orking **d**irectory。懂词源，命令不用背。

好消息：技术英语的词汇量非常收敛——**高频 300 词覆盖 90% 场景**。这一章就是那 300 词的精华版。

## 4.2 命令词源速记表

先拆命令名，你会发现 Linux 命令根本不用死记：

| 命令 | 全称 | 中文 |
| --- | --- | --- |
| `ls` | **l**i**s**t | 列出 |
| `pwd` | **p**rint **w**orking **d**irectory | 打印当前目录 |
| `cd` | **c**hange **d**irectory | 切换目录 |
| `cp` / `mv` / `rm` | **c**o**p**y / **m**o**v**e / **r**e**m**ove | 复制 / 移动 / 删除 |
| `mkdir` | **m**a**k**e **dir**ectory | 建目录 |
| `cat` | con**cat**enate | 连接输出（看文件） |
| `grep` | **g**lobal **r**egular **e**xpression **p**rint | 正则搜索 |
| `chmod` / `chown` | **ch**ange **mod**e / **ch**ange **own**er | 改权限 / 改属主 |
| `ps` | **p**roces**s** **s**tatus | 进程状态 |
| `df` / `du` | **d**isk **f**ree / **d**isk **u**sage | 磁盘余量 / 用量 |
| `ssh` | **s**ecure **sh**ell | 安全远程登录 |
| `tar` | **t**ape **ar**chive | 打包（磁带时代的遗产） |
| `apt` | **A**dvanced **P**ackaging **T**ool | 高级包管理工具 |
| `systemctl` | **system** con**t**rol | 控制 systemd |
| `sudo` | **s**uper**u**ser **do** | 以超级用户执行 |

> **SRE 贴士**：第一卷每章讲命令时都会给出全称。养成"见缩写问全称"的习惯，一个月后你看任何新命令都能猜出用途——比如 `chsh`（**ch**ange **sh**ell）、`ifconfig`（**if**=interface，**config**=configure）。

## 4.3 报错高频词 Top 20

报错信息就这二十来个词反复组合：

| 英文 | 中文 | 你该干什么 |
| --- | --- | --- |
| Permission denied | 权限被拒 | 查权限/属主，或该用 sudo（第一卷第 6 章） |
| No such file or directory | 文件或目录不存在 | 检查路径拼写、文件是否存在 |
| Command not found | 命令不存在 | 拼写错了，或包没装（第一卷第 10 章） |
| Connection refused | 连接被拒 | 对方端口没监听或防火墙拦了（第 12/16 章） |
| Connection timed out | 连接超时 | 网络不通、IP 错、安全组没放行 |
| Address already in use | 端口已被占用 | `ss -tulnp` 找出占端口的进程（第 12 章） |
| Disk full / No space left | 磁盘满了 | `df -h` 找满的分区（第 11 章） |
| Read-only file system | 只读文件系统 | 磁盘保护模式，先查硬件/挂载 |
| Too many open files | 打开文件数超限 | 调 ulimit 限制 |
| Out of memory | 内存耗尽 | 内核 OOM 杀了进程，查内存（第 9 章） |
| Segmentation fault | 段错误（程序越界） | 软件自身 bug，找开发者 |
| Authentication failed | 认证失败 | 密码/密钥不对（第 12 章） |
| Host key verification failed | 主机密钥校验失败 | 对方指纹变了，警惕中间人 |
| Is a directory | 那是个目录 | 命令打错了对象 |
| Operation not permitted | 操作不被允许 | 权限体系拒绝（与 denied 略不同，常涉及内核级限制） |
| Invalid argument | 非法参数 | 命令选项用错了，看 `--help` |
| File exists | 文件已存在 | 换名或先删除 |
| Broken pipe | 管道断裂 | 读方提前退出了（如 `head` 截断） |
| Stale file handle | 文件句柄过期 | 多见于 NFS 挂载失效 |
| unknown host | 主机不可知 | DNS 解析失败（第 12 章） |

**读报错的三步法**：先找关键词（就是这张表里的词）→ 判断是"谁的错"（路径？权限？网络？资源？）→ 按表里的"干什么"行动。90% 的报错在 20 秒内定性。

## 4.4 文档与日志高频词

读文档、读 log 时最常撞见的：

| 英文 | 中文 | 出现场景 |
| --- | --- | --- |
| install / uninstall | 安装 / 卸载 | 包管理 |
| enable / disable | 启用 / 禁用 | 服务自启（第一卷第 13 章） |
| start / stop / restart / reload | 启动 / 停止 / 重启 / 重载配置 | 服务管理 |
| status | 状态 | `systemctl status` |
| active (running) | 运行中 | 服务正常 |
| failed | 失败 | 服务挂了，看日志 |
| deprecated | 已弃用 | 文档警告：还能用但别再用了 |
| default | 默认 | 配置文件 |
| configuration / config | 配置 | 到处都是 |
| option / flag | 选项 / 开关 | 命令参数 |
| argument | 参数（操作对象） | `cp 源 目标` 的"源" |
| verbose | 详细输出 | `-v` 的本义 |
| recursive | 递归 | `-r` 的本义，对目录生效 |
| force | 强制 | `-f` 的本义，慎用 |
| available / usage | 可用 / 用量 | `free`、`df` 输出 |
| load average | 负载均值 | `uptime` 输出（第 9 章） |
| success / failure | 成功 / 失败 | 日志与测试输出 |
| warning / error / fatal | 警告 / 错误 / 致命 | 严重程度递增 |
| pending | 等待中 | 任务排队 |
| legacy | 遗留（旧系统的） | 文档里的"历史包袱"标记 |

## 4.5 缩写速查表（SRE 词典）

按主题分组，覆盖本书全六卷：

**硬件与系统**

| 缩写 | 全称 | 中文 |
| --- | --- | --- |
| CPU | Central Processing Unit | 中央处理器 |
| RAM | Random Access Memory | 内存 |
| SSD / HDD | Solid State Drive / Hard Disk Drive | 固态盘 / 机械盘 |
| ECC | Error-Correcting Code | 纠错内存 |
| RAID | Redundant Array of Independent Disks | 磁盘阵列 |
| BMC | Baseboard Management Controller | 带外管理控制器 |
| BIOS / UEFI | Basic Input Output System / Unified EFI | 固件引导系统 |
| VM | Virtual Machine | 虚拟机 |

**网络**

| 缩写 | 全称 | 中文 |
| --- | --- | --- |
| IP | Internet Protocol | 网际协议 |
| TCP / UDP | Transmission Control Protocol / User Datagram Protocol | 可靠传输 / 轻量传输 |
| DNS | Domain Name System | 域名解析 |
| HTTP / HTTPS | HyperText Transfer Protocol (Secure) | 网页协议（加密） |
| SSH | Secure Shell | 安全远程登录 |
| CDN | Content Delivery Network | 内容分发网络 |
| LB | Load Balancer | 负载均衡 |
| QPS / RPS | Queries / Requests Per Second | 每秒请求数 |
| RTT | Round-Trip Time | 往返延迟 |
| TTL | Time To Live | 存活时间（DNS 缓存用） |
| VPC | Virtual Private Cloud | 虚拟私有网络 |
| ACL | Access Control List | 访问控制列表 |

**可靠性与运维**

| 缩写 | 全称 | 中文 |
| --- | --- | --- |
| SLI / SLO / SLA | Service Level Indicator / Objective / Agreement | 指标 / 目标 / 合约（第 2 章） |
| MTBF | Mean Time Between Failures | 平均无故障时间 |
| MTTD | Mean Time To Detect | 平均发现时长 |
| MTTR | Mean Time To Recover | 平均恢复时长 |
| RTO / RPO | Recovery Time / Point Objective | 恢复时限 / 数据丢失容忍 |
| OOM | Out Of Memory | 内存耗尽（杀手） |
| CI / CD | Continuous Integration / Delivery | 持续集成 / 交付 |
| IaC | Infrastructure as Code | 基础设施即代码 |
| RCA | Root Cause Analysis | 根因分析 |
| ETA | Estimated Time of Arrival | 预计时间 |
| TL;DR | Too Long; Didn't Read | 太长不看（摘要） |
| FYI | For Your Information | 供参考（邮件常用） |
| TBD | To Be Determined | 待定 |

## 4.6 报错句子拆解实战

来读几条真实报错，体验"拆句子"的过程：

**例 1**：

```text
ssh: connect to host 172.16.0.2 port 22: Connection refused
```

- `connect to host X port Y`：连接到某主机某端口（固定句式）
- `Connection refused`：查 4.3 表 → 对方端口没监听或被拒
- **行动**：目标机器上 `ss -tulnp | grep 22`，看 sshd 活没活

**例 2**：

```text
cp: cannot create regular file '/data/report.txt': Permission denied
```

- `cannot create regular file`：没法创建普通文件
- `Permission denied`：权限被拒
- **行动**：`ls -l /data` 看目录属主，确认是否需要 sudo 或改权限

**例 3**：

```text
nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
```

- `[emerg]`：emergency，致命错误，nginx 起不来
- `bind() ... failed`：绑定端口失败
- `(98: Address already in use)`：内核错误码 98，端口被占
- **行动**：`ss -tulnp | grep :80`，找到占用者，换端口或杀进程

**例 4**（日志常见）：

```text
kernel: Out of memory: Killed process 1234 (node) total-vm:4096MB
```

- `kernel:`：内核发的消息
- `Out of memory: Killed process`：OOM 杀手动手了
- `total-vm:4096MB`：该进程申请的虚拟内存总量
- **行动**：`free -h` 看内存水位，给这个服务限流或加内存

你会发现：报错英语的句式极其固定，读 10 条后就是肌肉记忆。

## 4.7 学习方法：不用背单词的三件事

1. **遇到不懂的词，先猜词根再查**：`unreachable` = un（不）+ reach（到达）+ able（能）→ "不可达"。技术词 80% 可以这么拆。
2. **坚持读一手报错，别只搜中文答案**：搜索结果里顺带读英文原文，两个月后你会发现 `man` 手册也能顺下来了。
3. **建自己的词本**：读到新词记进笔记（推荐一个文件按 4.3-4.5 的分类追加），每季度精简一次——高频词自然会刻进脑子。

> **SRE 贴士**：别怕语法。技术英语 95% 是名词短语 + 固定句式，没有虚拟语气没有修辞。先积累词汇，语法在阅读里自然习得。

## 本章小结

- 技术英语词汇高度收敛，高频词 + 词根猜测就能覆盖绝大多数场景。
- 命令名是缩写：懂词源 = 不用背命令。
- 报错高频词 Top 20 是排障的"定性表"：关键词 → 谁的错 → 行动。
- 缩写按硬件/网络/可靠性分组记忆，本书各卷会反复强化。
- 读报错三步法：找关键词、判断归属、按表行动。

## 动手练习

1. 打开你的 Linux 终端，故意造 3 个错误（敲错命令、访问不存在的文件、cat 一个无权限的文件），用 4.3 的表逐条"定性 + 行动"。
2. 把 4.1 里没标全称的命令（如 `ps`、`df`）查一遍全称，写在自己的词本里。
3. 用英文写一句"服务重启完成，一切正常"贴在练习答案旁：参考答案——`Service restarted successfully. Everything is fine.`
