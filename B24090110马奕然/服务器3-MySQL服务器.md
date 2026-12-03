# 服务器3：搭建 MySQL 服务器

> 姓名：马奕然　|　学号：B24090110　|　完成日期：2026-12-03

---

## 一、实验目的

在 Ubuntu 虚拟机上部署 MySQL 关系型数据库，完成建库、建用户、授权等基本操作，并使用图形化客户端 DBeaver 连接验证。

通过本实验理解：**数据库服务器是"长期驻留内存、把数据落到磁盘"的程序，与 Web 服务器同属"监听端口的后台服务"这一类。**

---

## 二、实验环境

| 项目 | 配置 |
| --- | --- |
| 虚拟机系统 | Ubuntu 24.04.4 LTS |
| 虚拟机 IP | 192.168.100.128 |
| 安装方式 | apt（`mysql-server` 包） |
| 客户端工具 | DBeaver Community（snap 安装） |
| 监听端口 | 3306 |

---

## 三、实验内容

1. 安装 `mysql-server`
2. 确认服务状态与开机自启
3. 进入 MySQL 命令行
4. 创建数据库 `mydb`、用户 `myuser`，并授予权限
5. 安装 DBeaver 并用新建用户连接验证
6. （选做）配置从 Windows 物理机远程访问

---

## 四、实验结果

### 4.1 软件版本

```console
$ mysql --version
mysql  Ver 8.0.46-0ubuntu0.24.04.5 for Linux on x86_64 ((Ubuntu))
```

### 4.2 服务状态

```console
$ systemctl status mysql
● mysql.service - MySQL Community Server
     Loaded: loaded (/lib/systemd/system/mysql.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-03 11:56:23 CST
```

`enabled` 表示开机自启，`active (running)` 表示当前运行中。

### 4.3 数据库创建结果

```console
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mydb               |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.00 sec)
```

自建的 `mydb` 已出现在列表中。字符集设置为 `utf8mb4`，排序规则 `utf8mb4_unicode_ci`，可完整支持中文与 emoji。

![SHOW DATABASES 命令输出](images/08-mysql-databases.png)

### 4.4 用户与授权结果

```console
mysql> SELECT user, host FROM mysql.user WHERE user = 'myuser';
+--------+-----------+
| user   | host      |
+--------+-----------+
| myuser | localhost |
+--------+-----------+
1 row in set (0.00 sec)
```

`host = localhost` 表示该用户仅允许从虚拟机本机连接，这是安全默认值。

权限授予结果：

```console
mysql> SHOW GRANTS FOR 'myuser'@'localhost';
+------------------------------------------------------------+
| Grants for myuser@localhost                                |
+------------------------------------------------------------+
| GRANT USAGE ON *.* TO `myuser`@`localhost`                 |
| GRANT ALL PRIVILEGES ON `mydb`.* TO `myuser`@`localhost`   |
+------------------------------------------------------------+
```

权限范围被严格限制在 `mydb` 库内，该用户无法访问其他数据库。

### 4.5 DBeaver 连接验证

![DBeaver 连接 mydb 数据库成功](images/05-mysql-dbeaver.png)

使用 `myuser` 账号连接 `localhost:3306/mydb` 成功。DBeaver 26.3.0 的数据库属性面板确认：

| 属性 | 值 |
| --- | --- |
| 模式名称 | mydb |
| 默认字符集 | utf8mb4 |
| 默认排序规则 | utf8mb4_unicode_ci |

字符集与排序规则与建库语句中的设定完全一致，说明参数已正确生效。

### 4.6 端口监听

```console
$ ss -tlnp | grep ':3306 '
LISTEN 0      151        127.0.0.1:3306       0.0.0.0:*
```

注意：默认绑定在 `127.0.0.1`，**仅本机可连**。这也是从 Windows 无法直接访问的原因。

---

## 五、实验中遇到的问题

### 问题：普通用户直接执行 `mysql` 报错

```
ERROR 1045 (28000): Access denied for user 'mayiran'@'localhost'
```

**原因**：Ubuntu 版 MySQL 8.0 为 root 用户配置的是 `auth_socket` 认证方式——它不校验密码，而是校验"当前 Linux 用户是否为 root"。因此普通用户必须用 `sudo mysql` 才能进入。

**结论**：`sudo mysql`（普通用户）与 `mysql`（已切换为 root）等价。

### 问题：DBeaver 首次连接报 `Public Key Retrieval is not allowed`

**原因**：MySQL 8.0 默认认证插件为 `caching_sha2_password`，部分客户端不支持。

**解决**：将用户认证方式改为 `mysql_native_password`：

```sql
ALTER USER 'myuser'@'localhost' IDENTIFIED WITH mysql_native_password BY '<密码>';
FLUSH PRIVILEGES;
```

---

## 六、实验小结

MySQL 与 Nginx 的部署形态高度相似：apt 安装、systemd 管理、监听固定端口。区别在于 Nginx 用 HTTP 协议收发网页，MySQL 用 MySQL 协议收发 SQL 查询结果。

本次实验中有三个设计值得注意：

1. **认证方式分离**：Linux root 用 socket 认证（免密但仅限本地），数据库用户用密码认证，两种体系互不相干。
2. **最小权限原则**：`myuser` 只被授予 `mydb.*` 权限，而不是全局权限，即使密码泄露，损失也被限制在单个库内。
3. **默认只监听本地**：`bind-address = 127.0.0.1` 是安全默认值。需要远程访问时必须同时修改配置、开放防火墙、创建 `@'%'` 用户，三者缺一不可。
