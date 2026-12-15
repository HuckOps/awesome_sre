---
title: "第 13 章 配置、密钥与存储：状态的去处"
sidebarTitle: "第 13 章 配置与存储"
---

# 第 13 章 配置、密钥与存储：状态的去处

> 第 12 章收尾留了两问：接线员的钱包与行李——配置从哪来，数据往哪去。这一章就答这两问：镜像不可变（第 1、7 章的奶牛思想），所以配置不能烧进镜像、数据更不能住进容器，它们各有各的去处——明文配置进 **ConfigMap**，口令进 **Secret**，要活过 Pod 生死的数据进 **Volume/PVC**。学完本章，第 14 章把 WordPress 全家桶搬上集群时，地基就齐了。

> **本章目标**
> - 能说清「镜像不可变」推出「配置与数据必须外置」的因果链，并用 12-Factor 第三条一句话向别人解释。
> - 会用 env 注入与文件挂载两种方式消费 ConfigMap，并说清为什么改了 ConfigMap 要重启 Pod 才生效。
> - 能一句话点破「base64 不是加密」，说出 Secret 真正的两道防线（etcd 静态加密 + RBAC），并走通口令注入全流程。
> - 能用「租铺面」的比喻讲清 PVC、PV、StorageClass 三层的分工，跑通 PVC + Pod 挂载，并用删 Pod 实验亲眼验证数据存活。
> - 能说出 StatefulSet 与 Deployment 的一句话差别，并对「数据库要不要上 K8s」给出有依据的判断。

<br />

## 13.1 两问定章：配置从哪来，数据往哪去

**这一节解决什么问题：前三章把「计算」搬进了集群，还有两样东西没安排住处——配置与数据。先想清楚它们为什么不能住在镜像里，再领本章的地图。**

### 13.1.1 镜像不可变：连「座位」都拆了

这一节解决一个问题：配置和数据，为什么不能像依赖包一样直接装进镜像？

第 1 章立过规矩：**镜像像 git 里的一次 commit——不可变**；第 7 章把它推成方法论：**奶牛不是宠物**——容器生来就用来删除和替换，「修容器」的正解是改基因、换个体。这套思想还有一个不太显眼的推论，本章正式收账：**既然每只 Pod 随时可能被焚毁重建，那么一切「要活过一次重建的东西」都不能住在镜像或容器里**。配置要能改而不重新构建镜像（改个参数不该是一次发布）；数据要活几年（镜像发布以天计）。所以两者的去处只有一个方向：**外置**——交给集群统一托管，用的时候挂载或注入进容器。

第 11 章说过「消失即重建是常态，不是故障」——这句话对 Pod 里的进程成立，对配置与数据同样成立。把一只 Pod 的完整输入摆开，就得到本章的地图：

```mermaid
flowchart LR
    IMG["镜像<br/>基因：代码与依赖"] --> POD["Pod"]
    CM["ConfigMap<br/>随船文件柜：公开配置"] --> POD
    SEC["Secret<br/>上锁柜：口令与凭据"] --> POD
    VOL["Volume / PVC<br/>租来的铺面：数据"] --> POD
    POD --> C["容器进程<br/>四路输入齐全才开工"]
```

读图：镜像管「程序从哪来」，ConfigMap 管「参数是什么」，Secret 管「钥匙是什么」，Volume 管「数据存哪里」——四路输入在容器出生那一刻会齐。第一路第 3、4 章已经讲透，后三路就是本章 13.2、13.3、13.4 三节。

### 13.1.2 12-Factor 第三条：配置是环境，不是基因

这一节解决一个问题：「外置」这套做法有没有出处？——有，云原生的老军规。

第 7 章讲日志时引过 **12-Factor（The Twelve-Factor App，云原生应用的十二条军规）** 第十一条「日志是事件流」；本章轮到**第三条：把配置存于环境（Store config in the environment）**——配置与代码严格分离，同一份镜像跑遍开发、测试、生产，环境之间的差别只在注入的配置。落到 K8s：镜像一个 tag 走天下，测试集群注入测试配置、生产集群注入生产配置——**换环境不换镜像**。这正是第 3 章「一次构建、处处运行」的完整形态：以前只做到了「换机器不重新构建」，现在连「换环境」也不用重新构建了。

> **SRE 贴士**：拿到一个配置项，先问一句「**它泄露了会怎样**」：泄露了只是行为出错（日志级别、功能开关、站点标题）——进 ConfigMap；泄露了就是凭据失窃（口令、API Token、证书私钥）——进 Secret。这一问就是第 9 章 9.2.5 分级表的口诀版，两秒完成分级；别把口令随手写进 ConfigMap，也别为一个日志级别兴师动众上 Secret。

<br />

## 13.2 ConfigMap：随船文件柜

**这一节解决什么问题：明文配置怎么登记进集群、怎么递进容器？两种用法各是什么脾气？为什么改了 ConfigMap 必须 Pod 重启才生效？**

### 13.2.1 两种用法总览

这一节解决一个问题：ConfigMap（ConfigMap，配置映射——把明文配置整本登记进集群账本的对象）登记好之后，怎么送到容器手里？

两条路，对应两种消费习惯：

| 用法 | YAML 关键字 | 容器里长什么样 | 适合 |
| --- | --- | --- | --- |
| 注入环境变量 | `env` + configMapKeyRef | `LOG_LEVEL=info` 这样的环境变量 | 读环境变量的应用（第 6 章 compose 的同款习惯） |
| 挂载成文件 | `volumes` + configMap | 一个真实的配置文件出现在指定目录 | 只认配置文件的老程序——nginx、redis 的经典姿势 |

