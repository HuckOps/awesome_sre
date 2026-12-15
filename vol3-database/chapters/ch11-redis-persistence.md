---
title: "第 11 章 Redis 持久化与会话共享"
sidebarTitle: "第 11 章 持久化与会话"
---

# 第 11 章 Redis 持久化与会话共享

> 第 9 章装好了抽屉、第 10 章接住了三问，但抽屉还有两个命门没补：内存断电即失忆——重启、宕机之后，抽屉里的东西去哪儿了？以及抽屉满了先赶谁走、危险命令怎么防？本章兑现第 9 章埋的 RDB/AOF 与危险命令两处伏笔，把持久化、内存淘汰、防呆加固一次讲透；最后正式兑现卷 2 第 9 章埋了一整卷的伏笔——把 session 搬进 Redis，多台后端共享同一个登录态。

> **本章目标**
> - 能回答「Redis 重启数据会丢吗」：说清 RDB 与 AOF 各自的原理、优缺点与适用场景。
> - 会配置 RDB 的 save 规则与 AOF 的 appendfsync 三挡，知道 dump.rdb 放在哪、什么时候备份它。
> - 能解释 KEYS * 为什么会阻塞生产，并用 SCAN 渐进遍历替代；会给 FLUSHALL 这类危险命令做防呆。
> - 会设 maxmemory 与淘汰策略，会读 INFO memory/INFO stats 的关键字段，Redis 满了不再慌。
> - 能落地 session 进 Redis（PHP 完整配置、Python 一句），并说清粘性会话与共享会话的取舍。
> - 能按「bind / requirepass / 危险命令改名」三件套完成一次 Redis 安全自查（第 5 章同款思路）。

## 11.1 内存数据库也要落盘：重启、宕机与迁移

**这一节解决什么问题：第 9 章说 Redis 是「全在内存里的抽屉」，快是真的快，但内存有个天生的毛病——断电即失忆。这一节先回答「为什么要落盘」，顺便看清一个容易被忽略的连带伤害：重启不只是丢数据，还会引爆第 10 章的雪崩。**

第 9 章 9.8.1 节一瞥过两种持久化：**RDB（快照）**是「定期存档」，**AOF（Append Only File，仅追加文件）**是「全程录音」——当时说「细节留给第 11 章」，本章就是那一章。先把「为什么内存数据库也要落盘」的账算清楚，三个理由一个比一个现实：

1. **主动重启**：改配置要重启（下一节你就会改 redis.conf）、升级版本要重启、机器维护要重启——每一次都是「计划内失忆」；
2. **意外宕机**：进程崩溃、OOM 被内核杀掉、断电、机器宕机——「计划外失忆」不挑时间；
3. **迁移搬家**：把 Redis 从一台机器搬到另一台（扩容、换机房），本质也是「旧进程失忆、新进程从头来」。

如果 Redis 里只有「能随时从数据库重算出来的页面快照」，失忆的代价不过是冷启动慢一点；但第 9 章 9.6 节已经把 **session 搬进了 Redis**——登录态丢了，就是全体用户集体掉线。所以「Redis 里放什么」直接决定「你要多认真地对待持久化」。

还有一层连带伤害，第 10 章刚学的：Redis 重启后抽屉全空，**100% 未命中**——这正是 10.4 节雪崩的「崩法二」。画出来看：

```mermaid
flowchart TD
    A["Redis 重启或宕机"] --> B["内存数据蒸发<br/>抽屉全空"]
    B --> C["全部读请求未命中"]
    C --> D["洪流直达数据库"]
    D --> E["DB 连接打满<br/>雪崩现场"]
```

读法：持久化从来不只是「防丢数据」，它同时是第 10 章雪崩防线的一部分——**持久化做得好，重启后能从磁盘把抽屉填回来大半，冷启动的未命中洪峰就小得多**。这也是为什么本章把持久化放在危险命令与内存管理前面讲：先把「失忆的后果」兜住，再谈别的。

> **SRE 贴士**：给 Redis 里每类数据估一个「重建成本」，持久化策略跟着成本走：页面快照这类「零成本重建」的，丢一点无所谓，RDB 足够；session、计数器这类「重建要惊动用户」的，必须上 AOF。一句话判断标准：**这格抽屉里的东西没了之后，是谁去把它填回来？数据库扛得住吗？**

<br />

## 11.2 RDB：定期存档

**这一节解决什么问题：RDB 是 Redis 默认开启的持久化——每隔一段时间给整个数据集拍一张「快照」存成文件。这一节讲清它怎么拍（还不耽误营业）、拍多勤（save 规则）、换来什么丢掉什么，以及 dump.rdb 这个文件该怎么备份。**

### 11.2.1 快照原理：fork + 写时复制，一句话

RDB 的机制一句话能说清：**主进程 fork（分叉）出一个子进程，子进程负责把内存里的数据完整写进 dump.rdb 文件，主进程继续接待请求**——拍照不闭店。

你可能会问：拍照期间数据还在变，子进程照的是「哪一刻」的样子？答案是「开拍那一瞬」。靠的是操作系统的**写时复制（Copy-On-Write，COW）**：fork 的瞬间，父子进程共享同一份内存页，谁都不复制；此后**谁改了哪一页，才把那一页复制一份**各改各的。类比：摄影师进店拍照，店照常营业——顾客在「已被拍过」的货架前买了东西，店家才把那一格货架复制一份单独记账；没被光顾的货架，照片里和现实里永远是同一份。

