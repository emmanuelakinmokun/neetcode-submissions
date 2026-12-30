# Search in Rotated Sorted Array (Binary Search)

Finds `target` in a rotated sorted array in `O(log n)` time and `O(1)` space.

## Core Idea
At every `mid`, at least one half (`[l..mid]` or `[mid..r]`) is sorted.
1. If `nums[mid] == target`, return `mid`.
2. If `nums[l] <= nums[mid]`, the left half is sorted:
   - Search left (`r = mid - 1`) if `nums[l] <= target < nums[mid]`.
   - Otherwise search right (`l = mid + 1`).
3. Else the right half is sorted:
   - Search right (`l = mid + 1`) if `nums[mid] < target <= nums[r]`.
   - Otherwise search left (`r = mid - 1`).
