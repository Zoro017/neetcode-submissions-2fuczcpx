# DSA Practice in Java — Abhay Singh

My accepted solutions to [NeetCode](https://neetcode.io) problems, synced automatically from NeetCode to this repo. Java is my main language; a few early attempts are in Python and C++.

**Progress:** 19 problems (9 Easy · 10 Medium), all from the *Arrays & Hashing* section so far. Next up: Two Pointers, Sliding Window, Stack and Binary Search.

> Each problem folder keeps every submission I made (`submission-0`, `submission-1`, ...). Where I went from a brute-force idea to an optimal one, both versions are linked below so the improvement is visible.

## Solutions

### Hashing

| # | Problem | Difficulty | Solution | Approach | Time | Space |
|---|---|---|---|---|---|---|
| 1 | [Contains Duplicate](https://neetcode.io/problems/duplicate-integer) | Easy | [Java](Data%20Structures%20%26%20Algorithms/duplicate-integer/submission-2.java) · [Python](Data%20Structures%20%26%20Algorithms/duplicate-integer/submission-0.py) · [C++](Data%20Structures%20%26%20Algorithms/duplicate-integer/submission-3.cpp) | Add each number to a HashSet and return true the moment one is already there. | O(n) | O(n) |
| 2 | [Valid Anagram](https://neetcode.io/problems/is-anagram) | Easy | [Python](Data%20Structures%20%26%20Algorithms/is-anagram/submission-0.py) | Count letters of `s` in a 26-slot array, then decrement for `t`; any count going below zero means not an anagram. | O(n) | O(1) |
| 3 | [Two Sum](https://neetcode.io/problems/two-integer-sum) | Easy | [Python](Data%20Structures%20%26%20Algorithms/two-integer-sum/submission-0.py) | Brute force: check every pair. *(The one-pass HashMap version, O(n), is still to do.)* | O(n²) | O(1) |
| 4 | [Group Anagrams](https://neetcode.io/problems/anagram-groups) | Medium | [Java](Data%20Structures%20%26%20Algorithms/anagram-groups/submission-2.java) · [Python](Data%20Structures%20%26%20Algorithms/anagram-groups/submission-1.py) | Sort each word's characters and use the sorted string as a HashMap key for its group. | O(m·k log k) | O(m·k) |
| 5 | [Top K Frequent Elements](https://neetcode.io/problems/top-k-elements-in-list) | Medium | [Heap](Data%20Structures%20%26%20Algorithms/top-k-elements-in-list/submission-1.java) → [Bucket sort](Data%20Structures%20%26%20Algorithms/top-k-elements-in-list/submission-5.java) | Count frequencies in a HashMap. v1 pushes every entry into a max-heap and pops k. v2 puts each number into a bucket indexed by its frequency and reads buckets from high to low. | O(n log n) → **O(n)** | O(n) |
| 6 | [Longest Consecutive Sequence](https://neetcode.io/problems/longest-consecutive-sequence) | Medium | [Java](Data%20Structures%20%26%20Algorithms/longest-consecutive-sequence/submission-0.java) | Sort, then walk the array extending the current run when the next value is +1, skipping duplicates. *(The O(n) HashSet version is still to do.)* | O(n log n) | O(1) |
| 7 | [Valid Sudoku](https://neetcode.io/problems/valid-sudoku) | Medium | [Java](Data%20Structures%20%26%20Algorithms/valid-sudoku/submission-0.java) | Three passes (each 3×3 box, each row, each column) with a fresh `boolean[10]` "seen" array per unit. | O(1) (fixed 9×9) | O(1) |

### Arrays, prefix sums and in-place techniques

| # | Problem | Difficulty | Solution | Approach | Time | Space |
|---|---|---|---|---|---|---|
| 8 | [Concatenation of Array](https://neetcode.io/problems/concatenation-of-array) | Easy | [Python](Data%20Structures%20%26%20Algorithms/concatenation-of-array/submission-0.py) | Fill a `2n` array with `nums[i % n]`. | O(n) | O(n) |
| 9 | [Remove Element](https://neetcode.io/problems/remove-element) | Easy | [Java](Data%20Structures%20%26%20Algorithms/remove-element/submission-0.java) · [Python](Data%20Structures%20%26%20Algorithms/remove-element/submission-1.py) | Two pointers: a write index copies forward every value that isn't `val`. | O(n) | O(1) |
| 10 | [Longest Common Prefix](https://neetcode.io/problems/longest-common-prefix) | Easy | [Python](Data%20Structures%20%26%20Algorithms/longest-common-prefix/submission-0.py) | Sort the strings; the common prefix of the whole list is the common prefix of the first and last string. | O(n·L log n) | O(1) |
| 11 | [Product of Array Except Self](https://neetcode.io/problems/products-of-array-discluding-self) | Medium | [Brute force](Data%20Structures%20%26%20Algorithms/products-of-array-discluding-self/submission-0.java) → [Prefix/suffix](Data%20Structures%20%26%20Algorithms/products-of-array-discluding-self/submission-1.java) | v1 multiplies everything except `i` for each `i`. v2 builds prefix and suffix product arrays and multiplies them, with no division. | O(n²) → **O(n)** | O(n) |
| 12 | [Range Sum Query 2D – Immutable](https://neetcode.io/problems/range-sum-query-2d-immutable) | Medium | [Java](Data%20Structures%20%26%20Algorithms/range-sum-query-2d-immutable/submission-0.java) | Build a padded 2D prefix-sum matrix once; answer each query by inclusion–exclusion of four corners. | O(m·n) build, **O(1)** query | O(m·n) |
| 13 | [Best Time to Buy and Sell Stock II](https://neetcode.io/problems/best-time-to-buy-and-sell-stock-ii) | Medium | [Java](Data%20Structures%20%26%20Algorithms/best-time-to-buy-and-sell-stock-ii/submission-0.java) | Greedy: add every positive day-to-day price increase. | O(n) | O(1) |

### Sorting

| # | Problem | Difficulty | Solution | Approach | Time | Space |
|---|---|---|---|---|---|---|
| 14 | [Sort an Array](https://neetcode.io/problems/sort-an-array) | Medium | [Java](Data%20Structures%20%26%20Algorithms/sort-an-array/submission-1.java) | Merge sort written from scratch: recursive split, then merge two sorted halves through temp arrays. | O(n log n) | O(n) |
| 15 | [Sort Colors](https://neetcode.io/problems/sort-colors) | Medium | [Counting sort](Data%20Structures%20%26%20Algorithms/sort-colors/submission-0.java) ([C++](Data%20Structures%20%26%20Algorithms/sort-colors/submission-1.cpp)) → [Dutch flag](Data%20Structures%20%26%20Algorithms/sort-colors/submission-2.java) | v1 is a general counting sort. v2 is one pass with three pointers (`low`, `mid`, `high`), swapping 0s to the front and 2s to the back. | O(n) → **O(n), one pass** | O(n) → **O(1)** |

### Voting algorithms

| # | Problem | Difficulty | Solution | Approach | Time | Space |
|---|---|---|---|---|---|---|
| 16 | [Majority Element](https://neetcode.io/problems/majority-element) | Easy | [Java](Data%20Structures%20%26%20Algorithms/majority-element/submission-0.java) | Sort; the element at index `n/2` must be the majority. *(Boyer–Moore, O(n) and O(1), is still to do.)* | O(n log n) | O(1) |
| 17 | [Majority Element II](https://neetcode.io/problems/majority-element-ii) | Medium | [Brute force](Data%20Structures%20%26%20Algorithms/majority-element-ii/submission-0.java) → [Boyer–Moore](Data%20Structures%20%26%20Algorithms/majority-element-ii/submission-2.java) | v1 counts each value with a nested loop. v2 is extended Boyer–Moore voting with two candidates, then a second pass to verify each has more than n/3 votes. | O(n²) → **O(n)** | O(1) |

### Design

| # | Problem | Difficulty | Solution | Approach | Time | Space |
|---|---|---|---|---|---|---|
| 18 | [Design HashMap](https://neetcode.io/problems/design-hashmap) | Easy | [Java](Data%20Structures%20%26%20Algorithms/design-hashmap/submission-2.java) | 1000 buckets with separate chaining: each bucket is a linked list behind a dummy head node; `key % 1000` picks the bucket. | O(n/1000) average per op | O(n) |
| 19 | [Design HashSet](https://neetcode.io/problems/design-hashset) | Easy | [Java](Data%20Structures%20%26%20Algorithms/design-hashset/submission-0.java) | Direct addressing: a `boolean[1_000_001]` indexed by key. Fast, but it relies on the small key range. *(A bucket-and-chaining version like the HashMap above is still to do.)* | O(1) | O(key range) |

## Repository layout

```
Data Structures & Algorithms/
  <problem-id>/
    submission-0.<ext>   ← first submission
    submission-1.<ext>   ← later attempts / improved versions
```

Files are written by NeetCode's GitHub sync; this README is maintained by hand.
