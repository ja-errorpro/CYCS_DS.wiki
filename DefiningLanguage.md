# DS_Defining Language

## 定義語言

* 語言
* 文法

C\+\+Program: {strings w: w is a syntactically correct C\+\+ program}

## 文法
```
* x|y = x or y
* xy, x * y = x followed by y
* <word> = defined instance of words

<addition> = <number> + <addition> | <number>
    
<number> = <digit> <number> | <digit>
    
<digit> = 0 | 1 | 2 | ... | 9
```

## 回文(Palindrome)
    
* 向前向後讀長得一樣
* 空字串當成回文
* a, aba, abba, abcba, ...
* 左右各刪一個字元還是回文
    
整理回文相關問題：
* 回文數字
* LPS problem
* palindrome substring count
* palindrome partitioning(分割子字串使所有子字串都是回文)
* 最小操作次數使字串變成回文
    
    
## $A^nB^n$
    
* 連續n個A + 連續n個B
    
## 算術運算式
    
* 中序：A+B
* 後序：A B +
* 前序：+ A B