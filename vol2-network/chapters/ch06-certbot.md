---
title: "第 6 章 证书实战：Let's Encrypt 与 certbot"
sidebarTitle: "第 6 章 证书与 certbot"
---

# 第 6 章 证书实战：Let's Encrypt 与 certbot

> 第 5 章我们把 HTTPS 的台前幕后拆开看过：TLS 握手、证书链、浏览器那把小锁是怎么来的。但还有一个更贴近日常的问题没解决：证书从哪里办、到期了怎么办、为什么全世界的生产环境几乎都在用同一套免费方案。本章就是「办证实务」：认识公益证书机构 Let's Encrypt，用它的标准客户端 certbot 在一台真实 VPS 上给 book.example.com 签发证书、配置自动续期、排查证书链故障。学完本章，你的站点就能挂着浏览器真正信任的小锁上线了。

> **本章目标**
> - 能说清 Let's Encrypt 的三个特征（免费、自动化、90 天有效期），并解释为什么「90 天短有效期是特性而不是缺陷」。
> - 能讲清 ACME 的挑战-响应机制，区分 HTTP-01 与 DNS-01 两种验证方式，知道多机与通配符场景该选谁。
> - 能在 VPS 上用 certbot --nginx 完成签发、验证、强制 HTTPS 跳转的完整流程。
> - 能配置并验证自动续期：certbot.timer、renew --dry-run 演练、续期后的 reload 钩子。
> - 能独立定位证书链不完整、续期失败等高频故障，并知道证书如何吊销与迁移。

## 6.1 Let's Encrypt：免费发证的公益机构

**这一节解决什么问题：证书是浏览器信任的前提，但商业证书一年几百到上千元——有没有既免费、又正规、还能自动续期的办证渠道？**

先衔接第 5 章的结论：浏览器只信「可信任的证书颁发机构」签出来的证书。这类机构有个正式名字：**CA（Certificate Authority，证书颁发机构）**——大白话：全网公认的「公证处」。浏览器出厂时预装了一份「信得过的公证处名单」，你的网站只有拿到名单内机构的证书，访问者的小锁才会亮。

### 6.1.1 它是谁，凭什么免费

**Let's Encrypt** 是 2015 年由互联网安全研究小组（ISRG）发起的非营利项目（Mozilla、Cisco 等共同支持），使命只有一条：让全世界的网站都用上 HTTPS。它有三个关键词：

1. **免费**：不收一分钱，靠企业赞助运转，签发量数以亿计；
2. **自动化**：签发、安装、续期全程由协议驱动，不需要人工填表、快递材料；
3. **90 天有效期**：每张证书只管 90 天。

它不是「廉价替代品」，而是当今 Web 世界的事实标准——你每天访问的大多数站点，背后都是它。

### 6.1.2 90 天短有效期：是特性，不是缺陷

第一次听说 90 天，直觉都是「太短了吧，商业证书一签一年」。换个角度想，短有效期恰恰是精心设计：

- **安全面**：私钥泄露后，攻击者能利用这张证书的窗口期最多只有 90 天，一年一签的证书出事了要拖到年底才换；
- **工程面**：90 天逼着你把续期做成自动化。人工流程一年跑一次还能靠记性，一年四次必翻车——所以 Let's Encrypt 的潜台词是：**续不了期，说明你的部署本身缺少自动化，该修的是流程，不是多买几年有效期**。

用一个贯穿本章的类比：90 天证书像牛奶的短保质期——不是质量问题，而是逼整条供应链建立「自动补货」。超市补货靠订货系统，不靠店员的记性；证书续期靠定时任务，不靠运维的日历提醒。本章 6.5 节的 certbot.timer，就是你的「订货系统」。

> **SRE 贴士**：看一个团队的运维水平，先问「你们的证书怎么续的」。答案靠人工 + 日历提醒的，减分；靠 certbot timer + 到期监控兜底的，及格。90 天有效期其实是 Let's Encrypt 送给全行业的一次「自动化体检」——通不过体检的网站，迟早出事。

<br />

## 6.2 ACME 机制：挑战-响应

**这一节解决什么问题：公证处凭什么把证书发给「book.example.com」的主人？它怎么确认申请者真的控制着这个域名，而不是冒名顶替？**

签发前必须验证「你对这个域名有控制权」。Let's Encrypt 为此定的协议叫 **ACME（Automatic Certificate Management Environment，自动化证书管理环境）**——如今已是行业标准（RFC 8555），certbot 就是它最常用的客户端实现。验证的核心手法叫「挑战-响应」（challenge-response）：

先给本章的主线类比：**快递员要给你送一份贵重包裹，得先证明你是户主。** 他说：「我现在往你家信箱里塞一张写着暗号的纸条，请你当众打开信箱、把暗号念出来。」你能念出来，说明你打得开信箱——你就是户主。域名验证一模一样：CA 往你的域名「投一张挑战纸条」，你能按约定把它展示出来，就证明你控制着这个域名。

