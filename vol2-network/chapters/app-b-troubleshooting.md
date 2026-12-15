---
title: "附录 B 网络排障 50 坑"
sidebarTitle: "附录 B 排障 50 坑"
---

# 附录 B 网络排障 50 坑

> 这 50 条坑是卷2 全书 + 卷1 网络相关章节里，新手最先栽进去、老手也偶尔回头看的地方。体例很简单：按层分组，每坑一行四列——**症状**（你看到了什么）、**最可能原因**（按概率从高到低，最多三个）、**定位命令**（先敲哪条）、**解法与出处**（怎么修、正文哪章讲透了）。它是词典不是教材：每行都能独立用，读不透的回章节里补原理。

> **SRE 贴士**：排障永远先问「最近改了什么」。50 坑里一大半的答案不是「哪坏了」，而是「昨晚谁动了它」——发版、改配置、续证书、清缓存，时间点对上了，一半的排查就可以直接跳过。改了什么 → 报什么错 → 先回滚 → 再找根因，这个顺序救过无数次凌晨三点的夜。

## 如何用这份表

**这一节解决什么问题：面对「服务访问不了」，先有地图，再翻词典。**

卷2 第 2 章讲过排障总法：**分层收窄**。网络访问是一条链——链路 → 端口 → 名字 → 加密 → 应用，任何一环断了，症状都是「访问不了」。下面这张总图就是这条链的排障版，50 坑全部挂在这五层上：

```mermaid
flowchart TD
    A["现象：服务访问异常"] --> B["第 1 层 链路<br/>ping / mtr / ip route"]
    B -->|"链路通"| C["第 2 层 端口<br/>ss / nc / 防火墙·安全组"]
    C -->|"端口开"| D["第 3 层 名字<br/>dig / hosts / 缓存"]
    D -->|"解析对"| E["第 4 层 加密<br/>curl -v / 证书 / TLS"]
    E -->|"TLS 正常"| F["第 5 层 应用<br/>nginx 日志 / 403·502·限流"]
```

图怎么读：从「现象」出发自上而下，**哪层先断就停在哪层查**——链路不通时别去查证书，502 时别去查路由。每一层断了，翻下面对应的分组：B.1、B.7 管第 1–2 层，B.2 管第 3 层，B.3 管第 4 层，B.4–B.6 管第 5 层与外围。

动手前先过一遍「排障五步」，每一步只回答一个问题：

| 步骤 | 问自己 | 顺手用什么 |
| --- | --- | --- |
| ① 定现象 | 谁、从哪、访问什么、报什么错，原文记下来 | 截图 / 复制报错原文 |
| ② 问变更 | 最近 24 小时谁动过：发版、配置、证书、防火墙 | `history`、变更记录、问人 |
| ③ 分层测 | 按总图从下往上（或从上往下）逐层探 | 本附录各组的「起手式」 |
| ④ 找证据 | 报错在谁的日志里、退出码是多少 | error.log / journalctl / 命令退出码 |
| ⑤ 定改法 | 先止损（回滚/切换），再根治（改配置/改代码） | 备份先行，改前 `nginx -t` / `--check` |

> **警告**：只有一条 SSH 连接着生产机时，永远不要执行「改完立刻断线验证」的自杀动作。改 sshd_config、改防火墙、改网络配置，一律**保住旧会话 + 新开第二会话验证通过**，再断旧会话——B.5 的「自锁坑」就是这么来的。

按症状直接翻组（索引）：看到「refused / timeout / 端口」翻 B.1；「域名 / 解析 / TTL」翻 B.2；「证书 / TLS / 红锁」翻 B.3；「502 / 504 / 403 / 413」翻 B.4；「SSH / 密钥 / 转发」翻 B.5；「时间 / 日志」翻 B.6；云上特有翻 B.7。

排障路上反复出现的术语，先备好小抄（完整定义与类比都在对应章节）：

| 术语 | 一句话解释 | 详解 |
| --- | --- | --- |
| RST | TCP 的「拒收回执」：refused 报错就是它带回来的 | 卷2 第 1 章 |
| Backlog | 服务端还没 accept 的连接排队区，打满新连接就悬 | 卷2 第 1 章 |
| TIME_WAIT | 主动关连接一方的告别余韵，默认持续约 60 秒 | 卷2 第 1 章 |
| MTU | 单个包的最大体积，小包通大包丢常因它 | 卷2 第 1 章 |
| TTL | DNS 记录的保质期（秒），缓存按它过期 | 卷2 第 3 章 |
| SNI | 握手时报出的域名，同 IP 多证书靠它分发 | 卷2 第 5 章 |
| SAN | 证书上列出的「有效域名清单」 | 卷2 第 5 章 |
| Fullchain | 域名证书 + 中间链的合体文件，缺中间链就是链不全 | 卷2 第 5 章 |
| HTTP-01 | certbot 用 80 端口放验证文件来证明域名归你 | 卷2 第 6 章 |
| NAT | 内网地址与公网地址的翻译官，云上转发常经过它 | 卷2 第 12 章 |
| 安全组 | 云平台侧的虚拟防火墙，独立于系统里的 ufw | 卷2 第 12 章 |

