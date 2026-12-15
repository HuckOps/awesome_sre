---
title: "附录 A 卷3 命令速查表"
sidebarTitle: "附录 A 命令速查表"
---

# 附录 A 卷3 命令速查表

> 卷3 正文把数据库与中间件从原理讲到实战，这份表只做一件事：**把它们压成一页一行的词典**。体例与前两卷附录 A 完全一致——每节标「覆盖第几章」，每条三列：命令是什么、一句话说清它干什么、最常用的参数长什么样。参数只收正文讲过、生产也高频的；拿不准的组合回到对应章节看完整讲解，或先用 `命令 --help` 问机器自己。

> 两类读者两种用法：忘了参数的，按节名直接查表；第一次管数据库、不知道「网站连不上该按什么顺序查」的，每节开头那句「起手式」和节末的组合块就是路线图。表里的命令都能独立成立，但排障时它们是一条链——链怎么连，见附录 B《数据库事故 30 坑》。

> **SRE 贴士**：MariaDB 全家工具新旧两名并存——mariadb / mariadb-dump / mariadb-admin 与 mysql / mysqldump / mysqladmin 是同一个程序的两个名字（第 3 章）。本表统一用 mariadb 系正名；你在老教程、别人脚本里看到 mysql 系老名，当同义词读即可。

> **警告**：表里的 `DROP TABLE`、`PURGE BINARY LOGS`、`FLUSHALL`、`KEYS *` 都属于「知道自己在干什么才许敲」的命令——生效快、影响面广，多数不可逆。生产机上敲之前，先想清楚受影响的还有谁；改数据的动作，先包事务（见 A.1 的安全三连）。

## A.1 SQL 基础（第 2 章）

覆盖第 2 章。动数据前的固定起手式：**先 SELECT 预览，再动手改**。表的顺序就是学习顺序：进客户端 → 建表 → 写入 → 查询 → 改删（安全三习惯）→ 事务。SQLite 与 MariaDB 的 SQL 主体一字不差，变的只是「进门方式」。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `sqlite3 demo.db` | 翻开（或新建）一本 SQLite 单据，提示符变 `sqlite>` | `sqlite3 /data/demo.db`（零守护进程，无服务可管） |
| `.quit` | 退出 sqlite3 | `.quit` 或 Ctrl+D（点命令不加分号） |
| `.mode column` `.headers on` | 查询输出列对齐 + 显示表头 | 进会话先敲这两条，后面的查询输出才好读 |
| `.tables` | 列出库里的表 | `.tables`（空输出 = 还没有表） |
| `.schema 表名` | 看建表语句原文 | `.schema members`（接手别人的表，先看结构再动数据） |
| `mariadb -u root` | 进 MariaDB 客户端（Debian root 走 unix_socket 免密） | `mariadb -u root -p`（设过口令的账号加 -p 交互输入） |
| `mariadb -u app -p --i-am-a-dummy` | 带安全模式登录：无主键条件的 UPDATE/DELETE 拒办 | 简写 `-U`；拒办报错码 1175——给毛手毛脚配的护栏，生产标配 |
| `mariadb -u root -e "SQL"` | 跑一条 SQL 就退出，脚本主力 | `mariadb -u root -e "SHOW DATABASES;"`（-e = execute） |
| `exit` | 退出 MariaDB 客户端 | `exit` 或 Ctrl+D（提示符变 `->` = 上句少了分号） |
| `USE 库名;` | 选账本（MariaDB 一台机里很多本账） | `USE book_shop;`（SQLite 一个文件就是一本账，没这句） |
| `CREATE TABLE …` | 画菜单：定列名、类型、主键 | 模板见下方 |
| `INSERT INTO 表 (列) VALUES (…);` | 写一行数据，列显式列出防列序坑 | `INSERT INTO members (name, phone) VALUES ('小张','13800001234');` |
| `SELECT … WHERE …` | 按条件查账 | `SELECT * FROM orders WHERE member_id = 1;` |
| `… AND / OR / IN / LIKE` | 组合条件与模糊匹配 | `WHERE item LIKE '%奶茶%'`（% 任意长、`_` 恰好一字）；`WHERE id IN (1,3,5)` |
| `… IS NULL` | 找「这栏没填」的行 | `WHERE member_id IS NULL;`（NULL 不是 0 也不是空串，不能用 = 比） |
| `SELECT … ORDER BY … LIMIT` | 排序后取前 N 条 | `SELECT * FROM orders ORDER BY created_at DESC LIMIT 10;` |
| `SELECT … GROUP BY … HAVING` | 分堆数数，堆成之后再筛 | `SELECT item, COUNT(*) FROM orders GROUP BY item HAVING COUNT(*) >= 2;` |
| `COUNT(*) / AVG / MAX / SUM` | 聚合四件套 | `SELECT COUNT(*) AS 单数, AVG(price) AS 均价 FROM orders;` |
| `SELECT … JOIN … ON` | 两表按外键连查 | `SELECT o.id, m.name FROM orders o JOIN members m ON o.member_id = m.id;` |
| `UPDATE 表 SET 列=值 WHERE …;` | 改单（必带 WHERE） | 安全三连见下方 |
| `DELETE FROM 表 WHERE …;` | 退单（必带 WHERE） | 同上：先同条件 SELECT 预览，再包事务 |
| `BEGIN; … COMMIT; / ROLLBACK;` | 事务三段式：开草稿、落账或撕稿 | 流程见下方事务块 |

