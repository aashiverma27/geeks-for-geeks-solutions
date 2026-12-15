## 01. Search in Rotated Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-a-rotated-array4618/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of distinct elements, which was initially sorted in ascending order but then rotated at some unknown pivot, the task is to find the index of a target key. If the key is not present in the array, return -1.Examples :Input: arr[] = [5, 6, 7, 8, 9, 10, 1, 2, 3], key = 3

#### Examples

##### Example 1

- **Output:**
```text
1
```
- **Explanation:** 42 is found at index 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 15:18:50
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int search(vector<int>& arr, int key) {
        // Code Here
        int i=0;
        int j=arr.size()-1;
        while(i<=j){
            int mid=i+(j-i)/2;
            if(arr[mid]==key){return mid;
            
            }
            if(arr[i]<=arr[mid]){
                if(arr[i]<=key&&arr[mid]>key){
                    j=mid-1;}
                    else{i=mid+1;
                }}else{
                if(arr[j]>=key &&arr[mid]<key){i=mid+1;}    
        else{j=mid-1;}}
    }return -1;}
};
```

*Generated on: 15/12/2026, 15:19:18*