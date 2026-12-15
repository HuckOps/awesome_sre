---
title: "附录 B 容器事故 30 坑"
sidebarTitle: "附录 B 事故 30 坑"
---

# 附录 B 容器事故 30 坑

> 这 30 条坑是卷4 全书 + 前三卷容器相关章节里，新手最先栽进去、老手也偶尔回头看的地方。体例与卷 2 附录 B、卷 3 附录 B 完全一致：按层分组，每坑一行四列——**症状**（你看到了什么）、**最可能原因**（按概率从高到低，最多三个）、**定位命令**（先敲哪条）、**解法与出处**（怎么修、正文哪章讲透了）。它是词典不是教材：每行都能独立用，读不透的回章节里补原理。

> **SRE 贴士**：排障永远先问「最近改了什么」。30 坑里一大半的答案不是「哪坏了」，而是「昨晚谁动了它」——发版、改 compose 谱子、升镜像、调资源限制，时间点对上了，一半的排查就可以直接跳过。改了什么 → 报什么错 → 先回滚 → 再找根因，这个顺序救过无数次凌晨三点的夜。

## 如何用这份表

**这一节解决什么问题：面对「容器 / 集群不对劲」，先有地图，再翻词典。**

卷 2 第 2 章讲过排障总法：**分层收窄**；卷 4 第 7 章把它落到容器世界，立了一条固定排障链：ps -a 看退出码 → inspect 实锤死因 → logs 读遗言 → 对症改谱重建。容器事故只有两大门派——**单机容器派**（第 2～8 章）与**集群派**（第 9～15 章）。下面这张总图把两大门派排成一张定位图，30 坑全部挂在上面：

```mermaid
flowchart TD
    A["现象：容器 / 集群不对劲"] --> B["第 1 层 引擎与宿主<br/>systemctl docker / df -h / journalctl"]
    B -->|"引擎活着"| C["第 2 层 镜像与构建<br/>pull 报错 / history / system df"]
    C -->|"图纸在手"| D["第 3 层 运行与数据<br/>ps -a 退出码 / logs / Mounts"]
    D -->|"单机无恙"| E["第 4 层 Compose 编排<br/>compose ps / config 干跑"]
    E -->|"栈没问题"| F["第 5 层 集群与调度<br/>kubectl get / describe Events"]
```

图怎么读：从「现象」出发自上而下，**哪层先断就停在哪层查**——引擎没起时别去查 PVC，CrashLoopBackOff 时别去重装 Docker。单机事故（B.1～B.4）走前四层，集群事故（B.5～B.6）直奔第五层；每层断了，翻下面对应分组。

动手前先过一遍「排障五步」，每一步只回答一个问题：

| 步骤 | 问自己 | 顺手用什么 |
| --- | --- | --- |
| ① 定现象 | 谁、从哪、访问什么、报什么错，原文记下来 | 截图 / 复制报错原文 |
| ② 问变更 | 最近 24 小时谁动过：发版、改谱、升镜像、调限制 | `history`、变更记录、问人 |
| ③ 分层测 | 按总图自上而下，哪层先断停哪层 | 各组的「起手式」 |
| ④ 找证据 | 退出码是多少、Events 说了什么、遗言是什么 | `docker ps -a` / `kubectl describe` / logs |
| ⑤ 定改法 | 先止损（回滚 / 重建），再根治（改谱 / 改镜像） | 改谱先干跑，重建优于手改 |

> **SRE 贴士**：**退出码是第一现场**。死因调查与刑侦一样，第一现场最先被破坏——别急着 restart 把现场冲掉。`docker ps -a` 的 `Exited (137)`、`kubectl get pods` 的 `CrashLoopBackOff`，都是死者留下的最后证词；先拍照（记退出码、存 logs），再动尸体重建。137 = 128 + 9（SIGKILL），首选怀疑 OOMKilled，用 inspect 实锤——完整链路见第 7 章。

按症状直接翻组（索引）：「command not found / Cannot connect / 权限 / 磁盘满」翻 B.1；「pull / build / 镜像大 / latest 变了」翻 B.2；「秒退 / 端口不通 / 数据丢 / OOM」翻 B.3；「up 起来不通 / down 误删 / .env / 解析」翻 B.4；「kind 卡住 / BackOff / Pending / svc 不通」翻 B.5；「Secret / PVC / HPA」翻 B.6。

30 坑总索引（知道坑名、忘了编号线索时用）：

