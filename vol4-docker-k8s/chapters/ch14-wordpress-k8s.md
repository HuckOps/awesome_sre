---
title: "第 14 章 综合实战：WordPress 上 Kubernetes"
sidebarTitle: "第 14 章 WordPress 上 K8s"
---

# 第 14 章 综合实战：WordPress 上 Kubernetes

> 这套 WordPress 站点，你已经亲手搭过两遍：卷 3 第 14 章在裸机上六阶段手工总装，本卷第 6 章又把它写成一份 compose.yaml 一键起停。本章是第三遍，也是全卷总装——把同一套服务搬上 Kubernetes，拆成声明式 YAML 全家桶：口令进 Secret、数据进 PVC、副本与自愈交给 Deployment、对外流量交给 Service。第 0 章五件交付物里最重的一件，在本章兑现。

> **本章目标**
> - 能把「手工 LEMP、Compose、K8s」三种形态摆进一张对照表，说清同一套服务在三个抽象级上各自的分工与代价；
> - 能用一条命令把口令收进 Secret，并说清它与 .env、wp-config.php 的治理差别；
> - 能写出数据库与 WordPress 的 Deployment + PVC + Service 三件套，并用「服务名即主机名」把两者接通；
> - 能用 NodePort 把站点开门迎客，走完安装向导，并按 8 项清单逐项验收；
> - 能亲手删掉 Pod 看着它自愈、数据还在——把第 5 章「删容器数据还在」升格成 K8s 版，并会用四类高频报错的排障表分流。

<br />

## 14.1 三卷三迁：同一套服务的三种形态

**这一节解决什么问题：动手之前先立全景——同一套 WordPress 为什么搭了三遍？三遍之间是什么关系？最后一遍多花了什么、又赚到了什么？**

卷 0 讲学习方法时立过一条：**同一件事，值得在三个抽象级上各走一遍**——先手工走通知其所以然，再用工具提效，最后用声明交给系统。这套 WordPress 站点就是这条方法论的实景教材，三卷三迁，一迁一个抽象级：

```mermaid
flowchart LR
    A["形态一：手工 LEMP<br/>卷 3 第 14 章<br/>命令级 · 六阶段"] -->|"第 6 章<br/>收拢成一份 YAML"| B["形态二：Compose 一键<br/>命令文件化"]
    B -->|"本章<br/>拆成声明式对象"| C["形态三：K8s 全家桶<br/>声明级 · 交给控制循环"]
```

三迁对照收进一张表，每一行都是一条「同一个问题，三种答案」：

| 对照项 | 手工 LEMP（卷 3 第 14 章） | Compose 一键（第 6 章） | K8s 全家桶（本章） |
| --- | --- | --- | --- |
| 住在哪 | 一台裸机的目录与进程 | 一台宿主机上的两只容器 | 集群里的一队对象 |
| 配置载体 | 六个阶段的命令与配置文件 | 一份 compose.yaml | 数份声明式 YAML |
| 口令住哪 | wp-config.php（640） | .env（600、不进 git） | Secret（入集群账本） |
| 数据住哪 | /srv/wordpress 与 MariaDB 数据目录 | 两只具名卷 | 两块 PVC |
| 谁保活 | systemd + restart 策略 | restart: unless-stopped | Deployment 控制循环 |
| 重建耗时 | 数小时（六阶段） | 分钟级（up -d） | 秒级（apply 一条） |
| 管辖范围 | 1 台机器 | 1 台机器 | 一群机器 |

读表的正确姿势不是「后者淘汰前者」——三种形态今天都在生产世界各司其职：单机工具链用 Compose，成规模的舰队用 K8s，而手工那六阶段是理解后面一切的底座。第 9 章说过的话在这里再兑现一次：**K8s 没有推翻你已学的任何知识，只是把「单机的写法」升级成「集群的写法」**。

本章兑现第 0 章交付物四「WordPress 容器化上 K8s」（产出在第 13–14 章）：配置进 Secret、数据进 PVC、副本与更新交给 Deployment——五件交付物至此勾掉最重的一件，只剩最后一件 HPA 弹性体验留给第 15 章收官。

延续全卷的港口类比给本章定个调：**搬家**。前两卷你在「平房」（单机）里布置这个站点——家具（WordPress 文件）、账本（数据库）、钥匙（口令）、门牌（端口）各归各位；本章把整套家当搬进「港口新城」（集群）——新城的规矩是：家具可以随时换（Pod 随生随灭），但每样东西都得向调度塔登记造册（对象化），行李有专门的仓库（PVC），钥匙锁进公用的保险柜（Secret），门牌由新城统一编制（Service）。搬家的原则只有一条：**家当一样不能少，但每样的住法都要换成新城的规矩**。

搬家按四个阶段走，每个阶段都标了回扣——本章几乎不引入新知识，全是把第 9–13 章的零件总装：

| 阶段 | 干什么 | 踩在谁的肩膀上 |
| --- | --- | --- |
| 准备 | 集群就绪、开命名空间分区 | 第 10 章 kind、9.3.4 命名空间 |
| 一 | 口令进 Secret | 第 13 章、卷 3 第 5 章口令治理 |
| 二 | 数据库：PVC + Deployment + Service | 第 11、12、13 章；卷 3 第 14 章阶段二 |
| 三 | WordPress：PVC + Deployment + Service | 同上；卷 3 第 14 章阶段三至五 |
| 四 | 开门：NodePort 主线 + Ingress 选做 | 第 12 章 |

<br />

## 14.2 准备：集群、分区与家底

**这一节解决什么问题：开工前三件小事——确认集群活着、给本项目圈一块行政分区、把磁盘内存的水位看一眼。三分钟的事，省的是后面一小时的排障。**

### 14.2.1 集群就绪确认

第 10 章用 kind 把本地学习集群拉起来了（把若干 Docker 容器当成 K8s 节点），本章直接开工。老规矩，先确认「塔」在值班：

```bash
kubectl get nodes
```

