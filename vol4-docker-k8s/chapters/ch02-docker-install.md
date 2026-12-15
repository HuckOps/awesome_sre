---
title: "第 2 章 安装 Docker 与第一个容器"
sidebarTitle: "第 2 章 Docker 上手"
---

# 第 2 章 安装 Docker 与第一个容器

> 第 1 章你已经从原理上认下了「容器就是共享内核的隔离进程」，也记住了码头比喻：Docker 引擎是码头作业系统，容器是一只只进出的集装箱。本章让码头真正开张——装上 Docker、验好服务、跑第一个容器 hello-world，再把容器的六种状态和 start/stop 玩熟。装完这章，你就有了一台能装卸集装箱的机器，第 3 章起的一切都在它身上展开。

> **本章目标**
> - 能对照 docker.io 与 docker-ce 两条安装路的取舍，用 apt 一条命令装好 Docker，并算清装机前后的磁盘小账。
> - 会用 systemctl 验证 docker.service 的状态与自启，能逐段读 docker version 和 docker info。
> - 能完整讲出 docker run hello-world 从「本地没有」到「仓库拉取」再到「运行退出」发生了什么，逐段读懂那封「Hello from Docker!」信。
> - 能画出容器生命周期的六个状态，分清 exit 与 Ctrl+P+Q 的差别，玩熟 ps -a 与 --rm。
> - 能在宿主机 ps 里指出容器里的 nginx 进程——「共享内核」从此不再是口号。

---

## 2.1 两条安装路：docker.io 还是 docker-ce

**这一节解决什么问题：装 Docker 有发行版仓库和官方源两条路，它们差在哪？实验机和生产机各该怎么选？**

### 2.1.1 两条路对照表

装软件这件事，你在卷 1 第 10 章已经练成肌肉记忆：apt 一条命令。Docker 也走这条路，但它比 MariaDB 多一个「岔路口」——除了发行版自己的仓库，Docker 公司还维护一个官方源（docker-ce，CE 是 Community Edition，社区版的意思，与之相对的 EE 是企业版）。两条路的取舍收成一张表：

| | 发行版仓库：docker.io | 官方源：docker-ce |
| --- | --- | --- |
| 软件来源 | Debian 官方仓库，`apt install docker.io` 直装 | Docker 官方 apt 源，先加源密钥再装 |
| 版本新旧 | 略旧：Debian 13 (trixie) 目前是 26.1.5 系列 | 最新：官方源常年领先一到两个大版本 |
| 更新节奏 | 跟随 Debian 稳定版，安全修复有 Debian 团队背书 | 跟随上游，新特性与修复到得最快 |
| 安装成本 | 一条命令，与系统其余软件同一套账 | 要先写 sources.list、导 GPG 密钥 |
| 互斥关系 | 两条路只能选一条：Debian 打包明确写着 docker.io 与 docker-ce 互为 Conflicts（冲突包），装了这条，那条装不上 | 同左 |
| 适合谁 | 学习实验、无特殊要求的服务器 | 需要最新特性的团队（新构建器、新运行时特性） |

**本卷主线选 docker.io**，三个理由：其一，apt 一条命令直达，和前几卷的功夫无缝衔接；其二，本章学的是命令与概念，两代版本毫无差别——`docker run`、`docker ps` 这些面孔十年来没换过；其三，Debian 打包者替你验证过与 trixie 其他软件的组合。生产的取舍就一句话：要新特性走 docker-ce，要省心走发行版仓库，但同一批机器务必走同一条路——混装两个来源，将来 apt 升级时谁也说不清哪台机器听谁的（卷 2 第 13 章批判过的漂移，在软件源这层同样会犯）。

### 2.1.2 apt install docker.io 实战

干活前先 `apt update` 刷新包索引（卷 1 第 10 章的老规矩），然后一条命令：

```bash
apt update
apt install docker.io
```

示例输出（你的环境会略有不同）：

```text
正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成
将会同时安装下列软件包：
  containerd docker-cli docker.io runc tini
建议安装：
  docker-doc apparmor rootlesskit
下列【新】软件包将被安装：
  containerd docker-cli docker.io runc tini
升级了 0 个软件包，新安装了 5 个软件包，要卸载 0 个软件包，有 0 个软件包未被升级。
需要下载 42.7 MB 的归档。
解压缩后会消耗 184 MB 的额外空间。
...（下载与解压过程略）...
正在设置 containerd (1.7.27-1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/containerd.service → /usr/lib/systemd/system/containerd.service.
正在设置 docker.io (26.1.5+dfsg1-9+deb13u1) ...
Created symlink /etc/systemd/system/sockets.target.wants/docker.socket → /usr/lib/systemd/system/docker.socket.
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service → /usr/lib/systemd/system/docker.service.
```

<!-- TODO-VERIFY: apt install docker.io -->

输出怎么读，四段各有信息量：

