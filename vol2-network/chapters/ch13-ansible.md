---
title: "第 13 章 配置管理入门：Ansible"
sidebarTitle: "第 13 章 Ansible 配置管理"
---

# 第 13 章 配置管理入门：Ansible

> 卷1 第 17 章你花了一整章，在 book 上手工部署并加固了一个 Web 服务——几十条命令，一步不错才能跑通。如果这样的机器有三十台呢？本章引入 SRE 的批量作业工具 **Ansible**：把「机器要处于什么状态」写成一份 YAML 剧本，控制机通过 SSH 把状态下发到任意数量的机器，装 nginx、下配置、放行端口一条命令完成，且重复执行结果一致。学完本章，第 15 章综合实战里那台 VPS 的全部手工步骤，你都能一键重放。

> **本章目标**
> - 能说清 Ansible 的无 agent 架构：控制机、被管机各自要装什么，SSH 怎么连。
> - 能编写主机清单 inventory（ini 与 yaml 两种写法），并让它与第 7 章的 ~/.ssh/config 别名联动。
> - 能用 ad-hoc 命令做连通验收、批量执行与装包，逐段读懂 ok / changed / failed 三色输出。
> - 能编写包含 tasks、变量、facts、handlers 的 playbook，理解幂等性，并用 --check 与 --limit 完成上生产前的安检。

---

## 13.1 手工运维之痛：三台能手敲，三十台必漏

**这一节解决什么问题：命令都会敲，为什么机器一多就管不住？手敲到底差在哪？**

卷1 第 17 章的手工部署，你实际做了什么：装 nginx（17.2）、建账号和目录（17.3）、写站点内容（17.4）、写配置并启用（17.5）、ufw 放行（17.6）、fail2ban 加固（17.7）——四五十条命令加若干配置文件。一台机器，照着书敲，两小时交差。

**三台**机器呢？原样重复三遍，一下午也能做完，只是到第三台时已经开始凭记忆跳步。**三十台**呢？跳步会变成漏步，漏步会变成「三十台机器三十种状态」，而且你说不清哪台漏了哪步。这正是**手工运维（Manual Operations）**的三个死穴：

- **会漏**：人不是机器，重复到第四十遍注意力必然下降，漏掉的往往是最不起眼也最致命的一步（比如忘了开防火墙前先放行 SSH，把自己锁在门外）；
- **说不清**：卷1 第 10 章贴士说过「审计黑洞」——源码编译装的东西在包数据库里没有来路，审计时说不清；手敲的变更是一模一样的黑洞：三个月前谁改的、为什么改、改了哪几行，全凭记忆和聊天记录；
- **不可重建**：「重建一台一模一样的机器」是 SRE 的底线能力——机器挂了，要能按流程再造一台顶上。手敲的流程存在你脑子里，你休假时这台机器就重建不了。

用类比说：一家奶茶店，老板凭手艺现调没问题；开三十家分店，必须把配方写成标准 SOP（Standard Operating Procedure，标准作业程序）——配料多少克、煮几分钟，谁来做都是同一个味。手敲是「凭手艺」，Ansible 是「发 SOP」。

### 13.1.1 声明式 vs 命令式

Ansible 与手敲命令的根本区别在表达方式：

- **命令式（Imperative）**：描述「**怎么做**」——`apt install nginx`、`systemctl enable --now nginx`，一步步教；
- **声明式（Declarative）**：描述「**要什么**」——nginx 已安装、服务运行中且开机自启、80 端口已放行。从现状到目标要执行哪些命令，工具自己算。

延续奶茶店的类比：命令式是手把手教新店员「先倒茶、再加冰、再摇十下」；声明式是给他一张成品验收单「中杯、七分糖、去冰」，他自己对着现状补差——合格的项跳过，缺的补上。声明式的红利马上会兑现（13.8 的幂等性）：**验收单可以重复发，交出去的成品不会变味**。

> **SRE 贴士（生产 vs 实验室）**：检验你是否真掌握了一套部署流程，方法很简单——找台全新机器，只看笔记把服务重建出来。实验室里 book 快照一存、坏了就重建，你不觉得疼；生产上「重建一台一模一样的机器」是故障时的救命动作，成立的前提是流程被完整写下来。本章结束时，请把卷1 第 17 章的手工流程用 playbook 重写一遍（13.10 带你做），从此你的「笔记」就是可执行的代码。

<br />

## 13.2 无 agent 架构：控制机与被管机

**这一节解决什么问题：Ansible 装在哪？被管理的机器上要不要装东西？它靠什么连过去？**

先分清两个角色：

- **控制机（Control Node）**：发号施令的机器，Ansible 装在这里，你在这里敲命令、写剧本；
- **被管机（Managed Node）**：被管理的机器，nginx 装在这里、配置下到这里。**它什么都不用装**——只要能被 SSH 连上、且有一个 Python 3（Debian/Ubuntu 出厂自带）。

这种模式叫**无 agent 架构（Agentless）**：不需要在每台被管机上常驻一个「代理进程」接收指令。对比另一派**配置管理（Configuration Management，用代码描述并持续维护机器状态）**工具（Puppet、Chef），它们要求每台机器装常驻 agent、定期向服务端拉取配置——功能更强，但每台机器多一个要安装、升级、排障的组件。Ansible 直接复用你最熟的通道：**SSH**。

```mermaid
flowchart LR
    A["控制机 book<br/>只装 Ansible"] -->|"SSH 密钥直连<br/>（第 7 章的钥匙原样用）"| B["被管机 vps1"]
    A -->|"SSH 密钥直连"| C["被管机 vps2"]
    A -->|"SSH 密钥直连"| D["被管机 vps3"]
```

