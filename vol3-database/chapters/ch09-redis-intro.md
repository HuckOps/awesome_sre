---
title: "第 9 章 Redis 入门：给服务装上高速缓存"
sidebarTitle: "第 9 章 Redis 入门"
---

# 第 9 章 Redis 入门：给服务装上高速缓存

> 前几章里数据库一直是那个被备份、被加固、被监控的「账本仓库」——它稳，但它慢在物理定律上：数据躺在磁盘里，每次查询都是一次「进仓库翻账」。本章请出一位新同事 Redis：一个把数据全放内存里的高速存储，专门干「把最常翻的账复印一份放手边」的活。学完本章，你会装 Redis、会用它的五大数据类型、会算保质期（TTL），并吃透缓存设计里最重要的一套拳法——Cache-Aside 模式。

> **本章目标**
> - 能说清缓存到底省了什么：磁盘寻址与内存访问的数量级差距，以及「热数据二八开」的直觉。
> - 会安装 redis-server、用 redis-cli ping 验证服务，并知道 Debian 下服务名、默认端口与监听地址。
> - 会用五大数据类型（String/List/Hash/Set/ZSet）解决五个典型场景：缓存页、最新留言、资料卡、去重、排行榜。
> - 会用 EXPIRE/TTL 给键设保质期，并能解释「为什么缓存都必须有保质期」。
> - 能画出 Cache-Aside 的读路径，并讲清为什么是「先更新库，再删缓存」而不是「更新缓存」。
> - 能兑现卷 2 第 9 章的伏笔：多台后端时，session 放进 Redis 实现共享。
> - 知道 Redis 单线程为什么快、RDB/AOF 两种持久化的存在感，以及 bind 127.0.0.1 与 requirepass 这两道安全门。

## 9.1 为什么需要缓存：仓库取货 vs 手边抽屉

**这一节解决什么问题：数据库每秒几十条查询就 CPU 满转、页面卡成幻灯片，明明机器配置不差——问题多半出在「每次都去仓库取货」。先算清楚这笔账，再动手装 Redis。**

先看一张数量级对照表（数字是数量级示意，随硬件代际变化，但「内存比磁盘快三五个数量级」这个关系是稳定的）：

| 存储位置 | 一次随机访问大约耗时 | 换算成大白话 |
| --- | --- | --- |
| 内存 | ~100 纳秒 | 伸手拉开手边抽屉 |
| NVMe 固态硬盘 | ~100 微秒 | 走到墙边货架取（约千倍差距） |
| 机械硬盘 | ~10 毫秒 | 出门去仓库搬箱子（约十万倍差距） |

「10 毫秒」听着很短，换个单位吓一跳：现代 CPU 一秒能执行数十亿条指令，10 毫秒够它执行**几千万条**指令——数据库每次冷查询，都在替你烧掉这几十万个「CPU 生命」。用户感知到的「卡」，大部分就是这一段一段的「去仓库的路上」。

用一个贯穿本章的类比：**数据库是仓库账本**——货与账都在仓库深处，每查一次都要「走进仓库、翻到那一页」；**缓存是手边抽屉**——把最常翻的那几页复印一份放手边，伸手就到。Redis 就是那个抽屉本体：一个把数据全部放在内存里的存储。

那抽屉该放什么？**绝大多数业务的读请求都高度偏科——两成热门数据吃掉八成流量（二八定律）**。只要把这「热的两成」搬进抽屉，仓库的压力就掉下去一大半。这就是缓存的选址哲学：不求全，只求热。

术语先立正：**缓存（Cache）**——把一份常用的数据放在更快的介质上，用空间换时间的手段。它天生带两个属性，后文要反复面对：**副本会旧**（数据在库里改了，抽屉里还是旧复印页，9.4 节用「保质期」兜底）；**抽屉会满**（内存有限，装不下就要腾地方，细节留给第 11 章）。

缓存在整条链路里的位置，画出来一眼就懂：

```mermaid
flowchart TD
    U["用户请求"] --> A["应用服务"]
    A -->|"① 先问抽屉"| R["Redis 缓存<br/>内存级速度"]
    A -->|"② 抽屉没有<br/>才进仓库（回源）"| D["MySQL 数据库<br/>磁盘级速度"]
    D -->|"③ 取到后<br/>复印一份进抽屉"| R
```

读法：应用永远是「先问抽屉、再进仓库」——①这条快路承担了大部分流量，②这条慢路只在抽屉没有时才走。本章后面的 Cache-Aside（9.5 节）就是把这张图写成代码的标准答案。

> **SRE 贴士**：缓存不是越全越好。只缓存「读多写少」的数据——一份数据写一次缓存一次、写完就失效，等于白复印还要销毁，比不缓存更慢。动手设计前先问一句：这块数据一小时内有几个人写、多少个人读？读远多于写，才值得进抽屉。

<br />

## 9.2 安装与第一次 ping

**这一节解决什么问题：把 Redis 装起来，用两条命令确认「它活着、我连得上」——顺便复习卷 1 的 systemd 服务管理与卷 2 第 14 章的探测视角。**

Redis（Remote Dictionary Server，远程字典服务）在 Debian 的软件源里就叫 redis-server。安装（注意：实验机 book 上并未预装 Redis，以下输出为示例，你装完以真机为准）：

```bash
apt update
apt install -y redis-server
```

