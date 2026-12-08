# Search a 2D Matrix – 3 Solutions

## 1. Brute Force – Nested Loops

**Idea:** Check every element in the matrix until we find the target.

```python
for r in range(len(matrix)):
    for c in range(len(matrix[0])):
        if matrix[r][c] == target:
            return True
return False
```

- Check every row and every column.
- Return `True` if the target is found.
- Otherwise, return `False`.

**Time Complexity:** O(m × n)  
**Space Complexity:** O(1)

**When to use:** Simple approach when the matrix is small or you don't need an optimized solution.

---

## 2. Staircase Search – Start at Top-Right

**Idea:** Start at the top-right corner and eliminate one row or column at each step.

```python
m, n = len(matrix), len(matrix[0])
r, c = 0, n - 1

while r < m and c >= 0:
    if matrix[r][c] > target:
        c -= 1
    elif matrix[r][c] < target:
        r += 1
    else:
        return True

return False
```

**Rules:**
- Current value > target → Move LEFT.
- Current value < target → Move DOWN.
- Current value = target → Found!

**Time Complexity:** O(m + n)  
**Space Complexity:** O(1)

**When to use:** When rows and columns are individually sorted, but the entire matrix isn't necessarily sorted row by row.

---

## 3. Binary Search – Treat Matrix as 1D Array

**Idea:** Treat the entire 2D matrix as one sorted 1D array and apply binary search.

```python
ROWS, COLS = len(matrix), len(matrix[0])

l, r = 0, ROWS * COLS - 1

while l <= r:
    mid = l + (r - l) // 2

    row, col = mid // COLS, mid % COLS

    if target > matrix[row][col]:
        l = mid + 1
    elif target < matrix[row][col]:
        r = mid - 1
    else:
        return True

return False
```

**Important concept:**

- `mid // COLS` → Finds the row.
- `mid % COLS` → Finds the column.
- `//` gives the quotient.
- `%` gives the remainder.

**Rules:**
- Target > middle value → Search RIGHT.
- Target < middle value → Search LEFT.
- Target = middle value → Found!

**Time Complexity:** O(log(m × n))  
**Space Complexity:** O(1)

**When to use:** When rows are sorted AND the first element of each row is greater than the last element of the previous row.

---

## Quick Comparison

| Approach | Time Complexity | Space Complexity | Requirement |
|---|---|---|---|
| Brute Force | O(m × n) | O(1) | No sorting required |
| Staircase Search | O(m + n) | O(1) | Rows and columns individually sorted |
| Binary Search | O(log(m × n)) | O(1) | Entire matrix sorted row by row |

## Key Takeaways

1. **Brute Force:** Check everything.
2. **Staircase Search:** Start top-right; move left or down.
3. **Binary Search:** Flatten the conceptually 2D matrix into a 1D search space using `//` and `%`.

**Remember:** Always check the matrix's sorting condition before choosing your algorithm. Not every sorted 2D matrix qualifies for binary search.
