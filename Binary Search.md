## 01. Binary Search

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/who-will-win-1587115621/1?source=explore)

### Problem Description

**Task:** Given a sorted array arr[] of distinct integers and an integer k, return the 0-based index of k if it is present in the array. Otherwise, return -1.Examples:Input: arr[] = [1, 2, 3, 4, 6], k = 6

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** 3 is not present in the array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 14:14:29
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    int binarySearch(vector<int>& arr, int k) {
        // code here
        int l=0;
        int r=arr.size()-1;
        while(l<=r){
            int mid=l+(r-l)/2;
            if(arr[mid]==k){return mid;}
            else if(arr[mid]<k){l=mid+1;}
            else{r=mid-1;}
        }return -1;
        
    }
};
```

*Generated on: 15/12/2026, 14:14:54*