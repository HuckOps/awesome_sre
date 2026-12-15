---
title: "第 14 章 可用性监控入门：别等用户来报障"
sidebarTitle: "第 14 章 可用性监控"
---

# 第 14 章 可用性监控入门：别等用户来报障

> 卷1 第 17 章你写过一个 check.sh，每 5 分钟检查一次 /health 并把结果落盘——那是「一个脚本」。本章把它升级成「一张监控网」：从用户视角持续探测你的站点，坏了主动喊人，好了通知一声，连「监控自己挂了」都有人管。学完本章，你将拥有三套可上手的监控方案（自建脚本、托管拨测、blackbox_exporter），并掌握告警不烦人的四个手段。

> **本章目标**
> - 能说清黑盒监控与白盒监控的分工，明白本章主角是黑盒、Prometheus 白盒指标留给卷5。
> - 能列出可用性监控必查的四件事：HTTP 可用性、证书有效期、磁盘与内存水位、关键进程存活，并给出各自的探测命令。
> - 能用「cron + monitor.sh + 通知」零依赖地搭起第一档监控：连续 3 次失败才告警、恢复自动通知、日志进 syslog。
> - 能在 UptimeRobot 类托管拨测服务上为站点配置 HTTP 监控与告警渠道。
> - 能读懂 Prometheus blackbox_exporter 的最小配置，知道它与卷5 的分工。
> - 能给监控本身配一道「反向心跳」，防止监控静默失效。
> - 能按「告警五要素」写出一条可操作的告警消息，并用防抖与降噪让告警不变成轰炸。

## 14.1 从「一个脚本」到「一张监控网」

**这一节解决什么问题：check.sh 已经能每 5 分钟检查一次服务，为什么还要学监控？因为「记下来」不等于「喊出来」——没人盯着日志，故障就还是用户先发现。**

回看卷1 17.8.3 节：check.sh 用 `curl` 检查 `http://127.0.0.1/health`，把 OK / FAILED 追加进日志文件。它解决的是「留证据」：事后翻日志，能知道服务什么时候坏过。但它有三个天生的缺口：

1. **没人看等于没看**。日志躺在 `/data/home/logs/` 里，你不去 `tail`，它就只是硬盘上的几个字节。凌晨 3 点 nginx 挂了，check.sh 忠实地记下 FAILED，然后呢？没有然后。
2. **只从机器内部看**。它探的是 `127.0.0.1`——本机回环。DNS 坏了、防火墙挡了、云电脑被暂停了，本机探测照样显示 200，而用户那边早已打不开。
3. **不会喊人**。它没有通知渠道，没有「连续失败才报」的判断，更没有「恢复了说一声」的闭环。

卷0 第 2 章《SRE 工作法简介》讲过：可靠性要翻译成数字（SLO），允许坏多少要有预算（错误预算），出了事要分级响应（P0/P1/P2），而且**好告警必须可操作**——响了就有明确的下一步动作。监控网就是把这套方法论落地的工具：它替你 7×24 小时执行「探测 → 判断 → 告警 → 处置」这个闭环。

```mermaid
flowchart TD
    A["① 采集：定时探测<br/>cron 每 5 分钟跑一次"] --> B["② 判断：和阈值比较<br/>状态码是 200 吗？耗时超 5 秒吗？"]
    B -->|"正常"| C["③ 记录：logger 落 syslog<br/>刷新心跳时间戳"]
    B -->|"连续 N 次异常"| D["④ 告警：邮件 / IM webhook<br/>消息带五要素"]
    D --> E["⑤ 处置：值班人按预案动手"]
    C --> A
    E --> A
```

用一个贯穿本章的类比：**把你的站点想象成一栋楼，监控就是小区的安保体系**。check.sh 是楼道里的一个摄像头（只录像，没人值班看）；一张完整的监控网 = 保安定时巡楼（探测）+ 异常上报（告警）+ 门卫打勾记录（日志）+ 保安自己也要打卡（心跳，14.6 节）。本章后面每一档方案，都是这个类比的一种实现。

### 14.1.1 黑盒与白盒：两种视角

监控分两大视角，术语先给全：

- **黑盒监控（Blackbox Monitoring）**：站在用户视角，从外部探测。不关心进程内部在干什么，只问一句「用户现在能不能正常用？」——像顾客不管后厨，只管外卖到没到、凉没凉。本章的主角。
- **白盒监控（Whitebox Monitoring）**：站在进程内部看指标：每秒多少请求、每个请求多慢、错误率多少、队列积压多深——像骑手自己知道电动车还剩多少电、哪个订单快超时了。这套体系的主角是 Prometheus 指标（把运行数据暴露成 `/metrics` 接口再抓取分析），**卷5《可观测性》会把它讲透**，本章只在 14.3.3 节借用它的一个黑盒组件。

```mermaid
flowchart LR
    U["用户浏览器"] -->|"① DNS 解析"| D["DNS"]
    U -->|"② 建立连接、发起请求"| N["nginx"]
    N --> P["后端进程 / 静态文件"]
    B["黑盒探测：整条链路都走一遍<br/>DNS 坏、网络断、证书过期都能发现"] -.->|从外部看| U
    W["白盒指标：进程内部数据<br/>QPS、耗时、错误率"] -.->|从内部看| P
```

两种视角互相补位，谁也替代不了谁：

| 维度 | 黑盒（本章） | 白盒（卷5） |
| --- | --- | --- |
| 站的位置 | 用户一侧，外部探测 | 进程内部，读指标 |
| 回答的问题 | 「用户还能用吗」 | 「为什么慢、慢在哪」 |
| 典型手段 | curl / 拨测 / blackbox_exporter | /metrics、Prometheus、Grafana |
| 擅长发现 | DNS 故障、证书过期、端口不通、整站 5xx | 错误率爬升、延迟毛刺、容量逼近上限 |
| 天生盲区 | 看不见内部细粒度原因 | 链路断了它自己也不吭声（没人来抓指标） |

