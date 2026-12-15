---
title: "第 5 章 容器的数据与网络"
sidebarTitle: "第 5 章 数据与网络"
---

# 第 5 章 容器的数据与网络

> 第 2 章 rm 掉 web 容器时你见过一句话：**rm 删的是容器连同它的可写层**——写过什么、装过什么，一并消失。这句话在本章要升级成两门手艺：其一，把「必须活下去的数据」从集装箱里请出去，住进随船更换、仓库常在的**数据卷**，再学一条可抄的备份一条龙；其二，把一群孤立的箱子接上水电——容器怎么上网、怎么发布端口、容器之间怎么凭名字握手。学完本章，第 6 章 Compose 把 WordPress 加 MariaDB 写成一份 YAML 时，底座就全齐了。

> **本章目标**
> - 能亲手复现「rm 容器即失数据」，并用 cattle not pets 一句话向别人解释这是特性不是缺陷。
> - 会用 volume 三连命令（create/ls/inspect），能逐半读 `-v 宿主:容器:ro`，分清具名卷与匿名卷。
> - 能完成「MariaDB 容器挂卷 → 删容器 → 新容器挂同卷数据还在」的完整实验，并说清 docker rm 与 docker volume rm 的天壤之别。
> - 会用 --rm 挂两卷 tar 打包备份一个数据卷，并知道恢复怎么反向做。
> - 能对照四种网络模式选型，逐半读 `-p 8080:80`，并用自定义 bridge 网络 + 容器名让两个容器互通。

<br />

## 5.1 数据去哪了：可丢弃设计的代价

**这一节解决什么问题：容器一删数据就没——这是缺陷还是特性？哪些数据必须抢救出来、怎么救？**

### 5.1.1 三分钟实验：rm 之后，字条去哪了

用第 3 章 commit 实验的同款动作，这次看「删除之后」：

```bash
docker run -it --name note-taker ubuntu
```

进去后写张字条，然后 exit 下班（主进程退出，容器停）：

```bash
echo "重要数据 2026-12-15" > /root/note.txt
cat /root/note.txt
exit
```

```text
重要数据 2026-12-15
```

<!-- TODO-VERIFY: docker run -it --name note-taker ubuntu 内写 /root/note.txt 后 exit -->

此刻字条还在——容器只是 stopped，start 回去还能读到。真正的失去发生在下一刀：

```bash
docker rm note-taker
docker run -it --name note-taker2 ubuntu
cat /root/note.txt
```

```text
note-taker
cat: /root/note.txt: No such file or directory
```

<!-- TODO-VERIFY: docker rm note-taker 后开新容器 cat /root/note.txt -->

输出怎么读：新容器（注意名字都换成 note-taker2 了）里 cat 直接报 No such file or directory——字条没了，不是被移走了，是**随可写层一起焚毁**。第 2 章 2.4.4 那句「rm 删容器连可写层」到这里变成你亲手确认的事实：**容器的文件系统是为「可丢弃」设计的**。

### 5.1.2 cattle not pets：可丢弃是特性不是缺陷

先泄愤，再讲理。这个行业有一句流传很广的话：**cattle not pets（牲畜而非宠物，把服务器当牲口养而不是当宠物养）**——传统运维把每台服务器当宠物：起名字、单独照顾、生病了花一周治好它；云时代的思路是把服务器当牲畜：个体不重要，坏了直接换一头。容器把这句话推到极致：**容器生来就是用来删除和替换的**——升级 = 删旧箱起新箱，故障 = 弃箱换箱，第 2 章的六态生命周期里 rm 是堂堂正正的一环。

但牲畜逻辑有一个前提不成立：**牲畜可以换，牲畜肚子里的存货不能陪葬**。数据库里的订单、用户上传的文件、程序写的日志——这些东西的生命周期和容器进程完全不同：容器可能一天删十次，数据要活几年。所以正确的设计不是「把数据塞进容器小心伺候」，而是反过来：**数据从一开始就别住在容器里**。

```mermaid
flowchart TD
    A["容器可写层<br/>写在箱子里"] -->|"docker rm<br/>连人带货一起焚毁"| B["数据消失<br/>不可恢复"]
    C["数据卷<br/>独立生命周期"] -->|"挂载进容器使用"| D["容器 1"]
    C -->|"换箱再挂"| E["容器 2"]
    D -->|"rm 只删箱子"| F["卷与数据安然无恙"]
```

读图：两条路线的分岔点在「数据住哪」。住在可写层，rm 即殉葬；住在数据卷，容器只是**挂载（Mount，把一块存储接到目录树上的动作）**它的房客——房客换了一茬又一茬，房子一直在。

### 5.1.3 数据与容器分离原则

把上面的道理立成章法：**数据与容器分离**——有状态的数据（数据库文件、上传文件、需要留存的日志）一律放卷里，容器只负责跑程序。这条原则你在卷 3 第 4 章其实已经学过一半：备份观的第一课就是「数据是唯一不能重来的资产」，mysqldump 备出来的文件要放独立目录、再同步异机——**数据的存放地从来就该和「跑着数据的进程」分开**。容器时代只是把这个道理变得更极端：进程不但和数据不同机、不同目录，甚至**不同生命周期**——进程今天生明天死，数据要活过无数次进程更迭。

卷 0 第 3 章说过 SRE 的底气来自「系统可以从头重建」：程序可以重新构建（第 4 章的菜谱）、配置可以重新声明（卷 2 第 13 章）、机器可以 30 分钟重建（卷 2 第 15 章）——**唯独数据不能重建，只能备份和迁移**。本章的卷，就是让「可随意销毁的容器」和「不可重建的数据」各得其所的那块基石。

> **SRE 贴士**：拿到任何一只正在跑的容器，先问一句「它的数据住在哪」——`docker inspect` 看 Mounts 字段（5.2.3 教你看），什么都没挂的数据库容器等于「存档存在游戏机房」，箱子一出场进度清零。这个问题在接手别人系统时价值千金：容器的配置错了能改，数据的住处错了，出事那天才发现就晚了。

