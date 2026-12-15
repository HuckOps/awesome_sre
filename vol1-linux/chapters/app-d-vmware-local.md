---
title: "附录 D 备选方案：VMware + Ubuntu 本地虚拟机"
sidebarTitle: "附录 D VMware 备选方案"
---

# 附录 D 备选方案：VMware + Ubuntu 本地虚拟机

> **本附录是可选的。** 正文的实验环境是第 1 章的 InstaBox 云电脑——免费、随时可重建、且与生产环境同构，推荐所有人优先使用。
>
> 如果你不方便用云电脑（比如公司网络受限、或你就是想在本机练），本附录教你装一台本地 Ubuntu 虚拟机作为替代实验环境。**Ubuntu 和 Debian 是同一条家族树上的两条路线**（Ubuntu 直接基于 Debian 打包，`apt`/`dpkg` 一套通吃），所以正文所有 Linux 命令在这台机器上同样能跑。和主线不同的地方主要有两处：提示符会变成 `huck@huck-VMware-Virtual-Platform:~$`（普通用户，`$` 结尾），而不是云电脑上的 `root@book:~#`（root，`#` 结尾）；特权操作要自己在前面加 `sudo`。
>
> 本附录带你在自己的电脑上装一台 Ubuntu 虚拟机，作为全书的备选实验环境。**禁止把 VMware 或虚拟机文件安装到 C 盘**，请全部选 D 盘或其他非系统盘——虚拟机又吃安装空间又吃磁盘 I/O，塞进系统盘会拖累整台电脑。

## 与主线实验环境的差异：先读这张对照表

正文按 InstaBox 云电脑（Debian 13）编写。换到本附录的本地 Ubuntu 虚拟机后，只有下面几处"翻译"，其余原样照敲：

| 正文里的写法 | 本地虚拟机上怎么办 | 说明 |
| --- | --- | --- |
| 提示符 `root@book:~#` | 变成 `huck@huck-VMware-Virtual-Platform:~$` | `#` = root 在说话，`$` = 普通用户在说话；看到 `#` 开头的示例，本地要加 `sudo` 前缀 |
| 练习文件放 `/data/home` | 放你家目录 `~`（即 `/home/huck`） | `/data` 是云电脑专属的 20 GiB 持久盘；本地没有这块盘，家目录就是你的"数据之家" |
| `instabox ssh book` 等平台命令 | 不适用，用 VMware 自带功能替代 | 暂停/恢复用 VMware 的"挂起/继续"，备份时机用"快照"（菜单：虚拟机 → 快照）；服务直接在本机浏览器开 `http://localhost:端口`，无需端口发布 |
| 单文件 10 MiB 传输上限、快照 5 个等配额 | 都不存在 | 那是 InstaBox 免费档的平台规则，本地虚拟机只受你自己硬盘的限制 |
| 主机名 book | 主机名是安装时起的 `huck-VMware-Virtual-Platform` | 图 D-8 里填什么，提示符和主机名就是什么 |

除此之外——`ls`、`grep`、`vim`、`systemctl`、`apt install`，正文的命令一条不改。第一次发现 Ubuntu 和 Debian 命令如此通用，你会真切体会到"学一家、吃两家"。

## 本附录目标

- 下载并安装 VMware Workstation Pro 到非 C 盘
- 下载 Ubuntu ISO 镜像（清华镜像站）并保存到非 C 盘
- 创建 Ubuntu 虚拟机，虚拟磁盘和配置文件均放在非 C 盘
- 从 ISO 启动并完成 Ubuntu 安装
- 首次登录桌面，完成用户账号设置
- 对照本书配图（图 D-1~图 D-9）逐步核对——每一步在书里都有一张"标准答案"截图

---

## D.1 下载并安装 VMware Workstation Pro

VMware Workstation Pro 个人非商业用途免费。

1. 访问 VMware 官网下载页面，下载 **VMware Workstation Pro for Windows**（本附录使用 17 版本）。
2. 运行下载的安装引导程序，等待它联网下载完整安装包。
3. **关键：安装向导中选择“自定义安装”，将安装路径改为非 C 盘**，例如：
   ```
   D:\VMware
   ```
   千万不要使用默认的 `C:\Program Files (x86)\VMware\...`。
