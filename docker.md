docker

On MAC OS， run "docker" from system

run web-ui from docker

~$docker run -d -p 3000:8080 --name open-webui -e OLLAMA_BASE_URL=http://192.168.10.5:11434 ghcr.io/open-webui/open-webui:main

查看下载缓存：部分下载的层（处于未完成状态）可能会被 Docker 存放在缓存目录中。你可以通过以下命令查看下载进度和缓存：

```bash
docker system df
```
这个命令会显示镜像、容器和构建缓存 (Build Cache) 占用的空间。
清理不完整的下载：如果你想彻底清理所有未完成的下载缓存和临时文件，可以运行：

```bash
docker system prune
```
这个命令会删除所有停止的容器、未使用的网络、悬挂的镜像和构建缓存。加上 -a 参数还会删除更多未使用的镜像。

## 检查现有的容器

查看docker中实际管理的容器, 若不是系统组件，可以删除
```bash
docker ps -a

docker rm -f <容器ID或名称>
docker rmi -f <镜像ID或名称>
```

## 创建一个持久化的Ubuntu开发环境
Docker 本身是容器管理工具，而 Ubuntu 是运行在其中的“系统镜像”
操作非常简单，核心就是两条命令：先拉取 Ubuntu 镜像，再运行容器。

```bash
mkdir ./work/ubuntu-data

docker run -dit \
  --name ubuntu-dev \
  --hostname ubuntu-dev \
  --restart unless-stopped \
  --cpus="2" \
  --memory="4g" \
  --mount type=bind,source=/Users/wenyuc/work/ubuntu-data,target=/data \
  -p 2222:22 \
  ubuntu:latest /bin/bash
```

关键参数说明：
-dit：-d 后台运行，-i 保持标准输入打开，-t 分配伪终端。这三者结合让容器在后台持续运行。
--name my-ubuntu：给容器起个名字，方便以后启动、停止或进入。
--restart unless-stopped：让容器在 Docker 重启或意外退出时自动启动（除非你手动停止了它）。
--mount ...：把 Mac 上的 /tmp/ubuntu-data 目录挂载到容器的 /data 目录。这样在容器里往 /data 放文件，Mac 上也能看到，数据不会丢。
-p 2222:22：把 Mac 的 2222 端口映射到容器的 22 端口（SSH 服务），如果你需要在容器里跑 SSH 服务，这个映射会很有用。

输出:
```text
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
07873f573b71: Pull complete
061e132f6062: Pull complete
Digest: sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd
Status: Downloaded newer image for ubuntu:latest
64b2da34c76cc0af660048678c3de19cfdcfafe35cda939be8bfd08763b7f009
```
### 检查新安装的容器：
```bash
docker ps -a
CONTAINER ID   IMAGE                                       COMMAND                  CREATED         STATUS                          PORTS                                         NAMES
64b2da34c76c   ubuntu:latest                               "/bin/bash"              3 minutes ago   Up 3 minutes                    0.0.0.0:2222->22/tcp, [::]:2222->22/tcp       ubuntu-dev
```

### 进入容器
```bash
docker exec -it ubuntu-dev /bin/bash
```
命令行提示符变成：
```text
root@ubuntu-dev:/#
```
### 安装openssh-server

```bash
apt-get update && apt-get install -y openssh-server vim
```
修改/etc/ssh/sshd_config
```text
PermitRootLogin yes
PasswordAuthentication yes
```

### 启动sshd服务
```bash
ps aux|grep ssh
service ssh start ｜ restart
```
每次container启动前，都没有启动ssh服务

### 在容器内创建一个和Mac用户UID，GID一致的用户
On MacOS,
```bash
id -u
502
id -g
20
```
On Ubuntu-dev container,
```bash
# 创建用户组（如果 GID 已存在会报错，可忽略或换用现有组）
groupadd -g 20 devuser

# 创建用户，指定 UID、GID、家目录和 shell
useradd -u 501 -g 20 -m -d /home/devuser -s /bin/bash devuser
```
创建成功，但是有一个告警，但是不影响使用：
```text
useradd warning: wenyuc's uid 502 outside of the UID_MIN 1000 and UID_MAX 60000 range.
root@ubuntu-dev:/tmp# su - wenyuc
wenyuc@ubuntu-dev:~$ id -u
502
wenyuc@ubuntu-dev:~$ id -g
20
UID_MIN, UID_MAX参数在配置文件/etc/login.defs中定义
```

### 安装标准c/c++开发环境
```bash
apt install -y build-essential gdb cmake lldb #apt不会保留cache
apt install -y flex bison libssl-dev libelf-dev libncurses-dev bc dwarves #其他内核编译必须的依赖包
```
这些包提供了词法/语法分析器、加密库、ELF 操作库以及 menuconfig 界面所需的 ncurses 库。

### 安装git client
```bash
apt install -y git
```
然后将一个可用的.netrc文件复制到～/.netrc

### 将过程保存为Dockerfile
```bash
mkdir ~/.docker_build
cd ~/.docker_build
mv ../Dockerfile .
docker build -t ubuntu-dev .  #-t指定镜像名,上下文是当前目录的Dockerfile
```

### 编译 x86-64 内核验证环境
```bash
# 下载内核源码（选一个稳定版本即可）
git clone --depth 1 --branch v6.6 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
cd linux

# 使用当前机器的配置作为基础
make defconfig

# 编译（-j 后接核心数加速）
make -j$(nproc)
```
编译完成后，`arch/x86/boot/bzImage` 就是可引导的内核镜像。

### 用QEMU验证刚编好的内核镜像
用 QEMU 快速验证刚编译好的 bzImage，最直接的方式是配合一个极简的 initramfs 启动。这样不需要安装完整的发行版，几秒钟就能看到内核启动日志和 shell。

安装QUMU和必要的依赖包
```bash
sudo apt install qemu-system-x86 busybox-static cpio -y
```
`busybox-static` 用来制作一个包含基本命令的微型根文件系统，`cpio` 用于打包。

