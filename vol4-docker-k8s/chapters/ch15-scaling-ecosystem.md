---
title: "第 15 章 扩缩容、Helm 与云原生地图"
sidebarTitle: "第 15 章 弹性与生态"
---

# 第 15 章 扩缩容、Helm 与云原生地图

> 第 14 章的全家桶跑起来了，但两件尴尬事也随之浮出水面：五个对象的 YAML 全靠手抄，下一个项目还得再抄一遍；流量涨三倍时，`--replicas` 要靠人盯着改。本章补上这两刀，再交出全卷的最后一件礼物——HPA 弹性、Helm 包管理、一张云原生地图。这也是全书的收官章：容器篇到站，可观测篇在下一卷等你。

> **本章目标**
> - 能说清 HPA 的三个参数（min/max/目标 CPU 百分比），并亲手用压测触发一次扩容、看着副本数爬升与回落；
> - 能用 Helm 四条命令装好一个现成应用，并用 --set / upgrade / rollback 完成「定制—升级—回滚」闭环；
> - 能用「分层记忆法」把 CNCF 全景图收进一张表，知道每个层的问题域和本书在哪里打过照面；
> - 能画出全书六卷的旅程图，说清自己此刻站在哪、下一站去哪。

<br />

## 15.1 收官前的两个缺口：手抄的重复与扩容的手动

**这一节解决什么问题：第 14 章全线跑通之后，本章为什么还要加三道菜？——先把两个缺口摆上台面，三道菜才上得名正言顺。**

第 14 章收工时你手里有 2 份 YAML、7 个对象。成就感之外，回头看两眼：

**缺口一：手抄的重复。**下一个项目（比如把博客换成一套 wiki）还是这五件套：Namespace、Secret、PVC、Deployment、Service——结构九成一样，改改名字、镜像、端口又能用。手工时代我们把装机步骤写成手册；Dockerfile 时代步骤代码化（第 4 章）；到了 K8s，**连「一套配置的复用」本身都该有个工具来管**——不能每个项目都靠复制粘贴上一套 YAML 再逐行改，那是把第 4 章消灭的「手工考古」又请回来。

「九成一样」长什么样？拿一套假想的 wiki 和第 14 章的 wp 摆一起看：

| 复制粘贴后要改的 | wp 项目（第 14 章） | 假想的 wiki 项目 |
| --- | --- | --- |
| 名字们 | namespace wp、Deployment db | namespace wiki、Deployment db |
| 镜像 | wordpress:6.9-apache | 某个 wiki 镜像与标签 |
| 服务名与端口 | Service db:3306 / 30080 | 一样是「服务名 + 端口」，数字不同 |
| 存储大小 | 两块 1Gi PVC | 两块 5Gi PVC |
| 口令 | wp-db-secret 两把键 | 换一套键值，结构照旧 |

十行改动里，九行是「换个值」，只有一行是「真的不同」——**重复的九成，就是包管理器要吃掉的部分**。

**缺口二：扩容的手动。**第 14 章的部署是 `replicas: 1` 写死的。卷 3 第 15 章压测时你问过那个问题：「这套服务**能扛多少**？」——当时答案是一份压测报告，一个需要人来看的数字。可流量不看你写的 replicas：洪峰半夜来，谁去 `kubectl scale`？人盯不过来的事，就该交给系统——这正是卷 0 第 2 章 SLA 那笔老账的最后一格：**「洪峰来了怎么办」的完整答案，不能依赖「值班的人手速够快」**。

两个缺口，各对应本章一道菜，最后再送一张地图：

```mermaid
flowchart LR
    A["缺口一<br/>手抄的重复"] -->|"菜一：Helm<br/>K8s 的包管理器"| B["缺口二<br/>扩容靠人盯"]
    B -->|"菜二：HPA<br/>副本数自己看指标"| C["最后一道<br/>云原生地图<br/>知道外面有多大"]
```

顺带把卷 0 的方法论在这里走完最后一步。第 14 章的「三卷三迁」是**纵向**的三个抽象级（手工 → Compose → K8s）；本章补的是**横向**的一层——同一个抽象级内部的成熟度：手写 YAML 是「会」，复用与自动化是「熟」。判断自己处于哪一级，还是卷 0 那套验收口径：不说「差不多会了」，说「HPA 触发过、chart 装过、回滚做过」——本章结束时，这三句你都能说。

三道菜之外，本章还是全卷的收官——15.5 节的路线图与 15.6 节的全书旅程，是整个系列的第一次「合龙」。先上第一道菜：弹性。

<br />

## 15.2 HPA：让副本数自己看指标办事

**这一节解决什么问题：把「人盯监控、手动 scale」换成「系统看指标、自动增减」。HPA 的三个参数怎么读、怎么亲手压出一次扩容——本节全程实操。**

**HPA（Horizontal Pod Autoscaler，水平 Pod 自动扩缩器）**——负载指标越过阈值就自动加副本、负载回落后自动减回去的机制。第 0 章交付物五的主角，本节兑现。名字里的 Horizontal（水平）值得先拆：水平扩缩是「多起几个同样的 Pod」（加人手），与之相对的 Vertical（纵向）是「给现有 Pod 加 CPU 内存」（给每人加力气）——15.2.4 会再见到这个词。

### 15.2.1 metrics-server：HPA 的眼睛

HPA 做决定前得先看见指标。**metrics-server（指标服务器，集群内的轻量指标汇总员）**——它从各节点的 kubelet 收集容器级 CPU、内存用量，供 `kubectl top` 与 HPA 查询。一句话交代它：**HPA 的眼睛，kind 集群里默认没装，要单独装**（一条 apply 官方清单的事；kind 的自签证书会卡它一下，学习集群按官方 README 给它加 `--kubelet-insecure-tls` 参数即可——此参数免掉证书校验，**只限实验集群，生产禁用**）：

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

