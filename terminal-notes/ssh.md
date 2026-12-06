# SSH 常用命令速查手册

## 1. SSH 基础连接

### 1.1 连接远程服务器

```bash
ssh username@ip
```

例如：

```bash
ssh user@192.168.1.100
```

### 1.2 指定 SSH 端口

```bash
ssh -p 2222 username@ip
```

默认 SSH 端口为 `22`。

### 1.3 指定私钥文件

```bash
ssh -i ~/.ssh/id_rsa username@ip
```

### 1.4 同时指定端口和私钥

```bash
ssh -i ~/.ssh/id_rsa -p 2222 username@ip
```

### 1.5 退出 SSH 连接

```bash
exit
```

或者使用 `Ctrl + D`。

---

## 2. SSH 文件传输

### 2.1 SCP 文件传输

**上传本地文件到远程服务器：**

```bash
scp local_file username@ip:/remote/path/
```

**下载远程文件到本地：**

```bash
scp username@ip:/remote/file ./local_path/
```

**上传整个目录：**

```bash
scp -r local_dir username@ip:/remote/path/
```

**下载整个目录：**

```bash
scp -r username@ip:/remote/dir ./local_path/
```

**指定 SSH 端口：**

```bash
scp -P 2222 local_file username@ip:/remote/path/
```

注意：SCP 使用大写 `-P` 指定端口，SSH 使用小写 `-p`。

### 2.2 SFTP 交互式文件传输

连接远程服务器：

```bash
sftp username@ip
```

常用命令：

| 命令 | 功能 |
|---|---|
| `ls` | 查看远程文件 |
| `lls` | 查看本地文件 |
| `pwd` | 查看远程当前目录 |
| `lpwd` | 查看本地当前目录 |
| `cd path` | 切换远程目录 |
| `lcd path` | 切换本地目录 |
| `put file` | 上传文件 |
| `get file` | 下载文件 |
| `put -r dir` | 上传目录 |
| `get -r dir` | 下载目录 |
| `exit` | 退出 SFTP |

### 2.3 用 rsync 同步目录

反复上传实验脚本或下载实验结果时，`rsync` 默认按文件大小和修改时间判断是否需要传输。本地和服务器均需安装 `rsync`。以下命令在本地执行，将 `user@server` 换成自己的 SSH 登录地址。

```bash
# 预览上传：列出 scripts/ 中需要同步到远程 lab-scripts/ 的条目
rsync -ai --dry-run ./scripts/ user@server:lab-scripts/

# 确认清单后，执行同一次上传
rsync -ai ./scripts/ user@server:lab-scripts/

# 实验结束后，将远程主目录下的 results/ 下载到本地
rsync -ai user@server:results/ ./results/
```

`-a` 递归同步并保留修改时间等属性，`-i` 列出每个条目的变化，`--dry-run`（简写 `-n`）只预览。再次下载时，目标目录中独有的文件默认保留。

**源目录末尾的斜杠决定复制哪一层。** 假设目标 `lab-scripts/` 已存在，源写成 `./scripts/` 时，`train.py` 会放在 `lab-scripts/train.py`；写成 `./scripts` 时，则会放在 `lab-scripts/scripts/train.py`。若 SSH 使用 2222 端口，在源路径之前加上 `-e 'ssh -p 2222'`。

---

## 3. SSH 端口转发

SSH 端口转发主要有三种方式：本地转发（-L）、远程转发（-R）和动态转发（-D）。

### 3.1 本地端口转发（-L）

将远程服务器上的服务映射到本地。

```bash
ssh -L local_port:remote_host:remote_port username@ip
```

例如：

```bash
ssh -L 8080:127.0.0.1:80 user@192.168.1.100
```

本地访问 `127.0.0.1:8080`，相当于访问远程服务器的 `127.0.0.1:80`。

适用场景：
- 访问远程 Web 服务。
- 访问远程数据库。
- 访问远程服务器内部网络服务。

### 3.2 远程端口转发（-R）

将本地服务映射到远程服务器。

```bash
ssh -R remote_port:local_host:local_port username@ip
```

例如：

```bash
ssh -R 1080:127.0.0.1:7900 username@ip
```

映射关系：

```text
Windows 本地电脑             Linux 远程服务器

127.0.0.1:7900  <-------->  127.0.0.1:1080
```

适用场景：
- 将本地代理映射到远程服务器。
- 将本地 Web 服务暴露给远程服务器访问。
- 远程访问本地运行的服务。

### 3.3 动态端口转发（-D）

创建一个 SOCKS 代理入口。

```bash
ssh -D 1080 username@ip
```

本地程序可以通过以下地址使用 SOCKS5 代理：

```text
127.0.0.1:1080
```

适用场景：
- 将 SSH 连接作为本地 SOCKS5 代理。
- 让本地程序通过远程服务器访问网络。

### 3.4 后台建立端口转发

如果只需要建立隧道，不需要进入远程交互终端：

