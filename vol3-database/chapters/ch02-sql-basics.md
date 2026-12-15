---
title: "第 2 章 SQL 入门：跟数据库对话的语言"
sidebarTitle: "第 2 章 SQL 入门"
---

# 第 2 章 SQL 入门：跟数据库对话的语言

> 第 1 章我们建立了「库—表—行—列」的心智模型：数据库是一摞格式严格的账本。本章来学跟账本打交道的语言——**SQL（Structured Query Language，结构化查询语言）**：建账、记账、对账、改账、销账，一次练熟。为了让语法练习零门槛，本章用**不需要任何守护进程的 SQLite** 当练习本，一条命令装好即用；第 3 章把 MariaDB 装好后，同样的 SQL 原样就能跑。

> **本章目标**
> - 能把 SQL 四大门类（DDL/DML/DQL/DCL）和点单用语一一对应，说出每类动的是什么。
> - 会用 SQLite 完成建表、类型选型、增删改查、聚合与 JOIN 的完整闭环。
> - 能逐条说出 UPDATE/DELETE 忘写 WHERE 会发生什么，并养成「安全三习惯」。
> - 知道同样的 SQL 搬进 MariaDB 时，哪些原样能跑、哪些写法要换。

---

## 2.1 零守护进程练语法：SQLite 上手

**这一节解决什么问题：MariaDB 要到下一章才安装，本章拿什么练 SQL？**

答案是 **SQLite**（轻量级 SQL 数据库）——世界上装机量最大的 SQL 数据库，特点是：不驻留后台、不开端口、不设账号，整个数据库就是一个文件。用第 1 章的类比说：MariaDB 是**正式餐厅**——有店面（守护进程）、有传菜口（3306 端口）、有员工和门禁（账号与权限）；SQLite 则是**路边摊的单据本**——一个本子、一支笔，掀开就写，不用雇后厨、不用开传菜口。本章先在路边摊把「怎么写单」练熟，第 3 章进正式餐厅就不慌。

安装只需一条命令（装软件的方法见卷 1 第 10 章）：

```bash
apt install sqlite3
```

示例输出（你的环境会略有不同）：

```text
正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
下列【新】软件包将被安装：
  sqlite3
升级了 0 个软件包，新安装了 1 个软件包，要卸载 0 个软件包，有 0 个软件包未被升级。
需要下载 631 kB 的归档。
解压缩后会消耗 1,890 kB 的额外空间。
正在选中未选择的软件包 sqlite3。
正在解压 sqlite3 (3.46.1-1) ...
正在设置 sqlite3 (3.46.1-1) ...
正在处理用于 man-db (2.13.0-1) 的触发器 ...
```

<!-- TODO-VERIFY: apt install sqlite3 -->

输出怎么读：只有一个小包（几百 KB 量级），且**没有任何「将会启动服务」的提示**——apt 不会拉起任何守护进程，因为 SQLite 根本没有守护进程可拉。这就是「零守护进程」的含义：`ps aux | grep sqlite` 永远查不到常驻进程，它是被用到时才由调用方加载的一个程序。

装好就可以开本子了。`sqlite3` 后面跟一个文件名，就是「翻开（或新建）一本单据」：

```bash
sqlite3 demo.db
```

示例输出（你的环境会略有不同）：

```text
SQLite version 3.46.1 2024-08-13 09:16:16
Enter ".help" for usage hints.
sqlite>
```

<!-- TODO-VERIFY: sqlite3 demo.db -->

提示符变成 `sqlite>`，说明你已经站在单据本前。两个细节：其一，`demo.db` 原本不存在也没关系，sqlite3 会**新建**它——不过为了省事，内容会先攒在内存里，第一次真正写数据时才落盘成文件；其二，退出用点命令 `.quit`（或 Ctrl+D）。

在写第一条 SQL 之前，先把 sqlite3 的显示调成表格样式：`.mode column` 打开列对齐模式、`.headers on` 打开表头显示——本章所有查询输出都基于这两条设置；`.tables` 可以随时列出库里的表，现在是空的（什么都没打出来）。

注意一个容易迷糊的点：**点命令不是 SQL**。`.tables`、`.headers` 这些以点开头的词，是 sqlite3 这个客户端自己的工具话，只在 sqlite3 里有效；SQL（`SELECT`、`CREATE TABLE`……）才是数据库都听得懂的正式语言。类比点单：点命令是前台小姑娘自己的口头禅，SQL 是写在菜单上的正式用语——换一家店（MariaDB），口头禅就不好使了，正式用语走遍天下。

> **SRE 贴士**：别小看路边摊。大量软件在本地存数据用的都是 SQLite——监控工具的历史数据、Ansible 的部分缓存、手机 App 的本地库，都是一个 `.db` 文件。SRE 排障时遇到陌生 `.db` 文件，`sqlite3 文件名` 进去 `.tables` 看一眼、`.schema 表名` 看结构，是快速摸清「这工具在记什么账」的捷径。本章练的每条 SQL，届时都能直接用上。

<br />

## 2.2 SQL 的四大门类与书写惯例

**这一节解决什么问题：SQL 语句那么多，先分清谁管结构、谁管数据、谁管权限，才不会一上来就乱。**

### 2.2.1 点单用语分四类

按「动的是什么」，SQL 分四大门类。用点单类比记：

