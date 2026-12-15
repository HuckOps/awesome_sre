---
title: "第 6 章 Docker Compose：一套栈一份 YAML"
sidebarTitle: "第 6 章 Compose"
---

# 第 6 章 Docker Compose：一套栈一份 YAML

> 第 5 章你学会了给容器挂卷、组网络，WordPress 加 MariaDB 两个容器已经能握手了。但回头看看你是怎么起它们的——两条十几行的 docker run，参数全靠记性，顺序全凭运气。本章请出 **Docker Compose**：把一整套栈的所有 run 命令写成一份 YAML 清单，一条命令按谱起舞、一条命令谢幕收摊。它也是卷 3 第 14 章那场六阶段手工总装在容器世界的答案——数小时手工，这次两份文件搞定。

> **本章目标**
> - 能说清 Compose 治的三个痛点：参数记不住、启动顺序靠运气、配置散落无文档；
> - 会装 docker-compose-plugin，分得清 docker compose（v2 插件）与 docker-compose（v1 老命令），知道 version 顶字段已成历史；
> - 能读懂并写出 services / volumes / networks 三段式 compose.yaml，YAML 两空格缩进不翻车；
> - 能用一份 compose.yaml 一键起 WordPress + MariaDB 栈，用 up / down / ps / logs / pull / restart 管它的生老病死，并用 HEALTHCHECK 让启动顺序从「赌运气」变成「等就绪」；
> - 会用 .env 把口令请出主文件（chmod 600、不进 git），分清 down 与 down -v 在数据去留上的天壤之别。

## 6.1 痛点现场：手敲三条 docker run 起一套栈

**这一节解决什么问题：先把「不用 Compose」的真实体验摆上台面——痛在哪里看清楚了，工具的价值才立得住。**

场景接第 5 章收尾：你要在容器里复刻卷 3 第 14 章那套 LEMP 栈，而且比上次多一位住户——phpMyAdmin（MariaDB 的网页版管理台，排查数据库问题时省得敲命令行）。手敲 docker run 是这么写的：

```bash
docker network create wpnet

docker run -d --name wpdb --network wpnet \
  -e MARIADB_ROOT_PASSWORD='Root_2026!Demo' \
  -e MARIADB_DATABASE=wordpress \
  -e MARIADB_USER=wpuser \
  -e MARIADB_PASSWORD='Wp_2026!Demo' \
  -v wpdb_data:/var/lib/mysql \
  --restart unless-stopped \
  mariadb:11.8

docker run -d --name wpweb --network wpnet \
  -e WORDPRESS_DB_HOST=wpdb \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD='Wp_2026!Demo' \
  -p 8082:80 \
  -v wpweb_data:/var/www/html \
  --restart unless-stopped \
  wordpress:6.9-apache

docker run -d --name wpadmin --network wpnet \
  -e PMA_HOST=wpdb \
  -p 8083:8080 \
  --restart unless-stopped \
  phpmyadmin:5.2
```

这还只是「能跑」的保守版本——生产上还得加内存限制、日志上限、健康检查，参数只多不少。三宗罪，条条都是 SRE 的日常：

1. **参数记不住**：十几个 flag 一次敲对是本事，敲错一个字符就是火烧连营；更糟的是口令写了两遍（`-e` 里重复出现），全靠人肉保持一致——抄错一处，WordPress 半夜连不上库。顺带一提，这几条命令一敲，口令就进了 shell history——卷 3 第 5 章口令三落点的第一条纪律当场阵亡。
2. **顺序靠运气**：先建网络、先起数据库、再起应用——这个顺序只存在你脑子里。命令敲反了，WordPress 连不上库当场躺平，你还得排查半天才想起来「哦，db 还没起」。
3. **隐形文档**：这套参数只活在 shell history 和你的记忆里。history 会被冲掉，记忆会被冲掉得更快。半年后机器要重建，卷 2 第 15 章手工攒出的「30 分钟重建手册」在容器世界退化成「全凭回忆」——接手的同事只能对着 `docker inspect` 考古。

先说句公道话：docker run 没有「错」——临时起个一次性容器做试验，单敲一条最省事。它的问题不在自己，在于**成套的活不该它干**：两个以上互相配合的容器开始，手工维持参数一致性和启动顺序的成本就指数上涨。

两个类比贯穿本章。**点餐视角**：单敲 docker run 是「单点」——每道菜单独下单报口味，菜一多必乱；Compose 是把整套写进一份**套餐菜单**，一单下去后厨按序配齐。**乐团视角**：docker run 是对单个乐手喊话「你，起，吹这个调」，而 Compose 给你一张**总谱**——谁是第一小提琴（先起的数据库）、谁是主唱（等他的应用）、各自的音量（参数）全写在纸上，你只负责按下播放键。

把三宗罪与解法的关系一句话钉住：三宗罪都源于「状态只存在于命令行现场」，而解法就是把状态**写成文件**。于是认识主角。**Docker Compose（Docker 官方的「组合」工具）**——读一份 YAML 清单，替你按正确顺序执行其中几十条 run 参数的工具。它不引入新引擎：底层还是第 1、2 章那套 Docker Engine，Compose 只是个「记账员兼指挥」。用主类比说：如果 Docker Engine 是港口的吊机与泊位（第 1 章的集装箱隐喻），Compose 就是调度塔里那张**整船装载计划**——哪只箱子先装、挂在哪、压舱货放哪，一纸计划，一令起航。这份「计划」有个正式的名字：compose 文件。

还有一个容易被忽略的副产品：**声明式**（declarative，说「要什么状态」而非「做什么步骤」）。compose.yaml 描述的是「这套栈最终长什么样」，而不是「第一步干什么第二步干什么」——卷 2 第 13 章 Ansible 的幂等思想在这里提前预热：状态写进文件，工具负责对齐现状与目标，6.5 节会亲眼看到它的兑现。

