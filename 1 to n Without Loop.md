## 01. 1 to n Without Loop

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-1-to-n-without-using-loops3621/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, print numbers from 1 to n without using loops. Implement the function printTillN() to print the numbers from 1 to n as space-separated integers.Examples Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
1 2 3 4 5 6 7 8 9 10
```
- **Explanation:** We need to print numbers from 1 to 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 18:57:08
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    void printTillN(int n) {
        // code here
        if(n<=0){return;}
         printTillN(n-1);
        cout<<n<<" ";
    }
};
```

*Generated on: 28/12/2026, 18:57:31*