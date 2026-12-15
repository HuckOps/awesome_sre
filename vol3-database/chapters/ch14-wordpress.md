---
title: "第 14 章 综合实战：nginx + MariaDB 部署 WordPress"
sidebarTitle: "第 14 章 WordPress 实战"
---

# 第 14 章 综合实战：nginx + MariaDB 部署 WordPress

> 卷 1 第 17 章总装了「云电脑上的静态站点 + 加固」，卷 2 第 15 章又在真实 VPS 上补齐了 HTTPS 闭环——但那条链路始终是半条：**只有前台，没有数据层**。本章补上最后一块，凑齐 LEMP 全栈（Linux + nginx + MariaDB + PHP）：用 PHP-FPM 当后厨、MariaDB 当账本仓库，把 WordPress 这个全球约四成网站都在用的内容管理系统，从下载到发文完整跑通。本章是全卷总装：SQL（第 2 章）、MariaDB（第 3 章）、备份（第 4 章）、最小权限（第 5 章）、nginx（卷 1/卷 2）——所有零件在此合龙。

> **本章目标**
> - 能安装 PHP-FPM，并用大白话说清它与 nginx 的分工：前台与后厨；
> - 能为 WordPress 建库（utf8mb4）、建专用账号（只授一个库的最小权限）；
> - 能下载 WordPress、摆正目录与属主，写好 nginx 站点配置并逐行读懂 fastcgi 段；
> - 能配置 wp-config.php、走完浏览器安装向导，并用「8 分钟三连测」验收；
> - 能按 12 项清单逐项打勾上线，按四类高频报错表排障，把新站点纳入备份与升级纪律。

## 14.1 全景图与六个阶段

**这一节解决什么问题：本卷十五章零件散落一地——先画出总装图纸，六个阶段每一步都知道自己在哪。**

先认识主角。**WordPress** 是一个 **CMS（Content Management System，内容管理系统）**——把「写文章、传图片、改菜单」做成网页上的点选界面，不会写代码的人也能维护一个网站。它由 PHP 写成：**PHP（PHP: Hypertext Preprocessor，超文本预处理器）** 是一种跑在服务器上的编程语言，浏览器看到「一篇带评论的文章页」，是 PHP 现场查数据库、拼出 HTML 吐回来的。

于是这台机器上要住四个住户，各干各的：

- **Linux**（Debian 13）：地基；
- **nginx**（卷 1/卷 2 的老朋友）：前台——接待连接、吐静态文件；
- **PHP-FPM**：后厨——执行 PHP 代码，把「动态菜」做出来；
- **MariaDB**（第 3 章装的）：账本仓库——文章、评论、用户全在库里。

这套组合行话叫 **LEMP**——Linux + nginx + MariaDB + PHP 四个首字母，只是 nginx 的 E 来自它的发音「engine-x」。整条请求链路画出来：

```mermaid
flowchart TD
    U["浏览器<br/>打开 http://主机:8082"] -->|"① HTTP 请求"| N["nginx · 前台<br/>listen 8082"]
    N -->|"② 静态文件自己端"| F["/srv/wordpress<br/>图片 · CSS · JS"]
    N -->|"③ .php 递后厨"| P["PHP-FPM · 后厨<br/>执行 PHP 代码"]
    P -->|"④ 查数据"| M["MariaDB<br/>wordpress 库"]
    B["mysql-backup.sh<br/>每天 02:30 备份"] -.->|"顺手打包"| M
```

图怎么读：实线是每个请求的必经之路（①→④），虚线是后台纪律（备份）。静态文件 nginx 自己就能端，只有 `.php` 结尾的请求才进后厨——这个分单规则就是本章 nginx 配置的全部精髓。

六个阶段一张表，每个阶段都标了回扣章节——本章几乎不引入新知识，全是「把学过的东西组装起来」：

| 阶段 | 干什么 | 踩在谁的肩膀上 |
| --- | --- | --- |
| 一 | 安装 PHP-FPM | 卷 1 第 10 章 apt、第 6 章用户 |
| 二 | 建库建号 | 第 3 章 utf8mb4、第 5 章最小权限 |
| 三 | 下载 WordPress 并摆正属主 | 卷 1 第 6 章权限 |
| 四 | nginx 站点（8082） | 卷 1 第 17 章、卷 2 第 8 章 |
| 五 | wp-config.php + 安装向导 | 第 2 章 SQL、第 3 章连接 |
| 六 | 检查清单、排障、备份升级 | 第 4、5 章、卷 2 附录 B |

<br />

## 14.2 阶段一：安装 PHP-FPM——给前台配一间后厨

**这一节解决什么问题：nginx 只认得静态文件，WordPress 全是 PHP——后厨从哪来、怎么和前台对接，先装好再讲明白。**

### 14.2.1 先讲明白：PHP-FPM 与 nginx 的关系

用一个贯穿本章的比喻：**这台机器是一家餐厅**。nginx 是前台——迎宾、点单、上菜，手快得惊人；但它不会做菜。WordPress 的 PHP 代码是菜谱，**PHP-FPM（PHP FastCGI Process Manager，PHP FastCGI 进程管理器）** 就是后厨里那一队厨师：一池子常驻的进程，专门等着接单、做菜。连接前台与后厨的窗口，行话叫 **FastCGI（Fast Common Gateway Interface，快速通用网关接口）**——说白了就是前后台之间递小票的窗口：前台把「客人点了什么」（请求参数、要执行哪个文件）写在小票上递进窗口，厨师照小票做好菜（拼好 HTML），从窗口递回，前台端给客人。

为什么不让 nginx 直接「做菜」？因为 nginx 的强项是高并发地搬静态文件，而跑 PHP 是另一门手艺（解释执行代码、连数据库、占内存）。各司其职，前台永远不被后厨拖慢——这正是卷 2 第 8 章反代思想（前台把活转包给专业后端）的又一实例。

### 14.2.2 安装与验证