```mermaid
flowchart TD
    C["certbot（你的办证代理人）"] -->|"① 下单：给 book.example.com 办证"| CA["Let's Encrypt CA（公证处）"]
    CA -->|"② 下发一次性随机挑战值 token"| C
    C -->|"③ 把应答放到网站 /.well-known/ 下"| W["你的 nginx（80 端口）"]
    CA -->|"④ 从公网访问挑战 URL，取回应答"| W
    CA -->|"⑤ 应答对上暗号，签发证书"| C
```

流程五步：下单 → 领挑战 → 放应答 → CA 验证 → 拿证书。token 是一次性随机值，攻击者无法提前伪造；第 ④ 步走的是**公网**，这就是后面 6.4 节云电脑彩排卡壳的根源。

把类比再拧紧一格：快递员的暗号每次都现编、用完作废，念错一个字都不行——所以偷看你上次的开箱动作毫无用处。ACME 同理：token 每次签发都是新的，应答内容还要绑定你的账号密钥，只有真正持有它的那台机器才算得出来。**验证的是「控制权」，不是「身份」**——CA 从头到尾不关心你是谁，只关心这个域名此刻归谁管，这正是它能把签发全流程自动化的前提。

### 6.2.1 HTTP-01 与 DNS-01 对照

「挑战纸条」投到哪里，分出两种主流验证方式：

| 维度 | HTTP-01 | DNS-01 |
| --- | --- | --- |
| 验证什么 | 你控制该域名的 **80 端口 Web 服务** | 你控制该域名的 **DNS 解析记录** |
| CA 的动作 | 访问 http://域名/.well-known/acme-challenge/token | 查询 _acme-challenge.域名 的 TXT 记录 |
| 硬性门槛 | 80 端口必须公网可达 | 能通过 API 修改 DNS 记录 |
| 多机/负载均衡 | 不便（公网流量未必落到申请的那台） | 适合（完全不依赖 80 端口） |
| 通配符证书 *.example.com | 不支持 | 唯一途径 |
| 无公网 80 的环境 | 不行 | 可以（DNS 托管在支持 API 的服务商即可） |
| certbot 用法 | --nginx / --apache / --webroot / --standalone | certbot-dns-xxx 系列 DNS 服务商插件 |

怎么读这张表：单台 VPS + nginx 的入门场景，**HTTP-01 最简单**，一条命令全自动；一旦出现「通配符」「多台机器」「80 端口不通」这三个信号，就升级到 DNS-01。

> **SRE 贴士**：记一个选择口诀——「验 Web 走 80，验主权走 DNS」。能用 80 端口就用 HTTP-01（门槛最低）；涉及通配符或多机，切 DNS-01（本质是把「修改 DNS 记录」的权限交给 certbot）。

<br />

## 6.3 主线实战：在 VPS 上给站点签发证书

**这一节解决什么问题：手上有一台 VPS 和一个域名，怎么用最少的命令把 HTTPS 完整配起来？**

从本节起切换到 VPS 场景（真实公网 IP、真实域名的服务器）——「生产怎么做」就在这里看。环境设定（示例）：

- 主机：`vps`，提示符 `root@vps:~#`；
- 公网 IP：`203.0.113.10`（文档保留段，仅作示例）；
- 域名：`book.example.com`，A 记录已指向 203.0.113.10（A 记录的用法见本卷第 3 章 DNS；用 `dig +short book.example.com` 确认返回的就是这个 IP，且已过 TTL 生效）；
- nginx 已在 80 端口伺候该站点（配置思路与卷 1 第 17 章的 book.conf 同款），ufw 已放行 80/tcp 与 443/tcp（卷 1 第 16 章）。

### 6.3.1 安装 certbot 与 nginx 插件

**certbot**——电子前哨基金会（EFF）维护的 ACME 客户端，也就是类比里那个「办证代理人」：

```bash
apt update
apt install -y certbot python3-certbot-nginx
```

真机输出（book 实测，节选）：

```text
Setting up python3-certbot (4.0.0-2+deb13u1) ...
Setting up certbot (4.0.0-2+deb13u1) ...
Created symlink '/etc/systemd/system/timers.target.wants/certbot.timer' → '/usr/lib/systemd/system/certbot.timer'.

Setting up python3-certbot-nginx (4.0.0-2) ...
```

两个包的分工要说清：`certbot` 是本体；`python3-certbot-nginx` 是 nginx 插件——它会读你的 nginx 配置、自动改写、自动 reload。没有它，certbot 只能签出证书然后把 nginx 的活留给你手工做。装 certbot 时，系统还会顺手装上自动续期的 systemd timer，6.5 节专门讲它。

### 6.3.2 一条命令完成签发

```bash
certbot --nginx -d book.example.com
```

`-d` 指定要给哪个域名办证；`--nginx` 表示「用 nginx 插件完成验证与部署」。首次运行有几步交互，示例输出（你的环境会略有不同）：

