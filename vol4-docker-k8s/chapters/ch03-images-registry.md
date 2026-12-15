---
title: "第 3 章 镜像与仓库：分层的艺术"
sidebarTitle: "第 3 章 镜像与仓库"
---

# 第 3 章 镜像与仓库：分层的艺术

> 第 2 章你开过 hello-world、ubuntu、nginx 三只集装箱，但对「镜像」还只是知其然：它从仓库来、躺在 /var/lib/docker、有大有小。本章把它拆开看个究竟——镜像是一只千层蛋糕，每层只读、可复用、磁盘上只存一份；读懂了分层，pull 的输出、images 的 SIZE、latest 标签的坑，全都有了答案。这是容器时代最重要的「磁盘意识」升级课。

> **本章目标**
> - 能用千层蛋糕和透明胶片讲清镜像的分层结构与联合挂载，说透「两个镜像共享 base 层，磁盘只存一份」。
> - 能逐行读 docker pull 的输出（Pull complete、Digest 校验、Already exists），逐列读 docker images，并用 docker system df 算清磁盘真账。
> - 会用 docker commit 把容器拍成镜像（教学用途），并能说出生产为什么不推荐它。
> - 能解释 latest 只是「默认标签」不是「最新版」，会用固定 tag 与 @sha256 摘要把镜像锁死。
> - 会挑 base 镜像（alpine/slim/debian 的取舍），会用 inspect 和 history 侦探式地查一只镜像的档案。

---

## 3.1 镜像是什么：千层蛋糕与只读模板

**这一节解决什么问题：docker images 里那只 188 MB 的 nginx，里面到底装了什么？为什么两只镜像加起来没有 376 MB？**

### 3.1.1 镜像与容器：图纸与集装箱

先给正式定义：**镜像（Image）是一个只读模板**——打包好的文件系统快照，里面装着运行一个程序所需的全部家当：发行版的用户态文件、运行时、依赖库、你的程序、默认启动命令。**容器（Container）是按镜像开出来的运行实例**。用码头的比喻：镜像是船坞里按标准图纸预制好的一只空集装箱（没装货、没通电、不能跑），容器是这只箱子被吊上船、通电开工的那一刻。一只镜像可以开出任意多只容器——图纸复印一百份，每份开一只箱，互不干扰。

第 2 章你已经实践过这个关系：`docker run -d --name web nginx` 就是把 nginx 镜像这只「预制箱」吊起来开工；`docker rm web` 收走箱子，而镜像图纸还在，随时再开一只。镜像与容器是「一对多」的模板关系——这是理解后面一切（分层、复用、commit）的地基。

顺手立一个术语习惯：书里说的「镜像名」严格讲是**镜像引用（Reference）**——`堆场/命名空间/仓库名:标签` 四段式的完整地址（如 docker.io/library/nginx:1.27），平时只写后两段是享受默认值的便利；3.2.1 节会把它拆开验明正身，3.4 节还会用它在生产清单里锁货。

### 3.1.2 分层（Layer）与联合挂载：蛋糕怎么叠

如果镜像是一整块不可分割的大箱子，会有两个致命浪费：改一个配置文件就要重发一整只 188 MB 的箱子；两只都基于 Ubuntu 的镜像，Ubuntu 那部分得存两份。Docker 的答案是**分层（Layer）**——把镜像拆成一叠只读的薄层，一层叠一层，像千层蛋糕，也像一叠透明胶片：每层记录「相对下一层的变化」，叠齐了从正面看，就是一只完整的箱子。

第 2 章见过的那只 nginx 镜像，拆开来大致是这么一叠：

```mermaid
flowchart LR
    A["第 1 层（底层）<br/>debian:bookworm-slim<br/>发行版地基"] --> B["第 2 层<br/>apt 装好的 nginx<br/>与运行库"]
    B --> C["第 3 层（顶层）<br/>配置文件与<br/>启动脚本"]
    C --> D["镜像定型<br/>三层全部只读"]
    D --> E["容器开跑<br/>顶部再加一层<br/>可写的空白胶片"]
```

读图：前三层是镜像的「出厂内容」，全部只读——你永远改不了镜像里的任何一层；容器真正开跑时，Docker 在这叠胶片顶上**加一层空白的可写层**，你在容器里的所有写入——写的文件、装的包、敲命令留下的历史——都只落在这层新胶片上，下面的出厂层一尘不染。这种「多叠只读层 + 顶部可写层，拼装成一个完整文件系统视图」的机制，术语叫**联合挂载（Union Mount，把多层目录叠挂成一根目录的技术）**——第 2 章 docker info 里那个 `Storage Driver: overlay2`，就是它在 Linux 上的实现，名字里的 overlay 就是「覆盖叠加」。

分层带来的第一个好处立刻可见：**改哪层发哪层**。nginx 出了安全补丁，镜像作者只需重做「装 nginx」那一层，底下的发行版层原封不动——用户下载的只是变化的层。这个好处在下一节变成磁盘上的真金白银。

### 3.1.3 层复用：磁盘只存一份

分层的第二个好处是**复用**。Docker 给每一层发一个内容指纹（第 2 章见过的 Digest）：内容一样的层，指纹一样，磁盘上就只存一份。两只都基于 ubuntu 的镜像，共享底下那只 Ubuntu 蛋糕胚：

