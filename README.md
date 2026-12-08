# leetcode_notes

Python LeetCode 刷题笔记（Hot 100 + 20 补充题）：一题一个 `.py` 文件，题目描述、思路复盘和可运行代码放在一起。

## 刷题总进度

- 总进度：`[░░░░░░░░░░░░░░░░░░░░]` **0 / 120**（0.0%）
- 状态分布：🟢 已AC **0** ｜ 🔴 一刷卡壳 **39** ｜ 🟡 待写代码 **59** ｜ ⚪ 未刷 **22**

### 专题进度

| 专题 | 已AC / 总数 | 🔴 一刷卡壳 | 🟡 待写代码 | ⚪ 未刷 |
| --- | :---: | :---: | :---: | :---: |
| 01 · 哈希 | 0 / 3 | 1 | 2 | 0 |
| 02 · 双指针 | 0 / 4 | 3 | 1 | 0 |
| 03 · 滑动窗口 | 0 / 2 | 0 | 2 | 0 |
| 04 · 子串 | 0 / 3 | 1 | 2 | 0 |
| 05 · 普通数组 | 0 / 5 | 2 | 3 | 0 |
| 06 · 矩阵 | 0 / 4 | 2 | 2 | 0 |
| 07 · 链表 | 0 / 14 | 3 | 11 | 0 |
| 08 · 二叉树 | 0 / 15 | 5 | 10 | 0 |
| 09 · 图论 | 0 / 4 | 4 | 0 | 0 |
| 10 · 回溯 | 0 / 8 | 2 | 6 | 0 |
| 11 · 二分查找 | 0 / 6 | 3 | 3 | 0 |
| 12 · 栈 | 0 / 5 | 3 | 2 | 0 |
| 13 · 堆 | 0 / 3 | 3 | 0 | 0 |
| 14 · 贪心算法 | 0 / 4 | 4 | 0 | 0 |
| 15 · 动态规划 | 0 / 10 | 2 | 8 | 0 |
| 16 · 多维动态规划 | 0 / 5 | 1 | 4 | 0 |
| 17 · 技巧 | 0 / 5 | 0 | 3 | 2 |
| 18 · 补充练习 | 0 / 20 | 0 | 0 | 20 |

## 目录与提交规范

- `problems/`：只放已开刷/已 AC 的单 `.py` 文件，命名 `4位补零题号-中文题名.py`（模板见 `problems/_template.py`）
- `templates/`：高频算法模板（二分、滑窗、回溯、背包、单调栈、并查集等）
- `python_cheatsheet.md`：Python 常用数据结构、标准库写法与常见踩坑
- Commit：`feat(0072): 编辑距离`（新题）、`docs(0072): 补充边界分析`（复盘）、`docs: 更新 python_cheatsheet`（速查/模板）

## 题目清单（120 题）

状态说明：`🟢 已AC`（已写进仓库并跑通）｜ `🔴 一刷卡壳`（优先重做）｜ `🟡 待写代码`（之前看过思路，待手写）｜ `⚪ 未刷`