```text
Saving debug log to /var/log/letsencrypt/letsencrypt.log
Enter email address (used for vital renewal and security notices)
 (Enter 'c' to cancel): admin@example.com
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.5-February-24-2025.pdf.
You must agree in order to register with the ACME server. Do you agree?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(A)gree/(C)ancel: A
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Account registered.
Requesting a certificate for book.example.com

Successfully received certificate.
Certificate is scheduled for renewal at ... (expires on 2027-03-15)
Deploying certificate
Successfully deployed certificate for book.example.com to /etc/nginx/sites-available/book.conf
Congratulations! You have successfully enabled HTTPS on
https://book.example.com
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读这份输出：

- **email**：CA 用于到期提醒与安全通知的邮箱——填一个你真的会看的。这是「多一条提醒渠道」的第一条（6.6 节还会加两条）；
- **条款同意**：首次注册 CA 账号时的一次性问答，输 `A`；
- **Requesting a certificate**：6.2 的挑战-响应正在后台真实发生——CA 正从公网访问你的 80 端口取应答；
- **Successfully received certificate ... (expires on 2027-03-15)**：证书到手，注意到期日正好是签发日 + 90 天；
- **Deploying certificate ... to /etc/nginx/sites-available/book.conf**：nginx 插件开始干活——自动改写你的站点配置并 reload；
- **Congratulations**：官方宣告 HTTPS 就绪。

这背后 `certbot --nginx` 一条命令自动完成了三件事，也是它比「只签证书」的 `--certonly` 好用的地方：

1. **验证期改配置**：把挑战应答临时挂到站点的 /.well-known/acme-challenge/ 路径下，CA 验完即恢复；
2. **签发与装链**：证书写入 /etc/letsencrypt/live/book.example.com/（下一小节看目录），证书链一次配齐；
3. **改写 nginx**：新增 443 的 server 块、`ssl_certificate` 指向证书，并把 80 端口的请求 301 跳转到 HTTPS（跳转的细读在 6.7 节）。

### 6.3.3 磁盘上多了什么：/etc/letsencrypt 四件套

```bash
ls /etc/letsencrypt/
```

真机输出（book 实测，安装后、签发前）：

```text
cli.ini
```

这台机器还没签发过证书，/etc/letsencrypt 里只有一份 cli.ini；等第一次签发后，这里才会长出五个目录，各管一摊（第 15 章签发后再回来对照）：

```text
/etc/letsencrypt/
├── accounts/       # 在 CA 处注册的账号密钥（续期时证明「还是那个客户」）
├── archive/        # 每一版证书的本体，按序号存档（cert1.pem、cert2.pem……）
├── live/           # 符号链接目录，永远指向最新一版——nginx 配置用的是它
├── renewal/        # 每张证书的续期配置（book.example.com.conf）
└── renewal-hooks/  # 续期前 / 后 / 成功时要执行的钩子脚本
```

live/book.example.com/ 下有四个符号链接文件，关系必须记死（6.8 节排查全靠它们）：

- `cert.pem`：只含你的叶子证书——**单独用它 = 证书链不完整**；
- `chain.pem`：只含中间证书链；
- `fullchain.pem`：叶子 + 中间拼好的一条完整链——**nginx 的 ssl_certificate 应指向它**；
- `privkey.pem`：私钥（第 5 章讲过：私钥就是站点的身份本体）。

> **警告**：privkey.pem 是站点的「身份证原件」。它一旦泄露，攻击者可以冒充你的网站、解密握手流量、给用户钓鱼。不要把它提交进 git、不要贴进聊天群、不要拷到任何公共目录。certbot 已把权限设为 600，别手贱放宽——这一点和卷 1 第 6 章的权限模型是同一个思想：能窄则窄。

### 6.3.4 验证：让 curl 和浏览器说话

```bash
curl -I https://book.example.com
```

示例输出（你的环境会略有不同）：

```text
HTTP/2 200
server: nginx
date: Tue, 15 Dec 2026 08:00:00 GMT
content-type: text/html
last-modified: Mon, 14 Dec 2026 11:20:00 GMT
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

怎么读：`HTTP/2`——HTTPS 环境下普遍启用的协议版本（对比第 4 章讲过的 HTTP/1.1）；`200`——站点正常。再用浏览器打开，地址栏出现锁图标，点开能查看颁发机构（Let's Encrypt）与到期日期。卷 1 第 17 章 17.17 节在云电脑上彩排过这份配置，本节就是它的「正式落地版」。

> **SRE 贴士**：签发成功的当下，把输出里 expires on 那个日期抄进运维手册——不是要你人肉记着续期（那是 timer 的事），而是 6.6 节配监控时要拿它做基准。生产 vs 实验室的差别在这里很典型：实验室里签一张证书玩玩就完；生产上，**签发只是起点，续期与监控才是日常**。

### 6.3.5 回头看：certbot 把 nginx 改成了什么样

