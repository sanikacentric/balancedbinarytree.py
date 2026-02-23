# Balanced Binary Tree - BFS Level Order Traversal

A Python implementation of BFS-based level order traversal and height-balance check on binary trees.

## Problem Statement

Given the root of a binary tree:
- Return the **level order traversal** of node values (left to right, level by level)
- Determine if the tree is **height-balanced** (height difference between left and right subtrees ≤ 1 for every node)

## Algorithm - BFS Level Order Traversal

Uses a `deque` (double-ended queue) for efficient O(n) breadth-first traversal:

1. Initialize queue with root node
2. For each level: process all nodes currently in queue, collect values
3. Push left and right children into queue for the next level
4. Return list of level arrays

```python
from collections import deque
from typing import Optional, List

class Solution:
    def levelorder(self, root: Optional[TreeNode]) -> List[List[int]]:
        res = []
        q = deque([root])
        while q:
            level = []
            for _ in range(len(q)):
                node = q.popleft()
                if node:
                    level.append(node.val)
                    q.append(node.left)
                    q.append(node.right)
            if level:
                res.append(level)
        return res
```

## Example

```
Input:      3
           / \
          9  20
            /  \
           15   7

Output: [[3], [9, 20], [15, 7]]
```

## Complexity

| Metric | Value |
|--------|-------|
| Time Complexity | O(n) — visit every node once |
| Space Complexity | O(n) — queue holds at most one level |

## Tech Stack

- **Language:** Python 3
- **Libraries:** collections (deque), typing

## Run Locally

```bash
git clone https://github.com/sanikacentric/balancedbinarytree.py.git
cd balancedbinarytree.py
python balanced_binary_tree_bfs.py
```

## Topics

Data Structures · Binary Trees · BFS · LeetCode · Python

## License

Open source — for educational purposes.
