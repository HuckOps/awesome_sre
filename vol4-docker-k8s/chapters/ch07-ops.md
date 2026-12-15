---
title: "第 7 章 容器的日志、监控与资源限制"
sidebarTitle: "第 7 章 容器运维"
---

# 第 7 章 容器的日志、监控与资源限制

> 第 6 章的栈一键起飞了——但「跑起来」只是运维的起点。容器一删，日志随之火化；资源不设限，一个容器能把整台宿主拖垮；出了事故，退出码 137 是什么意思？本章把容器「跑起来之后」的手艺一次配齐：日志怎么看、怎么轮转，容器怎么进、怎么体检，资源怎么限，以及一条从退出码到死前遗言的固定排障链。

> **本章目标**
> - 能说清容器日志的哲学：应用只打 stdout/stderr，落盘与轮转是引擎的事——并说清它与卷 1 第 15 章宿主机规矩的分工差异；
> - 会用 docker logs 的 -f / --tail / -t / --since 四件套与 compose logs 的多服务视角，看懂官方镜像「日志软链到 stdout」的做法；
> - 会给日志驱动配 max-size / max-file 转轮（daemon.json 全局或 compose 单栈），不再让日志撑爆盘；
> - 会用 docker exec -it sh 进场查案、docker inspect 抠状态，并说透「奶牛不是宠物」为什么让 SSH 进容器成为反模式；
> - 会读 docker stats 逐列指标，用 -m / --cpus / --memory-swap 给容器限重（docker run 与 compose 两套写法）；
> - 走通固定排障链：ps -a 看退出码 → inspect 实锤 OOMKilled → logs 读遗言 → 对症下药，并知道 cAdvisor 是通往卷 5 白盒监控的第一站。

## 7.1 容器日志哲学：打向 stdout，别自己写文件

**这一节解决什么问题：先换脑子再换手艺——容器世界「应用该把日志打到哪」的规矩与宿主机不同，规矩不换，后面全是白忙。**

先看一个扎心的现场。第 6 章的栈跑了半个月，你想查一笔旧账：

```bash
docker rm wpstack-wordpress-1
docker logs wpstack-wordpress-1
```

```text
Error response from daemon: No such container: wpstack-wordpress-1
```

（示例输出，你的环境会略有不同：容器一删，引擎替它收着的日志一起火化——`docker logs` 面对空气。）

<!-- TODO-VERIFY: 删除容器后 docker logs 报 No such container -->

第 5 章你学会的分离原则是「数据挂卷」——数据库文件、上传图片都安顿好了。但**日志也是数据**，而且是另一种脾气：量大、只增、越久越不值钱。它挂不挂卷？答案比这更根本：容器世界的规矩是**应用根本不落盘**。

一句话哲学，出自 **12-Factor（The Twelve-Factor App，云原生应用的十二条军规）** 的第十一条：**把日志当作事件流（event stream）**——应用只管把自己的运行轨迹一行行打到 **stdout（standard output，标准输出）** 与 **stderr（standard error，标准错误）** 两条流上，不操心往哪写、写多大、存多久；收集、落盘、轮转、归档，全部是运行环境（对容器来说就是 Docker 引擎）的职责。分工画出来：

```mermaid
flowchart LR
    A["应用进程<br/>只管打流：printf / echo"] -->|"stdout / stderr<br/>两条事件流"| B["Docker 引擎<br/>日志驱动（json-file）"]
    B -->|"docker logs<br/>随时倒出来看"| C["你与值班同事"]
    B -->|"按大小转轮<br/>max-size / max-file"| D["宿主机日志文件<br/>/var/lib/docker 下"]
    B -.->|"可选：转发集中存储<br/>（卷 5 预告）"| E["Loki / ELK"]
```

图怎么读：应用与「日志去哪了」彻底解耦——它是流水线的起点，只负责把水放出来；接水、装桶、倒掉旧桶全是引擎的活。

一个立得住的追问：日志不落盘，容器删了日志也火化（本节开头的现场），那「把日志当数据」的持久性谁来保？答案分层：**短期**（排障窗口内）引擎的 json-file 兜着，容器还在就能看；**长期**（审计、趋势、跨机聚合）不归单机引擎——交给集中式日志系统统一收流（本图的最后一跳），那是卷 5 的主场。单机时代「日志也是数据，要备份」的直觉在容器世界升了一级：**要备份的是「流的去向」，而不是「某一台机器上的一份文件」**。

对照宿主机，规矩确实换了代：

| 对照项 | 宿主机习惯（卷 1 第 15 章） | 容器规矩（本章） |
| --- | --- | --- |
| 日志写到哪 | 服务自己写 `/var/log/xxx.log` | 应用只打 stdout/stderr，不写文件 |
| 谁来收集 | rsyslog / journald 在系统里收 | Docker 引擎在容器外收 |
| 怎么查 | `journalctl -u xxx` / grep 文件 | `docker logs` |
| 怎么轮转 | logrotate 按天切、按份数删（卷 2 第 11 章） | 日志驱动按大小环形转轮（7.3 节） |
| 备份与归档 | 运维自己排 cron 归档 | 短期引擎兜着，长期交给集中式日志（卷 5） |

