---
title: "第 8 章 容器安全：集装箱的门锁"
sidebarTitle: "第 8 章 容器安全"
---

# 第 8 章 容器安全：集装箱的门锁

> 第 6 章你用 Compose 把整套服务装进了集装箱，第 7 章学会了给集装箱装仪表盘——但门锁还没装。这一章讲容器的「门与锁」：**隔离到底有多结实**（共享内核的代价）、**箱子里的进程是谁在开**（root 问题）、**钥匙怎么拆零售**（capabilities 与最小权限清单）、**口令藏在哪**（密钥治理），最后用 Trivy 给每只箱子做一次「进场安检」。容器安全不是一门新学科——它是卷 3 第 5 章「最小权限」思想在集装箱上的延伸，而且本章的十把锁，每一把都能在五分钟内上好。

> **本章目标**
> - 能说清容器与虚拟机的隔离强度差异，以及「逃逸」风险的来源与斩断点。
> - 能解释容器内 root 与宿主 root 的关系，并用 USER/--user 把容器降权到普通用户。
> - 能按 10 项清单逐把上锁：固定镜像版本、--read-only、--cap-drop=ALL、no-new-privileges 等。
> - 能说清环境变量传口令的三条暴露路径，并改用 compose secrets 文件挂载。
> - 能安装 Trivy 完成一次镜像扫描，读懂 HIGH/CRITICAL 分级并给出修复动作。

<br />

## 8.1 先建心智模型：一堵墙和一层纱

**这一节解决什么问题：安全加固的参数又多又散，先回答「容器到底有多怕出事」，建立能装下所有命令的心智模型，再逐把上锁。**

### 8.1.1 共享内核：隔离强度天生比虚拟机低一档

这一节解决一个问题：第 1 章讲过容器与虚拟机的区别，为什么到了安全章节还要旧事重提？——因为隔离强度直接决定「出事之后的最大损失」。

回扣第 1 章那张心智图：虚拟机是**一户一栋独立小楼**——每台虚拟机里装着一整套自己的操作系统内核，客人与客人之间隔着一道名为 Hypervisor（虚拟机监控器）的混凝土墙；容器是**同一栋楼里的一间间集装箱**——所有容器共用宿主机的一个 Linux 内核，隔离靠的是 namespace（卷 1 第 9 章见过的进程视图分离）与 cgroups（第 7 章的资源限制）这些「软隔断」。

```mermaid
flowchart TB
    subgraph VM["虚拟机：一户一栋独立小楼"]
        V1["应用 A"] --> V2["A 自己的内核"]
        V3["应用 B"] --> V4["B 自己的内核"]
        V2 --> V5["Hypervisor<br/>混凝土墙"]
        V4 --> V5
    end
    V5 --> H["宿主机硬件"]
```

```mermaid
flowchart TB
    subgraph CT["容器：一栋楼里的一间间集装箱"]
        C1["应用 A"] --> CK["共享宿主内核<br/>一层纱"]
        C2["应用 B"] --> CK
    end
    CK --> HOST["宿主机 Linux 内核"]
```

读图：虚拟机的隔离边界在**硬件虚拟化层**——想从一间屋溜进另一间，得先翻过 Hypervisor 这堵混凝土墙；容器的隔离边界在**内核的软隔断**——所有箱子里外是同一个内核，隔断一旦被突破，就是「一栋楼」级别的事故。这就是安全圈常说的**逃逸（Escape，容器内进程突破隔离、拿到宿主机权限）**：在虚拟机里叫「隔壁着火」，在容器里可能叫「整栋楼着火」。

于是本章的第一个结论：**容器的隔离强度天生比虚拟机低一档，门锁就要比别人多上几把。**虚拟机把宝押在「墙够厚」，容器把宝押在「每间屋的门锁够多」——下面 8.2 到 8.6 的每一节，都是在给这间集装箱加锁。

> **警告**：不要因为「容器跑的是我自己的代码」就放松警惕。逃逸的入口几乎从来不是你写的业务代码，而是**共享的内核与配置疏忽**——一个内核高危漏洞（CVE，Common Vulnerabilities and Exposures，公开漏洞编号）就足以让精心部署的业务一夜之间变成别人的跳板。容器安全的第一课：假设箱子终有一天会被撬，把损失半径提前锁小。

### 8.1.2 威胁画像：四扇没上锁的门

这一节解决一个问题：容器安全的攻击面到底在哪？把最常见的四条入侵路径画成四扇门，逐扇检查：

| 门 | 威胁 | 典型剧本 |
| --- | --- | --- |
| 门一：镜像有洞 | 基础镜像或依赖库带着已知 CVE 上线 | 用了两年的 `nginx:latest` 里躺着一个修复早已发布、但镜像从没重建过的 CRITICAL 漏洞 |
| 门二：进程跑 root | 容器内进程默认以 uid=0 运行 | 应用被打了一行命令注入，攻击者直接就是容器内 root——离宿主机只隔一层纱 |
| 门三：权限过大 | --privileged、挂 docker.sock、全量 capabilities | 图省事挂了宿主的 docker.sock，等于把宿主机 root 双手奉上 |
| 门四：密钥进镜像 | 数据库口令写进 Dockerfile、环境变量或镜像层 | 第 4 章警告过的 `docker history` 一翻就见口令，镜像一推公网仓库全网可翻 |

注意四扇门的共同点：**没有一扇门需要「黑客大神」，全是配置疏忽。**这也决定了本章的写法——不谈攻防玄学，只谈怎么把这四扇门挨个锁上：门一交给 8.5 节的扫描，门二交给 8.2 节的降权，门三交给 8.3 节的清单，门四交给 8.4 节的密钥治理。

这四扇门与卷 3 第 5 章数据库加固的四件事（柜门朝向、钥匙分把、钥匙保管、监控探头）是同一套思想的两张考卷：**最小权限原则（Principle of Least Privilege，只给完成工作所必需的权限，一毫米都不多给）**。数据库那边，最小权限落在「业务账号只授四件套」；容器这边，落在「进程降权、能力位按需零售、密钥单独管」。SRE 的安全功夫，跨技术栈迁移的从来不是命令，是这一条原则。

