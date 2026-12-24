# Find Minimum in Rotated Sorted Array

> LeetCode **153. Find Minimum in Rotated Sorted Array** — Binary Search solution in Python.

## Problem Statement

Given a sorted rotated array `nums` of length `n` containing **unique** elements, return the minimum element of this array.

You must write an algorithm that runs in **`O(log n)` time**.

### Examples

| Input (`nums`) | Output | Rotations |
| :--- | :--- | :--- |
| `[3, 4, 5, 1, 2]` | `1` | 3 (from `[1, 2, 3, 4, 5]`) |
| `[4, 5, 6, 7, 0, 1, 2]` | `0` | 4 (from `[0, 1, 2, 4, 5, 6, 7]`) |
| `[11, 13, 15, 17]` | `11` | 0 (already sorted) |

## Intuition

A rotated sorted array consists of **two sorted subarrays** (or one sorted subarray if unrotated). At any binary search window `[l, r]`:

1. **Already-sorted fast path:** If `nums[l] < nums[r]`, the subarray is strictly increasing from `l` to `r`, so `nums[l]` is guaranteed to be the smallest element in this window. Update `res` and `break`.
2. **Pivot / inflection check:** Otherwise, compute `m = (l + r) // 2` and record `min(res, nums[m])`.
   - If `nums[m] >= nums[l]`, the left half `[l, m]` is sorted (or `l == m`), so the minimum—if not already captured by `res`—lies in the right half (`l = m + 1`).
   - Otherwise, the rotation point / smaller values lie in the left half (`r = m - 1`).

## Solution (Python)

```python
from typing import List


class Solution:
    def findMin(self, nums: List[int]) -> int:
        res = nums[0]
        l, r = 0, len(nums) - 1

        while l <= r:
            if nums[l] < nums[r]:
                res = min(res, nums[l])
                break

            m = (l + r) // 2
            res = min(res, nums[m])
            if nums[m] >= nums[l]:
                l = m + 1
            else:
                r = m - 1
        return res