为什么容器要换规矩？因为容器是**可弃的**：容器层（第 1 章的可写层）生来就是用完即焚的，把日志写进容器层等于把航海日志写在救生圈上——船一沉全喂鱼。引擎在容器外收流，容器删了、日志还在（直到你连容器一起删）；应用不打文件，还省去了「容器里再配 logrotate」「多进程抢写一个文件」的整套麻烦。7.2 节会看到 nginx 官方镜像怎么示范这套哲学。

> **SRE 贴士**：给容器里应用配「自己写 /var/log/app.log」是高频反模式——日志写进容器层（随容器蒸发），或者又要挂卷又要配轮转（等于把宿主机那套在容器里重演一遍），两头不讨好。接手别人的镜像先查它的文档：**日志设计就是「打流」的，直接 docker logs；设计成写文件的，看它是否官方建议挂卷**——别按宿主机直觉惯性操作。

<br />

## 7.2 docker logs 专段：把事件流倒出来看

**这一节解决什么问题：logs 命令的常用参数逐个过一遍，学会读输出——两条流怎么合、时间怎么看、多容器怎么听。**

参数不多，一张表配齐（沿用第 6 章的 wpstack 栈演示）：

| 参数 | 干什么 | 记法 |
| --- | --- | --- |
| （无参数） | 全量倒出 | 大容器慎用，先 --tail 保平安 |
| `--tail N` | 只看最后 N 行 | 值班标配：`--tail 200` |
| `-f` | 实时跟随新输出 | follow；Ctrl+C 退出不打扰容器 |
| `-t` | 每行前加时间戳 | 排序对表（卷 2 第 10 章的时间纪律） |
| `--since 30m` | 只看最近半小时 | 也认 `--until`，两头都能卡 |

`--since` 单独演示一手（查「刚才那十分钟发生了什么」是值班第一问）：

```bash
docker logs --since 10m wpstack-db-1
```

```text
2026-12-15 11:41:02 0 [Note] mariadbd: ready for connections.
2026-12-15 11:41:09 0 [Note] InnoDB: Buffer pool(s) load completed
```

（示例输出，你的环境会略有不同：10m 是相对写法，也认绝对时刻如 `--since 2026-12-15T11:00:00`；与卷 1 第 15 章 journalctl 的 --since 同名同义——同一套查案语法，跨宿主机与容器通用。）

<!-- TODO-VERIFY: docker logs --since 10m（MariaDB 就绪两行） -->

实战读一次——带时间戳、只看最近 3 行：

```bash
docker logs --tail 3 -t wpstack-wordpress-1
```

```text
2026-12-15T11:02:11.4120Z 172.18.0.1 - - [15/Dec/2026:11:02:11 +0000] "GET / HTTP/1.1" 200 12468 "curl/8.14.1"
2026-12-15T11:02:35.8801Z 172.18.0.1 - - [15/Dec/2026:11:02:35 +0000] "GET /wp-login.php HTTP/1.1" 200 5231 "Mozilla/5.0"
2026-12-15T11:03:02.1553Z 172.18.0.1 - - [15/Dec/2026:11:03:02 +0000] "POST /wp-login.php HTTP/1.1" 302 0 "Mozilla/5.0"
```

（示例输出，你的环境会略有不同：`-t` 加的 ISO8601 时间戳精确到纳秒，跨机排障时对表全靠它。）

<!-- TODO-VERIFY: docker logs --tail 3 -t（ISO 时间戳 + nginx 访问行） -->

输出怎么读，三个要点。**其一，两条流是合着来的**：stdout 与 stderr 在 `docker logs` 里按产生顺序交织，不标注来源——应用「正常输出」与「报错」混排是常态，别指望按行分色。**其二，看到的就是应用打的**：日志格式由应用决定（nginx 是 access log 格式，MariaDB 是它自己的格式），`docker logs` 只是搬运工。**其三，容器退出后日志仍能看**：`docker logs` 对已退出的容器照样有效——7.6 节排障链的「死前遗言」就靠这一点。

### 7.2.1 官方示范：nginx 把日志软链到 stdout

日志哲学听起来像口号？看官方镜像怎么示范。起一只临时 nginx（stable-alpine 标签，几 MB 小身材）：

```bash
docker run -d --name nginx-logs nginx:stable-alpine
docker exec nginx-logs ls -l /var/log/nginx
docker rm -f nginx-logs
```

```text
lrwxrwxrwx 1 root root 11 Oct  8 00:22 access.log -> /dev/stdout
lrwxrwxrwx 1 root root 11 Oct  8 00:22 error.log  -> /dev/stderr
```

（示例输出，你的环境会略有不同：两个「文件」其实是**软链接（symbolic link，指向另一路径的别名，卷 1 第 5 章的老朋友）**。）

<!-- TODO-VERIFY: nginx 容器内 ls -l /var/log/nginx（access.log -> /dev/stdout 软链） -->

