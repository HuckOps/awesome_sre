---
title: "第 15 章 综合实战：在真实 VPS 上部署 HTTPS 站点"
sidebarTitle: "第 15 章 综合实战"
---

# 第 15 章 综合实战：在真实 VPS 上部署 HTTPS 站点

> 卷1 第 17 章总装了「云电脑上的静态站点 + 加固」，但那条链路是半条：端口靠平台发布、没有自己的域名、没有真实签发的证书。本章是全卷压轴：在一台真实 VPS 上补齐公网闭环——域名解析、80/443 直发、Let's Encrypt 真实签发，再把加固、监控、自动化逐层装回去。学完本章，你将拥有一份从买机到上线的完整部署记录，以及一份 30 分钟重建手册。

> **本章目标**
> - 能完成 VPS 选型、首次登录与系统更新，建立「新机第一件事是打补丁」的习惯。
> - 能按加固清单逐项落地：普通用户 + sudo、SSH 密钥登录并禁密码、ufw 先放 SSH 再启用、fail2ban、时间同步检查。
> - 能为域名添加 A 记录并用 dig 验证生效，理解 TTL 先调小的用意。
> - 能按卷1 第 17 章同款体例部署 nginx 站点（独立日志），并用 certbot --nginx 真实签发证书、强制 301、确认自动续期。
> - 能给线上站点配 monitor.sh + 托管拨测双保险与证书到期探测（回扣第 14 章）。
> - 能把阶段二到四写成 Ansible playbook 的结构，理解「手工做过一遍，再自动化」的顺序。
> - 能完成 14 项验收清单，并用六层定位法排查「站点打不开」。

## 15.1 全景图与双轨说明

**这一节解决什么问题：七百个命令敲下来容易迷路——先把终点画出来，每一步就知道自己在整条链路的哪个位置。**

本章的终点是一句话：**任何人在浏览器输入 `https://book.example.com`，都能安全地打开你的站点，坏了你比用户先知道**。拆成链路长这样：

```mermaid
flowchart TD
    U["读者浏览器<br/>输入 https://book.example.com"] -->|"① 查 DNS"| DNS["域名解析<br/>book.example.com → 203.0.113.10（示例）"]
    U -->|"② 连接 443 端口"| VPS["VPS · nginx<br/>443 + TLS 证书 · 80 只做 301 跳转"]
    VPS -->|"③ 读静态文件"| WWW["/srv/www<br/>index.html + /health"]
    C["certbot.timer<br/>每两天检查续期"] -.->|自动换证书| VPS
    M["monitor.sh + 托管拨测<br/>每 5 分钟探测"] -.->|坏了喊人| VPS
```

**VPS（Virtual Private Server，虚拟专用服务器）**先解释清楚：厂商把一台大物理机切成许多互相隔离的小服务器出租，每台有独立的公网 IP、完整的 root 权限——像整栋写字楼里租下的一间办公室：门牌号（公网 IP）是你的，装修（系统配置）你说了算，租金按月付。它和云电脑最大的区别：**80/443 这两个特权端口对公网直接开放，可以绑定自己的域名**——这正是卷1 第 17 章缺的半条链路。

**双轨说明**：没有 VPS 也能完成本章的绝大部分学习。除「真实签发」这一步外，其他每一步（建用户、配密钥、ufw、nginx 站点、monitor.sh、cron）都可以在你的 InstaBox 云电脑 `book` 上彩排，命令完全一致，只是提示符从 `root@book:~#` 换成 `root@vps:~#`。涉及「真实公网」的三件事——A 记录公网生效、80/443 直发、Let's Encrypt 真实签发——云电脑受平台端口限制做不了（卷1 17.17 节讲过 1024-65535 的限制），必须等 VPS。

| 步骤 | 云电脑可彩排 | 必须 VPS |
| --- | --- | --- |
| 建普通用户 + sudo | ✅ | — |
| SSH 密钥登录 + 禁密码 | ✅（对 127.0.0.1 演练） | — |
| ufw / fail2ban / 时间同步 | ✅ | — |
| nginx 站点 + 独立日志 | ✅ | — |
| A 记录公网解析 | ❌（无自有域名） | ✅ |
| 80/443 直发 + 真实签发 | ❌（平台端口限制） | ✅ |
| monitor.sh + cron | ✅ | — |

开工前的三样准备：一台 VPS（15.2 节）、一个域名（15.4 节，几块钱的事）、你本地电脑上的终端（卷1 第 3 章你已经天天在用）。

<br />

## 15.2 阶段一：买机与首登

**这一节解决什么问题：第一台生产服务器的选型怎么不花冤枉钱，以及新机器到手后的第一小时该干什么。**

### 15.2.1 VPS 选型表

| 维度 | 建议值 | 理由一句话 |
| --- | --- | --- |
| 地域 | 用户在哪，机器在哪；国内节点需 ICP 备案，免备案可选香港/海外节点 | 延迟由物理距离决定，备案由监管决定 |
| 规格 | 1 核 1G 内存（1C1G）起步 | 静态站点 + nginx 的负载，1C1G 绰绰有余，月费最低档 |
| 镜像 | Debian 13 (trixie) | 与本书全卷环境一致，命令与输出可直接对照 |
| 计费 | 按量付费练手，跑得久转包年包月 | 按量随时销毁重开，试错成本最低；包年折算更便宜 |
| 带宽 | 固定小带宽或按流量，先选最小档 | 静态站出网量很小，档位不够再升 |