<br />

## 8.2 root 问题：容器里的 root 是谁的 root

**这一节解决什么问题：Docker 默认让容器内进程以 root 运行——这个 root 和宿主机的 root 是什么关系？危险到什么程度？怎么把进程降回普通人？**

### 8.2.1 容器内 root ≠ 宿主 root，但危险相邻

这一节解决一个问题：有人说「容器里的 root 被 namespace 关着，不是真 root」，有人说「容器里的 root 等于宿主 root」——哪个对？都对一半。

先说「不是」的那一半：容器内进程看到的 uid=0，经过 namespace 映射，**看不见也摸不着**宿主机上的大部分资源——列不出宿主机的进程（PID namespace 隔离）、挂不了宿主机的磁盘、改不了宿主机的网络配置。第 6 章 Compose 里那些容器互不干扰，靠的就是这套隔断。

再说「危险相邻」的那一半：uid=0 在 Linux 内核眼里是**特权身份**——大量系统调用只对 uid=0 放行。把「容器内 root + 内核漏洞 + 多余的 capabilities」三个条件凑齐，容器内的 root 就能一步步跨过软隔断，变成宿主机的 root：

```mermaid
flowchart LR
    A["应用漏洞<br/>拿到容器内命令执行"] --> B["容器内 root<br/>uid=0 起步"]
    B --> C["内核漏洞或多余 capabilities<br/>跨过 namespace 软隔断"]
    C --> D["宿主机 root 沦陷<br/>同机所有容器与数据遭殃"]
```

读图：这是一条真实的逃逸路径（历史上多个内核 CVE 都按这个剧本走），每一环都有对应的安全机制可以斩断——**降权斩第一环，收 capabilities 斩第三环**。我们要做的，就是让攻击者在每一环都撞墙。

### 8.2.2 Dockerfile 里写 USER：让进程生来就是普通人

这一节解决一个问题：默认 root 怎么破？——在镜像里创建一个普通用户，并在启动前切换过去（第 4 章 Dockerfile 指令的实战补全）。

```dockerfile
FROM python:3.13-slim

WORKDIR /app

# 先装依赖，再建用户——利用分层缓存（第 3 章）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt \
    && useradd --create-home --uid 10001 appuser

COPY . .

# 关键一行：之后的进程都以 appuser 运行
USER appuser

CMD ["python", "app.py"]
```

逐行读：`useradd --uid 10001` 建一个 uid 为 10001 的普通用户（用 10001 而不是 1000，是为了避开宿主机上常见用户占用的 uid 段，挂卷时属主更好对齐——卷 1 第 6 章的用户知识在这里派上用场）；`USER appuser` 之后的指令与容器启动进程，全部以这个身份运行——**应用从此没有资格碰容器里任何需要 root 的东西**，命令注入进来的 shell 也一样。

验证方法——起一个容器跑 `id`：

```bash
docker run --rm demo-web:1.4.2 id
```

示例输出（你的环境会略有不同）：

```text
uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)
```

<!-- TODO-VERIFY: docker run --rm demo-web:1.4.2 id -->

输出怎么读：uid=10001 而不是 0——降权生效。对比一下不加 USER 的镜像，同一命令会输出 `uid=0(root) gid=0(root) groups=0(root)`。一行 Dockerfile，攻击面立刻窄一档。

> **SRE 贴士**：写 Dockerfile 时把 USER 放在 **COPY 业务代码之后、CMD 之前**。放太早（比如在 pip install 之前）会让后续构建步骤没有 root 身份而报错；另外，应用若需要写数据目录（如 /app/data），记得在 USER 之前用 root 把目录 chown 给 appuser——**构建期有 root、运行期没有**，是这个模式的正确分工。

### 8.2.3 运行时兜底：--user 覆盖与 user namespace remap

这一节解决一个问题：镜像不是自己写的（比如直接用官方镜像），改不了 Dockerfile 怎么降权？——运行时用 `--user` 覆盖。

```bash
docker run --rm --user 10001:10001 nginx:1.26.3 id
```

示例输出（你的环境会略有不同）：

```text
uid=10001 gid=10001
```

<!-- TODO-VERIFY: docker run --rm --user 10001:10001 nginx:1.26.3 id -->

`--user UID:GID` 直接指定进程身份，优先级高于镜像里的 USER。注意它有副作用：以非 root 跑官方 nginx 这类镜像，会因无法绑定 80 端口、无法写 /var/cache/nginx 而启动失败——所以 8.3 节的「端口非特权」与官方的 nginx-unprivileged 这类非特权变体镜像经常配套出现。本书的分工建议：自己写的应用优先在 Dockerfile 里写死 USER（镜像自带降权，谁跑都安全）；`--user` 留给兜底与临时覆盖。

还有一句要交代的是 **user namespace remap（用户命名空间重映射）**：在 Docker 的 daemon.json 里开启 `userns-remap` 后，容器内的 root 会被整体映射成宿主机上一个毫无特权的普通用户——「集装箱里的 root」在宿主机眼里只是个普通工人，这是把 8.2.1 那个「危险相邻」再推远一步的手段。代价是所有卷的属主权限都要重新对齐，工程量不小——本书将其列为「知道有这回事，生产评估后再上」的进阶项。

> **SRE 贴士**：判断「我的容器是不是在裸奔」只要一条命令：`docker exec 容器名 id`。输出 uid=0 就是没降权——把它加进巡检脚本，比读十篇安全文章都实在。

### 8.2.4 namespace 实感：三条探针

这一节解决一个问题：「容器里的 root 被 namespace 关着」到底是种什么体感？——三条小探针亲手摸一遍，8.2.1 的结论就从「背下来」变成「见过」。