一句话分工：**黑盒负责「报丧」，白盒负责「验尸」**。站点打不开，黑盒最先知道；为什么打不开，靠白盒指标和日志（卷1 第 15 章、本卷第 11 章）往下挖。

<br />

## 14.2 监控什么：四件必查的事

**这一节解决什么问题：监控的第一个坑是「不知道盯什么」，要么什么都不盯，要么把几百个指标全盯上。对个人站点和初创团队，先盯死这四件事就够入门。**

**第一件：可用性（Availability）**——服务能不能被正常访问。判定标准两条：状态码对不对、快不快。探测一行命令（本卷第 4 章讲过状态码语义）：

```bash
curl -s -o /dev/null -w "%{http_code} %{time_total}\n" --max-time 10 https://book.example.com/health
```

读法：`%{http_code}` 是状态码（200 算活，5xx 算病，000 = 压根没连上），`%{time_total}` 是整个请求耗时（秒）。**耗时也要定阈值**：状态码 200 但 30 秒才返回，对用户来说等于挂了——常见约定是超过 5 秒按失败算。监控脚本里用 `--max-time 10` 给 curl 一个硬上限，防止探测本身吊死。

「状态码多少算活着」要提前定好判据，别等告警响了才争论：

| 探测结果 | 判定 | 说明 |
| --- | --- | --- |
| 200 / 2xx | 活 | 探测专用路径（如 /health）返回 200 最干净 |
| 301 / 302 | 活（但建议探测最终地址） | 重定向会消耗时间，也可能掩盖配置错误 |
| 404 | 看约定 | 探测的 URL 写错了，属于「监控配置故障」 |
| 5xx | 病 | 服务端出错，进计数 |
| 000 / 超时 | 病 | 没拿到任何响应：连接被拒、DNS 失败、链路断 |

**第二件：证书有效期**——本卷第 5、6 章讲过，Let's Encrypt 证书 90 天一换，靠 certbot 自动续期。但「自动」也可能悄悄坏掉（timer 停了、端口被占、域名解析变了），证书一过期，全站用户看到的就是红叉告警页。所以证书剩余天数本身就是一项监控指标。看服务器上证书的到期时间：

```bash
openssl x509 -enddate -noout -in /etc/letsencrypt/live/book.example.com/cert.pem
```

```text
notAfter=Mar 15 12:00:00 2027 GMT
```

（示例输出，你的环境会略有不同：`notAfter` 就是证书的「保质期至」。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

也可以不登录服务器，从外部直接看站点在用的证书（这正是黑盒视角）：

```bash
openssl s_client -connect book.example.com:443 -servername book.example.com 2>/dev/null | openssl x509 -noout -enddate
```

经验阈值：剩余 **21 天**以下就该提醒（90 天有效期的证书，21 天足够你排查三遍续期为什么没跑）。第 15 章会把它做成独立的 cert-check.sh 专项探测。

**第三件：磁盘与内存水位**——服务「活着」但磁盘写满，日志写不进、数据库锁死，表现和宕机没区别。df 查磁盘（卷1 第 11 章）、free 查内存（卷1 第 9 章）：

```bash
df -h / && free -h
```

你云电脑上这条命令的磁盘部分就是卷1 第 11 章实测过的样子（节选）：

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
```

卷1 第 11 章给过经验阈值：**80% 开始盯，90% 该处理**——这台机器 `/` 94% 就是教科书式的「该处理」档位。监控的意义在于：不是等你哪天顺手敲 `df -h` 才发现，而是它一到 90% 就有人（或脚本）喊你。

**第四件：关键进程存活**——nginx、sshd 这些命根子进程还在不在。卷1 第 13 章的 `systemctl is-active` 一行就能问：

```bash
systemctl is-active nginx ssh
```

输出 `active` 是活着，`failed` / `inactive` 就是出事了。这条是「从机器内部看」，配合第一件的「从外部探」，组成**内外双探**——两个探测点一对照，四种组合直接给出故障方位：

| 公网探测 | 本机探测 | 结论 | 先看哪 |
| --- | --- | --- | --- |
| 200 | 200 | 一切正常 | 无 |
| 000 | 200 | 链路问题（DNS/防火墙/平台） | dig 域名、ufw status、平台状态页 |
| 200 | 000 | 本机服务异常但被缓存/兜底掩盖 | systemctl status nginx |
| 000 | 000 | 服务本身挂了 | systemctl status nginx、journalctl -u nginx |

两个探测点一起看，故障定位就快了。

四件事汇总成一张表：

| 监控项 | 探测命令 | 建议阈值 | 对应的典型故障 |
| --- | --- | --- | --- |
| HTTP 可用性 | `curl -w "%{http_code} %{time_total}"` | 状态码 200；耗时 < 5 秒 | 服务崩溃、5xx、链路中断 |
| 证书有效期 | `openssl x509 -enddate` / `openssl s_client` | 剩余 > 21 天 | 证书过期全站红叉 |
| 磁盘水位 | `df -h` | Use% < 80（90% 告警） | 日志撑爆盘、写不进去 |
| 内存水位 | `free -h` | 可用内存不长期贴地 | 内存耗尽、进程被杀 |
| 进程存活 | `systemctl is-active nginx` | 输出 active | 服务停止、开机自启失效 |

> **SRE 贴士**：四件事的探测成本几乎为零，但很多团队只配了第一件。真实事故里「磁盘写满导致服务假死」「证书忘了续」的出场率一点不比「程序崩溃」低——后两者恰恰是脚本最能替你盯住的。生产 vs 实验室的差别只在阈值严格程度，不在项目清单。

<br />

## 14.3 实现路径：三档方案对照

**这一节解决什么问题：监控工具一大把，从一行 shell 到一整套平台都有——个人学习、个人站点、小团队分别该从哪一档起步？**

按投入成本从低到高，可用的路径有三档：

| 档位 | 方案 | 成本 | 能力 | 适用 |
| --- | --- | --- | --- | --- |
| 一 | cron + 脚本 + 通知 | 零依赖，云电脑/VPS 都能跑 | 探测、防抖、通知、日志全有；但只有你自己这一个探测点 | 学习入门、单机自监控 |
| 二 | 托管拨测服务（UptimeRobot 类） | 注册即用，免费档够个人用 | 厂商替你 7×24 跑，多地探测，天然高可用；只能看外部可达性 | 个人站点、对外小服务 |
| 三 | Prometheus blackbox_exporter | 要自己装和维护 | 探测结果变成指标，可接入告警规则与面板；团队协作友好 | 小团队起步，通往卷5 体系的桥 |

三档对应安保类比里的三种玩法：自己兼职业保安巡楼（一档）、花钱请外包安保公司（二档）、自建安保部并装监控中心（三档）。它们不互斥——第 15 章的实战里我们用「一 + 二」双保险。

### 14.3.1 第一档：cron + 脚本 + 通知（monitor.sh 完整示例）

这一档在卷1 的知识储备上只加三个新东西：**防抖**（连续失败才报）、**恢复通知**、**状态文件**。脚本如下，可直接抄到云电脑上：

```bash
cat > /data/home/monitor.sh << 'EOF'
#!/bin/bash
# monitor.sh —— 黑盒可用性监控：探测 + 防抖 + 恢复通知 + 落日志
set -u