| # | 坑 | 一句话特征 | 组 |
| --- | --- | --- | --- |
| 1 | docker: command not found | 命令压根不存在 | B.1 |
| 2 | Cannot connect to the Docker daemon | 引擎没起或没权限 | B.1 |
| 3 | docker.sock permission denied | 不在 docker 组 | B.1 |
| 4 | 磁盘满：装不上跑不动 | `df -h /` 水位见顶 | B.1 |
| 5 | podman 与 docker 命令打架 | alias 互抢、行为差异 | B.1 |
| 6 | pull 报 denied / timeout | 网络、名字、登录三嫌犯 | B.2 |
| 7 | build 半路失败 | 停在 Step N，看那层报错 | B.2 |
| 8 | 镜像太大 | 没多阶段、base 太胖 | B.2 |
| 9 | latest 又变了 | tag 漂移，锁版本 | B.2 |
| 10 | COPY 找不到文件 | .dockerignore 误伤 / 路径错 | B.2 |
| 11 | 密钥被 build 进镜像 | history 留痕 | B.2 |
| 12 | 容器起完就退 | CMD 非前台阻塞 | B.3 |
| 13 | 端口映射不通 | 漏 -p / 端口被占 | B.3 |
| 14 | 重启后数据丢了 | 没挂卷 | B.3 |
| 15 | volume 堆积没人清 | 匿名卷孤儿 + 没巡检 | B.3 |
| 16 | bind mount 权限错位 | UID 对不上 | B.3 |
| 17 | OOMKilled 137 | -m 太紧 / 泄漏 | B.3 |
| 18 | up 起来但访问不通 | depends_on 不等就绪 | B.4 |
| 19 | down 误删数据 | `-v` 连卷删 | B.4 |
| 20 | .env 没生效 | 插值与 env_file 混淆 | B.4 |
| 21 | 服务名解析失败 | 不同网络 / 名字敲错 | B.4 |
| 22 | 改了配置不生效 | restart 不重读谱子 | B.4 |
| 23 | kind create cluster 卡住 | 资源不足 / 拉镜像慢 | B.5 |
| 24 | ImagePullBackOff | 名字 / tag / 凭据 | B.5 |
| 25 | CrashLoopBackOff | env 缺失 / 探针太急 | B.5 |
| 26 | Pending | 资源不够 / PVC 没绑 | B.5 |
| 27 | Service 不通 endpoints 空 | selector 对不上 | B.5 |
| 28 | Secret 解开不是加密 | base64 ≠ 加密 | B.6 |
| 29 | PVC 一直 Pending | StorageClass 缺失 | B.6 |
| 30 | HPA 不扩 | metrics-server 没装 | B.6 |

排障路上反复出现的术语，先备好小抄（完整定义与类比都在对应章节）：

| 术语 | 一句话解释 | 详解 |
| --- | --- | --- |
| 镜像 / 容器 | 图纸与照图造出的箱：镜像只读分层，容器是它的一次运行 | 第 1、3 章 |
| 退出码 | 进程谢幕时报的数字，128 + 信号编号；137 是高频嫌犯 | 第 7 章 |
| OOMKilled | 内存超限被强杀（Out Of Memory，内存耗尽） | 第 7 章 |
| 卷（volume） | 引擎代管的寄存仓，容器死了数据还在 | 第 5 章 |
| bind mount | 直挂宿主目录；UID 错位是它的经典坑 | 第 5 章 |
| 构建上下文 | build 时递给引擎的整个目录快照，.dockerignore 管它 | 第 4 章 |
| 期望状态 | 你 apply 的声明；控制循环负责把现实掰成声明 | 第 9 章 |
| Pod | K8s 最小调度单位：一两只共命运的容器 | 第 9、11 章 |
| Events | 资源档案末尾的事件流水，K8s 排障金矿 | 第 10、11 章 |
| PVC / PV | 存储申请单与仓库本身；BOUND 才算到手 | 第 13 章 |
| metrics-server | HPA 的眼睛：不装它，弹性开关就是瞎的 | 第 15 章 |
| kind | 用一只 Docker 容器装下整个实验集群 | 第 10 章 |

宿主机手法 ↔ 容器手法对照（老手艺翻译成新工具，别在容器里重复造轮子）：

| 你想干什么 | 宿主机（卷 1 / 卷 2） | 容器（卷 4） |
| --- | --- | --- |
| 看服务活着吗 | `systemctl is-active nginx` | `docker ps` / `docker compose ps` |
| 看服务日志 | `journalctl -u nginx` | `docker logs` / `kubectl logs` |
| 看进程 | `ps aux` | `docker top` / `kubectl top pods` |
| 看磁盘 | `df -h /` | `df -h /` + `docker system df` |
| 改配置再生效 | 改文件 + `systemctl reload` | 改谱 / 改 yaml + `up -d` / `apply` |
| 批量下发 | Ansible（卷 2 第 13 章） | 镜像 + 声明式 yaml |

生产 vs 实验室对照（本卷的老规矩，同一个坑两边姿势不同）：

| 环节 | 实验室（book 云电脑 / kind） | 生产 |
| --- | --- | --- |
| 磁盘满 | 清镜像练手；`/` 已用 94%（卷 1 第 11 章实测），先看 `df -h /` | 告警线 80%，清理走变更单，先备份 |
| 删卷 / down -v | 敲了就敲了，重来就行 | 双人确认 + 核对最近备份时间 |
| exec 进容器改配置 | 练手可以 | 奶牛纪律：改谱重建，绝不手改（第 7 章） |
| kind 卡住 | 降规格重试，或关掉别的容器腾内存 | 不用 kind；资源走容量评审 |
| 回滚 | 随便回 | 回滚是止损第一动作，复盘另算 |

常见误动作对照（排障时最容易「帮倒忙」的几个反射，先戒掉再谈排障）：

| 误动作 | 为什么错 | 正确姿势 |
| --- | --- | --- |
| 容器一退就 restart 循环 | 现场被冲掉，死循环烧资源 | 先 ps -a 记退出码、logs 留遗言，再动 |
| 连不上就 `docker rm -f` 重建 | 没挂卷的数据陪葬 | 先 inspect 看 Mounts，确认数据归宿 |
| 磁盘满就 `system prune -a` | 未推送的镜像会被连锅端 | 先 `system df -v` 定点清理 |
| HPA 不扩就调 maxReplicas | 眼睛（metrics-server）没装，调再多也瞎 | 先 `get hpa` 看 TARGETS 是否 unknown |
| 把 docker.sock 挂进任意容器 | 等于把宿主 root 钥匙递出去 | 不可信容器永远不碰 docker.sock |

