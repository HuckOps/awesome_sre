---
title: "附录 A 卷2 命令速查表"
sidebarTitle: "附录 A 命令速查表"
---

# 附录 A 卷2 命令速查表

> 卷2 正文把网络与服务从原理讲到实战，这份表只做一件事：**把它们压成一页一行的词典**。体例与卷1 附录 A 完全一致——每节标「覆盖第几章」，每条三列：命令是什么、一句话说清它干什么、最常用的参数长什么样。参数只收正文讲过、生产也高频的；拿不准的组合回到对应章节看完整讲解，或先用 `命令 --help` 问机器自己。

> 两类读者两种用法：忘了参数的，按节名直接查表；第一次做网络运维、不知道一条链路该查什么顺序的，每节开头那句「起手式」和节末的组合块就是路线图。表里的命令都能独立成立，但排障时它们是一条链——链怎么连，见卷2 附录 B。

> **警告**：表里的 `chronyc makestep`（硬跳对时）、`ssh-keygen -R`（删主机指纹）、`logrotate -f`（强制轮转）、`resolvectl flush-caches`（清 DNS 缓存）都属于「知道自己在干什么才许敲」的命令——生效快、影响面广，有的不可逆。生产机上敲之前，先想清楚受影响的还有谁。

> **SRE 贴士**：网络命令的用法在本附录，出事时「先敲哪一条」在卷2 附录 B《网络排障 50 坑》。两张表配合用：按 B 找思路，按 A 找命令，别背。

## A.1 网络探测

覆盖卷2 第 1、2 章。怀疑「网不通」时的固定起手式：地址对不对 → 路由怎么走 → 链路丢不丢 → 端口开没开 → 应用答不答。表的顺序就是链路顺序，从内核地址一路到应用响应；倒着查（先 curl 后 ping）是新手最常见的绕远路。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `ip -br addr` | 一行一块网卡看地址，确认「我是谁」 | `ip -br addr`（卷1 第 12 章已收，起手必跑） |
| `ip route` | 看路由表与默认网关，确认「出口在哪」 | `ip route`（`default via 172.16.0.1` 那行就是门） |
| `ip route get 203.0.113.10` | 问内核：去这个 IP 会从哪个口、哪个网关走 | `ip route get 203.0.113.10`（排「走错口」神器；IP 为文档保留段示例） |
| `ping -c 4 host` | 测链路通不通（ICMP 回声） | `ping -c 4 baidu.com`（-c 限次数，别没完没了） |
| `ping -s 1400 host` | 用大包探 MTU：小包通、大包丢多半是它 | `ping -c 4 -s 1400 baidu.com`（-M do 禁分片更准，见第 1 章） |
| `ping -i 0.3 -c 20 host` | 高频连发观察抖动，抓「时通时断」 | `ping -i 0.3 -c 20 baidu.com`（间隔小于 0.2s 需 root） |
| `mtr host` | 实时刷新每一跳的丢包与延迟 | `mtr baidu.com`（界面内按 q 退出） |
| `mtr -rw -c 20 host` | 报告模式跑 20 轮出文本报告，可留档截图 | `mtr -rw -c 20 baidu.com > mtr.txt` |
| `traceroute -n host` | 看去程每一跳，-n 免反向解析更快 | `traceroute -n baidu.com` |
| `traceroute -T -p 443 host` | TCP 版路径探测，专治禁 ICMP 的链路 | `traceroute -T -p 443 book.example.com`（-T 需 root） |
| `tracepath host` | 免 root 的路径探测，顺带报沿途 MTU | `tracepath baidu.com`（Debian 自带） |
| `ss -tulnp` | 全监听端口 + 进程，服务起没起一眼定位 | `ss -tulnp`（-t TCP、-u UDP、-l 监听、-n 数字、-p 进程） |
| `ss -ltn` | 只看 TCP 监听、全数字，脚本里最快 | `ss -ltn`（`Local Address:Port` 列就是开放面） |
| `ss -tn` | 看 TCP 连接状态（不带 -l，看的是连接不是监听） | `ss -tn`（`ESTAB` 行就是活连接） |
| `ss -tnp state established` | 已建立连接带进程名，查「谁在连」 | `ss -tnp state established` |
| `ss -s` | 连接总量统计，TIME_WAIT 多不多一眼见 | `ss -s`（重点看 `timewait` 计数） |
| `nc -zv host 22` | 只测端口开不开，三秒出结论 | `nc -zv -w 3 203.0.113.10 22`（-w 超时秒数；IP 为示例） |
| `nc -l 8080` | 临时起个监听，测防火墙与转发通不通 | `nc -l 8080`（另开终端 `nc 127.0.0.1 8080` 对打） |
| `nc -zv -u host 53` | UDP 探测（UDP 无连接，结论只作初判） | `nc -zv -u -w 3 203.0.113.10 53`（IP 为示例） |
| `tcpdump -i eth0` | 指定网卡抓包，最底层的证据 | `tcpdump -i eth0`（不退出按 Ctrl-C） |
| `tcpdump -i eth0 -n port 443` | 加过滤条件抓包，-n 免域名解析 | `tcpdump -i eth0 -n host 203.0.113.10 and port 443` |
| `tcpdump -i eth0 -c 100 -w d.pcap` | 限 100 包存成文件，拿回 Wireshark 慢慢看 | `tcpdump -i eth0 -c 100 -w /tmp/d.pcap` |
| `tcpdump -i any -n port 53` | 抓所有接口（docker0、veth 全进画面） | `tcpdump -i any -n port 53` |
| `curl -I URL` | 只要响应头：状态码、Server、跳转目标 | `curl -I https://book.example.com`（-L 跟跳转） |
| `curl -v URL` | 全过程细节：解析、TLS、请求与响应头 | `curl -v https://book.example.com`（`>` 是发出、`<` 是收到） |
| `curl -w "模板" URL` | 按模板吐计时与状态码，探测脚本主力 | 见下方计时模板 |

