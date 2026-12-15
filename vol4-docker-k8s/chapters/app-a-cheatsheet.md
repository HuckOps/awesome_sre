---
title: "附录 A 卷4 命令速查表"
sidebarTitle: "附录 A 命令速查表"
---

# 附录 A 卷4 命令速查表

> 卷4 正文把容器与编排从原理讲到实战，这份表只做一件事：**把它们压成一页一行的词典**。体例与卷 1、卷 2 附录 A 完全一致——按节分组、每节标「覆盖第几章」，每条三列：命令是什么、一句话说清它干什么、最常用的参数长什么样。参数只收正文讲过、生产也高频的；拿不准的组合回到对应章节看完整讲解，或先用 `docker 命令 --help` 问机器自己。

> 两类读者两种用法：忘了参数的，按节名直接查表；第一次管容器、不知道出事该先敲哪条的，每节开头那句「起手式」和命令组合块就是路线图。表里的命令都能独立成立，但排障时它们是一条链——链怎么连，见附录 B《容器事故 30 坑》。

> **警告**：表里的 `docker rm -v`（连匿名卷一起删）、`docker volume prune`（收容清理无主卷）、`docker system prune -a`（镜像与缓存连锅端）、`docker compose down -v`（栈拆了数据也陪葬）、`kind delete cluster`（整簇蒸发）、`helm uninstall`（release 连资源一起清）都属于「知道自己在干什么才许敲」的命令——生效快、删起数据来不留情面。生产机上敲之前，先想清楚受影响的还有谁；删数据级操作双人确认。

> **SRE 贴士**：容器命令的用法在本附录，出事时「先敲哪一条」在附录 B《容器事故 30 坑》。两张表配合用：按 B 找思路，按 A 找命令，别背。

环境与读法说明（装机小账见第 2 章）：

| 说明 | 内容 | 出处 |
| --- | --- | --- |
| 输出口径 | 本附录所有 docker / compose / kind / kubectl 命令的输出均为「示例输出（你的环境会略有不同）」 | 第 2、10 章 |
| 实验机 book | 根分区 `/` 已用 94%、余量约 1 GiB，练 pull 与 build 前先 `df -h /` 盘水位 | 卷 1 第 11 章 |
| 命令主线 | 教学走发行版仓库 docker.io（Debian 13），Compose 用子命令形式 `docker compose` | 第 2、6 章 |

迷路先看命令族谱（哪章管哪族）：

| 章 | 命令族 | 一句话 |
| --- | --- | --- |
| 第 2 章 | 生命周期 | run / ps / stop / rm——集装箱装卸 |
| 第 3 章 | 镜像与仓库 | pull / tag / save——图纸进出港 |
| 第 4 章 | Dockerfile | build 与菜谱指令——造图纸 |
| 第 5 章 | 数据与网络 | volume / network / -p——寄存仓与航道 |
| 第 6 章 | Compose | up / down / config——一谱多箱 |
| 第 7 章 | 运维排障 | logs / inspect / stats / 退出码——查案四站 |
| 第 8 章 | 安全 | 降权 / 收权 / 扫描——上锁 |
| 第 10 章 | kind 与 kubectl | 集群起落与对调度塔喊话 |
| 第 11 章 | 工作负载 | scale / rollout——发布与回滚 |
| 第 12 章 | 网络与入口 | svc / endpoints / port-forward——门牌与引路 |
| 第 13 章 | 配置与存储 | configmap / secret / pv / pvc——随船文件柜与寄存仓 |
| 第 15 章 | 弹性与包管理 | hpa / helm——加椅子的开关与货架 |

## A.1 容器生命周期（第 2 章）