<br />

## 5.2 三种挂载：volume、bind mount 与 tmpfs

**这一节解决什么问题：把数据请出容器有三种住法——Docker 管理的卷、直挂宿主目录、挂内存。各自的脾气是什么？-v 那串冒号怎么读？**

### 5.2.1 三种挂载对照表

先认三个术语：**卷（Volume，由 Docker 统一创建和管理的持久化存储区）**、**绑定挂载（Bind Mount，把宿主机上已有的目录原样接进容器）**、**tmpfs 挂载（Tmpfs Mount，把一块内存当目录挂给容器，不落盘）**。三种住法一张表分清：

| 比较项 | volume（卷） | bind mount（绑定挂载） | tmpfs |
| --- | --- | --- | --- |
| 谁管理 | Docker 引擎 | 你自己（宿主目录） | 内核内存 |
| 存放位置 | /var/lib/docker/volumes/…（data-root 之下） | 宿主任意路径 | 内存（不落盘） |
| 生命周期 | 独立于容器，显式删才消失 | 跟宿主目录走 | 容器停即清空 |
| 可移植 | 好：名字搬家，位置引擎定 | 差：绑死宿主路径 | 无所谓 |
| 适合 | **数据库与一切有状态数据（首选）** | 本地开发（改代码即生效）、配置注入 | 临时敏感数据（口令、一次性票据） |
| 一句话类比 | 码头旁的公共寄存仓——换船不换货 | 把自家车库临时借给集装箱用 | 会客室的白板——散会就擦 |

主线选择顺势定下：**有状态数据一律 volume**——它归 Docker 统一记账、搬家跟着 data-root 走（第 2 章 2.1.3 把 data-root 迁到 /data/docker 的机器，卷也跟着搬进大盘）、不与宿主目录结构纠缠；bind mount 只留给开发场景；tmpfs 记住存在即可。

拿不准时用一张决策图选：

```mermaid
flowchart TD
    A["这份数据要活多久？"] -->|"容器删了就得丢<br/>（临时下载、会话缓存）"| B["tmpfs<br/>内存白板，散会即清"]
    A -->|"要长期活<br/>（数据库、上传文件）"| C["要不要跟宿主目录<br/>直接纠缠？"]
    C -->|"要：开发时改码即生效"| D["bind mount<br/>车库借箱子用"]
    C -->|"不要：生产数据求稳"| E["volume<br/>码头寄存仓（首选）"]
```

读图：三道门按「数据的命」长短排序——命最短的进内存，命最长的进卷；bind mount 卡在中间，靠「是否需要与宿主目录实时同步」这个开发需求来定。生产的数据库、对象存储类数据，闭着眼睛走最右那条路。

### 5.2.2 volume 三连：create / ls / inspect

卷自己就是 Docker 的一等公民，三条命令走完它的户口本：

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
```

示例输出（你的环境会略有不同）：

```text
mydata
DRIVER    VOLUME NAME
local     mydata