先造柜子。kubectl 一条命令登记一本两行的账：

```bash
kubectl create configmap demo-conf \
  --from-literal=LOG_LEVEL=info \
  --from-literal=GREETING=hello-from-configmap
```

示例输出（你的环境会略有不同）：

```text
configmap/demo-conf created
```

<!-- TODO-VERIFY: kubectl create configmap demo-conf --from-literal -->

```bash
kubectl get configmap
```

示例输出（你的环境会略有不同）：

```text
NAME        DATA   AGE
demo-conf   2      30s
```

<!-- TODO-VERIFY: kubectl get configmap -->

读法：DATA 列是「这本账有几行」——两个 --from-literal 就是两行键值；kube-system 等分区里还能看到集群自装的 ConfigMap（kubelet、coredns 的配置都是这么管的），先不用管。

### 13.2.2 用法一：注入环境变量——YAML 逐行读

这一节解决一个问题：Pod 的谱子里怎么声明「这个变量的值从 demo-conf 取」？

在 11.3.2 那份 demo-web 谱子的 containers 段补一段 env，整份长这样：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-web
  labels:
    app: demo-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-web
  template:
    metadata:
      labels:
        app: demo-web
    spec:
      containers:
        - name: web
          image: nginx:1.26-alpine
          env:                       # ——本节新增：配置注入从这行开始
            - name: LOG_LEVEL        # 变量名：容器里叫什么
              valueFrom:             # 值不写死，从别处取
                configMapKeyRef:     # 处：从 ConfigMap 取
                  name: demo-conf    # 哪本账
                  key: LOG_LEVEL     # 哪一行
            - name: GREETING
              valueFrom:
                configMapKeyRef:
                  name: demo-conf
                  key: GREETING
```

逐行读三处：**name** 是变量在容器里的名字（你起）；**valueFrom** 表示「值不写死在谱子里」——这正是与第 6 章 compose `environment:` 写死值的分水岭；**configMapKeyRef** 三行是「取货地址」：账名 + 行名。apply 交单（模板变了，第 11 章 11.5 的滚动自动开始）：

```bash
kubectl apply -f demo-web.yaml
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web configured
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-7d9f8b6c5-2xkqz    1/1     Running   0          3m
demo-web-7d9f8b6c5-8hztp    1/1     Running   0          3m
```

<!-- TODO-VERIFY: apply demo-web.yaml（含 env 注入段）与 get pods -->

进容器验货：

```bash
kubectl exec deploy/demo-web -- env | grep LOG_LEVEL
```

示例输出（你的环境会略有不同）：

```text
LOG_LEVEL=info
```

<!-- TODO-VERIFY: kubectl exec deploy/demo-web -- env | grep LOG_LEVEL -->

读法：容器里的进程照常读环境变量，一行代码不用改——改的只是「值从哪来」。

### 13.2.3 用法二：挂载成文件——nginx 的 K8s 住法

这一节解决一个问题：只认配置文件的程序怎么办？——把 ConfigMap 挂载成真实文件。

再登记一本「文件型」账，键名直接当文件名：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo-site
data:
  index.html: |                    # 竖线：多行文本，保留换行
    <h1>第 13 章：配置从 ConfigMap 来</h1>
```

然后起一只 nginx，把这本账挂进站点目录：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.26-alpine
      volumeMounts:
        - name: site               # 挂载点起的名
          mountPath: /usr/share/nginx/html   # 在容器里出现的目录
          readOnly: true           # 第 5 章 :ro 最小权限的 K8s 写法
  volumes:
    - name: site                   # 与上面的名字对上
      configMap:                   # 卷的来源：一本 ConfigMap
        name: demo-site
```

逐行读：volumes 段声明「有一卷，来源是 ConfigMap demo-site」；volumeMounts 段声明「把这卷挂到哪个目录」——两段靠 name 对上号，结构与第 5 章 `-v 卷名:容器路径:ro` 完全同构，只是从命令行参数变成了两段 YAML。apply 之后验货：

```bash
kubectl apply -f demo-site-cm.yaml
kubectl apply -f demo-nginx.yaml
kubectl exec demo-nginx -- cat /usr/share/nginx/html/index.html
```

示例输出（你的环境会略有不同）：

```text
configmap/demo-site created
pod/demo-nginx created
<h1>第 13 章：配置从 ConfigMap 来</h1>
```

<!-- TODO-VERIFY: apply demo-site ConfigMap 与 demo-nginx Pod 后 exec cat index.html -->

读法：ConfigMap 里的每个键，都成了挂载目录下的一个真实文件——nginx 照常读盘上的文件，浑然不知这文件是账本变的。只想挂单个文件、不顶掉整个目录时，用 subPath 字段指明文件名，知道有这一手即可。

顺带补上「整包注入」的另一半：**envFrom（env 整包倒注——把一本 ConfigMap 的每一行都变成环境变量，键名即变量名）**。它省掉逐条声明的功夫，代价是「哪个变量从哪来」不再一目了然——第 6 章 6.6 节说过本书偏爱显式占位符，同一条品味：**宁可三行显式，不要一行整包**。

### 13.2.4 对照 compose：同一思想换了收口

这一节解决一个问题：这些字段在第 6 章见过亲戚吗？——见过，把两边对齐：

| 第 6 章 compose | 本章 K8s | 一句话 |
| --- | --- | --- |
| `environment: LOG_LEVEL=info`（值写死在谱子） | `env: value: info` | 写死：改值就要改谱 |
| `${VAR}` 从 .env 插值 | `env.valueFrom.configMapKeyRef` | 值住在别的文件或对象里 |
| `env_file: .env` 整包注入 | `envFrom.configMapRef` | 整包倒进环境 |
| 口令 `${MARIADB_PASSWORD}`（真值在 600 的 .env） | `env.valueFrom.secretKeyRef` | 口令另有住处——13.3 节 |

读表：思想一字未改——**配置与谱子分离、口令与配置分离**（第 9 章 9.2.5），变的只是「分离之后值住在哪」：单机时代是宿主机上的一个 .env 文件，集群时代是账本里的一个对象。你已经会的心法原样平移，不用重学。

### 13.2.5 改了 ConfigMap，Pod 为什么没变：不可变思想的涟漪

这一节解决一个问题：把 GREETING 改成新值，容器里的变量却纹丝不动——是 bug 吗？

不是 bug，是 9.4.2 控制循环思想的直接推论。把生效链画出来：

```mermaid
flowchart LR
    A["apply 新版 ConfigMap<br/>账本已更新"] --> B{"注入方式？"}
    B -->|"env 注入"| C["变量在容器出生时定格<br/>旧容器读不到新值"]
    B -->|"文件挂载"| D["kubelet 更新挂载点文件<br/>重不重读看应用"]
    C --> E["rollout restart<br/>重建 Pod 才吃到新值"]
    D --> E
