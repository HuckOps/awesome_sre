---
title: "第 11 章 Pod 与 Deployment：让自愈成为默认"
sidebarTitle: "第 11 章 Pod 与 Deployment"
---

# 第 11 章 Pod 与 Deployment：让自愈成为默认

> 第 10 章末尾那只手搓的 nginx Pod，delete 之后只留下一句 No resources found——它是一只烟花，好看、响过、没了。本章给烟花装上「引信以外的全部机制」：认识 Pod 这个最小调度单元，把 YAML 写成验收单，再请出本章主角 Deployment——从今天起，容器崩了有人补、Pod 误删有人拉、版本升级自己滚。**自愈不再是你要操心的事，而是系统的默认行为**。

> **本章目标**
> - 能讲清 Pod 是什么、为什么 K8s 不直接管容器。
> - 会写最小 Pod YAML 与 Deployment YAML，并逐行说出每个字段管什么。
> - 能用 scale 扩缩容、亲手验证「删 Pod 秒回」的自愈，并与单机自愈对齐成一张表。
> - 能走通 set image → rollout status → rollout undo 的滚动发布与回滚全流程。
> - 能用 describe + logs 处置 CrashLoopBackOff 与 ImagePullBackOff，并避开 selector 对不上的经典坑。

<br />

## 11.1 从烟花到期望状态：Pod 是什么

**这一节解决什么问题：手搓的 Pod 为什么靠不住？「最小调度单元」到底是什么单位？——把 Pod 的定义与动机一次立正，后面所有对象都踩在它肩上。**

### 11.1.1 烟花的宿命与期望状态的救赎

这一节解决一个问题：第 10 章那只 nginx Pod，为什么删了就是没了？

复盘一下它的出身：`kubectl run` 是一锤子买卖——你说「起」，它就起；账本里只记了一笔实际状态，**没有记「应该存在」**。于是任何风吹草动都由它自己去扛：容器崩了，kubelet 会按重启策略拉起容器（这个有）；但节点宕机没人把它搬走，你手滑 delete 没人补——10.4.4 那句冷冰冰的 `No resources found in default namespace.` 就是全部回应。

生产世界的常态恰好相反：Pod 的死是**日程内的常态**——节点要内核升级、内存超了 OOM killer 动手、发布要换镜像、值班手滑。单机思维是「怕它死，死了人到场」；集群思维是「它反正会死，死了系统自己补」。这正是 9.4.1 期望状态概念的落地现场：**把「要什么」写成文本交出去，生死交给控制循环**。本章的全部动作，就是把第 10 章的烟花升级成「有期望状态的正式工」——它叫 Deployment，主角登场前，先认清它管的单位：Pod。

### 11.1.2 Pod：最小调度单元

这一节解决一个问题：Pod 到底是什么？为什么 K8s 的账本记它、不记容器？

**Pod（最小调度单元——K8s 调度、对账、计数的最小单位）**：一个或多个容器的组合，同生共死——同一台机器、同一个 IP、同一个 localhost、共享存储卷、一起启动一起销毁。最简单的 Pod 只装一个容器（第 10 章的 nginx 就是）；装多个时，常见的搭配是**sidecar（边车容器——与主容器同乘一只 Pod 的辅助容器）**：主容器跑业务，边车收集日志、做本地代理，两者通过 localhost 直连、通过共享卷传文件，像一票货里「主货 + 随货封条」的关系。

港口类比对齐：第 9 章说调度塔管整个港口，但调度塔排班的对象从来不是单只集装箱，而是**一票货**——一票可以只有一件主货，也可以是主货带随货文件；吊装时整票同起同落，拆开了就没法管。Pod 就是这票货的官方单位：

```mermaid
flowchart TB
    subgraph PD["一只 Pod ＝ 一票货"]
        C1["主容器<br/>nginx"]
        C2["sidecar 容器<br/>日志收集（可选）"]
        NET["同一个 IP 与 localhost"]
        VOL["共享的卷"]
    end
    K["调度塔<br/>整票吊装，同生共死"]
    PD ---|"要么整票上船<br/>要么不上"| K
```

读图：Pod 内部的容器像住在同一间房里——互相 localhost 直连、共享卷里的文件；Pod 之外的世界只看到「这票货」一个整体。第 9 章 9.2.1 说副本像「同一个模子倒出来的三胞胎」，现在可以说准了：**倒出来的每一只，都是一票货**。

实战里多容器 Pod 的 YAML 长这样（节选自一个「主容器 + 日志边车」的常见搭配，重点看结构）：

```yaml
spec:
  containers:
    - name: web                      # 主容器：只管跑业务、只管写本地日志
      image: myapp:1.4.2
      volumeMounts:
        - name: logs
          mountPath: /var/log/myapp
    - name: log-sidecar              # 边车：就近收集日志
      image: busybox:1.36
      command: ["sh", "-c", "tail -F /var/log/myapp/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/myapp  # 同一个卷，两个挂载点重合
  volumes:
    - name: logs
      emptyDir: {}
```

读三处就够：两个容器共享同一个 logs 卷（第 5 章挂卷手法的平移）——主容器往本地写文件，边车 `tail -F` 就近读走；它们互为 localhost，主容器想问边车一句话，`curl localhost` 即可；整票同生共死，调度塔把它们当一个整体搬。sidecar 不是本章考点，但它正是「为什么要一票货」最直观的答案——**若拆成两只独立 Pod，共享卷与 localhost 全部失效**，所以 K8s 必须发明一个比容器大一层的单位。

