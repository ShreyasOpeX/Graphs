# 00 — Graph Fundamentals (Java)

Read this chapter first if you are new to graphs. It builds the vocabulary, representation and traversal intuition used throughout the [pattern revision guide](GRAPH_REVISION_GUIDE.md). The goal is not to memorize definitions: it is to be able to turn a problem into states and transitions, then choose the right algorithm.

## 1. Vocabulary with one small graph

Use this undirected graph throughout the first examples. Vertices are numbered 0 through 4.

```text
    0
   / \
  1   2     4 (isolated)
   \ /
    3
```

Edges: (0,1), (0,2), (1,3), (2,3).

| Term | Meaning | Example |
|---|---|---|
| Vertex (node) | An individual entity/state | 0, 1, 2, 3, 4 |
| Edge | A relationship or legal transition | 0 — 1 |
| Degree | Number of incident edges in an undirected graph | degree(0) = 2; degree(4) = 0 |
| Path | Sequence of vertices connected by edges; in a simple path, no vertex repeats | 0 → 1 → 3 |
| Cycle | A closed path that returns to its start, with no repeated internal vertices | 0 → 1 → 3 → 2 → 0 |
| Connected component | A maximal set of vertices mutually reachable in an undirected graph | {0,1,2,3} and {4} |

A path's length in an unweighted graph is its **number of edges**, not its number of vertices: the path 0 → 1 → 3 has length 2. A walk can repeat vertices; a simple path cannot. A self-loop is a cycle of length 1 if the graph permits self-loops.

Let V be the number of vertices and E the number of edges. Here V = 5, E = 4. In an undirected graph, the sum of degrees is 2E because each edge contributes to both endpoints (a self-loop contributes twice).

**Important:** an isolated vertex is still a connected component. A traversal from 0 cannot reach 4.

## 2. Classify the graph before choosing an algorithm

### Directed vs undirected

```text
Undirected:  0 --- 1 --- 2
Directed:    0 --> 1 --> 2
```

In the undirected case you may follow an edge in either direction. In the directed case, 2 is reachable from 0, but 0 is not reachable from 2. An edge u → v contributes one to the outdegree of u and one to the indegree of v.

When constructing adjacency lists:
- Directed: add v to graph[u].
- Undirected: add v to graph[u] **and** u to graph[v].

For directed connectivity, distinguish weak connectivity (ignore edge direction) from strong connectivity (mutual directed reachability). Ordinary undirected component counting is not a strongly connected components algorithm.

### Weighted vs unweighted

```text
Unweighted: A ---- B
Weighted:   A --7-- B
```

In an unweighted shortest-path problem, every edge usually costs 1. A weight is a cost, time, distance or other value assigned to an edge. A legal move and the cost of that move are separate concerns: a rule can forbid an edge without assigning any weight.

### Cyclic vs acyclic; trees

```text
Cycle:               Directed acyclic graph (DAG):
  0 --- 1                 0
  |     |                / \
  3 --- 2               v   v
                        1   2
                         \ /
                          v
                          3

Tree:                Forest (two trees):
    0                    0
   / \                   |
  1   2                  1      2 --- 3
  |
  3
```

- A cyclic graph contains a cycle; an acyclic graph does not.
- A DAG is a **directed acyclic graph**, useful for dependencies and graph DP.
- A tree is a connected, acyclic undirected graph. For a nonempty tree, E = V - 1; every pair of vertices has exactly one simple path.
- A forest is an acyclic undirected graph that may be disconnected.
- For a finite, nonempty undirected graph, connectivity plus E = V - 1 is sufficient to establish that it is a tree. A graph with E = V - 1 alone need not be connected.

These classifications are independent: a graph can be directed, weighted and cyclic at the same time.

## 3. Three representations of the same graph

All three representations below describe the graph from section 1, including isolated vertex 4. Use zero-based vertex labels unless the question specifies otherwise.

### Adjacency list

For each vertex, store its neighbors. An undirected edge appears at both endpoints.

```text
0: [1, 2]       0 --- 1
1: [0, 3]       |     |
2: [0, 3]       2 --- 3      4
3: [1, 2]
4: []
```

```java
int n = 5;
int[][] edges = {{0,1}, {0,2}, {1,3}, {2,3}};

List<List<Integer>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) graph.add(new ArrayList<>());

for (int[] edge : edges) {
    int u = edge[0], v = edge[1];
    graph.get(u).add(v);
    graph.get(v).add(u); // omit this for directed edges
}
```

For weighted edges, use an edge record or an int array containing the neighbor and weight instead of a bare integer.

### Adjacency matrix

A 1 indicates an edge; a 0 indicates no edge for this unweighted graph. The undirected matrix is symmetric.

```text
       0 1 2 3 4
    0 [0 1 1 0 0]
    1 [1 0 0 1 0]
    2 [1 0 0 1 0]
    3 [0 1 1 0 0]
    4 [0 0 0 0 0]
```

