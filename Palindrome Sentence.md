## 01. Palindrome Sentence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/string-palindromic-ignoring-spaces4723/1?source=explore)

### Problem Description

**Task:** Given a string s, check if it is a palindrome sentence or not.A palindrome sentence is a sequence of characters, such as word, phrase, or series of symbols that reads the same backward as forward after converting all uppercase letters to lowercase and removing all non-alphanumeric characters (including spaces and punctuation).Examples:Input: s = "Too hot to hoot"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** If we remove all non-alphanumeric characters and convert all uppercase letters to lowercase, string s will become "abc01210cba" which is a palindrome.Input: s = "ABC $. def01ASDF"Output: falseExplanation: The processed string becomes "abcdef01asdf", which is not a palindrome.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 15:53:07
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    bool isPalinSent(string &s) {
        // code here
        
        int i=0;
        int j=s.size()-1;
        while(i<j){
            if(!isalnum(s[i])){
                i++;
            }
            else if(!isalnum(s[j])){
                j--;
            }else if(tolower(s[i])!=tolower(s[j])){return 0;}
            else{i++;
                j--;
            }
        }return 1;
    }
};
```

*Generated on: 27/12/2026, 15:53:33*