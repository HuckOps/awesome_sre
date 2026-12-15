---
title: "第 8 章 数据库监控与告警"
sidebarTitle: "第 8 章 数据库监控"
---

# 第 8 章 数据库监控与告警

> 卷 2 第 14 章你给站点配过一张监控网：探测、防抖、告警、心跳，一套闭环走完。本章把同一张网搬到数据库上——数据是业务的最后底线，库坏了比站点坏了更难恢复，所以数据库的监控要比 nginx 更早配、盯得更细。学完本章，你会得到一份「数据库版四件事」的指标清单、一份可以直接抄走的 db-check.sh，以及第三档 Prometheus mysqld_exporter 的入门配置。

> **本章目标**
> - 能把卷 2 第 14 章的「可用性监控四件事」翻译成数据库版：活着吗、连得上吗、撑得住吗、复制跟得上吗。
> - 会用 mysqladmin ping 与 SHOW GLOBAL STATUS 采集核心指标：Threads_connected、Max_used_connections、Slow_queries、Questions。
> - 会用 SHOW VARIABLES LIKE 'max_connections' 查连接上限，并计算连接数水位（已用/上限百分比）。
> - 会检查数据目录所在分区的磁盘水位，并按版本正确设置 binlog 保留期。
> - 会采集主从延迟（Seconds_Behind_Source）与备份新鲜度这两条「时间型」指标。
> - 能用「cron + db-check.sh」零依赖搭起第一档数据库监控，并说清第二档（云监控/托管拨测）、第三档（mysqld_exporter）各自补什么。
> - 能按「每条告警带下一步动作」的思路给数据库定一套阈值表，并用防抖与收敛避免告警轰炸。

## 8.1 数据库版「四件事」

**这一节解决什么问题：卷 2 第 14 章的四件事是给站点设计的，直接照搬到数据库会漏掉最要命的东西——数据库的故障模式和 Web 服务不一样，监控项必须重新翻译一遍。**

先复述卷 2 第 14 章那四件事：HTTP 可用性（状态码与耗时）、证书有效期、磁盘与内存水位、关键进程存活。它们回答的都是同一个问题：**「用户现在还能用吗」**。

数据库的问题要换一种问法，因为它坐在整条链路的最里层。nginx 挂了，用户看到报错页；数据库挂了，用户看到的也是报错页——但两者的恶化过程完全不同：站点故障多半是「啪一下挂了」，数据库的很多故障是「慢性病」，磁盘慢慢涨、连接慢慢涨、主从延迟慢慢拉开，**在崩溃前很久就把信号递到你手上了**。所以数据库监控比站点监控更值钱——前提是你知道盯哪几个数字。

把卷 2 第 14 章的四件事逐条翻译成数据库版：HTTP 可用性 → **① 活着吗**（进程在不在、能不能应答）；端口与链路通不通 → **② 连得上吗**（应用能不能建立连接）；磁盘与内存水位 → **③ 撑得住吗**（连接数水位 + 磁盘水位）；站点版没有、数据库独有的 → **④ 复制跟得上吗**（主从延迟）。四件事画成一张地图：

```mermaid
flowchart TD
    A["数据库监控四件事"] --> B["① 活着吗<br/>mysqladmin ping"]
    A --> C["② 连得上吗<br/>连接失败数与报错"]
    A --> D["③ 撑得住吗<br/>连接数水位 + 磁盘水位"]
    A --> E["④ 复制跟得上吗<br/>Seconds_Behind_Source"]
```

用一个贯穿本章的类比：**数据库是仓库里的账本（本卷的主类比），而数据库监控就是给仓库配的一间「体检中心」**——定期把脉（活着吗）、测血压（连接数水位）、量腰围（磁盘水位）、核对分店抄账进度（复制延迟）、检查保险柜里备份账本的新旧（备份新鲜度）。体检报告上的每个数字都要有「正常范围」，超了就标异常、给复查建议——这正是 8.6 节告警阈值的雏形。后面每一节，都是体检中心里的一张表格。

还有一条兜底项：**备份新鲜度**。第 4 章教过怎么备份，但备份任务自己也可能静默失败——「最后一次成功备份是多久以前」本身就是一条必须监控的指标（8.4.2 节）。四件事加兜底，汇成一张总表：

| 监控项 | 一句话问法 | 探测命令/指标 | 典型故障 |
| --- | --- | --- | --- |
| 活着吗 | 进程还在吗 | `mysqladmin ping` | 进程崩溃、被 OOM 杀掉 |
| 连得上吗 | 应用连得上吗 | ping 的返回码与报错 | 连接打满、配置错误 |
| 撑得住吗（连接） | 余量还有多少 | Threads_connected / max_connections | Too many connections |
| 撑得住吗（磁盘） | 盘还能写吗 | `df -h` 数据目录所在分区 | 磁盘写满、库锁死 |
| 复制跟得上吗 | 从库落后多少 | Seconds_Behind_Source | 从库数据陈旧 |
| 备份新鲜度（兜底） | 备份多久没跑了 | 备份文件 mtime | 备份任务静默失败 |

> **SRE 贴士**：站点监控里磁盘水位是「第三件事」，到数据库这里地位要往前提——数据库是这台机器上唯一「明知会持续变大、还必须一直写」的东西。卷 1 第 11 章给过通用水位线：80% 开始盯、90% 必须处理；数据库的分区建议把告警线提到 85%，宁可提前吵你，不要事到临头挤在 97% 时救火。

<br />

## 8.2 指标逐个讲：把脉、数连接、看增速

**这一节解决什么问题：监控的第一个坑是「不知道盯什么」。这一节把数据库最核心的几个指标逐个讲透：每个指标是什么、怎么采、输出怎么读、数值到多少该皱眉。**

