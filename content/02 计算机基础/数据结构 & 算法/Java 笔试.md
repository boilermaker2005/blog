# 集合操作

# Queue

``` java
static class Node {
	int good = 0;
	int bad = 0;

	Node(int good, int bad) {
		this.good = good;
		this.bad = bad;
	}
}

// 要求获取 k 个 good 之和的最大值，同时希望 bad 之和最小
// good 从堆顶降序
// bad 从堆顶升序
// 此处无需纠结原理，只要记住方法参数与 Integer.compare 相反则为降序，相同则为升序
Queue<Node> queue = new PriorityQueue<>((a, b) -> {
	int result = Integer.compare(b.good, a.good);
	return result != 0 ? result : Integer.compare(a.bad, b.bad);
});
```

# 数学