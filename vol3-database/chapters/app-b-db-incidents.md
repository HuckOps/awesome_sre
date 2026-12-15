---
title: "附录 B 数据库事故 30 坑"
sidebarTitle: "附录 B 事故 30 坑"
---

# 附录 B 数据库事故 30 坑

> 这 30 条坑是卷3 全书 + 前两卷数据库相关章节里，新手最先栽进去、老手也偶尔回头看的地方。体例与卷2 附录 B 完全一致：按类分组，每坑一行四列——**症状**（你看到了什么）、**最可能原因**（按概率从高到低，最多三个）、**定位命令**（先敲哪条）、**解法与出处**（怎么修、正文哪章讲透了）。它是词典不是教材：每行都能独立用，读不透的回章节里补原理。

> **SRE 贴士**：排障永远先问「最近改了什么」。30 坑里一大半的答案不是「哪坏了」，而是「昨晚谁动了它」——发版、改配置、导数据、清 binlog，时间点对上了，一半的排查就可以直接跳过。改了什么 → 报什么错 → 先止损 → 再找根因，这个顺序救过无数次凌晨三点的夜。

## 如何用这份表

**这一节解决什么问题：面对「数据层出异常」，先有地图，再翻词典。**

卷2 第 2 章讲过排障总法：**分层收窄**。一次数据请求也是一条链——服务 → 权限与网络 → 数据与 SQL → 性能 → 执行计划，任何一环断了，症状都是「网站不对劲」。下面这张总图把这条链排成排障版，30 坑全部挂在上面；第 6 章那条「慢日志 → EXPLAIN → 索引」的慢查询链路，就是图的最底下两层：

```mermaid
flowchart TD
    A["现象：数据层异常<br/>连不上 / 慢 / 报错 / 数据不对"] --> B["第 1 层 服务与连接<br/>systemctl / mysqladmin ping"]
    B -->|"活着"| C["第 2 层 权限与网络<br/>SHOW GRANTS / bind-address / 安全组"]
    C -->|"连得上"| D["第 3 层 数据与 SQL<br/>报错码 / SHOW CREATE TABLE"]
    D -->|"语句没错"| E["第 4 层 性能<br/>SHOW PROCESSLIST / 慢日志"]
    E -->|"抓到嫌疑 SQL"| F["第 5 层 执行计划与索引<br/>EXPLAIN → CREATE INDEX"]
```

图怎么读：从「现象」出发自上而下，**哪层先断就停在哪层查**——服务没起时别去调索引，报 Access denied 时别去查磁盘。每一层对应附录的分组：B.1 管第 1–2 层，B.2 管第 3 层，B.4 管第 4–5 层；B.3（备份恢复）、B.5（复制）、B.6（Redis）是三条外围专线，各有各的小链路。

动手前先过一遍「排障五步」，每一步只回答一个问题：

| 步骤 | 问自己 | 顺手用什么 |
| --- | --- | --- |
| ① 定现象 | 谁报的、报什么、从几点开始 | 报错原文、监控曲线（第 8 章） |
| ② 问变更 | 最近 24 小时谁动过：发版、改配置、导数据、清日志 | `history`、变更记录、问人 |
| ③ 分层测 | 按总图从上到下，哪层先断停哪层 | 各组的「起手式」 |
| ④ 找证据 | 报错码与错误原文说了什么 | SHOW 类命令 / journalctl / 慢日志 |
| ⑤ 定改法 | 先止损（KILL / 切流 / 回滚），再根治 | 备份先行，动作留痕 |

按症状直接翻组（索引）：看到「连不上 / Access denied / Too many」翻 B.1；「Unknown column / 乱码 / 锁」翻 B.2；「备份 / 恢复 / binlog」翻 B.3；「变慢 / 全表扫 / OOM」翻 B.4；「复制 / 延迟 / 1236」翻 B.5；「Redis / MISCONF / 雪崩」翻 B.6。

排障路上反复出现的术语，先备好小抄（完整定义与类比都在对应章节）：

