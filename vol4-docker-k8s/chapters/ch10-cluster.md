---
title: "第 10 章 本地集群跑起来：kind 入门"
sidebarTitle: "第 10 章 集群跑起来"
---

# 第 10 章 本地集群跑起来：kind 入门

> 第 9 章全程纸面推演：调度塔的编制表、控制循环、五大能力，你都点头了——但没亲手起过一个集群，这些概念随时会还回去。本章把书从「读」切到「敲」：装 kubectl 与 kind、在本机起一个单节点集群、跑第一个 Pod、学会 get 与 describe 这对排障组合拳，最后用完就删、原样归还磁盘。一条主线贯穿全章：**集群不再遥远，它就是几个容器**。

> **本章目标**
> - 能按「先算账再上车」的纪律，为本机算清装 kind 集群要花的磁盘与内存账。
> - 会装 kubectl 与 kind，并用 version 命令验证安装。
> - 能逐段读懂 kind create cluster 的六步输出，并用 docker ps 指出「节点即容器」的证据。
> - 能跑起第一个 Pod，逐列读 get pods、逐行读 describe pod 的 Events 时间线。
> - 手里有一张 kubectl 顶级命令地图，并会用 kind delete cluster 干净收场。

<br />

## 10.1 上车前：选型回顾与资源账

**这一节解决什么问题：动手之前花十分钟做两件「不时髦但保命」的事——确认选型没有走错路、算清这台机器付不付得起这趟水电费。**

### 10.1.1 选型一页回顾：为什么是 kind

这一节解决一个问题：第 9 章 9.5 节比较过三条路，敲命令之前把结论钉在墙头。

三行回顾表（完整对照在 9.5.1，此处只留结论）：

| 路 | 一句话 | 本书取舍 |
| --- | --- | --- |
| minikube | 虚拟机（或容器）里起完整 K8s，插件全 | book 本身已是虚拟机，再套一层不划算 |
| **kind** | 用 Docker 容器当节点拼集群，官方 CI 同款 | **主线**：轻、快、用完即删 |
| k3s | 单二进制的生产级轻量 K8s | 想贴近生产时回头看它 |

重申选 kind 的三条理由：其一，**节点即容器**——第 2 章练下的 docker 手感全部复用，删容器就是删集群；其二，K8s 发版前的官方 CI 天天在用它，「官方自己天天用」是对学习工具最硬的背书；其三，试错免费——集群坏了推倒重来只要一分钟（这句是 10.6 节的主题）。生产对照不变：这三条路都是练兵场，生产是托管集群或自建（9.5.2），同一套 YAML 换个连接地址。

### 10.1.2 资源账：先 df、free 再上车

这一节解决一个问题：kind 到底要占多少磁盘、多少内存？——别拍脑袋。卷 1 第 11 章立的规矩原样适用：**上任何新玩具之前，先看账本再上车**。

book 的现状先抄一遍真机账：

```bash
df -h / /data
free -h
```

真机输出（book，卷 1 第 11 章实测）：

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
/dev/vdb         20G  7.0G   13G  36% /

               total        used        free      shared  buff/cache   available
Mem:           7.6Gi       1.2Gi       4.4Gi        88Mi       2.4Gi       6.1Gi
Swap:            0B          0B          0B
```

两张账本读法不变：磁盘 `/` 使用率 94%、只剩约 1 GiB（第 2 章装 Docker 时就为它操过心），好在第 2 章已把 data-root 搬去 `/data/docker`（还剩 13 G）；内存总量 7.6 GiB，此刻 available 还有 6.1 GiB。那么 kind 上车要花哪几笔？逐笔算：

| 花销项目 | 数量级 | 落在哪 | 说明 |
| --- | --- | --- | --- |
| kubectl 二进制 | ~55 MB | `/`（/usr/local/bin） | 一次性安装 |
| kind 二进制 | ~10 MB | `/`（/usr/local/bin） | 一次性安装 |
| 节点镜像 kindest/node | ~1 GB | `/data/docker` | 建集群时拉，删集群后可留作缓存 |
| 集群运行内存 | ~2 GB | 内存 | 单节点控制平面全家 + 你的 Pod |
| nginx:1.26-alpine | ~50 MB | `/data/docker` | 第一个 Pod 的行李 |

读表的要点是「落在哪」这一列：二进制的几十 MB 走根分区（94% 的盘再咬一口，还好不疼），**磁盘大头与运行数据全部记在 /data 的 13 G 头上**——第 2 章那次搬家在此刻兑现价值。内存账再拆细一层：~2 GB 里控制平面四件套（apiserver/etcd/scheduler/controller-manager）占大头，CNI、CoreDNS 等「房客」合计再吃几百 MB，你的业务 Pod 另算——这个构成与 9.3.1 的编制表一一对应，跑起来后你可以用 `docker stats kind-control-plane`（第 7 章的资源监控手法）亲眼验证。还要记得 book 没配 swap（卷 1 第 11 章实测 Swap 0B；练习里加过 swapfile 的会有些缓冲），内存一旦超卖没有软垫，OOM killer 直接动手——更要守住「一个集群就够」。从 7.6 GiB 里拿 2 GiB 出来租给集群，available 6.1 GiB 之下绰绰有余——但这是「一个集群」的账，同时开两个就是双份，10.6 节的警告会回来点名。画成流向图：

```mermaid
flowchart LR
    A["上车 kind<br/>一个学习集群"] --> B["二进制 ~65 MB<br/>落在 / 根分区"]
    A --> C["节点镜像 ~1 GB<br/>落在 /data/docker"]
    A --> D["运行内存 ~2 GB<br/>从 7.6 GiB 里租"]