## B.1 连接类（10 条）

**这一节解决什么问题：TCP/IP 链路层的经典坑——连不上、连不稳、连错方向。** 命令的原理在卷2 第 1 章，工具用法在卷2 第 2 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| `Connection refused (111)` | ① 端口上没人监听（服务没起/挂了）② 只监听了 127.0.0.1，外部连不到 | `ss -tulnp \| grep :8080` | 起服务或把监听改成 0.0.0.0；详见卷2 第 2 章 |
| `Connection timed out` | ① 中途防火墙/安全组静默丢包 ② 路由不通 ③ IP 写错 | `mtr -rw -c 20 host`；`nc -zv -w 3 host 22` | 补放行规则、修路由；详见卷2 第 1、12 章 |
| `Network unreachable` | ① 没有到目标的路由（默认网关缺失）② 网卡没起来 | `ip route`；`ping -c 2 网关IP` | 补默认路由、修接口；详见卷1 第 12 章 |
| ping 通但端口不通 | ① ICMP 通不代表 TCP 开，服务可能没监听 ② 防火墙只拦 TCP ③ 安全组只放行 ping | `nc -zv host 端口`；服务端 `ss -tulnp` | 服务端核对监听与放行；详见卷2 第 1 章 |
| 时通时断 | ① 路径上某一跳丢包 ② IP 冲突 ③ 网卡/线路抖动 | `mtr -rw -c 100 host`（看丢包在哪一跳） | 断点在运营商段就报障；详见卷2 第 2 章 |
| 本机服务外部访问不到 | ① 监听在 127.0.0.1 ② ufw/安全组没放行 ③ 云平台端口没映射 | `ss -tulnp`；`ufw status verbose`；外部视角 `nc -zv 公网IP 端口` | 三层逐层开；详见卷2 第 2、12 章 |
| 大量 TIME_WAIT | ① 本机高频短连接打上游 ② 连接没复用 | `ss -s`；`ss -tan \| grep TIME-WAIT \| wc -l` | 客户端改长连接/连接池；详见卷2 第 1 章 |
| SYN_SENT 卡住 | ① 对端不回 SYN-ACK（防火墙静默丢）② 对端连接队列打满 | `ss -tn \| grep SYN-SENT` | 核对对端防火墙与 backlog；详见卷2 第 1 章 |
| `Address already in use` | ① 老进程还占着端口 ② 快速重启撞上 TIME_WAIT ③ 重复启动 | `ss -tulnp \| grep :端口` | 找到旧进程停掉再启；详见卷2 第 2 章与卷1 第 9 章 |
| 局域网 IP 冲突 | ① 两台机器配了同一静态 IP ② DHCP 池与静态段重叠 | `ip neigh show`（同一 IP 的 MAC 在变） | 改 DHCP 或错开静态段；详见卷1 第 12 章 |

「refused」与「timed out」的分水岭值得背下来：refused 说明包**到达了对端且被明确拒绝**（RST），问题在服务与监听；timed out 说明包**半路失踪**，问题在防火墙与路由。一句话记住：**refused 查服务端，timeout 查路上**。

看到报错先对号入座（决策图，两条路走到底就是两组解法）：

```mermaid
flowchart TD
    A["客户端报错"] -->|"refused"| B["对端在、口没开<br/>查监听与服务"]
    A -->|"timed out"| C["半路有墙在丢包<br/>查防火墙与路由"]
    B --> B1["B.1 第 1 条"]
    C --> C1["B.1 第 2 条 / B.7"]
```

`ss` 输出里高频出现的 TCP 状态，排障时的速读表（原理见卷2 第 1 章）：

| 状态 | 含义 | 出问题翻哪条 |
| --- | --- | --- |
| `LISTEN` | 端口有人守着，服务活着 | 没有它 → B.1 第 1 条 |
| `ESTAB` | 连接已建立，正在通信 | 大量堆积 → 上游慢，看 B.4 |
| `SYN-SENT` | 我发出的握手没人应 | B.1 第 8 条 |
| `SYN-RECV` | 收到握手请求、等对方确认 | 打满 → 疑似洪泛，B.1 第 8 条 |
| `TIME-WAIT` | 我方主动断开的告别余韵 | 巨量 → B.1 第 7 条 |
| `CLOSE-WAIT` | 对方先断、我方迟迟不关 | 巨量 → 应用忘了关连接，B.1 第 7 条 |

本组三坑深挖：