Debian 一条命令把后厨建好（`php-fpm` 会随 Debian 13 自动选中 PHP 8.4 这一代；`php-mysql` 是 PHP 与 MariaDB 之间的翻译插件，没有它 PHP 不认得 MySQL 系数据库的方言）：

```bash
apt update
apt install -y php-fpm php-mysql
```

```text
Reading package lists... Done
Building dependency tree... Done
The following additional packages will be installed:
  php8.4-cli php8.4-fpm php8.4-mysql php8.4-opcache php8.4-readline
Setting up php8.4-fpm (8.4.x) ...
Created symlink /etc/systemd/system/multi-user.target.wants/php8.4-fpm.service
→ /usr/lib/systemd/system/php8.4-fpm.service.
Processing triggers for php8.4-fpm (8.4.x) ...
```

（示例输出，你的环境会略有不同：关键是包名里的 `php8.4-*`——Debian 13 (trixie) 的软件源提供 PHP 8.4 这一代，写作时为最新稳定线；版本号随发行版演进而变，认准主格式即可。）

<!-- TODO-VERIFY: apt install -y php-fpm php-mysql（Debian 13 → PHP 8.4） -->

装完照例用 systemctl 验一遍服务真的在岗（卷 1 第 13 章的老动作）：

```bash
systemctl status php8.4-fpm --no-pager -l | head -5
ls -l /run/php/
```

```text
● php8.4-fpm.service - The PHP 8.4 FastCGI Process Manager
     Loaded: loaded (/usr/lib/systemd/system/php8.4-fpm.service; enabled)
     Active: active (running) since Tue 2026-12-15 10:20:01 UTC; 2min ago
   Main PID: 8812 (php-fpm8.4)
total 4
srw-rw---- 1 root www-data 0 Dec 15 10:20 php8.4-fpm.sock
```

（示例输出，你的环境会略有不同：`Active: active (running)` 即在岗；`enabled` 说明开机自启已配好。重点看最后一行——）

<!-- TODO-VERIFY: systemctl status php8.4-fpm && ls -l /run/php/ -->

输出怎么读：`/run/php/php8.4-fpm.sock` 就是前后台之间的那扇「传菜窗口」。它不是网络端口，而是一个 **Unix 套接字（socket，同机进程之间的本地通话门）**——同一台机器内部传小票，走本地的门比绕网络栈更快更省。再细看权限 `srw-rw----` 与属主 `root www-data`：属主组是 www-data，组内可读写——这扇门只对 www-data 一家人敞开。

www-data 这个名字你应该眼熟：**卷 1 第 6 章讲过，每个服务装完都会带一个自己的「影子账号」**，nginx 就以 www-data 身份运行。Debian 把 PHP-FPM 也安排成 www-data 跑——前台和后厨是同一个账号，意味着后厨做好的菜（等会儿 WordPress 传的图片、生成的缓存文件）前台天然读得到，不会出现「菜做好了端不出去」的权限惨案。

| 对照项 | 实验室（book 云电脑） | 生产（VPS/公司环境） |
| --- | --- | --- |
| PHP 版本 | 用 Debian 源给的 8.4，随发行版走 | 常需多版本并存（老应用要 7.4、新应用要 8.x），借 Sury 源或容器各管各的 |
| 连接方式 | 前后厨同机，走 sock 文件 | 前后厨常分机，走 TCP `IP:9000` + 内网防火墙收紧 |
| 运行身份 | 默认 www-data | 可以自定义专属账号（如 wp-run），进一步隔离（卷 1 第 6 章的最小权限思想） |

这张表是本章第一个「生产 vs 实验室」对照——实验室先把流程走顺，生产的差异逐项记进运维笔记，届时只是换参数不是换思路。

> **SRE 贴士**：WordPress 大量依赖 PHP 扩展，官方最低要求之外建议一次装齐常客：`apt install -y php-gd php-curl php-mbstring php-xml php-zip`——分别管图片缩放、对外请求、多字节字符串（中文截断）、XML、压缩包。装完 `systemctl restart php8.4-fpm` 生效。缺扩展的症状很隐蔽：不报错，但某功能悄悄不工作——媒体库传图转不了缩略图，多半就是缺 php-gd。

<br />

## 14.3 阶段二：建库建号——给 WordPress 一个家、一把专用钥匙

**这一节解决什么问题：安装向导会要你填数据库名、账号、口令——现在就把家和钥匙备好，别等向导页卡住才回头手忙脚乱。**

用 root 进 MariaDB 客户端（Debian 上 root 走 unix_socket 认证免密，第 3 章装完时说过）：

```bash
mariadb
```

