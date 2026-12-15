---
title: "第 6 章 慢查询与索引：让查询快起来"
sidebarTitle: "第 6 章 慢查询与索引"
---

# 第 6 章 慢查询与索引：让查询快起来

> 第 3 章装好的 MariaDB 一直安安静静地跑着，直到某天用户开始抱怨「站点越用越慢」。数据库的慢，是所有「慢」里最常见、也最值得认真对待的一种——数据量每天都在涨，慢是常态，快才需要努力。本章给你一套完整的「找慢—看病—开方—复查」流程：用慢查询日志揪出元凶 SQL，用 EXPLAIN 看穿它为什么慢，用索引对症下药，最后走一个从 2.6 秒降到 0.05 秒的完整优化案例。

> **本章目标**
> - 会按卷 2 第 2 章的分层排障法判断「慢在应用还是慢在数据库」，用 curl -w 四段计时拿到证据。
> - 会打开慢查询日志（slow query log），逐段读懂一条慢日志的每个字段。
> - 会读 EXPLAIN 输出的每一列，牢记 type 好坏阶梯，认得 Extra 里的两个红色警报。
> - 理解 B+ 树索引为什么快、哪几种写法会让索引失效；会建单列索引与联合索引，说得出索引的代价。
> - 能独立完成「慢日志 → EXPLAIN → 建索引 → 对比验证」的一条龙优化。

---

## 6.1 开场故事：站点越用越慢，锅在谁头上

**这一节解决什么问题：用户说「网站变慢了」，第一件事该干什么？**

第 4 章做备份实验时留下了一个 shopdb 订单库，演示站也一直挂着一个订单查询页。周三下午三点，运营同事在群里发消息：「演示站的订单查询页越来越慢，早上点一下就出来，现在要点好几秒才刷出来。」——注意这句话里的关键词是**越来越**：不是某一次抽风，而是随时间推移持续恶化。这种「渐进式变慢」十有八九和数据量有关：表在涨，某个环节的成本跟着线性涨。而全书的实验里，shopdb 的 orders 表恰恰是增长最快的一张——每一章的实验都在往里插数据，慢，只是迟早的事。

动手之前，先按卷 2 第 2 章的四问分层排障走一遍，把「网络的问题」排除掉：

1. **链路通吗？**`ping -c 3 -W 2 172.16.0.1`——网关 0% 丢包、亚毫秒应答（卷 1 第 12 章实测基线）。
2. **IP 通吗？**`ping -c 3 -W 2 223.5.5.5`——0% 丢包（卷 1 第 12 章实测基线）。
3. **端口通吗？**`ss -tlnp | grep ':80'` 见 nginx 在听，`nc -zv 127.0.0.1 80` 显示 succeeded。

三层全绿，说明这不是「不通」，而是卷 2 第 2 章 2.2.3 节讲过的第三种形态——**通而变慢**。这时轮到卷 2 第 4 章的 curl -w 四段计时出场，把「慢」拆成四段，看肥肉长在哪一段：

```bash
curl -s -o /dev/null -w 'DNS解析  %{time_namelookup}s\nTCP连接  %{time_connect}s\n首字节   %{time_starttransfer}s\n总耗时   %{time_total}s\n' \
  'http://127.0.0.1/orders.php?phone=13800001234'
```

示例输出（你的环境会略有不同；orders 查询接口在第 14 章综合实战里会真正落地，这里先把它当作「内部执行一条数据库查询」的黑盒页面，示范方法）：

```text
DNS解析  0.000012s
TCP连接  0.000151s
首字节   2.641209s
总耗时   2.641803s
```

<!-- TODO-VERIFY: curl -s -o /dev/null -w "DNS %{time_namelookup}s TCP %{time_connect}s 首字节 %{time_starttransfer}s 总 %{time_total}s" http://127.0.0.1/orders.php?phone=13800001234 -->

按卷 2 第 4 章的分段定位口诀读：DNS 解析和 TCP 连接两段合计不到 0.2 毫秒，网络无冤无仇；**首字节段比 TCP 连接段慢了 2.6 秒——服务端处理慢**，而订单查询页的全部业务就是查一次数据库。嫌疑收拢：慢在数据库。

可数据库每天要跑成千上万条 SQL，具体是哪一条在拖后腿？总不能守在屏幕前一条条猜——得让数据库自己交代。这就是 6.2 节的慢查询日志。整条排查路径画出来是：

```mermaid
flowchart TD
    A["用户反馈：订单页越来越慢"] --> B["卷 2 第 2 章四问：<br/>链路、IP、端口逐层验证"]
    B -->|"三层全绿"| C["curl -w 四段计时<br/>（卷 2 第 4 章）"]
    C -->|"首字节段最肥"| D["结论：服务端处理慢<br/>嫌疑锁定数据库"]
    D --> E["打开慢查询日志<br/>揪出具体 SQL"]
    E --> F["EXPLAIN 看病，索引开方"]
```

### 6.1.1 先立一条规矩：证据链思维

「慢」是一种感觉，SRE 不接受感觉——每一层都要有命令、有输出、有结论。上面的四问输出加 curl 四段计时，就是一条完整的证据链：将来把这几条命令的输出贴进排障记录，不需要再跟任何人争论「到底是不是网络问题」。回想卷 2 第 2 章 2.8 节那条铁律——**排障的产出不是「我感觉」，而是一条别人看得懂的证据链**——数据库的慢，同样从立证据开始。

还要说明的是：证据把嫌疑收拢到「数据库」之后，里面其实还住着三个嫌疑人——**应用逻辑写得重**（一次请求里循环查了几百次库）、**SQL 本身慢**（没索引、写法差）、**数据库机器资源不够**（CPU、内存、磁盘被别的活占满）。本章的武器库主要对付第二个——SQL 慢占了日常慢查询的绝大多数，而且它最讲道理：有日志可查、有计划可读、有索引可治。第一个嫌疑人交给应用同事配合排查，第三个嫌疑人交给卷 2 第 14 章的监控思路，各回各家。

