---
title: "第 12 章 Service 与 Ingress：让流量找到 Pod"
sidebarTitle: "第 12 章 Service 与 Ingress"
---

# 第 12 章 Service 与 Ingress：让流量找到 Pod

> 第 11 章你亲手验证过 K8s 的自愈：删掉一个 Pod，几秒后一个新编号的顶上——世界恢复如初，只有一件事悄悄变了：**新 Pod 的 IP**。Pod 生生死死、IP 随漂流，客户端总不能每次都重新抄地址。本章解决「流量到底连谁」：先认识给 Pod 们配的**总机**（Service——号码永远不变，接线员随便换班），再认识对外的**统一大门**（Ingress——按域名与路径把流量送到对应总机）。学完本章，第 9 章预言的「服务名即 DNS」将第一次在你手上跑通。

> **本章目标**
> - 能说清「为什么不直接连 Pod IP」，并用总机类比向别人讲明白 Service 是什么。
> - 能区分 Service 三类型（ClusterIP / NodePort / LoadBalancer）的访问范围与适用场景，并为给定场景选型。
> - 能写出一份 Service YAML 并逐行解释 selector、port、targetPort；会用 get svc 与 get endpoints 读账。
> - 能用一次性 busybox 容器在集群内按服务名验证连通，并在 Endpoints 为空时按「三查」定位病因。
> - 能读懂 Ingress YAML 的 host/path → Service 映射，并说清它与卷 2 第 8 章 nginx server 块的同构关系。

<br />

## 12.1 为什么不能直接连 Pod IP

**这一节解决什么问题：第 11 章的 Pod 明明跑得好好的，为什么所有教程都警告「别把 Pod IP 写进配置」？——把 IP 的生命周期看清，Service 的存在理由就不证自明。**

### 12.1.1 Pod 的 IP 是一次性的

这一节解决一个问题：Pod 到底有没有 IP？有的话，靠得住吗？

有，而且每个 Pod 都有——第 11 章讲过，Pod 内的容器共享同一个网络命名空间，同 Pod 容器靠 localhost 互访，对外共用一个 **Pod IP（Pod 的集群内网地址）**：kind 集群里通常是 10.244.x.x 段——和第 5 章 docker0 的 172.17.x.x 一样，是外部路由不到的私网门牌。问题不在「有没有」，在「活多久」。做个十秒钟的实验，亲眼记录一个 Pod 的 IP（`-o wide` 会多显示 IP 与所在节点两列）：

```bash
kubectl get pods -o wide
```

示例输出（你的环境会略有不同）：

```text
NAME                       READY   STATUS    IP             NODE
demo-web-7d9f8b6c5-2xkqz   1/1     Running   10.244.0.12    kind-control-plane
demo-web-7d9f8b6c5-8hztp   1/1     Running   10.244.0.19    kind-control-plane
```

<!-- TODO-VERIFY: kubectl get pods -o wide 记录各 Pod 的 IP -->

记下 `2xkqz` 的 IP：10.244.0.12。现在把这只 Pod 删掉——第 11 章做过同款实验，控制循环会立刻补一只新的。这次我们盯的不是「有没有补上」，而是**新个体的 IP**：

```bash
kubectl delete pod demo-web-7d9f8b6c5-2xkqz
kubectl get pods -o wide
```

示例输出（你的环境会略有不同）：

```text
pod "demo-web-7d9f8b6c5-2xkqz" deleted
NAME                       READY   STATUS    IP             NODE
demo-web-7d9f8b6c5-8hztp   1/1     Running   10.244.0.19    kind-control-plane
demo-web-7d9f8b6c5-p4wrm   1/1     Running   10.244.0.31    kind-control-plane
```

<!-- TODO-VERIFY: delete pod 后 get pods -o wide，对比新 Pod 的 IP -->

输出怎么读：新补上的 `p4wrm` 领走了新 IP `10.244.0.31`——与被删的 `.12` 毫无关系。这不是偶发，是规律。Pod IP 有三个「作死时刻」：

| 时刻 | 发生了什么 | IP 的下场 |
| --- | --- | --- |
| 自愈即换号 | 控制循环补建副本（第 11 章实验） | 新个体，天生新 IP |
| 发布即换号 | 滚动发布新旧交替（9.2.3） | 每一批新副本都是新 IP |
| 挪窝即换号 | 节点宕机，副本搬去健康节点（9.2.1） | 换机器，IP 重新分配 |

回望第 5 章：容器 IP 易变在单机 Docker 时代就存在（172.18.0.2 重启变 172.18.0.3，5.6.2 实测过），当时的答案是「名字不变」——嵌入式 DNS 把容器名翻译成当前 IP。K8s 只是把换号频率放大了十倍：单机时代容器不重建就不换 IP，K8s 时代 Pod 的哲学是「消失即重建」，IP 从「偶尔变」变成「随时变」。

结论一句话：**Pod IP 是内部施工编号，不是对外门牌——把它写进任何配置，等于把「换号即断线」写进生产**（第 5 章 5.6.2 的原话，在集群里加倍成立）。

顺带回答一个自然的追问：既然 IP 这么不可靠，K8s 为什么不干脆让每个 Pod 的 IP 固定下来？——因为「固定 IP」与整套哲学相克：副本要随时重建、随时搬家，IP 若要固定，就得有人在全球状态里替每个个体「保号」，重建与搬家的自由立刻消失。K8s 的选择是反其道而行：**既然个体注定短命，那就把「稳定」做成一层独立的东西**——这一层就是接下来的 Service。

### 12.1.2 Service：总机号码不变，接线员随便换

这一节解决一个问题：Pod 们「铁打的营盘流水的兵」，谁替客户守住那个不变的联系方式？

先回忆两个旧答案，再看 K8s 的新答案：

- 卷 2 第 3 章的 DNS：**名字比地址可靠**——hosts 手写 IP 天天过期，域名解析随时更新，地址变了名字还在；
- 第 5 章的嵌入式 DNS：自定义网络里容器名即域名，重启换号无感——「内线电话是园区自带的」；
- 第 6 章 compose 的服务名互通：同一份 YAML 里的服务互相用名字调用——那是嵌入式 DNS 的声明式用法。

