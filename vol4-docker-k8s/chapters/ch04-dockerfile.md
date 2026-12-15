---
title: "第 4 章 Dockerfile：把部署流程写进代码"
sidebarTitle: "第 4 章 Dockerfile"
---

# 第 4 章 Dockerfile：把部署流程写进代码

> 第 3 章末尾留了个悬念：commit 拍出来的镜像说不清来路，生产的镜像必须出自一份「配方」。本章兑现它——把卷 1 第 17 章那套「装 nginx、拷站点、起服务」的手工动作逐行写进一个文本文件，docker build 一敲，镜像按谱出锅。这一章的主角 **Dockerfile（Docker 配方文件，一段声明「镜像怎么一层层造出来」的文本）**，就是**构建镜像的菜谱**：锅底怎么选、料怎么备、火候多大、上菜口开在哪、默认上什么菜，全写在这份菜谱里。

> **本章目标**
> - 能说清 Dockerfile 在三代部署术（手工、脚本、声明式）里的位置，并用菜谱类比讲出 FROM、COPY、RUN、EXPOSE、CMD 各对应厨房里的哪道工序。
> - 能从零写出第一个 Dockerfile（nginx:1.26-alpine + COPY 站点），逐行读懂 docker build 的输出，并用 curl 验证站点真的开张了。
> - 会按「少变的写前面、常变的写后面」排布指令，能解释缓存为什么命中、为什么失效，会写 .dockerignore 管住构建上下文。
> - 能区分 CMD 与 ENTRYPOINT、shell 形式与 exec 形式，说清信号传递与 PID 1 的坑。
> - 会用多阶段构建把编译工具链留在后厨、只把产物端上桌，并算出瘦身前后的两笔账。

<br />

## 4.1 菜谱：把部署流程写成代码

**这一节解决什么问题：部署一台站点你已经会三种做法——手敲命令、写脚本、写声明式清单。Dockerfile 是第几种？它凭什么值得再学一遍？**

### 4.1.1 三代部署术：手艺 → 脚本 → 菜谱

回顾你已经走过的路，部署流程的「代码化程度」一路在升级：

- **第一代·手艺**：卷 1 第 17 章，你在 book 上一条条敲——apt 装 nginx、写站点文件、systemctl 起服务、ufw 开端口。手艺过硬，但流程只存在你的记忆和 shell history 里，换台机器得凭回忆重演一遍（卷 2 第 13 章管这叫「手敲变更」的审计黑洞）。
- **第二代·脚本**：卷 1 第 14 章，你学会把手工步骤**写下来**——heartbeat.sh 把「每 30 秒报一次平安」固化成代码。步骤成了文件，可重放了；但脚本回答的是「怎么一步步做」，机器现状和脚本对不上时，它不会自己修正。
- **第三代·声明式**：卷 2 第 13 章的 Ansible 换了思路——你只声明「这台机器上 nginx 应当处于已安装、已启动状态」，**从现状到目标的步骤由工具自己算**。

Dockerfile 站在哪一代？站在第二代和第三代的交汇处：它像脚本一样**一行行写着工序**（顺序有意义，这是菜谱的本性），又像 Ansible 一样指向一个**确定的最终产物**——不是「把某台机器配置成某样」，而是「造出一只一模一样的镜像」。卷 0 第 2 章说过自动化的终点是「无人值守」，容器时代的第一块基石就是：**先把部署流程写成菜谱，才谈得上让谁去按谱炒菜**。第 3 章 3.3.3 节批判 commit 的四宗罪（不可追溯、不可重建、不可评审、不可持续），Dockerfile 逐条对症：进了 git 可评审、换了机器可重建、每一行工序可追溯、改一行重 build 即可持续。

### 4.1.2 菜谱对照表：每条指令是一道工序

用厨房把 Dockerfile 的骨架先立起来——本章的类比贯穿线就此定调：

| Dockerfile 指令 | 厨房里的工序 | 一句话职责 |
| --- | --- | --- |
| `FROM` | 选锅底 | 这道菜用哪口锅——镜像的地基用哪只 base |
| `COPY` | 备料 | 把食材从仓库搬进后厨——把文件拷进镜像 |
| `RUN` | 烹饪 | 开火做菜——构建时执行命令（装包、编译） |
| `EXPOSE` | 出餐口挂牌 | 挂个「本店走 80 号口」的牌子——声明容器打算监听的端口 |
| `CMD` | 默认上菜动作 | 没人点单时的默认菜——容器启动时默认执行的命令 |

对照第 3 章的主类比收拢成一张流程图：

```mermaid
flowchart LR
    A["Dockerfile<br/>一份菜谱"] -->|"docker build<br/>后厨按谱施工"| B["镜像<br/>定型的千层蛋糕"]
    B -->|"docker run<br/>开箱上工"| C["容器<br/>跑起来的集装箱"]
    C -->|"curl 验货"| D["站点开张<br/>部署流程成了代码"]
```

读图：本章的一切都发生在这条流水线上——4.2 节走完全程，4.3 节把每道工序放大细讲，4.4 节研究后厨的**半成品柜（缓存，Build Cache——同一道工序做过的部分下次不再重做）**，4.5 节把后厨和出餐口拆成两个车间。

### 4.1.3 菜谱放哪、怎么递给后厨

Dockerfile 是个纯文本文件，惯例就叫 `Dockerfile`（无扩展名），放在项目根目录。构建时告诉后厨两件事：菜谱在哪、食材间在哪：

```bash
docker build -t my-site:1.0 /path/to/my-site
```

命令三段式读法：

- `docker build`：让后厨按谱施工；
- `-t my-site:1.0`：给成品贴标签（tag）——仓库名加标签，规矩与第 3 章 3.4 节锁版本完全一致，**别让今天的产物裸奔叫 latest**；
- `/path/to/my-site`：**构建上下文（Build Context，build 时递给守护进程的整个目录快照）**——注意递过去的不是 Dockerfile 一个文件，而是**整个食材间**：这个目录下的所有文件、所有子目录都会被打包递进后厨，Dockerfile 里 `COPY` 什么才能取到什么。为什么这个定义重要，4.4.3 节的 .dockerignore 会让你后背发凉。

末尾的 `.`（当前目录）是最常见的写法：`docker build -t my-site:1.0 .`——食材间就是当前目录，Dockerfile 默认从里面找。

也因此有一条反直觉的纪律：**别在过大的目录里敲 `.`**。在 home 目录、甚至 / 的根上随手 build，整个家底都要打包递给守护进程——递的是隐私、报的是磁盘、耗的是时间。菜谱项目永远住自己的小目录里（如 4.2 的 /data/lab/my-site），build 前用 `ls` 扫一眼食材间，跟卷 1 第 6 章改权限前先 ls 一样，是「动手前看清现场」的老纪律。

