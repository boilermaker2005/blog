# 01 背包

- 状态表示：`dp[i][j]` = 
	- 从 `vw[0, i]` 内选择物品，且体积不超过 `j`，能装的 `w` 最大值。

- 状态转移方程：`dp[i][j] = Math.max(dp[i - 1][j - v] + w, dp[i - 1][j])`

``` java
/**
 * 01 背包
 * 
 * @param V  背包容量
 * @param n  物品总数
 * @param vw vw[i][0],vw[i][1] 描述第 i+1 个物品的 vi,wi
 * @return 最多能装多大重量的物品
 */
public int knapsack(int V, int n, int[][] vw) {
	// dp[i][j] -> 0 ~ i 内体积不超过 j 的 w 最大值
	int[][] dp = new int[n + 1][V + 1];

	for (int i = 1; i <= n; i++) {
		for (int j = 1; j <= V; j++) {
			int v = vw[i - 1][0], w = vw[i - 1][1];
			if (j >= v) { // 如果该物品体积已经大于容量，只能不选该物品
				// 选该物品则 dp[i][j] = dp[i - 1][j - v] + w
				// 不选该物品则 dp[i][j] = dp[i - 1][j]
				dp[i][j] = Math.max(dp[i - 1][j - v] + w, dp[i - 1][j]);
			} else {
				dp[i][j] = dp[i - 1][j];
			}
		}
	}

	return dp[n][V];
```