> **SRE 贴士**：口令写进 `-e` 参数会落进 shell history，写进 compose.yaml 会随文件进备份和 git——两条路都会泄密。本章 6.6 节专治这件事（`.env` + `chmod 600` + 不进 git），在那之前正文里的明文口令都当作「临时脚手架」，换到真机时先看完 6.6 再落地。

<br />

## 6.2 安装 docker-compose-plugin：给引擎配一支指挥棒

**这一节解决什么问题：Compose 不是一个独立软件，是 Docker CLI 的插件——装哪个包、怎么验证装好了、新老命令怎么分辨，三分钟交代清。**

**插件（plugin）**——装进 Docker CLI 的扩展命令，装完多出一个 `docker xxx` 子命令。Debian 13 上，Compose 的插件包叫 `docker-compose-plugin`，来自第 2 章配置的 Docker 官方 apt 源：

```bash
apt update
apt install -y docker-compose-plugin
```

```text
Hit:1 https://download.docker.com/linux/debian trixie InRelease
Hit:2 http://deb.debian.org/debian trixie InRelease
Reading package lists... Done
Building dependency tree... Done
All packages are up to date.
```

（示例输出，你的环境会略有不同：第一行 Hit 的 docker.com 源即第 2 章配置的 Docker 官方源——插件包就从这里来。）

<!-- TODO-VERIFY: apt update（可见 docker.com 官方源 InRelease） -->

```text
Reading package lists... Done
Building dependency tree... Done
The following NEW packages will be installed:
  docker-compose-plugin
Setting up docker-compose-plugin (5.6.0-1) ...
```

（示例输出，你的环境会略有不同：输出格式与卷 1 第 10 章装 hello 时一致。若第 2 章用官方源装引擎时已顺带装好这个包，apt 会报「0 newly installed」——同样是好消息，直接跳到验证。）

<!-- TODO-VERIFY: apt install -y docker-compose-plugin -->

验证——注意命令形态是 `docker compose`（**空格**）：

```bash
docker compose version
```

```text
Docker Compose version v5.6.0
```

（示例输出，你的环境会略有不同：本卷采集记录里 book 的引擎为 Docker Engine 29.8.2、compose 插件为 v5.6.0，版本号随时间演进，认准「能出版本号」即装好。）

<!-- TODO-VERIFY: docker compose version -->

一句分清新老命令：`docker compose`（空格）是 v2 时代**插件**写法，本书一律用它；老教程里的 `docker-compose`（连字符）是 v1 时代的独立 Python 程序，已停止维护。哪天你照抄老博客敲了连字符版而报 command not found，先检查是不是混用了两种写法，而不是急着装东西。

再看一眼老教程 compose 文件顶上那行 `version: "3.8"`——v2 时代**已经废弃**：它不再决定任何行为，写了反而收一条警告：

```text
WARN[0000] /root/wpstack/compose.yaml: the attribute `version` is obsolete,
it will be ignored, please remove it to avoid potential confusion
```

（示例输出，你的环境会略有不同：任何 compose 命令开头都可能打出这行 WARN，不拦操作，但提示你把顶上那行删掉。）

<!-- TODO-VERIFY: 带顶字段 version: "3.8" 的旧文件跑 docker compose 命令时的废弃告警 -->

至此三件套齐了：Docker Engine（引擎，第 1、2 章）、docker CLI（操作台）、docker compose 插件（指挥棒）。下一节写「谱子」。

一句交代「为什么做成插件」：v1 时代它是独立程序，与引擎版本脱节；v2 并进 CLI 插件体系，引擎与指挥棒版本同进退——这也是新老写法分叉的根源，看见连字符命令，先怀疑教程年代。

<br />

## 6.3 谱子的骨架：services / volumes / networks 三段

**这一节解决什么问题：compose 文件长什么样、放哪里、三大段各管什么——先把骨架立起来，6.4 才好填肉。**

文件名用 `compose.yaml`（官方首选）；老名字 `docker-compose.yml` 也认，属于兼容别名。文件放在哪个目录，**哪个目录就是本项目的大本营**——Compose 用目录名当**项目（project）名**：一份 compose.yaml 管的一组容器、网络、卷算一个项目，容器命名、网络命名都带项目前缀，一台机器跑多套栈互不打架。

骨架三段，一个服务都还没写就先立框架：

```yaml
services:
  # 每个 service = 一只集装箱 = 一位乐手；键名就是服务名（也是它将来的主机名）
  db:
    image: mariadb:11.8
  wordpress:
    image: wordpress:6.9-apache

volumes:
  # 具名卷登记处——第 5 章「数据与容器分离」在这里落地
  db_data:
  wp_data:

networks:
  # 不写也有默认网络；写出来可以多网分组（如「前端」「后端」各一张）
  default:
```

三段职责一句话一张表：

| 段 | 管什么 | 乐团/港口类比 |
| --- | --- | --- |
| `services` | 每只集装箱怎么装：用什么镜像、带什么参数、依赖谁 | 乐手名单与各自的分谱 |
| `volumes` | 数据安在哪：哪些具名卷供服务挂载 | 行李舱清单 |
| `networks` | 集装箱之间怎么通话 | 码头内部道路 |

写 YAML 前先复习铁律（卷 2 第 13 章立过）：**同级对齐、子级右移，一律用空格，惯例两空格，Tab 是非法字符**。YAML 靠缩进表达层级，Compose 报错一大半是缩进惹的祸——`image:` 前多敲一个空格，整份文件就解析失败。卷 2 第 13 章的 Ansible playbook 是这么写，本章的 compose.yaml 一字不差照办。

`image:` 是拉现成镜像（第 3 章）；想用第 4 章 Dockerfile 自己造的镜像，把这一行换成 `build: .`——本章全用官方现成镜像，先把主线跑通。再强调一次第 3 章的纪律：**镜像锁版本**。`image: mariadb:11.8` 而不是 `mariadb:latest`——不锁标签，下次 `up` 可能悄悄换了乐手，调子就变了。

