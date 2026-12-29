## 01. Remove Spaces

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-spaces0128/1?source=explore)

### Problem Description

**Task:** Given a string s, remove all the spaces from the string and return the modified string.Examples:Input: s = "g eeks for ge eks"Output: "geeksforgeeks"

#### Examples

##### Example 1

- **Explanation:** All space characters are removed from the given string while preserving the order of the remaining characters, resulting in the final string "geeksforgeeks".

##### Example 2

- **Input:**
```text
s = "abc d "Output: "abcd"
```
- **Explanation:** All space characters are removed from the given string while preserving the order of the remaining characters, resulting in the final string "abcd".

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 17:30:57
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    string removeSpaces(string& s) {
        // code here
        string a="";
        for(char c:s){
            if(c==' '){
                a+="";
            }
            else{a+=c;
            }
        }return a;
    }
};
```

*Generated on: 29/12/2026, 17:31:20*