```

读图：env 注入的值是**容器出生那一刻**从账本抄的快照——第 1 章说镜像不可变，这里再进一步：**容器的环境在出生时也定格了**。这不是疏漏，而是不可变思想的一致延伸：与其让运行中的容器「悄悄变心」，不如让它死一次、带着新配置重投胎。改账本，然后：

```bash
kubectl rollout restart deployment/demo-web
kubectl get pods
```

示例输出（你的环境会略有不同）：

```text
deployment.apps/demo-web restarted
NAME                        READY   STATUS    RESTARTS   AGE
demo-web-5c4b9d7f2-j3vwp    1/1     Running   0          20s
demo-web-5c4b9d7f2-m8qzd    1/1     Running   0          12s
```

<!-- TODO-VERIFY: rollout restart demo-web 后 get pods（新编号、AGE 归零） -->

读法：Pod 编号中段换新（新账房，11.5 的机制）、AGE 归零——这就是「重启」在 K8s 里的真身：**不是重启进程，是换一只 Pod**。文件挂载的值则是另一番脾气：kubelet 会把账本的新值写进挂载点（约一分钟内），但应用要不要重新读，取决于它自己支不支持热加载（nginx 要 `nginx -s reload`）。两条路殊途同归的默认动作就是 rollout restart——**改账本 ≠ 改世界，中间还隔着一次重建**，第 9 章 9.2.5 埋的这句预告在此兑现。

> **SRE 贴士**：改配置立一条三步纪律：**改 ConfigMap → rollout restart → 进容器验证新值**，三步写进变更记录（卷 2 第 13 章的老规矩）。最危险的是第三步被跳过——「我改了」和「它生效了」之间隔着一个可被遗忘的动作，靠纪律把它焊死。

<br />

## 13.3 Secret：上锁的那半边柜子

**这一节解决什么问题：口令也住集群账本吗？——住，但要换一只柜子。先点破一个流传最广的误解，再立真正的防线，最后走通口令注入全流程。**

### 13.3.1 base64 不是加密：一句话点破

这一节解决一个问题：Secret 存进账本前那串「乱码」，是不是加密？

一句话点破：**base64 不是加密，只是编码——把任意字节翻译成纯文本字母表的换写法，谁都能解，连钥匙都不需要。**眼看为实：

```bash
echo 'UzNjcmV0XzIwMjYh' | base64 -d
```

示例输出（你的环境会略有不同）：

```text
S3cret_2026!
```

<!-- TODO-VERIFY: echo base64 串 | base64 -d 解码演示 -->

读法：一条管道就把「密文」打回原形。那 Secret 图它什么？两件小事：其一，口令里常有引号、换行这类会搅乱 YAML 的字符，编码后才能安分地待在账本里；其二，**清单见得了光**——口令不再明文印在 YAML 里，git diff、屏幕共享、同事翻阅时看到的只是编码串。但请拿捏分寸：这是**窗帘，不是墙**——防「顺手看到」，防不了「有心人」。

### 13.3.2 真防线：etcd 静态加密 + RBAC

这一节解决一个问题：那口令的安全到底靠什么？——靠两道闸，各管一边。

**其一，静态加密（Encryption at Rest，账本落盘前先把 Secret 的值加密）**——管「账本被偷」：有人偷走 etcd 的磁盘，读到的也是密文（需在集群配置里显式开启，生产必配）；**其二，RBAC（Role-Based Access Control，基于角色的访问控制——第 9 章 9.3.1 的「前台门禁」）**——管「人越权」：谁能 get secret、谁只能看 Pod，卡在前台。一句话立骨：**编码管展示形态，加密管落盘，RBAC 管人心**——三件事别混为一谈。本书入门卷点到为止，生产前务必按官方文档补齐这两道闸（第 9 章 9.6 警告过的「集群安全课」，在这里分量最重）。

### 13.3.3 创建与挂载：口令注入全流程

这一节解决一个问题：口令怎么入库、怎么递进容器？

先造柜子（generic 是「通用型」Secret 的类型名，从字面键值创建时用它）：

```bash
kubectl create secret generic demo-db-secret \
  --from-literal=DB_PASSWORD='S3cret_2026!'
