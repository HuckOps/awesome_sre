---
title: "第 13 章 systemd 与服务管理"
sidebarTitle: "第 13 章 systemd 与服务"
---

# 第 13 章 systemd 与服务管理

> 第 9 章我们见过进程，也知道 1 号进程是系统的祖宗。在 Debian 13 上，1 号进程就是 systemd。它不仅是所有进程的父进程，还负责启动系统、管理服务、处理日志、定时任务、电源管理。对 SRE 来说，systemd 是日常最高频的工具之一：重启服务、查状态、看日志、设置开机自启，全靠它。本章把 systemd 从「一个奇怪的命令集」讲成一套可预测的服务管理体系——你将亲眼看到第 12 章那个占着 22 端口的 sshd（PID 1540）是怎么被 systemd 记名管理的，还会亲手把自己写的脚本注册成一个开机自启、崩溃自动重启的系统服务。

> **本章目标**
> - 能解释 systemd 是什么、1 号进程的作用，以及「unit（单元）」的概念。
> - 能用 `systemctl` 启动、停止、重启、查询服务，设置与取消开机自启，并用 `systemctl is-active/is-enabled` 判断服务健康状态。
> - 能自定义一个 `.service` unit 文件，把自己的脚本注册为系统服务，做到崩溃自动重启、开机自启。
> - 能用 `journalctl` 查看服务日志和系统启动日志，并按单元、时间过滤。

---

## 13.1 什么是 systemd

这节解决一个问题：**系统开机后，是谁把一个个服务拉起来的？出了事，又是谁负责看着它们？** 答案是 systemd。

**systemd 是 Linux 的系统与服务管理器（system and service manager）**，也是 1 号进程（PID 1）——内核启动后的第一个用户态进程，负责把系统从「刚加载完内核」带到「可以登录使用」的状态。用一个类比：内核只是把厂房建好、通了电，systemd 是进驻的物业——开哪个门（启动哪些服务）、请哪些员工上岗、员工病了换人顶上（崩溃重启）、巡检记录归档（日志），全归它管。

传统的 init 系统（如 SysV init）是顺序启动服务：一个服务启得慢，后面的都得排队等。systemd 的核心优势是**并行启动**和**按需启动**：互不依赖的服务同时启动（后厨全员同时备菜，而不是排队用一口锅），用到某个服务时才把它拉起来，开机更快。

> **SRE 贴士**：`ps -p 1 -o comm=` 确认 1 号进程是谁。如果输出 `systemd`，说明这台机器用 systemd 管理；如果是 `init`，可能是较老或更精简的系统，命令会不一样。你的云电脑（Debian 13）肯定是 systemd——在真机上跑一下这条命令，本章的所有玩法才成立。

### unit：systemd 的配置对象

systemd 把一切可管理的对象都称为 **unit（单元）**——可以理解成物业台账上的一条条登记项，以 `.xxx` 后缀区分类型。常见类型：

| 类型 | 后缀 | 作用 |
| --- | --- | --- |
| service | `.service` | 后台服务，如 nginx、ssh、你自己的脚本 |
| socket | `.socket` | 监听端口，有连接时才启动对应服务（按需启动） |
| timer | `.timer` | 定时触发，类似 cron（见第 15 章对比） |
| target | `.target` | 目标状态，如多用户模式、图形模式，相当于「运行级别」 |
| path | `.path` | 监听文件系统变化，变化后触发服务 |

先预告一个马上会遇上的组合：你的云电脑里，ssh 服务就是被 `.socket` 类型按需触发的——13.2 的 `systemctl status ssh` 输出里会有一行 `TriggeredBy: ssh.socket`，到时你会明白它为什么在那里。

unit 文件（每个 unit 的「档案」）放在几个标准位置，优先级从高到低：

- `/etc/systemd/system/`：管理员手写的自定义 unit，**最高优先级**，你写服务都放这里。
- `/run/systemd/system/`：运行时动态生成的 unit。
- `/usr/lib/systemd/system/`：软件包安装的原厂 unit，**不要直接改这里**，更新会被覆盖。