curl 计时模板（单引号包住，防止 shell 吃掉 `%{}` 与 `\n`）：

```bash
curl -s -o /dev/null -w 'dns=%{time_namelookup}s  tcp=%{time_connect}s  tls=%{time_appconnect}s  ttfb=%{time_starttransfer}s  total=%{time_total}s  code=%{http_code}\n' \
  https://book.example.com/
```

> 六个指标把一次请求拆成五段：dns 查名字、tcp 三次握手、tls 加密握手、ttfb 等首字节、total 全程；哪段大就治哪段。参数详解见第 2 章。

登上陌生机器的「探测五连」，从下到上一口气走完：

```bash
ip -br addr && ip route            # ① 我是谁、出口在哪
ping -c 4 172.16.0.1               # ② 网关通不通（示例网关）
ping -c 4 baidu.com                # ③ 外网通不通（顺便验 DNS）
nc -zv -w 3 203.0.113.10 22        # ④ 对端端口开没开（IP 为示例）
curl -I https://book.example.com   # ⑤ 应用层答不答（示例域名）
```

> 五连各管一层，哪一跳断了就停下来细查哪一层——这个「分层收窄」的思路，就是卷2 第 2 章排障法的全部骨架。

详见卷2 第 1 章、第 2 章。

## A.2 DNS

覆盖卷2 第 3 章。域名的问题先分两边：**解析出了什么**（dig）与**本机在问谁**（resolv.conf / resolved）。优先级记住一条链：hosts 抢答 → resolved 缓存 → 上游 DNS → 权威服务器，任何一层都可能给你「过期的答案」。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `dig example.com +short` | 只要答案行，脚本里最好用 | `dig book.example.com +short` |
| `dig example.com` | 完整查询：问题、答案、权威、附加四段 + 实际问的服务器 | `dig book.example.com`（最后一行 `SERVER` 告诉你问了谁） |
| `dig @223.5.5.5 example.com` | 指定 DNS 服务器去问，交叉验证 | `dig @223.5.5.5 book.example.com +short`（换 `1.1.1.1` 再对一遍） |
| `dig example.com MX` | 查邮件记录，收不到信先看它 | `dig example.com MX +short` |
| `dig example.com TXT` | 查 TXT：SPF、域名归属验证都在这 | `dig example.com TXT +short` |
| `dig example.com AAAA` | 查 IPv6 记录，IPv6 不通时 curl 卡半天的元凶 | `dig example.com AAAA +short`（空的也要看一眼） |
| `dig example.com NS` | 查这套记录由哪些 DNS 服务器管 | `dig example.com NS +short` |
| `dig +trace example.com` | 从根服务器一路问下来，看完整委托链 | `dig +trace book.example.com +short`（卡在哪一跳一目了然） |
| `dig -x 203.0.113.10` | 反向解析：IP 反查主机名 | `dig -x 203.0.113.10 +short`（IP 为示例） |
| `dig +noall +answer example.com` | 只留答案段，干净 | `dig +noall +answer book.example.com`（能看到 TTL 递减） |
| `getent hosts 域名` | 按系统顺序查（先 hosts 后 DNS），整机视角 | `getent hosts book.example.com`（卷1 第 12 章已收） |
| `host 域名` / `nslookup 域名` | 对照工具：更快，但信息没 dig 全 | `host book.example.com`（应急可用，认真排障回 dig） |
| `cat /etc/resolv.conf` | 看本机配置的 DNS 指向谁 | `cat /etc/resolv.conf`（被 resolved 托管时指 127.0.0.53） |
| `resolvectl status` | 看 resolved 在用哪套上游 DNS、哪些链路 | `resolvectl status`（按网卡分段显示） |
| `resolvectl flush-caches` | 清本机 DNS 缓存，换记录后立等可取 | `resolvectl flush-caches`（无输出即成功） |
| `resolvectl statistics` | 看缓存命中与次数，判断缓存是否作怪 | `resolvectl statistics` |

从本机视角完整走一遍解析链（排查「到底是谁说了算」）：

```bash
getent hosts book.example.com            # ① 系统最终采用的结果（含 hosts）
cat /etc/hosts                           # ② 有没有残留映射在抢答
dig book.example.com +short              # ③ 绕过 hosts，直接问 DNS
dig @223.5.5.5 book.example.com +short   # ④ 换公共 DNS 交叉验证
```

