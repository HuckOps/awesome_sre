---
title: "第 7 章 主从复制：数据的多副本之路"
sidebarTitle: "第 7 章 主从复制"
---

# 第 7 章 主从复制：数据的多副本之路

> 第 6 章让查询快起来了，但一台数据库还躲不开两个问题：读流量一涨单机顶不住，机器一挂数据就全押在一块盘上。主从复制（replication）是这两个问题的公共答案——让一台服务器实时「誊抄」另一台的每一笔改动，数据从此有了多副本。本章先讲透三线程原理，再用「实验室彩排 + VPS 落地」的双轨方式，把一套真实可用的主从架构从零搭起来，最后把第 4 章的备份也搬到从库上。

> **本章目标**
> - 说得清复制的三大理由（读扩展、容灾、备份挪窝）与三线程原理（dump 发货、IO 收货、SQL 誊账）。
> - 会在两台服务器上搭起主从复制：建复制账号、全量快照、接线启动，一步不落。
> - 会读 SHOW REPLICA STATUS 的四个关键项，口诀是「两个 Yes、一个 0、一个 0」。
> - 说得出延迟的三个来源与对策，理解读写分离、GTID、主从切换的完整思路。
> - 会把第 4 章的定时备份挪到从库，让备份彻底不打扰主库。

---

## 7.1 为什么要复制：一份账本的三个理由

**这一节解决什么问题：数据库好好的，为什么要平白多养一台？**

从本章起，本章的类比贯穿始终：**主库是总店仓库的账本，从库是分店按同一笔笔流水誊抄的账本**。总店每记一笔账，分店照单誊一笔——两边永远只差几页。账本多了一份，能干的事就多三件。

先把边界划清，本章后面会反复用到：**从库是「实时副本」，不是「备份」**——它是最新状态的镜像，主库上发生的任何事（包括误删）都会照样发生到它身上。容灾（挡宕机）和历史保护（挡误删）是两件事，后者仍然归第 4 章的备份体系管。带着这句话往下读，很多概念就不会串。

### 7.1.1 理由一：读扩展——读写分离

典型业务的读写比例是 8:2 甚至 9:1：每一笔下单是一次写，但商品浏览、订单查询、报表统计全是读。单机的读能力到了顶，最便宜的扩容不是买更贵的机器，而是**加从库分摊读流量**：写全走主库，读分给一台或多台从库——这就是**读写分离（read/write splitting）**。从库账本誊得和总店一致，读它跟读总店没有区别（只差几秒延迟，7.5 节细说）。

```mermaid
flowchart LR
    A["应用"] -->|"写"| B["主库<br/>203.0.113.10"]
    A -->|"读"| C["从库 1<br/>203.0.113.20"]
    A -->|"读"| D["从库 2<br/>（可继续加）"]
    B -->|"binlog 复制"| C
    B -->|"binlog 复制"| D
```

读图要点：写的路只有一条（主库），读的路可以横向加宽——读流量涨了加从库，写流量涨了才需要更复杂的方案（分库分表，超出本卷，知道有这回事即可）。

### 7.1.2 理由二：容灾——主挂从顶

硬件会坏：云主机的盘、机房的网络、甚至一次手滑的 rm，都可能让主库瞬间消失。只有一块盘、一台机器，数据的最后底线就押在单点上。有了从库，主库挂了，**从库上有一份几秒延迟内的完整副本**——提升从库为新主库（7.8 节），业务几分钟内恢复。从库就是「随时能转正的备份会计」。

### 7.1.3 理由三：备份挪到从库做，不打扰主库

第 4 章的定时备份跑在主库上：mariadb-dump 虽然有 --single-transaction 不锁 InnoDB 业务表，但「读全库」要实实在在吃 IO 和 CPU——凌晨还好，若业务要求白天备份，主库能明显感到压力。把备份挪到从库跑：**读的是誊抄账本，总店一根汗毛都不动**。这一条是很多团队上主从的第一个动机，7.9 节给出具体改法（回扣第 4 章的脚本）。

> **SRE 贴士**：别急着上主从。复制带来的是「多一份实时副本」，代价是「多一台要装的机器、多一条要盯的链路、多一套要懂的概念」。数据量小、读压力小、备份窗口充裕的单机，先把第 4 章的备份做扎实。**读扛不住、不敢宕机、备份挤主库**——这三件事出现任何一件，才轮到本章登场。

<br />

## 7.2 复制原理：两本日志与三线程

**这一节解决什么问题：主库的写操作，是怎么「传」到从库的？**

### 7.2.1 binlog：主库的发货小票

复制的前提是主库把自己每一笔改动**记成可以转述的凭据**。这就是 **binlog（binary log，二进制日志）**——总店每记一笔账，顺手把这张「小票」扔进发货筐：几点几分、哪张表、改成了什么。binlog 默认是关的，开了复制才开（7.3 节配置）；除了喂复制，它还是增量恢复和时间点恢复的原料（第 13 章误删演练会用它兜底）。

