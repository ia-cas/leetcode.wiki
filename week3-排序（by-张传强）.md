#week3 排序

##堆排序

运行时间为O(nlgn)，是一种**原址**排序算法。（如果输入数组中仅有常数个元素需要在排序过程总存储在数组之外，则称这样的算法是**原址**的）

堆数据结构是一种数组对象，也可以被视为一颗*完全二叉树*，树中每个节点与数组中存放该节点值的那个元素对应，树的每一层都是填满的，最有一层可能除外(最后一层从一个节点的左子树开始填)。

表示堆的数组A有两种属性：**Length(A)**是数组中的元素个数，**heap-size(A)**是存放在A中的堆的元素个数(heap-size<=length)

**最大堆**：堆中某个节点的值最多和其父节点的值一样大。

关于堆的一些基本过程：

**MAX-HEAPIFY**：保持堆的性质；在算法的每一步里，从元素A[i],A[LEFT(i)]，A[RIGHT(i)]找到最大的，最大下标存在largest中，如果A(i)不是最大的，交换A[i]和A[largest]. 再递归调用MAX-HEAPIFY(A,largest).

伪代码：
```
l<--LEFT(i)
r<--RIGHT(i)
if l<=heap-size(A) and A[l]>A[i]
	then  largest<--l
	else	  largest<--i
if r<=heap-size(A) and A[r]>A[largest]
	then largest<--r
if largest!= i
	then exchange A[i]<->A[largest]
	MAX-HEAPIFY(A, largest)
```

**BUILD-MAX-HEAP(A)**: 构建最大堆。

伪代码：
```
for i:length(A)/2+1 downto 1
  do MAX-HEAPIFY(A, i)
```

**HEAPSORT(A)**：堆排序。

伪代码：
```
BUILD-MAX-HEAP(A)
for i: length downto 2
	do exchange A[1] AND A[I]
		heap-size(A) <-- heap-size(A) – 1
		MAX-HEAPIFY(A, 1)
```

###最大优先级队列

一个最大优先级队列支持一下操作：
- INSERT(S，x):  把元素x插入到集合S中；

- MAXIMUM(S):  返回S中最大关键字的元素；

- EXTRACT-MAX(S):  去掉并返回S中的具有最大关键字的元素

- INCREASE-KEY(S，x，k)：将元素x的关键字的值增加到k，这里的k不能小于x原来的关键  字的值。

**HEAP-MAXIMUM(A)**：  实现MAXIMUM

```
return A[1]
```

**HEAP-EXTRACT-MAX**： 实现 EXTRACT-MAX

```
Max <--A[1]
A[1] <-- A[heap-size[A]]
Heap-size[A] <-- heap-size[A] -1
MAX-HEAPIFY(A, 1)
Return max
```

**HEAP-INCREASE-KEY(A, I, key)**:  实现INCREASE-KEY

```
A[i]<--key
While i>1 and A[PARENT(i)]<A[i]
	do exchange A[i] <->A[PARENT[i]]
	     i<--PARENT[i]
```

**MAX-HEAP-INSERT(A, key)**:   实现INSERT

```
Heap-size(A)<--heap-size(A)+1
A[heap_size(A)]<-- 负无穷
HEAP-INCREASE-KEY(A, heap-size(A), key)
```

##快速排序

最坏运行时间O(n2)，平均运行时间O(nlgn)

**QUICKSORT(A, p, r)**:  排数排序

```
QUICKSORT(A, p, r)
if p<r
  then q <-- PARTITION(A, p, r)
		QUICKSORT(A, p, q-1)
		QUICKSORT(A, q+1, r)

PARTITION(A, p, r):
x <-- A[r]
i <-- p-1
for j: p to r-1
	do if A[j]<=x
		then i<--i+1
		exchange A[i]<->A[j]
exchange A[i+1]<->A[r]
return i+1
```

**快速排序的随机版**： RANDOMIZED-PARTITION(A, p , r)

```
RANDOMIZED-PARTITION(A, p , r)
i <--RANDOM(p,r)
Exchange A[i]<->A[r]
Return PARTITION(A, p, r)
```

##线性时间排序

###计数排序（O(k+n)）

 **假设**：n个输入元素中的每一个都是介于0到k之间的整数
 
 **基本思想**：对于每一个输入元素x，确定小于x的元素的个数，有了这个信息就可以把x直接放到它在最终输出数组中的位置上。
 
 输入数组A[1…n] ,length(A) = n  存放排序结果B[1…n] , 临时存储区C[0….k]

**COUNTING-SORT(A, B, k)**伪代码：

```
 for i: 0 to k
     do C[i]<--0
 for j: 1 to length(A)
	do C[A[j]]<-- C[A[j]] + 1  // C[A[j]]包含等于A[j]的元素个数
 for i: 1 to k
	do C[i] <-- C[i] + C[i-1]   //C[i]包含小于等于i的元素个数
 for j<-- length[A] downto 1
 	do B[C[A[j]]] <-- A[j]
    	C[A[j]] <-- C[A[j]] - 1
```

###基数排序（O(d(k+n))）

长度为n的数组A中，每个元素都有d为数字，其中第1位是最低位，第d位是最高位。

**RADIX-SORT(A, d)**伪代码：

```
 for i<--1 to d
	do use a stable sort to sort array A on digit i
```

###桶排序

假设：输入由一个随机过程产生，该过程将元素**均匀而独立**的分布在区间[0, 1)上

输入：A是一个含n个元素的数组，辅助数组B[0..n-1]用来存放链表(桶)

**BUCKET-SORT(A)**伪代码：

```
n<-- length(A)
for i<--1 to n
	do insert A[i] into list B[|nA[i]|]   //第i个桶存放半开区间[i/n, (i+1)/n)中的值
for i: 0 to n-1
	do sort list B[i] with insertion sort
concatenate the lists B[0], B[1] ….B[n-1] together in order
```

**思考**：如何最快从n个元素中同时找到最大值和最小值？

从数组A[p..r]中选择第i小的元素：RANDOM-SELECT(A, p, r, i)

**RANDOM-SELECT(A, p, r, i)**伪代码：

```
if p=r
	then return A[p]
q<-- RANDOM-PARTITION(A, p, r)
k = q – p +1  //数组A[p..q]内元素个数
if i=k
	then return A[q]
elseif  i<k
	then return RANDOM-SELECT(A, p, q-1, i)
else return RANDOM-SELECT(A, q+1, r, i-k)
```

- [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)
- [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)
- [Sort List](https://leetcode.com/problems/sort-list/)
- [Sort Colors ](https://leetcode.com/problems/sort-colors/)
- [First Missing Positive](https://leetcode.com/problems/first-missing-positive/)


