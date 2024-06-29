# DS Heap

## 堆積


某棵樹滿足以下條件可稱為最小堆積(min heap)
* 為一棵 Complete Binary Tree(完全二元樹)
* 對任一節點 $i$，其親代節點 priority 必不大於 $i$ 的 priority



某棵樹滿足以下條件可稱為最大堆積(max heap)
* 為一棵 Complete Binary Tree(完全二元樹)
* 對任一節點 $i$，其親代節點 priority 必不小於 $i$ 的 priority


## 實作最小堆

* 此處陣列從 $0$ 開始，對一節點的 index 為 $i$，其左子節點為 $2i+1$，右子節點為 $2i+2$。

### 定義節點

```cpp
template <class T>
struct _HeapNode {
        int cmp_key;
        T data;
        _HeapNode(const int &c, const T &d) : cmp_key(c), data(d) {}
};
vector<_HeapNode> _heap;
```

### Heapify（又稱 Reheap）

```cpp
    /*
        Heapify the subtree rooted at i.
        @side effect: swap the smallest one to the i-th node
    */
    void heapify(int i) {
        int l = (i << 1) | 1; // left child index
        int r = (i << 1) + 2; // right child index
        int smallest = i;
        if (l < _size && _heap[l].cmp_key < _heap[smallest].cmp_key) smallest = l; // find the smallest one
        if (r < _size && _heap[r].cmp_key < _heap[smallest].cmp_key) smallest = r;
        if (smallest != i) {
            swap(_heap[i], _heap[smallest]); // swap the smallest one to the top
            heapify(smallest);               // heapify the subtree
        }
    }
```

### 將原陣列轉換為 Heap

```cpp
    /*
        Build the heap.
        @side effect: call heapify from the last non-leaf node to the root
    */
    void _build() {
        for (int i = (_size >> 1) - 1; i >= 0; i--) { // heapify from the last non-leaf node
            heapify(i);
        }
    }
    /*
        Build the heap from the given array.
        @param arr: the array to be built
        @param cmp_key_arr: the array of the key to compare
        @side effect: build the heap from the given array
    */
    void setHeap(const vector<T> &arr, const vector<int> &cmp_key_arr) {
        _clear();
        for (int i = 0; i < arr.size(); i++) {
            _heap.push_back(_HNode(cmp_key_arr[i], arr[i]));
        }
        _build();
    }
```

### 插入新的值到 Heap

放到最後一個，然後往上跟親代節點比，不符合優先度條件就交換

```cpp
    /*
        Insert a node to the heap.
        @param data: the data to be inserted
        @param cmp_key: the key to compare
        @side effect: insert a node to the heap and call heapify to maintain the heap property
    */
    void _insert(const T &data, const int &cmp_key) { // insert a node to the heap
        _heap.push_back(_HeapNode(cmp_key, data));

        int i = _heap.size() - 1;
        while (i > 0 && _heap[i].cmp_key < _heap[(i - 1) >> 1].cmp_key) {
            // swap with parent if cmp_key is less than parent
            swap(_heap[i], _heap[(i - 1) >> 1]);
            i = (i - 1) >> 1;
        }
    }
```

### 刪除最小值(Extract Root)

將欲刪除的值跟最後一個節點交換，然後進行 Heapify

```cpp
    /*
        Extract the top node (min).
        @param data: reference to the data to be extracted
        @side effect: extract the top node (min) and call heapify to maintain the heap property
    */
    void _pop(T &data) {
        data = _heap[0].data;
        swap(_heap[0], _heap[_size - 1]);
        _heap.pop_back();
        heapify(0);
    }
```

## 實作最大堆

* 將最小堆的小於大於互換即可


## HeapSort

* 此處之後陣列從 $1$ 開始，對一節點的 index 為 $i$，其左子節點為 $2i$，右子節點為 $2i+1$。

* 對原陣列 $a_{1...N}$ 進行 Heapify，將 $a_1$ 跟 $a_N$ 交換，然後對 $a_{1...N-1}$ 進行 Heapify

* 複雜度：$O(nlogn)$

## Bottom-Up HeapSort (補充)