networks 段什么时候要写？默认网络够用是常态；想把「对外的」与「只许内聊的」分成两张网（数据库只挂 backend 网、应用两头都挂）时才显式写出来——给服务加一个 `networks: [backend]` 键，网段声明放顶层 networks 段即可。本书主线一栈到底，用默认网络；「网可以分层」这个能力，第 8 章谈容器安全时会回来找你。

服务段还有几个本章会陆续用到的键，先混个脸熟：`build:`（用第 4 章 Dockerfile 现造替代现拉）、`healthcheck:`（体检单，6.5.4）、`restart:`（自愈策略）；`ports:` / `environment:` / `volumes:` / `depends_on:` 已在 6.4 亮相。这张键名清单也是读别人家谱子的字典——接手现成 compose.yaml 时按表对号，几分钟读懂它在干什么。

<br />

## 6.4 实战主线：WordPress + MariaDB 一键栈

**这一节解决什么问题：全卷最大的呼应点——把卷 3 第 14 章那场六阶段手工总装，压缩成一份 YAML。写完这份文件，你就拥有了一条「看得见、拷得走、重建得起」的整套栈。**

先安家。按卷 1 第 11 章的规矩，大动作往 20G 的 `/data` 盘放（book 根分区水位常年偏高），目录名取 `wpstack`——它同时会成为项目名：

```bash
mkdir -p /data/wpstack
cd /data/wpstack
nano compose.yaml
```

起栈前先掂量两位乐手的体格（卷 1 第 11 章 du/df 的水位意识）：`docker image ls "mariadb" "wordpress"` 看一眼，两个镜像合计约 700MB——book 根分区只剩约 1 GiB 余量，起栈前先确认镜像往哪落、放不放得下；盘不够时的对策见第 2 章 data-root 的搬法，或先清悬空镜像。

完整文件（这就是本章的「总谱」，逐段注释）：

```yaml
services:
  db:
    image: mariadb:11.8                 # 锁版本（第 3 章的纪律）
    environment:                        # 首次启动自动建库建号——卷 3 阶段二的 SQL 替身
      MARIADB_ROOT_PASSWORD: Root_2026!Demo
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wpuser
      MARIADB_PASSWORD: Wp_2026!Demo
    volumes:
      - db_data:/var/lib/mysql          # 账本仓库挂卷（第 5 章：数据与容器分离）
    restart: unless-stopped             # 崩了自己爬起来；宿主机重启也跟着起来（手动 stop 的除外）

  wordpress:
    image: wordpress:6.9-apache         # 自带 apache + PHP——卷 3 的前台与后厨都在里面
    depends_on:
      - db                              # 启动顺序进谱子：先 db，后 wordpress
    ports:
      - "8082:80"                       # 宿主 8082 → 容器 80（沿用卷 3 第 14 章的端口号）
    environment:
      WORDPRESS_DB_HOST: db             # 服务名即主机名！下一小节专门讲
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: Wp_2026!Demo
    volumes:
      - wp_data:/var/www/html           # 文章、主题、插件的全家当
    restart: unless-stopped

volumes:
  db_data:
  wp_data:
```

关键行读法，四条：

| 关键行 | 干什么 | 回扣 |
| --- | --- | --- |
| `image: mariadb:11.8` / `wordpress:6.9-apache` | 锁版本标签 | 第 3 章 tag 纪律；写作时的稳定线，你动手时以 Docker Hub tags 页为准——重点是「锁」，不是锁哪一版 |
| `environment:` 四个 MARIADB_* | MariaDB 官方镜像约定的变量：首次启动自动建库、建号、设口令 | 卷 3 阶段二三条 SQL 的镜像内置替身 |
| `volumes:` 两只具名卷 | 数据落卷不落容器层 | 第 5 章分离原则；删容器不删数据 |
| `depends_on:` / `ports:` / `restart:` | 顺序、门牌、自愈 | 启动顺序进谱子；8082 沿用卷 3 端口；崩溃自拉 |

`restart: unless-stopped` 值得多说两句，它是给乐手请的「常驻合同」：容器崩溃了自己爬起来；宿主机重启后跟着自动起来；唯独你亲手 `stop` 过的，它识趣地不再自启（unless-stopped 的字面意思）。三种写法对比：`no`（默认，躺平任锤）、`always`（连手动 stop 都在重启后复活）、`unless-stopped`（尊重手动停机的决定）——一套要长期跑的栈，第三种最合 SRE 的意，本章两处都写了它。

对照时刻——本章高潮的呼应点，卷 3 第 14 章的六个阶段逐一对位：

| 卷 3 第 14 章（手工六阶段） | Compose 一键栈 |
| --- | --- |
| 阶段一：apt 装 PHP-FPM 与扩展（14.2 节） | 不需要——wordpress 镜像里 PHP 与 apache 出厂自带 |
| 阶段二：三条 SQL 建库建号（14.3 节） | `MARIADB_DATABASE/USER/PASSWORD` 三个变量，首次启动自动建 |
| 阶段三：curl 下载、tar 解压、chown 属主（14.4 节） | 不需要——镜像就是官方打包好的 WordPress |
| 阶段四：写 nginx 站点配置、三步礼仪上架（14.5 节） | 不需要——自带 apache 当前台，`ports: "8082:80"` 一行开门 |
| 阶段五：手抄 wp-config 三个 define + 向导（14.6 节） | `WORDPRESS_DB_*` 变量替你写好 wp-config，浏览器只剩三分钟开户 |
| 阶段六：清单、排障、备份、升级（14.7–14.9 节） | 6.7 节生命周期三件套 + 第 7 章运维手艺接棒 |

六个阶段、六处配置、数小时手工——对位成**两份文件**（compose.yaml，加上 6.6 节的 .env）加一条命令。这不是 Compose 有魔法，而是官方镜像把阶段一至五的「标准答案」提前烧进了镜像与环境变量约定：卷 3 教你手工走一遍是知其所以然，本章一键起飞是站在答案上起飞。