4. 安装完成后，如提示重启电脑，请重启。
5. 启动 VMware Workstation Pro，首次运行选择 **“免费用于个人非商业用途”**。

> ⚠️ VMware 官方安装包体积较大（数 GB），且安装向导的“自定义安装”页不一定提供路径输入框。如果向导只给了组件勾选，请在此之前用系统盘管理工具（如目录联结）把安装目录重定向到 D 盘，再执行安装。安装完成后到 `D:\VMware` 目录确认 `vmware.exe` 存在，即表示未落在 C 盘。

---

## D.2 下载 Ubuntu 镜像

1. 访问清华镜像站 Ubuntu 目录：
   ```
   https://mirrors.tuna.tsinghua.edu.cn/ubuntu-releases/
   ```
2. 进入最新的桌面版目录（如 `26.10/`），下载 **64-bit PC（AMD64）桌面版** 的 `.iso` 文件，约 5 GB。
3. 将 ISO 文件保存到非 C 盘目录，例如：
   ```
   D:\ISO\ubuntu-26.10-desktop-amd64.iso
   ```

> 📌 国内直连 ubuntu.com 往往很慢，清华镜像站（TUNA）、阿里云、网易云等都是官方同步源，速度快且校验值一致。本书备选环境使用的版本为 **Ubuntu 26.10**——它是 Debian 家族的另一个发行版路线，和主线的 Debian 13 用同一套 `apt`/`dpkg`，第 10 章的软件包管理知识原样通用。

---

## D.3 创建 Ubuntu 虚拟机

1. 打开 VMware Workstation Pro，点击 **“创建新的虚拟机”**。
2. 选择 **典型（推荐）**，点击“下一步”。

![新建虚拟机向导第一步：典型与自定义配置](/vol1-linux/assets/app-d/01-vmware-new-vm-wizard.png)

*图 D-1　新建虚拟机向导：选择“典型（推荐）”配置*

3. 在“安装客户机操作系统”页面，选择 **“稍后安装操作系统”**（稍后手动指定 ISO，更稳妥）。

![安装客户机操作系统：指定 ISO 与稍后安装](/vol1-linux/assets/app-d/02-vmware-iso-select.png)

*图 D-2　选择“稍后安装操作系统”，并记录下 ISO 存放路径 `D:\ISO\ubuntu-26.10-desktop-amd64.iso`*

4. 客户机操作系统：选择 **Linux**，版本选择 **Ubuntu 64 位**。

![选择客户机操作系统](/vol1-linux/assets/app-d/03-vmware-guest-os.png)

*图 D-3　客户机操作系统选择 Linux → Ubuntu 64 位*

5. **位置：选择非 C 盘目录**，例如：
   ```
   D:\Ubuntu 64 位
   ```
   **不要放在 C 盘。** 名称保持与位置一致，方便后续区分。

![命名虚拟机与位置](/vol1-linux/assets/app-d/04-vmware-vm-name-location.png)

*图 D-4　虚拟机名称与“位置”均指向 D 盘，未使用 C 盘*

6. 固件类型：保持默认 BIOS。
7. 磁盘容量：建议 **40 GB 或以上**，选择 **“将虚拟磁盘存储为多个文件”**。

![指定磁盘容量](/vol1-linux/assets/app-d/05-vmware-disk-40gb.png)

*图 D-5　磁盘容量 40 GB，存储方式选择“将虚拟磁盘存储为多个文件”*

8. 点击 **"完成"**。虚拟机会出现在左侧库中，此时尚未启动。

---

## D.4 挂载 Ubuntu ISO 并启动安装

1. 在虚拟机库中选中 `Ubuntu 64 位`，点击 **“编辑虚拟机设置”**。
2. 在 **CD/DVD (SATA)** 设置中，选择 **“使用 ISO 映像文件”**，浏览并指向：
   ```
   D:\ISO\ubuntu-26.10-desktop-amd64.iso
   ```

![虚拟机设置：CD/DVD 挂载 ISO](/vol1-linux/assets/app-d/06-vmware-vm-settings-iso.png)

*图 D-6　虚拟机设置中 CD/DVD 已指向本地 ISO 映像文件，右侧可见硬件配置清单*

3. 同时确认右侧硬件列表中：处理器 **2** 个内核、内存 **4096 MB**、网络适配器 **NAT**、硬盘 **SCSI 40 GB**。
4. 勾选 **“启动时连接”**，点击 **“确定”**。
5. 点击 **“开启此虚拟机”**，Ubuntu 安装程序会从 ISO 启动。