**探针一：进程视图。**容器内执行 `ps -e`（宿主机上这是卷 1 第 9 章看全机进程的老命令）：

```bash
docker exec demo-web ps -e
```

示例输出（你的环境会略有不同）：

```text
PID   USER     TIME  COMMAND
    1 appuser  0:00  python app.py
    7 appuser  0:00  {python} /usr/local/bin/python app.py
```

<!-- TODO-VERIFY: docker exec demo-web ps -e -->

输出怎么读：容器里只看得见自己的两三个进程——PID=1 是我们的应用，宿主机上成百上千的进程被 PID namespace 整个挡住了。同一时刻在宿主机上跑 `ps -e | wc -l`（卷 1 第 7 章的管道计数），数字是两位数往上——这就是「看不见宿主」的直观对比。

**探针二：文件写入。**让降权进程试着往系统目录写文件：

```bash
docker exec demo-web touch /usr/bin/probe
```

示例输出（你的环境会略有不同）：

```text
touch: cannot touch '/usr/bin/probe': Permission denied
```

<!-- TODO-VERIFY: docker exec demo-web touch /usr/bin/probe（应报权限拒绝） -->

输出怎么读：`Permission denied`——uid=10001 对属主是 root 的目录没有写权。如果上一条探针的输出是 `uid=0(root)` 却依然写不进，检查是不是用了 `--read-only`（8.3 的锁 4，连 root 都写不了）——两道锁方向不同：**降权是「没资格」，read-only 是「门焊死」**。

**探针三：配置核对。**不进容器、从外面读容器的安全配置（下一节验锁的正式工具，先混个脸熟）：

```bash
docker inspect demo-web --format 'User={{.Config.User}}'
```

示例输出（你的环境会略有不同）：

```text
User=appuser
```

<!-- TODO-VERIFY: docker inspect demo-web --format 'User={{.Config.User}}' -->

输出怎么读：镜像里写死的 USER 会出现在 `.Config.User`——探针一看进程、二看文件、三看配置，三条对上，降权才算坐实。

<br />

## 8.3 最小权限清单：给集装箱上十把锁

**这一节解决什么问题：容器安全的动作零散在几十个 flag 里，收拢成一张 10 项清单——这是本章主线。每一项都给出「防什么 + 怎么检查」，本节末尾有一条例行连招。**

### 8.3.1 清单总览：十把锁

这一节解决一个问题：锁太多怕漏、怕忘——先把十把锁全亮出来，接下来逐把讲原理与用法：

| # | 锁 | 防什么 | 检查办法 |
| --- | --- | --- | --- |
| 1 | 镜像固定 tag，关键场合用 digest | 「悄悄换货」与不可复现构建 | `docker inspect 镜像 \| grep RepoDigests` |
| 2 | 最小镜像面：slim 基础镜像、少装包 | 漏洞暴露面与事故半径 | `docker history` 看装了什么 |
| 3 | 非 root 运行（8.2 节） | 容器内提权的起步价 | `docker exec 容器 id` 非 uid=0 |
| 4 | `--read-only` 只读根文件系统 | 篡改与植入 webshell | `docker inspect` 看 ReadonlyRootfs |
| 5 | `--cap-drop=ALL` 按需 `--cap-add` | 多余的能力位 | `docker inspect` 看 CapDrop |
| 6 | `--security-opt no-new-privileges` | setuid 二次提权 | `docker inspect` 看 SecurityOpt |
| 7 | 端口非特权（监听 >1024） | 为绑低位端口保留能力 | 容器内 `ss -tlnp` 全是高位端口 |
| 8 | 不挂 docker.sock | 交出宿主机 root（8.3.4） | `docker inspect` 看 Mounts |
| 9 | 不用 `--privileged` | 约等于关掉全部隔离 | `docker inspect` 看 Privileged |
| 10 | 资源 limit（回扣第 7 章） | 挖矿与失控吃光宿主资源 | `docker inspect` 看 Memory/Cpus |

> **SRE 贴士**：这十把锁不是「上线前一次性」的，而是三层节奏：1、2 在构建期（CI 里做），3–10 在运行期（部署清单里写死），全部进季度自查——卷 3 第 5 章那张自查表怎么用，这张就怎么用。锁是会被「图省事」一条条拆掉的，清单的意义就是让拆锁行为可见。

### 8.3.2 镜像侧：固定版本与最小暴露面（锁 1、2）

这一节解决一个问题：第 3 章讲过分层与 tag，怎么落到安全上？

**锁 1——固定 tag，关键场合用 digest。**`image: nginx` 这种连 tag 都省的写法，等于每次拉取都接受「任何版本」；`:latest` 看着像锁，其实是一把会自己松动的锁——它只指向「仓库里最新的那个」，上游一更新，你的 `docker compose up -d` 就可能拉到没验证过的新版本（第 6 章提过这个坑）。规范写法是**具体版本号**：

```yaml
services:
  web:
    image: nginx:1.26.3
```

要求更严的场合（发布制品、合规审计）再进一步锁 **digest（内容摘要，镜像内容的 sha256 指纹）**：

```yaml
services:
  web:
    image: nginx:1.26.3@sha256:3d1a3c8a5d1f0a2b9c7e6d5f4a3b2c1d0e9f8a7b6c5d4e3f2a1b0c9d8e7f6a5b
```

digest 的语义：内容变了，digest 就变——锁 digest 等于锁「这批货的指纹」，仓库里同名 tag 被换货也骗不过你。但 digest 不会自己升级：上游发了安全修复，你不改 digest 就永远停在旧版。所以正确姿势是「**锁定 + 定期主动升级**」（何时动、往哪儿动，看 8.5 节的扫描结果）。

**锁 2——最小镜像面。**镜像里装的每一个包，都是漏洞的潜在宿主。第 4 章讲过用 `python:3.13-slim` 替代完整版、用 `--no-cache-dir` 不留 pip 缓存——现在从安全角度再看一遍这些动作：slim 系列比完整镜像少几百 MB 的系统包，意味着 CVE 数量常常少一个量级（8.5 节的扫描会给你直观对比）。三条例行纪律：