| 术语 | 一句话解释 | 详解 |
| --- | --- | --- |
| binlog | 数据库的「记账流水」，每笔改动记一笔 | 第 4 章 |
| 位点 | 流水读到哪、誊到哪的坐标（File + Position） | 第 4、7 章 |
| relay log | 从库的「收件筐」：主库发来的流水先存这 | 第 7 章 |
| 元数据锁 | 改结构（DDL）与长事务互等的锁，一堵全堵 | 第 6 章 |
| 事务 | 一组改动先记草稿，确认无误再誊账 | 第 2 章 |
| utf8mb4 | 真·完整 UTF-8，emoji 也存得下；老 utf8 是阉割版 | 第 3 章 |
| collation | 排序规则：同一串字按什么顺序排 | 第 3 章 |
| EXPLAIN type | 执行计划的「查找方式」，ALL = 全表扫 | 第 6 章 |
| TTL / maxmemory | Redis 键的保质期 / 内存上限 | 第 9 章 |
| PITR | 时间点恢复：快照打底 + 流水重放 | 第 4、13 章 |
| safe updates | 拒办无主键条件改删的登录姿势（--i-am-a-dummy） | 第 2 章 |
| 雪崩 | 大量缓存同时失效，请求全砸向数据库 | 第 10 章 |

接到告警先分流：「连不上」类走 B.1；「数据不对」类走 B.2；「备份/恢复/误删」类走 B.3；「慢」类走 B.4；「复制延迟」类走 B.5；「Redis 抖动」类走 B.6。分流错了组，最贵的代价是在错误的层上白查半小时。

生产 vs 实验室对照（本卷的老规矩，同一个坑两边姿势不同）：

| 环节 | 实验室（book 云电脑） | 生产（VPS / 业务库） |
| --- | --- | --- |
| 连不上 | 大胆放开端口练 ss / nc | 三层墙一层都不许随便开，走 SSH 隧道 |
| 改数据 | 敲错就重装，无所谓 | 一律先 BEGIN、预览、验货（附录 A A.1 三连） |
| 清 binlog / PURGE | 随便清，练手感 | 双人复核 + 对照最近全量备份时间（B.3 警告） |
| 恢复演练 | 删库重来都行 | 只能在演练库做，先备份，留全程记录（第 13 章） |

常见误动作对照（排障时最容易「帮倒忙」的几个反射，先戒掉再谈排障）：

| 误动作 | 为什么错 | 正确姿势 |
| --- | --- | --- |
| 连不上就把 bind-address 改 0.0.0.0 | 把保险柜的门直接敞开 | 查四层墙（B.1 第 4 条），走隧道或白名单 |
| 慢了先重启数据库 | 现场全毁，长事务中断还可能连带回滚错乱 | 先 PROCESSLIST 抓现场，再谈重启 |
| 连接满就调大 max_connections | 坑挖深了，泄漏照样填满 | 查连接构成（Sleep 还是长查询），治根 |
| 恢复前不做新备份 | 半途而废的恢复把最后的好存档也盖了 | 恢复动作第一步永远是先备份现状 |
| KEYS \* 查键 | 单线程全库阻塞，百万键全店打烊 | SCAN 分批游走（第 9、11 章） |

六组起手式速览（记不住全部命令时，至少把这六条第一命令背成本能）：

| 组 | 一句话 | 起手式第一命令 |
| --- | --- | --- |
| B.1 连接 | 服务活着吗 | `systemctl is-active mariadb` |
| B.2 数据 | 现在连的是哪本账 | `SELECT DATABASE();` + `SHOW CREATE TABLE 表名\G` |
| B.3 备份 | 昨晚的备份在吗 | `ls -lh /data/backup/mysql/` |
| B.4 性能 | 谁占着窗口 | `SHOW FULL PROCESSLIST;` |
| B.5 复制 | 两个 Yes 一个 0 | `SHOW REPLICA STATUS\G` |
| B.6 Redis | 活着吗、落盘健康吗 | `redis-cli ping` |

## B.1 连接类（6 条）