URL="https://8081-agqyv4zlpde5kskpzrvnwjnskm.instabox.tech/health"   # 探测目标（公网视角）
FAIL_N=3                                # 连续失败多少次才告警（防抖阈值）
STATE_DIR="/data/home/monitor"          # 状态目录：计数、标记、心跳时间戳
COUNT_FILE="${STATE_DIR}/book.fail"     # 连续失败计数
DOWN_FLAG="${STATE_DIR}/book.down"      # 「已处于告警状态」标记文件
TS_FILE="${STATE_DIR}/book.ts"          # 心跳时间戳（14.6 节用）

mkdir -p "${STATE_DIR}"
date +%s > "${TS_FILE}"                 # 脚本每跑起来一次，就刷新一次心跳

notify() {
    # 通知统一走这一个出口：先落本地文件，14.4 节把它的内部换成邮件/IM
    echo "[$(date '+%F %T')] $1" >> "${STATE_DIR}/notify.log"
    logger -t monitor -p user.warning "$1"     # 同时进 syslog/journal（卷1 15.10 节）
}

HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "${URL}" 2>/dev/null)
# curl 约定：没拿到任何 HTTP 响应（连不上/超时/DNS 失败）时 %{http_code} 输出 000

if [ "$HTTP_CODE" = "200" ]; then
    logger -t monitor -p user.notice "book OK (HTTP 200)"
    if [ -f "${DOWN_FLAG}" ]; then              # 之前告过警，现在恢复了：必须说一声
        notify "RECOVERED book ${URL} 已恢复（HTTP 200）"
        rm -f "${DOWN_FLAG}" "${COUNT_FILE}"    # 计数与告警状态一并复位
    fi
else
    FAILS=$(cat "${COUNT_FILE}" 2>/dev/null || echo 0)
    FAILS=$((FAILS + 1))
    echo "${FAILS}" > "${COUNT_FILE}"
    logger -t monitor -p user.warning "book FAIL ${FAILS}/${FAIL_N} (HTTP ${HTTP_CODE})"
    if [ "${FAILS}" -ge "${FAIL_N}" ] && [ ! -f "${DOWN_FLAG}" ]; then
        touch "${DOWN_FLAG}"                    # 立标记：同一故障只报一次
        notify "ALERT book DOWN ${URL} 连续 ${FAILS} 次失败（HTTP ${HTTP_CODE}）；下一步：ssh 上去先 curl 本机 /health，再 systemctl status nginx"
    fi
fi
EOF

chmod +x /data/home/monitor.sh
```

逐段拆解关键设计：

- **状态目录 `/data/home/monitor`**：连续失败计数、告警标记、心跳时间戳都要「跨次运行」记住，必须落文件。放在 /data 下，和卷1 的日志目录同一块大盘，避免挤占快满的根分区。
- **防抖**：失败不马上报，先计数。单次探测失败可能只是网络抖了一下（你家的 Wi-Fi 打了个喷嚏），连续 3 次（对应 5 分钟间隔 × 3 = 持续约 15 分钟）才值得喊人。`-ge` 比较、`$(( ))` 算术都是卷1 第 14 章的老朋友。
- **`DOWN_FLAG` 标记**：告警状态只触发一次（`[ ! -f ... ]` 保证），此后每 5 分钟的失败只更新计数与日志，不再重复发通知——这就是 14.5 节要讲的「同一故障收敛成一条」。恢复时检测到标记存在，发恢复通知并复位。
- **notify() 统一出口**：所有「喊人」的动作收敛到一个函数。现在是写文件 + logger，14.4 节只需改函数内部，加一行邮件、一行 webhook，主逻辑一行不动。
- **logger**：把每次探测结果写进系统日志（`-t monitor` 打标签），journalctl 一查便知，这是卷1 15.10 节教过的接法。

手动跑一次，再看日志：

```bash
/data/home/monitor.sh
journalctl -t monitor -n 5 --no-pager
```

```text
Dec 15 11:08:19 book monitor[2792948]: book OK (HTTP 200)
```

（真机输出（book 实测）：`monitor[2792948]` 是进程名与 PID，正文是脚本写的那句探测结果。）

加入 crontab，每 5 分钟一次（五段式写法回扣卷1 第 15 章，追加式写法防止误覆盖已有任务）：

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /data/home/monitor.sh > /dev/null 2>&1") | crontab -
crontab -l
```

