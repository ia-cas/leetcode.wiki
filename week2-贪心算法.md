##[贪心算法](http://zh.wikipedia.org/wiki/%E8%B4%AA%E5%BF%83%E6%B3%95)

贪心算法，是一种在每一步选择中都采取在当前状态下最好或最优（即最有利）的选择，从而希望导致结果是最好或最优的算法。

贪心算法与[动态规划](https://github.com/ia-cas/leetcode/wiki/week1-%E5%8A%A8%E6%80%81%E8%A7%84%E5%88%92)的不同在于它每对每个子问题的解决方案都做出选择，不能回退。动态规划则会保存以前的运算结果，并根据以前的结果对当前进行选择，有回退功能。

贪心法可以解决一些最优化问题，如：求图中的[最小生成树](http://zh.wikipedia.org/wiki/%E6%9C%80%E5%B0%8F%E7%94%9F%E6%88%90%E6%A0%91)、求[哈夫曼编码](http://zh.wikipedia.org/wiki/%E5%93%88%E5%A4%AB%E6%9B%BC%E7%BC%96%E7%A0%81)……对于其他问题，贪心法一般不能得到我们所要求的答案。**一旦一个问题可以通过贪心法来解决，那么贪心法一般是解决这个问题的最好办法。**由于贪心法的高效性以及其所求得的答案比较接近最优结果，贪心法也可以用作辅助算法或者直接解决一些要求结果不特别精确的问题。

###活动选择问题：

Problem description: 假设有一个n个活动的集合 ，这些活动使用同一个资源（例如一个阶梯教室），而这个资源在某个时刻只能供一个活动使用。选出一个最大的互相兼容的活动集合。

###活动选择问题的最优子结构：

验证活动选择问题具有最优子结构的性质。（证明）

##赫夫曼编码

![](http://upload.wikimedia.org/wikipedia/commons/b/ba/TABLE1.JPG)

![](http://upload.wikimedia.org/wikipedia/commons/c/c8/Huffman_algorithm.gif)

![](http://upload.wikimedia.org/wikipedia/commons/3/34/TABLE8.JPG)

##leetcode

[Jump Game](https://leetcode.com/problems/jump-game/)

[Jump Game II](https://leetcode.com/problems/jump-game-ii/)

[Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)([ii](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) [iii](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/))

[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

[Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

[Longest Substring without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