覆盖第 2 章。怀疑「容器不对劲」的固定起手式：`docker ps -a` 看它在不在、什么状态 → `docker logs` 看它说了什么 → `docker inspect` 抠档案。表的顺序就是「造一只箱、验一只箱、拆一只箱」的顺序。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker run -d nginx` | 后台起一只集装箱（detached，不占终端） | `docker run -d --name web nginx:1.26.3` |
| `docker run -it ubuntu bash` | 交互式进场（-t 伪终端、-i 接管输入） | `docker run -it ubuntu bash`（与上一条二选一：要么后台要么交互） |
| `docker run --rm hello-world` | 跑完即焚，不留退出尸体，验证环境首选 | `docker run --rm hello-world`（第 2 章的第一封信） |
| `docker run -p 8080:80 nginx` | 宿主 8080 → 容器 80，把服务发布到港外 | `docker run -d -p 8080:80 nginx`（`curl 127.0.0.1:8080` 验证） |
| `docker run -v mydata:/var/lib/mysql` | 挂卷：数据落寄存仓，不随容器蒸发 | `-v 卷名:容器路径`（第一半以 `/` 开头则变 bind mount，见 A.4） |
| `docker run -e KEY=val image` | 注入环境变量 | `docker run -e MARIADB_ROOT_PASSWORD=… mariadb:11.8`（口令治理见第 8 章） |
| `docker run -w /app image` | 指定容器内工作目录 | `docker run -w /app -it python:3-slim sh` |
| `docker run --name web nginx` | 给集装箱起名，之后按名操作 | 不指定则引擎随机起名；脚本里必指定，名字即门牌 |
| `docker ps` | 只看在航的容器 | `docker ps`（STATUS 列全是 Up） |
| `docker ps -a` | 连退出的也列——排障第一站 | `docker ps -a`（`Exited (137)` 括号里就是退出码，见 A.6 小表） |
| `docker start web` | 启动一只既有的已停容器 | `docker start web`（箱子还在，配置没动） |
| `docker stop web` | 温柔两段式：先 SIGTERM，10 秒宽限后 SIGKILL | `docker stop -t 5 web`（改宽限秒数） |
| `docker restart web` | 一条顶 stop + start | `docker restart web`（不重读 compose 谱子，见 A.5） |
| `docker rm web` | 拆箱（运行中须先 stop，或 -f 强拆） | `docker rm -f web`；`-v` 连匿名卷一起删（慎用） |
| `docker exec -it web sh` | 往运行中的容器派个 shell，进场查案 | `docker exec -it web sh`（alpine 用 sh，debian 系用 bash） |
| `docker logs web` | 倒出容器的事件流日志（stdout / stderr） | `docker logs --tail 100 -f web`（参数详解见 A.6） |
| `docker inspect web` | 抠容器全档案：状态、挂载、网络、退出码 | `docker inspect -f '退出码={{.State.ExitCode}}' web`（Go 模板单字段提取） |
| `docker stats` | 实时资源占用表：CPU / 内存 / 网络 | `docker stats --no-stream`（刷一次就停，脚本友好） |

生命周期一条龙（造 → 验 → 听 → 进 → 拆）：

```bash
docker run -d --name lab -p 8080:80 nginx:1.26.3   # ① 后台起，发布 8080
docker ps                                          # ② 在航吗
docker logs --tail 20 lab                          # ③ 它说了什么
docker exec -it lab sh                             # ④ 进场查案（exit 出场）
docker rm -f lab                                   # ⑤ 收工拆箱
```

> 第 2 章的六状态生命周期图就是这条链的状态机版；`-it` 与 `-d` 的分岔、`--rm` 的省心、`stop` 的温柔两段式，都在那一章讲透。

> **SRE 贴士**：`docker ps -a` 是容器世界的「花名册」——起不来的、退场的、僵着的全在上面。值班接到「服务挂了」，第一眼先看它，别一上来就 `run` 新箱；`STATUS` 列的括号数字（退出码）比任何猜测都诚实。

详见第 2 章。

## A.2 镜像与仓库（第 3 章）

覆盖第 3 章。镜像（图纸）与容器（照图造的箱）是两本账：磁盘水位要分别查 `docker system df` 与 `df -h /`。国内网络拉 Hub 缓慢时，先想起 daemon.json 的 `registry-mirrors` 镜像加速（第 3 章），别死磕重试。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker pull nginx:1.26.3` | 从仓库拉镜像进港 | `docker pull mariadb:11.8`（锁版本，别裸 latest） |
| `docker pull 镜像@sha256:指纹` | 按内容指纹拉取，连 tag 漂移都锁死 | digest 从 `docker images --digests` 或仓库页取 |
| `docker images` | 本地镜像清单 | `docker images nginx`（只看一家）；`--digests` 看内容指纹 |
| `docker rmi nginx:1.26.3` | 删本地镜像（腾磁盘） | `docker rmi $(docker images -f dangling=true -q)`（定点清悬空层） |
| `docker tag web:1.0 仓库/web:1.0` | 贴别名 / 改仓库地址，push 的前置 | `docker tag web:1.0 registry.example.com/web:1.0`（示例地址） |
| `docker push registry.example.com/web:1.0` | 推镜像上仓库 | 先对目标仓库 `docker login` 再推 |
| `docker login` | 登录仓库（凭据落本机） | `docker login`（默认 Docker Hub） |
| `docker login registry.example.com` | 登录自建 / 私有仓库 | 私有仓库 pull/push 前必须 login，否则 denied（附录 B B.2） |
| `docker search nginx` | 命令行搜仓库选货 | `docker search --limit 5 nginx`（认 OFFICIAL 灯标） |
| `docker save -o nginx.tar nginx:1.26.3` | 镜像连父层打包成 tar，离线出港 | `docker save -o nginx-1.26.tar nginx:1.26.3` |
| `docker load -i nginx.tar` | 把 tar 整只灌回本地镜像库 | 先 `sha256sum` 校验再 load（第 3 章离线纪律） |
| `docker history nginx:1.26.3` | 看镜像一层层怎么堆出来的 | `docker history --no-trunc 镜像`（查肥大与「密钥留痕」都用它） |
| `docker system df` | 引擎户头总账：镜像 / 容器 / 卷 / 缓存 | `docker system df`（与 `df -h /` 并排跑，各管各的账） |
| `docker system df -v` | 逐项明细，揪出占大头的那位 | `docker system df -v`（RECLAIMABLE 列 = 可回收空间） |