```

读图：三条支流里只有内存是「跑着就持续占用」的活账——所以「不用就删」的意义主要在内存与 CPU，其次才是磁盘。把这页账贴在 9.5.3 那张施工清单头上，开始施工。

> **SRE 贴士**：「先算账再上车」不只对 kind 成立——生产上评估任何新组件，同样的三笔账（安装 footprint、数据落点、常驻内存）一张表交出去，比「我觉得应该没问题」专业十倍。book 的账算完顺手存进变更记录（卷 2 第 15 章的体例），将来排查「磁盘怎么又满了」，这就是第一页证据。

> **警告**：本章每个输出都标注「示例」，但有一条是你的机器上**必须先查真账**的：节点镜像 ~1 GB 落在哪个分区，取决于 Docker 的 data-root（第 2 章 2.2.3 的 `docker info` 体检报告）。如果你在别的机器上照做本章，请先确认它指向大盘——默认路径 `/var/lib/docker` 踩在根分区上的机器，先搬家再开工，别等 `/` 写满（卷 1 第 11 章的七十二般病症）才想起来。

<br />

## 10.2 装 kubectl：先领工牌

**这一节解决什么问题：集群还没影，先把「前台窗口」的遥控器装好——kubectl 走哪条安装路、怎么验证装好了、为什么它此刻连不上任何东西。**

### 10.2.1 两条安装路：apt 还是官方二进制

这一节解决一个问题：kubectl 的安装，Debian 仓库有包、官方也有二进制，走哪条？

熟悉的岔路口（第 2 章 docker.io 与 docker-ce 的同款抉择）：apt 路一条 `apt install kubectl`，省心但版本跟随 Debian 稳定版、常年落后一截；官方二进制路两条 curl，版本永远最新且**由你指定**。K8s 有一条版本铁律：kubectl 与集群 apiserver 的版本差要求控制在 ±1 个小版本内（官方叫 skew policy，版本偏斜政策），超了轻则字段对不上、重则直接报错。kind 起的集群版本由节点镜像定死（本章 v1.34），要精确对齐，**官方二进制的「版本可控」就成了主线**——你能钉死版本号，apt 只能等 Debian。主线命令：

```bash
KUBECTL_VERSION=$(curl -Ls https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
chmod +x kubectl
mv kubectl /usr/local/bin/kubectl
```

示例输出（你的环境会略有不同）：

```text
kubectl: OK
```

<!-- TODO-VERIFY: kubectl 官方二进制安装（curl + sha256 校验） -->

输出怎么读：第一行问官方「现在最新的稳定版是几」（stable.txt 里就一个版本号），第二、三行下载二进制与校验文件，第四行校验——`kubectl: OK` 表示下载的字节与官方发布逐位一致（卷 2 配 apt 源导 GPG 密钥验签名，同一门思想：**软件上机前先验明正身**）。校验不过别 mv，先查下载是否中断。走 apt 路的读者，装完用 `apt show kubectl` 看版本，与集群版本差超过 1 就换官方二进制，别硬凑。

### 10.2.2 version --client：验证与「无处可连」的报错

这一节解决一个问题：怎么确认装好了？——version 老三样（第 2 章 docker version 的同款手感）。

```bash
kubectl version --client
```

示例输出（你的环境会略有不同）：

```text
Client Version: v1.34.1
Kustomize Version: v5.7.0
```

<!-- TODO-VERIFY: kubectl version --client -->

读法：`Client Version` 是遥控器的版本号，v1.34.1 与稍后集群的 v1.34.x 同代配对。此刻只报 Client、不报 Server，是因为 `--client` 明确说了「别去连服务端」——kubectl 只是客户端，本身没有魔力，9.2.1 说过它只负责把请求转交 apiserver。如果现在手滑敲了不带 `--client` 的 `kubectl version`，它会试图连默认地址上的 apiserver，然后报一句 `Connection refused`——**不是装坏了，是集群还没有**。这句话先记住，10.3.4 建完集群它自动痊愈。

> **SRE 贴士**：把「版本对齐 ±1」写进团队的上手手册：kubectl 太新或太旧都是真实的故障源（字段不识别、API 未启用），而它永远可以被一条命令确诊——`kubectl version`。生产集群的每次升级窗口，第一步和最后一步都是它，前后两份输出进变更记录。

<br />

## 10.3 装 kind，起集群：本章高潮一

**这一节解决什么问题：装 kind 二进制、一条命令建集群，并逐段读懂创建输出——六步施工日志里，藏着「节点即容器」的点睛之笔。**

### 10.3.1 kind 二进制：一条 curl 的事

这一节解决一个问题：kind 本体怎么装？

和 kubectl 同款流程，官方 dl 地址直达（版本号以 https://kind.sigs.k8s.io 的 dl 页为准）：

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.29.0/kind-linux-amd64
chmod +x ./kind
mv ./kind /usr/local/bin/kind
kind version
```

示例输出（你的环境会略有不同）：

```text
kind v0.29.0 go1.24.5 linux/amd64
```

<!-- TODO-VERIFY: kind 安装与 kind version -->

输出怎么读：一行三段——工具名与版本 v0.29.0、编译用的 Go 版本、目标平台 linux/amd64（对上第 2 章 docker info 里的 Architecture: x86_64）。kind 就这么小：它不装任何 K8s 组件，只是个「施工指挥」——真正的大件（节点镜像）在下一节 create 时才进场。这也是 10.1.2 那笔「二进制 ~10 MB」的账：指挥很轻，货很重。

> **警告**：网上流传的「一键安装脚本」不少是 `curl … | bash` 直进管道——**下载的脚本不经你过目就当 root 执行**，等于把家门钥匙交给陌生快递员。本章的姿势始终是「先落盘（`-Lo ./kind`）、再 chmod、再 mv」三步走：二进制在执行前一直是案板上的一份普通文件，想 `file` 看一眼、想 sha256 校验都来得及。求快可以，盲跑不行。

### 10.3.2 kind create cluster：六步逐段读

这一节解决一个问题：按下回车之后，机器上发生了什么？

```bash
kind create cluster
```

示例输出（你的环境会略有不同）：

```text
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.34.0) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Thanks for using kind! 😊
```

<!-- TODO-VERIFY: kind create cluster（单节点默认集群） -->

六步施工日志逐段读，每一步都对着第 9 章的概念：

1. **Ensuring node image**——检查节点镜像 kindest/node:v1.34.0 在不在本地，不在就从仓库拉（第一次约 1 GB，第 2 章拉镜像的进度条手感）。**镜像 tag 里的 v1.34.0 就是集群的 K8s 版本**——kubectl 的 v1.34.1 与它 ±1 配对，正是 10.2.1 说的对齐；
2. **Preparing nodes**——用这个镜像起一个 Docker 容器，当作 control-plane 节点（下一小节 docker ps 验货）；
3. **Writing configuration**——把集群配置、证书等写进节点容器；
4. **Starting control-plane**——控制平面在容器里全员上岗：9.3.1 编制表里的 apiserver、etcd、scheduler、controller-manager 一个容器全包（9.3.1 说过的「六位合租」）；
5. **Installing CNI（Container Network Interface，容器网络接口——给 Pod 分配集群网络与 IP 的插件）**——装的是 kindnet：没有它，Pod 之间互相不通（第 5 章自定义网络的集群版）；
6. **Installing StorageClass（存储类——「要卷时自动找地方放」的供应规则）**——装的是 local-path-provisioner（本地路径存储供应器），为第 13 章的持久卷预留了路。

最后一句 `Set kubectl context to "kind-kind"` 是把本机的 kubectl 指向新集群——**Context（上下文，kubectl 保存的「连哪个集群、用哪个身份」的档案）**。一台机器可以保存多个集群的 Context，切换用 `kubectl config use-context`——将来你同时管着 kind 学习集群与公司的托管集群，全靠这层档案分流，敲错的代价从「删错库」降为「切对门」。六步串成时间线：

```mermaid
flowchart LR
    A["拉节点镜像<br/>~1 GB 进 /data/docker"] --> B["起节点容器<br/>Preparing nodes"]
    B --> C["写配置与证书"]
    C --> D["控制平面上岗<br/>四件套全员就位"]
    D --> E["装 CNI<br/>Pod 网络通了"]
    E --> F["装 StorageClass<br/>卷有了着落"]
```

读图：六步全做完通常一两分钟（首次拉镜像另计）。值得注意的是，这六步**不是 kind 发明的仪式，而是把 9.3 节讲的「手工搭一个集群要做的事」脚本化了**——哪天你接管生产真集群，环节还是这些，只是每一步都重千钧、每一步都不许跳。

### 10.3.3 点睛：节点本身是个容器

这一节解决一个问题：「节点即容器」说了两章，眼见为实的证据在哪？

在另一个终端，敲你练了八章的老命令：

```bash
docker ps
```

示例输出（你的环境会略有不同）：

```text
CONTAINER ID   IMAGE                  STATUS         NAMES
5f8c1a2b3d4e   kindest/node:v1.34.0   Up 2 minutes   kind-control-plane
```

<!-- TODO-VERIFY: kind 建集群后 docker ps 可见 kind-control-plane -->

就一行，却值得停下来看半分钟：**你的 K8s 集群，在 Docker 眼里是一只名字叫 kind-control-plane 的普通容器**。它没有特权身份、没有神秘通道——第 1 章「共享内核」对它照常生效：这个容器里的 K8s 全家桶（systemd 拉起的 kubelet、etcd、apiserver……）与宿主机上其他容器一样，共享同一个 6.18 内核，只是 namespace/cgroup 的边界又画了一层。9.5.1 那张「节点容器」预告图，此刻落了地：

```mermaid
flowchart TB
    subgraph BK["book 宿主机（6.18 内核）"]
        D["Docker Engine<br/>码头作业系统"]
        subgraph KC["kind 集群"]
            N["kind-control-plane 容器<br/>＝集群的唯一节点"]
        end
    end
    N ---|"共享内核（第 1 章）"| D
```

读图：**集群的「机器」这一层也被集装箱化了**——机器是容器，容器是货物，容器里跑着管货物的整套系统。这正是 kind 精妙的地方：它没有模拟硬件，只是把「一台装好 K8s 的机器」做成了一只镜像；对学习者的回报直接得近乎残酷——`docker rm` 这只容器，等于物理上「烧掉一台节点机」，而重建只要一分钟。生产对照别滑走：生产节点是真机器或云主机，kubelet 直接跑在操作系统上（9.3.2 的编制不变）——但「把节点当可替换件」的心智模型，从今天起你已经有了。

### 10.3.4 三连验证：cluster-info、get nodes、get pods -A

这一节解决一个问题：集群真活了吗？——三连验证，每一连都对应第 9 章的一个概念。

第一连，前台的门牌在哪：

```bash
kubectl cluster-info
```

示例输出（你的环境会略有不同）：

```text
Kubernetes control plane is running at https://127.0.0.1:42831
CoreDNS is running at https://127.0.0.1:42831/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

<!-- TODO-VERIFY: kubectl cluster-info -->

读法：control plane 那一行就是 apiserver 的门牌——127.0.0.1 加随机高位端口，是 kind 在本机做的端口映射（第 5 章 `-p` 的老手法）：kubectl 的每一次请求都从这扇门进出，9.3.1 说的「唯一前台」从此有了具体 URL。CoreDNS 一行对应 9.2.4 的集群内置 DNS——**CoreDNS（集群内置电话簿的实现）**已经随集群上岗了。

第二连，节点点名：

```bash
kubectl get nodes
```

示例输出（你的环境会略有不同）：

```text
NAME                 STATUS   ROLES           AGE   VERSION
kind-control-plane   Ready    control-plane   3m    v1.34.0
```

<!-- TODO-VERIFY: kubectl get nodes -->

读法：一节点、状态 Ready、角色 control-plane（一岗多挑——学习集群里调度塔与码头合住一间，9.3.1 的编制在生产要拆成两拨机器）、版本 v1.34.0 对上节点镜像。**Ready 的判定依据来自 kubelet 的持续汇报**——你看到的不是静态表格，是控制循环最新一次对表的结果。

第三连，全集群扫一眼（9.5.3 施工清单第 3 步）：

```bash
kubectl get pods -A
```

示例输出（你的环境会略有不同）：

```text
NAMESPACE            NAME                                         READY   STATUS    RESTARTS   AGE
kube-system          coredns-7c65d5c4bc-h2xqv                     1/1     Running   0          3m
kube-system          coredns-7c65d5c4bc-kj9dm                     1/1     Running   0          3m
kube-system          etcd-kind-control-plane                      1/1     Running   0          3m
kube-system          kindnet-8f2pt                                1/1     Running   0          3m
kube-system          kube-apiserver-kind-control-plane            1/1     Running   0          3m
kube-system          kube-controller-manager-kind-control-plane   1/1     Running   0          3m
kube-system          kube-proxy-7r4wv                             1/1     Running   0          3m
kube-system          kube-scheduler-kind-control-plane            1/1     Running   0          3m
local-path-storage   local-path-provisioner-7b7dc8d6f6-nwdmz      1/1     Running   0          3m
```

<!-- TODO-VERIFY: kubectl get pods -A（集群自带 Pod 清单） -->

读法自带惊喜：**你还没部署任何东西，集群里已经住着九位房客**。拿 9.3.2 的术语表对号入座：etcd、apiserver、controller-manager、scheduler 四行就是控制平面四件套（各自成了独立 Pod）；kindnet 是 10.3.2 第 5 步装的 CNI；kube-proxy 是节点侧的交通分流；coredns 一对副本是集群电话簿（9.2.4）；local-path-provisioner 是第 6 步装的 StorageClass 执行者。**概念章那张编制表，此刻全部变成 STATUS Running 的活体**——这张表值得截图存档，它是日后排障时「集群出厂标配」的对照基准。

> **SRE 贴士**：逐段读安装器与初始化器的输出，应当成为肌肉记忆——apt 的三行 Created symlink（第 2 章）、kind 的六步日志、将来的 kubeadm join 输出，都是工具替你记的施工日志，出问题时它们就是现场。凡是「✓ 一闪而过」的输出，至少读一遍每行的动词：知道它替你干了什么，才谈得上「我装过了」。

### 10.3.5 加餐：一变三，多节点集群

这一节解决一个问题：单节点里调度塔与码头合住，9.3.1 说的「控制平面专用机器」怎么看？——kind 一份配置文件就能把拓扑摆出来。

写一个 `kind-config.yaml`（YAML 两空格缩进的老规矩，第 6 章起不变）：

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

然后 `kind create cluster --config kind-config.yaml`（先删掉默认集群或换 `--name` 起名，避免同名冲突）。示例输出（你的环境会略有不同，只列新增的关键行）：

```text
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.34.0) 🖼
 ✓ Preparing nodes 📦 📦 📦