binlog 有三种记录格式，一句话分清：

| 格式 | 小票上写什么 | 一句话 |
| --- | --- | --- |
| STATEMENT | SQL 原文 | 「照我这句话再做一遍」——小票小，但 NOW()、UUID() 这类每次算结果都不同的函数，重放时会算出不一样的值 |
| ROW | 每行改动的前后值 | 「第 5 行从 A 改成了 B」——小票大，但重放结果永远一致 |
| MIXED | 平时 STATEMENT，遇险自动切 ROW | 折中：常规语句省空间，不安全语句自动换 ROW |

**为什么「ROW 当默认/推荐」成了主流？**因为复制的命根子是「重放结果和主库一致」：STATEMENT 格式下，`INSERT ... VALUES (NOW())` 在主库插入的是 15:00:00，从库重放时 NOW() 算出 15:00:03——两本账本从此对不上。ROW 把「算好的结果」直接写在小票上，从库照抄就行，不存在二次计算。MySQL 8.0 的默认已是 ROW；MariaDB 到 11.x 默认仍是 MIXED（其自动兜底逻辑效果接近 ROW），生产上常见做法是显式设成 ROW，图个明白。

小票长什么样，想亲眼看可以用 **mysqlbinlog** 工具（MariaDB 同名）：`mysqlbinlog --base64-output=decode-rows -v /var/log/mysql/mariadb-bin.000001 | head -40` 能把 ROW 格式的事件翻译成可读文本。日常排障不常用它，但知道「binlog 是可以被逐条翻看的明文流水」很有价值——第 13 章的时间点恢复就靠它逐条回放。

### 7.2.2 三线程大白话：发货、收货、誊账

小票有了，谁在传？复制是**三根线程的接力**，各配一个人设：

- **dump 线程（主库）——发货员**：主库上有个线程专门盯着 binlog，从库一来「订货」，就把新小票源源不断发出去。
- **IO 线程（从库）——收发室**：从库派一个线程常驻主库门口收小票，收到就写进本地的 **relay log（中继日志）**——一个「待处理小票筐」。收货和誊账分开，是为了就算誊写员忙不过来，小票也先稳稳收进筐里，不丢。
- **SQL 线程（从库）——誊写员**：照着筐里的小票一条条在自家账本上重放，重放完的划掉。

```mermaid
flowchart LR
    A["客户端写主库"] --> B["主库记入 binlog<br/>（发货小票）"]
    B --> C["dump 线程发货"]
    C -->|"binlog 事件流"| D["从库 IO 线程收货"]
    D --> E["relay log<br/>待处理小票筐"]
    E --> F["SQL 线程照单重放"]
```

读图要点：**筐子（relay log）两边各有一台机器、各管一段**——主库侧的发货快慢看网络，从库侧的誊账快慢看 SQL 线程。发货快、誊账慢，筐子越积越多，这就是「主从延迟」的本质：**誊写员的速度跟不上发货员**。7.5 节全在讲这件事。另外记住三个人设的对应关系——7.4 节体检报告里的两个关键开关，收发室一个、誊写员一个。

> **SRE 贴士**：理解了三线程，排障就有了坐标系：链路断了查 IO 线程（网络、账号、防火墙），重放出错了查 SQL 线程（数据不一致、SQL 报错）——「看哪个线程停了」比「复制坏了」精确十倍。这个思路马上会在 7.4 节的 SHOW REPLICA STATUS 里兑现。

<br />

## 7.3 双轨动手：先彩排，再上生产

**这一节解决什么问题：本章是全卷第一处需要两台数据库的实验，怎么安排？**

### 7.3.1 双轨方案：一台机两实例彩排，两台 VPS 生产

主从复制最少要两个数据库实例。生产上要真金白银两台服务器，实验室里可以零成本模拟——**一台机器上跑两个 MariaDB 实例**：第一个照常监听 3306 当主库，第二个用**独立的数据目录、独立的端口 3307、独立的 socket、独立的 server_id** 当从库。两实例之间的复制走 127.0.0.1，全流程一步不少。两条轨道的对照：

| | 彩排（实验室 book） | 生产（两台 VPS） |
| --- | --- | --- |
| 机器 | 云电脑一台 | 203.0.113.10（主）/ 203.0.113.20（从，文档保留段） |
| 实例 | 同机两个：3306 主、3307 从 | 每台一个，各听 3306 |
| 数据目录 | /var/lib/mysql + /data/mysql2 | 各自默认 |
| 主从互通 | 127.0.0.1 | VPS 内网或公网 + 防火墙精准放行 |
| 目的 | 零成本把全流程走通 | 真正承接业务 |

彩排三步走。第一步，初始化第二份数据目录（mariadb-install-db 是第 3 章装 MariaDB 时幕后干活的那个初始化工具，这次手动叫它出来）：

```bash
mariadb-install-db --user=mysql --datadir=/data/mysql2
```

示例输出（你的环境会略有不同，节选）：

```text
Installing MariaDB/MySQL system tables in '/data/mysql2' ...
OK
```