K8s 把这个思想造成了一个正式对象：**Service（服务，一组 Pod 的稳定访问入口）**。总机类比从此贯穿本章，先立三句话：

- **Service 是公司总机**：一个永远不变的号码（集群内是服务名 + ClusterIP），对外永远是它；
- **Pod 是接线员**：具体谁在接电话，总机不管——名单由「贴着对应工牌的 Pod」实时组成（12.1.3 讲名单怎么来）；
- **换班无感**：接线员今天集体辞职、明天全员新人，客户拨的还是同一个总机号码。

```mermaid
flowchart LR
    C["客户端<br/>只认总机号码"] -->|"拨 Service 名字"| S["Service 总机<br/>号码永远不变"]
    S -->|"转接"| P1["Pod A<br/>10.244.0.12"]
    S -->|"转接"| P2["Pod B<br/>10.244.0.19"]
    P2 -->|"崩溃重建<br/>换号 10.244.0.31"| P3["Pod B’"]
    P3 -.->|"名单自动更新"| S
```

读图：客户端的配置里从头到尾只有「Service 名字」一个词；下面两只 Pod 怎么死、怎么重生、IP 怎么换，唯一的后果是总机名单自动改写——**变化被消化在总机背后，稳定呈现在客户面前**。这就是本章全部复杂度买来的那一样东西：一条不随 Pod 生死摆动的电话线。

对照手工时代，总机一口气升级了三件事：卷 2 第 9 章 nginx upstream 里手写后端 IP 的清单，在这里变成「按工牌自动报名」；后端增减要人改配置再 reload 的动作，变成控制循环顺手做的账；连「哪台后端病了要摘掉」的心思（卷 2 第 9 章 backup 机制），也内置进了名单的进出规则。**负载均衡的思想没变，执行者从人换成了系统**——这句话你在 9.2.3 听过一次（发布），本章是第二次（分流）。

总机与查号台也别混：卷 2 第 3 章说 DNS 是查号台（告诉你号码），Service 是总机（号码本身即服务入口）。第 9 章 9.2.4 预告过「每声明一个 Service，集群 DNS 自动多一条记录」——查号台与总机在这里合体：你按服务名拨号（DNS 记录），接通的永远是名单上活着的接线员。12.3.3 你会亲手拨第一次。

### 12.1.3 认人全靠工牌：selector 与 Endpoints

这一节解决一个问题：总机怎么知道「哪些 Pod 是我家的接线员」？——不靠名单手抄，靠**工牌自动认领**。

第 9 章 9.4.4 与第 11 章反复用过同一招：Pod 创建时贴上标签（label，如 `app: demo-web`），Deployment 靠 selector 认领自己的副本。Service 用的是**一模一样的机制**：YAML 里写一个 **selector（选择器，按标签认人的条件）**，凡是「当前活着、贴着这个工牌、通过了就绪探针」的 Pod，自动进入 Service 的后端名单。

```mermaid
flowchart TD
    A["Pod 出生<br/>贴工牌 app=demo-web"] --> B{"Service selector<br/>要求 app=demo-web？"}
    B -->|"工牌对上"| C["进入 Endpoints 名单<br/>开始接客"]
    B -->|"工牌不对或未就绪"| D["门外排队<br/>名单上查无此人"]
```

这份名单有正式名字：**Endpoints（端点名单，Service 背后真实 Pod 的 IP:端口列表）**。它由谁维护？还是控制循环——K8s 里到处是「对表纠偏」，名单只是其中一本账：Pod 起来了且体检合格，登记进门；Pod 死了或体检不合格，划名出门。它是本章排障的头号线索——12.3.5 与 12.6 都会回到它。先记住一句口诀：**名单空，总机形同虚设**。

> **SRE 贴士**：「贴标签、按标签选」是 K8s 到处复用的组织方式——Deployment 用它认副本（第 11 章），Service 用它收后端（本章），第 15 章的监控采集还是用它挑目标。给 Pod 打标签时多想一秒「这个标签将来会不会被 selector 用」：工牌打错，第 11 章的后果是 Deployment 认不出孩子，本章的后果是总机接不进人——同一种错，两个部门的账都崩。

<br />

## 12.2 Service 三类型：总机的三种开法

**这一节解决什么问题：总机开在哪里、谁拨得进来？ClusterIP、NodePort、LoadBalancer 三种类型分别把门开给了谁？**

Service 的类型用 `spec.type` 声明。三种类型一句话定位：**ClusterIP 开给集群自己，NodePort 开到每台节点的墙上，LoadBalancer 开到云厂商的大楼外**。本节三小节各认一种，最后一张对照表收拢。

### 12.2.1 ClusterIP：集群内部总机（默认）

这一节解决一个问题：集群里几十个服务互相调用，入口开给谁？

**ClusterIP（集群内 IP，Service 的默认类型）**：分配一个仅集群内可达的虚拟 IP，配合集群 DNS（9.2.4），让「服务名即地址」成立。第 5 章 5.6.2 的格局在集群版复刻：**东西向互访（服务 ↔ 服务）走内部总机，不对外开任何洞**——数据库 Service 的标准姿势就是 ClusterIP，对宿主机和公网零暴露（第 8 章「最小攻击面」的集群延续）。

最简写法连 type 都可以不写（默认就是 ClusterIP）：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: demo-db
spec:
  selector:
    app: demo-db
  ports:
    - port: 3306          # 数据库总机开 3306
      targetPort: 3306    # 容器里 MariaDB 听的口