### 11.1.3 为什么 K8s 不直接管容器

这一节解决一个问题：多一层 Pod 不是多一层复杂度吗？为什么不让控制循环直接对容器对账？

三个理由，一个比一个硬：

1. **调度需要原子单位。**派单员挑泊位时，面对的必须是一个不可拆分的整体：一票货要么整票上船、要么不上。直接管容器，「半票在 A 船、半票在 B 船」的中间态无法处理——而主容器与边车拆到两台机器，共享 localhost 的设计立刻作废；
2. **对账需要对账对象。**控制循环的世界观是「期望状态 vs 实际状态」（9.4.1），账本上得有一个能被声明的「东西」。声明「3 个副本」，数的是 3 只 Pod——整数清晰；散装容器的组合状态写不进验收单，也进不了 etcd 台账；
3. **多容器协同有天然边界。**共享网络与存储的容器，本来就是一个「逻辑主机」——第 1 章说 Docker 管「一只箱子怎么造」，K8s 管「一万只箱子怎么摆」，中间缺的正是「一票货」这个单位，Pod 把它补上了。

一句话收拢：**容器是单机概念，Pod 是集群概念**——Pod 给了容器一副「机器无关」的骨架，从此容器可以被整票调度、整票搬迁、整票重建。这也顺手解释了一个排障常识：Pod 里两个容器互相访问用 `localhost:端口`，不是各自找 IP——它们共享一张网卡（第 5 章的网络知识在集群里换了个住处）。

<br />

## 11.2 YAML 初体验：把期望写成验收单

**这一节解决什么问题：期望状态用什么写、怎么交？——从最小 Pod YAML 逐行读起，把 apply 与 run 的分水岭一次划清。**

### 11.2.1 最小 Pod YAML 逐行读

这一节解决一个问题：9.4.4 见过一眼 Deployment 的 YAML，现在从最简单的 Pod 写起——每个字段各管什么？

```yaml
apiVersion: v1
kind: Pod                     # 对象类型：Pod（11.3 换主角）
metadata:
  name: nginx-manual          # 这本账的名字（get pods 里的 NAME）
  labels:
    app: nginx-manual         # 货签：给 selector 认（11.3.2 重点）
spec:                         # ——期望状态从这里开始（9.4.4 的 spec 段）
  containers:
    - name: web               # 容器名（Pod 内唯一即可）
      image: nginx:1.26-alpine
      ports:
        - containerPort: 80   # 声明用途；对外转发靠第 12 章的 Service
```

逐行读五处就够：

1. **apiVersion**——这本账挂在哪个「柜子」：v1 是核心对象柜（Pod、第 13 章的 ConfigMap/Secret 都在这里），apps/v1 是工作负载柜（Deployment）——抄错柜号，前台收单就打回；
2. **kind**——对象类型，账本里立哪一种账；
3. **metadata**——名字与货签，账本检索靠它；
4. **spec**——期望状态本体，「改这里就是改世界」（9.4.4 原话）；
5. **containers**——往下看全是第 6 章的老朋友：image、ports 与 compose 的 services 段同构平移，新面孔只有上面四行「账本头」。

交单与验证（两条命令一次看全幂等）：

```bash
kubectl apply -f nginx-manual.yaml
kubectl apply -f nginx-manual.yaml
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
pod/nginx-manual created
pod/nginx-manual unchanged
NAME            READY   STATUS    RESTARTS   AGE
nginx-manual    1/1     Running   0          30s
```

<!-- TODO-VERIFY: apply nginx-manual.yaml 两次（created / unchanged）与 get pods -->

输出怎么读：第一次 created（立账）、第二次 **unchanged**（对表无差，什么都不做）——同一份文件重跑结果一致，这正是 9.4.3 说过的**幂等**，此刻有了活体演示。对照第 10 章：`kubectl run nginx` 再敲一遍会直接报错「已存在」——命令式不容重复，声明式欢迎重放。

### 11.2.2 apply -f vs run：同一把钥匙第二扇门

这一节解决一个问题：apply 与 run 的差别，到底是不是「多打一个文件」那么简单？

把两条路收进一张表：

| | kubectl run（命令式） | kubectl apply -f（声明式） |
| --- | --- | --- |
| 表达的是 | 一步操作：「给我起一只」 | 一张验收单：「世界的这一角长这样」 |
| 重跑结果 | 报错已存在 | unchanged，幂等 |
| 进版本库 | 敲过即散，终端历史里翻 | 天然是文本，git 伺候 |
| 出了错 | 手动反着敲 | 改 YAML 重新 apply |
| 卷 2 第 13 章的亲戚 | 手工逐条敲命令 | playbook 的 state 声明 |

这张表的最后一行就是全部深意——**你已经在卷 2 第 13 章开过这扇门**。Ansible 的 playbook 声明「nginx 处于已安装、服务运行中」，K8s 的 YAML 声明「demo-web 要 2 个副本、1.26 镜像」；执行时都是「先对表现状、按差量动手、重跑结果一致」。9.4.3 说的「同一把钥匙开第二扇门」，敲下第一个 apply 的这一刻正式兑现：**声明式不是 K8s 发明的新思想，是你已经练过的老功夫换了更大的舞台**。