<!-- TODO-VERIFY: mariadb-install-db --user=mysql --datadir=/data/mysql2 -->

第二步，给二号实例写一份独立配置 /etc/mysql/instance-b.cnf——四个「独立」全在这一页纸上：

```ini
[mysqld]
datadir   = /data/mysql2
socket    = /run/mysqld/instance-b.sock
port      = 3307
server_id = 2
log_bin   = /data/mysql2/mariadb-bin
```

第三步，手动拉起、连接、收摊（彩排实例不走 systemd，就是一条前台命令扔后台——重启即无，正合「彩排」的定位）：

```bash
mariadbd --defaults-file=/etc/mysql/instance-b.cnf --user=mysql >/tmp/instance-b.log 2>&1 &
mariadb --socket=/run/mysqld/instance-b.sock -u root -e "SELECT @@server_id;"
mariadb-admin --socket=/run/mysqld/instance-b.sock -u root shutdown
```

连二号实例要带 --socket（或 -h 127.0.0.1 -P 3307），不带的话你连的还是 3306 的主库——彩排时最常见的乌龙。收摊用 mariadb-admin shutdown。**彩排环境里 7.3.2 起的所有步骤同样适用**，只是 MASTER_HOST 换成 127.0.0.1、端口换成 3306。

生产轨道则以两台 VPS 为准，后续小节的主线。两条轨道的共同前提：**两边 MariaDB 大版本一致**（跨大版本复制是进阶话题）、**时间同步都配好**（卷 2 第 10 章的 chrony——延迟秒数的计算靠两边时钟，钟不准延迟数就是错的）。

### 7.3.2 第 1 步：主库开户——配置与复制账号

主库要开三样东西：binlog（发货凭据）、server_id（本机身份号）、以及让从库连得进来。Debian 上编辑 /etc/mysql/mariadb.conf.d/50-server.cnf，在 [mysqld] 段追加：

```ini
[mysqld]
server_id     = 1
log_bin       = /var/log/mysql/mariadb-bin
binlog_format = ROW
# bind-address = 0.0.0.0   ← 见下方说明
```

三行读法：log_bin 打开 binlog 并指定位置（/var/log/mysql 目录 Debian 已为 mysql 用户备好）；server_id 在复制拓扑里必须全局唯一，撞号是头号坑（7.3.5 节贴士）；binlog_format=ROW 按 7.2.1 节的道理显式钉死。**还有一行要特别小心：Debian 默认 bind-address = 127.0.0.1**——数据库只听本机回环，从库根本连不进来。要复制就得改成 0.0.0.0（或只写 VPS 内网 IP），改完立刻让防火墙接管（见下方警告）。

改完重启并验证：

```bash
systemctl restart mariadb
```

```sql
SHOW VARIABLES LIKE 'server_id';
SHOW BINLOG STATUS;
```

示例输出（你的环境会略有不同）：

```text
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| server_id     | 1     |
+---------------+-------+
1 row in set (0.001 sec)
```

```text
+--------------------+----------+--------------+------------------+
| File               | Position | Binlog_Do_DB | Binlog_Ignore_DB |
+--------------------+----------+--------------+------------------+
| mariadb-bin.000001 |      673 |              |                  |
+--------------------+----------+--------------+------------------+
```

<!-- TODO-VERIFY: SHOW BINLOG STATUS; -->

SHOW BINLOG STATUS 输出两个关键值：**File（当前小票本编号）和 Position（写到了第几行）**——这对「binlog 坐标」就是从库誊账的起点，马上会用到。它也是 10.5 起改过名的语句（旧名 SHOW MASTER STATUS，老教程里全是）。

接着在主库上建**复制专用账号**——分店派来对账的取件员，只发对账凭据、不给库房钥匙：

```sql
CREATE USER 'repl'@'203.0.113.20' IDENTIFIED BY 'Repl_9x2K_demo';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'203.0.113.20';
```

两行读法：账号的 host 部分写死成从库 IP——只有 203.0.113.20 能拿这个账号登录，别的机器试了直接拒；REPLICATION SLAVE 权限（这个权限名三家数据库都没改名）只允许「来读 binlog」，不授任何业务库的读写——就算凭据泄露，能干的也只有复制这一件事。账号治理的完整规矩在第 5 章，这里先把「最小权限」用起来。

建完验收一下，确认权限真的「小」：

```sql
SHOW GRANTS FOR 'repl'@'203.0.113.20';
```

示例输出（你的环境会略有不同）：

```text
+-----------------------------------------------------------------------------+
| Grants for repl@203.0.113.20                                                |
+-----------------------------------------------------------------------------+
| GRANT REPLICATION SLAVE ON *.* TO `repl`@`203.0.113.20`                     |
+-----------------------------------------------------------------------------+
```

<!-- TODO-VERIFY: SHOW GRANTS FOR 'repl'@'203.0.113.20'; -->