1. **新装五个包，各是干什么的**——`docker.io` 是码头作业系统本体（守护进程 dockerd）；`docker-cli` 是你手里的遥控器（docker 命令）；`containerd` 是守护进程的搭档，专管集装箱的启停搬运（业界叫它容器运行时）；`runc` 是最底层的装卸工，真正按第 1 章讲的 namespace/cgroup 把容器进程造出来；`tini` 是集装箱里的 1 号进程小管家。第 1 章的架构图在这里落了地。你机器上可能还会带出 apparmor 等依赖，以 apt 实际输出为准。
2. **「解压缩后会消耗 184 MB 的额外空间」**——先记账，2.1.3 的磁盘小账要用。
3. **三行 Created symlink**——安装包替你把 docker.service、containerd.service 设了开机自启，还装了一个 docker.socket（按需唤醒的套接字单元）。也就是说卷 1 第 13 章学的 enable，apt 顺手代劳了，2.2 节去验证。
4. **版本号 26.1.5+dfsg1-9+deb13u1**——对照表说的「略旧」有了具体模样；以你的 apt 实际输出为准。

在你自己的实验机上照做之前，先读 2.1.3 的磁盘小账——像 book 这种根分区只剩约 1 GiB 的机器，得先腾地方再动手。

### 2.1.3 装前装后的磁盘小账

装大软件前先看磁盘，这个习惯卷 1 第 11 章就立下了。book 的现状是真机实测（卷 1 第 11 章实录）：

```bash
df -h / /data
```

真机输出（book，卷 1 第 11 章实测）：

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
/dev/vdb         20G  7.0G   13G  36% /data
```

账这么算：Docker 软件本体约 184 MB；这还只是开头——以后每拉一只镜像，都落在 `/var/lib/docker`（Docker 的数据目录，默认在根分区），hello-world 才 13 kB，ubuntu 要 78 MB，nginx 要一百多 MB。根分区只剩约 1 GiB 的机器，装完引擎、再拉两三只镜像，`/` 就见底了（磁盘满的七十二般病症，卷 1 第 11 章领教过）。

两条对策，按机器情况选：

- **腾地方**：按卷 1 第 11 章的手段清出空间（apt 清缓存、删旧内核、清大日志），凑出几个 GB 再玩。
- **搬家**：把 Docker 的数据目录 data-root 迁到大盘——写 `/etc/docker/daemon.json`（没有就新建），内容一行 `"data-root": "/data/docker"`，然后 `systemctl restart docker` 生效。book 的 /data 盘还剩 13 G，天然适合安家。注意搬家趁早：攒了一堆镜像再迁就要手工搬目录，麻烦得多。

装完、跑完本章实验，再 df 一眼，差额就是本章的账单。装前装后各看一眼，磁盘水位永远在自己心里。

> **警告**：根分区只剩约 1 GiB 的机器上，不要「先把镜像拉起来再说」。`/` 盘写满后，日志写不进、数据库锁死、连排障命令都可能跑不动（卷 1 第 11 章）。本章每个动手步骤都标了体积，book 这类紧磁盘机器请先把 data-root 迁到 /data，或清出空间再继续。

> **SRE 贴士**：「装前 df、装后 df」不妨升级成一条纪律——任何安装/变更前后各留一份 `df -h` 快照（存进变更记录，卷 2 第 15 章的 30 分钟重建手册就是这么攒素材的）。磁盘问题从不一夜发生，都是几十次「顺手装点东西」攒出来的；两次快照的差额，就是每次变更的真实代价。

<br />

## 2.2 点验码头：systemd 接管 docker.service

**这一节解决什么问题：Docker 装完了，它此刻活着吗？重启机器会自己醒来吗？怎么从 version 和 info 里读出这家「码头公司」的底细？**

### 2.2.1 systemctl 老三样

Docker 在 systemd 眼里没有任何特殊待遇，就是一个普通服务（卷 1 第 13 章的老三样照用）：

```bash
systemctl status docker
systemctl is-enabled docker
```

示例输出（你的环境会略有不同）：

```text
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 21:12:40 CST; 3min 11s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 2419 (dockerd)
      Tasks: 14
     Memory: 58.7M
        CPU: 1.020s
     CGroup: /system.slice/docker.service
             └─2419 /usr/sbin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

enabled
```

<!-- TODO-VERIFY: systemctl status docker 与 is-enabled docker -->

逐行挑重点：`Active: active (running)`——码头在营业；`Loaded: ... enabled`——开机自启已就位（2.1.2 那两行 Created symlink 的效果）；`TriggeredBy: ● docker.socket`——Docker 还带一个套接字单元，客户端与守护进程对话走的就是它（谁有权敲 docker 命令，2.2.4 有话说）；`Main PID: 2419 (dockerd)`——守护进程本尊；启动参数里 `--containerd=...`——dockerd 与搭档 containerd 的握手线。报文格式在卷 1 第 13 章 13.2 节逐字段讲过，此处不赘述。

排障时的第一现场也照旧：服务起不来，先 `journalctl -u docker -n 50` 看日志尾巴（卷 1 第 13 章手法）：

```bash
journalctl -u docker -n 5 --no-pager
```

示例输出（你的环境会略有不同）：

```text
-- Journal begins at Sun 2026-10-30 09:12:04 CST. --
12-15 21:12:40 book dockerd[2419]: time="..." level=info msg="Starting up"
12-15 21:12:40 book dockerd[2419]: time="..." level=info msg="Loading containers: start."
12-15 21:12:40 book dockerd[2419]: time="..." level=info msg="Loading containers: done."
12-15 21:12:40 book dockerd[2419]: time="..." level=info msg="Docker daemon" commit=... graphdriver=overlay2 version=26.1.5
12-15 21:12:40 book dockerd[2419]: time="..." level=info msg="Daemon has completed initialization"
```

<!-- TODO-VERIFY: journalctl -u docker -n 5 -->

读法：正常启动的日志是几行 level=info 的「Starting up → Loading containers → completed initialization」；哪天服务起不来，这里会有 level=error 的红字，Docker 起不来的九成原因（数据目录权限、磁盘满、配置文件写坏）都写在这几行里。Docker 的新日志会一路追加在后面，你会在第 7 章看到怎么把容器自己的日志也纳入这套视野。

### 2.2.2 docker version：客户端与守护进程各报各的

```bash
docker version
```

示例输出（你的环境会略有不同）：

```text
Client:
 Version:           26.1.5
 API version:       1.45
 ...（Go 版本、commit 与构建时间略）...
 OS/Arch:           linux/amd64
 Context:           default