```mermaid
flowchart TD
    A["主进程：继续接待读写"] -->|"fork 分叉"| B["子进程"]
    B -->|"遍历内存<br/>写入快照"| C["dump.rdb"]
    A -->|"修改某页数据"| D["写时复制：<br/>只复制被改的那几页"]
```

读法：这个设计对单线程的 Redis（第 9 章 9.7 节）极其友好——**耗时的大活儿（遍历几百万个键写文件）交给了子进程，主线程只付出一次 fork 的瞬间开销**，出餐口几乎不停摆。代价是：数据集越大，fork 瞬间要复制的内存页越多，机器内存要留有余量（内存翻倍的极端情况），这条在 11.5 节设 maxmemory 时还会被记起。

顺带钉死两个命令的区别：**SAVE** 是主进程亲自写文件——写完之前所有请求排队，单线程全店停摆（第 9 章的教训），**生产禁用**；**BGSAVE**（Background Save）就是上面这套 fork + 子进程的流程，生产只用它。

### 11.2.2 save 规则：多久拍一张

快照拍多勤，由 /etc/redis/redis.conf 里的 save 规则决定。Debian 配置文件里是经典三条：

```ini
# /etc/redis/redis.conf 片段：RDB 快照规则（三条是「或」的关系，满足任一条就拍）
save 900 1      # 900 秒内至少 1 次修改 → 拍一张
save 300 10     # 300 秒内至少 10 次修改 → 拍一张
save 60 10000   # 60 秒内至少 10000 次修改 → 拍一张
```

读法：规则的语义是「时间窗口内至少这么多次修改」——三个条件是**或**的关系，任何一个先满足就触发一次 BGSAVE。三条合起来是个聪明的梯度：几乎没流量时 15 分钟保底一张；中等流量 5 分钟一张；高峰期 1 分钟一张。改动越频繁，快照越勤，丢数据的窗口越小。想彻底关掉 RDB，写一行 `save ""` 即可（纯缓存的极简场景有人这么干——但先想清楚 11.1 节那笔「重建成本」的账）。

配置改完别忘了让它生效（回扣第 3 章的规矩：改配置 → 重启 → 验证），验证用 CONFIG GET：

```bash
redis-cli CONFIG GET save
```

```text
1) "save"
2) "900 1 300 10 60 10000"
```

读法：CONFIG GET 把三条规则合并成一个字符串返回——「900 秒 1 次、300 秒 10 次、60 秒 10000 次」逐组读。如果返回的是空字符串，说明当前实例的 RDB 被关了，回去查配置。

（示例输出，你的环境会略有不同：规则串随你的配置而变。）

<!-- TODO-VERIFY: redis-cli CONFIG GET save -->

### 11.2.3 优缺点：恢复快，但有丢窗口

RDB 的优缺点都来自「快照」这个本质，摆在一起看：

- **优点一：文件小而紧凑**——一张快照就是某一刻数据的完整压缩映像，适合备份、传输、异机存放；
- **优点二：恢复快**——重启时把 dump.rdb 整个载入内存就完事，数据集越大优势越明显；
- **优点三：对主线程几乎无感**——写文件的是子进程（11.2.1 的 fork 套路）；
- **缺点一：有丢窗口**——两次快照之间的修改，重启就没了。按上面三条规则，最坏丢 900 秒（15 分钟）的数据；
- **缺点二：fork 有瞬时开销**——内存占用大时 fork 那一瞬可能卡顿，数据集越大越明显。

「最坏丢 15 分钟」能不能接受？回到 11.1 的判断标准：缓存数据能从数据库重算，丢 15 分钟无所谓——这正是第 9 章说「缓存场景 RDB 够用」的原因；要是 session 这种丢了全员掉线的，15 分钟的丢窗口就是 15 分钟的事故——那就得请出 11.3 节的 AOF。

### 11.2.4 dump.rdb 在哪、什么时候备份

快照落在哪个文件？两个配置项说了算：**dir**（目录）+ **dbfilename**（文件名）。Debian 上默认是 /var/lib/redis/dump.rdb，亲眼看一遍：

```bash
redis-cli CONFIG GET dir
redis-cli CONFIG GET dbfilename
ls -lh /var/lib/redis/dump.rdb
```

```text
1) "dir"
2) "/var/lib/redis"
1) "dbfilename"
2) "dump.rdb"
-rw-r----- 1 redis redis 1.1K Dec 15 10:20 /var/lib/redis/dump.rdb
```

读法：dir 是落盘目录，dbfilename 是文件名，拼起来就是快照的完整路径；ls 显示它是一个普通文件，属主 redis、权限 640（属主可读写、同组可读、其他人无权——第 5 章的权限思想在文件层同样适用）。

（示例输出，你的环境会略有不同：文件大小与时间戳随你的数据而变。）

<!-- TODO-VERIFY: redis-cli CONFIG GET dir && redis-cli CONFIG GET dbfilename && ls -lh /var/lib/redis/dump.rdb -->

手动拍一张快照并确认落盘时间：

```bash
redis-cli BGSAVE
redis-cli LASTSAVE
```

```text
Background saving started
(integer) 1765780100
```

读法：BGSAVE 返回「后台保存已启动」就立刻返回——主线程不等人，这正是它与 SAVE 的本质区别；LASTSAVE 返回最近一次成功落盘的 Unix 时间戳（拿 `date -d @1765780100` 一换算就是人话时间），它是后面备份脚本判断「快照新不新」的依据。

（示例输出，你的环境会略有不同：时间戳随执行时刻而变。）

<!-- TODO-VERIFY: redis-cli BGSAVE && redis-cli LASTSAVE -->

