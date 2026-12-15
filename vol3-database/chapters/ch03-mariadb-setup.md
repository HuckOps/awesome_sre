---
title: "第 3 章 安装与初识 MariaDB"
sidebarTitle: "第 3 章 MariaDB 安装"
---

# 第 3 章 安装与初识 MariaDB

> 上一章在路边摊（SQLite）把 SQL 练熟了，本章正式开店：一条命令把 **MariaDB** 装起来，看懂它自带了什么、怎么用 systemd 管它、装机安检（安全初始化）五连问答什么，再建好业务库与业务账号、读一遍配置文件地图。装完这章，你的服务器上就有了一个真正常驻运行的数据库——第 4 章起的所有章节都在它身上展开。

> **本章目标**
> - 能一条命令装好 MariaDB，说清装完后系统里多了哪四样东西。
> - 会用 systemctl 查看、设置开机自启，并能解释 mariadb 与 mysql 两个命令名的关系。
> - 能逐条回答 mysql_secure_installation 的每个问题，讲清 unix_socket 免密认证的真相。
> - 会建业务库、发最小权限的业务账号，并能读懂 /etc/mysql/ 配置层级与 50-server.cnf。
> - 知道为什么建库一律 utf8mb4，会用 ss 和数据目录验证 MariaDB 真的在正常工作。

---

## 3.1 开业：一条命令装上 MariaDB

**这一节解决什么问题：把数据库从「一个文件」升级成「一台服务器上常驻的服务」，第一步怎么走？**

回顾第 2 章的类比：SQLite 是路边摊的单据本，MariaDB 是正式餐厅。本章就是**把路边摊搬进正式店面**——有后厨（守护进程）、有传菜口（端口）、有门禁（账号权限）。装修施工还是老手艺：apt（卷 1 第 10 章）。

```bash
apt install mariadb-server
```

示例输出（你的环境会略有不同）：

```text
正在读取软件包列表... 完成
正在分析软件包的依赖关系树... 完成
正在读取状态信息... 完成
将会同时安装下列软件包：
  galera-4 libmariadb3 mariadb-client mariadb-client-11.8
  mariadb-client-core-11.8 mariadb-server-11.8 mariadb-server-core-11.8 socat
建议安装：
  mailx mariadb-test netcat-openbsd tinyca
下列【新】软件包将被安装：
  galera-4 libmariadb3 mariadb-client mariadb-client-11.8
  mariadb-client-core-11.8 mariadb-server-11.8 mariadb-server-core-11.8 socat
  mariadb-server
升级了 0 个软件包，新安装了 9 个软件包，要卸载 0 个软件包，有 0 个软件包未被升级。
需要下载 24.3 MB 的归档。
解压缩后会消耗 178 MB 的额外空间。
...（下载与解压过程略）...
正在设置 mariadb-server-11.8 (1:11.8.1-4) ...
新建用户 'mysql' （UID 107）和用户组 'mysql' ...
created database files /var/lib/mysql/ from system templates ...
正在设置 mariadb-server (1:11.8.1-4) ...
正在处理用于 man-db (2.13.0-1) 的触发器 ...
```

<!-- TODO-VERIFY: apt install mariadb-server -->