```

三个特征值得记：

- **IP 是虚拟的**：ClusterIP 不绑定任何网卡——它其实只「活」在 kube-proxy 写的转发规则里（12.3.6 的一句大白话先剧透），ping 它不通也无妨，日常你根本不该用这个 IP，该用的是名字（12.3.3 实操验证）；
- **名字是正经入口**：同命名空间用短名 `demo-db`；跨命名空间用全名 `demo-db.production.svc.cluster.local`（服务名.命名空间.固定后缀，9.2.4 的格式）。应用配置里写短名，DNS 自动补全——第 5 章「DB_HOST=wpdb」的习惯原样平移，只是从容器名换成了服务名；
- **它是默认值**：`spec.type` 不写就是 ClusterIP——生产里九成的 Service 是它。

### 12.2.2 NodePort：把总机开到节点墙上

这一节解决一个问题：集群外的人（你的浏览器、curl、监控探针）想进来，ClusterIP 够不着，怎么办？

**NodePort（节点端口，在每个节点的同一端口上对外开门）**：声明 `type: NodePort` 后，K8s 在**每一台节点**上开一个端口（默认从 **30000–32767** 挑一个），打到「任一节点 IP:该端口」的流量都会被转给总机背后的 Pod。回扣卷 1 第 12 章：1024 以下留给特权服务，应用走高位端口——K8s 给 NodePort 划的 30000–32767 正是高位端口的「专属楼层」，与节点自己占用的端口互不打架；哪天要查「这个端口被谁占了」，卷 1 的 `ss -ltnp` 口诀照用。

「任一节点」三个字值得展开：NodePort 开在**每台**节点上——哪怕流量敲到一台「身上并没有这个 Pod」的节点，它也会把流量转交给别的节点上的 Pod。这既是它的韧性（任一节点都是门），也是它的坑（每台节点都开洞，安全面 ×N，本节警告见）。

与第 5 章 `-p` 的对照一句话：`-p 8080:80` 是「一台宿主机的一个端口映射」，NodePort 是「全集群每台节点的一个端口映射」——单机版与集群版的同一种接线。YAML 只比 ClusterIP 多两行：

```yaml
spec:
  type: NodePort
  selector:
    app: demo-web
  ports:
    - port: 80            # 总机号码（集群内不变）
      targetPort: 8080    # 接线员的出餐口
      nodePort: 30080     # 墙上的门牌号；不写则自动从 30000-32767 里挑
```

apply 之后 get svc，PORT(S) 列会变样：

```text
NAME       TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
demo-web   NodePort    10.96.117.42   <none>        80:30080/TCP   12s
```

<!-- TODO-VERIFY: type: NodePort 的 Service 在 kubectl get svc 里的 PORT(S) 列 -->

读法：`80:30080/TCP` 一列双读——冒号前是总机号码（集群内照旧拨 80），冒号后是墙上门牌（集群外拨节点 IP:30080）。EXTERNAL-IP 仍是 `<none>`：对外靠节点 IP，Service 自己不发外部 IP。

> **警告**：NodePort 是「每台节点都开一扇对外的门」——安全面跟着节点数翻倍，30000+ 的高位端口正是扫描器最爱扫的楼层（卷 2 第 4 章的端口扫描知识）。公网集群把它当正式入口前先过三关：防火墙/安全组只放行该放的来源（卷 1 第 16 章）、能上 TLS 就上（12.4 的正门）、否则只把它当临时调试口。同族还有一句 9.3.4 预告过的 **NetworkPolicy（网络策略，集群内的防火墙规则，管「谁能访问谁」）**——NodePort 管大门开不开，NetworkPolicy 管进来之后能去哪，本书点到为止，生产前务必补课。

### 12.2.3 LoadBalancer：云上大门一句带过

这一节解决一个问题：云托管集群（9.5.2 的 EKS/AKS/GKE）想要一个真正的公网入口呢？

**LoadBalancer（负载均衡器，云厂商替你开的正式大门）**：声明 `type: LoadBalancer`，云控制器自动向云平台申请一台负载均衡器（公网 IP、可绑域名与证书），把流量转给节点——相当于总机前面再加一层「大楼正门 + 保安 + 导流」。三个身份特征：

- **有公网 IP**：EXTERNAL-IP 列会显示云平台分配的地址（get svc 里终于不再是 `<none>`）；
- **有月租**：每个 LB 一笔真实费用——这也是它不该滥用、内部服务别凑热闹的原因；
- **本地集群无福消受**：kind 没有云厂商可申请，这个类型只会停在「申请中」（EXTERNAL-IP 一直 `<pending>`）——这也正是 12.4 的 Ingress 在本地实验里的用武之地。

本书点到为止：知道「生产公网入口常是它」即可。

### 12.2.4 三类型对照表

这一节解决一个问题：三张名片收进一张表，选型时按「访问范围」一列走：

| | ClusterIP | NodePort | LoadBalancer |
| --- | --- | --- | --- |
| 访问范围 | 仅集群内 | 集群外 → 节点 IP:端口 | 公网 → 云 LB |
| 端口 | 自选（如 80、3306） | 30000–32767（或指定） | LB 上自选，后端再进集群 |
| 外部可达 | 否 | 是（每台节点） | 是（正式大门） |
| 费用 | 0 | 0 | 云 LB 月租 |
| 典型场景 | 服务间互访、数据库 | 本地实验、临时调试、内网工具 | 生产公网入口（云上） |
| 一句话 | 内部总机 | 节点墙上开门 | 大楼正门 |

读表的顺序自上而下就是「越往右越对外、越往右越花钱」。三者还常**串联**出现：一个 LoadBalancer 正门 + 一堆 ClusterIP 内部服务；部分实现里 LB 的后端正是 NodePort——正门的内侧通道走的还是墙上那扇门。

> **SRE 贴士（生产 vs 实验室）**：实验室（kind）里 NodePort 是主力——省钱、直观、curl 一下就通；生产里它多半降级为「临时口」或被 Ingress / LoadBalancer 取代。看到生产集群里挂着长期服役的 NodePort 服务，先问一句「它的 TLS 与访问控制在哪」——答不上来，就是一张待办的安全工单。

<br />

## 12.3 Service 实操：从 YAML 到拨通电话

**这一节解决什么问题：给第 11 章的 demo-web（3 副本）配一台总机，要走哪几步、每一步的输出怎么读？**

前置确认：第 10 章的 kind 集群在跑，第 11 章的 demo-web Deployment 已 apply（3 副本、容器口 8080、工牌 `app: demo-web`）。本节的实验路线五步：写 YAML → apply → get svc 看号码 → 一次性容器拨号验证 → get endpoints 看名单。本章所有 kubectl 输出均为示例输出（你的环境会略有不同）。

### 12.3.1 Service YAML 逐行读

这一节解决一个问题：一份最简 Service 长什么样？每一行在总机类比里对应什么？

```yaml
apiVersion: v1
kind: Service                 # 对象类型：总机
metadata:
  name: demo-web              # 总机名——也是集群 DNS 里的记录名
  labels:
    app: demo-web             # 给 Service 自己贴的工牌（可省，规范起见保留）