> **SRE 贴士**：Dockerfile 文件名就用默认的 `Dockerfile`，别炫技改名——CI 工具、扫描器、同事的肌肉记忆都默认找它。实在要放多个菜谱（比如一个项目同时出前后端两只镜像），用 `-f` 指定：`docker build -f web.dockerfile -t web:1.0 .`，但那通常是该拆成两个目录的信号。

<br />

## 4.2 第一个 Dockerfile：把卷 1 第 17 章的站点装进集装箱

**这一节解决什么问题：原理说了一堆，能不能十分钟内写一份菜谱、出锅一只镜像、开箱验货？——就走一遍全程，每行输出都不放过。**

### 4.2.1 备料：一张 index.html

建个项目目录，放一份站点首页——内容呼应卷 1 第 17 章在 book 上部署的演示站：

```bash
mkdir -p /data/lab/my-site && cd /data/lab/my-site
cat > index.html << 'EOF'
<!DOCTYPE html>
<html lang="zh">
<head><meta charset="utf-8"><title>book-web 容器版</title></head>
<body>
  <h1>hello from Dockerfile</h1>
  <p>这只站点出自一份菜谱：nginx:1.26-alpine + COPY index.html</p>
</body>
</html>
EOF
ls -la
```

```text
-rw-r--r-- 1 root root  235 Dec 15 10:20 index.html
```

<!-- TODO-VERIFY: mkdir /data/lab/my-site 并写入 index.html -->

目录选在 `/data` 大盘下也有讲究：book 的根分区只剩约 1 GiB（第 2 章 2.1.3 的老账），而 /data 还剩 13 G——实验项目、镜像产物堆在 /data，根分区才不至于在 build 到一半时见底。build 过程本身也要临时吃磁盘（中间层、缓存），紧磁盘机器上 build 失败的第一嫌疑人就是「盘满了」。

目录里现在只有两样东西：`index.html`（食材）和马上要写的 Dockerfile（菜谱）。**放别的多余文件是大忌**，原因见 4.4.3。

### 4.2.2 写菜谱：三行定型的最小配方

同目录下新建 Dockerfile：

```dockerfile
FROM nginx:1.26-alpine
LABEL maintainer="sre-lab" description="book-web 容器版演示站"
COPY index.html /usr/share/nginx/html/index.html
```

逐行读菜谱：

- `FROM nginx:1.26-alpine`——锅底选 nginx 官方镜像的 1.26 系列精简版（alpine 变体，落盘约 50 MB）。为什么选它：其一，卷 1 第 17 章部署的宿主机 nginx 是 1.26 系列（book 实机 nginx 1.26.3），容器里用同系版本，行为对得上；其二，base 怎么挑（alpine/slim/ubuntu 的取舍）第 3 章 3.5.3 节已经立过口诀——**实验图快用 alpine**，这里正是实验；其三，1.26 是固定标签不是 latest，第 3 章 3.4 节的锁版本纪律在菜谱第一行就得守。这只官方镜像出厂就自带 `EXPOSE 80` 和 `CMD ["nginx", "-g", "daemon off;"]`（第 3 章 3.6.1 节 inspect 见过），所以我们连端口和启动命令都不用写——站在官方菜谱的肩膀上。
- `LABEL`——给镜像挂张「档案封面」（4.6.1 节细说），可不写，但写了不亏。
- `COPY index.html /usr/share/nginx/html/index.html`——备料：把食材间的 index.html 拷进镜像里 nginx 的默认站点目录（这个路径是 nginx 官方镜像约定的网页根目录，卷 1 第 17 章你在宿主机上改的是 `/var/www/html`，镜像里换了家，住址不同道理相同）。

就这么三行有效指令——第一只镜像不需要更多。

顺手把「把站点装进容器」的三条路摆在一起，本章走的是第一条，另两条在后续章节各归其位：

| 路线 | 做法 | 适合 | 不适合 |
| --- | --- | --- | --- |
| COPY 烤进镜像（本章） | 站点文件在 build 时定稿进层 | 生产发布：版本固定、随处可跑 | 频繁改页面（改一行要重 build） |
| bind mount 挂载 | 运行时把宿主目录挂进容器 | 本地开发：改完刷新即生效 | 生产长期挂（容器与宿主纠缠，第 5 章 5.2 节细说） |
| 多阶段从 builder 拷 | 前端 build 产物从 builder 阶段取 | 前端工程（npm build 出 dist/） | 纯静态两三页（杀鸡用牛刀） |

判据就一条：**文件什么时候定稿**——定稿了就烤进镜像，还在改就挂载或用多阶段接力。

### 4.2.3 docker build 输出逐行读

开火：

```bash
cd /data/lab/my-site
docker build -t my-site:1.0 .
```

示例输出（你的环境会略有不同）：

```text
Sending build context to Docker daemon  3.072kB
Step 1/3 : FROM nginx:1.26-alpine
 ---> 8f2d5a1c3b4e
Step 2/3 : LABEL maintainer="sre-lab" description="book-web 容器版演示站"
 ---> Running in 9a3c1e7d5f2b
Removing intermediate container 9a3c1e7d5f2b
 ---> a1b2c3d4e5f6
Step 3/3 : COPY index.html /usr/share/nginx/html/index.html
 ---> 9c3f5a1e8d2b
Successfully built 9c3f5a1e8d2b
Successfully tagged my-site:1.0
```

<!-- TODO-VERIFY: docker build -t my-site:1.0 . 全程输出 -->

逐行读，每一段都有讲究：

- **Sending build context to Docker daemon 3.072kB**——食材间递进后厨了。目录里只有 index.html 和 Dockerfile，所以只有 3 kB；这个数字以后会是你食材间的「体重秤」（4.4.3 节）。
- **Step 1/3 : FROM ...**——菜谱第 1 行开工。**每个 Step 就是往千层蛋糕上叠一层**（第 3 章的分层原理在 build 现场兑现）。FROM 本层是「借来」nginx:1.26-alpine 的全部层作地基，`--->` 后面的短 ID 是叠完这一步时的半成品指纹。
- **Step 2/3 : LABEL ... → Running in → Removing intermediate container**——LABEL 这步，Docker 临时起了一只**中间容器**执行它，落盘成层之后立刻把中间容器拆掉（施工完拆脚手架）。你看，第 3 章说「容器顶部加可写层」，build 的本质就是：**每条指令 = 起一只临时容器执行它 → 把可写层冻结成新的一层 → 拆容器**，一层层叠到菜谱末尾。
- **Successfully built / Successfully tagged**——出锅回执：镜像 ID 与你贴的标签。

**再 build 一遍**，看后厨的半成品柜怎么干活：

```text
Sending build context to Docker daemon  3.072kB
Step 1/3 : FROM nginx:1.26-alpine
 ---> 8f2d5a1c3b4e
Step 2/3 : LABEL maintainer="sre-lab" description="book-web 容器版演示站"
 ---> Using cache
 ---> a1b2c3d4e5f6
Step 3/3 : COPY index.html /usr/share/nginx/html/index.html
 ---> Using cache
 ---> 9c3f5a1e8d2b
Successfully built 9c3f5a1e8d2b
```