| 门类 | 全称 | 管什么 | 代表语句 | 点单类比 |
| --- | --- | --- | --- | --- |
| DDL | Data Definition Language，数据定义语言 | 表的结构本身 | CREATE / ALTER / DROP | 画菜单、改菜单、换菜单 |
| DML | Data Manipulation Language，数据操作语言 | 表里的数据 | INSERT / UPDATE / DELETE | 写单、改单、退单 |
| DQL | Data Query Language，数据查询语言 | 读数据 | SELECT | 对账、查单 |
| DCL | Data Control Language，数据控制语言 | 账号与权限 | GRANT / REVOKE | 发门禁卡、收门禁卡 |

SRE 最该记住的一条分界线：**DDL 动结构，DML 动数据**。数据错了，改回来就是（DML，可逆性较好）；结构错了，往往要重建表（DDL，动静大）。所以生产上的规矩是：DML 走审批快、DDL 走审批慢——本章重点练 DML 和 DQL，DDL 只练建表这一条；DCL 在第 3 章 GRANT 时正式登场。

### 2.2.2 分号、注释与大小写

三条书写惯例，先立好规矩再写代码：

**第一，每条 SQL 以分号结尾。** 交互式客户端里，分号就是「这句说完了，执行吧」。忘了分号，客户端不会报错，而是把提示符变成续行状态等你写完——SQLite 的续行提示符是 `...>`（你敲 `SELECT 1+1` 回车，提示符变成 `   ...>`，补上分号才给出答案 `2`）。MariaDB 的续行提示符长得很像（`->`），第 3 章你会见到。敲 SQL 没反应时，先看看上一行末尾有没有分号。

**第二，注释两种写法。** `--` 到行尾是行注释，`/* ... */` 是块注释，两者都只给人看、数据库不执行。注意：MySQL/MariaDB 方言还认 `#` 开头的行注释，但 **SQLite 不认**——写跨数据库的脚本，只用 `--`，别用 `#`。

**第三，关键字大写是惯例，不是语法。** SQL 关键字不区分大小写，`select 1;` 和 `SELECT 1;` 完全等价。行业惯例是**关键字大写、表名小写、列名小写**——大写的 `SELECT ... FROM ... WHERE` 像路标，一眼扫出句子骨架，剩下的都是细节。本书所有 SQL 遵守这条惯例。

> **SRE 贴士**：把 2.2.1 的表背下来不亏——生产变更里「这条 SQL 是 DDL 还是 DML」直接决定审批流程和风险等级；面试里「说说 SQL 分几类」也是高频题。答法一句话：**DDL 画菜单、DML 写单子、DQL 查账、DCL 发卡**，再各举一句代表语句，条理就全出来了。

<br />

## 2.3 建表：CREATE TABLE 与类型选型

**这一节解决什么问题：账本得先画好格子才能记账——表怎么建、每列用什么类型、怎么选？**

### 2.3.1 两张表的点单世界观

本章的贯穿场景是一家奶茶店，贯穿类比提前说清：**菜单 = 表的定义，一张小票 = 一行，小票上的每个格子 = 一列**。建两张表：

- **members（会员表）**：谁在店里存了卡——编号、姓名、手机号、入会时间；
- **orders（点单表）**：每行是一张小票——编号、会员编号、品名、单价、杯数、时间。

小票通过 member_id 记下「这单是哪位会员的」，它指向 members 表的 id——这就是**外键（Foreign Key）**——表里指向另一张表主键的一列，用「对号」把两张表连起来。散客没有卡，member_id 就空着，这个「空着」是 SQL 里一个特殊值：**NULL**——「这一栏没填」，它不是 0，也不是空字符串，就是「无」。两表的关系画出来：

```mermaid
flowchart LR
    M["members 会员表<br/>id / name / phone"] -->|"orders.member_id 指向 members.id"| O["orders 点单表<br/>每行是一张小票"]
    O -->|"金额、杯数、时间<br/>聚合出报表"| R["营业报表<br/>GROUP BY 统计"]
```

### 2.3.2 CREATE TABLE 实操

建表的语法是「表名 + 括号里逐列声明：列名 类型 [约束]」。两行建两张表：

```sql
CREATE TABLE members (
    id        INTEGER PRIMARY KEY,
    name      VARCHAR(30) NOT NULL,
    phone     VARCHAR(20),
    joined_at DATETIME
);

CREATE TABLE orders (
    id         INTEGER PRIMARY KEY,
    member_id  INTEGER,
    item       VARCHAR(30) NOT NULL,
    price      DECIMAL(8,2) NOT NULL,
    qty        INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL
);
```

逐个部件解读：`id INTEGER PRIMARY KEY`——主键（Primary Key），每行的唯一编号，像小票号码，全表不重复；在 SQLite 里它还是**自动发号器**，INSERT 时不指定 id，数据库自动发下一个号（类似排队叫号机）。`NOT NULL` 约束——这列必须填，空着拒绝收单。`DEFAULT 1`——不填时按默认值 1 处理（买一杯不特别说明就按一杯算）。

建完验证：

```sql
.tables
.schema orders
```

示例输出（你的环境会略有不同）：

```text
sqlite> .tables
members  orders
sqlite> .schema orders
CREATE TABLE orders (
    id         INTEGER PRIMARY KEY,
    member_id  INTEGER,
    item       VARCHAR(30) NOT NULL,
    price      DECIMAL(8,2) NOT NULL,
    qty        INT NOT NULL DEFAULT 1,
    created_at DATETIME NOT NULL
);
```