只有一行、只有复制权——这就是复制账号该有的样子。要是哪天看到它多出了 ALL PRIVILEGES，说明有人图省事放水了，按第 5 章的账号治理流程整改。

### 7.3.3 第 2 步：主库全量快照 + 从库导入

从库是空账本，得先把主库的历史数据全量搬过去，再从「搬完那一刻」接着誊增量。快照工具还是第 4 章的 mariadb-dump（10.5 起的标准名，老名 mysqldump 是弃用别名），这次多了个关键参数：

```bash
mariadb-dump --all-databases --single-transaction --master-data=2 \
  | gzip > /tmp/full-$(date +%F).sql.gz
```

三个参数各有讲究：--single-transaction 让 InnoDB 表在一致性快照里导出、不锁业务（第 4 章讲过）；--all-databases 全库导出（复制要的是整个实例的镜像）；**--master-data=2 是本章的新主角——把「导出那一刻的 binlog 坐标」以注释形式写进文件头**（=1 是写成可执行语句，=2 是注释，安全），等于在快照里夹了一张「本快照对应小票第 673 行」的便签。这样全量数据和增量起点天然对齐，不用手工对表。

从文件头把便签找出来：

```bash
zcat /tmp/full-2026-12-15.sql.gz | grep -m1 'CHANGE MASTER'
```

示例输出（你的环境会略有不同）：

```text
-- CHANGE MASTER TO MASTER_LOG_FILE='mariadb-bin.000001', MASTER_LOG_POS=673;
```

<!-- TODO-VERIFY: zcat /tmp/full-2026-12-15.sql.gz | grep -m1 "CHANGE MASTER" -->

然后过河——传到从库并导入（scp 见卷 2 第 7 章）：

```bash
scp /tmp/full-2026-12-15.sql.gz root@203.0.113.20:/tmp/
# 登录从库后：
zcat /tmp/full-2026-12-15.sql.gz | mariadb
```

### 7.3.4 第 3 步：从库接线——CHANGE MASTER 与 START REPLICA

从库侧先补配置（/etc/mysql/mariadb.conf.d/50-server.cnf）：

```ini
[mysqld]
server_id = 2
read_only = ON
```

server_id=2 与主库错开；read_only=ON 把从库设成只读——普通业务账号对它只许读不许写（但它不是绝对防线，7.6 节警告）。重启生效后，登进从库接线：

```sql
SHOW VARIABLES LIKE 'server_id';
```

示例输出（你的环境会略有不同）：

```text
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| server_id     | 2     |
+---------------+-------+
1 row in set (0.001 sec)
```

<!-- TODO-VERIFY: SHOW VARIABLES LIKE 'server_id';（在从库执行） -->

server_id=2 无误——接线前的最后一道检查。然后接线：

```sql
CHANGE MASTER TO
  MASTER_HOST     = '203.0.113.10',
  MASTER_PORT     = 3306,
  MASTER_USER     = 'repl',
  MASTER_PASSWORD = 'Repl_9x2K_demo',
  MASTER_LOG_FILE = 'mariadb-bin.000001',
  MASTER_LOG_POS  = 673;
START REPLICA;
```

六行参数的读法：前四行是「去哪取件、用什么身份」——主机、端口、复制账号、口令；后两行是**誊账起点**，就是 7.3.3 节便签上那对坐标——从快照对应的那个位置开始接着誊，一页不漏。CHANGE MASTER TO 是接线动作：把取件地址和起点记进从库的小本本，还没开始跑。START REPLICA 一按，三根线程同时上岗：IO 线程去主库门口收小票，SQL 线程开始誊账，主库的 dump 线程随之发货。

按下 START REPLICA 之后发生的事值得想象一遍：IO 线程先把 7.3.3 导入期间主库新产生的小票一口气收进 relay log（筐里瞬间堆了不少），SQL 线程再拼命誊——这个「追赶期」的时长取决于主库业务写入量，量大时可能持续几分钟，期间 Seconds_Behind_Master 会从很大一路掉向 0。看到它归零稳住，复制才算真正「上线」。

> **SRE 贴士**：server_id 撞号是复制排障的经典第一坑：两台机都配 server_id=1，IO 线程一连上就被主库请出去，Last_IO_Error 里会点名「same server id」。装好一台先 `SHOW VARIABLES LIKE 'server_id'` 验一眼，再接下一台——三十秒的检查，省半小时的玄学。

### 7.3.5 新旧术语对照表：老教程为什么会看不懂

复制相关的语句在 10.5 前后经历了一轮更名（MariaDB 把 slave/master 措辞换成 replica/source，分批落地），MySQL 8.0.22+ 又换了另一套——于是网上教程三套写法并存，对不上号就会「照抄报错」。对号入座：