> **SRE 贴士**：生产 vs 实验室——生产上的「慢」往往不能随叫随到地复现，而实验室里可以自己造：本章 6.6 节会现场把一张表造到一百万行，亲手做一个「越用越慢」的完整案例。练手时造出来的慢和生产撞上的慢，用的是同一套方法——**先用便宜的手段（ping、curl）把范围收窄，再上贵的手段（慢日志、EXPLAIN）**，这个顺序在两边都不变。

<br />

## 6.2 慢查询日志：把慢 SQL 揪出来

**这一节解决什么问题：数据库每天跑几万条 SQL，怎么知道是哪条在拖后腿？**

把数据库想象成一个大仓库，每条 SELECT 都是仓管员的一次找货。订单页慢，等于「有一单找货花了 2.6 秒」——但你不知道是哪一单、找的是什么货。**慢查询日志（slow query log）就是仓库的「超时找货登记本」**：凡是超过规定时间还没找齐的货，仓管员自动在本子上记一笔——几点几分、谁报的、花了多久、找的是什么。这个类比贯穿本章：登记本（慢日志）找到嫌疑单子，下一节的 EXPLAIN 负责问仓管员「你这单为什么找这么久」。

### 6.2.1 三条命令打开登记本

MariaDB 的慢查询日志默认是关着的（登记本没人记）。打开它只要两条命令：

```sql
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 1;
```

第一条把登记本翻开——slow_query_log 就是那个开关；第二条规定「找货超过 1 秒才记」：**long_query_time 是登记的门槛，单位是秒**。默认值 10 秒对排障来说太迟钝——用户 3 秒打不开页面就跑了，等你记下一条 10 秒的，黄花菜都凉了。先设 1 秒观察，大头抓完再酌情调小到 0.5 甚至 0.1。

两条都是 SET GLOBAL 的形式：GLOBAL 表示对整个数据库服务生效（还有 SESSION 级别只影响当前连接，这里用不上）；这种「运行中直接改」的能力是数据库运维的福利——不用改配置、不用重启，改完立即工作。但福利的另一面是：**不写进配置文件，重启就归零**（本节末尾的警告会处理这件事）。

设置完验一眼，顺手看看登记本放在哪：

```sql
SHOW VARIABLES LIKE 'slow_query%';
SHOW VARIABLES LIKE 'long_query_time';
```

示例输出（你的环境会略有不同）：

```text
+---------------------+------------------------------+
| Variable_name       | Value                        |
+---------------------+------------------------------+
| slow_query_log      | ON                           |
| slow_query_log_file | /var/lib/mysql/book-slow.log |
+---------------------+------------------------------+
1 row in set (0.001 sec)

+-----------------+----------+
| Variable_name   | Value    |
+-----------------+----------+
| long_query_time | 1.000000 |
+-----------------+----------+
1 row in set (0.001 sec)
```

<!-- TODO-VERIFY: SHOW VARIABLES LIKE 'slow_query%' -->
<!-- TODO-VERIFY: SHOW VARIABLES LIKE 'long_query_time' -->

三个数都读得懂：`slow_query_log = ON` 说明登记本在记；`slow_query_log_file` 是登记本的位置——**慢日志是一个普通文件**，Debian 上默认躺在数据目录里，名字是「主机名-slow.log」，用 tail、grep 都能翻（卷 1 第 7 章的文本三剑客全都用得上）；long_query_time = 1 是门槛。

> **警告**：SET GLOBAL 是**热生效**——立即起作用，但**重启 MariaDB 就忘了**。想让它成为长期制度，得写进配置文件（Debian 上是 /etc/mysql/mariadb.conf.d/50-server.cnf）再重启服务：

```ini
[mysqld]
slow_query_log      = ON
long_query_time     = 1
slow_query_log_file = /var/log/mysql/slow.log
```

放 /var/log/mysql/ 而不是数据目录，是为了跟错误日志做邻居、翻起来顺手，也给将来的日志轮转留了位置。SET GLOBAL 与配置文件的这层关系，是「临时调试」和「长期制度」的分界线——后者才扛得住重启。

顺带认识一个进阶开关：`log_queries_not_using_indexes`——把「没走索引的 SQL」也记进登记本（哪怕它没超时）。听起来很美，但它专抓「设计上就该全表扫」的小表查询，小表多时日志会被灌满，所以默认关着、生产上慎开；先用 1 秒门槛抓大鱼，这个开关留给专案调查。

### 6.2.2 一行慢日志逐段读

登记本翻开几分钟，等用户再点几次订单页，本子上就有账了。看最后一条：

```bash
tail -8 /var/lib/mysql/book-slow.log
```

示例输出（你的环境会略有不同；各行格式随 MariaDB 版本可能略有差异）：

```text
# Time: 261215 15:03:31
# User@Host: root[root] @ localhost [127.0.0.1]
# Thread_id: 128  Schema: shopdb  QC_hit: No
# Query_time: 2.418942  Lock_time: 0.000123  Rows_sent: 6  Rows_examined: 1048576
SET timestamp=1765774321;
SELECT * FROM orders WHERE customer_phone = '13800001234' ORDER BY created_at DESC LIMIT 10;
```

<!-- TODO-VERIFY: tail -8 /var/lib/mysql/book-slow.log -->

逐段读，每个字段都在回答一个问题：

| 字段 | 人话 | 这一单的读法 |
| --- | --- | --- |
| `# Time` | 几点几分记的账 | 15:03:31，正好落在用户投诉的时间段 |
| `# User@Host` | 谁报的找货 | root 从本机发起；若是 appuser@web-vm，还能顺藤摸到是哪台应用机 |
| `# Thread_id` | 第几号连接经手 | 128 号连接线程，配合 SHOW PROCESSLIST 可回溯现场 |
| `Schema` | 在哪个库找 | shopdb |
| `Query_time` | 找货花了多久 | 2.418942 秒——被记进本子的原因就在这一格 |
| `Lock_time` | 排队等锁多久 | 0.000123 秒，几乎没排队，时间都花在翻货架上 |
| `Rows_sent` | 交出去几件货 | 6 行 |
| `Rows_examined` | 翻了多少行才交出来 | 1048576 行 |
| `SET timestamp=` | 这条 SQL 当时的时间戳 | 保证日后回放日志时时间语义不变 |
| 最后一行 SQL | 找的是什么货 | 按手机号查订单、按时间倒序取 10 条 |

