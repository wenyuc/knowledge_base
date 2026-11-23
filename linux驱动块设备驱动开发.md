
## 块设备驱动目标
以完成一个虚拟磁盘驱动为例，实现虚拟磁盘的驱动。
https://blog.csdn.net/qq_52479948/article/details/134393334

## 磁盘结构
磁盘盘片在旋转的过程中，磁头(Head)在盘片上的轨迹构成一个磁道(Trak),不同的盘片上同半径的磁道构成柱面(Cylinder),将柱面和磁道组合在一起构成磁盘。将一个磁道划分成多个小的扇形区域叫做扇区(Sector)。于是一个磁盘的容量可以通过下面公式计算：
`磁盘容量=磁头数 x 柱面数 x 每磁道的扇区数 x 每扇区的字节数`

## 块设备内核组件
当用户层发起对硬盘的访问操作时，将会涉及下图中的一些内核组件，现在将各个组件的大概作用描述如下。
- VFS (Virtual File System，虚拟文件系统):为应用程序提供统一的文件访问接口,屏蔽了各个具体文件系统的操作细节，是对所有文件系统的一个抽象。
- Disk Caches: 硬盘高速缓存，用于缓存最近访问的文件数据，如果能在高速缓存中找到，就不必去访问硬盘，毕竟硬盘的访问速度要慢很多。
- Disk Filesystem:文件系统，属于映射层(Mapping Layer)。在应用程序开发者的眼一个文件是线性存储的，但实际上它们很有可能是分散存放在硬盘的不同扇区上的.中，文件系统最主要的作用就是要把对文件从某个位置开始的若干个字节访问转换为对磁盘上某些扇区的访问。它是文件在应用层的逻辑视图到磁盘上的物理视图的一个映射。
- Generic Block Layer: 通用块层，用于启动具体的块 IO 操作的层。它是对具体硬盘设备的抽象，使得内核的上层不用关心磁盘硬件上的细节信息。
- I/O Scheduler Layer: I/O 调度层，负责将通用块层的块 IO 操作进行调度、排序和合并操作，使对硬盘的访问更高效。这在后面还会进一步进行说明。
- Block Device Driver: 块设备驱动，也就是块设备驱动开发者写的驱动程序，是我们接下来讨论的话题。

![块设备内核组件](./illustrates/drv/blk_kernel_comp.png "块设备内核组件")

## 块设备驱动核心数据结构和函数
和字符设备一样，块设备也有主次设备号，只是次设备号对应的是块设备的不同分区。相关的函数如下。
```c
int register_blkdev(unsigned int major, const char *name);
void unregister_blkdev(unsigned int major, const char *name);
```
由于块设备的内核的其他组件完成了很多功能，所以块设备驱动基本不需要关心像struct block_device 这样的结构了。驱动开发者更关心的是一个硬盘的整体抽象，内核用struct gendisk 结构来表示，其中需要驱动开发者初始化的成员如下。
```c
struct gendisk {
    int major;
    int first_minor;
    int minors;
    char disk_name[DISK_NAME_LEN];
    const struct block_device_operations *fops;
    struct request_queue *queue;
    void *private_data;
......
};
```
major:主设备号，赋值为注册成功的主设备号。
first_minor:第一个次设备号，通常赋值为 0，磁盘的设备号为注册的主设备号和0,其他分区的次设备号逐个递增。
minors: 次设备号的最大值，因为次设备号通常从0开始，所以也表示块设备最大的分区数。该值被设定后不能再修改。
disk_name: 块设备的名字，如 sda、mmcblk0 等。内核会自动在该名字后追加次设备号作为次设备的名字，如 sda1、mmcblk0p1 等。
private_data: 块设备驱动可以使用该成员保存指向其内部数据的指针。
queue: 请求队列，这个会在后面详细介绍。
fops: 块设备的操作方法集，和字符设备驱动一样，该结构中是一些函数指针，主要成员如下。

```c
struct block_device_operations {
    int (*open) (struct block_device *, fmode_t);
    void (*release) (struct gendisk *, fmode_t);
    int (*ioctl) (struct block_device *, fmode_t, unsigned, unsigned long);
    int (*media_changed) (struct gendisk *);
    int (*revalidate_disk) (struct gendisk *);
    int (*getgeo)(struct block_device *,struct hd_geometry *);
......
};
```
open: 打开块设备时调用，比如用于开始旋转光盘，准备之后的读写操作
release:关闭块设备时调用。
ioctl: 用于完成一些控制操作，但是对块设备的控制很大一部分都被上层的内核组件先截获并处理了，所以在块设备驱动中该函数几乎什么都不用做。
media_changed;用于检测可移动设备的介质是否被更换，如果更换了返回一个非 0值。如果不是可移动设备，该函数不用实现。
revalidate_disk;当介质被更换时，上层内核组件调用该函数，使驱动有机会对设备重新进行一些初始化操作。
getgeo: 向上层返回一些块设备的几何结构信息，如磁头数、柱面数、总的扇区数等。
格式化的软件会用到这些参数，如前面提到的 fdisk。和字符设备不同的是，在操作方法集合中并没有包含与读、写相关的操作，实际上这些操作是通过请求队列和与之绑定的请求处理函数来完成的，后面我们会详细谈到这一点。