这张图你其实已经具备全部前提。第 7 章你配好了密钥登录（7.2 节）和 ~/.ssh/config 通讯录（7.3 节）；Ansible 底层调用的就是 OpenSSH——**你的密钥和 config 原样使用，零改造**：config 里写了 `Host vps1`，Ansible 就能用 `vps1` 直连，密钥路径、端口、用户名从 config 继承。这也是本书把 SSH 放在 Ansible 之前讲的原因：SSH 是它的地基。

### 在控制机上安装

只在控制机装。本书的真机 book（Debian 13）就是你的控制机，装法还是第 10 章的老朋友 apt：

```bash
apt install ansible
```

真机输出（book 实测；实测装入 ansible 12.0.0（core 2.19.11），此处取 apt 尾部与 `ansible --version` 头部；演示取数后已 purge 并 autoremove 移除，dpkg 0 匹配）：

```text
Setting up python3-markupsafe (2.1.5-1+b3) ...
Setting up python3-jinja2 (3.1.6-1) ...
Setting up ieee-data (20240722) ...
Setting up python3-dnspython (2.7.0-1+deb13u1) ...
Setting up python3-httplib2 (0.22.0-1+deb13u1) ...
Setting up python3-netaddr (1.3.0-1) ...
Setting up ansible-core (2.19.11-0+deb13u1) ...
Setting up ansible (12.0.0+dfsg-0+deb13u1) ...
---
ansible [core 2.19.11]
  config file = None
---
(purge verify: command -v ansible -> 无输出; dpkg -l | grep -c ansible -> 0)
```

装完验收：`ansible --version` 第一行显示核心版本；`config file = None` 表示还没生成全局配置——没关系，我们全程用「项目内的配置文件」（13.3 讲 inventory 时就明白了）；`python version` 一行则印证它靠 Python 干活。

> **SRE 贴士（生产 vs 实验室）**：控制机的定位是「发射台」，上面不要跑业务。实验室里你只有一台 book，它既当控制机又当被管机没有问题（Ansible 也能管理本机，本章末的练习就用这个玩法）；生产上控制机通常是堡垒机或 CI 机器——它一旦失守，等于所有被管机的钥匙被偷走，所以它的 SSH 私钥要像第 7 章强调的那样妥善保管。

<br />

## 13.3 inventory：被管机的点名册

**这一节解决什么问题：三十台机器，Ansible 怎么知道该管哪几台、连谁、用什么身份连？**

答案是 **inventory（主机清单，直译「点名册」）**——一份列明所有被管机的花名册：谁在哪个组、真实地址是什么、用什么账号连。它是 Ansible 每次作业的第一份输入：先按名册点名，再逐台连过去干活。

### 写法一：ini 格式

Ansible 默认读 `/etc/ansible/hosts`，但更推荐把清单放进项目目录（如 `inventory.ini`）跟着项目走——理由在 13.12 讲 git 时揭晓。ini 写法：

```ini
[webservers]
vps1 ansible_host=203.0.113.10
vps2 ansible_host=203.0.113.11

[dbservers]
db1 ansible_host=198.51.100.10

[prod:children]
webservers
dbservers
```

逐段读：

- `[webservers]`：组名（group），方括号开头一行是组声明，下面的行都属于这个组；
- `vps1 ansible_host=203.0.113.10`：一台主机的登记行——`vps1` 是别名（你起的名字），`ansible_host=真实地址` 告诉 Ansible 实际连哪，还可以内联更多参数如 `ansible_user=bookuser`（登录用户）；
- `[prod:children]`：嵌套组——`prod` 组包含 `webservers` 和 `dbservers` 两个子组，以后 `ansible prod` 一条命令对「全部生产机器」广播。

### 写法二：yaml 格式

同一份清单的 yaml 写法（层级更深，但更规整，机器多了好维护）：

```yaml
all:
  children:
    webservers:
      hosts:
        vps1:
          ansible_host: 203.0.113.10
        vps2:
          ansible_host: 203.0.113.11
```

两种写法等价，Ansible 按扩展名自动识别（`.ini` 走 ini 解析，`.yml`/`.yaml` 走 yaml）；dbservers 组与嵌套组（组名写在 `children:` 键下，同 `[prod:children]`）的登记方式同理。本书主线用 ini——它短，入门阶段少一层缩进烦恼。

### 与 ~/.ssh/config 联动：直接写别名

第 7 章 7.3 节你已在 ~/.ssh/config 里登记过 vps1（`HostName 203.0.113.10`、`User bookuser`、`IdentityFile ~/.ssh/id_ed25519`）。既然 Ansible 走 OpenSSH，**inventory 里可以只写别名，其余信息让 config 去答**：`[webservers]` 组里只写 `vps1`、`vps2` 两行，Ansible 调 `ssh vps1`，config 把别名翻译成地址、用户、密钥——第 7 章攒下的全部基建直接复用。两处信息重叠不冲突，Ansible 侧优先级更高；图省事就二选一，保持一处真相。

清单写对了没有，用自带命令验收：

```bash
ansible-inventory -i inventory.ini --graph
```

输出是一棵树（示例，你的环境会略有不同）：`@all` 是内置总组，往下挂 `@prod`，`@prod` 下挂 `@dbservers`（db1）与 `@webservers`（vps1、vps2），没入组的机器会出现在 `@ungrouped`。还可以加 `--list-hosts` 反查「这次到底会打哪些机器」（playbook 同样支持）。

> **SRE 贴士**：每次真跑之前先跑一条 `--list-hosts`，确认「点名点到了谁」。这条零成本的习惯，是防止「本想改实验环境、结果点名点到生产」的第一道闸门——13.11 的 --limit 是第二道。

<br />

## 13.4 ad-hoc 三连：先探路，再固化

**这一节解决什么问题：剧本还没写，怎么快速验证「连得上吗」「能执行吗」「装得上吗」？**