```text
Reading package lists... Done
Building dependency tree... Done
The following NEW packages will be installed:
  liblzf1 redis-tools redis-server
Setting up redis-server (5:7.4.1-1) ...
Created symlink /etc/systemd/system/redis-server.service → /lib/systemd/system/redis-server.service.
```

（示例输出，你的环境会略有不同：版本号以你的 apt 源为准，Debian 会把 redis-cli 等工具一并装进 redis-tools 包。）

<!-- TODO-VERIFY: apt install -y redis-server -->

Debian 的习惯是装完即启动、开机自启，但还是照卷 1 第 13 章的规矩亲眼确认一遍（注意 Debian 里服务名叫 redis-server，不是 redis）：

```bash
systemctl status redis-server --no-pager
```

```text
● redis-server.service - Advanced key-value store
     Loaded: loaded (/lib/systemd/system/redis-server.service; enabled)
     Active: active (running) since Tue 2026-12-15 09:00:12 CST; 2min ago
   Main PID: 3412 (redis-server)
      Tasks: 6 (limit: 4652)
```

读法：`enabled` 开机自启 + `active (running)` 活着——与 nginx、ssh 的检查方法一模一样，systemd 的知识全卷通用。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: systemctl status redis-server --no-pager -->

再看它把门开在哪（卷 1 第 12 章的 ss）：

```bash
ss -tlnp | grep 6379
```

```text
LISTEN 0 511 127.0.0.1:6379 0.0.0.0:* users:(("redis-server",pid=3412,fd=6))
```

读法：Redis 默认监听 **6379** 端口，且只绑在 **127.0.0.1**（本机回环）上——「只听本机」这件事，9.8 节会告诉你它是安全的第一道门。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: ss -tlnp | grep 6379 -->

最后来本章最著名的一条命令——redis-cli 是 Redis 的命令行客户端，ping 是它的握手语：

```bash
redis-cli ping
```

```text
PONG
```

读法：`PONG` = 活着且连得上。这就是 Redis 版的 mysqladmin ping——后面写监控脚本探测 Redis 服务，用的就是它（回扣第 8 章：每个服务都该有自己的一句「把脉口令」）。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli ping -->

顺手熟悉一下交互模式：直接敲 `redis-cli` 回车（不带命令），会进入交互式会话，提示符变成 `127.0.0.1:6379>`，后面的命令可以连着敲、不用每条都带 redis-cli 前缀，敲 `exit` 退出。本章示例统一写成 `redis-cli 命令` 的单条形式，方便你直接复制执行；交互模式适合批量试命令的场景，两种用法随意切换。

<br />

## 9.3 五大数据类型：抽屉里的五种收纳格

**这一节解决什么问题：Redis 对外只有「键值对」一种形态，但值有五种收纳格——选对格子，后面的缓存设计就顺；选错格子，代码会越写越别扭。**

先统一语言：**键（Key）**是抽屉格子上贴的标签，**值（Value）**是格子里的东西。「Remote Dictionary Server」里的「字典」二字，指的就是这种「一个标签对一个内容」的结构。五种值类型与生活场景先上一张总表，然后逐个上手：

| 类型 | 生活场景 | 典型用途 |
| --- | --- | --- |
| String | 一张便签 | 缓存页面片段、计数器 |
| List | 一摞便利贴，新的压在最上面 | 最新留言、简单队列 |
| Hash | 一张多栏资料卡 | 用户资料、商品详情 |
| Set | 一张签到名单（天然不重复） | 去重、共同关注 |
| ZSet | 自动排序的积分榜 | 排行榜 |

### 9.3.1 String：缓存页与计数器

场景：把一段「算好的结果」整存整取，或者维护一个不断 +1 的数字。

```bash
redis-cli SET book:user:1001 '{"name":"小张","role":"admin"}'
redis-cli GET book:user:1001
redis-cli SET book:pv 0
redis-cli INCR book:pv
redis-cli INCR book:pv
redis-cli GET book:pv
```

```text
OK
"{\"name\":\"小张\",\"role\":\"admin\"}"
OK
(integer) 1
(integer) 2
"2"
```

读法：SET 放值、GET 取值，值可以是任意字符串（最常见的是一段 JSON——查库拼好的对象整串存进抽屉）。**INCR 是原子自增**：「原子」的意思是多个人同时 +1 也不会数丢——对比「读出来、加一、写回去」三步走的写法，两个请求并发时都会读到同一个旧值，各加一各写回，结果少了一。浏览量计数、接口限流计数，用的都是这个原子的 INCR。

（示例输出，你的环境会略有不同：引号转义样式随 redis-cli 版本略有差异。）

<!-- TODO-VERIFY: redis-cli SET book:pv 0 && redis-cli INCR book:pv && redis-cli GET book:pv -->

键名里用的 `book:user:1001` 这种**冒号分层**写法是社区约定俗成的命名规范——像文件路径一样「对象:ID:字段」，一眼看出这格抽屉放的是什么，团队协作时尤其重要（本章贴士里还会强调）。

### 9.3.2 List：最新留言

场景：留言板——新留言永远插到最前面，首页只展示最新几条。

```bash
redis-cli LPUSH book:guestbook "第 1 条留言"
redis-cli LPUSH book:guestbook "第 2 条留言"
redis-cli LPUSH book:guestbook "第 3 条留言"
redis-cli LRANGE book:guestbook 0 1
redis-cli LLEN book:guestbook
```