离线搬运三连（内网 / 断网机器的合法走私通道）：

```bash
docker save -o nginx-1.26.tar nginx:1.26.3   # ① 源机打包（连父层一起）
sha256sum nginx-1.26.tar                     # ② 记指纹，传完对一遍
# scp nginx-1.26.tar user@目标机:/data/      # ③ 搬运（卷 2 第 7 章的 scp）
docker load -i nginx-1.26.tar                # ④ 目标机入港
```

> **SRE 贴士**：`docker images` 里那串 `<none>:<none>` 的悬空镜像（dangling）是 build 的自然副产物，攒多了白占盘——每月一条 `docker images -f dangling=true` 清点、`docker rmi` 定点清除，比一刀切的 `system prune -a` 安全得多。

详见第 3 章。

## A.3 Dockerfile（第 4 章）

覆盖第 4 章。菜谱（Dockerfile）决定图纸（镜像）的好坏，三条总纪律先立住：**base 能小则小且锁死标签、少变的指令写前面让缓存多命中、CMD / ENTRYPOINT 一律 exec 形式**。指令速览：

| 指令 | 一行一义 | 最小正确用法 / 易错点 |
| --- | --- | --- |
| `FROM` | 选锅底：指定 base 镜像，必有且唯一（多阶段可有多个） | `FROM nginx:1.26-alpine`（锁标签禁 latest；`scratch` 是空锅） |
| `RUN` | 构建时执行命令，产出进层 | 合并写并随手清缓存：`RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*` |
| `COPY` | 从构建上下文拷文件进镜像 | `COPY site/ /usr/share/nginx/html/`（路径相对**上下文根**，不是 Dockerfile 所在地） |
| `ADD` | COPY 的加料版：能解本地 tar、能拉 URL | 少用；行为容易被误读，本地 tar 解压场景才轮到它 |
| `WORKDIR` | 设定后续指令的工作目录 | `WORKDIR /app`（路径不存在会自建，比一串 cd 干净） |
| `ENV` | 设环境变量，构建与运行期都在 | `ENV APP_ENV=production`（敏感值别放这，见第 8 章） |
| `ARG` | 仅构建期的变量，不进运行环境 | `ARG NGINX_MINOR=26` 配合 `FROM nginx:1.${NGINX_MINOR}-alpine` |
| `EXPOSE` | 声明容器打算听的端口（文档性质，不发布） | `EXPOSE 80`（真发布靠 run -p / compose 的 ports） |
| `CMD` | 默认上菜动作：容器启动命令，可被 run 参数整体替换 | `CMD ["nginx", "-g", "daemon off;"]`（exec 形式，信号才送得到） |
| `ENTRYPOINT` | 焊死主菜：固定程序，CMD 当它的默认参数 | `ENTRYPOINT ["ping", "-c", "3"]`（强换才用 `docker run --entrypoint`） |
| `USER` | 之后的指令与启动进程换普通用户身份 | `USER appuser`（配合 RUN useradd，降权三连见 A.7） |
| `HEALTHCHECK` | 体检钩子：定期跑一条命令报健康 | `HEALTHCHECK CMD curl -f http://localhost/ \|\| exit 1`（compose 里写更常见，见 A.5） |
| `LABEL` | 给镜像贴元数据键值 | `LABEL maintainer="sre@example.com" version="1.0"`（示例） |