读法：nginx 的作者没有改 nginx 一行代码，只是把「写文件」的目标悄悄换成了 `/dev/stdout`、`/dev/stderr` 这两个**设备文件（写进它们的内容都直接变成流输出）**——nginx 以为自己还在写 access.log，实际每一行都顺着 stdout 流进了引擎。这就是「不打流的应用也能适配容器」的官方标准姿势，第 4 章写 Dockerfile 时值得抄走。docker exec 是怎么进容器看这一眼的，7.4 节专讲。

### 7.2.2 compose 里听全场：logs -f 的多服务视角

第 6 章用过一次，这里补齐读法：

```bash
docker compose logs -f --tail 0
```

```text
db-1         | 2026-12-15 11:41:02 0 [Note] mariadbd: ready for connections.
wordpress-1  | 172.18.0.1 - - [15/Dec/2026:11:41:20 +0000] "GET /wp-admin/setup-config.php HTTP/1.1" 302
db-1         | 2026-12-15 11:41:09 0 [Note] InnoDB: Buffer pool(s) load completed
wordpress-1  | 172.18.0.1 - - [15/Dec/2026:11:41:47 +0000] "POST /wp-admin/setup-config.php HTTP/1.1" 302
```

（示例输出，你的环境会略有不同：`--tail 0` 表示历史一行不要、只听新台词。）

<!-- TODO-VERIFY: docker compose logs -f --tail 0（多服务按时间交错） -->

读法：每行前缀 `服务名-序号 |` 就是乐手名牌，全场按时间自然交错——db 与 wordpress 的台词穿插着来，谁先谁后一目了然。这是比 `docker logs`（一次只听一个容器）高一层的能力：**按「栈」听**。想单听一位加服务名：`docker compose logs -f db`。

> **SRE 贴士**：`-t` 加时间戳的习惯值得固定下来——容器日志的「顺序」是它抵达引擎的顺序，两台机器、两个容器交织时，只有统一时间轴才排得出先后（卷 2 第 10 章对时纪律在容器世界的延续）。查问题的第一条命令固定写 `docker logs --tail 200 -t xxx`，形成肌肉记忆。

<br />

## 7.3 日志驱动与轮转：给事件流装上水表

**这一节解决什么问题：json-file 驱动默认只进不出——不配转轮，一个话痨容器一晚上就能写满盘。两个参数守住水位。**

引擎默认用 **json-file（JSON 行文件驱动）** 收日志：每行包成一条 JSON（带时间戳与流标记）落进宿主机文件。默认配置下这个文件**没有任何上限**——只进不出。回忆卷 2 第 11 章「磁盘被日志悄悄吃满」的三道闸；容器世界闸门少一道：journal 有 systemd 管，应用文件靠 logrotate，唯独引擎这份没人管——不装水表，早晚漫灌。先看看现状水位：

```bash
du -sh /var/lib/docker/containers/*/*-json.log | sort -h | tail -3
```

```text
4.0K    /var/lib/docker/containers/1a2b…/1a2b…-json.log
312M    /var/lib/docker/containers/7c1d…/7c1d…-json.log
```

（示例输出，你的环境会略有不同：一两只容器吃掉几百 MB 是话痨应用的典型体量——book 根分区只剩约 1 GiB，这条命令值得每周跑一次。）