```text
0 3 * * * tar -czf /tmp/nightly.tar.gz /data/home/logs
*/5 * * * * /data/home/monitor.sh > /dev/null 2>&1
```

（真机输出（book 实测）：机器此前已有每晨 3 点的打包任务，新条目追加在列表末尾——正是「列表里会多几行」的实景。）

这里 cron 的标准输出直接丢弃（`> /dev/null 2>&1`），因为探测结果已经由 logger 进了 journal、通知进了 notify.log——cron 那封「没人收的邮件」没必要再生成一份（卷1 第 15 章讲过 cron 输出会尝试发本地邮件）。

### 14.3.2 第二档：托管拨测服务（UptimeRobot 类）

**拨测（Dial Testing，业界也叫合成监控 Synthetic Monitoring）**：服务商在自己遍布各地的机房里养了一群「机器人访客」，按你设定的间隔去访问你的 URL，坏了立刻按你选的渠道通知你。相当于雇了一家外包安保公司：你不养保安，但巡楼从没停过。

以 UptimeRobot 为例（同类还有 StatusCake、Uptime Kuma 自建版等，界面会随版本变化，以下为典型流程示例）：

1. **注册账号**：邮箱注册，免费档即可（常见限制：50 个监控项、最小间隔 5 分钟——对个人站点完全够用）。
2. **添加监控**：控制台点 Add New Monitor，类型选 **HTTP(s)**。
3. **填 Friendly Name 和 URL**：名字随意（如 `book-8081`），URL 填你站点的探测地址——云电脑用户就填 8081 发布链接加 `/health`，VPS 用户填 `https://book.example.com/health`。
4. **选监控间隔**：免费档一般 5 分钟起，就选 5 分钟。
5. **配置告警渠道**：Alert Contacts 里加 Email（填你的邮箱）；也可以加 Webhook（14.4 节讲的东西在这里直接能用）。
6. **保存并观察**：监控项列表会出现 Up / Down 状态，Down 时按你设的策略发通知。

有个云电脑特有的教学点：InstaBox 免费档**空闲 30 分钟自动暂停**（卷1 第 1 章）。机器一暂停，公网链接立刻打不开，拨测会老老实实报 Down——这不是误报，是监控如实反映了「这台机器有计划外不可用窗口」。学习期你可以把「机器暂停」当成计划内停机，恢复后确认监控跟着变 Up，顺便验证了一遍「恢复通知」的闭环。

托管拨测还有个容易忽略的能力：**多地探测**。付费档可以选「从北京、上海、法兰克福同时拨测」，任一节点失败即告警。多地同时失败 ≈ 你的服务真挂了；只有单地失败 ≈ 那条链路抖了。这就是「同一故障收敛」的另一种表达：探测点越多，单点误报越容易过滤——第一档方案只有你一个探测点，这正是它和二档最本质的差距。

> **SRE 贴士**：拨测节点大多在境外，如果你的站点用户主要在国内，境外「绿」不代表国内用户体验好（运营商链路、备案拦截都可能在境内出问题）。正式业务要选带国内拨测点的服务，或自建一档监控做补充。生产 vs 实验室的区别：实验室一个探测点就够，生产至少要「用户所在地 + 机房本地」两个视角。

### 14.3.3 第三档：Prometheus blackbox_exporter 入门

第三档借用 **Prometheus**（一个开源的指标采集与告警系统，卷5 的主角）生态里的一个黑盒工具：**blackbox_exporter**——exporter（导出器）指「把探测/采集结果翻译成 Prometheus 指标格式的小程序」。它自己就是个探测器：Prometheus 定期告诉它「去探这个目标」，它探完把结果以指标形式交回。

两个核心概念，入门只用到这些：

- **探测模块（module）**：一份「怎么探」的说明书——用什么协议（http/tcp/icmp）、超时多久、哪些状态码算成功。最常用的是 `http_2xx`：发 HTTP GET，返回 2xx 就算探活成功。
- **probe（探测）接口**：blackbox_exporter 暴露一个 HTTP 接口，`?target=被测地址&module=模块名`，访问一次就探一次。

```mermaid
flowchart LR
    P["Prometheus<br/>按固定间隔来抓指标"] -->|"把 target 塞进参数<br/>module = http_2xx"| B["blackbox_exporter<br/>监听本机 9115 端口"]
    B -->|"HTTP GET 探测"| T["被监控目标<br/>https://book.example.com/health"]
    B -->|"probe_success、probe_duration_seconds<br/>等指标交回"| P
```

最小可用配置两份。第一份 `/etc/blackbox_exporter/blackbox.yml`（探测模块定义）：

```yaml
modules:
  http_2xx:
    prober: http            # 用 HTTP 协议探测
    timeout: 5s             # 超过 5 秒按失败算（对应 14.2 的耗时阈值）
    http:
      preferred_ip_protocol: "ip4"   # 优先走 IPv4，避免环境不支持 v6 时误报
```

第二份是 Prometheus 的抓取段 `/etc/prometheus/prometheus.yml`（只列相关片段）：