> **警告**：不要直接修改 `/usr/lib/systemd/system/` 下的原厂 unit 文件。软件包升级时会被覆盖，你的改动白费。要改原厂服务的参数，用 `systemctl edit 服务名`，systemd 会在 `/etc/systemd/system/` 里创建覆盖片段，优先级更高且安全。

<br />

## 13.2 systemctl：服务的开关与探针

这节解决「怎么对一个服务做体检、开开关」。`systemctl`（system control）是 systemd 的主控命令，所有服务操作都经过它。

### 常用操作

| 命令 | 含义 |
| --- | --- |
| `systemctl start 名称` | 立即启动服务 |
| `systemctl stop 名称` | 立即停止服务 |
| `systemctl restart 名称` | 重启服务 |
| `systemctl reload 名称` | 重载配置（不中断服务，如 nginx 重载配置） |
| `systemctl status 名称` | 查看服务运行状态和最近日志 |
| `systemctl is-active 名称` | 查询是否正在运行（active/inactive，适合脚本判断） |
| `systemctl is-enabled 名称` | 查询是否开机自启（enabled/disabled） |
| `systemctl enable 名称` | 设置开机自启 |
| `systemctl disable 名称` | 取消开机自启 |
| `systemctl mask 名称` | 强制禁止启动（即使依赖也启不了，慎用） |
| `systemctl unmask 名称` | 取消禁止 |

服务名称通常带 `.service` 后缀，也可以省略——你写 `ssh`，systemd 自动补成 `ssh.service`。

### 实战：查看 ssh 服务状态

```bash
systemctl status ssh --no-pager -l | head -12
```

`--no-pager` 让输出直接打印（不进分页器），`-l` 不截断长行，`| head -12` 只看头部 12 行（管道见第 7 章 7.2）。真机输出如下，和图 13-1 的截图内容一致：

```text
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Fri 2026-10-30 03:55:55 UTC; 1 month 15 days ago
 Invocation: a217c569aea84ea2aed58a0592f8f45c
TriggeredBy: ○ ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1540 (sshd)
      Tasks: 1 (limit: 9551)
     Memory: 15.2M (peak: 26.8M)
        CPU: 2min 20.521s
     CGroup: /system.slice/ssh.service
```

![systemctl status ssh 的真实输出](/vol1-linux/assets/ch13/01-ch13-systemctl-status.png)

*图 13-1　`systemctl status ssh` 真实输出：Loaded / Active / Main PID / CGroup 各段一次看清*

逐段念一遍，每段都是体检报告的一项：

- **第一行**：`● ssh.service - OpenBSD Secure Shell server`——unit 全名和一句人话描述。绿点 ● 表示运行中（failed 时是红点）。
- **Loaded**：unit 文件从哪加载的、什么状态。路径 `/usr/lib/systemd/system/ssh.service` 正是 13.1 说的「软件包原厂目录」——ssh 是 apt 装的，档案放在原厂书架上；`enabled` 表示开机自启已设置；`preset: enabled` 是发行版默认策略（新装服务时 enable/disable 的出厂建议）。
- **Active**：`active (running) since Fri 2026-10-30 03:55:55 UTC; 1 month 15 days ago`——正在运行，而且从 10 月 30 日一口气跑了一个半月：**起跑时间也是线索**，服务「刚重启过」往往和故障时间对得上。
- **Invocation**：本次启动的唯一编号（一串十六进制），在日志里能精确关联「这一次启动」的所有记录，排查反复重启的服务时有用。
- **TriggeredBy: ○ ssh.socket**：本服务的触发器。这行值得多说两句：这台机器的 ssh 用的是 13.1 预告的 **socket 激活**机制——平时由 ssh.socket 替它守着 22 端口，**有连接进来才把 ssh.service 正式拉起来**（按需启动，省资源）。这也解释了为什么下一行的主进程是 sshd，而门口站着的是 socket。
- **Main PID**：主进程号 `1540 (sshd)`——眼熟吗？正是第 12 章 `ss -tulnp` 里占着 22 端口、`pid=1540` 的那个进程。systemd 的台账和端口表对上了。
- **Tasks / Memory / CPU**：线程数 1、当前内存 15.2M（括号里的 peak 是历史峰值 26.8M）、累计 CPU 时间 2 分 20.521 秒——对一个跑了一个半月的守护进程来说非常克制，这就是常驻后台服务的日常体量。
- **CGroup**：`/system.slice/ssh.service`——该服务所有进程所在的控制组（13.7 细讲），systemd 按这个组整组管理。`head -12` 把组内进程列表截掉了；真机日志里（13.3 的 journalctl 输出）你会看到 `sshd-session[...]` 这样的进程行——每来一个 SSH 连接，sshd 就派生一个 sshd-session 进程专门伺候这条连接，它们都登记在这个 CGroup 名下。