三条 SQL 一次写清（提示符变为 `MariaDB [(none)]>`）：

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Wp_2026!Demo';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX ON wordpress.* TO 'wpuser'@'localhost';
```

```text
Query OK, 1 row affected (0.001 sec)
Query OK, 0 rows affected (0.002 sec)
Query OK, 0 rows affected (0.002 sec)
```

（示例输出，你的环境会略有不同：三行 Query OK 依次对应建库、建号、授权。）

<!-- TODO-VERIFY: CREATE DATABASE wordpress ...; CREATE USER 'wpuser'@'localhost' ...; GRANT ... ON wordpress.* -->

三条各是干什么的，都是老面孔：

- `CREATE DATABASE ... utf8mb4`：建库并钉死默认字符集。为什么必须是 **utf8mb4（最多 4 字节的完整 UTF-8 实现）**——3.8 节整节都在讲：MySQL 生态里叫 utf8 的是三字节残血版，emoji 和部分生僻字存不进去。WordPress 是博客系统，**昵称、文章、评论里出现 emoji 是迟早的事**，用 utf8mb4 是「默认正确答案」，这里照办即可。
- `CREATE USER 'wpuser'@'localhost'`：开专用账号。完整账号是「用户名 + 来源」二元组（第 5 章 5.3 节），`@'localhost'` 表示这把钥匙只能从本机用——WordPress 的 PHP 和 MariaDB 在同一台机器上，本机来源刚刚好，外面根本用不上。
- `GRANT 八件 ON wordpress.*`：发钥匙，且**只对 wordpress 这一个库**有效。第 5 章给应用账号授的是读写四件套（SELECT/INSERT/UPDATE/DELETE），这里多授了 CREATE/DROP/ALTER/INDEX 四件「动结构」的权限——原因很现实：**WordPress 安装时要自己建表，升级和装插件时要自己改表**，官方流程就是「业务账号自己动结构」。第 5 章那种「业务与 DDL 分家」的做法在这里让位于官方约定，但**最小权限的灵魂没丢——范围锁死在单库**：wpuser 不需要看别的库，book_shop 也好、mysql 系统库也好，它一概摸不着。万一 WordPress 或某个插件被攻破，损失半径被钉死在这一个库里。

> **警告**：上面口令 `Wp_2026!Demo` 是演示占位——**换成你自己的强口令**，并且记住它：一分钟后要原样写进 wp-config.php，向导里也要靠它连库。全书的示例口令一律不许照抄到任何真实环境；口令的规矩（长度、复杂度、不复用）见第 5 章。

两个顺手的小验证：一是确认钥匙真的只能开这扇门；二是确认库是空的（WordPress 还没装）：

```bash
mariadb -u wpuser -p wordpress -e "SHOW TABLES;"
mariadb -u wpuser -p -e "SELECT COUNT(*) FROM mysql.user;"
```

```text
Enter password:
Empty set (0.000 sec)
ERROR 1142 (42000) at line 1: SELECT command denied to user 'wpuser'@'localhost' for table 'user' in database 'mysql'
```

（示例输出，你的环境会略有不同：第一条 Empty set 说明库还是空房间；第二条的权限拒绝报错**正是我们要的效果**——第 5 章说过，这类报错别慌，它在替你值班。）

<!-- TODO-VERIFY: mariadb -u wpuser -p wordpress -e "SHOW TABLES;" 与越权访问被拒 -->

最后破一个流传很广的迷思：老教程授权完总要补一句 `FLUSH PRIVILEGES`——**用 GRANT/REVOKE 语句授权时不需要**，权限立即生效；只有直接改授权表（比如手改 mysql.user）才需要刷新。多敲不算错，但知道为什么才是学会了。

钥匙发出去了，回头核对一下「这把钥匙能开哪些门」——第 5 章 5.3.4 节的老手艺 `SHOW GRANTS FOR`：

```sql
SHOW GRANTS FOR 'wpuser'@'localhost';
```

```text
GRANT USAGE ON *.* TO `wpuser`@`localhost` DEFINER=...
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, ALTER, INDEX
  ON `wordpress`.* TO `wpuser`@`localhost`
```

（示例输出，你的环境会略有不同：第一行 USAGE 是「只有登录权」的默认打底，第 5 章解释过别被它的 `*.*` 吓到；第二行才是真权限，且范围钉死在 wordpress 库。）

<!-- TODO-VERIFY: SHOW GRANTS FOR 'wpuser'@'localhost'; -->

输出怎么读：两行合起来的意思就是「wpuser 能登录，然后在 wordpress 这一个库里几乎能干活，出了这个库什么都干不了」。把这张清单截图存进运维笔记——它就是交付物二「加固后的 MariaDB」里 WordPress 那一页。

<br />

## 14.4 阶段三：下载 WordPress——把整套家具搬进房间

**这一节解决什么问题：官方源怎么下、解压到哪、属主给谁——三步把站点文件在机器上摆正。**

回到 shell（`quit` 或 `exit` 退出 MariaDB 客户端）。从官方中文站下载最新打包（`latest-zh_CN.tar.gz` 里的 latest 意为「写作时指向最新正式版」，版本号一直在更新，本书不写死它——你下载到的就是当下的最新版）：

```bash
cd /data
curl -LO https://wordpress.org/latest-zh_CN.tar.gz
ls -lh latest-zh_CN.tar.gz
```

```text
-rw-r--r-- 1 root root 26M Dec 15 10:26 latest-zh_CN.tar.gz
```

（示例输出，你的环境会略有不同：文件大小在 25 MB 上下浮动，随版本增减。`curl -LO` 的 `-O` 按远端文件名落盘、`-L` 跟随跳转——卷 1 第 10 章的 curl 老参数。）

<!-- TODO-VERIFY: curl -LO https://wordpress.org/latest-zh_CN.tar.gz && ls -lh -->

解压（卷 1 第 16 章的 tar 老朋友）并看一眼结构：

```bash
tar -xzf latest-zh_CN.tar.gz
ls /data/wordpress/
```

```text
index.php          wp-admin/          wp-includes/
license.txt        wp-blog-header.php wp-links-opml.php
readme.html        wp-comments-post.php  wp-login.php
wp-activate.php    wp-config-sample.php  wp-mail.php
wp-cron.php        wp-load.php           wp-settings.php
wp-signup.php      wp-trackback.php      xmlrpc.php
```

（示例输出，你的环境会略有不同：三件套 `wp-admin/`（后台）、`wp-content/`（你的内容与主题插件）、`wp-includes/`（内核库）是 WordPress 的骨架；`wp-config-sample.php` 是下一阶段的身份证模板。）

<!-- TODO-VERIFY: tar -xzf latest-zh_CN.tar.gz && ls /data/wordpress/ -->

三个目录分工记一句话就够，将来排障按「谁的地盘」找：

- `wp-admin/`——后台的门（登录页、仪表盘全在这），改它等于动官方内核，永远别改；
- `wp-includes/`——内核函数库，同样别改；
- `wp-content/`——**唯一属于你的地盘**：主题、插件、上传的媒体全在这，将来备份文件侧数据（14.9 节）备的就是它。

动手解压前顺手扫一眼磁盘（第 0 章的老规矩，也是卷 1 第 11 章的水位意识）——book 根分区日常偏高，下载、解压这种「先膨胀后搬家」的动作，一律往 20G 的 `/data` 放，稳住根分区水位。

挪到正式住址（沿用前两卷 `/srv` 放站点的约定）并**把属主交给 www-data**：

```bash
mv /data/wordpress /srv/wordpress
chown -R www-data:www-data /srv/wordpress
ls -ld /srv/wordpress /srv/wordpress/wp-content
```

```text
drwxr-xr-x 5 www-data www-data 4096 Dec 15 10:27 /srv/wordpress
drwxr-xr-x 4 www-data www-data 4096 Dec 15 10:27 /srv/wordpress/wp-content
```

（示例输出，你的环境会略有不同：递归属主 www-data:www-data 即告成功。）

<!-- TODO-VERIFY: chown -R www-data:www-data /srv/wordpress && ls -ld -->

为什么属主必须是 www-data？因为即将以后厨（php-fpm，www-data 身份）和前台（nginx，www-data 身份）共同伺候这批文件：WordPress 装主题、传图片，都要**往 wp-content/ 里写**——运行的人是谁，目录就得归谁，否则一传图就是 Permission denied（卷 1 第 6 章的属主规则，在第 14.6 节还会用一次）。注意：这是「让服务写它该写的地方」，不等于全目录放任 777——权限数字一个都别放大。

<br />

## 14.5 阶段四：nginx 站点——把小票递进后厨窗口

**这一节解决什么问题：静态站配置只要 root + index；动态站要多一段「识别 .php 并递给后厨」——逐行读懂它，以后任何 PHP 站点都是同款套路。**

先定端口。本机 8081 已被卷 1 第 17 章的演示站占用，WordPress 用 **8082**。为什么不用 80？平台规则：端口发布只接受 1024-65535（卷 1 第 17 章实测过的规则；0-1023 是系统服务的特权保留区，卷 1 第 12 章讲过来历），且 80/8081 都名花有主——16 个公网端口名额（卷 1 第 1 章的配额表）里挑个空位就好。

### 14.5.1 配置逐行读

先看请求进来后的分流逻辑，一张图把「静态自己端、动态递后厨」画清楚：

```mermaid
flowchart TD
    R["请求进入 8082"] --> L1{"location /<br/>try_files 三连"}
    L1 -->|"文件存在"| S["nginx 直接回<br/>图片 · CSS · JS"]
    L1 -->|"找不到"| L2["转递 index.php"]
    L2 --> L3{"请求以 .php 结尾？"}
    L3 -->|"小票翻译"| P["fastcgi_pass<br/>递进 php8.4-fpm.sock"]