build 三参数：

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker build -t web:1.0 .` | 按菜谱造镜像并打标 | `-t 名字:标签`；末尾的 `.` 是构建上下文——整个目录都会递进后厨 |
| `docker build --no-cache -t web:1.0 .` | 全层重来，不借缓存 | 排查「缓存是不是藏了旧货」时用 |
| `docker build --target builder -t web:dev .` | 只建到某个阶段为止 | 多阶段菜谱里单独验 builder 层产物 |

.dockerignore 常用片段（食材间先筛一遍，上下文瘦了 build 才快）：

```text
# .dockerignore —— 上下文里不该有的东西
.git
node_modules
*.log
.env            # 口令文件绝不能进上下文
Dockerfile*     # 菜谱自己不必进菜
data/           # 本地数据目录
```

> **SRE 贴士**：build 失败先看停在 Step 几、读那一层的完整报错——九成 build 事故是「那层里的命令坏了」，不是 Docker 慢。改指令顺序前先想缓存：最常变的 COPY 放最后，改一行代码就不必重装依赖。

> **警告**：口令与密钥不进菜谱——ARG / ENV 里写死的值会永远留在镜像层里，`docker history` 一翻就是呈堂证供。口令走运行时注入（-e / secret），泄露过的一律当已泄露处理、立即轮换（第 8 章）。

详见第 4 章。

## A.4 数据与网络（第 5 章）

覆盖第 5 章。数据的命比容器长——有状态数据一律具名卷；容器互通靠自定义 bridge 网络里的服务名。挂载参数 `-v` 的分水岭只有一条：**第一半开头有没有 `/`**（有 = bind mount 直挂宿主，没有 = 具名卷）。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker volume create mydata` | 建一只寄存仓（具名卷） | `docker volume create wpdb_data` |
| `docker volume ls` | 全部卷清单，孤儿卷一眼见 | `docker volume ls`（匿名卷是一串哈希名） |
| `docker volume inspect mydata` | 抠卷档案，看真实落盘地址 | `docker volume inspect mydata`（看 Mountpoint 一行） |
| `docker volume rm mydata` | 删卷——删数据级操作 | 删前三问：谁在用、备份在哪、删错有没有救（第 5 章） |
| `docker volume prune` | 收容清理全部无主卷 | 先 `volume ls` 对账再 prune，孤儿里有宝就晚了 |
| `docker network create appnet` | 建自定义 bridge 网络 | `docker network create appnet`（同网容器名即 DNS） |
| `docker network ls` | 网络清单 | `docker network ls`（bridge / host / none 三张内置网） |
| `docker network inspect appnet` | 看网络里住了谁 | `docker network inspect appnet`（看 Containers 段） |
| `docker network connect appnet web` | 把在航容器接进网络 | 两箱同网，服务名互通（第 5 章实验） |
| `docker run -p 8080:80` | 宿主 8080 → 容器 80 | `-p 宿主:容器`；只写 `-p 80` 是宿主随机端口 |
| `docker run -P nginx` | 大写 P：按镜像 EXPOSE 全部随机发布 | `docker port web` 查发布对照表 |
| `docker run --network host` | 不隔离网络，直接用宿主栈 | 实验省事、安全裸奔；生产慎用（第 8 章） |

挂载与端口核对三连（挂完必查，别靠感觉）：

```bash
docker inspect -f '{{json .Mounts}}' web      # ① 挂了什么：Type / Source / Destination / RW
docker port web                               # ② 端口发布对照表
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/   # ③ 宿主侧真探一口
```

> **警告**：`docker volume rm` 与 `volume prune` 是删数据级操作，与删容器差着一个量级——容器能按菜谱重建，卷删了就是真丢。生产删卷走变更单，与删库同等待遇（第 5 章原话）。

> **SRE 贴士**：具名卷的命名纪律是「见名知义」：`wpdb_data` 一眼看出是谁的数据，`02f3a9c1` 这种哈希名只有引擎认识。接手陌生机器先 `docker volume ls` 点一遍名，认不出的卷别急着 prune——先 `docker ps -a --filter volume=卷名` 查谁在挂。

详见第 5 章。

## A.5 Compose（第 6 章）