选型的核心逻辑是「**先最小，再按瓶颈加**」：1C1G 跑 nginx 静态站远远用不满；真到了 CPU 或带宽瓶颈，升配通常是一条命令的事。一开始买大机器，是新手最常见的浪费。

### 15.2.2 首次登录与系统更新

厂商控制台会给你 IP 和 root 密码（或让你注入 SSH 公钥）。拿到后从本地终端登录（`203.0.113.10` 是文档保留段示例 IP，换成你的）：

```bash
ssh root@203.0.113.10
```

首次连接会出现和卷1 第 3 章一样的指纹确认（`The authenticity of host ... yes`），输入 yes 后即进入新机器，提示符变为 `root@vps:~#`——本章后续命令都在这个提示符下执行（云电脑彩排时对应 `root@book:~#`）。

新机第一件事：更新软件源索引并把已装软件升到最新（卷1 第 10 章的 apt 手艺原样适用）：

```bash
apt update && apt upgrade -y
```

```text
Hit:1 http://deb.debian.org/debian trixie InRelease
Reading package lists... Done
Building dependency tree... Done
Calculating upgrade... Done
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
```

（示例输出，你的环境会略有不同：新镜像往往带着一串 ` upgraded` 数字，那是厂商打包到出库之间的安全更新，务必让它跑完。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

镜像出厂到交付之间隔了一段时间，期间的漏洞补丁全靠这一条命令补齐。**「到手先打补丁」**要成为肌肉记忆——后面 15.9 的验收清单第一条就是它。

> **SRE 贴士**：选 Debian 13 而不是花哨的小众镜像，理由和第 1 章选 InstaBox 一样——与本书全卷一致，报错能对上号，资料也好查。生产 vs 实验室对照：生产选型还要看厂商的快照/备份价格与工单响应，实验室则怎么便宜怎么来。

<br />

## 15.3 阶段二：加固清单（逐条对应前文）

**这一节解决什么问题：裸奔的新机器几分钟内就会被扫描器盯上——把卷1 和本卷学过的加固手段按正确顺序逐条装回去，装一条验一条。**

加固不是一堆孤立命令，而是一张有顺序的清单：先给自己留好门（用户、密钥），再关小门（禁密码）、装门禁（ufw、fail2ban），最后校准钟表（时间同步）。每一条都对应前面章节，这里只给「最小操作 + 验证」，细节回原文。

**第 1 条：建普通用户 + sudo**（回扣卷1 第 6 章）。日常操作不用 root，需要时再提权：

```bash
useradd -m -s /bin/bash deploy
passwd deploy                # 给 deploy 设置密码（sudo 提权时要输入）
usermod -aG sudo deploy
id deploy
```

```text
uid=1001(deploy) gid=1001(deploy) groups=1001(deploy),27(sudo)
```

（示例输出，你的环境会略有不同：`27(sudo)` 出现在附加组里即告成功。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

**第 2 条：SSH 密钥登录**（回扣本卷第 7 章）。在你**本地电脑**上生成密钥（已有则跳过），再把公钥送上服务器：

```bash
ssh-keygen -t ed25519                 # 本地执行；一路回车用默认路径
ssh-copy-id deploy@203.0.113.10       # 把公钥追加到服务器的 authorized_keys
```

然后在**一个新的终端窗口**里验证密钥登录（应不再询问密码）：

```bash
ssh deploy@203.0.113.10
```

**第 3 条：禁用密码登录**（回扣本卷第 7 章）。确认第 2 条成功后，编辑 `/etc/ssh/sshd_config`，改成：

```ssh-config
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

重启 sshd 并验证配置语法：

```bash
sshd -t && systemctl restart ssh
```

**第 4 条：ufw 先放行 SSH，再启用**（回扣卷1 第 16 章「先放 SSH 再开防火墙」）：

```bash
ufw allow OpenSSH
ufw allow 80/tcp
ufw allow 443/tcp
ufw enable
ufw status verbose
```

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere                  
80/tcp                     ALLOW IN    Anywhere                  
8081/tcp                   ALLOW IN    Anywhere                  
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)             
80/tcp (v6)                ALLOW IN    Anywhere (v6)             
8081/tcp (v6)              ALLOW IN    Anywhere (v6)             
```

（真机输出（book 实测）：关键是 `Status: active` 且三条 ALLOW IN 都在——这台云电脑出厂就启用了 ufw，放行 22/80/8081（8081 是发布端口，443 规则要等真实签发 HTTPS 后才需要），IPv6 各有对应一条；VPS 上按上面三条 `ufw allow` 执行后，结果与此同构。）

**第 5 条：fail2ban 防爆破**（回扣卷1 第 16 章）：

```bash
apt install -y fail2ban
systemctl enable --now fail2ban
fail2ban-client status sshd
```

输出结构与卷1 16.2 节实测一致：Filter 区显示 `Currently failed jails` 计数，刚装好时 0 failed / 0 banned。

**第 6 条：时间同步检查**（回扣本卷第 10 章）。证书验证、日志排序、cron 全都依赖准确的钟：

