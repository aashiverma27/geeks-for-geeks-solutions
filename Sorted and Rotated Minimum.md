## 01. Sorted and Rotated Minimum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-element-in-a-sorted-and-rotated-array3611/1)

### Problem Description

**Task:** A sorted array of distinct elements arr[] is rotated at some unknown point, the task is to find the minimum element in it. Examples:Input: arr[] = [5, 6, 1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Here 2 is the minimum element.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-16 17:27:41
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int findMin(vector<int>& arr) {
        // code here
        int i=0;
        int j=arr.size()-1;
        int ans=INT_MAX;
        while(i<=j){
            int mid=i+(j-i)/2;
            if(arr[i]<=arr[mid]){
                ans=min(ans,arr[i]);
                i=mid+1;
            }else{ans=min(ans,arr[mid]);
                j=mid-1;
            }
            
        }return ans;
    }
};
```

*Generated on: 16/12/2026, 17:28:10*