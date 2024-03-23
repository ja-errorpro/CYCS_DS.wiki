# 指標鏈結串列

## Pointer

![](https://hackmd.io/_uploads/HyI4ImSzp.png)

```
Def 指標：存地址的變數
```

```cpp
int *a;
a = nullptr;
```

### 從位置取值

```cpp
cout << (*a); 
// a不可以指到 nullptr 或非法記憶體位址, 否則結果為 UB
```

### Memory Allocation

```cpp
int *a = new int;
int *b = new int(12);
```
```
分配完要 delete，否則 memory leak
```

```cpp
delete a;
delete b;
```

### Memory Allocation (contiguous)

```cpp
int *arr = new int[5];
int *arr2 = new int[5]{1,2,3,4,5};
int *arr3 = new int[5](); // 全部初始化為0

// 後面直接當陣列用
```

```cpp
delete [] arr;
```

```
不可以只 delete arr;
因為指標 arr 指向陣列第一個元素位置
後面沒釋放到
```

#### Dynamic Allocate Contiguous Spaces

二維陣列 = 一維陣列的陣列
N維陣列 = 一維陣列的陣列的...\*n

```cpp
int **arr2d = new int*[10];
for(int i=0;i<10;++i)
    arr2d[i] = new int[5];

// arr2d is 10*5 2d-array
```

delete 也要用迴圈

### 常見 Vulnerability

#### Use after free

```
Def: 記憶體被釋放後還被使用
```

三種情況：
* 使用 nullptr，結果崩潰
* 釋放後沒有其他進程使用，可能繼續正常運作
* 釋放後有其他進程使用，造成亂七八糟的結果

釋放後沒有設為 nullptr 的指標稱為 dangling pointer

避免：
```
釋放後設為 nullptr 是好習慣
```

偵測工具：
* [ASan](https://github.com/google/sanitizers/wiki/AddressSanitizer)
* valgrind

#### Double free

重複釋放

```
釋放nullptr是安全行為
```

#### Off by one

* 沒管控好範圍

```cpp
int main(){
    char *str = new char[12];
    for(int i=0;i<=12;++i)
        str[i] = getchar();
}
```

### 取變數的位址

```cpp
int x = 114514;
int *p = &x;
```

### 奇怪的(void*)

```cpp
(*(void(*)())0)(); // ????????
```

* 查看編譯器行為：[godbolt](https://gcc.godbolt.org)

```
void pointer功能：強迫顯式/強制轉型
```

```
不可以直接取值，必須先轉型，否則 UB
```

```cpp
int x = 1337;
void *p = &x;

cout << (*p); // <!!!> UB <!!!>

int *ip = (int*)p;
cout << (*ip);
```

## Linked list

```cpp
struct ListNode{
    Type data;
    ListNode *next;
};
```

### dummy head

* 指向head
* 方便處理head node(不用特判)

### fast slow pointer

* 龜兔賽跑
* 適用環狀串列
* 雙指針概念，加速遍歷

Ref: [你所不知道的 C 語言: linked list 和非連續記憶體](https://hackmd.io/@sysprog/c-linked-list)

### Append

```cpp
void append(int value, ListNode **head)
{
    ListNode **indirect = head;

    ListNode *n = new ListNode;
    n->value = value, n->next = nullptr;

    while (*indirect)
        indirect = &((*indirect)->next);

    *indirect = n;
}
```

### Remove

```cpp
void remove_list_node(List *list, ListNode *target)
{
    
    ListNode **indirect = &list->head;
    
    while (*indirect != target)
        indirect = &(*indirect)->next;
    *indirect = target->next;
}
```