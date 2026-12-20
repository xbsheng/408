# 数据结构

本站中文导读按原有章节规划整理。配套视频为 [王道计算机教育公开旧版考点讲解](https://www.bilibili.com/video/BV1b7411N798)，首发于 2020-02-27，共 104 P、约 30 小时 39 分。本页分 P 与 2026-12-20 的公开目录对照。视频可能更新选集内容。

## 章节与分 P

| 章 | 导读 | 视频范围 |
| --- | --- | --- |
| 第 1 章 | [算法与复杂度](#chapter-1) | [P2](https://www.bilibili.com/video/BV1b7411N798?p=2) – [P7](https://www.bilibili.com/video/BV1b7411N798?p=7) |
| 第 2 章 | [线性表](#chapter-2) | [P8](https://www.bilibili.com/video/BV1b7411N798?p=8) – [P19](https://www.bilibili.com/video/BV1b7411N798?p=19) |
| 第 3 章 | [栈、队列与数组](#chapter-3) | [P20](https://www.bilibili.com/video/BV1b7411N798?p=20) – [P32](https://www.bilibili.com/video/BV1b7411N798?p=32) |
| 第 4 章 | [串与模式匹配](#chapter-4) | [P33](https://www.bilibili.com/video/BV1b7411N798?p=33) – [P40](https://www.bilibili.com/video/BV1b7411N798?p=40) |
| 第 5 章 | [树与二叉树](#chapter-5) | [P41](https://www.bilibili.com/video/BV1b7411N798?p=41) – [P57](https://www.bilibili.com/video/BV1b7411N798?p=57) |
| 第 6 章 | [图](#chapter-6) | [P58](https://www.bilibili.com/video/BV1b7411N798?p=58) – [P71](https://www.bilibili.com/video/BV1b7411N798?p=71) |
| 第 7 章 | [查找](#chapter-7) | [P72](https://www.bilibili.com/video/BV1b7411N798?p=72) – [P89](https://www.bilibili.com/video/BV1b7411N798?p=89) |
| 第 8 章 | [排序](#chapter-8) | [P90](https://www.bilibili.com/video/BV1b7411N798?p=90) – [P104](https://www.bilibili.com/video/BV1b7411N798?p=104) |

[P1](https://www.bilibili.com/video/BV1b7411N798?p=1) 是课程说明。

## 第 1 章 · 算法与复杂度 {#chapter-1}

先定义输入规模与基本操作，再区分最坏、平均和摊还。嵌套循环要看实际迭代次数，有些内层循环的边界随外层变量变化。

**自测**　对逐次翻倍的外层循环和固定长度内层循环分别计数，再乘起来检验。

## 第 2 章 · 线性表 {#chapter-2}

顺序表可以通过下标随机访问，插入删除需要处理移动成本。链表先找要修改的位置，再改变链接。已持有前驱节点的修改代价和先查找位置的总代价应分别写清。

**自测**　分别在顺序表和有头结点的单链表中删除唯一元素，检查空表状态。

## 第 3 章 · 栈、队列与数组 {#chapter-3}

用栈表示最近一次等待处理的状态，用队列表示到达顺序。循环队列的空满判定应与所选表示一致。算数组下标时明确元素大小、起始下标与存储顺序。

**自测**　画出容量为 4 的循环队列进行入队、出队及下标回绕的全过程。

## 第 4 章 · 串与模式匹配 {#chapter-4}

朴素匹配在失配后重新选主串起点。KMP 保留模式串的可用前后缀，避免重复检查主串的已匹配片段。手推时应先统一下标起点和失配表定义。

**自测**　用模式串 ababaca 手算前缀长度表，再找出一次连续回退的位置。

## 第 5 章 · 树与二叉树 {#chapter-5}

不同遍历顺序可用同一棵树检查。二叉搜索树用顺序约束缩小查找范围，堆只维护父子间的局部顺序，哈夫曼树则按节点权重构建。并查集用于维护连通分量的合并与查询。

**自测**　给同一组键构造搜索树和小根堆，分别指出最大元素可能在哪里。

## 第 6 章 · 图 {#chapter-6}

决定存边的方式后再分析遍历复杂度。BFS 在无权图上给出按边数计算的距离；Dijkstra 需要非负边权。最小生成树优化总边权，拓扑排序则从有向无环图提取依赖顺序。

**自测**　在同一张带权无向连通图上分别求最小生成树和一个起点的最短路径树。

## 第 7 章 · 查找 {#chapter-7}

折半查找依赖有序结构。B 树等多路树通过一个节点存多条键减少外存访问。哈希表的性能与负载因子和冲突策略有关。

**自测**　用同一组相撞的键分别模拟拉链与线性探测，记录删除后后续键仍能否被找到。

## 第 8 章 · 排序 {#chapter-8}

同时检查比较次数、额外空间、稳定性和最坏输入。快速排序看划分质量，归并排序用额外缓冲换顺序读写，外部排序还要计算数据往返外存的趟数。

**自测**　给相同关键字的元素加标签，用直接插入、选择和归并排序比较其相对顺序。

## 来源

- [王道原视频及选集](https://www.bilibili.com/video/BV1b7411N798)
- [Open Data Structures](https://opendatastructures.org/ods-python/)