spec:
  type: ClusterIP             # 类型：内部总机（默认值，写出便于阅读）
  selector:
    app: demo-web             # 认人条件：贴这个工牌的 Pod 都算接线员
  ports:
    - name: http              # 端口组的名字（单端口可省，多端口时必填）
      port: 80                # 总机号码：别的服务拨 80
      targetPort: 8080        # 接线员的出餐口：Pod 容器的 containerPort
      protocol: TCP           # 协议，默认 TCP，可省
```

三个关键点逐个钉牢：

- **selector 回扣第 11 章**：写法与 Deployment 的 matchLabels 同源——认的是 **Pod 的工牌**（template 里的 labels），不是 Deployment 的名字。这正是「名单自动维护」的机关：Pod 死了新生，只要工牌照贴，名单自动增删，总机 YAML 一个字不用改；
- **port 与 targetPort 是两码事**：port 是「总机号码」（客户端拨的），targetPort 是「接线员工位」（Pod 容器里应用真正听的口），两个号码可以不同——本例 80 → 8080。写错 targetPort（比如顺手写成 80），总机把电话转到一个没人听的工位，症状是 connection refused——12.6 三查的第二查；
- **name: http**：单端口可省，但建议保留——一个 Service 可以有多组 ports（如 80 + 443），组名就是各组的「分机名」，监控与 Ingress 都按名引用。

### 12.3.2 get svc：账本上的总机名录

这一节解决一个问题：apply 之后，去哪确认总机开张、号码是多少？

```bash
kubectl apply -f demo-web-svc.yaml
kubectl get svc
```

示例输出（你的环境会略有不同）：

```text
service/demo-web created
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
demo-web     ClusterIP   10.96.117.42   <none>        80/TCP         25s
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        2d
```

<!-- TODO-VERIFY: kubectl apply Service 后 kubectl get svc -->

逐列读：

- **NAME**：总机名——demo-web 是你起的；kubernetes 是集群自带的总机（指向 apiserver，别动它）；
- **TYPE**：三种类型里它选了哪种；
- **CLUSTER-IP**：总机的集群内号码（10.96 段是 kind 的默认服务网段）——再强调一次：这个 IP 是「转发规则的集合代号」，日常工作里**你不该用到它**，用名字；
- **EXTERNAL-IP**：对外号码。ClusterIP 永远 `<none>`；NodePort 也是 `<none>`（对外靠节点 IP）；LoadBalancer 在云上显示分配到的公网 IP，在 kind 里一直 `<pending>`；
- **PORT(S)**：总机号码（80/TCP）——NodePort 类型这里是一列双读 `80:30080/TCP`；
- **AGE**：开张多久。

### 12.3.3 集群内拨号验证：一次性 busybox

这一节解决一个问题：名字真的能通吗？在集群里面拨一次才算数。

注意「集群内」三个字：ClusterIP 总机只服务集群内部，验证也要从内部发起——从 book 宿主机直接 curl 那个 10.96.x.x 通常是不通的，这不是故障，是 12.2.4 表格第一行「访问范围：仅集群内」的忠实执行。办法是第 2 章 2.4.5 的老手艺——起一只**一次性容器**（跑完即走）进集群里替你拨号，kubectl 版写作 `kubectl run --rm`：

```bash
kubectl run probe-box --rm -it --restart=Never \
  --image=busybox:1.36 -- wget -qO- http://demo-web
```

示例输出（你的环境会略有不同）：

```text
If you don't see a command prompt, try pressing enter.
demo-web v1.4.2 — hello from pod demo-web-7d9f8b6c5-8hztp
pod "probe-box" deleted
```

<!-- TODO-VERIFY: kubectl run --rm busybox wget http://demo-web -->

读法：probe-box 这只一次性 Pod 里，busybox 的 wget 拨通了 `http://demo-web`——你没写 IP、没写端口、没写全名，三个缺省全部由集群补齐：

1. **补全名**：DNS 把短名 demo-web 补成 `demo-web.default.svc.cluster.local`（9.2.4 的格式第一次跑通）；
2. **翻译号码**：解析出 ClusterIP——但注意，这一步只是「查号」，流量并不常驻这个 IP；
3. **转接工位**：转发规则把电话转给当前名单里的某位接线员——回复里的 Pod 名 `8hztp` 就是接客的那位。

多拨几次，回复里的 Pod 名可能在三个副本间变化——总机自带的分流（卷 2 第 9 章的负载均衡语义，内置版）。最后一行 `pod "probe-box" deleted` 是 `--rm` 的 K8s 版：拨完即挂断，不留 Pod 坟场（回扣第 2 章一次性容器的纪律）。

想亲眼看看那本「自动登记的电话簿」，用同款手法查一次 DNS：

```bash
kubectl run dns-check --rm -it --restart=Never \
  --image=busybox:1.36 -- nslookup demo-web
```

示例输出（你的环境会略有不同）：

```text
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      demo-web
Address 1: 10.96.117.42 demo-web.default.svc.cluster.local
```

<!-- TODO-VERIFY: kubectl run --rm busybox nslookup demo-web -->

读法：应答的 Server 是集群内置的 DNS 服务（kube-dns，第 9 章 9.2.4 说的「随声明自动增删的电话簿」本尊，住在 kube-system 分区）；查短名 demo-web，得到全名与 ClusterIP——**你没登记过任何记录，声明 Service 的那一刻它就上了簿**。这条输出把 9.2.4 的预告钉成了实据：名字即注册，注册即可查。

一个小坦白：busybox 里没有 curl，它的精简 HTTP 客户端叫 wget，`-qO-` 表示「静默、结果打到标准输出」——功效与 curl 等价。别把这当成 K8s 的坑：精简镜像工具不全的通病你在第 5 章 5.7.1 就见过（镜像里没有 ping），知道即可。

