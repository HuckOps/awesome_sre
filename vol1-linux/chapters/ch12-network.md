---
title: "第 12 章 网络配置与远程管理"
sidebarTitle: "第 12 章 网络配置"
---

# 第 12 章 网络配置与远程管理

> 前十章我们一直在一台机器内部挖掘：文件、用户、进程、文本。但服务器的价值不在于它自己跑得多快，而在于它能否被其他机器、其他人可靠地访问。没有网络，Web 服务只是本地一个监听端口，数据库只是本地一个文件，备份脚本只能备份自己。本章把镜头从机器内部移到机器之间：IP 地址、路由、DNS、SSH、端口，以及在 InstaBox 云电脑里怎么把内部服务暴露到公网。所有示例都来自你的云电脑「book」的真机输出——本机 IP 是 `172.16.0.2`，网关是 `172.16.0.1`，先记住这两个值，本章会反复见到它们。

> **本章目标**
> - 能说清 IP、MAC、子网掩码、网关、DNS 五个网络基础概念各自作用，并用 `ip addr`/`ip route` 读出云电脑的网络配置。
> - 能配置静态 IP 与 DHCP、修改 DNS 解析器、排查 `/etc/resolv.conf` 生效问题。
> - 能用 `ping`/`traceroute`/`dig` 判断「是网络不通还是服务挂了」，并用 `ss`/`lsof` 看出哪个进程占了哪个端口。
> - 能用 SSH 密钥登录云电脑、配置 `~/.ssh/config` 简化连接、用 `scp` 传文件，并理解端口转发在云电脑里的作用。

---

## 12.1 网络基础：五个概念

这一节解决一个问题：**两台机器是怎么找到对方的？** 答案藏在五个概念里。任何一台接网的设备，要和其他设备通信，至少需要搞清楚下面五样：

| 概念 | 人话理解 | 例子（你的云电脑真值） |
| --- | --- | --- |
| IP 地址 | 设备在网络里的「门牌号」 | `172.16.0.2`（eth0 网卡的地址） |
| MAC 地址 | 网卡出厂烧写的物理标识，全球唯一 | `06:00:ac:10:00:02` |
| 子网掩码 | 划定「哪些 IP 在同一个局域网内」 | `/30`（即 255.255.255.252） |
| 网关 | 本地局域网出去的「大门」，去外网的第一站 | `172.16.0.1` |
| DNS | 把域名翻译成 IP 地址的电话本 | `deb.debian.org → 2a04:4e42::644`（12.4 真机演示） |

**IP 地址版本**：IPv4（如 `172.16.0.2`，四段数字，最常见）和 IPv6（如 `2600:1f14:34cf:7b31:9da7::62`，冒号分隔的长串，地址多到用不完）。你的云电脑两种都有，12.2 的 `ip addr` 输出里能看到 `inet`（IPv4）和 `inet6`（IPv6）两行。本书以 IPv4 为主线，IPv6 认个脸即可。

**私有地址与公有地址**：局域网内常用私有地址段——`10.x.x.x`、`172.16.x.x`~`172.31.x.x`、`192.168.x.x`，这些地址只在内部网络有效，全球公网不路由它们。你云电脑的 `172.16.0.2` 就属于 `172.16.x.x` 段，是私有地址；公网用户要访问它，得经过平台网关做 **NAT（Network Address Translation，地址转换）**——把公网端口映射到内网门牌，12.8 的端口发布干的就是这件事。

**CIDR 表示法**：`IP/数字` 里的数字表示前多少位是网络号（小区名），剩下的位是主机号（门牌号）。比如 `192.168.1.0/24` 前 24 位是网络号，后 8 位是主机号，可用地址 `192.168.1.1`~`192.168.1.254`。再看你的云电脑，它拿到的 `/30` 更极端：前 30 位是网络号，只剩 2 位做主机号——**一个 /30 子网总共只有 4 个地址**，可以挨个点名：

- `172.16.0.0`：网络号本身（小区名，不分配）；
- `172.16.0.1`：网关（大门）；
- `172.16.0.2`：你的云电脑；
- `172.16.0.3`：广播地址（对全小区喊话用，不分配）。

4 个地址住 2 台「设备」，这正是云平台给单台虚拟机划网络的典型做法——够用、隔离、不浪费。12.2 读 `ip addr` 时你会看到 `brd 172.16.0.3`，就是那个广播地址。

> **SRE 贴士**：排障时第一件事是「先确定网络分层」——能 ping 通网关 `172.16.0.1` 就说明本地网卡和局域网正常；能 ping 通 `223.5.5.5`（阿里公共 DNS，常用测试靶子）说明出网正常；能解析域名说明 DNS 正常；三者都通但网站打不开，问题通常在应用层（Web 服务没启或防火墙挡住了），而不是网络层。

<br />

## 12.2 查看网络状态：ip 命令

这节解决「接手一台机器，三分钟摸清它的网络底细」。现代 Linux 用 `ip` 命令（iproute2 工具集）查看和配置网络，老命令 `ifconfig`（net-tools 包）已逐渐淘汰，新系统可能装不着，建议直接学 `ip`。