...
Set kubectl context to "kind-kind"
```

<!-- TODO-VERIFY: 多节点 kind-config.yaml 建集群（1 控制面 + 2 worker） -->

变化点两处：Preparing nodes 的图标从 📦 变成 📦 📦 📦——三个节点容器一起备料；建完再 docker ps，会看到 kind-control-plane 与 kind-worker、kind-worker 三个容器（节点即容器的乘法，一目了然）；kubectl get nodes 则是三行，ROLES 列各自标明 control-plane 与 <none>（worker 默认不打角色标签）。对照 9.3.1：「控制平面 2-3 台专用机器 + N 台节点」的生产布置，此刻在单机里摆出了同构的沙盘——scheduler 开始真正在节点间做选择题，而不是单选题。

但 book 的账要诚实算：三个节点容器 ≈ 三份运行内存，单节点 ~2 GB 变三节点 ~4 GB 以上，再叠宿主自身开销，7.6 GiB 的小机器已经顶到天花板。**所以本章正文主线坚持单节点**：知道 kind 能一变三、知道配置文件长什么样即可，真想跑多节点拓扑，找一台内存宽裕的机器再玩——10.1.2 的资源账纪律，管到加餐这一节。

> **SRE 贴士**：kind-config.yaml 本身就是「期望状态」的又一枚样本——你声明「要三个什么角色的节点」，施工细节它自己算。把这份四行的文件存进 git，学习集群的拓扑就成了可复现的文本；将来给团队搭练兵场，发这份文件比发一段操作步骤可靠得多（卷 2 第 13 章的老思想，第十一次应验）。

<br />

## 10.4 第一个 Pod：高潮二

**这一节解决什么问题：集群活着只是及格线——跑起第一个工作负载，看它从中间态走到 Running，学会 get 逐列读、-w 实时盯、describe 看现场，这三件是 K8s 排障的「老三样」。**

### 10.4.1 kubectl run：一发入魂

这一节解决一个问题：把一只 nginx 装进集群，要几条命令？

```bash
kubectl run nginx --image=nginx:1.26-alpine
```

示例输出（你的环境会略有不同）：

```text
pod/nginx created
```

<!-- TODO-VERIFY: kubectl run nginx --image=nginx:1.26-alpine -->

一句 `pod/nginx created`，手速比第 2 章 docker run hello-world 还快——但注意这里的 created 说的是**台账里立了一笔账**，不是集装箱已经吊装到位。9.3.3 的部署旅程在此重演：kubectl 把「要一个 nginx Pod」的期望交到前台就返回，后面拉镜像、起容器都是 kubelet 在后台干的。此刻立刻查账：

```bash
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
NAME    READY   STATUS              RESTARTS   AGE
nginx   0/1     ContainerCreating   0          4s
```

<!-- TODO-VERIFY: 提交后立刻 get pods（ContainerCreating 中间态） -->

五列，每一列都是老朋友或新面孔：

| 列 | 读什么 | 本次读出的信息 |
| --- | --- | --- |
| NAME | 账本里的名字 | nginx——kubectl run 起的名 |
| READY | 就绪容器数 / 总容器数 | 0/1：还没就绪 |
| STATUS | 当前状态 | ContainerCreating：正在造（见下方状态机） |
| RESTARTS | 容器重启次数 | 0：还没崩过（第 11 章它会涨） |
| AGE | 这只 Pod 几岁了 | 4 秒，新生儿 |

**ContainerCreating 不是卡了**——它是一个正常的中间态：kubelet 正在拉镜像（首次拉 nginx:1.26-alpine 要十几秒）、建网络、挂载，每一步做完才走向下一态。Pod 的状态机其实很简单：

```mermaid
stateDiagram-v2
    [*] --> Pending: 账立了<br/>还没派到节点
    Pending --> ContainerCreating: 派单完成<br/>拉镜像建容器中
    ContainerCreating --> Running: 容器进程起来了
    Running --> [*]