### 12.3.4 名单是活的：副本数变，名单跟着变

这一节解决一个问题：「名单自动增删」说到容易，眼见为实怎么做？

第 9 章讲过扩缩容是「改一个数字」，现在你能看到这个数字的下游效应——总机名单实时跟着变。先把副本缩到 1：

```bash
kubectl scale deployment demo-web --replicas=1
kubectl get endpoints
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web scaled
NAME       ENDPOINTS             AGE
demo-web   10.244.0.19:8080      5m
```

<!-- TODO-VERIFY: kubectl scale --replicas=1 后 get endpoints 只剩一项 -->

再扩回 5 个，名单跟着涨：

```bash
kubectl scale deployment demo-web --replicas=5
kubectl get endpoints
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web scaled
NAME       ENDPOINTS                                                        AGE
demo-web   10.244.0.19:8080,10.244.0.31:8080,10.244.0.35:8080,10.244.0.36:8080,10.244.0.38:8080   5m
```

<!-- TODO-VERIFY: kubectl scale --replicas=5 后 get endpoints 涨到五项 -->

读法：你只动了 `replicas` 一个数字，名单从一项缩到一项、再涨到五项——期间没有任何人碰过 Service 的 YAML。这条链就是本章开头承诺的「**名单自动维护**」的实证：扩缩容（改数字）、自愈（换个体）、发布（换版本），三种变化最终都落在同一件事上——名单的自动增删，而总机号码从头到尾没动过。

### 12.3.5 Endpoints：总机背后的接线员名单

这一节解决一个问题：名单长什么样、每个字段怎么读？空名单意味着什么？

```bash
kubectl get endpoints
```

示例输出（你的环境会略有不同）：

```text
NAME         ENDPOINTS                                              AGE
demo-web     10.244.0.19:8080,10.244.0.31:8080,10.244.0.35:8080     3m
kubernetes   172.18.0.2:6443                                        2d
```

<!-- TODO-VERIFY: kubectl get endpoints -->

逐列读：ENDPOINTS 列就是 12.1.3 说的名单——工牌对上且就绪的 Pod，IP:端口一目了然（8080 正是 targetPort）。名单是**活的**：副本缩扩，名单增减（12.3.4 刚演示）；某副本探针失败，它立刻被除名（9.2.4 预告过的「摘除病号」，卷 2 第 9 章 backup 机制的自动化版）；新副本就绪，名单自动加回。补一个新词：较新版本的 K8s 底层把名单存成 **EndpointSlice（端点切片，名单的分片存储，名单很长时读写更快）**，`kubectl get endpoints` 仍能读出合并视图——知道是同义词即可，不影响操作。

**名单空是本章第一大故障信号**：ENDPOINTS 列只剩 `<none>`，说明 selector 没认上人——工牌打错、Pod 没就绪、或压根没有匹配的 Pod。12.6 排障三查的第一查就是它。

### 12.3.6 kube-proxy：一句大白话

这一节解决一个问题：名单有了，具体是谁在每台节点上把「拨往 10.96.117.42:80 的电话」接给 10.244.0.19:8080 的？

这位幕后电工叫 **kube-proxy（节点上的转发规则维护员，9.3.2 的「交通分流」）**：它盯着台账里每台 Service 与 Endpoints 的变化，在**每台节点**上把转发规则同步到位——总机名单一变，全集群节点的接线盒跟着重排。规则用什么工艺写？两个词各认一次脸：**iptables**（内核的防火墙规则表，卷 1 第 16 章管过的老熟人，默认工艺）与 **IPVS**（内核的负载均衡表，名单大时性能更好，可切换的进阶工艺）。本书到此为止——**会用比懂底层先来**：你只需要知道「转发规则是自动维护的、名单是它的依据」，排障时查名单（endpoints），而不是去读几千条 iptables 规则；等第 15 章生态地图里遇到「集群网络」这个专门领域，再决定要不要深潜。

> **SRE 贴士**：把 12.3 串成一张随身卡——**开总机**：写 YAML（selector + port/targetPort）→ apply；**看号码**：get svc（TYPE / CLUSTER-IP / PORT(S)）；**看名单**：get endpoints（空 = selector 病）；**拨号验证**：kubectl run --rm busybox wget 服务名。四步在手，服务发现类问题当场定位八成。

<br />

## 12.4 Ingress：集群的统一大门

**这一节解决什么问题：NodePort 能通但很难看——端口乱、没域名、没 TLS。生产级的对外入口长什么样？**

### 12.4.1 NodePort 的三宗痛

这一节解决一个问题：既然 NodePort 能让外人访问，为什么生产入口都不用它？

给 demo-web 开个 NodePort 出去，用户体验是这样的：浏览器输入 `http://203.0.113.10:30080`——三宗痛当场齐活：

1. **端口乱**：30080、30081、30082……每个服务一个高位端口，谁记得住？口头传一句「访问我们的系统」，对方还得追问「端口号多少」——卷 1 第 12 章给每个服务规划端口的痛，被放大到全集群；
2. **没域名**：用户看到的是 IP:端口，不是 `https://demo.example.com`——域名这一层的体验与 DNS 管理全缺，IP 一换（迁移、灾备），所有打印在名片上的地址全部作废；
3. **没 TLS**：明文 HTTP 裸奔，HTTPS 证书没地方挂（卷 2 第 6 章练的证书那套接不进来）——登录口令、表单数据在公网上裸传，卷 2 的安全课全部白上。

```mermaid
flowchart TD
    A["NodePort 当生产入口"] --> P1["痛一：端口乱<br/>每服务一个 3 万位门牌"]
    A --> P2["痛二：没域名<br/>用户只见 IP:端口"]
    A --> P3["痛三：没 TLS<br/>明文裸奔"]
```

正解是把三件事收给一个统一的岗位：**Ingress（入口，按域名与路径把外部流量路由到集群内 Service 的七层大门）**。

### 12.4.2 Ingress 与 Ingress Controller：大门与门卫队长

这一节解决一个问题：Ingress 是一台 nginx 吗？声明了它流量就通了吗？