### 8.2.1 mysqladmin ping：给数据库把个脉

「活着吗」最轻量的探测工具是 **mysqladmin**（MySQL/MariaDB 自带的管理命令行）的 ping 子命令——像医生把脉，一下就知道有没有。Debian 上装完 MariaDB 后，root 默认走 unix_socket 认证，本机以 root 身份执行不需要密码（如果你的环境设过密码，加 `-p` 交互输入）：

```bash
mysqladmin ping
```

```text
mysqld is alive
```

读法：`mysqld is alive` 表示数据库守护进程（mysqld，MariaDB 的服务进程也叫这个名字）活着且能应答。但这条命令真正的价值不在这一行字，而在**返回码**：活着返回 0，死了返回非 0——脚本里一行就能当探测器用。

再看死了时的样子（动手前确认这是你自己的实验机，看完记得把服务启回来）：

```bash
systemctl stop mariadb
mysqladmin ping; echo "exit=$?"
systemctl start mariadb
```

```text
mysqladmin: connect to server at 'localhost' failed
error: 'Can't connect to local MySQL server through socket '/run/mysqld/mysqld.sock' (2)'
Check that mysqld is running and that the socket: '/run/mysqld/mysqld.sock' exists!
exit=1
```

读法：连不上本机 socket，报错刷屏，返回码 1。`exit=1` 就是 db-check.sh 里 `if ! mysqladmin ping` 判断的依据——文字给人看，返回码给脚本看，这是卷 1 第 14 章讲过的老规矩。

（示例输出，你的环境会略有不同：socket 路径随发行版与配置而异，Debian 上常见 `/run/mysqld/mysqld.sock`。）

<!-- TODO-VERIFY: mysqladmin ping -->

### 8.2.2 SHOW GLOBAL STATUS：数据库的体检表

**干什么**：ping 只回答「活没活」，要看「忙不忙、累不累」，得读状态计数器。**SHOW GLOBAL STATUS** 是数据库的「体检表」，几百个累计计数器都在里面。别全读，精确点名关键的几项：

```sql
SHOW GLOBAL STATUS
  WHERE Variable_name IN ('Threads_connected', 'Max_used_connections',
                          'Slow_queries', 'Questions', 'Uptime');
```

```text
+----------------------+---------+
| Variable_name        | Value   |
+----------------------+---------+
| Max_used_connections | 87      |
| Questions            | 1234567 |
| Slow_queries         | 342     |
| Threads_connected    | 12      |
| Uptime               | 86400   |
+----------------------+---------+
```

读法逐项过（数值是示例，你的库会完全不同）：

- **Threads_connected**：当前打开的连接数——现在有多少个「客户」正占着窗口。
- **Max_used_connections**：本次启动以来连接数的峰值——最高峰时挤到过多少人。它是判断「上限定得够不够」的关键：峰值逼近上限，说明 max_connections 该调，或者应用的连接池该管了。
- **Slow_queries**：累计慢查询（Slow Query，执行时长超过 long_query_time 门槛的语句，常见默认 10 秒）的次数。注意它是「自启动以来的累计值」——绝对值意义不大，**增速**才有意义（8.6 节细讲）。
- **Questions**：累计处理过的语句数——QPS 估算的原材料。
- **Uptime**：本次启动以来的秒数——所有「每秒平均值」的分母。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: mysql -e "SHOW GLOBAL STATUS WHERE Variable_name IN ('Threads_connected','Max_used_connections','Slow_queries','Questions','Uptime');" -->

### 8.2.3 QPS 估算：Questions 与 Uptime 的除法

**干什么**：有了 Questions 和 Uptime，最常用的性能指标 **QPS（Queries Per Second，每秒查询数）**就能自己算了，不用装任何工具：

```text
平均 QPS = Questions ÷ Uptime
```

拿 8.2.2 的示例数算：1234567 ÷ 86400 ≈ 14.3——这台库自启动以来平均每秒处理 14 条语句。

但「自启动以来平均」有个天生盲区：**平均值会把峰值抹平**。就像用「日均收入」判断日子好不好过，看不出哪天大促、哪天发不出工资。所以监控里更要紧的是**瞬时/区间 QPS**：隔 60 秒采两次 Questions，相减再除以 60，db-check.sh 里就是把每次采样落日志，攒出一条自己能回看的时间线。体检类比：体检量的是**当场**血压，不是「这一年的平均血压」——平均只适合看长期趋势，发现毛刺得靠密集采样。

### 8.2.4 max_connections 与连接数水位

**干什么**：光知道「现在 12 个连接」说明不了什么——12 个算多算少，得先知道**上限**是多少。上限是系统变量（Variables，与 Status 相对：Status 是「跑出来的数」，Variables 是「配置好的数」），用 SHOW VARIABLES 查：

```sql
SHOW VARIABLES LIKE 'max_connections';
```

```text
+-----------------+-------+
| Variable_name   | Value |
+-----------------+-------+
| max_connections | 151   |
+-----------------+-------+
```

读法：这台库最多允许 151 个并发连接（常见默认值 151；个别老版本是 100，以你手上的库为准）。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: mysql -e "SHOW VARIABLES LIKE 'max_connections';" -->

有了上限，就能算出本章最重要的一个百分比——**连接数水位**：`连接数水位 = Threads_connected ÷ max_connections × 100%`。示例：Threads_connected = 121、max_connections = 151，水位 ≈ 80%——按 8.6 节的阈值，这就该告警了。直观的对照线：< 60% 绿灯正常；60%~80% 黄灯，盯紧增速、查是谁在涨；≥ 80% 橙灯，告警并动手排查（8.6 节的动作清单）。