**ad-hoc**（拉丁语，意为「即席、临时」）指不写剧本、一条命令直接下发的用法，适合探路和救急。骨架只有一句：

```bash
ansible 目标 -i 清单 -m 模块 [-a 参数]
```

- `目标`：组名、别名或 `all`；
- `-m 模块`：干什么（Module，模块——Ansible 功能的基本单位，一个模块封装一类「把机器调到某状态」的能力）；
- `-a 参数`：模块的参数，没有可省略。

先约定三色读法，后面所有输出都按这个来：Ansible 的终端输出按结果**着色**——**绿色 ok**（连上了、没改动）、**黄色 changed**（连上了、且动了机器）、**红色 failed / unreachable**（失败 / 连不上）。本书的 text 代码块显示不出颜色，认准结果词：`SUCCESS`/`ok` 对应绿、`CHANGED` 对应黄、`FAILED`/`UNREACHABLE` 对应红。

### 第 1 连：ping 验连通

```bash
ansible webservers -i inventory.ini -m ping
```

这条命令干什么：对 webservers 组逐台发起 SSH 连接，在被管机上跑一段 Python 探针，跑通则回 pong。它**不是**网络层的 ICMP ping（第 2 章那个），而是「inventory 能读、SSH 通、远端 Python 能执行」三关一次验完。

示例输出（你的环境会略有不同）：

```text
vps1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
vps2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：每台机器一段，左边是别名，右边是返回 JSON。`SUCCESS`（绿色）表示连接与执行都通；`changed: false` 表示机器没被改动（探针只读不写）；`"ping": "pong"` 是模块的标准回声。哪台报 `UNREACHABLE`（红色），就按第 7 章的路数查那台：网络通吗、sshd 活着吗、密钥对吗。

### 第 2 连：shell 批量执行

```bash
ansible webservers -i inventory.ini -m shell -a "uptime"
```

示例输出（你的环境会略有不同）：

```text
vps1 | CHANGED | rc=0 >>
 03:14:07 up 5 days,  2:11,  1 user,  load average: 0.00, 0.01, 0.05
vps2 | CHANGED | rc=0 >>
 03:14:09 up 12 days, 19:40,  1 user,  load average: 0.08, 0.03, 0.01
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：`CHANGED` 后面的 `rc=0` 是返回码（return code，0 即成功，第 14 章 `$?` 的老朋友）；`>>` 下面是命令的标准输出——两台机器各自汇报运行时长与负载，一次敲击、三十台齐报，这正是 ad-hoc 的甜头。

### 第 3 连：apt 批量装包

```bash
ansible webservers -i inventory.ini -m apt -a "name=nginx state=present" -b
```

这条命令干什么：对组内每台机器执行「nginx 处于已安装状态」。`-b`（become，提权）等价于第 6 章的 sudo——装包要 root，被管机上用普通用户登录时靠它提权。`state=present` 是声明式措辞：「在就行」，已装则跳过，没装才装。

示例输出（你的环境会略有不同，字段有删节）：

```text
vps1 | CHANGED => {
    "cache_updated": true,
    "changed": true,
    ...（中间还有十几行字段，从略）
    "stdout": "Reading package lists...\nBuilding dependency tree...\n..."
}
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：`CHANGED`（黄色）说明这次真装了；`changed: true` 与之对应；`stdout` 里是熟悉的 apt 流水账（第 10 章的输出样式）。**紧接着原样再跑一遍**，你会看到 `SUCCESS` + `changed: false`（绿色）——已装状态再次确认，无事可做。这个「重跑不重复干活」的性质，就是 13.8 要专段讲的幂等性，先用眼睛记住它。

> **SRE 贴士（生产 vs 实验室）**：`-b` 的每次提权，在被管机的 sudo 日志（`/var/log/auth.log`，卷1 第 15 章）里都留了痕——「谁在何时提权跑了什么」。生产上 Ansible 用专用低权限账号连接、仅对必要任务提权，让批量作业每一步都能对账到人；实验室里图省事全程 root 连接无妨，但姿势请按生产的练。

> **警告**：`-m shell` 是命令式后门，看到它能干一切就事事用它，会把 Ansible 拉回手敲时代——shell 模块每次照跑、不查机器是否已达标（不幂等），`--check` 干跑对它基本失灵（13.11 会让你见识后果）。纪律：**能用专用模块（apt/copy/service/…）的，绝不退回 shell**；shell 只留给模块覆盖不到的边角。

<br />

## 13.5 playbook：把操作写成剧本

**这一节解决什么问题：ad-hoc 是「一条条喊话」，怎么把一整套流程写成可保存、可重复、可评审的文件？**

**playbook（剧本）**就是 Ansible 的 SOP：一个 YAML 文件，把「哪些机器、按什么顺序、调到什么状态」完整写下来。类比顺理成章：控制机是导演，inventory 是演员表，playbook 是分镜剧本——第几场、谁上场、做什么动作全写死，导演只管喊「开机」（ansible-playbook），三十台「演员」照本宣科。

写剧本前先立 YAML 铁律。**YAML（YAML Ain't a Markup Language，递归缩写的格式名，刻意强调它不是标记语言）**靠**缩进**表达层级，规则两条，踩错就是全场报错：

1. **同级对齐、子级右移，一律用空格，Ansible 惯例两空格**；
2. **绝不用 Tab**——Tab 和空格是两种字符，混用直接解析失败。

建议把编辑器的 Tab 键设为「展开成 2 空格」（vim 里 `set expandtab shiftwidth=2`，第 8 章的 vim 正好用上）。

### 剧本骨架

一份最小而完整的 playbook（保存为 `site.yml`）：

```yaml
---
- name: 装好并起好 nginx
  hosts: webservers
  become: true

  tasks:
    - name: nginx 处于已安装状态
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: nginx 运行中且开机自启
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