两个行数放在一起看，就是**整条慢日志最值钱的比值：Rows_examined / Rows_sent = 1048576 / 6 ≈ 17 万比 1**——翻了一座山的货架，只为交出 6 件货。凡是这个比值离谱地大，都说明查询在「翻整座山」而没有走捷径。至于捷径长什么样，6.3 节的 EXPLAIN 会亲自带你去现场看。

> **SRE 贴士**：long_query_time 千万别一时兴起设成 0——那会把**每一条** SQL 都记进登记本，高峰期日志膨胀的速度比业务数据还快，磁盘报警比慢查询来得更早。生产环境的常规姿势：线上长期开着 1 秒门槛做「体检」，集中排障时临时调成 0.5 秒抓细案，抓完改回来。

### 6.2.3 旁证：SHOW PROCESSLIST 抓现行

慢日志是「秋后算账」——SQL 跑完了才记账；**SHOW PROCESSLIST 是「抓现行」**——此刻正在跑的每条 SQL 一览无余。站点正卡着的时候，它比慢日志快一步：

```sql
SHOW FULL PROCESSLIST;
```

示例输出（你的环境会略有不同）：

```text
+-----+------+-----------+--------+---------+------+--------------+------------------------------------------------------+
| Id  | User | Host      | db     | Command | Time | State        | Info                                                 |
+-----+------+-----------+--------+---------+------+--------------+------------------------------------------------------+
| 128 | root | localhost | shopdb | Query   |   47 | Sending data | SELECT * FROM orders WHERE customer_phone LIKE '%888'|
| 133 | root | localhost | NULL   | Query   |    0 | starting     | SHOW FULL PROCESSLIST                                |
+-----+------+-----------+--------+---------+------+--------------+------------------------------------------------------+
```

<!-- TODO-VERIFY: SHOW FULL PROCESSLIST; -->

逐列读：Id 是连接号——正好对应慢日志里的 Thread_id，将来想掐掉这条 SQL 靠它（`KILL 128;`）；Command=Query 表示正在执行查询；State 是执行阶段；**Time 是这条 SQL 已经跑了多少秒——按这列找最大的，往往就是现行犯**；Info 是 SQL 原文。站点卡死的现场，一条 SHOW FULL PROCESSLIST 盯住 Time 最大的几行，十秒钟出嫌疑人名单。KILL 是急救动作（止血不治病），根因还是得回到慢日志和 EXPLAIN 慢慢查。

<br />

## 6.3 EXPLAIN：看穿一条 SQL 的执行计划

**这一节解决什么问题：慢 SQL 找到了，怎么知道它为什么慢、该往哪修？**

登记本只告诉你「这一单花了 2.4 秒」，没说**为什么**。**EXPLAIN 是 MariaDB 自带的「执行计划」（execution plan，数据库自己打算怎么执行一条 SQL 的方案说明）查看器**：在 SELECT 前面加上 EXPLAIN 两个字母，数据库不会真的去执行，而是把它**打算怎么找货**的方案原原本本告诉你——从哪几排货架下手、预计翻多少行、要不要额外排序。它是本章的灵魂：看病靠它，开方之后还要靠它复查。

### 6.3.1 第一条 EXPLAIN：把执行计划读出来

把慢日志里那条 SQL 原样拿来，前面加上 EXPLAIN，末尾加 `\G`（竖排显示，一行一个字段，比横排表格好读——后面读 SHOW INDEX 也这么用）：

```sql
EXPLAIN
SELECT * FROM orders
WHERE customer_phone = '13800001234'
ORDER BY created_at DESC
LIMIT 10\G
```

示例输出（你的环境会略有不同）：

```text
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
         table: orders
          type: ALL
 possible_keys: NULL
          key: NULL
      key_len: NULL
          ref: NULL
         rows: 1048576
        Extra: Using where; Using filesort
```

<!-- TODO-VERIFY: EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234' ORDER BY created_at DESC LIMIT 10\G -->

逐列读，按重要程度排座次：

- **id**——这条 SQL 里第几个「查询单元」。简单查询只有一行、id 恒为 1；碰到子查询或复杂 JOIN 时会出现多行，id 越大越先执行。本章只处理单行计划，知道有这回事即可。
- **select_type**——查询单元的类型：SIMPLE 表示不带子查询、不带 UNION 的普通查询。看到 SIMPLE 是好事，别的类型意味着 SQL 更复杂。
- **table**——这一步在翻哪张表：orders。
- **type**——**重中之重：查找方式**，下一小节专讲。这里的 ALL 是最差的一种。
- **possible_keys**——数据库「想到过」可以用的索引；NULL 说明它一个都没想起来。
- **key**——**实际决定用的索引**；NULL 说明最终一个都没用。possible_keys 有货、key 却是 NULL 也是常见情形——优化器算了算，觉得走索引不划算。
- **key_len**——用到的索引长度（字节），联合索引靠它判断「实际用到了前几列」，6.5.2 节再回来认它。
- **ref**——跟索引比对的值是什么类型：const 表示跟一个常数比。
- **rows**——**估算要翻多少行**。这里的 1048576，恰好就是 orders 的总行数。
- **Extra**——补充说明，下一小节专讲。这里出现了 Using filesort，一个警告信号。

把这份计划翻译成人话：**「orders 这张表没有可用索引，我打算从头到尾把 1048576 行全翻一遍，翻的过程中逐行比对手机号，翻完还要额外排一次序」**——慢日志里那 2.4 秒，就是这么一秒一秒翻出来的。这也解释了 6.1 节那句「越用越慢」：全表扫描的成本跟行数线性增长，表涨一倍，这一单就慢一倍。

### 6.3.2 type：查找方式的好坏阶梯

type 列回答「你打算怎么找」。从差到好是一个清晰的阶梯，记一句口诀：**看到 ALL 先脸红**。