## B.1 安装与守护进程类（5 条）

**这一节解决什么问题：引擎本身没就位——命令找不到、守护进程没起、权限不对、磁盘不放行。** 引擎是码头作业系统，它没开门，一切集装箱话题都是空谈。systemd 手法另见卷 1 第 13 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `docker: command not found` | ① Docker 没装或没装成 ② 装的是 podman 等替身，PATH 里没有 docker ③ 用了过度精简的系统镜像 | `which docker`；`apt policy docker.io` | 按第 2 章两条安装路选一条装好；详见第 2 章 |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock` | ① dockerd 服务没起（重启后未自启）② 当前用户没权限（不在 docker 组）③ daemon.json 语法坏导致起不来 | `systemctl status docker`；`journalctl -u docker -n 50`；`id \| grep docker` | `enable --now` 起服务；加组后重新登录；修 JSON；详见第 2 章 |
| `permission denied … /var/run/docker.sock` | ① 用户不在 docker 组（最常见）② sudo 缺席 ③ sock 被挂进容器后属主错位 | `ls -l /var/run/docker.sock`；`id` | `usermod -aG docker 用户` 后**重新登录**才生效；详见第 2 章与第 8 章 |
| 磁盘满：装不上 / pull 失败 / 跑不动 | ① 根分区水位见顶（book 实测 `/` 已用 94%、余约 1 GiB）② 镜像与构建缓存堆爆 ③ 容器日志无轮转疯长 | `df -h /`；`docker system df -v`；`du -xh --max-depth=1 /var/lib/docker \| sort -h \| tail` | 定点清悬空镜像与缓存、配日志轮转、data-root 挪大盘（第 2 章装机小账）；详见第 3 章、第 7 章、卷 1 第 11 章 |
| podman 与 docker 命令打架 | ① 两个运行时共存、alias 互抢 ② 脚本写死 docker 但机器只装了 podman ③ 两家子命令行为细节不同 | `type -a docker`；`docker --version` 与 `podman --version` 对质 | 同一批机器统一运行时（第 2 章选路纪律：同源同路）；详见第 2 章 |

> **警告**：永远不要把 `/var/run/docker.sock` 挂给不可信容器。挂上 sock 等于把宿主机的 root 钥匙递过去——对方能在宿主机上随意起特权容器、挂载根分区，容器隔离当场归零。需要 CI 这类「要碰引擎」的服务时，把它放进受控的专用环境并最小化权限（第 8 章锁 8）。

```bash
# B.1 起手式：引擎三连，先确认码头开门没
systemctl status docker --no-pager        # ① 服务活着吗（inactive / dead 就是它）
journalctl -u docker -n 30 --no-pager     # ② 起不来时引擎自己怎么说
df -h /                                   # ③ 磁盘放行吗（book 水位 94% 的高危线）
```

> ①不通修服务，②读报错修配置（daemon.json 先过 `python3 -m json.tool`），③红了先清盘再谈跑容器——顺序不能反，磁盘满时连日志都写不进，排障会全面失真。

本组三坑深挖：

- **「Cannot connect」与「permission denied」是一对连体坑**：前者是「码头大门没开」（服务层），后者是「你有票但没盖章」（权限层）。先 systemctl 后 id，两层分开验；加组后必须**退出重新登录**才生效——老会话里的组员身份不会凭空刷新（卷 1 第 6 章）。
- **磁盘满的「满」有两本账**：`df -h /` 看整块盘，`docker system df` 看 Docker 户头——容器主机的磁盘意外走红，八成是 Images 与 Build Cache 两行贡献的。先查账再动手，`system prune -a` 是最后手段不是第一反射。
- **daemon.json 是「改一个字符全引擎罢工」的文件**：JSON 语法错会让 dockerd 拒绝启动，而它一罢工，全部容器陪葬。改动纪律：改前备份、改后 `python3 -m json.tool` 验语法、重启挑低峰——这套礼仪与改 sshd_config 前先开第二会话（卷 2 第 7 章）同源。

本组命令参数详解见附录 A 的 A.1、A.2、A.6。

## B.2 镜像与构建类（6 条）

**这一节解决什么问题：图纸（镜像）进港与自制六种翻车——拉不到、造不出、造太大、货不对板。** 原理在第 3 章，造镜手艺在第 4 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| pull 报 `denied` 或 `timeout` | ① 网络到 Hub 慢或被拦（国内环境常见）② 仓库名 / tag 拼错——「不存在」常伪装成 denied ③ 私有仓库没 `docker login` | 看 pull 报错原文；`docker login`；`curl -I https://registry-1.docker.io/v2/` 探路 | daemon.json 配 `registry-mirrors` 走加速、核对完整镜像名、login 后重拉；详见第 3 章 |
| build 半路失败 | ① 停在 Step N：那层的 RUN 命令本身报错 ② 构建上下文太大（node_modules / 数据目录全递进去了）③ 构建期拉包网络失败 | 看 build 停在哪一步的输出；`docker build --no-cache -t x .` 复现 | 修那层命令、写 .dockerignore 瘦上下文、指令按「少变在前」重排吃缓存；详见第 4 章 |
| 镜像太大（拉一次半天、盘很快红） | ① 没多阶段：编译工具链全进最终镜像 ② base 挑胖了（ubuntu 而非 alpine / slim）③ RUN 层里攒了缓存与文档 | `docker images`；`docker history 镜像` 看哪层最肥 | 多阶段构建只 COPY 产物、base 换小、层内合并清理；详见第 4 章（多阶段）、第 3 章（base 挑选） |
| `latest` 又变了（昨天还好好的） | ① Dockerfile 或 compose 里写了 latest ② 上游推新，同 tag 内容漂移 ③ 旧层缓存掩盖了变更 | `docker images --digests` 对内容指纹；`docker history` 看层 | 锁版本 tag 乃至 digest；latest 只许实验室玩；详见第 3 章（锁版本纪律） |
| build 报 `COPY failed: … not found` | ① 文件被 .dockerignore 误伤，根本没进上下文 ② COPY 路径相对**上下文根**而非 Dockerfile 所在地 ③ 大小写 / 拼写错 | 核对报错里的路径；`ls` 上下文根确认文件在不在；`--no-cache` 排除缓存干扰 | 修 .dockerignore、按上下文根写路径；详见第 4 章（上下文与 .dockerignore） |
| 怀疑密钥被 build 进镜像 | ① ENV / ARG 里硬编码了口令 ② 构建层里 wget / clone 带 token——层删了 history 也在 ③ 配置文件连口令一起 COPY 了 | `docker history --no-trunc 镜像 \| grep -iE "pass\|token\|secret"` | 口令改运行时注入（-e / secret）、密钥文件进 .dockerignore、泄了当已泄露轮换；详见第 4 章（警告）、第 8 章（密钥治理）、卷 3 第 5 章 |