```

读图：Pending（账立了、泊位还没派好）与 ContainerCreating 都是**正常候场**，只有长期（几分钟以上）停在中间态才值得 describe 去看现场。半分钟后再看：

```bash
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          34s
```

<!-- TODO-VERIFY: 半分钟后 get pods（Running） -->

1/1 Running——集装箱吊装完毕，nginx 在集群里跑起来了。至于「跑着」能不能等于「能接客」、门牌怎么发，是第 12 章 Service 的事；本章先确认它活着。

### 10.4.2 -w：把台账盯成直播

这一节解决一个问题：中间态一闪而过，怎么亲眼看到状态切换？

```bash
kubectl get pods -w
```

（-w 即 watch，盯住台账，有变更就刷一行；Ctrl+C 退出观察，不影响集群。建议另开一个终端先盯后跑：先敲 -w，再在原终端 kubectl run。）

示例输出（你的环境会略有不同，从 run 之前开始盯）：

```text
NAME    READY   STATUS              RESTARTS   AGE
nginx   0/1     Pending             0          0s
nginx   0/1     ContainerCreating   0          0s
nginx   1/1     Running             0          29s
```

<!-- TODO-VERIFY: kubectl get pods -w 观察状态切换 -->

读法：三行就是状态机走完一趟的实况直播——0 秒 Pending（账刚立）、0 秒 ContainerCreating（拉镜像中）、29 秒 Running。**watch 类命令的价值是「看见过程」**：第 2 章你盯 docker logs -f 是盯日志流，今天是盯状态流，手法同源。排障之外，演示与教学它也是利器——第 11 章自愈演示的「秒拉新 Pod」，用 -w 看最有冲击力。

> **SRE 贴士**：`get -w` 与 `describe` 是一对固定组合拳：先用 -w 看到异常瞬间（卡在 ContainerCreating 十分钟？），立刻 Ctrl+C、describe 看现场——**现象与证据分两步拿**。把这个组合写进你的 K8s 排障笔记首页，下一小节的 Events 就是它的下半场。

### 10.4.3 describe pod：Events 是排障第一现场

这一节解决一个问题：Pod 出了状况，去哪里找第一现场？——describe 拉出这一只 Pod 的完整档案，其中 Events（事件）段是 kubelet 留下的施工与事故记录。

```bash
kubectl describe pod nginx
```

示例输出（节选，你的环境会略有不同）：

```text
Name:             nginx
Namespace:        default
Status:           Running
IP:               10.244.0.3
Node:             kind-control-plane/172.18.0.2
...（Limits、挂载、容器状态等段略）...
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  70s   default-scheduler  Successfully assigned default/nginx to kind-control-plane
  Normal  Pulling    69s   kubelet            Pulling image "nginx:1.26-alpine"
  Normal  Pulled     41s   kubelet            Successfully pulled image "nginx:1.26-alpine" in 27.8s
  Normal  Created    41s   kubelet            Created container nginx
  Normal  Started    40s   kubelet            Started container nginx