所以「两份文件」的完整清单是：**compose.yaml**（栈的形状：谁、用什么镜像、怎么连）加 **.env**（栈的秘密：口令等敏感值，6.6 节收拾）。前一份是能见光的图纸，后一份是锁进抽屉的钥匙——两者合起来，就是这套栈的「全部真相」：拷走它们，任何一台装了 Docker 的机器都能起出一模一样的栈。卷 2 第 15 章那本 30 分钟重建手册，在容器世界被压缩成了这两页。

### 6.4.1 服务名即主机名：WORDPRESS_DB_HOST 为什么写 db

细看谱子里最神的一行：`WORDPRESS_DB_HOST: db`。db 不是 IP、不是域名，只是隔壁服务的名字，凭什么能连通？回忆第 5 章：自建网络自带**嵌入式 DNS（embedded DNS，容器网络里的内置域名解析）**——容器们通过一个内置解析器（127.0.0.11）用容器名互访。Compose 更进一步：连网络都替你建好（项目名+'_default'，如 `wpstack_default`），并把所有服务名自动注册进这套 DNS。于是 wordpress 容器里解析 `db`，拿到的就是 db 容器的 IP——链路画出来：

```mermaid
flowchart LR
    B["浏览器"] -->|"宿主端口 8082<br/>ports: 8082:80"| W["wordpress 容器<br/>WORDPRESS_DB_HOST: db"]
    W -->|"嵌入式 DNS 把 db<br/>解析成容器 IP（第 5 章）"| D["db 容器<br/>MariaDB · 3306"]
    D -.->|"卷 db_data<br/>数据不随容器生灭"| V["卷 db_data"]
```

这也解释了 6.1 痛点里 `--network wpnet` 与 `--name wpdb` 那套手工手续为何整段消失：网络与名字注册，指挥棒一挥全自动。你只需要记住一条约定：**服务名 = 主机名 = 互联时的门牌**。这条约定是可复用的：将来往栈里加任何服务（练习 2 的 phpMyAdmin），它连库也只需写 `PMA_HOST: db`——点名 `db` 这个服务名，一张网里人人可寻址。

收尾给一张「生产 vs 实验室」对照表——实验室把流程走顺，生产上的差异逐项记进运维笔记，届时换的是场景不是思路：

| 对照项 | 实验室（book 云电脑） | 生产（VPS / 公司环境） |
| --- | --- | --- |
| 栈的规模 | 2~3 个服务，单机一套 | 十几个服务分多套项目，一台机器多栈共存（项目名区分） |
| 文件管理 | compose.yaml 手写、随手改 | 进代码仓库走评审，改谱 = 变更，留记录（卷 2 第 13 章配置即代码） |
| 口令 | .env + 600（6.6 节） | 密钥管理器 / 编排层 Secret（第 13 章预告），.env 只是过渡 |
| 对外发布 | 平台发布 8082（卷 3 14.10 节） | 前面再挡一层 nginx 反代 + HTTPS（卷 2 第 8、6 章） |
| 单机天花板 | 一台 book 跑着玩 | 多机调度是 Kubernetes 的活（第 9 章起） |

> **SRE 贴士**：把 8082 抄进你的「端口登记表」（卷 3 第 14 章的旧习惯）：8081 演示站、8082 WordPress……若 8082 已被卷 3 手工栈占用，两个选择：停掉手工栈让位，或把本栈 `ports` 改成 `"8083:80"` 错开——改完记得同步登记表，半年后排障第一问「这台机器都跑着什么」就靠它。

<br />

## 6.5 指挥棒逐个学：up / ps / logs / pull / restart / down

**这一节解决什么问题：谱子在手，六个日常命令各管一件事——起、看、听、备、重启、收，每个都配「输出怎么读」。**

### 6.5.1 up -d：按下播放键

```bash
docker compose up -d
```

```text
[+] Running 7/7
 ✔ Network wpstack_default        Created
 ✔ Volume "wpstack_db_data"       Created
 ✔ Volume "wpstack_wp_data"       Created
 ✔ Container wpstack-db-1         Created
 ✔ Container wpstack-db-1         Started
 ✔ Container wpstack-wordpress-1  Created
 ✔ Container wpstack-wordpress-1  Started
```

（示例输出，你的环境会略有不同：`-d` 是 detach——后台运行，不把日志刷在前台。）

<!-- TODO-VERIFY: docker compose up -d（首次起栈，Network/Volume/Created/Started 序列） -->

逐行读，顺序就是 Compose 干活的顺序：

1. **Network Created**——先建项目网络 `wpstack_default`（6.4.1 的嵌入式 DNS 就住在这张网上）；
2. **两行 Volume Created**——两只具名卷先安家，数据先有住处再谈容器（第 5 章）；
3. **db：Created → Started**——按 `depends_on` 先起数据库；
4. **wordpress：Created → Started**——数据库就位后应用跟上。

命名规律 `wpstack-db-1` = **项目名-服务名-序号**，从名字就能反查出它属于哪个项目。整套栈从「敲三条长命令」变成「一条命令七行输出」，这就是套餐化的直观感受。

还有一个气质上的惊喜：**up -d 是幂等的**（卷 2 第 13 章的老词——重复执行结果不变）。什么都不改，再跑一遍：

```bash
docker compose up -d
```

```text
[+] Running 0/0
```

（示例输出，你的环境会略有不同：对完账发现现状与谱子一致，什么都不动——它不是「再起一套」，而是「把现状对齐到谱子」。）

<!-- TODO-VERIFY: 不改任何配置二次执行 docker compose up -d（Running 0/0，无变更） -->

这行「Running 0/0」值得品味：compose.yaml 是声明式目标（6.1 节的伏笔），`up -d` 永远做的是「对账」——差多少补多少，不差就不动。可以放心把它写进脚本和 cron，不用怕重复执行出乱子；这也是它与命令式的 docker run 最大的气质差别。

看状态用 `ps`：

```bash
docker compose ps
```