```bash
timedatectl
```

```text
               Local time: Tue 2026-12-15 11:12:57 UTC
           Universal time: Tue 2026-12-15 11:12:57 UTC
                 RTC time: n/a
                Time zone: Etc/UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

（真机输出（book 实测）：看两行——`System clock synchronized: yes` 与 `NTP service: active`（chrony 为第 10 章验证时装入并保留），不是 yes/active 就按第 10 章启用 systemd-timesyncd 或 chrony；云电脑没有 RTC 硬件时钟，故 `RTC time: n/a`。）

> **警告**：禁用密码登录之前，**必须先在新终端里完整验证一遍密钥登录成功**，否则等于把自己锁在门外（自锁）。顺序是铁律：先 `ssh-copy-id` → 新窗口密钥登录成功 → 再改 `PasswordAuthentication no` → 重启 sshd。本章 15.10 排障表里「自锁」那条的解法只有厂商控制台的救援通道，能不能救回来全看厂商脸色——别赌。
>
> **SRE 贴士**：改 sshd 配置期间，**保留当前已登录的旧会话不要退出**，它是你的「救命窗口」：万一新配置有误，旧会话还连着，改回来就行。生产 vs 实验室对照：生产环境改远程访问类配置的标准动作就是「双会话 + 一次只改一处 + 改完立刻验证」。

<br />

## 15.4 阶段三：域名与解析

**这一节解决什么问题：IP 是门牌号，域名是招牌——怎么把招牌挂上门牌，并确认全世界都认了？**

两个角色先分清：**域名注册商（registrar）**是你花钱注册 `example.com` 的地方（阿里云、Cloudflare、Namecheap 等）；**DNS 解析服务**是把域名翻译成 IP 的系统，通常注册商顺带提供。要做的就是在注册商的控制台里给域名加两条 **A 记录（A Record，把域名指向 IPv4 地址的记录）**——站点叫 book.example.com，就给 book 和 www.book 两个主机名各加一条：

| 主机记录（名称） | 类型 | 记录值 | 生效的完整域名 |
| --- | --- | --- | --- |
| book | A | 203.0.113.10（示例） | book.example.com → VPS |
| www.book | A | 203.0.113.10（示例） | www.book.example.com → VPS |

顺带一提写法的差异：如果你的站点直接挂在根域上（example.com 本身就是站点），主机记录就写成 `@`（代表根域自身）和 `www`（代表 www.example.com）——很多教程里的「@/www 两条 A 记录」说的就是这种场景，原理与上表完全相同。

加记录时注意 **TTL（Time To Live，存活时间）**——这条记录在各地 DNS 缓存里的保质期（本卷第 3 章讲过）。**先把 TTL 调到 300 秒**再动解析：万一 IP 填错了，改对的记录最多 5 分钟就全网生效；等一切稳定后再把 TTL 调回 3600 或更高，减少 DNS 查询量。顺序反了（TTL 几小时 + 填错 IP）就是「改一条错记录等半天」的惨案。

保存后用 dig 验证生效（回扣本卷第 3 章；`+short` 只输出答案行）：

```bash
dig +short book.example.com
dig +short www.book.example.com
```

```text
203.0.113.10
203.0.113.10
```

（示例输出，你的环境会略有不同：两个名字都返回你的 VPS IP 即生效；刚加完记录可能要等一个 TTL 才查得到。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

再用指定公共 DNS 交叉验证一遍，排除本机缓存干扰（`@8.8.8.8` 表示问 Google 的公共 DNS 而不是默认的）：

```bash
dig +short book.example.com @8.8.8.8
```

解析生效后，证书签发（15.6 节）的前提就齐了——Let's Encrypt 验证你控制域名，靠的就是「这条 A 记录指向的服务器能响应验证请求」。

> **SRE 贴士**：主站和 www 两条都加，别只加一条——用户手输域名时带不带 www 全凭习惯，少一条记录就漏一半访客。生产 vs 实验室对照：生产域名还要考虑国内备案与 CDN 接入，实验室阶段一条 A 记录足够。

<br />

## 15.5 阶段四：nginx 站点

**这一节解决什么问题：让 VPS 上的 nginx 按「卷1 同款体例」伺候你的站点，并加上生产必备的独立日志。**

安装并建站点目录（目录与权限的原理同卷1 第 17 章，此处用户换成 deploy）：

```bash
apt install -y nginx
mkdir -p /srv/www
echo '<h1>book.example.com 上线了</h1>' > /srv/www/index.html
echo '{"status":"ok","service":"book-web"}' > /srv/www/health.json
chown -R deploy:deploy /srv/www
chmod 755 /srv/www && chmod 644 /srv/www/*
```

写站点配置。注意两个生产差异：`server_name` 用真实域名（不再用 `_` 兜底），日志按站点独立分文件（本卷第 11 章讲过的多站点日志治理，在这里落地）：

```bash
cat > /etc/nginx/sites-available/book << 'EOF'
server {
    listen 80;
    server_name book.example.com www.book.example.com;

    root /srv/www;
    index index.html;

    location = /health {
        default_type application/json;
        return 200 '{"status":"ok","service":"book-web"}';
    }

    location / {
        try_files $uri $uri/ =404;
        autoindex off;
    }

    access_log /var/log/nginx/book.access.log;
    error_log  /var/log/nginx/book.error.log;

    server_tokens off;
}
EOF
```

启用站点并处理默认站点（available 是仓库、enabled 是上架区的两目录约定，卷1 第 17 章讲过；本卷第 8 章反代配置沿用同一套）：

```bash
ln -s /etc/nginx/sites-available/book /etc/nginx/sites-enabled/book
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
```

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

（真机输出（book 实测）：与卷1 第 17 章实测一致——nginx 1.26.3 的 `nginx -t` 两行 ok / successful，各环境格式相同。）

先在本机验证 HTTP 站点活了：

```bash
curl -sI http://127.0.0.1/ | head -6
curl -s http://127.0.0.1/health
```

```text
HTTP/1.1 200 OK
Server: nginx
Date: Tue, 15 Dec 2026 11:12:57 GMT
Content-Type: text/html
Content-Length: 321
Last-Modified: Sun, 06 Dec 2026 11:07:40 GMT

{"status":"ok","service":"book-web"}
```

（真机输出（book 实测）：`Server: nginx` 不带版本号是 `server_tokens off` 的效果；`/health` 返回的 JSON 与卷1 第 17 章实测完全一致。）

此时从公网访问 `http://book.example.com` 应该也能打开（80 已在 ufw 放行）——先用明文把站点跑通，再上 HTTPS，一步一步来。

> **SRE 贴士**：多站点共存时，独立日志文件（book.access.log 而非默认 access.log）的价值立刻显现：grep 报错时不会被别的站点的日志淹没，logrotate 也能按站点分别配置保留期。这一步是本卷第 11 章的知识在生产体例下的默认动作。

<br />

## 15.6 阶段五：HTTPS——真实签发证书

**这一节解决什么问题：这是全卷的「真时刻」——在真实公网域名上签发一张 Let's Encrypt 证书，并让 HTTP 自动跳转 HTTPS。**

卷1 17.17 节彩排过 standalone 模式（签发时暂停 nginx）；本卷第 6 章讲过更适合生产的 `--nginx` 插件模式：certbot 自动改 nginx 配置、全程不停机。安装并签发：

```bash
apt install -y certbot python3-certbot-nginx
certbot --nginx -d book.example.com -d www.book.example.com --agree-tos -m admin@example.com
```

交互过程通常是这样（示例输出，你的环境会略有不同）：

```text
Successfully received certificate.
Certificate is scheduled for renewal ... 
Deploying certificate
Successfully deployed certificate for book.example.com
Deploying certificate
Successfully deployed certificate for www.book.example.com
Congratulations! You have successfully enabled HTTPS on
https://book.example.com and https://www.book.example.com
```

签发过程中 certbot 会问 **redirect** 问题：`1 = 不跳转`、`2 = 重定向并确保以后都走 HTTPS`——**选 2**。它会自动把 80 端口的 server 块改成永久跳转：

```nginx
server {
    server_name book.example.com www.book.example.com;
    listen 80;
    return 301 https://$host$request_uri;
}
```

`301（Moved Permanently，永久重定向）`告诉浏览器「以后直接去 HTTPS 版本」。验收三连：HTTP 应 301、HTTPS 应 200、证书文件应就位：

```bash
curl -sI http://book.example.com/ | head -3
curl -sI https://book.example.com/ | head -3
ls /etc/letsencrypt/live/book.example.com/
```

```text
HTTP/1.1 301 Moved Permanently
Location: https://book.example.com/

HTTP/1.1 200 OK
Server: nginx

cert.pem  chain.pem  fullchain.pem  privkey.pem
```

（示例输出，你的环境会略有不同：301 的 Location 指向 HTTPS 版本；live 目录四个 pem 文件的作用见本卷第 6 章，nginx 用的是 fullchain.pem + privkey.pem。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

**续期不用你管，但要确认它真的在管**。Let's Encrypt 证书只有 90 天有效期，certbot 安装时自带了一个 systemd timer（本卷第 6 章讲过 timer 与 cron 的分工），每两天跑一次 `certbot renew`，到期前 30 天内才真正续。确认 timer 在跑，并做一次「假续期」演练（`--dry-run` 向测试环境完整走一遍续期流程，不动真证书）：

```bash
systemctl list-timers | grep certbot
certbot renew --dry-run
```

```text
Tue 2026-12-15 18:06:38 UTC       6h -                                      - certbot.timer                certbot.service

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
No simulated renewals were attempted.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

（真机输出（book 实测）：第一行说明 certbot.timer 在跑、下次触发约 6 小时后（管道形态没有 `14h left` 倒计时列）；本机 certbot 4.0.0 尚未签发过任何证书，无可模拟续期，故 dry-run 显示 "No simulated renewals were attempted."——续期链路要先有签发才验得了，与本卷第 6 章实测一致。）

浏览器里打开 `https://book.example.com`，地址栏出现锁图标、证书颁发者显示 Let's Encrypt，卷1 第 17 章埋的 HTTPS 伏笔至此在真实公网上兑现。

> **警告**：Let's Encrypt 对每个域名有签发频率限制（同一域名每周有张数上限，连续失败会触发更严的小时限流）。所以正确姿势是：先 `nginx -t`、先确认 DNS 生效、先确认 80 端口公网可达，**配置就绪后再签发**；调试续期一律用 `--dry-run`，别拿正式签发当测试。
>
> **SRE 贴士**：把 `certbot renew --dry-run` 写进季度例行检查（15.7 节会让监控也盯证书到期）。证书续期是「自动系统里的手动盲区」——它平时安静得像不存在，失效时全站红叉，届时排查起点永远是 timer 是否在跑、dry-run 是否通过。

<br />

## 15.7 阶段六：监控上线

**这一节解决什么问题：站点公开的那一刻起，故障概率乘以了全世界的访问者——第 14 章的监控网现在装到真实站点上，做成双保险。**

**第一重：monitor.sh cron（机器视角）**。第 14 章的脚本原样搬来，只改三处：`URL` 换成 `https://book.example.com/health`；状态目录沿用 `/data/home/monitor`（VPS 上没有 /data 的话改成 `/var/lib/monitor`）；`notify()` 内部换成 15.4 节配好的邮件/IM（webhook 一行 curl）。cron 两条照搬：

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /data/home/monitor.sh > /dev/null 2>&1") | crontab -
(crontab -l 2>/dev/null; echo "*/10 * * * * /data/home/check_heartbeat.sh > /dev/null 2>&1") | crontab -
crontab -l
```

```text
0 3 * * * tar -czf /tmp/nightly.tar.gz /data/home/logs
*/5 * * * * /data/home/monitor.sh > /dev/null 2>&1
*/10 * * * * /data/home/check_heartbeat.sh > /dev/null 2>&1
0 9 * * * /data/home/cert-check.sh > /dev/null 2>&1
```

（真机输出（book 实测）：首行是机器既有的每晨打包任务，两条监控 cron 第 14 章验证时已加入，第四条是本节稍后加入的 cert-check.sh 每日任务——正是「会一起列出来」的实景。）

**第二重：托管拨测（用户视角）**。按第 14 章 14.3.2 的六步在 UptimeRobot 类服务上加一个 HTTP(s) 监控，URL 填 `https://book.example.com/health`，间隔 5 分钟，告警渠道填你的邮箱。两重监控互补：拨测看「公网用户能不能打开」（VPS 网络故障、证书红叉它都看得见），monitor.sh 看「机器与日志视角」（本机探测、磁盘水位、心跳打卡）。VPS 没有「空闲自动暂停」问题，误报比云电脑时期少得多。

