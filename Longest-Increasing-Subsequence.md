**Question:**
Given an unsorted array of integers, find the length of longest increasing subsequence.
For example, Given [10, 9, 2, 5, 3, 7, 101, 18], The longest increasing subsequence is [2, 3, 7, 101], therefore the length is 4. Note that there may be more than one LIS combination, it is only necessary for you to return the length. Your algorithm should run in O(n2) complexity.

**We can solve this problem by using the tail sort method**

[This is the leetcode reference](https://discuss.leetcode.com/topic/28738/java-python-binary-search-o-nlogn-time-with-explanation)

[Another Lintcode reference](https://segmentfault.com/a/1190000003819886)

However, these two websites did not provide sufficient information to understand this algorithm clearly. The following is a very good example trying to illustrate this algorithm throughly.

Suppose the initial sequence is **[1, 3, 5, 2, 8, 4, 6, 7, 0, 1, 2, 3]**<br/>
Let's start! (Left side is the subsequence and right side is the smallest tail and stored in tail[])<br/>
Actually, we do not need the sequence on the left side. Because we just want to output the number<br/>
**Incoming 1**<br/>
1       ->       1<br/>
**Incoming 3**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
**Incoming 5**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
1 3 5   -> 5<br/>
**Incoming 2**<br/>
1       -> 1<br/>
1 2     -> 2<br/>
1 3 5   -> 5<br/>
**Incoming 8**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
1 3 5   -> 5<br/>
1 3 5 8 -> 5<br/>
**Incoming 4**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
1 3 4 -> 4 <br/>
1 3 5 8 -> 5<br/>
**Incoming 6**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
1 3 5   -> 5<br/>
1 3 5 6 -> 6<br/>
**Incoming 7**<br/>
1       -> 1<br/>
1 3     -> 3<br/>
1 3 5   -> 5<br/>
1 3 5 6 -> 6<br/>
1 3 5 6 7 -> 7<br/>
**Incoming 0**<br/>
0      -> 0<br/>
1 3     -> 3<br/>
1 3 5   -> 5<br/>
1 3 5 6 -> 6<br/>
1 3 5 6 7 -> 7<br/>
**Incoming 1**<br/>
0       -> 0<br/>
0 1     -> 1<br/>
1 3 5   -> 5<br/>
1 3 5 6 -> 6<br/>
1 3 5 6 7 -> 7<br/>
**Incoming 2**<br/>
0       -> 0<br/>
0 1     -> 1<br/>
0 1 2   -> 2<br/>
1 3 5 6 -> 6</br>
1 3 5 6 7 -> 7<br/>
**Incoming 3**<br/>
0       -> 0<br/>
0 1     -> 1<br/>
0 1 2   -> 2<br/>
0 1 2 3 -> 3<br/>
1 3 5 6 7 -> 7<br/>
We use binary search to decide the location where we should update the incoming value.

**Algorithm code:**

```
public int lengthOfLIS(int[] nums) {
    int[] tails = new int[nums.length];
    int size = 0;
    for (int x : nums) {
        int i = 0, j = size;
        while (i != j) {
            int m = (i + j) / 2;
            if (tails[m] < x)
                i = m + 1;
            else
                j = m;
        }
        tails[i] = x;
        if (i == size) ++size;
    }
    return size;
}
```