```bash
# B.2 起手式：图纸三连
docker images --digests                   # ① 手里有哪些图纸、指纹是什么
docker history --no-trunc 嫌疑镜像         # ② 哪层最肥、哪层写了不该写的
docker system df -v                       # ③ 磁盘账到底花在谁身上
```

本组三坑深挖：

- **「denied」十有八九不是权限问题**：Docker Hub 对不存在的镜像也常回 denied（防枚举），先核对「仓库 / 组织 / 镜像：tag」全名，再谈网络与加速。镜像加速配在 daemon.json 的 `registry-mirrors`，改完要重启引擎（会带走全部容器，挑低峰）。
- **镜像太大是「层账」不是「文件账」**：`docker history` 每一行就是一层的开销；多阶段构建的本质是把编译工具链留在 builder 阶段、最终镜像只 COPY 产物端上桌——瘦身的不是文件，是「不上桌的锅碗瓢盆」。
- **latest 漂移属于供应链事故**：同一 tag 三个月前后的内容可以完全不同，出问题时连「回滚到哪版」都说不清。锁版本是第 3 章立的第一纪律，写进 Dockerfile 第一行（FROM）就生效。

本组命令参数详解见附录 A 的 A.2、A.3。

## B.3 运行与数据类（6 条）

**这一节解决什么问题：箱子跑起来之后的六种翻车——秒退、端口不通、数据蒸发、卷堆积、权限错位、内存爆。** 排障链固定四站见第 7 章；挂载与网络的原理在第 5 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 容器起完就退（docker ps 里没有它） | ① CMD 不是前台阻塞命令（如 `service nginx start` 后台化后 PID 1 谢幕）② 应用起来即崩，logs 有遗言 ③ 一次性任务跑完就退——这是正常行为 | `docker ps -a` 看退出码；`docker logs 容器` | CMD / ENTRYPOINT 一律 exec 形式前台运行；详见第 4 章（CMD 纪律）、第 7 章（排障链） |
| 端口映射不通（宿主访问 8080 无响应） | ① run / 谱里忘了 -p（或 ports 段拼错）② 宿主端口被占（Address already in use）③ 容器内应用只监听 127.0.0.1 | `docker port 容器`；`ss -tulnp \| grep 8080`；容器内 `curl 127.0.0.1:80` | 补发布、换宿主端口、应用改听 0.0.0.0；详见第 5 章、卷 2 第 2 章（端口探测） |
| 容器删了重建，数据没了 | ① 数据写在容器可写层、根本没挂卷 ② 挂了匿名卷，被 down -v / rm -v 陪葬 ③ 写进了 tmpfs 内存盘 | `docker inspect -f '{{json .Mounts}}' 容器`（看 Type / Source / Destination / RW 四字段） | 有状态数据一律具名卷；先查 Mounts 再动 rm；详见第 5 章（三种挂载） |
| volume 越攒越多没人清 | ① 匿名卷孤儿成堆（只写 `-v /data` 的后果）② 悬空镜像与构建缓存没回收 ③ 巡检清单里没有 system df | `docker volume ls`；`docker system df` | 定期对账后 prune；清单纪律「要么不挂，挂就具名」；详见第 5 章、第 3 章 |
| bind mount 挂进去就 Permission denied | ① 容器内进程 UID 与宿主目录属主对不上（UID 才是硬通货）② 目录属主缺失 / 权限过窄 | 容器内 `id`；宿主 `ls -ln 目录`（看数字 UID） | chown 对齐 / COPY --chown / 干脆回归 volume；详见第 5 章（UID 坑）、卷 1 第 6 章 |
| `Exited (137)` 反复出现 | ① -m 设太紧，正常业务就被杀 ② 应用内存泄漏 / 峰值超限 ③ 宿主整机内存告急触发内核 OOM | `docker inspect -f 'OOMKilled={{.State.OOMKilled}}' 容器`；`docker stats --no-stream` | inspect 实锤 OOMKilled 后放宽 -m 或治应用；详见第 7 章（排障链与资源三旋钮） |

