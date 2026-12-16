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
docker exec -it ubuntu-dev /bin/bash #-i 保持标准输入打开，-t 分配伪终端。
```

命令行提示符变成：
```text
root@ubuntu-dev:/#
```
检查ubuntu虚拟机版本
```bash
cat /etc/os-release
检查VERSION_ID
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
### 通过ssh连接到容器
```bash
ssh -p 2222 wenyuc@localhost
```
wenyuc@localhost's password:
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.14-linuxkit x86_64)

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
cd ~/work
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

**安装QUMU和必要的依赖包**
```bash
sudo apt install qemu-system-x86 busybox-static cpio -y
```
`busybox-static` 用来制作一个包含基本命令的微型根文件系统，`cpio` 用于打包。

**制作极简initramfs（最简验证）**
系统自带的静态busybox做一个极简的环境
```bash
# 1. 建立目录结构
mkdir -p /tmp/initramfs/{bin,proc,sys,dev}
cd /tmp/initramfs

# 2. 放入静态 busybox 并建立常用命令链接
cp /bin/busybox bin/
ln -s busybox bin/sh
ln -s busybox bin/mount
ln -s busybox bin/ls

# 3. 编写 init 脚本（内核启动后执行的第一个程序）
cat > init <<'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
echo "======================================"
echo " Kernel booted successfully in QEMU!"
echo "======================================"
exec /bin/sh
EOF
chmod +x init

# 4. 打包成 cpio.gz 格式
find . | cpio -o -H newc | gzip > /tmp/initramfs.cpio.gz
```

**启动QEMU**
```bash
qemu-system-x86_64 \
  -kernel ~/linux/arch/x86/boot/bzImage \
  -initrd /tmp/initramfs.cpio.gz \
  -append "console=ttyS0" \
  -nographic \
  -m 512
```

参数说明：
-kernel：直接加载你编译的 bzImage，跳过引导程序。
-initrd：加载刚才制作的微型文件系统。
-append "console=ttyS0"：把内核输出重定向到当前终端。
-nographic：不弹图形窗口，纯命令行交互。
-m 512：分配 512MB 内存。

如果一切正常，你会在终端里看到内核启动日志刷过，最后停在 Kernel booted successfully in QEMU! 以及一个 # 提示符下。这说明你的 x86-64 内核编译完全成功。

退出ctrl+a,松开，再按x

### initramfs
`initramfs`（initial RAM filesystem，初始内存文件系统）是内核启动过程中一个**临时的根文件系统**。它在刚才的 QEMU 验证里扮演了"内核启动后第一个能落脚的地方"的角色。

**它解决什么问题**

内核编译出来后，本身只是一个"光杆"二进制，它需要挂载一个真正的根文件系统（rootfs）才能运行用户程序（比如 `sh`、`mount`、`init`）。但真实系统的根分区可能位于 LVM、加密卷、RAID、NFS 或某个需要特殊驱动的磁盘上——**内核在加载这些驱动之前，根本看不到那个根分区**。

`initramfs` 就是为了打破这个鸡生蛋问题：内核先把一个打包在内存里的小文件系统解压到 RAM 中，在它里面运行一个 `init` 程序，由这个程序去加载必要的驱动、解密磁盘、激活 LVM，最终把真正的根分区挂载起来，再切换到真实的 `/`（这一步叫 `switch_root`）。

**在 QEMU 验证里发生了什么**

并没有给 QEMU 提供任何磁盘，所以不存在"真实的根分区"。内核启动后，发现你通过 `-initrd` 传入了 `initramfs.cpio.gz`，就把它解压到内存中作为初始 rootfs，然后执行里面的 `/init` 脚本，它做了三件事：

```sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
```

挂载 `proc`、`sysfs`、`devtmpfs` 这三个虚拟文件系统，让 `busybox sh` 能正常读取进程信息、内核参数和设备节点。最后 `exec /bin/sh` 就让你拿到了 shell 提示符。

所以你的验证流程本质上是：**内核 → 解压 initramfs 到内存 → 执行 /init → 拿到 shell**，全程不碰任何磁盘，这也是它能秒级启动的原因。

**格式与打包方式**

`initramfs` 的载体是 **cpio 归档**（常用 `newc` 格式），可以再用 gzip/xz/zstd 压缩。你用的命令就是标准做法：

```bash
find . | cpio -o -H newc | gzip > /tmp/initramfs.cpio.gz
```