kubectl get secrets
```

示例输出（你的环境会略有不同）：

```text
secret/demo-db-secret created
NAME             TYPE     DATA   AGE
demo-db-secret   Opaque   1      15s
```

<!-- TODO-VERIFY: kubectl create secret generic demo-db-secret 与 get secrets -->

看一眼账本里的真身（重点看 data 段）：

```bash
kubectl get secret demo-db-secret -o yaml
```

示例输出（你的环境会略有不同，uid 等字段已省略）：

```text
apiVersion: v1
kind: Secret
metadata:
  name: demo-db-secret
type: Opaque
data:
  DB_PASSWORD: UzNjcmV0XzIwMjYh
```

<!-- TODO-VERIFY: kubectl get secret demo-db-secret -o yaml -->

读法：对比 13.2.1 的 ConfigMap——ConfigMap 的 data 是明文，Secret 的 data 是 base64 串（13.3.1 已证明它一捅就破）；DATA 列为 1，一行口令。

注入与 ConfigMap 只差一个关键字——configMapKeyRef 换成 secretKeyRef：

```yaml
          env:
            - name: DB_PASSWORD          # 容器里的变量名（应用照常读）
              valueFrom:
                secretKeyRef:            # ——处：从 Secret 取
                  name: demo-db-secret
                  key: DB_PASSWORD
```

注意一个「反直觉但贴心」的细节：容器里读到的值是**解码后的明文**——应用无感。挂载同理，而且适用于 ConfigMap 与 Secret 两边：**挂载进容器后，应用读文件的习惯完全不变，改的只是「文件从哪来」**——把 Secret 卷挂到 /run/secrets/ 目录，就是第 8 章 `*_FILE` 手法的集群版（环境变量会经 /proc、崩溃日志透风，第 8 章的提醒在集群里照旧成立，口令类优先挂文件）：

```yaml
          volumeMounts:
            - name: creds
              mountPath: /run/secrets
              readOnly: true
      volumes:
        - name: creds
          secret:
            secretName: demo-db-secret
```

还有两类特殊住户提前报名，遇见时不再陌生：**TLS 型 Secret**（type 为 kubernetes.io/tls，装 tls.crt 与 tls.key——第 12 章 Ingress 的 tls.secretName 指的就是它）；**拉镜像凭据**（imagePullSecrets——第 11 章 11.6 排障时预告过的「私有仓库缺凭据」，正解就是它）。

### 13.3.4 口令治理第三代：从 chmod 600 到 Secret

这一节解决一个问题：卷 3 第 5 章的口令治理、第 6 章的 .env，到 Secret 是什么关系？——同一门手艺的第三代。

| 代际 | 住法 | 出处 | 权限靠什么执行 |
| --- | --- | --- | --- |
| 第一代 | 应用配置文件里的明文（640） | 卷 3 第 5 章 | 文件系统权限 |
| 第二代 | .env（chmod 600、不进 git、${} 插值） | 第 6 章 6.6 | 文件系统权限 |
| 第三代 | Secret（值不入清单、集中引用、可轮换） | 本章 | apiserver 的 RBAC |

读表的关键在最后一列：**600 管的是「这台机器上这份文件」，Secret 把口令从「某台机器的文件」升级成「集群里可声明、可挂载、可轮换的对象」，权限的执行者从文件系统换成前台门禁**。第 6 章练下的习惯原样平移：单一事实源（多处 Deployment 引用同一把 key）、改后重启（.env 改了要 up -d，Secret 改了要 rollout restart——13.2.5 的涟漪照旧）。生产再往前一步是外部密钥库：**Vault（专业密钥管理系统）加 external-secrets（把外部密钥库同步成集群 Secret 的控制器）**——真值住外部、集群里只是同步副本，轮换、审计、过期全自动；地图在第 15 章展开，这里先记住方向：**Secret 不是终点，是「口令进集群」的第一站**。

> **警告**：Secret 的 YAML 清单同样**绝不许进 git**——一旦有人图省事把 `kubectl get secret -o yaml` 的输出（含 base64 串，一解即明）存进仓库，等于把第 6 章 6.6 的 .env 警告原样重犯，只是多裹了一层窗帘。清单进 git 的只有「引用 Secret 的 Deployment」，真值要么 --from-literal 现场敲，要么走外部密钥库同步。万一已经提交：按凭据泄露处理，**立即轮换口令**——git 历史里删不干净（第 6 章同款结论）。

> **SRE 贴士**：`kubectl get secret -o yaml` 的输出等同口令明文，截图、贴群、发工单前先过脑子；请别人排查时给「Secret 名 + key 名」，不给值本身。轮换节奏照卷 3 第 5 章的制度执行——对象化之后轮换反而更省事：改一处 Secret、重启消费它的 Deployment，全局生效。

<br />

## 13.4 Volume：Pod 的命与数据的命

**这一节解决什么问题：Pod 随生随灭，数据要活几年——两条生命周期怎么各过各的？emptyDir、hostPath、PV/PVC/StorageClass 各是什么脾气？**

### 13.4.1 两条生命线

这一节解决一个问题：第 5 章「数据与容器分离」到了集群，变成什么？

变成一对更锋利的对照：**Pod 的命以分钟计（消失即重建，第 11 章），数据的命以年计（订单、文章、上传文件）**。第 5 章的解法是卷（Volume，数据卷——独立于容器生命周期的存储区），集群版思想一字不改，只是住户名单加长：

```mermaid
flowchart TD
    A["Pod 出生"] -->|"挂载"| B["Volume<br/>数据住处"]
    A -->|"死亡：可写层与<br/>emptyDir 随身清空"| C["Pod 消亡"]
    B -->|"数据原地不动<br/>等下一只 Pod 来挂"| D["新 Pod 出生<br/>数据满血承接"]
    C -.->|"永不陪葬"| B