- **「本机服务外部访问不到」**是三层墙叠加：监听地址（服务自己的选择）→ 系统防火墙（ufw/iptables）→ 云安全组。任何一层都能单独拦死你，`ss -tulnp` 先看第一层，因为它是唯一一层「服务自己能修」的。
- **TIME_WAIT 巨量**多数时候不是故障而是症状：谁在频繁跟谁建短连接。先 `ss -tan | grep TIME-WAIT` 看对端是谁，治法在客户端（连接池/长连接），不在内核参数——先改应用，参数是最后手段。
- **Address already in use** 的隐藏分支：服务配了 `SO_REUSEADDR` 之外的行为差异、systemd 的 socket activation 占着口（`systemctl status ssh.socket`），先看谁持有了端口再动。

本组命令的参数详解见附录 A 的 A.1；分层排障法总述见卷2 第 2 章。

```bash
# B.1 起手式：从下往上，六连定位
ip -br addr && ip route                  # ① 我是谁、出口在哪
ping -c 4 网关IP                          # ② 局域网通不通
ping -c 4 baidu.com                      # ③ 外网通不通（顺带验 DNS）
mtr -rw -c 20 目标IP                      # ④ 路上丢不丢、丢在哪跳
nc -zv -w 3 目标IP 端口                    # ⑤ 对端端口开没开
ss -tulnp | grep :端口                    # ⑥ 服务端视角：监听了吗
```

> 六连哪步先断就停在哪步：②断查内网配置，④断查防火墙与线路，⑤断查对端放行，⑥断查服务本身。命令参数见附录 A 的 A.1。

## B.2 DNS 类（8 条）

**这一节解决什么问题：名字解析的八种「答案不对」——查不到、查到旧的、查到假的。** 原理在卷2 第 3 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 域名解析失败（NXDOMAIN） | ① 记录没配/刚配没生效 ② 本机指向了坏 DNS ③ 域名过期或 NS 指错 | `dig 域名`；`dig @223.5.5.5 域名 +short` 交叉验证 | 补记录/换 DNS；详见卷2 第 3 章 |
| 解析到旧 IP（缓存） | ① 本机或链路各级缓存未过期 ② TTL 设太长 | `dig 域名 +noall +answer`（看 TTL 递减）；`resolvectl flush-caches` | 等过期或清缓存；详见卷2 第 3 章 |
| TTL 没调，切换生效慢 | ① 迁移前没把 TTL 降到 300s，全网旧缓存拖着 | `dig 域名 +noall +answer`（TTL 列） | 迁移前先降 TTL 再切；详见卷2 第 3 章 |
| CNAME 冲突 | ① 同一名字同时配了 CNAME 和 A 记录 ② CNAME 指向了不存在的域 | `dig 域名 CNAME`；`dig 域名 +short` | CNAME 与其他记录互斥，二选一；详见卷2 第 3 章 |
| MX 缺失收不到信 | ① 只配了 A 没配 MX ② MX 主机没开 25 或被云商封 25 | `dig 域名 MX +short` | 补 MX 并确认邮件主机可达；详见卷2 第 3 章 |
| dig 正常 curl 失败 | ① /etc/hosts 残留抢答 ② 代理环境变量劫持 ③ IPv6 解析拖慢 | `getent hosts 域名`；`curl -v` 看卡在哪步 | 查 hosts 与 http_proxy；详见卷2 第 3 章 |
| hosts 残留 | ① 早期实验往 /etc/hosts 塞过映射，忘了删 | `grep -v "^#" /etc/hosts`；`getent hosts 域名` | 删掉残留行；详见卷1 第 12 章 |
| 公共 DNS 污染表现 | ① 用了不可靠 DNS 返回假 IP ② 运营商劫持 | `dig @223.5.5.5` 与 `dig @1.1.1.1` 对比；`dig +trace` 看委托链 | 换可信 DNS 或自建解析；详见卷2 第 3 章 |

```bash
# B.2 起手式：四连分清「谁说了算」
getent hosts 域名                        # ① 整机最终采用的结果（含 hosts）
grep 域名 /etc/hosts                     # ② 有没有本地映射在抢答
dig 域名 +short                          # ③ 本机 DNS 的答案（顺带看 SERVER 行）
dig @223.5.5.5 域名 +short               # ④ 换公共 DNS 交叉验证
```

> ①③答案不同 = 本机层作怪（hosts 或缓存）；③④答案不同 = 上游 DNS 有分歧；四个都一样还连不上，问题不在 DNS，回 B.1。

`dig 域名` 完整输出怎么读（四段各答一个问题）：

| 段落 | 答什么 | 排障时看什么 |
| --- | --- | --- |
| QUESTION | 我问了什么（域名 + 类型） | 类型对不对（A / AAAA / MX） |
| ANSWER | 服务器给的答案 | TTL 在递减 = 缓存；值不对 = 记录错 |
| AUTHORITY | 谁是权威（正式掌柜） | 权威 NS 对不对得上注册商配置 |
| SERVER（末行） | 这次实际问了谁 | 两台机器答案不同，先比这一行 |