```mermaid
flowchart TD
    BASE["共享蛋糕胚<br/>ubuntu 的全部层<br/>磁盘只存这一份"] --> IMG1["镜像 A<br/>ubuntu:24.04<br/>（与 noble 是同一只）"]
    BASE --> IMG2["镜像 B<br/>my-ubuntu:v1<br/>+ 一张字条层"]
    IMG1 --> C1["容器 1"]
    IMG2 --> C2["容器 2"]
```

这只蛋糕胚不是抽象概念，3.3 节 commit 实验后会用 `docker system df -v` 亲眼看它的账：两只镜像各自报告 78.1 MB，磁盘上却只有一份 78.1 MB 加一小条字条层。对照一下卷 1 第 11 章的老朋友：这跟文件系统里「同一份内容只占一块盘」的省盘思想一脉相承——卷 1 靠硬链接和去重工具，Docker 靠内容寻址的分层，殊途同归。**磁盘意识到了容器时代升级成「层意识」**：看磁盘占用不再看「装了几个软件」，而要看「叠了几层、共享了多少」。

> **SRE 贴士**：把「层」当成容器时代的计量单位。评估一台容器主机的磁盘水位，问的不是「装了什么」，而是「拉了哪些镜像、它们的层有多少重叠」——这正是 3.2 节 docker system df 要教你的读法。卷 1 第 11 章的 df 习惯没有过时，只是多了一层翻译。

<br />

## 3.2 docker pull 逐行读：每层怎么进港

**这一节解决什么问题：docker pull 刷过一屏的 Pull complete 和 Already exists 到底在说什么？docker images 的 SIZE 为什么不能当磁盘占用读？**

### 3.2.1 首拉一只镜像：Pull complete 与 Digest 校验

以第 2 章用过的 nginx 为例，这次盯住完整输出（你的环境会略有不同）：

```bash
docker pull nginx:1.27
```

示例输出（你的环境会略有不同）：

```text
1.27: Pulling from library/nginx
7cf63256a31a: Pull complete
b7f2b3c0d1e4: Pull complete
2a9d8f7e6b5c: Pull complete
9e8d7c6b5a4f: Pull complete
c1b2a3d4e5f6: Pull complete
f0e1d2c3b4a5: Pull complete
Digest: sha256:3d6175e5b6c1a4d9b8e2f7a1c5d0b3e6f9a2c8d1e4b7f0a3c6d9e2b5a8f1c4d7
Status: Downloaded newer image for nginx:1.27
docker.io/library/nginx:1.27
```

<!-- TODO-VERIFY: docker pull nginx:1.27 -->

逐行读，四段信息：

- **1.27: Pulling from library/nginx**——声明去哪个堆场（library/nginx 是 Docker Hub 官方命名空间）拉哪个标签的货。nginx:1.27 这只镜像按 3.1.2 的叠法有 6 层，所以后面跟着 6 行进度。
- **6 行 `Pull complete`**——每层一只集装箱：下载、解压、校验内容指纹，三件事齐了才报 Pull complete。没有哪层「大致下完了」，只有校验通过或失败——**每层都按 sha256 指纹验货**，下载途中被篡改或截断的层根本进不了本地库。
- **Digest: sha256:...**——这批货的**铅封号**：把整只镜像的全部层内容算出来的总指纹。内容变，铅封号必变；铅封号一致，就可以确信拿到的是同一只镜像——不管它是从哪个堆场、哪条网线来的。3.4 节「锁版本」就锁这个号；供应链安全（确认「跑的货就是你以为的货」）在第 8 章还有它的续篇。
- **Status: Downloaded newer image ... 与最后一行全名**——收货回执。最后一行把镜像的**完整引用**展开给你看：docker.io（默认堆场）/ library（官方命名空间）/ nginx（仓库名）: 1.27（标签）。你平时写的 nginx:1.27，是这套全名的缩写。

### 3.2.2 Already exists：去重的现场

层复用不是口头承诺，换个标签再拉一次就能亲眼看见。ubuntu 的 24.04 有个代号标签 noble，两个标签指向同一只镜像——先拉 24.04，再拉 noble：

```bash
docker pull ubuntu:24.04
docker pull ubuntu:noble
```

示例输出（第二次 pull 的部分，你的环境会略有不同）：

```text
24.04: Pulling from library/ubuntu
b7233d4be193: Pull complete
...（ubuntu 的各层略）...
Digest: sha256:e3f8a9b2c1d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0
Status: Downloaded newer image for ubuntu:24.04

noble: Pulling from library/ubuntu
b7233d4be193: Already exists
...（各层全部 Already exists，略）...
Digest: sha256:e3f8a9b2c1d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0
Status: Downloaded newer image for ubuntu:noble
```

<!-- TODO-VERIFY: 先 docker pull ubuntu:24.04 再 docker pull ubuntu:noble 看逐层 Already exists -->

读法：第二次 pull 每层都是 **Already exists**——Docker 每层先算指纹、比对本地库，本地已有就一个字节都不下载。两个标签、两条 pull 命令，磁盘上只进港了一只镜像。这也解释了为什么把镜像从 latest 换成固定标签再 pull 往往「秒完」：只要层内容一致，Docker 根本不重复下载。这套「按内容存取」的记账方式有个术语叫**内容寻址存储（Content-Addressable Storage，内容当地址、指纹当门牌）**，记住思想即可：**同一内容，全机只存一份**。还有一个观感细节：各层的下载与解压是并行的，进度行的先后顺序不严格等于层的堆叠顺序，最终以每层 Pull complete 的验收为准——第一次看到行序「乱」不要疑心机器坏了。