```

图怎么读：绝大多数请求是静态的（图片、样式表），nginx 一手就端了；只有「找不到现成文件」和「点名叫 PHP」的请求才进后厨——这正是前台效率的来源，也是下一章压测会量化的差异。

配置全文（available 是仓库、enabled 是上架区的两目录约定，卷 1 第 17 章讲过）：

```bash
cat > /etc/nginx/sites-available/wordpress << 'EOF'
server {
    listen 8082;
    server_name _;

    root /srv/wordpress;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    access_log /var/log/nginx/wordpress.access.log;
    error_log  /var/log/nginx/wordpress.error.log;

    server_tokens off;
}
EOF
```

逐行读（前五行的道理和卷 1 第 17 章的静态站点一模一样，新知识全在后两段）：

| 指令 | 作用 | 一句话理解 |
| --- | --- | --- |
| `listen 8082;` | 门牌号 | 本站点的接入端口 |
| `server_name _;` | 兜底匹配任何主机名 | 本机彩排够用 |
| `root /srv/wordpress;` | 文件根 | 静态菜从哪个柜子里端 |
| `index index.php index.html;` | 默认首页 | **index.php 排前**——进首页优先把它当首页，而它正是递后厨的入口 |
| `try_files $uri $uri/ /index.php?$args;` | 找文件三连 | 先按原样找、再当目录找、都没有就转递 index.php 统一处理——WordPress「固定链接」（`/2026/12/hello/` 这样的好看地址）全靠这行兜底，没有它一律 404 |
| `location ~ \.php$ { ... }` | 正则匹配 .php 结尾 | 真正要「做菜」的单子才进这段 |
| `include snippets/fastcgi-php.conf;` | 小票模板 | Debian 准备好的片段，把「执行哪个文件、带什么参数」翻译成 FastCGI 标准写法（卷 1 第 10 章 include 思想） |
| `fastcgi_pass unix:/run/php/php8.4-fpm.sock;` | 递小票 | 路径就是 14.2 节 ls 看到的那个 sock，一字不差；同机走 Unix 套接字最快，将来分机换 `IP:9000`（卷 2 第 8 章 upstream 的近亲） |
| `access_log / error_log` | 独立日志 | 按站点分文件，grep 报错不被别人家日志淹没（卷 2 第 15 章的生产体例） |
| `server_tokens off;` | 不报版本号 | 老规矩 |

### 14.5.2 启用与本机验证

启用站点。**注意一个差异**：卷 2 第 15 章在 VPS 上做了 `rm sites-enabled/default`，本机**千万别照搬**——book 的 80/8081 演示站还挂在原有配置上，删了等于砸自家招牌。只加不删：

```bash
ln -s /etc/nginx/sites-available/wordpress /etc/nginx/sites-enabled/wordpress
nginx -t && systemctl reload nginx
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

（真机输出（book 实测）：与卷 1 第 17 章、卷 2 第 15 章实测一致——nginx 1.26.3 的 `nginx -t` 两行 ok/successful。）

「改配置 → nginx -t → reload」这套动作，卷 2 第 8 章起就是铁律三步礼仪：先验语法再动服务，reload 不中断已有连接。这一节你在反代、静态站之后第三次用它——该长成肌肉记忆了。

验证前台活了。刚解压的 WordPress 还没装，访问首页会 302 跳到安装向导——这正是预期行为：

```bash
curl -sI http://127.0.0.1:8082/ | head -4
```

```text
HTTP/1.1 302 Found
Server: nginx
Location: http://127.0.0.1:8082/wp-admin/setup-config.php
Content-Type: text/html; charset=UTF-8
```