```text
NAME                  STATUS   ROLES           AGE    VERSION
wp-lab-control-plane  Ready    control-plane   3d     v1.33.1
```

（示例输出，你的环境会略有不同：单节点 kind 集群里，控制平面与节点住在同一个容器里，所以只有一行；STATUS 是 Ready、版本号能打出来，集群就绪。）

<!-- TODO-VERIFY: kubectl get nodes（kind 单节点 Ready） -->

再顺手确认 kubectl 当前连的就是这个集群：

```bash
kubectl cluster-info | head -2
```

```text
Kubernetes control plane is running at https://127.0.0.1:41861
CoreDNS is running at https://127.0.0.1:41861/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

（示例输出，你的环境会略有不同：端口是 kind 随机分配的，每次建集群都不同；重点是「control plane is running」这半句。）

<!-- TODO-VERIFY: kubectl cluster-info -->

### 14.2.2 命名空间：给项目圈一块地

然后给本章的项目圈一块**命名空间（Namespace，集群里的行政分区，把一组对象的账本圈在一个名字下）**——第 9 章 9.3.4 讲过它的定位：Compose 用项目名给一套栈分组，命名空间是集群版的同一招：

```bash
kubectl create namespace wp
kubectl config set-context --current --namespace=wp
```

（示例输出，你的环境会略有不同：两行分别为 `namespace/wp created` 与 `Context modified`——第一条圈地，第二条把 kubectl 的「当前工作分区」切到 wp，**后面的命令不用每次都缀 `-n wp`**。）

<!-- TODO-VERIFY: kubectl create namespace wp + set-context --current --namespace=wp -->

namespace = 项目分区，一句话说透它为什么值得做：default 分区是公共大厅，谁的家当都堆在那；wp 分区是本项目专属的泊位区——名字不与他人撞车、删区即清场（`kubectl delete namespace wp` 一条命令连根拔）、权限将来可以按区发放（第 9 章预告的 RBAC）。卷 3 第 14 章你给站点单独建过 /srv/wordpress 目录，今天建的是它的集群版。

### 14.2.3 家底盘点：磁盘与内存

动手前 30 秒自检，本卷的老三条（真机基线值见卷 0 0.4.1 节，2026-12 在 book 实测）：

```bash
df -h / /data | tail -2
free -h | head -2
```

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        16G   14G 1017M  94% /
/dev/vdb         20G  7.0G   13G  36% /data
               total   used   free
Mem:           7.8Gi   1.2Gi  5.4Gi
```

（磁盘两行为真机输出（book 实测，同卷 0 0.4.1 的 df）；free 一行为示例输出，你的环境会略有不同——kind 集群本身要吃掉 1~2G 内存，本行是「开工前」的余量。）

<!-- TODO-VERIFY: df -h / /data 与 free -h 的开工前水位 -->

输出怎么读：kind 的节点镜像（约 1GB）与本章要拉的 mariadb、wordpress 镜像都落在 Docker 的 data-root——第 2 章已把它搬到 /data，所以盯 **/data 那一行的余量**（13G，够用）；根分区 94% 的水位说明「大东西一律进 /data」的纪律今天继续有效。内存 7.8G 扣掉集群与系统，跑两个 Deployment 绰绰有余，但也别开着集群再同时跑一堆别的东西——第 10 章的账原样沿用。

> **SRE 贴士**：把 30080 记进你的「端口登记表」（卷 3 第 14 章的旧习惯）：8081 演示站、8082 卷 3 的 WordPress、8082 本机 Compose 栈、30080 本章集群入口……同一个端口在不同「世界」里可能各有一个住户，登记表加一列「属于谁」（宿主机/Compose 项目/集群），半年后排障第一问「这台机器都跑着什么」才答得快。

<br />

## 14.3 阶段一：Secret——口令进账本

**这一节解决什么问题：搬家第一件事是安顿钥匙。wp-config.php 与 .env 的老经验，怎么翻译成集群的规矩？一条命令、一瞥 YAML，把口令送进集群账本。**

### 14.3.1 一条命令入账

先造**Secret（密钥对象，口令等敏感信息的集群级托管）**——第 13 章正式讲过的对象，本章它第一次上岗。用 `--from-literal` 两条键值直接声明：

```bash
kubectl create secret generic wp-db-secret \
  --from-literal=MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  --from-literal=MARIADB_PASSWORD='Wp_2026!Demo'
```

```text
secret/wp-db-secret created
```

（示例输出，你的环境会略有不同：一条命令，两把钥匙入库。`generic` 是「通用型」Secret 的类型名，从字面键值创建时用它。）

<!-- TODO-VERIFY: kubectl create secret generic wp-db-secret --from-literal 两条键值 -->

装进 Secret 的只有**两把真口令**（root 口令与应用口令）；库名 wordpress、用户名 wpuser 这类「不算机密」的配置，本章直接明文写进 Deployment——第 9 章 9.2.5 的分级表原样落地：**真机密进 Secret，非机密明文即可**。这个「分级」动作本身就是一次口令治理的升级：.env 时代我们图省事把四个变量全塞一个文件，如今按泄露后果分了家。

### 14.3.2 YAML 一瞥：钥匙在账本里长什么样

库里有了钥匙，看一眼它的登记单：

```bash
kubectl get secret wp-db-secret -o yaml
```

```yaml
apiVersion: v1
data:
  MARIADB_PASSWORD: V3BfMjAyNiFEZW1v
  MARIADB_ROOT_PASSWORD: Um9vdF8yMDI2IURlbW8=
kind: Secret
metadata:
  name: wp-db-secret
  namespace: wp
type: Opaque
```

（示例输出，你的环境会略有不同：`data` 段下的值就是两个口令——经过 base64 编码后的样子。）

<!-- TODO-VERIFY: kubectl get secret wp-db-secret -o yaml（data 段 base64 值） -->