本组三坑深挖：

- **「解析到旧 IP」**的缓存不止一层：浏览器缓存 → 系统（resolved）缓存 → 本地 DNS 服务器 → 公共 DNS。`resolvectl flush-caches` 只清第二层，等 TTL 过期有时反而比反复清快——先 `dig +noall +answer` 看剩余 TTL，剩 30 秒的就别折腾了。
- **TTL 没调**是迁移事故的头号预备犯：切流量前 24 小时把 TTL 降到 300，切完稳定 48 小时再调回。跳过这一步的迁移，出问题时回滚也慢——两边用户端都还在用旧值。
- **dig 正常 curl 失败**优先怀疑「没走 DNS」：hosts 抢答、`http_proxy`/`https_proxy` 环境变量劫持、`ALL_PROXY` 指向死代理。`curl -v` 的第一行（Trying x.x.x.x...）暴露了它真正去连的地址。

本组命令的参数详解见附录 A 的 A.2；DNS 原理与记录类型见卷2 第 3 章。

## B.3 TLS/证书类（8 条）

**这一节解决什么问题：加密层的红锁与警告——过期、不匹配、不受信、链不全。** 原理在卷2 第 5 章，签发与续期在卷2 第 6 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 证书过期（浏览器红警告） | ① 续期定时器没跑成 ② 签的 90 天短证书忘了续 | `openssl s_client -connect 域名:443 -servername 域名 2>/dev/null \| openssl x509 -noout -enddate` | 修续期链路并 `certbot renew --dry-run` 验证；详见卷2 第 6 章 |
| 域名不匹配 | ① 用 b 域名访问了 a 域名的证书 ② 少配 SAN（带/不带 www） | `openssl x509 -in cert.pem -noout -text \| grep -A1 "Alternative"` | 重签覆盖全部域名；详见卷2 第 5 章 |
| 自签不受信 | ① 自签证书，系统信任库没有你的根 | `openssl s_client -connect 域名:443 -brief`（看 Verification） | 内网装自根或改签 Let's Encrypt；详见卷2 第 5 章 |
| 证书链不完整 | ① 只部署了域名证书没带中间链（curl 过、手机报错） | `openssl s_client -connect 域名:443 -brief`（返回 20/21 即链不全） | 改用 fullchain.pem 部署；详见卷2 第 5、6 章 |
| 时钟不对报「未生效」 | ① 本机时间慢了几天，落在 notBefore 之前 | `date`；`openssl x509 -in cert.pem -noout -dates` | 先修时间（B.6）再谈证书；详见卷2 第 5、10 章 |
| 混合内容 warning | ① HTTPS 页面里引用 http:// 的图片/脚本 | 浏览器控制台黄色资源；`curl -s 页面 \| grep -o "http://[^\\"]*"` | 资源全改 https；详见卷2 第 5 章 |
| 续期失败三高发 | ① 80 端口被占/被拦（HTTP-01 验证失败）② DNS 未生效就催签 ③ webroot 路径配错 | `certbot renew --dry-run`（读具体报错）；`ss -tulnp \| grep :80` | 逐项对症；详见卷2 第 6 章 |
| 443 起不来 | ① ssl_certificate 路径错（nginx -t 报）② 443 被占 ③ 防火墙没放行 | `nginx -t`；`ss -tulnp \| grep :443` | 修路径/腾端口/放行；详见卷2 第 5、8 章 |

`s_client -brief` 最后一行 `Verify return code` 的常见取值，基本覆盖八成场景：

| 返回码 | 含义 | 去哪组 |
| --- | --- | --- |
| `0 (ok)` | 验证通过，问题不在信任层 | 转查 B.4 |
| `10` | 证书已过期 | B.3 第 1 条 |
| `9` | 证书还未生效（多因时钟） | B.3 第 5 条 |
| `18` | 自签证书不受信 | B.3 第 3 条 |
| `20 / 21` | 证书链不完整 | B.3 第 4 条 |

浏览器报错文案 → 对应坑的「翻译表」（各浏览器措辞略有差异，认关键词）：

| 你看到的文案 | 翻译成排障话 | 去哪条 |
| --- | --- | --- |
| `ERR_CERT_DATE_INVALID` | 过期或未生效 | 第 1、5 条 |
| `ERR_CERT_COMMON_NAME_INVALID` | 域名不匹配（SAN 没盖住） | 第 2 条 |
| `ERR_CERT_AUTHORITY_INVALID` | 不受信（自签或链不全） | 第 3、4 条 |
| 手机报错但本机 curl 正常 | 典型链不完整（本机信任库太宽容） | 第 4 条 |
| 锁形图标带黄色感叹号 | 混合内容 | 第 6 条 |

