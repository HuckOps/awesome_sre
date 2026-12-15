---
title: "第 8 章 nginx 反向代理：流量的总调度台"
sidebarTitle: "第 8 章 nginx 反向代理"
---

# 第 8 章 nginx 反向代理：流量的总调度台

> 卷 1 第 17 章里，nginx 在你手里还是个「发网页的」：访问 / 返回 index.html。这一章给它升职——从「自己端盘子的服务员」升级为「统一接客的公司前台」：所有流量先到它，它按路径把请求转给身后的服务。学完本章，你能搭起「统一入口 + 动静分离」的标准架构，讲透 proxy_pass 斜杠这个经典坑，并独立排查反代最常见、最容易让人心跳加速的 502 故障。

> **本章目标**
> - 能说清正向代理与反向代理的方向区别，并解释生产架构为什么都少不了一台反向代理。
> - 能在云电脑上起一个演示后端服务，写出 api-proxy 反代配置并逐行读懂 server/location 骨架。
> - 能讲透 proxy_pass 末尾斜杠的路径改写语义，避开这个连老手都栽过的坑。
> - 能说清 location 匹配优先级、proxy_set_header 三件套与超时三参数各自的用途。
> - 能给需要 WebSocket 的接口加上升级头，走通 curl → nginx → 后端的全链路验证。
> - 能按分层排障思路独立处理 502：分清后端挂了、端口错了还是权限不够。

## 8.1 正向代理与反向代理：一字之差，方向相反

**这一节解决什么问题：「代理」这个词到处都是，正向代理和反向代理只差一个字，为什么是两种完全不同的东西？先把方向搞对，后面所有概念才不会懵。**

### 8.1.1 正向代理：替你出门跑腿的助理

**正向代理（Forward Proxy）**——站在客户端一侧的中间人：你想访问某个网站但不亲自去，把请求交给代理，代理替你跑一趟，再把结果带回来。类比：你是个大忙人，让助理去帮你买演唱会门票——**票务窗口只看到助理在排队，并不知道最终进场的是谁**。代理是替「访问者」出门的，这就是正向代理：代理站在用户这边，对服务器隐藏了真实来访者。

典型的正向代理场景：公司让全员共享一个公网出口、爬虫用代理池轮换身份、内网机器借代理访问外网。

```mermaid
flowchart LR
    U["你（客户端）"] -->|"把请求交给助理"| A["跑腿助理（正向代理）"]
    A -->|"替你排队买票"| W["票务窗口（目标服务器）"]
    W -.->|"只认识助理，不认识你"| A
```

### 8.1.2 反向代理：统一接客的公司前台

**反向代理（Reverse Proxy）**——站在服务端一侧的中间人：来访者一律先到前台，前台按来意把人转给对应的部门。类比：你去一家大公司办事，并不知道、也不需要知道具体是哪个部门的哪位员工在处理你的事——**前台统一接客，内部怎么分单，访客无感**。nginx 在这里就是那家公司前台：代理站在服务器这边，替服务器接客，对来访者隐藏了「身后到底是谁在干活」。

```mermaid
flowchart LR
    C["来访者（客户端）"] -->|"只找前台"| F["公司前台（nginx 反向代理）"]
    F -->|"转市场部"| D1["后端服务 1"]
    F -->|"转技术部"| D2["后端服务 2"]
```

本章的主题就是这家「前台」：让 nginx 守在 80 端口，把 / 的静态页面自己端出来，把 /api/ 的请求转给后端服务。第 9 章还会让这家前台学会「排班」——同一类请求轮流分给一排后端（负载均衡）。

### 8.1.3 一张表说清两者区别

| 维度 | 正向代理 | 反向代理 |
| --- | --- | --- |
| 代理站在谁一边 | 客户端（替用户出门） | 服务端（替服务器接客） |
| 对谁隐藏谁 | 对服务器隐藏真实用户 | 对用户隐藏真实后端 |
| 用户是否感知 | 需要主动配置代理 | 无感知，以为直接连的就是服务 |
| 典型例子 | 公司统一出口、代理池 | nginx 反代、云厂商 LB |
| 本书进度 | 理解即可 | 第 8～9 章重点实操 |

一句话记忆：**正向代理藏在用户身后，反向代理挡在服务器身前**。运维说的「挂个代理」，九成指的都是反向代理。

还有一个视角帮你把两者焊死：看流量「为谁而代理」。正向代理存在的意义是服务**用户**（隐藏你、帮你出网）；反向代理存在的意义是服务**服务器**（分单、卸载 TLS、挡扫描）。其实卷 1 第 17 章你已经见过反向代理的影子——instabox 平台把公网 HTTPS 链接的流量转发进云电脑，平台本身就是一台反向代理；本章不过是把「前台」请到自己的机器上。

<br />

## 8.2 为什么生产架构都少不了一台反向代理

**这一节解决什么问题：后端服务自己监听端口也能被访问，为什么偏偏要在前面加一层 nginx？四个理由，每个都对应一种真实的生产需求。**

**理由一：统一入口与证书。** 一台机器上往往跑着官网、API、管理后台等多个服务，各自监听不同端口。没有反代时，用户要记一堆「IP:端口」，证书要每个端口各配一份，跨端口服务之间还会踩「不同的源」的跨域限制。有了前台，对外只开 80/443 一个门，TLS 证书（本卷第 5、6 章的主角）只在 nginx 上配一次，身后的服务全都「白嫖」到加密。

**理由二：动静分离。** 静态资源（图片、CSS、JS）和动态请求（API 计算）特性完全不同：前者要快、量大、可缓存，后者要算力。反代按路径分单——`location /` 自己直接回静态文件（卷 1 第 17 章的老本行），`location /api/` 转给后端，各干各的擅长事。

**理由三：隐藏后端。** 后端服务监听 127.0.0.1 或内网地址，公网根本摸不到；公网只能看到 nginx。端口扫描器扫到的永远是前台，后端的框架、版本、漏洞都被挡在里面——和卷 1 第 17 章 `server_tokens off` 是同一个「最小暴露面」思想，只是这次保护的范围更大。

