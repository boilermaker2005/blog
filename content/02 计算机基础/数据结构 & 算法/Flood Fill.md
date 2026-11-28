此类问题需要我们搜索出一个矩阵中具有指定特征的连通区。

![[Pasted image 20261102203714.png|431]]

例如上图中，题目需要搜索出值为 1 的连通区中最大的那个。

经观察，我们发现，如果一个区域是连通的，那么对于该区域的任一个坐标，在其上下左右四个方向至少有一个坐标的值与之相同。

解决该题的思路便是暴力探测：循环遍历矩阵中的所有节点，遍历到 1 时说明探测到了目标。然后立即 DFS / BFS 搜索出完整区域。

DFS 代码示例：

``` java
class Solution {
    int[][] grid;
    int rows;
    int columns;
    int area;
 
    public int maxAreaOfIsland(int[][] grid) {
        this.grid = grid;
        rows = grid.length;
        columns = grid[0].length;
 
        int maxArea = 0;
 
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < columns; j++) {
                if (grid[i][j] == 1) {
                    dfs(i, j);
                    maxArea = Math.max(maxArea, area);
                    area = 0;
                }
            }
        }
 
        return maxArea;
    }
 
    private void dfs(int r, int c) {
        if (r < 0 || r >= rows || c < 0 || c >= columns
                || grid[r][c] != 1) {
            return;
        }
 
        grid[r][c] = 2;
        area++;
 
        dfs(r - 1, c);
        dfs(r + 1, c);
        dfs(r, c - 1);
        dfs(r, c + 1);
    }
}
```