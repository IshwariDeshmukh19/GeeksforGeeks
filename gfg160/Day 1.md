Difficulty: Easy
Source: 160 Days of Problem Solving
Tags:
  - Arrays
  - Searching
---

# 🚀 _Day 1. Second Largest_ 🧠

The problem can be found at the following link: [Problem Link](https://www.geeksforgeeks.org/batch/gfg-160-problems/track/arrays-gfg-160/problem/second-largest3735)

## 💡 **Problem Description:**

Given an array of positive integers `arr[]`, return the second largest element from the array. If the second largest element doesn't exist, return `-1`.

**Note:** The second largest element should not be equal to the largest element.

## 🔍 **Example Walkthrough:**

**Input:**

```
arr[] = [12, 35, 1, 10, 34, 1]
```

**Output:**

```
34
```

**Explanation:**  
The largest element of the array is 35, and the second largest element is 34.

**Input:**

```
arr[] = [10, 5, 10]
```

**Output:**

```
5
```

**Explanation:**  
The largest element of the array is 10, and the second largest element is 5.

**Input:**

```
arr[] = [10, 10, 10]
```

**Output:**

```
-1
```

**Explanation:**  
The largest element of the array is 10, and there is no distinct second largest element.

### Constraints:

- $\(2 \leq \text{arr.size()} \leq 10^5\)$
- $\(1 \leq \text{arr[i]} \leq 10^5\)$




//User function Template for Java

class Solution {
    int print2largest(int arr[], int n) {
        // code here
        TreeSet<Integer> sortedSet = new TreeSet<>();
        
        // Add all elements to the TreeSet
        for (int num : arr) {
            sortedSet.add(num);
        }
        
        // If TreeSet has less than 2 distinct elements, return -1
        if (sortedSet.size() < 2) {
            return -1;
        }
        
        // Get the second largest element
        // TreeSet provides a descendingIterator method to iterate from largest to smallest
        Iterator<Integer> iterator = sortedSet.descendingIterator();
        iterator.next(); // Skip the largest element
        return iterator.next();
    }
}