> ①②③④ 逐层收窄：getent 说了「整机最终听谁的」，hosts 告诉你有没有人在抢答，两台不同 DNS 各答一遍就知道是记录问题还是缓存问题。

> **SRE 贴士**：`dig` 的四段输出里，最容易被忽略的是最底下 `SERVER` 一行——它告诉你这次到底问了谁。同一个域名两台机器答案不同，先比这一行，再比 ANSWER 段，问题多半自己浮出来。

详见卷2 第 3 章。

## A.3 TLS 与证书

覆盖卷2 第 5、6 章。证书问题翻来覆去就两个词：**有效期**与**信任链**，这一节的命令全为它们服务。排查顺序一律先在线（s_client）再落地（x509）、最后验信任（verify），三步走完没结论，问题多半不在证书。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `openssl s_client -connect 域名:443` | 手动跑一次完整 TLS 握手，证书原样吐出 | `openssl s_client -connect book.example.com:443 -servername book.example.com`（-servername 带 SNI） |
| `openssl s_client -connect 域名:443 -brief` | 摘要模式：协议版本、套件、验证结果几行看完 | `openssl s_client -connect book.example.com:443 -brief`（末行 `Verification` 就是结论） |
| `openssl s_client -connect 域名:443 -tls1_2` | 钉住协议版本测握手，验证最低版本要求 | `openssl s_client -connect 域名:443 -tls1_2 -brief`（失败即不支持） |
| `s_client … \| openssl x509 -noout -enddate` | 不落地证书，一行取到期时间 | `openssl s_client -connect 域名:443 -servername 域名 2>/dev/null \| openssl x509 -noout -enddate` |
| `openssl x509 -in 证书 -text -noout` | 看证书全文：域名、有效期、签发者、SAN | `openssl x509 -in cert.pem -noout -text`（SAN 在 `Subject Alternative Name` 段） |
| `openssl x509 -in 证书 -noout -subject -issuer -enddate` | 只要主体、签发者、到期日三行 | `openssl x509 -in cert.pem -noout -subject -issuer -enddate` |
| `openssl x509 -in 证书 -noout -dates` | 只要起止两个日期（notBefore / notAfter） | `openssl x509 -in cert.pem -noout -dates`（报「未生效」先看 notBefore） |
| `openssl x509 -in 证书 -noout -serial -fingerprint -sha256` | 取序列号与指纹，对台账、比环境用 | `openssl x509 -in cert.pem -noout -serial -fingerprint -sha256` |
| `openssl verify -CAfile ca.crt cert.pem` | 校验信任链，链不全立刻报错 | `openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt fullchain.pem` |
| `openssl req -x509 -newkey … -subj "/CN=x"` | 一行自签证书（实验室、内网专用） | `openssl req -x509 -newkey rsa:2048 -nodes -days 365 -keyout key.pem -out cert.pem -subj "/CN=book.local"` |
| `update-ca-certificates` | 把自签根证书装进系统信任库 | 根证书改 .crt 放进 `/usr/local/share/ca-certificates/` 后执行 |
| `certbot certificates` | 列出本机已签证书与到期日 | `certbot certificates` |
| `certbot --nginx -d book.example.com` | 签发并自动改好 nginx 配置 | `certbot --nginx -d book.example.com`（要求 80 端口可达，示例域名） |
| `certbot renew --dry-run` | 彩排续期：全流程走一遍、不动真证书 | `certbot renew --dry-run` |
| `certbot renew --pre-hook "…" --post-hook "…"` | 续期前后挂钩子（standalone 模式让 80 端口） | `certbot renew --pre-hook "systemctl stop nginx" --post-hook "systemctl start nginx"`（示例） |
| `systemctl list-timers \| grep -i certbot` | 确认续期定时器真的在排班 | `systemctl list-timers --all \| grep -i certbot` |

证书排障三连（在线 → 看日期 → 验链）：

```bash
openssl s_client -connect book.example.com:443 -servername book.example.com -brief   # ① 在线握手看结论
openssl s_client -connect book.example.com:443 -servername book.example.com 2>/dev/null \
  | openssl x509 -noout -dates                                                       # ② 看起止日期
openssl verify -CAfile /etc/ssl/certs/ca-certificates.crt cert.pem                   # ③ 验信任链（本地文件演示）
```

> **SRE 贴士**：证书问题九成出在「时间」和「信任」两个词上：本机时间不对会报未生效/已过期，中间链没带上会「curl 过、浏览器报错」。把 `-checkend` 探测写进监控（见 A.9），比日历提醒靠谱。

> **警告**：`openssl req -x509` 自签的证书只能进实验室与内网——把它挂到公网域名上，所有访客都会看到「不受信任」的红页，还会传染出「点一下继续就好」的危险习惯。生产域名一律走 certbot 签正规证书（第 6 章）。

详见卷2 第 5 章、第 6 章。

## A.4 SSH

