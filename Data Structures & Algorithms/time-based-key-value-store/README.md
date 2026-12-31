# TimeMap (Time-Based Key-Value Store)

### Problem Goal
Store multiple values for the same key, each with a timestamp. When retrieving a value, return the value associated with the **largest timestamp that is less than or equal to the requested timestamp**.

### 1. `__init__()`
```python
self.store = {}
```
- Initializes an empty dictionary.
- Each key stores a list of `[value, timestamp]` pairs.

### 2. `set()`
```python
def set(self, key, value, timestamp):
    if key not in self.store:
        self.store[key] = []
    self.store[key].append([value, timestamp])
```
- Checks if the key exists.
- If not, creates an empty list for that key.
- Appends the value and timestamp as a pair.
- Timestamps are assumed to be added in non-decreasing order.

### 3. `get()` – Binary Search

**Goal:** Find the rightmost timestamp that is less than or equal to the target timestamp.

```python
res, value = '', self.store.get(key, [])
l, r = 0, len(value) - 1

while l <= r:
    m = (l + r) // 2

    if value[m][1] <= timestamp:
        res = value[m][0]
        l = m + 1
    else:
        r = m - 1

return res
```

**Line-by-line explanation:**

- `res = ''`: Stores our answer. Starts empty in case no valid timestamp exists.
- `value = self.store.get(key, [])`: Retrieves all entries for the key.
- `l, r`: Establishes the left and right boundaries.
- `while l <= r`: Continues searching while the range is valid.
- `m = (l + r) // 2`: Finds the middle index.
- `value[m][1] <= timestamp`: Checks whether the middle timestamp is valid.
- `res = value[m][0]`: Saves the associated value, not the timestamp.
- `l = m + 1`: If valid, search RIGHT for a potentially larger valid timestamp.
- `r = m - 1`: If invalid, search LEFT because the timestamp is too large.
- `return res`: Returns the last valid value found.

### 4. Why do we search RIGHT after finding a valid timestamp?

We aren't looking for an exact timestamp match.

We're looking for the **largest timestamp that doesn't exceed our target**.

Example:

| Value | Timestamp |
|---|---:|
| bar1 | 1 |
| bar2 | 4 |
| bar3 | 7 |
| bar4 | 10 |

If we call:

```python
get("foo", 8)
```

The answer is `"bar3"` because timestamp `7` is the largest timestamp that satisfies `timestamp <= 8`.

### 5. Important Binary Search Pattern

| Condition | Action | Reason |
|---|---|---|
| `value[m][1] <= timestamp` | Save answer, move right | Find a larger valid timestamp |
| `value[m][1] > timestamp` | Move left | Current timestamp is too large |

**Key takeaway:** This is a RIGHTMOST VALID ELEMENT binary search pattern.

### 6. Complexity Analysis

Let `n` represent the number of entries for a particular key.

- `set()`: O(1) per insertion (amortized).
- `get()`: O(log n) because binary search eliminates half the search space each iteration.
- Space: O(n) for storing the timestamp-value pairs.

### Final Takeaway

The binary search doesn't simply find a matching timestamp. It finds the **rightmost timestamp that is less than or equal to the target**, then returns its associated value.