逐层读骨架，一共四样东西：

- `hosts:`：这场戏的演员——用组名点名（对应 inventory 的 `[webservers]`），也可写 `all` 或具体别名；
- `become: true`：整场戏都提权执行（等同每条 task 默认带 sudo）；
- `tasks:`：分镜列表，**每个短横线开头是一条 task**，自上而下逐条执行——同一台机器跑完全部 task，才轮到下一台；
- 每条 task 的三件套：`name`（人话标题，输出里显示的就是它，务必写清楚）、**模块名**（`ansible.builtin.apt`，builtin 表示官方内置模块）、**参数**（模块名缩进下一层，键值对写法）。

`---` 是 YAML 文档起始符，写不写都合法，惯例写上。跑法就一句：`ansible-playbook -i inventory.ini site.yml`——输出会长成什么样、每个数字怎么读，在 13.10 实战里逐段细读，两份剧本的输出结构完全相同。

> **警告**：playbook 里的每个参数都可能改变作用对象——把 `hosts:` 从 `webservers` 手滑写成 `all`，命令一发，清单里所有机器（可能含数据库）都执行装包提权。提交前先 `--syntax-check`（13.11），跑之前先 `--list-hosts`（13.3），两道闸门都过再按回车。

<br />

## 13.6 常用模块速查

**这一节解决什么问题：模块几百个，SRE 日常高频用的就这七个，先背熟它们。**

| 模块 | 一句干什么 | 最小用法（playbook 内） |
| --- | --- | --- |
| `apt` | 装包/卸包，管状态不管过程 | `apt: { name: nginx, state: present }` |
| `copy` | 把控制机文件原样推到被管机 | `copy: { src: files/a.conf, dest: /etc/a.conf }` |
| `template` | 推模板文件，按机器填变量 | `template: { src: motd.j2, dest: /etc/motd }` |
| `service` | 启动/停止/重载/自启服务 | `service: { name: nginx, state: started, enabled: true }` |
| `lineinfile` | 确保文件里有（或没有）某一行 | `lineinfile: { path: /etc/hosts, line: "203.0.113.10 vps1" }` |
| `file` | 管文件/目录/软链的存在与属性 | `file: { path: /srv/www, state: directory, mode: "0755" }` |
| `ufw` | 管主机防火墙规则（卷1 第 16 章） | `ufw: { rule: allow, port: "80", proto: tcp }` |

三个使用要点：

- **copy 与 template 的分工**：内容对所有机器一样的（站点配置、首页）用 copy；要按机器微调的（主机名、IP 不同）用 template，13.9 有实例；
- **state 词汇表记牢**：`present`/`absent`（存在/不存在）、`directory`（目录）、`link`（软链）、`started`/`stopped`/`restarted`/`reloaded`（服务四态）——它就是声明式的「验收单用词」；日常配置变更用 `reloaded`（不断连接，本卷第 8 章的 reload 观），换二进制才 `restarted`。

记不清参数时查模块手册：`ansible-doc apt`（完整文档）或 `ansible-doc -s apt`（参数速查短版）。

真机输出（book 实测，节选；`-s` 给出的速查清单是「一行参数 + 缩进注释」的形态，参数按字母序排列）：

```text
- name: Manages apt-packages
  apt:
      allow_change_held_packages:   # Allows changing the version of a package which is
                             # on the apt hold
                             # list.
      allow_downgrade:       # Corresponds to the `--allow-downgrades' option for
                             # apt. This option enables the named package and
                             # version to replace an already installed higher
                             # version of that package. ...
      allow_unauthenticated:   # Ignore if packages cannot be authenticated. ...
      auto_install_module_deps:   # Automatically install dependencies required to run
                             # this module.
      autoclean:             # If `true', cleans the local repository of
                             # retrieved package files ...
      autoremove:            # If `true', remove unused dependency packages ...
      cache_valid_time:      # Update the apt cache if it is older than the
                             # `cache_valid_time'. This option is set
                             # in seconds. ...
      clean:                 # Run the equivalent of `apt-get clean' ...
      deb:                   # Path to a .deb package on the remote machine. ...
      default_release:       # Corresponds to the `-t' option for apt ...
      dpkg_options:          # Add `dpkg' options to `apt' command. ...
      fail_on_autoremove:    # Corresponds to the `--no-remove' option for `apt'. ...
      force:                 # Corresponds to the `--force-yes' to `apt-get' ...
      force_apt_get:         # Force usage of apt-get instead of aptitude.
      install_recommends:    # Corresponds to the `--no-install-recommends' ...
      lock_timeout:          # How many seconds will this action wait to acquire
                             # a lock on the apt db. ...
      name:                  # A list of package names, like `foo', or package
                             # specifier with version, like `foo=1.0' ... 
      only_upgrade:          # Only upgrade a package if it is already installed.
      policy_rc_d:           # Force the exit code of `/usr/sbin/policy-rc.d'. ...
      purge:                 # Will force purging of configuration files ...
      state:                 # Indicates the desired package state. ...
      update_cache:          # Run the equivalent of `apt-get update' before the
                             # operation. ...
      update_cache_retries:   # Amount of retries if the cache update fails. ...
      update_cache_retry_max_delay:   # Use an exponential backoff delay ...
      upgrade:               # If yes or safe, performs an aptitude safe-upgrade. ...