把 `V3BfMjAyNiFEZW1v` 解开（`echo 'V3BfMjAyNiFEZW1v' | base64 -d`）会得到 `Wp_2026!Demo`——这正是第 13 章敲过的警钟：**base64 是编码不是加密，人人可解**。Secret 的价值不在「藏住值」，而在三件别处做不到的事：口令不落进 YAML 清单（清单可以见光、进 git、上屏幕共享）；口令集中一处、多处引用（等会儿两个 Deployment 都来这取，单一事实源——第 6 章 .env 插值的思想原样平移）；轮换口令只改一处。真正的加密与严格的访问控制（谁能读这本钥匙柜）是 RBAC 与外部密钥管理系统的课题，本书点到为止。

三代口令住法摆在一起，治理思想一脉相承：

| 代际 | 住处 | 保护动作 | 没防住什么 |
| --- | --- | --- | --- |
| 手工时代 | wp-config.php | chmod 640（卷 3 第 14 章） | 文件随备份、拷贝四处走 |
| 单机容器 | .env | 600 + 不进 git（第 6 章） | 仍是宿主机上的明文文件 |
| 集群时代 | Secret | 值不入清单、集中引用 | 本身非加密，靠 RBAC 补 |

> **警告**：本章所有口令（`Root_2026!Demo`、`Wp_2026!Demo`）是**演示占位**，与卷 3 第 14 章、第 6 章同款——照抄到任何真实环境等于把门钥匙插在门上。另外，`kubectl create secret` 的命令行本身会进 shell history（卷 3 第 5 章口令三落点的老问题），实验机器无妨，真要治理时改用 `--from-file` 从 600 权限的文件创建，别把口令敲在命令行里。

<br />

## 14.4 阶段二：数据库上船——PVC、Deployment、Service

**这一节解决什么问题：把 MariaDB 搬进集群。它要的三样新住处——行李仓库（PVC）、编制单（Deployment）、门牌（Service）——各是一份 YAML，写完 apply 一条上船。**

数据库是这套栈里最「怕搬家」的住户：数据错了就是事故。所以它上船分三步——先给数据安家（PVC），再写编制单（Deployment），最后挂牌子（Service）。三份 YAML 收进一个文件 `/data/wp-k8s/wp-db.yaml`（一个文件里用 `---` 分隔多个对象，apply 时一起交），逐段写、逐段读。

### 14.4.1 第一份：PVC——先给行李订仓库

**PVC（PersistentVolumeClaim，持久卷声明——向集群「申请一块能活过 Pod 生死的存储」的对象）** 是第 13 章的老朋友，这里正式上岗。写法：

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
  namespace: wp
spec:
  accessModes:
    - ReadWriteOnce            # 一块盘同时只挂给一个节点（单副本数据库刚刚好）
  resources:
    requests:
      storage: 1Gi             # 申请 1G，实验够用
```

读三处就够：`name: db-data` 是这间仓库的门牌，等会儿 Deployment 按名引用；`ReadWriteOnce` 是第 13 章讲过的三种访问模式里最常用的一种，单副本数据库完全够；`storage: 1Gi` 是申请的容量。PVC 交上去之后，集群的存储体系（第 13 章讲过的 StorageClass 与供应者）自动找一块真盘兑现它——kind 集群自带一个本地路径供应者，免配置。

为什么数据库先订仓库再上船？卷 3 第 4 章的老话：**先有存档位，再谈干活**。第 5 章的教训在这也成立：数据落容器层，Pod 一重建就蒸发；落 PVC，Pod 换了几代数据还在——「数据与容器分离」在集群世界的写法变了，思想一字未改。

### 14.4.2 第二份：Deployment——数据库的编制单

**Deployment（部署对象，管「一组相同容器的副本与自愈」）** 第 11 章已经写熟了。数据库的编制单如下（文件里紧跟 `---` 之后）：

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db
  namespace: wp
spec:
  replicas: 1                  # 单副本——学习集群的数据库先求稳
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: mariadb
          image: mariadb:11.8  # 锁版本——第 3 章的纪律，集群里照旧
          ports:
            - containerPort: 3306
          env:                 # 建库建号 env 四连——卷 3 阶段二三条 SQL 的镜像内置替身
            - name: MARIADB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:            # 口令从 Secret 取，不落明文
                  name: wp-db-secret
                  key: MARIADB_ROOT_PASSWORD
            - name: MARIADB_DATABASE
              value: wordpress         # 非机密，明文即可
            - name: MARIADB_USER
              value: wpuser
            - name: MARIADB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: wp-db-secret
                  key: MARIADB_PASSWORD
          volumeMounts:
            - name: db-data
              mountPath: /var/lib/mysql  # 账本仓库挂进容器
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "512Mi"            # 配额——第 7 章的 --memory 集群版
      volumes:
        - name: db-data
          persistentVolumeClaim:
            claimName: db-data           # 引用 14.4.1 订的仓库
```

逐段读，四个关键点：

| 关键段 | 干什么 | 回扣 |
| --- | --- | --- |
| `image: mariadb:11.8` | 锁版本标签 | 第 3 章 tag 纪律；写死版本是可复现的起点 |
| `env` 四连 | 首次启动自动建库 wordpress、建号 wpuser、设两个口令 | 卷 3 阶段二三条 SQL 的替身；口令两项 `secretKeyRef` 从 Secret 取 |
| `volumeMounts + volumes` | 把 PVC 挂到 /var/lib/mysql | 第 5 章挂卷的 K8s 写法；`claimName` 按门牌领仓库 |
| `resources` | 申请/封顶 256M~512M 内存 | 第 7 章 cgroups 配额的集群版；也是 HPA（第 15 章）算 CPU 百分比的分母 |

`secretKeyRef` 这一段值得多看一眼：它就是「从钥匙柜里按名字取钥匙」的声明——`name` 是 Secret 的名字、`key` 是里面的键。容器起来后 `MARIADB_ROOT_PASSWORD` 这个环境变量的值，就是 Secret 里解码后的真值，应用无感知——第 13 章说过「挂载进容器后，应用读文件的习惯完全不变，改的只是文件从哪来」，环境变量注入同理。两处 Deployment 引用同一个 Secret 键，口令只写一次——第 6 章「单一事实源」的集群版。