```

读图：Pod 与卷是**雇佣关系，不是夫妻关系**——Pod 死，卷不殉葬；新 Pod 按名来挂，数据无缝承接。这就是 5.3.3「删容器数据还在」实验的集群版预告，13.4.5 亲手跑一遍。K8s 的卷分三档，一张表立骨架：

| 卷类型 | 生命周期 | 一句话类比 | 用在哪 |
| --- | --- | --- | --- |
| emptyDir | 与 Pod 同生共死 | 随船的一次性周转箱 | 临时缓存、同 Pod 双容器共享目录 |
| hostPath | 跟节点盘走 | 直挂节点的车库（第 5 章 bind mount 的亲戚） | 节点级系统组件，业务慎用 |
| PV / PVC | 独立于 Pod，集群级资产 | 租来的铺面 | 数据库、上传文件——一切要活过 Pod 的数据 |

### 13.4.2 emptyDir：与 Pod 同生共死

这一节解决一个问题：有些数据就是「Pod 活多久它活多久」，也要兴师动众上 PVC 吗？——不用，emptyDir 三行搞定。

**emptyDir（空目录卷——Pod 出生时建、消亡时清空的临时卷）**，谱子：

```yaml
      volumes:
        - name: scratch
          emptyDir: {}             # 空对象：出生建、死亡清
```

典型用法两件：Pod 内多容器共享一个工作目录（一侧生产、一侧加工）；给排序、压缩这类吃临时磁盘的进程一个甩手柜台。它默认落在节点的临时目录，加 `medium: Memory` 则变成内存卷——第 5 章 tmpfs 的亲戚，散会即擦。**记住它的身份：这不是持久化，是「与 Pod 同生共死的便签」**——Pod 重建（滚动更新、节点搬迁、自愈补位）它就清零，谁把它当仓库用，谁就会在某个凌晨发现数据随 Pod 一起蒸发。

### 13.4.3 hostPath：节点盘直挂——bind mount 的集群亲戚

这一节解决一个问题：像第 5 章 bind mount 那样直接挂节点上的目录行不行？——行，但它的危险也被原样放大了。

**hostPath（宿主路径卷——把节点机器上的一个目录或文件原样挂进容器）**：

```yaml
      volumes:
        - name: node-log
          hostPath:
            path: /var/log
            type: Directory        # 目录必须存在，否则 Pod 拒起
```

它像 bind mount（第 5 章），但第 5 章警告过的坑在集群里全部加重一档：**其一，绑死节点**——第 9 章说过 K8s 的看家本领是「节点挂了把 Pod 搬去别的节点」，Pod 一搬家，hostPath 指向的是新节点上的同名目录，数据却留在旧节点——**自愈的前提被这一行拆了**；**其二，污染节点**——容器往挂载目录里写什么，节点盘就脏什么，多只 Pod 抢同一目录还会互相踩。它的正当住户其实很窄：节点级系统组件（**DaemonSet（守护副本集——每台节点必挂一只的系统级 Pod，日志采集、监控探针常这么部署）** 挂 /var/log 收日志之类）——普通业务 Pod 的清单里出现 hostPath，先问为什么。

> **警告**：hostPath 有两条红线，碰了就是**把整个节点交出去**：挂 `/`（根目录）——容器里 rm 一把，烧的是节点机全家；挂 `/var/run/docker.sock`——等于把节点的容器指挥权递出去（第 5 章 5.7.3 单机版警告的集群加重，第 8 章整章讲过这只套接字的分量），拿到它的人可以起特权容器、看遍节点上所有 Pod 的秘密。确有必要的系统组件也要守两条：路径最小化（只挂需要的那个文件）、一律 readOnly；业务 Pod 里见到 hostPath 指向 / 或 docker.sock，直接打回。

### 13.4.4 PV、PVC、StorageClass：租铺面的三层生意

这一节解决一个问题：业务想「要一块能活过 Pod 生死的盘」，为什么要拆成三个对象？——因为「租铺面」本来就是三方的生意。

用一个贯穿后半章的类比——**租铺面**：你想开店（Pod 要存数据），流程从来不是自己去砌房，而是三步：递租约申请、中介兑现、入住铺面。三个对象正好对应：

| 对象 | 全称 | 租铺面角色 | 谁来写 |
| --- | --- | --- | --- |
| PVC | PersistentVolumeClaim（持久卷声明） | 租约申请：要多大面积、什么位置要求 | 业务方（Pod 的谱子旁边） |
| PV | PersistentVolume（持久卷） | 实际铺面：集群里真实存在的一块存储 | 系统、管理员（或中介自动盖） |
| StorageClass | 存储类 | 按需盖房的中介：你出申请，它调施工队盖新铺面 | 集群管理员配一次 |

分工的妙处在**解耦**：业务方只写 PVC（不必知道盘在哪、什么型号）；存储的细节归 StorageClass 与它背后的**供应者（Provisioner，施工队——接到租约自动盖出 PV 的程序）**。这套「申请即兑现」的机制叫**动态供应（Dynamic Provisioning，PV 不再手工预造、按租约现盖）**。回扣第 10 章 10.3.2 施工日志的第 6 步——`Installing StorageClass` 装的 local-path-provisioner，就是 kind 集群里提前入驻的那位中介：

```mermaid
flowchart LR
    POD["Pod<br/>按 claimName 挂卷"] --> PVC["PVC 租约申请<br/>1Gi、单节点读写"]
    PVC -->|"按类找中介"| SC["StorageClass<br/>standard"]
    SC -->|"调施工队现盖"| PV["PV 实际铺面<br/>pvc-4f8a…"]
    PV --> NODE["节点盘或云盘<br/>数据真身"]