```bash
# B.3 起手式：运行三连
docker ps -a                                              # ① 它死过吗、退出码是多少
docker logs --tail 200 嫌疑容器                            # ② 死前遗言（应用来得及说的话）
docker inspect -f 'OOMKilled={{.State.OOMKilled}} Exit={{.State.ExitCode}}' 嫌疑容器   # ③ 引擎侧死因实锤
```

本组三坑深挖：

- **「起完就退」的头号坑不在 Docker 在菜谱**：宿主机思维写出的 `service nginx start` 会把 nginx 打入后台、自己退出——容器里 PID 1 一退，整只箱子就算完事。CMD 的职责是**前台阻塞地当 1 号进程**，这条纪律第 4 章讲了整整一节。
- **OOM 的实锤在 inspect 不在 logs**：137 = 128 + 9（SIGKILL），但 SIGKILL 也可能来自人为 kill——`OOMKilled=true` 才是内存爆的唯一铁证。logs 靠得住的前提是应用来得及说话，所以两站都要走：inspect 定死因，logs 看病程。
- **UID 错位是「两边都没错却都不对」的典型**：容器里 nginx 用户是 uid 101、宿主目录属主是 uid 1000，谁看谁都是别人家的箱子。解法永远是把数字对齐（chown 或 COPY --chown），别试图改「用户名」——卷 1 第 6 章说过，内核只认 UID。

本组命令参数详解见附录 A 的 A.1、A.4、A.6。

## B.4 Compose 类（5 条）

**这一节解决什么问题：一谱多箱的五种翻车——起得来不通、删得干净过头、变量不生效、名字喊不应、改了白改。** 全部原理在第 6 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `up` 全部起来了，页面 / 接口就是不通 | ① depends_on 只等「启动」不等「就绪」，db 初始化没完 web 就抢跑 ② ports 段没写或写错宿主端口 ③ 服务仍在初始化（首次建库要几十秒） | `docker compose ps`（State 与端口）；`docker compose logs db --tail 50` | healthcheck + `condition: service_healthy` 等「体检合格」；详见第 6 章（depends_on 升级） |
| `down` 之后数据没了 | ① 习惯性带 `-v`——连卷一起删，数据陪葬 ② 把 down 当 restart 用 ③ 卷根本没建，数据一直在容器层 | 事后对账 `docker volume ls`；预防靠纪律 | down 默认留卷；删数据级操作双人确认；详见第 6 章（down 语义） |
| `.env` 改了没生效 | ① 混淆两种机制：`.env` 供 `${}` 插值（宿主侧）≠ `env_file:` 整包进容器 ② .env 不与 compose.yaml 同目录 ③ 改完只 restart 没重建 | `docker compose config \| grep 变量名`（渲染结果一眼见真值） | 分清插值与 env_file；改完 `up -d` 重建；详见第 6 章 |
| 服务间用服务名互访报「解析失败」 | ① 两服务被分进了不同自定义网络 ② 服务名敲错（下划线 / 连字符敏感）③ 某服务用了 host 网络脱离编排网络 | `docker compose ps`；`docker network inspect 项目_default`（看谁在网里） | 同一网络 + 服务名互访；跨网络要 connect；详见第 5 章（自定义 bridge）、第 6 章 |
| 改了 compose.yaml / Dockerfile，行为纹丝不动 | ① `restart` 不重读谱子（它是「重启旧箱」不是「按新谱造箱」）② 改了 Dockerfile 没 --build ③ 镜像 tag 没变，重建吃了缓存旧层 | `docker compose config` 干跑对比；`docker compose ps` 看容器 CREATED 时间 | **改谱之后 up -d**（铁律）；代码改动 `up -d --build`；详见第 6 章 |

```bash
# B.4 起手式：谱子三连
docker compose ps                          # ① 每只箱子什么状态、端口怎么发的
docker compose config --quiet              # ② 谱子语法过关吗（合格无输出）
docker compose logs --tail 100 服务名       # ③ 谁在报错（多箱日志分服务听）
```

本组三坑深挖：

- **「先干跑，再真跑」是 compose 的排障心法**：`docker compose config` 把渲染后的最终配置打出来，.env 生效没有、插值对了没有、端口发了没有，全部纸面可见——与卷 2 第 13 章 Ansible 的 `--check` 是同一套思想：不动机器，只验对错。
- **depends_on 的坑在「启动」与「就绪」一字之差**：容器起来了 ≠ 数据库能接客了。MariaDB 首次初始化要建系统表、设口令，抢跑的 web 只能连库失败——healthcheck 体检单 + `condition: service_healthy` 才是治本（第 6 章 6.5.4）。
- **`up -d` 是「智能重建」不是「全部重来」**：Compose 对比现役容器与谱子要求，只重建不一致的服务，卷原封挂着——所以「改谱之后 up -d」既安全又快速，别用 `down && up` 多此一举地添一次断档。

> **警告**：`docker compose down -v`、`docker volume rm`、删 PVC 都是「卷去数据亡」级操作——容器删了能按谱重建，卷删了就是真丢。生产环境执行前：**双人确认、核对最近备份时间、留操作记录**。手滑一次的代价，可能是一整晚的恢复（卷 3 第 4 章的备份课在这里兑现）。

本组命令参数详解见附录 A 的 A.5。

## B.5 K8s 集群与工作负载类（5 条）