<!-- TODO-VERIFY: du -sh /var/lib/docker/containers/*/*-json.log -->

转轮的两个参数：**max-size**（单个日志文件到多大就切新文件）与 **max-file**（最多保留几份，满了覆盖最老的一份）——一个管「单桶多大」，一个管「留几桶」，合计就是日志占盘的硬上限（10m × 3 份 = 最多 30MB，封顶）。

配法有两层。**全局层**：写进 daemon.json（引擎的配置文件，没有就新建），对**之后新建的所有容器**生效：

```bash
nano /etc/docker/daemon.json
systemctl restart docker
```

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

**单栈层**：不想动全局，就在 compose.yaml 里给某个服务单独配（第 6 章的谱子里加一段）：

```yaml
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

改完必须让容器**按新配置重建**才生效（回扣第 6 章铁律：改谱之后 up -d）——验证一手：

```bash
docker compose up -d
docker inspect -f '{{.HostConfig.LogConfig.Config}}' wpstack-wordpress-1
```

```text
map[max-file:3 max-size:10m]
```

（示例输出，你的环境会略有不同：inspect 的读法见 7.4 节——LogConfig 里两个参数就位即生效。）

<!-- TODO-VERIFY: daemon.json 配置后 docker inspect LogConfig（map[max-file:3 max-size:10m]） -->

与宿主机 logrotate 的分工画一张对照表，避免两套机制打架：

| 对照项 | logrotate（卷 2 第 11 章） | 日志驱动转轮（本节） |
| --- | --- | --- |
| 管谁 | 宿主机上的应用日志文件 | 引擎替容器收的 json 文件 |
| 按什么切 | 按天/按周（时间）为主 | 按大小（10m）为主 |
| 怎么处理老进程 | copytruncate / reload 的 fd 学问 | 环形覆盖，容器无感知 |
| 配在哪 | /etc/logrotate.d/ | daemon.json 或 compose logging 段 |

一句话记住分工：**宿主机的文件归 logrotate，容器的流归驱动转轮**——两边各管各的，别在容器里再装一个 logrotate 转引擎的文件（它切不动，引擎的文件句柄不归它管）。

轮转真的发生时，宿主机上那份日志长这样：

```bash
ls -lh /var/lib/docker/containers/7c1d…/ | grep json
```

```text
-rw-r----- 1 root root 10M Dec 15 11:20 7c1d…-json.log
-rw-r----- 1 root root 10M Dec 15 10:05 7c1d…-json.log.1
-rw-r----- 1 root root 10M Dec 15 08:41 7c1d…-json.log.2
```

（示例输出，你的环境会略有不同：满 10M 就封存改名 .1、.2，第三份满了覆盖最老的——环形转轮，占盘永远封顶在 max-size × max-file。）

<!-- TODO-VERIFY: ls /var/lib/docker/containers/<id>/（json.log 与 .1/.2 轮转文件） -->

```mermaid
flowchart TD
    A["应用持续打日志"] --> B{"当前文件<br/>达到 max-size？"}
    B -->|"没到"| A
    B -->|"到了"| C["封存当前文件<br/>开新文件继续写"]
    C --> D{"份数达到<br/>max-file？"}
    D -->|"没到"| A
    D -->|"到了"| E["覆盖最老的一份<br/>总占用永远封顶"]
    E --> A
```

> **警告**：不配 max-size / max-file 的 json-file 驱动**无上限**——一个 debug 级别没关的应用、一次被压测打爆的服务，一晚上就能把盘写满。磁盘写满的连锁反应在卷 1 第 11 章演练过：数据库停摆、系统假死。**每台装 Docker 的机器，第一天就把这两个参数配上**；book 根分区已用约 94%，没有任何任性的余地。

> **SRE 贴士**：book 根分区吃紧，还有一招釜底抽薪：镜像、容器、日志全在 `/var/lib/docker`，在 daemon.json 里加一行 `"data-root": "/data/docker"`（改前 systemctl stop docker、把整个目录搬过去再启），大头就挪去 20G 的 /data 盘——卷 1 第 11 章「大动作往 /data 放」的 Docker 版。

<br />

## 7.4 进容器调试与不可变基建：奶牛不是宠物

**这一节解决什么问题：查案要进场——exec 怎么用、为什么 SSH 进容器是反模式、inspect 怎么抠字段。三条手艺配一个思想。**

### 7.4.1 docker exec -it sh：临时通行证

```bash
docker exec -it wpstack-wordpress-1 sh
```

（示例输出，你的环境会略有不同：提示符变成容器内的 `#`，`ps`、`ls`、`cat` 配置文件都能现场查；`exit` 或 Ctrl+D 出来，容器照跑。）

<!-- TODO-VERIFY: docker exec -it 容器 sh（进入容器内 shell） -->

三个要点。**`-it`**：`-i` 保持着输入通道、`-t` 配一个终端——两者合起来才是「能交互的现场」，与卷 1 第 3 章第一次 SSH 登录时的体验同源。**用 sh 别用 bash**：精简镜像（alpine 系）常常根本没装 bash，`docker exec -it xxx bash` 会报 not found——sh 是 POSIX 兜底，永远在。**exec 是临时工**：它在容器里额外起一个进程，不影响主进程；对比卷 1 的 sshd 常驻门禁，exec 更像临时通行证——进门查案可以，常住不该。

不进场也能看个大概——`docker top` 从宿主机侧直接看容器里的进程表：

```bash
docker top wpstack-db-1
```

```text
UID    PID   PPID  C  STIME  TTY  TIME      CMD
999    4321  4299  1  11:02  ?    00:00:03  mariadbd
```

（示例输出，你的环境会略有不同：`docker top` 从宿主机侧看容器里的进程表——主进程 mariadbd 一目了然，连进场都不用。）

<!-- TODO-VERIFY: docker top wpstack-db-1（mariadbd 主进程行） -->

### 7.4.2 为什么不 SSH 进容器：奶牛不是宠物

宿主机时代「登上去修」天经地义，容器世界要换个心法。行话叫 **Pets vs Cattle（宠物与奶牛）**：宠物机有名字、有个性，生病了登进去悉心治疗，越治越偏离出厂状态，治好了也回不去；奶牛只有编号，病了不治——**换一头**，群体的产出不变。容器天生是奶牛：镜像（第 3 章）是基因，容器是编号 7c1d 这样的一次性个体。「修容器」的正解从来不是登进去打补丁，而是**改基因、换个体**：修复固化进 Dockerfile 或 compose.yaml → `up -d` 重建（第 6 章的 recreate）→ 旧容器焚、新容器立。

为什么「登进去修」在容器世界特别危险？三个理由：

1. **改了白改**：容器层的任何改动，下次 recreate 一律蒸发——你修的「病」藏在容器里而不是谱子里，问题必然复发，还多了一层「我明明修过」的错觉；
2. **环境漂移**：登进去装的包、改的配置，让这台容器变成「世界上独一份的奶牛」——卷首语里吐槽过的「环境漂移、版本不一致」，以容器之名卷土重来；
3. **多开一扇门，多一份险**：容器里跑 sshd 意味着多一套账号口令要管、多一个对外的攻击面——第 8 章讲容器安全时，这是清单上的老熟人。

那 exec 的正当用途是什么？**查案，不是改案**：看现场文件、确认进程状态、抓一发网络诊断、核对配置内容——进门可以，出门把结论写进谱子或镜像。一句口诀：**查案进门，改案改图**。

### 7.4.3 docker inspect：体检报告逐项抠

`docker inspect 容器名` 会倒出一整份 JSON 体检报告（几百行），直接看会淹死——用 `-f`（Go 模板语法，一行抠一个字段）精准提取。先看状态三连（7.6 节排障链的主角）：

```bash
docker inspect -f '状态={{.State.Status}} 退出码={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}}' wpstack-db-1
```

```text
状态=running 退出码=0 OOMKilled=false
```

（示例输出，你的环境会略有不同：running + 0 + false 是健康容器的标准三连。）

<!-- TODO-VERIFY: docker inspect -f State.Status/ExitCode/OOMKilled -->

再抠健康与地址（配合第 6 章的 HEALTHCHECK）：

```bash
docker inspect -f '{{.State.Health.Status}}' wpstack-db-1
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' wpstack-wordpress-1
```

```text
healthy
172.18.0.3
```

（示例输出，你的环境会略有不同：healthy 对应 6.5.4 的体检灯；IP 属于 compose 自动建的 172.18 网段。）

<!-- TODO-VERIFY: inspect Health.Status 与 IPAddress -->

最后抠挂载（第 5 章的卷挂没挂对，一眼便知）：

```bash
docker inspect -f '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{"\n"}}{{end}}' wpstack-db-1
```

```text
wpstack_db_data -> /var/lib/mysql
```

（示例输出，你的环境会略有不同：卷名 → 容器内挂载点，一行一挂载。）

<!-- TODO-VERIFY: inspect Mounts（卷名与挂载点映射） -->

> **SRE 贴士**：把这三条 `-f` 模板抄进你的速查表：状态三连（Status/ExitCode/OOMKilled）、健康灯（Health.Status）、挂载表（Mounts）——它们覆盖了日常九成的 inspect 需求。全量 JSON 只在「模板查不到想要的字段」时才整份导出当字典翻（`docker inspect xxx | grep -i 关键词` 先搜再抠）。

<br />

## 7.5 docker stats 与资源限制：给每只集装箱限重

**这一节解决什么问题：不设限的容器能吃光整台宿主——先学会看 stats 的实时账单，再用 cgroup 参数给每只集装箱定限重，docker run 与 compose 两套写法都配齐。**

### 7.5.1 docker stats：实时账单逐列读

```bash
docker stats --no-stream
```

```text
CONTAINER ID   NAME                  CPU %     MEM USAGE / LIMIT   MEM %     NET I/O           BLOCK I/O      PIDS
a1b2c3d4e5f6   wpstack-wordpress-1   0.15%     78MiB / 512MiB      15.3%     1.2MB / 3.4MB     8.1MB / 4.2MB  12
9f8e7d6c5b4a   wpstack-db-1          0.42%     191MiB / 1GiB       18.7%     3.6MB / 1.1MB     25MB / 12MB    31
```

（示例输出，你的环境会略有不同：默认每秒滚动刷新，`--no-stream` 拍一张快照就走——值班巡检用它，盯现场才用滚动模式。）

<!-- TODO-VERIFY: docker stats --no-stream（各容器 CPU/内存/网络列） -->

逐列读：

| 列 | 含义 | 怎么用 |
| --- | --- | --- |
| CPU % | 占了多少 CPU（100% = 一个核跑满） | 谁在烧 CPU 一眼定位 |
| MEM USAGE / LIMIT | 用量 / 配额 | LIMIT 有值说明设了限（下一小节），无限显示宿主总内存 |
| MEM % | 用量占配额的百分比 | 持续 >90% 是 OOM 前兆（7.6 的 137 在路上） |
| NET I/O | 收/发流量 | 异常暴涨可能是被打或外传 |
| BLOCK I/O | 读写磁盘量 | 日志话痨在这里现形 |
| PIDS | 进程/线程数 | 突然暴涨多半是程序在疯狂 fork |

### 7.5.2 资源限制：cgroup 的三个旋钮

为什么必须设限？回忆第 1 章：**cgroup（control groups，控制组）** 与 namespace 是容器的两大根基——namespace 管「看得见什么」（隔离视图），cgroup 管「用得了多少」（资源配额）。默认情况下，容器和宿主机上其他进程共享全部内存与 CPU：一个内存泄漏的容器能吃光宿主，把隔壁容器和宿主自身的 sshd、systemd 一起拖下水——行话叫 **noisy neighbor（吵闹的邻居）**，一户开派对，全楼睡不着。

docker run 的三个旋钮（都落在 cgroup 上）：

| 旋钮 | 写法 | 语义 |
| --- | --- | --- |
| 内存配额 | `-m 512m`（同 --memory） | 用超且无法回收 → 内核杀进程（7.6 的 OOMKilled） |
| 交换区总额 | `--memory-swap 512m` | **内存+swap 的总盘子**；与 -m 相等 = 禁 swap；不写 = swap 额度默认与 -m 相等（总盘翻倍）；`-1` = swap 不限 |
| CPU 配额 | `--cpus "1.5"` | 允许用 1.5 个核的算力——小数合法，cgroup 按时间片折算 |

swap 那一格多说一句：它是「内存柜台后的备用货架」——内存满了先赊账到磁盘，慢一个数量级但免于被杀。数据库这类要性能的，通常 `-m` 与 `--memory-swap` 写同一个数（禁赊账，宁可清醒地失败）；跑批这类要稳的，可以放宽 swap。

compose 写法（第 6 章的谱子里给两位乐手各定限重）：

```yaml
    # wordpress 服务下：
    deploy:
      resources:
        limits:
          memory: 512m
          cpus: "1.0"

    # db 服务下：
    deploy:
      resources:
        limits:
          memory: 1g
          cpus: "1.0"
```

`deploy.resources.limits` 是推荐的现代写法——这段缩进结构到 Kubernetes 的 Deployment 里（第 11 章）几乎原样复用，现在写的每一行都是将来的预习。老式的单机字段 `mem_limit: 512m` 与 `cpus: 1.0` 与之等价，老教程里见到能认出即可。改完老规矩：`up -d` 重建生效，`docker stats` 复查 LIMIT 列变了没有。想从 inspect 侧核实配额落没落地（返回的是字节数）：

```bash
docker inspect -f '{{.HostConfig.Memory}}' wpstack-wordpress-1
```

```text
536870912
```

（示例输出，你的环境会略有不同：536870912 = 512 × 1024 × 1024，cgroup 收到的就是这条字节级的硬命令。）

<!-- TODO-VERIFY: inspect HostConfig.Memory（512m 对应 536870912 字节） -->

> **警告**：两个极端都别站。**完全不设限**：一个容器的内存泄漏能拖垮整机，内核的 OOM killer 开始全场乱杀——杀谁看它心情，可能正是宿主的 sshd（你被锁在门外）或邻居容器（无辜躺枪）。**设得太狠**：给 MariaDB 配 128m，它起不来或起得艰难，照样是 137——限制是「定额定员」，不是「越省越好」，配额要按 stats 实测留 30%~50% 余量。

<br />

## 7.6 排障链：从退出码到死前遗言

**这一节解决什么问题：容器「不对劲」时按固定链路走——先看退出码分流，再实锤死因，最后对症。四步走完，九成事故见底。**

先看全链路：

```mermaid
flowchart TD
    A["容器不对劲<br/>起不来 / 秒退 / 反复重启"] --> B["docker ps -a<br/>看 STATUS 里的退出码"]
    B -->|"137"| C["inspect 实锤<br/>OOMKilled 是 true？"]
    B -->|"126 / 127 / 125"| D["查命令本身<br/>拼错 / 不可执行 / 引擎层"]
    B -->|"1 或其他"| E["docker logs<br/>读死前遗言"]
    C -->|"true"| F["放宽 -m 或调应用<br/>改谱后 up -d 重建"]
    E --> F
```

### 7.6.1 第一站：docker ps -a 与退出码小表

```bash
docker ps -a
```

```text
CONTAINER ID   IMAGE                  COMMAND                  STATUS                     NAMES
9f8e7d6c5b4a   mariadb:11.8           "docker-entrypoint.s…"   Up 3 hours                 wpstack-db-1
a1b2c3d4e5f6   wordpress:6.9-apache   "docker-entrypoint.s…"   Exited (137) 5 minutes ago wpstack-wordpress-1
```

（示例输出，你的环境会略有不同：STATUS 列的 `Exited (137)` 就是首诊依据——括号里是**退出码（exit code）**。）

<!-- TODO-VERIFY: docker ps -a（Exited (137) 状态） -->

**退出码（exit code）**是进程谢幕时报给系统的数字，卷 1 第 9 章讲 kill 信号时埋过规则：**128 + 信号编号**。高频退出码一张表：

| 退出码 | 含义 | 常见场景 | 下一步 |
| --- | --- | --- | --- |
| 0 | 正常谢幕 | 一次性任务跑完 | 无需处理 |
| 1 | 应用通用报错 | 配置错、依赖缺、启动失败 | logs 读遗言 |
| 125 | 引擎层出错 | docker run 参数/权限问题，根本没起起来 | 查命令，不是查应用 |
| 126 | 命令存在但不可执行 | 入口文件没执行权限、架构不对 | 查镜像/ENTRYPOINT |
| 127 | 命令不存在 | 命令拼错、镜像里没装 | 查拼写与镜像内容 |
| 137 | 128+9，SIGKILL | **OOMKilled**（内存超限被杀）或人为 kill | inspect 实锤（下一站） |
| 143 | 128+15，SIGTERM | docker stop 的礼貌退场 | 正常 |

表里 125/126/127 三兄弟值得一发现场演示——它们都发生在「应用还没来得及跑」的阶段，logs 里往往一无所有，所以更要认脸：

```bash
docker run --rm busybox nosuchcmd
```

```text
docker: Error response from daemon: failed to create task for container:
exec: "nosuchcmd": executable file not found in $PATH: unknown.
```

（示例输出，你的环境会略有不同：命令不存在就是 127 的病根——`ps -a` 里 STATUS 记为 Exited (127)，先用 exit code 分流，再对症，别急着翻日志。）

<!-- TODO-VERIFY: docker run busybox nosuchcmd（executable file not found，127） -->

### 7.6.2 第二站：inspect 实锤 OOMKilled

137 有两个嫌疑人：被内核 OOM 杀死，或被人 `docker kill`。区分实锤在 inspect——动手造一起真 OOM（polinux/stress 是 Kubernetes 官方文档同款的压测小工具，故意没锁标签，生产照第 3 章纪律补上）：

```bash
docker run -d --name oom-demo -m 20m --memory-swap 20m \
  polinux/stress --vm 1 --vm-bytes 64m --vm-hang 0
```

（示例输出，你的环境会略有不同：`-m 20m --memory-swap 20m` 是 7.5.2 的禁赊账写法；程序偏要申请 64m——超限，必死。）

<!-- TODO-VERIFY: docker run -m 20m 运行 stress（--vm-bytes 超配额） -->

```bash
docker ps -a --filter name=oom-demo
docker inspect -f 'ExitCode={{.State.ExitCode}} OOMKilled={{.State.OOMKilled}} Error={{.State.Error}}' oom-demo
```

```text
Exited (137) About a minute ago
ExitCode=137 OOMKilled=true Error=
```

（示例输出，你的环境会略有不同：`OOMKilled=true` 一锤定音——不是人为杀，是内存超限被内核处决。）

<!-- TODO-VERIFY: inspect oom-demo（ExitCode=137 OOMKilled=true） -->

### 7.6.3 第三站：docker logs 读死前遗言

```bash
docker logs oom-demo
```

```text
stress: info: [1] dispatching hogs: 1 vm, 0 cpu, 0 io, 0 hdd
```

（示例输出，你的环境会略有不同：遗言只有「开工宣言」，没有临终陈词——SIGKILL 是内核从背后一枪，不给告别的机会。）

<!-- TODO-VERIFY: docker logs oom-demo（仅开工日志，无临终输出） -->

这正是排障链的微妙之处：**OOM 的实锤在 inspect，不在 logs**——logs 靠得住的前提是应用来得及说话。应用层的「内存病」则有遗言：WordPress 的 PHP 超内存会在 logs 里喊 `Allowed memory size exhausted`，MariaDB 被限太狠时启动日志戛然而止。所以两站都要走：inspect 定死因，logs 看病程。第三站之后对症下药：放宽 `-m`（7.5.2 的余量原则）、或调应用内存参数——改谱，`up -d` 重建，绝不 exec 进去改（7.4.2 的奶牛纪律）。清理战场：`docker rm oom-demo`。

### 7.6.4 第四站：docker events 一句

想看「引擎视角的实时流水」——谁起了、谁死了、死因是什么——`docker events` 是引擎的现场直播（Ctrl+C 退出）：

```bash
docker events --since 5m --filter container=oom-demo
```

```text
2026-12-15T11:47:02.113Z container create 7c1d… (image=polinux/stress, name=oom-demo)
2026-12-15T11:47:08.940Z container die 7c1d… (exitCode=137, image=polinux/stress, name=oom-demo)
```

（示例输出，你的环境会略有不同：die 事件带退出码——复盘「那个时间点发生了什么」时，它是引擎侧的独立证人。）

<!-- TODO-VERIFY: docker events --since（container die 事件含 exitCode） -->

> **SRE 贴士**：配了 `restart: unless-stopped` 的容器若在 OOM 循环里（起→超限→被杀→再起），logs 会被多轮启动日志冲刷、难以取证——**先 `docker compose stop` 止血，再按排障链取证**；`logs --tail 500` 往前多翻几轮，找「每一轮死前最后一句」的公共线索，往往就是病根。

<br />

## 7.7 白盒监控第一站：cAdvisor（指标体系留卷 5）

**这一节解决什么问题：docker stats 是「人盯」的手工档——机器盯的自动档叫 cAdvisor，一条命令起好，为卷 5 的监控体系埋好探头。**

手工 stats 的天花板很明显：你下班了它就不盯了，历史数据它也不记。自动档的第一站是 **cAdvisor（Container Advisor，Google 开源的容器指标顾问）**——一只常驻容器，把宿主机上**所有**容器的 CPU、内存、网络、磁盘指标整理成一个 `/metrics` 页面，等着监控系统来抓：

```bash
docker run -d --name cadvisor --restart unless-stopped -p 8090:8080 \
  -v /:/rootfs:ro -v /var/run:/var/run:ro -v /sys:/sys:ro \
  -v /var/lib/docker/:/var/lib/docker:ro \
  gcr.io/cadvisor/cadvisor:latest
```

（示例输出，你的环境会略有不同：四只只读挂载是它的「体检权限」——只读探看，不改一字；速演示没锁标签，生产照第 3 章纪律补上版本号。）

<!-- TODO-VERIFY: docker run cadvisor（8090 端口起服务） -->

```bash
curl -s http://127.0.0.1:8090/metrics | head -5
```

```text
# HELP cadvisor_version_info A metric with a constant '1' value labeled by kernel version.
# TYPE cadvisor_version_info gauge
cadvisor_version_info{kernelVersion="6.18.54",osVersion="Debian GNU/Linux 13"} 1
# HELP container_cpu_usage_seconds_total Cumulative cpu time consumed in seconds.
```

（示例输出，你的环境会略有不同：满屏 `container_*` 指标——这些名字与含义（Prometheus 白盒指标体系）就是卷 5 的开场白。）

<!-- TODO-VERIFY: curl cadvisor /metrics（container_* 指标） -->

这里的定位与卷 2 第 14 章埋的伏笔接上了：黑盒监控（拨测「活着没有」）已在卷 2 讲过；**白盒监控（看进进程内部，问「状态如何」）** 的指标体系——谁来抓（Prometheus）、指标什么含义、怎么画图告警——整章留给卷 5 展开。本章你只需要记住：**容器的白盒指标有一个标准出口，cAdvisor 就是它的第一站**。它挂载了宿主的根目录，生产上别把 8090 端口直接晾到公网（第 8 章的安全清单会点名它）。

<br />

## 7.8 本章小结

- 容器日志哲学：应用只打 stdout/stderr（12-Factor 第十一条「日志是事件流」），收集、轮转、归档归引擎——与卷 1 第 15 章「应用写 /var/log」是两代规矩；nginx 官方镜像用「日志软链到 /dev/stdout」示范了不打流应用的适配法。
- docker logs 四件套：--tail 防刷屏、-f 实时听、-t 对时间轴、--since 卡时段；容器退出后 logs 仍在（死前遗言靠它），容器删除则日志火化（日志也是数据，但短期归引擎、长期归集中式——卷 5）。
- 转轮两参数 max-size / max-file 封顶日志占盘：daemon.json 全局或 compose logging 段单栈配，**只对新建/重建的容器生效**；宿主机文件归 logrotate、容器流归驱动转轮，互不越界。
- exec -it sh 是临时通行证（sh 比 bash 兜底）；SSH 进容器是反模式——**奶牛不是宠物**：查案进门可以，改案必须改图（Dockerfile / compose.yaml）再重建，登进去修必遭「改了白改 + 环境漂移」双重反噬。
- inspect 用 -f 模板抠字段：状态三连（Status/ExitCode/OOMKilled）、Health.Status、Mounts 三条模板覆盖九成场景。
- stats 六列读法 + 资源三旋钮：-m / --memory-swap / --cpus 落在 cgroup 上，compose 用 deploy.resources.limits（与 K8s 语法接轨）；不设限的邻居效应与设限过狠的 137 是两个都要避开的极端。
- 排障链固定四站：ps -a 看退出码（137=128+9 优先怀疑 OOM）→ inspect 实锤 OOMKilled → logs 读遗言 → 改谱重建；docker events 是引擎侧的实时流水账；cAdvisor 一条命令起好，指标体系留卷 5。

## 7.9 动手练习

1. **动手（日志与轮转）**：给第 6 章的 wpstack 两个服务都加上 `logging` 段（max-size "5m"、max-file "2"），`up -d` 重建后用 7.4.3 的 inspect 模板验证 LogConfig 生效；再用 `for i in $(seq 1 200); do curl -s http://127.0.0.1:8082/ > /dev/null; done` 制造一波访问日志，`du -sh /var/lib/docker/containers/*/*-json.log` 观察封顶效果。
2. **动手（排障链全程）**：按 7.6.2 造一次 OOM（-m 20m + stress 申请 64m），完整走四站：`docker ps -a` 记退出码 → `docker inspect` 实锤 OOMKilled=true → `docker logs` 看遗言 → 把 `-m` 放宽到 200m 重建（`docker rm` 旧的再 run），确认 stress 能稳定活到超时。把「症状 → 命令 → 结论」写成一条事故笔记，存进你的排障笔记（卷 2 附录 B 体例）。
3. **思考（奶牛纪律）**：同事发现 WordPress 容器里 PHP 缺一个扩展，打算 `docker exec` 进去 `apt install` 修补。用「改了白改」「环境漂移」「镜像分层（第 3 章）」三个角度各写两句话劝阻他，并给出正确的修复路径（改哪份文件、哪条命令生效）。再回答：什么情况下 exec 进场是正当的？给自己定两条「进门规矩」。