```text
(integer) 1
(integer) 2
(integer) 3
1) "第 3 条留言"
2) "第 2 条留言"
(integer) 3
```

读法：LPUSH 从左边（队头）插入，返回插入后列表长度；LRANGE 0 1 取前两条（下标从 0 起）；LLEN 数总长。留言永远插队头、查询永远只取前 N 条——这正是「最新留言」场景的标准姿势，也顺便回答了性能问题：再多的留言，取最新 10 条也只是「从队头摸 10 张便利贴」，不用翻完整摞。List 两端都能操作（左边 LPUSH、右边 RPOP），所以它也是「最简消息队列」的坯子——消息队列的正式登场在本卷后面的消息队列章节。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli LPUSH book:guestbook test && redis-cli LRANGE book:guestbook 0 1 -->

### 9.3.3 Hash：用户资料卡

场景：一张资料卡上有多个栏位，改「城市」不用重写整张卡。

```bash
redis-cli HSET book:profile:1001 name 小张
redis-cli HSET book:profile:1001 city 上海
redis-cli HGET book:profile:1001 name
redis-cli HGETALL book:profile:1001
```

```text
(integer) 1
(integer) 1
"小张"
1) "name"
2) "小张"
3) "city"
4) "上海"
```

读法：HSET 写单栏，HGET 读单栏，HGETALL 整卡读出（输出是「栏名、值」成对出现）。和 String 存 JSON 对比着看：JSON 改一个字段得「整串取出 → 反序列化 → 改 → 序列化 → 存回」；Hash 一栏一栏改，互不影响。经验法则：**整存整取、结构简单用 String；字段多、单栏高频改用 Hash**。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli HSET book:profile:1001 name test && redis-cli HGETALL book:profile:1001 -->

### 9.3.4 Set：去重与共同关注

场景：一张签到名单——同一个人签一百次也只算一次；两张名单还能求交集。

```bash
redis-cli SADD book:article:9:likers user:1001
redis-cli SADD book:article:9:likers user:1002
redis-cli SADD book:article:9:likers user:1001
redis-cli SCARD book:article:9:likers
redis-cli SISMEMBER book:article:9:likers user:1001
redis-cli SADD book:user:1001:follows user:1003 user:1004
redis-cli SADD book:user:1002:follows user:1003 user:1005
redis-cli SINTER book:user:1001:follows book:user:1002:follows
```

```text
(integer) 1
(integer) 1
(integer) 0
(integer) 2
(integer) 1
(integer) 2
(integer) 2
1) "user:1003"
```

读法：SADD 添加成员，第三次加 user:1001 返回 0——重复成员被无声挡掉，**去重是白送的**；SCARD 数人数（名单里确实只有 2 人）；SISMEMBER 判断「点过赞吗」，一查便知；SINTER 求交集——「你俩的共同关注」一行命令出结果。对比数据库的做法：去重要建唯一索引，求交集要 JOIN 两张大表；在 Set 里这些都是格子自带的。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli SADD book:demo-set a && redis-cli SCARD book:demo-set -->

### 9.3.5 ZSet：排行榜

场景：积分榜——分数一变，名次自动排好，永远能立刻拿到「前 N 名」。

```bash
redis-cli ZADD book:score:board 98 user:1001
redis-cli ZADD book:score:board 87 user:1002
redis-cli ZADD book:score:board 95 user:1003
redis-cli ZREVRANGE book:score:board 0 2 WITHSCORES
redis-cli ZSCORE book:score:board user:1002
```

```text
(integer) 1
(integer) 1
(integer) 1
1) "user:1001"
2) "98"
3) "user:1003"
4) "95"
5) "user:1002"
6) "87"
(integer) 87
```

读法：ZADD 按「分数 成员」写入；ZREVRANGE 0 2 WITHSCORES 取**分数最高的前 3 名**（REV = 反向，从大到小），成对返回成员与分数；ZSCORE 查某人的分。每次写入分数，名单自动保持有序——数据库里做排行榜要 ORDER BY，数据一大就得给分数列建索引，而 ZSet 的有序是「生来自带」的，排行榜是它的主场。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli ZADD book:demo-zset 1 a && redis-cli ZREVRANGE book:demo-zset 0 2 WITHSCORES -->

五种格子的常用命令收进一张速查表（写运维笔记时值得抄一份）：

| 类型 | 写入 | 读取 | 场景口诀 |
| --- | --- | --- | --- |
| String | SET / INCR | GET | 整存整取、原子计数 |
| List | LPUSH / RPUSH | LRANGE / LLEN | 新的压队头，只看前 N 条 |
| Hash | HSET | HGET / HGETALL | 单栏改，不动全卡 |
| Set | SADD | SCARD / SISMEMBER / SINTER | 天然去重，交集白送 |
| ZSet | ZADD | ZREVRANGE / ZSCORE | 分数一变，名次自动排 |

> **SRE 贴士**：键名规范值得一开始就立好：用冒号分层（`book:user:1001`、`book:article:9:likers`），层级顺序统一「应用:对象:ID:字段」。三个月后接手的人（很可能就是你自己）靠键名就能看懂每个格子里放的是什么，清理过期键、排查内存占用时，这套规范会救你的命。

<br />

## 9.4 TTL：给缓存贴上保质期