由此得到本章的姿势基线：**本卷起，正路只有一条——改 YAML、apply、看输出**；run、create 这类命令式命令降级为「临时试验用」。临时试验当然有价值（第 10 章全靠它），但凡是打算「多活几天」的东西，一律落成文件进 git——期望状态是文本，文本就能 review、能回滚、能重建，这是 9.4.1 讲过的集群时代红利，从今天起开始兑现。

> **警告**：`kubectl edit` 可以现场改台账里的期望状态，实验集群应急很顺手——但**它的改动不进 git，且会被下一次 apply 静默覆盖**：你 edit 的「紧急修复」，三个月后被谁的一条 apply 悄悄抹掉，就是一次查无实据的漂移（卷 2 第 13 章批判过的配置漂移，在账本层重演）。生产的正路永远是改文件、走 review、apply；edit 只属于「先救火、事后补票」——票要真的补。

<br />

## 11.3 Deployment：副本组的经理

**这一节解决什么问题：裸 Pod 缺了「期望」这道魂——补上它的对象叫 Deployment，本章主角。它怎么声明、怎么认人、怎么扩缩？**

### 11.3.1 为什么需要 Deployment

这一节解决一个问题：Pod 有了期望状态（YAML）还不够吗？为什么要再包一层？

用 11.1.1 的清单对裸 Pod 审计，还剩两个缺口：

1. **挂了没人拉起。**裸 Pod 的 YAML 是「一只 Pod 的验收单」——节点宕机，这只 Pod 不会在别的节点重建；手滑 delete，也不会有谁补一只（9.4.2 的实验用的是带 Deployment 的副本，你第 10 章的 run 没有）。缺的是「**要 N 只**」这个数字的账；
2. **升级要人肉。**改裸 Pod 的镜像要删旧起新——中间有断流窗口，新的一只起不来旧的已经没了，退无可退。缺的是「**分批换、健康才继续**」的发布机制。

补上这两个缺口的分工是一套两级架构：

```mermaid
flowchart TB
    D["Deployment<br/>经理：管版本更替与副本数"] --> RS["ReplicaSet<br/>账房：管 N 只相同 Pod 的对账"]
    RS --> P1["Pod 1"]
    RS --> P2["Pod 2"]
```

读图：**ReplicaSet（副本集——具体对「N 只相同 Pod」对账的控制器）**是账房：它认准一种 Pod 模板，循环对表「期望 N、实际几」，缺了补、多了收——第 9 章 9.4.2 那个「删了又冒出来」的实验，执行者就是它。**Deployment 是经理**：管「用哪个模板、要几只」，平时把数字抄给账房；发布时**开一间新账房**（新模板对应新 ReplicaSet）、新旧账房交接，滚完了旧账房清零留档（回滚还能用）。这也提前解开了 get pods 名字的谜：`demo-web-7d9f8b6c5-2xkqz` 三段式，中段那串随机字符就是账房的编号——同一间账房复印的 Pod 中段相同（9.2.1 的「三胞胎」同姓氏，讲的正是这个）。

### 11.3.2 Deployment YAML 逐行读：标签是找东西的机制

这一节解决一个问题：经理的验收单长什么样？——重点看标签与选择器，K8s 全系统的「找东西」机制就在这几行里。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
  labels:
    app: demo-web
