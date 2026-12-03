# 服务器1：搭建 SSH 服务器与 Shell 命令练习

|   |   |   |
| - | - | - |

> 姓名：马奕然　|　学号：B24090110　|　课程：GNU/Linux  
> 对应课件：第 2 章 Shell 命令 —— 搭建第一个服务器 openssh-server

---

## 一、实验目标

1. 在虚拟机上搭建 SSH 服务器，允许从宿主机远程访问
2. 使用终端连接工具从物理机连接虚拟机
3. 掌握 8 个基础 Shell 命令

---

## 二、实验环境

| 项目             | 本机实际配置                                 |
| -------------- | -------------------------------------- |
| 虚拟机软件          | VMware Workstation 16.1.0              |
| 虚拟机系统          | Ubuntu 24.04.4 LTS                     |
| 登录用户           | `mayiran`                              |
| 用户密码           | （本机自用，不写入文档）                           |
| 虚拟机 IP         | 上次为 `192.168.100.128`（**每次开机会变，需重新查**） |
| 终端工具           | FinalShell                             |
| openssh-server | 已安装，版本 `1:9.6p1-3ubuntu13.20`          |

---

## 三、步骤 0：启动虚拟机并取得 IP

> 这一步课件里没有单独列，但每次开机都要做，否则连不上。

**在 VMware 窗口里**打开 Ubuntu，登录后按 `Ctrl + Alt + T` 打开终端，执行：

```bash
ip a
```

输出中找 `ens33` 这一段，`inet` 后面就是 IP：

```
2: ens33: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    inet 192.168.100.128/24 brd 192.168.100.255 scope global dynamic ens33
```

**把 `192.168.100.128` 抄下来**，后面连接要用。

> 注意：这是 VMware NAT 的 DHCP 动态地址，虚拟机关机再开可能变。变了就重新执行 `ip a`。

---

## 四、步骤 1：安装 openssh-server

### 命令

```bash
sudo apt update
sudo apt install -y openssh-server
```

### 解释

- `sudo` —— 以管理员权限执行（装软件必须）
- `apt update` —— 刷新软件源列表，不装任何东西，但装之前最好先刷一次
- `apt install -y` —— 安装软件包，`-y` 表示所有询问自动回答"是"

### 本机预期输出

因为**你的系统已经装过了**，第二条命令会显示：

```
openssh-server is already the newest version (1:9.6p1-3ubuntu13.20).
0 upgraded, 0 newly installed, 0 to remove and 168 not upgraded.
```

看到 `already the newest version` 就说明不需要重装，直接进下一步。

### 验证服务状态

```bash
systemctl status ssh
```

**预期看到** `active (running)`。按 `q` 退出查看。

> **Ubuntu 24.04 的特殊之处**：新版本采用 socket 激活机制，`ssh.socket` 常驻监听 22 端口，有连接时才临时拉起 `ssh.service`。因此单独查 `ssh.service` 可能显示 `inactive`，但端口是通的，属于正常现象，不是故障。
>
> 想确认端口是否真的在听：
>
> ```bash
> ```

|   |   |
| - | - |

> ss -tlnp | grep ':22 '
>
> ```
> 看到 `LISTEN 0 4096 0.0.0.0:22` 即可。
> ```

**本机实际执行结果**：

![SSH 服务状态与端口监听验证](images/01-ssh-status.png)

---

## 五、步骤 2：查询虚拟机 IP 地址

### 课件写法（在本机不可用）

```bash
ifconfig
```

**在你的 Ubuntu 24.04 上会报错**：

```
Command 'ifconfig' not found, but can be installed with:
sudo apt install net-tools
```

原因：`ifconfig` 属于 `net-tools` 包，Ubuntu 从 20.04 起就不再默认安装，官方推荐用 `ip` 命令替代。

### 两种解决办法

**方法一：直接改用 `ip a`（推荐，不用装东西）**

```bash
ip a
```

**方法二：按课件来，先补装工具**

```bash
sudo apt install -y net-tools
ifconfig
```

两种方法看到的信息等价，`ifconfig` 输出里的 `inet 192.168.100.128` 对应 `ip a` 里的 `inet 192.168.100.128/24`。