### 01 · 哈希

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0001 | [两数之和](https://leetcode.cn/problems/two-sum/) | 简单 | 🟡 待写代码 | - |
| 0049 | [字母异位词分组](https://leetcode.cn/problems/group-anagrams/) | 中等 | 🟡 待写代码 | - |
| 0128 | [最长连续序列](https://leetcode.cn/problems/longest-consecutive-sequence/) | 中等 | 🔴 一刷卡壳 | - |

### 02 · 双指针

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0283 | [移动零](https://leetcode.cn/problems/move-zeroes/) | 简单 | 🟡 待写代码 | - |
| 0011 | [盛最多水的容器](https://leetcode.cn/problems/container-with-most-water/) | 中等 | 🔴 一刷卡壳 | - |
| 0015 | [三数之和](https://leetcode.cn/problems/3sum/) | 中等 | 🔴 一刷卡壳 | - |
| 0042 | [接雨水](https://leetcode.cn/problems/trapping-rain-water/) | 困难 | 🔴 一刷卡壳 | - |

### 03 · 滑动窗口

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0003 | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | 中等 | 🟡 待写代码 | - |
| 0438 | [找到字符串中所有字母异位词](https://leetcode.cn/problems/find-all-anagrams-in-a-string/) | 中等 | 🟡 待写代码 | - |

### 04 · 子串

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0560 | [和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/) | 中等 | 🟡 待写代码 | - |
| 0239 | [滑动窗口最大值](https://leetcode.cn/problems/sliding-window-maximum/) | 困难 | 🔴 一刷卡壳 | - |
| 0076 | [最小覆盖子串](https://leetcode.cn/problems/minimum-window-substring/) | 困难 | 🟡 待写代码 | - |

### 05 · 普通数组

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0053 | [最大子数组和](https://leetcode.cn/problems/maximum-subarray/) | 中等 | 🟡 待写代码 | - |
| 0056 | [合并区间](https://leetcode.cn/problems/merge-intervals/) | 中等 | 🟡 待写代码 | - |
| 0189 | [轮转数组](https://leetcode.cn/problems/rotate-array/) | 中等 | 🟡 待写代码 | - |
| 0238 | [除了自身以外数组的乘积](https://leetcode.cn/problems/product-of-array-except-self/) | 中等 | 🔴 一刷卡壳 | - |
| 0041 | [缺失的第一个正数](https://leetcode.cn/problems/first-missing-positive/) | 困难 | 🔴 一刷卡壳 | - |

### 06 · 矩阵

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0073 | [矩阵置零](https://leetcode.cn/problems/set-matrix-zeroes/) | 中等 | 🔴 一刷卡壳 | - |
| 0054 | [螺旋矩阵](https://leetcode.cn/problems/spiral-matrix/) | 中等 | 🟡 待写代码 | - |
| 0048 | [旋转图像](https://leetcode.cn/problems/rotate-image/) | 中等 | 🟡 待写代码 | - |
| 0240 | [搜索二维矩阵 II](https://leetcode.cn/problems/search-a-2d-matrix-ii/) | 中等 | 🔴 一刷卡壳 | - |

### 07 · 链表

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0160 | [相交链表](https://leetcode.cn/problems/intersection-of-two-linked-lists/) | 简单 | 🟡 待写代码 | - |
| 0206 | [反转链表](https://leetcode.cn/problems/reverse-linked-list/) | 简单 | 🟡 待写代码 | - |
| 0234 | [回文链表](https://leetcode.cn/problems/palindrome-linked-list/) | 简单 | 🔴 一刷卡壳 | - |
| 0141 | [环形链表](https://leetcode.cn/problems/linked-list-cycle/) | 简单 | 🟡 待写代码 | - |
| 0142 | [环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/) | 中等 | 🟡 待写代码 | - |
| 0021 | [合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/) | 简单 | 🟡 待写代码 | - |
| 0002 | [两数相加](https://leetcode.cn/problems/add-two-numbers/) | 中等 | 🟡 待写代码 | - |
| 0019 | [删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/) | 中等 | 🟡 待写代码 | - |
| 0024 | [两两交换链表中的节点](https://leetcode.cn/problems/swap-nodes-in-pairs/) | 中等 | 🟡 待写代码 | - |
| 0025 | [K 个一组翻转链表](https://leetcode.cn/problems/reverse-nodes-in-k-group/) | 困难 | 🟡 待写代码 | - |
| 0138 | [随机链表的复制](https://leetcode.cn/problems/copy-list-with-random-pointer/) | 中等 | 🟡 待写代码 | - |
| 0148 | [排序链表](https://leetcode.cn/problems/sort-list/) | 中等 | 🔴 一刷卡壳 | - |
| 0023 | [合并 K 个升序链表](https://leetcode.cn/problems/merge-k-sorted-lists/) | 困难 | 🟡 待写代码 | - |
| 0146 | [LRU 缓存](https://leetcode.cn/problems/lru-cache/) | 中等 | 🔴 一刷卡壳 | - |

### 08 · 二叉树

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0094 | [二叉树的中序遍历](https://leetcode.cn/problems/binary-tree-inorder-traversal/) | 简单 | 🟡 待写代码 | - |
| 0104 | [二叉树的最大深度](https://leetcode.cn/problems/maximum-depth-of-binary-tree/) | 简单 | 🟡 待写代码 | - |
| 0226 | [翻转二叉树](https://leetcode.cn/problems/invert-binary-tree/) | 简单 | 🟡 待写代码 | - |
| 0101 | [对称二叉树](https://leetcode.cn/problems/symmetric-tree/) | 简单 | 🔴 一刷卡壳 | - |
| 0543 | [二叉树的直径](https://leetcode.cn/problems/diameter-of-binary-tree/) | 简单 | 🔴 一刷卡壳 | - |
| 0102 | [二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/) | 中等 | 🔴 一刷卡壳 | - |
| 0108 | [将有序数组转换为二叉搜索树](https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/) | 简单 | 🟡 待写代码 | - |
| 0098 | [验证二叉搜索树](https://leetcode.cn/problems/validate-binary-search-tree/) | 中等 | 🟡 待写代码 | - |
| 0230 | [二叉搜索树中第 K 小的元素](https://leetcode.cn/problems/kth-smallest-element-in-a-bst/) | 中等 | 🟡 待写代码 | - |
| 0199 | [二叉树的右视图](https://leetcode.cn/problems/binary-tree-right-side-view/) | 中等 | 🟡 待写代码 | - |
| 0114 | [二叉树展开为链表](https://leetcode.cn/problems/flatten-binary-tree-to-linked-list/) | 中等 | 🟡 待写代码 | - |
| 0105 | [从前序与中序遍历序列构造二叉树](https://leetcode.cn/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | 中等 | 🟡 待写代码 | - |
| 0437 | [路径总和 III](https://leetcode.cn/problems/path-sum-iii/) | 中等 | 🔴 一刷卡壳 | - |
| 0236 | [二叉树的最近公共祖先](https://leetcode.cn/problems/lowest-common-ancestor-of-a-binary-tree/) | 中等 | 🟡 待写代码 | - |
| 0124 | [二叉树中的最大路径和](https://leetcode.cn/problems/binary-tree-maximum-path-sum/) | 困难 | 🔴 一刷卡壳 | - |

### 09 · 图论

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0200 | [岛屿数量](https://leetcode.cn/problems/number-of-islands/) | 中等 | 🔴 一刷卡壳 | - |
| 0994 | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/) | 中等 | 🔴 一刷卡壳 | - |
| 0207 | [课程表](https://leetcode.cn/problems/course-schedule/) | 中等 | 🔴 一刷卡壳 | - |
| 0208 | [实现 Trie (前缀树)](https://leetcode.cn/problems/implement-trie-prefix-tree/) | 中等 | 🔴 一刷卡壳 | - |

### 10 · 回溯

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0046 | [全排列](https://leetcode.cn/problems/permutations/) | 中等 | 🟡 待写代码 | - |
| 0078 | [子集](https://leetcode.cn/problems/subsets/) | 中等 | 🟡 待写代码 | - |
| 0017 | [电话号码的字母组合](https://leetcode.cn/problems/letter-combinations-of-a-phone-number/) | 中等 | 🟡 待写代码 | - |
| 0039 | [组合总和](https://leetcode.cn/problems/combination-sum/) | 中等 | 🟡 待写代码 | - |
| 0022 | [括号生成](https://leetcode.cn/problems/generate-parentheses/) | 中等 | 🟡 待写代码 | - |
| 0079 | [单词搜索](https://leetcode.cn/problems/word-search/) | 中等 | 🔴 一刷卡壳 | - |
| 0131 | [分割回文串](https://leetcode.cn/problems/palindrome-partitioning/) | 中等 | 🟡 待写代码 | - |
| 0051 | [N 皇后](https://leetcode.cn/problems/n-queens/) | 困难 | 🔴 一刷卡壳 | - |

### 11 · 二分查找

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0035 | [搜索插入位置](https://leetcode.cn/problems/search-insert-position/) | 简单 | 🟡 待写代码 | - |
| 0074 | [搜索二维矩阵](https://leetcode.cn/problems/search-a-2d-matrix/) | 中等 | 🟡 待写代码 | - |
| 0034 | [在排序数组中查找元素的第一个和最后一个位置](https://leetcode.cn/problems/find-first-and-last-position-of-element-in-sorted-array/) | 中等 | 🟡 待写代码 | - |
| 0033 | [搜索旋转排序数组](https://leetcode.cn/problems/search-in-rotated-sorted-array/) | 中等 | 🔴 一刷卡壳 | - |
| 0153 | [寻找旋转排序数组中的最小值](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/) | 中等 | 🔴 一刷卡壳 | - |
| 0004 | [寻找两个正序数组的中位数](https://leetcode.cn/problems/median-of-two-sorted-arrays/) | 困难 | 🔴 一刷卡壳 | - |

### 12 · 栈

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0020 | [有效的括号](https://leetcode.cn/problems/valid-parentheses/) | 简单 | 🟡 待写代码 | - |
| 0155 | [最小栈](https://leetcode.cn/problems/min-stack/) | 中等 | 🔴 一刷卡壳 | - |
| 0394 | [字符串解码](https://leetcode.cn/problems/decode-string/) | 中等 | 🔴 一刷卡壳 | - |
| 0739 | [每日温度](https://leetcode.cn/problems/daily-temperatures/) | 中等 | 🟡 待写代码 | - |
| 0084 | [柱状图中最大的矩形](https://leetcode.cn/problems/largest-rectangle-in-histogram/) | 困难 | 🔴 一刷卡壳 | - |

### 13 · 堆

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0215 | [数组中的第K个最大元素](https://leetcode.cn/problems/kth-largest-element-in-an-array/) | 中等 | 🔴 一刷卡壳 | - |
| 0347 | [前 K 个高频元素](https://leetcode.cn/problems/top-k-frequent-elements/) | 中等 | 🔴 一刷卡壳 | - |
| 0295 | [数据流的中位数](https://leetcode.cn/problems/find-median-from-data-stream/) | 困难 | 🔴 一刷卡壳 | - |

### 14 · 贪心算法

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0121 | [买卖股票的最佳时机](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock/) | 简单 | 🔴 一刷卡壳 | - |
| 0055 | [跳跃游戏](https://leetcode.cn/problems/jump-game/) | 中等 | 🔴 一刷卡壳 | - |
| 0045 | [跳跃游戏 II](https://leetcode.cn/problems/jump-game-ii/) | 中等 | 🔴 一刷卡壳 | - |
| 0763 | [划分字母区间](https://leetcode.cn/problems/partition-labels/) | 中等 | 🔴 一刷卡壳 | - |

### 15 · 动态规划

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0070 | [爬楼梯](https://leetcode.cn/problems/climbing-stairs/) | 简单 | 🟡 待写代码 | - |
| 0118 | [杨辉三角](https://leetcode.cn/problems/pascals-triangle/) | 简单 | 🟡 待写代码 | - |
| 0198 | [打家劫舍](https://leetcode.cn/problems/house-robber/) | 中等 | 🟡 待写代码 | - |
| 0279 | [完全平方数](https://leetcode.cn/problems/perfect-squares/) | 中等 | 🟡 待写代码 | - |
| 0322 | [零钱兑换](https://leetcode.cn/problems/coin-change/) | 中等 | 🟡 待写代码 | - |
| 0139 | [单词拆分](https://leetcode.cn/problems/word-break/) | 中等 | 🔴 一刷卡壳 | - |
| 0300 | [最长递增子序列](https://leetcode.cn/problems/longest-increasing-subsequence/) | 中等 | 🟡 待写代码 | - |
| 0152 | [乘积最大子数组](https://leetcode.cn/problems/maximum-product-subarray/) | 中等 | 🟡 待写代码 | - |
| 0416 | [分割等和子集](https://leetcode.cn/problems/partition-equal-subset-sum/) | 中等 | 🔴 一刷卡壳 | - |
| 0032 | [最长有效括号](https://leetcode.cn/problems/longest-valid-parentheses/) | 困难 | 🟡 待写代码 | - |

### 16 · 多维动态规划

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0062 | [不同路径](https://leetcode.cn/problems/unique-paths/) | 中等 | 🟡 待写代码 | - |
| 0064 | [最小路径和](https://leetcode.cn/problems/minimum-path-sum/) | 中等 | 🟡 待写代码 | - |
| 0005 | [最长回文子串](https://leetcode.cn/problems/longest-palindromic-substring/) | 中等 | 🟡 待写代码 | - |
| 1143 | [最长公共子序列](https://leetcode.cn/problems/longest-common-subsequence/) | 中等 | 🟡 待写代码 | - |
| 0072 | [编辑距离](https://leetcode.cn/problems/edit-distance/) | 中等 | 🔴 一刷卡壳 | - |

### 17 · 技巧

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0136 | [只出现一次的数字](https://leetcode.cn/problems/single-number/) | 简单 | 🟡 待写代码 | - |
| 0169 | [多数元素](https://leetcode.cn/problems/majority-element/) | 简单 | 🟡 待写代码 | - |
| 0075 | [颜色分类](https://leetcode.cn/problems/sort-colors/) | 中等 | 🟡 待写代码 | - |
| 0031 | [下一个排列](https://leetcode.cn/problems/next-permutation/) | 中等 | ⚪ 未刷 | - |
| 0287 | [寻找重复数](https://leetcode.cn/problems/find-the-duplicate-number/) | 中等 | ⚪ 未刷 | - |

### 18 · 补充练习

| 题号 | 题目 | 难度 | 状态 | 笔记文件 |
| :---: | --- | :---: | :---: | --- |
| 0704 | [二分查找](https://leetcode.cn/problems/binary-search/) | 简单 | ⚪ 未刷 | - |
| 0026 | [删除有序数组中的重复项](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/) | 简单 | ⚪ 未刷 | - |
| 0088 | [合并两个有序数组](https://leetcode.cn/problems/merge-sorted-array/) | 简单 | ⚪ 未刷 | - |
| 0209 | [长度最小的子数组](https://leetcode.cn/problems/minimum-size-subarray-sum/) | 中等 | ⚪ 未刷 | - |
| 0125 | [验证回文串](https://leetcode.cn/problems/valid-palindrome/) | 简单 | ⚪ 未刷 | - |
| 0680 | [验证回文串 II](https://leetcode.cn/problems/valid-palindrome-ii/) | 简单 | ⚪ 未刷 | - |
| 0151 | [反转字符串中的单词](https://leetcode.cn/problems/reverse-words-in-a-string/) | 中等 | ⚪ 未刷 | - |
| 0092 | [反转链表 II](https://leetcode.cn/problems/reverse-linked-list-ii/) | 中等 | ⚪ 未刷 | - |
| 0143 | [重排链表](https://leetcode.cn/problems/reorder-list/) | 中等 | ⚪ 未刷 | - |
| 0061 | [旋转链表](https://leetcode.cn/problems/rotate-list/) | 中等 | ⚪ 未刷 | - |
| 0112 | [路径总和](https://leetcode.cn/problems/path-sum/) | 简单 | ⚪ 未刷 | - |
| 0113 | [路径总和 II](https://leetcode.cn/problems/path-sum-ii/) | 中等 | ⚪ 未刷 | - |
| 0129 | [求根节点到叶节点数字之和](https://leetcode.cn/problems/sum-root-to-leaf-numbers/) | 中等 | ⚪ 未刷 | - |
| 0210 | [课程表 II](https://leetcode.cn/problems/course-schedule-ii/) | 中等 | ⚪ 未刷 | - |
| 0213 | [打家劫舍 II](https://leetcode.cn/problems/house-robber-ii/) | 中等 | ⚪ 未刷 | - |
| 0518 | [零钱兑换 II](https://leetcode.cn/problems/coin-change-ii/) | 中等 | ⚪ 未刷 | - |
| 0040 | [组合总和 II](https://leetcode.cn/problems/combination-sum-ii/) | 中等 | ⚪ 未刷 | - |
| 0047 | [全排列 II](https://leetcode.cn/problems/permutations-ii/) | 中等 | ⚪ 未刷 | - |
| 0090 | [子集 II](https://leetcode.cn/problems/subsets-ii/) | 中等 | ⚪ 未刷 | - |
| 0424 | [替换后的最长重复字符](https://leetcode.cn/problems/longest-repeating-character-replacement/) | 中等 | ⚪ 未刷 | - |
