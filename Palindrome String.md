## 01. Palindrome String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/palindrome-string0817/1?source=explore)

### Problem Description

**Task:** Given a string s, find if it is a palindrome. A string is considered a palindrome if it reads the same forwards and backwards.Examples :Input: s = "abba"

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** "abc" does not read the same forwards and backwards, so it is not a palindrome.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 15:32:02
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    bool isPalindrome(string& s) {
        // code here
        int i=0;
        int j=s.size()-1;
        while(i<j){
            if(s[i]!=s[j]){
                return 0;
            }
            else{i++;
            j--;}
        }return 1;
        
    }
};
```

*Generated on: 26/12/2026, 15:32:26*