```

<br />

## 13.7 handler：改了才 reload

**这一节解决什么问题：十个 task 里只有配置文件真变了才需要 reload nginx，怎么做到「改了才重载、没改不打扰」？**

先复习本卷的 reload 观：第 8 章立过规矩——改 nginx 配置的完整礼仪是「改文件 → `nginx -t` → `systemctl reload nginx`」，reload 平滑重载、不断开已有连接（卷1 第 13 章的分工：restart 歇业装修，reload 换排班表照常营业）；第 9 章的滚动发布里，reload 更是逐台摘节点的关键动作。批量作业时这套礼仪怎么翻译？Ansible 的答案是 **handler（处理器）**——一种被「通知」才执行的特殊 task：

- 普通任务在 `tasks:` 里**按顺序必然执行**；
- handler 写在 `handlers:` 段，平时**不执行**，只有当某条 task 真的产生了变更、且该 task 用 `notify` 点了它的名，才会在**整场戏收尾时**执行；
- 即使十条 task 都 notify 了同一个 handler，收尾时它**也只执行一次**——攒一波通知统一处理，而不是每改一个文件 reload 一回。

```mermaid
flowchart TD
    A["task：copy 下发配置"] -->|"文件没变"| B["结果：ok（绿）<br/>notify 不触发"]
    A -->|"文件变了"| C["结果：changed（黄）<br/>记下这次 notify"]
    B --> D{"tasks 全部跑完"}
    C --> D
    D --> E["handler：reload nginx<br/>一台只执行一次"]
```

看一个最小组合（「改了才 reload」的优雅就藏在这两段里）：

```yaml
  tasks:
    - name: 下发站点配置
      ansible.builtin.copy:
        src: files/book.conf
        dest: /etc/nginx/sites-available/book.conf
      notify: reload nginx        # 只有本任务真改了文件，才记下这个通知

  handlers:
    - name: reload nginx          # handler 的 name，就是 notify 点的名
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

对照着读：配置文件没变时，copy 返回 ok，`notify` 形同虚设，handler 不跑——机器毫无扰动；文件变了，copy 返回 changed，通知被记下，tasks 全部跑完后 handler 统一执行 reload。再配合 13.10 实战里排在 handler 之前的 `nginx -t` 校验任务，卷1 第 17 章「先验语法再 reload」的礼仪被完整固化进剧本，且只在必要时触发。

> **SRE 贴士**：handler 的价值不止省事，更在「变更最小化」——没改配置的机器完全不被打扰，改了的统一 reload 一次。把第 8 章的三步礼仪写进 playbook 后，这条礼仪就从「靠人记住」变成「代码强制」，三十台机器也不会有人漏掉 `nginx -t` 直接 restart。

<br />

## 13.8 幂等性：Ansible 的灵魂

**这一节解决什么问题：为什么同一份剧本可以放心地跑一遍又一遍？这条性质为什么值得用「灵魂」形容？**

**幂等性（Idempotency）**——同一操作执行一次与执行多次，效果相同。生活里最贴切的类比是电梯按钮：按一次和连按十次，电梯都只会来一趟——按钮不关心你按了几遍，只关心「电梯还没到」这个现状。Ansible 的模块就是这个按钮：每个模块先盘点机器现状，与声明目标比对，**已达标就什么都不做（ok），不达标才动手补差（changed）**。

眼见为实。把 13.5 那份 site.yml 连跑三遍：

```bash
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml
```

三遍的 PLAY RECAP（示例输出，你的环境会略有不同）：

```text
第 1 遍：vps1 : ok=3    changed=2    unreachable=0    failed=0    ...
第 2 遍：vps1 : ok=3    changed=0    unreachable=0    failed=0    ...
第 3 遍：vps1 : ok=3    changed=0    unreachable=0    failed=0    ...
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

第一遍机器离目标最远，changed 最多；后两遍一切达标，changed 归零——**跑一遍是部署，跑三遍是验证**。这个性质直接回答 SRE 的三个日常问题：重复执行安全吗？安全，定时任务每小时跑一遍剧本对账，不会把系统越对越乱。出错了从哪续？从头重跑即可，已完成的部分自动跳过。怎么验收？RECAP 的 changed 就是「本次真动了多少处」，变更范围一目了然。

### 与手写脚本的 diff

卷1 第 14 章你写过 Shell 脚本，它们能自动化，但和剧本的差距正卡在幂等性上：

```bash
# 手写脚本常见的两种「越跑越错」
echo "203.0.113.10 vps1" >> /etc/hosts   # 跑三遍，/etc/hosts 里堆三行重复记录
useradd bookuser                          # 第二遍报 already exists，退出码非 0，脚本中断
```

手写脚本要幂等，就得自己写「先查再动」：`grep -q` 判断行在不在、`id -u` 判断用户存不存在——每个动作包一层 if，脚本迅速臃肿且容易漏。Ansible 把「先查再动」内置进了每个模块：`lineinfile` 天然保证「这行有且仅有一条」，`user` 模块天然保证「用户存在即可，不重复建」。**声明式 + 幂等，就是「验收单」类比的数学化：单子发一百遍，成品还是那一件。**

> **警告**：幂等不是 Ansible 的魔法护盾，三个口子要心里有数——`shell`/`command` 模块是命令式逃生门，每次照跑、不查现状；`state: absent` 是删除操作，声明「这文件/目录不该存在」，删错范围不可逆；写死的 `command` 同理。涉及删除与裸命令的任务，务必先用 13.11 的 `--check --diff` 干跑过目，确认它要动的对象和你想的一致。

<br />

## 13.9 变量与 facts：让剧本认得每台机器

**这一节解决什么问题：三十台机器主机名、IP、内存各不相同，一份剧本怎么做到「各发各的，都对号入座」？**

**facts（事实）**是 Ansible 连上每台机器后自动采集的「体检报告」：主机名、系统版本、IP 地址、内存大小、磁盘布局，几百项。开关就是每场戏顶部的 `gather_facts:`（默认 `true`；纯装包场景可设 `false` 提速）。想看报告长什么样，用 setup 模块手动采一次：`ansible webservers -i inventory.ini -m setup -a "filter=ansible_default_ipv4"`——返回的 JSON 里，`ansible_default_ipv4.address` 是默认网卡的 IPv4、`gateway` 是网关、`interface` 是网卡名（示例输出，你的环境会略有不同）。

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

这些 facts 都是**现成的变量**，剧本里直接引用：`{{ ansible_hostname }}` 是主机名、`{{ ansible_default_ipv4.address }}` 是默认网卡 IPv4。变量引用的语法 `{{ }}` 来自 **Jinja2（Ansible 内置的模板引擎）**——花括号就是「填空处」。除了 facts，还能在剧本里自定义 **vars（变量）**：

```yaml
  vars:
    site_domain: book.example.com
    site_root: /srv/www

  tasks:
    - name: 用变量拼一句问候（跑通即删的演示任务）
      ansible.builtin.debug:
        msg: "{{ site_domain }} 的站点根目录在 {{ site_root }}"