为什么连接数水位是「先行指标」？因为连接打满的那一刻，数据库**还活着**——ping 照样返回 alive，只是所有新连接都被拒之门外，报错 `Too many connections`（错误码 1040），应用全面报错。用四件事的语言说：**「活着吗」的答案是「活着」，「连得上吗」的答案却变成了「连不上」**。水位从 60% 爬到 100% 通常要几分钟到几天，这就是体检的意义：血压 140/90 还没晕倒，但已经该复查了。

> **SRE 贴士**：Max_used_connections 有个坑——**数据库一重启就清零**。想看「历史最高水位」，靠库自己是记不住的，只能靠监控脚本持续采样落日志。生产 vs 实验室：实验室里你随时能进去敲一把 SHOW，生产数据库的每一笔「历史峰值」都来自监控采集——这正是 8.5 节 db-check.sh 把每次采样写进 syslog 的原因。

<br />

## 8.3 磁盘水位与 binlog 保留期

**这一节解决什么问题：数据库的磁盘和普通机器不一样——它肚子里有一个「自己会长大的东西」叫 binlog，光看 df 不够，还得管住它的保留期，否则盘迟早被流水账吃光。**

### 8.3.1 先搞清楚：你的库住在哪个分区

数据库的库表文件都躺在数据目录（**datadir**）里。监控磁盘水位的第一步不是看 df，而是先问清楚「我的库住在哪」：

```sql
SELECT @@datadir;
```

```text
+-----------------+
| @@datadir       |
+-----------------+
| /var/lib/mysql/ |
+-----------------+
```

（示例输出，你的环境会略有不同：安装时改过 datadir 的以实际为准。）

<!-- TODO-VERIFY: mysql -e "SELECT @@datadir;" -->

然后 df 盯**这个分区**（卷 1 第 11 章的水位线：80% 开始盯、90% 必须处理）。看一个扎心的真实例子——卷 1 第 11 章实测过 book 云电脑的根分区：

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
```

如果这台机器上装了 MariaDB 且 datadir 用默认的 /var/lib/mysql，那你的库就住在一条 94% 的分区上——数据库监控的第一课：**先搞清楚自己的库住在哪个分区、那个分区多满**，而不是笼统地看「服务器磁盘」。生产上一般把 datadir 放独立大盘（如 /data），分区小、独享、涨跌看得清。

### 8.3.2 binlog：一本不会自动撕页的流水账

**binlog（Binary Log，二进制日志）**是数据库的「流水日记」：每一次数据变更都被追加记录进去。它不是可有可无的日志——主从复制靠它把主库的改动搬给从库（第 7 章），数据恢复也靠它重放变更。问题在于：这本流水账**默认不会自动撕页**，会一直长下去。看看它实际占了多少：

```bash
du -sh /var/lib/mysql/
```

```text
1.1G    /var/lib/mysql/
```

（示例输出，你的环境会略有不同：binlog 文件名字形如 mariadb-bin.000001 或 binlog.000001，就躺在 datadir 里，`ls -lh` 一眼可见大小。）

<!-- TODO-VERIFY: du -sh /var/lib/mysql/ -->

控制它长多高的，是「保留期」参数：过了期的旧 binlog 会被自动清掉。这里必须如实处理一个历史遗留：**这套参数有两代，你的库认哪一代取决于版本**。

```sql
SHOW VARIABLES LIKE '%expire_logs%';
```

```text
+----------------------------+---------+
| Variable_name              | Value   |
+----------------------------+---------+
| binlog_expire_logs_seconds | 2592000 |
| expire_logs_days           | 0       |
+----------------------------+---------+
```

（示例输出，你的环境会略有不同：MariaDB 与 MySQL 各版本返回的变量集不同，以你手上的库为准。）

<!-- TODO-VERIFY: mysql -e "SHOW VARIABLES LIKE '%expire_logs%';" -->

两代参数的差异如实列一张表：

| 参数 | 单位 | 时代 | 备注 |
| --- | --- | --- | --- |
| expire_logs_days | 天 | 老牌参数，MySQL 5.x 时代的主力；MariaDB 各版本一直在用 | 0 = 永不自动清理 |
| binlog_expire_logs_seconds | 秒 | MySQL 5.7.11 引入，8.0 成为主力；MariaDB 10.6.1 起也支持 | 默认 2592000 秒 = 30 天 |

三条如实相告的经验：

1. 两代参数功能相同、单位不同，**先 SHOW VARIABLES 摸清你的版本认哪个**，再动手设置；
2. MySQL 8.0 里把两个参数同时设成非 0 值会直接报错，官方推荐只用「秒」版；
3. 别照抄网上的 my.cnf——抄到一个你的版本不存在的参数，轻则警告，重则重启起不来，比不清理糟糕得多。

保留 7 天的设置示例（my.cnf）：

```ini
[mysqld]
# 新参数按秒：604800 = 7 天
binlog_expire_logs_seconds = 604800
# 老版本不认识上面的参数时，改用天：
# expire_logs_days = 7
```

不想重启、想立刻生效，用 SET GLOBAL 动态改（老版本等价写法是 `SET GLOBAL expire_logs_days = 7;`）：

```sql
SET GLOBAL binlog_expire_logs_seconds = 604800;
```

> **警告**：binlog 占用失控时，**永远不要手动 rm 删 binlog 文件**——从库会因此断流（第 7 章），基于 binlog 的恢复会缺页（本卷容灾章节）。清理只走两条正路：保留期参数自动过期，或 PURGE BINARY LOGS 命令。

> **SRE 贴士**：df 只告诉你「分区涨了」，du 与 datadir 里的 `ls -lh` 才告诉你「是谁涨的」。数据库分区异常增长的常见嫌疑人按出场率排：binlog（保留期没设或没生效）、慢查询日志（开着没轮转）、错误日志刷屏、超大表暴涨。排查顺序照这个来，通常两分钟内锁定真凶。

<br />

## 8.4 两条「时间型」指标：复制延迟与备份新鲜度

**这一节解决什么问题：前面盯的都是「量」，这一节盯「时间」——从库落后了多少秒、最后一次备份是多久以前。这两条指标的特殊之处：数值本身正常与否，取决于业务能容忍多旧的数据。**

### 8.4.1 Seconds_Behind_Source：主从延迟

回扣第 7 章：主从复制的一句话原理是「主库把每次变更写进 binlog，从库拉过去重放一遍」。**复制延迟（Replication Lag）**就是从库的重放进度落后主库多少秒：

```mermaid
flowchart LR
    A["主库<br/>提交变更"] -->|"① 写进 binlog"| B["binlog 流水账"]
    B -->|"② IO 线程拉取"| C["从库 relay log<br/>中转流水账"]
    C -->|"③ SQL 线程重放"| D["从库数据<br/>逐渐追平"]
    E["延迟 = ③ 落后 ① 多少秒<br/>Seconds_Behind_Source"] -.-> D