<!-- TODO-VERIFY: 同一目录第二次 docker build 观察 Using cache -->

两处 `Using cache`：菜谱没改、食材没变，每道工序的产出指纹都和上次一致，后厨直接从半成品柜里端出来，一秒收工。新一点的引擎（BuildKit，较新 Docker 的默认构建器）把同一场戏演得更直白，输出里会出现 `=> CACHED [2/3] LABEL ...` 这样的行，收尾多一行 `writing image sha256:...` 与 `naming to docker.io/library/my-site:1.0`——行文不同，故事一样：**指令没变，层就复用**。这套机制为什么成立，根源在第 3 章 3.1.3：每层按内容指纹寻址，内容一样指纹一样，自然不必重做。

> **SRE 贴士**：`docker history my-site:1.0`（第 3 章 3.6.2 的侦探命令）现在能看到你这三步的完整供词——每层是哪条指令长出来的、各占多大。commit 镜像交不出这份供词，菜谱镜像行行有据：这就是 3.3.3 说的「配方与快照的差别」，现在它躺在你自己造的镜像里。

### 4.2.4 开箱验货：-p 发布端口与 curl

镜像出锅，开箱：

```bash
docker run -d --name myweb -p 8080:80 my-site:1.0
curl http://localhost:8080/
```

示例输出（你的环境会略有不同）：

```text
5f1e2d3c4b5a6f7e8d9c0b1a2z3y4x5w6v7u8t9s0r1q2p3o4n5m6l7k8j9i0h1
<!DOCTYPE html>
<html lang="zh">
<head><meta charset="utf-8"><title>book-web 容器版</title></head>
<body>
  <h1>hello from Dockerfile</h1>
  <p>这只站点出自一份菜谱：nginx:1.26-alpine + COPY index.html</p>
</body>
</html>
```

<!-- TODO-VERIFY: docker run -d --name myweb -p 8080:80 my-site:1.0 后 curl http://localhost:8080/ -->

长串是容器 ID 回执，后面是 curl 取回的页面——**你菜谱里的那只 index.html，正从集装箱里端出来**。`-p 8080:80` 把宿主机的 8080 端口接到容器的 80 出餐口（冒号两半怎么读、宿主端口怎么挑，第 5 章网络专段逐半拆）；book 平台从外网访问要按卷 1 第 17 章的办法发布高位端口，本机 curl 用 localhost 就够验货。验完收箱：`docker stop myweb && docker rm myweb`，镜像留着——它是本章后面所有实验的地基。

### 4.2.5 回望全程：更新站点的标准动作

走完全程回头看，你的「部署」已经换了人间。卷 1 第 17 章更新一次站点是：ssh 上机器 → 改文件 → 也许还得 reload nginx——**改的是那台机器本身**，改完就散了，下次换机器再演一遍。现在的更新是一条流水线：改 index.html（只动食材）→ `docker build -t my-site:1.1 .`（菜谱不变，只换料）→ stop 并 rm 旧容器 → 用 1.1 起新容器 → curl 验货。全程菜谱（Dockerfile）**一字不改**，变的只是食材和标签——1.0 换 1.1。这套动作有三个后效：其一，**可回退**——1.0 的镜像还在本地，哪天 1.1 有问题，`docker run my-site:1.0` 一条命令回到昨天；其二，**可复制**——把目录拷到任何一台装了 Docker 的机器，同样三条命令，得到一只一模一样的站点（卷 2 第 15 章「30 分钟重建一台机器」的容器版答案：从 30 分钟到 3 分钟）；其三，**可审计**——git 里躺着每版菜谱与食材，谁改了哪行、哪天改的，diff 一拉就有。部署从「手艺」变成「代码」，这就是本章标题的全部含义。

<br />

## 4.3 指令逐个讲：菜谱逐道工序

**这一节解决什么问题：FROM、RUN、COPY、WORKDIR、ENV、EXPOSE、CMD、ENTRYPOINT……每条指令的最小正确用法是什么？哪些坑会让镜像变大、变慢、变脆？**

下面每条指令配一个最小示例。约定：示例都在 4.2 的 my-site 目录骨架上演示，不再重复 build 命令。

### 4.3.1 FROM：选锅底

```dockerfile
FROM debian:bookworm-slim
```

FROM 指定**base 镜像（作为你镜像地基的起点镜像）**，菜谱第一行、必有且唯一（多阶段菜谱可以有多个 FROM，4.5 节见）。选锅底三原则全部承接第 3 章 3.5.3：**能小则小**（book 的根分区只剩约 1 GiB，锅底每胖 70 MB，你的盘就瘦 70 MB）、**锁死标签**（不写 latest）、**认准官方**（Official 灯标，来路可查）。还有一口特殊的锅：`FROM scratch`——空白锅底，什么都不带，只放你编译好的静态程序进去（4.5 节的瘦身极限思路）。选锅底前三问，每次 FROM 之前过一遍：**这只 base 比上一只小多少？它是官方或团队认证的来路吗？它的标签三个月后还会指向同一只锅吗？**三问都能答，FROM 才落笔。

### 4.3.2 RUN：烹饪，以及「合行减层」