Server:
 Engine:
  Version:          26.1.5
  API version:      1.45 (minimum version 1.24)
  ...（同上略）...
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.7.27
 runc:
  Version:          1.1.15
 docker-init:
  Version:          0.19.0
```

<!-- TODO-VERIFY: docker version -->

读法就抓两段：**Client 段**报的是你手里遥控器的版本——docker 命令只是个客户端，它自己不装箱不开船（第 1 章的分工：客户端是话务员，守护进程才是码头）；**Server 段**报的是码头作业系统的底细——Engine（dockerd）之外还有 containerd、runc、docker-init 三件套的版本。两端版本一致说明「遥控器与码头同代配对」；哪天你升级只升了一头，这里一眼就能看出错位。API version 是两端对话用的接口版本，真正干活的是它。

顺带一句生态账：Red Hat 家的 podman 主打「命令兼容」——你学的 docker run / ps / stop 换成 podman 前缀几乎原样可用，本书以 docker 为主线，学到的命令大多能平移过去。

### 2.2.3 docker info：码头的体检报告

version 报版本，info 报家底：

```bash
docker info
```

示例输出（你的环境会略有不同）：

```text
Client:
 Version:    26.1.5
 Context:    default
 Debug Mode: false

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 0
 Server Version: 26.1.5
 Storage Driver: overlay2
  Backing Filesystem: extfs
 Logging Driver: json-file
 Cgroup Driver: systemd
 Cgroup Version: 2
 Kernel Version: 6.18.54-instabox
 Operating System: Debian GNU/Linux 13 (trixie)
 OSType: linux
 Architecture: x86_64
 CPUs: 2
 Total Memory: 7.75GiB
 Name: book
 Docker Root Dir: /var/lib/docker
```

<!-- TODO-VERIFY: docker info -->

逐段读这份体检报告：

- **Containers / Images 计数**——刚装完还是清一色 0（一只集装箱都没进过港）；这个四行小计数（Running/Paused/Stopped）就是 2.4 节六态的预演，以后你一眼扫它就知道码头上谁在跑。
- **Server Version / Storage Driver: overlay2**——overlay2 是 Docker 把镜像一层层「叠」成容器根文件系统的实现（第 1 章说过容器有自己的一套文件系统视图，靠的就是它），一句带过，第 3 章分层的主角就是它。
- **Cgroup Driver: systemd**——容器的资源限额（第 1 章的 cgroup）交给 systemd 统一记账，与卷 1 第 13 章是一套体系，知道即可。
- **Kernel Version / Operating System / CPUs / Total Memory**——都是宿主机的底细：6.18 内核、Debian 13、2 个 CPU、不到 8 G 内存。读别人的机器时，这一段 10 秒钟就能摸清家底。
- **Docker Root Dir: /var/lib/docker**——所有镜像与容器数据的家，2.1.3 磁盘小账的主角；想搬去大盘，动的就是它。

### 2.2.4 谁有资格敲 docker 命令

补一个权限细节：docker 命令并不自己干活，它是把请求递给守护进程——递话的通道是 `/var/run/docker.sock` 这个套接字文件（2.2.1 的 docker.socket）。于是「能不能用 docker」就变成了「对这个文件有没有读写权」：root 天然有；普通用户想用，惯常做法是加进 docker 组。但请先把这条红线记牢，警告框就在下面——本卷第 8 章会整章展开。

> **警告**：**能跟 Docker 守护进程说上话，约等于拿到 root**。docker 组成员可以把宿主机的根目录挂进一只容器随便读写，绕过一切文件权限——「加入 docker 组」不是普通的授权，是一次变相的 root 让渡。所以别随手 `usermod -aG docker 用户名` 送人情：实验机上给自己开可以想清楚再用，生产上要按第 8 章的容器安全方案走（非 root 容器、最小权限），到时再回头掂量这一条。

<br />

## 2.3 hello-world 专段：第一次都从它开始

**这一节解决什么问题：所有容器教程的第一课都是 docker run hello-world——这只 13 kB 的小集装箱，到底替你验证了什么？**

### 2.3.1 一条命令背后的五步

```bash
docker run hello-world
```

完整示例输出（你的环境会略有不同）：

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
17eec7b5b88c: Pull complete
Digest: sha256:a0b769bb13f5cf9341ac7f6d4c56a45a79a2b9d1c1c1e2b6b8f9c3d2a4b5c6d7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

<!-- TODO-VERIFY: docker run hello-world 全程输出 -->

先把输出前半段（拉货部分）读懂，一共五行：

- **Unable to find image 'hello-world:latest' locally**——先报「本地找不到这只镜像」。docker run 的完整逻辑是：本地有就直接用，没有就去仓库拉，拉完照跑。
- **latest: Pulling from library/hello-world**——去 Docker Hub 的 library/hello-world 仓库拉 latest 标签的货。library/ 是官方镜像的专属前缀，latest 这个标签的坑第 3 章专段讲，这里先记个名字。
- **17eec7b5b88c: Pull complete**——镜像分层的载体（第 1 章提过、第 3 章展开），hello-world 只有一层，所以只有一行。
- **Digest: sha256:...**——这批货的内容指纹（摘要，Digest），内容不变指纹不变，是第 3 章「锁版本」的钥匙，先混个脸熟。
- **Status: Downloaded newer image for hello-world:latest**——收货完成。第二次跑 hello-world 时，这一整段都不会出现，因为本地已有，直接进入下一幕。

用一张图把「敲下 docker run 到看见输出」的全程串起来：

```mermaid
flowchart TD
    A["docker run hello-world<br/>客户端发话"] --> B{"本地有这只镜像吗？"}
    B -->|"docker images 里没有"| C["守护进程去 Docker Hub<br/>把 13 kB 镜像拉回 /var/lib/docker"]
    B -->|"本地已有"| D["跳过下载"]
    C --> E["守护进程用镜像开出容器<br/>跑完那句话即退出"]
    D --> E
    E --> F["输出经守护进程流回客户端<br/>终端上看到那封信"]