```bash
# B.3 起手式：在线三连，证书问题三个命令见分晓
openssl s_client -connect 域名:443 -servername 域名 -brief          # ① 握手结论与验证码
openssl s_client -connect 域名:443 -servername 域名 2>/dev/null \
  | openssl x509 -noout -dates                                      # ② 起止日期
openssl s_client -connect 域名:443 -servername 域名 2>/dev/null \
  | openssl x509 -noout -ext subjectAltName                         # ③ 覆盖了哪些域名
```

本组三坑深挖：

- **「curl 过、浏览器报错」**是链不完整的招牌表现：curl 只验证到系统信任库，命中缓存或宽容路径时放过；手机、小程序、第三方支付回调则严格校验全链。修法永远是用 fullchain（证书+中间链）部署，别去改客户端。
- **续期失败三高发**里，80 端口被占最隐蔽：HTTP-01 验证要求 80 可达，而很多实验配置顺手把 80 占了或 ufw 只放行 443。`certbot renew --dry-run` 的报错原文会直说哪一关没过，照着关名对症即可。
- **时钟与证书是连环坑**：时间不对会报「未生效」，修完时间又可能触发「会话票据失效」。服务器时间告警的优先级应当高于证书告警——先把 B.6 的时间排障做完，再回来看证书。

本组命令的参数详解见附录 A 的 A.3；TLS 握手原理见卷2 第 5 章，certbot 全流程见卷2 第 6 章。

## B.4 nginx/HTTP 类（9 条）

**这一节解决什么问题：应用层五连报（4xx/5xx）与反代七坑。** nginx 日志永远是第一现场：access.log 说「发生了什么」，error.log 说「为什么」。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 502 Bad Gateway | ① 上游进程挂了/端口不对 ② 上游返回 nginx 认不了的响应 ③ 上游根本没启动 | `tail -f /var/log/nginx/error.log`；直打上游 `curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/` | 先拉起上游，再对 proxy_pass；详见卷2 第 8 章 |
| 504 Gateway Timeout | ① 上游太慢，proxy_read_timeout 先到 ② 上游排队（慢 SQL/死锁） | error.log 找 `upstream timed out`；计时模板见附录 A A.1 | 调大超时治标、治上游慢根；详见卷2 第 8 章 |
| 403 Forbidden | ① nginx 用户读不到文件（权限）② 目录无 index 且未开 autoindex | error.log 找 `Permission denied`；沿路径 `ls -la` 查每层权限 | 补权限或补 index；详见卷2 第 8 章与卷1 第 6 章 |
| 404 但文件存在 | ① root 指错目录 ② location 前缀拼接错 ③ try_files 判没了 | `nginx -T \| grep -n root`（看生效配置） | 对齐 root 与实际路径；详见卷2 第 8 章 |
| 499 Client Closed Request | ① 客户端等不及主动断（上游慢 + 客户端超时小）② 前端网关先掐 | `grep " 499 " /var/log/nginx/access.log \| tail` | 对齐两端超时并治上游耗时；详见卷2 第 8 章 |
| 限流触发 503 | ① rate/burst 设太紧 ② 反代后大家都算同一个 IP（网关地址） | error.log 找 `limiting requests` | 放宽参数或改真实 IP 变量；详见卷2 第 9 章 |
| 反代后取不到真实 IP | ① 没转发 X-Forwarded-For/X-Real-IP ② 上游只认了网关地址 | access.log 看 `$remote_addr` 是否全是网关 IP | 补 proxy_set_header 三件套；详见卷2 第 8 章 |
| WebSocket 连不上 | ① 没加 Upgrade/Connection 两件套 ② proxy_http_version 还是 1.0 ③ 读超时掐长连接 | `curl -v -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" http://域名/ws` | 补三行配置（见附录 A A.5 模板）；详见卷2 第 8 章 |
| 上传大文件 413 | ① client_max_body_size 默认 1M ② 中间多层代理各自限制 | `curl -v -F "f=@big.iso" https://域名/up`（看返回码） | 各层统一调大；详见卷2 第 8 章 |

5xx 三兄弟一句话分清：**502 上游死、504 上游慢、499 客户端走**。先 `curl` 直打上游做二分——上游正常就是 nginx 的锅，上游异常就是应用的锅，一分钟出结论。

顺手备一张 HTTP 状态码速读表（完整讲解见卷2 第 4 章）：

| 状态码 | 一句话含义 | 排障警惕点 |
| --- | --- | --- |
| 200 / 2xx | 成功 | 只看耗时是否在涨 |
| 301 / 302 | 跳转 | 跳死循环或跳到 http 是常见坑 |
| 403 | 服务器懂你但拒绝你 | 权限与 index，本组第 3 条 |
| 404 | 没这个资源 | root 拼错，本组第 4 条 |
| 413 | 请求体太大 | 上传体积限制，本组第 9 条 |
| 429 | 请求太频繁 | 限流触发（nginx 默认给 503，见第 6 条） |
| 499 | 客户端先走了 | 上游慢 + 客户端超时小，本组第 5 条 |
| 500 | 应用自己崩了 | 查应用日志，不在 nginx |
| 502 / 504 | 上游死 / 上游慢 | 本组第 1、2 条 |