内核配置里有 `CONFIG_BLK_DEV_INITRD` 选项来支持它。它和旧式的 `initrd`（initial ramdisk）不同：`initrd` 是一个带文件系统的块设备镜像，需要挂载；而 `initramfs` 是直接解压进内存的 cpio 归档，更简单、更快，现代发行版都改用 `initramfs` 了。

**在真实发行版里它长什么样**

你日常用的 Ubuntu 在 `/boot` 下会有一个 `initrd.img-<version>` 文件，那就是发行版为你生成的 initramfs。它里面除了 busybox 风格的 `/init`，还打包了磁盘驱动、`cryptsetup`、`lvm` 等工具，`/init` 脚本会按需调用它们，最后 `switch_root` 到你真正的根分区。

### busybox
BusyBox 是一个将许多常用 Unix 工具的精简版本打包进**单个可执行文件**里的工具集，常被称为“嵌入式 Linux 的瑞士军刀”。在你的 initramfs 场景里，它扮演的就是那个提供 `sh`、`mount`、`ls` 等基础命令的“微型工具箱”。

**它的核心特点：一个文件，多种身份**

BusyBox 之所以能保持极小体积（通常只有几百 KB 到几 MB），是因为它采用了 **“多调用二进制”（multi-call binary）** 的设计。

当你把它命名为 `ls` 并执行时，它就表现得像 `ls`；命名为 `mount` 时，它就执行 `mount` 的功能。你在上一步做的 `ln -s busybox bin/sh` 和 `ln -s busybox bin/mount`，正是在利用这个机制创建软链接，告诉 BusyBox 此刻该扮演哪个角色。

**为什么 initramfs 需要它**

一个能启动的内核，需要一个“用户空间”来运行初始化脚本和提供交互 shell。如果放入完整的 GNU Coreutils（即 Ubuntu 里那些功能齐全的 `ls`、`mount` 等），体积会迅速膨胀。

BusyBox 的精简版本舍弃了不常用的高级选项，但保留了核心功能，行为与完整版基本一致。这让它非常适合放进内存中的 `initramfs`。BusyBox 官方文档也提到，要搭建一个可运行的系统，基本只需要内核、BusyBox，再加上 `/dev` 和 `/etc` 里的一些配置文件。

### QEMU (Quick Emulator)
QEMU 是一个通用的、开源的**机器模拟器与虚拟化工具**。简单来说，它可以用软件模拟出一台完整的计算机（包括 CPU、内存和各种外设），让你在当前电脑上运行原本为其他硬件或架构设计的操作系统和程序。

两种主要工作模式
结合你目前的内核验证场景，QEMU 主要有两种用法：

*   **系统模拟 (System Emulation)**：这是你正在用的模式。它模拟一整台机器，让你能启动一个完整的操作系统（比如你编译的 Linux 内核）。即使你的宿主机是 x86-64，它也能通过动态翻译，模拟出 ARM 环境来运行 ARM 程序。
*   **用户模式模拟 (User Mode Emulation)**：这种模式下，QEMU 只模拟 CPU 和系统调用，让你能在一种架构（如 x86）上直接运行另一种架构（如 ARM）编译的单个 Linux 程序，通常用于跨平台开发测试。

与当前工作的关联
在之前用 `qemu-system-x86_64` 启动 `bzImage` 和 `initramfs` 时，QEMU 就是在做**系统模拟**：它虚拟出了一台足够运行 Linux 内核的 x86-64 电脑。由于没有使用硬件加速（如 KVM），它完全通过软件指令翻译来运行内核，所以你能看到完整的启动日志。这种纯软件模拟的方式通用性最强，也为你后续模拟 ARM 环境（比如 STM32MP1）验证内核打下了基础。

性能与定位
QEMU 是一个功能强大的底层工具。当它在 Linux 上配合 KVM 内核模块使用时，可以直接利用宿主机的硬件虚拟化能力，让虚拟机的性能接近原生。不过，在你目前的开发验证场景中，纯模拟模式已经完全够用。

### 安装stm32f407zg bootloader+freertos编译链
```bash
apt update
apt install -y gcc-arm-none-eabi binutils-arm-none-eabi libnewlib-arm-none-eabi libnewlib-doc
dpkg -L gcc-arm-none-eabi | grep /lib/ | xargs ls -l
dpkg -L gcc-arm-none-eabi | grep /include/ | xargs ls -l
apt install -y gdb-multiarch
```