```

<!-- TODO-VERIFY: kubectl describe pod nginx（Events 时间线） -->

上半段是档案：default 是 9.3.4 说的默认命名空间（没指定 `-n` 就落这儿）；IP 是集群网络里这只 Pod 的住址（第 12 章你会看到它随重建漂移）；Node 一行说明它被派到了哪台节点——单节点集群答案只有一个。下半段 Events 是重头戏，**逐行就是 9.3.3 部署旅程图的事件版**：

- `Scheduled`（70s 前，default-scheduler）——派单员挑好泊位，Pod 归属定了；
- `Pulling / Pulled`（kubelet）——码头工头去仓库拉镜像，27.8 秒拉完，与 -w 里中间态的时长对上了；
- `Created / Started`（kubelet）——容器建好、进程拉起。

逐行的价值在于两点：**Type 列分 Normal 与 Warning**——Normal 是顺利施工日志，Warning 才是事故报告；Age 列出现 `(x5 over 3m)` 这种写法，表示同一事件在 3 分钟里发生了 5 次——第 11 章 CrashLoopBackOff 的现场，Warning 行会密得像弹幕。从此排障第一现场固定：**出事先 describe、先读 Events**，再决定下一步。这与第 7 章单机容器的排障链（ps -a 看退出码 → logs 读遗言）是同一门手法的集群版——现场永远在「最近的记录」里，不在猜测里。

### 10.4.4 进舱看一眼与收尾删除

这一节解决一个问题：怎么确认容器里的 nginx 真的活着？以及，这只 Pod 的宿命。

```bash
kubectl exec nginx -- nginx -v
```

示例输出（你的环境会略有不同）：

```text
nginx version: nginx/1.26.3
```

<!-- TODO-VERIFY: kubectl exec nginx -- nginx -v -->

exec 的手感与第 7 章 docker exec 完全一致（`--` 之后是容器内执行的命令），版本 1.26.3 对上本书的 nginx 1.26 版本线。要交互式进舱，把 `--` 换成 `-it nginx -- sh` 即可，此处不必。看够了，收尾：

```bash
kubectl delete pod nginx
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
pod "nginx" deleted
No resources found in default namespace.
```

<!-- TODO-VERIFY: delete pod 后 get pods（No resources found） -->

`No resources found in default namespace.`——删了就是没了，**没有奇迹，也没有道歉**。为什么？9.4.2 的铁律此刻有了体感：这只 Pod 是你手工 run 出来的「无主烟花」，台账里只有实际状态、没有期望状态，没人对它负责。这个「删除后不复生」的空虚感是精心设计的——下一章的第一件事，就是让同样一次 delete 撞上完全不同的结局。

<br />

## 10.5 kubectl 顶级命令地图

**这一节解决什么问题：kubectl 的子命令上百个，入门不需要背——需要一张「哪个词干哪类活」的地图，先用起来，细节交给附录与 --help。**

按「日常九成动作」精选十件：

| 命令 | 一句话定位 | docker 里的老朋友 | 正式出场 |
| --- | --- | --- | --- |
| get | 查账：列对象清单 | docker ps | 10.4 |
| describe | 调档案：一只对象的完整卷宗 + Events | docker inspect | 10.4.3 |
| logs | 读日志：容器 stdout/stderr | docker logs | 第 11 章 |
| exec | 进舱：在容器里执行命令 | docker exec | 10.4.4 |
| apply | 交验收单：声明式建/改对象 | compose up 的集群亲戚 | 第 11 章 |
| delete | 删对象 | docker rm | 10.4.4 |
| edit | 现场改账本（应急用，第 11 章讲分寸） | —— | 第 11 章 |
| port-forward | 临时隧道：本机端口转发到 Pod | `-p` 的开发期替身 | 第 12 章 |
| scale | 改副本数 | —— | 第 11 章 |
| rollout | 发布与回滚（status / undo / history） | —— | 第 11 章 |

读表的两个抓手：其一，**每一条都能挂回你已有的知识树**——get 之于 docker ps、describe 之于 inspect、exec 之于 exec，语义几乎平移，学 K8s 的速度取决于你敢不敢用旧地图导航；其二，apply 一栏写的是「声明式」——它和 run 的命令式之别，是第 11 章的门面话题，届时专门掰开。

通用语法骨架一句话：**kubectl 动作 资源类型 [名字] [选项]**——比如 `kubectl get pods nginx -o wide`、`kubectl describe pod nginx`。资源类型可以缩写（pods→po、deployments→deploy），`kubectl api-resources` 一览全表；本书后续示例多用全称，眼熟即可。

> **SRE 贴士**：忘命令别慌，两件随身工具：`kubectl <命令> --help` 是说明书本体；`kubectl explain pod.spec.containers` 能逐字段讲 YAML 结构（第 11 章写 YAML 卡壳时，它比搜索引擎快）。本卷附录 A 收了一张 kubectl 速查卡，贴工位用；在此之前，这张十命令地图足够走完后面四章。

<br />

## 10.6 清理与回收：用完就删是美德

**这一节解决什么问题：玩具玩完不收，磁盘与内存迟早替你记仇——删集群、盘账，以及「删集群不删缓存」的一个小尾巴。**

### 10.6.1 kind delete cluster 与 df 复盘

这一节解决一个问题：怎么把集群原样归还？

```bash
kind get clusters
kind delete cluster
```

示例输出（你的环境会略有不同）：

```text
kind
Deleting cluster "kind" ...
Deleted nodes: ["kind-control-plane"]
```

<!-- TODO-VERIFY: kind get clusters 与 kind delete cluster -->

读法：`kind get clusters` 先清点本机有几个集群（防止误删别人的）；delete 的两行对应 10.3.2 的逆施工——节点容器被 docker rm，里面的控制平面、你跑过的 Pod、一切台账随之火化。再敲一次 10.3.3 的 docker ps，kind-control-plane 已经从清单上消失。这就是 9.5.1 说的「用完即删」：**学习集群是一次性用品，试错从此免费**——推倒重来的一分钟里，没有任何东西值得惋惜。

删除后按老规矩盘账（第 2 章的纪律：变更前后各留一份 df 快照）：

```bash
df -h / /data
```

示例输出（你的环境会略有不同；/data 的回落幅度取决于集群期间拉过多少镜像）：

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
/dev/vdb         20G  8.0G   12G  41% /
```