### 12.2.1 查看网卡和地址

```bash
ip addr
```

在你的云电脑上，真实输出如下（和图 12-1 的截图内容一致）：

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host proto kernel_lo 
       valid_lft forever preferred_lft forever
2: dummy0: <BROADCAST,NOARP> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 46:0a:8c:70:04:4a brd ff:ff:ff:ff:ff:ff
3: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 06:00:ac:10:00:02 brd ff:ff:ff:ff:ff:ff
    inet 172.16.0.2/30 brd 172.16.0.3 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 2600:1f14:34cf:7b31:9da7::62/128 scope global nodad 
       valid_lft forever preferred_lft forever
    inet6 fe80::400:acff:fe10:2/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
4: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 02:2d:57:16:aa:c9 brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
18: br-3030986a3a1f: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
    link/ether 5e:fa:4e:9b:99:d0 brd ff:ff:ff:ff:ff:ff
    inet 172.18.0.1/16 brd 172.18.255.255 scope global br-3030986a3a1f
       valid_lft forever preferred_lft forever
    inet6 fe80::5cfa:4eff:fe9b:99d0/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
21: vetha38e013@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-3030986a3a1f state UP group default 
    link/ether 56:98:10:55:12:e9 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::5498:10ff:fe55:12e9/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
22: vethd344c5e@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-3030986a3a1f state UP group default 
    link/ether ae:44:6b:b6:99:92 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::ac44:6bff:feb6:9992/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
23: vethff27737@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-3030986a3a1f state UP group default 
    link/ether ea:6f:d4:26:72:65 brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::e86f:d4ff:fe26:7265/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
24: vethaf4bb68@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-3030986a3a1f state UP group default 
    link/ether f6:1b:25:4d:69:fa brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::f41b:25ff:fe4d:69fa/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
25: veth67d227e@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-3030986a3a1f state UP group default 
    link/ether 8a:39:0d:0e:42:c5 brd ff:ff:ff:ff:ff:ff link-netnsid 4
    inet6 fe80::8839:dff:fe0e:42c5/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