建表模板（类型选型口诀：数数 INT、字短 VARCHAR、时间 DATETIME、金额 DECIMAL；SQLite 主键是 `INTEGER PRIMARY KEY`，MariaDB 是 `INT AUTO_INCREMENT PRIMARY KEY`）：

```sql
CREATE TABLE members (
    id         INTEGER PRIMARY KEY,           -- SQLite 自动发号；MariaDB 写 INT AUTO_INCREMENT PRIMARY KEY
    name       VARCHAR(50) NOT NULL,          -- NOT NULL：这列必须填，空着拒绝收单
    phone      VARCHAR(20) UNIQUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

改/删安全三连（第 2 章纪律，生产肌肉记忆）：

```sql
SELECT * FROM orders WHERE member_id = 1;    -- ① 预览：这条 WHERE 会命中谁，先看清楚
BEGIN;                                       -- ② 开草稿
UPDATE orders SET price = 14.0 WHERE id = 3; -- ③ 草稿里改（条件比预览更收紧）
SELECT * FROM orders WHERE id = 3;           -- ④ 事务内验货：范围对不对、值对不对
COMMIT;                                      -- ⑤ 满意落账；反悔就 ROLLBACK;
```

> ①③⑤ 的顺序不能乱：**预览 → 包事务 → 验货再落账**。还有一条：开了事务就尽快了结——迟迟不 COMMIT/ROLLBACK 会长时间锁住相关行，别的连接改不动、读被阻塞，业务跟着卡（第 2 章 2.8 的警告）。

SQL 四大门类小抄（生产变更里「这条 SQL 是 DDL 还是 DML」直接决定审批与风险等级）：

| 门类 | 管什么 | 代表语句 | 点单类比 |
| --- | --- | --- | --- |
| DDL | 表的结构本身 | CREATE / ALTER / DROP | 画菜单、改菜单、换菜单 |
| DML | 表里的数据 | INSERT / UPDATE / DELETE | 写单、改单、退单 |
| DQL | 读数据 | SELECT | 对账、查单 |
| DCL | 账号与权限 | GRANT / REVOKE | 发门禁卡、收门禁卡 |

安全三习惯小抄（三条习惯连成固定动作链，缺一条就回到 2.7 节那个「30 万张券全改废」的故事）：

| 习惯 | 动作 | 挡住谁 |
| --- | --- | --- |
| ① 同条件 SELECT 预览 | 动手前先看这条 WHERE 会命中谁 | 忘写 WHERE、条件写宽 |
| ② BEGIN/COMMIT 包住改动 | 事务内验货，满意再落账 | 「已生效、不可撤」的改错 |
| ③ `--i-am-a-dummy` 登录 | 无主键条件的改删直接拒办（1175 红牌） | 手滑的全表 UPDATE/DELETE |

SQLite ↔ MariaDB 写法对照（SQL 主体原样通用，差异只在「门口」；完整表见第 2 章 2.10 节）：

| 写法 | SQLite | MariaDB |
| --- | --- | --- |
| 主键自动发号 | `INTEGER PRIMARY KEY` | `INT AUTO_INCREMENT PRIMARY KEY` |
| 看建表语句 | `.schema 表名` | `SHOW CREATE TABLE 表名;`（信息更全，含字符集） |
| 选账本 | 文件即账，无此句 | `USE 库名;` |
| 列表结构 | `.tables`（点命令，sqlite3 专属） | `SHOW TABLES;` |
| 输出风格 | 安静，无事不报 | 带边框表格 + `3 rows in set` 回执 |

详见第 2 章。

## A.2 MariaDB 管理与加固（第 3、5 章）

覆盖第 3、5 章。接手一台装了库的机器，起手式是「验证三连」：进程、端口、可服务，10 秒内定位问题在「库没起」「端口没听」还是「库活着但数据层有错」。加固的主线是**最小权限**：一库一号、只授用得到的权限、柜门朝墙放。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `systemctl status mariadb` | 看服务活没活、最近日志几行 | `systemctl status mariadb`（`inactive (dead)` = 没起） |
| `systemctl enable --now mariadb` | 开机自启并立刻启动 | `systemctl enable --now mariadb`（enable 只管自启，--now 顺手拉起） |
| `systemctl restart mariadb` | 改完 my.cnf 后重启生效（主配置不支持热加载） | 改配置前先备份原文件，改后先 status 验活 |
| `journalctl -u mariadb -n 50` | 服务起不来的第一现场 | `journalctl -u mariadb -n 50`（九成报错写着在这，看日志手法见卷 1 第 13 章） |
| `mariadb-secure-installation` | 安全初始化向导：root 口令、删匿名账号、禁 root 远程、删 test 库 | `mariadb-secure-installation`（交互式，一路默认全 y 即合格） |
| `CREATE DATABASE … utf8mb4` | 建库并钉死字符集 | `CREATE DATABASE book_shop DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;` |
| `CREATE USER 'app'@'localhost' …` | 开户并发钥匙（完整账号 = 名字 + @ + 允许的来源） | `CREATE USER 'app'@'localhost' IDENTIFIED BY '一串强口令';` |
| `GRANT … ON 库.* TO …` | 库级最小授权（四件套） | `GRANT SELECT, INSERT, UPDATE, DELETE ON book_shop.* TO 'app'@'localhost';` |
| `SHOW GRANTS FOR …` | 查某账号的钥匙清单 | `SHOW GRANTS FOR 'app'@'localhost';`（第一行 `USAGE ON *.*` = 只有登录权，别被通配符吓到） |
| `SELECT User, Host FROM mysql.user;` | 全部账号点名（查匿名账号与多余账号） | `User=''` 即匿名账号，向导漏掉的在这里现形 |
| `DROP USER 'x'@'host';` | 清退账号（收门禁卡） | `DROP USER 'app'@'localhost';`（配合三步迁移，别原地改现网账号） |
| `bind-address = 127.0.0.1` | 柜门朝向：只听本机（Debian 默认即安全最优） | 配置行见下方 ini 块；放宽前先答「有没有别的机器要直连」 |
| `SHOW VARIABLES LIKE 'bind_address';` | 问运行时真值，别猜配置文件 | `mariadb -u root -e "SHOW VARIABLES LIKE 'bind_address';"`（「文件说」与「运行说」打架，以运行说为准） |
| `ss -tulnp \| grep 3306` | 端口层验证：监听在哪、听谁的 | `ss -tulnp \| grep 3306`（`127.0.0.1:3306` = 面墙，`0.0.0.0:3306` = 面大街） |
| `mariadb -u root -e "SHOW DATABASES;"` | 确认可服务：连得上、看得见库 | 三连的第三条；顺带检查 test 库该不在 |

接手机器的「验证三连」：

```bash
systemctl is-active mariadb                # ① 进程活着吗
ss -tulnp | grep 3306                      # ② 端口在听吗、听谁的
mariadb -u root -e "SHOW DATABASES;"       # ③ 连得上、可服务吗
```

bind-address 相关配置行（`/etc/mysql/mariadb.conf.d/50-server.cnf`）：

```ini
[mysqld]
bind-address            = 127.0.0.1   # 默认即最优：只听本机。真要跨机，优先内网地址 + 防火墙白名单
# bind-address          = 0.0.0.0     # 面大街放：仅主从复制等明确场景，且必须让防火墙接管
```

mariadb-secure-installation 的四问（每问都答 y，安检才合格；接手老机器发现漏了，向导补跑一遍即可）：

| 向导问什么 | 干什么 | 跳过的后果 |
| --- | --- | --- |
| 设置 root 口令 | 给总账房上锁 | root 裸奔，谁登进系统谁就是 DBA |
| 移除匿名账号 | 清退没登记的访客 | 任何人不用账号就能连 |
| 禁止 root 远程登录 | 总账房只对本机开门 | 暴力破解 root 的流量直通 |
| 删除 test 库 | 拆掉样板间 | 留一个谁都能写的公测库 |

授权层级（发卡之前先想清楚给到哪一层，层级越粗风险越大）：

| 层级 | 写法 | 给谁用 |
| --- | --- | --- |
| 全局 | `ON *.*` | 管理类账号（复制账号、监控 exporter） |
| 库级 | `ON book_shop.*` | 业务应用账号（最常用，最小授权的主战场） |
| 表级 | `ON book_shop.orders` | 更细的场景，少用、慎管 |

详见第 3 章、第 5 章。

## A.3 备份恢复（第 4、13 章）

覆盖第 4、13 章。起手式只有一句：**先确认昨晚的备份真的存在**（`ls -lh 备份目录`）。本节主线是「存档 + 流水」：mysqldump 是快照（存档），binlog 是流水（录像），两者相加才有时间点恢复（PITR）。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `mariadb-dump -u root -p --single-transaction 库` | 单库一致性逻辑备份（InnoDB 不锁库，业务照跑） | `mariadb-dump -u root -p --single-transaction book_shop > /data/backup/book_shop.sql` |
| `mariadb-dump … --all-databases` | 全库备份 | `mariadb-dump --single-transaction --all-databases \| gzip > /data/backup/all-$(date +%F).sql.gz`（管道压缩 + 日期命名） |
| `mariadb-dump … 库 表` | 单表备份 | `mariadb-dump -u root -p book_shop orders > orders.sql` |
| `mariadb 库名 < dump.sql` | 恢复导入（先建空库再导） | `mariadb -u root -p book_shop < /data/backup/book_shop.sql` |
| `zcat 备份.gz \| mariadb …` | 压缩包免解压直导 | `zcat all-2026-12-15.sql.gz \| mariadb -u root -p` |
| `gzip -t 文件` | 校验压缩包完整性（存档也会坏） | `gzip -t all-2026-12-15.sql.gz`（无输出即通过） |
| `zcat 备份 \| grep 'Dump completed'` | 校验备份导完整了没 | 尾行在 = 导出走完了；不在 = 中途翻车，重备 |
| `/usr/local/bin/mysql-backup.sh` | 每日自动备份脚本骨架 | 骨架见下方（dump → gzip → 校验 → 保留 14 天 → rsync 异机） |
| `SHOW VARIABLES LIKE 'log_bin';` | binlog 开没开（OFF = 只有快照没有流水） | `SHOW VARIABLES LIKE 'log_bin';`（Debian 软件源默认 OFF） |
| `SHOW BINARY LOGS;` | 列出流水文件与大小 | `SHOW BINARY LOGS;`（`mariadb-bin.000001` 一页一账本） |
| `SHOW BINLOG STATUS;` | 记下「当前写到哪」的坐标 | `SHOW BINLOG STATUS;`（老名 SHOW MASTER STATUS；File + Position 就是誊账起点） |
| `mysqlbinlog --base64-output=decode-rows -v 文件` | 把 ROW 格式流水翻译成可读文本 | `mysqlbinlog --base64-output=decode-rows -v /var/log/mysql/mariadb-bin.000001 \| head -40` |
| PITR 两步 | 快照打底 + 流水重放 | 两步见下方 |

PITR（Point-In-Time Recovery，时间点恢复）两步——恢复到出事前一秒：

```bash
# 第 1 步：先恢复最近一次全量快照（02:30 的存档）
zcat /data/backup/all-2026-12-15.sql.gz | mariadb -u root -p
# 第 2 步：重放快照之后到出事前一秒的流水，事故那条语句掐掉（坐标为示例，按实际取）
mysqlbinlog --start-position=673 --stop-position=1520 /var/log/mysql/mariadb-bin.000001 | mariadb -u root -p
```

> start/stop 坐标从全量备份头部的 `--master-data=2` 注释便签与 mysqlbinlog 输出里找；「误删 → 恢复」的完整演练链路第 13 章逐步展开。没有流水（log_bin=OFF）就没有第 2 步——快照之后的时间全是空白。

> **警告**：备份文件就是「整库数据的明文副本」——权限一旦放宽，等于把保险柜里的东西复印一份放在走廊。脚本里 `chmod 700` 目录、`chmod 600` 文件两行不是仪式，是门锁；更完整的威胁模型见第 5 章。

> **SRE 贴士**：存档定律第二条：备份自己也会坏。`gzip -t`（包没坏）与 `grep 'Dump completed'`（导完整了）两道校验便宜得近乎白送，却能在恢复前把坏存档拦下——校验花掉的几秒，永远比恢复失败浪费的夜便宜。

备份脚本骨架（第 4 章交付物，cron 02:30 打卡）：

```bash
#!/bin/bash
set -euo pipefail                              # 任何一步出错立刻停，别错着跑完还自信满满
BACKUP_DIR="/data/backup/mysql"; KEEP_DAYS=14
ARCHIVE="${BACKUP_DIR}/all-$(date +%F).sql.gz"
mkdir -p "${BACKUP_DIR}" && chmod 700 "${BACKUP_DIR}"
mariadb-dump --single-transaction --all-databases | gzip > "${ARCHIVE}"   # ① 全量 + 压缩
gzip -t "${ARCHIVE}"                                                      # ② 校验一：包没坏
[ -s "${ARCHIVE}" ]                                                       # ③ 校验二：不是空文件
chmod 600 "${ARCHIVE}"                                                    # ④ 权限收紧
find "${BACKUP_DIR}" -name "all-*.sql.gz" -mtime +14 -delete              # ⑤ 保留 14 天
rsync -az --timeout=30 "${BACKUP_DIR}/" "backup@192.0.2.50:/data/backup/mysql/"   # ⑥ 异机（IP 为示例）
```

备份范围三兄弟（按需选，别什么都上全量）：

| 范围 | 命令尾巴 | 什么时候用 |
| --- | --- | --- |
| 单表 | `库名 表名` | 只动一张表的小修小补 |
| 单库 | `库名` | 单业务回滚、迁移演练 |
| 全库 | `--all-databases` | 整机兜底，每日定时备份的主力 |

判断一套备份体系够不够格，看三样（第 4 章的原话）：**有没有自动备份（快照）、有没有 binlog（流水）、有没有恢复演练（读档）**——三者齐了才叫「有备份」，缺任何一样，出事时都会在某个环节卡住。

详见第 4 章、第 13 章。

## A.4 慢查询与索引（第 6 章）

覆盖第 6 章。起手式是那条完整链路：**慢日志抓嫌疑 → EXPLAIN 看病 → 索引开方 → 复查对比**。EXPLAIN 是只读的，生产库随便跑；给自己立的规矩：任何要上线的 SQL，先 EXPLAIN 一眼。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `SET GLOBAL slow_query_log = ON;` | 翻开「超时找货登记本」 | `SET GLOBAL slow_query_log = ON;` |
| `SET GLOBAL long_query_time = 1;` | 定登记门槛：超过 1 秒才记 | `SET GLOBAL long_query_time = 1;`（别一时兴起设 0，日志比业务先撑爆盘） |
| `SHOW VARIABLES LIKE 'slow_query%';` | 验开关与登记本位置 | `SHOW VARIABLES LIKE 'slow_query%';`（文件默认躺在数据目录） |
| `tail -n 20 主机名-slow.log` | 翻登记本找嫌疑单 | `tail -n 20 /var/lib/mysql/book-slow.log`（普通文本，grep 随便搜） |
| 慢日志三要素 | Query_time / Rows_sent / Rows_examined | `Rows_examined / Rows_sent` 比值离谱大 = 翻了整座山只交出几件货 |
| `EXPLAIN SELECT …\G` | 看穿执行计划，不执行、随便跑 | `EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234'\G`（\G 竖排好读） |
| type 列速读 | 查找方式好坏的阶梯 | 口诀「看到 ALL 先脸红」：ALL → index → range → ref → const |
| rows 列速读 | 估算要翻多少行（不是精确值） | 横向比：改写前后各跑一次 EXPLAIN，rows 从一百万掉到个位数 = 优化坐实 |
| Extra 列两个红色警报 | `Using filesort` / `Using temporary` | 出现别慌，可怕程度跟 rows 挂钩——先治 rows |
| `SHOW INDEX FROM 表;` | 看表上已有哪些目录 | `SHOW INDEX FROM orders;` |
| `CREATE INDEX idx_含义 ON 表 (列);` | 给字典装目录 | `CREATE INDEX idx_customer_phone ON orders (customer_phone);`（命名习惯 idx_含义_列名） |
| 联合索引 | 最左前缀原则 | `CREATE INDEX idx_phone_created ON orders (customer_phone, created_at);`（先按手机号查、再按时间排的场景） |
| `ANALYZE TABLE 表;` | 让优化器重新数一遍统计信息 | `ANALYZE TABLE orders;`（rows 估算离谱、优化器选错索引时先跑它） |
| `SHOW PROCESSLIST;` | 此刻谁在跑、跑了多久 | `SHOW FULL PROCESSLIST;`（Time 长的行就是嫌疑人） |