---

## D.5 安装 Ubuntu 系统

1. Ubuntu 安装程序启动后，选择语言 **中文（简体）**。
2. 键盘布局保持默认。
3. 安装类型选择 **“擦除磁盘并安装 Ubuntu”**。  
   ⚠️ 这是虚拟机内部的虚拟磁盘，**不会删除你本机 C 盘或 D 盘的数据**。

![安装类型：擦除磁盘并安装 Ubuntu](/vol1-linux/assets/app-d/07-ubuntu-install-type.png)

*图 D-7　Ubuntu 安装程序的“安装类型”页面，选中“擦除磁盘并安装 Ubuntu”*

4. 设置你的姓名、计算机名、用户名和密码。**请牢记，后面 sudo 和 SSH 都要用。** 图 D-8 里用户名填的是 `huck`——这个名字直接决定你以后的提示符长相：`huck@huck-VMware-Virtual-Platform:~$`。

![设置您的帐户](/vol1-linux/assets/app-d/08-ubuntu-account-setup.png)

*图 D-8　设置账户：姓名 `huck`、计算机名 `huck-VMware-Virtual-Platform`、用户名 `huck`*

5. 登录选项：实验机建议 **不要求密码自动登录**，方便调试；生产环境请勿这样做。
6. 等待安装完成（约 15–30 分钟），完成后点击 **"立即重启"**。
7. 重启后，在 VMware 菜单栏选择 **“虚拟机” → “可移动设备” → “CD/DVD” → “断开连接”**，避免再次从 ISO 启动。

---

## D.6 首次登录

安装完成后重启，虚拟机进入 Ubuntu 登录界面，输入刚才设置的密码登录。

![Ubuntu 登录界面](/vol1-linux/assets/app-d/09-ubuntu-login.png)

*图 D-9　Ubuntu GDM 登录界面，左下角可切换用户*

进入桌面后，按 `Ctrl-Alt-T` 打开终端（或从应用列表里找 "Terminal"），你会看到本书的第二种提示符：`huck@huck-VMware-Virtual-Platform:~$`。对照第 3 章拆解过的 `root@book:~#`：`huck` 是用户名、`@` 后是主机名、`~` 是家目录 `/home/huck`、结尾的 `$` 表示普通用户——以后所有需要 root 权限的示例，你都要在前面加一个 `sudo`（第一次用 sudo 时系统会要你输密码，输的时候屏幕不显示任何字符，是正常设计，输完回车即可）。

---

## D.7 安装 VMware Tools（推荐、可选）

VMware Tools 能改善显示分辨率、剪贴板共享、文件拖拽等体验。

1. Ubuntu 桌面登录后，在 VMware 菜单栏选择 **“虚拟机” → “安装 VMware Tools”**。
2. 系统会挂载一个虚拟光盘，打开终端运行：
   ```bash
   cd /media/$USER/VMware\ Tools
   tar xzvf VMwareTools-*.tar.gz
   cd vmware-tools-distrib
   sudo ./vmware-install.pl -d
   ```
3. 安装完成后重启虚拟机。

> 💡 Ubuntu 桌面版其实已经预装了开源的 `open-vm-tools`，多数场景无需手动编译安装。菜单栏找不到“安装 VMware Tools”时，直接跳过本节即可。

---

## D.8 验证环境

在 Ubuntu 终端中运行以下验货命令——这就是第 1 章"开箱验货"思路的本地版，五条命令逐条核对这台虚拟机的底细：

```bash
uname -a          # 查看内核版本
nproc             # 查看 CPU 核心数
free -h           # 查看内存
df -h /           # 查看根分区空间
ip addr           # 查看虚拟机 IP
```

预期输出示例（数字以你的机器为准，这里给的是"形状"参考）：

```text
Linux huck-VMware-Virtual-Platform 6.8.0-...-generic #...-Ubuntu SMP ... x86_64 GNU/Linux
2
              total        used        free      shared  buff/cache   available
Mem:           3.8Gi       1.1Gi       1.9Gi        16Mi       819Mi       2.7Gi
Swap:            2Gi          0B        2Gi
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        38G   5.2G   31G  15% /
```