**这一节解决什么问题：「连不上」和「连上不动」的六种面孔——服务、账号、网络、连接池各背一锅。** 服务与端口的底层手法（systemctl、ss、journalctl）见卷 1 第 13 章，网络探测见卷 2 附录 A A.1。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `ERROR 2002: Can't connect through socket` | ① 服务没起或挂了（最常见）② 配置改坏起不来（datadir 权限、语法错）③ 磁盘满起不来 | `systemctl status mariadb`；`journalctl -u mariadb -n 50`；`df -h /` | 回滚刚改的配置再起；详见第 3 章（3.9 第一现场）、第 8 章 |
| `ERROR 1045: Access denied for user` | ① 口令敲错 ② 账号 host 限定不含你的来源 ③ 账号没建/被清退 | `SELECT User,Host FROM mysql.user;`；`SHOW GRANTS FOR 'app'@'localhost';` | 对齐口令与 host；账号变更走三步迁移；详见第 5 章（5.3） |
| `ERROR 1040: Too many connections` | ① 连接打满上限（连接池没管住/连接泄漏）② 慢查询占着连接不放，突发流量一来就爆 | `SHOW GLOBAL STATUS LIKE 'Threads_connected';` 对照 max_connections；`SHOW FULL PROCESSLIST;` | 修连接池与慢查询根因，调上限是最后手段；详见第 8 章（8.3 连接数水位） |
| 远程连不上 3306（本机一切正常） | ① bind-address 锁在 127.0.0.1（Debian 默认即如此）② 系统防火墙/云安全组没放行 ③ 账号 host 不含来源 IP | 服务端 `ss -tulnp \| grep 3306`；`SHOW VARIABLES LIKE 'bind_address';`；客户端 `nc -zv -w 3 主机 3306` | 规范姿势本就不放行 3306——走 SSH 隧道（卷 2 第 7 章）或内网白名单；详见第 5 章（5.2） |
| 能连上但极慢（每句都要等几秒） | ① 慢查询与锁等待占着窗口 ② 语句没超时上限（默认 0 = 不限时），长查询拖满连接 | `SHOW FULL PROCESSLIST;`（Time 与 State 两列）；慢日志（附录 A A.4） | 杀长查询、给会话设语句超时（MariaDB 叫 max_statement_time，MySQL 叫 max_execution_time）、治慢 SQL；详见第 6 章 |
| `SHOW PROCESSLIST` 一排 Sleep（连接堆积） | ① 应用没关连接（连接泄漏）② wait_timeout 太长，僵尸连接占坑 ③ 连接池只借不还 | `SHOW GLOBAL STATUS LIKE 'Threads_connected';` 看水位趋势；数 Sleep 行占比 | 修应用（用完即还）、调 wait_timeout、水位进监控；详见第 8 章、第 6 章 |

连接类报错码对号入座（报错码是数据库的「病名」，先认病名再翻条目）：

| 报错码 | 一句话 | 去哪条 |
| --- | --- | --- |
| 2002 | socket 连不上：服务多半没起 | 第 1 条 |
| 2003 | TCP 连不上指定主机：网络/端口层 | 第 4 条 |
| 1045 | 账号或口令不对 | 第 2 条 |
| 1040 | 连接数打满上限 | 第 3 条 |
| 1044 / 1142 | 没这个库/表的权限 | 第 2 条（授权层级见附录 A A.2） |
| 1698 | root 走 unix_socket 认证却用了口令连 | 第 2 条（3.4 节） |

B.1 起手式（三条命令 10 秒定位「库没起、端口没听、还是数据层有错」）：

```bash
systemctl is-active mariadb                # ① 进程活着吗
ss -tulnp | grep 3306                      # ② 端口在听吗、听谁的
mariadb -u root -e "SHOW DATABASES;"       # ③ 连得上、可服务吗
```

本组三坑深挖：

- **「远程连不上 3306」的正确解法多数是「不解」**：bind-address 默认面墙、安全组不放行、账号 host 限本机——三层全是故意的。需要跨机访问时，第一选项是 SSH 隧道（卷 2 第 7 章），第二选项是内网地址 + 防火墙白名单（卷 1 第 16 章），`0.0.0.0` 永远排最后。
- **Too many connections 时先别急着改 max_connections**：上限调大只是把坑挖深，泄漏的连接照样填满。先 `SHOW FULL PROCESSLIST` 看连接都是谁、在干什么——一排 Sleep 就是应用的锅，一排长查询就是慢 SQL 的锅（回 B.4）。
- **1045 的隐藏分支**：root 在 Debian 上走 unix_socket 认证（3.4 节），用「mariadb -u root -p」反而报 1045/1698——这不是密码忘了，是认证方式认的是「你是哪个系统用户」。

## B.2 SQL 与数据类（5 条）

