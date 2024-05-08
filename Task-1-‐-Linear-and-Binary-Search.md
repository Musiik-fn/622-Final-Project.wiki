# Task 1:  Implementation and Analysis of Search Algorithms with User Input
## Objective:
Develop Python programs that implement recursive and non-recursive versions of linear and binary search algorithms, allow user input for the list and the item to search, and compare their performances across multiple dimensions.
### Concepts Used:
Loops, conditionals, recursion, functions, user input handling, and algorithm efficiency.

## `Task1` Functions: ([View source code](https://github.com/Musiik-fn/622-Final-Project/blob/main/Task%201/Task1.py))

---

### `linearSearchIterative(sourceList, target)`

**Description:**
Finds the target within the `sourceList` using the linear search method iteratively.

**Parameters:**
- `sourceList` (`list`): A list of `int` values.
- `target` (`int`): The `int` value that will be searched for.

**Returns:**
- Tuple: (index or `False`, `iterations`)
  - `iterations` is the number of times the `for` loop was iterated
- If the `target` is found, the index of the `sourceList` is returned.
- Returns `False` otherwise.

---

### `linearSearchRecursive(sourceList, target, index=0)`

**Description:**
Finds the target within the `sourceList` using the linear search method recursively.

**Parameters:**
- `sourceList` (`list`): A list of `int` values.
- `target` (`int`): The `int` value that will be searched for.
- `index` (`int`, optional): The starting index for the recursive search. Default is 0.

**Returns:**
- If the `target` is found, the index of target within the `sourceList` is returned.
- Returns `False` otherwise.

---

### `binarySearchIterative(sourceList, target)`

**Description:**
Uses binary search to find the target within a sorted list, employing an iterative approach.

**Parameters:**
- `sourceList` (`list`): A sorted list of `int` values.
- `target` (`int`): The `int` value that will be searched for.

**Returns:**
- Tuple: (index or `False`, `iterations`)
  - `iterations` is the number of times the `for` loop was iterated
- Returns the position of the target, if found.
- Returns `False` otherwise.

---

### `binarySearchRecursive(sourceList, target, left=0, right=None)`

**Description:**

Uses binary search to find the target within a sorted list, employing a recursive approach.

**Parameters:**

- `sourceList` (`list`): A sorted list of `int` values.
- `target` (`int`): The `int` value that will be searched for.
- `left` (`int`, optional): The starting index of the sublist to search within. Default is 0.
- `right` (`int`, optional): The ending index of the sublist to search within. Default is the last index of the list unless specified.

**Returns:**

- Returns the position of the target, if found.
- Returns `False` otherwise.

---