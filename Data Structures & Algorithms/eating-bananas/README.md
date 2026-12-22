# Koko Eating Bananas 

A Python implementation of the **Koko Eating Bananas** problem using binary search over the candidate eating speed `k`.

## Problem Summary

Given an array `piles` where `piles[i]` is the number of bananas in the `i`-th pile, and an integer `h` representing the number of hours available, find the **minimum integer eating speed `k`** (bananas per hour) such that all piles can be finished within `h` hours.

For each pile `p`, the time required at speed `k` is:

$$\lceil p / k \rceil$$

## Solution

```python
import math
from typing import List


class Solution:
    def minEatingSpeed(self, piles: List[int], h: int) -> int:
        l, r = 1, max(piles)
        res = r

        while l <= r:
            k = (l + r) // 2

            total_time = 0
            for p in piles:
                total_time += math.ceil(float(p) / k)

            if total_time <= h:
                res = k
                r = k - 1
            else:
                l = k + 1

        return res
```

## How It Works

1. **Search space:** The minimum possible speed is `1`, and the maximum needed speed is `max(piles)` (eating faster than the largest pile still only finishes one pile per hour).
2. **Binary search midpoint:** At each iteration, test candidate speed `k = (l + r) // 2`.
3. **Feasibility check:** Sum `ceil(p / k)` across all piles to get `total_time`.
4. **Boundary updates:**
   - If `total_time <= h`, `k` is valid. Record `res = k` and search lower speeds (`r = k - 1`) to minimize `k`.
   - Otherwise, search higher speeds (`l = k + 1`).


- Include `import math` and `from typing import List` at the top of the file when running standalone.
- Assumes `h >= len(piles)` (standard problem constraint so a valid speed exists).
- Optional micro-optimization: replace `math.ceil(float(p) / k)` with integer ceiling division `(p + k - 1) // k` to avoid floating-point conversion.