先纠正一个直觉：**Ingress 对象只是一张「门卫日志」**——YAML 里写满「访问 demo.example.com 的，送到 demo-web 总机；访问 api.example.com 的，送到 api 总机」。真正站在门口指挥交通的，是 **Ingress Controller（入口控制器，实际执行路由规则的网关程序）**：它盯着台账里所有 Ingress 对象，把规则翻译成自己的配置并生效。两者关系一句话：**Ingress 是规则，Controller 是执法者——只写规则不装执法者，大门就是个空架子**。

门卫队长常见人选：ingress-nginx（社区最常用的 nginx 系控制器）、Traefik、云厂商的 LB 型控制器——装哪位，Ingress 规则的写法都一样，这是「规则与执行分离」的设计红利（第 1 章分层思想、第 9 章 CRI 的「接口标准化、底下随便换」，在这里第三次出现）。

ingress-nginx 这位队长值得多看一眼：它背后**就是一个 nginx**——卷 2 第 8 章学的 server 块、location、proxy_pass，在这里全部复活，只是配置文件从手写变成了「控制器按 Ingress 对象自动生成」。**所以 Ingress 的逻辑你早就学过**：host 对应 server_name，path 对应 location，backend 对应 proxy_pass——本章不是教你新东西，是给老知识换 K8s 马甲：

| 卷 2 第 8 章（手写 nginx） | 本章（Ingress 对象） | 干同一件事 |
| --- | --- | --- |
| `server { server_name demo.example.com }` | `rules[].host` | 按域名分流 |
| `location /api { … }` | `paths[].path` | 按路径分流 |
| `proxy_pass http://10.0.0.5:8080` | `backend.service.name + port` | 转给后端 |
| `listen 443 ssl` + 证书路径 | `tls.secretName` | 在门口终结 TLS |

### 12.4.3 Ingress YAML 逐行读

这一节解决一个问题：把「demo.example.com 的一切流量 → demo-web 总机 80」写成声明长什么样？

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  ingressClassName: nginx          # 指定门卫队长：由 ingress-nginx 执行本规则
  rules:
    - host: demo.example.com       # 客人报的公司名——对应 server_name
      http:
        paths:
          - path: /                # 一切路径——对应 location /
            pathType: Prefix       # 匹配方式：前缀匹配（/api 也匹配 /api/v1）
            backend:
              service:
                name: demo-web     # 转给哪台总机——对应 proxy_pass 的目标
                port:
                  number: 80       # 拨总机的哪个号码（是 Service 的 port，
                                   # 不是 Pod 的 targetPort——转接由总机完成）
```

三个易错点钉牢：

- **backend 指向 Service，不是 Pod**：大门只把流量送到总机，之后 targetPort、名单、分流全是总机的活——Ingress → Service → Pod 三棒接力，12.5 的全景图就是这三棒；
- **port.number 是 Service 的 port**（80）：顺手写成 8080（那是 targetPort），大门拨了个空号，症状是 502/404——12.6 的邻居病；
- **host 必须与请求头一致**：门卫按客人报名的名字放行——域名没备案没解析时，验证办法见下一小节。

顺带把「没 TLS」那宗痛一并回答：Ingress 原生支持在门口终结 HTTPS——spec 里加一段 `tls:`，证书与私钥装进一个 Secret 对象（第 13 章正式讲），流量到大门解密、内网再明文走——卷 2 第 8 章「nginx 挂证书反代」的集群版，一字不差的思想：

```yaml
  tls:                             # 与 rules 平级，加在 spec 下
    - hosts:
        - demo.example.com
      secretName: demo-tls         # 证书私钥装在这个 Secret 里
```

### 12.4.4 在 kind 里装上门卫：一句带过

这一节解决一个问题：学习集群怎么把 12.4.2 的队长请进门？

ingress-nginx 官方为 kind 准备了现成清单，一条命令进门：

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

<!-- TODO-VERIFY: kind 集群 apply ingress-nginx 官方 kind 清单 -->

一句带过的原因：装完要等 controller Pod 就绪、还要在 kind 集群配置里加一段端口映射（**extraPortMappings**，kind 配置项，把本机的 80/443 映射进集群），步骤不少——完整走一遍留作本章练习 3，这里只建立「一条命令 + 一段 kind 配置」的预期。两个预期先立好：其一，装完后集群里会多出一个 ingress-nginx 命名空间、里面一只 controller Pod——`kubectl get pods -n ingress-nginx` 看到 Running 且 READY 1/1 才算门卫上岗；其二，没有 extraPortMappings 时大门虽然装了，本机流量却进不去——「门卫在岗、大门没接进来」是 kind 实验最常见的卡点，练习 3 里会踩一遍。

装好后的验证只要两句：本机 /etc/hosts 加一行 `127.0.0.1 demo.example.com`（配合 extraPortMappings 已把 80 映射到本机），然后 `curl http://demo.example.com`——域名解析这关用 hosts 手动过（卷 2 第 3 章 3.7 的老手艺），门卫按 host 报名放行，流量经大门 → 总机 → 接线员回到你眼前。

### 12.4.5 get ingress：大门的名片

这一节解决一个问题：Ingress 声明好之后，去哪看它生效没有？

```bash
kubectl get ingress
```

示例输出（你的环境会略有不同）：

```text
NAME           CLASS   HOSTS               ADDRESS        PORTS   AGE
demo-ingress   nginx   demo.example.com    172.18.0.2     80      1m
```

<!-- TODO-VERIFY: kubectl apply Ingress 后 kubectl get ingress -->

逐列读：CLASS 是执法队长（nginx——ingressClassName 生效了）；HOSTS 是门卫日志上登记的域名；ADDRESS 是大门开在哪个地址（kind 里是节点的内网 IP；没装 Controller 时这列是空的——「空架子」的直观证据）；PORTS 显示 80（配了 tls 段会变成 80, 443）。

> **SRE 贴士**：判断「该不该上 Ingress」的标尺与第 9 章同款——看规模与频率：一两个服务、纯内网用，NodePort 够；服务上到五六个、有域名有 HTTPS 要求，大门就该立起来。Ingress 的真正红利在「统一」：证书集中挂（大门一处）、域名集中配、限流鉴权这类横切能力也集中做（进阶话题，各控制器玩法不同，第 15 章点名）。