```

`debug` 模块只打印不干活，是剧本调试的「临时门牌法」（呼应第 8 章 location 调试的门牌技巧：先看见命中了什么，再删掉）。

变量最大的用武之地是 **template 模块**：文件写成模板（惯例后缀 `.j2`，如 `index.html.j2` 里写 `<h1>{{ ansible_hostname }} 正在服务</h1>`），playbook 里把 copy 换成 `template: { src: index.html.j2, dest: /srv/www/index.html }`，下发时按每台机器的变量填空——三十台机器收到三十份带各自主机名的首页。**一份模板，各发各的**，这就是「让剧本认得每台机器」。

<br />

## 13.10 实战：一条命令完成 nginx 站点上线

**这一节解决什么问题：把卷1 第 16、17 章的手工流程整体翻译成一份 playbook，从此「重建一台一模一样的机器」是一条命令的事。**

先在控制机 book 上建项目目录：

```text
nginx-deploy/
├── inventory.ini          # 主机清单：vps1、vps2
├── playbook.yml           # 主剧本
└── files/
    ├── book.conf          # 站点配置（卷1 第 17 章 17.5 那份）
    └── index.html         # 站点首页（卷1 第 17 章 17.4 那份）
```

`inventory.ini`：

```ini
[webservers]
vps1 ansible_host=203.0.113.10 ansible_user=bookuser
vps2 ansible_host=203.0.113.11 ansible_user=bookuser
```

（若第 7 章 7.3 节的 ~/.ssh/config 里已配好 vps1/vps2 条目，这里可以只写两行别名，地址、用户、密钥全由 config 继承。）

两个 files 直接从卷1 搬家：`files/book.conf` 抄卷1 第 17 章 17.5 节的站点配置原文（`listen 80`、`root /srv/www`、`location = /health` 返回 JSON 那份），`files/index.html` 抄 17.4 节的首页。**已验证的配置不手写第二遍**——这正是「手工趟过一遍，再自动化」的接力（第 15 章 15.8 的方法论）。

主剧本 `playbook.yml`（每条 task 后的注释标明它替代的手工步骤）：

```yaml
---
- name: nginx 站点一键上线（对应卷1 第 16、17 章的手工流程）
  hosts: webservers
  become: true

  tasks:
    - name: 安装 nginx 与 ufw（对应卷1 第 17 章 17.2 的手工 apt install nginx ufw）
      ansible.builtin.apt:
        name: [nginx, ufw]
        state: present
        update_cache: true

    - name: 建站点目录（对应卷1 第 17 章 17.3 的 mkdir + chown）
      ansible.builtin.file:
        path: /srv/www
        state: directory
        owner: bookuser
        mode: "0755"

    - name: 下发站点首页（对应卷1 第 17 章 17.4 的手工写 index.html）
      ansible.builtin.copy:
        src: files/index.html
        dest: /srv/www/index.html
        owner: bookuser
        mode: "0644"

    - name: 下发站点配置（对应卷1 第 17 章 17.5 的手工写 book.conf）
      ansible.builtin.copy:
        src: files/book.conf
        dest: /etc/nginx/sites-available/book.conf
        mode: "0644"
      notify: reload nginx

    - name: 启用站点软链接（对应卷1 第 17 章 17.5 的 ln -s）
      ansible.builtin.file:
        src: /etc/nginx/sites-available/book.conf
        dest: /etc/nginx/sites-enabled/book.conf
        state: link

    - name: 下架默认站点（对应卷1 第 17 章 17.5 的 rm sites-enabled/default）
      ansible.builtin.file:
        path: /etc/nginx/sites-enabled/default
        state: absent

    - name: 校验配置语法（对应卷1 第 17 章 17.5 的 nginx -t）
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: ufw 先放行 OpenSSH（对应卷1 第 16 章 16.1「先放 SSH，再开防火墙」）
      community.general.ufw:
        rule: allow
        name: OpenSSH

    - name: ufw 放行 80/tcp 并启用（对应卷1 第 16 章 16.1 的 ufw allow 80/tcp + ufw enable）
      community.general.ufw:
        rule: allow
        port: "80"
        proto: tcp
        state: enabled

    - name: 启动并自启 nginx（对应卷1 第 13 章的 systemctl enable --now nginx）
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: reload nginx（对应卷1 第 17 章 17.5 的 systemctl reload nginx）
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

三处细节值得说透：

- **顺序即流程**：task 顺序完全对照手工步骤——先装包、再落文件、先验语法（`nginx -t`）、先放 SSH 再启用防火墙，最后启动服务；handler 排在收尾，恰好在「配置已验过」之后才 reload，第 8 章的三步礼仪在剧本里天然成立；
- **`changed_when: false`**：`nginx -t` 是纯检查、不改机器，但 command 模块默认每次报 changed，这行把假变更关掉，报告里不再有噪音（第 15 章 15.8 同款要点）；
- **两条 ufw 一条链**：先 `name: OpenSSH` 保命、再放行 80 并启用——把卷1 第 16 章「先放 SSH 再开墙」的红线写成了代码顺序。