<!-- TODO-VERIFY: .tables 与 .schema orders -->

`.tables` 列出所有表，`.schema` 把建表语句原样回显——「菜单画好了没」一眼可查。

### 2.3.3 六种常用类型逐个讲与选型建议

SRE 日常打交道最频繁的就是这六种，逐个过：

| 类型 | 装什么 | 量级/范围 | 点单场景 | 选型一句话 |
| --- | --- | --- | --- | --- |
| INT | 整数 | 约 ±21 亿 | 杯数 qty | 日常计数，INT 够用 |
| BIGINT | 大整数 | 约 ±922 亿亿 | 订单总量、秒级时间戳 | 「怕不够就 BIGINT」，存储代价很小 |
| VARCHAR(n) | 变长字符串，最长 n 字符 | n 按需定 | 菜名 item、姓名 name | n 给「常见情况」留余量，别一律 255 |
| TEXT | 长文本 | 几十 KB 起 | 备注、帖子、JSON 内容 | 短字段用 VARCHAR，长篇才用 TEXT |
| DATETIME | 日期时间 | '2026-12-15 20:05:00' | 下单时间 created_at | 凡是「几点发生的」一律它，别拿字符串凑合 |
| DECIMAL(总位,小数位) | 定点小数 | 精确到分 | 单价 price | **金额必须 DECIMAL**，原因见下 |

特别强调 DECIMAL：它按「十进制精确计算」，12.10 就是 12.10。对比 FLOAT/DOUBLE 这类**浮点数（近似值）**——算 0.1 + 0.2 会得到 0.30000000000000004，对账时对不上。金额要么 DECIMAL，要么按「分」存整数，唯独别用浮点存钱。

选型三句口诀：**数数用 INT（怕大换 BIGINT）、字短用 VARCHAR（字长换 TEXT）、时间 DATETIME、金额 DECIMAL**。

还有一个本章要提前打好的预防针：SQLite 对类型很宽容——你写 VARCHAR 它当「建议」处理，内部按自己的规则归类。MariaDB 则是严格的，写什么类型就是什么类型。所以本章建表**按 MariaDB 的标准写法写**，两边通吃；只在主键上有一处写法差异（SQLite 用 `INTEGER PRIMARY KEY`，MariaDB 用 `INT AUTO_INCREMENT PRIMARY KEY`，2.10 节有对照表）。

> **SRE 贴士**：接手别人的表时，先 `.schema 表名`（SQLite）或 `SHOW CREATE TABLE 表名`（MariaDB）看结构再动数据——「这列到底装的是什么、有没有 NOT NULL、默认值是什么」，决定你的 INSERT 怎么写才不会报错。类型选型拿不准时，往「更精确、更宽」的方向选（DECIMAL 而非 FLOAT、BIGINT 而非 INT），磁盘不缺这点，返工才缺。

<br />

## 2.4 增：INSERT，开出第一单

**这一节解决什么问题：表建好了，第一行数据怎么写进去？**

INSERT 的语法是「往哪张表、哪些列、各填什么值」。先给会员表进三位客人，再开出第一单：

```sql
INSERT INTO members (name, phone, joined_at) VALUES
    ('阿珍', '13800005678', '2026-11-01'),
    ('老张', '13900002233', '2026-11-20'),
    ('小美', '13700009999', '2026-12-10');

INSERT INTO orders (member_id, item, price, qty, created_at)
VALUES (1, '珍珠奶茶', 12.50, 1, '2026-12-15 20:05:00');
```

语法要点：列清单和 VALUES 清单一一对应（列可以只写一部分——没写的列由默认值或 NULL 顶上）；字符串值要用**单引号**包起来（双引号在 SQL 里有别的含义，别用）；第二条 INSERT 没写 id，自动发号器会发 1。写入后马上 `SELECT * FROM orders;` 验证——**「不报错就是成功」在 SQL 里不算数，眼见为实**（输出会看到 id=1、member_id=1、珍珠奶茶一行，`.headers on` 让第一行是列名）。

一次进多行数据，一条 INSERT 搞定——VALUES 后面逗号分隔多组括号即可（生产上批量导数据，这比一行一条 INSERT 快得多）：

```sql
INSERT INTO orders (member_id, item, price, qty, created_at) VALUES
    (NULL, '柠檬水',   6.00,  1, '2026-12-14 18:35:00'),
    (2,    '椰果奶茶', 10.00, 2, '2026-12-14 19:10:00'),
    (3,    '珍珠奶茶', 12.50, 1, '2026-12-14 19:40:00'),
    (1,    '芋泥波波', 15.00, 1, '2026-12-15 20:12:00'),
    (2,    '椰果奶茶', 10.00, 2, '2026-12-15 20:18:00'),
    (NULL, '柠檬水',   6.00,  1, '2026-12-15 20:26:00'),
    (1,    '珍珠奶茶', 12.50, 3, '2026-12-15 20:30:00');
```

现在表里共 8 张小票：昨天（12-14）3 单、今晚（12-15）5 单，其中有两单是散客（member_id 为 NULL）。后面所有查询都以这份数据为准。

<br />

## 2.5 查：SELECT 与 WHERE，只看今晚的单

**这一节解决什么问题：一叠小票几百张，怎么只把「今晚的」「某个人的」「最贵的」几张抽出来？**

一条查询语句的标准旅程是「从哪张表 → 过滤 → 排序 → 限量」，先看图有个整体印象，再逐站拆解：