一条龙五连（从「用户说慢」到「复查通过」）：

```sql
SET GLOBAL slow_query_log = ON;               -- ① 开登记本
SET GLOBAL long_query_time = 1;               -- ② 定门槛
-- tail 慢日志抓到嫌疑 SQL
EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234'\G   -- ③ 看病：type=ALL？
CREATE INDEX idx_customer_phone ON orders (customer_phone);         -- ④ 开方
EXPLAIN SELECT * FROM orders WHERE customer_phone='13800001234'\G   -- ⑤ 复查：rows 掉下来才算治好
```

type 阶梯速查（从差到好；口诀「看到 ALL 先脸红」，但小表全扫不丢人——先看 rows 是几百还是几百万）：

| type | 含义 | 判词 |
| --- | --- | --- |
| ALL | 全表扫描（没索引或索引失效） | 高频大表上直接判负 |
| index | 扫整棵索引树 | 比 ALL 强一点，别高兴太早 |
| range | 索引区间扫 | 及格（范围查询的常态） |
| ref | 按索引精确找一类 | 良好 |
| const | 主键/唯一键单行 | 优秀 |

EXPLAIN 三十秒速判三步：**一看 type**（ALL 判负、记下 SQL 坐标）、**二看 rows**（乘上单行成本感受量级）、**三看 Extra**（filesort、temporary 挂没挂）。三步全绿，这条 SQL 才配上线。