```

六个框正好对应你学过的分工：你只跟客户端说话，找货、拉货、开箱、收发的重活全是守护进程干的（第 1 章）。这只容器的一生极短：出生、打印一句话、退出——它存在的意义就是「证明整条链路是通的」。

### 2.3.2 那封「Hello from Docker!」信，逐段读

输出后半段是镜像自带的信，别当客套话，它是教程本尊。信里自己列了四步，逐段对照着读：

1. **「The Docker client contacted the Docker daemon.」**——第一步验证客户端与守护进程的通话线（那个 docker.sock）是通的。你敲命令、码头接单，第 1 章的分工第一次跑通。
2. **「The Docker daemon pulled the image from the Docker Hub.」**——第二步验证网络与仓库：你的机器能连上 Docker Hub，镜像下载、校验、落盘（/var/lib/docker）全链路无阻。
3. **「The Docker daemon created a new container from that image...」**——第三步验证造集装箱的能力：namespace 隔离、cgroup 限额、rootfs 叠装（第 1 章三件套）真的在工作。
4. **「The Docker daemon streamed that output to the Docker client...」**——第四步验证回程：容器里那句输出被守护进程收着，再流回你的终端。

一句话总结这封信：**五件事一次全验——客户端、守护进程、网络、仓库、存储驱动**。信末尾还友情赠送了下一课的入口：`docker run -it ubuntu bash`，2.4 节就照它玩。

> **SRE 贴士**：把 hello-world 当「冒烟测试」（smoke test）用——新装完 Docker、升级过引擎、或者服务器迁完机房，先跑一遍它，十秒钟确认「码头的门还开着」。它和卷 1 第 15 章的 heartbeat 定时脚本是一个思路：不看宣传看心跳。排障时也先跑它：hello-world 都跑不起来，问题在 Docker 本体；跑得起来而业务容器不行，问题在业务侧。

### 2.3.3 docker images 一瞥：13 kB 的集装箱

拉过的镜像都停在本地，看一眼：

```bash
docker images
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY    TAG      IMAGE ID       CREATED        SIZE
hello-world   latest   74cc54e27dc4   2 months ago   13.3kB
```

<!-- TODO-VERIFY: docker images（仅 hello-world） -->

这一瞥只看一个数：**SIZE 一栏的 13.3 kB**——一只真正的小集装箱，比卷 3 装 MariaDB 那次（178 MB）小了四个数量级。为什么这么小？因为它几乎什么都没有：没有发行版、没有 shell、没有包管理器，只有一个「打印那句话然后退出」的静态小程序。这也顺手回答了一个第 1 章留下的问题：镜像里到底装了什么？——**恰好够跑起来的最小集合，一分不多**。这张表的其余四列（REPOSITORY/TAG/IMAGE ID/CREATED）信息量很大，第 3 章逐列细读。

> **SRE 贴士**：第一次跑任何不熟悉的镜像前，先想想「它多大」。`docker pull` 前查一眼仓库页面的压缩体积，拉完 `df` 看一眼落地体积——体积预期错了，磁盘水位就会在你不知不觉中走光（book 的小账，2.1.3 刚算过）。大镜像没有原罪，失控的镜像堆才有。

<br />

## 2.4 容器生命周期：六态与手上功夫

**这一节解决什么问题：容器从出生到删除有哪几种状态？交互容器怎么进出而不误杀？--rm 这种一次性容器怎么用？**

### 2.4.1 六态图：集装箱在港口的六种姿态

第 1 章说过容器是进程，进程就有生老病死。Docker 把容器的生命周期归纳成六个状态，先上图再认名字：

```mermaid
stateDiagram-v2
    [*] --> created: docker create
    created --> running: docker start
    running --> paused: docker pause
    paused --> running: docker unpause
    running --> stopped: docker stop / 容器内 exit
    stopped --> running: docker start
    stopped --> deleted: docker rm
    deleted --> [*]: 箱子出场