### 3.2.3 docker images 逐列读

本地堆场现在有多少家当：

```bash
docker images
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY    TAG      IMAGE ID       CREATED        SIZE
ubuntu        24.04    b59d21593727   5 weeks ago    78.1MB
ubuntu        noble    b59d21593727   5 weeks ago    78.1MB
nginx         1.27     a72860cb95fd   3 weeks ago    188MB
hello-world   latest   74cc54e27dc4   2 months ago   13.3kB
```

<!-- TODO-VERIFY: docker images（nginx/ubuntu 两种标签/hello-world） -->

五列逐列点名：

- **REPOSITORY**——仓库名，货的品牌。注意 ubuntu 出现了两次：24.04 和 noble 各占一行。
- **TAG**——标签，同一仓库里区分不同版本货的贴纸。**关键观察：24.04 和 noble 两行的 IMAGE ID 一模一样**——标签只是贴纸，贴纸下面是同一只箱子。删掉一个标签，箱子毫发无损；所有标签都撕了，这只箱子才成无主货（Docker 管它叫悬空镜像，第 4 章清理时再见）。
- **IMAGE ID**——镜像的身份证（配置总指纹的短形式），真正唯身份的是它。
- **CREATED**——镜像在仓库里的「出厂时间」，不是你拉取的时间；hello-world 显示 2 months ago 是说这只镜像两个月前发布，跟你的本地操作无关。
- **SIZE**——最容易读错的一列，单独开一小节讲。

两个顺手的小开关也认识一下：`docker images -q` 只输出 IMAGE ID 一列，脚本里配合批量清理用（第 7 章会用到这个组合）；`docker images --no-trunc` 把截短的 12 位 ID 展开成完整 64 位——排障时对不上号就用它。

### 3.2.4 SIZE 的算法与磁盘真账：docker system df

官方文档对 SIZE 的定义是：**镜像本身与其全部父层的合计体积**。也就是说，SIZE 回答的是「这叠蛋糕有多厚」，不是「这份镜像独占了多少磁盘」——共享层不会从 SIZE 里扣掉（ubuntu 的 78.1 MB 在 24.04 和 noble 两行里各算了一遍），但磁盘上只存一份。那真账怎么算？问 Docker 的财务：

```bash
docker system df
```

示例输出（你的环境会略有不同）：

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          3         0         266.2MB   266.2MB (100%)
Containers      1         0         14.3kB    14.3kB (100%)
Local Volumes   0         0         0B        0B
Build Cache     0         0         0B        0B
```

<!-- TODO-VERIFY: docker system df -->

四行账本读法：Images 一栏的 TOTAL 是 3——24.04 和 noble 是同一只镜像，只记一次；SIZE 266.2 MB 是**去重后的真实磁盘占用**（nginx 188 + ubuntu 78.1 + hello-world 0.013，四舍五入）。对比一下：把 docker images 四行的 SIZE 加起来约 357 MB，比真账虚报了 90 MB——虚的就是那只被数了两遍的 Ubuntu。**RECLAIMABLE 是可回收部分**：ACTIVE 为 0 的内容（没有容器在用）原则上都能清理，以后磁盘紧张时，这四行就是你的行动清单（具体怎么清，第 7 章专讲）。ACTIVE 一列多看一眼有惊喜：它数的是「正被在跑容器使用」的份数，哪天你发现一个 188 MB 的镜像 ACTIVE 为 0，它就是磁盘上的头号闲置大户。

想看「共享了多少、独占多少」的明细，加 `-v`（verbose）：

```bash
docker system df -v
```

示例输出（只截 Images 段，你的环境会略有不同）：

```text
Images space usage:

REPOSITORY   TAG      IMAGE ID       SIZE     SHARED SIZE   UNIQUE SIZE   CONTAINERS
ubuntu       24.04    b59d21593727   78.1MB   78.1MB        0B            0
ubuntu       noble    b59d21593727   78.1MB   78.1MB        0B            0
nginx        1.27     a72860cb95fd   188MB    0B            188MB         0
hello-world  latest   74cc54e27dc4   13.3kB   0B            13.3kB        0
```

<!-- TODO-VERIFY: docker system df -v 的 Images space usage 段 -->

SHARED SIZE 是这只镜像「与别家合住」的部分，UNIQUE SIZE 是独居的部分。Ubuntu 两个标签 78.1 MB 全是 SHARED——它们本来就是同一只镜像。3.3 节 commit 出自己的镜像后，这张表会多出一行最有教学价值的账，到时再看。

> **SRE 贴士**：把 `docker system df` 加进你的巡检清单（和卷 1 第 11 章的 df -h 并排跑）。df 看「整块盘」的水位，system df 看「Docker 这个户头」的花销——容器主机的磁盘意外走红，八成是 Images 和 Build Cache 两行贡献的。每周扫一眼 RECLAIMABLE，磁盘焦虑少一半。

<br />

## 3.3 commit 快照法：把跑着的容器拍成镜像

**这一节解决什么问题：不改一行「配方」，能不能把一只正在跑的容器原样保存成镜像？这个方便法门为什么生产上不能用？**

### 3.3.1 三步快照实验

**docker commit**（把容器的当前状态固化成一只新镜像）就是干这个的。先开一只交互容器，在里面留下点痕迹：

```bash
docker run -it --name patch ubuntu
```

进去之后写一张「到此一游」的字条，然后按 Ctrl+P Ctrl+Q 脱身（2.4.2 节的离岗手法，箱子还开着）：

```bash
echo "SRE 到此一游 2026-12-15" > /root/note.txt
```

回到宿主机，把这只容器拍成镜像：

```bash
docker commit patch my-ubuntu:v1
```

示例输出（你的环境会略有不同）：

```text
sha256:9c4b1f2e6a35f7d8e9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2
```

<!-- TODO-VERIFY: docker run -it --name patch ubuntu 内写字条后 Ctrl+P+Q，docker commit patch my-ubuntu:v1 -->

回执是一串 sha256——新镜像的 ID。验货：

```bash
docker images
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY    TAG      IMAGE ID       CREATED          SIZE
my-ubuntu     v1       9c4b1f2e6a35   10 seconds ago   78.1MB
ubuntu        24.04    b59d21593727   5 weeks ago      78.1MB
ubuntu        noble    b59d21593727   5 weeks ago      78.1MB
nginx         1.27     a72860cb95fd   3 weeks ago      188MB
hello-world   latest   74cc54e27dc4   2 months ago     13.3kB
```

<!-- TODO-VERIFY: docker images 出现 my-ubuntu:v1 -->

读法：列表顶上多了 my-ubuntu:v1，CREATED 是「10 seconds ago」——它不是从仓库拉的，是本机刚造的。SIZE 显示 78.1 MB，跟 ubuntu 几乎一样——这正是分层的功劳：my-ubuntu = ubuntu 的全部只读层 + 顶部一条 14 kB 左右的字条层，3.1.3 的蛋糕胚共享在这里兑现。用 `docker system df -v` 看，my-ubuntu 那行的 SHARED SIZE 约 78.1 MB、UNIQUE SIZE 只有十几 kB——铁证如山。

补一个小实验收尾：`docker attach patch` 钻回箱子，再 exit 下班——容器转入 stopped。你会发现 commit 对停止的容器照样有效（快照冻结的是文件系统，不要求箱子在跑）；你刚才那次是在箱子还开着时拍的，两种时机都合法。用完 `docker rm patch` 把实验容器清掉，现场只剩那只新镜像。

### 3.3.2 commit 拿到什么、拿不到什么

commit 的本质一句话：**把容器的可写层打包成一只新只读层，叠在原镜像上，冻结成新镜像**。它的能力边界也在这句话里：

| | commit 给你的 | commit 给不了你的 |
| --- | --- | --- |
| 文件系统 | 可写层的全部内容（文件、目录、改动） | 原镜像层的历史细节（好在层还在，共享着） |
| 过程记录 | 无——只冻结「结果」 | 当年怎么改的、按什么顺序、谁改的、为什么改 |
| 指令清单 | 无 | 相当于 Dockerfile 的配方（第 4 章的主角） |
| 可复现性 | 换台机器从零重演？没门 | 从源码重新构建出一只一模一样的 |

commit 出来的那只新层，在 3.6.2 节的 history 里会现出原形：「当年执行的指令」一栏几乎是空白——因为它不是执行指令产生的，是快照产生的。**一只没有配方的镜像，就是一只黑箱**。

### 3.3.3 为什么生产不用 commit

先给结论：**commit 是合法的教学工具和应急手段，不是生产建镜像的方式**。理由拿你已经学过的话就能说清——它和卷 2 第 13 章批判的「手敲变更」是同一宗罪。手敲 nginx 配置不留文档，三个月后没人说得清哪行是谁改的、为什么改，卷 2 给这类行为起过名：**审计黑洞**。commit 镜像就是配置管理意义上的审计黑洞：

1. **不可追溯**——镜像里的每层怎么来的没有记录，镜像里被顺手装了什么、删了什么，无从审计；
2. **不可重建**——「重建一台一模一样的机器」是卷 2 第 15 章立下的底线，commit 镜像换个机器就失传，只能整只 tar 搬运；
3. **不可评审**——无法 diff、无法 code review、无法进 git，变更质量全凭操作者手稳；
4. **不可持续**——每一版都要靠人肉再 commit 一次，规模化后必乱。

生产的正确姿势是把「改什么」写成配方文件（Dockerfile），进 git、走评审、自动构建——配方即代码，审计黑洞从根上堵死。这正是第 4 章的主题；本章你只需要会 commit、并且知道它为什么只配待在实验室。

> **警告**：commit 镜像在实验室随便玩，但**不要让它混进任何正式环境**。一条实用的自检：凡是「说不清这层是谁、什么时候、为什么存在」的镜像，一律不许上生产登记册——和卷 3 第 5 章对账号的原则一样（每个账号都要说得清是谁、干什么），每层镜像也要说得清来路。来路不明的镜像，比来路不明的软件包更危险，因为它看起来「能跑」。

> **SRE 贴士（生产 vs 实验室）**：commit 也并非一无是处——应急抢救时要「冻结现场留证」、快速原型要「先把能跑的存下来」，它都有正当戏份。但用完必须尽快把改动补写成 Dockerfile 进 git。一句话分工：commit 负责「留住现场」，Dockerfile 负责「说清来历」——后者永远要跟上，否则现场就变成了黑洞。

<br />

## 3.4 tag 专段：latest 的坑与锁版本姿势

**这一节解决什么问题：docker pull nginx 不写标签也能拉，省事得很——这个「默认标签」藏着什么生产事故？锁版本到底锁什么？**

### 3.4.1 latest 只是「默认标签」，不是「最新版」

先纠正一个字面陷阱：`docker pull nginx` 和 `docker pull nginx:latest` 是同一条命令——**不写标签，Docker 自动补 latest**。第 2 章你拉的 hello-world、ubuntu、nginx，其实都是 latest 标签的货。

而 latest 的真正问题是：它**只是「被贴上 latest 贴纸的那只」**，跟「最新发布的版本」没有必然关系。标签是仓库维护者手工贴的：今天 latest 指向 1.27，三个月后维护者把贴纸撕下来贴到 1.29 上——货换了，标签没换。更要命的一种情形：某项目发布重大改版后把 latest 重新指向一个行为大变的版本，你三个月前验证过的部署，今天照着同一份清单重做，拿到的却是另一只箱子。

感受一下漂移的时间线：1 月你用 nginx:latest 验证部署（当时它指向 1.27.4）；3 月上游发布 1.28.0，维护者把贴纸移了过去；6 月新机器照同一份清单部署，拉到的是 1.28.0——**部署记录一字未改，实际跑的东西变了**。没有人犯错，但事故已经埋好。

对实验室这只是小惊喜，对生产这是**配置漂移的镜像版**：部署清单一字未改，实际拉到的镜像却随时间悄悄变了——今天构建和明天构建产出不一致，「在我机器上是好的」有了新的来源。卷 3 第 5 章给数据库「锁紧大门」用的是 bind-address 和最小权限：**不给不确定性留门缝**。给镜像锁紧大门，锁的就是标签——同一个哲学，换了个战场：门可以开，但要锁；货可以新，但要你亲手决定什么时候换新，而不是让远端的贴纸替你决定。

### 3.4.2 锁版本姿势表

从松到紧，四档写法收成一张表（以 nginx 为例）：

| 写法 | 锁到哪 | 谁还会变 | 适用场景 |
| --- | --- | --- | --- |
| `nginx` | 什么都不锁（= latest） | 随远端贴纸漂移 | 只配待在实验室随手试 |
| `nginx:1.27` | 锁大版本 | 补丁与重建仍会带来小变化 | 学习实验、内部玩具环境 |
| `nginx:1.27.4-bookworm` | 锁版本号 + 发行版 | 只有官方重建镜像时微变 | 生产起步姿势，第 6 章 Compose 清单里用它 |
| `nginx@sha256:e37b...` | 锁死到内容指纹（digest） | 永不漂移——内容变了指纹就对不上 | 供应链要求高的生产、要可复现的构建 |

第三、四档通常组合使用：清单里写具体标签 + digest，人读标签、机器验指纹。digest 从哪来？两个来源：

```bash
docker images --digests
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY   TAG                 DIGEST                    IMAGE ID       SIZE
nginx        1.27                sha256:e37b6891fb2f...    a72860cb95fd   138MB
ubuntu       24.04               sha256:e3f8a9b2c1d4...    b59d21593727   78.1MB
```

<!-- TODO-VERIFY: docker images --digests -->

DIGEST 列就是 3.2.1 里那个铅封号（末尾的 `docker.io/library/nginx@sha256:...` 全引用也可从 `docker inspect` 的 RepoDigests 字段读到，第 5 章用 inspect 时顺路就见）。把带 digest 的完整引用抄进部署清单，这只镜像的内容就焊死了——想换新版本，必须有人显式更新清单，变更从此有据可查。

顺手记一条掏 digest 的快手命令（`--format` 指定只掏某个字段，免得翻整只档案袋）：

```bash
docker inspect --format '{{index .RepoDigests 0}}' nginx:1.27
```

示例输出（你的环境会略有不同）：

```text
docker.io/library/nginx@sha256:e37b6891fb2f8a9c7d6e5f4b3a2c1d0e9f8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c
```

<!-- TODO-VERIFY: docker inspect --format '{{index .RepoDigests 0}}' nginx:1.27 -->

输出就是「堆场/命名空间/镜像名@sha256:指纹」的完整引用，原样抄进部署清单即可。

用一张决策图收束本节：

```mermaid
flowchart TD
    A["写部署清单时<br/>镜像引用怎么写？"] --> B["裸写 nginx<br/>= nginx:latest"]
    A --> C["写 nginx:1.27.4-bookworm<br/>锁版本 + 发行版"]
    A --> D["再加 @sha256 铅封<br/>锁死到内容"]
    B --> E["实验室图省事可以<br/>生产等于把方向盘交给远端贴纸"]
    C --> F["生产的起步姿势<br/>版本升级 = 改清单 + 走变更"]
    D --> G["高要求场景再加一道锁<br/>供应链安全第 8 章接续"]