spec:
  replicas: 2                 # 期望几只
  selector:                   # 账房认人的规则
    matchLabels:
      app: demo-web           # ——必须与 template.labels 逐字一致
  template:                   # Pod 模板：账房复印用的验收单
    metadata:
      labels:
        app: demo-web         # 每只 Pod 出厂贴的货签
    spec:                     # ——下面整段就是 11.2.1 的 Pod YAML
      containers:
        - name: web
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
```

逐行读四个重点：

1. **replicas: 2**——「要 N 只」的数字，扩缩容就是改它（9.2.2「扩缩改数字」的落点）；
2. **selector.matchLabels**——账房的认人规则：见到贴着这些货签的 Pod 就收编对账；
3. **template**——嵌进来的一整份 Pod YAML（11.2.1 学的那份，原样成了模板字段）：账房照着它复印，每只新 Pod 出厂就贴好 template 里的 labels；
4. **labels/selector 的三方关系**——selector 说「我找 app: demo-web」，template 说「我的孩子都贴 app: demo-web」，两边逐字对上，账房才认得出自己的娃。

港口类比把这件事说透：**label 是货签（唛头），selector 是分拣员按签找货**——港口里每只集装箱都贴着标记，分拣员不数箱子、只认标记归堆。K8s 里这套「贴标签、按标签找」是万能机制：Deployment 靠它认 Pod（本节），第 12 章的 Service 靠它找后端，排障时 `kubectl get pods -l app=demo-web` 靠它过滤（9.4.4 埋的伏笔全部兑现）。辅助理解也可以想成快递分拣按面单码归堆——只是注意，这里的码是**你自己定义、自己保持一致**的，没有系统替你校验语义。

> **SRE 贴士**：标签纪律从第一份 YAML 立起来：`app`（叫什么）+ `env`（哪个环境）+ 建议加 `version`（哪个版本），三件套足够入门；值用小写、连字符，别用随机串——标签是整个集群的「找东西坐标系」，今天打错的每一个值，都是明天 `get pods -l` 查无此人、11.6.3 那种经典坑的伏笔。

### 11.3.3 apply 与 scale：前后 get pods 对照

这一节解决一个问题：交单之后账房怎么开工？扩缩容真的是「改一个数字」吗？

```bash
kubectl apply -f demo-web.yaml
kubectl get deployments
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web created
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
demo-web   2/2     2            2           40s
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-2xkqz   1/1     Running   0          40s
demo-web-7d9f8b6c5-8hztp   1/1     Running   0          40s
```

<!-- TODO-VERIFY: apply demo-web.yaml 与 get deployments/get pods -->

读法：deployments 表的 READY 2/2——「就绪 2 只 / 期望 2 只」，控制循环对完表、没差量；UP-TO-DATE 是「已用上最新模板」的只数（11.5 滚动时盯它）；AVAILABLE 是「可接客」的只数。pods 表里两只 Pod 中段同号（同一账房），名字回扣 9.2.1 的三胞胎示例。扩容：

```bash
kubectl scale deployment/demo-web --replicas=5
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web scaled
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-2xkqz   1/1     Running   0          3m
demo-web-7d9f8b6c5-8hztp   1/1     Running   0          3m
demo-web-7d9f8b6c5-tq6vn   1/1     Running   0          40s
demo-web-7d9f8b6c5-p4wrm   1/1     Running   0          40s
demo-web-7d9f8b6c5-q7m2d   1/1     Running   0          40s
```

<!-- TODO-VERIFY: scale --replicas=5 与 get pods 对照 -->

读法：一条命令，三只新 Pod 在 40 秒内陆续上岗——9.2.2 说的「扩容以秒计」兑现。注意 scale 改的正是 spec.replicas 这笔期望（它只是「改期望」的快捷方式），账房对表发现差 3 只、补 3 只，控制循环的老套路，没有新魔法。顺手兑现 9.4.4 埋的过滤伏笔——按货签找东西：

```bash
kubectl get pods -l app=demo-web
```

示例输出（你的环境会略有不同）：

```text
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-2xkqz   1/1     Running   0          4m
...（共 5 行，只此一个服务的副本）...
```

<!-- TODO-VERIFY: get pods -l app=demo-web（标签过滤） -->

读法：`-l` 即按标签筛选——对象多了以后，这条是「先按货签归堆、再看明细」的标准起手式；11.6.3 排障三查里也用它做货签实名核对。

<br />

## 11.4 自愈演示：高潮一

**这一节解决什么问题：亲手删掉一只 Pod，亲眼看它在几秒内死而复生——并把单机自愈与集群自愈对齐成一张表，看清「管辖权」的边界。**

### 11.4.1 手删一个 Pod，ReplicaSet 秒拉新

这一节解决一个问题：9.4.2 预告的实验，此刻亲手做。

```bash
kubectl delete pod demo-web-7d9f8b6c5-2xkqz
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
pod "demo-web-7d9f8b6c5-2xkqz" deleted
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-8hztp    1/1     Running   0          6m
demo-web-7d9f8b6c5-tq6vn    1/1     Running   1          3m
demo-web-7d9f8b6c5-p4wrm    1/1     Running   0          3m
demo-web-7d9f8b6c5-q7m2d    1/1     Running   0          3m
demo-web-7d9f8b6c5-n4r8w    1/1     Running   0          8s
```

<!-- TODO-VERIFY: delete pod 后 get pods（新编号 AGE 8s） -->

逐点读这份「案发现场」：被删的 `2xkqz` 没了；`n4r8w` 只有 8 秒——它就是账房发现「期望 5、实际 4」之后补上的那只，**从删除到补齐只隔着一次对表周期**；而它不知道也不关心你为什么删——手滑和演练待遇一样（9.4.2 的「不问情由」原样复现）。再用 RESTARTS 列分清两种「新生」：`tq6vn` 的 RESTARTS 是 1，容器在 Pod **里面**崩过一次、被 kubelet 原地拉起，Pod 名字没变；`n4r8w` 则是整只 Pod 被换新，名字全新。**容器内崩 = 同名重启（RESTARTS+1），整只没 = 换名重建（AGE 归零）**——这两列从此就是你判断「病在容器层还是副本层」的第一线索。

> **SRE 贴士**：生产 vs 实验室的分寸拿捏：删 Pod 练自愈，请在 kind 里练个够；生产集群上「试试自愈灵不灵」的手，永远先放在 YAML 与监控上——真要演练，走的是预先报备的混沌工程流程，不是随手 delete。另外动手前先 `kubectl get pod 名字` 看它「有没有主」（归属哪个 Deployment/ReplicaSet）：有主的删了会回，无主的（第 10 章那种）删了就是永别——**先确认对象归属，再按回车**，这半秒钟比事后道歉便宜。

### 11.4.2 单机与集群：两级自愈对齐

这一节解决一个问题：这套自愈眼熟吗？——应该眼熟，卷 1 第 13 章你已经用过它的单机版。

把一路走来遇到的所有自愈对齐成一张表：

| 故障 | 第一反应 | 管辖范围 | 出处 |
| --- | --- | --- | --- |
| 进程崩了 | systemd Restart=always | 本机 | 卷 1 第 13 章 |
| 容器崩了 | restart: always / kubelet | 本机 | 第 6 章 / 本章 |
| Pod 整只没了（误删、节点宕机） | ReplicaSet 对表补齐 | 全集群 | 本节 |

读表的要点在「管辖范围」一列：systemd 与 restart: always 都是**单机户口**——机器没了，一切归零；ReplicaSet 的户口在全集群——节点宕机，它名下的 Pod 集体补到活着的节点上。四级自愈（进程/容器/副本/机器迁移）各管一层、层层兜底，这正是 9.1.1 那张天花板表格的完整答案：K8s 补的从来不是「容器崩了没人拉」（那早就有了），而是「**机器没了还有人有账**」。

边界也划清楚：自愈的前提是期望还在。你删的是一只 Pod，账房补一只；但如果你 `kubectl delete deployment demo-web`，删掉的是**期望本身**——账房解散，它名下的 Pod 随之清场，一切都真没了。这和第 10 章的烟花是同一条原理的两面：**没有期望，就没有自愈**。

### 11.4.3 缩容：5 到 2

这一节解决一个问题：流量退潮了，怎么把多养的三只收回来？

```bash
kubectl scale deployment/demo-web --replicas=2
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web scaled
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-8hztp    1/1     Running   0          8m
demo-web-7d9f8b6c5-n4r8w    1/1     Running   0          2m
```

<!-- TODO-VERIFY: scale --replicas=2 与 get pods 对照 -->

读法：三只随机退场，留下两只——**缩容删谁不承诺**（账房有自己的挑选打分，别依赖「留最老」这类直觉）；第 12 章你会看到退场的 Pod 会先从 Service 的后端名单摘除再关停，流量不硬切。回头看，扩与缩是同一个旋钮的正反两向：**期望从 2 改 5、从 5 改 2，控制循环双向收敛**。低谷时段照着第 7 章的监控曲线缩副本、账单立减——9.2.2 说的「曲线就是缩容的依据」，动作就这么简单。把 2 改回 5，为 11.5 的发布热身。

<br />

## 11.5 滚动发布：高潮二

**这一节解决什么问题：改一个镜像 tag，看新旧副本自己完成交替——卷 2 第 9 章五步人肉切流的活，这里一条命令。**

### 11.5.1 set image 与 rollout status：新旧并存的一分钟

这一节解决一个问题：发布到底动了什么？怎么盯？

```bash
kubectl set image deployment/demo-web web=nginx:1.27-alpine
kubectl rollout status deployment/demo-web
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web image updated
Waiting for deployment "demo-web" rollout to finish: 1 of 2 updated replicas are available...
deployment "demo-web" successfully rolled out
NAME                        READY   STATUS        RESTARTS   AGE
demo-web-5c4b9d7f2-j3vwp   1/1     Running       0          25s
demo-web-5c4b9d7f2-m8qzd   1/1     Running       0          15s
demo-web-7d9f8b6c5-8hztp   1/1     Terminating   0          12m
```

<!-- TODO-VERIFY: set image 与 rollout status -->

逐段读：set image 一句 `image updated`——它改的仍是期望状态（模板里的镜像字段），发布随即开始；rollout status 实时汇报「1/2 更新副本已可用」到 successfully rolled out；get pods 抓到了**新旧并存的瞬间**：新账房编号 `5c4b9d7f2` 的两只已上岗，旧账房 `7d9f8b6c5` 的最后一只 Terminating（正在退房，不是卡死）。9.2.3 画过的发布状态机，亲手走完了一遍：

```mermaid
stateDiagram-v2
    [*] --> 全量旧版
    全量旧版 --> 滚动中: set image 新 tag
    滚动中 --> 全量新版: 新副本全部就绪
    滚动中 --> 自动暂停: 新副本不健康
    自动暂停 --> 全量新版: 修复后继续
    全量新版 --> [*]