```yaml
scrape_configs:
  - job_name: "blackbox-book"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - https://book.example.com/health    # 要探测的 URL 写在这里
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target           # 把 URL 传给 probe 接口的 target 参数
      - source_labels: [__param_target]
        target_label: instance                 # 指标上打个 instance 标签，方便区分目标
      - target_label: __address__
        replacement: 127.0.0.1:9115            # 真正被抓取的地址：本机 blackbox_exporter
```

relabel 三行是这套配置里唯一的「咒语」，含义就一句：把列表里的 URL 转交给 blackbox_exporter 的 probe 参数，真正的抓取对象是本机 9115。装好并启动后，先别急着开 Prometheus，**手工验证探测接口**：

```bash
curl -s "http://127.0.0.1:9115/probe?target=https://book.example.com/health&module=http_2xx" | grep -E "^probe_(success|duration_seconds)"
```

```text
probe_duration_seconds 0.082
probe_success 1
```

（示例输出，你的环境会略有不同：`probe_success 1` = 探活成功，`0` = 失败；duration 是本次探测耗时。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

**与卷5 的分工**：本章只把 blackbox_exporter 当「带 API 的拨测器」用——配好模块、能探、能看 probe_success。至于这些指标怎么配告警规则（比如「probe_success == 0 持续 5 分钟就发 P0」）、怎么做面板、Prometheus 自身怎么部署运维，全留给卷5《可观测性》讲透。本章会用、卷5 讲深，两卷接力。

> **SRE 贴士**：接 Prometheus 之前先手工 curl 一次 probe 接口，是排障纪律：探测失败时，先分清是「目标真挂了」还是「blackbox_exporter 自己没起来」。生产 vs 实验室对照：实验室里 blackbox_exporter 和 Prometheus 常装在同一台机器；生产上一般分开部署，prometheus.yml 里的 replacement 就要写成 exporter 的真实地址而非 127.0.0.1。

<br />

## 14.4 告警渠道与告警消息

**这一节解决什么问题：监控发现了故障，喊人的「嗓子」从哪来？邮件和 IM webhook 是两个零成本起步的渠道，但消息写不清楚等于白喊。**

### 14.4.1 邮件：SMTP 脚本

**SMTP（Simple Mail Transfer Protocol，简单邮件传输协议）**是发邮件的标准协议。Linux 上一条命令发邮件的轻量做法是 msmtp（把邮件交给你的邮箱服务商代发）。安装：

```bash
apt install -y msmtp msmtp-mta
```

写配置 `/etc/msmtprc`（示例以某邮箱服务商为例，host / 端口 / 授权码按你的服务商后台为准；授权码在邮箱设置里单独生成，不是登录密码）：

```text
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        /var/log/msmtp.log

account        default
host           smtp.example.com        # 示例：换成你的服务商 SMTP 地址
port           587
from           alert@example.com       # 发件人（你的邮箱）
user           alert@example.com
password       授权码                   # 邮箱后台生成的授权码
```

```bash
chmod 600 /etc/msmtprc
```

逐项读一遍配置：`auth on` 开启认证，`tls on` 强制加密传输（明文发邮件等于把授权码广播出去），`tls_trust_file` 指定系统 CA 证书束用于校验服务器身份，`host/port 587` 是 SMTP 提交邮件的标准端口，`from` 是发件人地址，`user/password` 是登录凭据。`logfile` 把每次发信记录落盘——排「为什么信没发出去」时第一现场就在这。`600` 不能省：这个文件里躺着能冒充你发信的凭据。发一封测试信（`-t` 表示收件人从信头读取）：

```bash
printf 'To: admin@example.com\nSubject: monitor test\n\n这是一封监控测试邮件。\n' | msmtp -t
```

跑通后，把 14.3.1 脚本里 `notify()` 的内部补上发信动作（伪示意，实际内容压缩成一行放入脚本即可）：

```bash
printf 'To: admin@example.com\nSubject: [ALERT] book DOWN\n\nbook.example.com 探测连续 3 次失败（HTTP 000）。先 curl 本机 /health，再 systemctl status nginx。\n' | msmtp -t
```

### 14.4.2 IM 通知：webhook 一行命令

**webhook（网络钩子）**：出事时主动向一个预先登记的 URL POST 一条 HTTP 请求——相当于跟 IM 群说「留个门铃，出事我按一下」。企业微信、钉钉、飞书、Slack 的群机器人都会给你一个带 token 的专属 webhook 地址（在群机器人设置里生成；本章示例统一写作 `https://example.com/webhook/book-alert`，用时换成你自己的）。推一条文字消息就是一行 curl：

```bash
curl -s -H "Content-Type: application/json" -d '{"msgtype":"text","text":{"content":"[ALERT] book.example.com 探测连续 3 次失败（HTTP 000），先查 nginx 状态"}}' https://example.com/webhook/book-alert
```

（示例输出各家不同：企业微信返回 `{"errcode":0,"errmsg":"ok"}` 即送达。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

把这一行加进 `notify()`，告警就直达手机弹窗——比邮件快，代价是更容易吵到你，所以 14.5 节的降噪功夫必须跟上。

> **警告**：webhook 地址里那串 token 就是密码：拿到它的人可以随时向你的群发任意消息，钓鱼链接、假故障通告都能塞进来。因此：脚本里引用 webhook 时把所在文件权限设为 600；发帖求助、截图演示前先打码；token 疑似泄露立刻在群机器人设置里作废重生成。

### 14.4.3 告警消息五要素：让告警「可操作」

卷0 第 2 章说过，好告警的标准是**可操作**：响了就有明确动作。落到消息文案上，一条合格的告警要说清五件事：