**这一节解决什么问题：上了港口调度中心的五种翻车——港起不来、图纸拉不到、箱子反复崩、货压在码头不动、门牌后没人。** 集群概念在第 9 章，命令在第 10、11 章。kubectl 排障的两大金矿：`describe` 末尾的 Events 与 `logs --previous` 的遗言。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `kind create cluster` 卡住 / 失败 | ① 本机资源不足：内存或磁盘喂不饱节点容器（book 级小机先腾资源）② Docker 引擎没起或版本不兼容 ③ 首次拉节点镜像太慢（不是卡死，是慢） | 报错原文；`docker ps -a`（看 kindest/node 容器状态）；`df -h /`；`free -h` | 腾资源再试、关掉无关容器、给 Docker 升级；详见第 10 章 |
| Pod 卡在 `ImagePullBackOff` | ① 镜像名 / tag 拼错或仓库里根本没有 ② 私有仓库缺 imagePullSecrets ③ 节点出网到 registry 不通 | `kubectl describe pod`（Events 直说拉取失败原因）；`kubectl get pods` | 改对镜像全名、补拉取凭据、修节点网络；详见第 11 章 |
| Pod 卡在 `CrashLoopBackOff`（起来就崩、退避重试） | ① env / 配置缺失，应用启动即退 ② 探针配得太急（没就绪就被判死）③ command / args 错、依赖服务没到 | `kubectl logs pod --previous`（上一条命的遗言）；`kubectl describe pod` | 补 env / 配置、放宽探针 initialDelay、对齐依赖顺序；详见第 11 章 |
| Pod 一直 `Pending`（调度不下去） | ① requests 超过节点可分配资源 ② PVC 没绑成（卷没到手，货上不了船）③ 节点有污点 / 亲和性不满足 | `kubectl describe pod`（Events 直说「为什么调不动」）；`kubectl get pvc` | 调小 requests 或加节点；先修 PVC（回 B.6 第 29 条）；详见第 11 章、第 13 章 |
| Service 创建了但访问不通（endpoints 为空） | ① selector 与 Pod 标签对不上（门牌挂了、屋里没人）② Pod 没过 readiness，被摘出名单 ③ targetPort 与容器实际端口不符 | `kubectl get endpoints 服务名`；`kubectl get pods --show-labels`；`kubectl describe svc` | 对齐 selector 与标签、修探针、对齐端口；详见第 12 章 |

```bash
# B.5 起手式：kubectl 排障四连（背成肌肉记忆）
kubectl get pods -o wide                     # ① STATUS 与所在节点
kubectl describe pod 嫌疑pod                  # ② 末尾 Events：为什么，答案多半在这
kubectl logs 嫌疑pod --previous --tail 100    # ③ 上一条命的遗言（CrashLoop 专属）
kubectl get endpoints 嫌疑服务                # ④ 门牌后面有没有人（svc 不通第一问）
```

Pod 起不来分流图（STATUS 一列定去路）：

```mermaid
flowchart TD
    A["Pod 不对劲"] -->|"ImagePullBackOff"| B["查图纸<br/>名字 / tag / 凭据"]
    A -->|"CrashLoopBackOff"| C["查遗言<br/>logs --previous + Events"]
    A -->|"Pending"| D["查调度<br/>requests / PVC / 污点"]
    A -->|"Running 但不通"| E["查门牌<br/>endpoints / selector / 探针"]
```

本组三坑深挖：

- **BackOff 家族的名字自带翻译**：ImagePullBackOff 是「图纸没到手」，CrashLoopBackOff 是「到手了但反复崩」——前者查 Events 里的拉取报错，后者查 `--previous` 的遗言。两者都配「指数退避」，等几分钟再查比疯狂刷新更有效。
- **Pending 的答案永远在 Events**：`describe pod` 末尾会直说「Insufficient cpu」「pod has unbound immediate PersistentVolumeClaims」——一句话就是一个解法，别靠猜。资源不够先调 requests，PVC 没绑先回 B.6。
- **endpoints 为空是 Service 排障的分水岭**：它为空，问题在「门牌与屋」（selector / 标签 / readiness）；它有值却不通，问题在「屋里」（容器内应用 / 端口）——先分清这两截，再逐层收窄（第 12 章）。

本组命令参数详解见附录 A 的 A.8、A.9、A.10。

## B.6 配置存储与弹性类（3 条）

**这一节解决什么问题：配置、存储、弹性三件「不出错时没人想起」的事，各自埋着一颗认知雷。** 原理在第 13、15 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 「Secret 应该是加密的吧」——解开一看是明文可读 | ① Secret 本质是 base64 **编码**不是加密（认知坑，K8s 官方立场即如此）② 谁都有 get secret 权限，谁都能解 ③ Secret 文件被提交进了 git | `kubectl get secret 名 -o yaml`；`echo 值 \| base64 -d` | 权限最小化（RBAC 收口）、git 永不收留、泄了即轮换；集群级静态加密是进阶课题；详见第 13 章、第 8 章（密钥治理） |
| PVC 一直 `Pending` 不变 BOUND | ① StorageClass 没配 / 没有默认类（没人接单）② accessModes 申请了供给方做不到的模式 ③ 申请容量超限 | `kubectl describe pvc 名`（Events 直说差什么）；`kubectl get sc` | 配好 StorageClass 或指定默认类、对齐 accessModes 与容量；详见第 13 章 |
| HPA 不扩容 / TARGETS 列 `<unknown>` | ① metrics-server 没装——弹性开关没有眼睛 ② 容器没设 requests，利用率百分比算不出来 ③ 已到 maxReplicas 上限 | `kubectl get hpa`（unknown 即中招）；`kubectl top pods`（报错 = metrics 缺席） | 装 metrics-server、给容器补 requests、复核 maxReplicas；详见第 15 章 |