开机自启的设置与查询：

```bash
systemctl enable ssh      # 开机自启
systemctl disable ssh     # 取消开机自启
systemctl is-enabled ssh  # 查询：enabled / disabled
```

注意区分两个维度：`is-active` 问「现在活着吗」，`is-enabled` 问「下次开机它来吗」——一个是当班状态，一个是排班表，两回事。

> **SRE 贴士**：排障时先 `systemctl status` 看服务是不是 `active (running)`。如果是 `failed`，紧接着 `journalctl -u 服务名 -n 50` 看最近 50 行日志，通常第一行就能看到报错原因。不要只重启服务不看日志，否则同样的故障会重复发生。

<br />

## 13.3 写自己的 service unit

这节解决「我自己的脚本，怎么变成开机自启、崩了自动拉起的正规军」。把脚本注册成系统服务，是 systemd 最实用的能力——跟着做一个真实存在的例子：心跳服务 heartbeat，每 30 秒往日志追加一行「我还活着」，机器上任何时刻 `tail /var/log/heartbeat.log` 都能看到它最近一次报平安的时间。

### 示例：一个简单的监控脚本服务

先写脚本，放在 `/usr/local/bin/heartbeat.sh`（/usr/local/bin 是管理员自装程序的标准位置，见第 4 章 FHS）：

```bash
#!/bin/bash
while true; do
  echo "$(date +%T) heartbeat ok" >> /var/log/heartbeat.log
  sleep 30
done
```

逐行读：`while true; do ... done` 是死循环（语法详见第 14 章）；`date +%T` 生成 `时:分:秒` 格式的当前时间；`>>` 追加重定向，把一行日志追加到文件末尾（不覆盖旧内容）；`sleep 30` 睡 30 秒再转下一圈。

然后给脚本加执行权限：

```bash
chmod +x /usr/local/bin/heartbeat.sh
```

再写 unit 文件 `/etc/systemd/system/heartbeat.service`（真机原样）：

