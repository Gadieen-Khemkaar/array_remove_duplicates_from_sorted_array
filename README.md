# Remove Duplicates from Sorted Array II

## 📌 Problem Statement

Given an integer array `nums` sorted in **non-decreasing order**, modify it **in-place** such that each unique element appears **at most twice**. The relative order of elements must be preserved.

* You must not allocate extra space for another array.
* Return the new length `k` after modification.
* The first `k` elements of `nums` should contain the final result.

---

## 💡 Example

**Input:**

```
nums = [0,0,1,1,1,1,2,3,3]
```

**Output:**

```
k = 7
nums = [0,0,1,1,2,3,3,_,_]
```

Explanation: The final array length is 7, and the first 7 elements are `[0,0,1,1,2,3,3]`.
The remaining elements (`_`) do not matter.

---

## 🛠️ Approach

1. Since the array is sorted, duplicates appear next to each other.
2. We can always keep the **first two elements**.
3. Starting from the 3rd element, check if the current number is equal to the element two positions before.

   * If **equal**, skip it (already two copies stored).
   * If **not equal**, include it and move the writing pointer forward.
4. Return the final length (`k`).

This ensures that each number appears **at most twice**.

---

## 🚀 Code (C++)

```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int n = nums.size();
        if (n <= 2) return n;  // if length ≤ 2, keep all

        int idx = 2;  // start writing from index 2
        for (int i = 2; i < n; i++) {
            // Compare current element with nums[idx-2]
            if (nums[i] != nums[idx - 2]) {
                nums[idx] = nums[i];
                idx++;
            }
        }
        return idx; // new length
    }
};
```

---

## ⏱️ Complexity

* **Time:** O(n) → single pass through array.
* **Space:** O(1) → in-place modification, no extra array.

---

✅ This is the **optimal two-pointer solution** for [LeetCode 80. Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/).

