# Linux 文件系统常用操作手册

## 1. Linux 文件系统基础

### 1.1 Linux 文件系统目录结构

Linux 采用树形目录结构，所有文件和目录都从根目录 `/` 开始。

常见目录及其作用：

| 目录 | 作用 |
|---|---|
| `/` | 根目录，所有目录的起点 |
| `/home` | 普通用户的家目录 |
| `/root` | root 用户的家目录 |
| `/bin` | 基础用户命令 |
| `/sbin` | 系统管理命令 |
| `/etc` | 系统配置文件 |
| `/usr` | 用户程序、库文件及共享资源 |
| `/var` | 日志、缓存等经常变化的数据 |
| `/tmp` | 临时文件 |
| `/opt` | 可选软件安装目录 |
| `/dev` | 设备文件 |
| `/proc` | 进程和内核信息的虚拟文件系统 |
| `/sys` | 设备和内核相关信息 |
| `/mnt` | 临时文件系统挂载点 |
| `/media` | 可移动设备挂载点 |

### 1.2 绝对路径与相对路径

**绝对路径：** 从根目录 `/` 开始的完整路径。

```bash
/home/user/project
```

**相对路径：** 相对于当前所在目录的路径。

```bash
./project
../project
```

常见路径符号：

| 符号 | 含义 |
|---|---|
| `/` | 根目录 |
| `~` | 当前用户的家目录 |
| `.` | 当前目录 |
| `..` | 上一级目录 |
| `-` | 上一次所在目录 |

---

## 2. 目录导航

### 2.1 查看当前所在目录

```bash
pwd
```

### 2.2 查看目录内容

```bash
# 查看当前目录
ls

# 查看详细信息
ls -l

# 显示隐藏文件
ls -a

# 显示详细信息，包括隐藏文件
ls -la

# 按文件大小排序
ls -lhS

# 按修改时间排序
ls -lt

# 以易读方式显示文件大小
ls -lh
```

### 2.3 切换目录

```bash
# 进入指定目录
cd /home/user

# 进入家目录
cd ~

# 返回上一级目录
cd ..

# 返回上一次所在目录
cd -

# 进入根目录
cd /

# 进入当前目录下的 project
cd ./project
```

---

## 3. 创建文件和目录

### 3.1 创建目录

```bash
# 创建单个目录
mkdir project

# 创建多个目录
mkdir dir1 dir2 dir3

# 递归创建多级目录
mkdir -p project/src/module

# 创建目录时同时指定权限
mkdir -m 755 project
```

### 3.2 创建空文件

```bash
# 创建空文件
touch README.md

# 创建多个文件
touch file1.txt file2.txt file3.txt

# 更新文件时间戳；不存在时创建文件
touch test.txt
```

### 3.3 创建文件并写入内容

```bash
# 覆盖写入
echo "Hello Linux" > test.txt

# 追加写入
echo "Hello Git" >> test.txt

# 使用 cat 输入多行内容
cat > test.txt << EOF
第一行
第二行
第三行
EOF
```

注意：

- `>`：覆盖文件原有内容。
- `>>`：在文件末尾追加内容。

---

## 4. 文件和目录复制

### 4.1 cp 命令

```bash
# 复制文件
cp file.txt backup.txt

# 将文件复制到指定目录
cp file.txt /home/user/backup/

# 复制多个文件
cp file1.txt file2.txt backup/

# 复制目录及其内容
cp -r project backup/

# 复制时显示详细过程
cp -v file.txt backup.txt

# 复制并保留文件属性
cp -p file.txt backup.txt

# 递归复制并尽可能保留文件属性
cp -a project backup/
```

常用参数：

| 参数 | 含义 |
|---|---|
| `-r` | 递归复制目录 |
| `-a` | 归档复制，尽可能保留属性 |
| `-p` | 保留权限、时间戳等属性 |
| `-f` | 强制覆盖 |
| `-i` | 覆盖前询问 |
| `-v` | 显示操作过程 |

---

## 5. 文件和目录移动、重命名

### 5.1 mv 命令

```bash
# 移动文件
mv file.txt /home/user/backup/

# 移动目录
mv project /home/user/

# 重命名文件
mv old.txt new.txt

# 重命名目录
mv old_dir new_dir

# 移动多个文件
mv file1.txt file2.txt backup/
```

注意：`mv` 既可以移动文件，也可以重命名文件。

---

## 6. 删除文件和目录

### 6.1 rm 命令

```bash
# 删除文件
rm file.txt

# 删除多个文件
rm file1.txt file2.txt

# 删除前询问
rm -i file.txt

# 强制删除文件
rm -f file.txt

# 递归删除目录及其内容
rm -r project

# 强制递归删除目录
rm -rf project
```

### 6.2 rmdir 命令