（示例输出，你的环境会略有不同：302 的 Location 指向 setup-config.php 即说明 nginx→PHP→WordPress 整条链路已通——连安装向导都是 PHP 现场做的菜。）

<!-- TODO-VERIFY: curl -sI http://127.0.0.1:8082/（首次访问 302 跳安装向导） -->

> **SRE 贴士**：把 8082 记进你的「端口登记表」（运维笔记里一张两列表：端口 ↔ 用途）。book 只有 16 个公网端口名额，8081 演示站、8082 WordPress……每次占用都登记，半年后你会感谢这张表——排障第一问「这台机器都跑着什么」靠它秒答，卷 2 第 15 章重建手册的端口清单也靠它。

<br />

## 14.6 阶段五：wp-config.php 与安装向导——给站点发身份证

**这一节解决什么问题：程序在、库在、前台后厨都通了——还差让 WordPress 认识自己的数据库，并走完浏览器里的三分钟开户流程。**

### 14.6.1 配置 wp-config.php

模板文件复制一份，开始编辑（wp-config-sample.php 永远留着当底稿）：

```bash
cd /srv/wordpress
cp wp-config-sample.php wp-config.php
nano wp-config.php
```

要改的核心就是三行——数据库名、账号、口令（模板里默认值是占位词，逐个替换成 14.3 节建的）：

```text
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'Wp_2026!Demo' );   // 与 14.3 节建号时的口令完全一致
```

`DB_HOST` 保持模板默认的 `localhost` 即可——同机连接，本机来源正好匹配 `'wpuser'@'localhost'` 的钥匙。模板里还有一行 `table_prefix`（表前缀，默认 `wp_`）：它让同一套 WordPress 程序能在同一个库里养出多套表（wp_、wp2_、wp3_……），一台机器跑几个站时有用；单站照默认，改都不用改。改错任何一个 define，下一节浏览器就会用一屏大红字提醒你「Error establishing a database connection」，14.8 节有对症药方。改前顺手 cp 一份 .bak（全卷的老纪律），出问题秒回。

文件往下翻还有一段八个 `define( 'AUTH_KEY' ... )` 开头的「钥匙串」（行话叫 **salts（盐，掺进加密材料里的随机数）**）：它们负责给登录 Cookie 等敏感材料加盐，八行必须全是真随机值。不用自己想：官方生成器一键产出，浏览器打开 `https://api.wordpress.org/secret-key/1.1/salt/`，把整段复制、覆盖模板里那八行默认值即可。

> **SRE 贴士**：wp-config.php 从此是「站点的身份证」，管理纪律两条：① 改它永远用 root，改完核对权限还是 640——一些编辑器保存时会重置权限为 644，改完顺手 `ls -l` 核一眼；② 它的变更也记进 14.11 的变更记录表——「改了 DB_PASSWORD」这种小变更没留痕，三个月后站点连不上库，你会想不起查它。

改完收紧权限——这个文件里有数据库口令，是全站最敏感的文件之一：

```bash
chown root:www-data wp-config.php
chmod 640 wp-config.php
ls -l wp-config.php
```

```text
-rw-r----- 1 root www-data 7123 Dec 15 10:31 wp-config.php
```

（示例输出，你的环境会略有不同：属主 root、组 www-data、权限 640。）

<!-- TODO-VERIFY: chown root:www-data wp-config.php && chmod 640 wp-config.php -->

读法：root（管理员）可读写、www-data 组（后厨要读它连库）只读、其余人**什么都不许**。默认的 644 是「其他用户可读」，等于把数据库口令摊在全机器面前；640 是权限最小化（卷 1 第 6 章）在这份文件上的落地。

> **警告**：wp-config.php 一律 640 起步，绝不 644、更不 666；**安装向导里的管理员用户名别用 `admin`**——全世界的爆破脚本都第一个试 admin（卷 1 第 16 章 fail2ban 防的就是这类自动化攻击），用户名独特 + 口令强壮，等于给大门加了一道免费的锁。邮箱填真实邮箱，找回密码靠它。

### 14.6.2 浏览器安装向导：三分钟开户

浏览器打开 `http://127.0.0.1:8082/`（本机彩排）或 14.10 节的发布链接，流程全程点选：

1. **语言选择**：zh_CN，继续；
2. **数据库信息**：填库名 wordpress、用户名 wpuser、口令、主机 localhost、表前缀 wp_ 保持默认——这正是 14.3 节备好的那套；提交后 WordPress 试连一次库，连通就进入下一步（连不通按 14.8 节「数据库连接错误」四查）；
3. **「现在就安装！」**：填站点标题、**管理员用户名（别用 admin）**、强口令、邮箱；
4. **安装完成页** → 用刚才的账号登录，进入后台仪表盘（`/wp-admin/`）——仪表盘左上角那句「您好」出现，网站就活了。

安装过程其实是 WordPress 自己在库里建了 12 张表（wp_posts、wp_options、wp_users……）。回到命令行验收这个「家」真的搬满了：

```bash
mariadb -u wpuser -p wordpress -e "SHOW TABLES;"
```

```text
+-----------------------+
| Tables_in_wordpress   |
+-----------------------+
| wp_commentmeta        |
| wp_comments           |
| wp_links              |
| wp_options            |
| wp_postmeta           |
| wp_posts              |
| wp_term_relationships |
| wp_term_taxonomy      |
| wp_termmeta           |
| wp_terms              |
| wp_usermeta           |
| wp_users              |
+-----------------------+
12 rows in set (0.000 sec)
```

（示例输出，你的环境会略有不同：12 张表是全新安装的标准家当——第 1 章的库表模型、第 2 章的 SQL，此刻全有了真实住户。）

<!-- TODO-VERIFY: mariadb -u wpuser -p wordpress -e "SHOW TABLES;"（安装后 12 张 wp_ 表） -->

### 14.6.3 验收：8 分钟三连测

向导走完不算数，三个真实动作全过才算上线：