```text
NAME                 IMAGE                 COMMAND                  SERVICE     STATUS         PORTS
wpstack-db-1         mariadb:11.8          "docker-entrypoint.s…"   db          Up 3 minutes   3306/tcp
wpstack-wordpress-1  wordpress:6.9-apache  "docker-entrypoint.s…"   wordpress   Up 3 minutes   0.0.0.0:8082->80/tcp
```

（示例输出，你的环境会略有不同：两行 Up、服务名与镜像一目了然；PORTS 列的 `0.0.0.0:8082->80` 即门牌映射。）

<!-- TODO-VERIFY: docker compose ps -->

浏览器验收（本机彩排）：打开 `http://127.0.0.1:8082/`，或命令行看一眼：

```bash
curl -sI http://127.0.0.1:8082/ | head -3
```

```text
HTTP/1.1 302 Found
Location: http://127.0.0.1:8082/wp-admin/setup-config.php
Content-Type: text/html; charset=UTF-8
```

（示例输出，你的环境会略有不同：302 跳安装向导——与卷 3 第 14 章手工栈首次访问的行为一模一样；跟着向导三分钟开户即用，本机彩排 `127.0.0.1` 即可，对外发布照卷 3 14.10 节平台发布。）

<!-- TODO-VERIFY: curl -sI http://127.0.0.1:8082/（首访 302 跳安装向导） -->

`ps` 的 STATUS 列多说一眼：配置了 HEALTHCHECK 的服务会显示 `Up 3 minutes (healthy)` 这类「运行时长 + 体检结论」；PORTS 列的 `0.0.0.0:8082->80` 读作「宿主机 8082 → 容器 80」——怀疑端口没通时先看这里对账，再查防火墙。

### 6.5.2 logs -f：实时听演奏

```bash
docker compose logs -f --tail 5
```

```text
db-1         | 2026-12-15 10:41:02 0 [Note] mariadbd: ready for connections.
db-1         | Version: '11.8.2-MariaDB'  port: 3306  MariaDB Server
wordpress-1  | AH00558: apache2: Could not reliably determine the server's fully qualified domain name
wordpress-1  | 172.18.0.1 - - [15/Dec/2026:10:41:20 +0000] "GET /wp-admin/setup-config.php HTTP/1.1" 302
wordpress-1  | 172.18.0.1 - - [15/Dec/2026:10:41:35 +0000] "GET /wp-login.php HTTP/1.1" 200 5231
```

（示例输出，你的环境会略有不同：`-f` 实时跟随新日志，`--tail 5` 先倒最后 5 行防刷屏。）

<!-- TODO-VERIFY: docker compose logs -f --tail 5（多服务交错输出） -->

读法：行首前缀就是乐手名（`db-1` / `wordpress-1`），两位乐手的演奏按时间交织——db 的 `ready for connections` 是「我准备好了」的信号，wordpress 的 access log 是它在接客。`Ctrl+C` 退出聆听，不打扰演奏（容器照跑）。只想听一位乐手，把服务名缀在后面：`docker compose logs -f db`。日志的完整玩法第 7 章专章展开。

> **SRE 贴士**：`logs -f` 永远搭着 `--tail 200` 用——不加它，起栈久的服务一上来先倒几千行历史，真正的新日志早被顶出屏幕。卷 1 第 15 章 journalctl 的 `-n 20` 是同一个习惯：**先看尾巴，再决定要不要追实时**。

顺带一个初诊直觉：起栈后 wordpress 反复重启（`ps` 里 STATUS 反复变），十有八九是连不上库——先 `docker compose logs db` 看数据库的态度，再查 6.5.4 的就绪条件配了没有。容器排障的完整工具链，第 7 章成体系展开。

### 6.5.3 pull / restart / down：备料、重启、收摊

```bash
docker compose pull
```

```text
[+] Running 2/2
 ✔ db Pulled        8.4s
 ✔ wordpress Pulled 31.7s
```

（示例输出，你的环境会略有不同：提前把谱子要求的镜像拉到本地——改版本前先 pull 验货，别等 up 时才发现拉不动。）

<!-- TODO-VERIFY: docker compose pull -->

pull 还有个隐藏用途——**验标签**：谱子里标签写错（如 `wordpress:6.9-apahe` 手滑），pull 当场报 not found，几秒揪出笔误；等 up 时才发现，白等一轮。先 pull 后 up，把「拉镜像」与「起容器」分开验。

```bash
docker compose restart wordpress
```

（示例输出，你的环境会略有不同：只重启指定服务；不写服务名则全栈重启。**注意**：restart 只是「关机再开机」，**不重读 compose.yaml**——改了谱子想让它生效，得用 6.7 节的 `up -d` 按新谱重建，这是新手最常踩的坑之一。）

<!-- TODO-VERIFY: docker compose restart wordpress -->

`down` 一句带过：拆掉容器与网络，但**默认留下卷**——数据去留是大事，专段在 6.7。先补全暂停语义：`docker compose stop`（只停容器，容器还留着，`start` 一喊就归队）与 `docker compose down`（容器删掉，卷和镜像留下，下次 `up` 全新起）是两个档位——临时检修用前者，彻底下线用后者，中间的卷何时陪葬是 6.7 的重头戏。现在先回到启动顺序本身：`depends_on` 只保证「先造后造」，还差一步「等就绪」。

### 6.5.4 depends_on 升级：从「先造」到「等就绪」——HEALTHCHECK

现象：MariaDB 首次初始化要几秒到几十秒（建系统表、设口令），而 `depends_on` 只等 db 容器**启动**、不等它**就绪**。手气差时 wordpress 抢跑，连库失败报错退出——靠 `restart: unless-stopped` 反复重试碰运气，能跑，但 SRE 不赌运气。

解法两件套。给 db 配 **HEALTHCHECK（健康体检钩子）**——一条定期执行的体检命令，通过才算 healthy；再让 wordpress 把 `depends_on` 升级成 `condition: service_healthy`（等到体检合格才放行）：