### 14.4.3 第三份：Service——服务名即主机名

**Service（服务对象，一组 Pod 的固定门牌与负载均衡）** 第 12 章讲过：Pod 会死会换 IP，Service 的名字与 VIP 不变。数据库的门牌写法：

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: db                     # 名字就叫 db——它将是数据库在集群里的「主机名」
  namespace: wp
spec:
  selector:
    app: db                    # 按标签找到归它管的 Pod
  ports:
    - port: 3306               # Service 自己开 3306
      targetPort: 3306         # 转发给 Pod 的 3306
```

`name: db` 是全章最值钱的一行。它沿用的正是那条一脉相承的呼应线：第 5 章**嵌入式 DNS**让容器名可解析、第 6 章**服务名即主机名**（`WORDPRESS_DB_HOST: db`）、第 12 章**集群 DNS 自动注册 Service 名**——今天 WordPress 的配置里，`WORDPRESS_DB_HOST` 依旧只写 `db` 两个字，DNS 链路从「一张宿主机内的网」升级成了「整个集群的电话簿」：`db` 会被解析成 `db.wp.svc.cluster.local`，指向此刻活着的那个数据库 Pod。哪天 Pod 换了三茬、搬了机器，门牌不动、配置不改——这就是第 9 章 9.2.4 说的「电话簿从人手维护变成随声明自动增删」。

### 14.4.4 上船验收

写完 apply，一条命令把三份对象一起交上去：

```bash
kubectl apply -f wp-db.yaml
```

```text
persistentvolumeclaim/db-data created
deployment.apps/db created
service/db created
```

（示例输出，你的环境会略有不同：三行 created 与文件里的三个对象一一对应。）

<!-- TODO-VERIFY: kubectl apply -f wp-db.yaml（PVC/Deployment/Service 三行 created） -->

看编制到位没有：

```bash
kubectl get pods,svc
```

```text
NAME                   READY   STATUS    RESTARTS   AGE
pod/db-5f7c8b6d9-k2mxp 1/1     Running   0          45s

NAME                 TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
service/db           ClusterIP   10.96.120.33   <none>        3306/TCP   45s
```

（示例输出，你的环境会略有不同：Pod 是 `1/1 Running`、Service 拿到了 CLUSTER-IP——门牌挂上了。）

<!-- TODO-VERIFY: kubectl get pods,svc -n wp（db 1/1 Running） -->

最后听一耳朵数据库的「遗言式」启动日志——确认它真按 env 四连建好了库：

```bash
kubectl logs deploy/db --tail 3
```

```text
2026-12-16  9:41:07 0 [Note] mariadbd: ready for connections.
Version: '11.8.2-MariaDB'  port: 3306  mariadb.org binary distribution
```

（示例输出，你的环境会略有不同：`ready for connections` 与第 6 章 compose 里听到的同一句——账本仓库开张了。若想验证建库建号，可 `kubectl exec -it deploy/db -- mariadb -u wpuser -p wordpress -e "SHOW TABLES;"`，同卷 3 第 14 章的手法。）

<!-- TODO-VERIFY: kubectl logs deploy/db（ready for connections） -->

<br />

## 14.5 阶段三：WordPress 上船——PVC、Deployment、Service

**这一节解决什么问题：第二位住户登场。它比数据库少一分「怕搬家」、多一处「要读写」——wp-content 这个上传目录的家当，也要按新城的规矩安顿。**

### 14.5.1 先想清楚它的行李：wp-content

卷 3 第 14 章 14.9 节留过一个教训：WordPress 的家当分两处——**账本**（数据库里的文章、评论、用户）与**货架**（wp-content 里的主题、插件、上传的图片），备份要「库与文件都备」，只备一半，恢复后就是满站裂图。搬进集群这个教训直接升级成设计：**账本与货架各订一间仓库**——数据库的 PVC（db-data）已在 14.4 订好，WordPress 再订一间 wp-content 专用的：

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wp-content
  namespace: wp
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

为什么不挂整个 /var/www/html、只挂 wp-content 子目录？因为 html 里其余部分（wp-admin、wp-includes）是「官方程序」，镜像里自带最新版；只有 wp-content 是「你的地盘」（卷 3 第 14 章的三目录分工）。只挂自己的地盘，程序随镜像走、数据随卷走——升级 WordPress 时换镜像即可，家当一根毛都不少。卷 3 那次「tar 打包 uploads」的手工备份，如今变成「PVC 一直在、随 Pods 生死与共」——货架从「定期打包」升级成「常住仓库」。

### 14.5.2 Deployment 与 Service

第二个文件 `/data/wp-k8s/wp-web.yaml`，两份对象（PVC 上面已单独展示，放这个文件的最前面）：

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  namespace: wp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
        - name: wordpress
          image: wordpress:6.9-apache
          ports:
            - containerPort: 80
          env:
            - name: WORDPRESS_DB_HOST
              value: db                   # 服务名即主机名！14.4.3 挂好的门牌
            - name: WORDPRESS_DB_NAME
              value: wordpress
            - name: WORDPRESS_DB_USER
              value: wpuser
            - name: WORDPRESS_DB_PASSWORD
              valueFrom:
                secretKeyRef:             # 与数据库引同一把钥匙——单一事实源
                  name: wp-db-secret
                  key: MARIADB_PASSWORD
          volumeMounts:
            - name: wp-content
              mountPath: /var/www/html/wp-content
          resources:
            requests:
              memory: "128Mi"
              cpu: "100m"
            limits:
              memory: "256Mi"
      volumes:
        - name: wp-content
          persistentVolumeClaim:
            claimName: wp-content
---
apiVersion: v1
kind: Service
metadata:
  name: wordpress
  namespace: wp
spec:
  type: NodePort               # 对外开门——14.6 主角，这里先挂上
  selector:
    app: wordpress
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080          # 在每个节点上开的对外窗口，写死方便记忆与登记
```