```

> **警告**：生产环境的任何部署清单（Compose 文件、K8s manifests、CI 脚本）里出现**不带标签的裸镜像名或 :latest**，都应视作缺陷修掉——它把「生产跑的是哪只镜像」这个最基本的事实，交给了远端仓库的贴纸游戏。漂移不会当场爆炸，它让「三个月前验证过的东西今天复现不出来」，等你在变更窗口里撞上它，排查的代价比当初多写十个字符贵一千倍。

<br />

## 3.5 Docker Hub 与选镜像：货架上怎么挑

**这一节解决什么问题：仓库是什么概念？面对货架上成百上千只同名镜像，官方货、认证货、个人货怎么挑？base 镜像选 alpine 还是 slim？**

### 3.5.1 registry 概念一瞥

**仓库（Registry，存放与分发镜像的服务端堆场）**是镜像的集散地：作者把镜像 push 上去，用户 pull 下来，第 3.2 节的铅封校验全程护航。堆场不止一家，先混个脸熟：

| 堆场 | 引用前缀 | 一句话画像 |
| --- | --- | --- |
| Docker Hub | docker.io（可省略） | 默认大堆场，官方镜像都在 library/ 命名空间 |
| Quay | quay.io | Red Hat 家的主港，容器生态另一极 |
| GHCR | ghcr.io | GitHub 家，与代码仓库同门进出 |
| 云厂商私有仓库 | 各云自己的域名 | 生产团队的常规选择，配凭据使用 |
| 自建 registry | 你自己的域名 | 内网环境用官方 registry 镜像一键起港 |

各家的货怎么引用也随堆场变：`docker.io/library/nginx` 是 Hub 官方货，`quay.io/某组织/某镜像` 是 quay 的货，中间那段「组织/项目」名出现得越多，来路越要查。企业内网还能用官方 registry 镜像一条 `docker run` 自建一个（第 6 章起你会具备这个动手能力）。国内网络 pull Hub 缓慢时，可在 `/etc/docker/daemon.json` 里配 `registry-mirrors` 走国内加速节点——初学知道有这回事即可，配置方法随你的网络环境而定。

### 3.5.2 官方货怎么认：Official 与 Certified

Docker Hub 给两类可信货发了灯标：**Official Image**（官方镜像，`library/` 命名空间下，由上游项目与 Docker 联合维护——nginx、ubuntu、redis 都在此列）和 **Verified Publisher**（认证发布商，商业软件的官方账号）。挑选的优先级一句话：**官方货优先，认证货次之，个人上传的镜像必须查清来路再用**。进了镜像页还要看三样：Tags 页有哪些标签可选（3.4 的锁版本姿势要有货可锁）、最近更新时间（停在两年前的镜像要么是稳定到无需更新，要么是被遗弃了）、支持的平台架构。

不打开网页也能先粗筛一把——命令行搜索堆场：

```bash
docker search nginx
```

示例输出（你的环境会略有不同）：

```text
NAME               DESCRIPTION                                   STARS   OFFICIAL
nginx              Official build of Nginx.                      20k     [OK]
nginxinc/nginx-unprivileged（认证发布商的镜像，略）                90
...（个人上传的镜像若干，略）...
```

<!-- TODO-VERIFY: docker search nginx -->

OFFICIAL 列的 [OK] 就是官方灯标的命令行版；STARS 是收藏数，可当人气参考但别当质量认证——真正决定用不用，还是回到镜像页做「三查」（下方贴士）。

### 3.5.3 base 镜像怎么挑：alpine / slim / debian 的取舍

第 4 章写 Dockerfile 时，第一行 FROM 就要选一只 **base 镜像（作为你镜像底层的地基镜像）**。常见的三只候选，取舍收成一张表：

| 候选 | 体积（落盘约） | 包管理 | 特点与取舍 |
| --- | --- | --- | --- |
| `alpine` | 约 8 MB | apk | 极小极快；但用的是 musl libc，少数依赖 glibc 的程序会水土不服，排查成本要预算 |
| `debian:bookworm-slim` | 约 75 MB | apt | Debian 精简版，glibc 兼容性最好，apt 生态全；体积与兼容的平衡点 |
| `ubuntu:24.04` | 约 78 MB | apt | 与 slim 同为 Debian 系，家底更全但大一些；团队习惯 Ubuntu 时顺手 |

选型口诀：**实验图快用 alpine，兼容优先用 slim，团队惯性用 ubuntu**。拿不准时用 slim——它省掉了发行版 90% 的体积，留住了 glibc 的全部兼容性，是「不小不小、正好够用」的中庸答案。book 的磁盘小账（第 2 章 2.1.3）在这里也是选票之一：底座每省 70 MB，你的 / 盘就宽裕 70 MB。体积怎么提前打听？镜像页的 Tags 列表标着每只标签的压缩体积，pull 完用 docker images 看落盘体积——两个数一比，心里就有压缩比的秤了。

### 3.5.4 离线搬运：docker save / load

连不上堆场的机器（内网生产、带宽紧张的实验机）也能拿到镜像——先把镜像从堆场搬进一只 tar 文件：

```bash
docker save -o nginx-127.tar nginx:1.27
sha256sum nginx-127.tar
```

把 tar 用 U 盘或内网传到目标机器，校验指纹一致后解箱入港：

```bash
docker load -i nginx-127.tar
```

示例输出（你的环境会略有不同）：

```text
Loaded image: nginx:1.27
```

<!-- TODO-VERIFY: docker save -o nginx-127.tar nginx:1.27 与目标机 docker load -i -->

读法：save 按 3.2.4 的官方口径把镜像**连全部父层一起**打成一个 tar——离线世界里的镜像就是一只文件，整只搬、整只验（先 sha256sum 后 load，跟卷 3 第 4 章对备份文件的态度一致：先验货，再入库）。这只 tar 的体积就是 3.2.3 里 SIZE 那一栏的量级——又是那只 188 MB 的 nginx，怎么搬都绕不开它，瘦身的价值在离线场景里只会更直接。load 完再验一道终检：`docker images --digests` 对比源机与目标机的 DIGEST——铅封号一致，证明这只 tar 千里迢迢没有掉包；这正是 3.2.1 那个铅封号「跨堆场、跨介质都认账」的又一次兑现。

> **SRE 贴士**：挑镜像的完整动作是「三查一验」：查灯标（Official/Certified）、查更新时间与 Tags、查 Dockerfile（官方镜像的 GitHub 链接就挂在页面下，能看到每层怎么来的）；装完用 `docker history` 亲验层与指令（下一节的主角）。第三查尤其值得养成习惯——官方镜像的构建脚本是最好的 Dockerfile 教材，第 4 章正好用得上。

<br />

## 3.6 inspect 与 history：镜像的档案袋

**这一节解决什么问题：一只镜像「出厂时会干什么、每一层当年执行了什么」——不猜、不问人，用哪两条命令查档案？**

### 3.6.1 docker inspect：元数据档案袋

```bash
docker inspect nginx:1.27
```

示例输出（节选关键字段，你的环境会略有不同）：

```text
[
    {
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 187697123,
        "Config": {
            "Env": [
                "PATH=/usr/local/sbin:...",
                "NGINX_VERSION=1.27.4",
                "...（其余环境变量略）..."
            ],
            "Cmd": [
                "nginx",
                "-g",
                "daemon off;"
            ],
            "ExposedPorts": {
                "80/tcp": {}
            }
        },
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:7cf63256a31a...",
                "...（共 6 层，余略）..."
            ]
        }
    }
]
```

<!-- TODO-VERIFY: docker inspect nginx:1.27 关键字段 -->

档案袋里挑四样读：**Size** 与 docker images 的 SIZE 同源（3.2.4 的口径）；**Config.Cmd** 是出厂预设的主命令——第 2 章 2.5.1 那个「daemon off」之谜在此揭晓：不是谁敲了特殊参数，是镜像把 `nginx -g daemon off;` 写死在了 Cmd 里，容器一开跑就执行它；**ExposedPorts** 是 docker ps 里 `80/tcp` 的出处；**RootFS.Layers** 的数组长度就是层数——3.1.2 的千层蛋糕在这里给出官方层数。以后遇到任何「这只镜像会干什么」的疑问，一律先 inspect 后开口。进阶一行：`docker inspect -f '{{.Config.Cmd}}' nginx:1.27` 直接掏出 Cmd 字段（`-f` 与 `--format` 同义，模板语法与 3.4.2 那条掏 digest 的一脉相承），比翻整个档案袋快。

### 3.6.2 docker history：每层当年执行了什么，侦探视角

inspect 看「现在」，history 看「当年」——每一层是执行什么指令长出来的：

```bash
docker history nginx:1.27
docker history my-ubuntu:v1
```

示例输出（节选，你的环境会略有不同）：

```text
IMAGE          CREATED        CREATED BY                                      SIZE
a72860cb95fd   3 weeks ago    CMD ["nginx" "-g" "daemon off;"]                0B
<missing>      3 weeks ago    EXPOSE map[80/tcp:{}]                           0B
<missing>      3 weeks ago    RUN /bin/sh -c ...（安装 nginx 的指令，略）...   55.7MB
<missing>      3 weeks ago    ...（nginx 镜像的其余历史层略）...