逐条对账：第一行 `uname -a`——主机名是 `huck-VMware-Virtual-Platform`（图 D-8 起的名），内核带 `-generic` 尾巴，这是 Ubuntu 官方内核的记号（对应主线的 `-instabox`）；`nproc` 输出 `2`，和 D.4 里"处理器 2 个内核"的设置对上；`free -h` 的总量约 3.8 GiB，对应 D.4 分配的 4096 MB 内存（被内核占走一小块属正常，第 1 章验货时讲过同样的道理）；`df -h /` 的 38G 就是那块 40 GB 虚拟盘格式化后的实际容量。`ip addr` 输出较长没有贴全——找 `ens33`（VMware 虚拟网卡的常用名）那一段的 `inet` 行，通常是一个 `192.168.x.x` 的 NAT 网段地址。

如果能正常输出，VMware + Ubuntu 备选实验环境就绪，后续章节的 Linux 命令都可在此机器上执行。两个例外提前说清：其一，第 1、3 章里的 `instabox` 系列命令是云电脑平台的工具，本地虚拟机没有也不需要；其二，正文写 `/data/home` 的地方，统一换成本地家目录 `~`（即 `/home/huck`）。

---

## D.9 常见问题

| 问题 | 解决办法 |
|------|----------|
| 虚拟机无法启动，提示 VT-x/AMD-V 未启用 | 重启电脑进入 BIOS，开启虚拟化技术（Intel VT-x 或 AMD-V） |
| 安装卡在“准备安装” | 检查 ISO 文件是否完整，可重新下载或校验 SHA256 |
| 分辨率过小、无法全屏 | 安装 VMware Tools 后重启虚拟机，或手动调整显示分辨率 |
| 想把虚拟机移到另一块盘 | 直接复制虚拟机文件夹（如 `D:\Ubuntu 64 位`）到新位置，在 VMware 中移除后重新添加 |
| 启动时又进了安装界面 | 说明 CD/DVD 仍处于连接状态，断开连接或取消“启动时连接” |
| 书里把文件放 `/data/home`，我这里没有这个目录 | `/data` 是 InstaBox 云电脑的持久盘，本地虚拟机没有；把书里的 `/data/home` 换成你的家目录 `~`（`/home/huck`）即可 |

---

## 本附录小结

本附录把本地的备选实验环境搭好了，四件事：

1. **VMware 安装到非 C 盘**（如 `D:\VMware`）
2. **Ubuntu ISO 保存在非 C 盘**（如 `D:\ISO\`），并优先从清华镜像站下载
3. **虚拟机创建在非 C 盘**（如 `D:\Ubuntu 64 位`），磁盘 40 GB 并从 ISO 安装完成
4. **首次登录桌面**，掌握后续所有实验的操作入口

装好之后，正文命令在这台虚拟机上几乎原样照敲，只需带上开头对照表里的三处"翻译"：提示符从 `root@book:~#` 变成 `huck@huck-VMware-Virtual-Platform:~$`（root 命令前加 `sudo`）、`/data/home` 换成家目录 `~`、`instabox` 平台命令换成 VMware 的挂起/快照。第 3 章《首次登录：SSH、终端与第一组命令》的拆解在这台虚拟机上同样适用——提示符不同，原理一字不差。

最后再叮嘱一次主线与备选的取舍：**有条件就用第 1 章的 InstaBox 云电脑**——它和真实生产环境（云端 Linux、SSH 远程操作、快照回滚）同构，弄坏了重建即走，不占你本机 40 GB 磁盘；本地虚拟机是"没有云电脑时"的可靠替补，而不是第一选择。

## 动手练习

1. 按 D.1–D.3 节下载 VMware 和 Ubuntu ISO，全部保存到非 C 盘，把下载完成后的文件资源管理器截图贴进笔记本。
2. 按 D.4–D.5 节创建虚拟机并安装 Ubuntu，把安装类型和账户设置的截图贴进笔记本。
3. 登录后在终端运行 `uname -a`、`nproc`、`free -h`、`df -h /`、`ip addr`，把输出贴进笔记本并逐条判读（如：nproc 输出 2，所以虚拟机分配了 2 个 vCPU）。
4. 故意把虚拟机配置文件尝试放到 C 盘，观察 VMware 是否报错或受限，记录观察结果（体会“禁止安装到 C 盘”的原因）。