签发完回头看一眼站点配置文件，原 80 端口的 server 块旁边多出一个 443 的 server 块，骨架如下（示例，节选）：

```nginx
server {
    listen 443 ssl;
    server_name book.example.com;

    ssl_certificate /etc/letsencrypt/live/book.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/book.example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # 你原有的 root、location 等站点配置，原样保留
}
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐项读：

- `listen 443 ssl`：开启 TLS 的监听（443 是 HTTPS 的默认端口，第 5 章讲过）；
- `ssl_certificate` 指向 **fullchain.pem**——6.8 节证书链排查的伏笔就埋在这一行：链发全没有，看它指的是谁；
- `include options-ssl-nginx.conf`：certbot 维护的 TLS 参数集（协议版本、加密套件），把「禁用老协议」这类第 5 章讲过的安全基线一次性配齐；
- `ssl_dhparam`：Diffie-Hellman 密钥交换参数文件——握手时协商对称密钥要用的「公共考题」。

你的站点本体（root、location、健康检查之类）certbot 一概不动——它只加 SSL 相关的行。这份「只加不改」的克制，正是生产上敢放心用它的重要原因。

<br />

## 6.4 云电脑彩排轨：先把流程练熟

**这一节解决什么问题：手头暂时没有 VPS 和域名，能不能先在 InstaBox 云电脑上把 certbot 玩起来？**

可以，但必须先说清边界——哪些能练、哪些练不了：

云电脑有两个硬限制（卷 1 第 17 章都见过）：

1. **端口**：平台端口发布限 1024-65535，80/443 这两个特权端口发布不出去。而 HTTP-01 要求 CA 从**公网**访问你的 80 端口取挑战应答——这一步在云电脑上永远走不通；
2. **域名**：没有自有域名。book.local 这类内网别名，Let's Encrypt 一律不签（卷 1 第 17 章 17.17 节警告过）。

所以在云电脑上，真实目标是八个字：**流程与配置完全一致**。装包、看 timer、dry-run 演练、钩子目录结构——全部可以真实敲出来；唯独「真实签发」这一步留给第 15 章综合实战的 VPS。

在云电脑上（`root@book:~#`）装起来：

```bash
apt update && apt install -y certbot
certbot --version
```

真机输出（book 实测）：

```text
certbot 4.0.0
```

再看这台机器上有没有已管理的证书：

```bash
certbot certificates
```

真机输出（book 实测）：

```text
Saving debug log to /var/log/letsencrypt/letsencrypt.log

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
No certificates found.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

「No certificates found.」正是预期——这台机器没有公网域名，签不了，但客户端已经就位。到了第 15 章在 VPS 上签发时，除「域名解析 + 80 端口可达」两个前提外，其余每一步你都已练过：装包的姿势、看 timer 的姿势、演练续期的姿势，一模一样。

> **SRE 贴士**：没有生产资源时，正确姿势是「能练的部分练满，练不了的部分写进 checklist」，而不是「等有了 VPS 再学」。云电脑负责流程肌肉记忆，VPS 负责真实生效——双轨并进，到了第 15 章就是复习，不是初学。

<br />

## 6.5 自动续期：让证书永不过期

**这一节解决什么问题：证书 90 天一换，靠人记日期必翻车——怎么让续期像呼吸一样自动发生？**

### 6.5.1 certbot.timer：装完那一刻它就在值班

装 certbot 时，Debian 顺手装好了一个 systemd timer（systemd 定时任务的体例与逐列读法，见卷 1 第 15 章——timer 相比 cron 的两大独门优势「错过补跑」「统一审视」马上都要用到）。验证它在值班：

```bash
systemctl list-timers --all --no-pager | grep -i certbot
```

真机输出（book 实测）：

```text
Tue 2026-12-15 21:11:22 UTC      10h -                                      - certbot.timer                certbot.service
```

一行读法沿用卷 1 第 15 章图 15-1 的六列拆解：NEXT 是下次触发时刻，LEFT 是还剩多久，UNIT 是 certbot.timer，它到点拉起的是 certbot.service。这个 service 里其实只有一条命令：`certbot -q renew`——安静地（-q）检查本机所有证书，**只续期 30 天内要到期的**，没到窗口期的直接跳过。所以每天跑两次，绝大多数时候什么都不做，临期才动手。

想看它的排班定义：

```bash
systemctl cat certbot.timer
```

真机输出（book 实测）：

```ini
# /usr/lib/systemd/system/certbot.timer
[Unit]
Description=Run certbot twice daily

[Timer]
OnCalendar=*-*-* 00,12:00:00
RandomizedDelaySec=43200
Persistent=true