**后台建立远程端口转发：**

```bash
ssh -fN -R 1080:127.0.0.1:7900 username@ip
```

**后台建立本地端口转发：**

```bash
ssh -fN -L 8080:127.0.0.1:80 username@ip
```

参数说明：

| 参数 | 含义 |
|---|---|
| `-f` | SSH 认证成功后转入后台 |
| `-N` | 不执行远程命令 |
| `-L` | 本地端口转发 |
| `-R` | 远程端口转发 |
| `-D` | 动态端口转发 |

---

## 4. SSH 密钥管理

### 4.1 生成 SSH 密钥

```bash
ssh-keygen -t ed25519
```

也可以使用 RSA：

```bash
ssh-keygen -t rsa -b 4096
```

### 4.2 查看本地 SSH 密钥

```bash
ls ~/.ssh/
```

### 4.3 查看公钥

```bash
cat ~/.ssh/id_ed25519.pub
```

### 4.4 将公钥复制到远程服务器

Linux / macOS：

```bash
ssh-copy-id username@ip
```

Windows 如果没有 `ssh-copy-id`，可以手动将公钥内容添加到远程服务器的：

```text
~/.ssh/authorized_keys
```

### 4.5 使用私钥登录

```bash
ssh -i ~/.ssh/id_ed25519 username@ip
```

---

## 5. SSH 配置文件

如果经常连接固定服务器，可以使用 SSH config 简化连接命令。

### 5.1 配置文件位置

Windows：

```text
C:\Users\用户名\.ssh\config
```

Linux / macOS：

```text
~/.ssh/config
```

### 5.2 基础配置示例

```ssh
Host myserver
    HostName 192.168.1.100
    User user
    Port 22
    IdentityFile ~/.ssh/id_ed25519

    ServerAliveInterval 60
    ServerAliveCountMax 3
```

配置完成后，只需要执行：

```bash
ssh myserver
```

即可连接服务器。

### 5.3 配置 SSH 反向端口转发

如果需要将本地代理映射到远程服务器：

```ssh
Host myserver
    HostName 192.168.1.100
    User user
    Port 22

    RemoteForward 1080 127.0.0.1:7900

    ExitOnForwardFailure yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

之后通过 VS Code Remote-SSH 连接 `myserver`，即可自动建立反向端口转发。

---

## 6. SSH 常见问题排查

### 6.1 查看 SSH 连接详细日志

```bash
ssh -v username@ip
```

查看更详细的调试信息：

```bash
ssh -vvv username@ip
```

### 6.2 测试 SSH 连接

```bash
ssh -T username@ip
```

### 6.3 查看 SSH 最终生效的配置

```bash
ssh -G myserver
```

### 6.4 查看 SSH 相关进程

```bash
ps aux | grep ssh
```

### 6.5 查看端口监听情况

```bash
ss -lntp
```

查看指定端口：

```bash
ss -lntp | grep 1080
```

### 6.6 查看 SSH 服务状态

```bash
sudo systemctl status sshd
```

部分 Linux 系统服务名称为 `ssh`：

```bash
sudo systemctl status ssh
```

---

## 7. 常用命令汇总

| 操作 | 命令 |
|---|---|
| 远程登录 | `ssh user@ip` |
| 指定端口 | `ssh -p 2222 user@ip` |
| 指定密钥 | `ssh -i key user@ip` |
| 退出连接 | `exit` |
| 上传文件 | `scp file user@ip:/path/` |
| 下载文件 | `scp user@ip:/path/file ./` |
| 上传目录 | `scp -r dir user@ip:/path/` |
| 同步远程结果到本地 | `rsync -ai user@server:results/ ./results/` |
| 本地端口转发 | `ssh -L 8080:host:80 user@ip` |
| 远程端口转发 | `ssh -R 1080:127.0.0.1:7900 user@ip` |
| 动态端口转发 | `ssh -D 1080 user@ip` |
| 后台建立隧道 | `ssh -fN -R 1080:127.0.0.1:7900 user@ip` |
| 生成密钥 | `ssh-keygen -t ed25519` |
| 复制公钥 | `ssh-copy-id user@ip` |
| 调试连接 | `ssh -vvv user@ip` |
| 查看 SSH 配置 | `ssh -G myserver` |
| 查看监听端口 | `ss -lntp` |

---

## 8. 三种端口转发的核心区别

| 转发方式 | 方向 | 主要用途 |
|---|---|---|
| `-L` 本地转发 | 本地 → 远程服务 | 访问远程 Web、数据库 |
| `-R` 远程转发 | 远程 → 本地服务 | 将本地代理映射到远程服务器 |
| `-D` 动态转发 | 本地 SOCKS 代理 | 通过远程服务器代理本地网络流量 |

### 记忆方法

- `-L`：Local，本地开端口。
- `-R`：Remote，远程开端口。
- `-D`：Dynamic，动态创建 SOCKS 代理。