详见第 6 章。

## A.5 主从复制（第 7 章）

覆盖第 7 章。起手式是一条 `SHOW REPLICA STATUS\G`——几十列里日常只盯四个关键项，口诀「**两个 Yes、一个 0、一个 0**」。本卷统一 MariaDB 现行写法，照抄网上资料报 unknown 时，拿第 7 章 7.3.5 节对照表翻译。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `SHOW VARIABLES LIKE 'server_id';` | 验身份号，主从必须不同 | 两台各跑一次（撞号是复制头号坑，IO 线程一连就被请出去） |
| `CREATE USER 'repl'@'从库IP' …` | 开复制专用账号 | `CREATE USER 'repl'@'203.0.113.20' IDENTIFIED BY '一串强口令';`（host 限定到从库 IP） |
| `GRANT REPLICATION SLAVE ON *.* TO …` | 只发「收小票」这一张卡 | `GRANT REPLICATION SLAVE ON *.* TO 'repl'@'203.0.113.20';` |
| `SHOW GRANTS FOR 'repl'@'…';` | 核对卡片发对没 | `SHOW GRANTS FOR 'repl'@'203.0.113.20';` |
| `SHOW BINLOG STATUS;` | 主库：流水写到哪了（誊账起点） | `SHOW BINLOG STATUS;`（File + Position 两列抄下来） |
| `mariadb-dump --master-data=2` | 全量快照里夹一张坐标便签 | `mariadb-dump --all-databases --single-transaction --master-data=2 > snap.sql`（=2 注释形式，安全） |
| `CHANGE MASTER TO …;` | 从库接线：记下取件地址与起点 | 模板见下方（六行参数，此时还没开跑） |
| `START REPLICA;` | 一按，三根线程同时上岗 | `START REPLICA;`（老名 START SLAVE 在 MariaDB 仍是别名） |
| `STOP REPLICA;` | 停复制（重放报错、排障时先停再动） | `STOP REPLICA;` |
| `SHOW REPLICA STATUS\G` | 复制体检报告 | `SHOW REPLICA STATUS\G`（语句改了名，输出列名仍是 Slave_/Master_ 前缀） |
| 四个关键项 | 日常巡检只盯这四个 | `Slave_IO_Running: Yes`、`Slave_SQL_Running: Yes`、`Seconds_Behind_Master: 0`、`Last_Errno: 0` |
| 三种「不健康」认脸 | 报错原文直接说病因 | IO_Running=No + Access denied（账号）；+ connecting to master（网络/bind）；SQL_Running=No（数据不一致） |
| `CHANGE REPLICATION SOURCE TO …（SOURCE_HOST=…）` | MySQL 8.0.22+ 的接线写法 | MariaDB **不认**——报 unknown 时回 7.3.5 对照表翻译成 CHANGE MASTER TO（MASTER_HOST） |
| 端到端验证 | 主库写一笔，从库读得到 | 主库 `CREATE DATABASE repl_test;` → 从库 `SHOW DATABASES LIKE 'repl_test';` |