**这一节解决什么问题：语句写错、数据存坏、结构误读——第 3 层的五件日常。** SQL 基础在第 2 章，字符集链路在第 3 章 3.8 节。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `ERROR 1054: Unknown column 'xxx'` | ① 列名打错/顺序记岔 ② 连错库或连错环境（查的是另一台）③ 表结构刚被人改了 | `SHOW CREATE TABLE 表名\G`；`DESC 表名;`；`SELECT DATABASE();` 确认在哪本账 | 对齐列名与库；接手先看结构再动数据；详见第 2 章 |
| 中文或 emoji 乱码（存进去变 `??`） | ① 库/表字符集不是 utf8mb4（老 utf8 = utf8mb3，存不了 emoji）② 连接字符集三处没对齐 ③ 建表没显式指定 | `SHOW VARIABLES LIKE 'character%';`；`SHOW CREATE TABLE 表名;` | 库默认、表、连接三处全对齐 utf8mb4；详见第 3 章（3.8） |
| 排序乱（ORDER BY 结果不合常理） | ① collation（排序规则）选错：大小写、重音、中文排序行为各异 ② JOIN 两表列 collation 不一致 ③ 字符列存了数字 | `SHOW CREATE TABLE 表名;` 看 COLLATE 一行 | 建库时钉死 utf8mb4_general_ci；改 collation 先在测试库演练；详见第 3 章 |
| AUTO_INCREMENT 断号疑云（id 跳号） | ① 事务回滚、INSERT 失败也消耗了号 ② 行被 DELETE（删了不回补）③ 批量插入按批发号 | `SHOW CREATE TABLE 表名;`（看 AUTO_INCREMENT 当前计数）；`SELECT MAX(id) FROM 表;` | 断号是发号器正常行为——id 要唯一不连续，别当 bug 修；详见第 2 章 |
| 大事务把表锁死（一条 SQL 全业务排队） | ① BEGIN 后迟迟不提交，草稿占着行锁 ② 单条 UPDATE/DELETE 改几十万行拖成大事务 ③ DDL 被长事务堵住，后续全部排队 | `SHOW FULL PROCESSLIST;`（Time 大、State 是锁等待的行） | `KILL id` 止血；拆小批量、用完即提交；详见第 2 章（2.8.4 警告）、第 6 章 |

SQL 与数据类报错码对号入座：

| 报错码 | 一句话 | 去哪条 |
| --- | --- | --- |
| 1054 | 列名不存在 | 第 1 条 |
| 1146 | 表不存在：连错库，或表真被删了（回 B.3） | 第 1 条 |
| 1064 | 语法错：多半少了分号、引号没闭合 | 第 1 条 |
| 1366 | 存不进去：值与字符集/类型不合 | 第 2 条 |
| 1406 | Data too long：超过列宽 | 第 1 条（类型选型见第 2 章） |
| 1175 | safe updates 红牌：无主键条件改删被拒 | 第 5 条（安全三习惯见附录 A A.1） |

本组三坑深挖：

- **乱码要查的是「整条链」而不是一处**：客户端连接 → 会话字符集 → 库默认 → 表定义，四处任何一处不是 utf8mb4，emoji 就死在那一站。`SHOW VARIABLES LIKE 'character%'` 一屏看完连接侧，`SHOW CREATE TABLE` 一眼看完表侧——两句 SQL 是第 3 章留下的「核查手段」。
- **大事务的锁是「占着茅坑」型**：BEGIN 之后哪怕只改一行，直到 COMMIT/ROLLBACK 之前这行都归你。开着事务去开会、去吃饭、去过夜，回来就是一屏锁等待——第 2 章的警告「草稿别过夜」说的就是它。
- **AUTO_INCREMENT 的号不回收**：INSERT 失败、事务回滚都算「号已发出」。业务上需要「连续编号」（发票号之类）就单独立一张发号表，别指望自增主键兼职。

## B.3 备份恢复类（5 条）