[
    {
        "CreatedAt": "2026-12-15T21:30:12+08:00",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/mydata/_data",
        "Name": "mydata",
        "Scope": "local"
    }
]
```

<!-- TODO-VERIFY: docker volume create mydata 后 ls 与 inspect -->

三段读法：create 的回应是卷名，朴素如打卡机；ls 列出全部卷（DRIVER 的 local 表示「就在本机磁盘上」，足够你用一年）；inspect 的关键一行是 **Mountpoint**——这卷货在宿主机上的真实地址 `/var/lib/docker/volumes/mydata/_data`。注意这个地址以 /var/lib/docker 打头：第 2 章把 data-root 迁到 /data/docker 的机器上，这里会如实变成 /data/docker/volumes/…——**卷跟着 data-root 搬家**，这也是 volume 可移植性好的直观体现。日常工作里你几乎不需要直接碰这个宿主路径（Docker 全权代管），但知道「货到底放在哪」，磁盘排查时心里有底。

### 5.2.3 -v 语法逐半读：宿主:容器:ro

挂载的语法全在一个 `-v` 参数里，用冒号分成两到三半：

```bash
docker run -d --name web1 -v mydata:/var/lib/data nginx
docker run -d --name web2 -v /opt/site:/usr/share/nginx/html:ro nginx
```

逐半拆：

- **第一半·宿主侧**：写卷名（mydata）就是 volume 挂载——名字由 Docker 解析到 Mountpoint；写**以 / 开头的路径**（/opt/site）就是 bind mount——直挂宿主目录。这是两种挂载在同一参数里的分水岭：**开头有没有 /**。
- **第二半·容器侧**：数据在容器里**从哪个目录出现**。数据库镜像约定俗成 /var/lib/mysql（MariaDB 的数据目录，卷 3 第 3 章的老朋友），nginx 约定 /usr/share/nginx/html——挂错位置等于把货卸错了码头，程序找不到。
- **第三半·权限（可省略）**：`:ro`（read-only，只读）让容器只能读不能写；不写默认 `:rw` 读写。给「容器只该读」的数据（配置文件、静态页面）加 :ro，是卷 3 第 5 章「最小权限」的存储版。

具名与匿名还有一层讲究：`-v mydata:/x` 用了**具名卷（Named Volume，你起过名的卷）**，ls 里看得见、管理得了；而 Dockerfile 里 `VOLUME /data` 或 run 时只写 `-v /data` 会生成**匿名卷（Anonymous Volume，一串随机哈希当名字）**——用完难对账、残留难清理，生产清单里一律用具名卷，名字起得像变量名一样见名知义。

匿名卷长什么样，看一眼加深印象：

```bash
docker run --rm -v /dump ubuntu ls /dump
docker volume ls
```

示例输出（你的环境会略有不同）：

```text
DRIVER    VOLUME NAME
local     9f3c1e7a5d2b4f8e0a1c3d5e7f9a1b3c5d7e9f1a3b5c7d9e
local     mydata
```

<!-- TODO-VERIFY: 只写 -v /dump 的匿名卷在 volume ls 里的样子 -->

读法：第一半只有容器路径、没有名字，Docker 只好现场发一串哈希当户名——这只卷容器退场后就成了无主孤魂，全靠 volume prune 收容清理。对比第二行 mydata，具名卷一眼可知「谁在用、干什么用」。清单纪律就一条：**要么不挂，挂就具名**。

> **警告**：bind mount 有个新手必踩的**UID 错位坑**。容器里进程的身份由镜像决定（比如 nginx 容器的文件属主是 uid 101 的 nginx 用户，第 4 章 4.3.3 刚见过），而宿主目录的属主是你宿主机上的用户——两边 UID 对不上时（卷 1 第 6 章说过：**UID 才是硬通货，用户名只是皮**），容器里的进程对着挂进来的目录「看得到写不进」，Permission denied 报得莫名其妙。解法三条路：把宿主目录 chown 成容器内进程的 UID；构建时 COPY --chown 对齐；或者干脆回归 volume（Docker 建卷时的权限由引擎协调，坑少得多）。生产环境挂 bind mount 前先在实验室把 UID 账算清。

> **SRE 贴士**：给容器挂任何东西之后，用 `docker inspect --format '{{json .Mounts}}' 容器名 | python3 -m json.tool`（或直接 docker inspect 看 Mounts 段）核对一遍「Type、Source、Destination、RW」四个字段——Type 是 volume 还是 bind、Source 指向哪、挂到容器哪里、读写还是只读。这四行就是挂载的体检单，5.7 节排障还会回来用它。

<br />

## 5.3 数据库容器，务必挂卷

**这一节解决什么问题：为什么数据库容器不挂卷等于裸奔？「删容器数据还在」怎么做出来、怎么验证？**

### 5.3.1 不挂卷的 MariaDB，活不过一次 rm

数据库是「数据与容器分离」的头号适用对象。回想卷 3 第 3 章：MariaDB 的一切家当都在数据目录 /var/lib/mysql 里——建库建表、账号权限、InnoDB 的账本全在那。容器里的 MariaDB 同样往 /var/lib/mysql 写，而这正是**可写层**的地盘：不挂卷的数据库容器，rm 即失忆，重启 docker 服务都可能带出一堆半初始化的悬案。所以规矩只有一条：**数据库容器必须挂卷，卷必须具名**。

容器起来的头几秒正好看得清「初始化」这件事——看它的日志：

```bash
docker logs wpdb 2>&1 | head -n 6
```

示例输出（你的环境会略有不同）：

```text
Initializing database files
Database files initialized
Initializing database 'labdb'
Starting mariadbd
2026-12-15 21:41:02 0 [Note] mariadbd: ready for connections.
Version: '11.8.x-MariaDB'  socket: '/run/mysqld/mysqld.sock'
```

<!-- TODO-VERIFY: docker logs wpdb 观察首次初始化过程 -->

读法：`Initializing database files` 就是 MariaDB 在把空卷初始化成数据目录——干活的正是卷 3 第 3 章那位老熟人（mysql_install_db 的容器版动作），只是这次账本落进卷里而非可写层。这段日志还有个实用推论：**初始化只在卷为空时发生一次**——5.3.3 重开容器时秒级就绪，就是因为它检测到卷里已有数据、直接跳过了初始化。哪天你想「重置数据库」，删卷即可让它重新初始化——但那正是 5.3.3 警告里的删数据级操作。

### 5.3.2 挂卷实验：MariaDB + 具名卷

两步走。先建卷，再起容器（环境变量传口令是 MariaDB 官方镜像的约定，口令先当临时脚手架用，第 6 章 6.6 节讲它的正确放法）：

```bash
docker volume create wpdb_data
docker run -d --name wpdb \
  -e MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  -e MARIADB_DATABASE=labdb \
  -v wpdb_data:/var/lib/mysql \
  mariadb:11.8
```

```text
3f8a1c2d4e5b6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a
```

<!-- TODO-VERIFY: docker volume create wpdb_data 与 docker run -d --name wpdb -v wpdb_data:/var/lib/mysql mariadb:11.8 -->

读法：`-v wpdb_data:/var/lib/mysql` 把具名卷接到数据库的数据目录——容器里 MariaDB 以为自己在往本地磁盘写，实际每一笔都落在卷里。等十几秒让数据库完成首次初始化（首次启动要把空卷初始化成数据目录，日志里有一串 Initializing 动静），然后往里放点值钱货：

```bash
docker exec -it wpdb mariadb -uroot -p'Root_2026!Demo' labdb \
  -e "CREATE TABLE notes (id INT PRIMARY KEY AUTO_INCREMENT, body VARCHAR(100));
      INSERT INTO notes (body) VALUES ('容器卷实验存档');"
```

```text
（成功时静默，无输出）
```

<!-- TODO-VERIFY: docker exec wpdb mariadb 建表并插一行 -->

静默即成功（卷 3 第 4 章的 Unix 传统）。这张一行的小表，就是接下来的「存档验证物」。

### 5.3.3 删容器重开：数据还在吗

本章的高光时刻。把容器整个删掉——**不碰卷**——再用同一个卷起新容器：

```bash
docker rm -f wpdb
docker run -d --name wpdb2 \
  -e MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  -v wpdb_data:/var/lib/mysql \
  mariadb:11.8
```

```text
wpdb
7c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d
```

<!-- TODO-VERIFY: docker rm -f wpdb 后用同名卷起新容器 wpdb2 -->

新容器换了名字（wpdb2）、换了可写层、换了进程，唯一不变的是那行 `-v wpdb_data:/var/lib/mysql`——**同一卷，重新挂**。等它初始化完成（这次是秒级：数据目录已有内容，MariaDB 检测到后跳过初始化直接开库），进去验货：

```bash
docker exec wpdb2 mariadb -uroot -p'Root_2026!Demo' labdb \
  -e "SELECT * FROM notes;"