三处值得圈点：其一，`WORDPRESS_DB_PASSWORD` 的 `secretKeyRef` 指向的键与数据库 Deployment 用的是**同一个**（`MARIADB_PASSWORD`）——第 6 章「两处口令抄不一致」的惨案，在集群里从机制上绝迹；其二，`WORDPRESS_DB_HOST: db` 七个字符完成组网，一个 IP 都没写；其三，WordPress 的 Service 是 `type: NodePort`——门牌类型升级，细节留给下一节。

### 14.5.3 上船验收

```bash
kubectl apply -f wp-web.yaml
kubectl get pods
```

```text
persistentvolumeclaim/wp-content created
deployment.apps/wordpress created
service/wordpress created

NAME                         READY   STATUS    RESTARTS   AGE
db-5f7c8b6d9-k2mxp           1/1     Running   0          6m
wordpress-7d9f8b6c5-tq6vn    1/1     Running   0          40s
```

（示例输出，你的环境会略有不同：两位住户都在编。）

<!-- TODO-VERIFY: kubectl apply -f wp-web.yaml && kubectl get pods（两个 Pod Running） -->

两条巡航命令记进手感：`kubectl logs deploy/wordpress --tail 5` 听 Apache 的接客日志；`kubectl get pvc` 看两间仓库是否都 `Bound`（已兑现）——PVC 状态是本章验收清单的固定项目。

<br />

## 14.6 阶段四：开门迎客——NodePort 主线与 Ingress 选做

**这一节解决什么问题：屋里都住满了，门朝哪开？主线用 NodePort 一扇窗直通（简单可靠），进阶用 Ingress 走正门（第 12 章的完整版，选做）。**

### 14.6.1 主线：NodePort 一扇窗

`type: NodePort` 的含义第 12 章讲过：在每个节点的 IP 上开一个端口（不指定则随机分 30000~32767，本章 `nodePort: 30080` 写死），把流量转进 Service。刚才 `kubectl get svc` 里那行 `80:30080/TCP` 就是「Service 的 80 号门牌，对外开在节点的 30080」。

kind 的单节点本身是一只 Docker 容器，所以「节点的 30080」在容器里——第 10 章建集群时的 kind 配置若已按 `extraPortMappings` 把宿主机 30080 映射进节点容器，此刻宿主机直接可访：

```bash
curl -sI http://127.0.0.1:30080/ | head -3
```

```text
HTTP/1.1 302 Found
Location: http://127.0.0.1:30080/wp-admin/setup-config.php
Content-Type: text/html; charset=UTF-8
```

（示例输出，你的环境会略有不同：又是 302 跳安装向导——卷 3 第 14 章、第 6 章两次首访的同款行为，第三次见它应该会心一笑了。若 curl 不通，八成是 kind 配置没做端口映射——退路见下面贴士。）

<!-- TODO-VERIFY: curl -sI http://127.0.0.1:30080/（首访 302 跳安装向导） -->

浏览器打开 `http://127.0.0.1:30080/`，走安装向导——三分钟开户的老流程（语言 → 数据库信息 → 站点信息）。**注意数据库一页的填法**：数据库名 wordpress、用户名 wpuser、口令 `Wp_2026!Demo`，而「数据库主机」填 **db**——向导页里这个输入框，就是 14.4.3 那行 Service 名字的主场。提交后 WordPress 试连一次库，通了就一路绿灯。

> **SRE 贴士**：kind 环境的退路要记一条：若第 10 章的集群没配 30080 的端口映射，`kubectl port-forward svc/wordpress 8082:80` 一条命令可临时借道——把 Service 的 80 转发到宿主机 8082，curl 127.0.0.1:8082 效果相同。port-forward 是排障与本地调试的万用后门，但它随终端生死、不走负载均衡，**只用于实验，生产入口不这么开**。

### 14.6.2 选做：Ingress + 本机 hosts 走正门

NodePort 的窗「简单可靠」但「不体面」：端口是一串四位数字、没有域名更没有 HTTPS。生产的样子是第 12 章搭过的 Ingress——集群的统一正门，按域名把流量分发给不同的 Service。第 12 章若已装好 ingress-nginx 并做过本机 hosts 映射，这里补两件小事就能切换正门：

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: wordpress
  namespace: wp
spec:
  ingressClassName: nginx
  rules:
    - host: wp.local                       # 本机实验用的假域名
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wordpress            # 交给 14.5 的 Service
                port:
                  number: 80
```

再往 `/etc/hosts` 加一行 `127.0.0.1 wp.local`（卷 2 第 3 章的手工电话簿老手艺），`curl -sI http://wp.local/` 与走 30080 应看到同样的 302。选做的完整步骤与 ingress-nginx 安装见第 12 章，本章不重复——主线用 NodePort 足够把总装走完，Ingress 挂上即为加分项。

两条路线的取舍一句话：**NodePort 是「临时围挡开个门」，Ingress 是「统一大门 + 门卫按名分客」**——实验期围挡够用，生产永远走正门。

> **SRE 贴士**：apply 之前先干跑——`kubectl apply -f wp-web.yaml --dry-run=client` 只做语法与字段校验、不动集群，与卷 2 第 13 章 Ansible 的 `--check`、第 6 章 compose config 同一条「先看刀往哪儿落」的礼仪。三份 YAML 写到手软的今天，这条干跑能在 apply 前拦下九成的字段拼写错。

<br />

## 14.7 验收清单与点睛一幕：删 Pod，数据还在

**这一节解决什么问题：装完不等于装对。沿用卷 3 第 14 章的清单体例，8 项逐项打勾；最后一项是本章的点睛之笔——亲手破坏，亲眼看见集群把一切救回来。**

### 14.7.1 八项验收清单