本组三坑深挖：

- **502 与 504 都是「nginx 视角」的报错**，根子多在上游。二分法是铁律：绕过 nginx 直打上游端口（第 ③ 步起手式），通了查 nginx 配置，不通查应用日志。跳过二分直接改 nginx 参数，一半概率在治没有病的病。
- **反代后的真实 IP 链**：客户端 → nginx（记 $remote_addr）→ 上游（看 X-Forwarded-For）。少一环，上游日志里就全是网关 IP，限流、封禁、审计全部失准——它是第 6 条限流误伤的根因，先修它再调限流。
- **413 在多层代理下要逐层排查**：CDN → 负载均衡 → nginx → 应用，每层都有自己的体积上限。只改 nginx 一层，请求照样死在前面的墙上；逐层用同一个大文件探过去，哪层先报 413 改哪层。

本组命令的参数详解见附录 A 的 A.5；nginx 反代与限流原理见卷2 第 8、9 章。

```bash
# B.4 起手式：nginx 排障三连
tail -n 20 /var/log/nginx/error.log      # ① nginx 认为发生了什么
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head   # ② 状态码分布
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/health           # ③ 直打上游二分定位
```

> ②的 `awk`/`sort` 管道是卷1 第 7 章的老朋友：哪个状态码最多，就先治哪类。③的路径换成你 upstream 里的地址与端口。

## B.5 SSH 类（8 条）

**这一节解决什么问题：远程通道本身出问题——被拒、被锁、被掐、转发不通。** 全部原理在卷2 第 7 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| Permission denied (publickey) | ① 公钥没装进目标机 authorized_keys ② 私钥权限太开被拒用 ③ 用户/密钥用错 | `ssh -v user@host 2>&1 \| tail -20`（看试了哪些密钥） | `ssh-copy-id` 重装 + `chmod 600`；详见卷2 第 7 章 |
| REMOTE HOST IDENTIFICATION HAS CHANGED | ① 目标机重装/换机，旧指纹对不上 ②（少数）中间人攻击 | `ssh-keygen -F host`（先核实指纹来源） | 核实后 `ssh-keygen -R host` 再连；详见卷2 第 7 章 |
| 连上就断 | ① 磁盘满写不了会话文件 ② 内存不足被 OOM ③ shell 配置文件报错退出 | 控制台进机器：`df -h /`；`free -h`；`tail ~/.bashrc` | 清盘/加内存/修配置；详见卷1 第 11 章 |
| 改 sshd_config 怕自锁 | ① 参数拼错/语法错，重启后新连接全拒 | `sshd -t`（改后必跑，无输出即通过） | 双会话操作 + 校验先行；详见卷2 第 7 章 |
| UNPROTECTED PRIVATE KEY FILE | ① 私钥权限 644，ssh 拒绝使用 ② 属主不是当前用户 | `ls -l ~/.ssh/id_ed25519` | `chmod 600` + 对属主；详见卷2 第 7 章与卷1 第 6 章 |
| 端口转发不通 | ① -L 目标写错（相对哪台机解析）② 服务端 AllowTcpForwarding no ③ 本地端口被占 | `ssh -v -L …` 看转发日志；`ss -ltn \| grep 8080` | 逐项对症；详见卷2 第 7 章 |
| 跳板机失败 | ① 跳板本身不通/凭据不同 ② ProxyJump 写错顺序 ③ 目标机拒了来自跳板的连接 | `ssh -v -J jump@host target@host 2>&1 \| tail` | 先单独 ssh 通跳板再组合；详见卷2 第 7 章 |
| scp 中文乱码类小坑 | ① 两端 locale 不一致（非 UTF-8）② 文件名显示为转义串 | `locale`（两端各跑一遍） | 统一 C.UTF-8 或 tar 打包传输；详见卷2 第 7 章 |

```bash
# B.5 起手式：verbose 三连
ssh -v user@host 2>&1 | tail -20          # ① 卡在哪一步：握手、认证还是 shell
ls -l ~/.ssh/                             # ② 密钥权限是否 600、属主对不对
ssh -G host | grep -E "hostname|user|proxyjump"   # ③ config 最终生效了什么
```

> ①的输出按阶段读：`Connecting to…` 停住是网络层（回 B.1），`Connection established` 后停住是认证层，`Authenticated to` 之后断开是服务器侧（磁盘/内存/shell，第 3 条）。

`ssh -v` 关键行速读（原理见卷2 第 7 章）：