```

采集命令本身一行——但字段名和命令名有**版本差异**，如实列出来：

| 版本 | 命令 | 字段名 |
| --- | --- | --- |
| MariaDB、MySQL 8.0.22 之前 | SHOW SLAVE STATUS | Seconds_Behind_Master |
| MySQL 8.0.22 及以后 | SHOW REPLICA STATUS | Seconds_Behind_Source |

（8.0 起官方把 SLAVE/MASTER 术语换成 REPLICA/SOURCE，老写法多数版本仍兼容，但新文档与新版本以 REPLICA 为准。）在从库上执行：

```sql
SHOW SLAVE STATUS\G
```

```text
*************************** 1. row ***************************
               Slave_IO_State: Waiting for master to send event
                  Master_Host: 203.0.113.10
              Slave_IO_Running: Yes
             Slave_SQL_Running: Yes
        Seconds_Behind_Master: 0
```

读法（`\\G` 把一行行竖排，方便看长结果）：

- `Seconds_Behind_Master: 0`——从库已追平主库，这是健康态；
- 数值 > 0——落后了多少秒，超过业务容忍度（8.6 节给的建议阈值是 60 秒）就告警；
- **NULL——复制线程根本没跑起来**，这是最容易被误读的状态：NULL 不是「很快追上」，是「压根没在追」。看到 NULL 先看 Slave_IO_Running / Slave_SQL_Running 是不是 Yes、Last_IO_Error 里写了什么。

（示例输出，你的环境会略有不同：单机没配复制时这条命令返回空。）

<!-- TODO-VERIFY: mysql -e "SHOW SLAVE STATUS\\G" -->

采集脚本里取这个值的一行写法（字段名按你的版本替换成 Seconds_Behind_Source）：

```bash
mysql -e "SHOW SLAVE STATUS\\G" | grep -i "Seconds_Behind" | awk '{print $2}'
```

> **SRE 贴士**：给「复制延迟」设告警时，把 NULL 也当故障算——判断逻辑写成「延迟 > 60 秒，**或取不到值**就告警」。只判数值不判 NULL 的监控，在线程断掉的那一刻恰好失明，而这正是最需要它喊人的时刻。

### 8.4.2 备份新鲜度：最后一次「打卡」是多久前

第 4 章的备份脚本给备份文件名带了日期（形如 book-2026-12-15.sql.gz）——文件名的日期就是备份的新鲜度标签，连文件都不用打开，看修改时间（mtime）就行：

```bash
ls -lt /data/backup/*.sql.gz | head -3
```

```text
-rw-r--r-- 1 root root 1.2M Dec 15 03:00 book-2026-12-15.sql.gz
-rw-r--r-- 1 root root 1.2M Dec 14 03:00 book-2026-12-14.sql.gz
-rw-r--r-- 1 root root 1.2M Dec 13 03:00 book-2026-12-13.sql.gz
```

（示例输出，你的环境会略有不同：目录与文件名以你第 4 章备份脚本的实际配置为准。）

<!-- TODO-VERIFY: ls -lt /data/backup/*.sql.gz | head -3 -->

读法：最新一份是今天 03:00 生成的。如果现在已是下午三点，列表里最新的还是昨天的文件——备份任务已经静默失败了 12 小时，而没有任何人报错。给备份定的新鲜度标准：**每天备份一次的库，最新备份文件的 mtime 超过 24 小时就告警**。换个视角看：备份新鲜度其实是**备份任务的心跳**——备份任务每成功跑一次，就把备份文件的 mtime「打卡」刷新一次，监控查的是这张卡，和 8.7 节「监控脚本自己的心跳」是同一个思想的两处应用。

脚本友好的判断写法用 find：`-mmin -1440` 表示「最近 1440 分钟（24 小时）内修改过」——有输出就是新鲜的，空输出就该喊人了：

```bash
find /data/backup -name '*.sql.gz' -mmin -1440 | head -1
```

<br />

## 8.5 实现路径：三档方案对照

**这一节解决什么问题：数据库监控工具一大把，从一段 shell 到一整套平台都有——个人学习、单机站点、小团队分别该从哪一档起步？**

按投入成本从低到高，可用的路径有三档（体例对齐卷 2 第 14 章）：

| 档位 | 方案 | 成本 | 能力 | 适用 |
| --- | --- | --- | --- | --- |
| 一 | cron + db-check.sh + 通知 | 零依赖，有数据库的机器都能跑 | 把脉、水位、延迟、备份新鲜度全可查；单机视角 | 学习入门、单机自监控 |
| 二 | 云监控 / 托管拨测 | 注册即用 | 厂商代跑、多地探测、云数据库自带全套指标与告警规则 | 云上的数据库、对外服务 |
| 三 | Prometheus mysqld_exporter | 要自己装和维护 | 几百个指标变成时序数据，可画图、可配告警规则 | 小团队起步，通往卷5 的桥 |

三档对应体检类比的三种玩法：自己照着体检表逐项测（一档）、花钱买年度体检套餐由机构包办（二档）、住进配了监护仪的病房（三档）。它们不互斥，生产上常见「一 + 二」或「二 + 三」组合。

### 8.5.1 第一档：cron + db-check.sh（完整可抄）

这一档在卷 1 的知识储备上不引入任何新依赖：采集用 mysqladmin 和 SHOW GLOBAL STATUS，防抖用计数文件，落日志用 logger（卷 1 15.10 节），定时用 cron（卷 1 第 15 章的五段式表达式）。脚本如下：

```bash
cat > /data/home/db-check.sh << 'EOF'
#!/bin/bash
# db-check.sh —— 数据库自监控：把脉 + 连接水位 + 备份新鲜度 + 防抖告警
set -u

MYSQL="mysql"                                # MariaDB/MySQL 客户端
FAIL_N=3                                     # 连续失败多少次才告警（防抖）
CONN_WARN=80                                 # 连接数水位告警线（百分比）
BACKUP_DIR="/data/backup"                    # 备份目录（以你的实际目录为准）
BACKUP_MAX_AGE=1440                          # 备份新鲜度：1440 分钟 = 24 小时
STATE_DIR="/data/home/dbmon"                 # 状态目录：计数、标记、心跳
mkdir -p "${STATE_DIR}"
date +%s > "${STATE_DIR}/db.ts"              # 反向心跳打卡（8.7 节）

notify() {
    echo "[$(date '+%F %T')] $1" >> "${STATE_DIR}/notify.log"
    logger -t dbmon -p user.warning "$1"     # 统一出口：落 syslog/journal
}

get()    { ${MYSQL} -N -e "SHOW GLOBAL STATUS LIKE '$1';" 2>/dev/null | awk '{print $2}'; }
getvar() { ${MYSQL} -N -e "SHOW VARIABLES LIKE '$1';"     2>/dev/null | awk '{print $2}'; }

# ① 活着吗：mysqladmin ping，失败防抖计数
if ! mysqladmin ping > /dev/null 2>&1; then
    FAILS=$(cat "${STATE_DIR}/ping.fail" 2>/dev/null || echo 0)
    FAILS=$((FAILS + 1))
    echo "${FAILS}" > "${STATE_DIR}/ping.fail"
    logger -t dbmon -p user.warning "db ping FAIL ${FAILS}/${FAIL_N}"
    if [ "${FAILS}" -ge "${FAIL_N}" ] && [ ! -f "${STATE_DIR}/ping.down" ]; then
        touch "${STATE_DIR}/ping.down"
        notify "ALERT 数据库 ping 连续 ${FAILS} 次失败；下一步：systemctl status mariadb，再看 journalctl -u mariadb 最后 50 行"
    fi
    exit 0                                  # 都连不上了，后面的指标无从谈起
fi

logger -t dbmon -p user.notice "db ping OK"

# 恢复复位：之前告过警，现在 ping 通了
if [ -f "${STATE_DIR}/ping.down" ]; then
    notify "RECOVERED 数据库 ping 已恢复"
    rm -f "${STATE_DIR}/ping.down" "${STATE_DIR}/ping.fail"
fi

# ② 采集关键计数器，算连接数水位
TC=$(get Threads_connected)                  # 当前连接数
MX=$(get Max_used_connections)               # 本次启动以来峰值
SQ=$(get Slow_queries)                       # 累计慢查询
QS=$(get Questions)                          # 累计语句数
MAXC=$(getvar max_connections)               # 连接上限

if [ -n "${TC}" ] && [ -n "${MAXC}" ] && [ "${MAXC}" -gt 0 ]; then
    PCT=$((TC * 100 / MAXC))
    logger -t dbmon -p user.notice "db stats: conn=${TC}/${MAXC} (${PCT}%) peak=${MX} slow=${SQ} questions=${QS}"
    if [ "${PCT}" -ge "${CONN_WARN}" ] && [ ! -f "${STATE_DIR}/conn.down" ]; then
        touch "${STATE_DIR}/conn.down"
        notify "ALERT 连接数水位 ${PCT}%（${TC}/${MAXC}，阈值 ${CONN_WARN}%）；下一步：mysql -e 'SHOW PROCESSLIST' 看谁占着连接"
    fi
    if [ "${PCT}" -lt "${CONN_WARN}" ] && [ -f "${STATE_DIR}/conn.down" ]; then
        notify "RECOVERED 连接数水位回落到 ${PCT}%"
        rm -f "${STATE_DIR}/conn.down"
    fi
fi

# ③ 备份新鲜度：24 小时内有没有新备份
if [ -d "${BACKUP_DIR}" ]; then
    if [ -z "$(find "${BACKUP_DIR}" -name '*.sql.gz' -mmin -"${BACKUP_MAX_AGE}" 2>/dev/null | head -1)" ]; then
        if [ ! -f "${STATE_DIR}/backup.stale" ]; then
            touch "${STATE_DIR}/backup.stale"
            notify "ALERT 备份超过 24 小时未更新（${BACKUP_DIR}）；下一步：查备份任务的 cron 与日志，手动补跑一次"
        fi
    else
        if [ -f "${STATE_DIR}/backup.stale" ]; then
            rm -f "${STATE_DIR}/backup.stale"
            notify "RECOVERED 备份已恢复更新"
        fi
    fi
fi
EOF

chmod +x /data/home/db-check.sh
```

逐段拆解关键设计（对照卷 2 第 14 章 monitor.sh，你会发现是同一副骨架）：

- **状态目录与标记文件**：`/data/home/dbmon` 里的失败计数、`ping.down`/`conn.down`/`backup.stale` 三张标记都要「跨次运行」记住，必须落文件；标记让同一故障只发一条 ALERT、恢复时补一条 RECOVERED，中间的失败只进日志。
- **防抖**：ping 失败不马上报，连续 3 次（5 分钟间隔 × 3 ≈ 持续 15 分钟）才值得喊人——滤掉「重启了半分钟」这类瞬时抖动。
- **notify() 统一出口**：现在写文件 + logger，接邮件或 IM webhook 时只改这个函数内部（卷 2 第 14 章 14.4 节）。
- **`exit 0` 的讲究**：ping 都不通时不再往下采——数据库没起来，SHOW 一切都是徒劳；而三条检查各自独立，往模板里加 8.4.1 节的延迟检查、加磁盘检查，都是复制一段 if 的事。

手动跑一次，看日志：

```bash
/data/home/db-check.sh
journalctl -t dbmon -n 5 --no-pager
```

```text
Dec 15 09:05:00 book dbmon[31200]: db ping OK
Dec 15 09:05:00 book dbmon[31200]: db stats: conn=12/151 (7%) peak=87 slow=342 questions=1234567
```

（示例输出，你的环境会略有不同：`dbmon[31200]` 是进程标签与 PID，数值取决于你的库。）

<!-- TODO-VERIFY: journalctl -t dbmon -n 5 --no-pager -->

加入 crontab，每 5 分钟一次（五段式 `*/5` 回扣卷 1 第 15 章；追加式写法防止覆盖已有任务）：

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /data/home/db-check.sh > /dev/null 2>&1") | crontab -
crontab -l
```