跑法照 13.11 的礼仪：干跑确认后真跑（此处直接给出真跑结果）：

```bash
cd nginx-deploy
ansible-playbook -i inventory.ini playbook.yml
```

示例输出（你的环境会略有不同）：

```text
PLAY [nginx 站点一键上线（对应卷1 第 16、17 章的手工流程）] *******************

TASK [Gathering Facts] *********************************************************
ok: [vps1]
ok: [vps2]

TASK [安装 nginx 与 ufw（对应卷1 第 17 章 17.2 的手工 apt install nginx ufw）] ******
changed: [vps1]
changed: [vps2]
...（中间 9 条任务同理执行）

PLAY RECAP *********************************************************************
vps1 : ok=11   changed=9    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
vps2 : ok=11   changed=9    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：**PLAY** 行报场次（名字就是剧本的 name）；**TASK** 行逐条分镜、每台机器一行结果，第一场 `Gathering Facts` 总是最先上场（13.9 细讲）；最后的 **PLAY RECAP** 是谢幕统计——`ok=11` 是成功任务数（含变更过的），`changed=9` 是其中真动了机器的。**验收先看 RECAP：failed 和 unreachable 必须是 0，changed 要符合预期。**

最后照卷1 第 17 章的验收三连（那章实测过的 curl）逐台冒烟：

```bash
ansible webservers -i inventory.ini -m shell -a "curl -sI http://127.0.0.1/ | head -1; curl -s http://127.0.0.1/health"
```

示例输出（你的环境会略有不同）：

```text
vps1 | CHANGED | rc=0 >>
HTTP/1.1 200 OK
{"status":"ok","service":"book-web"}
vps2 | CHANGED | rc=0 >>
HTTP/1.1 200 OK
{"status":"ok","service":"book-web"}
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

`200 OK` 加熟悉的 health JSON——卷1 第 17 章验收清单上的两项，此刻在两台机器上同时打勾。

<br />

## 13.11 --check 干跑与 --limit 保命

**这一节解决什么问题：剧本对着生产机器跑，怎么确保「它要做的」正是「我以为它要做的」？**

卷1 第 5 章 find 清理时立过「两步走」、第 14 章把「干跑 → 确认 → 真跑」写成脚本的标准结构——对付破坏性命令的礼仪，Ansible 给了官方版本：`--check`。加上它，Ansible **完整走一遍剧本却不动机器**，只汇报「假如真跑，哪些任务会 changed」；再叠加 `--diff`，还会把将要写入的文件改动以 diff 形式打出来（第 7 章 7.12 的 diff 格式）：

```bash
ansible-playbook -i inventory.ini playbook.yml --check --diff
```

示例输出（你的环境会略有不同；假设远端 book.conf 的端口被人手改成了 8081）：

```text
TASK [下发站点配置（对应卷1 第 17 章 17.5 的手工写 book.conf）] *************
--- before: /etc/nginx/sites-available/book.conf
+++ after: /etc/nginx/sites-available/book.conf
@@ -1,4 +1,4 @@
 server {
-    listen 8081;
+    listen 80;
     server_name _;

PLAY RECAP *********************************************************************
vps1 : ok=11   changed=9    unreachable=0    failed=0    ...
```

<!-- 示例输出：VPS/生产场景，实验室环境无法复现 -->

逐段读：`--- before` / `+++ after` 是第 7 章 7.12 节的统一 diff 格式——减号行是将被改掉的、加号行是将要写入的；这个例子一眼看出「有人手改过 8081，干跑剧本会把它拉回 80」。**干跑 RECAP 里的 changed=9 意思是「真跑将动九处」**——逐条对着 task 名读，每一条都在预期内才继续。