```mermaid
flowchart LR
    A["FROM orders<br/>整叠小票"] --> B["WHERE 条件<br/>先过滤出要的行"]
    B --> C["ORDER BY<br/>再排序"]
    C --> D["LIMIT n<br/>最后限量"]
```

### 2.5.1 SELECT 的基本形：全查与裁列

`SELECT *` 的星号表示「所有列」，适合表小的时候看全貌；日常更推荐**裁列**——只写要看的列名，输出清爽、传输也省（`SELECT item, price FROM orders`）。2.4 节写入的 8 张小票全貌如下，散客单的 member_id 原样显示为 NULL——「这栏没填」；后面所有查询都以这份数据为准：

```sql
SELECT * FROM orders;
```

示例输出（你的环境会略有不同）：

```text
id  member_id  item      price  qty  created_at
--  ---------  --------  -----  ---  -------------------
1   1          珍珠奶茶   12.5   1    2026-12-15 20:05:00
2   <NULL>     柠檬水     6.0    1    2026-12-14 18:35:00
3   2          椰果奶茶   10.0   2    2026-12-14 19:10:00
4   3          珍珠奶茶   12.5   1    2026-12-14 19:40:00
5   1          芋泥波波   15.0   1    2026-12-15 20:12:00
6   2          椰果奶茶   10.0   2    2026-12-15 20:18:00
7   <NULL>     柠檬水     6.0    1    2026-12-15 20:26:00
8   1          珍珠奶茶   12.5   3    2026-12-15 20:30:00
```

<!-- TODO-VERIFY: SELECT * FROM orders（8 行全量） -->

### 2.5.2 WHERE：把范围缩小到今晚

WHERE 后面跟一个条件表达式，**只有条件为真的行才被抽出来**。点单场景：打烊前老板想知道今晚卖得怎么样——「今晚」就是条件：

```sql
SELECT id, item, price, created_at FROM orders
WHERE created_at >= '2026-12-15 00:00:00';
```

示例输出（你的环境会略有不同）：

```text
id  item      price  created_at
--  --------  -----  -------------------
1   珍珠奶茶   12.5   2026-12-15 20:05:00
5   芋泥波波   15.0   2026-12-15 20:12:00
6   椰果奶茶   10.0   2026-12-15 20:18:00
7   柠檬水     6.0    2026-12-15 20:26:00
8   珍珠奶茶   12.5   2026-12-15 20:30:00
```

<!-- TODO-VERIFY: WHERE created_at >= '2026-12-15 00:00:00' -->

条件运算符是全家桶：`= != < <= > >=`，还能用 AND、OR、NOT 组合——比如「今晚的且单价不低于 12 元」就是 `WHERE created_at >= '2026-12-15 00:00:00' AND price >= 12`（命中的是 1、5、8 三单）。组合条件时拿不准优先级就加括号，`AND` 比 `OR` 优先，这是经典翻车点。WHERE 是 SQL 里使用频率最高的子句，也是下一节危险操作专段的主角——**它决定了改动波及多少行**。

### 2.5.3 LIKE 模糊与 IN 清单

「找出所有带『奶茶』的品名」——名字记不全时用 **LIKE**（模糊匹配），`%` 匹配任意长度的任意字符，`_` 匹配恰好一个字符：

```sql
SELECT id, item, price FROM orders WHERE item LIKE '%奶茶%';
```

示例输出（你的环境会略有不同）：

```text
id  item      price
--  --------  -----
1   珍珠奶茶   12.5
3   椰果奶茶   10.0
4   珍珠奶茶   12.5
6   椰果奶茶   10.0
8   珍珠奶茶   12.5
```

<!-- TODO-VERIFY: WHERE item LIKE '%奶茶%' -->

「查这几位会员的单」——取值是一串清单时用 **IN**，它是多个 OR 的简写：

```sql
SELECT id, member_id, item FROM orders
WHERE member_id IN (1, 3);
```

示例输出（你的环境会略有不同）：

```text
id  member_id  item
--  ---------  --------
1   1          珍珠奶茶
4   3          珍珠奶茶
5   1          芋泥波波
8   1          珍珠奶茶
```

<!-- TODO-VERIFY: WHERE member_id IN (1, 3) -->

IN 的清单还可以反向：`NOT IN (1, 3)` 表示「除这俩之外的」。SRE 顺手记一个生产场景：把卷 2 第 14 章那个 access.log 想象成一张 logs 表，「查 500 和 502 的请求」就是 `WHERE status IN (500, 502)`——现在你已经能看懂这类查询了。

### 2.5.4 ORDER BY 排行与 LIMIT 只看前几

「今晚最贵的前三名」——先过滤今晚，再按价格从高到低排，最后只取三条。三个子句正好是 2.5 开头那张旅程图的后三站：

```sql
SELECT id, item, price FROM orders
WHERE created_at >= '2026-12-15 00:00:00'
ORDER BY price DESC, id ASC
LIMIT 3;
```

示例输出（你的环境会略有不同）：

```text
id  item      price
--  --------  -----
5   芋泥波波   15.0
1   珍珠奶茶   12.5
8   珍珠奶茶   12.5
```

<!-- TODO-VERIFY: ORDER BY price DESC, id ASC LIMIT 3 -->

