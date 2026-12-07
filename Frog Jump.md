## 01. Frog Jump

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/geek-jump/1)

### Problem Description

**Task:** Given an integer array height[] where height[i] represents the height of the i-th stair, a frog starts from the first stair and wants to reach the last stair.
From any stair i, the frog has two options: it can either jump to the (i+1)th stair or the (i+2)th stair. The cost of a jump is the absolute difference in height between the two stairs.
Determine the minimum total cost required for the frog to reach the last stair.

#### Examples

##### Example 1

- **Input:**
```text
heights[] = [20, 30, 40, 20]Output: 20Explanation: Minimum cost is incurred when the frog jumps from stair 0 to 1 then 1 to 3:jump from stair 0 to 1: cost = |30 - 20| = 10jump from stair 1 to 3: cost = |20 - 30| = 10Total Cost = 10 + 10 = 20
```

##### Example 2

- **Input:**
```text
heights[] = [30, 20, 50, 10, 40]Output: 30Explanation: Minimum cost will be incurred when frog jumps from stair 0 to 2 then 2 to 4:jump from stair 0 to 2: cost = |50 - 30| = 20jump from stair 2 to 4: cost = |40 - 50| = 10Total Cost = 20 + 10 = 30
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (C)

- **Submitted:** 2026-12-07 08:34:45
- **Status:** Correct
- **Marks:** 0

```c
#include <limits.h>
#include <stdlib.h>

int rec(int height[], int n, int index, int dp[]) {
    if(index == 0) return 0;
    if(index == 1) return abs(height[index] - height[index-1]);

    if(dp[index] != -1) return dp[index];

    int left = rec(height,n,index-1,dp) + abs(height[index] - height[index-1]);
    int right = rec(height,n,index-2,dp) + abs(height[index] - height[index-2]);

    return dp[index] = (left < right) ? left : right;
}

int minCost(int height[], int n) {
    int dp[n];

    for (int i = 0; i < n; i++) {
        dp[i] = -1;
    }

    return rec(height, n, n - 1, dp);
}
```

#### Solution 2 (C)

- **Submitted:** 2026-12-07 08:33:24
- **Status:** Correct
- **Marks:** 0

```c
#include <limits.h>
#include <stdlib.h>

int rec(int height[], int n, int index, int dp[]) {
    if(index == 0) return 0;
    if(index == 1) return abs(height[index] - height[index-1]);

    if(dp[index] != -1) return dp[index];

    int left = rec(height,n,index-1,dp) + abs(height[index] - height[index-1]);
    int right = rec(height,n,index-2,dp) + abs(height[index] - height[index-2]);

    return dp[index] = (left < right) ? left : right;
}

int minCost(int height[], int n) {
    int dp[n];

    for (int i = 0; i < n; i++) {
        dp[i] = -1;
    }

    return rec(height, n, n - 1, dp);
}
```

#### Solution 3 (C)

- **Submitted:** 2026-12-07 08:31:15
- **Status:** Correct
- **Marks:** 4

```c
#include <limits.h>
#include <stdlib.h>

int rec(int height[], int n, int index, int dp[]) {
    if (index == 0) return 0;

    if (dp[index] != -1) return dp[index];

    int left = rec(height, n, index - 1, dp)
               + abs(height[index] - height[index - 1]);

    int right = INT_MAX;

    if (index > 1) {
        right = rec(height, n, index - 2, dp)
                + abs(height[index] - height[index - 2]);
    }

    return dp[index] = (left < right) ? left : right;
}

int minCost(int height[], int n) {
    int dp[n];

    for (int i = 0; i < n; i++) {
        dp[i] = -1;
    }

    return rec(height, n, n - 1, dp);
}
```

*Generated on: 12/7/2026, 8:35:11 AM*