**这一节解决什么问题：备份与恢复环节的五种「最要命」——它们平时没感觉，出事时全是天大的事。** 备份原理在第 4 章，误删与时间点恢复的完整演练在第 13 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| mysqldump 中途卡住（半天不动） | ① 撞上没提交的长事务，一致性快照拿不到 ② 磁盘满/慢，文件写不出 ③ 有 DDL 在排队抢元数据锁 | 另开终端 `SHOW FULL PROCESSLIST;`；`df -h /data`；`ls -lh` 看备份文件在不在长 | 处理长事务后重跑；详见第 4 章（4.2.5）、第 6 章 |
| 恢复后数据比预期少 | ① 备份本身不完整（没等 dump 结束/管道中断）② 恢复时选错库、漏导文件 ③ 备份与出事时刻之间有缺口（没 binlog 或不全） | `zcat 备份 \| grep 'Dump completed'`（尾行在才算导完）；恢复后 `SELECT COUNT(*)` 对账 | 缺口靠 binlog 重放补（PITR，附录 A A.3）；详见第 4 章、第 13 章 |
| `--single-transaction` 用错姿势（备份期间业务反被锁） | ① 库里混着 MyISAM 表（参数对它无效）② 叠加了 `--lock-all-tables` / `--flush-logs` ③ 把它当免检牌，大事务长跑不停 | `SHOW TABLE STATUS FROM book_shop;` 看 Engine 列是否清一色 InnoDB | 引擎统一 InnoDB 再谈在线备份；详见第 4 章（4.2.5 警告） |
| 磁盘满备份失败（`No space left on device`） | ① 备份与数据同盘且旧备份挤满 ② gzip 管道中途断，留下半个坏包 ③ 日志/慢日志疯长抢地盘 | `df -h /data`；`du -xh --max-depth=1 /data \| sort -h \| tail`（卷 1 第 11 章手法） | 清旧备份、备份异机（rsync）、分区水位进监控（第 8 章）；详见第 4 章、卷 1 第 11 章 |
| binlog 被清理，无法时间点恢复 | ① 手动 PURGE 或自动过期把还需要的流水删了 ② binlog 与备份同住一块盘，一起陪葬 ③ 实例从没开 binlog（log_bin=OFF） | `SHOW BINARY LOGS;` 对照出事时间点（那页流水还在不在）；`SHOW VARIABLES LIKE 'log_bin';` | 流水没了只能回到最近快照，缺口补不回——防复发靠异机留存与双人复核（下方警告）；详见第 13 章、第 4 章 |

> **警告**：生产库上执行 `PURGE BINARY LOGS`、调小 binlog 过期参数这类「删流水」操作，必须**双人复核**：一人报要删的文件名/时间点，另一人对照 `SHOW BINARY LOGS;` 与最近一次全量备份的时间逐条确认后，才许执行。流水删错一页，那段时间的数据就永远回不来了——这不是修辞，是 PITR 的物理边界。

> **SRE 贴士**：没演练过的恢复方案等于没有方案。第 13 章的演练记录要写清「什么时间、删了什么、恢复了多久、数据对没对上」——真刀真枪演练一次的收益，超过读十遍备份文档；出事当夜你靠的是肌肉记忆，不是现翻文档。

## B.4 性能类（5 条）

**这一节解决什么问题：「怎么突然慢了」的五种病因——元凶从一条 SQL 到一整个连接池。** 慢查询完整链路在第 6 章，水位指标在第 8 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 突然整体变慢（昨天还好好的） | ① 一条慢 SQL / 长事务拖住所有人（元数据锁连锁排队）② 流量突增（业务高峰、爬虫）③ 刚上线的 SQL 或索引变更 | `SHOW FULL PROCESSLIST;`（Time 长的行）；慢日志最新记录；QPS 与连接水位对比（第 8 章） | 杀元凶止损，再按第 6 章链路治根；详见第 6 章、第 8 章 |
| EXPLAIN 显示 type=ALL（全表扫描） | ① WHERE 列没建索引 ② 条件写法让索引失效（回第 4 条）③ 小表全扫本就划算（别过度优化） | `EXPLAIN SELECT …\G`（type、rows、Extra 三看）；`SHOW INDEX FROM 表;` | 一条龙：慢日志 → EXPLAIN → 建索引 → 复查；详见第 6 章（6.3–6.6） |
| 深分页慢（越翻越卡，`LIMIT 1000000, 20`） | ① OFFSET 要先扫过并丢弃前 100 万行 ② 页码越深代价越大，每页都从零重扫 | `EXPLAIN SELECT … LIMIT 1000000, 20\G`（rows 天文数字） | 改游标分页：记住上一页末尾的 id，`WHERE id > 上次值 ORDER BY id LIMIT 20`；详见第 6 章 |
| 索引建了不走（明明有索引，key 还是 NULL） | ① 对索引列套函数或运算（`YEAR(created_at)=2026`）② 隐式类型转换（字符串列拿数字比）③ LIKE 前置通配 `'%xx'` ④ 统计信息过期，优化器选错 | `EXPLAIN SELECT …\G` 对照改写前后；`SHOW INDEX FROM 表;` | 让列「裸着」参与比较；`ANALYZE TABLE` 刷新统计；详见第 6 章（6.7） |
| 内存抖动、OOM 边缘（free 忽高忽满） | ① 大查询/大备份与数据库抢内存 ② 同机的 Redis 等内存大户没设上限 ③ 缓存参数与机器内存不匹配 | `free -h`；`top` 看谁在涨；`dmesg \| grep -i oom`（谁被杀过） | 大操作错峰、Redis 设 maxmemory（第 9 章）、内存水位进监控；详见第 8 章、卷 1 第 11 章 |