| 老教程写法（MySQL 5.x 时代） | MariaDB 现行写法（10.5 起，本卷用） | MySQL 8.0.22+ 写法 | 说明 |
| --- | --- | --- | --- |
| START SLAVE | START REPLICA | START REPLICA | MariaDB 旧名目前仍作别名可用 |
| STOP SLAVE | STOP REPLICA | STOP REPLICA | 同上 |
| SHOW SLAVE STATUS\G | SHOW REPLICA STATUS\G | SHOW REPLICA STATUS\G | 输出的**列名** MariaDB 仍是 Slave_/Master_ 前缀（7.4 节） |
| RESET SLAVE | RESET REPLICA | RESET REPLICA | 清掉接线信息 |
| CHANGE MASTER TO | CHANGE MASTER TO（**没改名**） | CHANGE REPLICATION SOURCE TO | MariaDB 至今保留旧名；MySQL 的 SOURCE 写法 MariaDB 不认 |
| mysqldump --master-data=2 | mariadb-dump --master-data=2（**选项没改名**） | mysqldump --source-data=2（8.2 起） | MariaDB 上写 --source-data 直接报未知选项 |
| SHOW MASTER STATUS | SHOW BINLOG STATUS | SHOW BINARY LOG STATUS（8.4 起） | MariaDB 10.5 更名，旧名兼容 |
| GRANT REPLICATION SLAVE | GRANT REPLICATION SLAVE | GRANT REPLICATION SLAVE | 权限名三家都未改，照用 |

读表的姿势：报 unknown command / unknown option 时，先想「是不是三套写法串台了」。照抄老教程的 START SLAVE 在 MariaDB 上多半还能跑（别名），照抄 MySQL 8 教程的 CHANGE REPLICATION SOURCE TO 就会当场翻车——**本卷统一用 MariaDB 现行写法，查错时拿这张表翻译网上资料**。

<br />

## 7.4 SHOW REPLICA STATUS：复制的体检报告

**这一节解决什么问题：接线之后，怎么知道复制真的在跑、跑得健不健康？**

一条命令看全部（末尾 \G 竖排显示，第 6 章读 EXPLAIN 时的老朋友）：

```sql
SHOW REPLICA STATUS\G
```

示例输出（你的环境会略有不同，节选关键行；注意 MariaDB 的**列名**仍是 Slave_/Master_ 老前缀，语句改名了、列名没改）：

```text
*************************** 1. row ***************************
                Slave_IO_State: Waiting for master to send event
                   Master_Host: 203.0.113.10
                   Master_User: repl
                   Master_Port: 3306
                 Connect_Retry: 60
               Master_Log_File: mariadb-bin.000001
           Read_Master_Log_Pos: 673
                Relay_Log_File: mysqld-relay-bin.000002
                 Relay_Log_Pos: 555
         Relay_Master_Log_File: mariadb-bin.000001
              Slave_IO_Running: Yes
             Slave_SQL_Running: Yes
                    Last_Errno: 0
                    Last_Error:
           Exec_Master_Log_Pos: 673
        Seconds_Behind_Master: 0
                Last_IO_Errno: 0
                Last_IO_Error:
               Last_SQL_Errno: 0
               Last_SQL_Error:
             Master_Server_Id: 1
                    Using_Gtid: No
                Parallel_Mode: optimistic
```

<!-- TODO-VERIFY: SHOW REPLICA STATUS\G -->

几十列里，日常巡检只需要盯住**四个关键项**（MySQL 8 的资料把它们叫 Replica_IO_Running、Replica_SQL_Running、Seconds_Behind_Source、Last_Errno——列名不同、含义一致，对照着读）：

| 关键项（MariaDB 列名） | MySQL 8 里的名字 | 健康值 | 回答的问题 |
| --- | --- | --- | --- |
| Slave_IO_Running | Replica_IO_Running | Yes | 收发室在收小票吗（binlog 收进来了吗） |
| Slave_SQL_Running | Replica_SQL_Running | Yes | 誊写员在誊账吗（重放在进行吗） |
| Seconds_Behind_Master | Seconds_Behind_Source | 0（或个位数） | 从库落后主库几秒 |
| Last_Errno | Last_Errno | 0 | 重放出过什么错（0 = 无错） |

口诀：**两个 Yes、一个 0、一个 0**。四项全对上，复制健康；任何一项不对，先看 Last_IO_Error / Last_SQL_Error 的原文——错误信息会直接告诉你病因。三种常见「不健康」的认脸：

- **Slave_IO_Running=No**，Last_IO_Error 提到 Access denied——repl 账号的密码不对，或账号限定的 host 不是这台从库的 IP。
- **Slave_IO_Running=No**，Last_IO_Error 提到 connecting to master——网络不通，或主库 bind-address 还锁在 127.0.0.1。
- **Slave_SQL_Running=No**，Last_Error 是某条 SQL 报错——两边数据不一致（典型：主库有的表从库没有，或有人绕过复制直接改了从库）。

最后做一次端到端验证——主库写一笔，从库立刻读得到：

```sql
-- 在主库执行
CREATE DATABASE repl_test;
-- 在从库执行
SHOW DATABASES LIKE 'repl_test';
```

示例输出（从库，你的环境会略有不同）：

```text
+----------------------+
| Database (repl_test) |
+----------------------+
| repl_test            |
+----------------------+
```