```bash
# 删除空目录
rmdir empty_dir

# 递归删除多级空目录
rmdir -p dir1/dir2/dir3
```

**安全提醒：**

`rm -rf` 非常危险，执行前一定要检查路径。

尤其不要随意执行：

```bash
rm -rf /
rm -rf /*
rm -rf ~/*
```

Linux 通常没有类似 Windows 回收站的默认机制，删除后不容易恢复。

---

## 7. 文件内容查看

### 7.1 cat 命令

```bash
# 查看文件全部内容
cat file.txt

# 同时查看多个文件
cat file1.txt file2.txt

# 显示行号
cat -n file.txt

# 查看文件内容并追加行号
cat -b file.txt
```

适用于内容较少的文件。

### 7.2 less 命令

```bash
less file.txt
```

常用快捷键：

| 快捷键 | 作用 |
|---|---|
| `Space` | 向下翻页 |
| `b` | 向上翻页 |
| `↑ / ↓` | 上下移动 |
| `g` | 跳到文件开头 |
| `G` | 跳到文件末尾 |
| `/keyword` | 向下搜索 |
| `?keyword` | 向上搜索 |
| `n` | 下一个匹配项 |
| `q` | 退出 |

适合查看大型日志文件。

### 7.3 head 命令

```bash
# 查看前 10 行
head file.txt

# 查看前 20 行
head -n 20 file.txt

# 查看前 100 个字节
head -c 100 file.txt
```

### 7.4 tail 命令

```bash
# 查看最后 10 行
tail file.txt

# 查看最后 20 行
tail -n 20 file.txt

# 实时监控日志文件
tail -f app.log

# 实时监控日志，即使文件被重新创建也继续跟踪
tail -F app.log
```

科研开发中，`tail -f` 经常用于查看程序运行日志。

### 7.5 wc 命令

```bash
# 统计行数、单词数、字节数
wc file.txt

# 统计行数
wc -l file.txt

# 统计单词数
wc -w file.txt

# 统计字节数
wc -c file.txt
```

---

## 8. 文件搜索

### 8.1 find 命令

`find` 可以根据文件名、类型、大小、修改时间等条件搜索文件。

```bash
# 搜索当前目录下的文件
find . -name "test.txt"

# 搜索指定目录下的文件
find /home/user -name "test.txt"

# 忽略大小写搜索
find . -iname "test.txt"

# 搜索所有 .txt 文件
find . -name "*.txt"

# 搜索目录
find . -type d

# 搜索普通文件
find . -type f

# 搜索大于 100MB 的文件
find . -type f -size +100M

# 搜索最近 7 天修改过的文件
find . -type f -mtime -7

# 搜索最近 1 天修改过的文件
find . -type f -mtime -1
```

### 8.2 which 命令

查找可执行命令所在位置：

```bash
which python
which git
which gcc
```

### 8.3 whereis 命令

查找命令的二进制文件、源代码和手册位置：

```bash
whereis python
whereis gcc
```

---

## 9. 文件内容搜索

### 9.1 grep 命令

```bash
# 搜索包含 keyword 的行
grep "keyword" file.txt

# 忽略大小写
grep -i "keyword" file.txt

# 显示匹配行的行号
grep -n "keyword" file.txt

# 递归搜索目录下所有文件
grep -r "keyword" ./project

# 显示不包含 keyword 的行
grep -v "keyword" file.txt

# 统计匹配行数
grep -c "keyword" file.txt

# 搜索多个关键词
grep -E "error|warning" app.log
```

### 9.2 grep 与管道结合

```bash
# 从文件中筛选包含 error 的内容
cat app.log | grep "error"

# 查看进程并搜索指定程序
ps aux | grep python

# 查看日志中的错误信息
tail -f app.log | grep "ERROR"
```

### 9.3 管道符 |

管道符用于将前一个命令的输出传递给后一个命令。

```bash
命令1 | 命令2
```

例如：

```bash
ls -l | grep ".txt"
```

表示先列出文件，再筛选 `.txt` 相关内容。

---

## 10. 文件权限管理

### 10.1 查看文件权限

```bash
ls -l
```

示例：

```text
-rwxr-xr-- 1 user user 1024 Dec 1 10:00 test.sh
```

权限说明：

```text
- rwx r-x r--
  │   │   │
  │   │   └── 其他用户权限
  │   └────── 所属用户组权限
  └────────── 文件所有者权限
```

第一个字符表示文件类型：

| 符号 | 含义 |
|---|---|
| `-` | 普通文件 |
| `d` | 目录 |
| `l` | 符号链接 |

权限含义：

| 权限 | 含义 | 数值 |
|---|---|---|
| r | 读取 | 4 |
| w | 写入 | 2 |
| x | 执行 | 1 |

### 10.2 chmod 修改权限