```yaml
  db:
    image: mariadb:11.8
    # ……环境变量与卷同 6.4，略……
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s          # 每 10 秒体检一次
      timeout: 5s            # 单次体检 5 秒没回话算失败
      retries: 5             # 连续失败 5 次判 unhealthy
      start_period: 30s      # 开局 30 秒宽限期，失败不计数（初始化中）

  wordpress:
    # ……其余同 6.4……
    depends_on:
      db:
        condition: service_healthy   # 等体检合格再起，不再赌运气
```

HEALTHCHECK 既可写进 Dockerfile（第 4 章的造镜手艺），也可像上面这样直接写进 compose——本书选后者：不动镜像、只改谱子。官方 mariadb 镜像其实自带体检脚本（`healthcheck.sh`），这里显式写出是为了让你看清参数；自建镜像可用 `mariadb-admin ping` 一类命令充当体检单。容器的健康状态从此是一部小型状态机：

```mermaid
stateDiagram-v2
    [*] --> starting: up -d 造出容器
    starting --> healthy: 体检通过
    starting --> unhealthy: 宽限期后连续 retries 次失败
    healthy --> unhealthy: 某次体检失败
    unhealthy --> healthy: 恢复正常
```

再跑一次 `up -d`，输出里多了一行「Healthy」：

```text
[+] Running 2/2
 ✔ Container wpstack-db-1         Healthy
 ✔ Container wpstack-wordpress-1  Started
```

（示例输出，你的环境会略有不同：网络与卷已存在所以不再出现；关键变化是 db 先被等到 Healthy，wordpress 才 Started——顺序从「赌运气」变成「等就绪」。）

<!-- TODO-VERIFY: 配置 healthcheck + condition: service_healthy 后 docker compose up -d（出现 Healthy 行） -->

`ps` 的 STATUS 列也会多出 `(healthy)` 字样——6.7 节升级镜像、第 7 章排障时，这个状态都是第一眼先看的字段。

补一刀分工的边界，免得产生误会：**HEALTHCHECK 负责「亮状态灯」，不负责「治病」**——db 变 unhealthy 时 Compose 只如实亮红灯，不会自动重启；自愈靠 `restart:` 策略（管进程崩溃），体检灯管「进程活着却不干活」。「不健康就摘除/重建」的更严纪律，等 Kubernetes 探针（第 11 章）登场。

<br />

## 6.6 口令治理：把明文口令请出主文件

**这一节解决什么问题：compose.yaml 要进 git、要拷贝、要给同事看——它必须是能见光的文件；口令必须搬家，但搬家不能搬出「两处口令抄不一致」的老毛病。**

先盘点现状：6.4 的谱子里口令明文出现了三处（root 口令、db 口令、wordpress 侧引用）。卷 3 第 5 章说过口令的三个危险落点——shell 历史、凭据文件、应用配置；容器时代多了一个更宽的出口：**配置即代码**（卷 2 第 13 章）之后，compose.yaml 会进代码仓库、会出现在屏幕共享里、会被同事拷走。它天生是「能见光」的文件，明文口令混在里面等于把钥匙贴在公告栏。

解法是**插值（interpolation，占位符替换）**：谱子里写 `${变量名}` 占位，Compose 启动时自动从同目录的 `.env` 文件取真值。主文件改成：

```yaml
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
      MARIADB_DATABASE: wordpress
      MARIADB_USER: wpuser
      MARIADB_PASSWORD: ${MARIADB_PASSWORD}
```

```yaml
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: ${MARIADB_PASSWORD}
```

口令的真身搬进 `.env`（等号两边不留空格，一行一个）：

```text
MARIADB_ROOT_PASSWORD=Root_2026!Demo
MARIADB_PASSWORD=Wp_2026!Demo
```

然后收紧权限、挡住 git（`.gitignore` 是 git 的「不进门名单」，列进去的文件永不入库）：

```bash
chmod 600 .env
printf '.env\n' >> .gitignore
ls -l .env
```

```text
-rw------- 1 root root 62 Dec 15 11:20 .env
```

（示例输出，你的环境会略有不同：`-rw-------` 即 600，只有属主能读——卷 3 第 5 章「凭据文件 600」的容器版。）

<!-- TODO-VERIFY: chmod 600 .env && ls -l .env -->

这套写法一石三鸟：**主文件见得了光**（进 git、进屏幕共享都不泄密）；**口令只写一次**（两处服务都引用 `${MARIADB_PASSWORD}`，单一事实源——手工时代「两处口令抄不一致」的惨案从机制上绝迹）；**换机器成本清零**（拷两份文件过去，`chmod 600`，`up -d`，完事——卷 2 第 15 章重建手册的容器版只剩这四步）。

顺带分清两个容易混淆的写法：`.env` 文件是给 **compose.yaml 里的 `${}` 占位符**供数（发生在宿主机侧、写谱时替换）；另一种 `env_file: .env` 写法是把变量**整包塞进容器环境**（发生在容器侧）。本书主线用前者——占位符显式写在谱子里，哪个变量被用到一目了然。

插值生效没有？让 6.7.4 的干跑命令提前出场——`docker compose config` 会把渲染后的最终配置打出来，`config | grep MARIADB` 可见占位符已被 .env 里的真值替换，插值链路确认生效；也正因为渲染输出含明文口令，这条命令的结果别截图外传。

<!-- TODO-VERIFY: docker compose config 渲染输出（占位符被 .env 真值替换） -->

生产世界再往前一步，.env 也不是终点：实验室用「.env + 600 + 手动轮换」；生产则把口令交给密钥管理器（Vault 类）或编排层 Secret（第 13 章），轮换自动下发、取用全程留痕。实验室先把「明文与代码分层」练成肌肉记忆，生产上只是把「存放处」升级得更正式。

> **警告**：`.env` 绝不许进 git——明文口令入库等于保险柜钥匙贴在门上（卷 3 第 5 章）。万一已经提交过，口令要当**已泄露**处理：立刻换新口令再删文件，因为 git 历史里它永远查得到，「删掉」骗不过翻历史的人。