| 要素 | 回答的问题 | 示例 |
| --- | --- | --- |
| 谁 | 哪个监控项/站点 | book.example.com（8081 拨测） |
| 哪台 | 哪台机器/哪个 URL | https://book.example.com/health |
| 什么指标 | 坏成什么样 | HTTP 000（连接超时），连续 3 次失败 |
| 多久了 | 持续多长时间 | 从 09:05 起持续约 15 分钟 |
| 先看哪 | 下一步动作 | 先 curl 本机 /health，再 systemctl status nginx |

对照着看两条消息，差距一目了然：

```text
坏消息：book 挂了！！！
好消息：[ALERT] book.example.com 探测连续 3 次失败（HTTP 000，09:05 起约 15 分钟）。
        下一步：ssh 上去先 curl http://127.0.0.1/health 区分服务/链路，再 systemctl status nginx。
```

「多久了」从哪来？监控脚本自己知道：5 分钟一次 × 连续 3 次 = 至少持续 10~15 分钟。把首次失败的时间也记进状态文件，消息里就能带出来。「先看哪」来自你对故障树的设计（本章 14.7 节的「内外双探」就是一个最简单的决策树）。

<br />

## 14.5 防抖与降噪：别把狼来了演成连续剧

**这一节解决什么问题：告警太多和没有告警一样危险——人被轰炸三轮后，会条件反射地忽略所有告警，真故障就被淹没在里面。**

卷0 第 2 章点名过最坏的告警类型：「响完自己好的狼来了」。治理它有一套组合拳，前两招 monitor.sh 已经用上了，这里串成完整的方法论：

1. **连续失败才报（防抖）**：瞬时抖动不算故障。5 分钟探测间隔下连续 3 次失败才告警，能滤掉绝大多数网络毛刺。代价是告警延迟 10~15 分钟——对个人站点完全可接受；要求秒级响应的 P0 服务才需要缩短到 1~2 次，那是卷5/卷6 的议题。
2. **恢复也通知**：故障要有始有终。值班的人看到「ALERT」后最焦虑的问题是「现在好了吗」，一条「RECOVERED」胜过十次手工探测。这也是闭环：每条告警最终都有下文，而不是石沉大海。
3. **同一故障收敛成一条**：机器坏了 2 小时，5 分钟一次探测 = 24 次失败。如果每次都发通知，就是轰炸。`DOWN_FLAG` 标记让同一故障只发一条 ALERT，恢复时发一条 RECOVERED，中间的失败只进日志。
4. **告警必须带下一步动作**：14.4.3 的五要素，尤其是「先看哪」。

降噪参数再往上一层，就是卷0 第 2 章的**告警分级**：不同级别的故障，容忍的抖动次数、打扰的渠道本该不同。给个人和小团队的一张参考表：

| 级别 | 典型场景 | 连续失败次数 | 渠道 | 响应预期 |
| --- | --- | --- | --- | --- |
| P0 | 全站探测失败（公网+本机都挂） | 2 次 | 电话/IM 弹窗 | 半小时内动手 |
| P1 | 单点故障、证书剩余 < 21 天 | 3 次 | IM 群 | 工作时间内处理 |
| P2 | 磁盘 80% 预警、心跳延迟 | 1 次（阈值型，天然稳定） | 邮件日报 | 不急，攒着一起修 |

探测间隔本身也是权衡：间隔越短，发现故障越快，但探测流量与误报概率越大。个人站点 5 分钟是甜点区；15 分钟能再省一半打扰但故障「带伤运行」的时间变长；1 分钟只留给 P0 级的核心服务。**先定分级，再定参数**，参数就有了讲道理的依据。

把 monitor.sh 的行为画成状态机，防抖与收敛的逻辑一目了然：

```mermaid
stateDiagram-v2
    [*] --> NORMAL : 监控启动
    NORMAL --> FAILING : 探测失败，计数 +1（静默）
    FAILING --> FAILING : 继续失败，继续计数
    FAILING --> NORMAL : 中途恢复，计数清零
    FAILING --> ALERTING : 连续失败达到 N 次，发一条 ALERT
    ALERTING --> ALERTING : 仍失败（只记日志，不再打扰）
    ALERTING --> NORMAL : 探测恢复，发 RECOVERED 并复位
```

> **警告**：告警轰炸比没有告警更危险，这就是卷0 第 2 章讲的「狼来了效应」。人对重复且无动作的刺激会迅速脱敏——第三次「假警报」之后，第四条真告警在手机上的待遇和前几条不会有区别。给告警降噪不是锦上添花，是告警系统能活下来的前提：**宁可漏一次抖动，不要耗尽别人的信任**。

<br />

## 14.6 心跳监控：监控脚本自己也会死

**这一节解决什么问题：cron 停了、脚本被误删、机器假死——监控静默失效时，你以为是「没故障」，其实是「没人查」。怎么让监控的失效本身也被告知？**

这是监控的经典盲区：监控网自己也是程序，也会死，而且它死的时候最不引人注意——「没消息」从此有了两种含义。安保类比里这是「保安也会病倒」：所以正规安保公司要求保安**定时打卡**，打卡中断，监控中心先怀疑保安出事，而不是大楼没事。

术语叫**心跳（Heartbeat）**，实现叫**反向心跳**：被监控的脚本每次成功运行都写一个时间戳（「我还活着」的打卡记录），另一个独立的 cron 检查这个时间戳是否过期——超过 15 分钟没打卡，就告警「监控本身失联」。注意关键设计：**检查者和被检查者必须是两个独立的东西**（不同的 cron 条目、不同的脚本），否则一死俱死，等于没查。