```

示例输出（你的环境会略有不同）：

```text
+----+-----------------------+
| id | body                  |
+----+-----------------------+
|  1 | 容器卷实验存档         |
+----+-----------------------+
```

<!-- TODO-VERIFY: docker exec wpdb2 mariadb SELECT * FROM notes -->

**容器换了一代，数据一行没少。**刚才发生的完整故事线：

```mermaid
flowchart LR
    A["容器 wpdb<br/>可写层 + 挂载卷"] -->|"docker rm -f<br/>可写层焚毁"| B["卷 wpdb_data<br/>数据原地不动"]
    B -->|"新容器挂同卷"| C["容器 wpdb2<br/>数据满血承接"]
    C -->|"SELECT 验货"| D["一行没少"]
```

读图：rm 焚毁的只有中间那只箱子；卷是码头寄存仓，仓里的货不跟船走。这就是 5.1.3 分离原则的实证版——从此你的数据库容器可以随便删、随便换版本、随便重建，只要卷在，数据就在。

实验收尾别急着清场：`docker rm -f wpdb2` 删容器，**卷先留着**——下一节备份的就是它。清理卷是单独的动作：

```bash
docker volume rm wpdb_data
```

> **警告**：`docker volume rm`（以及第 6 章会见的 `docker compose down -v`）是**删数据级操作**，与 rm 容器差着一个量级——容器删了能按菜谱重建，卷删了就是卷 3 第 4 章那句「丢起来只要一秒」。删卷前三问：卷里还有谁在用（`docker ps -a --filter volume=卷名` 查挂载它的容器）、最近备份在哪（5.4 节）、删错有没有救。生产环境删卷要走变更单，跟删库同等待遇。

> **SRE 贴士**：卷也是要占磁盘的住户，月底对账用 `docker system df`（第 3 章 3.2.4）的 Local Volumes 一行，`docker volume ls -q | xargs docker volume inspect --format '{{.Name}} {{.Mountpoint}}'` 逐个点名。僵尸卷（没有任何容器引用的匿名卷）用 `docker volume prune` 集中清理——但和 5.3.3 的警告同理，prune 前先确认没有「暂时下线、数据还值钱」的卷混在里面。

<br />

## 5.4 备份卷一条龙：--rm 挂两卷打包

**这一节解决什么问题：卷里的数据怎么备份？有没有一条命令能直接抄进值班手册？**

### 5.4.1 一条命令打包卷

思路很巧：**起一只一次性小容器，同时挂两个「卷」——要备份的数据卷挂只读，宿主机目录挂可写，用 tar 把前者塞进后者**。完整可抄命令（接 5.3 的 wpdb_data）：

```bash
mkdir -p /data/backup/volumes
docker run --rm \
  -v wpdb_data:/source:ro \
  -v /data/backup/volumes:/backup \
  alpine tar czf /backup/wpdb_data-$(date +%F).tar.gz -C /source .
```

命令三段式读法：

- `--rm`：一次性容器，跑完即走（第 2 章 2.4.5 的规矩，不留 ps -a 坟场）——备份工具用完就扔，天经地义；
- 两行 `-v`：wpdb_data 挂到 /source 且 **:ro 只读**——备份进程对数据「只看不摸」，杜绝备份动作本身弄脏数据；/data/backup/volumes 是宿主机目录（bind mount 挂成 /backup，可写）——成品落这里；
- `alpine tar czf ...`：用最小的 alpine 镜像跑 tar，`czf` 打包压缩（卷 1 第 16 章的 tar 功底原样适用），`-C /source .` 表示「进到数据目录里打包它的内容」——解出来的就是数据目录的完整镜像。

`$(date +%F)` 的日期命名与 gzip 压缩，与卷 3 第 4 章 mysqldump 备份的命名法一脉相承；成品文件验一道指纹再归档：

```bash
ls -lh /data/backup/volumes/
sha256sum /data/backup/volumes/wpdb_data-2026-12-15.tar.gz
```

示例输出（你的环境会略有不同）：

```text
-rw-r--r-- 1 root root 205K Dec 15 21:52 wpdb_data-2026-12-15.tar.gz
a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2  /data/backup/volumes/wpdb_data-2026-12-15.tar.gz
```

<!-- TODO-VERIFY: --rm 挂两卷 tar 打包 wpdb_data 后 ls 与 sha256sum -->

> **SRE 贴士（生产 vs 实验室）**：卷的 tar 备份是「文件系统级」的快照，胜在快而全；但它**不能替代逻辑备份**——卷 3 第 4 章的对照表在这里原样生效：数据库热着的时候直接 tar 数据目录，可能拷到「写了一半的账本」（InnoDB 文件间互相引用，拷贝瞬间并不一致）。生产上正解是两条腿：日常用 mariadb-dump 逻辑备份为主（库在运行也能拿到一致快照），tar 卷备份用于停机窗口或文件型数据。备份前先 `docker stop` 数据库容器再打 tar 的「冷备」组合，是小库最稳妥的土办法。

### 5.4.2 恢复：把戏倒着演

恢复就是把打包倒过来——新卷挂可写、tar 解包进去：

```bash
docker volume create wpdb_restore
docker run --rm \
  -v wpdb_restore:/target \
  -v /data/backup/volumes:/backup:ro \
  alpine tar xzf /backup/wpdb_data-2026-12-15.tar.gz -C /target