覆盖卷2 第 7 章。登录、传文件、三种转发、跳板——SSH 是 SRE 的传送门，密钥与 config 是门禁卡。~/.ssh/config 配好后，本节所有长命令都会变短。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `ssh user@host` | 远程登录 | `ssh bookuser@203.0.113.10`（IP 为示例） |
| `ssh user@host "df -h /"` | 远程跑一条命令，不进交互 shell | `ssh bookuser@host "df -h /"`（配合 for 循环即轻量巡检） |
| `ssh -o ConnectTimeout=5 user@host` | 5 秒连不上就放弃，脚本必加 | `ssh -o ConnectTimeout=5 bookuser@host`（防脚本卡死） |
| `ssh -p 2222 user@host` | 非默认端口登录 | `ssh -p 2222 bookuser@203.0.113.10` |
| `ssh -v user@host` | 排障模式，看卡在哪一步（-vvv 更细） | `ssh -v bookuser@host`（重点看 `Offering public key` 与 `Server accepts key`） |
| `ssh-keygen -t ed25519` | 生成密钥对，推荐 ed25519 | `ssh-keygen -t ed25519 -C "book@2026"`（-C 备注方便辨认） |
| `ssh-copy-id user@host` | 把公钥装进远端 authorized_keys | `ssh-copy-id bookuser@host` |
| `ssh-keygen -F host` | 查 known_hosts 里存的老指纹 | `ssh-keygen -F 203.0.113.10`（先核实，再决定删不删） |
| `ssh-keygen -R host` | 删掉旧指纹（重装/换机后才能再连） | `ssh-keygen -R 203.0.113.10` |
| `scp -P 2222 文件 user@host:/路径` | 上传文件（端口是大写 P） | `scp -P 22 app.log bookuser@host:/data/home/` |
| `scp -r 目录 user@host:/路径` | 递归传目录 | `scp -r site/ bookuser@host:/data/home/` |
| `sftp user@host` | 交互式传文件，挑挑拣拣时用（卷1 A.7 已收） | `sftp bookuser@host`（`get`/`put`/`ls` 三板斧） |
| `rsync -e ssh 源/ user@host:/路径/` | 断点续传、只传差异的大文件搬运 | `rsync -avz -e ssh site/ bookuser@host:/data/home/site/` |
| `ssh -L 8080:localhost:80 user@host` | 本地转发：访问本机 8080 = 访问远端的 80 | `ssh -L 8080:localhost:80 bookuser@host` |
| `ssh -R 9000:localhost:3000 user@host` | 远程转发：远端 9000 反向指回本机 3000 | `ssh -R 9000:localhost:3000 bookuser@host` |
| `ssh -D 1080 user@host` | 动态转发：本机起 SOCKS5 代理 | `ssh -D 1080 bookuser@host` |
| `ssh -N -f -L …` | 只转发不开 shell，丢进后台 | `ssh -N -f -L 8080:localhost:80 bookuser@host` |
| `ssh -C user@host` | 压缩传输，慢链路上传大文本有感 | `ssh -C bookuser@host`（scp/rsync 加 -C 同理） |
| `ssh -J jump@203.0.113.1 target@10.0.0.8` | ProxyJump 跳板：经公网机进内网机 | `ssh -J bookuser@203.0.113.1 bookuser@10.0.0.8`（地址均为示例） |
| `ssh -G host` | 打印该主机最终生效的完整配置，config 调试神器 | `ssh -G target`（验证 ~/.ssh/config 写对了没） |
| `ssh-keyscan host` | 拉取远端公钥，核对指纹用 | `ssh-keyscan 203.0.113.1` |

`~/.ssh/config` 模板块（跳板 + 目标 + 保活，按机器改）：

```ssh-config
# ~/.ssh/config —— 模板
Host jump
    # 跳板机：有公网 IP 的那台（示例地址）
    HostName 203.0.113.1
    User bookuser
    Port 22

Host target
    # 内网机：从跳板一跳直达，之后 ssh target 即可
    HostName 10.0.0.8
    User bookuser
    ProxyJump jump
    # 每 60 秒发心跳，防 NAT/防火墙掐断空闲连接
    ServerAliveInterval 60
```

config 配好前后对比（跳板场景）：

```bash
ssh -J bookuser@203.0.113.1 bookuser@10.0.0.8   # 没有 config：一长串（地址均为示例）
ssh target                                      # 有 config：两个字直达，端口转发同理
```

> **SRE 贴士**：改 `~/.ssh/config` 后先 `ssh -G target` 核对生效值再连；改 `/etc/ssh/sshd_config`（服务端）则必须保留已连着的会话，另开新连接验证通过再断旧会话——把自己锁在门外是 SSH 最高频的自伤事故。

详见卷2 第 7 章。

## A.5 nginx 反代与限流