```text
*/5 * * * * /data/home/db-check.sh > /dev/null 2>&1
```

（示例输出，你的环境会略有不同：之前加过 monitor.sh、check_heartbeat.sh 的话，列表里会多几行。）

<!-- TODO-VERIFY: crontab -l -->

标准输出丢弃（`> /dev/null 2>&1`）的理由与卷 2 第 14 章一致：探测结果已经由 logger 进了 journal、告警进了 notify.log，cron 那封「没人收的邮件」没必要再生成一份。

### 8.5.2 第二档：云监控与托管拨测

**拨测（Dial Testing，卷 2 第 14 章讲过）**搬过来就能用，但要分两种情况：**云上的托管数据库**（各云厂商的 RDS 类产品）自带监控台，连接数、磁盘、QPS、主从延迟全是现成曲线，控制台里配一条「连接数 > 80% 持续 5 分钟就通知」的告警规则即可——相当于买好「年度体检套餐」，你不写脚本，厂商的探针替你采，这也是选托管数据库的最大红利之一。**自建数据库**（VPS 上的 MariaDB）没有厂商控制台，退而求其次用托管拨测服务盯 **3306 端口的 TCP 可达性**（多数拨测服务都支持 TCP 类型监控项）——但它只能回答「端口通不通」，回答不了「水位多高、延迟多大」。