| type | 人话 | 快慢 | 典型场景 |
| --- | --- | --- | --- |
| ALL | 全表扫描（full table scan）：从头翻到尾 | 最慢 | 没索引，或索引失效 |
| index | 扫整棵索引树：比 ALL 好一点，但也是全翻 | 慢 | 按索引列排序取全表 |
| range | 范围查找：只翻索引上的一段 | 尚可 | `WHERE created_at > '2026-01-01'` |
| ref | 按索引精确找「一类值」 | 快 | 等值查询命中普通索引 |
| eq_ref | 连表时按主键/唯一索引精确找一行 | 很快 | JOIN 时每行只对应一条 |
| const | 最多一行，直接取 | 最快 | 主键或唯一键等值查询 |

一句话记阶梯：**ALL → index → range → ref → eq_ref → const，越往右越快**。优化目标的底线：高频查询不许出现 ALL；能到 ref 就及格，const 是惊喜。eq_ref 和 const 多见于 JOIN 与主键查询；本章案例的目标，就是把 ALL 拉到 ref。

还有一个「查全表本来就该全扫」的例外要交代：数据字典类的小表（比如只有几十行的配置表）、故意要全部行的报表，type=ALL 并不丢人——**阶梯是给高频、大表的查询准备的**，别见到 ALL 就条件反射地加索引，先看 rows 是几百还是几百万。

### 6.3.3 rows 与 Extra：估算行数与两个红色警报

**rows 是估算值，不是精确值。**它来自数据库的「统计信息」（statistics，优化器对数据分布的记账：这一列有多少个不同值、表大概多少行）。统计信息偶尔会过期，估算就会离谱，甚至让优化器选错索引——这时跑一句 ANALYZE TABLE 让它重新数一遍就好（6.7.3 节）。读 rows 的正确姿势是**横向比**：改写 SQL 前后各跑一次 EXPLAIN，rows 从一百万掉到个位数，就是优化的直接证据。

**Extra 列是数据库的小声嘀咕**，大多数时候人狠话不多，但有两个词一出现就要竖起耳朵：

- **Using filesort**——「拿到结果后，我还要额外排一次序」。ORDER BY 的列没被索引顺带管到时就会出现；数据量小（比如只有 6 行）时无所谓，数据量大时排序本身就是大开销。它的可怕程度跟 rows 挂钩——先记住这条，6.6 节会再见到它。
- **Using temporary**——「我要先建一张临时表再处理」。常见于 GROUP BY、DISTINCT 用法不当，比 filesort 更重，看见就该警觉。
- 顺便认一个**绿灯**：**Using index**——「要取的列索引里都有，不用回表翻正文」，业内叫**覆盖索引**（covering index），是性能上佳的标志。

> **SRE 贴士**：EXPLAIN 是只读的——它不执行 SQL、不改任何数据，生产库上随便跑。给自己立条规矩：**任何要上线的 SQL，先 EXPLAIN 一眼**；type 不是 ALL、rows 不是天文数字，再放行。这条一分钟的纪律，能拦下八成「上线三天开始变慢」的事故。

### 6.3.4 EXPLAIN 速判三步与 JOIN 的样子

拿到 EXPLAIN 输出，三十秒速判三步：**第一步看 type**——ALL 直接判负，记下这条 SQL 的坐标；**第二步看 rows**——乘上单行成本感受量级（rows 十万 × 每行哪怕 0.01 毫秒，也是 1 秒起步）；**第三步看 Extra**——filesort、temporary 挂没挂。三步全绿，这条 SQL 才配上线。

JOIN 查询的执行计划长什么样，也值得提前认一次脸——id 相同的两行，各翻各的表：

```sql
EXPLAIN
SELECT o.id, c.company
FROM orders o JOIN customers c ON o.customer_id = c.id
WHERE c.company = '示例科技'\G
```

示例输出（你的环境会略有不同；customers 是演示用的客户表）：

```text
*************************** 1. row ***************************
           id: 1
  select_type: SIMPLE
         table: c
          type: ref
 possible_keys: idx_company
          key: idx_company
         rows: 1
        Extra: Using index condition
*************************** 2. row ***************************
           id: 1
  select_type: SIMPLE
         table: o
          type: ref
 possible_keys: idx_customer_id
          key: idx_customer_id
         rows: 12
        Extra: Using where
```

<!-- TODO-VERIFY: EXPLAIN SELECT o.id, c.company FROM orders o JOIN customers c ON o.customer_id=c.id WHERE c.company='示例科技'\G -->

读法：第一行先按 company 用索引精确找到客户（估 1 行）；第二行拿这个客户的 id 到 orders 的 idx_customer_id 索引上找它名下的订单（估 12 行）。**JOIN 的本质就是「逐行拿着对方的键再查一次」，每一行的 type 都要过得了关**——若第二行的 type 是 ALL，等于每找到 1 行客户都要把 orders 全表翻一遍。JOIN 慢，十有八九慢在被驱动的那张表没索引。

<br />

## 6.4 索引原理：B+ 树为什么快

**这一节解决什么问题：加一个索引为什么能让查询快几万倍？它的原理是什么？什么时候又会失效？**

### 6.4.1 B+ 树：字典的侧边目录

**索引（index）**的底层结构叫 **B+ 树（B+ Tree，一种多路平衡查找树）**——名字吓人，道理就是一本字典：字典正文几十万个词按拼音排好了，**侧边目录**标着「A 在第 1 页、B 在第 40 页……」。查「shu」不必从第一页往后翻，先看目录定位到 S 段第 800 页，再在那一小段里顺着往下找，几步就到。

没有索引的表就是一本**没有目录的字典**：查一个词只能从第一页翻到最后一页——这正是 type=ALL 的全表扫描。有了索引，B+ 树把索引列的值**排好序**存成一棵矮胖的多叉树：树根是总目录，树枝是章节目录，叶子节点才是货真价实的行数据。矮胖是关键——**一千万行的表，树高也就三四层**，从根走到叶子只要三四步指针跳转，每一步的代价都极小。这就是 rows 能从一百万降到个位数的物理原理：**不是数据库变勤快了，是它不用再翻整本字典了**。