```

读图：节奏由两个参数定——**maxSurge（最多多起几只，保交付速度）与 maxUnavailable（最多少几只，保服务容量）**，默认各 25%；想发布期间容量一点不少，把 maxUnavailable 设 0。9.2.3 的伏笔至此全部兑现，第 15 章调优时再细抠。

发布交接的账本现场，用 `kubectl get replicasets` 看最直观：

```bash
kubectl get replicasets
```

示例输出（你的环境会略有不同）：

```text
NAME                  DESIRED   CURRENT   READY   AGE
demo-web-5c4b9d7f2    2         2         2       90s
demo-web-7d9f8b6c5    0         0         0       15m
```

<!-- TODO-VERIFY: 滚动完成后 get replicasets（新账房 2、旧账房 0） -->

读法：两间账房同框——新账房 `5c4b9d7f2` 的 DESIRED 是 2，旧账房 `7d9f8b6c5` 归零；**旧账房没有删，留着当回滚的底片**（11.5.4 的 undo 滚回去找的就是它）。滚动进行中盯这张表，DESIRED 从旧账房往新账房一格一格流动，每流动一格就是发布走了一步——比 `get pods` 抓 Terminating 的快照更连续。

### 11.5.2 对照卷 2 第 9 章：局部答案与平台级能力

这一节解决一个问题：卷 2 第 9 章不是学过灰度与滚动吗？这里差在哪？

| | 卷 2 第 9 章（nginx 反代层） | 本章（Deployment 控制循环） |
| --- | --- | --- |
| 切流位置 | upstream 里的 weight，人改配置 | Service 端点自动跟随（第 12 章） |
| 节奏控制 | 人盯指标、手工调比例 | 探针判定 + maxSurge/maxUnavailable |
| 回滚 | 反向改配置再 reload | rollout undo 一条命令 |
| 覆盖范围 | 只管 HTTP 入口这一层 | 平台级：任何 Deployment 通用 |

读表：**思想完全同源**——分批替换、观察健康、可快速回滚，三件事一件没少；变的是执行者，从「人 + 配置文件」换成了「控制循环 + 声明」。所以别把卷 2 第 9 章当「过时知识」扔掉：反代层的灰度在「还没上集群」的世界里依然是主力（9.6 的决策表），你今天多拥有的只是一层**平台级**的能力——同样的发布纪律，从单点 nginx 扩展到了整个集群。

### 11.5.3 滚动为什么敢自动：三种探针一瞥

这一节解决一个问题：账房怎么知道「新的一只健康了、可以动下一批」？——9.2.3 说过「没有探针的发布是盲滚」，三种探针的分工在此兑现：

| 探针 | 问的问题 | 失败后果 |
| --- | --- | --- |
| livenessProbe（存活探针） | 还活着吗？ | 重启容器 |
| readinessProbe（就绪探针） | 能接客吗？ | 摘出流量，不重启 |
| startupProbe（启动探针） | 启动完了吗？ | 成功之前免 liveness 轰炸 |

写法与第 7 章的 docker healthcheck、卷 2 给演示站配的 `/health` 端点一脉相承——探针打的就是这种健康检查地址：

```yaml
          readinessProbe:            # 能接客吗？失败摘出流量（第 12 章生效）
            httpGet:
              path: /health
              port: 80
            initialDelaySeconds: 3
          livenessProbe:             # 还活着吗？失败重启容器
            httpGet:
              path: /health
              port: 80
            initialDelaySeconds: 10