- 基础镜像选 slim/alpine 变体；运行镜像里不装 `curl`、`vim`、`build-essential` 这类「顺手装上」的工具（调试需求留给 `docker exec` 或专门的 debug 变体镜像）；
- 多阶段构建（第 4 章）把编译工具链留在构建层，运行层只放产物；
- 装完就清：`apt-get clean && rm -rf /var/lib/apt/lists/*` 与 `pip --no-cache-dir` 是固定搭配。

### 8.3.3 文件系统与提权链：read-only、capabilities、no-new-privileges（锁 4、5、6）

这一节解决一个问题：就算进程降了权，它还能写文件、还能用自带的多余能力干什么坏事？——三把锁把「提权链」逐段斩断。

**锁 4——`--read-only`：车厢上封条。**把容器的根文件系统整个设为只读，运行期谁也改不了车厢内容——webshell、后门文件、篡改过的配置统统写不进去。应用确实要写的位置单独开口：临时文件给内存盘 `--tmpfs /tmp`，持久数据挂卷（第 5 章），日志走 stdout（第 7 章）。

**锁 5——`--cap-drop=ALL`：把 root 权限拆零售。**先讲清 **capabilities（能力位）**是什么：Linux 内核把 root 手里的特权拆成了几十个独立的小权——把「root 权限」这个整批批发的大权，拆成一件件零售的小货。默认情况下 Docker 给容器保留了一个「常规套餐」（含 CHOWN、SETUID、NET_BIND_SERVICE 等十几项），但普通 Web 应用往往一件都用不上。`--cap-drop=ALL` 先全部没收，需要哪件再 `--cap-add` 零购一件：

| 能力位 | 零售价目（能干什么） | Web 应用需要吗 |
| --- | --- | --- |
| CAP_NET_BIND_SERVICE | 绑定 1024 以下的特权端口 | 通常不需要（见锁 7 的端口非特权） |
| CAP_NET_ADMIN | 改路由、网卡、防火墙规则 | 不需要 |
| CAP_SYS_TIME | 改系统时间 | 不需要（时钟归宿主机管，卷 2 第 10 章） |
| CAP_SYS_ADMIN | 挂载文件系统等一大包特权 | 绝对不需要（拿到它约等于半个 root） |
| CAP_CHOWN | 改文件属主 | 不需要（属主在镜像里已 chown 好） |

**锁 6——`--security-opt no-new-privileges`：工牌不许中途升级。**Linux 的 setuid 机制允许普通用户执行某个特殊程序时临时变成 root（卷 1 第 6 章埋过这颗雷）——镜像里若藏了一个 setuid-root 的小工具，降权进程就能借它二次提权。`no-new-privileges` 一刀切死：**容器内进程进门时是什么工牌，之后还是什么工牌，中途禁止升级**（工牌门禁的规矩：临时工的卡刷不开行政区的门，也刷不出一张新卡）。

> **SRE 贴士**：先 `--cap-drop=ALL` 再按需 `--cap-add`，而不是默认全给再猜。应用若因能力不足报 `Operation not permitted`，报错场景（绑端口？改时间？挂目录？）会直接告诉你该零购哪一件——报错在这里是路标，不是故障。

### 8.3.4 端口与挂载：端口非特权、不挂 docker.sock、禁 --privileged（锁 7、8、9）

这一节解决一个问题：端口怎么选才不用留能力？挂载清单里哪一项是绝对红线？

**锁 7——端口非特权。**监听 1024 以下的「特权端口」需要 CAP_NET_BIND_SERVICE 这件能力；监听 8080 这样的高位端口，**一件能力都不用给**。所以容器的规范姿势是：应用本身监听高位端口（>1024），80/443 由宿主机的 nginx 反向代理顶在前头（卷 2 第 8 章的老架构）——好巧不巧，卷 3 第 5 章提过本书实验平台发布端口也只接受 1024～65535，同一个思路：**低位端口是稀缺的门牌，高位端口人人能挂**。

**锁 8——别挂 docker.sock：本章最重的一条警告。**有些「管理类」工具的教程会让你把宿主机的 `/var/run/docker.sock` 挂进容器（`-v /var/run/docker.sock:/var/run/docker.sock`）。第 2 章讲过：docker 命令的本质是与 Docker 守护进程对话，而守护进程是宿主机上的 root——**能对 Docker 守护进程下指令，就等于拥有宿主机 root**。挂了 socket 的容器里，任何拿到命令执行的进程都能起一个把宿主根目录整个挂进去的新容器：

```mermaid
flowchart LR
    A["容器挂载<br/>/var/run/docker.sock"] --> B["容器内可对 Docker 守护进程<br/>下任意指令"]
    B --> C["起一个挂载宿主根目录的<br/>新容器"]
    C --> D["宿主机 root 沦陷<br/>第 2 章的等价关系被反向利用"]
```

读图：四步全是「合法操作」，没有任何一步触发报错——这就是它危险的地方。管理面板、CI 执行器这类「确实要摸 Docker」的容器，要么跑在独立的机器上（炸也是炸实验机），要么用权限收窄的受控代理替代裸 socket。

**锁 9——不用 `--privileged`。**它是锁 5 与锁 8 的总和反面：所有能力位全给、宿主设备全开，约等于把 8.1 的软隔断整个拆掉。学习环境里偶尔为特殊实验妥协一次可以理解，生产部署清单里出现它按事故处理。

> **警告**：任何容器要求挂载 `/var/run/docker.sock`，都要当作「把宿主机 root 交出去」来审批——因为 docker CLI（以及 Docker API）等价于 root，这是第 2 章讲过的等价关系。审批问题只有三个：这个容器为什么需要摸 Docker？能不能不摸？能不能跑在专门的机器上？三个问题答不满意，就不同意挂。