**证书到期专项探测**。第 14 章 14.2 节说过「剩余 21 天就该提醒」，把它做成一个独立小脚本加进 cron（域名一多，逐个盯不如让脚本盯）：

```bash
cat > /data/home/cert-check.sh << 'EOF'
#!/bin/bash
# cert-check.sh —— 检查站点证书剩余有效期，不足 21 天则告警
set -u
DOMAIN="book.example.com"
WARN_DAYS=21
end=$(openssl s_client -connect "${DOMAIN}:443" -servername "${DOMAIN}" 2>/dev/null \
      | openssl x509 -noout -enddate | cut -d= -f2)
[ -z "${end}" ] && { echo "certificate check FAILED: no cert"; exit 1; }
end_ts=$(date -d "${end}" +%s)
days=$(( (end_ts - $(date +%s)) / 86400 ))
echo "cert ${DOMAIN} expires in ${days} days"
if [ "${days}" -lt "${WARN_DAYS}" ]; then
    logger -t monitor -p user.warning "cert ${DOMAIN} 剩余 ${days} 天，检查 certbot renew --dry-run"
    # 这里同样可以接邮件/IM 通知
fi
EOF

chmod +x /data/home/cert-check.sh
/data/home/cert-check.sh
```

```text
Could not find certificate from <stdin>
certificate check FAILED: no cert
exit=1
---
(工作变体)
cert 8081-agqyv4zlpde5kskpzrvnwjnskm.instabox.tech expires in 142 days
exit=0
```