有了文件，就该谈备份——回扣第 4 章的备份三问：**有备份吗？备份能恢复吗？备份在别的机器吗？** dump.rdb 的备份思路与 mysqldump 的产物一模一样：**cp 走起 + rsync 送异机**。时机上有个小讲究：**趁 BGSAVE 刚完成后复制**（此时文件是完整一致的），并先用 LASTSAVE 确认时间戳够新。每天凌晨定时的那一版，直接沿用第 4 章 mysql-backup.sh 的骨架换路径即可：

```bash
# crontab 片段：每天 03:10 备份 RDB 并送异机（卷 1 第 15 章 cron + 第 16 章 rsync）
10 3 * * * redis-cli BGSAVE && sleep 5 && cp /var/lib/redis/dump.rdb /data/backup/redis/dump-$(date +\%F).rdb && rsync -az /data/backup/redis/ backup@192.0.2.50:/data/backup/redis/
```

读法：整条链路是「触发快照 → 等它落完 → 按日期留本机副本 → rsync 只传增量到异机」——与第 4 章数据库备份脚本的「凌晨 02:30、压缩命名、保留 14 天、同步异机」是同一套思想，只是备份对象从 SQL 文件换成了二进制快照。生产上还建议加保留策略（find -mtime +14 -delete 的老朋友）与恢复演练（动手练习里有）。

> **警告**：dump.rdb 默认和 Redis 数据同住一块盘——盘一坏，正本与备份一起陪葬（第 4 章说 binlog 时敲过同样的警钟）。**异机副本不是可选项，是备份的及格线**：本机 cp 只是「防误删」，rsync 到另一台机器才是「防灾难」。

> **SRE 贴士**：备份频率与 save 规则要匹配「丢得起多少」：RDB 的本质是「快照之间的数据不备份」——save 规则 900/300/60 意味着最坏丢 15 分钟，那备份 cron 每天一次就够了；如果你的 Redis 存了丢不起的东西，别硬调 save，直接翻到 11.3 节开 AOF。

<br />

## 11.3 AOF：全程录音

**这一节解决什么问题：RDB 的丢窗口对 session 这类数据不可接受——AOF 把「定期拍快照」换成「每一笔写都记账」，数据安全上一个台阶；代价是文件更大、恢复更慢，而且流水账要定期誊清。这一节讲原理、三挡刷盘取舍、重写，以及和 RDB 怎么选。**

### 11.3.1 追加日志原理：每笔写都打一张小票

AOF 的思路是「**记录命令，而不是记录数据**」：每执行一条写命令（SET/DEL/INCR……），就把这条命令**追加**写进 appendonly.aof 文件；重启恢复时，把文件里的命令从头到尾**重放一遍**，内存状态就复原了。类比：仓库不重新盘点货物，而是把每天的出入库小票按顺序再执行一遍——票全在，账就能重演。

它默认是关的，打开只需一行配置：

```ini
# /etc/redis/redis.conf 片段：开启 AOF
appendonly yes
```

改完重启生效，验证：

```bash
redis-cli CONFIG GET appendonly
```

```text
1) "appendonly"
2) "yes"
```

读法：appendonly 为 yes 后，/var/lib/redis/ 目录下会多出一个 appendonly.aof（或 Redis 7 的 appendonlydir 目录内的多段文件），每条写命令都往里追加——文件只增不减，怎么不让它无限膨胀，11.3.3 的重写负责。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli CONFIG GET appendonly -->

「追加」这个词值得停一秒：新命令永远写在文件末尾、不改旧内容——这正是第 4 章讲 binlog 时的同款思路（流水账只追加不涂改）。追加写的妙处在于**顺序即因果**：重放时严格按时间顺序执行，状态复原不出歧义；崩溃时最坏也只是「最后一条没写完整」，不会把前面的账写坏。

### 11.3.2 appendfsync 三挡：每一笔账什么时候落盘

「写命令记进 AOF」有个关键细节：命令先写到**内存缓冲区**，什么时候真正刷到磁盘（fsync），决定了宕机时丢多少。这就是 appendfsync 的三挡，一张表说清取舍：

| 挡位 | 行为 | 性能 | 最多丢 | 适合谁 |
| --- | --- | --- | --- | --- |
| always | 每条写命令都刷盘 | 最慢（每条命令等一次磁盘） | 几乎不丢 | 数据 = 命脉的极端场景 |
| everysec | 每秒集中刷一次（默认） | 快，磁盘压力均匀 | 约 1 秒 | 绝大多数生产场景 |
| no | 从不主动刷，全交操作系统 | 最快 | 不可控（可能丢几十秒） | 能容忍任何丢失的场景 |

读法：三挡的本质是「安全换速度」的旋钮。**everysec 是官方调好的默认甜点**：Redis 用后台线程每秒刷一次盘（主线程不碰磁盘，回扣 9.7 节——磁盘慢不能拖住出餐口），宕机最坏丢一秒左右的写命令。always 一条一刷看似安全，实际把每条命令都绑在磁盘速度上，性能掉一个数量级；no 干脆不管，丢多少看操作系统心情——「快但不可控」在运维的世界里约等于「不知道什么时候爆炸」。配置就一行：

```ini
# /etc/redis/redis.conf 片段：刷盘挡位
appendfsync everysec    # always / everysec / no 三选一
```

```bash
redis-cli CONFIG GET appendfsync
```

```text
1) "appendfsync"
2) "everysec"
```

