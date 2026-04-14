# 1.7 数据结构

> 目标：理解每种数据结构的原理、时间复杂度、适用场景，并能手写实现。

---

## 一、复杂度速查

| 结构 | 查找 | 插入 | 删除 | 空间 |
|------|------|------|------|------|
| 数组（随机访问） | O(1) | O(n) | O(n) | O(n) |
| 动态数组（尾部） | O(1) | 摊还 O(1) | O(n) | O(n) |
| 链表 | O(n) | O(1)* | O(1)* | O(n) |
| 栈 / 队列 | O(n) | O(1) | O(1) | O(n) |
| 哈希表 | 平均 O(1)，最坏 O(n) | 平均 O(1) | 平均 O(1) | O(n) |
| 二叉搜索树（平衡） | O(log n) | O(log n) | O(log n) | O(n) |
| 堆 | O(n)（查找任意） / O(1)（顶） | O(log n) | O(log n) | O(n) |
| Trie | O(m) | O(m) | O(m) | O(字符总数) |

*链表已知位置

## 二、线性结构

### 数组 / 动态数组
- 连续内存 → 缓存友好
- 容量不足时扩容（通常 2 倍）
- 典型：JS Array、Go slice、Java ArrayList、Python list

### 链表
- 节点：`value + next`（双向还有 `prev`）
- 常见题：反转、环检测（快慢指针）、合并两个有序链表、LRU
- 手写：单链表、双向链表

### 栈（LIFO）
- 应用：函数调用栈、括号匹配、表达式求值、单调栈
- 实现：数组或链表

### 队列（FIFO）
- 应用：BFS、任务队列
- 变体：双端队列（Deque）、优先队列（堆）、循环队列

## 三、哈希表

### 原理
- 哈希函数：key → index
- 冲突解决：
  - **开放寻址**（线性探测 / 二次探测）
  - **链地址**（链表 / 红黑树，Java 8+ HashMap）

### 负载因子
- 达到阈值（通常 0.75）触发 rehash

### 应用
- 去重、计数、O(1) 查找
- 题型：两数之和、LRU 缓存、字母异位词分组

### 手写练习
实现一个简单哈希表：`put / get / delete / resize`。

## 四、树

### 二叉树
- 前序 / 中序 / 后序 / 层序遍历（递归 + 迭代）
- 完全二叉树、满二叉树、二叉搜索树（BST）

### 平衡树
- **AVL**：严格平衡，读多写少
- **红黑树**：近似平衡，Java TreeMap / Linux 调度
- **B 树 / B+ 树**：数据库索引、文件系统

### 堆
- 完全二叉树实现，父子关系用数组索引
- 最大堆 / 最小堆
- 应用：Top K、优先队列、堆排序、Dijkstra

### Trie（字典树）
- 每个节点存一个字符，前缀共享
- 应用：自动补全、敏感词过滤、IP 路由

## 五、图

### 表示
- 邻接矩阵：O(V²) 空间，稠密图适用
- 邻接表：O(V + E) 空间，稀疏图适用

### 遍历
- **BFS**：队列，最短路（无权）
- **DFS**：栈 / 递归，连通性 / 拓扑

### 经典算法（了解）
- 最短路：Dijkstra、Bellman-Ford、Floyd
- 最小生成树：Kruskal、Prim
- 拓扑排序（DAG）
- 并查集（Union-Find）：连通分量、Kruskal 子过程

## 六、高级结构（了解）

- 跳表（SkipList）：Redis ZSet 实现
- 布隆过滤器（Bloom Filter）：空间高效的存在性判断
- LSM Tree：LevelDB / RocksDB / HBase
- 一致性哈希：分布式缓存 / 分片
- 线段树 / 树状数组：区间查询

## 七、语言标准库速查

| 需求 | TS | Go | Python | Java |
|------|----|----|--------|------|
| 动态数组 | Array | slice | list | ArrayList |
| 哈希表 | Map / Object | map | dict | HashMap |
| 有序哈希 | Map（插入序）| — | OrderedDict | LinkedHashMap |
| 集合 | Set | — | set | HashSet |
| 有序 Map | — | — | — | TreeMap |
| 堆 | — | container/heap | heapq | PriorityQueue |
| 双端队列 | — | container/list | deque | ArrayDeque |

**建议**：先用语言内置，理解原理时手写。

## 八、必手写清单

- [ ] 单链表（反转、环检测）
- [ ] 双向链表
- [ ] 栈 + 队列（数组实现）
- [ ] 循环队列
- [ ] 哈希表（链地址）
- [ ] 二叉树遍历（递归 + 迭代）
- [ ] BST 插入 / 查找 / 删除
- [ ] 堆 + 堆排序
- [ ] Trie
- [ ] 并查集
- [ ] LRU Cache（链表 + 哈希）

## 九、推荐资源

- LeetCode 分类题单
- 《算法导论》参考
- [VisuAlgo](https://visualgo.net/zh)（可视化）
- 《算法（第 4 版）》

---

← 返回 [阶段 1 README](./README.md)