相關論文：〈[BOTTOM-UP-HEAPSORT, a new variant of HEAPSORT beating, on an average, QUICKSORT (if n is not very small)](https://www.sciencedirect.com/science/article/pii/030439759390364Y)〉

參考：[`lib/sort.c`](https://hackmd.io/@sysprog/B146OVeHn)

* Left-Search：找出目前節點的子節點中最小的，直到找到 Heap 的 Leaf，該 Leaf 稱為 Special Leaf。
* Special Path：從 Root 到 Special Leaf 的路徑

```c
int LeafSearch(int N, int i){
    j = i
    while ( 2 * j < N ){
        if( a[ 2 * j ] < a[ 2 * j + 1 ] )   j = j * 2;
        else j = j * 2 + 1;
    }
    
    if ( 2 * j == N ) j = N;
    
    return j;
}
```

* Bottom-Up Search：找出 Special Path 上第一個小於 Root 的值

```c
int BottomUpSearch(int i, int j){
    // j is the output of LeafSearch(N, i)
    while ( a[i] < a[j] ){
        j = floor( j / 2 );
    }
    
    return j;
}
```

* InterChange：把 Root $a_i$ 移到指定位置 $a_j$，並將 $a_{i...j-1}$ 上的節點往上移動

```c
int InterChange(int i, int j){
    int l = floor(log2( j / i ));
    int x = a[i];
    for(int k = l - 1; k > 0; --k)
        a[floor( j / (1 << ( k + 1 ))) ] = a[floor( j / (1 << k)) ];
    a[j] = x;
}
```

* Heapify 改成 Bottom-Up Heapify

```c
void BottomUpHeapify(int i){
    int j = LeafSearch(N, i);
    j = BottomUpSearch(i, j);
    InterChange(i, j);
}
```

### 比較次數

* 考慮 Worst Case (Full Binary Tree)，$N = 2^k-1$，$Level$ 從第 $1$ 層到第 $k$ 層。

第 $1$ 層 (root) 要找到 Special Leaf，需要比較 $k-1$ 次

第 $2$ 層要比較 $k-2$ 次

第 $3$ 層要比較 $k-3$ 次

第 $l$ 層要比較 $k-l$ 次

第 $k-1$ 層要比較 $1$ 次

而第 $l$ 層會有 $2^{l-1}$ 個節點

計算

$$ 
\begin{align}
\sum^{k-1}_{l=1}2^{l-1} (k-l) & = 2^0(k-1) + 2^1(k-2) + ... + 2^{k-2}(1) \\ 
 & = (2^0 + 2^1 + ... + 2^{k-2}) + (2^0 + 2^1 + ... + 2^{k-3}) + ... + (2^1 + 2^0) + 2^0 \\
& = (2^{k-1}-1) + (2^{k-2}-1) + ... + (2^2-1) + (2^1-1) \\
& = (2^{k-1} + 2^{k-2} + ... + 2^1) - (k-1)\times 1 \\
& = (2^{k-1} + 2^{k-2} + ... + 2^1 + 2^0) - 2^0 -(k-1) \\
& = (2^{k}-1) - k \\
& = 2^k-1-k \\
& \because N = 2^k-1 \\
& \therefore 2^k-1-k = N-\lceil log(N+1) \rceil
\end{align}
$$

* 考慮不為 Worst Case 的情況

在第 $k$ 層加入 $i$ 個節點，$i$ 為偶數，最差情況下，第 $k-1$ 層的前 $\lceil \frac{i-1}{2} \rceil$ 個節點需要多做一次比較。

在第 $k-1$ 層加入 $i$ 個節點，$i$ 為偶數，最差情況下，第 $k-2$ 層的前 $\lceil \frac{i-1}{2^2} \rceil$ 個節點需要多做一次比較。

在第 $2$ 層加入 $i$ 個節點，$i$ 為偶數，最差情況下，第 $1$ 層的前 $\lceil \frac{i-1}{2^{k}} \rceil$ 個節點需要多做一次比較。

總共需要多做 $\sum^{k}_{r=1}\lceil \frac{i-1}{2^r} \rceil$

推導 Upper Bound

$$
\begin{align}
\sum^{k}_{r=1}\lceil \frac{i-1}{2^r} \rceil & = \sum^{k}_{r=1} \frac{i-1}{2^r}+ (\sum^{k}_{r=1}\lceil \frac{i-1}{2^r} \rceil - \sum^{k}_{r=1} \frac{i-1}{2^r} ) \\
& = (i-1)\sum^{k}_{r=1} \frac{1}{2^r} + (\sum^{k}_{r=1}\lceil \frac{i-1}{2^r} \rceil - \sum^{k}_{r=1} \frac{i-1}{2^r} ) \\
& \le (i-1)(1-\frac{1}{2^k}) + \sum^{k}_{r=1}(1- \frac{1}{2^r}) \\
& = i - 1 - \frac{i}{2^k} + \frac{1}{2^k} + k - (1-\frac{1}{2^k}) \\
& = i - 2 + k + \frac{2-i}{2^k} \\
& \le i - 2 + k\ (\ i \ge 2\ )
\end{align}
$$

因此對於非 Full Binary Tree 的 Worst Case 的比較次數為

$2^k-1-k + i-2+k = (2^k + i - 1) - 2 = N-2$