读法：确认当前挡位是 everysec——如果不是，想想你的业务属于表里哪一行，再决定要不要动它。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli CONFIG GET appendfsync -->

### 11.3.3 AOF 重写：流水账要定期誊清

AOF 有个天然的毛病：**只增不减**。一个计数器被 INCR 了一万次，AOF 里就躺着一万条 INCR——可对「当前状态」而言，它们等价于一条「把它设为 10000」。文件越滚越大，重放时间越来越长，磁盘早晚吃紧。解法是**AOF 重写（Rewrite）**：按**当前内存里的真实状态**，重新生成一份最小的命令集——誊清账本，一万条 INCR 誊成一条，结果不变、体积暴减。

重写同样走 fork + 子进程的套路（和 RDB 拍快照是同一套机制，11.2.1 的写时复制原样复用），主线程无感。可以手动触发（`redis-cli BGREWRITEAOF`），也可以交给自动条件——配置文件里的两条：

```ini
# /etc/redis/redis.conf 片段：自动重写的触发条件
auto-aof-rewrite-percentage 100   # AOF 比上次重写后长大 100% 就触发
auto-aof-rewrite-min-size 64mb    # 且文件至少 64MB 才值得动手
```

读法：两个条件是「且」的关系——文件翻倍了、而且块头够大，才自动誊一次。百分比调小 = 誊得更勤 = 文件更小但 CPU 换得更多；入门阶段用默认值即可，知道「文件疯长时先看它有没有触发重写」这个排查方向就行。

### 11.3.4 RDB vs AOF 对照表 + 混合持久化一句

两种持久化摆上同一张桌子，选型一目了然：

| 维度 | RDB（快照） | AOF（追加日志） |
| --- | --- | --- |
| 记什么 | 某一刻的完整数据映像 | 每一条写命令 |
| 恢复速度 | 快（整文件载入） | 慢（逐条重放） |
| 最多丢 | 一个快照周期（分钟级） | 约 1 秒（everysec 挡） |
| 文件体积 | 小而紧凑 | 大（靠重写控制） |
| 对主线程影响 | 几乎无感（fork 子进程） | 几乎无感（后台线程刷盘） |
| 典型用途 | 纯缓存、可重建数据 | session、计数器等丢不起的数据 |

读法：一句话选型——**能重算的用 RDB，丢不起的开 AOF**；拿不准就都开（两者不互斥，RDB 继续快照、AOF 继续记账，恢复时优先用 AOF）。

最后补上一句第 9 章预告过的「怎么混搭」：Redis 4.0+ 支持**混合持久化**（aof-use-rdb-preamble yes，新版默认开启）——重写后的 AOF 文件前半段是一份 RDB 格式的全量快照、后半段才是增量命令，恢复时先整块载入快照再重放尾巴，**兼得 RDB 的恢复速度与 AOF 的低丢失**。生产上保持默认开启即可，知道它的存在，排查「为什么恢复这么快」时不会一脸问号。

> **SRE 贴士**：持久化配置的「出厂体检」三连：`CONFIG GET save`（RDB 规则还在吗）、`CONFIG GET appendonly`（AOF 开了吗）、`CONFIG GET appendfsync`（刷盘挡位对吗）——新接手任何一台 Redis，这三条命令先跑一遍，持久化的家底一眼见底。别信配置文件，信运行时状态：配置文件可能早被人改过没重启了。

<br />

## 11.4 危险命令：KEYS、FLUSHALL 与防呆

**这一节解决什么问题：第 9 章给 KEYS * 和 FLUSHALL 立了牌警告，但只给了一句话答案。这一节正面兑现伏笔：从单线程模型推演 KEYS * 的阻塞现场、学 SCAN 这个正确替代品、听一个 FLUSHALL 误删事故的小故事，最后用 rename-command 把防呆做成制度——这一章的高潮在这里。**

### 11.4.1 KEYS * 为什么阻塞：单线程的代价

回扣第 9 章 9.7 节：Redis 是「一个出餐口 + 一块叫号屏」——所有命令排同一个队，**一条命令执行多久，后面所有人就等多久**。KEYS * 干的活是「遍历所有键」：键少时毫秒级，键到百万级就是数秒甚至更久。在这数秒里，事件循环被 KEYS * 独占，**所有读写请求原地排队**——监控上的表现是「Redis 瞬间无响应、超时告警连片」，业务上的表现是「全站突然卡死几秒」。一条命令，全店打烊。

正确替代品是 **SCAN**：把「一次遍历所有键」改成「每次只扫一小批，用一个游标（cursor）记住扫到哪了」，下次从游标继续——**分批走、可暂停、每次都把出餐口还给正常请求**。上手试一遍：

```bash
redis-cli SCAN 0 MATCH "book:profile:*" COUNT 100
```

```text
1) "12"
2) 1) "book:profile:1001"
   2) "book:profile:1003"
```

读法：返回两部分——第一行是新游标 `12`（0 表示「从头开始」），后面是这一批扫到的键。COUNT 100 是「建议每次扫描的槽位数」而非精确数量，返回几条都正常。继续用新游标 12 接着扫：

```bash
redis-cli SCAN 12 MATCH "book:profile:*" COUNT 100
```

```text
1) "0"
2) 1) "book:profile:1005"
```

读法：这次游标回到了 `0`——**一整轮扫描结束**。整个过程三次往返（0 → 12 → 0），每次都只花微秒级，队列始终通畅。把游标的旅程画出来：