monitor.sh 里已经埋好了打卡动作：每次运行开头 `date +%s > "${TS_FILE}"`。现在补上检查者：

```bash
cat > /data/home/check_heartbeat.sh << 'EOF'
#!/bin/bash
# check_heartbeat.sh —— 反向心跳：检查监控脚本本身是否失联
set -u

TS_FILE="/data/home/monitor/book.ts"
MAX_AGE=900                      # 900 秒 = 15 分钟（5 分钟探测间隔 × 3）

now=$(date +%s)
last=$(cat "${TS_FILE}" 2>/dev/null || echo 0)
age=$((now - last))

if [ "${age}" -gt "${MAX_AGE}" ]; then
    logger -t monitor -p user.err "monitor heartbeat STALE：${age} 秒未刷新，监控本身可能已失联"
    # 同样可以接邮件/IM 通知，五要素照写：
    # 谁：monitor.sh 心跳 | 哪台：book | 指标：时间戳 ${age} 秒未更新
    # 多久了：$((${age}/60)) 分钟 | 先看哪：crontab -l 与 journalctl -t monitor
fi
EOF

chmod +x /data/home/check_heartbeat.sh
```

放进 crontab——注意它和 monitor.sh 是**两条独立任务**：

```bash
(crontab -l 2>/dev/null; echo "*/10 * * * * /data/home/check_heartbeat.sh > /dev/null 2>&1") | crontab -
```

验证手法（故障演习思想，14.7 节正式讲）：把 `/data/home/monitor/book.ts` 的内容改成一个很旧的时间戳，手动跑一次 check_heartbeat.sh，journalctl 里应能看到 STALE 告警。

```bash
echo 1000000000 > /data/home/monitor/book.ts
/data/home/check_heartbeat.sh
journalctl -t monitor -n 3 --no-pager
```

```text
Dec 15 11:08:19 book monitor[2792948]: book OK (HTTP 200)
Dec 15 11:08:20 book monitor[2792963]: monitor heartbeat STALE：797332900 秒未刷新，监控本身可能已失联
```

（真机输出（book 实测）：journalctl 还带出了前一行的 OK 记录；秒数取决于你机器的当前时间与伪造的时间戳之差。）

顺带一提：卷1 第 13 章你亲手建过 heartbeat.service（每 30 秒往 /var/log/heartbeat.log 写一行）——那是正向心跳的演示；本节的反向心跳是它的镜像用法。而第二档托管拨测天然没有这个盲区（服务商保证自己活着），这正是「自建 + 托管」双保险的又一条理由，第 15 章会直接用上。

心跳的价值用一个时间线看得最清楚。假设 cron 在 09:00 被误杀（比如一次失控的清理脚本删了 crontab），站点在 09:40 真的挂了：

```text
09:00  cron 失效，monitor.sh 从此不再运行          ← 监控静默死亡
09:40  nginx 崩溃，站点真的打不开
10:10  用户报障，你才发现                          ← 没有心跳的结局
-----  对照：装了反向心跳（10 分钟查一次，阈值 15 分钟）
09:00  cron 失效，book.ts 停止刷新
09:15  check_heartbeat.sh 发现时间戳已 15 分钟未更新
       → STALE 告警：「监控本身可能已失联」         ← 比故障早 55 分钟发现问题
09:40  nginx 崩溃前，你已经在排查 cron 为什么死了
```

没有心跳，你损失的是 09:40 到 10:10 的故障发现时间，外加「排查时还不知道监控也死了」的双重迷雾；有心跳，监控死亡这件事本身提前报警。**监控系统最重要的指标是它自己的存活**——这条时间线值得贴在运维笔记第一页。

> **SRE 贴士**：凡是「靠它来发现问题」的东西——监控脚本、备份任务、续期 timer——都值得配一道反向心跳。判断标准一句话：**它死了谁会发现？如果答案是「没人」，就给它补打卡**。

<br />

## 14.7 实战主线：给 book 的 8081 站点配齐监控

**这一节解决什么问题：把本章所有零件装到你自己的云电脑上——5 分钟探测、连续 3 次失败发通知、恢复通知、反向心跳，一次配齐并可复抄到任何机器。**

目标站点是卷1 第 17 章发布过的 8081 站点（公网链接 `https://8081-agqyv4zlpde5kskpzrvnwjnskm.instabox.tech`，卷1 实测），探测它的 `/health`（该路径返回 `{"status":"ok","service":"book-web"}`，卷1 第 17 章实测）。四步走：

**第一步：部署脚本**。14.3.1 的 monitor.sh 原样抄入 `/data/home/monitor.sh`（它探测的 URL 正是 8081 公网链接的 /health），手动跑一次确认 journal 里有 `book OK (HTTP 200)`、`/data/home/monitor/` 下三个状态文件已生成。