B.4 起手式（三条命令锁定「谁慢、为什么慢」）：

```bash
mariadb -u root -e "SHOW FULL PROCESSLIST;"    # ① 此刻谁在跑：Time 长的行是嫌疑人
tail -n 20 /var/lib/mysql/book-slow.log        # ② 登记本最新一页：抓嫌疑 SQL（路径按你的 slow_query_log_file）
mariadb -u root -e "EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234'\G"   # ③ 看病三列：type / rows / Extra
```

本组三坑深挖：

- **「突然变慢」九成是「变」字**：先问变更（五步法的第 ② 步），再查现场。一条在跑的大 UPDATE 没提交，后面所有想改这张表的语句全部排队——PROCESSLIST 里 Time 最大的那行通常就是答案。
- **EXPLAIN 的 rows 是估算值不是精确值**：它来自统计信息，统计信息会过期。看到 rows 离谱先别骂 SQL，`ANALYZE TABLE` 让优化器重新数一遍，常常「免费治好」。
- **深分页的病根是「翻过去再扔掉」**：OFFSET 100 万意味着数据库真的翻了 100 万行才给你 20 行。游标分页（记住上次位置）把「翻 100 万」变成「从上次的位置接着走」，翻到多深都不变慢。

## B.5 复制类（4 条）

**这一节解决什么问题：主从复制断线、延迟、错位——「看哪个线程停了」是排障的坐标系。** 三线程模型与接线全流程在第 7 章，延迟采集在第 8 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `Slave_IO_Running: No` | ① 网络不通或主库 bind-address 锁在 127.0.0.1（Last_IO_Error 提 connecting to master）② repl 账号口令/host 不对（提 Access denied）③ server_id 撞号 | `SHOW REPLICA STATUS\G` 读 Last_IO_Error 原文；两台各跑 `SHOW VARIABLES LIKE 'server_id';` | 按 Last_IO_Error 对症；详见第 7 章（7.4 三个认脸） |
| Seconds_Behind_Master 持续增大（延迟越拉越开） | ① 主库写入猛增，从库重放追不上 ② 从库上跑着大查询/大备份抢资源 ③ 重放卡在某条报错上 | 监控趋势（第 8 章采集行）；`SHOW REPLICA STATUS\G` 看 Last_Errno 与两个 Pos 坐标 | 大备份挪时机、错峰大查询；持续恶化先止损（读流量切回主库）；详见第 7 章、第 8 章 |
| binlog 位点断（`ERROR 1236`：Could not find first log file name） | ① 主库 binlog 被清理/重置，从库要的位点没了 ② 主库重装换机，流水序号重开 ③ 坐标手抄抄错 | 主库 `SHOW BINARY LOGS;` 对照从库报错里的文件名与位点 | 位点没了只能重建从库（重新全量 + 接线）；防复发靠 binlog 留存策略；详见第 7 章、第 13 章 |
| 主键冲突 1062（`Last_SQL_Errno: 1062`，Duplicate entry） | ① 有人绕过复制直接改了从库（从库被当可写）② 主从各自写入了同主键数据 ③ 全量导入前没清干净旧数据 | `SHOW REPLICA STATUS\G`（Last_SQL_Error 给出表与主键值）；拿报错值两边 `SELECT` 对质 | 对齐数据后 `START REPLICA;` 续跑；铁律**从库只读**；详见第 7 章（7.4） |