```

第一次看到这一大屏先别慌，跟着编号拆：输出里每一段就是一个「网络接口」（interface，网卡或虚拟网卡的登记项），前面那个数字（1、2、3、4、18、21…25）是内核给接口的序号。**序号不连续是正常的**——中间被删掉的接口（比如重启过的容器）序号不会复用。逐个认脸：

- `lo`：回环接口（loopback），地址 `127.0.0.1`。这是机器「自我对话」用的虚拟接口，流量不出网卡，ping 127.0.0.1 永远通——通，只说明 TCP/IP 协议栈活着，不代表网线插着。
- `dummy0`：一个「假」网卡（dummy = 占位的），`state DOWN`，不接任何线，某些软件用它占位或做测试，无视即可。
- `eth0`：第一块以太网卡，**你的云电脑主网卡**，`state UP` 表示已启用且连接正常。看它的三行关键信息：
  - `link/ether 06:00:ac:10:00:02`——MAC 地址（网卡出厂烧写的物理标识）。
  - `inet 172.16.0.2/30 brd 172.16.0.3`——IPv4 地址和子网掩码（/30），`brd` 是广播地址，正好是 12.1 点过名的 4 个地址。
  - `valid_lft forever preferred_lft forever`——地址的「租期」（lifetime）是 forever，说明这是配置写死的地址；如果是 DHCP（自动分配 IP 的协议）租来的，这里会是一个倒计时秒数。一行小字，就能判断地址是「户籍」还是「暂住」。
  - 再下面两行 `inet6`：`2600:1f14:...` 是全球唯一的公网 IPv6 地址，`fe80::...` 是链路本地地址（只在本网段有效，相当于「本楼内部工号」）。
- `docker0`：Docker 装好后自建的默认网桥（bridge，交换机角色），`172.17.0.1/16`。`state DOWN` 和 `NO-CARRIER` 表示当前没有容器挂在它上面，休眠中，不用管。
- `br-3030986a3a1f`：另一个网桥，`172.18.0.1/16`——Docker 为自定义网络（比如 compose 项目）自建的。名字里那串十六进制就是网络 ID。
- `veth*` 一束（21~25 共 5 个）：虚拟网线（virtual ethernet pair），一头在宿主机、另一头插进容器的网络命名空间，`master br-3030986a3a1f` 说明它们都挂在上面那个自定义网桥下。容器网络是第 17 章的话题，这里认识脸即可：**见到一堆 veth，说明这台机器上跑着容器。**

其他小字：`mtu 1500` 是最大传输单元（每个包最多装 1500 字节，相当于快递箱的标准尺寸）；`qdisc` 是排队规则（包在网卡前排队的策略，暂时不用深究）。

### 12.2.2 查看路由

路由表回答的问题是：**一个包发出去，下一站交给谁？**

```bash
ip route
```

真机输出（与图 12-1 下半部分一致）：

```text
default via 172.16.0.1 dev eth0 
172.16.0.0/30 dev eth0 proto kernel scope link src 172.16.0.2 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
172.18.0.0/16 dev br-3030986a3a1f proto kernel scope link src 172.18.0.1 
```

![ip addr 与 ip route 的真实输出](/vol1-linux/assets/ch12/01-ch12-ip-addr-route.png)

*图 12-1　`ip addr` / `ip route` 真实输出：回环、网卡 eth0、docker0 网桥与默认路由*

把路由表当成快递分拣规则来读：

- `default via 172.16.0.1 dev eth0`：**默认路由**——凡是路由表里「不认识」的目标（包括全部公网地址），一律交给网关 `172.16.0.1`，从 eth0 送出。这是去外网的第一站，也是 12.1 说的那扇「大门」。
- `172.16.0.0/30 dev eth0 proto kernel scope link src 172.16.0.2`：本子网（172.16.0.0/30）的流量直接通过 eth0 送达，不经过网关——同一小区的快递自己送。`src 172.16.0.2` 表示发这类包时用 `172.16.0.2` 作为寄出地址。
- `172.17.0.0/16 dev docker0 ... linkdown`：发往 Docker 默认网桥网段（172.17.x.x）的包走 docker0；`linkdown` 与上一个输出里 docker0 的 `state DOWN` 呼应——没有容器在用，链路是断的。
- `172.18.0.0/16 dev br-3030986a3a1f ...`：自定义网桥上那些容器的网段，走 br-3030986a3a1f。

排障时的读法：出不了外网，先看有没有 `default` 这行；连不上内网某台机器，看有没有覆盖它网段的直连路由。

### 12.2.3 查看邻居（ARP 表）

```bash
ip neighbor
```

输出长这样（示例，以你的机器为准）：

```text
172.16.0.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE
```

这是 **ARP 表**：本地网段内「IP ↔ MAC」的映射。通俗说，IP 是门牌号，MAC 是收件人指纹；同一小区内投递前，系统会广播一句「谁是 172.16.0.1？」，对方网卡应答自己的 MAC，这条对应关系就记在邻居表里。`REACHABLE` 表示最近验证过还活着；`STALE` 是旧记录待验证；`FAILED` 说明对方不应答——同网段机器 ping 不通时，这里能提供线索。

> **SRE 贴士**：`ip` 命令有分层子命令：`ip link`（链路层，看网卡本身）、`ip addr`（网络层，看 IP 地址）、`ip route`（路由）。记不全就记两个救命组合：`ip -s -s addr`（带收发包统计的详细地址信息）和 `ip route get 223.5.5.5`（查询去 223.5.5.5 会走哪张网卡哪个网关，排障神器——答案和你猜的往往不一样）。

<br />

## 12.3 配置网络：DHCP 与静态 IP

这节解决「IP 地址是自动来的还是手动配的、想改怎么办」。两种方式：

- **DHCP**（Dynamic Host Configuration Protocol）：机器开机后向网络喊一嗓子「给我个地址」，DHCP 服务器分一个给你，有租期、会变化。像酒店前台随机分房。
- **静态 IP**：手动写死在配置文件里，重启不变。像买了固定车位。

先在真机上做个观察：12.2 里 eth0 的地址是 `valid_lft forever`——租期是「永远」，说明你的云电脑 IP 是平台在底层配置好的（相当于买了固定车位），重启也不会变。所以**这一节的内容更多是「看懂配置」和「以后接手自己装的机器时用得上」**，而不是让你现在就去改。

Debian 家族常见的三套网络管理器，先搞清楚你的机器归谁管：

| 管理器 | 配置文件 | 生效方式 |
| --- | --- | --- |
| ifupdown | `/etc/network/interfaces` | `systemctl restart networking` |
| systemd-networkd | `/etc/systemd/network/*.network` | `systemctl restart systemd-networkd` |
| NetworkManager（桌面常见） | `nmcli` / `nmtui` | 立即生效 |

用 `systemctl status networking systemd-networkd NetworkManager` 看哪个是 `active`，就知道这台机器听谁的——**改配置之前先弄清改的是哪家的文件，是网络配置的第一课。**

### 12.3.1 查看当前配置来源

```bash
cat /etc/network/interfaces
```

ifupdown 体系的典型内容（示意，各镜像略有差异）：

```text
# This file describes the network interfaces available on your system
source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

# The primary network interface
allow-hotplug eth0
iface eth0 inet dhcp
```

逐行读：`auto lo` 表示开机自动启用回环接口；`allow-hotplug eth0` 表示网卡插上（或虚拟化层热插）就启用；`iface eth0 inet dhcp` 表示 eth0 用 DHCP 自动获取 IPv4 地址。

### 12.3.2 改成静态 IP

如果你接手的机器需要固定地址（比如要当内网 DNS 或监控服务器），把 dhcp 段改成 static：

```text
iface eth0 inet static
    address 172.16.0.2/30
    gateway 172.16.0.1
    dns-nameservers 223.5.5.5 119.29.29.29
```

三个必填项正好是 12.1 五概念里的三员：门牌号（address）、大门（gateway）、电话本（dns-nameservers）。注意 address 必须和 gateway 在同一子网——把网关写进一个自己不在的子网，等于把家门安在别人的小区里。

改完后按管理器选择生效命令（ifupdown 用 `systemctl restart networking`，networkd 用 `systemctl restart systemd-networkd`），然后**必须验证**：

```bash
ip addr show eth0                              # 地址对不对
ip route                                       # 默认路由在不在
ping -c 3 -W 2 172.16.0.1                      # 网关通不通
```

> **SRE 贴士**：**改完不验证，是排障里最常见的自欺**。敲了生效命令不等于生效了，生效了不等于配对了。三连验证（地址、路由、连通）做完，这次变更才算落地。

> **警告**：通过 SSH 远程修改网络配置时，**一错就可能断开连接**，甚至让云电脑再也 SSH 不进去（比如把网关写错、把 IP 写成和网关不在同一子网）。最安全的做法是：先用 InstaBox 网页控制台的 Computer 标签（内嵌浏览器终端，不依赖 SSH）操作，或者保留一条能回滚的会话不关闭，直到新配置验证通过。改完后立刻 `ip addr` 确认地址正确，再尝试新 SSH 会话，旧会话别急着关。

### 12.3.3 临时配置（不重启生效，重启失效）

```bash
ip addr add 172.16.0.2/30 dev eth0    # 假设 eth0 还没有地址，临时加一个
ip route add default via 172.16.0.1   # 临时补一条默认路由
```

这类 `ip ... add` 命令直接改内核的运行时状态，**立即生效，重启即忘**，不写进任何文件。适合现场试错：怀疑配置文件有问题时，先用临时命令顶上验证思路，思路确认了再落到文件里。对应的删除是 `ip addr del ...` 和 `ip route del ...`。

<br />

## 12.4 DNS 与域名解析

这节解决「域名是怎么变成 IP 的、解析不出来往哪查」。域名到 IP 的转换靠 DNS（域名系统），本机的解析器配置在 `/etc/resolv.conf`：

```bash
cat /etc/resolv.conf
```

典型内容长这样（示意，你的机器以实际为准）：

```text
nameserver 223.5.5.5
nameserver 119.29.29.29
```

`nameserver` 就是 DNS 服务器地址，**按顺序查询**：第一个没应答才问第二个。两个注意点：其一，云电脑的 resolv.conf 通常由 DHCP 或平台自动下发，手动改可能被覆盖回去；永久生效建议写进网络配置（如 12.3.2 的 `dns-nameservers`），或用 `systemd-resolved`/`resolvconf` 管理（视镜像而定）。其二，改完 resolv.conf 不用重启什么，下一次查询就走新服务器——它是少数「改完立即生效」的配置。

测试解析最轻量的命令是 `getent hosts`（get entries，向系统解析器要一条记录）：

```bash
getent hosts deb.debian.org
```

真机输出：

```text
2a04:4e42::644  debian.map.fastlydns.net deb.debian.org
2a04:4e42:600::644 debian.map.fastlydns.net deb.debian.org
2a04:4e42:400::644 debian.map.fastlydns.net deb.debian.org
2a04:4e42:200::644 debian.map.fastlydns.net deb.debian.org
```

四行记录读出三层信息：第一，`deb.debian.org` 是个别名，真正提供服务的是 `debian.map.fastlydns.net`——Debian 的软件源挂在 Fastly CDN（内容分发网络，把文件缓存到离你近的节点）上，解析结果指向的是 CDN 节点；第二，返回的是一串 IPv6 地址（`2a04:...`），因为这台机器本身有公网 IPv6（12.2 里那行 `inet6 2600:...`），解析器优先返回了 IPv6——在没有 IPv6 的机器上，同一条命令会返回 IPv4 地址，都是正常的；第三，**能拿到地址，就说明 DNS 这一层是通的**，第 10 章 `apt` 下载软件包走的解析链路没问题。

想看更完整的解析过程（查询了哪台服务器、耗时多少），用 `dig example.com`；dig 在 dnsutils 包里，没装就 `apt install dnsutils`（安装方法见第 10 章《软件包管理》）。临时验证也可以用 `nslookup example.com`，或干脆 `curl -I https://example.com` 看能不能连上。

> **SRE 贴士**：「网络不通」的排查顺序——先 `ip addr` 看有没有 IP，再 `ip route` 看有没有默认路由，再 `ping 223.5.5.5` 看 IP 层通不通，最后 `getent hosts deb.debian.org` 看 DNS 能不能解析。大部分「网络故障」其实是 DNS 或防火墙问题，不是真正的链路断了。

<br />

## 12.5 连通性测试

### 12.5.1 ping

这一节解决「到底是链路断了还是服务挂了」的第一步：**ping 测的是 IP 层通不通**。它向目标发一个 ICMP 回声包（ICMP 是专门用来报告网络状态的控制协议），对方原样弹回来，来回都通才算通。

```bash
ping -c 3 -W 2 223.5.5.5 | tail -3
```

真机输出（`tail -3` 只留最后 3 行统计）：

```text
--- 223.5.5.5 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 21.230/21.692/22.587/0.632 ms
```

逐项读统计：

- `3 packets transmitted, 3 received, 0% packet loss`——发了 3 个包、收回来 3 个、零丢包：链路通畅。
- `time 2003ms`——3 个包总共花的墙钟时间（3 个包间隔 1 秒发送，所以约 2 秒）。
- `rtt min/avg/max/mdev = 21.230/21.692/22.587/0.632 ms`——**rtt**（round-trip time，往返时延）：最快 21.2 毫秒、平均 21.7 毫秒、最慢 22.6 毫秒，`mdev` 是波动幅度（抖动）。平均 21ms 是国内到国内公共 DNS 的典型水平；**抖动越小链路越稳**，mdev 飙到几十毫秒就要警惕了。

参数解读：`-c 3` 只发 3 个包然后自动停——不加 `-c`，ping 会一直发下去直到你按 Ctrl-C（持续观察时有用，跑测试脚本时必须加）；`-W 2` 每个包最多等 2 秒，防止对端完全不应答时干等；`| tail -3` 用管道把满屏输出筛到最后 3 行（管道见第 7 章 7.2 的回顾）。被截掉的中间三行是每个包的回包明细，格式是 `64 bytes from 223.5.5.5: icmp_seq=1 ttl=... time=...`——`ttl`（Time To Live，生存时间）每经过一个路由器减 1，从 ttl 的剩余值能大致反推路上过了几跳。

> **警告**：有些服务器或云安全组默认禁止 ICMP（ping），ping 不通不一定代表服务挂了——对端 Web 端口 80/443 可能正常，只是不回 ping。要区分「主机不通」和「端口不通」：ping 不通时，用下一节的 `ss` 确认本机服务在不在听，再用 `curl` 试端口。

### 12.5.2 traceroute / mtr

ping 只告诉你「通不通」，traceroute 告诉你「路上经过了谁」：

```bash
traceroute 223.5.5.5
```

它逐跳列出数据包经过的每个路由器及各跳耗时，能定位「是哪一跳开始丢包或变慢」——跨网排障时特别有用（比如「出门第一跳就 200ms」，说明问题在本地出口而不是目标）。`mtr` 是 ping + traceroute 的合体，实时刷新每一跳的丢包率和延迟，适合持续观察；Debian 13 默认没装，`apt install mtr-tiny` 即可（第 10 章）。

<br />

## 12.6 远程登录：SSH

这节解决「人不在机器旁边，怎么安全地操作它」。SSH（Secure Shell，安全外壳协议）是运维连接远程 Linux 的标准方式——你从第 3 章起天天在用的 `instabox ssh book`，底层就是 SSH。它把你的按键和屏幕输出装进加密隧道传输，中间人只能看到乱码。

### 12.6.1 SSH 密钥

密码登录容易被暴力破解（脚本小子 24 小时不停试密码），生产上推荐**密钥登录**：一对数学上关联的钥匙——私钥留在自己手里，公钥放到服务器上。登录时服务器出一道「只有拿私钥的人才能答对」的证明题，全程不传密码。

在本地（或云电脑内）生成密钥对：

```bash
ssh-keygen -t ed25519 -C "book@instabox"
```

一路回车，默认生成 `~/.ssh/id_ed25519`（私钥，相当于你家钥匙，**绝对不能外传**）和 `~/.ssh/id_ed25519.pub`（公钥，相当于锁芯，可以随便装到服务器上）。

把公钥拷贝到目标机器，实现免密登录：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@book.cloud
```

之后 `ssh root@book.cloud` 就不用输密码了。顺带一提：你的云电脑天生就在用这种方式——第 13 章你会真机看到 sshd 日志里的 `Accepted publickey for user ...`，公钥登录已经在工作了。

### 12.6.2 ~/.ssh/config：给常用连接起别名

每次敲 `ssh root@book.cloud -i ~/.ssh/id_ed25519` 太长，写进配置文件 `~/.ssh/config`：

```text
Host book
    HostName book.instabox.cloud
    User root
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

四行分别回答：别名、真实地址、用户名、端口和用哪把私钥。之后 `ssh book` 一词千金，`scp` 也能用 `book:` 这个别名（下一小节）。

> **SRE 贴士**：私钥文件权限必须严格，否则 SSH 会直接拒绝使用：`chmod 600 ~/.ssh/id_ed25519`（第 6 章的权限知识：600 = 只有属主能读写）。公钥可以随意传，私钥泄露等于账号沦陷——把它当银行卡密码对待。

### 12.6.3 文件传输：scp

scp（secure copy）走 SSH 加密通道拷文件，用法像 cp，只是路径里可以带「机器名:」：

```bash
scp /local/file.txt root@book.cloud:/tmp/       # 推：本地 → 远程
scp root@book.cloud:/var/log/syslog ./syslog.backup   # 拉：远程 → 本地
```

带 `-r` 递归传整个目录。大量文件或大文件更推荐 `rsync`（能断点续传、只传差异部分，第 16 章《防火墙与数据备份》的备份方案就用它）。

<br />

## 12.7 端口与连接查看：ss / lsof

这节解决「服务到底起来没有、谁占着这个端口」。网络服务靠「监听端口」接客：端口是 0~65535 的编号，每个监听中的端口后面站着一个进程，像一排快递柜，柜号后面是具体的快递员。查它的标准命令是 `ss`（socket statistics）：

```bash
ss -tulnp
```

真机输出（与图 12-2 的截图内容一致）：

```text
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess                                                                                                                                        
tcp   LISTEN 0      4096         0.0.0.0:5678       0.0.0.0:*    users:(("docker-proxy",pid=354171,fd=8))                                                                                                      
tcp   LISTEN 0      5          127.0.0.1:18080      0.0.0.0:*    users:(("python3",pid=1899852,fd=3))                                                                                                          
tcp   LISTEN 0      128          0.0.0.0:22         0.0.0.0:*    users:(("sshd",pid=1540,fd=6))                                                                                                                
tcp   LISTEN 0      5          127.0.0.1:5901       0.0.0.0:*    users:(("Xvnc",pid=2761,fd=9))                                                                                                                
tcp   LISTEN 0      511          0.0.0.0:80         0.0.0.0:*    users:(("nginx",pid=2193214,fd=5),("nginx",pid=2193213,fd=5),("nginx",pid=2193212,fd=5),("nginx",pid=2193210,fd=5),("nginx",pid=1882357,fd=5))
tcp   LISTEN 0      4096               *:8080             *:*    users:(("erp",pid=38678,fd=8))                                                                                                                
tcp   LISTEN 0      5              [::1]:5901          [::]:*    users:(("Xvnc",pid=2761,fd=10))                                                                                                               
tcp   LISTEN 0      4096            [::]:5678          [::]:*    users:(("docker-proxy",pid=354177,fd=8))                                                                                                      
tcp   LISTEN 0      128             [::]:22            [::]:*    users:(("sshd",pid=1540,fd=7))                                                                                                                
```

![ss -tulnp 查看本机监听端口](/vol1-linux/assets/ch12/02-ch12-ss-tulnp.png)

*图 12-2　`ss -tulnp` 真实输出：22 是 sshd、80 是 nginx，谁在监听哪个端口一目了然*

先认识列：`Netid` 是协议（tcp）；`State` 是状态，`LISTEN` 表示在监听等客上门；`Recv-Q`/`Send-Q` 是收发队列长度（正常是 0，积压说明处理不过来）；`Local Address:Port` 是监听地址和端口；`Peer Address:Port` 是对端（监听状态下是 `*`）；`Process` 是占着端口的进程——最值钱的一列。

逐行看点（从上到下）：

- `0.0.0.0:22 sshd`——SSH 服务，监听在 **0.0.0.0**（所有网卡），所以全网都能来连。`pid=1540` 这个进程号值得圈出来：第 13 章 `systemctl status ssh` 的 Main PID 就是它。
- `0.0.0.0:80 nginx`——Web 服务在 80 端口，一行里挤了 5 个 nginx 进程：1 个主进程带 4 个干活的子进程（第 9 章的父子进程关系），它们共享监听 80。
- `127.0.0.1:18080 python3`——注意监听地址是 **127.0.0.1**：只有本机能连，外网根本摸不到。同一个 `0.0.0.0` 与 `127.0.0.1` 的对比，就是「对公众开门」与「只给自己人开小门」的区别，**这是 ss 输出里最重要的安全信息**。
- `127.0.0.1:5901 Xvnc`——VNC 远程桌面的服务端，同样只听本机。
- `*:8080 erp`、`0.0.0.0:5678 docker-proxy`——一个业务服务和一个由 Docker 替容器发布的端口（第 17 章展开）。
- 最后三行 `[::1]:5901`、`[::]:5678`、`[::]:22`——同样的服务在 IPv6 上的孪生监听：`[::]` 相当于 IPv6 版的 0.0.0.0，`[::1]` 相当于 IPv6 版的 127.0.0.1。

参数口诀：`-t` 只看 TCP、`-u` 加上 UDP、`-l` 只看监听中的端口、`-n` 不把端口翻译成服务名（显示 22 而不是 ssh，更快）、`-p` 显示是哪个进程。去掉 `-u` 就是 `ss -tlnp`，排查 Web/SSH 这类 TCP 服务时够用；`-a` 显示所有连接（不只监听，还包括已建立的），查「谁连着我」时用。`lsof -i :80` 也能查端口占用（需安装 lsof），输出风格不同，结论一致。

> **SRE 贴士**：`netstat` 是老命令（net-tools 包），新系统可能不装，`ss` 是官方替代品，更快、信息更全。排障口诀：**怀疑服务没起来，先 `ss -tlnp`**——端口在听，服务就活着；端口没在听，去查进程和日志。

> **SRE 贴士**：端口在监听 ≠ 外网能访问。中间还有防火墙这道关：你的云电脑 ufw 只放行了 22/tcp 和 80/tcp，本机监听的其他端口（比如 18080、8080）在外面是敲不开的。防火墙的完整玩法在第 16 章《防火墙与数据备份》。

<br />

## 12.8 云电脑里的网络：InstaBox 端口转发

这节解决「云电脑里的服务，外网怎么访问」。你的云电脑跑在 InstaBox 上，内网 IP `172.16.0.2` 是私有地址，公网用户直接敲它是敲不到的，需要平台帮你把公网端口映射进来。免费档每台云电脑有 16 个公网端口可用。

方式一：把云电脑里的端口**发布**成一个公网 HTTPS 链接。比如云电脑里有个服务监听 3000：

```bash
instabox port publish book 3000
```

命令会返回一个 `https://....instabox.tech` 形式的链接，外网浏览器直接访问，流量被平台转发到云电脑的 3000 端口。

方式二：**本地端口转发**——把云电脑端口映射到你本地电脑的端口：

```bash
instabox port-forward book 8080:3000
```

之后本地浏览器访问 `http://localhost:8080`，流量直达云电脑的 3000 端口，适合只有你自己要访问的调试场景。

一个平台规则要知道：**可发布的端口范围是 1024~65535**。80/443 这类特权端口不能直接 publish，实践中把 Web 服务跑在 8081 这类高位端口再发布（第 17 章实战就是这么做的；云电脑里的 nginx 之所以还能安稳监听 80，是因为它只服务内网和转发链路）。另外免费档空闲 30 分钟自动暂停，暂停后端口转发也断开，`resume` 后恢复。

> **SRE 贴士**：云电脑是「实验室环境」，端口随意发布方便调试，但生产服务器上只开业务必须的端口，其余全部防火墙拒绝（详见第 16 章《防火墙与数据备份》）。

<br />

## 12.9 本地主机名解析：/etc/hosts

这节解决「不想记 IP、又还没配 DNS」的过渡方案。在 DNS 生效之前，Linux 会先查本地文件 `/etc/hosts`——它把主机名直接映射到 IP，**优先级高于 DNS**：

```bash
cat /etc/hosts
```

典型内容：

```text
127.0.0.1   localhost
::1         localhost
```

给云电脑起一个容易记的本地别名（用 root 编辑；改前先 `cp /etc/hosts /etc/hosts.bak` 留退路）：

```text
172.16.0.2    book.local
```

之后 `ping book.local`、`ssh book.local` 都直接走到 `172.16.0.2`，不经过 DNS 查询。给几台内网机器都写上别名，管理起来轻松不少。

> **警告**：`/etc/hosts` 是排障时的经典「坑」：如果你在里面写了 `deb.debian.org 203.0.113.44`，本机访问 `deb.debian.org` 就会去 `203.0.113.44`，哪怕真实 DNS 解析结果完全不同——而你可能早就忘了自己写过这行。发现某个域名在本机的解析行为奇怪，**第一步先查 `/etc/hosts`**，第二步才是查 DNS。

**局限**：`/etc/hosts` 只对本机生效，一台机器一份，改一百台机器要改一百个文件——它不是给全网用的「电话本」。想让全网都用你的域名，还得走 DNS 服务商（卷 2 内容）。

<br />

## 12.10 SSH 端口转发隧道

这节解决「A 能到 B、B 能到 C、A 直接到不了 C」的绕路问题。除了登录远程终端，SSH 还能做**端口转发隧道**：把一台机器的端口流量，通过加密的 SSH 连接，转发到另一台机器的端口。三种常见模式：

**本地转发 `-L`**：本地端口 → 远程侧的某个端口。场景：云电脑里 nginx 监听 80（12.7 里那行 `0.0.0.0:80 nginx`），你想在自己电脑的浏览器上访问它，又不想走 `instabox port publish`：

```bash
ssh -L 8080:localhost:80 root@book
```

之后本机浏览器打开 `http://localhost:8080`，流量经 SSH 加密隧道送到云电脑的 80 端口。记法：`-L 本地端口:目标主机:目标端口`——「目标」是从**云电脑的视角**看的，`localhost:80` 指云电脑自己的 80。

**远程转发 `-R`**：方向反过来——远程端口 → 本地侧的某个端口。场景：你本机跑着一个开发服务（3000 端口），想让云电脑能访问它（比如云电脑上的脚本要调你本机的接口）：

```bash
ssh -R 3000:localhost:3000 root@book
```

之后在云电脑里访问 `localhost:3000`，流量经隧道回到你本机。

**动态转发 `-D`**：把 SSH 连接整个当 SOCKS5 代理用：

```bash
ssh -D 1080 root@book
```

浏览器代理设为 `socks5://localhost:1080`，所有网页请求都经云电脑出网。适合「要访问的目标只认云电脑的 IP」的场景。

InstaBox 的 `instabox port-forward book 8080:3000`（12.8）本质上就是平台封装好的本地转发，免去你手写 SSH 命令。两种方式选其一即可，**不要对同一端口重复转发**，否则后来的那条会报 `address already in use`（端口已被占用）——这是本节最常撞见的报错，解决办法是先找到占端口的一方（`ss -tlnp`）停掉它，或者换个本地端口。

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 五要素 | IP 是门牌号（`172.16.0.2`），MAC 是物理地址，子网掩码划局域网（/30 只有 4 个地址），网关是出口（`172.16.0.1`），DNS 解析域名 |
| ip 命令 | `ip addr` 看地址（含 Docker 的 docker0、br-*、veth），`ip route` 看路由，`ip neighbor` 看邻居，`ip route get` 查路径 |
| 静态 IP | 先弄清管理器（ifupdown / networkd / NetworkManager），改对应配置，`systemctl restart` 生效后必须验证；远程改网配先用控制台终端 |
| DNS | `/etc/resolv.conf` 的 `nameserver` 按顺序查，`getent hosts` 快速验证，DHCP 下发的配置可能被覆盖 |
| 连通性 | `ping` 测 IP 层（看丢包率和 rtt），`traceroute` 看路径，`mtr` 持续观察，ICMP 不通不等于服务挂 |
| SSH | 密钥登录优于密码，`ssh-keygen`/`ssh-copy-id`，`~/.ssh/config` 起别名，私钥 `chmod 600` |
| 文件传输 | `scp` 单次传文件，大量文件用 `rsync`（第 16 章） |
| 端口查看 | `ss -tulnp` 看监听端口和进程，`0.0.0.0` 对全网、`127.0.0.1` 只对本机，替代老旧 `netstat` |
| InstaBox | `port publish` 发布公网 HTTPS 链接（限 1024~65535），`port-forward` 本地转发，免费档 16 个端口 |

本章把「机器之间怎么通」讲透了。下一章（第 13 章《systemd 与服务管理》）我们回到机器内部，学习怎么管理开机启动的服务、怎么让程序稳定在后台运行——12.7 里那个占着 22 端口的 sshd（PID 1540）会在那里再次登场。

---

## 动手练习

在自己的云电脑上完成以下练习。

**练习 1**：用 `ip addr` 查看云电脑网卡，写出主网卡名称、IP 地址、子网掩码、MAC 地址；再用 `ip route` 写出默认网关。

**练习 2**：用 `ping -c 3 -W 2` 分别测试默认网关 `172.16.0.1` 和 `223.5.5.5`，记录丢包率和平均延迟；再用 `getent hosts deb.debian.org` 测试 DNS 解析（未安装 dig 的话，这也是替代 `dig example.com` 的好办法）。

**练习 3**：用 `ss -tulnp` 列出当前监听的端口和对应进程，找出 SSH 占用的端口和它的进程号，并判断哪些端口只监听了 `127.0.0.1`。

**练习 4**：在本地机器（或云电脑内另一终端）用 `ssh-keygen -t ed25519` 生成密钥，用 `ssh-copy-id` 把公钥发给云电脑的 root 账号，验证免密登录成功；在 `~/.ssh/config` 为云电脑写一个别名，用 `ssh <别名>` 连接。

**练习 5**：在云电脑里用 Python 或任意工具监听一个本地端口（如 `python3 -m http.server 8000`），用 `instabox port publish book 8000` 发布公网链接，在浏览器里访问确认可达；之后用 `instabox port-forward book 8080:8000` 在本地访问 `localhost:8080`。

---

## 参考答案

**答案 1**：

```bash
ip addr
ip route
```

关键行（你的云电脑真值）：eth0 的 `inet 172.16.0.2/30 brd 172.16.0.3`、`link/ether 06:00:ac:10:00:02`——主网卡 eth0，IP `172.16.0.2`，掩码 /30；路由表 `default via 172.16.0.1 dev eth0`——网关 `172.16.0.1`。

**答案 2**：

```bash
ping -c 3 -W 2 172.16.0.1
ping -c 3 -W 2 223.5.5.5
getent hosts deb.debian.org
```

关键点：两次 ping 都应看到 `0% packet loss`（网关的 rtt 通常小于 1ms，`223.5.5.5` 在 20ms 量级）；`getent` 能列出地址（本机是 `2a04:...` 开头的 IPv6）说明 DNS 正常。

**答案 3**：

```bash
ss -tulnp
```

关注 `Local Address:Port` 列和 `Process` 列：SSH 是 `0.0.0.0:22`，进程 sshd（当前真机 PID 为 1540，你的机器以实际为准）。只听 `127.0.0.1` 的端口（如 18080、5901）只有本机能连——能说清这一点，本练习就满分了。

**答案 4**：

```bash
ssh-keygen -t ed25519 -C "book@instabox"
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@book.cloud
ssh root@book.cloud      # 免密登录
cat >> ~/.ssh/config <<'EOF'
Host book
    HostName book.instabox.cloud
    User root
    IdentityFile ~/.ssh/id_ed25519
EOF
ssh book                  # 用别名连接
```

注意：私钥权限 `chmod 600 ~/.ssh/id_ed25519`。

**答案 5**：

```bash
python3 -m http.server 8000 &
instabox port publish book 8000
# 浏览器打开输出的 HTTPS 链接，看到目录列表即成功
instabox port-forward book 8080:8000
# 本地浏览器打开 http://localhost:8000 的映射：http://localhost:8080
```

`port publish` 返回公网链接，`port-forward` 在本地机器上监听 8080 端口，两种方式都能把云电脑内服务暴露出来。收尾时记得 Ctrl-C 停掉 python 进程（或 `kill %1`），别让它一直占着端口。