覆盖第 6 章。一谱多箱：compose.yaml 描述整支船队，命令都在项目目录下敲。三条铁律先背：**改谱之后 up -d**（restart 不重读谱子）、**down 默认留卷**（数据去留是大事）、**起栈前 config 干跑**。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker compose up -d` | 按谱起栈，后台运行 | 只重建与新谱不一致的服务，卷原封挂着 |
| `docker compose up -d --build` | 起栈前先按 Dockerfile 重建镜像 | 代码改了的重建专属；光改谱子不用它 |
| `docker compose ps` | 本栈集装箱在航表 | `docker compose ps`（含 State 与端口） |
| `docker compose logs -f` | 跟踪全栈日志（多服务交织） | `docker compose logs -f wordpress`（只听一家，Ctrl+C 退出） |
| `docker compose pull` | 把谱里各家镜像拉到最新 | `docker compose pull` 后接 `up -d` 才生效 |
| `docker compose restart` | 重启栈内容器（不重读谱子！） | 改了 compose.yaml 用它无效——回 `up -d` |
| `docker compose config` | 渲染最终生效配置，起栈前干跑 | `docker compose config --quiet`（合格无输出）；输出含明文口令，别外传 |
| `docker compose down` | 拆栈：删容器与网络，**卷默认留下** | 数据仍在，下次 up 归位 |
| `docker compose down -v` | 拆栈且连卷一起删——数据陪葬 | **警告行**：删数据级操作，双人确认再敲（附录 B B.4） |

env_file 片段（`.env` 供插值与 `env_file:` 整包进容器是两回事，别混）：

```yaml
services:
  db:
    image: mariadb:11.8
    env_file:                        # 整包塞进容器环境（容器侧）
      - db.env
    environment:
      MARIADB_DATABASE: ${DB_NAME}   # ${} 插值由 .env 供数（宿主侧、写谱时替换）
```

> **SRE 贴士**：`.env` 里有口令，就要有 `.env.example` 进仓库、`.env` 本体 chmod 600 且不进 git（第 6 章口令治理三件套）。怀疑插值没生效，`docker compose config \| grep 变量名` 一眼见分晓。

详见第 6 章。

## A.6 运维与排障（第 7 章）

覆盖第 7 章。固定排障链四站：**ps -a 看退出码 → inspect 实锤死因 → logs 读遗言 → 对症改谱重建**。奶牛不是宠物：能改谱重建的，绝不 exec 进场手改。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker logs --tail 200 web` | 只看最后 200 行，值班标配 | 大容器慎裸跑 logs，先 --tail 保平安 |
| `docker logs -f web` | 实时跟随新输出 | Ctrl+C 退出不打扰容器 |
| `docker logs --since 30m web` | 只看最近半小时 | 也认绝对时刻 `--since 2026-12-15T11:00:00` |
| `docker events` | 引擎侧实时流水账（起停 / 死亡事件） | `docker events --since 10m`（复盘「那个时间点发生了什么」） |
| `docker top web` | 看容器内进程表（宿主视角） | `docker top web`（对照宿主 ps，共享内核的铁证） |
| `docker cp web:/etc/nginx/nginx.conf ./` | 宿主与容器间拷文件（查案取证用） | `docker cp ./a.conf web:/tmp/`（改谱重建才是正道，别手改） |
| `docker run -m 512m` | 资源旋钮一：内存上限 | 超限触发 OOMKilled 137（余量原则见第 7 章） |
| `docker run --cpus 1.5` | 资源旋钮二：CPU 配额 | `--cpus 0.5` 即半核 |
| `docker run --memory-swap 512m` | 资源旋钮三：内存 + swap 合计上限 | 与 -m 相等即禁 swap；不设默认两倍 |

退出码小表（`docker ps -a` 的 STATUS 括号里那个数，规则是 128 + 信号编号）：

| 退出码 | 一句含义 | 常见场景 |
| --- | --- | --- |
| 0 | 正常谢幕 | 一次性任务跑完；hello-world 的退场 |
| 137 | 128+9，被 SIGKILL 强杀 | 首选怀疑 OOMKilled（-m 太紧 / 泄漏），用 inspect 实锤 |
| 125 | docker run 本身没跑起来 | 参数错、端口冲突等引擎侧问题 |
| 126 | 命令找到了但不可执行 | 缺执行位 / 架构不对 |
| 127 | 找不到命令 | CMD 拼错、镜像里没这程序 |

日志轮转 daemon.json 片段（防日志撑爆盘的全局闸）：

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

> daemon.json 是引擎的谱子：改完要重启 Docker 生效（会带走全部容器，挑低峰），且语法错会让引擎起不来——先 `python3 -m json.tool` 验一把再重启。单栈临时方案在 compose 里写 `logging:` 段（第 7 章）。