```

`xzf` 解包、`-C /target` 解到新卷里，随后起新容器挂 wpdb_restore 验数据（与 5.3.3 同款 SELECT 流程）。细节不再展开，但卷 3 第 4 章的铁律必须原样搬进容器时代：**没验证过恢复的备份等于没有备份**——tar 包好不好使，演练一次才知道；恢复演练的 checklist 思想，在卷上照用。

两种备份的分工收成一张表，值班手册里各归各位：

| | tar 卷备份（本节） | mariadb-dump 逻辑备份（卷 3 第 4 章） |
| --- | --- | --- |
| 备的是什么 | 卷的文件系统快照 | 数据库内容的 SQL 文本 |
| 一致性 | 热备有风险，冷备（先 stop）才稳 | --single-transaction 在线一致性快照 |
| 粒度 | 整卷一锅端 | 库/表级灵活 |
| 恢复速度 | 解包即得 | 重放 SQL，慢于文件级 |
| 适用 | 停机窗口、文件型数据、整卷迁移 | 日常主备份、跨版本恢复 |

实践配比沿用卷 3 第 4 章的结论：**逻辑备份当日常主力，tar 当冷备与迁移补充**，两者都要定期演练恢复。

<br />

## 5.5 网络专段：容器怎么上网、怎么被访问

**这一节解决什么问题：容器里能 curl 通外网吗？-p 8080:80 到底接的是哪两根线？容器的 IP 是谁的 IP？**

### 5.5.1 四种网络模式对照表

容器联网的第一道岔路是**网络模式（Network Mode，容器接进哪种网络世界）**，docker run 的 --network 参数四选一：

| 模式 | 一句话定位 | 网络身份 | 适合 |
| --- | --- | --- | --- |
| bridge（默认） | 箱子接进码头自己的内网 | 独立 IP（172.17.x 等内网段） | 绝大多数场景，本章主角 |
| host | 箱子直接用宿主机的网络栈 | 与宿主同 IP 同端口 | 追求极致网络性能的特殊场景 |
| none | 断网监禁 | 只有 lo 回环 | 安全要求极高的离线任务 |
| macvlan | 箱子在局域网里领一张独立「门牌」 | 与宿主同网段的独立 MAC/IP | 老系统直连物理网段的过渡方案 |

主线只精学 bridge（默认值，不写 --network 就是它），host 的风险 5.7.3 一句带过，none 与 macvlan 知道存在即可。

后三种各配一个场景感：host 是「箱子拆了墙直接并入主机」——nginx 容器用它时，宿主机上直接就是 80 端口在听，没有中间商；none 是「关禁闭」——起一只只做计算或跑一次性脚本的容器，网络面彻底归零，攻击面跟着归零（第 8 章会喜欢这个选项）；macvlan 是「给箱子在局域网上办一张正式工牌」——它以自己的 MAC/IP 出现在物理网络里，路由器和交换机都把它当一台真机，适合「老系统必须按 IP 直连、又不想动网络架构」的过渡局。日常九成以上的容器，bridge 一个模式走天下。

### 5.5.2 默认 bridge 与 -p 逐半读

第 2 章 2.5.1 起过 nginx 容器，当时 PORTS 列只有 `80/tcp`——那是镜像 EXPOSE 的挂牌；真正把门开到宿主机，靠的是**端口发布（Port Publishing，把宿主机端口接到容器端口的映射）**：

```bash
docker run -d --name myweb -p 8080:80 my-site:1.0
docker ps
```

示例输出（你的环境会略有不同）：

```text
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                    NAMES
e5f6a7b8c9d0   my-site:1.0   "/docker-entrypoint.…"   8 seconds ago   Up 7 seconds   0.0.0.0:8080->80/tcp     myweb
```

<!-- TODO-VERIFY: docker run -d -p 8080:80 my-site:1.0 后 docker ps 看 PORTS 列 -->

`-p 8080:80` 逐半读（方向别记反）：**冒号前是宿主机端口，冒号后是容器端口**——外部流量敲宿主机的 8080，被转发到容器内的 80 出餐口。docker ps 的 PORTS 列用箭头把它画了出来：`0.0.0.0:8080->80/tcp`——0.0.0.0 表示宿主机所有网卡的 8080 都接客（只想绑特定网卡写 `-p 127.0.0.1:8080:80`），箭头右边是容器侧。这套「一个门牌接一根线」的手感，你在卷 1 第 12 章配宿主机端口、卷 2 第 8 章配 nginx 监听端口时已经练过——只是这次接线的两端，一头在宿主机，一头在集装箱里。

两个顺手开关：宿主端口**可以挑**（只要没被占——先用 `ss -ltnp` 查一眼，卷 1 第 12 章的查口诀），比如 `-p 8081:80`；`-p` 换成大写 `-P` 则把镜像 EXPOSE 过的口全部**随机映射**到宿主高位端口，`docker ps` 一看便知分到了哪几个——多容器同时跑、懒得挑端口时省心。

「没被占」三个字值得亲眼看一次失败——book 的宿主机 80 端口被 nginx 站点占着（卷 1 第 17 章的成果），偏要往 80 上撞：

```bash
docker run --rm -p 80:80 my-site:1.0
```

示例输出（你的环境会略有不同）：

```text
docker: Error response from daemon: driver failed programming external connectivity
on endpoint cranky_curie: Bind for 0.0.0.0:80 failed: port is already allocated.
```

<!-- TODO-VERIFY: docker run -p 80:80 撞宿主机已占端口看报错 -->

读法：daemon 直说 **port is already allocated**——宿主 80 已经被宿主自己的 nginx 占了，第二家开不进来。这不是 bug 是门牌规则：一个端口一个门牌，先到先得。处理顺序也固定：`ss -ltnp | grep :80` 看谁占着（卷 1 第 12 章手法）→ 换个宿主端口（-p 8081:80）或者想清楚「这端口该谁用」。容器和宿主进程抢端口，是第一次给容器配网时最常撞上的墙。

> **SRE 贴士**：给容器挑宿主端口养成「先查后占」的习惯——`ss -ltnp` 扫一眼目标端口，没人用再 -p。团队内还可以立一张**端口分配表**（哪个项目用 8080～8089 哪段），就像卷 1 第 12 章给服务规划端口一样：宿主机上的端口是稀缺门牌，随手乱占的债，迟早由半夜排障的你来还。

读一遍底下这张原理图，bridge 模式的全貌就有了：

```mermaid
flowchart LR
    U["外部客户端"] -->|"访问宿主 8080"| H["宿主机<br/>eth0"]
    H -->|"-p 端口发布"| B["docker0 网桥<br/>172.17.0.1"]
    B -->|"容器内网 172.17.x.x"| C["容器 myweb<br/>80 出餐口"]
    C -->|"出站访问外网"| B