一个隐藏彩蛋：**主键天生自带一棵 B+ 树**（表数据本身就按主键顺序挂在树上，业内叫聚簇索引），所以 `WHERE id = 500` 永远是 const 级别的快——第 3 章建表时反复强调每张表都要有主键，道理在这里。

### 6.4.2 三种「索引失效」：目录不是万能的

目录能帮上忙的前提是**目录的排列方式和你的找法对得上**。三种常见写法会让索引白建，先认脸再防身。

**第一种：LIKE '%xxx'——只记得名字的结尾。**字典按「开头字符」排列：`WHERE customer_phone LIKE '138%'` 能走索引（找「138 开头」就是顺着树往下走一段，type=range）；但 `LIKE '%888'` 找的是「以 888 结尾的」，开头都不知道，目录彻底废掉，退回全表扫；`'%888%'` 同理。口诀：**通配符打头，索引扭头就走。**

**第二种：函数包列——把目录页撕下来重新抄写。**`WHERE YEAR(created_at) = 2026` 想查今年的订单：索引里存的是 created_at 的原始值，2026-03-15、2025-08-02 混排在一起；对列套上 YEAR() 之后，数据库只能**对每一行现算一遍函数再比对**——等于把整本字典翻出来重抄一遍目录再查，索引形同虚设。改法是把运算挪到常数那边：`WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'`——索引完好，type=range。对列做任何运算、套任何函数，都是同一个结局。

**第三种：隐式类型转换——拿着拼音目录查笔画。**customer_phone 是 VARCHAR（字符串）列，查询时写成 `WHERE customer_phone = 13800001234`（没打引号，成了数字）：数据库得把每一行的字符串先转成数字再比对，而索引按字符串排序、比对按数字算，两套规矩对不上号，索引失效。口诀：**列是什么类型，就按什么类型传值**——字符串老老实实带引号。

三种失效收成一张速查表：

| 失效写法 | 为什么废 | 改成 |
| --- | --- | --- |
| `LIKE '%888'` | 目录按开头排列，不知道开头 | 需求上改前缀匹配 `LIKE '138%'`，或用全文索引（进阶） |
| `YEAR(created_at) = 2026` | 对列套函数，等于重抄目录 | 范围条件 `created_at >= ... AND < ...` |
| `phone = 13800001234`（数字比字符串列） | 类型对不上，逐行转换比对 | 带引号 `'13800001234'` |

> **SRE 贴士**：判断「我这条 SQL 索引到底用没用上」永远只有一条正路：**跑 EXPLAIN，看 type 和 key 两列**。背失效场景是防身，跑 EXPLAIN 是确诊——两者配合，才不会被「我明明建了索引啊」这种玄学困住。

### 6.4.3 回表：为什么 SELECT * 总是慢半拍

细心的读者会问：B+ 树的叶子节点存的是「索引列的值 + 主键」，那查询要的其他列（比如 amount）存在哪？——在正文里，也就是主键那棵树上。于是查询有了两段式动作：**先在索引树上找到行的主键，再回正文取整行**——这个动作叫**回表**（回到表里再取一次数据）。索引再快，回表也要按主键再跳一次树，查的列一多，回表的账就越大。

这就解释了 6.3.3 节那盏绿灯 Using index 为什么珍贵：**要取的列索引里都有，就不用回表**，一趟搞定：

```sql
-- 要回表：idx_customer_phone 里只有手机号和 id，amount 得回正文取
SELECT amount FROM orders WHERE customer_phone = '13800001234';

-- 把 (customer_phone, amount) 建成联合索引后，索引本身就是答案，
-- EXPLAIN 的 Extra 会亮起 Using index——一次都不用回正文
```

推论一句话：**SELECT * 是回表大户**——把所有列都要一遍，几乎必回表；高频查询按需取列，是零成本的好习惯。但别走向另一个极端：为了覆盖索引把二十个列全塞进索引，那是 6.5.3 节警告过的「索引不是越多越好」的另一种犯法。覆盖索引留给最高频的那一两条查询就好。

<br />

## 6.5 建索引实践

**这一节解决什么问题：决定建索引了，怎么建、建在哪列、建几个？索引的代价是什么？**

### 6.5.1 CREATE INDEX 与 SHOW INDEX

给 orders 的手机号列建索引，一条命令：

```sql
CREATE INDEX idx_customer_phone ON orders (customer_phone);
```

三段读法：CREATE INDEX 后面是**索引名**（起名习惯 idx_含义_列名，三个月后还能看懂）；ON orders 指明建在哪张表；括号里是**索引列**。等价写法还有 `ALTER TABLE orders ADD INDEX idx_customer_phone (customer_phone)`，效果完全一样，选顺眼的用。在实验室一百万行的表上建索引，几秒钟完事——生产大表远没有这么轻松，6.7.2 节专门讲。

建完先验收，用 SHOW INDEX 看登记在册的索引：

```sql
SHOW INDEX FROM orders\G
```

示例输出（你的环境会略有不同，节选关键字段）：

```text
*************************** 1. row ***************************
        Table: orders
   Non_unique: 1
     Key_name: idx_customer_phone
 Seq_in_index: 1
  Column_name: customer_phone
    Collation: A
  Cardinality: 197383
     Sub_part: NULL
       Packed: NULL
         Null:
   Index_type: BTREE
```

<!-- TODO-VERIFY: SHOW INDEX FROM orders\G -->

读法：Key_name 是索引名；Column_name 是索引列；Index_type = BTREE 印证了 6.4 节的 B+ 树；Cardinality（基数）是数据库对「这一列有多少个不同值」的估算。**基数越高、区分度越好，索引越值钱**：手机号几乎人各一个，基数接近行数，查一个号能精确锁定几行；反过来 status 只有 paid/refunded 两个值，基数是 2，在它上面建索引等于白建——翻一半货架和翻全部货架没什么区别。删索引用 `DROP INDEX idx_customer_phone ON orders;`。

### 6.5.2 联合索引与最左前缀：电话簿先按姓再按名

真实查询经常一查就是好几个条件。一张只按姓排序的电话簿，碰到同名同姓还得挨个翻；更好的电话簿是**先按姓排、姓相同再按名排**——一本目录同时服务两种查法。这就是**联合索引（composite index，多列合起来排一棵 B+ 树）**：