## eMMC设备驱动

Linux MMC子系统三层架构:
- Host控制器驱动（初始化SoC MMC控制器、注册mmc_host_ops）;
- MMC Core（发送CMD0/1/2/3/9完成设备识别与CID/CSD/EXT_CSD读取）;
- mmc_blk块设备层（将文件系统bio请求翻译为CMD17/18/24/25读写命令）。
  
需要动手写的：
Host控制器驱动（上述第一项）
唯一与具体 SoC 硬件相关的层级，负责操作控制器寄存器、配置时钟/DMA/中断、实现 struct mmc_host_ops 回调。当你为特定平台实现 eMMC 驱动时，本质上是在实现 Host 层。只要 Host 驱动正确实现了 mmc_host_ops 接口并注册到 Core 层，通用的 Block 层和 Core 层就会自动接管后续的协议交互和块设备创建，无需任何修改。

Linux内核的MMC子系统提供了框架，但SoC内部的MMC/SD控制器寄存器怎么操作、时钟怎么配、DMA怎么设、中断怎么处理，这些是芯片厂商或BSP工程师需要实现的。
- 需要在 `drivers/mmc/host/` 目录下，针对你的平台编写一个平台驱动（Platform Driver），核心是：
- 实现 `struct mmc_host_ops` 中的回调函数，比如 `request`（发送命令）、`set_ios`（设置时钟/总线宽度）等。
- 在`probe`函数中申请寄存器资源、时钟、中断，调用 `mmc_alloc_host` 和 `mmc_add_host` 注册到MMC子系统。
- 在`remove`函数中释放资源、注销中断、调用 `mmc_remove_host` 删除设备。
- 添加 `mmc_host_driver` 到 `mmc_host_drivers` 链表，这样MMC子系统才能找到你的驱动。

实现或移植工作主要包含：
Host 驱动开发/适配：实现或修改 drivers/mmc/host/ 下的控制器驱动（如 `sdhci-of-dwcmshc.c、mtk-sd.c `等），核心是完善 `request、set_ios、get_cd` 等回调函数。
设备树配置：在 `.dts/.dtsi` 中定义控制器节点，包括 compatible、reg、interrupts、clocks、bus-width、supports-emmc、no-sd 等属性。
内核配置（Kconfig）：启用对应的 Host 控制器驱动选项（如 CONFIG_MMC_SDHCI_OF_DWCMSHC）。
上述所有工作均不涉及 drivers/mmc/block/ 目录下的代码。

不需要动手写的：
-  Core层（drivers/mmc/core/）：实现 MMC/eMMC 协议栈、卡识别、状态机、命令封装。这也是硬件无关的通用协议实现。负责发送CMD0/CMD1/CMD2/CMD3/CMD9等标准命令完成设备识别，以及后续的协议交互。这部分是内核通用代码，已经实现了eMMC/SD/SDIO的标准协议流程。不需要重新写一套发命令的逻辑，而是确保的Host驱动能正确响应Core层发起的请求。

- Block层（drivers/mmc/core/block.c）：把文件系统的bio请求翻译成eMMC的CMD17/18/24/25，并管理请求队列。负责将 eMMC 抽象为标准块设备（/dev/mmcblk0），处理文件系统请求、I/O 调度、分区管理等。这部分代码是硬件无关的通用逻辑，由内核统一维护。

现在drivers/mmc/block目录已经没有了，都合并到core/block.c， 包括ioctl 函数也合并到core/block.c中。
尽管 ioctl 代码物理位置上在 core/block.c，但它的性质依然是硬件无关的通用逻辑：
它只负责将用户空间的 ioctl 参数解析为 struct mmc_request，然后交给 Core 层下发；
它不直接操作任何控制器寄存器；
只要你的 Host 驱动正确实现了 struct mmc_host_ops，这些 ioctl 函数就能自动工作，无需修改。

可以简化理解成
```text
文件系统
  → block 层
    → core 层（协议、命令、状态机）
      → host 层（寄存器、DMA、中断）
        → MMC/SD/eMMC 硬件
          → MMC/SD/eMMC 硬件控制器
```

还需要做的：设备树配置
除了Host驱动，你通常还需要在设备树（.dts）中描述eMMC控制器的硬件信息：寄存器基地址、中断号、时钟、引脚复用（pinctrl）、总线宽度（bus-width）、是否非可移除（non-removable）等。这些信息会被Host驱动解析，用来正确初始化硬件。