**这一节解决什么问题：抽屉里的复印页不会自己更新——库里改了，抽屉还是旧的。不解决「副本会旧」，缓存就是在批发过期食品。保质期（TTL）就是解药。**

**TTL（Time To Live，存活时间）**：给键设一个「到期作废」的期限，到期后键连同值一起消失。用法两条路：先 SET 后 EXPIRE，或 SET 一步到位：

```bash
redis-cli SET book:token:abc123 "session-data"
redis-cli EXPIRE book:token:abc123 3600
redis-cli TTL book:token:abc123
redis-cli TTL book:guestbook
redis-cli TTL book:no-such-key
```

```text
OK
(integer) 1
(integer) 3599
(integer) -1
(integer) -2
```

读法：EXPIRE 的 `3600` 是秒数（一小时）；TTL 返回「还剩多少秒」。三个返回值要背下来：**正数 = 剩余寿命；-1 = 没设过期时间（永久键）；-2 = 键不存在**（可能已过期，可能本来就没有）。

（示例输出，你的环境会略有不同：TTL 的正数值取决于你执行命令的时机，通常比设定值小 1。）

<!-- TODO-VERIFY: redis-cli SET book:ttl-demo v && redis-cli EXPIRE book:ttl-demo 3600 && redis-cli TTL book:ttl-demo -->

也可以在 SET 时直接带上过期参数，一步到位（效果等价于 SET + EXPIRE）：

```bash
redis-cli SET book:cache:home "<html>首页快照</html>" EX 300
redis-cli TTL book:cache:home
```

```text
OK
(integer) 299
```

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli SET book:cache:home demo EX 300 && redis-cli TTL book:cache:home -->

两个实用小命令补齐工具箱：**PERSIST** 撤掉保质期（键改回永久——慎用，等于亲手撕掉保险丝）；EXPIRE 可以对已存在的键**重复调用**改期（续命或减命都行）。另外给一个工程习惯：同一批缓存键如果是循环里批量 SET 的，把过期秒数加一个随机偏移（比如 300 ± 随机 30 秒），避免一大波键在整点同一秒集体过期、读请求同一瞬间全部涌向数据库——「集体过期」为什么危险，属于缓存进阶话题，这个习惯先养起来。

为什么缓存都要保质期？两个原因，一个比一个要命：

1. **副本会旧**。缓存的本质是「库中数据的复印页」，而复印页不会跟着原件自动更新。设了 TTL，最坏情况也只是「旧至多 N 秒」——业务能接受旧 5 分钟，就设 300 秒；这等于给数据的一致性风险**封了顶**。
2. **抽屉会满**。没有 TTL 的键永远占着格子，内存只进不出，早晚撑爆（撑爆之后怎么办是第 11 章的话题）。把「键活多久」当成缓存的必填项，内存才有自我新陈代谢的能力。

这个思路你在卷 2 第 3 章其实见过：DNS 记录在递归服务器、浏览器里的缓存都要带 TTL，为的就是让变更能在「最多 N 秒」内被全世界看到——同一个道理，从 DNS 搬到了缓存。区别在于 DNS 的 TTL 由域名的权威服务器宣告，Redis 的 TTL 由你（应用的开发者）自己定——**权力越大，责任越大：每个键都该有明确的过期策略**。

> **警告**：「不设 TTL 的缓存」是最常见的缓存慢性病——上线当天一切正常，三个月后内存悄悄见顶、开始大量驱逐热数据，性能反而不如不用缓存。立一条团队铁律：**SET 缓存键必须同时给 TTL**（或 EX 或 SET EX）；真有「永久键」需求的，单独登记白名单并写明理由。

<br />

## 9.5 Cache-Aside：本章灵魂——先查抽屉，再进仓库

**这一节解决什么问题：前面学了五类格子和保质期，都是零件；这一节把它们装成一台机器——读请求和写请求到底该怎么跟「缓存 + 数据库」两个存储打交道。这套标准答案叫 Cache-Aside 模式，本章的灵魂。**

### 9.5.1 读路径：先查抽屉，未命中再进仓库

**Cache-Aside（旁路缓存模式）**——「旁路」指缓存不在主链路上，由应用代码亲自维护：读的时候先问缓存，缓存不管的事应用自己去库里办。读路径用伪代码写出来只有六行：

```text
function 读用户资料(user_id):
    data = GET book:profile:{user_id}      # ① 先查缓存
    if data 存在:
        return data                        # ② 命中：直接返回，数据库全程无感
    data = 数据库查询(user_id)              # ③ 未命中：进仓库
    SET book:profile:{user_id} data EX 300 # ④ 回填缓存，贴保质期
    return data                            # ⑤ 返回
```

画成流程图：

```mermaid
flowchart TD
    A["读请求到达"] --> B{"先查缓存<br/>键存在吗？"}
    B -->|"命中"| C["返回缓存数据<br/>数据库全程无感"]
    B -->|"未命中"| D["查询数据库"]
    D --> E["写入缓存<br/>并设置 TTL"]
    E --> F["返回数据"]
```

读法：绝大多数请求会走「命中」这条捷径（热数据二八开），只有小部分请求真正进仓库。命中率越高，整条链路的平均耗时越贴近「抽屉速度」而不是「仓库速度」。两个值得盯的细节：