覆盖卷2 第 8、9 章。反代三件事：**转给谁**（proxy_pass / upstream）、**带什么话**（proxy_set_header）、**挡多少**（limit_req）。顺序固定：http 块定义 zone → location 引用 → `nginx -t` 校验后 reload；反代头三件套缺一个，上游就「看不见」真实用户。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `proxy_pass http://backend;` | 把请求转交上游（末尾带不带 `/` 行为不同，见第 8 章） | `proxy_pass http://backend;`（backend 是 upstream 名） |
| `proxy_pass http://backend/;` | 末尾带斜杠：用 location 后缀替换前缀再转发 | `location /api/ { proxy_pass http://backend/; }`（`/api/list` → 上游 `/list`） |
| `proxy_set_header Host $host;` | 转发头三件套之一：把原域名带给上游 | `proxy_set_header Host $host;` |
| `proxy_set_header X-Real-IP … / X-Forwarded-For …` | 三件套之二、三：把真实客户端 IP 带给上游 | `proxy_set_header X-Real-IP $remote_addr;` 与 `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` |
| `proxy_read_timeout 60s;` | 上游多久不回话就断（504 常因它） | `proxy_read_timeout 60s;`（慢接口对症调大，根治靠上游） |
| `proxy_buffering off;` | 关闭响应缓冲，SSE/流式输出必须关 | `proxy_buffering off;`（否则流式内容攒一坨才吐） |
| `proxy_connect_timeout 5s;` | 连上游本身多久连不上就放弃（502 相关） | `proxy_connect_timeout 5s;` |
| `proxy_http_version 1.1;` | 用 1.1 转发，WebSocket/长连接的前置条件 | `proxy_http_version 1.1;` |
| `proxy_set_header Upgrade … / Connection …` | WebSocket 升级两件套 | `proxy_set_header Upgrade $http_upgrade;` 与 `proxy_set_header Connection "upgrade";` |
| `client_max_body_size 20m;` | 放行上传体积上限（默认 1M，超了报 413） | `client_max_body_size 20m;` |
| `try_files $uri $uri/ =404;` | 先找文件、再找目录、都没有就 404 | `try_files $uri $uri/ =404;` |
| `error_page 502 503 504 /50x.html;` | 出错时给用户看友好页而不是白报错 | `error_page 502 503 504 /50x.html;` |
| `upstream backend { … }` | 定义上游组，多台后端一起管 | `upstream backend { server 10.0.0.8:8080; server 10.0.0.9:8080; }`（地址为示例） |
| `server unix:/run/app.sock;` | upstream 里指到 unix socket，本机上游更稳 | `server unix:/run/app.sock;`（进程内 socket 而非 TCP） |
| `server … weight=2 max_fails=3 fail_timeout=10s;` | upstream 内：加权、失败计数、拉黑时长 | `server 10.0.0.8:8080 weight=2 max_fails=3 fail_timeout=10s;` |
| `server … backup;` | 备机：主力全挂才接客 | `server 10.0.0.9:8080 backup;` |
| `limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;` | 定义限流区（放 http 块，只定义不生效） | `limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;` |
| `limit_req zone=api burst=20 nodelay;` | 应用限流（放 location）：桶容量 20、不排队 | `limit_req zone=api burst=20 nodelay;` |
| `limit_req_status 429;` | 被限流时回 429 而不是默认 503 | `limit_req_status 429;` |
| `nginx -t` | 语法检查，改配置后、reload 前必跑 | `nginx -t`（`syntax is ok` + `test is successful` 才算过） |
| `nginx -T` | 打印最终生效的完整配置（含 include 展开） | `nginx -T \| grep -n "root"`（查「配置到底长啥样」） |
| `nginx -s reload` | 命令行平滑重载（与 systemctl reload 等价） | `nginx -s reload` |
| `systemctl reload nginx` | 平滑重载不断连接（改完配置的标准动作） | `systemctl reload nginx`（先 `nginx -t` 再 reload） |
| `curl -H "Host: 域名" http://127.0.0.1/` | 本机模拟域名访问，绕开 DNS 验证 server 块 | `curl -H "Host: book.example.com" http://127.0.0.1/`（示例域名） |
| `nginx -v` | 报版本，核对版本差异类坑 | `nginx -v`（本书环境 nginx/1.26.3） |
| `tail -f /var/log/nginx/error.log` | nginx 报错的现场，排障第一入口 | `tail -f /var/log/nginx/error.log` |
| `access_log /var/log/nginx/api.log;` | 分站点日志，各查各的 | `access_log /var/log/nginx/api.log;`（排障时别把几个站的日志搅一起） |

> **警告**：`limit_req_zone $binary_remote_addr` 在多层代理后面拿到的是上一跳网关的地址——全体用户会被当成一个 IP 限流，误伤面极大。先按 B.4 的「取不到真实 IP」修好传递链，再谈限流参数。

改配置四连（安全带打法）：

```bash
nginx -t                              # ① 语法校验，不过就别动 reload
nginx -T | grep -n "limit_req"        # ② 确认改动真的落进生效配置
systemctl reload nginx                # ③ 校验通过才平滑重载
tail -n 20 /var/log/nginx/error.log   # ④ 重载后看一眼有无新报错
```

> ①③之间的顺序不能乱：`nginx -t` 不过就 reload，会让 nginx 拒绝执行新配置甚至停摆；④是确认重载没带进新问题的最后一眼。

反代 + 限流最小模板（示例；`limit_req_zone` 必须放 http 层）：

```nginx
# /etc/nginx/conf.d/limit.conf —— http 层：定义限流区（示例参数）
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

# /etc/nginx/sites-available/api —— 站点：反代 + 应用限流（示例）
upstream backend {
    server 10.0.0.8:8080 max_fails=3 fail_timeout=10s;   # 示例内网地址
    server 10.0.0.9:8080 backup;                          # 备机：主力全挂才接客
}
server {
    listen 443 ssl;
    server_name book.example.com;                         # 示例域名
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;           # WebSocket 两件套
        proxy_set_header Connection "upgrade";
    }
}
```