```

读图：Pod 按名挂 PVC（claimName），PVC 按类找 StorageClass，中介调供应者盖出 PV——**每一层只认识相邻一层**，业务与存储彻底解耦。第 9 章 9.2.6 速查表里 compose `volumes:` 对应的「PV/PVC 对象」，落点就在这三层。

### 13.4.5 完整示例：PVC + Pod 逐行读，删 Pod 验数据

这一节解决一个问题：三层生意怎么落成两份 YAML？——租约一份、住户一份，apply 完做一次第 5 章同款实验。

先递租约（demo-data-pvc.yaml）：

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-data                 # 租约的门牌，等会儿按名引用
spec:
  accessModes:
    - ReadWriteOnce               # 单节点读写（13.4.6 详读三种模式）
  storageClassName: standard      # 指定中介：kind 自带的这家
  resources:
    requests:
      storage: 1Gi                # 租多大面积
```

再写住户（demo-writer.yaml）：

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-writer
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sleep", "3600"]  # 让 Pod 活着供验证
      volumeMounts:
        - name: data              # 挂载点起名
          mountPath: /data        # 数据在容器里出现的目录
  volumes:
    - name: data
      persistentVolumeClaim:      # 卷的来源：一张租约
        claimName: demo-data      # 按门牌领铺面