（真机输出（book 实测）：文档域名 book.example.com 没有证书，脚本按设计走 FAILED 分支、以退出码 1 结束（`exit=1`/`exit=0` 为每次运行后回显的退出码，`---` 之下是变体）；工作变体把 DOMAIN 换成本机 8081 发布站的真实域名，脚本给出真实剩余天数——逻辑端到端可用。）

加进 cron 每天跑一次：`(crontab -l 2>/dev/null; echo "0 9 * * * /data/home/cert-check.sh > /dev/null 2>&1") | crontab -`。至此监控三件套齐了：可用性、心跳、证书——其中可用性与证书正是第 14 章四件事的前两件，剩下磁盘、内存与进程三查（df / free / is-active）对 1C1G 的 VPS 同样值得照模板抄进去。

<br />

## 15.8 阶段七：用 Ansible 重放一遍（回扣本卷第 13 章）

**这一节解决什么问题：手工部署七轮之后，下一次重装还要再敲一遍吗？把「做过的事」固化成 playbook，才是手工与自动化的正确接力。**

顺序有讲究：**先手工，再自动化**。手工趟过一遍，你才知道每步的验证命令是什么、坑在哪（密钥顺序、TTL、redirect 选 2）；playbook 只是把这些「已验证的动作」写成可重复执行的清单。反过来「没做过手工直接上自动化」，出错时你连该看哪个 task 都不知道。

