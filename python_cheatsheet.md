# Python 刷题速查表

只放 Python 语言层的数据结构、标准库写法和常见坑；算法套路放 `templates/`。

## 1. 常用数据结构与标准库

### `collections.deque`（队列 / BFS / 单调队列）
```python
from collections import deque

q = deque([1, 2, 3])
q.append(4)      # 右入队 O(1)
q.appendleft(0)  # 左入队 O(1)
q.pop()          # 右出队 O(1)
q.popleft()      # 左出队 O(1)
```

### `collections.defaultdict` / `Counter`（哈希计数与邻接表）
```python
from collections import defaultdict, Counter

graph = defaultdict(list)
cnt = Counter("abac")          # Counter({'a': 2, 'b': 1, 'c': 1})
cnt.most_common(2)             # 频次前 2
```

### `heapq`（优先队列，默认小根堆）
```python
import heapq

h = [3, 1, 2]
heapq.heapify(h)               # 原地建堆 O(n)
heapq.heappush(h, 0)           # 入堆 O(log n)
x = heapq.heappop(h)           # 弹最小 O(log n)
# 大根堆：入堆存 -val，出堆取 -heappop(h)
```

### `bisect`（有序数组二分）
```python
import bisect

arr = [1, 2, 2, 4]
bisect.bisect_left(arr, 2)     # 第一个 >= 2 的下标 -> 1
bisect.bisect_right(arr, 2)    # 第一个 >  2 的下标 -> 3
```

### `functools.cache`（记忆化搜索）
```python
from functools import cache

@cache
def dfs(i: int, j: int) -> int:
    ...
```

## 2. 高频写法

```python
# 多条件排序（先按 x 升序，再按 y 降序）
pairs.sort(key=lambda p: (p[0], -p[1]))

# 自定义比较器
from functools import cmp_to_key
nums.sort(key=cmp_to_key(lambda a, b: -1 if a < b else (1 if a > b else 0)))

# 无穷大
inf = float("inf")

# 字符串拼接（避免循环里 +=）
s = "".join(chars)
```

## 3. 常见坑

- **二维数组初始化**：写 `[[0] * n for _ in range(m)]`，不要写 `[[0] * n] * m`（后者每一行指向同一个列表引用）。
- **递归深度**：Python 默认递归上限 1000，深 DFS/记忆化加 `import sys; sys.setrecursionlimit(10**6)`。
- **负数取模与整除**：Python `-3 // 2 == -2`（向下取整），向零取整用 `int(-3 / 2)`。
- **修改遍历中的列表 / 字典**：需要删除元素时先收集再删，或遍历副本 `list(d.keys())`。