```

逐行读：PVC 侧三行是租约三要素——**面积（storage）、位置要求（accessModes）、走哪家中介（storageClassName）**；Pod 侧两段结构与 13.2.3 挂 ConfigMap 完全同构，只是来源从 configMap 换成 persistentVolumeClaim——**对容器来说，挂什么来源的卷，动作一模一样**。apply 并验租：

```bash
kubectl apply -f demo-data-pvc.yaml
kubectl apply -f demo-writer.yaml
kubectl get pvc
```

示例输出（你的环境会略有不同）：

```text
persistentvolumeclaim/demo-data created
pod/demo-writer created
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
demo-data    Bound    pvc-4f8a1c2d-3e5b-6f7a-8b9c-0d1e2f3a4b5c   1Gi        RWO            standard       90s
```

<!-- TODO-VERIFY: apply demo-data-pvc.yaml 与 demo-writer.yaml 后 get pvc -->

往铺面里放点值钱货，然后做本章的点睛实验——**删 Pod，验数据**（5.3.3 的集群版）：

```bash
kubectl exec demo-writer -- sh -c 'echo "重要数据 2026-12-16" > /data/note.txt && cat /data/note.txt'
kubectl delete pod demo-writer
kubectl apply -f demo-writer.yaml
kubectl exec demo-writer -- cat /data/note.txt
```

示例输出（你的环境会略有不同）：

```text
重要数据 2026-12-16
pod "demo-writer" deleted
pod/demo-writer created
重要数据 2026-12-16
```

<!-- TODO-VERIFY: 写 note.txt → 删 demo-writer → 重建 → cat 验数据仍在 -->

读法：新 Pod 是全新造的（可写层一片空白），挂上同一张租约，数据一行没少——**Pod 换代，铺面不动**。与 5.3.3 对读：那次的主角是 docker 卷，这次是 PVC；「数据与容器分离」从单机码头平移到集群港口，思想零改动。别忘了卷 3 第 4 章那条铁律在集群里原样生效：**PVC 是持久化，不是备份**——节点盘烧了、PVC 手滑删了，数据照样没，备份纪律一条不豁免。

### 13.4.6 get pvc 逐列读：租约兑现了没有

这一节解决一个问题：get pvc 那一行七八列，每列在说什么？

```text
NAME         STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
demo-data    Bound    pvc-4f8a1c2d-3e5b-6f7a-8b9c-0d1e2f3a4b5c   1Gi        RWO            standard       90s
```

逐列读：

- **NAME**：租约名（你起的门牌）；
- **STATUS**：Bound＝已兑现（租约有主、铺面到手）。刚 apply 时可能短暂 Pending——kind 的中介是「等第一只租户出现才盖房」（下一张表里的 WaitForFirstConsumer），Pod 起来即变 Bound；长期 Pending 则是三层生意哪一环断了（类名写错、供应者没装），`kubectl describe pvc demo-data` 的 Events 会直说；
- **VOLUME**：兑现到的铺面编号（PV 的名字，pvc- 前缀加随机串——系统盖的房，编号是它的身份证）；
- **CAPACITY**：到手面积 1Gi——注意是「实际到手」，对照租约的 requests 读；
- **ACCESS MODES**：RWO＝ReadWriteOnce（单节点读写）。三种模式一张小表：

| 缩写 | 全称 | 大白话 | 适合 |
| --- | --- | --- | --- |
| RWO | ReadWriteOnce | 单间独占：一个节点挂载读写 | 数据库、单副本应用（最常用） |
| ROX | ReadOnlyMany | 公共阅览室：多节点只读 | 配置分发、静态资源 |
| RWX | ReadWriteMany | 大通铺：多节点同时读写 | 共享文件场景（要网络文件系统撑腰） |

- **STORAGECLASS**：经哪家中介兑现；**AGE**：租约房龄。

再看一眼中介名册，两个列名认识一下：

```bash
kubectl get storageclass
```

示例输出（你的环境会略有不同）：

```text
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  5m
```

<!-- TODO-VERIFY: kubectl get storageclass -->

逐列读：**PROVISIONER** 是施工队（rancher.io/local-path——在节点目录上盖铺面，实验专用）；**RECLAIMPOLICY（回收策略——租约退了之后铺面怎么处置）**：Delete＝退租即拆房（PV 与数据一起没），Retain＝退租留房（数据还在，等管理员处置）——**生产上要数据的老铺面配 Retain**，防手滑；**VOLUMEBINDINGMODE** 的 WaitForFirstConsumer 就是 STATUS 列短暂 Pending 的原因。补一句 kind 的特性：它的策略是 Delete——删 PVC 时实验数据随租约陪葬，正好用来练「先备份再删」（第 14 章收尾的真账）。

> **SRE 贴士**：挂载之后照例体检——`kubectl describe pod demo-writer` 的 Volumes 与 Mounts 段，核对「卷名、来源（Claim 或 ConfigMap 或 hostPath）、挂到哪、readOnly」四个字段——与第 5 章 docker inspect 的 Mounts 体检单是同一张表换了格式；挂了没用、名字对不上、readOnly 漏标，都在这两段现形。

> **SRE 贴士（生产 vs 实验室）**：kind 的 standard 中介是「单机节点盘」——实验专属，Pod 搬家数据就断（13.4.3 同款问题）。生产的 PVC 背后要换真正的网络存储：云盘（各云的 CSI 驱动）或集群内分布式存储（Rook/Ceph 之类）——形状不变，还是「PVC 申请、StorageClass 兑现」，只是施工队从 local-path 换成专业队。YAML 里一行 storageClassName 的差别，就是实验室与生产的分界线之一。

<br />

## 13.5 StatefulSet 一句：带身份的副本集

**这一节解决什么问题：Deployment 的三胞胎能随便换，数据库受得了吗？——受不了，所以有 StatefulSet。**

Deployment 复印的 Pod 是匿名三胞胎：随机编号、随时焚毁、重建后换名——无状态应用无所谓，**数据库受不了**：卷要对号入座（db-0 用 A 仓、db-1 用 B 仓），重启之后还得是原来那位。**StatefulSet（有状态副本集——给每只副本发固定工牌与专属仓库的控制器）** 就是补丁：副本叫 db-0、db-1、db-2（固定编号，重建后还是这个名字），网络身份稳定（db-0.db-svc 这样的固定域名），且每只副本一张**专属 PVC**（volumeClaimTemplate 按模板自动发租约）——**带身份的副本集**，一句话记住。它正是卷 3 一整卷反复印证的那个判断的集群对应物：**数据库是状态之王**——第 3 章的数据目录 /var/lib/mysql 金贵、第 4 章的备份是最后防线、第 7 章的主从对账分毫不能错，全部指向「状态不能乱」。StatefulSet 的全部设计就为「对上号」三字服务。写法与 Deployment 高度相似（kind 换成 StatefulSet、补一个 serviceName），第 14 章综合实战会点到实物，这里立住概念即可。

<br />

## 13.6 清醒专段：数据库到底要不要搬上集群

**这一节解决什么问题：本章把持久化的家什都备齐了，最后一节必须泼冷水——数据库上 K8s，是正解还是赶时髦？**

### 13.6.1 两种姿势

这一节解决一个问题：真要在 K8s 上跑数据库，有几种跑法？

**姿势一：小站自建——PVC + StatefulSet，单副本。**本章的家什正好够用：一张 PVC 一份 StatefulSet，MariaDB 能跑、数据能活过 Pod、自愈能补位。个人项目、实验环境、内部小工具，这个姿势完全正当——第 14 章综合实战走的就是这条路（先说清楚：那是教学性总装，不是生产架构）。

**姿势二：生产外包——要么云托管数据库，要么专业 Operator。**生产数据库的命题是高可用（主从切换、故障转移）、备份恢复、补丁升级、监控告警一整条链——不是「一只 Pod 挂块盘」能解决的。两条正路：

- **云托管数据库（RDS 类产品）**：数据库运维整体外包给云厂商——快照、主从、补丁、监控厂商包了，你的集群只管无状态应用，通过 Service 端点连库。**数据库在集群外，是大多数公司的主流选择**；
- **专业 Operator（有状态应用的「机器人运维」——把某个软件的运维老师傅经验写成代码、用控制循环自动执行的自定义控制器）**：自动完成主从切换、备份、扩容（Postgres Operator、Vitess 等）。它能跑生产，但每个 Operator 都是一套要吃透的复杂系统，需要专人专岗——**用它的前提是团队真有这门手艺**。

### 13.6.2 决策速查与一句铁话

这一节解决一个问题：把判断收成一张图，贴 wiki 当决策手册：

```mermaid
flowchart TD
    Q["数据库要住哪？"] -->|"个人项目、实验环境"| A["PVC + StatefulSet 单副本<br/>本章家什，正当"]
    Q -->|"生产、团队无 DBA 手艺"| B["云托管数据库 RDS 类<br/>数据库在集群外"]
    Q -->|"生产、有专人吃透 Operator"| C["专业 Operator<br/>机器人运维接管"]
    A -.->|"长大或变重要了"| B