<!-- TODO-VERIFY: SHOW DATABASES LIKE 'repl_test'; -->

主库建库、从库秒见——账本誊通了。测完把 repl_test 删掉（两边都确认消失），别留垃圾。

> **SRE 贴士**：把「两个 Yes、一个 0、一个 0」做成一行巡检脚本，塞进卷 1 第 15 章的 crontab 每五分钟查一次，异常就往日志里记一笔——第 8 章讲数据库监控时，它会升级成正式的告警项。**复制的健康必须靠轮询，不能靠「记得去看」**：IO 线程半夜断了没人知道，白天才发现从库停了两小时，延迟追都追不回来。

<br />

## 7.5 延迟从哪来：誊写员为什么跟不上

**这一节解决什么问题：Seconds_Behind_Master 开始涨了，原因是什么、怎么办？**

延迟=誊写员的速度跟不上发货员。三个来源，按出镜率排座次：

**来源一：大事务。**主库上一笔 10 万行的 UPDATE，事务内 1 秒跑完——但对从库的 SQL 线程来说，这是一张「巨型小票」，重放同样要 1 秒起步，期间后续所有事务只能排队。主库跑得越欢，从库欠账越多。**对策：拆批**——大 UPDATE 改成「每次 1000 行 + 循环」的批处理，把巨型小票剪成一沓小票（6.6 节的翻倍 UPDATE 若放在生产，就该这么拆）。

**来源二：单线程重放。**SQL 线程本质是「一个人照单誊账」——默认一条队伍。MariaDB 10.5 起默认开启了并行重放（Parallel_Mode: optimistic，7.4 节输出里那个字段），能按事务并行誊，但「改动同一行的事务必须按序」的约束还在。知道有这个开关即可，深度调优是进阶话题。

**来源三：从库自身负载。**从库一边誊账，一边伺服读写分离分来的读查询、一边跑 7.9 节挪过来的备份任务——CPU 和 IO 被抢走，誊写自然慢。**对策：错峰**（备份压到凌晨）、**分摊**（多台从库轮着接读流量）、必要时给从库换更快的盘。

排查姿势一段话收拢：先看 SHOW REPLICA STATUS 确认延迟数值；再 SHOW FULL PROCESSLIST 看 SQL 线程正在誊什么（卡在一条大 UPDATE 上？来源一实锤）；同时看从库自己的 CPU 与磁盘 IO（top 和 iostat，卷 1 第 9 章的老朋友）有没有被打满（来源三实锤）。定位之后对症下药，最后**给延迟设阈值**：Seconds_Behind_Master 持续超过 60 秒就该有人收到通知——阈值定在哪，取决于业务能容忍几秒。

> **SRE 贴士**：延迟不是洪水猛兽，是复制的常态参数。读写分离的业务要明确回答「容忍几秒延迟」，再把监控阈值定在容忍值上。那个经典的「写后立读」坑——下单成功、刷新订单列表却看不到订单——就是延迟撞上了读从库：这类读要么降级回主库，要么交给缓存扛（第 10 章缓存三问会和它再会）。

<br />

## 7.6 读写分离：让读流量各得其所

**这一节解决什么问题：从库多起来了，应用怎么决定「写找谁、读找谁」？**

读写分离的落地分两派：

- **应用侧判断**：应用配置两套连接——写连接指向主库域名，读连接指向从库域名，代码或框架自己分流。配置层面长这样（示意）：

```text
# 应用配置文件示意：两个连接池，各连各的域名
[database]
write_dsn = mariadb://app:***@db.yourcompany.com:3306/shopdb      # 主库域名
read_dsn  = mariadb://app_ro:***@db-ro.yourcompany.com:3306/shopdb # 从库域名
# 代码约定：INSERT/UPDATE/DELETE 走 write_dsn，SELECT 走 read_dsn
```

优点是简单、可控、不引入新组件；缺点是每个应用都要各改一遍，规则散落在各处。

- **中间件**：应用只连一个入口，由代理层按语句自动分流——写语句转给主库、读语句摊给从库。代表是 **ProxySQL** 和 MariaDB 自家的 **MaxScale**，一句带过：它们还能顺带做故障切换和连接池，但多一个组件就多一份要运维的东西。

两个域名（db 与 db-ro）都指向数据库的 DNS 记录——这正好为 7.8 节的切换埋好伏笔：切换时改的就是这几个 A 记录。小团队的起步顺序建议：**应用侧判断 + 固定域名**，等读流量大到规则管不过来、或从库数量上去了，再考虑中间件。中间件不是进步的标志，只是规模的选择。

> **警告**：**从库的 read_only=ON 不是绝对防线。**它只拦没有 SUPER 权限的用户——root 和其他 SUPER 账号照写不误；而且一旦真有人从库上写了数据，从库就和主库「分叉」：轻则同一条查询两边结果不一样，重则将来切换时丢数据。防线要三层一起上：从库配 read_only=ON（更严的再加 super_read_only=ON，连 SUPER 也拦）；应用一律不发从库的写权限账号；监控里加一条「从库出现写入」的检查——三层里任何一层失灵，还有下一层兜着。