```text
deployment.apps/metrics-server created
serviceaccount/metrics-server created
apiservice v1beta1.metrics.k8s.io created
```

（示例输出，你的环境会略有不同：若干 created。装完等一两分钟，`kubectl top pods` 能吐出每个 Pod 的 CPU/内存用量，眼睛就算擦亮了。）

<!-- TODO-VERIFY: kubectl apply -f metrics-server components.yaml（created 序列） -->

擦亮之后先试一眼：

```bash
kubectl top pods
```

```text
NAME                         CPU(cores)   MEMORY(bytes)
wordpress-7d9f8b6c5-tq6vn    12m          45Mi
db-5f7c8b6d9-k2mxp           8m           210Mi
```

（示例输出，你的环境会略有不同：每个 Pod 一行，CPU 用 `m`（千分之一核）计、内存用 Mi 计。）

<!-- TODO-VERIFY: kubectl top pods（两行用量） -->

读法顺带复习一个单位：`12m` 不是 12 兆，是 12 **毫核**（millicore，千分之一个 CPU 核）——第 14 章 requests 里写的 `cpu: 100m` 就是申请 0.1 个核。有了 metrics-server，「容器此刻用了多少」从 `docker stats` 的人盯（第 7 章）变成了随时可查的集群账本——**第 7 章的 stats 是本机视角，top 是全集群视角**，同一类问题换了观测高度。

### 15.2.2 HPA 的编制单：YAML 逐行读

给第 14 章的 wordpress 配上弹性。写 `/data/wp-k8s/wp-hpa.yaml`：

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wordpress
  namespace: wp
spec:
  scaleTargetRef:              # 要弹的是谁
    apiVersion: apps/v1
    kind: Deployment
    name: wordpress
  minReplicas: 1               # 再闲也留一个——底线
  maxReplicas: 4               # 再忙不超过四个——天花板（book 只有小 8G 内存）
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # 平均 CPU 忙过 70% 就加人手，闲下来再撤
```

三个参数逐行读，通俗版翻译：

| 参数 | 字面意思 | 通俗翻译 |
| --- | --- | --- |
| `minReplicas: 1` | 副本下限 | 深夜再没人访问，也留一个看店的 |
| `maxReplicas: 4` | 副本上限 | 洪峰再猛也不无脑扩张——kind 单节点扛不动更多，钱包同理 |
| `averageUtilization: 70` | 目标平均 CPU 利用率 | 全体副本平均 CPU 忙过 70% 就加人手；闲回 70% 以下就撤 |

「70%」这个数怎么来的？留三成余量的老思想——卷 0 第 2 章的错误预算、卷 3 第 8 章的水位线（80% 盯、90% 处理），都是同一个「留余量」的家族。HPA 还有一个依赖要先点破：**百分比要有分母**——它算的是「实际用量 / requests 声明量」，所以第 14 章 Deployment 里那两行 `requests: cpu: 100m` 不是可删的装饰（14.4.2 的表格埋的伏笔在此兑现）；不写 requests 的 Pod，HPA 算不出百分比，弹性直接失灵。

三个参数动手前怎么选？给你三条起步经验：

- `minReplicas` 至少 1——为了「半夜也有一个看店的」；带数据库依赖的应用别设 0（冷启动要连库，赶不上洪峰）；
- `maxReplicas` 用压测算——单副本扛 100 QPS（卷 3 第 15 章的数字），高峰 300 QPS，那就是 3 个再留一成余量，封顶 4；
- `averageUtilization` 用 70% 起步——低于它（比如 50%）会过早扩容浪费资源，高于它（比如 90%）等于没有余量，告警都来不及响，副本还在路上。

一个老词的新写法：有些教程里这个字段叫 `targetCPUUtilizationPercentage`（autoscaling/v1 版本的写法），v2 改名 `averageUtilization` 且支持更多指标类型——名字变了，思想同一个：**按平均利用率对表**。

apply 上去，看一眼这本新账：

```bash
kubectl apply -f wp-hpa.yaml
kubectl get hpa
```

```text
NAME        REFERENCE               TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
wordpress   Deployment/wordpress    3%/70%    1         4         1          30s
```

（示例输出，你的环境会略有不同：TARGETS 读作「实际 3% / 目标 70%」，远低于阈值所以 REPLICAS 停在下限 1——一切正常。）

<!-- TODO-VERIFY: kubectl apply -f wp-hpa.yaml && kubectl get hpa（TARGETS/MINPODS/MAXPODS/REPLICAS 列） -->

读法再补一句：HPA 也是一本「期望状态」账（第 9 章 9.4 的老框架）——它不亲手起 Pod，而是**改 Deployment 的 replicas 字段**，剩下的活归 Deployment 自己的控制循环。两个控制循环接力：HPA 决定「要几个」，Deployment 负责「补齐到几个」。所以你会看到 `kubectl get deploy wordpress` 的 READY 列随 HPA 的意志增减。

两处细节先垫在压测之前，免得到时候看不懂现场：

- **对表节奏**：HPA 不是每秒都动手——它每隔约 15 秒查一次 metrics-server、对一次表，而且用的是**平均值**而不是瞬时峰值。为什么用平均？单条请求的 CPU 峰值是毛刺，拿毛刺做扩容决定会「风一吹就加人手、风一停就撤」，纯折腾；平均值滤掉毛刺，决策才稳——与卷 3 第 8 章「告警看持续水位、不看瞬时尖峰」是同一条滤噪思想。
- **扩容的算术**：加几个副本不是拍脑袋——大致按「当前副本数 × 实际利用率 ÷ 目标利用率」向上取整（1 个副本跑到 96%，目标 70%，那就要约 2 个；再不够再加）。所以你会看到 REPLICAS 一级一级往上爬，而不是一步跳满——每加一批，等分母变大、利用率落回阈值附近，就停手。**留余量的老思想，在这里长成了公式。**

### 15.2.3 压测触发：看着 REPLICAS 爬升

纸上谈完，上真刀。卷 3 第 15 章的老朋友 ab（Apache Benchmark，压测两件套之一）再次出场——`-n` 总请求数、`-c` 并发数，含义一字未变，只是这次的靶子换成了第 14 章的 NodePort：

```bash
ab -n 4000 -c 60 http://127.0.0.1:30080/
```

```text
Benchmarking 127.0.0.1 (be patient)
Completed 400 requests
Completed 800 requests
Completed 1200 requests