- **回填必须带 TTL**（第 ④ 步的 EX 300）——9.4 节的铁律在 Cache-Aside 里的落点就在这一步；
- 未命中的那一瞬间，如果同一份数据被 100 个请求同时打到，100 个都会进仓库查库再回填——这就是「缓存击穿」，属于缓存三问的话题，本卷后面的缓存章节会正面处理，本章先把基础拳法练熟。

这套打法好不好，有个专门的分数来衡量——**命中率（Cache Hit Rate）**：命中次数 ÷ 总读次数。拿一段 10 次读请求的日志感受一下：

```text
请求 1：GET book:profile:1001 → 未命中 → 查库 → 回填    ← 第一枪进仓库
请求 2：GET book:profile:1001 → 命中（抽屉里有）
请求 3：GET book:profile:1001 → 命中
请求 4：GET book:profile:1002 → 未命中 → 查库 → 回填
请求 5：GET book:profile:1001 → 命中
……（请求 6~10 全部命中）
结果：10 次读，8 次命中 → 命中率 80%，数据库只挨了 2 次查询
```

读法：命中率 80% 意味着数据库的读压力被砍掉了八成——这正是 9.1 节「热数据二八开」的直接兑现。命中率是缓存系统的第一健康指标，生产上靠监控持续盯（Redis 的 INFO 里就有现成的命中统计，第 11 章细看）；命中率莫名下跌，通常意味着热键过期风暴或数据集变大，是排障的第一线索。

### 9.5.2 写路径：为什么「先更新库，再删缓存」

写请求来了，缓存怎么办？候选方案其实有三个：更新缓存、先删缓存再更新库、先更新库再删缓存。Cache-Aside 的标准答案是最后一种，而且**「删」而不是「更新」**。逐个拆掉前两个错误选项：

**为什么不「更新缓存」？** 两个原因。其一是并发乱序：两个写请求一前一后，数据库按顺序落账（后写的赢），但两个「更新缓存」的网络请求可能交错到达 Redis——后发起的先到、先发起的后到，缓存里留下的是**旧值**，而且会一直旧到过期为止。其二是白写：缓存里存的往往是「查询时加工好的结果」（多表拼的、聚合过的），写库那一刻未必算得出这份加工结果，算得出也未必马上有人读——白算一趟。而「删缓存」把回填的活儿交还给 9.5.1 的读路径：**谁下次读，谁顺手把新鲜的填进去**（术语叫惰性加载），逻辑简单、绝不留旧账。

**为什么不能「先删缓存，再更新库」？** 看这个时间线：

```mermaid
flowchart TD
    A["写请求：先删缓存"] --> B["删完的瞬间<br/>一个读请求进来"]
    B --> C["读路径查缓存：未命中"]
    C --> D["读路径查数据库：<br/>库还没更新，读到旧值"]
    D --> E["把旧值写回缓存<br/>旧值复活"]
    F["写请求随后才更新库<br/>缓存与库从此不一致"] -.-> E
```

读法：删缓存和更新库之间有个时间窗，窗口里进来的读请求会从「还没更新的库」里读到旧值并填回缓存——刚删干净的格子，立刻被塞回一张旧复印页，而且这张旧页会一直用到 TTL 到期。改成「先更新库，再删缓存」，这个窗口被压缩到最小：读请求要么读到旧库（那时缓存已删，回填的是旧库的值，窗口极小）、要么读到新库——极端并发下仍有理论窗口，但那属于更深入的一致性话题（延迟双删、订阅 binlog 异步删等），入门阶段记住工程结论即可：**先更新库，再删缓存**。

写路径伪代码，同样只有几行：

```text
function 更新用户城市(user_id, city):
    数据库更新(user_id, city)              # ① 先进仓库：账本是原件
    DEL book:profile:{user_id}             # ② 再撕掉抽屉里的旧复印页
```

> **SRE 贴士**：口诀记「**库是原件，缓存是复印页**」：原件在库里改，复印页只配被撕掉，永远不要手改复印页；顺序永远是「先原件后撕页」。只要这口诀在，90% 的缓存不一致问题在代码评审阶段就能被拦下来。

<br />

## 9.6 伏笔兑现：session 放进 Redis

**这一节解决什么问题：卷 2 第 9 章讲负载均衡时埋过一个伏笔——请求被轮流分给多台后端，可用户的登录态存在「某一台」的本机里，下次请求落到另一台就被踢回登录页。现在有了 Redis，可以正式回收这个伏笔。**

先把问题摆清楚。**session（会话）**是服务端记住「这个浏览器是谁」的凭据：用户登录成功，后端生成一份会话数据（存着用户 ID、过期时间等），发给浏览器一个凭据号（cookie 里的 session ID）。只有一台后端时，这份数据放本机文件或内存里没问题；一旦后端有两台、nginx 负载均衡把请求轮流分发（卷 2 第 9 章），麻烦就来了：

- 请求 1 落到后端 A，登录，session 存在 A 的本机；
- 请求 2 落到后端 B，B 翻遍本机也找不到这份 session——「你谁啊？」踢回登录页。

这正是卷 2 第 9 章埋的伏笔：**多台后端时，session 放哪？** 答案现在水到渠成：session 是典型的「读多写少、要求所有机器都能立刻读到」的数据——放进 Redis，所有后端从同一个抽屉读写，谁接到请求都能认出这个用户：