<!-- TODO-VERIFY: 删集群后 df -h / /data -->

读法：根分区几乎不动（两个二进制还在，本就是可留的家当）；/data 因为节点镜像还在（见下一小节）没有全额回落——但 10.4 的 nginx 镜像等「货舱行李」已随集群清掉。把三份快照并排一放，本章的资源流水账一目了然：

| 快照 | /data 已用 | 说明 |
| --- | --- | --- |
| 建前（10.1.2 真机） | 7.0G | 卷 1 第 11 章实测 |
| 建后 | 8.0G 级 | 节点镜像 ~1 GB 进场 |
| 删后 | 8.0G 级 | 行李清了，节点镜像按 10.6.2 留作缓存 |

把这份对照贴进变更记录，本章的资源账就闭环了——卷 1 第 11 章的磁盘意识，到此完成一次全流程演练。

> **SRE 贴士**：「用完就删」值得推广到一切实验资源：练手的数据库容器、临时的测试集群、过期的云主机。实验资源的占用是隐形的（不删就永远在），而清理成本在「还记得它是干嘛的」那一刻最低。给自己一条硬规则：**实验结束的最后一个命令，永远是清理与 df 复盘**。

### 10.6.2 镜像缓存：删集群不删缓存

这一节解决一个问题：为什么删完集群，/data 没有全额回落？