排障链四站组合（照抄即可上手）：

```bash
docker ps -a                                     # ① 第一站：退出码分流
docker inspect -f 'OOMKilled={{.State.OOMKilled}} Exit={{.State.ExitCode}}' web   # ② 实锤死因
docker logs --tail 200 web                       # ③ 死前遗言
# ④ 对症：改谱（-m 放宽 / CMD 修正）→ rm 旧的 → 重建
```

> **SRE 贴士**：OOM 的实锤在 inspect 不在 logs——logs 靠得住的前提是应用来得及说话。两站都要走：inspect 定死因，logs 看病程（第 7 章原话）。

详见第 7 章。

## A.7 安全（第 8 章）

覆盖第 8 章。十条锁里本节收五把：降权、只读、收能力位、禁提权、扫描。上锁的验收命令是 `docker exec web id`——输出 uid=0 就是没降权。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `docker run --user 10001:10001` | 运行时降权覆盖（镜像 USER 的兜底） | `docker run --rm --user 10001:10001 nginx id`（官方镜像可能因绑 80 起不来，配非特权变体镜像） |
| `docker run --read-only` | 根文件系统封条：运行期谁也写不进 | 配 `--tmpfs /tmp` 给临时文件开口，持久数据挂卷 |
| `docker run --cap-drop=ALL` | root 大权拆零售：先全没收 | 需要哪件再 `--cap-add` 零购一件（报错会告诉你该买哪件） |
| `docker run --security-opt no-new-privileges` | 工牌禁止中途升级（堵 setuid 二次提权） | `docker inspect web` 看 SecurityOpt 验收 |
| `trivy image nginx:1.26.3` | 镜像漏洞扫描 | `trivy image --severity CRITICAL,HIGH --exit-code 1 web:1.0`（门禁式；盘紧加 `--cache-dir /data/trivy-cache`） |

useradd 降权三连（写进 Dockerfile，镜像自带降权，谁跑都安全）：

```dockerfile
RUN useradd --create-home --uid 10001 appuser
USER appuser
CMD ["./app"]
```

> uid 取 10001 而不是 1000，是为了避开宿主机常见用户的 uid 段，挂卷时属主更好对齐（卷 1 第 6 章：UID 才是硬通货，用户名只是皮）。

上锁验收四连（跑完一组 run 参数后逐把验锁）：

```bash
docker exec web id                                       # ① 降权了吗（uid=0 就是没降）
docker inspect -f '{{.HostConfig.ReadonlyRootfs}}' web   # ② 只读上了吗（true）
docker inspect -f '{{.HostConfig.CapDrop}}' web          # ③ 能力位收了吗（[ALL]）
docker inspect -f '{{.HostConfig.SecurityOpt}}' web      # ④ 提权禁了吗（no-new-privileges）
```

详见第 8 章。

## A.8 kind 与 kubectl 基础（第 10 章）

覆盖第 10 章。kind 用一只 Docker 容器装下整个实验港口（控制平面 + 节点），kubectl 是对调度塔喊话的对讲机。集群起落三连，加上 kubectl 五字诀：get / describe / logs / apply / delete。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `kind create cluster` | 起一个本地实验集群（默认名 kind） | `kind create cluster --name lab`（小内存机器先腾资源，见附录 B B.5） |
| `kind get clusters` | 列本机全部 kind 集群 | `kind get clusters` |
| `kind delete cluster` | 整簇蒸发（实验数据全没） | `kind delete cluster --name lab`——删前想三秒 |
| `kubectl version --client` | 只看客户端版本（不起连接） | 排「kubectl 装没装好」的第一问 |
| `kubectl cluster-info` | 控制平面在不在、地址多少 | 连不上会卡住——集群没起或 kubeconfig 没配 |
| `kubectl get pods` | 列 Pod，看 STATUS 与重启次数 | `kubectl get pods -w`（-w 实时盯）；`-o wide` 多节点与 IP 两列 |
| `kubectl get all` | 一口气看本命名空间全套资源 | `kubectl get all`（Deployment / Pod / Service 一次看全） |
| `kubectl get nodes` | 列节点，NotReady 先查它 | `kubectl get nodes -o wide` |
| `kubectl describe pod web-xxx` | 抠 Pod 档案，末尾 Events 是排障金矿 | Pending / ImagePullBackOff 的答案都在 Events |
| `kubectl logs web-xxx` | 倒 Pod 日志（stdout / stderr） | `kubectl logs -f web-xxx`；`--previous` 看上一次崩溃的遗言 |
| `kubectl exec -it web-xxx -- sh` | 进 Pod 的容器查案 | 双横线之后是容器内命令 |
| `kubectl apply -f deploy.yaml` | 声明式提交期望状态 | 改完 yaml 再 apply 一次即生效（控制循环接管） |
| `kubectl delete -f deploy.yaml` | 按文件删除资源 | `kubectl delete pod web-xxx`（Deployment 会立刻补一只新的） |