| 关键行 | 含义 | 对应坑 |
| --- | --- | --- |
| `Connecting to … port 22` | TCP 层在连 | 卡住 → 回 B.1 查链路与防火墙 |
| `Offering public key: …` | 正在试你的私钥 | 没出现 → 指定了错的密钥 |
| `Server accepts key` | 服务端认了这把钥匙 | 之后仍失败 → 权限/环境问题 |
| `Permission denied (publickey)` | 全部钥匙都被拒 | 第 1 条 |
| `Authenticated to …` | 登录成功 | 之后断开 → 第 3 条 |

> **SRE 贴士**：先核实再改 known_hosts。`HOST IDENTIFICATION HAS CHANGED` 不总是坏事，但直接 `ssh-keygen -R` 等于把警报当闹钟关掉——先确认「目标机确实重装了」再删指纹；指纹对不上又说不出原因的，当中间人处理，停下找负责人。这条在生产上没有例外。

> **警告**：改 sshd 相关配置（sshd_config、authorized_keys、防火墙 22 端口）前，先开第二个会话并验证它能登录，再动手改；改完 `sshd -t` 通过后 reload，旧会话留到最后再断。云机器锁死外的代价是进控制台救火，时间以小时计。

## B.6 时间与日志类（4 条）

**这一节解决什么问题：时间漂移与日志丢失——它们不直接报错，但会伪装成别人的故障。** 原理在卷2 第 10、11 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| NTP 同步失败 | ① UDP 123 出网被拦 ② 上游源全不可用（chrony 没标 `^*`）③ 服务没起 | `chronyc sources -v`（看 M/S 列）；`timedatectl status`（看 synchronized） | 换源/放行 123/起服务；详见卷2 第 10 章 |
| 时区对但日志差 8 小时 | ① 服务进程没重载还在旧时区 ② 程序自己写 UTC 时间戳 | `date`；`journalctl -o short-iso -n 1` 对比同一时刻 | 重启服务/统一时区约定；详见卷2 第 10、11 章 |
| 日志突然消失 | ① journald 未持久化（重启即丢）② vacuum 清过头 ③ 磁盘满被轮转挤掉 | `ls /var/log/journal`；`journalctl --list-boots` | 建 `/var/log/journal` 并重启 journald；详见卷2 第 11 章 |
| 日志把磁盘打满 | ① 应用日志无轮转 ② journald 无上限 ③ 调试级别全开 | `df -h /`；`du -xh --max-depth=1 /var/log \| sort -h \| tail` | 设 SystemMaxUse + logrotate；详见卷2 第 11 章与卷1 第 11 章 |

journald 持久化三件套（重启不丢日志的前提，Debian 默认多数没开）：

```bash
mkdir -p /var/log/journal                  # ① 建持久化目录
systemctl restart systemd-journald         # ② 重启 journald 生效
journalctl --vacuum-size=1G                # ③ 顺手封个上限，防反向打满盘
```

> 判断「重启丢不丢」最直接的办法就是 `journalctl --list-boots`：只有一条记录 = 没持久化，历史已经在历次重启里丢光了。

时间问题的「三连起手式」（证书报错、日志错位、定时任务抽风前都先跑它）：

```bash
date "+%F %T %Z"                 # ① 机器自以为的「现在」与时区
timedatectl status               # ② NTP 开关与同步状态
chronyc sources -v               # ③ 时间源健康：有 ^* 才算真同步
```

> ①不对修时区（`timedatectl set-timezone`），②不同步查 123 端口与上游（回本组第 1 条），③没 `^*` 等几分钟再看、持续没有就换源。三连都正常还差 8 小时，回第 2 条查「谁在写 UTC」。

本组命令的参数详解见附录 A 的 A.6、A.7；时间同步原理见卷2 第 10 章，journalctl 与 logrotate 见卷2 第 11 章。

## B.7 云环境类（3 条）

**这一节解决什么问题：云平台的「隐形墙」——本地命令都对，就是不通。** 原理与安全组、VPC 的完整讲解在卷2 第 12 章。

| 症状 | 最可能原因（按概率排序） | 定位命令 | 解法 / 详见 |
| --- | --- | --- | --- |
| 安全组放行了还不通 | ① 服务没监听/只听 127.0.0.1 ② 系统内 ufw/iptables 还有一层 ③ 协议或端口段放错 | `ss -tulnp`；`ufw status verbose`；外部 `nc -zv 公网IP 端口` | 云层与系统层两头对齐；详见卷2 第 12 章与卷1 第 16 章 |
| 内网互通失败 | ① 两实例不在同一 VPC/子网 ② 内网方向安全组互拦 ③ 用错了公网 IP 绕路 | `ping -c 3 内网IP`；`ip route`（看走哪条路） | 同 VPC + 放行内网段；详见卷2 第 12 章 |
| 公网 IP ping 不通 | ① 云商默认禁 ICMP，ping 不通 ≠ 服务不通 ② 安全组只放 TCP 未放 ICMP | `curl -I http://公网IP`；`nc -zv -w 3 公网IP 443` | 用业务端口探活，别迷信 ping；详见卷2 第 12 章 |