```mermaid
flowchart LR
    U["用户浏览器<br/>带着 session ID"] --> N["nginx 负载均衡"]
    N -->|"请求 1"| A["后端 A"]
    N -->|"请求 2"| B["后端 B"]
    A -->|"读写 session"| R["Redis<br/>集中存放"]
    B -->|"读写 session"| R
```

读法：后端 A、B 不再各自为政，登录态只有一个权威版本，在 Redis 里。后端加到十台也一样——**状态从「每台机器的口袋」挪进了「大家共用的抽屉」**，这正是无状态扩容的基础（卷 2 第 9 章讲过：把状态外置，负载均衡才能随便分发）。

对照卷 2 第 9 章你可能见过的另一种解法——**会话保持（粘性会话）**：让负载均衡记住「这个用户归哪台后端」，每次都发给同一台。它不动代码，但有两个软肋：后端一宕机，归它的用户全体掉登录；后端一扩容，分配表全乱。而「session 进 Redis」让每台后端都平等、可随时增减，是更符合 SRE 直觉的答案：**不绑机器，绑抽屉**。

落地思路一段带过，两侧各一句：

- **PHP 侧**：改两行配置（php.ini 或池配置），让 session 存 Redis：

```ini
session.save_handler = redis
session.save_path = "tcp://127.0.0.1:6379?auth=你的Redis密码"
```

- **Python 侧**：Flask 用 Flask-Session、Django 用 django-redis，都是「换 session 后端」的一行配置，指到 Redis 的地址即可。

后端代码几乎不用动——各语言的 session 机制会自动把「存取 session」翻译成对 Redis 的读写。注意 `auth=` 参数：9.8 节会给 Redis 上密码，那里设的密码就填在这里。

> **SRE 贴士**：session 进 Redis 后，别忘了给它配 TTL——用户半小时没动静就该自动下线，这正是 9.4 节 EXPIRE 的用武之地（多数框架的 session 机制本身就带过期参数，确认一下它的值和你的登录策略一致）。抽屉里最不该出现的就是「三年不失效的登录态」。

<br />

## 9.7 单线程为什么快：一个出餐口撑起一家店

**这一节解决什么问题：Redis 处理请求只用一个线程——听起来像性能灾难，实际却是它的速度秘诀。想明白这件事，你才能理解它「哪里快、哪里会卡」，也才能看懂 9.8 节那条危险命令警告的道理。**

先破题：Redis 快，靠两件事，而且都不玄乎。

**第一件：纯内存**。9.1 节那张数量级表已经算过账——数据全在内存里，「查一条」的成本是抽屉级的 100 纳秒量级，磁盘那条「去仓库的路上」被整个消掉了。这是根本原因：**快的不是 Redis 这个程序，是内存这个介质**；Redis 只是老老实实把数据全搬进了抽屉。

**第二件：IO 多路复用（I/O Multiplexing）**。「同时服务一万个连接」不等于要开一万个线程。Redis 用的是「一个窗口 + 一块叫号屏」的模式：操作系统（内核）替它盯着所有连接，谁的数据到了就在叫号屏上亮一下，单线程看一眼屏，挨个处理「已经到货」的请求，从不干等任何一个慢连接。类比本卷的传菜口：**一个出餐口，订单全从这过**——虽然只有一个出餐员，但每单都是「从手边抽屉拿」几乎不费时间，所以一个窗口也忙得过来；真正慢的从来不是出餐员，是「去仓库取货」的那个动作，而 Redis 压根不去仓库。

```mermaid
flowchart TD
    A["客户端 A"] --> D{"IO 多路复用<br/>内核替你看叫号屏"}
    B["客户端 B"] --> D
    C["客户端 C"] --> D
    D -->|"谁的数据到了<br/>就处理谁"| E["单线程事件循环<br/>挨个执行，不干等"]
    E --> F["内存数据<br/>纳秒级取放"]
```

读法：一万个连接都汇聚到「叫号屏」（内核的复用机制），单线程只处理「已就绪」的事件，永远不阻塞在某个慢连接上。这就是「一万个连接、一个线程」的底气。

但单线程是一枚硬币的两面——**快得纯粹，卡得也纯粹**：所有请求排同一个队，只要有一条命令执行得慢（比如「遍历百万个键」这种活），队列上后面所有请求都得跟着等，整个 Redis 一起卡。为 9.8.3 节的危险命令警告埋个伏笔：**在 Redis 里，一条慢命令 = 全店打烊几秒**。

顺带回答一个常见疑问：传统 Web 服务（比如 Apache 早期模型）是「一个连接开一个线程」，连接一多、线程一多，内存和上下文切换就先把机器压垮；Redis 的「叫号屏」模式把「等」这件事外包给了内核，自己永远在干活，所以单线程反而省。一句话对比：**多线程模型靠「人多」扛并发，Redis 靠「不等」扛并发**。

> **SRE 贴士**：从单线程模型还能推出一条运维纪律：Redis 机器的 CPU 单核性能比核数更重要（一个主线程吃一个核），给 Redis 选机器时看主频比看核数更实在。生产 vs 实验室：实验室一个 Redis 进程单线程足够；生产上数据大了会拆多个 Redis 实例或上集群——那是第 11 章之后的话题。

<br />

## 9.8 持久化一瞥与安全初见

**这一节解决什么问题：内存有个天生的毛病——断电就失忆。这一节看 Redis 怎么自救（持久化），以及你该怎么给它上第一道锁（安全）。这里只求「混个脸熟」，细节留给第 11 章。**