### 8.3.5 资源 limit 与例行连招（锁 10）

这一节解决一个问题：资源限制为什么也出现在安全清单里？——因为安全不只是「防进来」，还有「进来之后的破坏半径」。

第 7 章学过 `--memory` 与 `--cpus` 是稳定性手段（防 OOM、防争抢）；在安全语境下它们是**爆炸半径控制**：容器被入侵后最常见的行为是挖矿——没有 limit 时，一个挖矿进程能吃光整台宿主机的 CPU，把同机的所有容器全部拖垮；有 `--cpus 0.5` 时，它最多只能烧掉自己那半核，而且第 7 章的资源告警会比入侵者更早叫出声。

十把锁上齐之后，一条「例行连招」把常用项一次敲完（示例以第 4 章的 demo-web 为例）：

```bash
docker run -d \
  --name demo-web \
  --user 10001:10001 \
  --read-only \
  --tmpfs /tmp \
  --cap-drop=ALL \
  --security-opt no-new-privileges \
  -p 8080:8080 \
  --memory 512m \
  --cpus 0.5 \
  demo-web:1.4.2
```

逐项读：`--user` 降权（锁 3）→ `--read-only` 封车厢、`--tmpfs /tmp` 给临时文件开口（锁 4）→ `--cap-drop=ALL` 能力全没收（锁 5）→ `no-new-privileges` 禁中途升级（锁 6）→ `-p 8080:8080` 高位端口、不用零购能力（锁 7）→ `--memory/--cpus` 爆炸半径（锁 10）。这套 flag 在 compose 里的等价写法（第 6 章的 YAML 结构，字段照搬）：

```yaml
services:
  web:
    image: demo-web:1.4.2
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges
    ports:
      - "8080:8080"
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "0.5"
```

以后每写一份 compose 或部署清单，把这张表当模板核对一遍——十把锁的「肌肉记忆」就是这么练出来的。

### 8.3.6 验锁：一条 docker inspect 查九项

这一节解决一个问题：锁上没上，不能靠「我记得加过」——一条命令从容器配置里把九项读出来核对。

```bash
docker inspect demo-web --format 'User={{.Config.User}} | Readonly={{.HostConfig.ReadonlyRootfs}} | CapDrop={{.HostConfig.CapDrop}} | CapAdd={{.HostConfig.CapAdd}} | SecurityOpt={{.HostConfig.SecurityOpt}} | Privileged={{.HostConfig.Privileged}} | Memory={{.HostConfig.Memory}}'
```

示例输出（你的环境会略有不同）：

```text
User=10001:10001 | Readonly=true | CapDrop=[ALL] | CapAdd=[] | SecurityOpt=[no-new-privileges] | Privileged=false | Memory=536870912
```

<!-- TODO-VERIFY: docker inspect demo-web --format 'User=... 多字段核对' -->

输出怎么读，对照 8.3.1 的表格逐项打勾：User 非 0（锁 3）✓；Readonly=true（锁 4）✓；CapDrop 含 ALL 且 CapAdd 为空（锁 5）✓；SecurityOpt 含 no-new-privileges（锁 6）✓；Privileged=false（锁 9）✓；Memory=536870912 正是 512M 的字节数（锁 10）✓。剩下三项不在这一条里：锁 1、2 看镜像 tag 与 `docker history`，锁 8 看 `.Mounts` 里有没有 docker.sock——一条命令查不了就两条，别让任何一把锁停留在「应该上过」。

把这条命令收进巡检脚本（第 7 章的监控思路：能自动核对的，绝不靠人翻配置），季度自查时逐容器跑一遍，输出贴进自查表——锁的「持久状态」从此有了证据。

<br />

## 8.4 密钥治理：口令别贴在集装箱外面

**这一节解决什么问题：数据库口令、API Token 总得让容器拿到——环境变量、镜像层、挂载文件三条路，哪条会漏、怎么选。**

### 8.4.1 环境变量传口令：方便，但四面透风

这一节解决一个问题：第 6 章的 compose 里我们用环境变量传过数据库口令——它到底暴露在哪？

第 6 章的写法（compose 里 `MARIADB_PASSWORD=App_2026!Strong`）有三条暴露路径：

1. **docker inspect 可见**：环境变量是容器配置的一部分，任何能执行 docker 命令的人（或调用 Docker API 的面板与 CI）一条命令就能全量读出：

```bash
docker inspect demo-db --format '{{json .Config.Env}}'
```

示例输出（你的环境会略有不同）：

```text
["MARIADB_ROOT_PASSWORD=Root_2026!Strong","MARIADB_DATABASE=book_shop","MARIADB_USER=app","MARIADB_PASSWORD=App_2026!Strong"]
```

<!-- TODO-VERIFY: docker inspect demo-db --format '{{json .Config.Env}}' -->

输出怎么读：四个环境变量里两口令赫然在列——`docker inspect` 是容器运维的高频命令（第 7 章查配置、排障都要它），这意味着口令会随着每一次「看一眼配置」四处流转。

2. **进程侧可见**：容器就是宿主机上的普通进程，能读到该进程 `/proc/<pid>/environ` 的会话（`ps eww` 也算这一路）就能把口令原文捞出——同机的一个低权限账号被攻破，等于白送一把数据库钥匙；
3. **进镜像最完蛋**：如果口令是写在 Dockerfile 的 ENV 指令里，它会永远烧进镜像层（第 4 章警告过：`docker history` 与分层缓存会把「后来删掉」的痕迹留在下层），镜像一推公网仓库，口令等于登报。

第 2 条路亲手验证一下——先在宿主机上找到容器进程的 pid（容器进程对宿主机就是普通进程，卷 1 第 9 章的 ps 直接能用），再读它的环境变量：

```bash
ps -e | grep demo-db
tr '\0' '\n' < /proc/<pid>/environ | grep PASSWORD
```

示例输出（你的环境会略有不同）：