```

读图：docker0 是 Docker 装好后自建的网桥（book 的 `ip addr` 里就有它，172.17.0.1/16），每只 bridge 容器都挂在这座桥上领一个 172.17.x.x 的**宿主内网 IP**——这个 IP 外部世界**摸不到**，外网进来的唯一正门就是 -p 发布（或 5.6 节讲的宿主机反代）。反过来，容器访问外网走同一条桥出宿主机，天然畅通。

<br />

## 5.6 容器互联：让箱子互相找到

**这一节解决什么问题：两组容器要配合干活（应用连数据库），互相怎么找到对方？写死 IP 行不行？有没有更体面的办法？**

### 5.6.1 自定义 bridge：给项目一个专属园区

默认 bridge 能用，但有个硬伤：容器之间只能**靠 IP 互相访问**，而容器 IP 是启动时按顺序分配的——先起谁谁拿小号，重启一轮顺序一变，全员换号。把 IP 写进应用配置？那就是把「换号即断线」写进了生产。

体面的办法是给一组容器建一个**用户自定义 bridge 网络（User-defined Bridge，docker network create 建出来的专属内网）**：

```bash
docker network create labnet
docker network ls
```

示例输出（你的环境会略有不同）：

```text
labnet
NETWORK ID     NAME      DRIVER    SCOPE
3a9c1e7d5f2b   labnet    bridge    local
1f0a2b3c4d5e   bridge    bridge    local
```

<!-- TODO-VERIFY: docker network create labnet 与 docker network ls -->

起容器时挂进去：`docker run -d --network labnet ...`。默认 bridge 与自定义 bridge 的差距一张表看清：

| 比较项 | 默认 bridge | 自定义 bridge |
| --- | --- | --- |
| 容器互访凭据 | 只认 IP | **容器名即域名** |
| IP 稳定性 | 重启换号 | 换号也无妨——名字不变 |
| 进出网络 | 出生即定，中途难改 | `docker network connect/disconnect` 随时进出 |
| 按项目隔离 | 全挤一条公共马路 | 一项目一网，互不相扰 |

用类比收拢：默认 bridge 是码头的**公共马路**，人人只有一串车牌号；自定义 bridge 是**封闭园区**——进门登记名字、园区配内线电话，喊人喊名字，谁管你车牌几号。本卷第 6 章 Compose 清单里的 `wpnet` 网络、服务名互通，走的就是园区这一套。

### 5.6.2 容器名即 DNS：园区内线电话

做一遍实验眼见为实——数据库在园里，客户端用名字敲门：

```bash
docker network create labnet
docker run -d --name wpdb --network labnet \
  -e MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  -v wpdb_data:/var/lib/mysql \
  mariadb:11.8