9c4b1f2e6a35   2 hours ago    bash                                            14.3kB
b59d21593727   5 weeks ago    /bin/sh -c #(nop)  CMD ["/bin/bash"]            0B
...（ubuntu 镜像的其余历史层略）...
```

<!-- TODO-VERIFY: docker history nginx:1.27 与 my-ubuntu:v1 -->

三处侦探线索。其一，**CREATED BY 一栏就是当年的指令**：RUN 装了什么、EXPOSE 开了什么口子、CMD 默认跑什么，一层行一条供词——镜像从哪来、都装过什么，尽在此表，审计员看了都要说好。其二，**<missing> 不是故障**：这些层的记录存在仓库的清单里，本地只需验指纹，属正常显示，别去「修」它。其三，对照下面 my-ubuntu 的第一行：CREATED BY 只有一个光秃秃的 **bash**——这是 commit 造的层，它不是执行指令长出来的，是快照冻出来的，所以「供词」只有当时容器里跑着的进程名。3.3.3 说 commit 镜像不可追溯，证据就在这一行：三个月后审计问「这只镜像怎么来的」，history 只能交出一个「bash」，而 Dockerfile 造的镜像能交出完整供词——这就是配方与快照的差别。

### 3.6.3 镜像瘦身意识：为什么 base 要挑小的

最后补上本章反复埋的那条线：**为什么要选 alpine/slim 当 base**。四个理由一路排下来：拉得快（188 MB 与 8 MB 的下载时间差一个数量级）、磁盘省（book 的 1 GiB 小账，第 2 章 2.1.3）、攻击面小（装得越少，可被利用的部件越少，第 8 章呼应）、分发省（save/load 的 tar 也跟着小）。瘦身三板斧先记名字：**换小 base、安装与清理写进同一层、多阶段构建**——其中「删了也白删」的跨层原理和第三板斧的完整玩法，是第 4 章 Dockerfile 的主菜，本章只立意识：镜像瘦身不是抠门，是工程纪律，底座每瘦一分，后面每一次 pull、每一份备份、每一个离线包裹都跟着受益。从今天起养成一个小习惯：每次 pull 之前先问一句「有没有更小的官方变体」——多这一问，你的堆场十年后还清爽。

> **SRE 贴士**：接手任何陌生镜像，先 `docker history` 再 `docker inspect`，五分钟摸清「它当年做了什么、开机会干什么」——这是容器时代的查家底动作。把这两个命令写进你的镜像准入检查单：history 看不出可疑行为（比如下载来路不明脚本的 RUN 层）、inspect 的 Cmd 不合预期的，一律不让进生产。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 镜像与容器 | 镜像是只读模板（预制空箱），容器是运行实例（开箱上工）；一只镜像可开任意多只容器，rm 不伤镜像 |
| 分层与联合挂载 | 镜像 = 叠只读层（千层蛋糕/透明胶片），容器顶部加一层可写层；overlay2 是 Linux 上的实现；改哪层发哪层 |
| 层复用 | 每层按内容指纹（Digest）寻址，同内容全机只存一份；磁盘意识升级为「层意识」：看重叠不看数量 |
| pull 逐行 | Pull complete = 下载+解压+指纹校验三关全过；Digest 是整只镜像的铅封号；Already exists = 指纹命中本地、一字节不下载 |
| images 逐列 | REPOSITORY/TAG/IMAGE ID/CREATED/SIZE；同 IMAGE ID 的多标签是同一只镜像；SIZE 是「整叠层厚度」不是磁盘独占 |
| 磁盘真账 | docker system df 报去重后的真实占用与 RECLAIMABLE；-v 的 SHARED/UNIQUE 拆出共享与独居；巡检清单加它 |
| commit | 把容器可写层冻成新层叠出镜像；只冻结结果不留过程；生产禁用——审计黑洞（卷 2 第 13 章），不可追溯不可重建不可评审 |
| latest 的坑 | 不写标签=自动补 latest；latest 只是远端贴纸，与最新无关；不锁版本=生产漂移（卷 3 第 5 章「锁紧大门」哲学） |
| 锁版本四档 | 裸名（实验室）→ 大版本 → 版本+发行版（生产起步）→ @sha256 铅封（内容焊死）；digest 从 --digests 或 inspect 读 |
| 仓库与选货 | Docker Hub/quay/ghcr/自建 registry；官方灯标优先；base 挑选：实验 alpine、兼容 slim、惯性 ubuntu；国内可配 registry-mirrors |
| save/load | docker save 连全部父层打包成 tar，load 整只入港；先 sha256sum 后导入；离线场景瘦身价值加倍 |
| inspect/history | inspect 看出厂档案（Cmd/ExposedPorts/层数）；history 看每层当年指令；commit 层的「bash」供词是黑箱铁证 |
| 瘦身意识 | 小 base = 拉得快、磁盘省、攻击面小；三板斧：换 base、装清同层、多阶段——主菜第 4 章 |

下一章把「配方」正式写进文件：Dockerfile——每一层怎么造、指令怎么写、多阶段构建怎么把 188 MB 减到 20 MB。

---

## 动手练习

**练习 1（分层账本实证）**：亲手走完 3.3 的 commit 实验，然后依次回答：`docker system df -v` 里 my-ubuntu 的 SHARED SIZE 和 UNIQUE SIZE 各是多少、说明什么？执行 `docker rmi ubuntu:24.04`，观察输出为什么只有 Untagged 没有 Deleted（提示：noble 标签和 my-ubuntu 的底层还指着这些层）；再 `docker rmi ubuntu:noble`，层的真正删除发生在哪一步之前必须满足什么条件？把「删镜像 ≠ 删层」写成三句话记录下来。

**练习 2（latest 陷阱与团队规范）**：记录 `docker images --digests` 中 hello-world 的 digest；然后模拟一次漂移——把 3.4.2 的四档写法各写进一个假设的部署场景，说明每档「三个月后重建时可能拿到什么」。最后为你的团队起草三条镜像引用规范（每条不超过两行），要求覆盖：实验环境、生产清单、离线交付三种场景。

**练习 3（镜像侦探档案）**：对 nginx:1.27 完成「三查一验」：查 docker history 找出 EXPOSE 80 和 CMD 的层；查 docker inspect 核对 Cmd 与 ExposedPorts；查官方镜像页的标签清单挑一个比 1.27 更锁得紧的标签写法。再对 my-ubuntu:v1 执行 docker history，把 commit 层的「供词」与 ubuntu 底层供词并排抄下来，用 3.3.3 和 3.6.2 的语言写一段话：如果三个月后审计问「my-ubuntu 是怎么来的」，commit 和 Dockerfile（第 4 章）两种答案分别能交出什么。
