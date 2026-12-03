# 服务器4：搭建 Redis 服务器

> 姓名：马奕然　|　学号：B24090110　|　完成日期：2026-12-03

---

## 一、实验目的

在 Ubuntu 虚拟机上部署 Redis 内存数据库，修改配置使其允许远程连接并设置访问密码，使用 redis-cli 与图形化客户端 Another Redis Desktop Manager 连接验证。

通过本实验理解：**Redis 把数据放在内存里，读写极快但断电即失，通常作为缓存层与数据库配合使用。**

---

## 二、实验环境

| 项目 | 配置 |
| --- | --- |
| 虚拟机系统 | Ubuntu 24.04.4 LTS |
| 虚拟机 IP | 192.168.100.128 |
| 安装方式 | apt（`redis-server` 包） |
| 服务名 | `redis-server`（注意不是 `redis`） |
| 配置文件 | `/etc/redis/redis.conf` |
| 监听端口 | 6379 |
| 客户端工具 | redis-cli（命令行）、Another Redis Desktop Manager 1.7.1（图形化） |

---

## 三、实验内容

1. 安装 `redis-server`
2. 修改配置文件：允许远程连接、设置访问密码
3. 重启服务使配置生效
4. 用 redis-cli 在本地验证认证与连通性
5. 使用图形化客户端 Another Redis Desktop Manager，从 Windows 物理机连接验证

---

## 四、实验结果

### 4.1 软件版本

```console
$ redis-server --version
Redis server v=7.0.15 sha=00000000:0 malloc=jemalloc-5.3.0 bits=64 build=d064f9f48c901a92
```

### 4.2 服务状态

```console
$ systemctl status redis-server
● redis-server.service - Advanced key-value store
     Loaded: loaded (/lib/systemd/system/redis-server.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-03 12:38:38 CST
```

服务名为 `redis-server`，`enabled` 表示开机自启。

### 4.3 配置修改结果

修改项一 —— 允许远程连接：

```
# 修改前
bind 127.0.0.1 -::1

# 修改后
bind 0.0.0.0
```

修改项二 —— 设置访问密码：

```
# 修改前
# requirepass foobared

# 修改后
requirepass <设定的密码>
```

### 4.4 配置生效验证

```console
$ redis-cli ping
(error) NOAUTH Authentication required.

$ redis-cli --no-auth-warning -a <设定的密码> ping
PONG

$ redis-cli --no-auth-warning -a <设定的密码> config get bind
1) "bind"
2) "0.0.0.0"
```

![Redis 密码与监听地址验证](images/09-redis-cli.png)

三项验证同时成立：

| 验证项 | 结果 | 含义 |
| --- | --- | --- |
| 不带密码执行 `ping` | `NOAUTH Authentication required.` | 密码已生效，未认证的客户端被拒绝 |
| 带密码执行 `ping` | `PONG` | 密码正确，认证通过 |
| `config get bind` | `0.0.0.0` | 已监听所有网卡，允许非本机连接 |

第一条与第二条的对比是核心证据：只看到 `PONG` 并不能证明密码生效——未设置密码时，带密码连接同样返回 `PONG`；只有"不带密码被拒绝"才能证明 `requirepass` 真正起作用。

### 4.5 端口监听

```console
$ ss -tlnp | grep ':6379 '
LISTEN 0      511          0.0.0.0:6379       0.0.0.0:*
```

与修改前的区别：修改前只监听 `127.0.0.1`，修改后监听 `0.0.0.0`（所有网卡）。

### 4.6 Another Redis Desktop Manager 连接验证

![Another Redis Desktop Manager 连接 Redis 成功](images/06-redis-ardm.png)

连接参数：

| 字段 | 值 |
| --- | --- |
| Host | 192.168.100.128 |
| Port | 6379 |
| Username | 留空 |
| Password | 实验设定的密码 |

连上后可在 Dashboard 查看内存占用、命中率等运行指标。

---

## 五、实验中遇到的问题

### 问题：图形化客户端连接报认证失败

**原因**：部分 Redis 客户端（如 RedisInsight）新建连接时会自动在 Username 字段填入 `default`。本次实验只通过 `requirepass` 设置了密码，没有创建 ACL 用户，携带 `default` 用户名反而不匹配。

**解决**：把 Username 字段**清空**，只填 Host、Port、Password 三项。本次使用的 Another Redis Desktop Manager 没有独立用户名字段，直接填写密码即可连接。

### 问题：修改配置后连接行为没变化

**原因**：`redis.conf` 是启动时读取的，改完必须重启服务。

**解决**：`sudo systemctl restart redis-server`。

### 现象：未认证时执行命令报 `NOAUTH Authentication required.`

这不是故障，而是密码配置生效的正常表现——说明未通过认证的客户端被拒绝访问。

---

## 六、实验小结

Redis 与 MySQL 虽然都是"数据库"，设计取向完全不同：

| | MySQL | Redis |
| --- | --- | --- |
| 数据存放 | 磁盘 | 内存 |
| 读写速度 | 毫秒级 | 微秒级 |
| 断电后 | 数据保留 | 数据丢失（可配置持久化） |
| 典型用途 | 业务数据的唯一真相来源 | 缓存热点数据、会话、计数器 |

实际项目中二者通常配合使用：查询先走 Redis，未命中再查 MySQL，查到后回写 Redis。这样既保证数据不丢，又大幅降低数据库压力。

本次实验还验证了一个安全常识：**默认配置宁严勿松**。Redis 默认只监听 `127.0.0.1` 且无密码，正是为了防止误部署到公网后被直接利用。开放远程访问必须同时做两件事——改 bind、加密码，缺一不可。