详见卷2 第 8 章、第 9 章。

## A.6 时间同步

覆盖卷2 第 10 章。证书校验、日志排序、分布式协作全押在「机器知道现在几点」上。两层开关分工：timedatectl 管时区与 NTP 总开关，chronyc 管具体源与偏差，两边都看才算真查过时间。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `timedatectl status` | 总览：时区、NTP 开没开、同步没同步 | `timedatectl status`（看 `System clock synchronized` 与 `NTP service` 两行） |
| `date "+%F %T %Z"` | 看本机当前时间与时区，一切时间问题的第一问 | `date "+%F %T %Z"`（先确认机器自以为的「现在」） |
| `timedatectl set-timezone Asia/Shanghai` | 改时区，立即生效 | `timedatectl set-timezone Asia/Shanghai` |
| `timedatectl list-timezones` | 列出全部合法时区名 | `timedatectl list-timezones \| grep -i shanghai` |
| `timedatectl set-ntp true` | 打开 NTP 自动同步开关 | `timedatectl set-ntp true`（false 即关） |
| `timedatectl set-time "…" ` | 手动校时（仅 NTP 不可用时的救急） | `timedatectl set-time "2026-12-15 10:00:00"`（须先 `set-ntp false`） |
| `timedatectl show` | 脚本友好的键值输出 | `timedatectl show -p Timezone --value` |
| `chronyc sources -v` | 列上游时间源，`^*` 是选中源 | `chronyc sources -v`（MS 列：`^*` 在用、`^+` 备选、`^?` 不可用） |
| `chronyc tracking` | 本机与时间源差多少、处于什么状态 | `chronyc tracking`（重点看 `System time` 偏差一行） |
| `chronyc sourcestats -v` | 看每个源的稳定性历史 | `chronyc sourcestats -v`（`.M`/`.?` 状态码见第 10 章） |
| `chronyc makestep` | 立刻硬跳对齐一次（实验机可用，生产慎用） | `chronyc makestep`（跳变会吓到依赖单调时钟的服务） |
| `chronyc waitsync 4 0.1` | 脚本里等同步到位（最多 4 轮、偏差 0.1s 内） | `chronyc waitsync 4 0.1`（退出码 0 即达标） |
| `systemctl restart chrony` | 改完时间源配置后重载 | `systemctl restart chrony`（Debian 服务名是 chrony） |

新机器到手的时间三连（先对时，再装服务）：

```bash
timedatectl set-timezone Asia/Shanghai   # ① 时区对
timedatectl set-ntp true                 # ② 自动同步开关打开
chronyc sources -v                       # ③ 等几分钟看到 ^* 才算真同步
```

> **SRE 贴士**：「生产 vs 实验室」的分界线在 `chronyc makestep`——实验室跳一下无所谓；生产机硬跳时间会吓坏证书校验、数据库与定时任务，正确做法是让 chrony 用渐进方式追平（slew），急也只跳一次并盯着 `chronyc tracking`。详见卷2 第 10 章。

详见卷2 第 10 章。

## A.7 日志

覆盖卷2 第 11 章（journalctl 基础另见卷1 第 15 章）。这一节全是「管日志的日志」：占多少、清多少、发去哪、配得对不对。两条线都要会：journalctl 管系统日志，/var/log 下的传统文件归 logrotate 管。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `journalctl --disk-usage` | journal 目前占多大磁盘 | `journalctl --disk-usage`（`Archived and active journals take up …` 一行） |
| `journalctl --vacuum-size=200M` | 把 journal 压到 200M 以内，立刻释放 | `journalctl --vacuum-size=200M` |
| `journalctl --vacuum-time=7d` | 只留 7 天内的日志（卷1 A.10 已收） | `journalctl --vacuum-time=7d` |
| `journalctl --rotate` | 先切一刀再 vacuum，清理立即见效 | `journalctl --rotate` 后接一条 vacuum |
| `journalctl --list-boots` | 列出有日志记录的每次开机 | `journalctl --list-boots`（重启丢不丢，看这里有没有历史） |
| `journalctl -o short-iso -u nginx` | ISO 时间戳显示，跨时区对日志不迷路 | `journalctl -o short-iso -u nginx --since today` |
| `journalctl -u nginx --grep "error" -i` | 正则搜日志内容，-i 忽略大小写 | `journalctl -u nginx --since "-1h" --grep "upstream"` |
| `tail -f /var/log/nginx/access.log` | 传统文件日志实时跟踪 | `tail -f /var/log/nginx/access.log`（多文件可加第二个路径） |
| `logger -t sre "test"` | 本机写一条测试日志（卷1 已收） | `logger -t sre -p user.warning "disk 90%"` |
| `logger -n 203.0.113.10 -P 514 -d "hi"` | 把一条日志发往远程 rsyslog 中心机 | `logger -n 203.0.113.10 -P 514 -d "remote test"`（-d 走 UDP，IP 为示例） |
| `logrotate -d /etc/logrotate.d/nginx` | 干跑：只演习不真切，改配置后先跑它 | `logrotate -d /etc/logrotate.d/nginx` |
| `logrotate -f /etc/logrotate.d/nginx` | 强制立刻轮转一次（验证配置用） | `logrotate -f /etc/logrotate.d/nginx`（轮转后 `systemctl reload nginx`） |
| `ls /etc/logrotate.d/` | 看哪些服务有轮转配置 | `ls /etc/logrotate.d/`（没有你的应用名，就是没人在管它） |
| `rsyslogd -N1` | 校验 rsyslog 配置语法 | `rsyslogd -N1`（报错会给文件与行号） |
| `ls -lh /var/log/nginx/` | 传统日志目录大小一眼扫 | `ls -lh /var/log/nginx/`（谁在疯长，按大小排） |
| `grep -v "^#" /etc/systemd/journald.conf` | 看 journal 的限额配置生效了没 | `grep -v "^#" /etc/systemd/journald.conf`（改后 `systemctl restart systemd-journald`） |