### 9.8.1 RDB 与 AOF：断电了，抽屉里的货还在吗

Redis 的数据在内存里，进程一停、机器一断电，理论上全部蒸发——「失忆症」。解药是**持久化（Persistence）**：定期把内存里的数据落到磁盘上。Redis 提供两套互补的机制，本章只求认识：

- **RDB（快照）**——每隔一段时间给整个数据集「拍一张快照」，落成一个紧凑的二进制文件。类比：仓库定期把账本整个复印装订存档。恢复快，但两次快照之间的变更会丢。
- **AOF（Append Only File，仅追加文件）**——把每一条写命令都追加记进一个流水文件，恢复时把流水重放一遍。类比：每记一笔账就打一张小票，全粘在本子上。丢数据少（最多丢一秒左右），但文件大、恢复慢。

两者默认 RDB 开、AOF 关，配置在 /etc/redis/redis.conf 里长这样（只列能看出气质的两行）：

```ini
save 900 1          # RDB：900 秒内至少 1 次写，就拍一次快照
appendonly no       # AOF 默认关；打开后每笔写都记流水账
```

为什么默认这么配？RDB 省事、文件小、恢复快，代价是「最多丢一个快照周期」的数据；AOF 更安全，代价是文件更大、重放更慢。**缓存场景（本章的主场）**数据本来就能从数据库重新算出来，丢一点无所谓，RDB 够用；**真把 Redis 当主存储用**（不推荐但真实存在），AOF 必须开。这个取舍本身就是「用 Redis 存什么」的直接后果——又回到 9.1 节那句：先想清楚抽屉里放什么。

一个形象的分工记忆：**RDB 是「定期存档」，AOF 是「全程录音」**。什么时候用哪个、快照期间会不会卡住单线程（9.7 节的伏笔在这里兑现）、两种怎么混搭——第 11 章正面开讲，本章知道「Redis 不会裸奔断电全丢」就够了。

### 9.8.2 安全初见：bind 与 requirepass

第 5 章给数据库加固时立过两条规矩：**不对公网开门、设置强口令**。Redis 一模一样，而且比 MySQL 更要紧——后面这条警告你会看到为什么。第一道门，确认它只听本机（Debian 默认已是这样，但要看懂这行配置）：

```ini
# /etc/redis/redis.conf 片段
bind 127.0.0.1 ::1      # 只监听本机回环，公网连不进来
requirepass 换成一串长随机密码
```

改完重启生效（`systemctl restart redis-server`），此后客户端都要带密码（AUTH 一次性会话，或 redis-cli 的 `-a` 参数）：

```bash
redis-cli -a '你的密码' ping
```

```text
PONG
```

读法：带对了密码才换得到 PONG；不带密码的 `redis-cli ping` 会提示 NOAUTH Authentication required。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli -a "你的密码" ping -->

> **警告**：全网端口扫描器 7×24 小时在找 6379 端口上「裸奔」的 Redis——bind 没锁 + 没设密码的实例，被扫到后对方可以直接写入数据并利用持久化功能往你的机器上塞定时任务和 SSH 密钥，这是真实世界里 Redis 被黑的第一大原因（挖矿、勒索）。「bind 127.0.0.1 + requirepass」这九个字，是 Redis 上线的最低配门槛。

### 9.8.3 危险命令初见：FLUSHALL 与 KEYS *

两条命令，第一次见就要立牌警告。**FLUSHALL** 清空整个 Redis 的所有键——抽屉一键倒空，没有确认、没有回收站。**KEYS *** 列出所有键——看似人畜无害，实际是全店打烊级的性能事故：

```bash
redis-cli KEYS "*"      # 仅供认识，生产禁用！
```

```text
1) "book:pv"
2) "book:guestbook"
3) "book:profile:1001"
4) "book:score:board"
...
```

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli KEYS "*" -->

为什么 KEYS * 危险？回扣 9.7 节：Redis 是单线程，KEYS * 要**遍历所有键**——键少时毫秒级，键到百万级就是数秒甚至更久，期间**所有请求排队干等**，表现为「Redis 突然全线卡顿」。线上要「看有哪些键」，应该用能分批游走的 SCAN（不阻塞），它是第 11 章的主角之一；FLUSHALL 则建议在配置里改名或禁用（同样留到第 11 章）。

> **警告**：FLUSHALL 一键清空整个 Redis（没有确认、没有回收站），KEYS * 在大键量下单线程被阻塞数秒、全店打烊。两个反射动作刻进肌肉记忆：**看到有人建议 KEYS *，拦下；执行 FLUSHALL 前，确认三遍连的是哪台实例**。

> **SRE 贴士**：把「危险命令清单」贴进运维笔记：FLUSHALL（全清）、KEYS *（阻塞）、CONFIG SET（运行时改配置，也可能被用来关掉持久化）。第 5 章加固 MySQL 时用过「最小权限」思路，Redis 这里的对应物是「最小命令面」——用不到的危险命令，干脆让它不可用。

<br />

## 9.9 INFO 一瞥：Redis 自己的体检单

**这一节解决什么问题：第 8 章给数据库配了监控，Redis 的监控原料在哪？答案是 INFO 命令——Redis 自带的体检单，分门别类报出各系统读数。本章先看两页最常用的。**