```bash
# 所有者增加执行权限
chmod u+x test.sh

# 所有用户增加执行权限
chmod a+x test.sh

# 所有者设置读写执行权限
chmod u=rwx test.sh

# 数字方式设置权限
chmod 755 test.sh

# 设置为 644
chmod 644 test.txt

# 递归修改目录权限
chmod -R 755 project/
```

常见权限组合：

| 权限 | 含义 |
|---|---|
| 777 | 所有人可读、写、执行 |
| 755 | 所有者可读写执行，其他人可读执行 |
| 700 | 只有所有者可读写执行 |
| 644 | 所有者可读写，其他人只读 |
| 600 | 只有所有者可读写 |

注意：不要为了方便随意使用 `chmod 777`。

### 10.3 chown 修改文件所有者

```bash
# 修改文件所有者
sudo chown user file.txt

# 修改文件所有者和所属组
sudo chown user:group file.txt

# 递归修改目录所有者
sudo chown -R user:group project/
```

### 10.4 chgrp 修改所属组

```bash
# 修改文件所属组
sudo chgrp group file.txt

# 递归修改目录所属组
sudo chgrp -R group project/
```

---

## 11. 文件链接

Linux 支持硬链接和软链接。

### 11.1 创建软链接

```bash
# 创建软链接
ln -s /home/user/project /home/user/project_link
```

软链接类似于 Windows 的快捷方式。

### 11.2 创建硬链接

```bash
ln file.txt file_link.txt
```

硬链接与原文件指向同一个 inode。

### 11.3 查看链接信息

```bash
ls -l
```

注意：

- 软链接可以指向目录，也可以跨文件系统。
- 硬链接通常不能跨文件系统。
- 硬链接一般不能直接用于目录。

---

## 12. 文件压缩与解压

### 12.1 tar 命令

```bash
# 打包成 tar 文件
tar -cvf archive.tar project/

# 解包 tar 文件
tar -xvf archive.tar

# 打包并使用 gzip 压缩
tar -czvf archive.tar.gz project/

# 解压 tar.gz 文件
tar -xzvf archive.tar.gz

# 打包并使用 bzip2 压缩
tar -cjvf archive.tar.bz2 project/

# 解压 tar.bz2 文件
tar -xjvf archive.tar.bz2

# 查看压缩包内容
tar -tvf archive.tar
```

常见参数：

| 参数 | 含义 |
|---|---|
| `-c` | 创建压缩包 |
| `-x` | 解压 |
| `-v` | 显示过程 |
| `-f` | 指定文件名 |
| `-z` | 使用 gzip |
| `-j` | 使用 bzip2 |
| `-t` | 查看压缩包内容 |

### 12.2 zip 和 unzip

```bash
# 压缩文件
zip archive.zip file.txt

# 压缩整个目录
zip -r archive.zip project/

# 解压文件
unzip archive.zip

# 解压到指定目录
unzip archive.zip -d ./output/

# 查看压缩包内容
unzip -l archive.zip
```

---

## 13. 磁盘空间管理

### 13.1 df 命令

查看磁盘分区使用情况：

```bash
# 查看磁盘空间
df -h

# 查看文件系统类型
df -T

# 查看指定目录所在磁盘
df -h /home
```

### 13.2 du 命令

查看目录或文件占用空间：

```bash
# 查看当前目录总大小
du -sh .

# 查看指定目录大小
du -sh project/

# 查看当前目录下各文件和目录大小
du -sh *

# 按大小排序
du -sh * | sort -h

# 查看目录下一级子目录大小
du -h --max-depth=1 .
```

### 13.3 lsblk 命令

查看磁盘和分区信息：

```bash
lsblk
```

### 13.4 free 命令

查看内存使用情况：

```bash
free -h
```

---

## 14. 文件描述与类型查看

### 14.1 file 命令

查看文件类型：

```bash
file test.txt
file program
file archive.tar.gz
```

### 14.2 stat 命令

查看文件详细属性：

```bash
stat file.txt
```

### 14.3 basename 和 dirname

```bash
# 获取文件名
basename /home/user/project/test.txt

# 获取目录名
dirname /home/user/project/test.txt
```

---

## 15. 常用快捷键

| 快捷键 | 作用 |
|---|---|
| `Ctrl + C` | 终止当前前台程序 |
| `Ctrl + D` | 发送 EOF，通常用于退出 Shell |
| `Ctrl + Z` | 暂停当前前台程序 |
| `Ctrl + L` | 清屏 |
| `Ctrl + A` | 移动到命令行开头 |
| `Ctrl + E` | 移动到命令行末尾 |
| `Ctrl + U` | 删除光标前的内容 |
| `Ctrl + K` | 删除光标后的内容 |
| `Tab` | 自动补全命令或路径 |
| `↑ / ↓` | 浏览历史命令 |