[Install]
WantedBy=timers.target
```

逐行读：

- `OnCalendar=*-*-* 00,12:00:00`：每天 0 点与 12 点各触发一次（`00,12` 是「这两个时刻都来一遍」的列表写法，卷 1 第 15 章的 OnCalendar 速查表里见过同类）；
- `RandomizedDelaySec=43200`：再叠加 0～12 小时的随机延迟——全球几百万台机器不同时涌向 CA，这是协议礼貌，也是负载均衡；
- `Persistent=true`：机器宕机错过的时间点，开机后补跑——timer 对 cron 的经典优势，在证书这个「绝不能漏」的场景里正好是刚需。

大多数日子，certbot.service 的日志（回扣卷 1 第 13 章的 `journalctl -u` 体例）只有一两行——timer 到点、检查一圈、没到续期窗口、安静退出。6.10.3 节排查续期失败时，`journalctl -u certbot.service` 就是第一现场。

### 6.5.2 certbot renew --dry-run：不真签发，把续期全程走一遍

「timer 在跑」不等于「续期能成」。验证续期链路的标准动作是演练：

```bash
certbot renew --dry-run
```

真机输出（book 实测，尚无证书时）：

```text
Saving debug log to /var/log/letsencrypt/letsencrypt.log

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
No simulated renewals were attempted.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
```

`--dry-run` 把真实验证流程打到一个「演练 CA」（staging 测试环境）上完整走一遍：读续期配置、跑挑战-响应、执行钩子，全是真的，唯独不发真证书、不占正式签发配额。而这台机器还没有任何证书，certbot 翻遍续期配置目录一无所获，于是回执是 `No simulated renewals were attempted.`——「没有可演练的续期项」。这是**正常回执而非报错**：演练机制已就位，只是暂时无证书可练。等第 15 章在 VPS 上签出证书，这里会变成逐域名的 simulated 续期走账、以成功宣告收尾——那才是「自动续期链路健康」的体检报告。建议节奏：**每次改动 nginx 配置、迁移证书、更换 DNS 之后，都重跑一次**——6.10 节会再见到它。

### 6.5.3 续期之后：reload 钩子

一个容易漏的细节：certbot 续期换上了新证书文件，但 nginx 仍加载着旧文件内容，不 reload 就「续了等于没续」。谁负责通知 nginx？**钩子（hook）**——certbot 在续期生命周期的特定时点自动执行的脚本，放在 /etc/letsencrypt/renewal-hooks/ 的三个子目录里：

- `pre/`：续期前执行（如暂停占端口的服务）；
- `post/`：续期流程结束后执行（如重新拉起服务）；
- `deploy/`：**每张证书续期成功后**执行——放 reload 命令的常用位置。

`--nginx` 插件部署证书时，通常已把 reload 逻辑写进续期配置；若你用 `--certonly` 手工签发，就自己补一个标准钩子：

```bash
printf '#!/bin/sh\nsystemctl reload nginx\n' > /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

钩子是否真的会执行？--dry-run 会连钩子一起跑——又一个「演练演练链路」的理由。

> **警告**：只装 certbot、从不验证续期，等于没装。真实故障形态是这样的：签发当天一切正常，90 天里某天 80 端口被人占了、防火墙改了、DNS 挪了，timer 每天悄悄失败而无人看日志，到期瞬间全站挂锁。防御动作就两条：新证书签发当天跑 `certbot renew --dry-run`；此后每次重大变更后重跑一次。

<br />

## 6.6 到期监控：自动化也要有保底

**这一节解决什么问题：自动续期已经配好，还需要人工监控吗？——需要。自动化是第一道防线，监控是最后一道。**

思路一句话：把「证书还剩几天」变成一个可采集的指标，低于阈值就告警（例如剩 30 天提醒、14 天升级、7 天红色告警）。本机随手可查的一条命令：

```bash
openssl x509 -enddate -noout -in /etc/letsencrypt/live/book.example.com/fullchain.pem
```

示例输出（你的环境会略有不同）：