```

读图：虚线那条箭头最重要——**小站会长成生产，姿势要跟着换**；「实验姿势顺手用到生产」是本卷反复敲打的漂移。最后把卷 3 的老话再敲一遍收本章：数据目录是数据库的命根子（卷 3 第 3 章），备份是最后防线（卷 3 第 4 章），PVC 不是备份（13.4.5），自愈救不了数据（第 9 章 9.2.1）——**数据无价，别为了赶时髦把它放上新手村集群。**第 14 章的 WordPress 数据库会用 PVC 起一副教学骨架，请始终记得它是教具。

> **SRE 贴士**：向团队提议「数据库上不上集群」时，把 13.6.1 的两条正路与第 9 章 9.6.3 的决策表连起来读：K8s 的红利（自愈、扩容、滚动更新）几乎全部兑现在**无状态层**；数据库搬进集群买不到多少这些红利，却实打实背上存储、备份、故障半径三座山。**「上 K8s」与「数据库上 K8s」是两个独立决策，别捆绑表决。**

<br />

---

## 本章小结

| 港口类比 | 关键概念 | 一句话 |
| --- | --- | --- |
| 四路输入 | 镜像 + ConfigMap + Secret + Volume | 镜像不可变，配置与数据必须外置 |
| 12-Factor 第三条 | 配置存于环境 | 换环境不换镜像（第 7 章第十一条的姊妹条） |
| 随船文件柜 | ConfigMap | env 注入或挂成文件，两种用法一种思想 |
| 出生定格 | env 注入的值 | 改账本不追认旧容器，rollout restart 才生效 |
| 文件挂载 | kubelet 同步 + 应用热加载 | 文件会更新，重不重读看应用 |
| 上锁的半边柜 | Secret | base64 是编码不是加密；防线是静态加密 + RBAC |
| 口令治理第三代 | .env（600）→ Secret | 权限执行者从文件系统换成 RBAC |
| 两条生命线 | Pod 命以分钟计、数据命以年计 | 数据与容器分离的集群版（第 5 章） |
| 一次性周转箱 | emptyDir | 与 Pod 同生共死，不是持久化 |
| 直挂车库 | hostPath | bind mount 的集群亲戚，绑死节点，业务慎用 |
| 租约申请 | PVC | 业务只提需求：面积、位置要求、走哪家中介 |
| 实际铺面 | PV | 真实存在的一块存储，pvc- 编号是身份证 |
| 按需盖房的中介 | StorageClass | 调供应者按租约现盖；Delete 与 Retain 管身后事 |
| 删 Pod 验数据 | 13.4.5 点睛实验 | Pod 换代铺面不动；PVC 不是备份 |
| 带身份的副本集 | StatefulSet | 固定工牌 + 专属仓库，为「对上号」而生 |
| 姿势二选一 | 云托管 DB / 专业 Operator | 生产数据库的两条正路 |

读表的姿势：顺着类比列把本章串成一句话——**镜像不可变，所以配置与数据外置：公开配置进随船文件柜（ConfigMap），口令进上锁柜（Secret），长命数据租铺面（PVC/PV/StorageClass）；改账本要重建 Pod，数据要活过 Pod 的命，数据库上不上集群另算一笔账。**至此 13.1.1 那张图的四路输入全部有了着落，第 14 章把 WordPress 全家桶搬上集群——口令进 Secret、数据进 PVC、程序进镜像，家当一样不少，住法全按新城规矩。

---

## 动手练习

**练习 1（配置全生命周期）**：接第 11 章的 demo-web，完成并记录：创建 ConfigMap（GREETING=hello-v1）→ env 注入并 apply → exec 验证旧值 → 把 ConfigMap 改成 hello-v2 再 apply → 再 exec 观察值没变 → rollout restart → 再 exec 验证新值。回答：值在哪一刻定格？为什么 rollout restart 之后必然是新值？

**练习 2（Secret 的「安全」边界）**：创建 Secret（API_TOKEN 用一个你编的值）→ `-o yaml` 抄下 data 段 → 手工 base64 -d 还原 → 把值递进一只 busybox（env 注入与 /run/secrets 文件挂载各做一次）并分别验证。回答：三道防线（base64、etcd 静态加密、RBAC）各挡的是什么？为什么说「git 不收留 Secret 清单」是纪律而不是技术限制？

**练习 3（铺面的生与死）**：建 PVC（demo-data）+ demo-writer，写入 note.txt → 删 Pod 重建，验证数据还在 → 再删 PVC（`kubectl delete pvc demo-data`）→ `kubectl get pv` 观察铺面的去向（kind 的 standard 策略是 Delete）。回答：STATUS 走过哪几站？如果 RECLAIMPOLICY 是 Retain，删 PVC 之后 PV 与数据会怎样？由此说明为什么生产要 Retain 加备份双保险。

> **参考答案**：
> 1. env 注入的值在**容器出生那一刻**从 ConfigMap 抄定（快照）；rollout restart 重建的 Pod 重新取账本当前值——账本已是 v2，新 Pod 必然拿到新值。旧容器无论等多久都不会变：**改账本 ≠ 改世界，中间隔着一次重建**。
> 2. base64 挡「顺手看到」（展示形态）；etcd 静态加密挡「账本落盘被偷」；RBAC 挡「人越权 get」。git 是分布式的：push 过的历史人人都有一份，删文件删不掉历史——所以只能靠纪律（清单不进 git）加流程（泄了即轮换）兜底，技术救不了已发生的事。
> 3. PVC：Pending（等租户）→ Bound（兑现）→ 删除后消失；PV 在 Delete 策略下随租约一起被拆除（数据陪葬）。若策略是 Retain：PV 转入 Released 状态、数据原地不动，等管理员手工回收——铺面还在但已无主。生产要 Retain（防手滑删租约连累数据）加备份（防节点盘与 Retain 都救不了的场景）双保险，缺一不可。