磁盘告急的日志清理三连（先看、再清、后确认）：

```bash
journalctl --disk-usage          # ① journal 占了多少
journalctl --vacuum-size=200M    # ② 压到 200M（只删归档，不动当前日志）
df -h /var/log                   # ③ 确认真的腾出来了
```

> **SRE 贴士**：清只是止血，治本是给每个日志源定上限——journal 有 `SystemMaxUse`，传统文件有 logrotate，应用自身要能按天切。`logger -n` 往中心机送一份，本机就算被 vacuum 了，证据还在。详见卷2 第 11 章。

转发到中心机的最小配置（示例地址）：

```text
# /etc/rsyslog.d/90-forward.conf —— 把日志转发到中心机
*.* @203.0.113.10:514      # 单 @ = UDP，双 @@ = TCP
```

详见卷2 第 11 章。

## A.8 Ansible

覆盖卷2 第 13 章。控制机上敲，目标机批量生效；排错三板斧：`ping` 通不通、`--check` 干跑、`--limit` 点名。先用 ad-hoc 命令验证思路，再固化成 playbook，规模上去后安检四连就是保险绳。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `ansible all -m ping -i inventory` | 连通性三连：清单能读、SSH 通、Python 在 | `ansible all -i inventory -m ping`（绿色 `pong` 才算通） |
| `ansible all -m command -a "uptime"` | 免剧本批量跑一条命令 | `ansible all -i inventory -m command -a "uptime"` |
| `ansible-doc lineinfile` | 看某模块的文档与示例 | `ansible-doc lineinfile`（短版用 `-s`） |
| `ansible all -m setup` | 采集目标机 facts，看机器画像 | `ansible web1 -m setup \| head -30` |
| `ansible-inventory -i inventory --graph` | 树状显示分组结构 | `ansible-inventory -i inventory --graph` |
| `ansible all -i inventory --list-hosts` | 这次到底会打哪些机器 | `ansible all -i inventory --list-hosts` |
| `ansible-playbook site.yml -i inventory` | 按剧本执行 | `ansible-playbook site.yml -i inventory` |
| `ansible-playbook site.yml --check` | 干跑：只说要改什么，不动手 | `ansible-playbook site.yml -i inventory --check` |
| `ansible-playbook site.yml --check --diff` | 干跑 + 显示将发生的文件差异 | `--check --diff`（上生产前最后一道安检） |
| `ansible-playbook site.yml --limit web1` | 只作用于某台/某组 | `--limit web1`（点名放行） |
| `ansible-playbook site.yml --forks 20` | 并发数拉高（默认 5），机器多时提速 | `--forks 20`（对面不是生产库就大胆调） |
| `ansible-playbook site.yml --tags deploy` | 只跑打了标签的任务 | `--tags deploy`（`--skip-tags` 反向跳过） |
| `ansible-playbook site.yml -b` | 以 sudo（become）执行 | `ansible-playbook site.yml -b`（`-K` 问 sudo 密码） |
| `ansible-vault encrypt secret.yml` | 敏感变量文件加密 | `ansible-vault encrypt secret.yml`（用 `--ask-vault-pass` 配合剧本） |

上生产前的「四道安检」：

```bash
ansible-playbook site.yml -i inventory --syntax-check   # ① 剧本语法
ansible-playbook site.yml -i inventory --check --diff   # ② 干跑看差异，逐行读
ansible-playbook site.yml -i inventory --limit web1     # ③ 先只打一台，盯完整输出
ansible-playbook site.yml -i inventory                  # ④ 没问题再放全量
```

> **SRE 贴士**：Ansible 的「幂等」不等于「无害」——`state: absent`、`shell` 模块和写死的 `command` 都是例外，`--check` 对它们多半失灵。②③两道安检省下的时间，永远比事后回滚省下的少。

详见卷2 第 13 章。

常用模块一行用法（`-b` 加 sudo，`-i inventory` 略写）：