playbook 覆盖阶段二到四（加固 + 站点；买机、DNS、签发涉及控制台交互，留在手工侧）。目录与文件清单：

```text
book-deploy/
├── inventory.ini          # 主机清单：一台 vps
├── playbook.yml           # 主剧本：按 task 顺序对应 15.3–15.5 的手工步骤
├── files/
│   ├── nginx-book.conf    # 15.5 节那份站点配置，原样搬进 files/
│   ├── index.html         # 站点首页
│   └── health.json        # 健康检查文件
└── README.md              # 一句话说明：怎么跑、跑完怎么验
```

`inventory.ini`：

```ini
[vps]
vps1 ansible_host=203.0.113.10 ansible_user=deploy
```

`playbook.yml` 关键 task 片段（完整可运行文件留给你按第 13 章的语法补全，这里给骨架与易错点）：

```yaml
- hosts: vps
  become: true
  tasks:
    - name: 基础软件包
      ansible.builtin.apt:
        name: [nginx, ufw, fail2ban, certbot, python3-certbot-nginx]
        state: present
        update_cache: true

    - name: 站点目录与内容
      ansible.builtin.copy:
        src: "{{ item }}"
        dest: /srv/www/
        owner: deploy
        mode: "0644"
      loop:
        - files/index.html
        - files/health.json

    - name: 站点配置落位并启用
      ansible.builtin.copy:
        src: files/nginx-book.conf
        dest: /etc/nginx/sites-available/book
        mode: "0644"
      notify: reload nginx

    - name: 启用站点软链接
      ansible.builtin.file:
        src: /etc/nginx/sites-available/book
        dest: /etc/nginx/sites-enabled/book
        state: link

    - name: ufw 规则（先 SSH 再其余）
      community.general.ufw:
        rule: allow
        name: OpenSSH

    - name: nginx 语法检查
      ansible.builtin.command: nginx -t
      changed_when: false
```

三个易错点正好对应第 13 章的三个知识点：**幂等性**——copy / file / apt 模块天生幂等（重复跑不再变更），所以能用模块就别用 shell；**handlers**——配置变更后 `notify: reload nginx` 统一重载，没变更就不重载；**changed_when: false**——`nginx -t` 这类纯检查命令不算「变更」，否则每次跑都显示 changed，报告全是噪音。跑法照第 13 章：先彩排再真跑：

```bash
ansible-playbook -i inventory.ini playbook.yml --check --diff
ansible-playbook -i inventory.ini playbook.yml
```

```text
PLAY [vps] *************************************************************************

TASK [站点配置落位并启用] ****************************************************
changed: [vps1]

PLAY RECAP *************************************************************************
vps1 : ok=6    changed=2    unreachable=0    failed=0
```

（示例输出，你的环境会略有不同：`--check --diff` 彩排时看 changed 的条目是否符合预期；RECAP 里 ok/changed/failed 三个数字是验收第一眼。）

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

> **SRE 贴士**：playbook 不是替代手工，而是「固化手工」：它保证第七次部署和第一次一模一样。出故障时两者互为对照——playbook 跑不过，先想「手工做这步时会怎样」，比盯着报错猜快得多。以后 15.11 变更记录里每次变更，顺手同步进 playbook，两者才不会越走越远。

<br />

## 15.9 验收清单：14 项逐项打勾

**这一节解决什么问题：部署完不等于部署对——每项验收都配一条可执行的命令，跑一条勾一条，勾满 14 项才算交付。**

- [ ] **1. 系统已更新**：`apt update && apt upgrade -y` 无报错（15.2 节）
- [ ] **2. DNS 生效**：`dig +short book.example.com` 返回 VPS 公网 IP（15.4 节）
- [ ] **3. 普通用户可提权**：以 deploy 登录，`sudo -v` 输入密码后成功（15.3 节）
- [ ] **4. 密钥登录已启用、密码已禁用**：新终端 `ssh deploy@IP` 免密可入；`grep -E "^PasswordAuthentication" /etc/ssh/sshd_config` 为 no（15.3 节）
- [ ] **5. ufw 生效且最小放行**：`ufw status verbose` 为 active，只放行 OpenSSH/80/443（15.3 节）
- [ ] **6. fail2ban 在岗**：`fail2ban-client status sshd` 正常返回，0 failed 起步（15.3 节）
- [ ] **7. 时间已同步**：`timedatectl` 显示 `System clock synchronized: yes`（15.3 节）
- [ ] **8. HTTP 强制跳转**：`curl -sI http://book.example.com/` 返回 301 且 Location 指向 https（15.6 节）
- [ ] **9. HTTPS 正常**：`curl -sI https://book.example.com/` 返回 200（15.6 节）
- [ ] **10. 证书链完整**：`openssl s_client -connect book.example.com:443 -servername book.example.com 2>/dev/null | grep "Verify return code"` 为 `0 (ok)`（15.6 节）
- [ ] **11. 续期演练通过**：`certbot renew --dry-run` 显示全部 simulated renewals succeeded，且 `systemctl list-timers | grep certbot` 有计划（15.6 节）
- [ ] **12. 监控 cron 在跑**：`crontab -l` 含 monitor.sh 与 check_heartbeat.sh 两条，`journalctl -t monitor -n 3` 有 OK 记录（15.7 节）
- [ ] **13. 拨测 Up**：托管拨测控制台状态为 Up，邮件渠道收到过测试通知（15.7 节）
- [ ] **14. 故障演习通过**：`systemctl stop nginx` 后约 15 分钟内收到一条 ALERT（不是三条），`start` 后收到 RECOVERED（第 14 章 14.7 节）
- [ ] **（附加）playbook 彩排通过**：`ansible-playbook ... --check --diff` 的 RECAP 中 failed=0（15.8 节）