`DESC`（descending，降序）从大到小，`ASC`（ascending，升序）从小到大，不写默认 ASC。可以给多个排序列：先按价格排，同价的再按 id 排——「并列时的小规则」。注意顺序的学问：**LIMIT 是排在排序之后执行的**——先排好队再砍前三，和先砍三个再排队，结果完全不同。这也是 2.5 开头旅程图「过滤 → 排序 → 限量」的顺序为什么不能乱。

> **SRE 贴士**：SELECT 是四类语句里唯一「只读」的，随便练、练不坏。所以排查任何数据问题的第一步都是**先查后改**——把 WHERE 条件先放在 SELECT 里跑一遍，看命中的行对不对，再考虑动 UPDATE/DELETE。这个「先查后改」的习惯，2.8 节会升级成硬纪律。

<br />

## 2.6 聚合：COUNT、AVG、MAX 与 GROUP BY

**这一节解决什么问题：不看一条条小票，只想知道「今晚卖了几单、均价多少、哪款是招牌」？**

聚合就是把一叠小票**归堆数数**。三个最常用的聚合函数先单飞：`COUNT(*)` 数行数（今晚几单）、`AVG(列)` 求平均（均价多少）、`MAX(列)` 找最大（最贵多少）。它们可以同场出现在一条 SELECT 里：

```sql
SELECT COUNT(*) AS 单数, AVG(price) AS 均价, MAX(price) AS 最贵
FROM orders
WHERE created_at >= '2026-12-15 00:00:00';
```

示例输出（你的环境会略有不同）：

```text
单数  均价              最贵
----  ---------------  ----
5     11.2             15.0
```

<!-- TODO-VERIFY: COUNT/AVG/MAX 一次统计 -->

`AS` 给计算结果起别名，让表头从 `COUNT(*)` 变成「单数」，人话可读。两个细节：`COUNT(*)` 数的是行数；`COUNT(列名)` 只数该列**非 NULL** 的行——`COUNT(member_id)` 会漏掉散客单，数「会员单」时这反而是想要的效果，两种写法都记住，按需要挑。

只归堆不细数还不够——「每款卖了几杯」要按品名分堆，这就是 **GROUP BY**（分组——按某列的值把行归堆，聚合函数对每一堆分别算）：

```sql
SELECT item, COUNT(*) AS 单数, SUM(price * qty) AS 营业额
FROM orders
GROUP BY item
ORDER BY 营业额 DESC;
```

示例输出（你的环境会略有不同）：

```text
item      单数  营业额
--------  ----  ------
珍珠奶茶   3     62.5
椰果奶茶   2     40.0
芋泥波波   1     15.0
柠檬水     2     12.0
```

<!-- TODO-VERIFY: GROUP BY item 统计单数与营业额 -->

读法：按 item 分四堆，每堆数单数、算营业额（单价 × 杯数再求和，SUM 也是聚合函数家族的成员），最后按营业额从高到低排出招牌榜。还想再筛一层怎么办——「只看单数不低于 2 的品」要对**聚合之后的结果**过滤，这时用 HAVING 而不是 WHERE：WHERE 在分堆**前**过滤行，HAVING 在分堆**后**过滤堆，两者可以同场出现（`WHERE created_at >= ... GROUP BY item HAVING COUNT(*) >= 2` 就是合法组合）。一句话分清两道闸门：**WHERE 管进堆前的行，HAVING 管堆成后的堆**——前者在 GROUP BY 之前生效，后者之后生效，顺序乱了语义就变了。

> **SRE 贴士**：聚合是监控报表的雏形。生产上「过去 1 小时每类错误码各多少条」「每个接口的平均耗时」，全是 WHERE + GROUP BY + 聚合函数的套路。第 8 章数据库监控告警里，你会亲手写这类统计 SQL 当巡检脚本的数据源。

<br />

## 2.7 改与删：UPDATE 与 DELETE

**这一节解决什么问题：单子写错了怎么改、客人反悔了怎么退？这两条语句为什么天生危险？**

UPDATE 的语法是「改哪张表、各列改成什么、改哪些行」——第三段就是 WHERE。场景：8 号单的客人加料，单价从 12.50 改成 14.00：

```sql
UPDATE orders SET price = 14.00 WHERE id = 8;

SELECT id, item, price FROM orders WHERE id = 8;
```

示例输出（你的环境会略有不同）：

```text
id  item      price
--  --------  -----
8   珍珠奶茶   14.0
```

<!-- TODO-VERIFY: UPDATE ... WHERE id = 8 后 SELECT 验证 -->

改多列就多写几组：`SET price = 14.00, qty = 2`，逗号分隔。注意 SQLite 成功时是安静的；MariaDB 客户端会回执 `Query OK, 1 row affected`（影响几行写在回执里，2.10 节你会见到）。

DELETE 的语法是「从哪张表、删哪些行」——WHERE 同样是主角。7 号单是客人误点，退单：

```sql
DELETE FROM orders WHERE id = 7;
```

<!-- TODO-VERIFY: DELETE ... WHERE id = 7 -->

执行后再 `SELECT COUNT(*) FROM orders;` 数一遍，应从 8 变 7——删了几行，用查询说话。

两条语句语法都不难，难的是它们的**破坏半径**：UPDATE/DELETE 不带 WHERE 时，作用对象是**全表**——而且没有确认弹窗，回车即生效。这是 SQL 里唯二「能无声毁掉整表数据」的语句，值得单独一节讲防御，就是下一节。

<br />

## 2.8 本章高潮：忘写 WHERE 的灾难与安全三习惯