从库接线模板（六行参数：前四行「去哪取件、用什么身份」，后两行「誊账起点」）：

```sql
CHANGE MASTER TO
  MASTER_HOST     = '203.0.113.10',
  MASTER_PORT     = 3306,
  MASTER_USER     = 'repl',
  MASTER_PASSWORD = '一串强口令',
  MASTER_LOG_FILE = 'mariadb-bin.000001',
  MASTER_LOG_POS  = 673;
START REPLICA;
```

> LOG_FILE/LOG_POS 取自全量快照头部 `--master-data=2` 的便签注释（主库地址与坐标均为示例，按实际改）。MySQL 8 教程里的 `CHANGE REPLICATION SOURCE TO`（SOURCE_HOST / SOURCE_LOG_FILE）是同一件事的另一套名字，MariaDB 上写它当场翻车。

三套写法对照（网上教程互相打架时的翻译表，节选自第 7 章 7.3.5）：

| 老教程（MySQL 5.x） | MariaDB 现行（本卷用） | MySQL 8.0.22+ |
| --- | --- | --- |
| `START SLAVE` / `STOP SLAVE` | `START REPLICA` / `STOP REPLICA` | 同 MariaDB（旧名仍是别名） |
| `SHOW SLAVE STATUS\G` | `SHOW REPLICA STATUS\G`（**列名**仍是 Slave_/Master_ 前缀） | 同 MariaDB |
| `CHANGE MASTER TO` | `CHANGE MASTER TO`（没改名） | `CHANGE REPLICATION SOURCE TO` |
| `mysqldump --master-data=2` | `mariadb-dump --master-data=2`（选项没改名） | `mysqldump --source-data=2` |
| `SHOW MASTER STATUS` | `SHOW BINLOG STATUS`（旧名兼容可用） | `SHOW BINARY LOG STATUS` |
| `GRANT REPLICATION SLAVE` | 照用（三家都没改） | 照用 |