| 模块 | 一句干什么 | 一行用法 |
| --- | --- | --- |
| `apt` | 装包、升包，管状态不管过程 | `ansible all -b -m apt -a "name=nginx state=present update_cache=yes"` |
| `copy` | 推本地文件到远端，可留备份 | `ansible all -b -m copy -a "src=nginx.conf dest=/etc/nginx/nginx.conf backup=yes"` |
| `template` | 推 Jinja2 模板，按机器填变量 | `ansible all -b -m template -a "src=motd.j2 dest=/etc/motd"` |
| `service` | 管服务状态与开机自启 | `ansible all -b -m service -a "name=nginx state=restarted enabled=yes"` |
| `lineinfile` | 精准改一行配置，幂等神器 | `ansible all -b -m lineinfile -a "path=/etc/ssh/sshd_config regexp='^#?Port ' line='Port 22'"` |
| `file` | 管文件/目录的属性与状态 | `ansible all -b -m file -a "path=/data/www state=directory owner=www-data mode=0755"` |
| `shell` | 跑 shell 串（管道、重定向），牺牲幂等换灵活 | `ansible all -b -m shell -a "df -h / \| tail -1"`（能用专用模块就别用它） |

详见卷2 第 13 章。

## A.9 监控

覆盖卷2 第 14 章。可用性监控三问：**服务活着吗、证书还剩几天、响应快不快**——三条命令全包。关键不在「能不能跑」，而在「退出码与输出能不能被脚本消费」：-f、-m、is-active 都是为机器设计的。

| 命令 | 一句干什么 | 常用参数 / 示例 |
| --- | --- | --- |
| `curl -s -o /dev/null -w "%{http_code}\n" URL` | 探活只取状态码 | `curl -s -o /dev/null -w "%{http_code}\n" https://book.example.com/health`（示例域名） |
| `curl -s -o /dev/null -w "%{remote_ip}\n" URL` | 看实际连到哪台，负载均衡点名验证 | `curl -s -o /dev/null -w "%{remote_ip}\n" https://book.example.com/`（多跑几次看轮换） |
| `curl -fsS -m 5 URL` | -f 让非 2xx 变非零退出码，-m 防探测挂死 | `curl -fsS -m 5 https://book.example.com/health`（脚本判活的关键两个字母） |
| `curl -w "%{http_code} %{time_total}\n" URL` | 状态码 + 总耗时一起吐 | `curl -s -o /dev/null -w "%{http_code} %{time_total}\n" URL` |
| `curl --resolve 域名:443:10.0.0.8 URL` | 绕开 DNS 点名打某台，负载均衡后验单机 | `curl --resolve book.example.com:443:10.0.0.8 https://book.example.com/health` |
| `openssl x509 -noout -enddate` | 取证书到期日 | `openssl s_client -connect 域名:443 -servername 域名 2>/dev/null \| openssl x509 -noout -enddate` |
| `openssl x509 -noout -checkend 2592000` | 判断 30 天内会不会到期，退出码说话 | 管道接 `openssl x509 -noout -checkend 2592000`（见下方巡检块） |
| `systemctl is-active nginx` | 服务活着吗（退出码 0/非 0，脚本直接判） | `systemctl is-active nginx && echo OK` |
| `systemctl is-failed nginx` | 专判「明确挂了」的状态，告警脚本用 | `systemctl is-failed nginx`（返回非 0 即 active，脚本记得兜底） |
| `systemctl is-enabled nginx` | 开机自启还在不在 | `systemctl is-enabled nginx` |
| `systemctl is-system-running` | 整机健康一句话（degraded 就是出过事） | `systemctl is-system-running`（配合 `systemctl --failed` 找元凶） |
| `systemctl list-units --state=failed` | 一键列出所有挂掉的单元 | `systemctl list-units --state=failed`（degraded 时的第一站） |

每日一键巡检组合拳（状态码、耗时、证书剩余天数）：

```bash
# ① HTTP 探活：状态码 + 总耗时（示例域名）
curl -fsS -m 5 -o /dev/null -w "http=%{http_code} t=%{time_total}s\n" https://book.example.com/health
# ② 证书：30 天内到期就报警（用退出码，别人肉看日期）
openssl s_client -connect book.example.com:443 -servername book.example.com 2>/dev/null \
  | openssl x509 -noout -checkend 2592000 \
  && echo "cert: ok" || echo "cert: 30 天内到期，该续了"
# ③ 服务：三个关键服务挨个点名
for s in nginx ssh chrony; do echo "$s: $(systemctl is-active $s)"; done
```

> ②③ 两步的退出码就是告警信号：`cert: ok` 之外任何输出、`is-active` 的非 active 状态，都该触发通知。把三步写进 cron 或 systemd timer，就是第 14 章可用性监控的最小雏形。

详见卷2 第 14 章。

> **SRE 贴士**：速查表是别人的，笔记才是自己的。每条命令真用过一次，就在旁边画一道——画满五道的，才配进你自己的「附录 A」。卷2 附录 B《网络排障 50 坑》等着这些命令上场。

> 两卷附录的分工最后说一遍：卷1 附录 A 管单机（文件、进程、磁盘、systemd、备份），本附录管「机器与机器之间」（探测、DNS、TLS、SSH、反代、批量、监控）。排障时先在本附录找「链路上的命令」，再回卷1 附录 A 找「机器内部的命令」，两层拼起来才是完整现场。