```

一句记住分工：**liveness 管「重启它」，readiness 管「别把流量给它」，startup 给慢启动的应用宽限期**。本书示例的 nginx 开箱即用，不加探针也能滚；但生产 YAML 里这三个字段是标配——它们是滚动发布「健康才动下一批」的判断依据，也是自愈不误伤「假活」的保险（9.4.5 说控制循环「不替你定义健康」，定义权就在这几行里）。

### 11.5.4 rollout undo 与 history：发布要能回头

这一节解决一个问题：发出去的新版有问题，怎么一条命令回到昨天？

```bash
kubectl rollout history deployment/demo-web
kubectl rollout undo deployment/demo-web
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
deployment.apps/demo-web rolled back
```

<!-- TODO-VERIFY: rollout history 与 rollout undo -->

读法：history 里每次模板变更记为一个 REVISION（发布开新账房，每间账房留档），undo 就滚回上一版（`--to-revision=N` 可指定回第几版）。两个细节别错过：其一，CHANGE-CAUSE 显示 <none> 是因为新版 kubectl 移除了 --record 参数——**变更说明没人替你记了，记在 git 提交信息里**；其二，undo 本质还是改期望（镜像 tag 滚回去），控制循环反向滚一遍——发布与回滚是同一旋钮的正反两向，9.2.3 说过的话第二次应验。

这套机制与卷 2 第 13 章的 IaC 思想严丝合缝：**rollout history 之于集群，就是 git log 之于仓库；rollout undo 就是 git revert**——每次发布一个 commit、CHANGE-CAUSE 的空白由提交信息填满，出了问题先 undo 止血、再 revert 对账。卷 2 第 9 章那句「回滚永远比修复快」的纪律，在这里变成了系统内置能力——**发布要能回头，能回头才敢往前走**。

> **SRE 贴士**：给发布立一条「双账本」纪律：每一次 set image / apply，对应一个 git commit（改了什么、为什么改），rollout history 的 REVISION 号与提交号在变更记录里对上号——集群的回滚靠 undo（快），状态的回滚靠 git revert（准），两本账互为备份。凌晨三点的应急翻的是这两本账，不是回忆。

<br />

## 11.6 排障专段：两大名场面与一个经典坑

**这一节解决什么问题：Pod 起不来的两大名场面（CrashLoopBackOff、ImagePullBackOff）与一个经典坑（selector 对不上）——现场、命令、修法，一次配齐。**

### 11.6.1 CrashLoopBackOff：起了又死，看遗言

这一节解决一个问题：STATUS 一直在 CrashLoopBackOff，RESTARTS 涨个不停——病根在哪、现场怎么看？

先造一个现场（手滑的典型：把验配置的命令当成了常驻服务）：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: typo-pod
spec:
  containers:
    - name: web
      image: nginx:1.26-alpine
      command: ["nginx", "-t"]   # 手滑：nginx -t 验完配置就退出，不是常驻命令
```

```bash
kubectl apply -f typo-pod.yaml
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
pod/typo-pod created
NAME       READY   STATUS             RESTARTS      AGE
typo-pod   0/1     CrashLoopBackOff   5 (68s ago)   4m41s
```

<!-- TODO-VERIFY: typo-pod get pods（CrashLoopBackOff） -->

读法：容器起来、进程退出（exit 0 也是退）、kubelet 重启、再退——循环往复，RESTARTS 一路涨，K8s 给这个状态起名 **CrashLoopBackOff（崩溃循环退避）**。按第 7 章的排障链走集群版的两步：

```bash
kubectl describe pod typo-pod
kubectl logs typo-pod --previous
```

示例输出（describe 节选 Events 段，你的环境会略有不同）：

