## Valid Parentheses

**Problem:** Given a string `s` containing only the characters `'('`, `')'`, `'{'`, `'}'`, `'['`, and `']'`, determine whether the string is valid.

A string is valid if:
- Every opening bracket has a corresponding closing bracket of the same type.
- Brackets are closed in the correct order.
- Every closing bracket matches the most recent unmatched opening bracket.

---

## Submission 1: Stack-Based Approach

### Approach

This solution uses a **stack** to keep track of opening brackets.

A dictionary called `pairings` maps each closing bracket to its corresponding opening bracket.

The algorithm iterates through the string character by character:

1. If the current character is an opening bracket, it is pushed onto the stack.
2. If the current character is a closing bracket:
   - Check whether the stack is non-empty.
   - Check whether the top of the stack matches the corresponding opening bracket.
   - If both conditions are satisfied, pop the opening bracket from the stack.
   - Otherwise, return `False` because the string is invalid.
3. After processing the entire string, return `True` only if the stack is empty.

### Python Implementation

```python
class Solution:
    def isValid(self, s: str) -> bool:
        stack = []
        pairings = {'}': '{', ')': '(', ']': '['}

        for c in s:
            if c in pairings:
                if stack and stack[-1] == pairings[c]:
                    stack.pop()
                else:
                    return False
            else:
                stack.append(c)

        return not stack
```

### Example

Input:

```text
s = "{[()]}"
```

Stack operations:

| Character | Operation | Stack |
|---|---|---|
| `{` | Push | `{` |
| `[` | Push | `{ [` |
| `(` | Push | `{ [ (` |
| `)` | Pop | `{ [` |
| `]` | Pop | `{` |
| `}` | Pop | Empty |

Since the stack is empty at the end, the string is valid.

### Complexity Analysis

- **Time Complexity:** `O(n)`  
  Each character is processed once, and stack operations take constant time.

- **Space Complexity:** `O(n)`  
  In the worst case, the stack stores all opening brackets, such as when the input contains only opening brackets.

---

## Submission 2: Repeated String Replacement

### Approach

This solution repeatedly removes adjacent pairs of matching brackets.

The algorithm checks whether the string contains any of the following pairs:

- `()`
- `{}`
- `[]`

Whenever a matching pair is found, it is removed using Python's `replace()` method.

The process continues until no matching pairs remain.

If the string becomes empty, all brackets were successfully matched, and the string is valid. Otherwise, unmatched or incorrectly ordered brackets remain, and the string is invalid.

### Python Implementation

```python
class Solution:
    def isValid(self, s: str) -> bool:
        while '()' in s or '{}' in s or '[]' in s:
            s = s.replace('()', '')
            s = s.replace('{}', '')
            s = s.replace('[]', '')

        return s == ''
```

### Example

Input:

```text
s = "{[()]}"
```

The string is reduced through successive replacements:

```text
{[()]}
{[]}
{}
""
```

Since the string eventually becomes empty, the input is valid.

### Complexity Analysis

- **Time Complexity:** `O(n²)` in the worst case  
  Searching for matching pairs and replacing them creates new strings. These operations may require scanning and copying the string repeatedly.

  For deeply nested input, such as:

  ```text
  (((((())))))
  ```

  Multiple passes may be required before the entire string is removed.

- **Space Complexity:** `O(n)`  
  String replacements create new strings, and the intermediate strings may contain up to `n` characters.

---

## Comparison of Both Approaches

| Feature | Stack Approach | String Replacement |
|---|---|---|
| Main technique | Stack | Repeated string reduction |
| Time complexity | `O(n)` | `O(n²)` worst case |
| Space complexity | `O(n)` | `O(n)` |
| Processing | Single pass | Multiple passes |
| Early invalid detection | Yes | No |
| Efficiency | More efficient | Less efficient |

## Conclusion

Both submissions correctly solve the Valid Parentheses problem.

The stack-based solution is generally preferred because it processes the string in a single pass and detects invalid bracket sequences immediately.

The string-replacement solution is simpler and demonstrates an intuitive way to reduce valid bracket pairs, but repeated searching and string creation make it less efficient for larger inputs.

**Preferred solution: Submission 1 — Stack-Based Approach.**
