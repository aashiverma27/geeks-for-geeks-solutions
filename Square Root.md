## 01. Square Root

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/square-root/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, find the square root of n. If n is not a perfect square, then return the floor value.Floor value of any number is the greatest Integer which is less than or equal to that number.Examples: Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: 1 is a perfect square, so its square root is 1.
```
- **Explanation:** Since 3² ≤ 11 < 4², the floor of √11 is 3.Input: n = 1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 14:51:51
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int floorSqrt(int n) {
        // code here
        int i=1;
        int j=n;
        int first=0;
        if(n==1){return 1;}
        while(i<=j){
            int mid=i+(j-i)/2;
            if(mid==n/mid){first=mid;break;}
            else if(mid<n/mid)
            {first=mid;
            i=mid+1;}
            else{j=mid-1;}
    }return first;}
};
```

*Generated on: 17/12/2026, 14:52:20*