所以二档最实用的姿势是**与一档搭配**：托管拨测从外面看「端口还通吗」，db-check.sh 从里面看「撑得住吗、跟得上吗」——内外双探的组合，卷 2 第 14 章 14.2 节讲过同样的道理。

### 8.5.3 第三档：Prometheus mysqld_exporter 入门

第三档借用 Prometheus 生态里的 **mysqld_exporter**（导出器：把数据库内部状态翻译成 Prometheus 指标格式的小程序）。卷 2 第 14 章的 blackbox_exporter 是它的「黑盒兄弟」，从外面探测；mysqld_exporter 是白盒——拿一个专用账号连进数据库，定期执行 SHOW 命令，把几百个状态变量变成 `/metrics` 接口上的指标：

```mermaid
flowchart LR
    P["Prometheus<br/>按固定间隔抓取"] -->|"把 127.0.0.1:9104<br/>当抓取目标"| E["mysqld_exporter<br/>监听本机 9104"]
    E -->|"用专用账号执行<br/>SHOW 命令读状态"| D["MySQL / MariaDB"]
    E -->|"状态变量翻译成<br/>mysql_* 指标交回"| P
```

最小可用配置三份。第一份，建一个**专用监控账号**（权限只给「读状态」所需的最小集，且限定只能本机连——第 5 章数据库加固的同款思路）：

```sql
CREATE USER 'exporter'@'127.0.0.1' IDENTIFIED BY '一串长随机密码';
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'127.0.0.1';
FLUSH PRIVILEGES;
```

第二份，exporter 的连接配置 `/etc/mysqld_exporter/.my.cnf`（告诉它用哪个账号连库；建好立刻 `chmod 600`——这个文件里躺着能连库的凭据，理由与卷 2 第 14 章保护 webhook token 完全相同）：

```ini
[client]
user=exporter
password=一串长随机密码
host=127.0.0.1
```

```bash
chmod 600 /etc/mysqld_exporter/.my.cnf
```

第三份，Prometheus 的抓取段 `/etc/prometheus/prometheus.yml`（只列相关片段）：

```yaml
scrape_configs:
  - job_name: "mysql-book"
    static_configs:
      - targets: ["127.0.0.1:9104"]    # mysqld_exporter 的地址与端口
```

装好启动后，**先别急着开 Prometheus，手工验证一次**（卷 2 第 14 章的排障纪律）：

```bash
curl -s http://127.0.0.1:9104/metrics | grep -E "^mysql_up|^mysql_global_status_threads_connected"
```

```text
mysql_global_status_threads_connected 12
mysql_up 1
```

读法：`mysql_up 1` = exporter 连得上数据库（0 = 连不上，先查账号与 .my.cnf）；`threads_connected` 就是你已经认识的 Threads_connected——指标名换了马甲，含义原封不动。