```text
12345 pts/0  00:00:03 mysqld
MARIADB_ROOT_PASSWORD=Root_2026!Strong
MARIADB_PASSWORD=App_2026!Strong
```

<!-- TODO-VERIFY: /proc/<pid>/environ 读容器进程环境变量 -->

输出怎么读：`/proc/<pid>/environ` 是进程环境变量的原始存档（第 9 章讲过 /proc 是内核的进程档案），`tr '\0' '\n'` 把分隔符换行让它可读——两条口令原文就在宿主机的文件里躺着。这条路径的危险在于：**读它不需要 docker 权限**，只要有这台机器的一个能读该进程的普通账号即可（与卷 3 第 5 章「口令别落在进程列表」是同一条教训的容器版）。

三条路径的共同点：**环境变量生来就是「明文、可枚举、随容器配置四处流转」的**——它适合传时区、日志级别这类不敏感配置，不适合传密钥。

### 8.4.2 更好的做法：compose secrets 文件挂载

这一节解决一个问题：compose 怎么把口令从「配置字段」变成「容器里的一个文件」？

Compose 支持 file-based secret（基于文件的密钥）：口令放在宿主机上一个普通文件里，compose 声明引用，运行时以只读方式挂进容器的 `/run/secrets/` 目录。第一步，造口令文件（随机生成 + 600 权限——卷 3 第 5 章凭据文件的纪律原样适用）：

```bash
openssl rand -base64 24 > ./secrets/db_root_password.txt
chmod 600 ./secrets/db_root_password.txt
```

第二步，compose 里声明并引用：

```yaml
services:
  db:
    image: mariadb:11.8
    environment:
      - MARIADB_ROOT_PASSWORD_FILE=/run/secrets/db_root_password
    secrets:
      - db_root_password
    volumes:
      - db-data:/var/lib/mysql

secrets:
  db_root_password:
    file: ./secrets/db_root_password.txt

volumes:
  db-data:
```

逐段读：environment 里换成 `*_FILE` 变量——mariadb 官方镜像约定：看到 `MARIADB_ROOT_PASSWORD_FILE` 就去读文件内容当口令（大多数官方镜像都支持这套 `_FILE` 约定）；顶层 `secrets:` 段声明「密钥从宿主机哪个文件来」；服务侧 `secrets:` 挂载后，容器内的路径是 `/run/secrets/db_root_password`。验证：

```bash
docker exec demo-db cat /run/secrets/db_root_password
```

示例输出（你的环境会略有不同）：

```text
hT8xq2vKnR4wLmZ7aBc9DeFgHjKlMnOp=
```

<!-- TODO-VERIFY: docker exec demo-db cat /run/secrets/db_root_password -->

再跑一遍 8.4.1 的 `docker inspect`——Env 里只剩 `MARIADB_ROOT_PASSWORD_FILE=/run/secrets/db_root_password` 这个**路径**，没有口令本体：docker inspect、/proc environ 能看到的只是一个文件名，口令的防线收回到「宿主机上那个 600 的文件」——这正好是卷 3 第 5 章 `.my.cnf` 用过的同一道锁。

顺带把目光投向下一阶段：**Kubernetes 把「密钥作为对象」的思想做成了专门资源 Secret（第 13 章正式讲）**——口令不再与某台机器上的文件绑定，而是集群里可声明、可挂载、可轮换的对象。本节的手法是它的单机简化版，思想同源：**口令走文件系统挂载，不走配置字段。**

> **警告**：公网 registry（Docker Hub 等）不要推任何可能含密钥的镜像——**推上去就收不回**：镜像站的抓取、他人的 pull 缓存、CDN 副本，都会在你 `docker rmi` 甚至删除仓库之后继续存在；历史 tag 同样可被翻出，谁也不会逐个删干净。正确流程是密钥永远走本节的文件挂载或第 13 章的 Secret，镜像保持「只有代码与依赖」；万一已经推过，按「凭据泄露」处理：**立即轮换口令**，而不是忙着删仓库。

<br />

## 8.5 镜像扫描：给每只箱子做进场安检

**这一节解决什么问题：门一「镜像有洞」怎么破？——不靠猜，用扫描器把镜像里的已知 CVE 全部列出来，分级处理。**

### 8.5.1 Trivy：一条命令扫出全部已知漏洞

这一节解决一个问题：镜像里的几百个系统包与依赖库，哪些带着已知漏洞、严重到什么程度、有没有修复版本？

**Trivy**——开源的镜像漏洞与配置扫描器，一条命令、本地漏洞库、无需把镜像上传到任何第三方（这点对含业务代码的镜像很重要）。先安装：

```bash
apt-get update && apt-get install -y wget gpg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor -o /usr/share/keyrings/trivy.gpg
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
  > /etc/apt/sources.list.d/trivy.list
apt-get update && apt-get install -y trivy
trivy --version
```

示例输出（你的环境会略有不同）：

```text
Version: 0.72.0
```

<!-- TODO-VERIFY: trivy --version -->

然后扫一个镜像（以第 3 章拉过的 mariadb 为例）：

```bash
trivy image mariadb:11.8
```

示例输出（节选；你的环境会略有不同）：

```text
2026-12-15T10:32:04+08:00	INFO	[vulndb] Downloading vulnerability DB...
2026-12-15T10:32:39+08:00	INFO	[vulndb] Downloaded vulnerability DB successfully
2026-12-15T10:32:40+08:00	INFO	[vuln] Vulnerability scanning is enabled
2026-12-15T10:32:40+08:00	INFO	[pkg] Number of OS packages: 176

mariadb:11.8 (debian 12.9)

Total: 41 (UNKNOWN: 0, LOW: 9, MEDIUM: 22, HIGH: 8, CRITICAL: 2)

libssl3t64     CVE-2026-99901   CRITICAL   3.0.15-1~deb12u1   3.0.16-1~deb12u1   openssl: 缓冲区越界读
zlib1g         CVE-2026-99902   HIGH       1:1.2.13.dfsg-1    1:1.2.13.dfsg-2    zlib: 堆越界写
...（其余条目按同样格式排列）
```