先看内存页（`redis-cli INFO memory`，输出很长，节选关键行）：

```bash
redis-cli INFO memory | head -20
```

```text
# Memory
used_memory:1069256
used_memory_human:1.04M
used_memory_peak_human:1.04M
maxmemory:0
maxmemory_human:0B
maxmemory_policy:noeviction
mem_fragmentation_ratio:1.30
```

读法：`used_memory_human` 是 Redis 实际用了多少内存（体检表的「体重」）；`maxmemory:0` 表示**没设内存上限**——可以一直吃，吃到系统内存耗尽，生产上建议设一个值并配好满了之后的行为（maxmemory_policy，淘汰策略，第 11 章讲）；`mem_fragmentation_ratio` 是内存碎片率（约 1.0 最理想，明显大于 1 说明碎片多）。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli INFO memory -->

再看连接页：

```bash
redis-cli INFO clients
```

```text
# Clients
connected_clients:2
maxclients:10000
blocked_clients:0
```

读法：`connected_clients` 是当前连接数——对照第 8 章，这就是 Redis 版的 Threads_connected；`maxclients` 是连接上限（默认 10000）——Redis 版的 max_connections。**连接数水位 = connected_clients ÷ maxclients**，第 8 章那套「先行指标」的思路原封不动搬过来用。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli INFO clients -->

而把这些数字变成监控，正是第 8 章三档方案的活儿：第一档脚本里一句 `redis-cli ping` 就是探测器，第三档生态里也有现成的 redis_exporter（与 mysqld_exporter 同一个思路，装法同款）——数据库监控那章的方法论，在本章全部无缝衔接。

到这里，抽屉的基本功齐了：会装、会放五种格子、会贴保质期、会走 Cache-Aside、会看体检单。但缓存这门手艺，入门拳法之后全是「什么时候会翻车」的学问——缓存与数据库不一致怎么办、穿透击穿雪崩三连问怎么接、内存满了先赶谁走、KEYS 的正确替代品长什么样——这些是第 11 章的主场。先把本章的命令亲手敲一遍，抽屉搭稳了，再谈深水区。

<br />

## 9.10 本章小结

- 缓存的本质：内存比磁盘快三五个数量级；数据库是仓库账本，缓存是手边抽屉；热数据二八开，只把「读多写少」的热门两成搬进抽屉。
- 安装即用：apt install redis-server，服务名 redis-server、默认端口 6379、默认只听 127.0.0.1；redis-cli ping 得到 PONG 就是「活着且连得上」。
- 五大数据类型各管一摊：String（缓存页/原子计数器 INCR）、List（最新留言，LPUSH + LRANGE）、Hash（资料卡，单栏改不改全卡）、Set（去重/交集白送）、ZSet（自动排序的排行榜）；键名用冒号分层。
- TTL 是缓存的必填项：EXPIRE 设期、TTL 查剩余（-1 永久、-2 不存在）；保质期给「副本会旧」封顶、给「抽屉会满」留新陈代谢——与 DNS 的 TTL 同理但权力在你。
- Cache-Aside 是本章灵魂：读路径「先查缓存 → 命中返回 / 未命中查库 → 回填带 TTL → 返回」；写路径「先更新库，再删缓存」——不更新缓存（并发乱序 + 白写），不先删后更（旧值复活）；口诀「库是原件，缓存是复印页」。
- session 共享兑现卷 2 第 9 章伏笔：登录态集中放 Redis，多台后端共用一个抽屉，PHP/Python 各改一行配置即可落地；session 也要 TTL。
- 单线程为什么快：纯内存 + IO 多路复用（一个出餐口 + 叫号屏）；硬币反面是一条慢命令全店卡——KEYS * 由此进入危险名单。
- 持久化一瞥：RDB 定期存档、AOF 全程录音，细节第 11 章；安全两道门 bind 127.0.0.1 + requirepass，是防「全网扫描裸奔 Redis」的最低门槛。
- INFO 是 Redis 自带体检单：INFO memory 看体重与上限（maxmemory:0 要警惕）、INFO clients 看连接与水位——监控思路与第 8 章数据库版完全同款。
- 缓存是手艺不是玄学：命中率是第一健康指标，TTL 是必填项，危险命令要立牌警告；这三件事做扎实，才配谈第 11 章的深水区。

## 9.11 动手练习

1. **动手**：在你的实验机安装 redis-server，完成一遍本章命令：ping、五类型各一组（SET/INCR、LPUSH/LRANGE、HSET/HGETALL、SADD/SINTER、ZADD/ZREVRANGE）、SET EX 300 后用 TTL 观察「倒计时」，再把 TTL 等到归零，确认键真的消失（TTL 返回 -2）。把每步输出截图或摘录进运维笔记。
2. **概念**：用自己的话回答三个「为什么」——为什么 INCR 是原子的很重要？为什么缓存键都要设 TTL？为什么写路径是「先更新库，再删缓存」而不是「更新缓存」？每题都要求用到本章的类比（原子/复印页/抽屉）。
3. **思考**：同事写的缓存代码是这么处理更新的：先 DEL 缓存，再 UPDATE 数据库，问你觉得如何。请画出这个顺序在并发下出问题的时间线（参考 9.5.2 节的 mermaid 图），指出「旧值复活」发生在哪一步，并给出修正后的伪代码。追加一问：如果读多写少到极致，这样改之后缓存命中率会怎么变？