```

六个状态配六个港口场景，一张表认全：

| 状态 | 中文 | 谁让它发生 | 港口场景 |
| --- | --- | --- | --- |
| created | 已创建未启动 | docker create | 箱子已落场、还没吊装 |
| running | 运行中 | docker start（或 docker run 一步到位） | 吊装完毕，箱子开跑 |
| paused | 暂停 | docker pause | 进程被内核整体冻结，随时解冻续跑 |
| stopped | 已停止 | docker stop，或主进程自己退出 | 作业员下班了，箱子歇业但还在场 |
| deleted | 已删除 | docker rm | 箱子出场，可写层一并清掉 |
| （中途）restart | 重启 | docker restart | 相当于 stop + start 的连招 |

两个值得咬文嚼字的点：其一，created 与 stopped 都「没在跑」，区别是前者**从未跑过**——docker create 只造箱子不开工，适合「先把箱子备好、掐着点开工」的编排场景；其二，pause 是内核把进程整组冻结（不是 kill 也不是 sleep），unpause 后原地满血续跑，但期间它占的内存一个字节没省——所以生产上 pause 少用，stop 才是释放资源的那位。另外 `docker run` 其实是 create + start 的合体快捷方式，所以你平时很少单独见到 created 状态。

### 2.4.2 docker run -it ubuntu：进箱子逛一圈

hello-world 太快了，来不及看清。这次按 hello-world 信末的推荐，开一只 ubuntu 的交互容器慢慢逛——`-i` 是 keep interactive（保持标准输入开着，让容器能听你说话），`-t` 是 allocate tty（分配一个伪终端，让你有个像样的提示符）：

```bash
docker run -it ubuntu
```

示例输出（你的环境会略有不同）：

```text
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
b7233d4be193: Pull complete
...（其余各层下载过程略）...
Status: Downloaded newer image for ubuntu:latest
root@1a2b3c4d5e6f:/#
```

<!-- TODO-VERIFY: docker run -it ubuntu 首次进入 -->

注意提示符变了：`root@1a2b3c4d5e6f:/#`——@ 后面不是 book，是容器 ID（短形式）。你现在站在集装箱里面。逛三样东西验证一下「这不是宿主机」：

```bash
cat /etc/os-release
ls /
hostname
whoami
```

示例输出（你的环境会略有不同）：

```text
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
...（版本信息略）...

bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  lib   media  opt  root  sbin  sys  usr

1a2b3c4d5e6f
root
```

<!-- TODO-VERIFY: 容器内 cat /etc/os-release、ls /、hostname、whoami -->

信息量在这一行：**宿主机是 Debian 13，箱子里却是 Ubuntu 24.04**。同一台物理机，两个发行版共存——但内核只有一份（第 1 章的共享内核），这只 Ubuntu 容器用的就是 book 的那个 6.18 内核。镜像带走的是发行版的用户态（apt、库文件、目录结构），带不走内核；这也解释了为什么 Linux 容器没法在 Windows 宿主机上原样跑（Windows 内核不是 Linux 内核）。另外两眼小验证也顺手做了：hostname 显示的是容器 ID 而不是 book（容器有自己的主机名视图，第 1 章 namespace 的手笔）；whoami 还是 root——进容器默认是 root 身份，这在实验里方便，第 8 章会专门谈怎么把这个 root 关进笼子。

逛完了，怎么出来？这里有本章第一处易混淆点，两种出去方式后果完全不同：

- **exit（或 Ctrl+D）**：你在箱子里的 bash 就是这只容器的主进程——主进程一退，容器判定「没活干了」，转为 stopped。再 `docker ps` 看它已经不在，`docker ps -a` 里以 Exited 身份躺着。类比：集装箱里唯一的作业员下班走人，箱子歇业。
- **Ctrl+P Ctrl+Q（先按 Ctrl+P，再按 Ctrl+Q）**：人从箱子里**脱身**，但箱子照常营业——这叫 detach（脱离）。容器还在 running，你随时可以 `docker attach` 钻回去。类比：作业员午休离岗，机器没停。

记住这句口诀：**exit 是下班，Ctrl+P+Q 是离岗**——detach 不杀容器。

### 2.4.3 ps -a 字段逐列读

刚才 exit 出来，用 `docker ps` 看不到它了（ps 默认只列 running），要看全场得加 `-a`（all）：

```bash
docker ps -a
```

示例输出（你的环境会略有不同）：