<!-- TODO-VERIFY: trivy image mariadb:11.8 -->

输出怎么读，分三段：

- **头部 INFO**：首次运行会先下载漏洞库（体积可观且每日更新）——漏洞库是扫描器的弹药，库旧了新 CVE 就扫不出来，所以扫描机要能上外网、库要常更新；
- **Total 行（分级）**：UNKNOWN/LOW/MEDIUM/**HIGH（高危）**/**CRITICAL（严重）**五级——处理优先级只看后两级：CRITICAL 当天处理，HIGH 一周内处理，MEDIUM/LOW 挂账观察。41 个漏洞听起来吓人，真正要动手的只有 8+2 个；
- **逐条漏洞行**：Library 是出问题的包，Installed Version 与 Fixed Version 一对就是**修复动作**——把基础镜像升到包含修复版的版本（通常是「换更新的基础镜像 tag 后重建」），这条漏洞即消失。注意示例里的 CVE 编号与版本都是排版示例，以你机器上扫描到的为准。

一个实战观察：你大概率会发现「同一个镜像，两周前扫和今天扫，结果不一样」——漏洞库每天更新，新 CVE 不断入库。所以扫描不是一次性动作，要进流水线（CI 里构建完就扫），并配上门禁参数：

```bash
trivy image --severity CRITICAL,HIGH --exit-code 1 demo-web:1.4.2
```

`--severity` 只看高危两档，`--exit-code 1` 表示「发现漏洞就返回非零退出码」——流水线一看退出码非零就直接挂掉（第 7 章的监控是「运行后报警」，这一招是「上线前拦截」，一前一后正好配套）。

扫出了漏洞，修复动作叫**「重建即修复」**——漏洞在镜像里，改运行中的容器没用，要动镜像：

```mermaid
flowchart LR
    A["扫描报告<br/>libssl3 CRITICAL<br/>Fixed Version 3.0.16"] --> B["升级基础镜像 tag<br/>或 apt 升级后重建"]
    B --> C["重新构建镜像<br/>docker build（第 4 章）"]
    C --> D["重扫验证<br/>该条目消失"]
    D --> E["重新推送<br/>更新部署的 tag/digest"]
```

读图：注意起点是 8.3.2 的锁 1——正因为我们固定了版本号，才谈得上「有目的地升级」；若一直用 latest，你根本不知道「该从哪个版本升到哪个版本」。整个闭环五步，熟手十分钟——比「被通报凌晨应急打补丁」便宜太多。

磁盘小账：book 的 / 分区余量只有约 1 GiB（卷 1 第 11 章实测 94%），漏洞库加缓存放不下——给 trivy 加 `--cache-dir /data/trivy-cache`，把缓存挪到第二块盘（还有 13 G 空闲，卷 1 第 11 章实测 36%）。

### 8.5.2 供应链意识：只信可信来源

这一节解决一个问题：扫描器只查「已知漏洞」，查不了「镜像本身是不是假冒的」——来源可信怎么保证？

**软件供应链（Software Supply Chain，从源码到运行镜像的整条生产线）**的安全，核心是每一环都能回答「这批货是谁发的、有没有被调包」。Docker Hub 的搜索结果鱼龙混杂：官方镜像是 `library/nginx` 命名空间（拉取时写 `nginx` 即官方），而 `nginx-official`、`nginx2` 这类名字极像的仓库可能是任何人注册的「李鬼」，历史上多次被发现植入挖矿程序与后门。纪律三条：

1. 基础镜像只用 **Docker Official Images**（Docker 官方镜像，仓库页有 Official Image 标识）或知名上游的官方仓库；
2. 业务镜像一律推**自建 registry**（企业常用 Harbor——开源企业级镜像仓库），经 8.5.1 的扫描通过后才允许部署，生产环境只从内网仓库拉取；
3. 锁 digest（8.3.2 的锁 1）——来源可信 + 内容指纹，双保险。

对照卷 1 第 10 章「apt 只从官方源装包、验 GPG 签名」：一回事——供应链的思路不分技术栈，**信源收窄、指纹校验、不走野路子**。

<br />

## 8.6 网络隔离与基线体检

**这一节解决什么问题：把「容器之间要不要互通」想清楚（回扣第 5 章），再用官方体检脚本给整机做一次安全基线打分。**

### 8.6.1 自定义 bridge：天生互相隔离

这一节解决一个问题：第 5 章讲过自定义网络用于容器互联，它的另一面——隔离——同样重要。

第 5 章的事实：同一自定义 bridge 里的容器可以用容器名互相解析、互通（Docker 自带 DNS）；没有接入同一网络的容器，**互不相通**。两个 compose 项目各自组网后互相看不见对方——这正是想要的效果：生产栈与实验栈天然隔离，数据库不该被隔壁网络的容器随手连上。

```mermaid
flowchart LR
    subgraph N1["自定义网络 shop-net<br/>第 6 章的生产栈"]
        W["web 容器"] --- D["db 容器<br/>只对内网开放"]
    end
    subgraph N2["自定义网络 ci-net"]
        C["ci-runner 容器"]
    end
    N1 -.->|"不同 bridge<br/>默认不通"| N2
```

跨网段的互通要「按需放行」：把容器显式接入同一网络，或经宿主机端口映射 + 防火墙白名单（卷 1 第 16 章 ufw 的指定来源放行）。原则与卷 3 第 5 章 bind-address 一致：**先默认隔离，再最小放行**——每放行一步都要能回答「谁、连谁的哪个端口、为什么」。

> **SRE 贴士**：回头检查一下第 6 章的 compose：若数据库服务曾为图方便写过 `ports: - "3306:3306"`，这就是把数据库端口映射到宿主机所有网卡——公网 VPS 上等于卷 3 第 5 章警告过的「3306 面向大街」。数据库容器**不写 ports**，只留在 compose 内部网络里，应用经服务名直连，是默认正确姿势。