```mermaid
flowchart LR
    A["SCAN 0<br/>游标起点"] -->|"返回 12<br/>+ 一小批键"| B["SCAN 12<br/>从上次的地方继续"]
    B -->|"返回 0<br/>+ 一小批键"| C["游标归零<br/>遍历完成"]
```

读法：SCAN 的循环套路是「游标非 0 就带着新游标继续，游标为 0 收工」——应用代码里就是一个 while 循环。它的保证要记牢：**一轮完整扫描中，「开始时就在」的键保证返回**；中途增删的键不承诺——对「找出所有键做清理」这类任务完全够用。

（示例输出，你的环境会略有不同：游标值与命中的键随你的数据而变。）

<!-- TODO-VERIFY: redis-cli SCAN 0 MATCH "book:*" COUNT 100 -->

日常排查还有个更省事的封装——`--scan` 参数（第 10 章已经借用过两次，现在你知道它的底层就是 SCAN 循环）：

```bash
redis-cli --scan --pattern "book:profile:*" | head -5
```

```text
book:profile:1001
book:profile:1003
book:profile:1005
book:profile:1007
book:profile:1009
```

读法：一条命令自动替你把游标循环跑完、只输出键名，配 head/tail/grep 就是顺手的排查工具——**但生产上记得配管道过滤和 head 截断**，别裸跑一个不加限制的全库遍历。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli --scan --pattern "book:profile:*" | head -5 -->

> **SRE 贴士**：把「看键」这个动作的条件反射改过来：想看有哪些键 → `--scan` + pattern；想数有多少个 → `DBSIZE`（一个数字，瞬间返回）；想看单个键 → `EXISTS/TYPE/TTL`。KEYS * 的唯一合法场景是「键个数在百位数的实验室」——并且就算在那儿，也建议养成 SCAN 的习惯，肌肉记忆不要留后门。

### 11.4.2 FLUSHALL 误删事故：一次 tab 补全引发的雪崩

下面是一个化名改编的真实事故复盘，时间线读一遍，比十条警告都管用：

> 某团队运维小周，桌上两块屏幕：左边终端连着**测试实例**（端口 6380，准备清空重灌测试数据），右边终端连着**生产实例**（6379，几百万个缓存键 + 全站 session）。他敲 `redis-cli -p 6380 flushall` 敲到一半想用 tab 补全，结果右边窗口处于激活状态——命令打进了**生产**。没有确认弹窗，没有回收站，FLUSHALL 0.2 秒清空几百万个键。三十秒内：全站用户集体掉登录（session 在 Redis 里，第 9 章 9.6 节）；缓存全空、请求洪峰直冲数据库（第 10 章崩法二，雪崩）；数据库连接打满，首页、详情页、下单接口接连超时。恢复花了四十分钟：重启 Redis（幸好 RDB 快照还在，11.2 的功夫救场）、预热热点键（10.4.5 的预案）、session 只能等用户重新登录。

复盘出的教训，条条都是本章已经讲过或马上要讲的知识点：

1. **测试与生产实例用不同密码、不同终端配色**——让「连错了」在视觉上就被发现；
2. **执行高危命令前先 `INFO keyspace` 看一眼**——键的数量级直接告诉你连的是谁；
3. **FLUSHALL 这类命令在配置里改名或禁用**（下一小节）——让手滑根本打不出这条命令；
4. **恢复预案要演练过**——RDB 备份 + 预热名单，这次能四十分钟收场全靠它们平时就在。

> **警告**：FLUSHALL/FLUSHDB 即时生效、不可撤销，Redis 没有「回收站」。**别把「我下次会注意」当安全机制**——人会手滑、终端会切错、tab 会补全到别的窗口；把危险命令从实例上拿走（改名/禁用），才是把安全从「靠自觉」升级成「靠制度」。

### 11.4.3 rename-command：把危险命令关进改名所

防呆的落地是 redis.conf 里的 **rename-command**：给危险命令改名，或者直接改成空串禁用：

```ini
# /etc/redis/redis.conf 片段：危险命令防呆
rename-command FLUSHALL ""
rename-command FLUSHDB "9f2c8b1a7d4e6f30"
rename-command KEYS "3d7a91c2b5e8f046"
```

读法：改成空串 = **彻底禁用**（FLUSHALL 从此打出来就是未知命令，谁也清不了库）；改成随机串 = **改名保留**（只有知道串的人能用——运维自己留一个「解锁口令」，记进密码管理器，别用上面这种示例值）。三个名字都是「最小命令面」的实践：用不到的危险命令，让它不存在——第 5 章给数据库做「最小权限」，这里是 Redis 版的「最小命令面」。改完 `systemctl restart redis-server` 生效，并用一个不存在的命令名验证 FLUSHALL 已经「查无此命令」。

> **SRE 贴士**：rename-command 有一笔小小的维护账要认：改名后，监控脚本、运维工具、框架驱动里若引用了原名会突然失灵（报 unknown command）。所以改名清单要登记在团队 wiki，新脚本接入前先对一遍——制度的价值在「可预期」，悄悄改名反而制造惊喜。

<br />

## 11.5 内存管理：maxmemory 与淘汰策略

**这一节解决什么问题：第 9 章说过「抽屉会满」、INFO memory 里 maxmemory:0 要警惕——这一节把「满了之后怎么办」讲清楚：设上限、选淘汰策略、看懂体检单上的关键读数。**

### 11.5.1 maxmemory 与淘汰策略速览

**maxmemory** 给 Redis 划一条内存红线：数据量顶到红线，就按 **maxmemory-policy**（淘汰策略）腾地方。先认识两个淘汰算法的词根：**LRU（Least Recently Used，最久未使用）**——先扔最久没人翻的那份复印页；**LFU（Least Frequently Used，最不经常使用）**——先扔翻得次数最少的那份（Redis 4.0+）。策略速览表：