```dockerfile
# 反例：三条 RUN，三层，中间层垃圾全部留底
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# 正例：合行 + 同层清理，一层走完
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

RUN 在**构建时**执行命令，每条 RUN 独立成层。反例的坑在第 3 章 3.6.3 埋过伏笔：**删了也白删**——第三条 RUN 确实删掉了包索引，但它删的是「自己这一层里」的可见性，前两层装进去的索引原封不动躺在下面层里，镜像一斤没瘦。正例用 `&&` 把三步焊进一层：装完当场打扫，垃圾出不了这一层。两条纪律记牢：**安装与清理写进同一条 RUN**；长命令用行尾 `\` 续行、`&&` 连接，菜谱既瘦又可读。

眼见为实——用 `docker history`（第 3 章 3.6.2 的侦探命令）给两版配方验尸，先看反例：

```text
IMAGE          CREATED         CREATED BY                                      SIZE
c1d2e3f4a5b6   1 minute ago    RUN |2 rm -rf /var/lib/apt/lists/*              0B
e4f5a6b7c8d9   1 minute ago    RUN /bin/sh -c apt-get install -y curl          8.1MB
b7a8c9d0e1f2   1 minute ago    /bin/sh -c #(nop)  CMD ["/bin/bash"]            0B
...（base 层略）...
```

<!-- TODO-VERIFY: docker history 查看三条 RUN 拆开的镜像 -->

第三行 `rm -rf` 的 SIZE 是 **0B**——它这层几乎什么都没装，因为删掉的索引躺在**上一层**里，这一层只是「记录了删除这件事」。再看合行版：一层 9.4 MB 走完全部工序（`docker history` 只有一行 RUN 供词），比反例三层合计少的那几 MB，就是被「删了也白删」白白吃掉的包索引。SIZE 列前几名永远值得多看两眼：**镜像的肥肉，都挂在那些「装的时候没打扫」的层上**。

### 4.3.3 COPY 与 ADD：备料的两双手

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
COPY conf/ /etc/nginx/conf.d/
```

COPY 把食材间（构建上下文）的文件拷进镜像，支持目录与通配。它还有个全副武装的兄弟 **ADD**——多三个技能：源是本地 tar 包时自动解压、源可以是 URL 直接下载、目录递归拷贝。但**规矩是 COPY 优先**：ADD 的自动解压是惊喜也是惊吓（你以为拷了个包，它悄悄拆了），URL 下载不走校验、不能缓存复用、还把网络请求烤进了构建过程。官方镜像维护者的社区共识也是「能用 COPY 就别用 ADD」——ADD 只留一个正当用途：把本地 tar 解包进镜像。菜谱的世界里，**工具越朴素，行为越可预期**。

COPY 还有两个值得点名的细节。一是**目录拷贝**：`COPY conf/ /etc/nginx/conf.d/` 把目录整个拷过去（目录本身不拷，拷的是里面的内容）；二是**属主**：COPY 默认让文件归 root 所有，需要指定时用 `--chown`：

```dockerfile
COPY --chown=101:101 assets/ /usr/share/nginx/html/assets/
```

为什么挑 101？第 2 章 2.5.1 宿主机 ps 里见过：nginx 官方镜像的 worker 进程跑在 uid 101 的 nginx 用户名下（卷 1 第 6 章的用户与权限原理，在镜像里照样生效）——静态资源归 101 所有，读起来才名正言顺。镜像里的用户名不必与宿主机一致，**UID 才是硬通货**，这个道理第 5 章讲 bind mount 时还会回来找你。

### 4.3.4 WORKDIR：别用 cd

```dockerfile
WORKDIR /app
COPY app.py .
CMD ["python3", "app.py"]
```

WORKDIR 为其后的指令设置**工作目录**，目录不存在会自动创建。为什么不用 `RUN cd /app`？因为 cd 只活在**那一条 RUN 自己的层里**，下一条指令一睁眼又回到了默认目录——「cd 了但等于没 cd」是 Dockerfile 新手的经典迷惑。所有需要固定位置的指令（COPY 的目的地、RUN 的执行处、CMD 的相对路径）都靠 WORKDIR 钉住，菜谱读起来也像菜单一样清爽：先看在哪个房间，再看做什么菜。

一个边角坑顺手填掉：WORKDIR 的参数是**相对路径**时，相对的是**上一条 WORKDIR**，不是根目录：

```dockerfile
WORKDIR /app
WORKDIR src          # 现在是 /app/src，不是 /src
WORKDIR /logs        # 绝对路径，回到根下 /logs
```

老菜谱里见过这种「接力式 WORKDIR」时别懵，逐条累加就是了。自己写菜谱则建议永远写绝对路径——少一层心算，少一分歧义。

### 4.3.5 ENV 与 ARG：写进菜谱的常量

```dockerfile
ARG NGINX_MINOR=26
FROM nginx:1.${NGINX_MINOR}-alpine
ENV APP_ENV=production APP_PORT=8080
```

两个都是「定义变量」，交付时机不同：**ARG** 只活在**构建期**——docker build 时用 `--build-arg NGINX_MINOR=27` 覆盖，出锅后 evaporate（不进镜像配置）；**ENV** 写进镜像的运行时环境——容器起来后 `docker exec 容器 env` 能看到，镜像的 Config.Env 里也躺着（第 3 章 3.6.1 inspect 见过 nginx 镜像的 NGINX_VERSION 就是这么来的）。经典配合：ARG 接版本号（改一个参数重新 build 即换版本，且不影响缓存）、ENV 给运行时定行为。但 ENV 有一红线：**别拿它运口令**——ENV 是写进镜像档案的，4.6.2 节专门算这笔账。

两张对照表收拢：

| 比较项 | ARG | ENV |
| --- | --- | --- |
| 有效期 | 只在构建期（含 FROM 行） | 构建期 + 运行期 |
| docker run 时能改吗 | 不能（已出锅） | 能被 `-e` 覆盖 |
| 会进镜像档案吗 | 不进 Config.Env | 进 Config.Env（inspect 可见） |
| 典型用途 | 版本号、构建开关 | 行为开关（APP_ENV、TZ） |

ARG 配合 build 时的 `--build-arg NGINX_MINOR=26` 使用——同一份菜谱，换一个参数就是另一个版本，菜谱本身不必复制出 1.0 版、1.1 版各留一份。

### 4.3.6 EXPOSE：出餐口挂牌，真放行靠 -p

```dockerfile
EXPOSE 80/tcp
```

EXPOSE 只做一件事：**声明**「这只镜像出厂时打算监听 80 端口」。它是文档不是门禁——写了 EXPOSE 也不会有端口真的对宿主机开放，第 2 章 2.5.1 的 `docker ps` 里 `80/tcp` 那一列就是它的倒影：**挂牌（EXPOSE）与开门营业（-p 发布端口）是两回事**。真正把容器端口接到宿主机的是 docker run 时的 `-p`（4.2.4 已用过，第 5 章逐半拆）。那 EXPOSE 的价值在哪？给读菜谱的人看（这服务走哪个口）、给工具链看（`-P` 随机映射只会映射 EXPOSE 过的口，第 5 章一句带过）、给编排系统看（K8s 时代它仍是服务发现的参考之一）。用第 3 章 3.6.1 的 inspect 手法能验出「挂牌」与「开门」的差别：`docker inspect --format '{{.Config.ExposedPorts}}' my-site:1.0` 给出镜像出厂的挂牌 `map[80/tcp:{}]`，而 `docker port 容器名` 列出**实际开张**的映射（`80/tcp -> 0.0.0.0:8080`）——接线是 docker run 的 `-p` 给接的，与 EXPOSE 无关。两命令对照，声明与放行的界线一目了然。

### 4.3.7 CMD 与 ENTRYPOINT：默认上菜动作与固定主菜

两条指令都定义「容器起来跑什么」，差别在**谁有最终决定权**：

| 比较项 | CMD | ENTRYPOINT |
| --- | --- | --- |
| 厨房角色 | 默认上菜动作——没人点单就上这道 | 固定主菜——这店只做这道菜 |
| `docker run 镜像 参数` 追加参数时 | 被**整个替换**（参数成了新命令） | 参数**追加**到主菜后面（如传 flags） |
| 单独使用 | 常见（如本卷的 `CMD ["nginx", "-g", "daemon off;"]`） | 少见 |
| 经典组合 | `ENTRYPOINT` 定程序 + `CMD` 给默认参数 | 同左 |
| 典型例子 | ubuntu 镜像的 `CMD ["/bin/bash"]` | 数据库镜像的 ENTRYPOINT 定死 mysqld |

组合示例——给同一个镜像「换个默认菜」vs「锁死主菜」：

```dockerfile
ENTRYPOINT ["ping", "-c", "3"]
CMD ["docker.io"]
```

`docker run 这只镜像` 默认 ping docker.io；`docker run 这只镜像 1.1.1.1` 变成 ping 1.1.1.1——ENTRYPOINT 焊死「ping -c 3」这个动作，CMD 提供可被替换的默认对象。想强行换主菜才有 `docker run --entrypoint`。

更关键的共同考点是**书写形式**。两条指令各有两种写法：

| 形式 | 写法 | 实际执行 |
| --- | --- | --- |
| exec 形式（exec form，JSON 数组写法） | `CMD ["nginx", "-g", "daemon off;"]` | nginx 直接作为容器的 1 号进程 |
| shell 形式（shell form，普通字符串写法） | `CMD nginx -g "daemon off;"` | 先起 `/bin/sh -c "nginx ..."`，sh 当 1 号进程，nginx 是它孩子 |

差在哪？第 1 章讲过容器主进程就是 PID 1、PID 1 必须接得住信号；第 2 章 2.4.4 又见过 `docker stop` 先发 SIGTERM、10 秒宽限后 SIGKILL 的温柔两段式。串起来就是坑所在：**shell 形式下收到 SIGTERM 的是 sh，而 sh 不转发信号给孩子**——nginx 根本不知道有人请它体面收尾，宽限期一到被 SIGKILL 强杀（Exited (137) 的来历，2.4.3 的退出码谜题在此收尾），正在写的连接说断就断。**exec 形式让程序自己当 1 号进程，信号直达**。所以菜谱纪律：**CMD/ENTRYPOINT 一律 exec 形式**。确实需要 shell 特性（变量展开等）时，用第 2 章装 Docker 时见过的 tini 这类 init 做专职 1 号进程帮孩子收尸转发——知道有这么个解法即可。

还有个 exec 形式的小陷阱提前排掉：**exec 形式的数组里不做事先变量展开**——`CMD ["echo", "$GREETING"]` 会把字面量 `$GREETING` 原样打出来，因为进程直接执行、没经过 shell。真要展开，要么在菜谱里用 shell 形式（承担上面说的信号代价），要么套一层 `["/bin/sh", "-c", "echo $GREETING"]` 并想清楚 1 号进程的归属。变量与菜谱的纠缠，多数时候用 ENV 提前定死更省心。

> **警告**：shell 形式的信号陷阱不报错、不告警，平时一切正常——只在容器该体面收尾的时刻（滚动更新、stop、发版）露出獠牙：进程被硬切、请求被腰斩、日志里留不下任何告别词。排查这类「为什么我的容器总是 Exited (137)」的问题，第一步就是打开 Dockerfile 看一眼 CMD 是不是被写成了 shell 形式。回扣第 1 章那句话：**在容器里，谁当 1 号进程，谁就接管了进程的生老病死**。

<br />

## 4.4 层缓存：少变的写前面，常变的写后面

**这一节解决什么问题：为什么改一行代码，build 有时十秒完事、有时从头再炒一遍？指令的先后顺序凭什么决定构建速度？**

### 4.4.1 缓存怎么失效：改一行，全下游重建

4.2.3 见过 `Using cache` 的爽感，现在补上它的规则书。build 时引擎逐层比对：这一步的**指令文本**和**涉及的上下文内容**都和上次一致吗？一致就从半成品柜（构建缓存）直接取层；一旦某层比对不上，**它和它之后的所有层全部作废重做**——半成品柜按「菜谱页码」取货，前面翻页了，后面每一页都是新书。改动往往由 COPY 触发（COPY 比对的是文件内容指纹），于是排序成了性能：把**少变的东西写前面、常变的东西写后面**，让缓存的生命周期尽量长。

```mermaid
flowchart TD
    A["FROM 基础镜像<br/>最稳定"] --> B["COPY 依赖清单<br/>requirements.txt"]
    B --> C["RUN 安装依赖<br/>变化最慢"]
    C --> D["COPY 源码与页面<br/>天天在改"]
    D --> E["RUN 构建/打包<br/>跟着源码走"]
    E -.->|"只改了源码一行"| F["A、B、C 命中缓存<br/>只有 D、E 重做"]
```

读图：依赖清单（requirements.txt 这类**依赖清单文件，声明项目需要哪些库**）难得改一次，源码天天变——把清单的安装放在源码之前，改代码就不再触发「重装一遍依赖」这种最贵的重做。

### 4.4.2 错误排序对照：COPY . . 放在最前

用反例与正例并排，感受同一条菜谱的两种命运：

```dockerfile
# 反例：先 COPY . . 再装依赖
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python3", "app.py"]
```

```dockerfile
# 正例：先装依赖，再 COPY . .
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python3", "app.py"]
```

只改一行 app.py（requirements.txt 原封不动）重新 build，两张对账单：

| 层 | 反例（COPY . . 在前） | 正例（依赖安装在前） |
| --- | --- | --- |
| FROM / WORKDIR | 缓存命中 | 缓存命中 |
| COPY 依赖清单 | ——（没有这层） | 缓存命中 |
| RUN pip install | **缓存失效，重装全部依赖** | 缓存命中 |
| COPY . . | 缓存失效 | 缓存失效（该，它装的就是源码） |
| 本次 build 感受 | 慢：下载、解析、安装全重来 | 快：只重做最后一层 |

反例的病根：`COPY . .` 一锅端把**整个食材间**拷进镜像——源码一变这层必失效，而它站在所有贵重工序的前面，一夫当关，万层重修。正例把最贵的 RUN 藏在最少变的 COPY 后面，一分钟的安装省成了零秒。

把排序原则刻成肌肉记忆的办法是**先搭骨架再填肉**：新建菜谱先写好「FROM → COPY 依赖清单 → RUN 装依赖 → COPY 源码 → RUN 构建 → CMD」的骨架，再往里填具体命令——顺序天然就对，不必事后返工。评审别人的菜谱也先看这一眼：`COPY . .` 出现在贵重工序前面，是结构问题，改哪行命令都治不了。

### 4.4.3 .dockerignore：食材间先筛一遍

排序之外，还有一道前置工序：**`.dockerignore`（构建忽略清单，build 前先把不该进后厨的东西从食材间筛掉的名单文件）**。放在构建上下文根目录，语法与 .gitignore 同款，一行一条：

```text
.git
.gitignore
node_modules/
__pycache__/
*.log
.env
*.pem
id_rsa*
tmp/
Dockerfile
.dockerignore
```

它同时治三个病：其一，**上下文瘦身**——4.1.3 说过 build 时整个目录都递给守护进程，一个带着 .git（几百 MB 起步）和 node_modules（几百个文件）的目录，build 卡在 `Sending build context to Docker daemon 120MB` 半天不动，筛完往往只剩几 MB，book 的小磁盘更是感谢你；其二，**镜像干净**——将来任何 `COPY . .` 都不会把垃圾和秘密烤进层里；其三，**缓存更稳**——上下文里与构建无关的文件变了，不会再「连累」比对内容指纹的 COPY 层失效。

> **SRE 贴士**：`Sending build context to Docker daemon` 后面那个数，就是你食材间的体重秤——新建项目第一次 build 时看一眼它，超过几 MB 就该反问「我到底要递给后厨什么」。这个习惯和卷 1 第 11 章「装软件前先 df」是同一门课：**任何大动作前，先称一称要搬的东西**。

> **警告**：`.env`、`*.pem`、`id_rsa` 这类**口令与私钥文件，绝不能躺在构建上下文里**。哪怕 Dockerfile 一行都没 COPY 它们，它们也随上下文进了后厨；哪天有同事图省事写一句 `COPY . .`，口令就直接烤进镜像层，随后跟着 push 进仓库发给了所有能拉这只镜像的人——这正是卷 3 第 5 章口令治理的容器版事故现场。新项目第一件事：写好 .dockerignore，把秘密挡在食材间外。

### 4.4.4 缓存的两只开关：强制重做与清理

半成品柜也有失灵和满仓的时候，两只开关对应两种处置。第一只，**强制全量重做**：怀疑缓存脏了（比如远端 base 镜像已更新、缓存里的包索引过期），用 `--no-cache` 把半成品柜整个无视，从头重炒：

```bash
docker build --no-cache -t my-site:1.0 .
```

<!-- TODO-VERIFY: docker build --no-cache -t my-site:1.0 . 观察全部 Step 无 CACHED -->

输出里所有 Step 都见不到 CACHED——每个层实打实重做，适合每月一次的「重建验证」（顺便验证菜谱在干净环境里真的能从零跑通，卷 2 第 15 章重建手册的容器版演练）。

第二只，**清理缓存仓**：缓存在磁盘上是要占地方的，`docker system df`（第 3 章 3.2.4 的财务命令）最后一行 Build Cache 就是它的账：

```bash
docker system df
docker builder prune
```

示例输出（你的环境会略有不同）：

```text
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          4         2         812MB     321MB (39%)
Containers      3         2         42B       14B (33%)
Local Volumes   1         1         243MB     0B (0%)
Build Cache     23        0         1.42GB    1.42GB (100%)
```

<!-- TODO-VERIFY: docker system df 与 docker builder prune -->

读法：这台机器的 Build Cache 累到 1.42 GB 且 RECLAIMABLE 100%——`prune` 一敲，1.42 GB 当场回血。book 这类紧磁盘机器（第 2 章 2.1.3 的小账），每次大规模实验收尾后顺手看一眼这行，比事后翻磁盘满的 journal（卷 1 第 11 章的病症表）体面得多。prune 会问你要不要确认，加 `-f` 免交互——脚本里才用，手敲时留着确认这道保险。

> **SRE 贴士（生产 vs 实验室）**：CI 流水线里缓存是资产——每次构建从零重来，动辄十几分钟的依赖安装全是浪费，所以 CI 机器从不轻易 prune，而是靠 4.4.2 的排序让缓存的命中率最大化；实验机上缓存则近于是垃圾——今天装的 gcc 下个月未必还用，prune 掉毫不心疼。同一个机制，两副面孔：**生产保命中率，实验保磁盘水位**。

<br />

## 4.5 多阶段构建：厨房与出餐口分离

**这一节解决什么问题：编译要 gcc、要构建工具，运行却一样都用不上——凭什么让这些「厨房重器」跟着上菜？怎么把镜像里「造菜的设备」全部留在后厨？**

### 4.5.1 问题：编译工具链不必随餐上桌

写个最小的 C 程序练手——后厨需要一个 gcc，出餐口只需要那一个二进制文件：

```text
#include <stdio.h>
int main(void) {
    printf("hello from a tiny container\n");
    return 0;
}
```

单阶段菜谱的困境：想编译就得 `apk add gcc musl-dev`（gcc 工具链落盘近 180 MB），可这只镜像真正的业务是运行那个不到 20 KB 的 hello。带着 gcc 上线，等于把整间厨房端上了餐桌——体积、拉取时间、磁盘（book 的小账）全在陪葬，攻击面还白白多了一整套编译器（第 8 章的容器安全课会回头算这笔账）。第 3 章 3.6.3 预告的瘦身三板斧，第三斧「多阶段构建」现在出手。

### 4.5.2 两阶段菜谱实战

**多阶段构建（Multi-Stage Build，一份菜谱里写多个 FROM，后一阶段只从前面阶段挑东西带走的写法）**——同一份 Dockerfile 里先写「后厨」再写「出餐口」：

```dockerfile
# ===== 阶段一：后厨，只管把菜做出来 =====
FROM alpine:3.20 AS builder
RUN apk add --no-cache gcc musl-dev
WORKDIR /src
COPY hello.c .
RUN gcc -O2 -o /out/hello hello.c

# ===== 阶段二：出餐口，只端菜上桌 =====
FROM alpine:3.20
WORKDIR /app
COPY --from=builder /out/hello /app/hello
CMD ["/app/hello"]
```

三个新面孔：第二个 `FROM` 开启新阶段，前面的层与它**一刀两断**；`AS builder` 给阶段起名，方便后面指名道姓；`COPY --from=builder /out/hello /app/hello` 是灵魂——**从 builder 阶段只拷走 /out/hello 这一个文件**，其他一概不带。build 与验货：

```bash
docker build -t hello-mini:1.0 .
docker run --rm hello-mini:1.0
```

示例输出（你的环境会略有不同）：

```text
...（阶段一 apk 拉取 gcc 的进度略）...
...（阶段二只有一层 COPY，秒过）...
Successfully built 7f3a9b2c1d4e
Successfully tagged hello-mini:1.0
hello from a tiny container
```

<!-- TODO-VERIFY: 多阶段 docker build -t hello-mini:1.0 . 与 docker run --rm hello-mini:1.0 -->

读法：build 过程里 gcc 照样装、代码照样编——后厨的活一件没省；但阶段二的 FROM 重新从干净 alpine 起锅，gcc 那一百多 MB **留在了阶段一的账上**，出餐口只端走一个二进制。

缓存在这个结构里同样分层工作：改一行 hello.c 重新 build，阶段一里 `apk add gcc` 那层依然命中（指令与上下文都没变），只有 COPY hello.c 及其后的 gcc 编译重做；阶段二的 COPY --from 取到新产物，跟着重做一层。**贵的工序（装工具链）永远命中，便宜的工序（编译几 KB 的代码）重做**——这正是多阶段与 4.4 排序原则的天然配合。

### 4.5.3 瘦身对账：两笔账放一起看

对照实验：把上面菜谱的阶段二删掉（在 builder 上直接收工、补一行 `CMD ["/out/hello"]`）build 出对照组 hello-fat，再并排看账：

```bash
docker images | grep hello
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY    TAG      IMAGE ID       CREATED          SIZE
hello-fat     1.0      3c9d1e5a7b2f   10 minutes ago   186MB
hello-mini    1.0      7f3a9b2c1d4e   10 minutes ago   12.5MB
alpine        3.20     b89d4c5e1a72   4 weeks ago      7.8MB
```

<!-- TODO-VERIFY: docker images 对比 hello-fat 与 hello-mini 的 SIZE -->

| 口径 | hello-fat（单阶段） | hello-mini（多阶段） | 差额去向 |
| --- | --- | --- | --- |
| 镜像体积 | 186 MB | 12.5 MB | gcc 工具链留在后厨 |
| 内容 | alpine + gcc + 源码 + 产物 | alpine + 产物 | 源码也不带走 |
| 每次拉取 | 186 MB | 12.5 MB | 生产环境每次发布都在省 |

```mermaid
flowchart LR
    A["阶段一 · 后厨<br/>alpine + gcc 工具链<br/>约 186 MB"] -->|"COPY --from=builder<br/>只拷约 20 KB 的产物"| B["阶段二 · 出餐口<br/>干净 alpine 起锅<br/>约 12.5 MB"]
    B --> C["hello-mini:1.0<br/>厨房的设备一件没带走"]
```

十五倍的差距，改的只是菜谱的写法——**瘦身效果立竿见影**，而且这套手法不挑语言：gcc 编 C、maven 打 Java、npm build 前端、pip 装依赖，全都适用同一个模板「贵重的装在 builder、干净的 run 在运行阶段」。第 9 章 K8s 世界里，镜像小一分，调度和扩容就快一分——这笔账在编排时代只会越滚越大。

> **SRE 贴士（生产 vs 实验室）**：实验室里单阶段菜谱无伤大雅，自己 build 自己跑，厨房和餐桌不分家；生产上多阶段是**默认姿势**——CI 流水线里 build 出的镜像要 push 到仓库、拉到几十台机器上跑，186 MB 和 12.5 MB 的差距乘以机器数与发布频次，就是真金白银。顺手一提：`COPY --from` 也能从现成镜像拷文件（如 `COPY --from=nginx:1.26-alpine /etc/nginx/nginx.conf /conf/`），把别人镜像当食材间用。

<br />

## 4.6 LABEL、HEALTHCHECK 与十条清单

**这一节解决什么问题：菜谱写完了，收尾前还有哪两句「加分项」？哪条红线碰不得？交稿前按什么清单自查？**

### 4.6.1 一句 LABEL，一句 HEALTHCHECK

**LABEL（标签，挂在镜像上的档案封面）**——以键值对写元数据，维护者、版本、用途，`docker inspect` 一查便知（4.2.2 已用过）。团队规模一大，LABEL 是镜像的「工牌」：谁造的、干什么用、哪一版，别让审计来考古。

**HEALTHCHECK（健康检查，写在镜像里的定时自检指令）**——一行声明「怎么判断这只服务还活着」：

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget -q --spider http://localhost/ || exit 1
```

读法：每 30 秒（--interval）摸一次自己的出餐口，3 秒（--timeout）内没回话算失败，连败 3 次（--retries）容器状态就被标成 unhealthy——`docker ps` 的 STATUS 列会从 `Up 2 minutes` 变成 `Up 2 minutes (unhealthy)`，问题自己浮出水面。nginx:alpine 自带 busybox 的 wget，这条直接能用。这行指令的思想你卷 3 第 14 章上线验收时练过：**「进程在」不等于「服务能服务」**，得真的 curl 一下才知道——HEALTHCHECK 把这条验收固化进镜像，让它每 30 秒自动发生一次。它的加强版住在 K8s 的探针体系里，本卷第二篇章再见。挂上 HEALTHCHECK 后，`docker ps` 的 STATUS 列会多出一个括号：刚起的容器短暂显示 `(health: starting)`，第一轮检查通过变 `(healthy)`，连败 retries 次变 `(unhealthy)`。注意这个状态**只是标签**：Docker 本体不会因为它自动重启容器，要「不健康就重拉」得靠 --restart 或编排系统（第 7 章容器运维展开），但监控和排障从此多了一个一眼可读的信号。

### 4.6.2 口令红线：菜谱里不许出现密钥

最后立本章最重的一条红线。反例（真实事故的开场白）：

```dockerfile
# 反例：两条指令，口令两处泄漏
ENV DB_PASSWORD='Root_2026!Demo'
COPY .env .
```

三条泄漏路径，条条通到底：

1. **docker history 留痕**——第 3 章 3.6.2 说 history 记录每层「当年的指令」，`ENV DB_PASSWORD=...` 原样躺在供词里，一行都不少；
2. **inspect 全裸**——镜像 Config.Env 里明文挂着，`docker inspect` 谁都能看；
3. **删了也白删**——就算你在后续层里 `RUN rm .env`，前一层里的文件原封不动（4.3.2 的「删了也白删」），而且这层历史永远可查。

更要命的是**镜像是要进仓库的**：push 一次，口令就发给了所有能拉这只镜像的人——卷 3 第 5 章立过的口令三纪律（不落 history、不进明文配置、凭据文件 600）在容器世界的对应姿势是：**口令只在运行时注入**（`docker run -e` 或环境变量文件，第 6 章 Compose 有成套方案），密钥类敏感数据走专门的 secrets 机制（第 8 章）。build 确实需要口令的罕见场景（拉私有依赖包）也有对应解法——BuildKit 的 `--secret` 挂载，口令只进内存不落层，知道有这回事即可。接手别人的镜像先做「口令体检」：`docker history` 的 CREATED BY 一列与 `docker inspect --format '{{.Config.Env}}'` 的输出里，见到 PASSWORD、TOKEN、KEY、SECRET 字样立即报警——镜像一旦 push 出去，就当它已经公开。

### 4.6.3 十条最佳实践清单

本章收束成一张能打勾的表——写完任何一份 Dockerfile，逐条过一遍再 build：

| # | 实践 | 一句话理由 | 出处 |
| --- | --- | --- | --- |
| 1 | base 选小的并锁死标签 | 体积与防漂移双赢 | 第 3 章 3.4/3.5 |
| 2 | 菜谱进 git、走评审 | 配方即代码，堵死审计黑洞 | 卷 2 第 13 章 |
| 3 | 少变的写前面、常变的写后面 | 缓存命中率决定构建速度 | 4.4.1/4.4.2 |
| 4 | RUN 合行，安装与清理同层 | 删了也白删，除非同层打扫 | 4.3.2 |
| 5 | COPY 精确到文件，别一锅端 COPY . . | 少烤垃圾、缓存更稳 | 4.4.2 |
| 6 | .dockerignore 先筛食材间 | 上下文瘦身，秘密不入后厨 | 4.4.3 |
| 7 | COPY 优先于 ADD | 行为可预期 | 4.3.3 |
| 8 | CMD/ENTRYPOINT 一律 exec 形式 | 信号直达，体面退场 | 4.3.7 |
| 9 | 口令不进菜谱、不进上下文 | history 留痕，删了也白删 | 4.6.2、卷 3 第 5 章 |
| 10 | 多阶段构建分离编译与运行 | 只端菜，不端厨房 | 4.5 |

> **SRE 贴士**：把这张表抄进团队的「镜像准入检查单」，与第 3 章 3.5 节的「三查一验」并排贴在 CI 门口——镜像从菜谱到仓库的整条路上，每一站都有名有姓的检查。十条里最容易被「先跑起来再说」拆掉的是第 9 条和第 10 条：前者不出事则已、一出事是头条，后者只是「慢点、胖点」——但胖是会传染的，第一只胖镜像进仓库后，后面每只都「参照它」。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| Dockerfile 定位 | 构建镜像的菜谱——手艺（卷 1 第 17 章）→ 脚本（卷 1 第 14 章）→ 声明式（卷 2 第 13 章）的交汇处；进 git 可评审可重建，治 commit 四宗罪 |
| 菜谱类比 | FROM 选锅底 / COPY 备料 / RUN 烹饪 / EXPOSE 出餐口挂牌 / CMD 默认上菜动作 |
| build 逐行读 | Sending build context 递食材间；每个 Step 叠一层（临时容器施工→冻结成层→拆除）；Using cache/CACHED 命中缓存； Successfully built/tagged 出锅 |
| 第一个配方 | FROM nginx:1.26-alpine + COPY index.html（站点回扣卷 1 第 17 章）；官方镜像自带 EXPOSE 80 与 daemon off 的 CMD |
| FROM | base 三原则：能小则小、锁死标签、认准官方；scratch 空白锅底 |
| RUN | 每条一层；安装与清理合行同层——删了也白删（跨层删除只是打白条） |
| COPY vs ADD | COPY 行为朴素可预期；ADD 的自动解压与 URL 下载是惊吓，只留「本地 tar 解包」用途 |
| WORKDIR | 钉住工作目录；RUN cd 不跨层，等于没 cd |
| ENV / ARG | ARG 构建期（--build-arg 可覆盖）；ENV 进运行时与镜像档案；ENV 不运口令 |
| EXPOSE | 文档性声明，真放行靠 -p；docker ps 的 80/tcp 是它的倒影 |
| CMD vs ENTRYPOINT | CMD 默认菜可被 run 参数整体替换；ENTRYPOINT 固定主菜、参数追加；组合 = 主菜 + 默认参数 |
| exec vs shell 形式 | shell 形式 sh 当 1 号进程吃掉 SIGTERM，10 秒后被 SIGKILL（Exited 137）；一律 exec 形式 |
| 层缓存 | 某层失效则其下游全部重建；少变写前面（依赖清单+安装），常变写后面（源码）；COPY 比对内容指纹 |
| .dockerignore | 管住构建上下文：瘦身（体重秤看 Sending build context）、防泄密（.env/私钥）、缓存更稳 |
| 多阶段构建 | AS builder 后厨 + 干净运行阶段；COPY --from 只拷产物；186 MB → 12.5 MB，只端菜不端厨房 |
| LABEL/HEALTHCHECK | LABEL 档案封面；HEALTHCHECK 定时自检（unhealthy 自浮出）——卷 3 第 14 章验收思想的固化 |
| 口令红线 | ENV/COPY 烤口令 = history 留痕 + inspect 全裸 + 删了也白删；口令只在运行时注入，secrets 第 8 章 |

下一章给集装箱「通水通电」：容器一删数据就没的代价怎么付——数据卷的三种挂载、数据库容器挂卷铁律、备份一条龙，以及容器之间怎么握手、怎么上网。

> **本章交付物**：一份可以直接进 git 的 Dockerfile 模板（4.2 的最小配方 + 4.3 的指令清单拼装）、一张十条最佳实践清单（4.6.3）、两笔瘦身对账（4.3.2 的 RUN 合行、4.5.3 的多阶段）。把它们存进你的 SRE 手册——下次接手任何容器化项目，从「抄这份骨架」开始，而不是从空白文件开始。

---

## 动手练习

**练习 1（缓存行为实验）**：接着 4.2 的 my-site 目录做三步并记录：第一步，改一行 index.html 重新 build，观察哪些 Step 是 CACHED、哪些重做；第二步，只改 Dockerfile 里 LABEL 那行的文字再 build，观察 FROM 层是否仍命中、LABEL 之后的层为什么全部重做；第三步，按 4.4.3 写一个 .dockerignore（把一个新建的 test.log 排除掉），对比 build 时 `Sending build context` 的数字变化。最后用三句话写下你的结论：「改什么，重建范围到哪里」。

**练习 2（合行减层对账）**：写两份菜谱构造对照实验：A 版用三条 RUN 分别 `apk add --no-cache curl`、`rm -rf /var/cache/apk/*`（故意拆开）；B 版把安装与清理合进一条 RUN。分别 build 后 `docker images` 比较 SIZE，再用 `docker history` 数一数两版的层数与各层大小。回答：A 版清理命令执行了、垃圾为什么还在？两版差额是多少？

**练习 3（多阶段瘦身实战）**：照 4.5.2 抄两阶段菜谱 build 出 hello-mini:1.0，`docker run --rm` 验货；再删掉阶段二、给阶段一末尾补 `CMD ["/out/hello"]`，build 出对照组 hello-fat。用 docker images 记录两只镜像的 SIZE 与差额，并各截 docker history 前五行：指出 gcc 的那一层在 hello-mini 的 history 里为什么找不到了，用一句话向团队解释「为什么生产镜像必须多阶段」。

> **参考答案**：
> 1. 改 index.html：只有 COPY index.html 那一层及其后重做（本例中它是最后一层，FROM/LABEL 命中）；改 LABEL：LABEL 层失效，其后的 COPY 全部重做，FROM 仍命中——**缓存沿菜谱顺序向后失效，改哪行，重建从哪行开始**；.dockerignore 生效后 `Sending build context to Docker daemon` 明显变小（test.log 越大差距越大）。
> 2. A 版的 `rm -rf` 在自己的新层里确实删掉了文件，但 apk 装的东西在上一层的只读层里原封不动——删除只是在这层「打了张白条」；B 版同层装完同层扫，垃圾出不了这层。两版 SIZE 差额就是 curl 安装残留（几 MB 级），history 里能看到 A 版多出一层几十 KB 的 rm 层而体积没降。
> 3. hello-mini 约 12.5 MB、hello-fat 约 186 MB，差额约 173 MB 即 gcc/musl-dev 工具链；hello-mini 的 history 里没有 apk add gcc 那层——阶段二的 FROM 从干净 alpine 重新起锅，builder 的层不属于最终镜像；对团队那句话：「编译设备留在后厨，镜像里只带上菜——体积小、拉得快、攻击面小」。