```sql
CREATE INDEX idx_name ON employees (last_name, first_name);
```

它按「先 last_name、后 first_name」的字典序排列，于是：

- 查 `last_name = '王'`——能用上（第一列整列有序）；
- 查 `last_name = '王' AND first_name = '小'`——能用上（两列都在序上）；
- 只查 `first_name = '小'`——**用不上**（名在整本簿子里的排序是打乱的，跟 `LIKE '%888'` 一个道理）。

这条规律叫**最左前缀原则（leftmost prefix principle）：联合索引只有从最左列开始、连续地用，索引才生效**。两条推论顺手记住：其一，等值条件的列放前面、范围条件的列放后面（范围条件之后的列就「断序」了）；其二，key_len 这时派上用场——联合索引 (a, b, c) 的 key_len 若只覆盖 a、b 两列的长度，说明实际只用到前两列。

把这套思路套回本章的订单查询，还能再顺手优化一步。慢 SQL 是「按手机号查、再按 created_at 倒序取 10 条」，把两个条件合成一棵树：

```sql
CREATE INDEX idx_phone_created ON orders (customer_phone, created_at);
```

这本电话簿先按手机号排、同号再按时间排——查完 6 行订单时，它们在这段索引里**已经按时间排好序了**，ORDER BY 白送，6.3.3 节那个 Using filesort 警报也随之消失（Extra 里不再出现）。等值列在前、排序列在后，正是推论其一的活用。

### 6.5.3 索引的代价：不是越多越好

目录不是免费的，两笔账要算清：

- **写入变慢**：每次 INSERT、UPDATE、DELETE，除了改正文还要**同步改所有相关的目录**——索引越多，每一笔写涉及的簿记越多。读多写少的报表库随便建；写密集的订单库，每加一个索引都要掂量。
- **占磁盘**：每个索引都是一棵独立的 B+ 树，都要占空间；列越宽（比如 VARCHAR(255)）树越大。索引攒多了，内存里装不下热数据，反而拖累读。
- **累坏优化器**：索引一多，每条 SQL 进来优化器都要把候选索引逐个掂量一遍，候选越多掂量越慢、选错的概率也越大——6.7.3 节的统计信息要伺候的对象也翻倍。

> **警告**：索引不是越多越好。见过最离谱的表上挂着 17 个索引——每一笔 INSERT 都要维护 17 棵 B+ 树，写入吞吐直接腰斩，而其中 9 个从建完那天起就没人用过。建索引前先过三问：这条查询高频吗？这列区分度高吗？现有的联合索引能不能顺带覆盖它？三问过半答不上来，就先不建。

> **SRE 贴士**：索引建在哪列？不要拍脑袋，**拿慢日志投票**：把慢日志翻一遍，出现频率最高的 WHERE / ORDER BY / JOIN ON 列就是候选。判断标准一句话：**WHERE 里经常做等值或范围过滤、且区分度高的列，值得建**。给 status 这种只有两个值的列建索引，是新手最常见的无效投资。

<br />

## 6.6 优化案例一条龙：从 2.6 秒到 0.05 秒

**这一节解决什么问题：把前面所有武器串起来，走一遍完整的优化闭环。**

现在把 6.1 节的故事真正办完。实验室里先把「案发现场」造出来——把 orders 造到一百万行（先造表、插 1 行种子数据）：

```sql
CREATE DATABASE IF NOT EXISTS shopdb;
USE shopdb;
CREATE TABLE orders (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  customer_phone VARCHAR(20) NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  status VARCHAR(10) NOT NULL DEFAULT 'paid',
  created_at DATETIME NOT NULL
);
INSERT INTO orders (customer_phone, amount, status, created_at)
VALUES ('13800001234', 199.00, 'paid', '2026-06-01 12:00:00');
```

再用「翻倍造数」把行数指数级堆上去：每执行一次 INSERT SELECT，表里的行数翻一倍——1 变 2、2 变 4……20 轮之后就是 2 的 20 次方 ≈ 105 万行（卷 1 第 14 章的 for 循环派上用场，整个造数过程一两分钟）：

```bash
for i in $(seq 1 20); do
  mariadb shopdb -e "INSERT INTO orders (customer_phone, amount, status, created_at)
                     SELECT customer_phone, amount, status, created_at FROM orders;"
done
```

最后一条 UPDATE 把手机号和时间戳按 id 打散，模拟真实分布（每个手机号只对应几行订单）：

```sql
UPDATE orders
SET customer_phone = CONCAT('138', LPAD(id % 200000, 8, '0')),
    created_at     = '2026-01-01 00:00:00' + INTERVAL (id % 330) DAY;
```

案发现场齐活：手机号 13800001234 名下有 6 笔订单（id 为 1234、201234、401234、601234、801234、1001234 的那 6 行），但想找到它们，数据库得翻过整座山。整条优化链路画出来：

```mermaid
flowchart TD
    A["慢日志抓到 SQL<br/>Query_time 2.4 秒"] --> B["EXPLAIN：type=ALL<br/>rows=1048576"]
    B --> C["分析 WHERE 列：<br/>手机号区分度高、查询高频"]
    C --> D["CREATE INDEX<br/>几秒钟建完"]
    D --> E["再 EXPLAIN：type=ref<br/>rows=6"]
    E --> F["curl 四段计时复测<br/>首字节 2.6 秒 → 0.05 秒"]
```

**第 1 步：慢日志抓到 SQL。**6.2.2 节那条 Query_time 2.418942 的记录就是案犯，SQL 原样取出。

**第 2 步：EXPLAIN 看病。**6.3.1 节已经确诊：type=ALL、key=NULL、rows=1048576、Extra 带 Using filesort——全表扫描。

**第 3 步：对症开方。**WHERE 的等值条件是 customer_phone：区分度高（Cardinality 接近总行数）、业务上高频（客服天天按手机号查单）——过得了 6.5.3 节的三问，值得建：

```sql
CREATE INDEX idx_customer_phone ON orders (customer_phone);
```