**第二步：注册两条 cron**（探测 + 反向心跳）：

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /data/home/monitor.sh > /dev/null 2>&1") | crontab -
(crontab -l 2>/dev/null; echo "*/10 * * * * /data/home/check_heartbeat.sh > /dev/null 2>&1") | crontab -
crontab -l
```

**第三步：接入通知**。按 14.4 节把 `notify()` 换成你的邮件或 IM webhook（有群就优先 IM，手机弹窗最快）。

**第四步：故障演习**——监控上线必须演习一次，否则你只是「相信它能用」：

```bash
systemctl stop nginx        # ① 制造故障（自己的演示机，随时能恢复）
sleep 60 && /data/home/monitor.sh   # ② 手动加速跑（代替等 cron），计数 1
sleep 60 && /data/home/monitor.sh   # ③ 计数 2
sleep 60 && /data/home/monitor.sh   # ④ 计数 3 → 触发 ALERT
cat /data/home/monitor/notify.log   # ⑤ 确认收到一条（且只有一条）告警
systemctl start nginx       # ⑥ 修复
/data/home/monitor.sh       # ⑦ 触发 RECOVERED
```

```text
[2026-12-15 11:09:37] ALERT book DOWN https://8081-agqyv4zlpde5kskpzrvnwjnskm.instabox.tech/health 连续 3 次失败（HTTP 502）；下一步：ssh 上去先 curl 本机 /health，再 systemctl status nginx
[2026-12-15 11:09:39] RECOVERED book https://8081-agqyv4zlpde5kskpzrvnwjnskm.instabox.tech/health 已恢复（HTTP 200）
```

（真机输出（book 实测）：URL 以你的发布链接为准，时间以你演习时刻为准，ALERT/RECOVERED 两行结构与设计完全一致；这台云电脑上 nginx 停止后，公网探测实测是平台网关代答的 HTTP 502 而非 000——000 对应机器暂停/链路整体不可达，公网 + 本机对照见下文。）

演习时顺便做一个有价值的对照实验：nginx 停掉后，公网 URL 探测失败，此时在机器上再探一下本机 `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8081/health`——也会失败（服务真挂了）。而如果 nginx 正常但平台链路断了，公网探测 000、本机探测 200。公网 + 本机两个探测点一对照，「服务坏了」还是「链路坏了」一秒分清——这正是 14.2 节「内外双探」的落地。

两件收尾事项：

- **验收自查**：crontab -l 里有两条任务；journalctl -t monitor 里每 5 分钟一条 OK；stop nginx 演习能收到恰好一条 ALERT + 一条 RECOVERED；心跳文件 15 分钟内必有刷新。
- **配完不响的快速排查**（三查顺序）：① cron 跑了吗——journalctl 里有没有 monitor 的探测记录；② 通知通道通吗——手动调一次 notify 里的邮件/webhook 命令，看回包；③ 判断逻辑对吗——把 FAIL_N 临时改成 1 再演习一次，跑完改回来。三层各查一处，比在脚本里盲改快得多。
- **别忘了云电脑的脾气**：空闲 30 分钟自动暂停，暂停期间探测全部失败。学习期要么把演习安排在机器活跃时段，要么在告警消息里加一句备注「InstaBox 免费档可能有计划内暂停」，避免自己被自己误报训练脱敏。

> **SRE 贴士**：这套 monitor.sh 是「一台机器自监控」的起点，模板可直接复用：改 URL、改 FAIL_N、换 notify 内部，五分钟就能给一个新站点配好。等站点多了（第 15 章 VPS + 云电脑两台起步），一档看「机器视角」、二档拨测看「用户视角」，双保险各司其职。

跑通这套监控后，你在 14.2 节学过的另外三件事（证书、磁盘、进程）也可以按同一个模板扩进脚本：每个探测项一个独立的状态文件，同一个 notify() 出口——脚本会慢慢长成一个属于你自己的监控工具箱，这正是很多团队自研监控的真实起点。

<br />

## 14.8 本章小结

- 监控的完整闭环是「采集 → 判断 → 告警 → 处置」，check.sh 只做了采集与记录；没有通知与闭环的日志，等于没有监控。
- 黑盒监控从用户视角探测整条链路（本章主角），白盒监控看进程内部指标（Prometheus 体系，卷5 讲透）；黑盒负责报丧，白盒负责验尸。
- 可用性监控四件事：HTTP 状态码与耗时、证书剩余有效期（21 天预警）、磁盘与内存水位（80% 盯、90% 动）、关键进程 `systemctl is-active`；公网 + 本机双探可秒分「服务坏」与「链路坏」。
- 三档实现路径：cron+脚本+通知（零依赖）、托管拨测（外包保安）、blackbox_exporter（自建监控中心）；monitor.sh 的三大设计是防抖计数、DOWN_FLAG 收敛、notify() 统一出口。
- 告警渠道：SMTP 邮件（msmtp）与 IM webhook（一行 curl）零成本起步；告警消息五要素——谁、哪台、什么指标、多久了、先看哪。
- 防噪四招：连续失败才报、恢复也通知、同一故障只报一条、告警必带下一步动作；告警轰炸比没有告警更危险。
- 反向心跳防「监控静默失效」：被监控者打卡，独立的检查者查卡，15 分钟没打卡就告警；凡是「负责发现问题」的东西都该有这道保险。
- 监控不是装完就结束的软件，而是一套要演习、要调参、要维护的流程：上线必演习（stop/start 一轮）、告警必复盘、阈值随业务长大而调整。
- 下一章（第 15 章）把本章的监控方案作为「阶段六」装进真实 VPS：cron 脚本 + 托管拨测双保险，外加证书到期专项探测。

## 14.9 动手练习

1. **动手**：按 14.7 节给 book 的 8081 站点配齐监控（monitor.sh + 两条 cron + 通知），完成一次 stop/start nginx 故障演习，把 notify.log 和 journalctl -t monitor 的关键行整理进你的运维笔记，并回答：演习中 ALERT 为什么只有一条而不是三条？
2. **概念**：各举两个「只有黑盒能发现」和「只有白盒能发现」的问题实例，并说明：如果站点只配了本机探测（127.0.0.1），公网链路上哪种故障会被完全漏掉？
3. **思考**：假设你的监控一周响了 50 次，其中 47 次自己恢复。按卷0 第 2 章「好告警可操作」的标准，这套监控已经出什么问题了？给出至少三条具体的治理动作（提示：从防抖阈值、探测点数量、告警分级 P0/P1/P2 三个方向想）。