```java
int[][] matrix = new int[n][n];
for (int[] edge : edges) {
    matrix[edge[0]][edge[1]] = 1;
    matrix[edge[1]][edge[0]] = 1; // undirected
}
```

To store weighted graphs, distinguish absent edges explicitly: a zero weight could be a valid edge.

### Edge list

```text
V = 5
(0, 1), (0, 2), (1, 3), (2, 3)
```

```java
int[][] edgeList = {{0,1}, {0,2}, {1,3}, {2,3}};
// Weighted edges can be stored as {u, v, weight}.
```

Isolated vertices don't appear in the edge list, so retain the vertex count separately.

| Representation | Storage | Test whether u → v exists | Iterate neighbors of u |
|---|---|---|---|
| Adjacency list | O(V + E) | O(degree(u)) for a plain list | O(degree(u)) |
| Adjacency matrix | O(V²) | O(1) | O(V) |
| Edge list | O(E), plus vertex metadata | O(E) | O(E) without indexing |

For directed lists, use outdegree in the table. An undirected adjacency list contains 2E entries, still O(V + E). Lists are generally the default for sparse traversal; matrices are convenient for dense graphs or when the input is already a matrix; edge lists are natural for processing edges one by one (e.g. DSU).

## 4. Java tools you need before traversal

All Java examples assume `import java.util.*;`.

| Tool | Rule | Typical Java operations | Common graph use |
|---|---|---|---|
| Queue | FIFO: first in, first out | offer, poll, peek | BFS, Kahn |
| Stack | LIFO: last in, first out | push, pop, peek | Iterative DFS |
| Deque | Insert/remove at either end | addFirst, addLast, pollFirst, pollLast | 0-1 BFS; stack or queue |
| Priority queue | Removes smallest priority first by default | offer, poll, peek | Dijkstra |
| Recursion | A function calls itself; the caller waits until it returns | base condition; recursive call; return | DFS, graph DP |

```java
Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10); queue.offer(20);
int first = queue.poll(); // 10

Deque<Integer> stack = new ArrayDeque<>();
stack.push(10); stack.push(20);
int top = stack.pop(); // 20

Deque<Integer> deque = new ArrayDeque<>();
deque.addLast(10); deque.addFirst(5);
int front = deque.pollFirst(); // 5

PriorityQueue<int[]> pq =
    new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
pq.offer(new int[]{0, 10}); // {node, distance}
pq.offer(new int[]{1, 3});
int[] closest = pq.poll(); // {1, 3}
```

A Java PriorityQueue does not keep its entire iteration order sorted; only the head is guaranteed to be the minimum under its comparator. Queue/deque operations at either end are amortized O(1) for ArrayDeque; heap insertion/removal is O(log H) for heap size H.

A visited structure remembers discovered nodes: `boolean[]` is suitable for dense integer IDs; `HashSet` works for sparse IDs or immutable object states. With Java arrays, `boolean[]` defaults to false. When DFS recurses, each call occupies a stack frame and resumes where it left off when its child returns. Deep recursive traversals can overflow Java's call stack; use an explicit stack when needed.

## 5. BFS from first principles

**Breadth-first search** explores all nodes at distance 1 before distance 2, and so on. The FIFO queue makes the order natural.

Use the graph from section 1, start at 0, and visit neighbors in ascending order. Mark visited as soon as a vertex is enqueued. This prevents two parents (1 and 2) from both queueing vertex 3.

```java
static void bfs(int start, List<List<Integer>> graph, boolean[] visited) {
    Queue<Integer> q = new ArrayDeque<>();
    visited[start] = true;
    q.offer(start);

    while (!q.isEmpty()) {
        int node = q.poll();
        // Process node here.
        for (int next : graph.get(node)) {
            if (!visited[next]) {
                visited[next] = true;
                q.offer(next);
            }
        }
    }
}
```

### Dry run (front of queue on the left)

| Step | Action | Queue after action | Visited set | Processed order |
|---|---|---|---|---|
| 0 | Enqueue 0 | [0] | {0} | [] |
| 1 | Poll 0; enqueue 1,2 | [1,2] | {0,1,2} | [0] |
| 2 | Poll 1; enqueue 3 | [2,3] | {0,1,2,3} | [0,1] |
| 3 | Poll 2; 3 already discovered | [3] | {0,1,2,3} | [0,1,2] |
| 4 | Poll 3; both neighbors visited | [] | {0,1,2,3} | [0,1,2,3] |

Distances from 0: [0,1,1,2,-1], where -1 means unreachable.

The queue never contains an undiscovered node; each enqueued vertex is marked visited immediately. To count BFS levels, capture the current queue size before processing it, so newly enqueued nodes belong to the next level.

## 6. DFS from first principles