**理由四：为切流留后手。** 流量统一从一台 nginx 走，你就握住了「总阀门」：要发新版，可以在前台按比例把流量分给新旧版本（灰度发布）；要限流，就在前台装个闸机。这些都是第 9 章的主题，但铺垫从今天开始：**先让所有流量都从你手里过，你才有资格调度它**。

> **SRE 贴士**：判断一台机器上的服务「该不该加反代」，有个简单标准——凡是需要对外暴露的服务，都走 nginx 的统一入口；凡是数据库、缓存这类只该内部访问的，绑 127.0.0.1 或内网地址，绝不对外开门。实验室里怎么方便怎么来，生产上这条是铁律。

### 8.2.1 加反代前后的架构对比

把「有前台」的架构画出来，四个理由的位置一目了然：

```mermaid
flowchart LR
    subgraph S2["改造后：一个门，前台分单"]
        U2["用户"] -->|"只记一个域名"| N2["nginx 反代 :443<br/>TLS 证书只配这一份"]
        N2 -->|"静态"| B1["静态站点（本机目录）"]
        N2 -->|"API"| B2["API 服务（仅内网）"]
        N2 -->|"后台"| B3["管理后台（仅内网）"]
    end
```

改造前三个端口是三条对公网敞开的门——三份证书、三处加固、三处可被扫；改造后只剩 443 一扇门，门后全是内网地址。第 9 章会继续改造这张图：B2 不再是一台机器，而是一排机器，前台还要负责「排班」。**反代是后续一切高可用玩法的前提，所以它排在卷 2 第三篇的第一章。**

<br />

## 8.3 实验准备：起一个演示后端

**这一节解决什么问题：前台得有「部门」可转。先在云电脑上起一个最简单的后端服务，同时说清端口为什么选 18081——选错端口，实验第一步就撞墙。**

### 8.3.1 端口选择：先看哪里已被占用

卷 1 第 12 章《网络配置与远程管理》实测过本机的端口占用（`ss -tulnp`，节选）：

```text
tcp   LISTEN 0  5    127.0.0.1:18080   0.0.0.0:*  users:(("python3",pid=1899852,fd=3))
tcp   LISTEN 0  4096  *:8080            *:*        users:(("erp",pid=38678,fd=8))
tcp   LISTEN 0  511   0.0.0.0:80        0.0.0.0:*  users:(("nginx",pid=2193214,fd=5),...)
```

三行读出三个「禁区」：18080 已被一个 python3 进程占着；8080 跑着 erp 服务；80 是 nginx 自己。另外 **8081 也不能用**——它是卷 1 第 17 章 `instabox port publish` 发布公网链接用的端口，占用了会和站点发布混淆。所以演示后端选 **18081**：高位端口、真机空闲、和教学体系里已有端口错开。

### 8.3.2 准备后端目录与文件

`python3 -m http.server` 是 Python 自带的静态文件服务器（每台 Debian 都有 python3，零安装成本），`--directory` 参数指定它伺候哪个目录。先准备演示文件：

```bash
mkdir -p /data/www/api
echo '{"service":"api-demo","ver":"1.0"}' > /data/www/api/info.json
```

放在 /data 是因为它在持久盘上（卷 1 第 11 章：/data 挂载自 20 GiB 的 vdb），系统盘满了也不影响演示数据。

### 8.3.3 启动后端并验证

```bash
python3 -m http.server 18081 --directory /data/www/api &
```

末尾的 `&` 让进程转入后台运行，终端立刻归还给你。真机输出（book 实测）：

```text
Serving HTTP on 0.0.0.0 port 18081 (http://0.0.0.0:18081/) ...
```

输出怎么读：交互终端里 shell 会先打一行任务提示（`[1] 23815` 这样：`[1]` 是后台任务编号，`jobs` 可查，`23815` 是进程号；本书输出取自非交互采集，故无这一行）；`Serving HTTP on 0.0.0.0 port 18081` 说明它已监听 0.0.0.0（所有网卡）的 18081。用 `ss` 复核（ss 用法见卷 1 第 12 章）：

```bash
ss -tlnp | grep 18081
```

```text
LISTEN 0      5            0.0.0.0:18081      0.0.0.0:*    users:(("python3",pid=2779773,fd=3))
```

直接访问后端试试（注意此时还没走 nginx，是「绕过前台直闯部门」）：

```bash
curl -s http://127.0.0.1:18081/info.json
```

```text
{"service":"api-demo","ver":"1.0"}
```

后端活着。接下来把前台搭起来，让同一个请求改走 nginx。

> **警告**：不要把这个演示后端 `instabox port publish` 到公网。后端一旦绕过 nginx 直接对外，统一入口、证书、隐藏后端、限流（第 9 章）全部落空——等于前台还在值班，访客却从后门随便进出。后端端口只允许 127.0.0.1 和内网访问。

> **SRE 贴士**：实验里用 `&` 把后端扔到后台没问题，但生产服务必须交给 systemd 管理（自启、崩溃拉起、日志进 journal——卷 1 第 13 章 heartbeat.service 就是现成模板）。判断标准很简单：**凡是「断了要有人管」的进程，都不该靠 `&` 活着**。

<br />

## 8.4 反代骨架：server 与 location 逐行读

**这一节解决什么问题：把「访问 80 端口的 /api/ 就转发给 18081」翻译成 nginx 配置。就 10 来行，但每一行都值得读懂——这是你以后读一切反代配置的底本。**

### 8.4.1 先腾出 80 端口

卷 1 第 17 章配置的 book.conf（静态站点）现在占着 80 端口当默认站点。本章要让 api-proxy 接管 80，先把 book.conf 从 sites-enabled「下架」——只删软链接，配置本体还在 sites-available 仓库里（available 是仓库、enabled 是上架，卷 1 第 17 章讲过这对目录的分工）：