```text
CONTAINER ID   IMAGE     COMMAND       CREATED          STATUS                     PORTS     NAMES
1a2b3c4d5e6f   ubuntu    "/bin/bash"   12 minutes ago   Exited (0) 3 minutes ago             quirky_turing
```

<!-- TODO-VERIFY: docker ps -a（exited 的 ubuntu 容器） -->

七个字段，逐列点名：

- **CONTAINER ID**——容器的身份证号，64 位十六进制，默认截成 12 位显示（跟 git commit 的短哈希一个思路）。所有命令里引用容器，写前几位不歧义即可。
- **IMAGE**——这只箱子按哪只镜像开的工。
- **COMMAND**——镜像内定的默认命令。注意它是镜像「出厂预设」，不是你敲的 docker run 本身；ubuntu 镜像的预设就是 /bin/bash，所以你 -it 进去就在 bash 里。
- **CREATED**——箱子几点落场的（容器创建时间，不是镜像时间）。
- **STATUS**——最值得盯的一列。`Exited (0) 3 minutes ago` 译过来：已退出，退出码 0，三分钟前。退出码是主进程的临终遗言：**0 是干净退场，非 0 是带病倒下**（卷 1 第 9 章的 `$?` 退出码在这里续上了）。排障口诀：先看 Exited 括号里的数字——非 0 的去找它主进程的报错，0 的去想「是不是本来就该退」。
- **PORTS**——端口发布情况。这只容器什么都没发布所以是空的；2.5 节的 nginx 会出现 `80/tcp`，真正的「发布到宿主机端口」是第 5 章的事。
- **NAMES**——容器名。没起名时 Docker 随机发一个「形容词_科学家姓」组合（如 quirky_turing），有趣但难记；认真点的容器用 `--name` 自己起。

### 2.4.4 start / stop / restart / rm 四连

stopped 不等于报废，常规四连走一遍（`--name` 先把名字起好，后面引用省事）：

```bash
docker start quirky_turing
docker stop quirky_turing
docker restart quirky_turing
docker rm quirky_turing
```

示例输出（你的环境会略有不同）：

```text
quirky_turing
quirky_turing
quirky_turing
quirky_turing
```

<!-- TODO-VERIFY: docker start/stop/restart/rm 四连输出 -->

四条命令的回应都是容器名，朴素得像打卡机。配合 `docker ps -a` 看 STATUS 变化才是正经玩法：start 后 `Up ...`（running）、stop 后回到 `Exited (137) 或 (0)`（137 = 被 SIGKILL 强杀，见下）、rm 后从列表里彻底消失。

几个必知细节：**stop 是温柔的两段式**——先发 SIGTERM 请主进程自己体面收尾，等 10 秒还没走再 SIGKILL 强制清场（那些 Exited (137) 的容器就是没等到体面的）；宽限期可以用 `docker stop -t 秒数` 调，给需要慢慢关门的业务（数据库类）留足时间。**restart 是 stop+start 连招**，改过挂载进容器的配置、或排障后想让箱子重新开工时用。**rm 删的是容器连同它的可写层**——你在箱子里写过什么文件、装过什么包，一并消失，但镜像毫发无损（`docker images` 验证一下就放心了）。容器的数据怎么活过 rm，是第 5 章「卷」的主题。

### 2.4.5 --rm 一次性容器：跑完即走

很多命令类容器（验证网络、跑个脚本、试试新镜像）本来就活不过一分钟，留着只会把 ps -a 堆成一座 Exited 的坟场。加 `--rm`，容器一退出就自动删除：

```bash
docker run --rm hello-world
docker ps -a
```

示例输出（你的环境会略有不同）：