---

## 16. 日常开发常用操作组合

### 16.1 创建项目目录

```bash
mkdir -p ~/workspace/project/{src,include,build,docs}
cd ~/workspace/project
```

### 16.2 查看项目目录结构

```bash
ls -lah
tree
```

如果没有安装 tree：

```bash
sudo apt install tree
```

### 16.3 查找所有 C++ 源文件

```bash
find . -type f \( -name "*.cpp" -o -name "*.cc" -o -name "*.h" \)
```

### 16.4 查找大于 1GB 的文件

```bash
find . -type f -size +1G
```

### 16.5 查看日志中的错误信息

```bash
grep -in "error" app.log
```

### 16.6 实时查看程序日志

```bash
tail -f app.log
```

### 16.7 统计代码文件数量

```bash
find . -type f \( -name "*.c" -o -name "*.cpp" -o -name "*.h" \) | wc -l
```

### 16.8 统计文件夹大小

```bash
du -sh *
```

### 16.9 复制项目并保留属性

```bash
cp -a project/ project_backup/
```

### 16.10 删除编译输出目录

```bash
rm -rf build/
```

执行前确认当前目录和目标路径，避免误删重要数据。

### 16.11 进程与资源排查

**实验一直没有输出，怎么判断它还在做什么？** 在运行实验的机器上，先查看自己的进程，按 CPU 使用率从高到低列出前 10 个：

```bash
ps -u "$(id -un)" -o pid,stat,etime,pcpu,pmem,comm --sort=-pcpu | head -n 11
```

`PID` 是进程号，`ELAPSED` 是启动至今的时间。`STAT` 的首字母为 `R` 表示正在运行或等待 CPU，为 `S` 表示正在等待某个事件。要观察一段时间内的变化，可以用 `top` 跟踪刚查到的 PID。下例中的 `1234` 替换为实际进程号，按 `q` 退出。

```bash
top -p 1234
```

**内存还够不够？** 执行 `free -h`，看 `Mem:` 行的 `available` 列。它估算系统在无需交换的情况下还能给新应用多少内存，其中包含可回收的缓存。使用 NVIDIA GPU 的服务器还可以执行 `nvidia-smi` 查看显存占用、GPU 利用率，以及当前可见的 GPU 进程。

**服务提示 8080 端口已被占用，怎么找进程？** 在运行服务的机器上执行：

```bash
ss -lntp 'sport = :8080'
```

这条命令只列出监听本地 TCP 8080 端口的套接字。查看 `users:` 后的程序名和 `pid=`；普通用户查看其他用户的进程时，这些信息可能不可见。

---

## 17. 高频命令速查表

| 命令 | 作用 |
|---|---|
| `pwd` | 查看当前路径 |
| `ls` | 查看目录内容 |
| `cd` | 切换目录 |
| `mkdir` | 创建目录 |
| `touch` | 创建文件 |
| `cp` | 复制文件或目录 |
| `mv` | 移动或重命名 |
| `rm` | 删除文件或目录 |
| `rmdir` | 删除空目录 |
| `cat` | 查看文件内容 |
| `less` | 分页查看文件 |
| `head` | 查看文件开头 |
| `tail` | 查看文件末尾 |
| `wc` | 统计文件内容 |
| `find` | 查找文件 |
| `grep` | 搜索文本 |
| `which` | 查找命令路径 |
| `chmod` | 修改文件权限 |
| `chown` | 修改文件所有者 |
| `ln` | 创建链接 |
| `tar` | 打包和解压 |
| `zip` | 压缩文件 |
| `unzip` | 解压 ZIP 文件 |
| `df` | 查看磁盘空间 |
| `du` | 查看目录大小 |
| `lsblk` | 查看磁盘设备 |
| `file` | 查看文件类型 |
| `stat` | 查看文件属性 |
| `tree` | 树形显示目录结构 |
| `ps` / `top` | 查看进程快照 / 持续观察进程资源占用 |
| `free -h` | 查看内存总量和可用内存 |
| `ss -lntp` | 查看监听 TCP 端口及对应进程 |
| `nvidia-smi` | 查看 NVIDIA GPU 利用率和显存占用 |

---

## 18. 学习建议

建议按照以下顺序学习 Linux 文件系统操作：

**第一阶段：目录导航**

- `pwd`
- `ls`
- `cd`
- 绝对路径与相对路径

**第二阶段：文件管理**

- `mkdir`
- `touch`
- `cp`
- `mv`
- `rm`

**第三阶段：文件查看与搜索**

- `cat`
- `less`
- `head`
- `tail`
- `find`
- `grep`

**第四阶段：权限管理**

- `chmod`
- `chown`
- `ls -l`

**第五阶段：进阶操作**

- `tar`
- `zip`
- `df`
- `du`
- `ln`