| 策略 | 满了之后 | 一句话点评 |
| --- | --- | --- |
| noeviction | 拒绝写入，报错（默认） | 读不受影响、写全失败——默认值，但生产慎用裸奔 |
| allkeys-lru | 在**全部键**里驱逐最久未使用的 | 缓存场景的首选：热的常驻、冷的让路 |
| allkeys-lfu | 在全部键里驱逐访问频次最低的 | 冷热分明（偶尔爆热）时比 LRU 更稳 |
| volatile-lru / volatile-ttl / volatile-random | 只在**设了 TTL 的键**里驱逐 | 一句带过：没设 TTL 的键永不驱逐，可能把写卡死 |

配置两行：

```ini
# /etc/redis/redis.conf 片段：内存红线与淘汰策略
maxmemory 2gb                 # 按机器内存留足余量后设定
maxmemory-policy allkeys-lru  # 满了之后：驱逐全键中最久未使用的
```

读法：maxmemory 别顶到物理内存满——要给 fork 的写时复制（11.2.1）和系统其他进程留余量，经验值是物理内存的 60%~70%。策略怎么选，回到数据的本质：**Redis 是缓存（可重建）→ allkeys-lru/lfu，让热数据天然常驻**；Redis 里存了「不许丢」的数据（session）→ 别指望淘汰策略帮你，那是持久化（11.2/11.3）的职责，淘汰策略只负责「可牺牲」的那部分。

### 11.5.2 INFO memory 与 INFO stats：体检单重点行

第 9 章 9.9 节看过 INFO memory 的第一页，现在把生产版（设好 maxmemory 之后）的读法补全：

```bash
redis-cli INFO memory | head -20
```

```text
# Memory
used_memory:1152800
used_memory_human:1.10M
used_memory_peak_human:1.24M
maxmemory:268435456
maxmemory_human:256.00M
maxmemory_policy:allkeys-lru
mem_fragmentation_ratio:1.28
```

读法：`used_memory_human` 是当前体重（1.10M，实验机刚起步）；`maxmemory_human` 是红线（生产示例 256M）；`maxmemory_policy` 是满了之后的规矩；`mem_fragmentation_ratio` 是碎片率（1.0 上下最健康，明显大于 1 说明内存被碎片虚占）。**水位 = used_memory ÷ maxmemory**——这个比值接进监控（第 8 章的水位思路原样通用），超过 80% 就该收到提醒。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli INFO memory | head -20 -->

再看 stats 页——它回答「抽屉的工作得好不好」：

```bash
redis-cli INFO stats | grep -E "keyspace_|evicted_|expired_"
```

```text
keyspace_hits:1042
keyspace_misses:118
evicted_keys:0
expired_keys:34
```

读法：`keyspace_hits/misses` 正是第 9 章 9.5.1 说过的命中率原料——1042 ÷ (1042+118) ≈ 90%；`expired_keys` 是被 TTL 正常回收的键数；最要紧的是 **`evicted_keys`（已被驱逐的键数）**：它非零且持续增长，说明内存真的顶到红线、淘汰策略正在赶人——此时第一反应不是加内存，而是检查有没有不设 TTL 的键在赖着不走（第 9 章的铁律），其次才是评估扩容。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: redis-cli INFO stats | grep -E "keyspace_|evicted_|expired_" -->

> **SRE 贴士**：evicted_keys 增长的排查顺序背下来：① 有没有漏设 TTL 的键（--scan 抽查各前缀的 TTL，第 10 章的抖动检查脚本反向使用）；② 是不是数据集真的长大了（业务增长是好事，加内存/拆实例，11.5.1 的红线重新算）；③ 策略选对了吗（纯缓存别用 noeviction）。顺序别反——先查「谁在赖着」，再谈「要不要买更大的抽屉」。

<br />

## 11.6 会话共享实战：兑现卷 2 第 9 章的伏笔

**这一节解决什么问题：卷 2 第 9 章埋的伏笔「多台后端时 session 放哪」，第 9 章 9.6 节给过两行最小配置——这一节把它补全成可直接上线的完整版，讲清每个参数为什么这么写，并用一张对照表给「粘性会话 vs 共享会话」一个最终答案。**

### 11.6.1 PHP：session.save_handler = redis 完整配置