```bash
# B.6 起手式：三件套各一眼
kubectl get sc                              # ① 仓库供给方在册吗（PVC Pending 先看这）
kubectl get pvc                             # ② 申请单 BOUND 了吗
kubectl get hpa                             # ③ TARGETS 有数吗（unknown = metrics-server 缺席）
```

本组三坑深挖：

- **Secret 的「安全」来自权限不来自算法**：base64 两个等号就还原，能 `get` 就能看——它解决的是「口令不写在 yaml 明文里」，不解决「谁看得见」。真正的加密是集群级静态加密与外部密钥管理，第 13 章只立认知，生产另查官方文档。
- **PVC 的 Pending 多半是「没告诉集群去哪开仓库」**：申请单（PVC）写了，接单的（StorageClass）不在，单子只能一直挂着。`kubectl get sc` 十秒出结论。
- **HPA 的前提链是「眼睛 → 标尺 → 开关」**：metrics-server 是眼睛（没它指标拿不到），requests 是标尺（没它百分比算不出），二者齐了 HPA 才有资格扩容——排查顺序天然是 get hpa → top pods → 看 requests。

> **SRE 贴士**：这三条坑的共同点是「声明都写了，就是没人接活」——K8s 的期望状态要有人（控制器、供给方、metrics 组件）去兑现。声明不生效时，别反复改声明，先查「接活的那个部件」在不在。

## 速读两表：退出码与 Pod STATUS

**这一节解决什么问题：两列高频代号，30 条坑里一大半的「第一现场」。** 遇到不认识的代号，先回这两张表对号，再翻对应分组。

| 退出码（docker ps -a 括号里） | 一句含义 | 去哪条 |
| --- | --- | --- |
| 0 | 正常谢幕（任务跑完） | B.3 第 12 条的正常分支 |
| 137 | 128 + 9 被 SIGKILL，首选怀疑 OOM | B.3 第 17 条 |
| 125 | 引擎侧没跑起来（run 参数 / 端口冲突） | B.3 第 12 条 |
| 126 | 命令在但不可执行（权限 / 架构） | B.3 第 12 条 |
| 127 | 找不到命令（CMD 拼错 / 镜像里没有） | B.3 第 12 条 |

| Pod STATUS（kubectl get pods） | 一句含义 | 去哪条 |
| --- | --- | --- |
| Running | 在航 | 不通再查探针与 endpoints（B.5 第 27 条） |
| ContainerCreating | 造箱中（拉镜像 / 挂卷） | 卡住超两分钟查 Events，多为等 PVC（B.6 第 29 条） |
| ImagePullBackOff | 图纸拉不到 | B.5 第 24 条 |
| CrashLoopBackOff | 起来就崩循环重试 | B.5 第 25 条 |
| Pending | 调度不下 / 等卷 | B.5 第 26 条 |

| 容器 STATUS（docker ps -a，单机） | 一句含义 | 去哪条 |
| --- | --- | --- |
| Up X minutes | 在航 | 配 `docker stats --no-stream` 看吃水量 |
| Exited (N) | 已退场，N 是退出码 | 对号 A.6 / 本附录速读表的退出码列 |
| Restarting | 反复横跳（restart 策略在拉扯） | 先 stop 止血再取证（第 7 章贴士） |
| Created | 造好没起（或起了没跑成） | 查 run 报错与 events，多为 125 类引擎侧问题 |

> **SRE 贴士**（这条值得抄进值班手册）：**退出码与 STATUS 是第一现场，先拍照再动尸**。`kubectl describe` 的 Events 与 `docker inspect` 的 OOMKilled 都是「引擎侧独立证人」——它们与应用日志互相咬合时，结论才立得住；互相矛盾时，信引擎，因为应用可能已经来不及说话。

报错关键词 → 去哪组（看到英文报错先对关键词，别通读）：

| 你看到的原文 | 关键词 | 去哪组 |
| --- | --- | --- |
| `command not found` | 找不到命令 | B.1 |
| `Cannot connect to the Docker daemon` | 引擎失联 | B.1 |
| `permission denied … docker.sock` | 权限 / 套接字 | B.1 |
| `no space left on device` | 磁盘满 | B.1 第 4 条 |
| `pull access denied` / `i/o timeout` | 拉取失败 | B.2 |
| `COPY failed: … not found` | 上下文 / 路径 | B.2 第 10 条 |
| `bind: address already in use` | 端口被占 | B.3 第 13 条 |
| `back-off restarting failed container` | 反复崩溃 | B.5 第 25 条 |
| `0/N nodes are available` | 调度不下 | B.5 第 26 条 |

## 实战走查一：一次 OOMKilled 137 的完整定位

**这一节解决什么问题：把总图、五步法与排障链串成一条完整动线，看一坑怎么从「告警」走到「收工」。** 场景为示例：第 6 章的 wpstack 栈值班告警——WordPress 间歇性 502，`docker ps -a` 里 wp 多了几个 `Exited (137)`。