四个关键项全表（健康值写死，别凭感觉）：

| 关键项（MariaDB 列名） | MySQL 8 的叫法 | 健康值 |
| --- | --- | --- |
| `Slave_IO_Running` | Replica_IO_Running | Yes |
| `Slave_SQL_Running` | Replica_SQL_Running | Yes |
| `Seconds_Behind_Master` | Seconds_Behind_Source | 0（或个位数） |
| `Last_Errno` | Last_Errno | 0 |

详见第 7 章。

## A.6 监控（第 8 章）

覆盖第 8 章。数据库监控四件事：**活着吗、连得上吗、撑得住吗、复制跟得上吗**，外加兜底的备份新鲜度。所有指标的读法都一样：绝对值意义不大，**水位和增速**才有意义。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `mysqladmin ping` | 数据库把脉：活着吗 | `mysqladmin ping; echo "exit=$?"`（文字给人看，退出码 0/1 给脚本看） |
| `SHOW GLOBAL STATUS WHERE …` | 体检表精确点名，别全读 | 见下方采集块（Threads_connected、Max_used_connections、Slow_queries、Questions、Uptime） |
| `Threads_connected` | 当前连接数 | 除以 max_connections = 连接数水位（先行指标，见下） |
| `SHOW VARIABLES LIKE 'max_connections';` | 查连接上限 | `SHOW VARIABLES LIKE 'max_connections';`（水位 = 当前 ÷ 上限 × 100%） |
| `Max_used_connections` | 启动以来连接峰值（重启清零） | 峰值逼近上限 = 调上限或管连接池；历史峰值靠监控日志留痕，库自己记不住 |
| `Slow_queries` | 累计慢查询数 | 看增速不看绝对值：区间两次采样相减 |
| `Questions` + `Uptime` | 算 QPS 的分子分母 | QPS = Questions ÷ Uptime（区间采样看毛刺） |
| Seconds_Behind 采集行 | 主从延迟一行取值 | 见下方采集块（NULL = 复制线程没跑，必须当故障算） |
| `df -h / /data` | 磁盘水位（库盘写满会拒绝写入） | `df -h / /data`（根分区与数据盘都看；90% 该动手，95% 该动手快） |
| `systemctl is-active mariadb` | 服务级探活（配合 ping 双保险） | `systemctl is-active mariadb \|\| echo down` |

核心指标采集块（脚本里就这么拿）：

```bash
mariadb -u root -e "SHOW GLOBAL STATUS WHERE Variable_name IN ('Threads_connected','Max_used_connections','Slow_queries','Questions','Uptime');"
# 主从延迟（字段名按版本替换：MariaDB 与 MySQL 8.0.22 前是 Seconds_Behind_Master，MySQL 8.0.22+ 是 Seconds_Behind_Source）
mariadb -e "SHOW SLAVE STATUS\G" | grep -i "Seconds_Behind" | awk '{print $2}'
```

连接数水位对照线（第 8 章阈值）：`< 60%` 绿灯正常；`60%~80%` 黄灯，盯增速、查谁在涨；`≥ 80%` 橙灯告警动手查。水位到 100% 时「活着吗」仍答活着、「连得上吗」已答连不上——所以它是先行指标。

> **SRE 贴士**：采集先想清楚「输出给谁看」——`mysqladmin ping` 的文字给人看、`$?` 给脚本看；指标要落进日志才有趋势，有趋势才谈得上「突然变慢」的「突然」二字。不落盘的监控，等于每次都是第一次看（第 8 章）。

数据库监控四件事（告警脚本就按这张表写，缺一项就留了一块盲区）：

| 问什么 | 指标 / 命令 | 告警条件（示例阈值） |
| --- | --- | --- |
| 活着吗 | `mysqladmin ping` | 非 0 连续 2 次（防抖） |
| 撑得住吗（连接） | Threads_connected ÷ max_connections | ≥ 80% |
| 撑得住吗（磁盘） | `df -h` 数据目录所在分区 | ≥ 90% |
| 复制跟得上吗 | Seconds_Behind_Master | > 60 秒，或为 NULL（当故障算） |
| 兜底：备份新鲜度 | 备份文件 mtime | 超过 24 小时没更新 |

详见第 8 章。

## A.7 Redis（第 9–11 章）