- **① 登录后台**：浏览器进 `/wp-login.php`，账号口令登进仪表盘；
- **② 发布第一篇文章**：后台「文章 → 写文章」，标题随意——顺手在标题里放一个 emoji（比如 🎉），写两句话发布，然后打开站点首页点进这篇文章。emoji 完整显示，就是 3.8 节 utf8mb4 的现场验收——三字节残血版在这里会变成问号或乱码。命令行复核也行：

```bash
mariadb -u wpuser -p wordpress -e "SELECT ID, post_title, post_status FROM wp_posts WHERE post_type='post' AND post_status='publish';"
```

```text
+----+-------------------+-------------+
| ID | post_title        | post_status |
+----+-------------------+-------------+
|  4 | Hello world! 🎉   | publish     |
+----+-------------------+-------------+
```

（示例输出，你的环境会略有不同：ID 与标题随你写的内容而定。）

<!-- TODO-VERIFY: SELECT ... FROM wp_posts WHERE post_status='publish' -->

- **③ 上传一张图片**：后台「媒体 → 添加新文件」，传一张本地图，确认缩略图能生成（这就是 14.2 节装 php-gd 的意义）。文件会按「年/月」归档，命令行看得见：

```bash
ls -R /srv/wordpress/wp-content/uploads/ | head -8
```

```text
/srv/wordpress/wp-content/uploads:
2026

/srv/wordpress/wp-content/uploads/2026:
12

/srv/wordpress/wp-content/uploads/2026/12:
screenshot.png
```

（示例输出，你的环境会略有不同：看到你传的文件名即通过——这批文件属主是 www-data，正好呼应 14.4 节把目录交给它的原因。）

<!-- TODO-VERIFY: ls -R /srv/wordpress/wp-content/uploads/ -->

三连全绿，LEMP 全栈正式点亮。计时的话，从打开向导到三连完成通常 8 分钟以内——这就是「零件都在，总装很快」的直观感受。

<br />

## 14.7 上线检查清单：12 项逐项打勾

**这一节解决什么问题：装完不等于装对——每项验收配一条命令，跑一条勾一条，勾满 12 项才敢说「上线」。**

沿用卷 2 第 15 章的清单体例，全部可在本机执行：

- [ ] **1. PHP-FPM 在岗且自启**：`systemctl is-active php8.4-fpm && systemctl is-enabled php8.4-fpm` → active + enabled（14.2 节）
- [ ] **2. MariaDB 在岗**：`systemctl is-active mariadb` → active（第 3 章）
- [ ] **3. nginx 配置健康**：`nginx -t` → 两行 ok/successful（14.5 节）
- [ ] **4. 首页 200**：`curl -sI http://127.0.0.1:8082/ | head -1` → `HTTP/1.1 200 OK`（装完后就不再是 302）
- [ ] **5. 后台可登录**：浏览器登进 `/wp-admin/`，仪表盘出现（14.6 节）
- [ ] **6. 发文入库**：14.6.3 的 SELECT 能查到 publish 状态的文章
- [ ] **7. 传图落盘**：`ls /srv/wordpress/wp-content/uploads/$(date +%Y)/$(date +%m)/` 能看到文件
- [ ] **8. 备份联动**：手动跑一遍备份脚本，dump 里能 grep 到 wp_ 表（14.9 节展开）
- [ ] **9. 时间同步**：`timedatectl` 两行 yes/active——定时备份、日志排序、Cookie 有效期全靠它（卷 2 第 10 章）
- [ ] **10. 磁盘水位**：`df -h / /data` 确认余量——book 根分区日常偏高（卷 1 第 11 章水位线：80% 盯、90% 处理）
- [ ] **11. 防火墙与发布**：本机彩排只需 127.0.0.1；对外发布时 `ufw allow 8082/tcp` 并平台发布（14.10 节）
- [ ] **12. 变更记录写档**：14.11 节那张表已填——每一步都是变更，留痕才算收工

<br />

## 14.8 故障排查表：四类高频报错

**这一节解决什么问题：WordPress 站点最常出的四种「不对劲」，每种都按卷 2 附录 B 的体例——症状、最可能原因、定位命令、解法与出处——先分流再开药。**

四个症状先分流，别一上来就翻日志：

```mermaid
flowchart TD
    A["站点不对劲"] -->|"整页 502"| B["后厨没接单<br/>php-fpm 或 sock 路径"]
    A -->|"整站 404"| C["root 路径或<br/>try_files 缺失"]
    A -->|"纯白一张图"| D["PHP 致命错误<br/>被 display_errors 吞了"]
    A -->|"Error establishing<br/>a database connection"| E["库·号·令·机 四查"]
```

| 症状 | 最可能原因 | 定位命令 | 解法与出处 |
| --- | --- | --- | --- |
| 整页 502 | ① php-fpm 没起；② fastcgi_pass 的 sock 路径错（版本号对不上） | `systemctl is-active php8.4-fpm`；`ls /run/php/`；`tail -20 /var/log/nginx/wordpress.error.log` | ① 起服务看 `journalctl -u php8.4-fpm -n 20`；② 把配置里 sock 路径改成 ls 实际看到的（14.5 节） |
| 整站 404 | ① root 路径打错；② 固定链接 404 = try_files 少了兜底段 | `ls /srv/wordpress/index.php`；对照配置 root 值 | 修正 root；补 `try_files $uri $uri/ /index.php?$args;`（14.5 节） |
| 纯白页面 | PHP 致命错误（缺扩展、插件冲突、内存不够），被 display_errors=Off 吞掉 | 临时开调试看真实报错（下文两招） | 按报错补扩展/禁用插件；**排完立刻关调试** |
| 数据库连接错误 | 口令/库名/账号/主机四者之一对不上 | `mariadb -u wpuser -p wordpress` 手动登录复现 | 按报错对症：改 wp-config.php 三个 define 或授权（14.3、14.6 节） |

「数据库连接错误」的四查表单独放大（向导页大红字报的就是它，四个嫌疑人按概率排）：