完整的生产安检是四连（附录 A.8 收了速查表）：

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check   # ① 剧本语法
ansible-playbook -i inventory.ini playbook.yml --check --diff   # ② 干跑看差异
ansible-playbook -i inventory.ini playbook.yml --limit vps1     # ③ 先只打一台
ansible-playbook -i inventory.ini playbook.yml                  # ④ 再放全量
```

`--limit vps1` 是保命的一道闸门：把本次执行范围强制收缩到点名的主机，inventory 里其余机器一律不碰；配合 13.3 的 `--list-hosts`（跑前先看点名结果），双保险。

> **警告**：playbook 天生指向「清单里的所有机器」。当 inventory 里混有生产机时，**不加 `--limit` 直接跑 playbook 等于向全部生产机广播变更**——手滑、配置错、模块用错，伤害都是全量的。纪律：新剧本、改动过的剧本，第一次真跑必须 `--limit` 点一台灰度机盯完整输出；「全量直跑」只留给验证过的剧本和明确的维护窗口。

> **SRE 贴士**：②③两道安检花的几分钟，永远比事后回滚省下的几小时便宜。特别提醒：`--check` 对 shell/command 模块和 `state: absent` 基本失灵（13.8 说过的三个口子）——剧本里这类任务越多，干跑的参考价值越低，这本身就是一条「该重构成专用模块」的信号。

<br />

## 13.12 roles 与 git：配置即代码

**这一节解决什么问题：剧本长大以后怎么组织？写好的剧本放哪，才能不丢、能审、能协作？**

**role（角色）**是 Ansible 的打包单位——把一类事情（装 nginx、配 ufw、做基线加固）连同它的任务、模板、变量、handler 装进一个标准目录，主剧本只负责「按角色点菜」：

```text
nginx-deploy/
├── inventory.ini              # 主机清单
├── playbook.yml               # 入口剧本：只写「谁、演什么角色」
├── roles/
│   └── nginx/
│       ├── tasks/main.yml     # 装包、下发配置、启动（13.10 的 tasks 搬进来）
│       ├── handlers/main.yml  # reload nginx
│       ├── templates/         # *.j2 模板（13.9）
│       ├── files/             # 原样下发的静态文件
│       └── defaults/main.yml  # 角色默认变量
└── README.md
```

`playbook.yml` 瘦身成三行：`hosts: webservers`、`become: true`、`roles: [nginx]`，Ansible 按目录名自动找 `roles/nginx/tasks/main.yml` 等文件；同一个站点的部署逻辑可以整目录复制给下一个项目。入门阶段不必急着拆 role，但目录结构要先认识：以后读别人的仓库，看到 roles 就知道「戏分好场了」。

最后一个问题：这些文件存在哪？答案沿用卷1 第 7 章 7.12 节的思想——**用文本精确描述一次变更，就能让人读懂、让机器重放**：那里你用 `diff -u` 生成补丁、用 `patch` 应用与撤销；把 inventory、playbook、模板放进 git 仓库，得到的是同一件事的工程化版本。这套「机器的目标状态也是版本库里的代码」的理念叫**基础设施即代码（Infrastructure as Code，IaC）**——本卷第 12 章批判过云控制台「手点三原罪」（不可审计、不可重建、易漂移），playbook 进 git 正是主机侧的解法：每次变更 = 一次提交，谁改的、何时改的、改了哪几行（git diff 就是 7.12 的 diff）全部留痕，「审计黑洞」从根上堵死；出事 `git revert` 回到上一个已知正常的剧本，重跑一遍即完成回滚（幂等性在此兑现）；改生产剧本要提 merge 请求、同事看过 diff 才合入。至此本书的自动化链条完整了：cron 管时间维度的重复（卷1 第 15 章），Ansible 管机器维度的状态，git 管两者的历史。

> **SRE 贴士（生产 vs 实验室）**：实验室里 playbook 放在 /root 下随手改没问题；生产上请把它当代码对待——进 git、走评审、打 tag（如 `v1.3-nginx-baseline`），并与第 15 章 15.11 的变更记录联动：每次变更单里附上对应的 playbook 提交号。三个月后审计问「这台机器的 80 端口是谁、为什么放行的」，你翻 git log 十秒作答，而不是翻聊天记录三天。

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 配置管理 | 手敲三大死穴：会漏、说不清（审计黑洞）、不可重建；「重建一台一模一样的机器」是 SRE 底线 |
| 声明式 | 描述「要什么状态」而非「敲哪些命令」；state 词汇表：present/absent/directory/link/started/reloaded |
| 无 agent 架构 | Ansible 只装控制机；被管机只要 SSH + Python；密钥与 ~/.ssh/config 原样复用，零改造 |
| inventory | ini/yaml 两种写法；组、别名、嵌套组；可只写别名让 ssh config 答其余；--graph/--list-hosts 验收 |
| ad-hoc | `ansible 目标 -m 模块 -a 参数`；ping 验连通、shell 批量执行、apt 装包；三色：绿 ok / 黄 changed / 红 failed |
| playbook | hosts + become + tasks；task 三件套 name/模块/参数；YAML 两空格缩进、绝不用 Tab |
| handler | notify 触发、收尾统一执行且只一次；「改了才 reload」，把 nginx -t → reload 礼仪固化成代码 |
| 幂等性 | 执行一次与多次效果相同（电梯按钮）；第一遍 changed、后两遍 ok；shell/command 与 absent 是例外 |
| 变量与 facts | gather_facts 自动采集机器画像；vars 自定义；template 按 {{ }} 填空，一份模板各发各的 |
| 安检四连 | --syntax-check → --check --diff → --limit 单机 → 全量；新剧本第一次真跑必须 --limit |
| roles 与 git | role 按标准目录打包一类事；playbook 进版本库 = 配置即代码（IaC），可审计、可回滚、可评审 |

本章把卷1 第 17 章那套几十条命令的手工流程，收拢成了一份可重复执行的剧本。下一章（第 14 章《可用性监控入门》）解决部署之后的另一半问题：服务挂了，怎么在用户报障之前先知道；第 15 章综合实战，将把本章的 playbook 用到真实 VPS 上重放全流程。

---

## 动手练习

在自己的 book 云电脑上完成以下练习（book 一台机器即可全部完成：让它既当控制机又当被管机）。

**练习 1（动手）**：`apt install ansible` 后，在项目目录写一份 inventory，把本机收进组（别名 `book`，配 `ansible_connection=local` 表示不走 SSH、直接本机执行）；依次跑 `-m ping`、`-m shell -a "uptime"`、`-m apt -a "name=htop state=present" -b` 三连，逐段读输出；随后**原样重跑第 3 条**，观察 CHANGED 变成 SUCCESS、changed 由 true 变 false——用眼睛验收一遍幂等性。

**练习 2（动手）**：把 13.10 的 playbook 精简出「单机版」（hosts 指向练习 1 的 `book` 组，去掉 ufw 两条——book 的防火墙按卷1 第 16 章已配好，不需要剧本重放），先 `--check --diff` 干跑、逐条读差异，再真跑两遍：第一遍 RECAP 里 changed 有几个？第二遍呢？与 13.8 的三遍实验互相印证。

**练习 3（思考）**：同事说「我们备份脚本都写好了，何必再学 Ansible」。请用本章的语言回答三问：手写脚本与 playbook 在幂等性上的本质差别是什么（提示：先查再动是谁做的）？「重建一台一模一样的机器」分别靠两者如何达成？审计追问「三个月前谁改的 80 端口」时，两者各自的答案在哪里（提示：卷1 第 10 章的「审计黑洞」与 13.12 的 git 提交）？