**这一节解决什么问题：UPDATE/DELETE 手一抖就是事故，用什么习惯把「手滑」挡在回车之前？**

### 2.8.1 一场教科书式的灾难

先讲个故事。人物情节是虚构的，但剧本类型在行业里反复上演，你将来带的每一个 DBA 都能给你讲出自己版本——这就是它值得在这里占一整节的原因。

> 深夜 23:47，运维小李接到工单：「ID 为 1024 的优惠券已过期，置为失效」。他连上生产库——30 万会员的库，里面正好有一张 coupons（优惠券）表。他敲下 `UPDATE coupons SET status = 'invalid';`，本该写 `WHERE id = 1024`，他忘了。回车瞬间，30 万张优惠券全部变成 invalid。没有撤销键，没有确认弹窗——UPDATE 就是这样，说到做到。等他反应过来，客服电话已经打爆。
>
> 修复从 6 小时前的备份导回 coupons 表（备份体系第 4 章讲），再手工比对补录 6 小时内新发的券，折腾到凌晨四点，第二天写复盘。复盘根因只有一行：**WHERE 不是装饰，是隔离带**。而防止重演的办法也不神秘，就是三个习惯——「安全三习惯」。它们不依赖天赋和运气，依赖的是把动作固化成肌肉记忆。

### 2.8.2 习惯一：改前先 SELECT 同条件预览

UPDATE/DELETE 的 WHERE 写好后，**先别执行改删，把完全相同的 WHERE 抄进 SELECT 跑一遍**，看命中的行是不是你要的那些。预览返回什么，改删就动什么——一叠小票里先抽出要退的那张，看清了再撕：

```sql
-- 第一步：同条件预览，确认命中范围
SELECT id, item, price FROM orders WHERE item = '柠檬水';

-- 第二步：确认无误后，同条件执行
UPDATE orders SET price = 6.50 WHERE item = '柠檬水';
```

示例输出（你的环境会略有不同）：

```text
id  item    price
--  ------  ----
2   柠檬水   6.0
```

<!-- TODO-VERIFY: 改前 SELECT 同条件预览 -->

预览只返回一行，UPDATE 的波及范围就只有一行，放心执行。反过来，**如果预览返回了几千行，说明你的 WHERE 太宽了**——回到条件上重想，而不是硬着头皮执行。这条习惯的成本是十秒钟，收益是替你挡掉九成手滑。

### 2.8.3 习惯二：重要改动包 BEGIN/COMMIT

SQL 支持事务（**Transaction**——把一组改动先记在草稿上，确认无误再誊进正式账本；不满意就把草稿整页撕掉）。动作是三段式：`BEGIN` 开草稿、改动语句、`COMMIT` 落账或 `ROLLBACK` 撕稿。事务的两种结局画出来：

```mermaid
stateDiagram-v2
    [*] --> InTxn : BEGIN
    InTxn --> InTxn : 继续改动，可 SELECT 预览
    InTxn --> Committed : COMMIT 落账定局
    InTxn --> RolledBack : ROLLBACK 恢复原样
    Committed --> [*]
    RolledBack --> [*]
```

SQLite 和 MariaDB 都完整支持。亲手演一遍「草稿救命」：先开事务改价，在草稿态验货，满意再落账：

```sql
BEGIN;
UPDATE orders SET price = 14.00 WHERE id = 8;
SELECT id, item, price FROM orders WHERE id = 8;   -- 草稿态：改动已生效但未落账
COMMIT;                                            -- 满意就落账；反悔就 ROLLBACK;
```

<!-- TODO-VERIFY: BEGIN / UPDATE / SELECT / COMMIT 事务流程 -->

最后那行 SELECT 会看到价格已是 14.0——改动在草稿里已经生效，**你眼睁睁看得到它将造成什么**，而账本上还没落——这正是挽回的窗口。不满意就 `ROLLBACK;`，数据原样返回。2.8.1 的小李如果包了 BEGIN/COMMIT，那句忘 WHERE 的 UPDATE 会在 SELECT 全表预览时当场现形，一个 ROLLBACK 就把 30 万张券救回来。生产纪律一句话：**UPDATE/DELETE 永远先 BEGIN，验完货再 COMMIT**。

> **警告**：事务是安全带，不是保险箱——开了事务迟迟不 COMMIT/ROLLBACK，会长时间锁住相关行，别的连接改不动、读阻塞，业务跟着卡。用完即提交，出了交互客户端没提交的事务会被断开连接时回滚，别把「草稿」留过夜。

### 2.8.4 习惯三：让客户端替你把关

前两个习惯靠自觉，第三条靠工具——MariaDB 的命令行客户端自带**安全模式**，开启后「不带主键条件的 UPDATE/DELETE」直接拒办。用法是在登录命令上加 `--i-am-a-dummy`（同款参数是 `-U`，官方名字叫 safe updates——安全更新模式，官方起名很直白：我就是个毛手毛脚的新手，请帮我把关）：

```bash
mariadb -u app -p --i-am-a-dummy
```

（客户端的安装与账号见第 3 章，这里先记用法。）开了安全模式，忘写 WHERE 的 UPDATE 会被直接弹回来，示例输出（你的环境会略有不同）：

```text
MariaDB [shop]> UPDATE coupons SET status = 'invalid';
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a key column. Try restarting read transaction.
```

<!-- TODO-VERIFY: mariadb --i-am-a-dummy 下 UPDATE 不带 WHERE 被拒 -->

