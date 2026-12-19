# 操作系统

本站中文导读按原有章节规划整理。配套视频为 [王道计算机教育公开旧版考点讲解](https://www.bilibili.com/video/BV1YE411D7nH)，首发于 2019-10-05，共 86 P、约 25 小时 2 分。本页分 P 与 2026-12-20 的公开目录对照。视频可能更新选集内容。

## 章节与分 P

| 章 | 导读 | 视频范围 |
| --- | --- | --- |
| 第 1 章 | [操作系统概述](#chapter-1) | [P2](https://www.bilibili.com/video/BV1YE411D7nH?p=2) – [P11](https://www.bilibili.com/video/BV1YE411D7nH?p=11) |
| 第 2 章 | [进程、线程与同步](#chapter-2) | [P12](https://www.bilibili.com/video/BV1YE411D7nH?p=12) – [P42](https://www.bilibili.com/video/BV1YE411D7nH?p=42) |
| 第 3 章 | [内存管理](#chapter-3) | [P43](https://www.bilibili.com/video/BV1YE411D7nH?p=43) – [P59](https://www.bilibili.com/video/BV1YE411D7nH?p=59) |
| 第 4 章 | [文件管理](#chapter-4) | [P60](https://www.bilibili.com/video/BV1YE411D7nH?p=60) – [P72](https://www.bilibili.com/video/BV1YE411D7nH?p=72) |
| 第 5 章 | [输入输出管理](#chapter-5) | [P73](https://www.bilibili.com/video/BV1YE411D7nH?p=73) – [P86](https://www.bilibili.com/video/BV1YE411D7nH?p=86) |

[P1](https://www.bilibili.com/video/BV1YE411D7nH?p=1) 是课程说明。

## 第 1 章 · 操作系统概述 {#chapter-1}

系统调用让用户程序请求内核服务。内核态可以访问受限资源，中断、异常与系统调用分别源于不同事件，但都可能引起控制权转换。调度和地址空间让多个程序共享硬件。

**自测**　以一次普通文件读取为例画出用户态请求、内核检查和返回的顺序。

## 第 2 章 · 进程、线程与同步 {#chapter-2}

进程是运行中的资源和状态，线程共享进程的多项资源，却有独立的执行状态。就绪是等待 CPU，阻塞是等待事件。同步题先标出共享变量、不变式和临界区，再写互斥与等待条件。

**自测**　用两个生产者和一个消费者模拟缓冲区为空、已满和有空间三种状态，检查谁必须等待。

## 第 3 章 · 内存管理 {#chapter-3}

分页利用固定大小的页拆分虚拟地址。页表保存映射，TLB 加速最近的地址转换。TLB 未命中时可以查页表，只有所需页当前不在内存中并触发缺页异常时才需依系统策略装入。

**自测**　给定 4 KiB 页，拆分虚拟地址 0x12345，再把页内偏移拼到给定页框号后。

## 第 4 章 · 文件管理 {#chapter-4}

目录负责从名字定位文件元数据，文件的逻辑偏移由实现映射到磁盘块。连续、链接与索引分配在顺序访问、随机访问和增长能力上的代价不同。

**自测**　画出索引文件读取第三个逻辑块的步骤，再说明同一文件追加块时修改哪些元数据。

## 第 5 章 · 输入输出管理 {#chapter-5}

驱动将设备命令与操作系统的统一接口衔接。轮询用 CPU 主动查看状态，中断让设备通知状态变化，DMA 降低成块数据搬运时 CPU 的参与程度。磁盘调度题要先约定初始头位置和方向。

**自测**　以一次读取连续四块为例，标出 CPU、DMA 控制器、设备和内存参与的阶段。

## 来源

- [王道原视频及选集](https://www.bilibili.com/video/BV1YE411D7nH)
- [Operating Systems: Three Easy Pieces 1.10](https://pages.cs.wisc.edu/~remzi/OSTEP/)