| 查什么 | 怎么查 | 常见病根 |
| --- | --- | --- |
| ① 口令 | `mariadb -u wpuser -p` 手输 wp-config.php 里的口令 | 口令改了库、忘了同步 wp-config；引号里多了空格 |
| ② 库名 | `mariadb -u root -e "SHOW DATABASES;"` 里有没有 wordpress | 建库时打错名；大小写敏感环境里写错大小写 |
| ③ 账号 | `SHOW GRANTS FOR 'wpuser'@'localhost';`（14.3 节） | 账号没建、GRANT 范围写错库 |
| ④ 主机 | wp-config 的 `DB_HOST` 是否 `localhost` | 写成了别的 IP；账号来源是 @'localhost' 却用了套接字以外的连接方式 |

白屏的两招展开说（它最阴险——页面什么都不显示，日志里才有真相）：**第一招 WordPress 专用**——在 wp-config.php 里临时加 `define( 'WP_DEBUG', true );` 与 `define( 'WP_DEBUG_LOG', true );`，报错会写进 `wp-content/debug.log`；**第二招 PHP 通用**——临时把 php.ini 的 `display_errors = On`（Debian 上在 `/etc/php/8.4/fpm/php.ini`），改完 `systemctl restart php8.4-fpm`。两招都排完就把开关还原——白屏是给访客看的状态，报错是给你看的线索，**两者的通道必须分开**。

> **SRE 贴士**：排障永远先问「最近改了什么」——装了哪个插件、改了哪行配置、升没升级（卷 2 附录 B 开篇的祖传第一问）。WordPress 的插件生态是事故重灾区：新装插件后白屏，先停插件再看页面，往往一步到位。把你踩过的坑记进自己的「事故 30 坑」笔记，半年后它就是你的私人附录 B。

<br />

## 14.9 备份与升级：把新站点纳入既有纪律

**这一节解决什么问题：站点活了，数据开始持续产生——第 4 章的备份体系怎么把它接住？WordPress 的升级怎么不翻车？**

### 14.9.1 备份联动：好消息，几乎零改动

第 4 章交付的备份脚本（`/usr/local/bin/mysql-backup.sh`，每天 02:30、gzip 压缩、保留 14 天、rsync 异机）用的是 `--all-databases` 全量兜底——**wordpress 库从建库那一刻起就自动在备份清单里，一行都不用改**。如果当时你按 4.6 节的备注把全量换成了单库清单，现在把那一行的库名补上 wordpress 即可（`book_shop wordpress` 空格分隔），一行改动。

验证联动真的生效——手动跑一遍备份，再确认 dump 里找得到 WordPress 的家当：

```bash
/usr/local/bin/mysql-backup.sh
zcat /data/backup/mysql/all-*.sql.gz | grep -c 'CREATE TABLE `wp_'
```

```text
[backup] OK: /data/backup/mysql/all-2026-12-15.sql.gz
12
```

（示例输出，你的环境会略有不同：grep 计到 12——12 张表全在备份里，联动确认。）

<!-- TODO-VERIFY: mysql-backup.sh && zcat .../all-*.sql.gz | grep -c 'CREATE TABLE `wp_' -->

按第 4 章的铁律，「备份了」不算数，「恢复得出来」才算数：抽一个最近的备份，在 restore_test 之类的实验库里演练恢复（gunzip + mariadb 导入，4.4 节手艺），抽查 wp_posts 行数与现库一致。第 13 章的删库演练同理适用——wordpress 库也是「可以正经删一次再救回来」的练习对象。

还有一块**数据库备份管不到的地方**：`wp-content/uploads/` 里的图片。mysqldump 备份的是库，图片是文件——账本备份了，货架上的货没备份，恢复后文章里的图全是裂图。补一个小脚本行（照第 4 章 rsync 异机的路数）：

```bash
tar -czf /data/backup/wp-uploads-$(date +%F).tar.gz /srv/wordpress/wp-content
```

把它追加进 mysql-backup.sh（或单独一条 cron，错开 02:30 的高峰），「库 + 文件」两份都齐，WordPress 才算备全。这条也回扣卷 1 第 16 章的备份手艺：备份对象变了，思路没变。

### 14.9.2 升级思路：先存档，再打 BOSS

WordPress 后台会常驻「可更新」红点（内核、主题、插件）。升级顺序老话一句：**打 BOSS 前先存档**——这是第 4 章的存档类比，也是全卷第一纪律「先备份再动手」的又一次兑现。标准动作画出来：

```mermaid
flowchart TD
    A["备份：手动跑一遍<br/>mysql-backup.sh"] --> B["记录当前版本<br/>（后台首页可见）"]
    B --> C["点升级：内核 → 主题 → 插件<br/>一次一类"]
    C --> D{"三连测：首页 / 后台 / 发文"}
    D -->|"全绿"| E["升级完成<br/>变更记录写一行"]
    D -->|"出问题"| F["回滚：恢复备份<br/>+ 摘除刚装的插件"]
```

三句话强调：**一次只升一类**（内核、主题、插件分开点，出问题知道是谁）；**升级窗口选低谷**（凌晨或早晨，别挑读者高峰）；**回滚靠备份**（第 4 章的恢复手艺 + 摘除问题插件，双保险）。后台一键更新之外还有命令行工具 wp-cli（WordPress 官方 CLI，`wp core update` 一条顶一串），本卷不展开，知道有它即可。

<br />

## 14.10 HTTPS 与发布：彩排轨与落地轨

**这一节解决什么问题：book 平台发不了 80/443，本章的 HTTPS 怎么办？——彩排轨把流程走全，落地轨照搬卷 2 第 6 章。**

**彩排轨（云电脑 book）**：平台发布走「高位端口 + 平台自动 HTTPS」——`ufw allow 8082/tcp` 放行，再执行 `instabox port publish book 8082`，平台会把 8082 映射成一个形如 `https://8082-xxxx.instabox.tech` 的公网 HTTPS 链接（卷 1 第 17 章给 8081 做过同款）。这个链接里的 HTTPS 由平台负责，足够你演示「手机也能访问自己的 WordPress」。