- [ ] **1. 集群与分区就绪**：`kubectl get nodes` 为 Ready；`kubectl get ns wp` 存在（14.2 节）
- [ ] **2. Pods 全 Running**：`kubectl get pods` 两行均为 `1/1 Running`（14.4、14.5 节）
- [ ] **3. PVC 全 Bound**：`kubectl get pvc` 两行 STATUS 均为 `Bound`——行李仓库已兑现
- [ ] **4. Service endpoints 有名单**：`kubectl get endpoints` 里 db 与 wordpress 各列出一个 IP（下一节详说）
- [ ] **5. Secret 在册且清单无明文**：`kubectl get secret wp-db-secret` 存在；翻遍 wp-db.yaml、wp-web.yaml 找不到口令明文
- [ ] **6. 首页 200**：安装向导走完后 `curl -sI http://127.0.0.1:30080/ | head -1` 返回 `HTTP/1.1 200 OK`（装完前是 302）
- [ ] **7. 三连测**：登录后台、发文（标题里放个 emoji 🎉——utf8mb4 老验收）、传一张图，全绿
- [ ] **8. 删 Pod 自愈后数据还在**：下一小节的点睛一幕，做完再勾

第 4 项单说一句。**Endpoints（端点名单，Service 实际转发的后端 Pod 清单）** 是「门牌挂上了」与「门牌后面真有人」的分界线：

```bash
kubectl get endpoints
```

```text
NAME              ENDPOINTS                         AGE
db                10.244.0.17:3306                  12m
wordpress         10.244.0.23:80                    8m
```

（示例输出，你的环境会略有不同：每个 Service 名字后面都跟着至少一个 `IP:端口`——那是 selector 按标签抓到的现役 Pod。若某行显示 `<none>`，说明门牌后没人，14.9 的 503 药方伺候。）

<!-- TODO-VERIFY: kubectl get endpoints（db 与 wordpress 各有 IP 名单） -->

### 14.7.2 点睛一幕：删掉 Pod，看集群接住

现在做本章最重要的一次实验。第 5 章你见过「删容器数据还在」（卷还挂着）；第 9 章 9.4.2 你见过「删副本自动补」（控制循环对表纠偏）。本章把两幕合成一场——**删掉 Pod，自愈回来的新 Pod，数据还在**：

```bash
kubectl delete pod -l app=wordpress
kubectl get pods -w
```

```text
pod "wordpress-7d9f8b6c5-tq6vn" deleted
NAME                         READY   STATUS    RESTARTS   AGE
db-5f7c8b6d9-k2mxp           1/1     Running   0          22m
wordpress-7d9f8b6c5-8hztp    1/1     Running   0          4s
```

（示例输出，你的环境会略有不同：旧编号 tq6vn 没了，几秒内冒出新编号 8hztp，AGE 只有 4 秒——控制循环发现「期望 1、实际 0」，当场补了一个。）

<!-- TODO-VERIFY: kubectl delete pod -l app=wordpress 后 get pods -w（新编号顶上） -->

然后验收「数据还在」：刷新站点首页——文章还在；点进那篇带 emoji 的文章——内容完好；后台媒体库——那张图还能看。全套家当无一丢失。链路拆开看就明白了：新 Pod 是按 14.5.2 的编制单**全新**造的（文件来自镜像，一片空白），但它一落地就挂上同一块 PVC（wp-content），数据库那边同理——**易碎的家当从来不随身带，全寄存在仓库里**。

```mermaid
flowchart TD
    A["kubectl delete pod<br/>货架 Pods 被删"] -->|"控制循环对表<br/>期望 1 · 实际 0"| B["按编制单重建新 Pod"]
    B -->|"新 Pod 空白起步<br/>文件来自镜像"| C["挂上同一块 PVC<br/>wp-content 与 db-data"]
    C -->|"数据原封不动"| D["文章、图片、账号俱在<br/>站点无恙"]
```

这一幕是第 5 章「删容器数据还在」的 K8s 版，也是本章总装的最终验收：**镜像管「程序从哪来」，PVC 管「数据住哪里」，控制循环管「谁死了补谁」**——三套机制各守一段，合起来才是「删了也不怕」的完整底气。第 0 章预告的交付物四验收标准，至此全部兑现。

冷静一句收尾：自愈救的是「Pod 级」的事故。若手滑删了 PVC、或节点盘真坏了，PVC 与数据一样会没——**卷 3 第 4 章的备份纪律在集群时代一条不豁免，PVC 是持久化，不是备份**。这句话第 9 章说过，这里再钉一次，因为亲手看过点睛一幕的人最容易产生「反正会自愈」的错觉。

> **SRE 贴士**：把点睛一幕变成例行体检：每次大改 YAML 之后，故意删一次 Pod、看一次自愈、验一次数据——三分钟买一份「我的清单写得对不对」的保险。生产上这套动作有正式名字（混沌演练的入门款），实验室里你今天已经会做了。

<br />

## 14.8 与 Compose 对照：一台机器的栈，一群机器的舰队

**这一节解决什么问题：同一套站点第 6 章与本章各搭了一遍——把两次的差距收进一张表，才知道「上 K8s」到底买了什么、多付了什么。**

| 对照项 | Compose（第 6 章） | K8s（本章） |
| --- | --- | --- |
| 文件数 | 1 份 compose.yaml（+ .env 一份） | 2 份清单（+ Secret 一条命令） |
| 起栈 | `docker compose up -d` | `kubectl apply -f`（两个文件） |
| 升级镜像 | 改标签后 `up -d` 智能重建 | `kubectl set image deploy/wordpress wordpress=新标签`，滚动更新 |
| 回滚 | 再 `up -d` 改回旧标签 | `kubectl rollout undo deploy/wordpress`（第 11 章） |
| 扩容 | `docker compose up -d --scale wordpress=3` | `kubectl scale deploy/wordpress --replicas=3` |
| 自愈层级 | 进程级（restart 策略，出不了本机） | 机器级（副本补齐 + 跨节点搬运） |
| 重建站点 | 拷两份文件，`up -d`，分钟级 | apply 同一套 YAML，秒级 |

表里两组词值得展开。**升级**：Compose 的 `up -d` 是「整只重建」，重建瞬间服务闪断；K8s 的 `set image` 触发滚动更新——新 Pod 起好探针通过了才动旧的，全程不断流（第 11 章的礼宾换岗）。**自愈**：Compose 的 `restart: unless-stopped` 管到「这台机器还在」为止（第 9 章天花板一）；K8s 的控制循环管到「整群机器」——机器烧了，副本搬家继续干活。