**第 4 步：再 EXPLAIN 复查。**同一份 EXPLAIN 再跑一遍，这次的输出：

示例输出（你的环境会略有不同）：

```text
           id: 1
  select_type: SIMPLE
         table: orders
          type: ref
 possible_keys: idx_customer_phone
          key: idx_customer_phone
      key_len: 81
          ref: const
         rows: 6
        Extra: Using index condition; Using where; Using filesort
```

<!-- TODO-VERIFY: EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234' ORDER BY created_at DESC LIMIT 10\G（建索引后） -->

逐项对照：type 从 ALL 升到 **ref**；possible_keys 和 key 都填上了 idx_customer_phone；**rows 从 1048576 掉到 6**；ref=const 表示拿一个常数到索引上比对。Extra 里 Using filesort 还挂着——但它现在只排 6 行，是毛毛雨（6.3.3 节说过，filesort 的可怕程度跟 rows 挂钩）。真要连这点排序也省掉，可以建 (customer_phone, created_at) 联合索引——正好是 6.5.2 节留的思考题。

**第 5 步：前端 curl 计时验收。**回到 6.1 节那条 curl -w，同一页面再测一次：

示例输出（你的环境会略有不同）：

```text
DNS解析  0.000010s
TCP连接  0.000148s
首字节   0.052187s
总耗时   0.052334s
```

<!-- TODO-VERIFY: curl -s -o /dev/null -w "..." http://127.0.0.1/orders.php?phone=13800001234（建索引后） -->

首字节段 2.64 秒 → 0.05 秒，五十多倍。慢日志侧的验收更简单：把订单页再点几十次，**登记本再也记不上它的账**——0.05 秒离 1 秒的门槛差着二十倍，「慢日志里等不来它的名字」就是治愈证明。

全程没有改一行应用代码、没有加一台机器——一个索引，十来分钟闭环。这才是 SRE 跟数据库打交道最值钱的日常：**慢不是玄学，是一道有标准解法的工程题。**

最后一步是把这次优化写进复盘，让下一次少走弯路。复盘记录不用长，四行就够：

```text
【优化复盘】2026-12-15 15:35  订单查询页慢
现象：curl 首字节 2.64s；慢日志 Query_time 2.42s、Rows_examined 1048576
证据：EXPLAIN type=ALL、key=NULL、rows=1048576（全表扫描）
动作：CREATE INDEX idx_customer_phone ON orders (customer_phone)
结果：EXPLAIN type=ref、rows=6；curl 首字节 0.05s；慢日志再无新账
```

这份记录的每一行都是回扣：现象回扣 curl -w，证据回扣 EXPLAIN，结果回扣对比验收。攒多了你会发现自己重复犯的坑其实只有两三种——复盘就是把「教训」变成「检查清单」的过程。

> **SRE 贴士**：生产 vs 实验室——翻倍造数和按 id 打散这两招只许在实验室玩：往生产表灌一百万行垃圾数据、全表 UPDATE 改写历史数据，都是要写进事故报告的操作。生产上的「造数」是只读的：**拿生产的慢日志和 EXPLAIN 做分析，动手改的只有索引**，而且要在维护窗口里做。

<br />

## 6.7 两个进阶坑：深分页与大表改表

**这一节解决什么问题：索引建完就高枕无忧了吗？还有两个数据量一大就现形的坑。**

### 6.7.1 深分页：LIMIT 1000000,10 为什么越翻越慢

分页的经典写法是 LIMIT 偏移量、条数：

```sql
SELECT * FROM orders ORDER BY id LIMIT 1000000, 10;
```

「跳过前 100 万行、取 10 行」——坑就在「跳过」二字的实现上：数据库**没有「直接跳到第 100 万行」的快捷方式**，它得老老实实按索引扫过前 100 万行、读完、再扔掉，只把最后 10 行交给你。页码越深，扔掉的越多，越翻越慢——哪怕 id 上有索引也救不了，因为索引只保证「按序读得快」，省不掉「读完再扔」的浪费。

优化思路一句话：**别让数据库扔东西，改成「记住上次的位置」**——这就是游标法（cursor，分页游标）：每一页把本页最大的 id 带给下一页，下一页从那里继续：

```sql
SELECT * FROM orders WHERE id > 1000000 ORDER BY id LIMIT 10;
```

主键的 B+ 树直接从 1000000 这个位置出发取 10 行，不论翻到第几页都是毫秒级。代价是「跳页」不再免费——没有上一页的位置就跳不过去；好在「上一页 / 下一页」式的翻页（手机 App 信息流、后台列表）正是游标法的主场。两种翻法的账摆在一起看：

| | LIMIT 1000000, 10 | WHERE id > 1000000 LIMIT 10 |
| --- | --- | --- |
| 实际扫描 | 1000010 行 | 10 行 |
| 扫掉的行去哪了 | 读完扔掉，纯浪费 | 一行都不扔 |
| 第 N 页的耗时 | 随页码线性变慢 | 恒定，毫秒级 |
| 能否跳页 | 能（但越来越慢） | 不能（只能连续翻） |

### 6.7.2 大表改表：千万级 ALTER 的锁表风险

6.5.1 节建索引只花了几秒钟——那是实验室的一百万行。把行数换成五千万，画面完全不同：CREATE INDEX、ADD COLUMN 这类 **DDL（Data Definition Language，改表结构的语句）**在生产大表上是高风险动作。MariaDB 的 InnoDB 支持一部分 online DDL（联机改表：ALTER 时带上 `ALGORITHM=INPLACE, LOCK=NONE`，边改边允许读写），但即便如此，改表过程仍要占用接近表体积两倍的磁盘，仍可能被长事务堵成锁表，一旦中途失败，回滚又是一场灾难。

生产上的稳妥做法是 **pt-online-schema-change**（Percona Toolkit 工具集里的改表神器）：它新建一张改好结构的「影子表」，把旧数据分批拷过去，再用触发器把增量同步上，最后原子改名换位——全程业务几乎无感。分工一句话：**实验室直接 ALTER，生产大表用 pt-online-schema-change**（或先拿同量级数据彩排 ALTER 的耗时与磁盘余量，再排维护窗口）。