<br />

## 7.7 GTID：换主不数坐标

**这一节解决什么问题：换主库、加从库时，一定要去翻「第几号文件第几位」吗？**

7.3 节用的誊账起点是 **binlog 坐标**——文件名 + 位点，本质是「第几页第几行」。它有个尴尬：**换一本小票册，页码全作废**。主库一换（7.8 节的切换场景），新主库的 binlog 文件名从头编起，从库的坐标得重新对账，稍不留神就漏誊或重誊。

**GTID（Global Transaction Identifier，全局事务号）**给每笔事务发一个全局唯一、永不重复的编号（形如「本机 ID : 事务序号」，如 3-11-1024）。从库不再记「第几页第几行」，只记「我誊到 3-11-1024 号了」。好处一句话：**换主不数坐标**——从库把「誊到几号」报给新主库，新主库自己对号发货；加从库、换主库、修复制，都不用再碰文件名和位点。

MariaDB 上启用 GTID 的思路（一段话版，不展开实操）：主从都设 `gtid_strict_mode=ON`（保证事务号严格递增、不容重号），从库接线时把坐标两行换成一句 `MASTER_USE_GTID = slave_pos`（这个选项名没跟着 10.5 的改名潮走，各版本写法一致）；MySQL 8 对应的是 `SOURCE_AUTO_POSITION=1`。本卷实验走坐标法——变量少、出错了肉眼可查；**规模化之后（多从库、会切换）GTID 是必然要上的**，到时候概念你已经有了。

<br />

## 7.8 主从切换：主库挂了的预案

**这一节解决什么问题：主库真挂了，从库怎么顶上？**

这就是 7.1.2 节容灾能力的兑现时刻。切换（failover，故障转移）的思路三步：

**第 1 步：确认与止损。**先确认主库真挂了——不是网络抖动、不是误报（卷 2 第 2 章的分层排障法在这里照用）。再看从库的 SHOW REPLICA STATUS：两个 Yes、Seconds_Behind_Master=0 才能顶——延迟没追平就硬顶，会丢掉最后一段数据；IO 线程还通着的话，先等它追平。

**第 2 步：从库转正。**在从库上 STOP REPLICA（断开与旧主的连接，账本就此定稿）；然后放开只读 `SET GLOBAL read_only=0;`——分店账本临时升格为总店账本，开始接写。

**第 3 步：应用改指向。**让应用把连接串从一个**固定域名**读起（如 db.yourcompany.com，别写死 IP——这是本节最值钱的一句话）。切换=把这条 DNS A 记录从旧主 IP 改到新主 IP。**卷 2 第 3 章的 TTL 在这里变现**：平时把这条记录的 TTL 调短（60 秒量级），改完最多一个 TTL，全网应用就连上新主；稳定后可再调回。

切换前后用卷 2 第 3 章的 dig 验证解析切换到位：

```bash
dig +short db.yourcompany.com
```

示例输出（你的环境会略有不同）：

```text
203.0.113.20
```

<!-- TODO-VERIFY: dig +short db.yourcompany.com -->

dig 返回的 IP 从 203.0.113.10 变成 203.0.113.20，解析层就切完了；剩下等各应用侧的 DNS 缓存过期（最长一个 TTL）。把「dig 的 IP 变了 + 应用日志里新连接出现」当作切换完成的判据，比「我改了记录啊」可靠得多。

```mermaid
stateDiagram-v2
    [*] --> 正常: 主写从读<br/>复制健康
    正常 --> 主库故障: 宕机或网络断<br/>写服务不可用
    主库故障 --> 从库转正: 确认延迟追平<br/>STOP REPLICA
    从库转正 --> 新常态: read_only=0<br/>DNS 指向新主
    新常态 --> [*]: 复制拓扑重建
```

读图要点：从「主库故障」到「新常态」的三格，就是三步预案；格子里写的动作，就是值班手册里该有的字。把预案落成一页纸：**db 域名指哪儿、谁有权改 DNS、TTL 多少、延迟怎么确认**——四个空都填好了才叫预案，空着就只是想法。还有个尾巴：旧主库修好后别急着接回复制链路，先确认它上面没有「故障前没同步完的脏写」，再决定它降级当从库还是下线检修。

> **SRE 贴士**：生产 vs 实验室——切换动作平时就要彩排：在实验室把「STOP REPLICA → read_only=0 → 改域名」完整走一遍，掐表记下分钟数和每步的坑。真出事时每一分钟都是业务损失，**预案的生命力在于演练过**——从没演练过的切换手册，和没有手册差不多。

<br />

## 7.9 备份策略升级版：把第 4 章的备份挪到从库

**这一节解决什么问题：第 4 章的定时备份跑在主库上，怎么挪到从库、让备份彻底不打扰主库？**