扩容那一行还有个隐藏彩蛋：Compose 的 `--scale wordpress=3` 也能起三个，但三个 wordpress 会抢同一个端口映射、也没人为它们分流量——单机方案到「多副本」就到头了；K8s 的 `--replicas=3` 之后，Service 自带的三胞胎负载均衡（第 12 章）立刻生效。第 9 章「Compose 管一台机器的栈」的天花板，在这里看得见摸得着。

也要会吐槽（第 0 章的验收标准：会夸也要会吐槽）。上 K8s 多付的账：**复杂度**——Compose 一份文件，本章五份对象；**概念税**——Pod、Deployment、Service、PVC、Secret，每个都是要学的对象；**启动变慢**——容器秒起变成「调度、拉镜像、探针、就绪」一串流程。买回来的是：机器级自愈、滚动更新、一行扩容、声明式重建。值不值，取决于你的规模——三台机器以下 Compose 常常更划算，十台以上 K8s 的账才扳回来（第 9 章 9.1 的推演）。

一句话收束本章：**Compose 管一台机器的栈，K8s 管一群机器的舰队。**

> **SRE 贴士**：生产 vs 实验室对照再添一页——本章这套 YAML 搬去生产，至少要换四处：PVC 换成真正的网络存储（local-path 单机盘是实验专属）；单副本换多副本并给数据库上真正的有状态方案（StatefulSet 话题，本书点到）；Secret 的来源换成外部密钥管理；前面再加上 Ingress + HTTPS（第 12 章）。形状不变，参数换血——「先彩排后落地」的老纪律，第四卷最后一遍。

<br />

## 14.9 排障表：四类高频报错

**这一节解决什么问题：五个对象叠在一起，出错的花样也变多了。按卷 2 附录 B 的体例，把本章最可能撞见的四种不对劲先分流再开药。**

四个症状先分流，别一上来就翻日志：

```mermaid
flowchart TD
    A["不对劲了"] -->|"Pod 一直 Pending"| B["资源不够<br/>或 PVC 没绑"]
    A -->|"ImagePullBackOff"| C["镜像版本写错<br/>或仓库够不着"]
    A -->|"CrashLoopBackOff"| D["起又退、退又起<br/>多半 env 缺口令"]
    A -->|"页面 503"| E["Service 后面没人<br/>selector 与 labels 对不上"]
```

| 症状 | 最可能原因 | 定位命令 | 解法与出处 |
| --- | --- | --- | --- |
| Pod 一直 Pending | ① resources 申请过大，小集群无处安放；② PVC 没绑上（名字写错/容量不够） | `kubectl describe pod db-xxx` 看 Events：`Insufficient memory` 或 `pod has unbound immediate PersistentVolumeClaims` | ① 调小 requests（14.4.2）；② `kubectl get pvc` 核对 claimName 与容量（第 13 章） |
| ImagePullBackOff | 镜像标签写错（`wordpress:6.9-apahe` 手滑），仓库里查无此柜 | describe 的 Events：`Failed to pull image ... not found` | 改 YAML 里的 tag 重新 apply——先 `docker pull` 在宿主机验货再上（第 3、6 章 pull 验货习惯） |
| CrashLoopBackOff | env 缺口令或键名对不上：MariaDB 拿不到 root 口令当场拒启，WordPress 连不上库反复重试 | `kubectl logs deploy/db --previous` 读上一世的遗言（`You need to give me a root password` 之类） | 核对 secretKeyRef 的 name 与 key 拼写；`kubectl get secret` 确认键名；改完 apply（第 11 章排障链） |
| 页面 503 | Service 的 selector 与 Pod 的 labels 对不上，endpoints 空了 | `kubectl get endpoints` 看是否 `<none>`；`kubectl get pods --show-labels` 对标签 | 统一 selector 与 template 的 labels——K8s 靠标签认人，差一个字母就是查无此人（第 12 章） |

排障的通用第一动作本章再固定一次：**`kubectl describe pod 名字`，直奔 Events 段**——调度失败、拉镜像失败、探针失败，全在 Events 里留了案底，它是第 7 章 logs 之前的「集群值班记录」。顺序记成口诀：**状态看 STATUS，病因看 Events，遗言看 logs（`--previous` 读上一世）**。

> **警告**：别把这套实验集群当生产。单节点 kind、本地盘 PVC、单副本、无监控无备份——它是彩排舞台，不是生产现场。实验集群上的每一次「删了试试」都是学习；同样的动作肌肉记忆带到生产集群，删的就是别人的数据库。两套环境在脑子里分开，是本卷从头到尾的纪律。

<br />

## 14.10 清理、变更记录与成本小账

**这一节解决什么问题：总装完成的收尾三件事——怎么干净退场、怎么留痕、这门手艺的成本怎么记账。**

### 14.10.1 清理与资源回收

实验下线，两条路线按「留不留数据」选：

```bash
kubectl delete -f wp-web.yaml
kubectl delete -f wp-db.yaml
kubectl delete secret wp-db-secret
```

（示例输出，你的环境会略有不同：按对象逐一 deleted——这是「拆家具」，YAML 都在，随时重apply 复原。）

<!-- TODO-VERIFY: kubectl delete -f 两个清单与 secret -->

若整个集群都不要了（本章实验结束、磁盘要腾地方），一步到位：

```bash
kind delete cluster --name wp-lab
```

```text
Deleting cluster "wp-lab" ...
Deleted nodes: ["wp-lab-control-plane"]
```

（示例输出，你的环境会略有不同：节点容器被拆掉，kind 的节点镜像还留在 Docker 里，下次建集群秒起；真要连镜像一起清，`docker rmi` 那个 node 镜像即可。）

<!-- TODO-VERIFY: kind delete cluster（集群拆除输出） -->

