## 01. Peak in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/peak-element/1?source=explore)

### Problem Description

**Task:** Given an array arr[] where no two adjacent elements are same, find the index of a peak element. An element is considered to be a peak if it is greater than its adjacent elements (if they exist). If there are multiple peak elements, Return index of any one of them. Note: Consider the element before the first element and the element after the last element to be negative infinity.Examples :Input: arr = [1, 2, 4, 5, 7, 8, 3]

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Elements 20 at index 1 and 90 at index 5 are both peak elements since 10 < 20 > 15 and 23 < 90 > 80, respectively. Either of these indices is accepted as a valid answer.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 14:57:00
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int peakElement(vector<int> &arr) {
        // code here
        int n=arr.size();
        if(n==1){return 0;}
        
            
             if(arr[1]<arr[0]){return 0;}
            else if(arr[n-2]<arr[n-1]){return n-1;}
            for(int i=1;i<n-1;i++){
            
            if(arr[i]>arr[i+1]&&arr[i]>arr[i-1]){return i;}
        }
    }
};
```

*Generated on: 15/12/2026, 14:57:27*