```bash
docker images
```

示例输出（你的环境会略有不同）：

```text
REPOSITORY     TAG        IMAGE ID       CREATED       SIZE
kindest/node   v1.34.0    2b7a1f9c8d3e   2 weeks ago   1.02GB
```

<!-- TODO-VERIFY: 删集群后 docker images（kindest/node 缓存仍在） -->

节点镜像 kindest/node 还躺在 /data/docker 里——**删集群删的是容器，不动镜像**。这其实是份礼物：下次 kind create cluster，第一步 Ensuring node image 直接本地命中，一分钟变十秒。book 这种磁盘紧张的机器才需要权衡：留缓存（换启动速度，占 1 GB）还是彻底回收（`docker rmi kindest/node:v1.34.0`，换回 1 GB 磁盘，代价是下次再拉）——按卷 1 第 11 章的口径，/data 还有 12 G 时留着，告警了再清，顺序别搞反。

> **警告**：book 的资源底线再念一遍：**集群不用就删，任何时候别同时开两个**。两个 kind 集群 = 双份控制平面内存（~4 GB，吃掉 available 的三分之二）+ 双份节点镜像（~2 GB）；再叠上第 6 章的 compose 栈，7.6 GiB 的小机器就会开始颠簸——表现是命令变卡、OOM killer 开始随机处决进程（卷 1 第 9 章），你会把「资源不足」误诊成「K8s 太慢」。实验机的资源配置，本就该比生产的更抠。