复制认脸决策图（报错先分流到「收小票」还是「誊账」）：

```mermaid
flowchart TD
    A["复制不健康"] --> B["IO 线程 No<br/>收不到小票"]
    A --> C["SQL 线程 No<br/>誊不下去"]
    B --> B1["查网络/账号/bind/位点<br/>B.5 第 1、3 条"]
    C --> C1["查数据不一致<br/>B.5 第 4 条"]
```

> **SRE 贴士**：复制排障先看「哪个线程停了」：IO 线程停了查网络、账号、bind-address（收不到小票）；SQL 线程停了查数据不一致（誊不下去）。「看线程」比一句笼统的「复制坏了」精确十倍——这个坐标系来自第 7 章的三线程模型。巡检口诀「两个 Yes、一个 0、一个 0」背熟，异常一眼现形。

## B.6 Redis 类（5 条）

**这一节解决什么问题：Redis 的连接、落盘、卡顿、雪崩——单线程的世界里，一条慢命令就是一次全店打烊。** 安装与五类型在第 9 章，穿透/击穿/雪崩在第 10 章，持久化在第 11 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| redis-cli 连不上（Connection refused 或保护模式报错） | ① 服务没起 ② bind 127.0.0.1 而你从别的机器连（或保护模式拒绝远程写）③ 6379 被防火墙拦 | `systemctl status redis-server`；`ss -tulnp \| grep 6379`；`redis-cli ping` | 起服务；远程需求走 SSH 隧道而不是改 bind；详见第 9 章（9.8.2） |
| `MISCONF … not able to persist on disk`（写入被拒） | ① 磁盘满，RDB 写不出 ② 进程对持久化目录无写权限 ③ 数据盘被挂成只读 | `df -h`；`redis-cli INFO persistence`（rdb_last_bgsave_status:err）；`journalctl -u redis-server -n 30` | 清盘/修权限，落盘恢复后写入自动放行；详见第 9 章、第 11 章 |
| KEYS \* 卡死（Redis 突然全线卡顿） | ① `KEYS *` / `FLUSHALL` 之类全库命令阻塞单线程 ② 大键（几 MB 的值）被高频读写 ③ 短时写入洪峰 | `redis-cli INFO commandstats \| grep -iE "keys\|flush"`（谁干的事）；问一句「刚谁在跑脚本」 | 一律 SCAN 分批；危险命令改名/禁用；详见第 9 章（9.8.3 警告）、第 11 章 |
| 缓存雪崩表现（DB 瞬间突增、命中率跳水） | ① 大量键同一时刻过期（同批 SET 同一 TTL）② Redis 重启后全空，请求全部打到 DB ③ 缓存层抖动引发连接堆积 | `redis-cli INFO stats`（keyspace_hits / misses 算命中率）；`redis-cli DBSIZE` 对比常态；DB 侧 Threads_connected（第 8 章） | TTL 加随机抖动、重启后预热、DB 侧限流降级；详见第 10 章（穿透/击穿/雪崩）、第 8 章 |
| RDB / AOF 落盘失败（bgsave 一直报错、AOF 不增长） | ① 磁盘满或目录无权限 ② 内存太大 fork 卡顿（小机器大实例）③ AOF 开了但配置路径不可写 | `redis-cli INFO persistence`（rdb_last_bgsave_status、aof_enabled、aof_last_write_status 三行）；`df -h` | 清盘修权限、大实例错峰 bgsave；`rdb_last_bgsave_status:ok` 才算健康；详见第 11 章、第 9 章 |

INFO persistence 关键字段速读（持久化健康就认这三行）：

| 字段 | 健康值 | 回答的问题 |
| --- | --- | --- |
| `rdb_last_bgsave_status` | ok | 上次快照拍成了吗 |
| `rdb_changes_since_last_save` | 越小越好 | 快照之后攒了多少改动没落袋 |
| `aof_last_write_status` | ok（开 AOF 时） | 流水还写得进吗 |

B.6 起手式（三连判断「活没活、写不写得进、盘还有没有」）：