Requests per second:    186.52 [#/sec] (mean)
```

（示例输出，你的环境会略有不同：开压后另开一个终端盯 HPA，主角在下面。）

<!-- TODO-VERIFY: ab -n 4000 -c 60 http://127.0.0.1:30080/（压测 WordPress NodePort） -->

ab 的完整报告怎么读，卷 3 第 15 章逐项讲过（Requests per second 是吞吐、Time per request 是延迟、Failed requests 要为零），这里只提醒一件本章特有的事：**盯延迟拐点比盯吞吐更重要**——副本从 1 涨到 2 的那几十秒里，延迟会先抖一下（新 Pod 要拉镜像、过探针），落定后才真正摊薄。**「扩容生效需要多久」本身就是这份压测报告里最有价值的数字**——它是你下次做容量规划时的「弹性预算」，洪峰预测来 10 分钟后到，扩容只要 1 分钟，那才是真的来得及。

另开一个终端，`-w`（watch，实时刷新）盯着这本账爬坡：

```bash
kubectl get hpa -w
```

```text
NAME        REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
wordpress   Deployment/wordpress  12%/70%   1         4         1          5m
wordpress   Deployment/wordpress  96%/70%   1         4         1          6m
wordpress   Deployment/wordpress  88%/70%   1         4         2          7m
wordpress   Deployment/wordpress  81%/70%   1         4         3          8m
wordpress   Deployment/wordpress  69%/70%   1         4         4          9m
wordpress   Deployment/wordpress  31%/70%   1         4         4          13m
wordpress   Deployment/wordpress  14%/70%   1         4         3          17m
wordpress   Deployment/wordpress  8%/70%    1         4         2          21m
wordpress   Deployment/wordpress  4%/70%    1         4         1          26m
```

（示例输出，你的环境会略有不同：REPLICAS 从 1 爬到 4（被 maxReplicas 封顶），压测停止后用了约 20 分钟逐步回落到 1。）

<!-- TODO-VERIFY: kubectl get hpa -w（压测期间 REPLICAS 1→4 爬升，停测后回落） -->

九行账就是一个完整的故事，分三幕：**第一幕（6m）**，ab 的并发把平均 CPU 顶过 96%，超过 70% 阈值——HPA 拍板加人手；**第二幕（7m~9m）**，副本从 1 涨到 4，分母（requests 总量）变大、每份压力摊薄，TARGETS 一路回落到阈值之下；**第三幕（13m~26m）**，压测早停了，但副本没有立刻撤——它按「冷静期」分批缩回，26 分钟后才回到 1。

压测期间还有一个更「贴身」的观测点——Deployment 本尊的 READY 列：

```bash
kubectl get deploy wordpress -w
```

```text
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
wordpress   1/1     1            1           30m
wordpress   2/1     2            1           32m
wordpress   2/2     2            2           32m
wordpress   3/2     3            2           33m
```

（示例输出，你的环境会略有不同：READY 列读作「已就绪/期望」，`2/1` 是「期望改成 1？不，HPA 把期望改成了 2，正在补」的中间态，几秒后变成 `2/2`。）

<!-- TODO-VERIFY: kubectl get deploy wordpress -w（READY 列随扩容爬升） -->

读法：这正是第 9 章 9.4.1 讲的 spec 与 status 同框演出——HPA 改的是 spec 里的期望数，控制循环把 status 的实际数追上去，`2/1 → 2/2` 就是「追上」的瞬间。**一个指标（CPU），两本账（HPA 与 Deployment），一条链式反应**——第 9 章的抽象框架，在弹性这一章变成看得见的数字游戏。

卷 3 第 15 章的三问在这里完成最后一问的闭环：**能扛多少？**——压测报告给了数字；**瓶颈在哪？**——定位链给了方法；本章补上第三问的自动化答案：**扛不住的时候，谁去加人手？**——HPA。监控曲线（第 7 章）看状态，压测（卷 3 第 15 章）测上限，HPA 把两者接成一个自动闭环：

```mermaid
flowchart LR
    A["ab 压测<br/>流量打上去"] -->|"平均 CPU 越过 70%"| B["HPA 对表<br/>改 replicas"]
    B -->|"Deployment 控制循环<br/>补齐副本"| C["分母变大<br/>单份压力摊薄"]
    C -->|"TARGETS 回落<br/>低于阈值"| D["冷静期后<br/>分批缩回"]
```

### 15.2.4 缩容的冷静期，与另外两个「A」

**缩容为什么慢半拍？**——默认有约 5 分钟的**缩容冷静期（scale-down stabilization，等指标冷下来再动手的缓冲窗口）**：流量抖动是常态，若 CPU 偶尔降 10 秒就立刻砍副本，下一秒洪峰回来就是「缩了又扩」的翻烧饼，用户看见的就是一阵阵超时。宁可多付几分钟的冗余，不赌流量的脾气——这条「慢缩快扩」的偏心，和卷 2 第 9 章「回滚永远比修复快」是同一种工程直觉：**往安全的方向偏**。

HPA 之外还有两位同姓的兄弟，各一句话认个脸：

- **VPA（Vertical Pod Autoscaler，纵向自动扩缩器）**——不加人手，给现有 Pod 自动调大 CPU/内存的 requests（「每人加力气」）；它调整时要重启 Pod，所以常与 HPA 配合管不同维度，而不是互替；
- **CA（Cluster Autoscaler，节点自动扩缩器）**——Pod 层弹不动了（节点满了，新 Pod Pending），它自动往集群里加机器；闲下来再撤机器。HPA 管到「Pod 数」，CA 管到「机器数」——两层弹性各守一段，合起来才是第 9 章 9.2.2 那句「往集群里加东西」的完全体。

把扩缩容的一族收进一张表，各归各位：

| 手段 | 动的是什么 | 谁触发 | 本卷哪里见过 |
| --- | --- | --- | --- |
| `kubectl scale` | 副本数 | 人（改完就生效） | 第 14 章 14.8 对照表 |
| HPA | 副本数 | 指标（CPU 越线） | 本章 |
| VPA | 单个 Pod 的 requests/limits | 指标（调整需重启 Pod） | 本章一句带过 |
| CA | 节点（机器）数量 | Pod 调度不出去 | 本章一句带过 |

读表的另一面也别丢：**四行手段没有一行能替代容量规划**——HPA 的 maxReplicas 定多少、CA 扩机器的钱包上限定多少，依据都还是卷 3 第 15 章那套「压测定上限 + 留余量」的算术。**弹性解决「来不及」，压测解决「够不够」**，两件事一起做，洪峰才真的不慌。

学习集群到此止步即可——kind 单节点，CA 无处可弹；VPA 知道有它，面试能聊两句，比装一遍更重要。

> **SRE 贴士**：给学习集群做压测，`-c` 别超过 60——book 一台 8G 小机器，control plane 和你的 WordPress 挤在一起，并发太大不是「测出上限」而是「把实验桌掀了」（control plane 卡死，kubectl 都没响应）。卷 3 第 15 章的压测纪律原样适用：**从低并发起步，台阶式往上加，盯住延迟拐点而不是蛮压**。

> **警告**：压测永远只打**自己的实验目标**。对任何不属于你的服务（别人的网站、公司生产集群、云上的托管服务）发起 ab 压测，性质是流量攻击，不是练习——卷 3 第 15 章立过的红线，弹性实验这里原样有效，而且本章的靶子自己会扩容，更别拿它对着不该打的地址。

<br />

## 15.3 Helm：K8s 的包管理器

**这一节解决什么问题：第二个项目还要手抄五份 YAML 吗？——不必。请出 Helm，把「一套应用的全套 YAML」打包成一条命令的事，就像当年 apt 之于 Debian。**

### 15.3.1 为什么需要它：第 14 章那五份 YAML 的遭遇

回想第 14 章的部署流程：写 wp-db.yaml、写 wp-web.yaml、敲 Secret 命令、逐个 apply、逐个验收——这套动作做一遍是学习，每来一个新应用都做一遍就是苦役。更要命的是「改参数」：想把 WordPress 的存储从 1Gi 改成 5Gi，你得翻出 YAML 找到那一行；想换个镜像版本，又得小心别碰坏旁边缩进。**YAML 是给机器看的精确文本，不是给人挑参数的货架。**

解法的思路你在卷 1 第 10 章早就用过：Debian 上装 nginx，没人去官网下载源码、编译、排依赖——`apt install nginx` 一条命令，参数（装哪个版本、要不要推荐包）用 flag 定制。**Helm（K8s 的事实标准包管理器）** 就是 K8s 世界的 apt：它把「一个应用跑起来所需的全套 YAML」打包成**chart（舵图，Helm 的安装包格式）**，你一条命令安装，应用该有的 Deployment、Service、PVC 一起到位；想定制，也不用改模板，传几个参数就行。

类比沿用港口线：第 14 章你是「自己画图纸搬家具」；Helm 是「整装家具城」——人家把一套房间的全套图纸（chart）画好卖给你，附带一张**参数清单**（装几件、什么颜色、多大尺寸），你只挑参数，图纸由家具城维护。装完不合适还能整单退换（rollback）——这条等会儿实测。

既然是「apt 类比」，把两边的命令摆在一起认亲，卷 1 第 10 章的手感直接平移：

| 你在 Debian 上（卷 1 第 10 章） | 你在 K8s 上（本章） | 干同一件事 |
| --- | --- | --- |
| `apt update` | `helm repo update` | 刷新应用商店的货架目录 |
| `apt search 关键词` | `helm search repo 关键词` | 逛商店找货 |
| `apt install nginx` | `helm install 名字 源/chart` | 一条命令装好全套 |
| 装时的 debconf 问答 | `--set 参数=值` | 定制安装选项 |
| `apt remove` | `helm uninstall` | 整包卸载 |
| dpkg 的版本记录 | REVISION 账 | 变更留痕，支持回退 |

读表的方法还是那句话：**概念你全都有，只是换了拼写**——会 apt 的人学 Helm，学的不是新思想，是新方言。

### 15.3.2 chart 结构一瞥

先装 Helm 本体（一条官方脚本命令，与卷 1 装 kind 的路数相同）：

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

```text
helm installed into /usr/local/bin/helm
Run 'helm --help' to see the command list.
```

（示例输出，你的环境会略有不同：`helm version` 能出版本号即装好。）

<!-- TODO-VERIFY: get-helm-3 官方脚本安装 helm -->

拆开一个 chart 看内部，三个部件三句话：

```text
mychart/
├── Chart.yaml        # 应用的身份证：叫什么、什么版本、维护者是谁
├── values.yaml       # 参数清单：所有可调项与默认值（ replicas、存储大小、镜像 tag……）
└── templates/        # YAML 模板：真正的 Deployment/Service 全在这，可调处挖了占位符
```

读法一句话：**templates 里是「填空题的题目」，values.yaml 里是「参考答案的默认值」，你安装时传的参数是「你自己的答案」**。第 6 章 compose 的 `${}` 插值、第 13 章 ConfigMap 挂载配置——「模板与参数分离」这个思想你已经见过三回了，Helm 只是把它做成了一套工具。

### 15.3.3 从 repo 到运行：四条命令全流程

**仓库（chart repository，chart 的应用商店）** 按 apt 的习惯先登记源。Bitnami（流行度最高的社区 chart 商店之一）几乎收齐了常用应用：

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

```text
"bitnami" has been added to your repositories
```

（示例输出，你的环境会略有不同：源登记成功。）

<!-- TODO-VERIFY: helm repo add bitnami -->

商店里有什么？逛一圈（`head` 截前几行防刷屏）：

```bash
helm search repo bitnami | head -6
```

```text
NAME                             CHART VERSION   APP VERSION   DESCRIPTION
bitnami/airflow                  22.1.3          2.10.4        Apache Airflow is a tool...
bitnami/apisix                   3.4.2           3.11.0        Apache APISIX is a high-performance...
bitnami/common                   2.27.0          2.27.0        A Library Chart for grouping common...
bitnami/concourse                9.5.3           7.11.2        Concourse is a pipeline-based...
bitnami/deepspeed                6.3.4           0.15.1        DeepSpeed is a deep learning...
bitnami/nginx                    18.2.3          1.29.1        NGINX Open Source is a web server...
```

（示例输出，你的环境会略有不同：一个应用一行，CHART VERSION 是包的版本、APP VERSION 是里面装的软件版本——两本版本号，读时别混。）

<!-- TODO-VERIFY: helm search repo bitnami | head -6（应用清单） -->

拿 nginx 练手（体积小，book 的盘养得起）——安装、看 Pods、看 Service，一气呵成：

```bash
helm install my-nginx bitnami/nginx --set service.type=NodePort
kubectl get pods
kubectl get svc
```

```text
NAME: my-nginx
STATUS: deployed
REVISION: 1

NAME                       READY   STATUS    RESTARTS   AGE
my-nginx-b4c8f7d6c-x9qz2   1/1     Running   0          40s

NAME         TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
my-nginx     NodePort   10.96.88.201   <none>        80:31562/TCP   40s
```

（示例输出，你的环境会略有不同：STATUS: deployed 即安装完成；REVISION: 1 是「这是第 1 版配置」的记账，rollback 时按号取货；Service 已是 NodePort，随机分到的宿主端口是 31562。）

<!-- TODO-VERIFY: helm install my-nginx bitnami/nginx --set service.type=NodePort + get pods/svc -->

四条命令对比第 14 章的七份对象：手抄全套 YAML 的活，chart 里早就有人写好、测好、维护着。刚才顺手用了一次**参数定制**：`--set service.type=NodePort` 一条，不改任何文件就把 Service 类型从默认的 ClusterIP 换成了对外开门——第 14 章里这是一行 YAML，货架上它是一个命令行参数。想看这个 chart 还有哪些可调项，`helm show values bitnami/nginx` 把整份「参数清单」翻给你看，翻到哪行改哪行：

```text
replicaCount: 1
service:
  type: ClusterIP
  ports:
    http: 80
resources:
  requests:
    cpu: 100m
```

（示例输出节选，你的环境会略有不同：这份清单就是 values.yaml 的内容——replicaCount、service.type、resources，眼熟吧？**全是第 14 章手写过的那些字段**，只是被整理成了带默认值的货架。）

<!-- TODO-VERIFY: helm show values bitnami/nginx（参数清单节选） -->

### 15.3.4 升级与回滚：rollout undo 的同款思想

改参数后的标准动作是 `helm upgrade`——比如给 nginx 加一个副本：

```bash
helm upgrade my-nginx bitnami/nginx --set service.type=NodePort --set replicaCount=2
```

```text
REVISION: 2
```

（示例输出，你的环境会略有不同：`helm list` 里 REVISION 从 1 变 2——每一次 upgrade 都记一账。）

<!-- TODO-VERIFY: helm upgrade --set replicaCount=2（REVISION 变 2） -->

不满意？整单退回上一版：

```bash
helm rollback my-nginx 1
```

（示例输出，你的环境会略有不同：`Rollback was a success!`——配置回到第 1 版。）

<!-- TODO-VERIFY: helm rollback my-nginx 1 -->

这个「每次变更记一个 REVISION、出事按号回退」的结构，第 11 章的 `kubectl rollout undo`（按 revision 回退 Deployment）已经见过——**思想同款，颗粒度更大**：rollout undo 回退一个 Deployment，helm rollback 回退「整套应用的全部对象」。变更留痕 + 按号回滚，卷 1 第 17 章「变更记录表」的手工纪律，到这里已经长成了系统内置行为。

顺带一句生产习惯：rechart 的版本升级（chart 从 18.2.3 出了 18.3.0）与参数变更，都走同一个 `helm upgrade` 入口，而且**一次只动一类**——升 chart 版就不顺手改参数，改参数就不顺手升版本，出问题才能一眼定位到「是哪次变更」；这条与卷 3 第 14 章「一次只升一类」的升级三原则同源，纪律换了个世界照旧生效。

### 15.3.5 清点与退货：list 与 uninstall

```bash
helm list
helm uninstall my-nginx
```

```text
NAME       NAMESPACE   REVISION   STATUS     CHART          APP VERSION
my-nginx   default     2          deployed   nginx-18.2.3   1.29.1

name: my-nginx deleted
```

（示例输出，你的环境会略有不同：list 清点在装的应用，uninstall 一次退净它名下的全部对象——比逐个 delete 舒服得多。）

<!-- TODO-VERIFY: helm list + helm uninstall my-nginx -->

退干净没有？用 kubectl 复核现场（ Helm 与 kubectl 各管一本账，双账核对是收摊礼仪）：

```bash
kubectl get all --selector=app.kubernetes.io/instance=my-nginx
```

```text
No resources found in default namespace.
```

（示例输出，你的环境会略有不同：`No resources found` 即退干净了。这行 selector 能用，是因为 Helm 装的每个对象都自动贴着 `app.kubernetes.io/instance` 标签——第 14 章「labels 是 K8s 万物的组织方式」的又一实例，Helm 也靠标签认自家家当。）

<!-- TODO-VERIFY: kubectl get all --selector=app.kubernetes.io/instance=my-nginx（No resources found） -->

一句提醒的边界：uninstall 默认会把 chart 声明的数据卷一并处理，各 chart 行为有差异——凡带数据库的 chart（mariadb、postgresql），卸载前先看它的 values 里数据卷的默认策略，别让退货单顺走了数据（第 6 章 down 与 down -v 的老课，换了个世界再上一次）。

> **SRE 贴士**：装任何 chart 之前先干跑两眼：`helm show values bitnami/应用名` 通读参数清单（哪些是默认口令、哪个是存储大小），再用 `helm install 名字 源/应用 --dry-run` 让 Helm 把「将要生成的全套 YAML」渲染出来预览——第 6 章 compose config、第 14 章 apply --dry-run 的同一条礼仪，Helm 版而已。带数据库的 chart，默认口令若藏在 values 里，一定 --set 换掉再装。

> **SRE 贴士**：把 bitnami 之外的两个源也记进笔记本备用：prometheus-community（第 7 章 cAdvisor 想要的「来抓指标的人」将来从这里装）、ingress-nginx（第 12 章正门的官方 chart）。到那天你会发现：本书前面手写的那些 YAML，官方早有 chart 版——手写是知其所以然，chart 是站在答案上起飞，与卷 3 第 14 章 → 第 6 章的关系一模一样。

<br />

## 15.4 云原生地图：CNCF 全景不吓人

**这一节解决什么问题：搜任何一个 K8s 关键词，都会撞见 CNCF 那张几百个 logo 的全景图——不慌。本节给你一套分层记忆法，把全景收进一张表，并且明确告诉你：哪些先学，哪些知道即可。**

先认识组织。**CNCF（Cloud Native Computing Foundation，云原生计算基金会）**——Linux 基金会旗下托管云原生开源项目的机构，Kubernetes 是它的头号项目；它维护的那张「云原生全景图（Landscape）」收集了上千个项目与产品，初次打开的人大多被 logo 密度劝退。**不用劝退，也没人需要记全那张图**——它是行业名录，不是考纲。真正的记忆法是**分层**：整张图其实回答的是有限的几类问题，一类一层。收进一张表，每层配「本书哪里打过照面」：

| 层 | 这层回答什么问题 | 代表项目 | 一行定位 | 本书哪里见过它 |
| --- | --- | --- | --- | --- |
| 运行时 | 谁真正把容器拉起来？ | containerd | 节点里的底层吊机，K8s 经 CRI 调它 | 第 9 章「吊机换牌子，集装箱不变」 |
| 网络 | 容器之间、集群内外怎么通？ | Cilium | 集群网络与网络策略的实现者 | 第 12 章 Service/Ingress 的地基 |
| 存储 | PVC 的「盘」从哪来？ | Rook | 把分布式存储装进集群，供 PVC 兑现 | 第 13 章 PVC 背后的供应者 |
| 可观测 | 系统状态怎么被看见？ | Prometheus + Grafana + OpenTelemetry | 指标抓取、看板绘图、遥测统一标准 | 第 7 章 cAdvisor 的 /metrics「等着被谁抓」——卷 5 主角 |
| 镜像与供应链 | 柜子本身安全吗？ | Trivy | 镜像漏洞扫描，进场安检仪 | 第 8 章 8.5 节亲手装过、扫过 |
| 打包分发 | 一套应用怎么一键复用？ | Helm | K8s 的包管理器 | 本章 15.3 刚装完 |
| GitOps | 谁保证集群和仓库一致？ | Argo CD | git 仓库即期望状态，漂移自动纠回 | 第 9 章声明式思想的终局形态 |
| 服务网格 | 服务间流量谁细管？ | Istio | 旁路管家：加密、重试、灰度下沉到基础设施 | 第 12 章流量之门的「豪华后续」 |

表的读法：**竖着读「这层回答什么问题」列——以后遇到任何新项目，先问「它属于哪层、替我回答了什么问题」，再决定要不要深究**。问题域是稳定的，项目名字是流动的（每层都有多个竞品），记住问题域的人不怕换项目。

给这个读法来一次实弹演练。某天同事说「我们把日志管起来，上 Loki 吧」——你按表一走：日志是「可观测」层的子问题（指标、日志、追踪三件事之一），Loki 是这一层里管日志聚合的代表项目之一，于是问题变成「第 7 章的容器日志现在散在哪儿、聚合之后在哪查、谁负责保留多久」——**新名词当场落进你已经有的知识树**，而不是变成一句吓人的黑话。再比如刷到「Kyverno 是集群的策略引擎」，表里没有这一行——正常，全景图上千个项目，一张八行的表只收主干；这时按同一套问题走：「它回答什么问题？」——「集群里什么能装、什么不能装的规则」；「我现在的集群需要吗？」——学习集群不需要。两个回答都有了，收藏，继续走主线。

至于那张原始的全景图（landscape.cncf.io），给你一个逛法：**它是名录不是考纲**——按层筛选、按「毕业/孵化」状态排序，挑自己那层看两眼即可；本书这张八行表，就是从那张大图里按问题域剪出来的骨架。

照面最久的一行多说两句，因为它是下一卷的门：第 7 章你把 cAdvisor 起好，看它吐出满屏 `container_*` 指标，当时说「谁来抓、怎么画、怎么告警，留卷 5」——抓指标的就是 Prometheus，画图的就是 Grafana，卷 5《可观测性》整卷都在讲这一行，外加日志聚合（把散在各容器的日志集中收拢）与链路追踪（一次请求穿过十个服务，在哪一跳慢了）。卷 3 第 8 章「监控与告警」的数据库版思路，到了卷 5 会升级成整套体系的通用版。这一行里还有个名字值得单独认识：**OpenTelemetry（常缩写 OTel，CNCF 的统一遥测标准）**——指标、日志、追踪三件事的数据格式与上报协议，它试图「一套标准走天下」；卷 5 你会把它当正式名词打交道，今天记住「它是可观测层的通用语」即可。服务网格一行同理先留个钩子：Istio 的本质是给每个 Pod 旁边派一个「旁路管家」（行话叫 sidecar，边车），服务的加密、重试、灰度都由边车代办——应用代码一行不改，基础设施把活干了，这是第 12 章「流量之门」的完全体形态，生产上规模够了再请它。

一句收束（也回扣卷 0 的学习方法）：**学不完是常态，先学好主线**——主线就是本书这条：Linux → 网络 → 数据库 → 容器 → 可观测。全景图上的项目，等你的业务真用到那层再深学；没用到时，这张表就是「知道它们在哪」的全部义务。

如果非要给「往后自学哪层」排个优先序，按「离你手头工作多近」排：

- **可观测层先学**——卷 5 主线，任何岗位、任何规模都用得上；
- **打包与 GitOps 其次**——Helm 本章已入门，Argo CD 等你进团队管着几套集群时正好接上；
- **服务网格、Rook 这类重型层殿后**——它们解决的是「规模大到一定程度才出现」的问题，学习阶段装它们纯属给自己加戏。

> **警告**：别陷入「追新循环」——全景图每月都有新 logo，教程圈每月都有「XX 要取代 K8s」。判断要不要学一个新东西，用第 9 章 9.1 的老标尺：**它替我回答了什么问题？我现在有没有这个问题？**没有问题就先收藏这张地图，把手头的主线练到能上岗——工具可以过时，问题域和排查思路不会。

<br />

## 15.5 下一步路线图：从本书到上岗

**这一节解决什么问题：全书正文到此收束。合上书之后呢？——三步路线：考证、上手真集群、进入下一卷。**

**考证一句**：想给简历加一个行业认可的凭证，**CKA（Certified Kubernetes Administrator，K8s 管理员认证）** 是本卷最顺路的下一步——全场上机实操（真集群里排障、部署），考的正是第 10–14 章练的这些动作；本书的实操量基本覆盖它的考纲，差的只是熟练度。它的考纲组成照着本书对号就懂：集群搭建与升级（第 10 章）、工作负载与调度（第 11 章）、存储（第 13 章）、网络与 Service（第 12 章）、排障（贯穿全卷的 describe/events/logs 链）——**认证考的不是背诵，是「给你一个坏集群，几分钟能修好」**，这正是练习 2 那种排障实战的日常。

**生产集群一句**：真要伺候生产，别从零搭集群起步——回到第 9 章 9.5 的三条路，生产正解是第三条：**从云厂商托管集群起步**（EKS/AKS/GKE 这类，控制平面厂商替你养，你从「部署应用」那一层开始上手），把 kind 里练熟的动作原样搬上去；自建集群的运维账（etcd 备份、证书轮换、版本升级）是另一个量级的活，等你接管了再说。kind 与托管的分工收一张小表：

| | kind（第 10 章起） | 托管集群（生产起步） |
| --- | --- | --- |
| 控制平面谁养 | 全挤在一只容器里，你养 | 厂商养（etcd、证书、升级全包） |
| 你练什么 | 全套动作从零彩排 | 部署应用与运维业务 |
| 成本 | 0 元，吃自己机器 | 按量计费，几分钱一分钟起 |
| 角色 | 彩排舞台 | 正式剧场 |

**下一卷预告**：卷 5《可观测性》接走本章没讲完的那一层，三样东西各就各位：

- **Prometheus 指标**——第 7 章 cAdvisor 吐出的 `container_*` 满屏数字，谁来抓、存多久、怎么画成图、什么时候该告警；
- **日志聚合**——第 7 章里「散在各容器里」的日志，怎么集中收拢、统一检索，不再逐个容器翻；
- **链路追踪**——一次请求穿过网关、应用、数据库，慢在哪一跳，给每次请求发一张「旅程单」。

卷 2 讲过黑盒（拨测「活着没有」）、卷 3 第 8 章、卷 4 第 7 章各讲过自己领域的白盒水位，卷 5 把「被看见」这件事做成体系——**从「出了事会修」到「没出事就知道」，SRE 与修理工的分水岭就在这一卷**。

<br />

## 15.6 全书六卷旅程：从「会敲命令」到「守住生产」

**这一节解决什么问题：七个卷、近百个章节，散珠子怎么串成一条线？——收尾一段旅程图，也回答「我到底学了什么」这个问题。**

```mermaid
flowchart LR
    A["卷 0<br/>心法与地图"] -->|"学会怎么学"| B["卷 1<br/>Linux 地基"]
    B -->|"机器能用了"| C["卷 2<br/>网络与服务"]
    C -->|"数据住进库"| D["卷 3<br/>数据库与中间件"]
    D -->|"服务装进柜子"| E["卷 4<br/>容器与 K8s"]
    E -->|"系统被看见"| F["卷 5<br/>可观测性"]
    F -->|"全部合龙"| G["卷 6<br/>生产实战"]
```

每一卷各塞给你一件「走得动的东西」，串起来正好是一条岗位能力的成长线：

| 卷 | 一句话 | 你从它带走的实物 |
| --- | --- | --- |
| 卷 0 心法 | 学习方法、SLA 语言、全局地图 | 一套「三问、交付物、复述」的自学机制 |
| 卷 1 Linux | 文件、权限、进程、systemd、Shell | 一台亲手装好、加固、能自愈的机器 |
| 卷 2 网络 | TCP/IP、DNS、nginx、HTTPS | 一条「敲下网址到看见页面」的完整链路 |
| 卷 3 数据库 | SQL、MariaDB、备份、压测 | 一个有账本、有备份、测过容量的业务系统 |
| 卷 4 容器 | Docker、Compose、K8s、HPA | 从 30 分钟重建到 1 分钟重建的整套手艺 |
| 卷 5 可观测 | 指标、日志、追踪、告警 | 一双「系统状态尽收眼底」的眼睛 |
| 卷 6 实战 | 综合项目、流程、协同 | 把前六卷拧成一部的真实上线经验 |

从头读一遍这张表的左列，再用一句话向别人复述整条线：**卷 1–2 让你会敲命令，卷 3 让命令有了数据，卷 4 让数据与服务装进标准柜子、交给调度塔，卷 5 让这一切被看见，卷 6 把所有零件拧成一台真正守住生产的系统**。起点是「在终端里敲下第一条 ls」，终点是「凌晨三点告警响起时，你有清单、有手感、有备份、有兜底」——从「会敲命令」到「守住生产」，这条路你已经走完了三分之二以上。

合卷之前，留一个「六问自检」当总验收——每问都能用一章的实物作答，才算真走完了：

1. 一台裸机到你手里，多久能变成加固好的服务器？（卷 1）
2. 用户说「网站打不开」，你的定位链第一站查什么？（卷 2）
3. 半夜收到「磁盘将满」告警，数据救不救得回来？（卷 3）
4. 「重建一台一模一样的机器」你要几分钟？（卷 4）
5. 洪峰来了，谁去加人手？（本章）
6. 系统此刻健康吗？——你能拿出数字，还是只能「感觉还行」？（卷 5，下一站）

六问之外，还有三件**不分卷、全程通用的传家宝**，值得在合卷时单独打包：

- **交付物思维**——每卷都以「手里多了什么」验收，不说「差不多会了」（卷 0 立的规矩，五卷共 30 余件实物）；
- **先备份，再动手**——从卷 3 第 4 章到本章的 PVC，凡数据皆留退路（每卷总装章都复验过这条）；
- **先彩排，后落地**——book 上把动作练熟，生产环境照清单正式实施（卷 2 起，四卷同款作业纪律）。

> **SRE 贴士**：把这张旅程表誊进你的运维笔记首页，每学完一卷在对应行打个勾并写上日期——它会变成你简历之外最诚实的成长档案。附录与排障笔记同理：卷 2 附录 B 的 30 坑、本卷附录 B 的容器 30 坑，往后每踩一个新坑就补一条——这摞笔记六卷之后，比任何证书都更像「你」。

<br />

## 15.7 本章小结

- 收官前的两个缺口：手抄 YAML 的重复（Helm 来治）与扩容靠人盯（HPA 来治）；三道菜——HPA、Helm、云原生地图，外加一张全书旅程图。
- HPA 三参数一句话记牢：minReplicas 是底线、maxReplicas 是天花板、averageUtilization: 70 是「平均 CPU 忙过七成就加人手，闲下来再撤」；70% 的灵魂是留三成余量，与错误预算、水位线同族。
- HPA 的眼睛是 metrics-server（kind 要单独装）；它算百分比的分母是 resources.requests——第 14 章埋的那两行 requests 不是装饰。
- HPA 也是一本期望状态账：它只改 replicas 字段，「补齐」交给 Deployment 的控制循环——两个控制循环接力。
- 压测触发扩容的完整一幕：ab 把平均 CPU 顶过阈值 → REPLICAS 从 1 爬到 4 → 停测后按约 5 分钟的缩容冷静期分批回落；「慢缩快扩」与「回滚比修复快」是同一种工程直觉。
- VPA 纵向加力、CA 节点层加机器——两层弹性与 HPA 各守一段；学习集群知道有它们即可。
- Helm 是 K8s 的 apt：chart 是安装包（Chart.yaml 身份证 / values.yaml 参数清单 / templates 填空模板），repo add → install → get pods/svc 四条命令复用别人写好的全套 YAML；--set 定制、upgrade 记 REVISION、rollback 按号回退（rollout undo 的整套版）、list/uninstall 清点退货。
- CNCF 全景不背 logo，背「层」：运行时、网络、存储、可观测、供应链、打包、GitOps、服务网格，每层记一个代表项目与「本书哪里见过它」；学不完是常态，先学好主线。
- 路线图三步：CKA 给简历背书、生产从托管集群起步（第 9 章三条路的第三条）、卷 5《可观测性》接走 Prometheus/日志聚合/链路追踪的全部伏笔。
- 全书六卷一条线：卷 0 心法 → 卷 1 Linux → 卷 2 网络 → 卷 3 数据库 → 卷 4 容器 → 卷 5 可观测 → 卷 6 实战——从「会敲命令」到「守住生产」；三件传家宝全程通用：交付物思维、先备份再动手、先彩排后落地。

## 15.8 动手练习

1. **动手（弹性收官）**：在第 14 章的 wp 项目上完成 15.2 全流程——装 metrics-server、写 wp-hpa.yaml、ab 压测、`get hpa -w` 全程录下 REPLICAS 的爬升与回落。把九行观测账（或你自己采到的）与当时的 ab 结果一起贴进实验笔记，并用一句话回答：为什么回落用了 20 多分钟，而扩容只用了几十秒？（提示：15.2.4。）
2. **动手（Helm 全流程）**：按 15.3 把 Helm 装好、加 bitnami 源、`--dry-run` 预览后安装一个 nginx chart，用 `--set replicaCount=2` 升级一次再 `rollback` 回去，最后 uninstall 清场。全程对照第 14 章的手写 YAML，在笔记里写一句「helm install 替我省了哪些 YAML、哪些 YAML 它没替我省（比如 Secret 的值还是得自己给）」。
3. **收尾作业（把地图变成自己的）**：从 15.4 的表里挑一层你最感兴趣（或你招聘启事里最常见）的层，搜索它的代表项目，写 5 行使用笔记：它解决什么问题、装一下试试的成本多大、和你已学的哪一章衔接、你现在需要它吗、什么时候你会需要它。这是全书最后一次动手练习——给自己的集群装一个 Helm 应用并把这 5 行笔记写完，本卷才算真正合上。