kind 上手一条龙：

```bash
kind create cluster --name lab    # ① 起港（首次要拉节点镜像，慢属正常）
kubectl cluster-info              # ② 调度塔在线吗
kubectl get nodes                 # ③ 节点就绪吗（STATUS 应为 Ready）
kind delete cluster --name lab    # ④ 收工拆港（实验数据不留）
```

详见第 10 章。

## A.9 工作负载（第 11 章）

覆盖第 11 章。Deployment 是「期望状态声明书」：副本几只、用哪张图纸、怎么换新——改的是声明，跑腿的是控制循环。发布三连与回滚是本章的手艺核心。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `kubectl scale deploy web --replicas=5` | 直接改副本数（应急扩缩） | 声明书里的 replicas 改了再 apply，是同义的正道 |
| `kubectl set image deploy/web nginx=nginx:1.27` | 一行改镜像触发滚动发布 | 生产更常见：改 yaml 里的 tag 再 apply |
| `kubectl rollout status deploy/web` | 盯发布进度，成功 / 卡住立见 | 发布后必盯，别放牛吃草 |
| `kubectl rollout undo deploy/web` | 回滚到上一版 | 回滚是最快的止损动作（先止损再查根因） |
| `kubectl rollout history deploy/web` | 看历次发布版本号 | `--revision=3` 看某版细节 |
| `kubectl edit deploy web` | 现场改声明书（应急用） | 改完控制循环立即接管；正式改动回 yaml 进 git |

Deployment YAML 骨架（背下这十几行，读懂全世界的 deployment）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web            # 必须与 template 的标签严丝合缝
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.26.3     # 锁版本，不写 latest
          ports:
            - containerPort: 80