```ini
[Unit]
Description=Heartbeat demo service
After=network.target

[Service]
ExecStart=/usr/local/bin/heartbeat.sh
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

三个段落各管一摊：

- **[Unit]**：元数据与人设。`Description` 是描述（`status` 第一行显示的就是它）；`After=network.target` 表示在网络就绪后再启动本服务——是启动顺序建议，不是强依赖（强依赖要用 `Requires=`）。
- **[Service]**：核心段。`ExecStart` 是启动命令（**必须写绝对路径**，systemd 不帮你找 PATH）；`Restart=on-failure` 表示进程**异常退出**时自动重启——被 kill 干净的正常停止不拉起，崩了才拉起。
- **[Install]**：安装目标。`WantedBy=multi-user.target` 表示被多用户模式「需要」，即开机自启（13.5 讲 target）。

眼尖的话你会发现：真机文件里没有 `Type=`、没有 `User=`，`Restart` 也不是 always。这几个常用指令补在这里，写作时按需取用：

- `Type=simple`：进程启动后立即视为就绪。**不写 Type 时默认就是 simple**，所以真机文件省略了它；另一常见值 `Type=oneshot` 用于跑一次就退出的任务（13.6 会用到）。
- `Restart=always`：无论正常还是异常退出都重启，比 `on-failure` 更激进；配套 `RestartSec=5` 表示重启前先等 5 秒，避免崩溃循环时疯狂重启烧 CPU。
- `User=`：以哪个用户身份运行。不写默认 root（生产上建议改成专用服务账号，见第 6 章最小权限）。

### 注册并启动

写完两个文件，三步上岗。第一步让 systemd 重读 unit 文件，第二部设置开机自启**并**立刻启动（`--now` 是 enable + start 二合一），第三步验证：

```bash
systemctl daemon-reload              # 1. 重读 unit 文件：新写或改过的 unit 必须执行
systemctl enable --now heartbeat     # 2. 开机自启，同时立即启动
systemctl status heartbeat --no-pager -l | head -12    # 3. 验证
```

第三步的真机输出（图 13-2 下半部分）：

```text
● heartbeat.service - Heartbeat demo service
     Loaded: loaded (/etc/systemd/system/heartbeat.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 01:12:31 UTC; 1s ago
 Invocation: 05f07fb00e2d429495d933d633a2ea5e
   Main PID: 2561626 (heartbeat.sh)
      Tasks: 2 (limit: 9551)
     Memory: 580K (peak: 1.7M)
        CPU: 8ms
     CGroup: /system.slice/heartbeat.service
             ├─2561626 /bin/bash /usr/local/bin/heartbeat.sh
             └─2561629 sleep 30
```

![注册并启动 heartbeat 服务的真实过程](/vol1-linux/assets/ch13/02-ch13-custom-service.png)

*图 13-2　`daemon-reload` → `enable --now` → `status` 真实输出：自写的 heartbeat.service 已 active (running) 且 enabled*

对照 13.2 学过的体检报告逐段核对：Loaded 显示 `enabled`（开机自启已排班）；`Active: active (running) since Tue 2026-12-15 01:12:31 UTC; 1s ago`——1 秒前刚拉起，正是 `--now` 干的事；`Main PID: 2561626 (heartbeat.sh)` 是脚本进程；最有信息量的是 CGroup 段的进程树：

```text
├─2561626 /bin/bash /usr/local/bin/heartbeat.sh
└─2561629 sleep 30
```

主进程 bash 在睡觉（sleep 30），30 秒后醒来写一行日志再睡——服务「活着」不等于「忙着」，大部分守护进程的一生都是在打瞌睡。另外注意 Loaded 路径是 `/etc/systemd/system/heartbeat.service`：自己的服务放自己的书架（13.1 的高优先级目录），和 ssh 那种原厂档案区分开。

`daemon-reload` 是新手常忘的一步：改完 unit 文件不执行它，systemd 还按旧配置跑，改动看起来「不生效」。口诀：**unit 文件动了，daemon-reload 跟上；要立即生效，再 restart。**

### 查看服务日志

heartbeat 把日志写进了自己的文件（脚本里 `>> /var/log/heartbeat.log`），用 `tail /var/log/heartbeat.log` 就能看到心跳；但 systemd 管理的服务还有一本统一的流水账——**journal**（由 journald 服务统一收集），查它的命令是 `journalctl`：

```bash
journalctl -u heartbeat -n 50      # 该服务最近 50 行日志
journalctl -u heartbeat -f         # 实时跟踪日志（Ctrl-C 退出）
journalctl -u heartbeat --since "1 hour ago"  # 过去一小时的日志
```

三个参数记牢：`-u` 指定 unit（不加的话是全系统日志，刷起来没完）、`-n N` 只看最近 N 行、`-f`（follow）实时跟踪。拿 ssh 服务来真机演示——看它最近 4 条日志：

```bash
journalctl -u ssh -n 4 --no-pager
```

```text
Dec 15 01:32:58 book sshd-session[2571870]: Accepted publickey for user from 172.16.0.1 port 53792 ssh2: ED25519 SHA256:uzOHS/Ib2luCV7V41eLDYMZWxPBv/Al/iAQGcOH3cyk
Dec 15 01:32:58 book sshd-session[2571870]: pam_unix(sshd:session): session opened for user user(uid=1000) by user(uid=0)
Dec 15 01:33:01 book sshd-session[2571950]: Accepted publickey for user from 172.16.0.1 port 53810 ssh2: ED25519 SHA256:uzOHS/Ib2luCV7V41eLDYMZWxPBv/Al/iAQGcOH3cyk
Dec 15 01:33:01 book sshd-session[2571950]: pam_unix(sshd:session): session opened for user user(uid=1000) by user(uid=0)
```

逐行读：每行开头是「时间 主机 进程[PID]：内容」的固定格式；`sshd-session[2571870]` 是 sshd 为这条 SSH 连接派生的会话进程（13.2 的 CGroup 里预告过）；`Accepted publickey for user from 172.16.0.1` 表示有人用公钥从网关方向登录成功——12.6 说的「云电脑天生就在用密钥登录」，证据就在这里；`pam_unix(...): session opened for user user(uid=1000)` 是登录模块（PAM）确认会话建立，登录的是 uid=1000 的普通用户 user（第 6 章的 uid 知识）。**哪天怀疑有人爆破 SSH，`journalctl -u ssh` 就是第一现场**：一堆 `Failed password` 就是敲门声，配合第 16 章的 fail2ban 自动封禁。

> **警告**：`systemctl stop` 或 `disable` 一个你不了解的系统服务（如 sshd、systemd-journald、dbus），可能让你失去对云电脑的连接，甚至导致系统无法正常启动。只操作自己创建的服务，或明确知道作用的服务。

<br />

## 13.4 常用 unit 管理命令速查

这节是「一台机器上到底装了多少服务」的盘点工具：

```bash
systemctl list-units --type=service --state=running   # 列出正在运行的服务
systemctl list-unit-files --type=service              # 列出所有 service 及开机自启状态
systemctl list-dependencies ssh                       # 显示 ssh 依赖哪些 unit
systemctl show ssh -p MainPID -p SubState             # 只查某个字段，适合脚本
systemctl reset-failed                                # 重置失败状态，清理 failed 标记
```

`list-unit-files` 是「装机清单」：列出所有 service 文件及其开机自启状态。真机上筛出 ssh/nginx/fail2ban 相关的行（`grep` 的用法见第 7 章）：

```bash
systemctl list-unit-files | grep -E "^(ssh|nginx|fail2ban)"
```

```text
fail2ban.service                                                              enabled         enabled
nginx.service                                                                 enabled         enabled
ssh.service                                                                   enabled         enabled
sshd-keygen.service                                                           enabled         enabled
sshd-unix-local@.service                                                      alias           -
sshd-vsock@.service                                                           alias           -
sshd.service                                                                  alias           -
sshd@.service                                                                 indirect        enabled
ssh.socket                                                                    disabled        enabled
sshd-unix-local.socket                                                        generated       -
sshd-vsock.socket                                                             generated       -
ssh-access.target                                                             static          -
```

第二列是开机自启状态，第三列是发行版预设（preset）。几个状态值值得认全：

- `enabled`：开机自启（ssh.service、nginx.service、fail2ban.service）。
- `disabled`：不自启。注意 **ssh.socket 是 disabled**——这不是疏忽：socket 激活的服务不靠「开机自启」上岗，它由 socket 机制按需拉起（13.2 的 TriggeredBy），所以 socket 的自启状态无所谓。
- `alias`：别名，指向另一个 unit（`sshd.service` 是 `ssh.service` 的历史别名，操作谁都是同一个服务）。
- `indirect` / `static`：自身没有 [Install] 段或被别的 unit 间接需要，不能单独 enable，由别人带动（如 `sshd@.service`）。
- `generated`：运行时由其他机制动态生成的 unit，重启可能重建。

`show` 那条值得单独记住：`systemctl show ssh -p MainPID --value` 只吐一个进程号，写监控脚本时比解析 status 文本优雅得多（第 14 章的脚本会用到这个套路）。

<br />

## 13.5 target：系统的「运行级别」

这节解决「开机开到什么程度算完」。systemd 用 `target` 替代传统 SysV init 的运行级别（0~6）：target 是一组服务的集合，开机的过程就是一路走到默认 target。常见 target：

| target | 含义 |
| --- | --- |
| `multi-user.target` | 多用户命令行模式，服务器常态（相当于旧运行级别 3） |
| `graphical.target`  | 图形桌面模式（相当于旧运行级别 5） |
| `rescue.target`     | 救援模式，最小系统，用于修复 |
| `emergency.target`  | 紧急模式，只挂载根文件系统只读 |

查看当前默认 target：

```bash
systemctl get-default
```

服务器上的典型输出：

```text
multi-user.target
```

设置默认 target（改成图形启动）：

```bash
systemctl set-default graphical.target
```

> **SRE 贴士**：服务器通常保持 `multi-user.target`，不需要图形桌面。你的云电脑虽然有桌面 Chromium，但 SSH 管理时后台运行的是多用户模式，服务都挂在这个 target 下——13.3 的 heartbeat 写 `WantedBy=multi-user.target`，就是这个原因。

<br />

## 13.6 timer：systemd 的定时任务

这节解决「定期干活」的另一种姿势。systemd 也能做定时任务，用 `.timer` + `.service` 配对：`.service` 写「干什么」，`.timer` 写「什么时候干」，功能上类似 cron（第 15 章专门讲 cron，两者选其一即可；系统服务类定时任务推荐 systemd timer，因为能统一用 `systemctl`/`journalctl` 管理）。你的云电脑上就有一个现成实例：`hello-tick.timer` + `hello-tick.service`，每 5 分钟执行一次。

简单示例：每小时跑一次 heartbeat 检查。

`/etc/systemd/system/heartbeat-check.service`：

```ini
[Unit]
Description=Hourly heartbeat check

[Service]
Type=oneshot
ExecStart=/usr/local/bin/heartbeat-check.sh
```

`Type=oneshot` 表示「跑一次就退出」，专为定时触发的任务设计——它不常驻，跑完就交卷。

`/etc/systemd/system/heartbeat-check.timer`：

```ini
[Unit]
Description=Run heartbeat check hourly

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

注册并启用：

```bash
systemctl daemon-reload
systemctl enable --now heartbeat-check.timer
```

`--now` 表示启用的同时立即启动（13.3 刚用过）；`Persistent=true` 表示如果机器在触发时关机，开机后补执行一次——凌晨的备份任务不会因为机器半夜重启而漏跑。

查看所有定时器及下次触发时间：

```bash
systemctl list-timers --all
```

systemd timer 和 cron 的选型建议：任务与系统服务强相关、需要随服务一起启停、或日志要统一进 journald，用 systemd timer；简单的脚本定时执行、与系统服务无关，用 cron 更轻量（第 15 章专门讲 cron，两边的语法差异到时见分晓）。

<br />

## 13.7 cgroup：systemd 的资源隔离

这节解决「怎么防住一个失控服务把整机拖垮」。systemd 把每个服务放进一个 **cgroup（control group，控制组）**——内核用来限制和隔离进程组资源使用的机制，相当于给每户装了独立电表：这家用多少电、上限多少，一目了然且互不干扰。

你已经在体检报告里见过它两次：13.2 的 `CGroup: /system.slice/ssh.service`、13.3 的 `CGroup: /system.slice/heartbeat.service`（连同那棵 ├─└─ 进程树）。一个服务不管派生多少进程，都逃不出这个组——这正是「整组管理」的抓手。

cgroup 能限制：

- CPU：`CPUQuota=50%` 限制服务最多占一半 CPU；
- 内存：`MemoryMax=512M` 限制内存上限，超出触发 OOM 杀死（OOM，Out Of Memory，内核在内存告急时的强制杀进程机制，第 9 章提过）；
- 磁盘 I/O：`Weight=500` 调整块设备 I/O 权重。

在 unit 文件里加限制，示例：

```ini
[Service]
ExecStart=/usr/local/bin/heartbeat.sh
CPUQuota=20%
MemoryMax=256M
```

修改后 `systemctl daemon-reload && systemctl restart heartbeat` 即可生效。对 SRE 来说，cgroup 是防止单个服务把整机 CPU、内存吃光的最后一道防线——与其在故障时抢救，不如在上线时就装好电表。

<br />

## 13.8 systemd-analyze：开机性能分析

这节解决「开机慢，慢在谁」。想知道开机慢在哪里，不用猜，用 `systemd-analyze`：

```bash
systemd-analyze blame          # 列出各服务启动耗时，按耗时降序
systemd-analyze critical-chain # 显示启动依赖链，找出拖慢启动的关键路径
```

代表性输出（节选，以你的机器为准）：

```text
         5.234s networking.service
         2.100s ssh.service
         0.800s fail2ban.service
```

如果某个服务启动耗时异常长，就重点优化它；`critical-chain` 会告诉你是哪个依赖在等它。生产环境上线新服务前，跑一次 `blame` 确认不拖慢启动，是好的工程习惯。

<br />

## 13.9 更多常用 unit 指令

在 `[Service]` 段里，除了 `ExecStart` 和 `Restart`，还常用：

| 指令 | 作用 | 示例 |
| --- | --- | --- |
| `ExecStartPre` | 启动主命令前先执行，如建目录、等数据库就绪 | `ExecStartPre=/bin/mkdir -p /run/app` |
| `ExecStartPost` | 主命令启动后再执行 | `ExecStartPost=/bin/ping -c 1 223.5.5.5` |
| `ExecStop` | 服务停止时执行的清理命令 | `ExecStop=/bin/kill -TERM $MAINPID` |
| `WorkingDirectory` | 进程启动时的当前目录 | `WorkingDirectory=/srv/app` |
| `Environment` | 设置环境变量 | `Environment="APP_ENV=prod"` |
| `EnvironmentFile` | 从文件加载环境变量 | `EnvironmentFile=/etc/app/env` |
| `RestartSec` | 重启前等待秒数 | `RestartSec=5` |

`ExecStartPre/Post` 失败会导致服务启动失败，适合做启动前检查；`WorkingDirectory` 建议写绝对路径，避免服务在意外目录下运行找不到文件。

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| systemd | Linux 系统与服务管理器，PID 1，并行启动、按需启动、全面接管服务与日志 |
| unit | service/socket/timer/target/path，`.service` 最常见；原厂 unit 在 `/usr/lib/systemd/system/`，自己的放 `/etc/systemd/system/` |
| systemctl | start/stop/restart/status/enable/disable/is-active/is-enabled，服务全生命周期 |
| status 体检 | Loaded 看档案路径与自启，Active 看当班与起跑时间，TriggeredBy 看触发器（ssh 由 ssh.socket 按需拉起），Main PID 对得上端口表 |
| unit 文件 | [Unit][Service][Install] 三段，`ExecStart` 指命令（绝对路径），`Restart=on-failure/always` 崩溃重启，`Type=oneshot` 跑一次 |
| daemon-reload | 改完 unit 文件必须执行，systemd 才会重读配置；`enable --now` = 自启 + 立即启动 |
| journalctl | `-u` 指服务，`-n` 限行数，`-f` 实时跟踪，`--since` 按时间过滤，服务日志的统一入口 |
| target | multi-user.target 多用户命令行，graphical.target 图形桌面，`get-default/set-default` 查改 |
| timer | 系统级定时任务，OnCalendar 定时，Persistent 补执行，与 cron 按场景选型（第 15 章） |
| cgroup | 每服务一个控制组（独立电表），`CPUQuota`/`MemoryMax` 限资源，防单服务拖垮整机 |
| mask | 强制禁止服务启动，慎用，可能导致依赖服务也无法启动 |

本章讲了「怎么让程序稳定地在后台运行、开机自启、崩溃重启」。下一章（第 14 章《Shell 脚本入门》）我们学习用脚本把零散命令串成可自动化的任务，为第 17 章的综合实战打基础。

---

## 动手练习

在自己的云电脑上完成以下练习。

**练习 1**：确认 1 号进程是 systemd；用 `systemctl status ssh` 查看 ssh 服务状态，写出它的 Active 状态、Main PID 和 TriggeredBy；用 `systemctl is-active ssh` 和 `systemctl is-enabled ssh` 分别查询运行与开机自启状态。

**练习 2**：写一个脚本 `/usr/local/bin/hello-service.sh`，内容是每 10 秒往 `/var/log/hello.log` 追加一行时间戳；编写 `/etc/systemd/system/hello.service` unit 文件，设置 `Restart=always`，执行 `daemon-reload`、`enable --now`，验证 `systemctl status hello` 显示 `active (running)`。

**练习 3**：故意杀掉 hello 服务的主进程（`kill <PID>`），等待 6 秒左右，再 `systemctl status hello`，确认 systemd 自动重启了服务，且 PID 发生了变化。

**练习 4**：用 `journalctl -u hello -n 30` 查看 hello 服务最近日志；再用 `journalctl -u hello -f` 实时跟踪一段日志（Ctrl-C 退出）。

**练习 5**：用 `systemctl disable hello` 取消开机自启，`systemctl is-enabled hello` 确认变为 `disabled`；最后用 `systemctl stop hello` 停止服务，并 `systemctl reset-failed` 清理可能的失败状态。

---

## 参考答案

**答案 1**：

```bash
ps -p 1 -o comm=
systemctl status ssh
systemctl is-active ssh
systemctl is-enabled ssh
```

预期：第一条输出 `systemd`；`status` 中 `Active: active (running)`（真机上 since 一栏是 2026-10-30，说明服务已连续运行很久），Main PID 是 sshd 进程号（真机 1540），TriggeredBy 一栏是 `ssh.socket`；`is-active` 输出 `active`；`is-enabled` 输出 `enabled`。

**答案 2**：

```bash
cat > /usr/local/bin/hello-service.sh <<'EOF'
#!/bin/bash
while true; do
    echo "$(date +%T) hello from systemd" >> /var/log/hello.log
    sleep 10
done
EOF
chmod +x /usr/local/bin/hello-service.sh
```

unit 文件 `/etc/systemd/system/hello.service`：

```ini
[Unit]
Description=Hello systemd service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/hello-service.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
systemctl daemon-reload
systemctl enable --now hello
systemctl status hello
```

**答案 3**：

```bash
PID=$(systemctl show hello -p MainPID --value)
kill $PID
sleep 6
systemctl status hello
```

预期：status 里显示 `Active: active (running)`，且 Main PID 已变成新的进程号，证明 systemd 自动重启了服务（`Restart=always` 在起作用——正常被 kill 也拉起）。

**答案 4**：

```bash
journalctl -u hello -n 30
journalctl -u hello -f
```

第一条输出最近 30 行（格式和 13.3 里 ssh 的日志一样：「时间 主机 进程[PID]：内容」），第二条进入实时跟踪，新日志行会持续打印，Ctrl-C 退出。

**答案 5**：

```bash
systemctl disable hello
systemctl is-enabled hello    # 预期 disabled
systemctl stop hello
systemctl reset-failed
systemctl status hello        # 预期 inactive (dead)
```

关键点：`daemon-reload` 在改完 unit 后必须执行；`Restart=always` 是服务高可靠的基础配置；`journalctl -u` 是排查服务故障的第一入口。