（示例输出，你的环境会略有不同：数值取决于你的库当时的状态。）

<!-- TODO-VERIFY: curl -s http://127.0.0.1:9104/metrics | grep -E "^mysql_up" -->

**与卷5 的分工**：本章只把 mysqld_exporter 用到「指标能被抓到、肉眼能 grep」为止；Prometheus 怎么部署、告警规则怎么写（比如「mysql_up == 0 持续 5 分钟发 P0」）、Grafana 面板怎么搭，全留给卷5《可观测性》讲透。本章会用，卷5 讲深，两卷接力。

> **SRE 贴士**：生产 vs 实验室的差别又在这里出现——实验室里 mysqld_exporter 和数据库装同一台机（127.0.0.1 最稳，连账号都限定了 host）；生产上通常分机部署，账号的 host 限定、`bind-address`、防火墙三处都要跟着改，缺一处就是「连接被拒」的排障练习题。

<br />

## 8.6 告警阈值思路：每条告警带下一步动作

**这一节解决什么问题：指标采上来了，数字到多少才算「有事」？阈值拍脑袋定，要么天天误报，要么出了事才知道。这一节给一张能直接抄的思路表，并且回到卷 0 第 2 章那条铁律：好告警必须可操作——响了就有明确的下一步动作。**

先把四件事加兜底的阈值思路列成表。注意「下一步动作」一列不是装饰——卷 0 第 2 章定义过，没有下一步动作的告警不是告警，是噪音：

| 监控项 | 建议阈值 | 为什么是这个数 | 告警里的下一步动作 |
| --- | --- | --- | --- |
| 连接数水位 | ≥ 80% | 峰值逼近上限时，新连接随时被拒 | `SHOW PROCESSLIST` 看谁占着连接；查应用连接池是否泄漏 |
| 主从延迟 | > 60 秒 | 读从库的业务已可能读到旧数据 | 先看 IO/SQL 线程是否断（Last_IO_Error），再看从库负载 |
| 慢查询增速 | 较前 7 天均值明显抬升（如翻倍） | 绝对值无意义，增速才说明「新出了问题」 | 拉 pt-query-digest 榜单，找新上榜的 SQL |
| 磁盘水位 | ≥ 85% | 比通用的 90% 线更严（卷 1 第 11 章），数据库容不得临时抱佛脚 | 先查 binlog 占用与保留期，再归档或扩容 |
| 备份新鲜度 | 最新备份 mtime > 24 小时 | 备份任务静默失败的最直接证据 | 查备份 cron 与日志，手动补跑一次并抽验可恢复 |

三个阈值的设计思路展开说：

- **连接数 80%**：这个数不是抄来的，是留余量留出来的——告警要发生在「新连接被拒」之前，给排查留出时间。更稳的做法是先跑一周采集（db-check.sh 的日志正好用上），看真实日常峰值，把告警线定在「日常峰值 × 1.5」附近，再按业务增长逐步收紧。
- **复制延迟 60 秒**：本质是个业务问题——读从库的业务能容忍多旧的数据？60 秒是入门安全的默认值；要求更强的实时性的业务，阈值就要相应收紧，而不是照抄这张表。
- **慢查询增速**：Slow_queries 是自启动以来的累计值，所以「今天新增 = 今天末计数 − 昨天末计数」；拿今天新增与过去 7 天的日均新增比，明显抬升（比如翻倍）才算异常——绝对数量毫无意义：跑了一年的库累计十万次慢查询可能风平浪静，刚上线的库累计五十次可能已经出了大事。

告警消息本身，照抄卷 2 第 14 章 14.4.3 节的五要素（谁、哪台、什么指标、多久了、先看哪），数据库版长这样：

```text
ALERT book 数据库 连接数水位 82%（124/151，阈值 80%，09:05 起持续约 10 分钟）。
下一步：mysql -e 'SHOW PROCESSLIST' 看谁占着连接，重点看 Sleep 时间过长的和单个应用暴涨的。
```

**慢查询周报**：Slow_queries 只有个数，没有内容；想知道「哪条 SQL 在烧时间」，把慢查询日志喂给 **pt-query-digest**（Percona Toolkit 套件里的慢日志分析器），它会输出一份按总耗时排序的「最烧时间 SQL 榜单」。周报就出这份榜单：每周一拉一次，看榜首有没有新面孔——比读一万行日志现实得多。慢查询日志怎么开、SQL 怎么优化，是本卷慢查询章节的主题，这里只负责把它放进监控视野。

> **警告**：数据库指标天然比站点多，最容易犯的错误是「每项都设阈值、每条都发通知」——三天之后，所有人看到数据库告警一律已读不回，这就是卷 0 第 2 章点名的「狼来了效应」。卷 2 第 14 章 14.5 节的降噪三招在数据库告警上一条都不能省：ping 失败走防抖（连续 3 次），水位类走标记文件（同一故障只报一条），恢复必须补一条 RECOVERED。宁可少设两条告警，不要把告警频道养成噪音频道。

<br />

## 8.7 心跳自监控：监控脚本自己也会死

**这一节解决什么问题：db-check.sh 本身也会死——cron 停了、脚本被误删、机器假死。监控静默失效时，你以为是「数据库没事」，其实是「没人查」。卷 2 第 14 章的反向心跳在这里原样复用。**

卷 2 第 14 章 14.6 节立过规矩：**检查者和被检查者必须是两个独立的东西**（不同的脚本、不同的 cron 条目），否则一死俱死，等于没查。db-check.sh 已经埋好了打卡动作——每次运行开头 `date +%s > "${STATE_DIR}/db.ts"`。现在补上独立的检查者：