<br />

## 15.10 故障排查表：站点打不开的六层定位

**这一节解决什么问题：「网站打不开了」是 SRE 最常接到的报障——按分层法从用户端一路查回服务器，六层走完，故障必然现形。**

方法就是本卷第 2 章的**分层法**：不猜，按链路顺序逐层缩小包围圈。浏览器报错本身就带方位信息，先按报错分流（第 1 层就是「看报错」），前四层一张图：

```mermaid
flowchart TD
    B{"① 浏览器报什么错？"} -->|"找不到服务器（DNS 类）"| L2["第 2 层：DNS<br/>dig +short 对比期望 IP"]
    B -->|"连接超时 / 拒绝连接"| C{"③ ping IP 通吗？"}
    C -->|"不通"| L3["第 3 层：网络可达<br/>查 VPS 状态与欠费"]
    C -->|"通"| D{"④ 443 端口开吗？"}
    D -->|"不开"| L4["第 4 层：端口与防火墙<br/>ufw status、ss -tlnp"]
    D -->|"开"| E["端口已通，进下一张图"]
```

端口通了还打不开，问题就收窄到服务器自己身上，再看后两层：

```mermaid
flowchart TD
    E["第 4 层已通：端口开着"] --> F{"⑤ 本机 curl 127.0.0.1 通吗？"}
    F -->|"不通"| G["第 5 层：服务本身<br/>systemctl status nginx、nginx -t"]
    F -->|"通"| H["第 6 层：日志定位<br/>tail -50 book.error.log"]
```

对应的命令速查表（从上往下就是从用户端到服务器端）：

| 层 | 看什么 | 命令 | 常见病根 |
| --- | --- | --- | --- |
| ① 浏览器报错 | 错误字样 | 直接看 | 「找不到服务器」=DNS 层；「拒绝连接/超时」=网络或端口层；「证书无效」=证书层 |
| ② DNS | 域名解析到哪 | `dig +short book.example.com` | 记录填错、TTL 没到、注册商解析服务故障 |
| ③ 网络可达 | IP 能不能 ping 通 | `ping 203.0.113.10` | VPS 欠费停机、被厂商封禁、本地网络问题 |
| ④ 端口 | 443/80 在听吗、放行吗 | `ufw status`、`ss -tlnp \| grep -E ':443\|:80'` | ufw 没放行、nginx 没起、厂商安全组拦截 |
| ⑤ 本机服务 | 服务自己活着吗 | `curl -sI http://127.0.0.1/`、`systemctl is-active nginx` | 配置语法错、证书文件路径错、端口被占 |
| ⑥ 日志 | 最后现场 | `tail -50 /var/log/nginx/book.error.log` | 按报错行对症下药 |

两行命令里的细节：`ss -tlnp | grep -E ':443|:80'` 用扩展正则一次匹配两个端口（本卷第 2 章的 grep 手艺）；`nginx -t` 永远是改配置后的第一道验证。定位走到第 4 层还一路通着，就靠「内部自证」收口：**本机 curl 通 + 公网不通 = 问题必在链路（防火墙/安全组/平台），本机 curl 不通 = 问题必在服务**——和第 14 章内外双探的结论完全同源。

六层之外再补两个高频特例：**证书无效**（浏览器直接红叉，`openssl s_client -connect book.example.com:443 -servername book.example.com` 看报错，多半是没续上，按 15.6 节查 timer 与 dry-run）；**SSH 自锁**（改坏 sshd 配置被锁在门外，唯一入口是厂商控制台的救援通道/VNC——这正是 15.3 节警告「先验证密钥再禁密码」的原因）。

> **SRE 贴士**：把六层顺序背下来（报错→DNS→ping→端口→本机→日志），接报障时按序执行，每层只花 30 秒。跳层乱查（先翻日志再 ping）是新手排障慢的第一原因——日志里可能只有第 6 层的答案，而故障在第 3 层。

<br />

## 15.11 变更记录与回滚预案

**这一节解决什么问题：本章每一步都是变更——记录下来，出事才知道动过什么、怎么退回去。**

沿用卷1 第 17 章的体例，本章的变更记录应该长这样（日期换成你的真实日期）：

```text
日期         | 变更                                    | 影响                     | 回滚
2026-12-15  | VPS 开通，apt update && upgrade          | 系统补丁到最新           | 无需回滚
2026-12-15  | 建 deploy + sudo，ssh-copy-id，禁密码     | 登录方式变更             | 恢复 PasswordAuthentication yes
2026-12-15  | ufw 放行 OpenSSH/80/443 并 enable        | 入站策略收紧             | ufw disable（应急）
2026-12-15  | fail2ban 启用 sshd jail                  | 暴力破解自动封禁         | systemctl disable --now fail2ban
2026-12-15  | A 记录 book / www.book → 203.0.113.10，TTL 300 | 公网解析生效             | 删除记录（TTL 300 内全网消退）
2026-12-15  | nginx book 站点启用，独立日志            | 80 端口对外服务          | 删 sites-enabled/book 链接 + reload
2026-12-15  | certbot --nginx 签发，强制 301           | 全站 HTTPS               | 恢复 80 配置备份 + reload
2026-12-15  | monitor.sh / 心跳 / cert-check 三条 cron | 监控上线                 | crontab -e 删除对应行
2026-12-15  | playbook 首跑成功（--check 通过）        | 部署可重复               | 无需回滚（纯增益）
```