覆盖第 9、10、11 章。起手式是 `redis-cli ping`（PONG = 活着），监控思路与第 8 章同款：连接水位、内存水位、持久化健康。Redis 单线程——一条慢命令全店打烊，所以「分批、限量」贯穿本节所有命令。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `redis-cli ping` | 握手语：`PONG` = 活着且连得上 | `redis-cli ping`（脚本探活主力） |
| `redis-cli` | 进交互模式，批量试命令 | `redis-cli`（提示符 `127.0.0.1:6379>`，exit 退出；之后命令不用再带前缀） |
| `SET / GET` | 字符串：存取一个值 | `redis-cli SET book:pv 0`；`redis-cli INCR book:pv`（INCR 原子计数，PV 统计标配） |
| `LPUSH / LRANGE` | 列表：队头插入、取前 N 条 | `redis-cli LPUSH book:guestbook "留言"`；`redis-cli LRANGE book:guestbook 0 9`（「最新 N 条」标准姿势） |
| `HSET / HGETALL` | 哈希：对象按字段存取 | `redis-cli HSET book:profile:1001 name 小张`；`redis-cli HGETALL book:profile:1001` |
| `SADD / SISMEMBER` | 集合：去重与成员判断 | `redis-cli SADD book:article:9:likers user:1001`；`redis-cli SISMEMBER book:article:9:likers user:1001` |
| `ZADD / ZREVRANGE` | 有序集合：排行榜 | `redis-cli ZADD book:score:board 98 user:1001`；`redis-cli ZREVRANGE book:score:board 0 2 WITHSCORES` |
| `EXPIRE 键 秒` | 给键贴保质期 | `redis-cli EXPIRE book:token:abc123 3600`（缓存必须有保质期，否则在批发过期食品） |
| `TTL 键` | 查还剩多少秒 | `redis-cli TTL book:token:abc123`（-1 永不过期要警惕、-2 键不存在） |
| `SCAN 0` | 分批游走键空间（KEYS * 的安全替代） | `redis-cli SCAN 0 MATCH book:* COUNT 100`（KEYS * 在百万键下把单线程卡死数秒） |
| `CONFIG GET maxmemory` | 查内存上限 | `redis-cli CONFIG GET maxmemory`（0 = 没上限，能一路吃到系统 OOM） |
| `INFO memory` | 体检表·内存页 | `redis-cli INFO memory \| head -20`（used_memory_human 体重、maxmemory 上限、碎片率约 1.0 最理想） |
| `INFO clients` | 体检表·连接页 | `redis-cli INFO clients`（connected_clients ÷ maxclients = 连接水位，与第 8 章同款思路） |
| `INFO replication` | 体检表·复制页 | `redis-cli INFO replication`（role 是 master 还是 slave、挂了几台） |
| `INFO stats` | 体检表·统计页 | `redis-cli INFO stats`（keyspace_hits / misses 算命中率，雪崩时第一个掉） |
| `INFO persistence` | 体检表·持久化页 | `redis-cli INFO persistence`（rdb_last_bgsave_status:ok 才算健康，err 就是落盘失败） |
| `save 900 1` / `appendonly no` | RDB / AOF 开关配置行 | 配置行见下方 ini 块（改完 `systemctl restart redis-server`） |
| `bind 127.0.0.1` + `requirepass …` | 两道安全门 | 同下（全网扫描器 7×24 在找 6379 裸奔实例，bind + 密码是上线最低配门槛） |

Redis 底线配置行（`/etc/redis/redis.conf`）：

```ini
bind 127.0.0.1              # 只听本机；改宽前先答「有没有别的机器要连」
requirepass 一串长随机密码    # 口令门：裸奔 6379 是被黑第一大原因（挖矿、勒索）
save 900 1                  # RDB：900 秒内至少 1 次写就拍一次快照
appendonly no               # AOF 默认关；改 yes 后每笔写都记流水账（第 11 章细讲取舍）
```

Cache-Aside 三步（读多写少场景的标准拳法，第 9 章）：先查缓存（GET）→ 没有就查库并回填（SET + EXPIRE）→ 写数据时先更库再删缓存。保质期一个都不能少。

五类型选型（先想清楚存什么，再挑格子）：

| 场景 | 选哪个 | 代表命令 |
| --- | --- | --- |
| 单值、计数器 | String | SET / GET / INCR |
| 最新 N 条、最简队列 | List | LPUSH / LRANGE / BRPOP |
| 对象（多字段一起存取） | Hash | HSET / HGETALL |
| 去重、共同好友 | Set | SADD / SISMEMBER / SINTER |
| 排行榜、按分数取区间 | ZSet | ZADD / ZREVRANGE |
| 消息队列、要可靠分摊 | Stream（第 12 章） | XADD / XREADGROUP |

详见第 9 章、第 10 章、第 11 章。

## A.8 消息队列（第 12 章）