```bash
cat > /data/home/check_dbmon_heartbeat.sh << 'EOF'
#!/bin/bash
# check_dbmon_heartbeat.sh —— 反向心跳：检查数据库监控脚本本身是否失联
set -u
TS_FILE="/data/home/dbmon/db.ts"
MAX_AGE=900                                  # 900 秒 = 15 分钟（5 分钟间隔 × 3）
now=$(date +%s)
last=$(cat "${TS_FILE}" 2>/dev/null || echo 0)
age=$((now - last))
if [ "${age}" -gt "${MAX_AGE}" ]; then
    logger -t dbmon -p user.err "dbmon heartbeat STALE：${age} 秒未刷新，数据库监控本身可能已失联"
fi
EOF

chmod +x /data/home/check_dbmon_heartbeat.sh
(crontab -l 2>/dev/null; echo "*/10 * * * * /data/home/check_dbmon_heartbeat.sh > /dev/null 2>&1") | crontab -
```

它和 db-check.sh 是**两条独立 cron 任务**——db-check.sh 死了，check_dbmon_heartbeat.sh 照样每 10 分钟查一次卡，发现超过 15 分钟没打卡就落一条 STALE 进 journal，通知渠道照旧接在后面。

价值用一条时间线说明（详细版在卷 2 第 14 章 14.6 节）：cron 在 09:00 被一次误操作的清理脚本删掉，数据库在 09:40 真崩了——没有心跳，你 10:10 被用户报障叫醒，还要先纳闷「监控怎么没响」；有了心跳，09:15 你就收到「dbmon 心跳失联」，比数据库崩溃还早 25 分钟开始排查 cron。把本章的监控点再盘一遍，你会发现「心跳」无处不在：db-check.sh 给数据库把脉，check_dbmon_heartbeat.sh 给 db-check.sh 把脉，备份新鲜度检查给备份任务把脉——**凡是「靠它来发现问题」的东西，自己都要有一张被查的卡**。

> **SRE 贴士**：搭完这一章，你的 crontab 里应该有三条数据库相关任务（db-check.sh、check_dbmon_heartbeat.sh，加上第 4 章的备份任务）。把它们抄进运维笔记的「机器清单」，并给每条标注「它死了谁会发现」——答案是「没人」的那条，就是下一张要补的卡。

<br />

## 8.8 本章小结

- 数据库版四件事：活着吗（mysqladmin ping）、连得上吗（ping 返回码与报错）、撑得住吗（连接数水位 + 磁盘水位）、复制跟得上吗（Seconds_Behind_Source）；外加兜底的备份新鲜度（备份文件 mtime 超 24 小时告警）。
- 核心指标速查：Threads_connected 当前连接、Max_used_connections 历史峰值（重启清零，要靠日志留痕）、Slow_queries 累计慢查询（看增速不看绝对值）、Questions 累计语句（QPS = Questions ÷ Uptime，区间采样看毛刺）。
- 连接数水位 = Threads_connected ÷ max_connections × 100%，80% 是告警线；水位 100% 时「活着吗」仍答「活着」、「连得上吗」已答「连不上」——所以它是先行指标。绿灯 < 60%、黄灯 60%~80%、橙灯 ≥ 80% 的对照线，和 8.6 节的阈值表一脉相承。
- 磁盘水位先问 datadir 在哪个分区（SELECT @@datadir）再 df 盯那条分区；binlog 是一本不会自动撕页的流水账，保留期参数分两代——expire_logs_days（按天，老主力）与 binlog_expire_logs_seconds（按秒，MySQL 8.0 主力、MariaDB 10.6.1+ 支持），动手前先 SHOW VARIABLES 摸清你的版本认哪个，绝不手动 rm binlog。
- 主从延迟的采集字段随版本改名（Seconds_Behind_Master → Seconds_Behind_Source），NULL 表示复制线程没跑，必须当故障算。
- 三档实现：cron + db-check.sh（零依赖，防抖 + 标记收敛 + logger + 统一 notify 出口）、云监控/托管拨测（云托管库自带指标，自建库只能 TCP 拨测端口）、mysqld_exporter（指标进 Prometheus，告警规则与面板留给卷5）。
- 告警阈值思路表：连接 80%、延迟 60 秒、慢查询看周环比、磁盘 85%、备份 24 小时——每条告警必须带下一步动作（卷 0 第 2 章），防抖与收敛防「狼来了」。
- 心跳自监控：反向心跳检查 db-check.sh 自己，备份新鲜度就是备份任务的心跳——凡是「靠它来发现问题」的，都要有一张被查的卡。

## 8.9 动手练习

1. **动手**：把 8.5.1 节的 db-check.sh 部署到你的实验机（先确认 MariaDB 已装好），手动跑一轮并在 journalctl 里找到 `db stats` 那一行，记下你的连接数水位。然后做一次故障演习：`systemctl stop mariadb` 后连跑三次脚本，确认恰好收到一条 ALERT；`systemctl start mariadb` 后再跑一次，确认收到 RECOVERED。回答：脚本在 ping 失败分支里为什么要 `exit 0`，如果去掉它会发生什么？
2. **概念**：用自己的话解释三组概念的区别——Threads_connected 与 Max_used_connections；SHOW GLOBAL STATUS 与 SHOW VARIABLES；「平均 QPS」与「区间 QPS」。再回答：连接数水位到达 100% 时，「活着吗」和「连得上吗」分别怎么答？为什么说连接数水位是先行指标？
3. **思考**：你的数据库监控一周响了 40 次，其中 35 次是复制延迟在 58~72 秒之间来回抖动。按卷 0 第 2 章「好告警可操作」与卷 2 第 14 章的降噪思路，给出至少三条治理动作（提示：阈值形式从「瞬时超线」改成「持续超线才报」、告警分级、恢复通知、以及检查这个 60 秒阈值本身是不是定错了）。