磁盘账收尾（回扣第 10 章）：集群删掉后，Docker 的 data-root（/data）里只余 node 镜像；PVC 的数据随 kind 集群陪葬（local-path 的存储本就长在节点容器里）——**这就是「PVC 不是备份」最直观的一课**：集群一删，两块「仓库」连家带货一起没。真有要留的数据，先照第 6 章 6.7 节的手法把 PVC 挂进一次性容器打包到 /data，再删集群。删完 `df -h` 复核水位，与 14.2.3 的开工前对个账。

### 14.10.2 变更记录表

沿用卷 1 第 17 章的体例，本章每一步都是变更，留痕才算收工：

```text
日期         | 变更                                        | 影响                        | 回滚
2026-12-16  | kubectl create namespace wp                 | 新增项目分区                 | kubectl delete namespace wp（连坐清场）
2026-12-16  | 创建 Secret wp-db-secret（两把口令入库）      | 口令集中托管                 | kubectl delete secret wp-db-secret
2026-12-16  | apply wp-db.yaml（PVC+Deployment+Service）  | MariaDB 上船，3306 集群内可达 | kubectl delete -f wp-db.yaml
2026-12-16  | apply wp-web.yaml（PVC+Deployment+Service） | WordPress 上船，30080 对外   | kubectl delete -f wp-web.yaml
2026-12-16  | 安装向导建站 + 三连测通过                    | 站点正式点亮                 | 恢复卷 3 第 4 章备份纪律（本集群无备份，重建即回滚）
2026-12-16  | 删 Pod 自愈验证通过（数据俱在）              | 验收清单 8 项全绿            | 无需回滚（验证性变更）
```

### 14.10.3 成本与复杂度小账

一句小账：**成本 0 元**——全部跑在既有 book 云电脑的 kind 集群里，kind 与节点镜像免费、无云资源开销；**复杂度小账**：两份 YAML 七个对象（2 PVC + 2 Deployment + 2 Service + 1 Secret）、外加一条 Secret 命令，换来自愈、滚动更新与一行扩容——这笔交易在实验环境是「用复杂度换学习」，在生产环境是「用复杂度换可用性」，两头都值，但别搞反了场景（见 14.9 的警告）。

<br />

## 14.11 本章小结

- 本章是全卷总装，也是「三卷三迁」的第三迁：卷 3 第 14 章手工六阶段（命令级）→ 第 6 章 Compose 一键（文件级）→ 本章 K8s 声明式全家桶（声明级）；同一套服务三种住法，卷 0 「同一件事三个抽象级」的实景兑现。
- 搬家五件套各就各位：Namespace 圈项目分区、Secret 收口令、PVC 存数据、Deployment 管副本与自愈、Service 挂门牌——每个对象都是前几章手工动作的集群化。
- 口令治理第三代：`kubectl create secret --from-literal` 一条入库，`secretKeyRef` 两处引用同一把钥匙（单一事实源）；base64 只是编码不是加密（第 13 章），Secret 的真价值是「清单可见光、口令集中管」。
- 数据库上船三步走：先订 PVC 仓库，再写 Deployment 编制单（env 四连是卷 3 阶段二的替身，镜像锁版本照旧），最后挂牌 Service——`name: db` 沿用「服务名即主机名」那条线：第 5 章嵌入式 DNS、第 6 章 WORDPRESS_DB_HOST: db、第 12 章集群 DNS，一脉相承。
- WordPress 的行李学自卷 3 教训：账本（数据库）与货架（wp-content）分开安家，各挂一块 PVC；只挂 wp-content 子目录，程序随镜像走、数据随卷走。
- 入口两条路：NodePort 30080 主线（简单可靠），Ingress + hosts 选做（生产正门）；port-forward 是实验万用后门但绝不上生产。
- 验收 8 项清单 + 点睛一幕：删 Pod 自愈后数据还在——镜像管程序、PVC 管数据、控制循环管补位，三套机制合起来才是「删了也不怕」；但 PVC 是持久化不是备份，卷 3 的备份纪律一条不豁免。
- 对照 Compose：文件数、升级（set image 滚动 vs up -d 重建）、扩容（scale 后 Service 自动分流量）、自愈（机器级 vs 进程级）全维度升级——**Compose 管一台机器的栈，K8s 管一群机器的舰队**。
- 排障口诀：状态看 STATUS、病因看 Events、遗言看 logs（--previous）；四类高频报错各有药方——Pending 查资源与 PVC、ImagePullBackOff 查标签、CrashLoopBackOff 查 env 与 Secret、503 查 selector 与 labels。
- 收尾三件套：delete 清场、变更记录留痕、成本复杂度小账——实验集群不是生产，两套环境在脑子里分开。

## 14.12 动手练习

1. **动手（总装主任务）**：从 14.2 到 14.7 完整走一遍，勾满 8 项验收清单，并给「apply 秒表」计时——从敲下第一条 kubectl 到 curl 拿到 200，实际耗时多少？与卷 3 第 14 章的六阶段、第 6 章的一键栈三方对比，把三列时间写进运维笔记——数字比形容词更能说明「三卷三迁」走到了哪。
2. **动手（排障实战）**：故意制造两起事故再修复——① 把 wp-web.yaml 里 `WORDPRESS_DB_PASSWORD` 的 secretKeyRef 键名改成不存在的 `MARIADB_PASSWROD`，apply 后看 CrashLoopBackOff，按 14.9 药方用 `logs --previous` 定位并修复；② 把 Service 的 selector 改成 `app: wordpressx`，观察 503 与空的 endpoints，修复后确认恢复。全程记录「症状 → 定位命令 → 解法」，存进你的排障笔记（附录 B 的私人版又添两坑）。
3. **思考（会夸也会吐槽）**：对照第 0 章交付物四的验收标准，写下三个「搬上 K8s 之后变简单的地方」与两个「变复杂的地方」，各配一句理由；再回答：如果这套站点只是跑在一台家用 NAS 上给家里人看，你会选 Compose 还是本章这套全家桶？从复杂度、自愈需求、维护成本三个角度各写一句权衡——选型没有标准答案，说得出理由才是 SRE 的答法。