```text

Hello from Docker!
This message shows that your installation appears to be working correctly.
...（信的其余部分略）...

CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

<!-- TODO-VERIFY: docker run --rm hello-world 后 ps -a 为空 -->

读法：hello-world 正常跑完、信也看了，但 ps -a 里**干干净净没有它**——货到即拆、拆箱即弃的一次性纸箱，不留库存。对比 2.4.3 那张表：同样一只 hello-world，不带 --rm 就会留下一行 Exited (0)。

什么时候用、什么时候别用，一句话分清：**临时验证、脚本、CI 流水线里的命令类容器，放心 --rm；要留案发现场的容器（排障、要查日志和退出码的），千万别加**——Exited 容器留着 STATUS 和可写层，就是给明天的你留证据。全量清理有 `docker container prune`（把所有 stopped 容器一锅端），动手前先想想有没有还要留的。

> **SRE 贴士**：ps -a 的「厚度」是个健康指标。实验机上定期清一清没问题；生产上则相反——正常运转的生产环境，ps -a 应该短而整齐：running 的业务容器 + 少量 --rm 清不掉的孤儿。哪天列表里挤满 Exited 和随机名容器，说明有人在绕过流程手工起容器（卷 2 第 13 章的「手敲变更」换了个马甲），先问工单，再谈容器。

<br />

## 2.5 本章点睛：容器里跑的到底是什么

**这一节解决什么问题：一直在说「容器就是进程」，拿什么实证？systemd、dockerd、容器里的 nginx，三者是什么关系？**

### 2.5.1 起一只 nginx，到宿主机的 ps 里抓它

点睛时刻。起一只常驻的服务型容器——`-d` 是 detach（后台运行，命令立刻返回，不占着你的终端）：

```bash
docker run -d --name web nginx
```

示例输出（你的环境会略有不同）：

```text
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
7cf63256a31a: Pull complete
...（其余各层下载过程略）...
Digest: sha256:3d6175e5b6c1a4d9b8e2f7a1c5d0b3e6f9a2c8d1e4b7f0a3c6d9e2b5a8f1c4d7
Status: Downloaded newer image for nginx:latest
d41d8cd98f00b204e9800998ecf8427e001a2b3c4d5e6f708192a3b4c5d6e7f8
```

<!-- TODO-VERIFY: docker run -d --name web nginx -->

最后那串长十六进制是容器全 ID，`-d` 模式的标准回执。看一眼状态：

```bash
docker ps
```

示例输出（你的环境会略有不同）：

```text
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS     NAMES
e5f6a7b8c9d0   nginx     "/docker-entrypoint.…"   8 seconds ago    Up 7 seconds    80/tcp    web
```

<!-- TODO-VERIFY: docker ps（web 容器 Up，PORTS 80/tcp） -->

STATUS 变成 `Up 7 seconds`——running 的口语写法。PORTS 栏的 `80/tcp` 表示镜像声明了自己要 80 端口，但还只对集装箱内部开放；怎么把它发布到宿主机端口（你卷 2 第 8 章配过的那种反代玩法），第 5 章网络专讲。

重头戏来了——问题：这只 nginx 跑在「哪台机器」上？到宿主机的进程表里抓它：

```bash
ps aux | grep nginx | grep -v grep
```

示例输出（你的环境会略有不同）：

```text
root     18920  0.2  0.3  11292  5120 ?        Ss   21:31   0:00 nginx: master process nginx -g daemon off;
101      18978  0.0  0.2  11740  4608 ?        S    21:31   0:00 nginx: worker process
101      18979  0.0  0.2  11740  4608 ?        S    21:31   0:00 nginx: worker process
```

<!-- TODO-VERIFY: 宿主机 ps aux | grep nginx 抓到容器内 nginx 进程 -->

**宿主机的进程表里，赫然坐着容器里的 nginx**——master 一个、worker 两个。没有虚拟机、没有第二台机器、没有远程调用，就是这台 Debian 的 ps 里多了一组普通进程。第 1 章那句「容器是共享内核的隔离进程」，至此从口号变成你亲眼所见的实证：namespace 给这组进程隔出了一块「Ubuntu 视野」，但它们活在宿主机唯一的 6.18 内核上，跑在宿主机唯一的 CPU 和内存里。

两个附赠细节：worker 的第一列是 `101`——不是 root，是镜像里 nginx 用户的 uid，镜像作者早就替你按最小权限分好了工（卷 1 第 6 章的原理，换到镜像里一样生效）；master 用 `-g daemon off;` 参数把 nginx 钉在前台跑——容器的主进程必须占着前台，它一退容器就算下班，这是容器世界的通则。

### 2.5.2 进程树：systemd → dockerd → containerd → nginx

把这组进程放回进程树，三层的上下级关系就清楚了：

```mermaid
flowchart TD
    A["systemd<br/>PID 1，全家之长"] --> B["docker.service<br/>dockerd 码头作业系统"]
    B --> C["containerd<br/>集装箱启停的专职搭档"]
    C --> D["containerd-shim<br/>每只箱子配一位的保姆"]
    D --> E["nginx: master process<br/>容器里的 1 号进程"]
    E --> F["nginx: worker process<br/>箱内干活的进程组"]