<br />

## 本章小结

| 港口类比 | 关键概念 | 一句话 |
| --- | --- | --- |
| 算账上车 | 二进制 ~65 MB、镜像 ~1 GB、内存 ~2 GB | 先 df/free 再动手，大头落 /data |
| 工牌 | kubectl 官方二进制 + version --client | 版本与集群 ±1 对齐 |
| 施工指挥 | kind：二进制小，活儿在镜像 | 一条 curl，version 三段式 |
| 六步施工 | 拉镜像 → 起容器 → 写配置 → 控制面 → CNI → StorageClass | 安装输出 = 施工日志，逐段读 |
| 节点即容器 | docker ps 里的 kind-control-plane | 共享内核又一层，删容器即删集群 |
| 三连验证 | cluster-info / get nodes / get pods -A | 编制表全变 Running 活体 |
| 第一只 Pod | run → get 逐列读 → -w 直播 → describe 现场 | ContainerCreating 是候场不是卡死 |
| 排障第一现场 | Events：Normal 施工、Warning 事故 | 出事先 describe |
| 命令地图 | get / describe / logs / exec / apply / … | 全部挂回 docker 旧地图 |
| 用完就删 | kind delete cluster + df 复盘 | 集群一次性，缓存可留存 |

读表的姿势：顺着「港口类比」列把本章串成一句话——**算好账、领工牌、一条命令起港口、眼见节点是容器、跑活第一只箱、看懂 Events 现场，最后干干净净还回去**。第 9 章的概念、第 10 章的集群，至此地基齐了；第 11 章的第一个动作，就是让你删除的 Pod「死而复生」——把无主烟花升级成有期望状态的正式工。

## 动手练习

1. 资源账：动手装任何东西之前，抄下 10.1.2 的三笔账模板，在你自己的机器上算一遍（df -h、free -h、docker info 的 Docker Root Dir 三处取数）；建完并删完集群后，把建前/建后/删后三份 df 快照贴进变更记录。
2. 全流程计时：从零跑 kind create cluster，记录六步各自耗时；删掉集群再 create 一次——对比两次第一步 Ensuring node image 的差异，用文字解释为什么（提示：10.6.2）。
3. 现场演练：故意制造一次「卡在中间态」——kubectl run 一个不存在的镜像 tag（如 nginx:9.9-nonexistent），立刻 get -w 盯住它，两分钟后 describe 读 Events，找出 Warning 行并抄下 Failed 那条的 Message 原文；最后 delete pod 收场，并回答：这个现象的正式名字叫什么？（提示：下一章排障段揭晓。）

> **参考答案**：
> 1. 三处取数：`/` 与 `/data` 的 Avail、Mem 行的 total/available、Docker Root Dir 指向的分区——若它指向 `/` 且余量不足 3 GB，先按第 2 章把 data-root 迁大盘再开工。三份 df 的差额就是本章的真实开销。
> 2. 第二次的第一步应显示本地已命中（免拉取、秒过），因为镜像缓存：删集群删容器不删镜像，kindest/node 仍在 /data/docker。
> 3. Events 里 Warning + Failed to pull image，STATUS 长期 ImagePullBackOff——第 11 章 11.6.2 的「两大名场面」之一。本章你已用 -w 与 describe 拿到了全部现场证据，就差「对症」这一步。