**Depth-first search** follows one branch as deeply as possible, then backtracks to explore other branches. Recursion supplies the stack implicitly.

```java
static void dfs(int node, List<List<Integer>> graph, boolean[] visited) {
    visited[node] = true;
    // Process node here.
    for (int next : graph.get(node)) {
        if (!visited[next]) {
            dfs(next, graph, visited);
        }
    }
}
```

### Dry run (call stack bottom to top, same graph and neighbor order)

| Step | Action | Active call stack | Visited set |
|---|---|---|---|
| 0 | Before starting | [] | {} |
| 1 | Enter dfs(0) | [0] | {0} |
| 2 | Enter dfs(1); skip its visited neighbor 0 | [0,1] | {0,1} |
| 3 | Enter dfs(3); skip 1 | [0,1,3] | {0,1,3} |
| 4 | Enter dfs(2); neighbors 0 and 3 already visited | [0,1,3,2] | {0,1,2,3} |
| 5 | Return from dfs(2) | [0,1,3] | {0,1,2,3} |
| 6 | Return from dfs(3) | [0,1] | {0,1,2,3} |
| 7 | Return from dfs(1) | [0] | {0,1,2,3} |
| 8 | Skip 2; return from dfs(0) | [] | {0,1,2,3} |

Discovery order: 0,1,3,2. Visited remains true even after backtracking — leaving the active call stack does not mean the node was never visited. Directed-cycle detection later distinguishes the active stack from completed vertices.

### Explicit stack version

```java
static void iterativeDfs(int start, List<List<Integer>> graph, boolean[] visited) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);
    while (!stack.isEmpty()) {
        int u = stack.pop();
        if (visited[u]) continue;
        visited[u] = true;
        // Reverse the insertion order if you want ascending-neighbor DFS.
        List<Integer> neighbors = graph.get(u);
        for (int i = neighbors.size() - 1; i >= 0; i--) {
            int v = neighbors.get(i);
            if (!visited[v]) stack.push(v);
        }
    }
}
```

This version marks on pop and may push duplicates; skip them when popped. The recursive version uses O(V) auxiliary stack space, while this explicit-stack variant can use O(E + V) pending entries in the worst case.

### Disconnected graphs

One start cannot explore an unrelated component. Start a traversal from each vertex that remains unvisited, sharing the same visited array.

```java
boolean[] visited = new boolean[graph.size()];
int components = 0;
for (int i = 0; i < graph.size(); i++) {
    if (!visited[i]) {
        components++;
        dfs(i, graph, visited); // bfs also works for undirected components
    }
}
```

In our example the first call reaches {0,1,2,3}; the second starts at 4. Answer: 2 components. With adjacency lists BFS/recursive DFS run in O(V + E) time and O(V) auxiliary space. With an adjacency matrix, scanning an entire row for every vertex costs O(V²) time.

## 7. Why BFS gives shortest paths (and when it does not)

A FIFO queue processes distances in nondecreasing **number of edges**: every node discovered from a distance-d node is a candidate at distance d + 1. Because all previous layers have already been discovered, the first discovery of a vertex gives its minimum edge count.

For equal positive edge costs c, total cost is c × number of edges, so the minimum-edge path is also a minimum-cost path.

```text
Equal costs (1):          Unequal costs:
A --1--> B                A --10--> B
 \                        \
  1                        1
   v                        v
   C --1--> B               C --1--> B
```

On the right, BFS picks the one-edge A → B path, but its cost is 10; A → C → B uses two edges and costs 2. So ordinary BFS minimizes hops, not arbitrary weights. If every edge costs zero, all reachable paths tie in cost.

| Edge costs | Correct algorithm for minimum cost |
|---|---|
| All 1 (or the same positive constant) | BFS |
| Only 0 and 1 | 0-1 BFS |
| Arbitrary non-negative weights | Dijkstra |
| Negative weights | Requires a suitable different method; postponed topics are listed below |

Multiple starting points at the same time lead to multi-source BFS. If the number of resources used or items collected changes future choices, augment the state before selecting a traversal.

## 8. Before moving on

- [ ] I can translate a small graph into all three representations and back.
- [ ] I know why the undirected graph needs both adjacency entries.
- [ ] I can hand-simulate BFS and DFS, including an isolated node.
- [ ] I can explain queue versus stack, and why a heap is different.
- [ ] I know why BFS is not a general weighted shortest-path algorithm.
- [ ] I can identify the state, valid transitions, target and cost in a new problem.

Next: [Graph pattern revision guide](GRAPH_REVISION_GUIDE.md). Start with the decision tree and the DFS/BFS sections, then work through cycles, DSU, coloring, dependencies, shortest-path families, grids and DAG DP.

Bellman-Ford, Floyd-Warshall, Kruskal and Prim are later advanced additions. None is a prerequisite for this fundamentals layer.