```

读法：systemd 管理的是 **dockerd**（卷 1 第 13 章学的 enable/restart/status，管的就是它）；dockerd 把集装箱的启停搬运外包给 containerd，containerd 给每只箱子派一位 shim 保姆贴身照看，shim 才是箱内进程的亲爹。你在宿主机 `ps -ef --forest` 里顺着缩进看，能看到这棵树的全部枝干（2.2.1 的 status 输出里 CGroup 段也有树影）。所以「容器进程是 docker 守护进程的子进程树」这句表述，严格说是一整条链：systemd → dockerd → containerd → shim → nginx。

这条链还有个实用推论：**systemd 重启 docker.service，默认配置下会把所有在跑的容器一并带停**——整棵树的子进程都要跟着走。所以「顺手 systemctl restart docker」不是无害操作，生产上动它之前先想清楚箱子里都有谁（第 7 章会讲把箱子做成「开机会自己回来」的正确姿势）。

### 2.5.3 收箱与预告

按码头的规矩收尾——用过还清，不留悬账：

```bash
docker stop web
docker rm web
```

示例输出（你的环境会略有不同）：

```text
web
web
```

<!-- TODO-VERIFY: docker stop web 与 docker rm web -->

至此本章的账面清零：引擎装好、服务验过、hello-world 跑通、六态玩熟、nginx 抓过现行。但有一个问题被 2.5.1 的输出埋下了：nginx 这只镜像一百多 MB，它从哪来、凭什么这么重？ubuntu 78 MB 里装了什么？hello-world 为什么能只有 13 kB？下一章拆开集装箱看图纸——镜像的分层结构与仓库的全部秘密。

> **SRE 贴士（生产 vs 实验室）**：实验室里随手 `docker run -d nginx` 不留名不记账，是学习的自由；生产上每只容器都要有语义化的 `--name`、明确来源的镜像引用和记录在案的用途——第 6 章 Compose 的 YAML 文件就是这份记录的标准化形态：谁、用什么镜像、什么参数、为什么存在，一张文件说清，容得下审计（卷 2 第 13 章的老话：能写下来的，才管得住）。

> **SRE 贴士**：在容器化的机器上排障，ps aux 里的进程会「混籍」——宿主机的 systemd、sshd 和各容器里的 nginx、mariadb 同住一张表。分籍的快手是 `docker ps` 对照：先看码头上有哪些箱子，再回到 ps 里对号入座；反过来，看到一个不认识的进程，也可以查它属于哪只容器。从今天起，ps aux 对你不再是「一台机器的进程表」，而是「一台机器加 N 只集装箱的总名册」。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 两条安装路 | docker.io（发行版仓库，略旧够实验）vs docker-ce（官方源，最新）；二者 Conflicts 互斥只能选一条；本卷主线 docker.io，同批机器别混源 |
| 装机小账 | apt 装完五件套：docker.io、docker-cli、containerd、runc、tini，约 184 MB；镜像全落在 /var/lib/docker；装前装后各 df 一眼，紧磁盘机器先迁 data-root 或清空间 |
| systemd 接管 | apt 顺手 enable+start；老三样 status/is-enabled/restart 照用（卷 1 第 13 章）；排障先 journalctl -u docker；重启 docker.service 默认会带停所有容器 |
| version 与 info | version 看 Client/Server 两段是否同代配对；info 看 Containers 四行计数、Storage Driver overlay2、Docker Root Dir /var/lib/docker；podman 命令兼容一句 |
| docker 组红线 | 能跟 dockerd 说上话 ≈ root，docker 组授权是变相 root 让渡；别随手 usermod -aG docker，第 8 章专讲 |
| hello-world | run 逻辑：本地找 → 没有则去 Hub 拉（Pull complete/Digest）→ 开箱运行 → 跑完即退；那封信四步验证客户端、守护进程、网络、仓库、存储驱动五件事 |
| 六态生命周期 | created→running→paused→stopped→deleted；restart 是 stop+start 连招；docker run = create+start 合体；pause 冻结不省内存 |
| 交互容器 | -i 保持输入 -t 分配终端；exit 是下班（主进程退，容器停），Ctrl+P+Q 是离岗（detach 不杀容器，attach 可回去） |
| ps -a 逐列 | CONTAINER ID/IMAGE/COMMAND/CREATED/STATUS/PORTS/NAMES；STATUS 括号里是退出码：0 干净退场，137 被 SIGKILL 强杀；NAMES 随机名要 --name 管住 |
| 常规四连 | start/stop/restart/rm；stop 先 SIGTERM 后 SIGKILL（10 秒宽限）；rm 删容器连可写层，镜像不伤；数据持久化第 5 章解 |
| --rm 一次性 | 跑完即走不留 ps -a；临时验证与脚本放心用，要留案发现场的容器千万别加；docker container prune 全量清理前先想证据 |
| 共享内核实证 | 宿主机 ps 抓得到容器里的 nginx（master + worker，worker uid=101）；进程树 systemd → dockerd → containerd → shim → nginx；-it ubuntu 里是 Ubuntu 24.04，内核仍是宿主机的 6.18 |

下一章拆开集装箱看图纸：镜像的分层结构、Docker Hub 的选货指南，以及 latest 标签那个经典大坑。

---

## 动手练习

**练习 1（安装与验收全流程）**：在你的实验机上完成「装前 df → apt update → apt install docker.io → 装后 df → systemctl status docker → docker version → docker run hello-world」全流程，记录每一步输出。回答三个问题：装前装后 df 的差额是多少、与 apt 预告的 184 MB 差在哪？docker version 的 Client 段与 Server 段版本是否一致？hello-world 的信里四步分别验证了什么？

**练习 2（生命周期六态造箱实验）**：只用命令把六个状态各「造」出来并截图记录 STATUS：docker create 创建 created 态（提示：造完 ps -a 看它的 STATUS）；docker start 开进 running；docker pause/unpause 玩冻结与解冻；进一只 -it ubuntu 用 exit 做出 stopped，再 docker start 复活它；最后 --rm 与 docker rm 各清一只。把「每条命令 → 状态迁移」整理成你自己的六态图（对照 2.4.1 的图查漏）。

**练习 3（共享内核侦探题）**：起一只 `docker run -d --name web nginx`，在宿主机 ps aux 里找到它的 master 进程 PID；然后依次做三件事：`ls /proc/该PID/` 确认它在宿主机的 /proc 里安家；宿主机执行 `uname -r`，再 `docker run --rm ubuntu uname -r` 对比两次输出；解释「为什么宿主机上能直接看到并查到容器进程的档案、为什么两个 uname -r 输出完全一样」。最后 `docker stop web && docker rm web` 收箱，并说清这跟 `docker rm` 镜像不删层有什么关系。
