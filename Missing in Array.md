## 01. Missing in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/missing-number-in-array1416/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of size n - 1 containing distinct integers in the range [1, n]. The array represents a permutation of the integers from 1 to n with exactly one element missing.Find and return the missing element.Examples:Input: arr[] = [1, 2, 3, 5]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Only 1 is present so the missing element is 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-18 17:48:02
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int missingNum(vector<int>& arr) {
        long long n=arr.size()+1;
        long long sum=0;
        // code here
        long long total=(n*(n+1))/2;
        for(long long num=0;num<n-1;num++){
            sum+=arr[num];
        
        }int x=total-sum;
        if(x==0){return n;}
        else{return x;}
    }
};
```

*Generated on: 18/12/2026, 17:48:26*