实验室里也值得认识一下「明示在线改表」的写法——把方式和锁级别写在明面上：

```sql
ALTER TABLE orders ADD INDEX idx_status (status), ALGORITHM=INPLACE, LOCK=NONE;
```

带这两个子句的意图是明确告诉 MariaDB「按在线方式改」；如果这个操作做不到在线，它会当场报错拒绝，而不是默默退回锁表模式——**宁可失败也不偷偷锁表**，这正是裸跑 ALTER 最危险的地方（它可能悄悄选了更重的路径）。生产上跑之前，实验室先彩排这一句，看它报不报错、跑多久。

> **警告**：在千万级以上的生产表上裸跑 ALTER TABLE 之前，先回答三个问题：这张表多大、要改多久（拿同量级的实验室数据估）？磁盘剩余空间够放第二份表吗？业务低峰是什么时候？三个问题没答案就动手，等于闭眼过马路——DDL 中途被打断或锁表，阻塞的是所有依赖这张表的业务。

> **SRE 贴士**：生产 vs 实验室——DDL 的后果只在生产上才严重，所以规则是：实验室里大胆练（表小，坏了重建就是），生产上永远「先彩排后动手」。这个习惯下一章还会再用一次：第 7 章搭主从复制，也是先在一台机上彩排，再上两台 VPS 落地。

### 6.7.3 ANALYZE TABLE：让优化器重新数一遍

EXPLAIN 的 rows 是估算值，估得准不准取决于统计信息新不新鲜。大批量导入、删除之后，统计信息可能严重过期——优化器算出的 rows 离谱，甚至选错索引。这时一句 ANALYZE TABLE 就够：

```sql
ANALYZE TABLE orders;
```

示例输出（你的环境会略有不同）：

```text
+---------------+---------+----------+----------+
| Table         | Op      | Msg_type | Msg_text |
+---------------+---------+----------+----------+
| shopdb.orders | analyze | status   | OK       |
+---------------+---------+----------+----------+
```

<!-- TODO-VERIFY: ANALYZE TABLE orders; -->

它不搬数据、只重新清点样本，秒级完成，生产上随时可以跑。规矩一句话：**大批量数据变更之后，顺手 ANALYZE 一下**，让 EXPLAIN 的 rows 重新可信。

它还有一个「玄学杀手」的用途：某条 SQL 跑得好好的，某天突然慢了，但没人改过 SQL、没加过索引——十有八九是统计信息过期，优化器换了个坏计划。先 ANALYZE 一下试试，再去做更复杂的推理；很多「灵异事件」到这一步就结案了。

<br />

---

## 本章小结

| 知识点 | 一句话 | 关键判据 |
| --- | --- | --- |
| 分层定位 | 先用卷 2 第 2 章四问 + curl -w 排除网络 | 首字节段肥 = 服务端处理慢 |
| 慢查询日志 | 仓库的超时找货登记本 | slow_query_log=ON；long_query_time 是门槛 |
| 慢日志读法 | 看 Rows_examined / Rows_sent 比值 | 比值离谱大 = 在翻整座山 |
| EXPLAIN | 执行计划查看器，只读零风险 | type / key / rows / Extra 四列定乾坤 |
| type 阶梯 | ALL→index→range→ref→eq_ref→const | 高频查询见 ALL 先脸红 |
| Extra 警报 | Using filesort / Using temporary | 可怕程度跟 rows 挂钩 |
| 索引原理 | B+ 树 = 字典侧边目录，矮胖三四层 | rows 从百万到个位数 |
| 失效三坑 | LIKE '%x'、函数包列、类型不匹配 | 确诊靠 EXPLAIN |
| 联合索引 | 电话簿先按姓再按名 | 最左前缀；等值在前、范围在后 |
| 索引代价 | 写入变慢、占磁盘 | 高频 + 高区分度才值得建 |
| 深分页 | LIMIT 1000000,10 在「读完再扔」 | 游标法：记住上次位置 WHERE id > 上页最大值 |
| 大表 DDL | 千万级 ALTER 有锁表风险 | 实验室直接改，生产用 pt-online-schema-change |
| 统计信息 | rows 靠统计信息估算 | 大批量变更后 ANALYZE TABLE |

一条收束全章的主线：**慢是一个可以被证据钉住、被计划看穿、被索引治好的工程问题。**先让慢日志记账，再让 EXPLAIN 招供，然后建索引对症，最后用同一套工具复查——这套「找慢—看病—开方—复查」的闭环，值得成为你处理每一条慢 SQL 的标准动作。

---

## 动手练习

在自己的云电脑上完成以下练习。 MariaDB 是第 3 章装的、orders 是本章 6.6 节造的，正好把本章成果留成你的「优化试验田」；建议把练习 1 的慢日志片段存进 /data/home/demo/，它就是你第一份数据库排障档案。

**练习 1（动手）**：按 6.6 节把 shopdb.orders 造到一百万行，打开慢查询日志（门槛 1 秒），故意执行三条不同的慢 SQL——`WHERE customer_phone LIKE '%888'`、`WHERE status = 'paid'`、深分页 `LIMIT 500000, 10`。然后读慢日志：每条的 Query_time、Rows_sent、Rows_examined 各是多少？哪一条的比值最离谱？

**练习 2（分析）**：下面三条 SQL 的 WHERE 条件，哪些能走 6.6 节建好的 idx_customer_phone 索引？为什么？逐条给出 EXPLAIN 里预期的 type：① `WHERE customer_phone LIKE '138%'`；② `WHERE customer_phone LIKE '%888'`；③ `WHERE LEFT(customer_phone, 3) = '138'`。

**练习 3（思考）**：后台列表页的 SQL 是 `SELECT * FROM orders ORDER BY id LIMIT 990000, 10`，运营同时要求支持「直接跳到任意页」。游标法还适用吗？如果不适用，给出一个折中方案（提示：游标法管「上一页 / 下一页」；跳页需求可以退而求其次——限制最大可跳页码，或用「跳到某 id 附近」的搜索框代替页码输入）。