覆盖第 12 章。消息队列是「传菜口」：点单的人（生产者）把单子塞进去，后厨（消费者）按自己的节奏取。起手式两问：队列里积压多少（LLEN）、消费者活着吗（BRPOP 有人应答）。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `LPUSH 队列 值` | 生产者：从队头塞一条消息 | `redis-cli LPUSH book:queue:email "mail-001"` |
| `BRPOP 队列 5` | 消费者：从队尾取一条，没货就等 5 秒 | `redis-cli BRPOP book:queue:email 5`（阻塞取，最简消息队列；多消费者天然分摊） |
| `RPOP 队列` | 非阻塞取一条（取不到立即回 NULL） | `redis-cli RPOP book:queue:email`（脚本里配合判空轮询） |
| `LLEN 队列` | 看积压：队列里还有几条没消化 | `redis-cli LLEN book:queue:email`（持续增长 = 消费不动，监控告警点） |
| `XADD 流 * 字段 值` | Stream 生产：追加一条消息（\* 由 Redis 自动发 ID） | `redis-cli XADD book:stream:orders '*' order_id 1001 status paid` |
| `XREAD` | Stream 消费：从头或从上次位置接着读 | `redis-cli XREAD COUNT 10 STREAMS book:stream:orders 0`（0 = 从头；换成上次 ID = 增量读） |
| `XGROUP CREATE 流 组 ID` | 消费组：一组消费者分摊同一条消息 | `redis-cli XGROUP CREATE book:stream:orders grp1 0`（比 List 队列多了「已读登记」） |
| `XREADGROUP GROUP 组 消费者` | 按组消费，各领各的 | `redis-cli XREADGROUP GROUP grp1 c1 COUNT 10 STREAMS book:stream:orders '>'`（\> 表示只领没分过的） |

一个完整队列流（先跑通再上量）：

```bash
redis-cli LPUSH book:queue:email "mail-001"          # ① 生产：塞一条
redis-cli LLEN book:queue:email                      # ② 看积压：1
redis-cli BRPOP book:queue:email 5                   # ③ 消费：取到 mail-001
redis-cli LLEN book:queue:email                      # ④ 复核：0（积压清零）
```

List 队列与 Stream 对照（第 12 章的选型题：先把活干完，再谈可靠）：

| 维度 | List（LPUSH / BRPOP） | Stream（XADD / XREADGROUP） |
| --- | --- | --- |
| 上手难度 | 两三条命令就能跑通 | 概念多一组（组、消费者、ID） |
| 消息确认与补领 | 没有，取走即没了 | 有已读登记，可补领 |
| 适合 | 削峰、允许偶丢的异步活 | 「至少一次」的业务事件 |

详见第 12 章。

## A.9 压测（第 15 章）

覆盖第 15 章。压测三问：**扛多少（吞吐）、多快（耗时）、什么时候垮（拐点）**。压测时永远开两个终端：一个发压，一个盯资源——不看资源光看数字，垮了都不知道是谁垮的。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `ab -n 200 -c 20 URL` | 发 200 个请求、并发 20，入门强度 | `ab -n 200 -c 20 http://127.0.0.1:8081/`（本机演示站；-n 总数 -c 并发） |
| `ab -n 1000 -c 50 URL` | 加大强度找拐点 | `ab -n 1000 -c 50 http://127.0.0.1:8081/health`（逐级加并发，看吞吐哪一档不涨了） |
| `Requests per second` | ab 报告第一眼：吞吐 | 数值掉崖 = 后端顶不住了，结合资源表找瓶颈 |
| `Time per request` | 平均耗时 | ab 输出有两行同名前缀，分「整批并发」与「单请求」两口径，别读错 |
| `Failed requests` | 失败请求数 | 非 0 先看是不是被限流/连不上，别急着下「扛不住」的结论 |
| `curl -w 计时模板` | 单请求分段计时（探测脚本友好） | 模板见下方 |
| `top` | 压测同时盯 CPU / 内存 | 另一个终端常驻，看谁先 100% |
| `df -h / /data` | 盯磁盘（日志疯长会干扰结论） | `df -h / /data`（慢日志没关门槛时，压测能把盘写满） |
| `systemctl is-active mariadb` | 压测后复核服务活着 | `systemctl is-active mariadb`（垮了就是压测最大的发现） |

curl 计时模板（单引号包住，防止 shell 吃掉 `%{}` 与 `\n`）：

```bash
curl -s -o /dev/null -w 'dns=%{time_namelookup}s  tcp=%{time_connect}s  ttfb=%{time_starttransfer}s  total=%{time_total}s  code=%{http_code}\n' \
  http://127.0.0.1:8081/
```

> 五个指标把一次请求拆成四段：dns 查名字、tcp 握手、ttfb 等首字节、total 全程；哪段大就治哪段。参数详解见卷 2 附录 A 的 A.1。

压测观察三连（发压终端之外的三只眼）：

```bash
top                            # ① CPU/内存：谁在涨
df -h / /data                  # ② 磁盘：日志有没有疯长
tail -f /var/log/nginx/access.log   # ③ 请求真的进来了吗、状态码什么分布
```

ab 报告先看三行（其余指标留到第 15 章细读）：

| 报告行 | 含义 | 警惕点 |
| --- | --- | --- |
| `Requests per second` | 每秒吞吐 | 不再上涨 = 撞到瓶颈（CPU、连接数或慢 SQL） |
| `Time per request` | 平均耗时 | 输出里有两行同名前缀，看「单请求」口径那行 |
| `Failed requests` | 失败数 | 非 0 先查限流与连接拒绝，别急着下「扛不住」的结论 |

详见第 15 章。

> **SRE 贴士**：速查表是别人的，笔记才是自己的。每条命令真用过一次，就在旁边画一道——画满五道的，才配进你自己的「附录 A」。附录 B《数据库事故 30 坑》等着这些命令上场。

> 三卷附录的分工最后说一遍：卷1 附录 A 管单机（文件、进程、磁盘、systemd、备份），卷2 附录 A 管「机器与机器之间」（探测、DNS、TLS、SSH、反代、批量、监控），本附录管「数据与中间件」（SQL、MariaDB、备份恢复、复制、Redis、队列、压测）。排障时先在本附录找「数据链路上的命令」，再回前两卷附录找「机器与网络层的命令」，三层拼起来才是完整现场。