```bash
redis-cli ping                                              # ① 活着吗
redis-cli INFO persistence | grep -E "rdb_last|aof_last"    # ② 落盘健康吗
df -h                                                       # ③ 盘还有地方写吗
```

> **警告**：`FLUSHALL`（全清）与 `KEYS *`（全库阻塞）是 Redis 的两条「一键事故」命令。反射动作刻进肌肉记忆：看到有人建议 KEYS \*，拦下；执行 FLUSHALL 前，确认三遍连的是哪台实例——客户端标签写错一行，清的就是生产。

## 实战走查：一次「站点突然全慢」的完整定位

**这一节解决什么问题：把五步法与总图串成一条完整动线，看一坑怎么从「告警」走到「收工」。** 场景为示例：第 14 章综合实战搭的站点，用户反馈「页面对不对不好说，但都特别慢」。

① 定现象——先拿到一手数据，慢在传输还是慢在后端：

```bash
curl -s -o /dev/null -w 'ttfb=%{time_starttransfer}s  total=%{time_total}s  code=%{http_code}\n' http://127.0.0.1:8081/
# ttfb=2.61s —— 等首字节等了 2.6 秒：嫌疑在应用背后的数据层（计时模板见卷 2 附录 A A.1）
```

② 问变更——最近 24 小时谁动过：

```bash
history | tail -n 20
# 输出示例：凌晨 02:10 有一条 mariadb 登录——有人登库「补数」
```

③ 分层测——按总图自上而下：`systemctl is-active mariadb` 活着、能连上、SQL 不报错，停在第 4 层**性能**，翻 B.4。

④ 找证据——谁占着窗口不放：

```bash
mariadb -u root -e "SHOW FULL PROCESSLIST;"
# 一行 Time=3600、State=Waiting for table metadata lock、Info=UPDATE orders SET … —— 长事务现形
tail -n 20 /var/lib/mysql/book-slow.log
# 慢日志里全是同一类 SELECT 在排队，Lock_time 一列长得扎眼
```

> 两条输出互相咬合：PROCESSLIST 里那条 3600 秒没提交的 UPDATE 是元凶，慢日志里 Lock_time 高企的排队 SELECT 是受害者——这就是 B.4 第 1 条「元数据锁连锁排队」的标准现场。

⑤ 定改法——先止损，再防复发：

```bash
mariadb -u root -e "KILL 42;"     # 止血：掐掉长事务的连接（id 为示例）
mariadb -u root -e "SHOW FULL PROCESSLIST;"   # 复核：队列开始消化
```

复盘结论（写进 runbook）：补数脚本 `BEGIN` 之后忘了 `COMMIT`，草稿占着锁过了一夜。防复发动作：补数脚本一律包事务、用完即提交（第 2 章纪律）；`SHOW FULL PROCESSLIST` 进每日巡检（第 8 章）；「长事务」列入值班交接必查项。

## 复盘：把每一次事故变成一条 runbook

30 坑都修完不算完，出过的事故要沉淀。每次排障结束，用这张表收尾，下次同类问题直接翻你的 runbook：

| 复盘三问 | 写进文档的内容 | 沉淀动作 |
| --- | --- | --- |
| 怎么发现的？ | 报警来源 / 用户反馈 / 巡检命令 | 把发现手段固化成监控项（第 8 章） |
| 怎么定位的？ | 实际起效的命令链与关键输出（脱敏后） | 把命令链写进 runbook，附「输出怎么读」 |
| 怎么防复发的？ | 根因 + 对应的配置/流程改动 | 配置变更先演练（第 13 章），流程写进值班手册 |

runbook 模板（一次一坑，写完入库，下次照单抓药）：

```text
# runbook：<坑名>
现象：<报警原文 + 一句人话翻译>
影响面：<哪些库/表/接口/时段>
定位：<实际起效的命令链，含关键输出一行>
解法：<止损动作 + 根治动作>
防复发：<配置/流程改动，验收命令>
出处：卷3 附录 B 第 N 条；变更单 <日期或链接>
```

> **SRE 贴士**：附录 A 管命令，本附录管思路，你自己的 runbook 管「你们家」的坑。三条腿都齐了，凌晨的告警才叫「按流程走」，而不叫「靠勇气上」。数据库的事故有一条铁律贯穿全书：**数据丢了很难找回来，所以备份、演练、双人复核这三件事，永远排在「跑得快」前面。**