```

常见 STATUS 对照（`kubectl get pods` 的 STATUS 列，排障分流表）：

| STATUS | 一句含义 | 排障去向 |
| --- | --- | --- |
| Running | 在航，正常 | 还要看 READY 列与探针是否通过 |
| ContainerCreating | 正在造箱（拉镜像 / 挂卷中） | 卡住超两分钟查 Events，多为等 PVC |
| ImagePullBackOff | 图纸拉不到 | 名字 / tag 错、私有仓库没凭据（附录 B B.5） |
| CrashLoopBackOff | 起来就崩、循环重试 | `logs --previous` 读遗言（附录 B B.5） |

> **SRE 贴士**：`kubectl get pods` 永远连着 `-o wide` 和 `describe` 用——STATUS 只告诉你在哪层出事，Events 才告诉你为什么。发布三连的固定顺序：set image → rollout status → 有问题 undo，一分钟内完成一次带保险的上线。

详见第 11 章。

## A.10 网络与入口（第 12 章）

覆盖第 12 章。集群内的门牌是 Service，集群外的门是 Ingress；调不通时先查 endpoints——它为空，后面全白搭。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `kubectl get svc` | 列服务与门牌（ClusterIP / NodePort） | `kubectl get svc -o wide` |
| `kubectl get endpoints web` | 看门牌后面真的有没有人 | **endpoints 为空 = Service 不通的头号嫌犯** |
| `kubectl get ingress` | 列集群外的门与转发规则 | `kubectl describe ingress web` 看规则明细 |
| `kubectl describe svc web` | 抠服务档案：selector、端口、类型 | 排「门牌挂对没」的纸质凭证 |
| `kubectl port-forward svc/web 8080:80` | 把集群服务临时借到本机端口 | 调试神器；生产流量不走它 |
| NodePort 端口段 30000-32767 | type: NodePort 的合法门牌段 | 在这个段之外申请会被拒——背下区间 |

门牌验证三连（发布后照此走一遍再交差）：

```bash
kubectl get svc web                    # ① 门牌挂了吗、类型与端口对吗
kubectl get endpoints web              # ② 门牌后面有人吗（空 = 白搭）
kubectl port-forward svc/web 8080:80   # ③ 借到本机 curl 127.0.0.1:8080 试一口
```

> **SRE 贴士**：Service 排障的「三层门牌」顺序：get svc（门牌挂了吗）→ get endpoints（门牌后有人吗）→ port-forward 直连试一口（服务本身好吗）。哪层先断修哪层，与卷 2 第 2 章的分层收窄是同一套思想。

详见第 12 章。

## A.11 配置与存储（第 13 章）

覆盖第 13 章。配置与口令进 configmap / secret（随船文件柜），有状态数据的寄存仓申请单是 PVC——Pod 不关心仓库怎么实现，只管按单取货。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `kubectl create configmap app --from-literal=MODE=prod` | 一行造配置项 | `--from-literal 键=值`（速用） |
| `kubectl create configmap app --from-file=app.conf` | 整个文件变成一个配置项 | `--from-file=目录名` 批量入柜 |
| `kubectl create secret generic db --from-literal=PASSWORD=…` | 造口令柜（base64 编码，非加密） | 口令别进 git；认知坑见附录 B B.6 |
| `kubectl create secret generic db --from-file=pass.txt` | 整个文件作为一个键入柜 | 文件名即键名，解开是文件原文 |
| `kubectl get configmap app` | 列配置柜，DATA 列看装了几件 | `kubectl describe configmap app` 看键值明细 |
| `kubectl get pv` | 列集群里全部仓库（管理员视角） | `kubectl get pv,pvc` 一口气两样 |
| `kubectl get pvc` | 列申请单与绑定状态 | BOUND 才算到手；Pending 查 describe |
| `kubectl describe pvc wp-data` | 抠申请单档案，Events 说为什么没绑 | StorageClass 缺失的答案在这（附录 B B.6） |

> **SRE 贴士**：删 PVC 之前先问三句：谁还挂着它、回收策略是 Delete 还是 Retain、备份在哪——Retain 的卷删了 Pod 还能重建，Delete 的卷可能连数据一起清场。

详见第 13 章。

## A.12 弹性与包管理（第 15 章）

覆盖第 15 章。HPA 是「人多了自动加椅子」的弹性开关，Helm 是整套应用的货架与购物车——一个 release 就是按货架清单装好的一整船货。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `kubectl get hpa` | 看弹性开关的状态与目标值 | TARGETS 列 `<unknown>` 多半是 metrics-server 没装（附录 B B.6） |
| `helm repo add bitnami https://charts.bitnami.com/bitnami` | 添加货架（仓库） | `helm repo update` 刷新货架价签 |
| `helm search repo mariadb` | 货架上搜货 | `helm search repo bitnami/mariadb --versions`（看历史版本） |
| `helm install wp bitnami/wordpress` | 按清单装一整船货 | 配 `--set` 见下一行；`-f values.yaml` 走正式清单 |
| `helm install wp bitnami/wordpress --set service.type=NodePort` | 一行覆盖清单里的参数 | `--set 键=值` 应急；正式改动写 values.yaml |
| `helm upgrade wp bitnami/wordpress` | 按新清单升级这船货 | 配 `--set` 或 `-f values.yaml` |
| `helm rollback wp 1` | 回滚到发布版本 1 | `helm history wp` 先看版本号 |
| `helm history wp` | 看这个 release 的全部发布版本 | REVISION 列就是 rollback 的目标号 |
| `helm show values bitnami/wordpress` | 看清单上全部可调参数 | 改 values 前先读一遍，别靠猜键名 |
| `helm list` | 本机全部 release 清单 | `-A` 看所有命名空间 |
| `helm uninstall wp` | 退整船货（连资源一起清） | 数据类 release 先确认 PVC 归宿再卸 |

helm 日常三连（装 → 对单 → 会退）：

```bash
helm install wp bitnami/wordpress --set service.type=NodePort   # ① 装货
helm list                                                       # ② 对单
helm rollback wp 1                                              # ③ 出事就退（先止损）
```

> **SRE 贴士**：helm 的版本号是它自己的发布史，与镜像 tag 是两本账——回滚 release 只退「清单与参数」，镜像回不回去看清单里写的 tag。改 values 前先 `helm show values bitnami/wordpress` 看全部可调项。

详见第 15 章。

> 两张附录的分工最后说一遍：本附录管「命令长什么样」，附录 B 管「出事先敲哪一条」。再往前的宿主机手法（df、systemctl、journalctl、ss）在卷 1 附录 A 与卷 2 附录 A——三层拼起来，才是容器时代值班的完整工具墙。速查表是别人的，笔记才是自己的：每条命令真用过一次就画一道，画满五道的，才配进你自己的「附录 A」。