① 定现象——先复现并留证：

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}'
```

```text
NAMES                 STATUS
wpstack-wordpress-1   Exited (137) 2 minutes ago
wpstack-db-1          Up About an hour
```

（示例输出，你的环境会略有不同：STATUS 括号里的 137 就是第一现场。）

<!-- TODO-VERIFY: docker ps -a 显示 Exited (137) 现场 -->

② 问变更——`history \| tail -n 20` 显示半小时前有人把 compose 里的 `-m` 从 256m 改成 64m「省内存」。

③ 分层测——引擎活着（systemctl status docker 正常）、镜像在手（docker images 无异常），停在**第 3 层运行与数据**，翻 B.3 第 17 条。

④ 找证据——inspect 与 logs 双证人：

```bash
docker inspect -f 'OOMKilled={{.State.OOMKilled}} Exit={{.State.ExitCode}}' wpstack-wordpress-1
```

```text
OOMKilled=true Exit=137
```

（示例输出，你的环境会略有不同：OOMKilled=true 一锤定音；logs 只剩启动日志——应用没来得及喊。）

<!-- TODO-VERIFY: docker inspect OOMKilled=true 与 logs 戛然而止 -->

⑤ 定改法——先止损再根治：把 `-m` 放宽回 256m（第 7 章余量原则），改谱重建：

```bash
docker compose up -d wordpress
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8082/    # 200，收工（8082 是第 6 章演示端口）
```

复盘结论（写进 runbook）：资源限制的改动没走评审，「省内存」直接砍到业务水位以下。防复发：`-m` 改动列入变更单；给 `docker stats --no-stream` 加巡检（第 7 章），内存逼近上限即告警，而不是等内核动手。

## 实战走查二：一次 CrashLoopBackOff 的完整定位

**这一节解决什么问题：集群派事故的完整动线——K8s 不给你退出码小表，但给你 Events 与 `--previous`。** 场景为示例：第 11 章发布新版后，Pod 卡在 `CrashLoopBackOff`。

① 定现象——STATUS 与重启次数：

```bash
kubectl get pods
```

```text
NAME                   READY   STATUS             RESTARTS   AGE
web-7d9f8c6b5-xk2pv    0/1     CrashLoopBackOff   4 (1m ago) 6m
```

（示例输出，你的环境会略有不同：RESTARTS 在涨 = 它一直在死循环。）

<!-- TODO-VERIFY: kubectl get pods 显示 CrashLoopBackOff -->

② 问变更——刚 `set image` 发布了新版，第一个嫌疑就是它；回滚预案先备在手（`kubectl rollout undo deploy/web`）。

③ 找证据——Events 与遗言双证人：

```bash
kubectl describe pod web-7d9f8c6b5-xk2pv | tail -20     # ① Events：Back-off restarting failed container
kubectl logs web-7d9f8c6b5-xk2pv --previous --tail 30   # ② 遗言：panic: required env DATABASE_URL not set
```

（示例输出，你的环境会略有不同：遗言直指 env 缺失——镜像没问题，是声明书少写了变量。）

<!-- TODO-VERIFY: describe Events 与 logs --previous（env 缺失遗言） -->

④ 定改法——两种顺序，按脸熟选：环境变量十秒能补好，就补 yaml 再 `apply`；一时补不齐，就先 `kubectl rollout undo deploy/web` 止损，回头再补。

```bash
kubectl rollout undo deploy/web      # 先止损：回上一版（先止损再根治的老规矩）
# 补 env 后 kubectl apply -f deploy.yaml → kubectl rollout status deploy/web 盯到 Complete
```

⑤ 验收——回滚或补齐后各看一眼，确认 RESTARTS 不再增长：

```bash
kubectl rollout status deploy/web
kubectl get pods    # STATUS 应回 Running、RESTARTS 定格
```

（示例输出，你的环境会略有不同。）

<!-- TODO-VERIFY: rollout status 成功与 get pods 恢复 Running -->

复盘结论（写进 runbook）：发布的 yaml 没走 config 干跑与 staging 验证，env 校验缺位。防复发：发布清单加「apply 前必过 lint 与 staging」两项；探针 initialDelay 按应用冷启动时间放宽（第 11 章）。

## 复盘：把每一次事故变成一条 runbook

30 坑都修完不算完，出过的事故要沉淀。每次排障结束用这张表收尾，下次同类问题直接翻你的 runbook：

| 复盘三问 | 写进文档的内容 | 沉淀动作 |
| --- | --- | --- |
| 怎么发现的？ | 告警来源 / 用户反馈 / 巡检命令 | 固化成监控项与巡检脚本（第 7 章 stats / events） |
| 怎么定位的？ | 实际起作用的命令链与关键输出（脱敏后） | 写进 runbook，附「输出怎么读」 |
| 怎么防复发？ | 根因 + 对应的配置 / 流程改动 | 改谱进 git、改流程写进值班手册 |

runbook 模板（一次一坑，写完入库，下次照单抓药）：

```text
# runbook：<坑名>
现象：<报警原文 + 一句人话翻译>
影响面：<哪些用户 / 接口 / 时段>
定位：<实际起效的命令链，含关键输出一行>
解法：<止损动作 + 根治动作>
防复发：<配置 / 流程改动，验收命令>
出处：卷4 附录 B 第 N 条；变更单 <链接或日期>
```

值班第一分钟清单（脑子一片空白时的机械动作，按序走）：

```bash
docker ps -a                     # ① 单机：谁死过、退出码多少
docker logs --tail 100 嫌疑容器    # ② 遗言
kubectl get pods -o wide         # ③ 集群：STATUS 分流
kubectl describe pod 嫌疑pod      # ④ Events 说为什么
history \| tail -n 20             # ⑤ 最近谁动过它
```

> **SRE 贴士**：附录 A 管命令，本附录管思路，你自己的 runbook 管「你们家」的坑。三条腿都齐了，凌晨的告警才叫「按流程走」，而不叫「靠勇气上」。