> 建议：作业里按课件用 `ifconfig`，但心里要知道 `ip a` 才是现代写法。面试和实际工作里没人用 `ifconfig` 了。

---

## 六、步骤 3：用终端工具连接虚拟机

### 课件原话

> 使用 putty、xshell、secureCRT 等工具连接虚拟机，之后所有操作都在物理机上进行。

**"之后所有操作都在物理机上进行"的意思是**：连上之后，你不再需要回到 VMware 那个窗口，所有命令都在 FinalShell 的黑框里敲。虚拟机窗口可以最小化。

### FinalShell 连接参数

打开 `D:\B24090110\uduntu\finalshell\finalshell.exe`，左上角文件夹图标 → 新建 SSH 连接：

| 字段   | 填写内容                            |
| ---- | ------------------------------- |
| 名称   | Ubuntu 24.04（随意）                |
| 主机   | 步骤 2 查到的 IP，如 `192.168.100.128` |
| 端口   | `22`                            |
| 认证方法 | 密码                              |
| 用户名  | `mayiran`                       |
| 密码   | （你的登录密码，自己填）                    |

双击连接，首次会提示接受主机密钥，点"接受并保存"。

### 连接成功的标志

终端出现：

```
mayiran@mayiran-VMware-Virtual-Platform:~$
```

这个提示符的含义：

| 部分                                | 含义                                  |
| --------------------------------- | ----------------------------------- |
| `mayiran`                         | 当前登录用户                              |
| `mayiran-VMware-Virtual-Platform` | 主机名                                 |
| `~`                               | 当前所在目录（`~` 代表用户主目录 `/home/mayiran`） |
| `$`                               | 普通用户身份（如果是 `#` 则是 root）             |

**本机实际连接界面**（FinalShell 3.8.3）：

![FinalShell 连接虚拟机成功](images/03-finalshell.jpg)

---

## 七、步骤 4：Shell 命令练习

> 以下所有命令都在 FinalShell 里执行，**逐条敲，一条一条来，看清输出再敲下一条**。

### 命令 1：`pwd` —— 我在哪

```bash
pwd
```

**预期输出**：

```
/home/mayiran
```

**解释**：Print Working Directory，打印当前所在的绝对路径。迷路时第一个该敲的命令。

---

### 命令 2：`ls` —— 这里有什么

```bash
ls
```

**预期输出**（你的主目录，实际内容以本机为准）：

```
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  lab5  os_exp2  os_lab1
```

**解释**：List，列出当前目录下的文件和文件夹。默认不显示隐藏文件（以 `.` 开头的）。

**补充**：`ls -l` 看详细信息（权限、大小、时间），`ls -a` 连隐藏文件一起看。

---

### 命令 3：`mkdir njupt` —— 建一个目录

```bash
mkdir njupt
```

**预期输出**：无。**Linux 的哲学是"没有消息就是好消息"**，命令成功时不打印任何东西。

**解释**：Make Directory，创建目录。`njupt` 是目录名。

**易错点**：

- 如果提示 `mkdir: cannot create directory 'njupt': File exists`，说明目录已存在，用 `ls` 确认一下
- 目录名区分大小写，`NJUPT` 和 `njupt` 是两个不同的目录

---

### 命令 4：`cd njupt` —— 进去

```bash
cd njupt
```

**预期输出**：无。

**验证是否进去了**：

```bash
pwd
```

**预期输出**：

```
/home/mayiran/njupt
```

**解释**：Change Directory，切换目录。注意提示符里的 `~` 变成了 `~/njupt`。

**补充**：`cd ..` 返回上一级，`cd ~` 直接回主目录，`cd -` 回到上一次所在的目录。

---

### 命令 5：`touch hello.txt` —— 建一个空文件

```bash
touch hello.txt
```

**预期输出**：无。

**解释**：创建一个大小为 0 的空文件。如果文件已存在，则更新它的修改时间，不会清空内容。

**易错点**：`touch` 不负责写内容，只是建文件。要写内容得用 `echo`。

---