三条回滚预案再单独强调：**nginx 配置**——改前 `cp book book.bak`，回滚就是拷回去 + `nginx -t && systemctl reload nginx`；**DNS**——TTL 已提前调到 300，改错记录最多 5 分钟全网纠偏（15.4 节埋的伏笔在这兑现）；**整机**——多数 VPS 支持快照，**本章全部做完后拍一张基准快照**，以后重大变更前拍一张，坏了整机回滚。快照与备份的分工卷1 第 17 章讲过：快照管整机回退，备份管单文件找回。

<br />

## 15.12 成本小账与下一卷预告

**这一节解决什么问题：跑这套站点一年花多少钱？心里有账，才知道「个人生产环境」离你有多远。**

| 项目 | 档位 | 参考价位（示例，随厂商与汇率浮动） |
| --- | --- | --- |
| VPS | 1C1G，包月 | 每月 20~40 元 |
| 域名 | .com 或 .cn，按年 | 每年 30~80 元 |
| TLS 证书 | Let's Encrypt | 0 元（自动续期） |
| 监控 | monitor.sh + 托管拨测免费档 | 0 元 |

**合计第一年约 300~560 元，摊到每天不到 1.6 元**——不到一杯豆浆的钱，换一台全公网可达、HTTPS、有监控、可整机快照的服务器。控制成本的技巧都在前文：选型先最小（15.2 节）、拨测用免费档（14.3.2 节）、证书用 Let's Encrypt（15.6 节）。

至此，第二卷的收官目标全部达成。回头看卷1 第 17 章结尾的伏笔：「下一卷将把 nginx 从单机静态站点扩展到反向代理、负载均衡、数据库与缓存」——反代与负载均衡本卷第 8、9 章已兑现，数据库还欠着。**第三卷《数据库与中间件》**就来做这件事：给 book 站点装上「记忆」——MySQL/PostgreSQL 入门、备份恢复、缓存与消息队列。站点有了门面（nginx）、门牌（域名与证书）、保安（监控），下一卷给它配记忆与仓库。

<br />

## 15.13 本章小结

- 七个阶段一条链：买机首登 → 加固 → 域名解析 → nginx 站点 → HTTPS 签发 → 监控上线 → Ansible 重放；每阶段都有对应的验证命令，先跑通再前进。
- 新机第一小时三件事：打补丁、建普通用户、配密钥；**禁密码之前必须先在新终端验证密钥登录成功**，这是本章第一条铁律。
- ufw 永远「先放 SSH 再 enable」；fail2ban 与时间同步是「看不见但出事才知道」的两项基础检查。
- 域名三步：A 记录主站与 www 都加、TTL 先调 300 再动、dig +short 验证生效；TTL 既是生效延迟，也是你的纠错窗口。
- HTTPS 用 certbot --nginx 全程不停机，redirect 选 2 强制 301；续期交给 certbot.timer，用 `--dry-run` 演练而不是拿正式签发当测试。
- 监控双保险：cron 脚本管机器视角，托管拨测管用户视角，证书到期专项探测兜住「自动续期悄悄坏掉」的盲区。
- 手工做过一遍再写 playbook：幂等模块 + handlers + changed_when 三件套，`--check --diff` 先彩排；playbook 固化手工，两者互为对照。
- 排障背六层：浏览器报错 → dig → ping → 端口 → 本机 curl → nginx 日志；每层 30 秒，不跳层。

## 15.14 动手练习

1. **动手（收尾主任务）：给自己写一份 30 分钟重建手册**。假设 VPS 明早被误删，你只能凭这份手册从零重建。把本章阶段一到六压缩成一页纸：每步一条命令 + 一条验证命令 + 预期输出关键行（DNS 传播、签发交互、拨测注册这几处注明「不可自动化，人工 3 分钟」）。写完先彩排计时——没有第二台 VPS 时，可在云电脑上把可彩排的步骤（15.1 节双轨表）走一遍——超 30 分钟就说明手册里还有「凭记忆」的步骤，回炉重写。
2. **动手**：把 15.8 节的 playbook 补全成可运行版本（补上 handlers、auth_ufw 443 规则与站点软链接的幂等写法），在 VPS 或云电脑上先 `--check --diff` 再真跑，把 RECAP 里 ok/changed/failed 三个数字记进运维笔记，并回答：第二次运行时 changed 应该是几？为什么？
3. **思考**：如果预算被砍到每月 10 元，15.7 节的双保险里你会保留哪一重、砍掉哪一重？给出理由（提示：分别从「探测点视角覆盖」「盲区互补」「你的时间成本」三个角度权衡，再想想第 14 章那句「宁可漏一次抖动，不要耗尽信任」）。