```text
notAfter=Mar 15 08:00:00 2027 GMT
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

`notAfter` 就是失效时刻。更进一步，从**外部**视角也能把到期日问出来——一条 openssl 组合拳：`openssl s_client -connect book.example.com:443 2>/dev/null | openssl x509 -noout -enddate`（6.8 节的握手模拟器，接上本节的读日期），不登服务器、隔着公网就能查。定期从外部探测整条链路，还能顺带发现「续期成功了却忘了部署」这类问题；把剩余天数做成告警规则的完整方案，见本卷第 14 章（可用性监控）。证书过期是运维事故里最冤的一种：完全可防、手段纯低级、还总发生在周末——因为它坏的阈值不是流量、不是磁盘，而是一个日历日。

> **SRE 贴士**：到期忘续的代价是全站红色警告页，用户看到的是「不安全」，信任掉得比宕机还快。宁可三条渠道同时提醒（timer 失败日志、第 14 章的到期天数告警、CA 发到你邮箱的到期邮件），也别把宝押在单一环节上——备份有 3-2-1 原则，告警同理。

<br />

## 6.7 强制 HTTPS：301 跳转与 HSTS

**这一节解决什么问题：证书装好了，但用户仍可能敲 http:// 明文进来——怎么把所有流量都引到加密通道？**

### 6.7.1 certbot 帮你写好的 301

6.3.2 里 certbot 交互时省略了一段：它会问「HTTP 请求要不要自动跳转 HTTPS」（No redirect / Redirect 二选一）。选 Redirect 后，你的站点配置里多出一个 80 端口的跳转 server 块，形如：

```nginx
server {
    if ($host = book.example.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name book.example.com;
    return 404; # managed by Certbot
}
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐项读：

- `return 301 https://$host$request_uri;`：**301（Moved Permanently，永久重定向）**——第 4 章讲过它与 302（临时）的区别：301 是「永久搬家」，浏览器会记住，以后直接走 HTTPS；`$host$request_uri` 把域名与原路径原样带过去，用户无感；
- 卷 1 第 17 章 17.17 节手写的版本（直接在 80 的 server 块里 `return 301 https://$host$request_uri;`）与此殊途同归——certbot 只是替你把这套配置标准化了，并打上 `# managed by Certbot` 的管理标记，方便它日后续期时识别与更新。

验证跳转真的生效：

```bash
curl -I http://book.example.com
```

示例输出（你的环境会略有不同）：

```text
HTTP/1.1 301 Moved Permanently
Server: nginx
Location: https://book.example.com/
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

`Location` 头就是「新地址」——浏览器收到 301 后，自动向它重新发起请求。至此，明文入口只剩一个作用：把人送到加密通道去。

### 6.7.2 HSTS：先跳转稳了，再上

**HSTS（HTTP Strict Transport Security，HTTP 严格传输安全）**——服务器通过一个响应头告诉浏览器：「未来 N 天内访问本域名必须走 HTTPS，连第一次 301 都不必问」。配置只有一行（加在 443 的 server 块）：

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

它堵的是 301 方案的残余缝隙：**301 之前的那一跳仍是明文 HTTP**，中间人理论上可以拦下第一次明文请求（SSL 剥离攻击）；HSTS 让浏览器记住强制策略，此后连明文请求都不发。

但必须带一句告诫：**HSTS 是单向门**。浏览器记住了「一年内强制 HTTPS」，如果哪天你的证书续期断了、HTTPS 挂了，访客连「临时降回 HTTP 应急」的退路都没有——整站直接打不开。所以生产节奏是：301 跳转先稳定运行数周（续期演练通过、到期监控上线），确认无死角，再上 HSTS，且 max-age 从小值起步逐步调大。

> **SRE 贴士**：HSTS 的正确打开姿势是「灰阶推进」：先 max-age=604800（一周）观察，稳定后 2592000（一个月），最后 31536000（一年）。每推进一步，都用 `certbot renew --dry-run` 确认续期链路是绿的——单向门一旦关上，就只有加密通道这一条路可走。

<br />

## 6.8 证书链不完整：桌面正常、手机报错

**这一节解决什么问题：证书在电脑浏览器上一切正常，手机或某些老客户端却报「证书不受信任」——十有八九是服务器把证书链发漏了。**

先回忆第 5 章的信任链：根证书（浏览器出厂内置）→ 中间证书（Let's Encrypt 的签发实体）→ 你的叶子证书。验证是一场「接力赛」：客户端拿着你出示的证书向上找，接上内置的根才肯放行。

问题出在握手上：服务器必须出示**整条链**（叶子 + 中间）。只发叶子证书，那些自己没有缓存中间证书的客户端（手机、Java 应用、部分老 OpenSSL）接力断在半路——验证失败。桌面浏览器通常正常，是因为它们平时缓存了中间证书、或会主动去下载，把坑盖住了。这也是这类故障「部分用户报错、多数用户无感」的原因，最容易被误判成「用户手机坏了」。

```mermaid
flowchart LR
    R["根证书<br/>（浏览器出厂内置）"] -->|"签发"| I["中间证书<br/>Let's Encrypt"]
    I -->|"签发"| L["叶子证书<br/>book.example.com"]
    L -->|"握手时必须连中间证书一起出示<br/>即 fullchain.pem"| B["客户端逐级验证"]
```

定位工具是 openssl 的握手模拟器，`-verify_return_error` 让它以最严格模式验证（验证失败即非零退出，可写进脚本）：

```bash
openssl s_client -connect book.example.com:443 -servername book.example.com -verify_return_error
```

示例输出（你的环境会略有不同）：

```text
CONNECTED(00000003)
depth=2 C=US, O=Internet Security Research Group, CN=ISRG Root X1
verify return:1
depth=1 C=US, O=Let's Encrypt, CN=E5
verify return:1
depth=0 CN=book.example.com
verify return:1
---
Certificate chain
 0 s:CN=book.example.com
   i:C=US, O=Let's Encrypt, CN=E5
 1 s:C=US, O=Let's Encrypt, CN=E5
   i:C=US, O=Internet Security Research Group, CN=ISRG Root X1
---
Verify return code: 0 (ok)
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：

- `depth=2/1/0`：接力赛的每一级——2 是根、1 是中间、0 是你的叶子；每级一行 `verify return:1` 表示该级验过；
- **Certificate chain 段是重点**：它列出服务器这次握手**实际出示**了几张证书。健康状态是两条（0 叶子 + 1 中间）；如果只有 0 一条，链发漏了——手机报错的元凶当场抓获；
- `Verify return code: 0 (ok)`：openssl 的终审结论。链不全时这里会报 20（unable to get local issuer certificate）之类的错误码。

修复动作一行：把 `ssl_certificate` 指向的文件从 cert.pem 换成 fullchain.pem。用 `certbot --nginx` 部署的机器默认就是 fullchain.pem，所以「一条龙」部署很少踩这个坑；手写证书配置、或从别处拷证书时才容易踩。回头看 6.3.3 的四个文件，现在可以彻底说死：cert.pem 是叶子、chain.pem 是中间链、**fullchain.pem = 叶子 + 中间链**，nginx 永远用 fullchain。

> **SRE 贴士**：排查「部分用户报证书错误」的标准姿势：先在服务器上跑 openssl s_client 数一数 Certificate chain 有几条，再换一台从没访问过该站的设备（比如切到手机流量的手机）复现。两条线索都指向「链不全」，改一行配置收工。

<br />

## 6.9 通配符证书与 DNS-01（进阶一眼）

**这一节解决什么问题：一台 nginx 伺候十几个子域名（a.example.com、b.example.com……），一张张签太累——能一张证书全包吗？**

能。**通配符证书（wildcard certificate）**——形如 `*.example.com`，一张覆盖同一级全部子域名。而它的签发必须走 6.2 对照表里的 DNS-01：CA 不去访问你的 Web 服务，而是查询 DNS 里 `_acme-challenge.example.com` 的 TXT 记录——相当于快递员不去按你家门铃，而是去「门牌登记处」核对一条只有户主才写得进去的备注，你能写进去，就证明你对该域名的所有权是完整的（含通配的权力）。

实操依赖 DNS 服务商的 API 插件（如 certbot-dns-cloudflare 等社区插件）：在服务商后台生成一个**仅允许修改 DNS 记录**的 API 令牌，交给 certbot，由它自动完成「加 TXT 记录 → 等 CA 查询 → 删记录」的全套动作，命令形如（示例）：

```bash
certbot certonly --dns-cloudflare \
  --dns-cloudflare-credentials /root/.secrets/cloudflare.ini \
  -d "example.com" -d "*.example.com"
```

本节一段带过的原因：各家 DNS 服务商的插件与令牌申请流程差异较大，不值得在主线里展开；等第 8 章你的 nginx 真的开始同时伺候多个站点时再回头配不迟。现在记牢两个判断：通配符必须 DNS-01；DNS-01 的本质是「把改 DNS 的权限交给 certbot」——API 令牌权限要收到最小，令牌文件同样不进 git（与 privkey.pem 同级的待遇）。

<br />

## 6.10 吊销、迁移与常见坑

**这一节解决什么问题：证书的生命周期不止「签发 → 续期」——私钥可能泄露要吊销，服务器要搬迁要迁移；另外，续期失败最常见的三个原因是什么？**

### 6.10.1 吊销：把证书拉进黑名单

**吊销（revoke）**——主动作废一张证书：CA 把它登记进黑名单，客户端可通过 CRL（证书吊销列表）或 OCSP（在线证书状态检查）机制查到「此证已废」。什么时候用：怀疑 privkey.pem 泄露、服务器被入侵、域名易主。命令：

```bash
certbot revoke --cert-path /etc/letsencrypt/live/book.example.com/cert.pem
```

吊销不产生新证书，所以顺序有讲究：**先签发新证书、确认站点已切换成功，再吊销旧的**——反过来的话，服务要裸奔一段时间。吊销后 certbot 会询问是否顺带删除本地证书目录，确认新链路无恙再执行删除。

### 6.10.2 换服务器：/etc/letsencrypt 目录整体搬

VPS 到期换机器，证书不必重签——证书本身不绑机器，续期靠 accounts/ 里的账号密钥。做法是把 /etc/letsencrypt 整目录打包带走。旧机器打包：

```bash
tar -czf letsencrypt-backup.tar.gz -C /etc letsencrypt
```

传到新机器（scp 或 rsync，增量同步见卷 1 第 16 章 16.3.3）：

```bash
scp letsencrypt-backup.tar.gz root@新机器IP:/root/
```

新机器三步：装 certbot 与对应插件（6.3.1，续期配置里写明用的是 nginx 插件）→ 解包归位 → 验证：

```bash
tar -xzf letsencrypt-backup.tar.gz -C /etc
certbot renew --dry-run
```

`--dry-run` 绿了才算搬完整——它证明 accounts/（账号）、renewal/（续期配置）、renewal-hooks/（钩子）全部就位。nginx 配置里证书路径沿用 live/ 符号链接，原样生效；搬家当天记得确认 6.6 节的到期监控已指向新机器。

两个搬家注意：其一，解包后核对权限——`ls -l /etc/letsencrypt/live/book.example.com/`，privkey.pem 必须仍是 600，归档传输过程把它变宽了就是新事故；其二，旧机器别急着销毁，先让新机器正常续期一个周期再说——退路永远比速度重要。

### 6.10.3 续期失败三高发原因

timer 明明每天在跑，为什么还是有证书到期了？九成的失败来自下面三个坑：

| 原因 | 典型现象 | 排查 | 解法 |
| --- | --- | --- | --- |
| 80 端口被占 | 续期日志报 binding to port 80 / timeout | `ss -tlnp \| grep :80` 看谁在占；`journalctl -u certbot.service` 看报错 | 让 nginx 正常监听 80（HTTP-01 靠它）；或改走 --webroot / DNS-01 |
| 防火墙挡了 CA | 续期报 timeout，本机 curl 却正常 | 从外部网络 `curl -I http://book.example.com` | ufw 放行 80/tcp（卷 1 第 16 章）；云厂商安全组是另一层，两层都要查 |
| 解析未生效 / 指向变了 | 续期报 DNS problem / invalid response | `dig +short book.example.com` 对照本机公网 IP | 等 TTL 过期；修正 A 记录（本卷第 3 章） |

读表的姿势：先 `journalctl -u certbot.service` 找到报错行，再回表对号入座。三个坑的共同点是：**签发那天都正常，之后环境变了，续期才挂**——这正是 6.5.2 反复强调「重大变更后重跑 --dry-run」的原因。

> **警告**：到期忘续 = 全站红色警告页（浏览器大字「您的连接不是私密连接」），用户流失比宕机更快，而且它专挑节假日发作。请把证书告警接到三条互相独立的渠道：timer 失败的日志监控、第 14 章的到期天数告警、Let's Encrypt 的到期提醒邮件——三条里坏一条，还有两条兜底。

<br />

## 本章小结

- Let's Encrypt 是免费、自动化、90 天有效期的互联网公益 CA；90 天短有效期是特性——像牛奶短保质期逼出「自动补货」，它倒逼全行业自动化续期。
- ACME 挑战-响应：CA 往你的域名「投暗号」，你能展示就证明控制权。HTTP-01 验 80 端口 Web 服务，适合单机入门；DNS-01 验 DNS 记录，是通配符与多机场景的唯一选择。
- 签发主线三件套：`apt install certbot python3-certbot-nginx` → `certbot --nginx -d book.example.com` → `curl -I https://` 验证。一条命令自动完成：挂应答、签证书、装链、改 nginx、配 301。
- /etc/letsencrypt 四件套：live/（符号链接，nginx 用它）+ archive/（历史版本）+ renewal/（续期配置）+ renewal-hooks/（钩子）。nginx 的 ssl_certificate 永远指 fullchain.pem，不是 cert.pem。
- 自动续期零配置：certbot.timer 每天两次尝试、只续 30 天内临期的证书、Persistent=true 错过补跑；验收靠 `certbot renew --dry-run`，续期后 reload 靠 deploy 钩子。
- 监控兜底：openssl x509 -enddate 随手查到期日；「剩余天数」阈值告警的完整方案见本卷第 14 章。
- 链不全 = 桌面正常、手机报错；openssl s_client 看 Certificate chain 条数即可定位；修复 = 换 fullchain.pem。
- 强制 HTTPS：301 跳转（第 4 章的「永久搬家」）先行，HSTS 是单向门，等跳转稳定数周后再灰阶上线。
- 迁移 = /etc/letsencrypt 整目录打包搬 + 新机 --dry-run 验证；吊销 = 先签新再废旧；续期失败三高发 = 80 被占、防火墙/安全组、解析未生效。

## 动手练习

1. （动手）在你的云电脑上完成彩排轨：安装 certbot，用 `certbot --version` 确认客户端就位；然后 `systemctl list-timers --all | grep -i certbot` 找到随包新出现的 certbot.timer，用 `systemctl cat certbot.timer` 读它的排班定义，用自己的话说出它每天大约什么时候会触发、为什么两次触发时刻不完全固定。
2. （概念）对照 6.2 的表格说清：为什么给 `*.example.com` 签通配符证书必须用 DNS-01、HTTP-01 就是办不到？（提示：HTTP-01 的挑战 URL 长什么样？`*.example.com` 通配的是「任意子域名」，它对应的 HTTP 验证地址应该是哪个？）
3. （思考）同事说：「咱们的证书 3 月到期，3 月初人工续一下就行。」请用本章的语言（90 天特性、timer、--dry-run、钩子、监控兜底）写出三条说服他改成自动化的理由，并附一份落地清单（至少包含：timer 验证、dry-run 演练、deploy 钩子、第 14 章告警接入）。