报错码 1175 就是安全模式的红牌：WHERE 里没有主键条件，办不了。真要批量改，把条件写得可执行（比如补上 LIMIT 或明确的主键范围）即可放行。SQLite 没有这个开关，所以习惯三从第 3 章起才在你手上生效——但「先预览、包事务」两条从本章就练起。三条习惯连成固定动作链：**预览命中范围 → BEGIN 包住执行、事务内验货 → 满意 COMMIT、不满 ROLLBACK**，全程在带 --i-am-a-dummy 的客户端里完成。

> **警告**：生产上执行任何 UPDATE/DELETE，纪律再往前加一档：低峰期执行、影响行数核对（回执 affected 行数与预览数不符，立即停下复盘）、动手前确认今天的备份可用（第 4 章）。三条习惯加这三道流程，才是完整的生产姿势。

<br />

## 2.9 两表 JOIN：小票和会员卡对上

**这一节解决什么问题：小票在 orders 表、人在 members 表——「给会员阿珍打电话说她的奶茶好了」，怎么把两半信息拼到一行里？**

这就是 **JOIN（连接）**——按外键把两张表的行对上号，拼成一行输出。点单类比：把小票和会员卡对上——小票上写着「会员 1 号」，翻会员册查到 1 号是阿珍，两样钉在一起才是一份完整档案。最常用的是 **INNER JOIN（内连接）**——只取两边都对得上的行：

```sql
SELECT orders.id, members.name, orders.item
FROM orders
INNER JOIN members ON orders.member_id = members.id;
```

示例输出（你的环境会略有不同）：

```text
id  name  item
--  ----  --------
1   阿珍  珍珠奶茶
3   老张  椰果奶茶
4   小美  珍珠奶茶
5   阿珍  芋泥波波
6   老张  椰果奶茶
8   阿珍  珍珠奶茶
```

<!-- TODO-VERIFY: INNER JOIN members 输出 6 行 -->

逐段读：`FROM orders` 是主表（小票）；`INNER JOIN members` 是要钉上的另一本册子；`ON orders.member_id = members.id` 是**对号规则**——小票的会员号等于会员册的编号，才钉在一起。原表 7 张小票，结果只剩 6 行——**2 号那张散客单（member_id 为 NULL）对不上任何会员，被 INNER JOIN 静静丢掉了**。这不是 bug，是内连接的定义：只留两边都对得上的。图形化记忆：

```mermaid
flowchart LR
    O["orders 小票<br/>member_id=1"] -->|"member_id 对上 id"| J["结果行<br/>小票 + 会员名"]
    M["members 会员册<br/>id=1 阿珍"] --> J
    N["散客单<br/>member_id 为 NULL"] -.->|"INNER 不带上<br/>LEFT 才带上"| J
```

想连散客单也保留（会员名那栏空着），用 **LEFT JOIN（左连接）**——左边的表一行不丢，右边对不上的补 NULL。顺带引入**表别名**：`FROM orders o` 给表起短名，后面全用短名写，长 SQL 靠它省力：

```sql
SELECT o.id, m.name, o.item
FROM orders o
LEFT JOIN members m ON o.member_id = m.id;
```

示例输出（你的环境会略有不同）：

```text
id  name    item
--  ------  --------
1   阿珍    珍珠奶茶
2   <NULL>  柠檬水
3   老张    椰果奶茶
4   小美    珍珠奶茶
5   阿珍    芋泥波波
6   老张    椰果奶茶
8   阿珍    珍珠奶茶
```

<!-- TODO-VERIFY: LEFT JOIN 输出 7 行，散客单补 NULL -->

7 行全在，散客单的 name 是 NULL——「有卡没卡，小票都留着」，这就是 LEFT 和 INNER 的一字之差。RIGHT JOIN 与 LEFT 相反（保右边），实际很少用——想保右边，把两张表换个位置写 LEFT 就行，读起来还更顺。

> **SRE 贴士**：写 JOIN 前先想清楚「谁是主表」——以哪边为准、哪边一行不能丢。日常九成场景是「以业务流水为主表、以字典表为辅表」，所以 LEFT 出场率远高于 INNER。拿不准时两个都跑一遍，看行数差在哪，差异行就是「对不上号」的那批，往往是数据质量问题的线索。

<br />

## 2.10 同样的 SQL 到 MariaDB 怎么跑

**这一节解决什么问题：本章在 SQLite 练的每条语句，第 3 章装好 MariaDB 后怎么落地？**

答案让人安心：**SQL 主体原样通用**——SELECT/WHERE/ORDER BY/LIMIT/INSERT/UPDATE/DELETE/GROUP BY/JOIN/BEGIN 全都一字不差，因为 SQL 是标准语言，MariaDB 和 SQLite 都是它的方言，主干完全一致。变的是「进门方式」和个别客户端习惯。第 3 章装好后，用客户端进交互：

```bash
mariadb -u root
```

提示符变成 `MariaDB [(none)]>`，`(none)` 表示还没选库，`USE demo;` 选库后括号里会变成库名——等价于你用 `sqlite3 demo.db` 直接翻开那本账。逐项对照，把本章的家伙什搬进新店：

