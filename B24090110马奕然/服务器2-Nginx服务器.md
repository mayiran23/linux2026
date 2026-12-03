# 服务器2：搭建 Nginx 服务器

> 姓名：马奕然　|　学号：B24090110　|　完成日期：2026-12-03

---

## 一、实验目的

在 Ubuntu 虚拟机上部署 Nginx，使其作为 Web 服务器对外提供 HTTP 服务，并从 Windows 物理机通过浏览器访问验证。

通过本实验理解一个核心概念：**所谓"服务器"，就是一个在后台持续监听某个端口、等待客户端连接的程序。**

---

## 二、实验环境

| 项目 | 配置 |
| --- | --- |
| 宿主机 | Windows 11（Build 26200） |
| 虚拟机软件 | VMware Workstation 16.1.0 |
| 虚拟机系统 | Ubuntu 24.04.4 LTS |
| 虚拟机 IP | 192.168.100.128 |
| 虚拟网络模式 | NAT（VMnet8，网关 192.168.100.2） |
| 安装方式 | apt 软件包管理器 |

---

## 三、实验内容

1. 更新软件源，安装 nginx
2. 确认服务运行状态与开机自启
3. 检查 80 端口监听情况
4. 在虚拟机内做本地访问测试
5. 从 Windows 物理机通过浏览器访问虚拟机 IP

---

## 四、实验结果

### 4.1 软件版本

```console
$ nginx -v
nginx version: nginx/1.24.0 (Ubuntu)
```

### 4.2 服务状态

```console
$ systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-03 11:43:38 CST
```

两项关键信息：

- `enabled` —— 已设置开机自动启动
- `active (running)` —— 当前正在运行

### 4.3 端口监听

```console
$ ss -tlnp | grep ':80 '
LISTEN 0      511          0.0.0.0:80         0.0.0.0:*
LISTEN 0      511             [::]:80            [::]:*
```

Nginx 在 IPv4 与 IPv6 的 80 端口同时监听，接受来自任意地址的连接。

![80 端口监听与本地访问测试](images/07-nginx-port.png)

### 4.4 虚拟机内本地访问测试

```console
$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Thu, 03 Dec 2026 03:49:38 GMT
Content-Type: text/html
Content-Length: 615
Connection: keep-alive
```

返回 `200 OK`，HTTP 状态码 200 表示请求成功。

### 4.5 从物理机访问（核心验证）

在 Windows 浏览器地址栏输入 `http://192.168.100.128`：

![Windows 浏览器访问 Nginx 默认页面](images/04-nginx-welcome.png)

页面显示 **Welcome to nginx!**，证明物理机已成功访问虚拟机上的 Web 服务。

这一结果说明三件事同时成立：

1. 虚拟机的 NAT 网络与宿主机互通
2. Nginx 正在 80 端口正常提供服务
3. Ubuntu 的防火墙未拦截该端口

---

## 五、关键文件位置

| 路径 | 作用 |
| --- | --- |
| `/etc/nginx/nginx.conf` | 主配置文件 |
| `/etc/nginx/sites-available/default` | 默认站点配置 |
| `/var/www/html/` | 网站根目录 |
| `/var/log/nginx/access.log` | 访问日志 |
| `/var/log/nginx/error.log` | 错误日志 |

---

## 六、实验小结

Nginx 安装完成后由 apt 自动注册为 systemd 服务并设置为开机自启，无需手工配置即可提供默认页面。

从物理机访问成功这一结果，验证了虚拟机 NAT 网络与宿主机之间的连通性，也说明 Web 服务的本质是"监听端口 + 返回文件"。

后续若需部署自己的网页，只需将文件放入 `/var/www/html/` 目录；若需修改端口或域名，则编辑 `sites-available/default` 后用 `nginx -t` 检查语法，再 `systemctl reload nginx` 生效。