<br />

## 12.5 流量路径全景：一张图收拢全章

**这一节解决什么问题：用户从浏览器敲下回车，到 Pod 给出响应，中间经过哪几站？**

把本章所有角色串成一条链：

```mermaid
flowchart LR
    U["用户浏览器"] -->|"访问集群入口"| NP["NodePort / 云 LB<br/>节点墙上的门"]
    NP -->|"按 host/path 分流"| I["Ingress 大门<br/>七层路由"]
    I -->|"转给总机号码"| S["Service<br/>稳定号码 + 实时名单"]
    S -->|"按 Endpoints 摊流量"| P["Pod<br/>真正干活的集装箱"]
```

读图五站（图外还有第 0 站）：

0. **公网 DNS**（卷 2 第 3 章）：在图外把域名翻成集群入口地址——两本电话簿的外侧一本（9.2.4）；
1. **NodePort / 云 LB**：流量进集群的第一道门——本地实验走 NodePort，生产云上走 LoadBalancer；大门（Ingress Controller）自己也是一个服务，它的对外开门同样要经过这一站；
2. **Ingress 大门**：按域名与路径选中目标 Service，顺手终结 TLS；
3. **Service 总机**：号码稳定、名单实时，把流量摊给健康的接线员；
4. **Pod**：集装箱接活，回程原路返回。

配套一句分工，三层各管一段：

| 层 | 管「哪一段」 | 层与层的界线 |
| --- | --- | --- |
| Ingress（七层） | 域名/路径——「找谁」 | 看得懂 HTTP 内容，也顺手终结 TLS |
| Service（四层） | 号码/名单——「转给谁」 | 只认 IP:端口，不看内容 |
| kube-proxy（接线） | 规则落地——「怎么转过去」 | 每台节点上的实际转发 |

三层各司其职，任何一层出错，症状与查法都不同——下一节按层排障。

> **SRE 贴士**：把这张图记成「进门的四道门卫」：DNS（名字 → 地址）、大门（域名/路径 → 总机）、总机（名单 → 工位）、探针（工位 → 是否接客）。排障时自外向内逐道核对，每一道都有对应命令——下一节的三查就是它的落地版。

<br />

## 12.6 排障：总机通了、Pod 不通的三查

**这一节解决什么问题：服务名能解析、访问却报错——病在哪一层？按什么顺序查最快？**

### 12.6.1 三查：名单、工位、体检

这一节解决一个问题：「Service 存在但访问不通」，从哪三个病灶查起？

```mermaid
flowchart TD
    Q["服务名不通/报错"] -->|"第一查：名单"| A["kubectl get endpoints<br/>名单空吗？"]
    A -->|"空：selector 没对上或没人就绪"| A1["get pods --show-labels<br/>对工牌、看 READY 列"]
    A -->|"有名单"| B["第二查：工位<br/>targetPort 对不对"]
    B -->|"对"| C["第三查：体检<br/>探针过没过"]
    C -->|"READY 0/1"| C1["describe pod 看 Events<br/>探针路径/端口写错"]
```

**第一查：endpoints 空 = selector 没对上。** 症状最典型：get svc 一切正常，ENDPOINTS 列却是 `<none>`：

```text
NAME       ENDPOINTS   AGE
demo-web   <none>      3m
```

<!-- TODO-VERIFY: selector 写错时 kubectl get endpoints 显示 <none> -->

工牌三错法：标签键值打错（`app: demo-webs` 多了个 s）、Pod 贴的标签与 Service selector 不一致、Pod 在别的命名空间（Service 默认只收同命名空间的后端）。命令：`kubectl get pods --show-labels` 与 `kubectl describe svc demo-web`（看它的 Selector 段）两头对账——账对不上的那一边就是病根。

**第二查：目标端口错。** 名单有货但拨不通——endpoints 里写的端口（targetPort）在 Pod 里没人听。常见原因：containerPort 改了而 Service 没跟、targetPort 手滑写成了 port 的值。用 describe 把总机的接线说明调出来对一遍：

```bash
kubectl describe svc demo-web
```

示例输出（节选，你的环境会略有不同）：

```text
Name:              demo-web
Selector:          app=demo-web
Type:              ClusterIP
Port:              http  80/TCP
TargetPort:        8080/TCP
Endpoints:         10.244.0.19:8080,10.244.0.31:8080
```

<!-- TODO-VERIFY: kubectl describe svc 的 Selector/Port/TargetPort/Endpoints 段 -->

读法：Selector（认人条件）、Port（总机号码）、TargetPort（接线员工位）、Endpoints（名单）四段同框——第二查就看 TargetPort 与 endpoints 里的端口是否都是「容器里真有人听的口」。再起一次性容器直测 Pod（`kubectl get pods -o wide` 拿 Pod IP，`wget 10.244.0.19:8080`）即可实锤。症状特征：connection refused——电话拨到了工位，没人接。

**第三查：探针没过。** 名单曾经有、后来空了——Pod 起着但不健康，就绪探针（第 11 章）持续失败，总机把它除名：

```text
NAME                       READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-8hztp   0/1     Running   0          2m
```

<!-- TODO-VERIFY: 探针失败时 get pods 显示 READY 0/1 -->

注意定性：**这是自我保护，不是故障**——总机拒绝把流量派给病号。查 `kubectl get pods` 看 READY 列，`kubectl describe pod` 读 Events 里探针失败的原因：十有八九是探针路径/端口写错，或者应用真的病了（回扣第 11 章「先看事件，再猜病因」）。

### 12.6.2 503 的常见来源：一张症状表

这一节解决一个问题：浏览器里那些 502/503/404，分别是谁的「口头禅」？

经大门进来的请求，错误码几乎都是大门/总机在替后端「传话」。三个高频码一张表收拢：