**何时才需要关注 Block 层**
仅在以下极少数特殊场景下，才可能需要修改或深入理解 Block 层：
eMMC 设备有非标准的分区布局或自定义 ioctl 命令；
需要支持内核尚未实现的 eMMC 新特性（如新的 CQE 扩展、特殊 RPMB 访问方式）；
调试块设备层面的性能问题或数据完整性问题。
对于常规的 eMMC 控制器驱动实现或平台移植，Block 层是完全透明的。

简单来说，
eMMC在Linux下分三层：Host驱动、Core层、Block层。工作集中在Host控制器驱动的适配——针对SoC的MMC控制器实现mmc_host_ops回调，并配置设备树（时钟、引脚、总线宽度），让内核的MMC Core能正确识别板载eMMC并创建/dev/mmcblk节点。Core层和Block层是内核通用代码，负责标准协议交互和块设备抽象，不需要重写，但我理解它们的流程，调试时能顺着调用链定位问题。

见示例： https://android.googlesource.com/kernel/common.git/+/3ad2f3fbb961429d2aa627465ae4829758bc7e07/drivers/mmc/host/mmci.c#2

eMMC设备驱动开发，需要了解的几个核心数据结构如下。

```c
struct mmc_host {}  mmc_host结构
struct mmc_card {}  mmc_card结构
struct mmc_driver {}  mmc_driver结构
struct mmc_part {}  mmc_part结构
struct mmc_part_map {}  mmc_part_map结构
struct mmc_part_type {}  mmc_part_type结构
struct mmc_part_type_map {}  mmc_part_type_map结构
struct mmc_part_type_map_entry {}  mmc_part_type_map_entry结构
struct mmc_part_type_map_entry_range {}  mmc_part_type_map_entry_range结构
struct mmc_part_type_map_entry_range_entry {}  mmc_part_type_map_entry_range_entry结构
struct mmc_part_type_map_entry_range_entry_range {}  mmc_part_type_map_entry_range_entry_range结构
```

主要的头文件在：
/usr/src/linux-headers-6.8.0-31/include/linux/mmc


## 头文件及驱动实现
这两个目录都属于 Linux 内核头文件包，但分工不同：**`drivers/mmc` 里放的是 MMC 子系统的驱动实现源码，`include/mmc` 里放的是 MMC 子系统对外暴露的接口和数据结构声明。**

### `/usr/src/linux-headers-6.8.0-31/drivers/mmc`

这个目录对应内核源码树里的 `drivers/mmc`，是 MMC/SD/eMMC/SDIO 子系统的**驱动实现目录**。

它通常包含：

- **core/**：MMC 协议核心逻辑，负责卡识别、初始化、命令发送、状态机、电压切换等。
- **host/**：具体主机控制器驱动，例如 sdhci、dw_mmc、mtk-sd 等，负责操作 SoC 上的 MMC 控制器寄存器。
- **block/ 或 card/**：把 MMC/SD/eMMC 设备抽象成块设备，比如生成 `/dev/mmcblk0`。

简单说，这里是“**怎么做**”：MMC 命令怎么发、卡怎么识别、控制器寄存器怎么操作、块设备怎么注册。

### `/usr/src/linux-headers-6.8.0-31/include/mmc`

这个目录对应内核源码里的 `include/linux/mmc`，是 MMC 子系统的**公共头文件目录**。

里面通常是 `.h` 文件，例如：

- `host.h`：定义 `struct mmc_host`、`struct mmc_host_ops`、`struct mmc_ios` 等控制器相关结构。
- `card.h`：定义 `struct mmc_card`、卡类型、状态、EXT_CSD 等卡相关结构。
- `core.h`：定义 `struct mmc_command`、`struct mmc_data`、`struct mmc_request` 等请求与命令结构。

这些头文件不实现具体逻辑，只提供**结构体、宏、函数声明和接口定义**，供驱动代码或其他内核模块包含使用。

### 两者的关系

可以这样理解：

| 目录 | 性质 | 作用 |
|---|---|---|
| `drivers/mmc` | 驱动实现 | 实现 MMC/SD/eMMC/SDIO 的具体逻辑 |
| `include/mmc` | 接口声明 | 提供 MMC 子系统的数据结构和 API 声明 |

如果你是在编译外置内核模块、阅读 MMC 驱动，或者调试 eMMC/SD 相关问题，通常需要同时看这两处：**`include/mmc` 告诉你有哪些结构体和接口，`drivers/mmc` 告诉你这些接口具体是怎么实现的。**

---
如果你正在编写外置MMC驱动模块或排查驱动加载问题，需要我帮你梳理具体的代码示例或排查步骤吗？