| 本章 SQLite 的做法 | MariaDB/MySQL 的做法 |
| --- | --- |
| `sqlite3 demo.db` 翻开账本 | `mariadb -u 用户名 -p demo` 密码登录并选库 |
| `.mode column` + `.headers on` 才有表格 | 客户端默认就是带框表格，无需设置 |
| `.tables` 列出所有表 | `SHOW TABLES;` |
| `.schema orders` 看建表语句 | `SHOW CREATE TABLE orders;`（信息更全，含字符集） |
| `.quit` 退出 | `exit` 或 `quit` |
| `INTEGER PRIMARY KEY` 自动发号 | `INT AUTO_INCREMENT PRIMARY KEY` |
| `-- ` 行注释 | 通用；MariaDB 还认 `#`（SQLite 不认） |
| SELECT / INSERT / UPDATE / DELETE / JOIN / GROUP BY / BEGIN | **原样通用** |

MariaDB 客户端的默认输出自带边框，顺好看一眼——同样那句 `SELECT id, item, price FROM orders LIMIT 3;` 在新店里会得到一张带 `+----+` 边框的表格，末尾还附上回执 `3 rows in set (0.001 sec)`——影响几行、耗时多少，客户端主动报账（这正是 2.7 节预告的「回执」，SQLite 是安静的，MariaDB 事事有回音）。别忘了 2.8.4 的安全模式在生产是标配习惯：`mariadb -u app -p --i-am-a-dummy`。

建议把本章的 `demo.db` 留着：第 3 章装完 MariaDB，把 2.3 的 CREATE TABLE 抄进去重跑一遍，亲眼验证「SQL 通用」这句话——你会顺带搞懂库（database）在两家模型里的差别：SQLite 一个文件是一本账，MariaDB 一台服务器里有很多本账，`USE` 选哪本。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| SQLite | 零守护进程，一个文件一本账；`apt install sqlite3` 即得，`.mode column` + `.headers on` 看表格；点命令是客户端口头禅，SQL 才是通用语 |
| 四大门类 | DDL 画菜单（CREATE/ALTER/DROP）、DML 写单子（INSERT/UPDATE/DELETE）、DQL 查账（SELECT）、DCL 发卡（GRANT/REVOKE）；DDL 动结构、DML 动数据 |
| 书写惯例 | 分号结尾；`--` 注释跨方言通用；关键字大写、表名列名小写 |
| 建表与类型 | PRIMARY KEY 主键发号；INT/BIGINT 数数、VARCHAR/TEXT 存字、DATETIME 记时刻、金额必须 DECIMAL；口诀「数数 INT、字短 VARCHAR、时间 DATETIME、金额 DECIMAL」 |
| 增 | INSERT 列值对应；多行一次插；写完立刻 SELECT 验证 |
| 查 | SELECT 裁列优于 `*`；WHERE 过滤（比较/AND/OR/LIKE/IN）；ORDER BY 排序、LIMIT 限量，顺序是「过滤 → 排序 → 限量」 |
| 聚合 | COUNT/AVG/MAX/SUM 归堆数数；GROUP BY 分堆，WHERE 管行、HAVING 管堆 |
| 改与删 | UPDATE/DELETE 必带 WHERE——WHERE 是隔离带，不是装饰 |
| 安全三习惯 | 同条件 SELECT 预览 → BEGIN/COMMIT 包住改动验货再落账 → 客户端 --i-am-a-dummy 拒办无主键条件改删 |
| JOIN | INNER 只留对得上的行；LEFT 左表一行不丢、对不上补 NULL；写 JOIN 先想谁是主表 |
| 搬进 MariaDB | SQL 主体原样通用；点命令换 SHOW 系；提示符 MariaDB [库名]>；带行数回执 |

下一章正式开店：把 MariaDB 装起来、安检一遍、发好门禁卡——本章练的所有 SQL，从那以后都在真正的服务器上跑。

---

## 动手练习

**练习 1（动手）**：建「图书借阅」两张表并跑通一轮增删改查。要求：

```sql
CREATE TABLE books (
    id     INTEGER PRIMARY KEY,
    title  VARCHAR(100) NOT NULL,
    author VARCHAR(50),
    stock  INT NOT NULL DEFAULT 1
);

CREATE TABLE borrows (
    id          INTEGER PRIMARY KEY,
    book_id     INT NOT NULL,
    borrower    VARCHAR(30) NOT NULL,
    borrowed_at DATETIME NOT NULL,
    returned_at DATETIME
);
```

然后完成：插入 3 本书、2 条借出记录（INSERT）；借出一本时把对应书的 stock 减 1（UPDATE 带 WHERE）；有人还书时补 returned_at 并把 stock 加回 1（UPDATE）；用 JOIN 查「谁借了什么书」（SELECT + JOIN）；最后 DELETE 删一条测试借阅记录。每步改删前按安全三习惯先 SELECT 预览。

**练习 2（分析）**：同事想给「分类为 5 的商品」打九折，在生产客户端敲下 `UPDATE products SET price = price * 0.9;`——WHERE 忘了。假如该客户端是用 `--i-am-a-dummy` 开的安全模式，会发生什么？报错码是多少？写出他接下来按安全三习惯执行的完整三步（同条件预览 → BEGIN 包住执行并验货 → COMMIT），每步写出 SQL。

**练习 3（思考）**：把「统计 2026-12-15 每款奶茶的单数，只看单数不低于 2 的」写成一条 SQL，要求同时用上 WHERE、GROUP BY、HAVING。并用点单类比说清：WHERE 和 HAVING 各管分堆前还是分堆后？如果把它错写成把「单数 >= 2」放进 WHERE，会发生什么？