| 症状 | 谁在说话 | 常见病因 | 先查 |
| --- | --- | --- | --- |
| 503 Service Unavailable | 大门（Ingress） | 目标 Service 的名单空（selector 错 / 全被探针摘除） | get endpoints |
| 502 Bad Gateway | 大门（Ingress） | 名单有货但连不上工位（targetPort 错 / 容器崩了） | describe svc + get pods |
| 404（带 default backend 字样） | 大门的默认后端（一块写着 404 的告示牌） | host/path 没匹配上任何规则，落到兜底页 | Ingress YAML 的 host 与 path |
| connection refused | 直连场景 | 端口没人听（targetPort 错 / 应用没起） | 一次性容器直测 Pod |

读表自上而下：**503 多半是「名单空」，502 多半是「拨通但没人接」，404 多半是「门卫没认出你来」**——三个码三个方向，先分清再动手，比盲目重启 Pod 快得多。还有一条元规则：**错误码替你缩小了范围，但确诊永远靠 12.6.1 的三查命令**——报错是症状，名单、工位、体检才是病历。

三查收成一句口诀带进值班手册：**一查名单空不空，二查工位听不听，三查体检过没过**——九成「Service 不通」的案子，三句话之内定层。

> **警告**：排障时最容易犯「循环病」——「不通就删 Pod，反正会自愈」。第 9 章警告过的「手改必被回滚」在流量层的孪生版本是「手删必再翻车」：探针不过、selector 错这类病根不除，新 Pod 上来照样进不了名单，你以为修好了，五分钟后用户又来敲门。正确顺序永远是：先 get endpoints 定层，再三查找病因，最后改 YAML 重新 apply——**流量层修的是配置，不是运气**。

<br />

---

## 本章小结

| 类比/关键词 | 关键概念 | 一句话 |
| --- | --- | --- |
| 总机 | Service：稳定访问入口 | 号码不变，接线员随便换 |
| 接线员名单 | Endpoints：selector 选中的就绪 Pod | 名单空 = 总机形同虚设 |
| 工牌认人 | selector ↔ Pod labels | 贴标签、按标签选（第 11 章同款） |
| 名单是活的 | 缩扩容/自愈/发布 → 名单自动增删 | 改数字的是你，改名单的是循环 |
| 内部总机 | ClusterIP（默认） | 集群内互访，服务名即 DNS |
| 墙上门牌 | NodePort 30000–32767 | 每台节点开门，实验主力 |
| 大楼正门 | LoadBalancer | 云厂商的公网入口，kind 里 pending |
| 幕后电工 | kube-proxy（iptables / IPVS） | 规则自动维护，会用先于懂底层 |
| 统一大门 | Ingress + Ingress Controller | 规则与执法分离，七层按 host/path 分流 |
| server 块马甲 | host→server_name、path→location、backend→proxy_pass | 卷 2 第 8 章换马甲 |
| 全景链 | NodePort/LB → Ingress → Service → Pod | 外有 DNS 站岗，内靠名单分流 |
| 三查 | endpoints 空 / targetPort 错 / 探针没过 | 名单、工位、体检 |
| 503 速记 | 名单空；502 拨通没人接；404 没认出你 | 先分码，再查层 |

读表的姿势：顺着「类比」列把整章串成一句话——**用户只认大门与总机，Pod 的生死与 IP 漂移全部被消化在名单的自动增删里；排障时自外向内过四道门卫，每个错误码都指向其中一道**。第 9 章 9.2.6 那句「发现靠 DNS」的口诀，至此兑现成你手上的四步卡：开总机、看号码、看名单、拨号验证。

下一章解决「接线员的钱包与行李」：配置从哪来（ConfigMap / Secret）、数据往哪去（Volume / PVC）——把「无状态的计算 + 外置的状态」的另一半补齐，WordPress 全家桶搬上集群的地基就打完了。

---

## 动手练习

**练习 1（总机全流程）**：接第 11 章的 demo-web，完成并记录：写 Service YAML（ClusterIP，port 80 → targetPort 8080）→ apply → get svc 抄下 CLUSTER-IP → get endpoints 抄下名单 → `kubectl run --rm` 的 busybox wget 服务名验证 → 手工把某个 Pod 的标签改成 `app: demo-x`（`kubectl label pod 名字 app=demo-x --overwrite`）→ 再看 endpoints 并重拨一次。回答：名单少了谁？为什么？改回标签后名单多久恢复？

**练习 2（三查实战）**：故意制造三种病并逐一确诊——（a）Service selector 写成 `app: demo-webs`；（b）targetPort 写成 80（容器实际听 8080）；（c）给 demo-web 加一个指错路径的 readinessProbe（第 11 章）。每种病先预测症状（503 / refused / 名单空），再用 12.6 的命令验证，把「预测 → 实测 → 病根」写成三行排障日志（卷 2 老规矩：现象、命令、结论三行齐全）。

**练习 3（大门立起来）**：按 ingress-nginx 官方 kind 指南：kind 集群配置加 extraPortMappings（80/443 → 本机）重建集群 → apply 官方 kind 版清单 → 等 ingress-nginx-controller Pod 就绪 → 写 12.4.3 的 Ingress YAML 并 apply → 本机 /etc/hosts 加 `127.0.0.1 demo.example.com` → curl 验货。把「apply 清单到 curl 200」之间经过的每一站标注在 12.5 的图上，并回答：哪几站你能亲眼看到证据？

> **参考答案**：
> 1. 名单里少了被改标签的那只 Pod——工牌与 selector 对不上，自动除名。这正是「名单自动维护」的反向演示：流量由其余副本承担，服务无感；恢复标签后，控制循环秒级把它加回名单。
> 2. （a）endpoints 变 `<none>`，访问 503/超时——selector 没对上；（b）endpoints 显示 `10.244.x.x:80`，wget 报 connection refused——拨通了没人接的工位；（c）Pod READY 0/1，endpoints 逐渐把它除名——体检不过不给接客。三个病共用第一查（get endpoints），但病根分属 selector / 端口 / 探针三处，改 YAML 重新 apply 才是正解。
> 3. 可亲眼验证的站：DNS（hosts 解析出 127.0.0.1）、大门（ingress-nginx-controller 的 Pod 与日志）、总机（get svc）、名单（get endpoints）；Pod 内那一站可用一次性容器直测补上。curl -v 里还能看到 `Server: nginx` 响应头——门卫队长的工牌。