**落地轨（VPS 生产）**：到了自己的服务器上，80/443 天生可用，卷 2 第 6 章的 certbot 流程原样照搬——`server_name` 换成真实域名，DNS A 记录指向 VPS（卷 2 第 15 章），然后 `apt install certbot python3-certbot-nginx` + `certbot --nginx -d book.example.com --agree-tos -m you@example.com`，redirect 问题选 2 强制 301，最后 `certbot renew --dry-run` 验续期。ufw 放行 80/443。本章的站点配置一行都不用重写——certbot 会自己把 443 那个 server 块加进去。这套「生产 vs 实验室」的双轨，前两卷走过两遍，这是第三遍了：流程先彩排，落地换场景。

| 环节 | 彩排轨（book） | 落地轨（VPS 生产） |
| --- | --- | --- |
| 端口 | 8082 + 平台发布（平台侧 HTTPS） | 80/443 直发（443 由 certbot 配好） |
| 证书 | 平台自动签发的平台域名 | Let's Encrypt 自己的域名，90 天自动续 |
| 防火墙 | `ufw allow 8082/tcp` | `ufw allow 80,443/tcp` |
| 访问入口 | `https://8082-xxxx.instabox.tech` | `https://book.example.com` |

<br />

## 14.11 变更记录与成本小账

**这一节解决什么问题：本章每一步都是变更——留痕（日期/变更/影响/回滚），出事才知道动过什么、怎么退回去（卷 1 第 17 章体例）。**

```text
日期         | 变更                                       | 影响                       | 回滚
2026-12-15  | apt 安装 php-fpm php-mysql                  | 新增 php8.4-fpm 服务自启    | apt remove php-fpm（含 purge）
2026-12-15  | 建库 wordpress + 建号 wpuser（单库八件权限） | MariaDB 新增库与账号        | DROP DATABASE wordpress; DROP USER ...
2026-12-15  | WordPress 解压至 /srv/wordpress，属主 www-data | 新增站点文件约 26M         | rm -rf /srv/wordpress
2026-12-15  | nginx 新增 wordpress 站点（listen 8082）     | 8082 对外服务              | 删 sites-enabled 软链 + nginx -t && reload
2026-12-15  | wp-config.php 写入库号令，640 收紧          | 站点可连库                 | 恢复备份的 .bak 文件
2026-12-15  | 安装向导建站 + 三连测通过                    | 站点正式上线               | 恢复备份 dump（14.9 节）
2026-12-15  | ufw 放行 8082 + 平台发布（彩排轨）          | 公网 HTTPS 链接可达         | 平台取消发布 + ufw delete allow
```

三条回滚预案再单独强调：**nginx 配置**——改前 `cp wordpress wordpress.bak`，回滚就是拷回去 + `nginx -t && systemctl reload nginx`；**wp-config.php**——改前同样 cp 一份 .bak，口令改错时秒回；**数据库**——恢复第 4 章的 dump 或用 binlog 做时间点恢复（4.5 节、第 13 章）。成本小账一句：本章全部在既有机器上完成，**新增成本 0 元**（WordPress 软件与证书本身免费；若为站点单独开一台 1C1G VPS，约每月 20~40 元，价位表见卷 2 第 15 章）。

**下一章预告**：站点上线只是「能用了」，还差「能扛多少」这个数字。第 15 章请出压测工具 ab，对 8081 静态演示站与本章的 8082 WordPress 各压一轮——你会亲眼看到动态页与静态页 QPS 差出一个数量级，学会找并发拐点、按定位链查瓶颈，最后为这套站点交出全卷第七件交付物：一份压测报告。本章搭好的台子，下一章来测容量。

<br />

## 14.12 本章小结

- 本章总装 LEMP 全栈：Linux + nginx（前台）+ PHP-FPM（后厨）+ MariaDB（账本仓库）；FastCGI 就是前后台之间递小票的窗口，`location ~ \.php$` 加 `fastcgi_pass` 两行就是分单规则。
- 建库一律 utf8mb4（emoji 是迟早的事）；WordPress 账号授「数据四件套 + 结构四件」，但范围锁死在单库——官方要自己动表结构，最小权限的灵魂在「范围」不在「项数」。
- 文件属主跟着运行身份走：/srv/wordpress 归 www-data（它要写 wp-content）；wp-config.php 归 root:www-data 且 640（它装着数据库口令）。
- nginx 站点四行新知识：index 里 index.php 提前、try_files 给固定链接兜底、include 小票模板、fastcgi_pass 指向 sock；启用走「ln -s → nginx -t → reload」三步礼仪。
- 安装向导三分钟开户，管理员**别用 admin**；验收以「8 分钟三连测」为准：登录、发文（顺手验 emoji）、传图。
- 四类高频报错各有药方：502 查后厨、404 查路径、白屏开调试（看完关）、连库错误四查——先分流再动手，先问最近改了什么。
- 备份几乎零改动（--all-databases 天生兜底），升级三原则：先备份、一次一类、留回滚；HTTPS 彩排走平台发布，生产照搬卷 2 第 6 章 certbot。

## 14.13 动手练习

1. **动手（总装主任务）**：从阶段一到阶段六完整走一遍，勾满 14.7 节 12 项清单，并给「8 分钟三连测」实际计时。哪一步超时或卡壳，就说明那一块的回扣章节还没吃透——回到对应小节重做，直到像 14.6.3 那样一气呵成。
2. **动手（排障实战）**：故意制造两起事故再修复——① `systemctl stop php8.4-fpm` 后刷新页面，观察 502，按 14.8 节表格定位并恢复；② 把 wp-config.php 里的 DB_PASSWORD 改错一个字符，观察报错页，按「四查」修复。全程记录「症状 → 定位命令 → 解法」，写成两条事故笔记存进排障笔记。
3. **思考**：为什么 WordPress 的账号要授 CREATE/ALTER，而第 5 章的应用账号 app 不授？从「升级流程」与「泄露半径」两个角度各写两句权衡；再回答：如果把 GRANT 的范围写成 `ON *.*`，第 5 章哪条纪律被打破了？谁来收拾残局？