> **警告**：云上的放行规则「只加不删」会慢慢攒成筛子——`0.0.0.0/0` 一多，安全组就名存实亡。每次排障顺手看一遍规则表：用不到的删掉，必须开的收窄到具体网段。排障图快开的临时规则，当场写进台账、定好回收时间。

四层墙对照表——「安全组放行了还不通」时逐层打穿，哪层先失败改哪层：

| 墙 | 谁在管 | 用什么探 | 常见漏网 |
| --- | --- | --- | --- |
| ① 云安全组 | 云控制台 | 外部 `nc -zv 公网IP 端口` | 协议/网段放错、只放了 v6 |
| ② 系统防火墙 | ufw / iptables | `ufw status verbose` | 默认策略 deny、docker 的 iptables 规则 |
| ③ 监听地址 | 服务自身配置 | `ss -tulnp` | 监听 127.0.0.1、监听错网卡 |
| ④ 协议本身 | ICMP / UDP 的特殊性 | `curl` / `nc -u` | 禁 ICMP、UDP 无连接无回包 |

> **SRE 贴士**：云环境排障心法是「两头对齐」——云控制台的墙（安全组、VPC）与系统里的墙（ufw/iptables、监听地址）各查一遍，四层墙全通才叫通。只查一头，是云上排障最常见的半途而废。本组命令见附录 A 的 A.1，安全组与 VPC 原理见卷2 第 12 章。

## 实战走查：一次 502 的完整定位

**这一节解决什么问题：把五步法与分层图串成一条完整动线，看一坑怎么从「告警」走到「收工」。** 场景为示例：监控报 `https://book.example.com/api/list` 返回 502，用户反馈接口全挂（示例域名）。

① 定现象——先复现，拿到一手报错：

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://book.example.com/api/list
# 502 —— 服务端网关错误。先别猜原因，往下走
```

② 问变更——半小时内动过什么：

```bash
history | tail -n 20        # 输出显示：20 分钟前有人重启过宿主机
```

③ 分层测——按总图自下而上：ping 通、443 开、证书有效期正常，链路、端口、加密三层全绿，停在**第 5 层应用**，翻 B.4。

④ 找证据——nginx 与上游两头对质：

```bash
tail -n 20 /var/log/nginx/error.log
# connect() failed (111: Connection refused) while connecting to upstream …
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/api/list
# curl: (7) Connection refused —— 直打上游也被拒
ss -tulnp | grep :8080
# 空输出 —— 上游端口根本没人监听
```

> 三条输出互相咬合：error.log 说连不上上游（111 = refused，回 B.1 第 1 条），直打上游同样 refused，`ss` 证实没人监听——上游应用死了，nginx 无辜。

⑤ 定改法——先止损，再防复发：

```bash
systemctl start myapp && sleep 2 && ss -tulnp | grep :8080   # 拉起上游，确认监听回来了
curl -s -o /dev/null -w "%{http_code}\n" https://book.example.com/api/list   # 200，收工
```

复盘结论（写进 runbook）：应用没有配置开机自启，宿主机一重启它就缺席。防复发动作：服务改为 `systemctl enable --now myapp` 或容器加 `restart: unless-stopped`——自启策略属于卷2 第 15 章综合实战的服务加固范畴。

## 复盘：把每一次故障变成一条 runbook

50 坑都修完不算完，出过的事故要沉淀。每次排障结束，用这张表收尾，下次同类问题直接翻你的 runbook：

| 复盘三问 | 写进文档的内容 | 沉淀动作 |
| --- | --- | --- |
| 怎么发现的？ | 报警来源 / 用户反馈 / 巡检命令 | 把发现手段固化成监控项（卷2 第 14 章） |
| 怎么定位的？ | 实际起作用的命令与输出（脱敏后） | 把命令链写进 runbook，附「输出怎么读」 |
| 怎么防复发？ | 根因 + 对应的配置/流程改动 | 改配置上 Ansible（卷2 第 13 章），改流程写进值班手册 |

> **SRE 贴士**：附录 A 管命令，本附录管思路，你自己的 runbook 管「你们家」的坑。三条腿都齐了，凌晨的告警才叫「按流程走」而不叫「靠勇气上」。

runbook 模板（一次一坑，写完入库，下次照单抓药）：

```text
# runbook：<坑名>
现象：<报警原文 + 一句人话翻译>
影响面：<哪些用户/接口/时段>
定位：<实际起效的命令链，含关键输出一行>
解法：<止损动作 + 根治动作>
防复发：<配置/流程改动，验收命令>
出处：卷2 附录 B 第 N 条；变更单 <链接或日期>
```