### 8.6.2 Docker Bench：官方体检脚本

这一节解决一个问题：本章的锁都上了没有，想要一份「体检报告」怎么办？

**Docker Bench for Security**——Docker 官方开源的安全基线检查脚本，跑一遍输出 PASS/WARN/INFO 三档结论，覆盖本章大部分清单项（非 root、capabilities、网络配置等几十项）：

```bash
git clone https://github.com/docker/docker-bench-security.git
cd docker-bench-security && sh docker-bench-security.sh
```

（脚本本体跑在宿主机上，输出为体检报告样式；WARN 项对照本章逐个补锁即可，不必一次全绿。）把它排进季度巡检，与 8.3 的清单、卷 3 第 5 章的自查表放同一张日程里。

> **SRE 贴士**：体检报告里 WARN 有几十条，别追求一次全绿——先处理「容器以 root 跑」「挂 docker.sock」「镜像用 latest」这类一票否决项，其余进 backlog 按季消化。安全基线的落地节奏与第 7 章告警的收敛一样：先抓大头，再抠细节。

最后用一张「生产 vs 实验室」对照表收尾（卷 3 第 5 章的同款收束）——同一套门锁，两边关注点各有侧重：

| 环节 | 实验室（book 云电脑） | 生产（VPS/公司机房） |
| --- | --- | --- |
| 镜像来源 | Docker Official Images 直接拉 | 自建 registry + 扫描门禁 + digest 锁定 |
| 扫描 | trivy 手动跑，缓存挪 /data 省磁盘 | CI 构建即扫，HIGH 以上拦截发布 |
| 密钥 | compose secrets 练习挂载 | secrets + 密钥轮换制度（第 13 章 Secret） |
| 网络隔离 | 两个 compose 网络互练 | 网络策略白名单 + 防火墙双层 |
| 体检 | docker bench 手动跑一遍 | 季度巡检 + 报告归档 |

<br />

## 本章小结

| 门锁（本章类比） | 关键概念 | 关键命令/配置 |
| --- | --- | --- |
| 一层纱 vs 一堵墙 | 共享内核，隔离低一档、逃逸高一档 | 8.1 两张心智图 |
| 门一：镜像有洞 | 固定 tag/digest + 最小镜像面 + 扫描 | `trivy image --severity CRITICAL,HIGH --exit-code 1` |
| 门二：进程跑 root | 容器内 root ≠ 宿主 root 但危险相邻 | USER appuser / `--user 10001:10001` |
| 门三：权限过大 | capabilities 拆零售、禁中途提权、禁 --privileged | `--cap-drop=ALL --security-opt no-new-privileges` |
| docker.sock 红线 | 挂了它 = 交出宿主机 root | `docker inspect` 看 Mounts |
| 只读车厢 | --read-only + tmpfs /tmp | `docker inspect` 看 ReadonlyRootfs |
| 端口非特权 | 监听 >1024，80/443 交给宿主 nginx | 容器内 `ss -tlnp` |
| 门四：密钥 | 环境变量三路透风；走文件挂载 | `*_FILE` + `/run/secrets/`（预告第 13 章 Secret） |
| 网络天生隔离 | 自定义 bridge 互不相通，按需放行 | `docker network`（第 5 章） |
| 体检 | Docker Bench 季度跑，先抓一票否决项 | `sh docker-bench-security.sh` |
| 爆炸半径 | 资源 limit 是安全手段（第 7 章） | `--memory 512m --cpus 0.5` |

一句话收束：**容器安全 = 把卷 3 第 5 章的「最小权限」在集装箱上重新考一遍**——门锁可以一把把上，「先跑起来再说」的习惯必须一次戒掉。

## 动手练习

1. 降权验证：给第 4 章构建的镜像补上 `USER appuser`，重建后 `docker run --rm 镜像 id` 确认 uid 非 0；再追加 `--cap-drop=ALL --read-only --tmpfs /tmp --security-opt no-new-privileges` 跑一次，应用若报 `Operation not permitted`，按 8.3.3 的思路找出最小能力位或需要开口的路径。
2. 密钥改造：把第 6 章 compose 里数据库的明文口令环境变量改造成 file-based secret（8.4.2 的三步），改造前后各跑一次 `docker inspect --format '{{json .Config.Env}}'`，确认口令本体从 Env 里消失、只剩 `_FILE` 路径。
3. 扫描门禁：用 trivy 扫一个你常用的镜像，摘出全部 CRITICAL/HIGH 条目并写出升级动作（哪个包、Fixed Version 是多少）；再执行带 `--exit-code 1` 的门禁命令，用 `echo $?` 观察退出码随漏洞存在与否的变化。

> **参考答案**：
> 1. Dockerfile 在 CMD 前加 `RUN useradd --create-home --uid 10001 appuser` 与 `USER appuser`，重建后 `docker run --rm 镜像 id` 应输出 `uid=10001(appuser)`；若应用监听 80 端口，在 `--cap-drop=ALL` 下会报权限错误——把应用端口改到 8080（锁 7）即无需任何能力位。
> 2. `openssl rand -base64 24 > ./secrets/db_root_password.txt && chmod 600 ./secrets/db_root_password.txt`；compose 里环境变量换成 `MARIADB_ROOT_PASSWORD_FILE=/run/secrets/db_root_password` 并加顶层 `secrets:` 段与服务侧 `secrets:` 挂载；inspect 的 Env 数组里应只剩 `MARIADB_ROOT_PASSWORD_FILE=/run/secrets/db_root_password`。
> 3. `trivy image --severity CRITICAL,HIGH 镜像名` 的输出即答案素材；`trivy image --severity CRITICAL,HIGH --exit-code 1 镜像名; echo $?`——有漏洞输出 1、无漏洞输出 0，这正是 CI 判失败用的退出码机制。