```text
  Normal  Scheduled  4m51s                 default-scheduler  Successfully assigned default/typo-pod to kind-control-plane
  Normal  Pulled     4m20s                 kubelet            Container image "nginx:1.26-alpine" already present on machine
  Normal  Created    4m20s (x6 over 4m50s) kubelet            Created container web
  Normal  Started    4m19s (x6 over 4m50s) kubelet            Started container web
  Warning BackOff    35s (x11 over 3m20s)  kubelet            Back-off restarting failed container
```

示例输出（logs --previous，你的环境会略有不同）：

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

<!-- TODO-VERIFY: describe pod typo-pod 与 logs --previous（读遗言） -->

两个现场配合读，答案自现：Events 里 `Started` 出现 6 次、Warning BackOff 出现 11 次——**同一事故的计数器**（10.4.3 埋的「(x 次数 over 时长)」伏笔在此兑现）；遗言更妙——「test is successful」，配置文件没有任何问题，**问题在拿「验一次就退出的命令」当常驻服务**（nginx -t 是第 2 章验配置的手法，常驻要跑 nginx 主进程）。修法：删掉 command 行、apply、重启循环停止。logs 的 `--previous` 是集群版「读遗言」的关键：它取**上一次崩溃前**的输出——不带上它，你读到的只是新容器的空白。

机制上补一句：崩溃重启不是立即重试，等待时间指数退避（10s → 20s → 40s…封顶 5 分钟）——对照卷 1 第 13 章 systemd 的 RestartSec，同一门「防重启风暴」的手艺，防止坏容器把 CPU 烧在对账循环上。

> **警告**：反复 Crash 的 Pod，**手删不是修复**——delete 只会让账房立刻补一只新的，继续按退避节奏崩，你还顺手销毁了 logs --previous 的现场（旧容器日志随 Pod 清场）。正确顺序永远是：describe 定性 → logs 读遗言 → 修 YAML → apply；实在要清场重建，先留下 `kubectl logs --previous > /tmp/typo.log` 这份证据。

### 11.6.2 ImagePullBackOff：拉不下来，先抄全名

这一节解决一个问题：STATUS 是 ImagePullBackOff——镜像根本没到位，怎么定位？

第二个名场面，手滑 tag 的经典款：

```bash
kubectl set image deployment/demo-web web=nginx:1.27-alpnie
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web image updated
NAME                        READY   STATUS             RESTARTS   AGE
demo-web-6f8a2b9c1-x7kpt   0/1     ImagePullBackOff   0          46s
demo-web-7d9f8b6c5-8hztp   1/1     Running            1          15m
```

<!-- TODO-VERIFY: 错误 tag 的 set image 与 get pods（ImagePullBackOff） -->

读法先注意一个救命细节：**旧副本还在 Running、还在服务**——滚动发布「新副本不健康就自动暂停」的机制（11.5.1 的状态图）帮你兜住了底：错的只是新账房，旧版照常接客。这是 K8s 发布比人肉发布安全的核心：**错的版本上不了岗，对的老版本不退场**。看现场：

```bash
kubectl describe pod demo-web-6f8a2b9c1-x7kpt
```

示例输出（Events 段节选，你的环境会略有不同）：

```text
  Warning  Failed   20s (x4 over 80s)  kubelet  Failed to pull image "nginx:1.27-alpnie": ...（中间诊断略）... manifest unknown
  Normal   BackOff  15s (x5 over 80s)  kubelet  Back-off pulling image "nginx:1.27-alpnie"
```

<!-- TODO-VERIFY: describe 读 Failed to pull 的 Message 原文 -->

根因跑不出三种，处置各有对应：**tag 打错**（最常见，如本例 alpnie——抄全名去仓库核对，或本机 `docker pull nginx:1.27-alpnie` 一验便知，第 3 章 tag/digest 的知识直接平移）；**私有仓库缺凭据**（拉取凭据是第 13 章 Secret 对象的活，此处先知道有这一类）；**仓库或网络不可达**（ Events 里会见到超时类字样，按第 8 章的网络排查走）。修法都一样：改回正确的镜像声明，apply。还要补一刀认知：set image 提交时前台**不验镜像存不存在**——仓库是运行时才知道的外部世界，控制循环只保证「向期望收敛」，不保证你写的期望本身正确（9.4.5 的边界在排障现场显形）。

### 11.6.3 经典坑：selector 对不上，replicas 有了 pod 没有

这一节解决一个问题：Deployment 建了、READY 一直 0/N、Pod 一只都见不着——查什么？

```bash
kubectl apply -f demo-web-typo.yaml
```

示例输出（你的环境会略有不同）：

```text
The Deployment "demo-web" is invalid: spec.template.metadata.labels: Invalid value: map[string]string{"app":"web-demo"}: `selector` does not match template `labels`
```

<!-- TODO-VERIFY: selector 与 template.labels 不一致的 apply 报错 -->

读法：这份 YAML 里 selector 写 `app: demo-web`、template.labels 写 `app: web-demo`——账房的认人规则与模板的出厂货签对不上。好消息是新版 K8s 在收单时就验了这一关，**报错信息直接点名两个凶手**（selector 与 template labels），照着改对齐即可。坏消息是手滑的变体还在流通：其一，运行中手工改 Pod 的 label，会造成「孤儿」——账房认不出自己的孩子，补一只、废一只，副本悄悄翻倍；其二，第 12 章的 Service 也用 selector 找后端，同样的对不上法，症状会变成「服务通了但没人接」——同款坑换个马甲，先打预防针。