第 9 章的两行能跑通，但生产还差几味料。完整版（php.ini 或 /etc/php/*/fpm/conf.d/ 下的一个 .ini 片段，路径随你 apt 装的 PHP 版本而定）：

```ini
; PHP session 存 Redis —— 完整版配置
session.save_handler = redis
session.save_path = "tcp://127.0.0.1:6379?auth=你的Redis密码&database=1&timeout=2.5"
session.gc_maxlifetime = 1800
session.name = SREID
```

逐行读法：

- **save_handler = redis**：告诉 PHP「session 的后端换成 Redis」——第 9 章的那行，不多说；
- **save_path 的 auth=**：第 9 章 9.8.2 节 requirepass 设的那个密码，这里同步填上——**Redis 加了密码，session 后端也要会认证**，漏了它 PHP 会报「无法打开 session」；
- **save_path 的 database=1**：session 放 1 号库，业务缓存放 0 号库（Redis 默认有 16 个编号的库）——**与业务数据隔间存放**，将来清缓存（比如第 10 章的拆弹脚本）不会误伤 session；
- **save_path 的 timeout=2.5**：连 Redis 最多等 2.5 秒——第 10 章 10.4.1 说过「缓存不可用时的超时是雪崩放大器」，session 后端同样要有超时，别让 Redis 卡顿时把 PHP 进程也拖死；
- **gc_maxlifetime = 1800**：session 半小时无动静过期——第 9 章 9.6 贴士说的「session 也要 TTL」在 PHP 侧的正式落地，PHP 会自动给 Redis 里的 session 键设上这个过期时间。

配置生效后验证——登录一次网站，然后看 Redis 里真的多了 session 键（用 11.4.1 刚学的 --scan，别用 KEYS）：

```bash
redis-cli -n 1 --scan --pattern "sess_*"
```

```text
sess_1a2b3c4d5e6f70809a1b2c3d4e5f6071
sess_8f9e0d1c2b3a4958677f8e9d0c1b2a33
```

读法：session 在 Redis 里的键名固定带 `sess_` 前缀（键值是序列化好的会话数据）。看到它，登录态已经从「PHP 本机文件」搬进了「共享抽屉」；顺手 `redis-cli -n 1 TTL sess_1a2b...` 还能看到它的倒计时——gc_maxlifetime 正在工作。

（示例输出，你的环境会略有不同：session ID 每次登录都不同。）

<!-- TODO-VERIFY: redis-cli -n 1 --scan --pattern "sess_*" -->

### 11.6.2 Python 一句：flask-session

Flask 用 flask-session 扩展（`pip install flask-session`），三行接入：`app.config['SESSION_TYPE'] = 'redis'`、`app.config['SESSION_REDIS'] = redis.from_url('redis://:密码@127.0.0.1:6379/1')`，再 `Session(app)`；Django 用 django-redis，同样是「换缓存后端、指到 Redis 地址」的一处配置。各语言殊途同归：**框架把 session 的读写翻译成 Redis 的 SET/GET，业务代码一行不改**。

### 11.6.3 粘性会话 vs 共享会话：对照表

卷 2 第 9 章 9.4 节讲过会话保持的两条路（ip_hash / sticky cookie 属于「调度层粘住」，session 共享属于「状态外置」），当时留了句「Redis 是治本方案」。现在把两条路并排放好：

| 维度 | 粘性会话（ip_hash / sticky cookie） | 共享会话（Redis） |
| --- | --- | --- |
| 原理 | 调度层把同一用户**钉死在同一台后端** | 登录态集中存 Redis，后端各自无状态 |
| 后端改造 | 零改造（改 nginx 一行） | 加一段 session 后端配置（11.6.1） |
| 后端宕机 | 被钉住的用户**全体掉线** | 无感，请求转给活着的机器 |
| 扩容 | 分发被打乱，重新粘 | 新机器即插即用 |
| NAT 大出口 | 受影响（ip_hash 按 IP 粘） | 不受影响 |
| 定位 | 应急止血贴 | 生产标准答案 |

读法：卷 2 第 9 章的警告在表里兑现——ip_hash 怕 NAT 大出口、怕机器宕机，sticky cookie 同病；两条路都只是过渡。**「不绑机器，绑抽屉」（第 9 章 9.6 的原话）**——session 进 Redis 后，后端变成一群可以随时增减的等价工人，负载均衡随便分、发版随便滚，这才是第 10 章反复强调的「无状态扩容」的地基。

> **SRE 贴士**：session 进 Redis 的那一刻，Redis 的身份就变了——从「丢了能重算的缓存」升级为「丢了有人骂的准生产存储」。这股身份变化要传导到三件事上：持久化必须开（11.3 的 AOF）、监控必须盯（11.5 的体检单 + 第 8 章的告警网）、安全必须上锁（下一节的三件套）。**用 Redis 存什么，决定你要多认真待它**——本章从头到尾都是这句话的不同变奏。

<br />

## 11.7 安全加固三件套：bind / requirepass / 危险命令改名

**这一节解决什么问题：第 5 章给 MariaDB 立过「网络暴露面 + 口令 + 最小权限」的安全清单，Redis 是同一套思路的镜像——而且比数据库更要紧（第 9 章警告过：裸奔的 Redis 是全网扫描器的头号猎物，被扫到就能写文件、塞密钥）。收拢成三件套，上线前打勾。**

| # | 加固项 | 配置 | 挡住谁 |
| --- | --- | --- | --- |
| 1 | 只听本机/内网 | bind 127.0.0.1 ::1 | 公网扫描器直接连不上 |
| 2 | 强口令 | requirepass 一串长随机密码 | 扫到端口也登不进来 |
| 3 | 危险命令改名 | rename-command FLUSHALL "" 等 | 手滑与攻击者的 FLUSHALL/KEYS |

三件套的配置拼起来就是一份最小加固版 redis.conf 片段：

```ini
# /etc/redis/redis.conf 片段：三件套
bind 127.0.0.1 ::1
requirepass 一串长随机密码
rename-command FLUSHALL ""
rename-command FLUSHDB "换成你自己的随机串"
rename-command KEYS "换成你自己的随机串"
```

读法：三行各守一扇门——**bind 管「谁能敲到门」（网络层，对应第 5 章 5.2 的柜门朝向）；requirepass 管「进门要不要钥匙」（口令层，对应 5.4 的口令治理）；rename-command 管「进了门能干什么」（命令层，对应 5.3 的最小权限思想）**。如果确有跨机访问的需求（比如后端和 Redis 不在同一台机器），bind 只绑内网 IP，并在防火墙（卷 1 第 12 章 ufw）上只对可信网段放行 6379——两条一起做，绝不 bind 0.0.0.0 裸奔。

改完重启，验证第一道门——它应该只听本机回环（第 9 章 9.2 节的同款命令，这次带着加固后的眼光看）：

```bash
ss -tlnp | grep 6379
```

```text
LISTEN 0 511 127.0.0.1:6379 0.0.0.0:* users:(("redis-server",pid=5102,fd=6))
```

读法：本地地址一列是 `127.0.0.1:6379`——只听回环，公网摸不到；如果这列出现 `0.0.0.0:6379`，说明 bind 没锁好，回去查配置。第二道门用带密码的 ping 验证（第 9 章的 `redis-cli -a '密码' ping` 应答 PONG），第三道门随便敲一个 FLUSHALL 确认返回 unknown command。

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: ss -tlnp | grep 6379 -->

> **SRE 贴士**：用 -a 参数传密码有个副作用：密码会留在 shell 历史和进程列表里（ps 能看到）。更稳的姿势是交互式进入后敲 `AUTH 你的密码`，或用环境变量 `export REDISCLI_AUTH=你的密码` 再跑 redis-cli——密码不上命令行，这是第 5 章 5.4「口令不落地」的同款纪律。

<br />

<br />

## 11.8 本章小结

- 内存数据库也要落盘：主动重启、意外宕机、迁移搬家都会让 Redis 失忆；而重启后抽屉全空 = 第 10 章崩法二的雪崩——持久化同时是「防丢数据」和「防冷启动」两件事。
- RDB 是定期存档：BGSAVE 用 fork + 写时复制实现「拍照不闭店」，主线程只付一次 fork 的开销；save 规则三条是「或」的梯度（900/1、300/10、60/10000）；恢复快、文件小，代价是最坏丢一个快照周期。SAVE 是主线程亲自写，生产禁用。
- dump.rdb 在 dir + dbfilename 指向的路径（Debian 默认 /var/lib/redis/dump.rdb）；备份沿用第 4 章骨架：cp 走起 + rsync 送异机，趁 BGSAVE 刚完成时复制，LASTSAVE 验新鲜度——同盘备份只是及格线，异机才是底线。
- AOF 是全程录音：每条写命令追加进 appendonly.aof，恢复时重放；appendfsync 三挡是安全换速度的旋钮（always 几乎不丢最慢、everysec 默认甜点最多丢一秒、no 最快不可控）；文件只增不减，靠重写（BGREWRITEAOF / auto-aof-rewrite）按当前内存状态誊清。
- 选型口诀：能重算的用 RDB，丢不起的开 AOF，拿不准就都开；4.0+ 的混合持久化（重写后 AOF = RDB 全量 + 增量命令）兼得两者长处，保持默认开启。
- KEYS * 阻塞生产是单线程的直接代价：遍历所有键期间全店排队；SCAN 用游标分批渐进遍历（游标归零为一轮），日常用 --scan --pattern；「看键」的条件反射从此换成 SCAN/DBSIZE。
- FLUSHALL 无确认无回收站，误删事故的教训是把防呆做成制度：测试/生产分密码分配色、执行前 INFO keyspace 确认实例、rename-command 改名或禁用、恢复预案平时演练。
- 内存管理：maxmemory 划红线（物理内存的 60%~70%），淘汰策略里 allkeys-lru 是缓存首选、volatile-* 一句带过、noeviction 默认但慎用；INFO memory 看体重与水位，INFO stats 的 evicted_keys 持续增长 = 抽屉真的满了，先查漏设 TTL 的键再谈扩容。
- 会话共享完整落地：save_handler + save_path（auth/database=1/timeout）+ gc_maxlifetime + session.name；验证用 --scan 找 sess_ 前缀键；粘性会话是止血贴，共享会话（Redis）才是生产答案——不绑机器，绑抽屉。
- 安全三件套与第 5 章同款思路：bind（柜门朝向）、requirepass（钥匙）、rename-command（最小命令面）；-a 传密码会留在进程列表，用 AUTH 或 REDISCLI_AUTH。

## 11.9 动手练习

1. **动手**：在实验机上完成一次「快照备份—模拟丢失—恢复」闭环：手工造几个键 → `redis-cli BGSAVE` → 用 LASTSAVE 确认落盘 → 再造一个新键（它不会在快照里）→ `systemctl stop redis-server` 后把 dump.rdb 复制回 /var/lib/redis/ 并启动服务 → 用 `--scan` 核对哪些键回来了、哪个没了，写出「RDB 丢窗口」的实测结论。验收标准：记录每步命令与输出，并能指出丢失的那个键为什么注定不在快照里。
2. **概念**：用自己的话回答三个「为什么」，每题用到本章类比：为什么 BGSAVE 期间新写入的数据不会把快照弄脏（写时复制/摄影师）？为什么 appendfsync 的 no 挡「快但不可控」约等于定时炸弹（小票/刷盘）？为什么 KEYS * 一条命令就能让全店打烊而 SCAN 不会（出餐口/游标）？
3. **思考**：接手一台生产 Redis，CONFIG GET 得到：`maxmemory:0`、`maxmemory_policy:noeviction`、`appendonly:no`、且里面存着全站 session。请写一份不超过半页的整改方案，按「风险从高到低」排序说明要改哪几项、每项改完会带来什么新问题（提示：开 AOF 后的磁盘占用与重写、设 maxmemory 后 allkeys-lru 会不会驱逐 session、rename-command 对现有监控脚本的影响），并给出低峰执行顺序。