> **SRE 贴士**：仓库里放一份 `.env.example`（只写键名、值全留占位符如 `CHANGE_ME_STRONG`），真 `.env` 只存在于服务器上。新同事入职、新机器部署，照 example 填空即可——既不泄密，又不用口口相传「要配哪几个变量」。再用前记住 `.env` 的两个坑：**其一**，插值只认「项目目录下」的同名文件，compose 命令要在谱子所在目录跑；**其二**，改了 .env 必须 `up -d` 重新插值，`restart` 不会重算占位符——与「改谱要 up -d」是同一条铁律。

到 Kubernetes 世界（第 13 章），这类密钥还有更正式的住处（Secret 对象），机制不同，「明文与代码分层」的思想一脉相承；.env 里也不只装口令——镜像标签、对外端口这类「因环境而异」的值同样适合搬进去，结构性的决策留在谱子。

<br />

## 6.7 生命周期细节：卷的去留、按需重建与配置校验

**这一节解决什么问题：up / down 用熟之后，三个「差一点就翻车」的细节——删栈删不删数据？升级镜像惊不惊动邻居？谱子写错了能否在起栈前发现？**

### 6.7.1 down 默认留卷：拆房不搬行李

```bash
docker compose down
```

```text
[+] Running 3/3
 ✔ Container wpstack-wordpress-1  Removed
 ✔ Container wpstack-db-1         Removed
 ✔ Network wpstack_default        Removed
```

（示例输出，你的环境会略有不同：名单里只有容器与网络——**卷不在其列**。）

<!-- TODO-VERIFY: docker compose down（输出无 Volume 行） -->

验证卷还在：

```bash
docker volume ls
```

```text
DRIVER    VOLUME NAME
local     wpstack_db_data
local     wpstack_wp_data
```

（示例输出，你的环境会略有不同：两卷俱在。）

<!-- TODO-VERIFY: docker volume ls（down 之后卷仍存在） -->

此刻重新 `up -d`，WordPress **不会**回到安装向导——文章、账号都在卷里原封未动。记住这个默认行为的含义：**down 拆的是房，不动行李**（卷 = 数据，第 5 章分离原则的守门人）。数据安全还有一层：删栈前照卷 3 第 4 章的纪律做一次备份，双保险。

卷的备份手艺也顺手交代（一行命令，卷 3 第 4 章「库与文件都备」的思路 + 卷 1 第 16 章 tar 的老朋友）：起一个一次性小容器，把卷挂进来打包到宿主机：

```bash
docker run --rm -v wpstack_db_data:/data -v /data/backup:/backup alpine \
  tar -czf /backup/wpstack-db-$(date +%F).tar.gz -C /data .
```

（示例输出，你的环境会略有不同：`--rm` 用完即删，不留尸体；/data/backup 是卷 3 第 4 章的备份老家，现在多收一份容器的行李。alpine 镜像只有几 MB，book 的盘养得起。）

<!-- TODO-VERIFY: docker run --rm 挂卷打包 wpstack_db_data 到 /data/backup -->

停一停，把这条命令拆开看懂再继续：`-v 卷:容器内路径` 是第 5 章的手工挂卷，`tar -C /data .` 把卷的内容整个打包。**卷里没有什么神秘格式**——它就是一个普通目录，任何能挂它的容器都能读它（wordpress 的卷里躺着的正是 wp-admin、wp-content 那套站点文件）。这句话将来救急时价值千金：栈废了、镜像没了，卷还在，数据就还在。

### 6.7.2 down -v：连行李一起烧——慎之又慎

```bash
docker compose down -v
```

```text
[+] Running 5/5
 ✔ Container wpstack-wordpress-1  Removed
 ✔ Container wpstack-db-1         Removed
 ✔ Volume wpstack_wp_data         Removed
 ✔ Volume wpstack_db_data         Removed
 ✔ Network wpstack_default        Removed
```

（示例输出，你的环境会略有不同：比 6.7.1 多了两行 Volume Removed。）

<!-- TODO-VERIFY: docker compose down -v（输出含 Volume Removed 行） -->

> **警告**：`down -v` 连卷一起删——**数据清空，不可恢复**。它是「推倒重来的体验键」，只该用在实验栈上；生产栈删卷前先备份（卷 3 第 4 章），并留一句变更记录「何日删了哪个卷」。敲下 `-v` 前默念三秒：卷里的文章、账号、订单，此刻起灰飞烟灭。

一条自保的小纪律：**实验栈与「像样的栈」分目录安置**（如 `/data/lab/` 与 `/data/wpstack/`），只在 lab 目录里敲 `-v`——事故现场最常见的自白就是「我以为连的是实验那套」。

### 6.7.3 改镜像版本：up -d 智能重建，只动该动的乐手

场景：WordPress 出了新版本，谱子里把 `wordpress:6.9-apache` 改成新标签。标准动作三步——先 pull 验货，再 up -d 应用，最后看输出：

```bash
docker compose pull wordpress
docker compose up -d
```

```text
[+] Running 2/2
 ✔ Container wpstack-wordpress-1  Recreated
 ✔ Container wpstack-wordpress-1  Started
```

（示例输出，你的环境会略有不同：**db 一行都没有**——它没被惊动。）

<!-- TODO-VERIFY: 改镜像标签后 docker compose up -d（仅 wordpress Recreated/Started） -->

读法：Compose 对比「现役容器」与「谱子要求」，**只重建不一致的服务**。**重建（recreate）**——按新谱造新箱、拆旧箱；卷原封挂着，数据无缝衔接到新容器。对照卷 3 手工升级（下载新包、解压、换属主、改配置、reload），这里只有一个标签的改动加一条命令，且数据库全程在线。这也回答了 6.5.3 的老坑：改了 compose.yaml，`restart` 不重读配置，`up -d` 才按新谱重建——**「改谱之后，up -d」是铁律**。