### 命令 6：`ls` —— 确认文件建好了

```bash
ls
```

**预期输出**：

```
hello.txt
```

**解释**：再列一次，确认文件确实存在。`njupt` 目录现在是空的，只有刚建的 `hello.txt`。

---

### 命令 7：`echo "I love njupt" > hello.txt` —— 写入内容

```bash
echo "I love njupt" > hello.txt
```

**预期输出**：无。

**解释**：

- `echo` —— 把后面的字符串输出到屏幕
- `>` —— **重定向**，把原本要打印到屏幕的内容，改为写入文件
- 合起来：把 `I love njupt` 写进 `hello.txt`

**⚠️ 三个必须注意的点**：

1. **引号必须是英文引号 `"`**。课件截图里用的是中文引号 `“ ”`，抄下来会变成把中文引号也写进文件，甚至语法报错。
2. **`>` 是覆盖写入**。文件原有内容会被全部清空。如果要追加，用 `>>`。
3. **`>` 两边可以有空格，也可以没有**，但 `echo` 和引号之间必须有空格。

---

### 命令 8：`cat hello.txt` —— 查看内容

```bash
cat hello.txt
```

**预期输出**：

```
I love njupt
```

**解释**：Concatenate，把文件内容整个打印到屏幕上。适合看小文件，大文件会刷屏（大文件用 `less`）。

---

**8 条命令的完整执行记录**：

![Shell 命令练习完整记录](images/02-shell-commands.png)

---

## 八、命令汇总表

| 命令      | 全称                      | 作用            |
| ------- | ----------------------- | ------------- |
| `pwd`   | Print Working Directory | 显示当前所在目录      |
| `ls`    | List                    | 列出目录内容        |
| `mkdir` | Make Directory          | 创建目录          |
| `cd`    | Change Directory        | 切换目录          |
| `touch` | touch                   | 创建空文件 / 更新时间戳 |
| `echo`  | echo                    | 输出字符串         |
| `>`     | redirect                | 重定向输出到文件（覆盖）  |
| `>>`    | append                  | 重定向输出到文件（追加）  |
| `cat`   | Concatenate             | 显示文件全部内容      |

---

## 九、常见错误排查

| 报错                                                    | 原因            | 解决                                         |
| ----------------------------------------------------- | ------------- | ------------------------------------------ |
| `Command 'ifconfig' not found`                        | 未安装 net-tools | `sudo apt install -y net-tools`，或改用 `ip a` |
| `mkdir: cannot create directory 'njupt': File exists` | 目录已存在         | 不用管，`cd njupt` 直接进                         |
| `bash: cd: njupt: No such file or directory`          | 目录名打错，或不在父目录  | `ls` 看清当前有什么，`pwd` 确认位置                    |
| `Permission denied`                                   | 权限不足          | 命令前加 `sudo`（仅限需要管理员权限的操作）                  |
| `cat: hello.txt: No such file or directory`           | 文件不在当前目录      | `ls` 确认，或 `pwd` 看是否在 `njupt` 里             |
| FinalShell 连接超时                                       | IP 变了         | 回虚拟机执行 `ip a` 重新查                          |
| FinalShell 提示认证失败                                     | 用户名或密码错       | 用户名是 `mayiran`，注意不是 `root`                 |

---

## 十、验收清单

做完后逐项确认：

- [x] `systemctl status ssh` 显示服务正常运行  
  |  |  |  
  | --- | --- |
- [x] `ss -tlnp | grep ':22 '` 能看到 22 端口监听
- [x] FinalShell 成功连上，提示符为 `mayiran@mayiran-VMware-Virtual-Platform:~$`
- [x] `pwd` 输出 `/home/mayiran`
- [x] `ls` 能看到主目录内容
- [x] `mkdir njupt` 执行成功，`ls` 能看到 `njupt`
- [x] `cd njupt` 后 `pwd` 输出 `/home/mayiran/njupt`
- [x] `touch hello.txt` 后 `ls` 能看到 `hello.txt`
- [x] `echo "I love njupt" > hello.txt` 无报错
- [x] `cat hello.txt` 输出 `I love njupt`

---