输出怎么读：与第 2 章 SQLite 那次「一个小包、不带服务」完全不同——这次 apt 一口气装了 9 个包、占地约 178 MB，并且输出里出现了两个关键动作：**新建了系统用户 mysql**（数据库进程不以 root 身份跑，道理同卷 1 第 6 章的最小权限）和 **created database files /var/lib/mysql/**（初始化了数据目录——账本的仓库开箱即建）。另外注意包名里的版本号 11.8：Debian 13 (trixie) 仓库里是 MariaDB 11.8 系列，以你 `apt` 实际输出为准。

装完之后，系统里多了四样东西，逐样点名：

| 装到了哪里 | 是什么 | 类比 |
| --- | --- | --- |
| mariadbd（守护进程） | 数据库本体，常驻后台提供服务 | 正式开火的后厨 |
| mariadb / mysql（命令行客户端） | 你跟数据库对话的窗口 | 前台点单的窗口 |
| 3306 端口 | 数据库服务监听的端口 | 传菜口 |
| /var/lib/mysql（数据目录） | 所有库表数据落盘的地方 | 账本仓库 |

其中 mariadbd 的名字拆开读：**mariadb + d**，结尾的 d 是 daemon（守护进程）的惯例后缀——和 sshd、nginx 的同类命名一个路数（卷 1 第 13 章讲过 systemd 管的就是这些 d）。

安装过程已经把服务自动拉起来了（Debian 的包安装钩子会顺手 start），可以立刻验一眼进程：

```bash
ps aux | grep mariadbd | grep -v grep
```

示例输出（你的环境会略有不同）：

```text
mysql      1521  0.3  1.4 2214548 113024 ?      Ssl  20:31   0:01 /usr/sbin/mariadbd
```

<!-- TODO-VERIFY: ps aux | grep mariadbd -->

第一列是运行身份 `mysql`——不是 root，包管理器代劳的权限隔离已经生效。至此店面开张，下一节用卷 1 第 13 章学的 systemctl 正式「验店」。

> **SRE 贴士**：留意 apt 输出里「解压缩后会消耗 XX MB 的额外空间」这一行——装数据库前先用 `df -h` 确认磁盘余量是本能动作（卷 1 第 11 章）。数据库是少数「装完还要长期长大」的软件，磁盘规划宁多勿少；你实验机 book 的 16G 根分区本来就紧（卷 3 开篇实测约 94%），装前看一眼、装后再看一眼，心里就有数了。

<br />

## 3.2 验店：systemctl 看状态、设自启

**这一节解决什么问题：数据库是常驻服务了，它此刻活着吗？重启机器后它自己会醒来吗？**

手法完全是卷 1 第 13 章的老三样——systemd 把数据库当成普通服务管，没有任何特殊待遇。先看状态：

```bash
systemctl status mariadb
```

示例输出（你的环境会略有不同）：

```text
● mariadb.service - MariaDB 11.8.1 database server
     Loaded: loaded (/usr/lib/systemd/system/mariadb.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-15 20:31:07 CST; 2min 4s ago
       Docs: man:mariadbd(8)
             https://mariadb.com/kb/en/library/systemd/
    Process: 1489 ExecStartPre=/usr/bin/install -d -o mysql -g mysql /run/mysqld (code=exited, status=0/SUCCESS)
   Main PID: 1521 (mariadbd)
     Status: "Taking your SQL requests now..."
      Tasks: 10 (limit: 4652)
     Memory: 62.4M
        CPU: 1.304s
     CGroup: /system.slice/mariadb.service
             └─1521 /usr/sbin/mariadbd
```

<!-- TODO-VERIFY: systemctl status mariadb -->

逐行挑重点：`Active: active (running)`——活着；`Loaded: ... enabled`——开机自启已就位（Debian 安装包替你 enable 过了）；`Main PID: 1521 (mariadbd)`——主进程就是 3.1 节 ps 里那个；`Status: "Taking your SQL requests now..."`——MariaDB 自己挂在 systemd 上的状态语，一句「正在接单」，比什么都直观。这个报文格式在卷 1 第 13 章 13.2 节逐字段讲过，此处不赘述。

自启确认与手动开关（如机器上显示不是 enabled，补一句 enable 即可）：

```bash
systemctl is-enabled mariadb
systemctl enable mariadb
```

示例输出（你的环境会略有不同）：

```text
enabled
Synchronizing state of mariadb.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable mariadb
```

<!-- TODO-VERIFY: systemctl is-enabled mariadb -->

以后你还会用到卷 1 第 13 章的 `restart`（改完配置生效，3.7 节就有它的戏份）和 `stop`（3.10 节卸载前要用）。对数据库来说，这四个动作的标准翻译是：status 看店、enable 长期营业、restart 重新开灶、stop 歇业。

**命令名的「同义词」关系**要专门说清，因为网上教程两套名字混着用：MariaDB 是从 MySQL 分支出来的项目（2010 年起，沿用 MySQL 的协议与生态），为了照顾老用户，**命令行工具同时提供两套名字**——新名字 mariadb、mariadbd、mariadb-dump、mariadb-admin，和兼容旧名 mysql、mysqld、mysqldump、mysqladmin，后者是前者的别名，指向同一个程序。同理 `mysql_secure_installation` 也有新名 `mariadb-secure-installation`。本书正文用 mariadb 系新名，你看到 mysql 系老名时，当同义词读即可。

> **SRE 贴士**：判断一台陌生机器上跑的是什么数据库，`systemctl status mariadb`、`systemctl status mysql`、`ps aux | grep -E 'mariadbd|mysqld'` 三连一下就见分晓——服务名和进程名会告诉你它是 MariaDB 还是 Oracle MySQL、版本几何。接手即排障，这算标准起手式。

<br />

## 3.3 开店安检：mysql_secure_installation 逐问解读

**这一节解决什么问题：数据库装完自带一批「出厂设置」，哪些是安全隐患？官方安检脚本会问你七个问题，每个怎么答、为什么这么答？**

MariaDB 自带一个交互式安全初始化脚本——**mysql_secure_installation**（新名 mariadb-secure-installation，同一程序），做的事是把「出厂默认」里不适合对外营业的部分清一遍。类比新店开张前的**安检**：试吃的样品撤掉、员工通道上锁、后门贴封条。在 root@book 下直接跑（Debian 上 root 走 unix_socket 免密，不需要密码就能进数据库，3.4 节揭秘）：

```bash
mysql_secure_installation
```

这是一段问答题，全程七个问题。先看完整会话的示例输出（你的环境会略有不同）：

```text
NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!

Enter current password for root (enter for none):
OK, successfully used password, moving on...

Setting the root password or using the unix_socket ensures that nobody
can log into the MariaDB root user without the proper authorisation.

Switch to unix_socket authentication [Y/n] Y
Enabled successfully!

Change the root password? [Y/n] n
 ... skipping.

By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n] Y
 ... Success!

Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n] Y
 ... Success!

By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n] Y
 ... Success!

Reload privilege tables now? [Y/n] Y
 ... Success!

Cleaning up...

All done!  If you've completed all of the above steps, your MariaDB
installation should now be secure.

Thanks for using MariaDB!
```

<!-- TODO-VERIFY: mysql_secure_installation 全程问答 -->

七问逐条过，每问答什么、为什么：

1. **Enter current password for root（当前 root 密码）**——Debian 刚装完时数据库 root 没设密码，**直接回车**过；脚本提示 OK。若你已在别处设过密码，这里就输那个密码。
2. **Switch to unix_socket authentication?（改用 unix_socket 认证？）——答 Y**。让数据库 root 用「操作系统的身份」认证，不依赖密码。Debian 安装时默认已启用，答 Y 是确认统一。为什么这是好东西，3.4 节整节讲。
3. **Change the root password?（给 root 设密码？）**——Debian 上答 **n** 也可以：unix_socket 已经把「不让人随便进」这件事管住了，root 免密反而是日常便利。注意前提是你在用 unix_socket（第 2 问答了 Y）；在没启用 unix_socket 的环境（如某些老系统、容器），这题**必须 Y** 并设强密码。
4. **Remove anonymous users?（删除匿名用户？）——答 Y**。出厂自带「不报名就能进店试吃」的匿名账号，纯为测试方便；生产上留它等于大门常开。删。
5. **Disallow root login remotely?（禁止 root 远程登录？）——答 Y**。root 只允许在本机（localhost）连。数据库管理员从远方来怎么办？走 SSH 隧道等加密通道，而不是把数据库 root 暴露在网络上——卷 2 第 7 章的 SSH 功夫在本卷第 5 章会正式接上。
6. **Remove test database and access to it?（删除 test 测试库？）——答 Y**。出厂自带一个谁都能写的 test 库。Debian 打包时通常根本没建这个库（脚本会答「skipping」或直接成功），答 Y 是幂等的——有则删、无则过，总之确保它不存在。
7. **Reload privilege tables now?（立即刷新权限表？）——答 Y**。让上面所有改动**当场生效**。脚本本身改的是权限表数据，刷新相当于把新门禁规则重新载入门禁系统。

安检通过，店里不留任何「样品间」「后门」「匿名食客」。

> **警告**：mysql_secure_installation 改的是**权限配置**，跑一次只要一分钟，但它防的是经年累月的大窟窿。任何新装的 MariaDB/MySQL，安装后的第一件事就是跑它——这条纪律在生产上没有例外。装完不安检直接对外的数据库，是被扫描器盯上的重点目标。

<br />

## 3.4 unix_socket 认证专段：root 免密的真相

**这一节解决什么问题：安检时 root 没设密码，为什么 `mariadb -u root` 直接就进去了？这不是裸奔吗？**

不裸奔，因为认证换了一套玩法。先看现象：root@book 下敲 `mariadb -u root`，回车即入，全程没问密码。玄机在 **unix_socket 认证**——数据库不再校验「你说你是对的」（密码），而是问操作系统「**对面这个进程到底是谁家的**」。

```mermaid
flowchart LR
    A["root@book 敲下<br/>mariadb -u root"] --> B["连接走 unix socket<br/>/run/mysqld/mysqld.sock"]
    B --> C["mariadbd 请内核查对端身份<br/>这个进程的 uid 是谁？"]
    C --> D["uid=0 → 放行为数据库 root<br/>店长刷脸进后厨"]
```

拆开讲。unix socket（**Unix 域套接字**）是同一台机器上两个进程之间的本地通话线路，根本不出网卡——MariaDB 默认开的线路是 `/run/mysqld/mysqld.sock`。这条线路有个天然优势：内核知道线路两端各是哪个进程、属于哪个用户。unix_socket 认证用的就是这个：**你以系统里某个用户身份登录，用该用户身份去连数据库里同名的账号，内核验明正身，免密放行**。系统 root 连数据库 root，(uid=0 对 uid=0)——「店长刷脸进后厨」，脸就是操作系统内核出具的身份证明，伪造不了。

和密码认证对比一下，各自管住什么：

| | 密码认证 | unix_socket 认证 |
| --- | --- | --- |
| 验什么 | 你知道什么（口令） | 你是谁（操作系统身份） |
| 通信线路 | 本地 socket 或网络 | 仅本地 socket，出不了机器 |
| 谁能连 | 任何知道口令的连接 | 与数据库账号同名的系统用户 |
| 典型用途 | 应用连库、远程管理 | 系统管理员本机维护 |

一句话：unix_socket 把「口令可能被猜、被泄」这个风险类别整个消灭了——**没有口令可猜**。这与卷 1 第 6 章 sudo 的哲学同源：认证交给更底层、更难伪造的凭据。

**那什么时候需要另建带密码的账号？** 三种场景，unix_socket 一律帮不上忙，这正是下一节建业务账号的原因：

1. **应用来连**——WordPress 这类程序跑在 www-data 身份下、且往往在另一台机器或容器里，总不能让它都借用系统用户同名身份；应用连库的标准姿势是「专用账号 + 密码」。
2. **cron 与脚本**——定时任务若以非 root 用户跑，连库就要有对应权限的账号（而不是借用 root 的脸）。
3. **非 root 管理员**——团队里给你开个受限运维账号，同样走密码。

> **SRE 贴士**：`SELECT User, Host, plugin FROM mysql.user;` 能看到每个账号用哪套认证（plugin 列显示 unix_socket 或 mysql_native_password）——接手新机器时查一眼，root 到底怎么进的库就有数了。unix_socket 是 Debian 系的默认姿势，Red Hat 系的老环境则常用「root + 密码」，遇到别惊讶，原理相同、凭据不同。

<br />

## 3.5 建业务库、发业务账号：GRANT 最小授权

**这一节解决什么问题：日常业务（和后面的应用）该用什么身份连库？怎么做到「权限只够干活、不多一分」？**

root 是管理账号，相当于店长——但店长不该亲自端盘子。业务要有自己的库和自己的账号，权限按卷 1 第 6 章那条铁律来：**最小权限（Least Privilege）——每个账号只拥有完成它工作所必需的最小权限，不多给一分**。

先用 root 进库，建业务库 shop（本书后续章节的演示库）：

```sql
mariadb -u root
```

示例输出（你的环境会略有不同）：

```text
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 11
Server version: 11.8.1-MariaDB-4 Debian 13

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]>
```

<!-- TODO-VERIFY: mariadb -u root 登录提示符 -->

在 `MariaDB [(none)]>` 里依次执行（第 2 章的 SQL 都认得，新面孔只有三条 DCL）：

```sql
CREATE DATABASE shop DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'app'@'localhost' IDENTIFIED BY 'DEMO-ONLY-CHANGE-ME';
GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'app'@'localhost';
```

示例输出（你的环境会略有不同）：

```text
Query OK, 1 row affected (0.001 sec)

Query OK, 0 rows affected (0.002 sec)

Query OK, 0 rows affected (0.002 sec)
```

<!-- TODO-VERIFY: CREATE DATABASE / CREATE USER / GRANT 三连 -->

三条各是干什么的：`CREATE DATABASE` 建库，顺手把默认字符集定为 utf8mb4（为什么必须 utf8mb4，3.8 节专段）；`CREATE USER 'app'@'localhost'` 建账号——注意完整账号名是「用户名 + @ + 允许的来源」，`'app'@'localhost'` 表示这个账号**只允许从本机连接**；`GRANT ... ON shop.*` 发门禁卡：只授查、插、改、删四种**数据操作**权限，范围仅限 shop 库（`shop.*` 里的星号指库内所有表）。

特意**没授**的权限同样是重点：DROP TABLE（拆菜单）、DELETE 之外的整库清除、GRANT（给别人发卡）、FILE（读写服务器文件）……app 账号一概没有。它是个「只能端盘子的服务员」——哪天应用被攻破、口令泄露，攻击者拿到的也只是这张受限卡，动不了别家柜台、拆不了店面。这就是最小授权在数据库侧的落地，和卷 1 第 6 章「Web 服务的账号不需要读 /root」是同一条原理。

验证发卡结果：

```sql
SHOW GRANTS FOR 'app'@'localhost';
```

示例输出（你的环境会略有不同）：

```text
+-----------------------------------------------------------------------------+
| Grants for app@localhost                                                    |
+-----------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `app`@`localhost` IDENTIFIED BY PASSWORD '*B1A2...'   |
| GRANT SELECT, INSERT, UPDATE, DELETE ON `shop`.* TO `app`@`localhost`       |
+-----------------------------------------------------------------------------+
2 rows in set (0.000 sec)
```

<!-- TODO-VERIFY: SHOW GRANTS FOR 'app'@'localhost' -->

两张卡读出来：第一行是「入场资格」（USAGE 表示无任何实质权限，仅表示账号存在）加口令的加密指纹；第二行才是实质授权，与刚才 GRANT 的一字不差。收权与销号也各有一句，先记名字、第 5 章安全加固会实战：`REVOKE DELETE ON shop.* FROM 'app'@'localhost';`（收回一种权限）、`DROP USER 'app'@'localhost';`（销号）。

> **警告**：上面 `'DEMO-ONLY-CHANGE-ME'` 是**演示占位口令，请勿照抄到任何环境**。生产口令从密码管理器来、按第 5 章的口令策略生成；并且坚持「一库一号」——每个业务用自己的账号，别共用。口令一旦进了配置文件或代码仓库，视为已泄露，立刻轮换。

> **SRE 贴士**：顺手辟个谣——老教程在 GRANT 后总加一句 `FLUSH PRIVILEGES;`，那是「直接改权限表」的老办法留下的习惯；现代 MariaDB 里 GRANT/REVOKE 语句**即时生效**，不需要 FLUSH。你只会在 mysql_secure_installation 最后一问（它批量改权限表）和手工改表时才需要刷新权限。知道典故，别照搬仪式。

<br />

## 3.6 登录方式三连：同一扇门的三种进法

**这一节解决什么问题：账号有了，实际登录怎么敲？为什么有人免密、有人要密码、有人连门都找不到？**

标准三连，逐个走一遍。

**第一连：root 本机免密（unix_socket 通道）。** 3.4 节揭秘过的那条路：

```bash
mariadb -u root
```

示例输出（你的环境会略有不同）：

```text
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Server version: 11.8.1-MariaDB-4 Debian 13

MariaDB [(none)]>
```

<!-- TODO-VERIFY: mariadb -u root 免密进入 -->

root@book 身份下不问密码，直接进。这是系统管理员的日常维护通道。

**第二连：业务账号密码登录。** 换 app 账号，`-p` 表示「口令走交互输入，别写在命令行里」：

```bash
mariadb -u app -p
```

示例输出（你的环境会略有不同）：

```text
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.

MariaDB [(none)]> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| shop               |
+--------------------+
2 rows in set (0.000 sec)
```

<!-- TODO-VERIFY: mariadb -u app -p 登录并 SHOW DATABASES -->

输入口令时屏幕不回显（防偷窥，老规矩）。重点看 `SHOW DATABASES` 的结果：app 账号只看得见 `information_schema`（系统的目录索引，人人可见）和自己的 shop——**mysql（权限库）、performance_schema（性能库）通通看不见**。对比 root 登录后同一命令能看到全部，最小权限的「世界大小」差异一目了然。选库用 `USE shop;`（第 2 章提过），之后提示符变成 `MariaDB [shop]>`。

**第三连：远程登录——本卷先不做。** 假如你在另一台机器上敲 `mariadb -h 203.0.113.10 -u app -p`，会连不上，而且是**双重拒之门外**：

```mermaid
flowchart TD
    A["外部机器想连 3306"] --> B{"第一道门<br/>bind-address 127.0.0.1<br/> MariaDB 只听本机回环"}
    B -->|"根本不在网线上"| C["连接拒绝"]
    D["就算改成监听外网"] --> E{"第二道门<br/>'app'@'localhost'<br/> 只允许 localhost 来源"}
    E -->|"非 localhost 来源"| F["账号直接不认"]
```

这不是故障，是精心设计：**生产数据库的门不该直接开在公网上**。真有远程管理需求，标准方案是先建 SSH 隧道再连库（卷 2 第 7 章的 SSH 功夫），本卷第 5 章安全加固会专门落地这套方案。顺带一提实验环境的巧合：InstaBox 平台发布端口限 1024–65535，3306 本就在可发布范围之外——但别指望平台限制当安全屏障，bind-address 和账号来源才是你手里的两把锁。

> **警告**：永远不要为了图方便把 root 改成可远程、或把 bind-address 改成 0.0.0.0 直接暴露公网。互联网上的数据库端口扫描是 7×24 小时的自动化行为，裸露的 3306 通常在几小时内就会被探测、爆破。「先 SSH 隧道、再谈远程」是底线方案。

<br />

## 3.7 配置文件地图：/etc/mysql/ 的层级与 50-server.cnf

**这一节解决什么问题：想调数据库行为（监听地址、字符集、数据目录），配置文件在哪、读哪份、怎么改才生效？**

先看地图。Debian 把 MariaDB 的配置组织成「总入口 + 分主题小文件」的两层结构：

```bash
cat /etc/mysql/my.cnf
ls /etc/mysql/conf.d/ /etc/mysql/mariadb.conf.d/
```

示例输出（你的环境会略有不同）：

```text
# /etc/mysql/my.cnf 的关键内容
[client]
port            = 3306
socket          = /run/mysqld/mysqld.sock

[mysqld]
user            = mysql
bind-address    = 127.0.0.1
skip-external-locking

# 以下两行把子目录的配置拉进来
!includedir /etc/mysql/conf.d/
!includedir /etc/mysql/mariadb.conf.d/

/etc/mysql/conf.d/:
mysql.cnf  mysqldump.cnf

/etc/mysql/mariadb.conf.d/:
05-client.cnf  50-client.cnf  50-mysql-clients.cnf
50-server.cnf  60-galera.cnf
```

<!-- TODO-VERIFY: cat /etc/mysql/my.cnf 与 ls 配置目录 -->

读法：`my.cnf` 是总入口，末尾两条 `!includedir` 指令把两个子目录**整包拉进配置**——这与卷 1 第 13 章 systemd 的 drop-in 目录异曲同工（主配置 + 分主题小文件）。`mariadb.conf.d/` 里文件名带数字前缀，**按数字顺序依次加载，后加载的同名设置覆盖先加载的**：05 系客户端配置在前，50-server.cnf 是服务器主配置，60-galera.cnf（集群，本卷不涉及）殿后。改哪个文件？**日常调服务器行为，动 50-server.cnf**；想留总入口干净，也可以按 systemd drop-in 的思路另起小文件——初学阶段先读透 50-server.cnf。

打开它逐段读（节选，注释是原文自带的英文说明，这里译成中文注解）：

```ini
[mysqld]
user            = mysql
pid-file        = /run/mysqld/mysqld.pid
basedir         = /usr
datadir         = /var/lib/mysql
tmpdir          = /tmp
lc-messages-dir = /usr/share/mysql

bind-address            = 127.0.0.1
port                    = 3306

character-set-server  = utf8mb4
collation-server      = utf8mb4_general_ci
```

<!-- TODO-VERIFY: cat /etc/mysql/mariadb.conf.d/50-server.cnf -->

四个必懂的设置，逐个过：

- **bind-address = 127.0.0.1**——监听地址定为**本机回环**。这就是 3.6 节「远程连不上」的第一道门的来源：数据库只在本机网线上等客，网卡上的外部请求一概不理。想远程？走 SSH 隧道（第 5 章），不改这里。
- **port = 3306**——传菜口的门牌号，MySQL 生态的约定端口，知道即可、不用改。
- **datadir = /var/lib/mysql**——账本仓库的位置，所有库表文件都落在这里（3.9 节去仓库看看）。磁盘要扩容、要单独挂盘时，动的就是它。
- **character-set-server = utf8mb4**——服务器默认字符集，Debian 打包已替你设好（3.8 节专讲为什么这行性命攸关）。`[mysqld]` 是小节标题，和 systemd unit 文件的段落写法同款——一个中括号圈起一组设置。

改完配置想生效，不是 reload 而是 **restart**（MariaDB 不支持热加载这份主配置）：`systemctl restart mariadb`。改配置前先备份原文件、改完先 `systemctl status mariadb` 确认进程活着——服务没起来，第一件事回滚配置再看报错（`journalctl -u mariadb`，卷 1 第 13 章 13.2 节的看日志手法）。

> **SRE 贴士**：「这台机器的 MariaDB 到底生效了什么配置」，别猜，问数据库本人：`mariadb -u root -e "SHOW VARIABLES LIKE 'bind_address';"`（`-e` 表示执行完就退出，适合脚本）。SHOW VARIABLES 看到的是运行时真值——配置文件写错路径、被别处覆盖、改了忘重启，都逃不过它的一句实话。排障时「文件说」和「运行说」对不上，以「运行说」为准，再去追为什么。

<br />

## 3.8 utf8mb4 专段：为什么建库一律 utf8mb4

**这一节解决什么问题：老教程常写 `CHARACTER SET utf8`，本章却处处 utf8mb4——多出来的 mb4 是什么？不照办会出什么事故？**

先补历史课。Unicode 给每个字符编号，UTF-8 是「用 1~4 个字节表示一个字符」的编码方案——一个汉字 3 字节，一个 emoji 4 字节。而 **MySQL 生态里名字叫 utf8 的字符集是个历史谎言：它最多只存 3 字节**，完整版叫 **utf8mb4**（mb = most bytes，最多字节数 4）。原因是上古时代 MySQL 的实现只做了 3 字节，等 4 字节字符（emoji、部分生僻字、少数民族文字）流行时，改名来不及，只好另起 utf8mb4 这个名字。MariaDB 继承了这套命名，`utf8` 至今是 utf8mb3 的别名。

用账本类比：老账本每格只画了三行高——普通汉字够写，emoji 要占四行，**要么拒收、要么把第四行裁掉，存进去就是乱码**。事故现场长这样（故意建一张 utf8 库复现）：

```sql
CREATE DATABASE old_style DEFAULT CHARACTER SET utf8;
USE old_style;
CREATE TABLE msgs (content VARCHAR(50)) DEFAULT CHARSET utf8;
INSERT INTO msgs VALUES ('今天心情不错');
INSERT INTO msgs VALUES ('今天心情😀');
```

示例输出（你的环境会略有不同）：

```text
Query OK, 1 row affected (0.002 sec)

Query OK, 1 row affected (0.002 sec)

Query OK, 1 row affected (0.002 sec)

ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x98\x80' for column 'content' at row 1
```

<!-- TODO-VERIFY: utf8 表插入 emoji 报 ERROR 1366 -->

前一句汉字顺利入库；第二句带着 emoji 的直接被拒：报错里的 `\xF0\x9F\x98\x80` 正是 emoji😀 的 4 字节 UTF-8 编码——三行高的格子装不下。更糟的变体是「宽进窄存」：某些老配置不报错，把第四字节**裁掉入库**，用户存了个带表情的昵称，读出来是半截乱码，客服查三天。两类结局都源于同一个错误：建库建表时用了 utf8。

对照验证——用 utf8mb4 建的库，emoji 从容入库：

```sql
USE shop;
CREATE TABLE msgs (content VARCHAR(50)) DEFAULT CHARSET utf8mb4;
INSERT INTO msgs VALUES ('今天心情😀');
SELECT * FROM msgs;
```

示例输出（你的环境会略有不同）：

```text
Query OK, 0 rows affected (0.003 sec)

Query OK, 1 row affected (0.001 sec)

+--------------------+
| content            |
+--------------------+
| 今天心情😀         |
+--------------------+
1 row in set (0.000 sec)
```

<!-- TODO-VERIFY: utf8mb4 表插入 emoji 并 SELECT 回显 -->

**实践铁律三处全对齐**：库的默认字符集（3.5 节 `CREATE DATABASE ... utf8mb4` 已做）、表的字符集（继承库）、**连接的字符集**（客户端与服务器会话用的编码）。Debian 打包在 50-server.cnf 和 client.cnf 里都默认 utf8mb4，你顺着本书路径走不会踩坑；要警惕的是抄来的老 SQL 和第三方应用的自建表——见到 `CHARACTER SET utf8` 就换成 utf8mb4，成本为零、事故免单。核查手段两句：`SHOW VARIABLES LIKE 'character%';` 看服务器与连接编码，`SHOW CREATE TABLE 表名;` 看每张表的实际字符集。

> **SRE 贴士**：判断要不要管字符集，一个残酷的经验法则——**中文互联网产品 100% 会遇到 emoji**（昵称、评论、聊天记录）。所以「建库默认 utf8mb4」不是偏好，是默认正确答案；面试被问「utf8 和 utf8mb4 区别」，答「utf8 是三字节历史残骸，完整实现叫 utf8mb4，建库一律 utf8mb4」就拿到满分。

<br />

## 3.9 验证与巡检：端口、进程、数据目录

**这一节解决什么问题：装完了、安检过了，SRE 视角的「验收清单」长什么样？拿什么证明数据库真的在正常工作？**

三道验证，从网络层到磁盘层。

**第一道：端口在听，且只听本机。** 用卷 2 第 2 章的 ss 验证监听：

```bash
ss -tulnp | grep 3306
```

示例输出（你的环境会略有不同）：

```text
tcp   LISTEN 0      80    127.0.0.1:3306   0.0.0.0:*   users:(("mariadbd",pid=1521,fd=18))
```

<!-- TODO-VERIFY: ss -tulnp | grep 3306 -->

读法照旧：LISTEN 在听；`127.0.0.1:3306` 只绑回环（bind-address 的效果，第二道防线看得见摸得着）；`users:(("mariadbd",pid=1521,...))` 是 mariadbd 进程在持有此端口。两个注意点：其一，**这条行只有装了并启动了 MariaDB 才会出现**——没装前 grep 3306 是空输出，空即是「没在听」；其二，只有一行 IPv4 而没有 `::1:3306`（IPv6 回环），也是 bind-address=127.0.0.1 的正常表现，不是故障。把这条命令写进巡检脚本，「数据库端口异常」比用户投诉早一步知道（卷 2 第 14 章监控入门的思路，本卷第 8 章会专门做数据库版）。

**第二道：数据目录一瞥。** 去账本仓库看看（3.7 节 datadir 指的位置）：

```bash
ls -la /var/lib/mysql/
```

示例输出（你的环境会略有不同）：

```text
总用量 4100
drwxr-xr-x  5 mysql mysql     4096 12月 15 20:31 .
drwxr-xr-x 35 root  root      4096 12月 15 20:30 ..
drwx------  2 mysql mysql     4096 12月 15 20:31 mysql
drwx------  2 mysql mysql     4096 12月 15 20:31 performance_schema
-rw-rw----  1 mysql mysql 10485760 12月 15 20:32 ibdata1
-rw-rw----  1 mysql mysql    16384 12月 15 20:32 aria_log.00000001
-rw-rw----  1 mysql mysql      116 12月 15 20:31 aria_log_control
-rw-r-----  1 mysql mysql        6 12月 15 20:31 debian-11.8.flag
-rw-rw----  1 mysql mysql    24576 12月 15 20:32 tc.log
```

<!-- TODO-VERIFY: ls -la /var/lib/mysql/ -->

认几个关键住户：`mysql/` 和 `performance_schema/` 是两个系统库的目录——**MariaDB 里一个数据库对应一个子目录**，以后你建的 shop 库也会在这里有自己的目录；`ibdata1` 是 InnoDB 存储引擎的公共表空间（数据真身之一）；`aria_log.*` 是 MariaDB 系统 Aria 引擎的日志。这个目录整体透露一个重要事实：**账本就是普通文件，躺在普通目录里**——备份的本质（第 4 章）就是把这些文件安全地拷走，恢复的本质是把它们放回去；目录权限是 mysql:mysql 且严格限内（drwx------），谁也别想来手改。3.5 节建好的 shop 库，此刻 `ls /var/lib/mysql/` 应已多出一个 shop 目录。

**第三道：故障时的第一现场。** 出问题先问 systemd（卷 1 第 13 章手法）：`systemctl status mariadb` 看进程，`journalctl -u mariadb -n 50` 看日志尾巴——「起不来」的九成原因都在日志里写着（常见如 datadir 权限被改坏、配置文件语法错、磁盘满）。

> **SRE 贴士**：把「验证三连」变成肌肉记忆——`systemctl is-active mariadb`、`ss -tulnp | grep 3306`、`mariadb -u root -e "SHOW DATABASES;"`，三条命令 10 秒内完成「进程、端口、可服务」三层体检。任何「网站连不上数据库」的告警，先跑这三连把问题定位到「库没起」「端口没听」还是「库活着但数据层有错」，比一头扎进应用日志高效得多。

至此店已开张、验收合格。但 SRE 的仪式感要留给最后一步：**看着 /var/lib/mysql 想一想备份**。文件再多再整齐都不足为惧，可怕的是这些文件只有一个副本、且和数据库住在同一块盘上。下一章（第 4 章）整章只讲一件事：怎么让这套账本在磁盘损坏、手滑删库、机器失联时都能找回来。从今天起养成条件反射：动数据库之前，先问「备份在哪」。

<br />

## 3.10 卸载与重装实验：练手房的特权

**这一节解决什么问题：练坏了想推倒重来，或者想把数据库从这台机器干净地撤掉，怎么操作？**

实验机 book 是练手房，随时可以拆了重盖。完整拆除用 purge（连配置一起删）加自动清理依赖：

```bash
systemctl stop mariadb
apt purge --autoremove mariadb-server
```

示例输出（你的环境会略有不同）：

```text
正在读取软件包列表... 完成
下列软件包将被【卸载】：
  galera-4* libmariadb3* mariadb-client* mariadb-client-11.8* mariadb-client-core-11.8*
  mariadb-server* mariadb-server-11.8* mariadb-server-core-11.8* socat*
升级了 0 个软件包，新安装了 0 个软件包，要卸载 9 个软件包，有 0 个软件包未被升级。
...（卸载过程略）...
正在清除 mariadb-server-11.8 (1:11.8.1-4) ...
Removing database files in /var/lib/mysql/ ...
正在清除 mariadb-server (1:11.8.1-4) ...
```

<!-- TODO-VERIFY: apt purge --autoremove mariadb-server -->

盯住关键一行：`Removing database files in /var/lib/mysql/ ...`——**purge 会连数据目录一起删，里面的库、表、所有数据全部清零**。这正是 3.9 节「数据是普通文件」的反面教材：文件能整体拷走，也能被一条命令整体抹掉。包名后的星号是 apt 对「连配置一起清（purge）」的标记。

重装就是把第 3 章前半章再走一遍：`apt install mariadb-server` → 空库全新 → `mysql_secure_installation` 重新安检 → 建库建号。把整个「安装 → 安检 → 建库 → 卸载 → 重装」流程亲手走两轮，MariaDB 在系统里的存在形态就刻进脑子了——这轮排练在第 13 章容灾演练里还有升级版（模拟「机器没了」而不仅是「软件没了」）。

> **警告**：`apt purge` 删数据库数据不问第二遍，也没有回收站。**生产机器上永远不存在「purge 试试」这个动作**——生产卸载的正确顺序是：完整备份并异地验证 → 摘除业务流量 → 才谈卸载。实验机上做本节练习前，若 demo.db 或 shop 库里攒了你想留的东西，先按第 4 章的方法导出。

> **SRE 贴士**：生产 vs 实验室在本节的分野最鲜明——实验室鼓励你随意拆装，因为「看一个服务从有到无、再从无到有」本身就是排障训练；生产上则把卸载视为一次正式变更：有工单、有备份、有回滚方案、有第二人复核。同一个命令，在两种环境里是两种完全不同的行为等级，这是 SRE 的环境敏感度。

<br />

---

## 本章小结

| 知识点 | 核心要点 |
| --- | --- |
| 安装 | `apt install mariadb-server` 一条命令；装完四件套：mariadbd 守护进程、mariadb/mysql 客户端、3306 端口、/var/lib/mysql 数据目录；进程以 mysql 用户跑 |
| 服务管理 | 卷 1 第 13 章老三样：status 看店、enable 长期营业（Debian 已默认）、restart 重新开灶、stop 歇业；Status「Taking your SQL requests now...」= 正在接单 |
| 命令名 | MariaDB 是 MySQL 分支；mariadb/mariadbd/mariadb-dump 与 mysql/mysqld/mysqldump 同义并存，新名旧名指同一程序 |
| 安检七问 | unix_socket 答 Y；root 密码 Debian 下可 n；匿名用户/root 远程/test 库/刷新权限表四连 Y——新装必跑，生产无例外 |
| unix_socket | 内核验明对端进程 uid，系统 root 对数据库 root 免密进店；仅限本地 socket；应用连库、cron、非 root 管理员需另建密码账号 |
| 最小授权 | 一库一号：CREATE DATABASE + CREATE USER 'app'@'localhost' + GRANT SELECT/INSERT/UPDATE/DELETE ON shop.*；没授的权限与授了的同样重要；口令是演示占位，勿照抄 |
| 登录三连 | root 本机免密（socket）、app 密码登录（-p）、远程本卷不做（第 5 章 SSH 隧道）；SHOW DATABASES 的世界大小随权限不同 |
| 配置地图 | /etc/mysql/my.cnf 总入口 + !includedir 两级；服务器行为看 mariadb.conf.d/50-server.cnf；bind-address 127.0.0.1、port 3306、datadir、character-set-server utf8mb4；改后 restart 生效 |
| utf8mb4 | MySQL 生态的 utf8 只有三字节，emoji 四字节装不下；库、表、连接三处对齐 utf8mb4，建库默认 utf8mb4 是默认正确答案 |
| 验收三连 | ss 见 127.0.0.1:3306（装后才有此行）、数据目录一库一目录、systemctl+journalctl 看故障现场 |
| 卸载重装 | apt purge --autoremove 连 /var/lib/mysql 一起清零；实验机福利，生产视为正式变更且先备份 |

下一章把「备份」当成头等大事：/var/lib/mysql 里的账本，怎么安全地拷走、怎么在磁盘坏掉和手滑删库时完整地放回来。

---

## 动手练习

**练习 1（全流程重演）**：从 `apt purge --autoremove mariadb-server` 开始（确认是实验机且无要保留的数据），完成「重装 → 安检 → 建库 shop → 建号 app → GRANT 最小授权」全流程，最后把 `SHOW GRANTS FOR 'app'@'localhost';` 的输出抄下来，逐行解释：GRANT USAGE 是什么、第二条授了什么、@ 后面的 localhost 管住什么。

**练习 2（权限世界对比）**：分别用 root（免密）和 app（密码）登录，各自执行 `SHOW DATABASES;` 和 `USE mysql;`，把两个账号看到的世界记录成一张对比表。解释：为什么 app 连 mysql 这个库的名字都看不见？如果业务反馈「app 账号读不到某张表」，按本章所学列出你排查的前三步。

**练习 3（配置寻宝与验证）**：用 `grep -rn "bind-address" /etc/mysql/` 找出所有出现位置，结合 3.7 节的加载顺序判断哪一处最终生效；再用 `mariadb -u root -e "SHOW VARIABLES LIKE 'bind_address';"` 和 `ss -tulnp | grep 3306` 双重验证运行时真值。若有人建议把 bind-address 改成 0.0.0.0 让别的机器直连，写出你的三条反对理由和替代方案名（提示：本卷第 5 章）。