还记得 7.1.3 节的第三个理由吗？现在兑现。第 4 章在主库的 crontab 里挂了这样一行（mariadb-dump 那套脚本，细节见第 4 章）：

```bash
0 3 * * * /usr/local/bin/db-backup.sh >> /var/log/db-backup.log 2>&1
```

挪窝的「一行改动」就是：把这行从**主库的 crontab 原样剪切**，粘到**从库的 crontab**里，再在脚本开头补一行注释：

```bash
# 说明：本脚本在从库运行，备份读的是本机从库副本，不打扰主库
```

脚本本体一行都不用改：它连的是 127.0.0.1 的本机实例——谁的机器上跑就备谁。从库的账本和主库只差几秒延迟，**备它等于备主库**。从此每天凌晨的备份 IO 和 CPU 全部由从库承担，主库只管业务；白天想加一轮临时备份也不再心疼主库。

顺手做两件事。其一，第 4 章的备份原则不因挪窝打折：备份文件照样要异地存放、照样要定期做恢复演练——第 13 章误删演练时，恢复路径走的就是这份从库备份。其二，如果第 4 章还配了**物理备份**（直接拷数据目录那种），它挪到从库时多一步纪律：**先 STOP REPLICA、拷完再 START REPLICA**——不停止复制就拷，小票还在一张张进来，拷出来的目录是本「拼凑账本」，恢复不了。

> **警告**：**复制不是备份。**主库上手滑 DROP TABLE，小票会原封不动发给从库、原样重放——两本账本一起错，这是关于复制最常见也最贵的误解。复制的定位是「实时热副本」：它挡得住机器宕机，挡不住误操作。防误删靠的是**独立的、有历史版本的**备份（第 4 章的定时 dump + 第 13 章的快照演练）。三件套各司其职：**复制挡宕机，备份挡误删，监控（第 8 章）挡「两者都失灵你却最后一个知道」**。

<br />

---

## 本章小结

| 知识点 | 一句话 | 关键判据 |
| --- | --- | --- |
| 为什么复制 | 读扩展、容灾、备份挪窝 | 三件事出现一件才上主从 |
| binlog | 主库的发货小票 | ROW 格式重放最稳；坐标 = File + Position |
| 三线程 | dump 发货、IO 收货、SQL 誊账 | 筐子（relay log）积压 = 延迟的本质 |
| 双轨动手 | 一台机两实例彩排 → 两台 VPS 落地 | server_id 唯一是第一纪律 |
| 搭建五步 | 配主库 → 建账号 → 快照导入 → 接线 → START REPLICA | 坐标来自 --master-data=2 的便签 |
| 术语更名 | 10.5 起换 REPLICA/SOURCE 措辞 | CHANGE MASTER TO、--master-data 没改名 |
| 体检报告 | SHOW REPLICA STATUS\G | 两个 Yes、一个 0、一个 0 |
| 延迟三源 | 大事务、单线程重放、从库负载 | 拆批、错峰、并行重放 |
| 读写分离 | 应用侧判断 vs 中间件 | 先域名分流，规模大了再 ProxySQL/MaxScale |
| GTID | 全局事务号，换主不数坐标 | gtid_strict_mode + MASTER_USE_GTID |
| 主从切换 | 确认延迟 → STOP REPLICA → 转正 → 改域名 | TTL 调短，预案要演练 |
| 备份升级 | 备份 cron 挪到从库 | 复制不是备份，误删仍靠备份 |

收束全章一句话：**一台机器是单点，数据的最后底线不能押给单点。**复制把「一份账本」变成「几份实时同步的账本」——读可以分摊、宕机可以转正、备份可以挪窝；但它同时引入了新概念（三线程、延迟、一致性）和新纪律（server_id 唯一、read_only、术语对版本）。这些正是下一章监控告警要盯的对象：复制健不健康，从此有了四个关键项可以自动盯梢。

---

## 动手练习

**练习 1（动手）**：按 7.3 节的双轨方案，在实验室完成一台机两实例的主从搭建（3306 主、3307 从）。交付三样东西：SHOW REPLICA STATUS 里四个关键项的截图或摘录；主库 CREATE TABLE + INSERT 一行后从库立即可见的验证；以及你在哪一步踩了坑、怎么排除的。

**练习 2（分析）**：巡检发现 Slave_IO_Running=Yes 但 Slave_SQL_Running=No，Last_Error 是「Table 'shopdb.orders' doesn't exist」。推理：发生了什么（提示：谁建表谁誊账，顺序错没错过）？该先修哪边？修完用什么语句让誊写员继续开工？直接跳过这条事务（SET GLOBAL sql_slave_skip_counter）有什么风险？

**练习 3（思考）**：业务要求「用户支付成功后，订单列表页立刻能看到这笔订单」，而列表页读从库、当前延迟 3 秒。给出两种解法并说清代价：① 这一类「写后立读」降级回主库查（付出什么？）；② 列表页数据改由缓存承接、延迟窗口内读缓存（第 10 章预告）。你的业务会选哪种，为什么？
