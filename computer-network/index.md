# 计算机网络

本站中文导读按原有章节规划整理。配套视频为 [王道计算机教育公开旧版考点讲解](https://www.bilibili.com/video/BV19E411D78Q)，首发于 2019-10-05，共 94 P、约 35 小时 3 分。本页分 P 与 2026-12-20 的公开目录对照。视频可能更新选集内容。

## 章节与分 P

| 章 | 导读 | 视频范围 |
| --- | --- | --- |
| 第 1 章 | [体系结构与性能](#chapter-1) | [P1](https://www.bilibili.com/video/BV19E411D78Q?p=1) – [P12](https://www.bilibili.com/video/BV19E411D78Q?p=12) |
| 第 2 章 | [物理层](#chapter-2) | [P13](https://www.bilibili.com/video/BV19E411D78Q?p=13) – [P18](https://www.bilibili.com/video/BV19E411D78Q?p=18) |
| 第 3 章 | [数据链路层](#chapter-3) | [P19](https://www.bilibili.com/video/BV19E411D78Q?p=19) – [P44](https://www.bilibili.com/video/BV19E411D78Q?p=44) |
| 第 4 章 | [网络层](#chapter-4) | [P45](https://www.bilibili.com/video/BV19E411D78Q?p=45) – [P73](https://www.bilibili.com/video/BV19E411D78Q?p=73) |
| 第 5 章 | [传输层](#chapter-5) | [P74](https://www.bilibili.com/video/BV19E411D78Q?p=74) – [P86](https://www.bilibili.com/video/BV19E411D78Q?p=86) |
| 第 6 章 | [应用层](#chapter-6) | [P87](https://www.bilibili.com/video/BV19E411D78Q?p=87) – [P94](https://www.bilibili.com/video/BV19E411D78Q?p=94) |

## 第 1 章 · 体系结构与性能 {#chapter-1}

层间服务按约定接口交付，同行协议约定对端如何解释报文。时延可拆成处理、排队、传输与传播。传输时延随报文位数和链路速率变化，传播时延由距离和介质决定。

**自测**　一帧 1,000 字节在 10 Mbit/s 链路上发送需多久？再按给定距离另算传播时间。

## 第 2 章 · 物理层 {#chapter-2}

区分比特率与码元率，用每码元承载的位数联系两者。频带、噪声以及所用信号编码约束可达到的速率。练习前先把题中给出的带宽单位和对数底写清楚。

**自测**　比较每个码元携带 1 位和 2 位时，在相同码元率下的比特率。

## 第 3 章 · 数据链路层 {#chapter-3}

链路层以帧为单位在相邻节点间传递数据。CRC 用来检测损坏，滑动窗口和重传处理可靠交付。交换机通过收到帧的源 MAC 学习端口，通过目的 MAC 决定转发。

**自测**　画出发送方窗口宽度为 4、第二帧丢失时，回退 N 帧与选择重传各会补发哪些帧。

## 第 4 章 · 网络层 {#chapter-4}

IP 提供跨网络寻址与转发。转发查找目的地址的最长匹配前缀，路由协议决定路由表如何生成。ARP 帮助在本地链路定位下一跳。

**自测**　一台路由器同时有默认路由、10.0.0.0/8 与 10.1.0.0/16，给出 10.1.2.3 的匹配结果。

## 第 5 章 · 传输层 {#chapter-5}

端口用于分用。TCP 用序号、确认和重传提供可靠的字节流。流量控制考虑对端接收能力，拥塞控制根据路径状态调整发送规模。UDP 提供数据报传输，并保留应用层报文边界。

**自测**　写出同一窗口内接收方通告窗口缩小和网络拥塞两种情形中，发送方分别看什么信号。

## 第 6 章 · 应用层 {#chapter-6}

DNS 将名字查询拆成多步或交给递归解析器，缓存的有效期由 TTL 限定。HTTP 使用请求和响应表示应用操作，持久连接允许复用已有传输连接。

**自测**　画出浏览器首次访问一个域名时的 DNS 查询、建立传输连接与 HTTP 请求，再标出哪些步骤可能因缓存省去。

## 来源

- [王道原视频及选集](https://www.bilibili.com/video/BV19E411D78Q)
- [Computer Networking: Principles, Protocols and Practice](https://www.computer-networking.info/)