docker run --rm --network labnet alpine ping -c 2 wpdb
```

示例输出（你的环境会略有不同）：

```text
PING wpdb (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.089 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.102 ms

--- wpdb ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
```

<!-- TODO-VERIFY: 同一自定义网络内 alpine ping wpdb 容器名 -->

看第一行：`PING wpdb (172.18.0.2)`——你只报了名字 **wpdb**，ping 却拿到了 IP。翻译官是谁？是 Docker 的**嵌入式 DNS（Embedded DNS，Docker 内置于自定义网络的容器名解析服务）**：每个自定义网络里，引擎悄悄替所有住户维护一本「名字 ↔ IP」的电话簿——容器入园即登记、离园即销号，重启换号自动更新。你从没配过 DNS 服务器，名字却能通——**内线电话是园区自带的**。

再看 IP：172.18.0.2——不在 docker0 的 172.17 段，因为自定义网络有自己的网桥（book 上 `ip addr` 里那个 172.18.0.1/16 的 br-xxx 就是）。亲手查它：

```bash
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' wpdb
```

```text
172.18.0.2
```

<!-- TODO-VERIFY: docker inspect --format 查看 wpdb 的 IPAddress -->

读法与定性（回扣 5.5.2 的图）：**容器 IP 全是宿主内网的 172.17.x / 172.18.x 私有地址**——外部世界路由不到，想从外面访问必须走 -p 发布；而集群内部互访，正该走容器名。这个「外部入口收敛、内部名字互通」的格局，你卷 2 第 8 章在 nginx 反代上见过同款：公网入口只有 443 一个，后面服务全在内网靠主机名互访——**容器网络就是反代思想的内网复刻**，K8s 时代它会长成 Service（本卷第 12 章）。

名字的稳定性值得再压一层测——把数据库删了重起，IP 大概率换号，看名字还认不认：

```bash
docker rm -f wpdb
docker run -d --name wpdb --network labnet \
  -e MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  -v wpdb_data:/var/lib/mysql \
  mariadb:11.8
docker run --rm --network labnet alpine ping -c 2 wpdb
```

示例输出（你的环境会略有不同）：

```text
PING wpdb (172.18.0.3): 56 data bytes
64 bytes from 172.18.0.3: seq=0 ttl=64 time=0.094 ms
2 packets transmitted, 2 packets received, 0% packet loss
```

<!-- TODO-VERIFY: rm 后重起 wpdb 再按容器名 ping 观察 IP 变化 -->

读法：IP 从 .2 变成了 .3（分号重新排队了），但 `PING wpdb (...)` 依然一击即中——**电话簿跟着名字走，不跟 IP 走**。这就是 5.6.1 表格里「换号也无妨，名字不变」的实证：应用配置里写的是 wpdb，底下的 IP 随便漂。

```mermaid
flowchart TD
    A["应用容器<br/>app"] -->|"ping/连接 wpdb<br/>嵌入式 DNS 翻译"| B["wpdb 容器<br/>172.18.0.2"]
    U["外部用户"] -->|"-p 8080:80<br/>唯一正门"| C["宿主机"]
    C --> A
    B -.->|"不写 ports<br/>不暴露宿主"| X["外部直连 ❌"]
```

读图：两条流量原则——**东西向**（容器互访）走园区内线（容器名 + DNS），**南北向**（外部进出）走宿主机唯一正门（-p 或反代）。所以数据库容器的标准姿势是：**进自定义网络、不写 -p**——对外零暴露，对内凭名字可达（第 8 章容器安全会再拉一遍这张清单）。

> **SRE 贴士**：任何配置文件里出现 172.17.x、172.18.x 这样的容器 IP，都当成坏味道清掉——IP 是分配产物，名字才是契约。应用连数据库写 `DB_HOST=wpdb`，第 6 章 Compose 里写 `WORDPRESS_DB_HOST=wpdb`，到了 K8s 写 Service 名——同一个习惯从单机用到集群，一次养成终身受用。

### 5.6.3 本章实验串成一条链，下一章见

把 5.3 到 5.6 的动作连起来看，你已经用手工方式搭出了一套双容器协作的最小系统：建网络（labnet）→ 建卷（wpdb_data）→ 起数据库（挂卷、入网、不写 -p）→ 起应用（同网、凭容器名连库）→ 备份（--rm 挂两卷打包）。五步、两条 docker run、十几行参数——卷 3 第 14 章手工搭 WordPress 那套六阶段的既视感扑面而来，对吧？同样的问题也会如期而至：**参数记不住、顺序靠运气、配置没文档**。第 6 章 Docker Compose 的任务，就是把这条链上的每一环写进一份 YAML——网络声明一句、卷声明一句、服务名互通自动生效，`docker compose up -d` 一条命令整体起航。本章的每一个手工动作，到时候都在 YAML 里有一个对应字段；现在把手艺练熟，下一章就是把它们「翻译」成声明。

<br />

## 5.7 网络小排障：三个高频坑

**这一节解决什么问题：容器 ping 不通彼此、上不了外网——先查哪三样？host 模式什么时候能用、什么时候是坑？**

### 5.7.1 容器间 ping 不通

按命中率从高到低查三样：

- **不在同一网络**——最常见的坑：一只在默认 bridge、一只在 labnet（或者两只各在一个自定义网），园区不同，内线当然不通。`docker network inspect labnet` 看 Containers 段的住户名单，缺谁补谁（`docker network connect labnet 容器名` 可给已起的容器中途入网）。
- **镜像里压根没有 ping**——精简镜像（debian slim、多数 python 镜像）不带 ping，报错是 `ping: command not found` 而不是超时，别误判成网络断。装一下再测（`apt-get update && apt-get install -y iputils-ping`），或者换 alpine（busybox 自带 ping）当测试员。
- **名字拼错或拼写大小写**——嵌入式 DNS 严格按容器名匹配，`wpdb_` 和 `wpdb` 是两个住户；报错 `bad address` 就是电话簿里查无此人。

### 5.7.2 容器访问外网不通

先记住容器出站的路径（5.5.2 的图）：容器 → docker0 网桥 → 宿主机 → 外网。断点按顺序排查：

- **DNS 先行**：容器内 `getent hosts deb.debian.org`（book 宿主机上这条是通的，真机验证过）——解析失败多半是内网 DNS 环境限制，容器的 /etc/resolv.conf 默认继承宿主机，宿主解析不了容器同样白搭；
- **再试裸 IP**：`docker run --rm alpine ping -c 2 1.1.1.1`——IP 通而域名不通，锁死 DNS；两者都不通，往下查网桥；
- **防火墙与转发**：宿主机 ufw/iptables 若拦了 docker0 的转发（FORWARD 链，卷 1 第 16 章的防火墙知识），容器出站全断；企业内网有代理的，还要给容器传 HTTP_PROXY 环境变量——apt、pip 在容器里都认它。

这套「DNS → 裸 IP → 网桥」的分段定位，和卷 2 排网络故障「先 ping 网关、再 ping 公网、再查解析」是同一棵排障树——容器只是把「网关」换成了 172.17.0.1。

```mermaid
flowchart TD
    Q["容器连不上，症状是哪种？"] -->|"容器 ↔ 容器不通"| A["network inspect<br/>看双方是否同网"]
    Q -->|"容器 → 外网不通"| B["DNS：getent 域名"]
    A --> A1["同网？查容器名拼写<br/>与 ping 工具是否存在"]
    B --> B1["解析通？再 ping 1.1.1.1<br/>验裸 IP 出站"]
    B1 --> B2["都不通？查 docker0 转发<br/>与宿主防火墙/代理"]
```

读图：先按「谁连不上谁」分岔——东西向问题查园区（网络与名字），南北向问题查出口（DNS → 裸 IP → 网桥），每条线最多三步，全程命令都在本节。

### 5.7.3 --network host 的适用与风险

host 模式一句话：**容器直接穿宿主机的网络栈**——没有 docker0、没有端口映射，容器开的端口就是宿主机的端口，性能损耗最小。适用场景很窄：对网络吞吐极致敏感的本机工具类容器；风险则很直白：**网络隔离整个放弃**——容器与宿主、容器与容器在网络上不再有边界，端口冲突要自己管，公网机器上「容器被攻破 = 网络层裸奔」（第 8 章的安全账）。新手阶段守住一条：**默认 bridge / 自定义 bridge 够用，host 非必要不启用**。

> **警告**：bind mount 的另一条红线——**别把宿主机敏感目录挂进容器**。`/var/run/docker.sock` 挂进去约等于把宿主机 root 交给容器（第 2 章 2.2.4 的 docker 组警告，第 8 章整章展开）；/etc、~/.ssh、各类凭据目录同理——容器里跑的代码一旦被攻破，挂进去什么就丢什么。确有需要挂配置类目录的，遵守两条：路径最小化（只挂需要的那个文件，不挂整目录）、一律加 `:ro` 只读。

> **SRE 贴士**：把本章的排障动作固化成一张口袋卡——**存储线**：inspect 看 Mounts 四字段 → volume ls 对账 → prune 前三问；**网络线**：network inspect 看住户 → ping 容器名验 DNS → ping 172.17.0.1 验网桥 → ping 1.1.1.1 验出站。两条线各五分钟，能定位本章九成的「突然不通」。排障日志照卷 2 的老规矩留痕：现象、命令、结论三行齐全，下次同类故障直接翻旧账。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| rm 即失数据 | 容器文件系统为可丢弃而设计（cattle not pets）；可写层随 rm 焚毁——亲手验证过 |
| 数据与容器分离 | 有状态数据住卷，容器只跑程序；数据的生命周期独立于进程（回扣卷 3 第 4 章备份观） |
| 三种挂载 | volume（Docker 管、首选）/ bind mount（宿主目录直挂、开发用）/ tmpfs（内存临时、敏感一次性数据） |
| volume 三连 | create / ls / inspect；Mountpoint 指向 /var/lib/docker/volumes/…（随 data-root 搬家） |
| -v 逐半读 | 宿主:容器:ro；第一半以 / 开头是 bind、是名字是 volume；容器侧路径按镜像约定；:ro 最小权限 |
| 具名 vs 匿名卷 | 清单里一律具名、见名知义；匿名卷难对账，volume prune 清理前先确认 |
| 数据库容器铁律 | 必须挂具名卷（-v wpdb_data:/var/lib/mysql）；删容器数据还在，docker volume rm 才是删数据 |
| 卷备份一条龙 | --rm 一次性容器挂两卷：数据卷 :ro + 宿主目录可写，tar czf 打包；恢复倒着演；逻辑备份仍是主力（卷 3 第 4 章） |
| 网络四模式 | bridge（默认、主角）/ host（穿宿主栈、慎用）/ none（断网监禁）/ macvlan（独立门牌） |
| -p 逐半读 | 宿主端口:容器端口；PORTS 列 0.0.0.0:8080->80/tcp；-P 随机映射 EXPOSE 过的口 |
| 容器 IP | 172.17.x/172.18.x 宿主内网私有段，外部摸不到；外部访问必经 -p 或反代（卷 2 第 8 章思想） |
| 自定义 bridge | docker network create + --network；connect/disconnect 随时进出；一项目一网 |
| 嵌入式 DNS | 自定义网络内容器名即域名（园区内线电话）；Compose 服务名互通的原理底座（第 6 章） |
| 高频坑 | 不同网、无 ping 工具、名字拼错；出站排查 DNS → 裸 IP → 网桥/防火墙 |
| host 模式 | 性能极好、隔离为零；非必要不启用，公网机器尤其慎 |

下一章把本章的「手工起两只容器」收进一份 YAML：Docker Compose——卷、网络、容器名互通全部声明式落盘，一条命令整体起停。

---

## 动手练习

**练习 1（卷的全生命周期）**：不翻正文，只看提示词完成一轮：建具名卷 filedata → 起 ubuntu 容器挂卷写入一个文件 → rm 容器 → 新容器挂同卷读出文件 → 按 5.4 打 tar 备份 → 建新卷恢复并再验一次。把每步命令和关键输出记成一份「卷生命周期」卡片，最后回答：哪一步删的是容器、哪一步删的才是数据？

**练习 2（端口映射与随机发布）**：用第 4 章的 my-site:1.0 完成：`-p 8081:80` 起容器，宿主机 `ss -ltnp | grep 8081` 验证监听、`docker port` 看映射、curl 验货；改用 `-P` 重起一次，从 `docker ps` 的 PORTS 列读出随机分配的宿主端口并 curl 验货。回答：PORTS 列 `0.0.0.0:32768->80/tcp` 怎么逐半读？为什么数据库容器反而不该写任何 -p？

**练习 3（组网与断网排查）**：建 net-a、net-b 两个自定义网络；起 alpine 容器 c1 进 net-a、c2 进 net-b，从 c1 `ping c2` 记录现象；再起 c3 进 net-a，从 c1 `ping c3` 对比；最后把 c2 connect 进 net-a 再 ping 一次。把三次实验写成三句结论，并说明嵌入式 DNS 在其中哪一步开始生效。

> **参考答案**：
> 1. rm 容器只删可写层，数据在卷里原地不动；只有 `docker volume rm filedata` 才是删数据。备份：`docker run --rm -v filedata:/source:ro -v /data/backup/volumes:/backup alpine tar czf /backup/filedata-$(date +%F).tar.gz -C /source .`；恢复建新卷后把 `czf` 换 `xzf`、`/source` 换 `/target` 解包，再挂新容器验证。
> 2. `0.0.0.0:32768->80/tcp` 读作「宿主机所有网卡的 32768 → 容器 80」；-P 随机映射只作用于镜像 EXPOSE 声明过的端口。数据库容器不写 -p 是最小暴露面：它只需要被同一自定义网络里的应用凭容器名访问，对宿主机和公网零开洞（第 8 章的安全清单同款）。
> 3. c1 ping c2 超时（不同园区、内线不通）；c1 ping c3 通（同网，嵌入式 DNS 把 c3 翻译成 IP——DNS 从这一步开始生效）；c2 connect 进 net-a 后三只互通，且此后 c2 与 c1 互 ping 走的都是容器名。结论三句：同网才通、名字即地址、connect 可中途入网。