排障口诀就此立住：**replicas 有了、pod 没有？先查 selector 与 template.labels 是否逐字一致**。展开成三查：一查 apply 的报错原文（本节）、二查 `kubectl describe deployment` 的.Events 与 status（账房的记账）、三查 `kubectl get pods --show-labels`（货签实名制）——三查走完，九成「起不来」见底。

### 11.6.4 排障速查表与三板斧

这一节解决一个问题：本章的状态名场面收进一张表，贴在排障笔记第一页：

| STATUS | 一句话 | 第一现场 |
| --- | --- | --- |
| Running | 正常跑着 | 巡检用 get -w，出事再深入 |
| ContainerCreating | 正常候场（第 10 章） | 超过几分钟才 describe |
| Pending | 没派到泊位 | describe 读 Events（第 13 章资源不足也在这） |
| CrashLoopBackOff | 起了又死 | describe 定性 + logs --previous 读遗言 |
| ImagePullBackOff | 镜像没到位 | describe 抄镜像全名，先验 tag |

> **SRE 贴士**：三板斧口诀收束本章排障——**先 describe（Events 定性），再 logs（遗言定罪），最后怀疑标签（selector/labels 对齐）**。它与第 7 章单机排障链（ps -a 看退出码 → logs 读遗言）是同一条河流的上下游：现场永远在「最近的记录」里，先取证、再动手、修完留笔记——这份笔记攒到第 14 章综合实战，就是你的 K8s 排障手册初稿。

<br />

## 本章小结

| 港口类比 | 关键概念 | 一句话 |
| --- | --- | --- |
| 烟花 | 手搓 Pod（kubectl run） | 删了就没了，实验专用 |
| 一票货 | Pod：最小调度单元 | 同生共死，共享 IP、localhost 与卷 |
| 验收单 | apply -f | 声明式、幂等、可进 git，Ansible 同源 |
| 账房 | ReplicaSet | 管对账：缺 N 补 N，多了收 |
| 经理 | Deployment | 管版本：发布开新账房，旧账留档 |
| 货签 | labels / selector | 贴标签、按标签找，全 K8s 通用的坐标系 |
| 自愈 | delete pod 秒拉新 | 控制循环的别名，不问情由 |
| 四级自愈 | systemd → restart → ReplicaSet → 节点迁移 | 管辖从进程到集群，层层兜底 |
| 滚动发布 | set image + rollout status | 新旧并存，健康才动下一批 |
| 三种探针 | liveness / readiness / startup | 定义「健康」，发布与自愈的判断依据 |
| 回头 | rollout undo / history | git log 与 git revert 的集群版 |
| 名场面 | CrashLoop / ImagePull | describe 定性，logs 读遗言 |

读表的姿势：顺着「港口类比」列把本章串成一句话——**烟花转正成了有账可查的一票货：经理按验收单管账房，账房按货签认孩子，崩了自动补、发了自动滚、错了能回头**。至此「自愈靠循环、扩缩改数字、发布改镜像」三句口诀已全部上手，第 12 章给这批 Pod 发门牌（Service），让流量找得到它们。

## 动手练习

1. 自愈三连：apply 一个 3 副本的 Deployment，然后——(a) delete 一只 Pod，记录新 Pod 出现的间隔与 AGE；(b) 另开终端 get -w 盯着，再删一只，观察新 Pod 是「同名重启」还是「换名重建」（提示：看 RESTARTS 与名字）；(c) 回答：此刻把 Deployment 整个删掉，剩下的 Pod 会怎样？为什么？
2. 发布与回滚演练：把 demo-web 从 nginx:1.26-alpine set image 到 nginx:1.27-alpine，用 rollout status 记录全程耗时；rollout history 抄下 REVISION 清单；再 rollout undo 回滚并确认镜像回到 1.26——写出「如果 1.27 上线十分钟发现严重 bug」的应急动作清单（命令 + 顺序）。
3. 排障实战：手写一个 Deployment YAML，故意把 selector.matchLabels 写成 app: web、template.labels 写成 app: web-app，观察 apply 的报错并修好；再故意把镜像 tag 打错一个字母，等两分钟后 describe 读 Events——把两次故障的「症状 → 第一现场 → 命令 → 修法」写成一条排障笔记。

> **参考答案**：
> 1. (a) 新 Pod 会在一次对表周期内出现，AGE 几秒；(b) 删整只 Pod 是换名重建（新名字、AGE 归零），RESTARTS 不变——RESTARTS+1 发生在容器于 Pod 内崩溃被 kubelet 原地拉起时；(c) 全部消失且不再复生——Deployment 删除即期望消失，账房解散（11.4.2 的边界：没有期望就没有自愈）。
> 2. 应急清单：`kubectl rollout undo deployment/demo-web`（一条命令止血，秒级开始回滚）→ `kubectl rollout status` 确认回滚完成 → 在 git 里 revert 那次镜像变更的 commit（状态对账）→ 在变更记录里登记事故与 REVISION 号，再排查 1.27 的病因。
> 3. 第一问报错点名 `selector does not match template labels`，把两处改一致即过；第二问 STATUS 走向 ImagePullBackOff，describe 的 Events 里有 Failed to pull + 镜像全名，本机 docker pull 验证后修正 tag——两次的现场都来自 describe，这正是三板斧的实践。