```bash
rm /etc/nginx/sites-enabled/book.conf
```

想恢复随时一句 `ln -s /etc/nginx/sites-available/book.conf /etc/nginx/sites-enabled/book.conf`。生产上一台 nginx 的 80 端口可以同时挂多个站点，靠 server_name 区分；实验机只有一套环境，先让 api-proxy 独占，思路最清晰。

动手前先确认 nginx 当前基线正常。真机 nginx 版本为 **1.26.3**（卷 1 第 17 章实测）。下面两段是卷 1 第 17 章的实测输出，原样复用（同一条命令、同一台真机）：

```bash
nginx -t
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```bash
curl -sI http://127.0.0.1/ | head -6
```

```text
HTTP/1.1 200 OK
Server: nginx
Date: Tue, 15 Dec 2026 01:13:02 GMT
Content-Type: text/html
Content-Length: 321
Last-Modified: Sun, 06 Dec 2026 11:07:40 GMT
```

基线是 200，说明改动前的 nginx 是健康的——**改配置前留一份「改前正常」的证据，是排障纪律**（本卷第 2 章分层排障的第一步：先知道什么时候是好的）。

顺带说清一个新手雷：如果图省事**不下架** book.conf 就让 api-proxy 也 `listen 80; server_name _;`，`nginx -t` 不会报错（语法合法），reload 后 error.log 却会出现 `conflicting server name "_" on 0.0.0.0:80, ignored`——两个 server 块抢同一个兜底域名，nginx 只认先加载的那个，另一个被静默忽略。你的新配置看起来「加载成功」，请求却永远进不来。这类「语法对、行为错」的问题，靠的是 error.log 和验证请求，不是 `nginx -t` 的绿灯。

### 8.4.2 写 api-proxy 配置

```bash
cat > /etc/nginx/sites-available/api-proxy << 'EOF'
server {
    listen 80;
    server_name _;

    location /api/ {
        proxy_pass http://127.0.0.1:18081/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
```

逐行读这份骨架：

- `server { ... }`：一个虚拟主机，nginx 按端口和域名把请求分进不同的 server 块。
- `listen 80`：监听 80 端口。流量从这扇门进。
- `server_name _`：`_` 是兜底写法——不管用户用什么域名访问都归这个 server 管（只有一套环境时最省事）。
- `location /api/`：路径分单规则——URI 以 /api/ 开头的请求进这个块。「前缀匹配」的细节与优先级见 8.6 节。
- `proxy_pass http://127.0.0.1:18081/;`：核心一行——把匹配到的请求转发给本机 18081。**末尾这个斜杠是本章最大的坑，单独开一节讲（8.5）**。
- 三行 `proxy_set_header`：转发时把来访者信息写进请求头带给后端，8.7 节逐个讲。

整条请求链路：curl 打 `http://book/api/info.json` → nginx 80 端口的 `location /api/` 前缀命中 → proxy_pass 按斜杠规则改写路径转发给 127.0.0.1:18081 → python 读出 /data/www/api/info.json 原路送回。

### 8.4.3 启用与生效

```bash
ln -s /etc/nginx/sites-available/api-proxy /etc/nginx/sites-enabled/api-proxy
nginx -t && systemctl reload nginx
```

`nginx -t` 检查语法（输出仍是卷 1 第 17 章实测那两行 ok / successful），通过后 `systemctl reload nginx` 让新配置平滑生效。**reload 会重新加载配置但不断开已有连接**——这正是卷 1 第 13 章讲过的 reload 与 restart 的分工：restart 是「歇业装修」，reload 是「换了排班表照常营业」。

### 8.4.4 配置放哪：/etc/nginx 的地图

以后你会读很多别人的 nginx 配置，先认门。Debian 上 /etc/nginx 的关键布局：nginx.conf 是主配置（全局参数 + http 块），末尾两行 include 依次收进 **conf.d/**（自定义片段：map、upstream、log_format 常放这里）与 **sites-enabled/**（站点上架目录，只放软链接）；sites-available 则是「仓库」，存所有站点配置本体。于是「写在哪才生效」有了答案：**server 块进站点文件；map/upstream/log_format 这类 http 级定义进 conf.d 或站点文件顶部（server 块之外）**——8.9 节的 map 就是这么放的。改完任何位置，`nginx -t` 都会整树重查，报错精确到文件和行号。

> **警告**：改 nginx 配置的完整流程必须是「改文件 → `nginx -t` → `systemctl reload nginx`」三步，**永远不要图省事直接 restart**。语法有错时 `nginx -t` 会拦住你；而 restart 遇到坏配置会直接起不来，正在服务中的站点当场中断——生产环境这就是一次 P2 以上事故。`nginx -t` 只查语法不动服务，零成本，没有理由跳过。

<br />

## 8.5 proxy_pass 的斜杠语义：一个坑值一节

**这一节解决什么问题：proxy_pass 末尾带不带 `/`，转发给后端的路径完全不同；线上「接口 404」的事故，一半栽在这一个字符上。**

### 8.5.1 先看两种写法的差异

还是前台类比：location 是「部门分单规则」，proxy_pass 是「转接动作」。末尾的斜杠决定转接时**报不报「部门分机号」**——带斜杠等于前台替访客把 /api/ 这个前缀摘掉再转接（去前缀）；不带斜杠则是原样转接（保留前缀）。

用同一个请求 `GET /api/info.json` 对照（这是面试和排障双高频考点，值得背下来）：

| location 写法 | proxy_pass 写法 | 后端实际收到的路径 | 后端反应 |
| --- | --- | --- | --- |
| `location /api/` | `http://127.0.0.1:18081/` | `/info.json` | 找 info.json，200 |
| `location /api/` | `http://127.0.0.1:18081` | `/api/info.json` | 找 /api/info.json，大概率 404 |
| `location /api/` | `http://127.0.0.1:18081/v2/` | `/v2/info.json` | 前缀被换成 /v2/，200 |

规则一句话：**proxy_pass 除了主机和端口之外还写了路径（哪怕只有一个 `/`），nginx 就用「匹配前缀 + proxy_pass 路径」拼接改写；一个路径都没写，就原样透传**。本章 8.4 的配置两处都有斜杠（`location /api/` + `proxy_pass ...:18081/`），属于最常用的「去前缀」组合：后端只看到 /info.json，它根本不知道自己前面还站着个 /api/ 的门牌。

两个补充细节，免得极端场景抓瞎：一是**查询串（问号后面的部分）不受改写影响**——/api/info.json?page=2 无论哪种写法，后端都原样收到 ?page=2；二是第三行的「前缀替换」写法等价于给后端套了层「改名马甲」，旧路径迁移新系统时偶尔用到，但可读性差，务必加注释，否则三个月后没人（包括你自己）看得懂这行在干嘛。

### 8.5.2 location 少个尾斜杠：另一个变体坑

还有一种写法是 location 本身不带尾斜杠：`location /api`。前缀匹配下它不仅能匹配 /api/，还能匹配 **/apix、/api-v2** 这类「恰好以 /api 开头」的路径——只要后端真有个 /apix 接口，或者你想挡掉 /apix 的扫描流量，这个行为就可能和你想的不一样。稳妥做法：**代理目录统一写 `location /api/`（带尾斜杠）**，语义最明确。

### 8.5.3 斜杠对照实验：亲手踩一遍

坑这个字，听过不算数，踩过才算会。花两分钟把「保留前缀」写法也跑一遍：

```bash
sed -i 's#proxy_pass http://127.0.0.1:18081/;#proxy_pass http://127.0.0.1:18081;#' /etc/nginx/sites-available/api-proxy
nginx -t && systemctl reload nginx
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1/api/info.json
```

```text
404
```

真机输出（book 实测）：从 200 变成 404。`-o /dev/null -w "%{http_code}"` 是卷 1 第 17 章 check.sh 里的老朋友——只取状态码。看后端终端立刻明白：它收到的请求是 `GET /api/info.json`，而 /data/www/api 里并没有 api 子目录，404 完全合理——前缀被原样带过去了，后端却没接它的准备。

第二步改回来（sed 两端对调再跑一遍），curl 恢复 200。这个实验的价值在于建立条件反射：**改 proxy_pass → reload → curl 看码 → 后端日志对路径**，四步十秒钟，斜杠对不对当场现形。

### 8.5.4 一个字符怎么核验

改完斜杠不要靠脑补，用真实请求核验——后端是 python http.server 时它会把收到的每个请求打在终端上：

```bash
curl -s http://127.0.0.1/api/info.json
```

```text
127.0.0.1 - - [15/Dec/2026 10:41:11] "GET /info.json HTTP/1.0" 200 -
```

真机输出（book 实测）：看引号里 `GET /info.json`——前缀 /api/ 被摘掉了，证明「去前缀」生效；同时注意 `HTTP/1.0`，nginx 默认用 1.0 协议转发，这个细节第 9 章讲连接复用时还会回来收尾。

> **SRE 贴士**：任何 proxy_pass 改动，上线前拿一条**真实业务路径**打一遍全链路（curl 出状态码 + 后端日志对路径），比任何想象都可靠。生产 vs 实验室的差别只在流量大小，不在坑的密度——斜杠坑在实验室和在线上是同一个坑。

<br />

## 8.6 location 匹配优先级：谁的规则谁说了算

**这一节解决什么问题：一个 server 块里往往有多个 location，同一个 URI 到底进哪一个？优先级规则搞不清，配置就是薛定谔的猫。**

### 8.6.1 五种 location 写法

**location（定位块）**是 server 内部的路径分单规则，共五种写法：

| 写法 | 名称 | 含义 |
| --- | --- | --- |
| `location = /health` | 精确匹配 | URI 必须一字不差等于 /health |
| `location ^~ /api/` | 前缀短路 | 最长前缀命中后不再尝试正则 |
| `location ~ \.php$` | 正则匹配 | 区分大小写的正则，命中即用 |
| `location ~* \.(jpg|png)$` | 正则匹配（不区分大小写） | JPG、jpg 都算 |
| `location /api/` | 普通前缀 | 以 /api/ 开头即候选，取最长 |

### 8.6.2 优先级四步定序

nginx 拿到一个 URI，按下面的顺序定夺，**命中即停**：

1. **`=` 精确匹配**：有且命中，立刻定案，后面全部不看（最快，适合 /health 这类高频探测路径）。
2. **找最长普通前缀**：在所有前缀 location 里选出匹配最长的那个；如果它带 `^~`，直接定案，跳过第 3 步。
3. **正则按书写顺序**：依配置文件里的先后顺序逐个试 `~` / `~*`，第一个命中的定案（所以正则的书写顺序有讲究）。
4. **兜底**：正则全军覆没，就用第 2 步选中的那个最长前缀。

把这个决策过程背成四步口诀：**精确 > 前缀短路 > 正则 > 普通前缀**，正则内部「先写先测」。

对照表（建议连同 8.6.1 一起记）：

| 优先级 | 写法 | 一句话记忆 |
| --- | --- | --- |
| ① 最高 | `= /health` | 精确命中，立即定案 |
| ② | `^~ /api/` | 最长前缀 + 有权跳过正则 |
| ③ | `~`、`~*` | 按书写顺序，先到先得 |
| ④ 最低 | `/api/`、`/` | 没人认领时的最长前缀兜底 |

一个把四种都用上的例子（可读不可抄，正则部分按需改写）：

```nginx
server {
    listen 80;
    server_name _;

    location = /health {
        return 200 '{"status":"ok"}';          # ① 探活专用，精确且最快
    }

    location /api/ {
        proxy_pass http://127.0.0.1:18081/;    # ②④ 前缀转发
    }

    location ~* \.(jpg|png|css|js)$ {
        expires 7d;                            # ③ 静态资源命中正则，缓存 7 天
    }

    location / {
        root /srv/www;                         # ④ 兜底静态站
    }
}
```

请求 /api/info.json：不等于 /health，最长前缀 /api/（不带 ^~，先记下），正则 `\.(jpg|...)$` 试了不命中，回落到第 2 步的 /api/——走反代。请求 /logo.png：正则命中，走静态缓存。请求 /health：第 1 步直接定案，连正则都不看。

### 8.6.3 一个必须踩明白的组合：前缀转发遇正则截胡

把上面的例子稍微改一步，坑就出现了：假设你在配置里又加了一条正则，想给 JSON 接口加缓存头——`location ~* \.json$ { add_header Cache-Control "max-age=60"; }`。现在再请求 /api/info.json：最长前缀是 /api/（不带 ^~），于是 nginx 继续试正则——`\.json$` 命中！**这条请求被正则截胡了，根本不会进反代**，客户端直接拿到 nginx 本机的 404（本机没有这个文件）。

这就是不带 `^~` 的前缀 location 的软肋：它只是「正则的候选落选者」。**给反代目录加 `^~` 就是给分单规则上锁**——`location ^~ /api/ { proxy_pass ...; }` 意思是「/api/ 开头的请求归我，正则免谈」，你的 API 从此不会被任何新加的正则误伤。生产配置里，转发类 location 建议一律带 `^~`；`=` 留给 /health 这类探测路径（监控系统每几秒敲一次门，走最快的通道）。还要记住：**一个请求只会进一个 location**，不存在「先走 /api/ 再叠加正则」的叠加态——想同时获得转发和缓存头，就把两件事写进同一个块里。

### 8.6.4 自查法：给每个块装一个「门牌」

location 一多，「这个请求到底进了哪个块」最快的自查手段是**临时门牌法**：给每个块加一行不同的 `add_header X-Match "prefix-api" always;`（always 让 404 等失败响应也带头），`curl -sI | grep -i x-match` 一眼看穿进了谁家，查完删掉门牌、`nginx -t` 后 reload 还原——三分钟的自查，比对着规则表冥思苦想可靠得多。

> **SRE 贴士**：location 越写越多之后，「这个请求到底进了哪个块」最省事的验证法是给每个块配一条不同的 access_log 或者临时加一个返回头，`curl -sI` 一眼看穿。规则背不全没关系，验证手段必须随身带——这比背表更接近排障的本质。

<br />

## 8.7 proxy_set_header 三件套：把来访者信息带给后端

**这一节解决什么问题：nginx 转发后，后端看到的 TCP 连接来自 127.0.0.1——它眼里所有访客都是「前台」本人。怎么把真实来访者的信息捎进去？**

### 8.7.1 为什么要捎话

本卷第 4 章讲过：HTTP 请求头是请求自带的「信封备注」，转发请求时 nginx 可以增删改这些备注。不捎话的代价很实际：卷 1 第 7 章分析 access.log 时，来源 IP 一栏是 192.168.31.21 这样的直接访客；一旦流量前面挂了反代，后端日志里全是 127.0.0.1 或 172.16.0.2——审计说不清谁动的手，风控没法按 IP 拉黑，排障少一半线索。**后端取真实 IP，靠的就是下面三件套**（8.4 的配置里已经写好）：

```nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

### 8.7.2 三件套逐个讲

- **Host $host**：把用户原始请求里的域名原样带给后端。不设的话 nginx 默认用 proxy_pass 里写的 127.0.0.1 当 Host，后端如果是按域名分站点的应用（比如 Django、Spring 的多站点路由）就会路由错乱。
- **X-Real-IP $remote_addr**：单个值——直连 nginx 的那个客户端地址。$remote_addr 是 TCP 层的真实来源，伪造不了（TCP 三次握手的对端，本卷第 1 章的底子）；如果有 CDN/外层 LB，它则是「上一跳」的地址。
- **X-Forwarded-For $proxy_add_x_forwarded_for**：一串值——HTTP 扩展头，记录请求一路上经过的每一跳 IP，逗号分隔、从左到右按时间追加。后端取链上第一个 IP 就是「最原始的来访者」。

后端侧的读法：单机反代（本章场景）直接读 X-Real-IP 最省心；多层代理（CDN → LB → nginx）读 X-Forwarded-For 的最左值。读哪一个、信到什么程度，取决于你的信任边界。后端各语言取法思路一致——Python 的 `request.headers.get("X-Real-IP")`、PHP 的 `$_SERVER['HTTP_X_REAL_IP']`、Go 的 `r.Header.Get("X-Real-IP")`——**反代捎话，应用读话，两头约定好头名，链路就通了**（本机演示后端是纯静态服务，读头这步等你以后用真框架时再体验）。

> **警告**：X-Forwarded-For 的最左值来自客户端发送的第一个请求头，**客户端可以自己伪造一个塞进来**。无脑信任最左值，等于给刷量、绕过限流开了后门。正确姿势是「从右往左」剔除你亲自部署、可信的基础设施节点，取可信链上第一个未知 IP——云厂商 LB 的官方文档都会给出各自的取法，接入时照做。

> **SRE 贴士**：三件套建议写进公司/个人的「反代配置模板」里随取随用，而不是每次现场回忆。生产与实验室的差别在于：实验室少了哪件套最多是日志不好看，生产上少配 X-Real-IP，风控和审计系统会集体「失明」。进阶一步，还可以给 nginx 自己的 access.log 换个带 `$http_x_forwarded_for` 列的 log_format（$http_ 前缀=按名字取请求头），多层代理下一条日志就能同时看到「上一跳」和「最原始访客」，排查刷接口时一行顶过去翻三层设备。

<br />

## 8.8 超时三参数：慢后端的保险丝

**这一节解决什么问题：后端卡住时，nginx 该等多久？等太久拖死自己，等太短误杀慢请求。三个参数各管一段路。**

| 参数 | 管哪一段 | 默认值 | 典型调整场景 |
| --- | --- | --- | --- |
| `proxy_connect_timeout` | 与后端**建立 TCP 连接**的最长等待 | 60s | 后端明明活着却建连慢（负载过高、连接队列满） |
| `proxy_send_timeout` | 把请求**发给**后端的间隔超时 | 60s | 客户端上传大文件、后端接收慢 |
| `proxy_read_timeout` | 等**后端回话**的间隔超时 | 60s | 后端计算慢（长查询、报表导出） |

三个都写成时间值，用法相同（放在 location 或 server 块里）：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:18081/;
    proxy_connect_timeout 5s;
    proxy_read_timeout 75s;
}
```

还有一条继承规则，免得调参时懵：三个参数写在 http、server、location 哪一层都合法，**就近覆盖**——推荐姿势是「http 层给一套保底默认，个别慢 location 单独放宽」，而不是每处都抄一遍大数值。

怎么读「超时」：它们大多计量的是**两次成功读写之间的间隔**，不是总时长——proxy_read_timeout 75s 的意思是「后端只要还有动静，nginx 就继续等；连续 75 秒一个字节都不吐，才算超时」。超时的代价是 nginx 回 **504 Gateway Timeout**——本卷第 4 章讲过它与 502 的分工：502 是「回了但回得不对/连不上」，504 是「迟迟不开口」。

> **SRE 贴士**：超时参数别无脑调大。把 proxy_read_timeout 拉到 300s，「慢请求」确实不 504 了，但每一条卡住的连接都占着 nginx 和后端的一条资源，并发一上来整体一起拖死。正确思路是分级：多数接口保持默认 60s，确实慢的导出类接口单独加一个 location 放宽，并在后端把这类任务改异步（排队 + 轮询）。

<br />

## 8.9 WebSocket：把「一问一答」升级成「专线电话」

**这一节解决什么问题：聊天、行情、协同编辑这类功能要求服务器能主动推消息，HTTP 一问一答的模式不够用。让 nginx 放行 WebSocket 升级，就两行配置加一个 map。**

**WebSocket（网络套接字协议）**——在 HTTP 握手之后「升级」出的一条双向长连接：客户端和服务器都能随时主动说话。类比继续用前台：普通 HTTP 请求是前台代收发信件（一来一回，信必先经前台）；WebSocket 是前台帮你和部门之间**拉了一条专线电话**——线接通后你们聊多久、谁先开口，前台都不再插手（但线路还是它给接的）。

升级过程靠两个请求头完成：客户端发 `Upgrade: websocket` 和 `Connection: Upgrade`（本卷第 4 章讲过 Connection 头管理连接行为），服务器同意后回 **101 Switching Protocols**，此后这条连接不再是 HTTP 语义，进入 WebSocket 双工模式。网页聊天、行情推送、协同编辑这类「服务器要主动说话」的业务都在用它——轮询也能勉强凑合，但全是无效往返，延迟和开销都差一个量级。

麻烦在于：nginx 转发时默认会「用完即断」连接，且不知道要把 Upgrade 头带上去，专线就接不通。标准解法三件（map 必须写在 http 层级——Debian 的 sites-available 文件本就被 include 在 http 块里，直接放在 server 块外面即可）：

```nginx
# 放在 api-proxy 文件里、server 块之外
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
```

```nginx
# server 块内，需要 WebSocket 的 location 里
location /ws/ {
    proxy_pass http://127.0.0.1:18081/;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
}
```

`map $http_upgrade $connection_upgrade` 这段建一张小映射表：客户端带了 Upgrade 头（$http_upgrade 非空）→ 转发时 Connection 填 upgrade；没带（空串）→ 填 close。这样同一个 location 既能伺候普通请求又能伺候 WebSocket 升级。`proxy_http_version 1.1` 是升级的前提——Upgrade 头在 HTTP/1.0 里不合法。

一个生产上极常见的「玄学断线」也和超时参数有关：WebSocket 建立后客户端可能几十分钟不说话，而 **proxy_read_timeout 管的不只是普通响应，也管这条专线上的读间隔**——默认 60s 读不到数据，nginx 就把专线掐了，前端表现是「聊着聊着自己掉了」。修法两派：给该 location 单独放宽 proxy_read_timeout（治标），或让应用层周期性发心跳保活（治本，还能顺便探活）。知道根因在 read timeout，「WS 莫名断线」就不用从前端排查到后端了。

> **SRE 贴士**：排查「WebSocket 连不上」，第一反应查三处：proxy_http_version 是不是 1.1、Upgrade/Connection 两行头在不在、中间有没有其他代理层（CDN、云 LB）不支持或未开启 WebSocket 透传。第三处最隐蔽——每多一层设备，就多一次「专线被中途掐断」的机会。

<br />

## 8.10 全链路验证：从 curl 到后端文件

**这一节解决什么问题：配置写完不等于能用。按「语法 → 平滑生效 → 实际请求 → 后端日志对账」四步闭环验证，才敢说这章交付了。**

前三步一气呵成（nginx -t 的输出即卷 1 第 17 章实测那两行）：

```bash
nginx -t && systemctl reload nginx
curl -s http://127.0.0.1/api/
```

```text
<!DOCTYPE HTML>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Directory listing for /</title>
</head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href="info.json">info.json</a></li>
</ul>
<hr>
</body>
</html>
```

真机输出（book 实测）：这是 python http.server 的目录列表页——**它证明请求真的穿过了 nginx、落到了后端手上**（nginx 自己不会长这样）。再取具体文件：

```bash
curl -s http://127.0.0.1/api/info.json
```

```text
{"service":"api-demo","ver":"1.0"}
```

内容与 8.3 节写入 /data/www/api/info.json 的完全一致。最后一步对账：看后端进程的终端，应新增一行 `GET /info.json HTTP/1.0" 200` 的访问记录（见 8.5.4 示例）——客户端路径、nginx 改写、后端收到的路径三者在日志里对上了，闭环才算完成。

期间如果中途改过配置，记住生效铁律：`nginx -t` 过了才 `systemctl reload nginx`；reload 平滑重载、不断连接（卷 1 第 13 章），这正是它适合生产的原因。

### 8.10.1 改坏了怎么办：三步回滚

验证不过关时的标准动作——**先恢复服务，再慢慢查**（与卷 1 第 17 章复盘节的回滚预案同一套思想）。习惯动作：每次动配置前先 `cp api-proxy api-proxy.bak` 留底（.bak 别放进 sites-enabled，否则也会被加载）。真改砸了就三行命令回到上一个已知正常的状态——`cp api-proxy.bak api-proxy` 还原文件 → `nginx -t` 验语法 → `systemctl reload nginx` 平滑重载，最后 curl 冒烟确认。定位问题可以之后慢慢来（`diff` 两个文件就知道刚才改了什么），但用户的请求一分钟都不用多等。**生产变更的优先级永远是：恢复服务 > 查明原因。**

至此，第 8 章的「单后端反代」已经完整闭环：前台能在 80 端口统一接客，按路径把 /api/ 转给 18081，把真实来访者信息捎到后端，出了 502 你也有全套排查动作。但前台目前只会「一根筋转接」——后端只有一家。第 9 章让它学会真正的调度：同一类请求转给一排后端轮流处理、谁病了就跳过谁、客人太多就限流，以及发布新版本时怎么小步切流。

> **SRE 贴士**：把这套四步验证做成自己的「变更 checklist」：语法检查、平滑加载、请求冒烟（打真实路径看状态码）、日志对账。四个格子都打勾，这次 nginx 变更才算完成——SRE 的「完成」从来不以「配置写完了」为准，以「验证过了」为准。

<br />

## 8.11 502 排障专段：前台背后没人

**这一节解决什么问题：502 是反代架构最高频的故障码。按分层思路三分钟内定位「后端挂了、端口错了还是权限不够」，是这章给你的看家本领。**

### 8.11.1 先分清 502 / 504 / 503

本卷第 4 章把 5xx 归为「服务端出错」，反代场景下三个码各有明确含义：

| 状态码 | 全称 | 反代语境下的一句话 | 常见根因 |
| --- | --- | --- | --- |
| 502 Bad Gateway | 网关错误 | 前台转接了，但**对方没接/答非所问** | 后端进程挂了、端口错了、连接被拒 |
| 504 Gateway Timeout | 网关超时 | 对方**迟迟不开口**（见 8.8 节） | 后端卡死、慢查询、超时设太短 |
| 503 Service Unavailable | 服务不可用 | 前台主动说**现在不接客** | 主动维护、限流（第 9 章）、上游全挂 |

记法：502 是「接不通」，504 是「等不到」，503 是「不让进」。

### 8.11.2 分层排障：从门口往里查

本卷第 2 章讲过分层排障：网络层 → 传输层 → 应用层，一层层排除。502 的排查刚好沿这条线走。先复现故障——把后端进程干掉（%1 是它作为后台任务的编号，`jobs` 可查）：

```bash
kill %1
curl -sI http://127.0.0.1/api/info.json | head -1
```

```text
HTTP/1.1 502 Bad Gateway
```

前台还在营业（nginx 活得好好的，能秒回你），但它背后那个部门没人了。然后四条命令逐层查：

```bash
ss -tlnp | grep 18081
ps aux | grep http.server | grep -v grep
```

```text
root     1899852  0.0  0.2 105896 18568 ?        S    Dec13   0:51 python3 -m http.server 18080 --bind 127.0.0.1
(no output above = port free, process dead)
```

```bash
tail -5 /var/log/nginx/error.log
```

```text
2026/12/15 10:37:59 [error] 2778171#2778171: *46 connect() failed (111: Connection refused) while connecting to upstream, client: 127.0.0.1, server: _, request: "HEAD /api/info.json HTTP/1.1", upstream: "http://127.0.0.1:18081/info.json", host: "127.0.0.1"
```

error.log 这行是 502 的「第一现场」：`connect() failed (111: Connection refused)`——nginx 按 proxy_pass 去连 127.0.0.1:18081，被操作系统直接拒绝（那个端口没人听）。`upstream: "http://127.0.0.1:18081/info.json"` 还顺手展示了改写后的路径，可以和 8.5 节的斜杠语义互相印证。

### 8.11.3 三种根因逐个复现与修复

**根因一：后端进程挂了（上面复现的正是这种）。** 演示环境直接重启进程即可：`python3 -m http.server 18081 --directory /data/www/api &`，再 curl 应恢复 200。生产上更要紧的是「为什么挂」：OOM（journalctl -u 服务名 | grep -i oom）、崩溃（进程日志）、被人 kill，别只拉起来不查尸。

**根因二：端口/地址写错。** proxy_pass 写成 18082 而后端在 18081，症状与根因一完全一样（都是 Connection refused）。区分靠 `ss -tlnp | grep 18081`：端口有人监听但 nginx 还报 refused，就回头核对配置里的端口数字——**排障先看进程，再看配置，顺序别反**。

**根因三：权限不够。** 典型场景是后端用 unix socket 通信（如 php-fpm）：socket 文件属主是别的用户，nginx 的 www-data 无权读写，error.log 里报 `Permission denied while connecting to upstream`。修法是把 socket 目录/文件的属组交给 www-data 或调整权限——照卷 1 第 6 章的最小权限思路给，不要 777。

### 8.11.4 一张排障速查表

| 现象 | 可能原因 | 排查命令 | 解决 |
| --- | --- | --- | --- |
| 全部请求 502 | 后端进程挂了 | `ss -tlnp \| grep 端口`、`ps aux \| grep 后端名` | 拉起进程，查挂因 |
| 全部请求 502 | proxy_pass 端口写错 | 对比 `ss` 实际监听与配置 | 改配置，`nginx -t` 后 reload |
| 部分 502 | 后端偶发崩溃 | `journalctl -u 后端 \| tail` | 修代码/加 systemd 自动拉起 |
| 502 且报 Permission denied | unix socket 权限 | `ls -l /run/php*`、`namei -l 路径` | 改属组或权限，勿 777 |
| 504 | 后端处理慢/超时太短 | 后端慢日志、8.8 节三参数 | 优化慢查询或分级放宽超时 |
| curl 返回 000 | nginx 本身没起来 | `systemctl status nginx` | 先修 nginx 再谈反代 |

> **SRE 贴士**：值班遇到 502 的黄金动作顺序：**先看 error.log 的最后一行**——nginx 会把连不上谁、为什么连不上写得明明白白，九成情况第一行日志就定位了。剩下的两成，才需要按 8.11.2 的分层命令逐层查。别一上来就在后端机器里乱翻，前台给你的证词永远是第一手证词。

### 8.11.5 用户视角：502 页面也能体面

故障总会发生，区别在用户看到什么：默认的 nginx 502 页面是一行冰冷的白底英文，体面的做法是给个自定义页——「系统正在抢修，请稍后再来」：

```nginx
server {
    listen 80;
    server_name _;

    error_page 502 503 504 /maintenance.html;

    location = /maintenance.html {
        root /srv/www;
        internal;                      # 只允许内部跳转，外部直接访问会 404
    }
}
```

逐行读：error_page 把 502/503/504 统一改道到静态安抚页（提前写好放进站点目录）；`internal` 是个巧思——该页只能被 error_page 跳转触达，用户手输地址进不来，避免「故障预告页」被搜索引擎收录。改完照例 `nginx -t` 后 reload，再用 8.11.2 的 kill 法复现一次 502，浏览器里看到的就是你自己的文案。**故障页是产品的一部分，也是 SRE 面向用户的一线脸面。**

### 8.11.6 收尾：把演示后端交给 systemd

实验收尾前，把 8.3 节那个靠 `&` 活着的进程「转正」。照卷 1 第 13 章 heartbeat.service 的模板写一个 unit：

```bash
pkill -f "http.server 18081"
cat > /etc/systemd/system/api-demo.service << 'EOF'
[Unit]
Description=API demo backend (python http.server)
After=network.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 18081 --directory /data/www/api
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
systemctl daemon-reload && systemctl enable --now api-demo
```

真机输出（book 实测）：`systemctl enable --now api-demo` 打出自启软链一行；`systemctl status api-demo --no-pager` 头部如下——`active (running)` 且 `enabled`：

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/api-demo.service' → '/etc/systemd/system/api-demo.service'
```

```text
● api-demo.service - API demo backend (python http.server)
     Loaded: loaded (/etc/systemd/system/api-demo.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 10:37:59 UTC; 36ms ago
 Invocation: d0bf9b63ea384d5bb48c9bf708cb16a9
   Main PID: 2778245 (python3)
      Tasks: 1 (limit: 9551)
     Memory: 4.3M (peak: 4.3M)
        CPU: 15ms
```

逐条读：pkill -f 按完整命令行结束旧进程；ExecStart 用绝对路径；Restart=on-failure 让崩溃后自动拉起；daemon-reload 是改完 unit 的固定动作（卷 1 第 13 章的口诀），enable --now 一步完成「设自启 + 立即启动」。从此这个后端挂了会被 systemd 拉起、开机自己回来——8.11.2 的「进程挂了」这类故障，在它身上只剩「看 systemd 为什么反复拉不起」一种玩法了。

<br />

## 本章小结

- **方向**：正向代理替用户出门（对服务器隐藏用户）；反向代理替服务器接客（对用户隐藏后端）。本章的主角是后者——nginx 当前台。
- **四大理由**：统一入口与证书、动静分离、隐藏后端、给切流/限流留后手（第 9 章展开）。
- **骨架**：server 块管「哪个端口哪个域名」，location 管「哪条路径」，proxy_pass 管「转给谁」。
- **斜杠语义**：proxy_pass 带路径（含一个 `/`）= 去前缀改写；不带 = 原样透传；`location /api/` 带尾斜杠避免误匹配 /apix。
- **优先级**：`= ` 精确 > `^~` 前缀短路 > 正则（按书写顺序）> 普通前缀取最长。
- **三件套**：Host 保域名路由，X-Real-IP 给单值真实 IP，X-Forwarded-For 记整条代理链（注意可伪造）。
- **超时三参数**：connect 管建连、send 管发请求、read 管等响应；504 是「等不到」，502 是「接不通」。
- **WebSocket**：map + Upgrade/Connection 两行头 + proxy_http_version 1.1，专线就通了。
- **验证闭环**：nginx -t → reload → curl 冒烟 → 后端日志对账；502 排障先看 error.log 最后一行。
- **502/504/503**：接不通 / 等不到 / 不让进；error_page 能让故障页也体面。
- **进程转正**：演示后端最终交给 systemd 管理（enable --now + Restart=on-failure），「&」只是实验室的临时工。

## 动手练习

1. **动手**：从 8.3 节开始完整复现本章实验——起 18081 后端、写 api-proxy、下架 book.conf、`nginx -t` 后 reload，最终让 `curl -s http://127.0.0.1/api/info.json` 返回 JSON，并粘贴后端进程打出的那行访问日志对账。
2. **概念**：把 `location /api/` + `proxy_pass http://127.0.0.1:18081`（去掉末尾斜杠）改为「保留前缀」写法后，`/api/info.json` 在后端会变成什么路径？用 8.5 节的表格和后端日志验证你的答案。
3. **思考**：某天接口突然全体 502，你登录机器发现 `ss -tlnp | grep 18081` 有输出、error.log 却在报 `connect() failed (111: Connection refused)`。写出你接下来三条排查命令及各自的判断依据（提示：监听的地址是不是 127.0.0.1？配置改没改过？error.log 的时间戳是新的吗？）。
