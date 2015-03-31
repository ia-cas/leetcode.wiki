##1. 描述

维基百科上的[解释](http://zh.wikipedia.org/wiki/%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%92):

> 动态规划（英语：Dynamic programming，DP）是一种在数学、计算机科学和经济学中使用的，通过把原问题分解为相对简单的子问题的方式求解复杂问题的方法。 动态规划常常适用于有**重叠子问题**和**最优子结构**性质的问题，动态规划方法所耗时间往往远少于朴素解法。

###1.1 核心概念解释

**最优子结构**：也就是局部最优解决定全局最优解。

##2. puzzles

1. 斐波那契数列（Fibonacci polynomial），采用dp的思想求解。具体见上面维基百科中关于dp的页面。（需要注意的是，求解斐波那契数这个问题只算具有**重叠子问题**的问题，并不涉及最优化方面的内容。）

2. （强化版，加入**最**优化）最长上升子序列问题(longest increasing subsequence)。[问题描述](http://www.wutianqi.com/?p=1850)。相关问题：[Greatest Common Increasing Subsequence](http://poj.org/problem?id=2127)。需要注意的是，dp并非最优解，另外dp也有局限，一般只找到一个最优解（同时存在多个最优解的时候不能求得完备集）。

3. 从一维到二维，具体看[这个问题](https://projecteuler.net/problem=81)，另外考虑如果中间有障碍物的情况。

4. 再抽象出来，理解状态方程。考虑[数塔](https://oj.leetcode.com/problems/triangle/)问题

##3. 刷题

- [leetcode dp 上](http://onestraw.net/algorithm/leetcode-dp-easy)

- [leetcode dp 中](http://onestraw.net/algorithm/leetcode-dp-medium/)

- [leetcode dp 下](http://onestraw.net/algorithm/leetcode-dp-hard/)
d
推荐练习easy部分所有题。

周末讨论题：
- [distinct-subsequences](https://oj.leetcode.com/problems/distinct-subsequences/)

- [scramble-string](https://oj.leetcode.com/problems/scramble-string/)

##4. 与Machine Learning相关的部分

维特比算法

##5. 阅读资料

- [动态规划 从新手到专家](http://www.hawstein.com/posts/dp-novice-to-advanced.html)

- 《算法导论》中动态规划章节


##6. 总结

button up

top down(god view)