升级不是 pull 完就收工——照卷 3 第 14 章的三连测验收（首页、后台、发文），全绿才在变更记录表写一行。数据库跨大版本（11.8 → 12.x）另有一分敬畏：牵扯数据文件格式迁移，先备份卷、先看官方升级说明（卷 3 第 4 章「先存档再打 BOSS」原样适用）；小版本（11.8.1 → 11.8.2）放心按三步走。

```mermaid
flowchart TD
    A["改 compose.yaml<br/>如换镜像标签"] --> B["docker compose pull<br/>先验货"]
    B --> C["docker compose up -d<br/>按新谱对账"]
    C -->|"有差异的服务"| D["Recreated + Started<br/>卷原封不动"]
    C -->|"无差异的服务"| E["原地不动<br/>一行输出都不出现"]
```

### 6.7.4 docker compose config：起栈前的干跑

谱子改多了，先验后跑——**配置校验**一句：

```bash
docker compose config --quiet
```

（示例输出，你的环境会略有不同：不加 `--quiet` 会把渲染后的完整配置打出来，**含明文口令，别截图外传**；加 `--quiet` 则「无输出即合格」。）

<!-- TODO-VERIFY: docker compose config --quiet（合格无输出） -->

改坏了会怎样？故意把一行缩进多敲两格再跑：

```text
yaml: line 14: did not find expected key
```

（示例输出，你的环境会略有不同：报错直接给行号——多半又是缩进惹祸，卷 2 第 13 章的 YAML 铁律在这里被机器自动执法。）

<!-- TODO-VERIFY: docker compose config --quiet（合格无输出；故意改坏缩进时按行号报错） -->

这就是卷 2 第 13 章 `--check` 的干跑思想：**不动机器，只验对错**；「干跑 → 确认 → 真跑」的三步礼仪从 Ansible 剧本原样平移到 compose 谱子。加分项：谱子进了 git，就让 CI 在每次提交时自动跑一遍 config 干跑——语法错误拦在仓库门口，到不了服务器。

本节收尾，把全章的「拆与留」并成一张档位表——以后对着它选档，不用每次重新推演：

| 档位 | 命令 | 容器 | 网络 | 卷 | 镜像 | 适用场景 |
| --- | --- | --- | --- | --- | --- | --- |
| 暂停 | `compose stop` / `start` | 停/启 | 留 | 留 | 留 | 临时检修，马上回来 |
| 收摊 | `compose down` | 删 | 删 | **留** | 留 | 下线重来，数据要保 |
| 清场 | `compose down -v` | 删 | 删 | **删** | 留 | 实验栈推倒重来（慎） |
| 重建 | 改谱后 `compose up -d` | 差异者删旧换新 | 留 | 留 | 按需 pull | 升级与改配置 |

一眼记住那条底线：**卷的生死只握在 `-v` 手里**——不带它，数据永远比你想象的顽强。

本卷后半程会把这套栈搬进 Kubernetes：compose 的每个 service 都能翻译成 K8s 清单（第 11 章起），今天练的读谱能力届时原样兑现。

<br />

## 6.8 本章小结

- Compose 治三痛：参数记不住、顺序靠运气、配置无文档——一份 compose.yaml 就是整套 run 命令的记账清单，也是「隐形文档」的显形版；类比贯穿：单点改套餐、乐手改总谱。
- `docker compose`（空格，v2 插件）取代 `docker-compose`（连字符，v1）；version 顶字段已废弃，写了收 WARN。
- 骨架三段：services（乐手与分谱）、volumes（行李舱）、networks（码头道路）；YAML 两空格铁律与卷 2 第 13 章同源；镜像一律锁版本。
- 实战主线：WordPress + MariaDB 两份文件一键起——卷 3 六阶段手工的容器世界答案；官方镜像把建库建号（environment）、wp-config（WORDPRESS_DB_*）都做成了约定。
- 服务名即主机名：Compose 自动建网并注册 DNS（第 5 章嵌入式 DNS 的全自动版），`WORDPRESS_DB_HOST: db` 直连。
- 六个日常命令：up -d 起、ps 看、logs -f 听、pull 备料、restart 重启（不重读谱）、down 收摊；HEALTHCHECK + `condition: service_healthy` 把「先造」升级成「等就绪」——体检灯只亮状态不治病，自愈靠 restart 策略。
- 口令治理：`${}` 插值 + `.env`（chmod 600、不进 git、.env.example 进仓库）；生命周期三条底线：down 留卷、down -v 清数据（慎）、改谱后 up -d 智能重建；改前 `config` 干跑。
- 两个顺手的好习惯：up -d 幂等（Running 0/0 即对账无差异），放心重复执行；卷可挂进一次性容器打包备份——数据在卷不在箱。

## 6.9 动手练习

1. **动手（主线全程）**：在 `/data/wpstack` 写出 6.4 的 compose.yaml，`up -d` 起栈，勾四项验收：`docker compose ps` 两服务 Up、`curl -sI http://127.0.0.1:8082/` 返回 302、浏览器走完三分钟安装向导、`docker compose logs --tail 10` 里能找到 db 的 `ready for connections`。全程计时，与卷 3 第 14 章的六阶段耗时对比。
2. **动手（第三位乐手）**：给栈加一个 phpMyAdmin 服务——镜像 `phpmyadmin:5.2`、环境变量 `PMA_HOST: db`、端口 `"8083:8080"`、`depends_on` db。再 `up -d`，观察输出**只有** phpMyAdmin 被创建——体会「加乐手只需加一段谱，不惊动其他人」。
3. **思考与演练（数据的去留）**：先 `down`（不带 -v）再 `up -d`，确认 WordPress 不回安装向导、数据俱在；然后对着卷 3 第 4 章的备份纪律想清楚答案再动手：如果执行 `down -v`，丢的是什么？哪一步本可以在删之前救回这些数据？把你设计的「删栈前标准动作」写成三行清单，存进运维笔记。
