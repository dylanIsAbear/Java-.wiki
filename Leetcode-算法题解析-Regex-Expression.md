## 题目
* Given an input string (s) and a pattern (p), implement regular expression matching with support for '.' and '*'.

'.' Matches any single character.
'*' Matches zero or more of the preceding element.
The matching should cover the entire input string (not partial).

Note:

s could be empty and contains only lowercase letters a-z.
p could be empty and contains only lowercase letters a-z, and characters like . or *.
Example 1:

Input:
s = "aa"
p = "a"
Output: false
Explanation: "a" does not match the entire string "aa".

## 分析
有两种特殊情况：'*' 和 '.'

## 迭代算法：


    class Solution {
        public boolean isMatch(String text, String pattern) {
            if (pattern.isEmpty()) return text.isEmpty();
            boolean first_match = (!text.isEmpty() &&
                               (pattern.charAt(0) == text.charAt(0) || pattern.charAt(0) == '.'));

            if (pattern.length() >= 2 && pattern.charAt(1) == '*'){
                return (isMatch(text, pattern.substring(2)) ||
                        (first_match && isMatch(text.substring(1), pattern)));
            } else {
                return first_match && isMatch(text.substring(1), pattern.substring(1));
            }
        }
    }



1. 先判断pattern是不是非空，如果pattern没有的话，返回text.isEmpty()。
2. 定义一个first_match的布尔值，必须 满足text非空 并且 pattern的第一个字符等于text第一个字符或者pattern第一个字符是'.'
3. 先判断pattern长度是否大于2避免出现IOB异常，然后判断是不是'.*'特殊组合，如果是的话返回剩下的text往后切一个字符后匹配不匹配pattern
**解析：因为‘.*'匹配任意长度任意字符串，所以当pattern出现.*之后要往后一个一个字符串判断是不是符合.*及其后的字符串。**
4. else的话返回正常情况