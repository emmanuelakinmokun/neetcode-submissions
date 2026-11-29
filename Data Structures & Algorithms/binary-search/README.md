# Binary Search

Binary Search finds a target in a sorted array by repeatedly dividing the search range in half.

### Steps
- Calculate the middle index.
- If the middle element equals the target, return its index.
- If the middle element is smaller, search the right half.
- If the middle element is larger, search the left half.
- Return `-1` if the target is not found.

### Complexity
- Time: `O(log n)`
- Space: `O(1)`

**Note:** The array must be sorted.
