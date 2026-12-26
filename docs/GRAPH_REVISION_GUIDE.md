# Graphs — Pattern-Based DSA Revision Guide (Java)

> New to graphs? Read [00 — Graph Fundamentals](00-GRAPH_FUNDAMENTALS.md) first, then return here.

> Revision-first notes: recognize the pattern, initialize the right state, reuse the template, and know exactly what changes per question. No graph-definition chapter. Code is Java-first. Templates are starting points; adapt signatures and state to the problem constraints.

## Contents

1. [Decision tree](#1-decision-tree)
2. [Graph representation](#2-graph-representation)
3. [DFS and connected components](#3-dfs-and-connected-components)
4. [BFS and unweighted shortest path](#4-bfs-and-unweighted-shortest-path)
5. [Implicit / state-space graphs](#5-implicit--state-space-graphs)
6. [Undirected cycle detection](#6-undirected-cycle-detection)
7. [DSU / Union-Find](#7-dsu--union-find)
8. [Bipartite / 2-coloring](#8-bipartite--2-coloring)
9. [Directed cycle detection: 3-state DFS](#9-directed-cycle-detection-3-state-dfs)
10. [Topological sort: Kahn's algorithm](#10-topological-sort-kahns-algorithm)
11. [Multi-source BFS](#11-multi-source-bfs)
12. [0-1 BFS](#12-0-1-bfs)
13. [State-augmented BFS](#13-state-augmented-bfs)
14. [Bitmask BFS](#14-bitmask-bfs)
15. [Grid as a graph](#15-grid-as-a-graph)
16. [Graph DP: DFS + memoization](#16-graph-dp-dfs--memoization)
17. [Dijkstra](#17-dijkstra)
18. [State + Dijkstra / bounded-stop shortest path](#18-state--dijkstra--bounded-stop-shortest-path)
19. [Bus Routes — LC 815](#19-bus-routes--lc-815)
20. [Common initialization recipes](#20-common-initialization-recipes)
21. [Complexity reference](#21-complexity-reference)
22. [Common mistakes and interview traps](#22-common-mistakes-and-interview-traps)
23. [LeetCode revision checklist](#23-leetcode-revision-checklist)

---

## 1. Decision tree

```text
Start by asking: WHAT is a state, WHAT are the transitions, WHAT am I optimizing?

Explore / reachability / components
  -> DFS or BFS

Shortest path
  -> Equal edge costs / minimum number of moves -> BFS
  -> Every edge weight is 0 or 1              -> 0-1 BFS
  -> Arbitrary non-negative weights            -> Dijkstra
  -> Negative edge weights                     -> Bellman-Ford (not covered in this sprint)

Many starting points, nearest source / simultaneous spread
  -> Multi-source BFS

Does position alone fail to describe future possibilities?
  -> Add the missing resource/status to the state -> State BFS
  -> State is a subset of collected/visited items -> Bitmask BFS

Undirected cycle / incremental connectivity
  -> Static graph: DFS/BFS
  -> Incremental edge additions: DSU

Directed cycle
  -> 3-state DFS

Two groups with every edge crossing groups
  -> Bipartite / 2-coloring

Prerequisites / dependency ordering
  -> Topological sort (Kahn or DFS)

DAG + longest / minimum / number of ways
  -> Graph DP (DFS + memoization or topological DP)

Grid
  -> Cell = node; valid move = edge; then apply the same decisions above
```

### 10-second recognition table

| Clue in statement | Pattern |
|---|---|
| Can reach / explore / connected regions | DFS/BFS |
| Minimum number of moves, equal-cost edges | BFS |
| Nearest source / simultaneous spread | Multi-source BFS |
| Edge cost is only 0 or 1; minimum changes/reversals | 0-1 BFS |
| Weighted shortest path, all weights non-negative | Dijkstra |
| K walls / coupon / power / color / stops changes future choices | State-augmented search |
| Collect all keys / visit all nodes / track subset | Bitmask BFS |
| Add edges and query connectivity | DSU |
| Undirected cycle | DFS/BFS or DSU |
| Directed cycle | 3-state DFS |
| Two groups / opposite colors / odd cycle | Bipartite |
| Prerequisites / valid order | Topological sort |
| DAG + max/min/count paths | Graph DP |

**Crucial distinction:** different future possibilities => different state. Different cost for a transition => edge weight. Do not add a state dimension just because an edge has a different cost.

---

## 2. Graph representation

### Unweighted directed adjacency list

```java
List<Integer>[] graph = new ArrayList[n];
for (int i = 0; i < n; i++) {
    graph[i] = new ArrayList<>();
}
for (int[] edge : edges) {
    int u = edge[0], v = edge[1];
    graph[u].add(v);              // u -> v
}
```

### Unweighted undirected adjacency list

```java
List<Integer>[] graph = new ArrayList[n];
for (int i = 0; i < n; i++) {
    graph[i] = new ArrayList<>();
}
for (int[] edge : edges) {
    int u = edge[0], v = edge[1];
    graph[u].add(v);
    graph[v].add(u);              // add both directions
}
```

### Weighted adjacency list

Store each edge as `{neighbor, weight}`.

```java
List<int[]>[] graph = new ArrayList[n];
for (int i = 0; i < n; i++) {
    graph[i] = new ArrayList<>();
}
for (int[] edge : edges) {
    int u = edge[0], v = edge[1], w = edge[2];
    graph[u].add(new int[]{v, w});
    // For an undirected graph, also add:
    // graph[v].add(new int[]{u, w});
}
```

**Change per problem:** direction (one insertion vs two), weight, node labels/indexing, and any filters on whether an edge exists.

---

## 3. DFS and connected components

### Recognition
Reachability, explore all reachable nodes, count components, flood-fill a region, or process every node in a connected component.

### Template

```java
void dfs(int node, List<Integer>[] graph, boolean[] visited) {
    visited[node] = true;

    // CHANGE: process node / update answer

    for (int next : graph[node]) {
        // CHANGE: add a condition here if some transitions are invalid
        if (!visited[next]) {
            dfs(next, graph, visited);
        }
    }
}
```

### Disconnected graph / components initialization

```java
boolean[] visited = new boolean[n];
int components = 0;

for (int i = 0; i < n; i++) {
    if (!visited[i]) {
        components++;
        dfs(i, graph, visited);
    }
}
```

### What changes?
- Reachability: stop once target is found, or return a boolean.
- Count/maximum component size: update a counter during traversal.
- Grid flood fill: replace graph neighbors with valid grid neighbors; update cell/color.
- Cycle detection: carry parent for undirected graphs, or use 3-state DFS for directed graphs.
- Number of provinces: iterate through every unvisited node (often input is an adjacency matrix).

**Complexity:** `O(V + E)` time, `O(V)` auxiliary space (excluding graph storage). Recursive DFS can overflow the Java stack on very deep graphs; iterative DFS is an option.

### Diagram and dry run: connected components

```text
0 --- 1 --- 2     3 --- 4     5
```

Scan vertices in ascending order and neighbors in ascending order. Initially all are unvisited.

| Outer-loop action | DFS discovery order | Visited set after DFS | Components |
|---|---|---|---:|
| Start at 0 | 0,1,2 | {0,1,2} | 1 |
| Skip 1,2 | — | {0,1,2} | 1 |
| Start at 3 | 3,4 | {0,1,2,3,4} | 2 |
| Skip 4; start at 5 | 5 | {0,1,2,3,4,5} | 3 |

The isolated vertex 5 is its own component. For the detailed call-stack trace, see [fundamentals: DFS](00-GRAPH_FUNDAMENTALS.md#6-dfs-from-first-principles).

---

## 4. BFS and unweighted shortest path

### Recognition
Minimum number of edges/moves when each transition costs the same.

### Reachability template

```java
Queue<Integer> queue = new ArrayDeque<>();
boolean[] visited = new boolean[n];

queue.offer(source);
visited[source] = true; // mark when ENQUEUING

while (!queue.isEmpty()) {
    int node = queue.poll();

    // CHANGE: target check / process node

    for (int next : graph[node]) {
        if (!visited[next]) {
            // CHANGE: optional transition-validity condition
            visited[next] = true;
            queue.offer(next);
        }
    }
}
```

### Shortest distances

```java
int[] dist = new int[n];
Arrays.fill(dist, -1);
Queue<Integer> queue = new ArrayDeque<>();

dist[source] = 0;
queue.offer(source);

while (!queue.isEmpty()) {
    int node = queue.poll();

    for (int next : graph[node]) {
        if (dist[next] == -1) {
            dist[next] = dist[node] + 1;
            queue.offer(next);
        }
    }
}
```

### Level-by-level BFS
Use when the answer is measured in steps/rounds, such as a spread that happens simultaneously.

```java
int steps = 0;
while (!queue.isEmpty()) {
    int size = queue.size(); // freeze the current level
    while (size-- > 0) {
        int node = queue.poll();
        // process current node and enqueue next-level states
    }
    steps++;
}
```

**Initialization rule:** mark visited when enqueuing, not when dequeuing, to avoid duplicate queue entries.

**Changes:** target predicate, neighbor generation, visited representation, and what each BFS level means. For plain unweighted shortest path, first discovery gives the minimum distance.

### Diagram and dry run: shortest distance

```text
    0
   / \
  1   2
   \ /
    3
```

Start at 0, process neighbors in ascending order, and mark on enqueue. Distances are indexed by node.

| Step | Poll | Queue after processing | dist[0..3] |
|---|---:|---|---|
| Initialize | — | [0] | [0,-1,-1,-1] |
| 1 | 0 | [1,2] | [0,1,1,-1] |
| 2 | 1 | [2,3] | [0,1,1,2] |
| 3 | 2 | [3] | [0,1,1,2] |
| 4 | 3 | [] | [0,1,1,2] |

Answer to minimum moves from 0 to 3: 2. If you need shortest distances, the distance array doubles as visited. See [fundamentals: BFS](00-GRAPH_FUNDAMENTALS.md#5-bfs-from-first-principles) for the visited-set trace.

---

## 5. Implicit / state-space graphs

### Recognition
The problem doesn't provide an explicit graph. States are configurations, words, indices, strings, or positions; valid operations create transitions.

Examples: Open the Lock, Word Ladder, Jump Game III.

### Generic template

```java
Queue<State> queue = new ArrayDeque<>();
Set<State> visited = new HashSet<>();

queue.offer(start);
visited.add(start);
int steps = 0;

while (!queue.isEmpty()) {
    int size = queue.size();

    while (size-- > 0) {
        State current = queue.poll();

        if (isTarget(current)) return steps;

        for (State next : getNeighbors(current)) {
            if (visited.add(next)) { // true only on first insertion
                queue.offer(next);
            }
        }
    }
    steps++;
}
return -1;
```

Here `State` is a placeholder, not a Java built-in type. Replace it with the actual representation (e.g. String or int), and implement `getNeighbors`.

### What changes?
1. State representation.
2. Target condition.
3. Transition generator.
4. Invalid/dead states (e.g. deadends in Open Lock).
5. Whether the answer is BFS steps or just reachability (DFS may suffice).

### Diagram and dry run: Open Lock (implicit neighbors)

```text
                              "0000"
        /       |       |       |       ...       \
     "1000"  "9000"  "0100"  "0900"              "0009"
```

States are digit strings; each single-wheel ±1 rotation (with wraparound 0 ↔ 9) is an edge. For target "0002" and no deadends:

| BFS level | Relevant states/actions | Moves |
|---|---|---:|
| 0 | Queue starts with "0000"; mark visited | 0 |
| 1 | Generate 8 distinct one-rotation states, including "0001" | 1 |
| 2 | Expanding "0001" can generate "0002"; when popped, the target is found | 2 |

Other states in level 2 may be processed first; that does not change the result. Java's String is immutable: copy to a char array, change one position, then create a new String. Reject deadends before enqueueing and reject a blocked start. No explicit adjacency list is necessary.

---

## 6. Undirected cycle detection

### DFS with parent

```java
boolean hasCycle(int node, int parent,
                List<Integer>[] graph, boolean[] visited) {
    visited[node] = true;

    for (int next : graph[node]) {
        if (!visited[next]) {
            if (hasCycle(next, node, graph, visited)) return true;
        } else if (next != parent) {
            return true; // visited neighbor other than parent
        }
    }
    return false;
}
```

Run it from every unvisited node if the graph can be disconnected.

### What changes?
- For a tree check: graph must be connected and acyclic; commonly also verify edge count `E = V - 1`.
- For a simple undirected graph, parent-based DFS works. Be careful with multigraphs/parallel edges; edge IDs may be needed to distinguish the exact parent edge.
- For incremental undirected edges, DSU is often simpler.
- **Do not use this parent rule for directed cycle detection.**

Example: [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/) is especially natural with DSU.

### Diagram and dry run: parent-based cycle detection

```text
0 --- 1
 \   /
   2
```

DFS starts at 0; assume 1 is its first neighbor.

| DFS event | Parent | Previously visited? | Decision |
|---|---:|---|---|
| Enter 0 | -1 | No | Mark visited |
| Enter 1 from 0 | 0 | No | Mark visited |
| Inspect 0 from 1 | 0 | Yes | Ignore the edge to parent |
| Enter 2 from 1 | 1 | No | Mark visited |
| Inspect 0 from 2 | 1 | Yes | Not the parent → cycle |

The path 0 → 1 → 2 → 0 closes the cycle. In a simple undirected graph, checking the parent prevents mistaking the reverse view of the same edge for a cycle. A BFS version stores (node, parent) in its queue and applies the same rule.

---

## 7. DSU / Union-Find

### Recognition
Incremental undirected connectivity, merging components, finding a redundant edge, or checking whether endpoints are already connected.

### Template: path compression + union by size

```java
class DSU {
    int[] parent, size;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        for (int i = 0; i < n; i++) {
            parent[i] = i;
            size[i] = 1;
        }
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false; // already connected

        if (size[ra] < size[rb]) {
            int temp = ra;
            ra = rb;
            rb = temp;
        }

        parent[rb] = ra;
        size[ra] += size[rb];
        return true;
    }
}
```

### Initialization / question-specific changes
- If nodes are labelled 1…n, allocate `n + 1` entries and initialize all of them.
- Redundant Connection: if `union(u, v)` returns false, that edge closes a cycle; return it.
- Count components: initialize `components = n`; decrement only when `union` returns true.
- Dynamic connectivity: answer each query using `find(a) == find(b)`.
- Path compression flattens paths during finds; union by size keeps trees shallow. Together operations are amortized `O(α(V))`, effectively constant for practical input sizes.

**Pitfalls:** always union roots, not arbitrary nodes; DSU ignores direction, so it does not detect directed cycles.

### Diagram and dry run: union by size + path compression

```text
Before union(1,2):     After union(1,2):
  0        2                 0
  |        |                / \
  1        3               1   2
                               |
                               3
```

Use nodes 0–3. On a size tie, keep the first root as parent; this matches the template. Start with four components.

| Operation | parent[0..3] afterward | Result | Components |
|---|---|---|---:|
| Initialize | [0,1,2,3] | All roots; sizes 1 each | 4 |
| union(0,1) | [0,0,2,3] | Merge; size[0] = 2 | 3 |
| union(2,3) | [0,0,2,2] | Merge; size[2] = 2 | 2 |
| union(1,2) | [0,0,0,2] | Roots 0 and 2 merge; size[0] = 4 | 1 |
| find(3) | [0,0,0,0] | Root 0; compress the path 3 → 2 → 0 | 1 |
| union(3,0) | [0,0,0,0] | False (already connected; a new undirected edge closes a cycle) | 1 |

Only root sizes are authoritative. Path compression makes future finds faster; union by size limits the height before compression. DSU tracks components, not mutual-friend recommendations or actual paths.

---

## 8. Bipartite / 2-coloring

### Recognition
Can vertices be split into two groups such that every edge connects opposite groups? Equivalent to checking whether the graph has an odd cycle.

### Template

```java
int[] color = new int[n];
Arrays.fill(color, -1); // -1 = uncolored; 0 and 1 = groups

for (int i = 0; i < n; i++) {
    if (color[i] == -1) {
        color[i] = 0;
        if (!colorDfs(i, graph, color)) return false;
    }
}
return true;
```

```java
boolean colorDfs(int node, List<Integer>[] graph, int[] color) {
    for (int next : graph[node]) {
        if (color[next] == -1) {
            color[next] = 1 - color[node];
            if (!colorDfs(next, graph, color)) return false;
        } else if (color[next] == color[node]) {
            return false;
        }
    }
    return true;
}
```

Can use BFS instead; the color rule is the same.

**Initialization matters:** outer loop over every vertex handles disconnected components. Self-loop immediately makes a graph non-bipartite.

Practice:
- [785. Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/)
- [886. Possible Bipartition](https://leetcode.com/problems/possible-bipartition/)

### Diagram and dry run: two-color check

```text
  0(0) --- 1(1)
    |        |
  3(1) --- 2(0)
```

Color 0 with group 0 and use BFS (the DFS template assigns the same opposite-color constraint). Initially all colors are -1.

| Process | Newly colored vertices | color[0..3] |
|---|---|---|
| Seed 0 | 0 → 0 | [0,-1,-1,-1] |
| 0 | 1 → 1, 3 → 1 | [0,1,-1,1] |
| 1 | 2 → 0 | [0,1,0,1] |
| 3 | None; 2 already has opposite color | [0,1,0,1] |
| 2 | None | [0,1,0,1] |

The square is bipartite. Add edge 1—3 and we get an odd cycle; those two vertices cannot have the same color across that edge. Return false on any such conflict. Restart coloring in every uncolored component, even if the first component passed.

---

## 9. Directed cycle detection: 3-state DFS

### State meanings
- `0`: unvisited
- `1`: currently in recursion stack / active path
- `2`: completely processed

### Template

```java
boolean hasDirectedCycle(int node, List<Integer>[] graph, int[] state) {
    state[node] = 1;

    for (int next : graph[node]) {
        if (state[next] == 1) return true; // back edge to active path
        if (state[next] == 0 && hasDirectedCycle(next, graph, state)) {
            return true;
        }
    }

    state[node] = 2;
    return false;
}
```

Outer loop: for every node with `state[i] == 0`, call DFS; return true if any call finds a cycle.

**Why a boolean visited array is insufficient:** it cannot distinguish a node on the current recursion stack from a node whose DFS has already finished. State 1 means cycle when encountered; state 2 is safe to skip.

**Complexity:** `O(V + E)`.

### Diagram and dry run: active recursion versus completed node

```text
0 --> 1 --> 2
      ^     |
      |_____|
```

| DFS event | Active path | state[0..2] |
|---|---|---|
| Start | [] | [0,0,0] |
| Enter 0 | [0] | [1,0,0] |
| Enter 1 | [0,1] | [1,1,0] |
| Enter 2 | [0,1,2] | [1,1,1] |
| 2 sees 1 | [0,1,2] | [1,1,1] → cycle |

State 1 is an ancestor still awaiting the return of its child call. Because the cycle is found, the template returns early before marking these calls state 2.

Contrast with edges 0→1, 1→2, 0→2: explore 1 first, finish 2, finish 1, and return to 0. The state array is then [1,2,2]. The edge 0→2 reaches state 2, not an active ancestor, so it is safe to skip.

---

## 10. Topological sort: Kahn's algorithm

### Recognition
Prerequisites, dependencies, valid ordering. Only a DAG has a topological ordering.

### Template

```java
int[] indegree = new int[n];
for (int u = 0; u < n; u++) {
    for (int v : graph[u]) indegree[v]++;
}

Queue<Integer> queue = new ArrayDeque<>();
for (int i = 0; i < n; i++) {
    if (indegree[i] == 0) queue.offer(i);
}

List<Integer> order = new ArrayList<>();
while (!queue.isEmpty()) {
    int node = queue.poll();
    order.add(node);

    for (int next : graph[node]) {
        indegree[next]--;
        if (indegree[next] == 0) queue.offer(next);
    }
}

// If order.size() < n, a directed cycle exists.
```

### What changes per question?
- Can all courses/tasks be completed? `order.size() == n`.
- Return an ordering: return `order` (or convert to `int[]`).
- Lexicographically smallest valid order: use a `PriorityQueue<Integer>` for zero-indegree nodes.
- Need levels/parallel rounds: process queue by fixed `size = queue.size()` levels.
- Kahn's algorithm detects a cycle when fewer than V nodes are processed.

Practice:
- [207. Course Schedule](https://leetcode.com/problems/course-schedule/)
- [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)
- [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/)
- [1059. All Paths from Source Lead to Destination](https://leetcode.com/problems/all-paths-from-source-lead-to-destination/) (Premium)

### Diagram and dry run: Kahn's algorithm

```text
     0
    / \
   v   v
   1   2
    \ /
     v
     3
```

Edges: 0→1, 0→2, 1→3, 2→3. Initially indegree = [0,1,1,2].

| Step | Processed node | Remaining indegree[0..3] | Queue | Order |
|---|---|---|---|---|
| Start | — | [0,1,1,2] | [0] | [] |
| 1 | 0 | [0,0,0,2] | [1,2] | [0] |
| 2 | 1 | [0,0,0,1] | [2] | [0,1] |
| 3 | 2 | [0,0,0,0] | [3] | [0,1,2] |
| 4 | 3 | [0,0,0,0] | [] | [0,1,2,3] |

All four nodes processed → valid order. A second valid order is [0,2,1,3]. If a dependency cycle blocks a node, its remaining indegree never reaches zero; fewer than V vertices are processed. For Course Schedule input [course, prerequisite], build prerequisite → course.

---

## 11. Multi-source BFS

### Recognition
Find distance/time from the nearest of many sources, or model simultaneous spread. Put **all sources into the queue initially** with distance/level 0.

### Grid template

```java
Queue<int[]> queue = new ArrayDeque<>();
int[][] dist = new int[m][n];
for (int[] row : dist) Arrays.fill(row, -1);

for (int r = 0; r < m; r++) {
    for (int c = 0; c < n; c++) {
        if (isSource(r, c)) { // CHANGE: source predicate
            queue.offer(new int[]{r, c});
            dist[r][c] = 0;
        }
    }
}

int[] dr = {-1, 1, 0, 0};
int[] dc = {0, 0, -1, 1};

while (!queue.isEmpty()) {
    int[] cur = queue.poll();
    int r = cur[0], c = cur[1];

    for (int d = 0; d < 4; d++) {
        int nr = r + dr[d], nc = c + dc[d];
        if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
        if (dist[nr][nc] != -1) continue;
        if (!allowed(nr, nc)) continue; // CHANGE: cell eligibility

        dist[nr][nc] = dist[r][c] + 1;
        queue.offer(new int[]{nr, nc});
    }
}
```

### What changes?
- Source predicate (all rotten oranges, all zero cells, all land cells).
- Eligibility/transition condition.
- Whether you return distance per cell, maximum distance, elapsed minutes, or `-1` if a target cell remains unreachable.
- For Rotting Oranges, count fresh cells initially; decrement when a fresh cell first becomes rotten; if any remain, return `-1`. Avoid counting an extra minute when no fresh cells ever needed to rot.

Practice:
- [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
- [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
- [1162. As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/)

### Diagram and dry run: simultaneous spread

```text
Initial sources (S):  Layer distances:
S . .                 0 1 2
. . .                 1 2 1
. . S                 2 1 0
```

Use four-direction moves and initialize both source cells to distance zero.

| BFS layer | Cells discovered at this distance |
|---|---|
| 0 | (0,0), (2,2) |
| 1 | (1,0), (0,1), (1,2), (2,1) |
| 2 | (2,0), (1,1), (0,2) |

The center is reached from a nearest source in two moves. Both sources share the same initial queue; the first time a cell is reached, its distance is minimum from any source. In Rotting Oranges, count a minute only for a spread layer that rots at least one fresh orange (or use the maximum fresh-cell arrival distance).

---

## 12. 0-1 BFS

### Recognition
Shortest path where every edge cost is exactly 0 or 1. Use a deque: zero-cost relaxations go to the front, one-cost relaxations go to the back.

### Template

```java
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);
Deque<Integer> deque = new ArrayDeque<>();

dist[source] = 0;
deque.addFirst(source);

while (!deque.isEmpty()) {
    int node = deque.pollFirst();

    for (int[] edge : graph[node]) {
        int next = edge[0], weight = edge[1]; // weight MUST be 0 or 1
        int candidate = dist[node] + weight;

        if (candidate < dist[next]) {
            dist[next] = candidate;
            if (weight == 0) deque.addFirst(next);
            else deque.addLast(next);
        }
    }
}
```

### What changes?
The graph construction / weight calculation:
- Follow the cell arrow = 0; change direction = 1.
- Enter a free cell = 0; remove an obstacle = 1 (confirm the problem's cost definition).
- Original directed edge = 0; traversing the reverse direction = 1 for minimum edge reversals.
- Threshold X: edge value ≤ X costs 0, edge value > X costs 1; if feasibility is monotonic in X, combine with binary search on the answer.

Do **not** use level count for the answer: transitions have different costs. Use distance relaxation.

Practice:
- [1368. Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)
- [2290. Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/)

**Complexity:** `O(V + E)` for the standard 0-1 BFS approach.

### Diagram and dry run: 0-cost edges go first

```text
S --1--> A --1--> T
 \
  0
   v
   B --0--> A
```

Scan A then B as S's neighbors. Track the deque front on the left and distances in order (S,A,B,T).

| Pop | Relaxation | Deque afterward | Distances |
|---|---|---|---|
| — | Start with S | [S] | [0,∞,∞,∞] |
| S | A=1 to back; B=0 to front | [B,A] | [0,1,0,∞] |
| B | A improves from 1 to 0; add to front | [A,A] | [0,0,0,∞] |
| A | T=1 to back | [A,T] | [0,0,0,1] |
| A | No improvement | [T] | [0,0,0,1] |
| T | No outgoing edges | [] | [0,0,0,1] |

Minimum cost to T = 1. The deque can contain a duplicate node after a better path is found. The template stores nodes and reads the latest distance; strict relaxation prevents redundant updates. Do not use ordinary visited-on-enqueue, because A must be allowed to improve from 1 to 0.

---

## 13. State-augmented BFS

### Recognition
Ask: **Is the current position/node alone enough to determine what I can do next?** If a resource/status changes future possibilities, include it in the state.

Examples:
- `(index, powerUsed)`
- `(row, col, wallsBroken)`
- `(city, stopsUsed)`
- `(node, colorOfLastEdge)`
- `(position, teleportUsed)`

### Generic grid-with-resource template

```java
Queue<int[]> queue = new ArrayDeque<>(); // {r, c, resourceUsed}
boolean[][][] visited = new boolean[m][n][k + 1];

queue.offer(new int[]{sr, sc, 0});
visited[sr][sc][0] = true;

int steps = 0;
while (!queue.isEmpty()) {
    int size = queue.size();

    while (size-- > 0) {
        int[] cur = queue.poll();
        int r = cur[0], c = cur[1], used = cur[2];

        if (r == tr && c == tc) return steps;

        for (int d = 0; d < 4; d++) {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;

            int nextUsed = used;
            // CHANGE: update resource based on the destination/transition.
            // Example: if entering a wall, nextUsed = used + 1.

            if (nextUsed > k) continue;
            if (!allowed(nr, nc)) continue; // CHANGE: other constraints

            if (!visited[nr][nc][nextUsed]) {
                visited[nr][nc][nextUsed] = true;
                queue.offer(new int[]{nr, nc, nextUsed});
            }
        }
    }
    steps++;
}
return -1;
```

### What changes?
1. State dimensions and queue payload.
2. Initial resource/status.
3. How each transition changes the state.
4. Validity constraints.
5. Whether you need BFS (equal costs) or Dijkstra (weighted costs).

**Visited must include the full state.** Visiting `(r,c,0)` doesn't mean `(r,c,1)` is visited; they can have different future options.

Practice:
- [1129. Shortest Path with Alternating Colors](https://leetcode.com/problems/shortest-path-with-alternating-colors/) — node + last edge color.
- [1293. Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) — `(r,c,obstaclesUsed)`.
- [787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) — bounded stops plus cost; see the shortest-path section below.

### Diagram and dry run: keep the resource in the state

```text
S # T
. . #
```

S = (0,0), T = (0,2), # = wall. You may break at most one wall and move four directions. The state is (row,col,wallsUsed).

| Layer | Example discovered states | Why they differ |
|---|---|---|
| 0 | (0,0,0) | Start with wall-break available |
| 1 | (0,1,1), (1,0,0) | Right uses the break; down does not |
| 2 | (0,2,1), (1,1,1), (1,1,0) | (1,1) is reachable with two different resource states |

At (1,1,0) we can still break wall (1,2); at (1,1,1) we cannot. These are distinct nodes in the augmented graph, even though their positions and move counts match. The target is reached in two moves. For K walls, the resource index runs from 0 through K, so allocate K+1 slots.

---

## 14. Bitmask BFS

### Recognition
Track a subset: keys collected, nodes visited, switches activated, or items picked up. A bitmask encodes which of K items are present.

### Bit operations

```java
int allMask = (1 << k) - 1;
mask |= (1 << bit);                 // add item
boolean has = (mask & (1 << bit)) != 0; // check item
mask &= ~(1 << bit);                // remove item
```

### Template: graph + visited subset

```java
Queue<int[]> queue = new ArrayDeque<>(); // {node, mask}
boolean[][] visited = new boolean[n][1 << k];
int allMask = (1 << k) - 1;

queue.offer(new int[]{start, 0});
visited[start][0] = true;
int steps = 0;

while (!queue.isEmpty()) {
    int size = queue.size();
    while (size-- > 0) {
        int[] cur = queue.poll();
        int node = cur[0], mask = cur[1];

        if (mask == allMask) return steps;

        for (int next : graph[node]) {
            int nextMask = mask;
            // CHANGE: add any item associated with next.
            // Example: nextMask |= (1 << keyIndex);

            if (!visited[next][nextMask]) {
                visited[next][nextMask] = true;
                queue.offer(new int[]{next, nextMask});
            }
        }
    }
    steps++;
}
return -1;
```

Grid variant: `boolean[][][] visited = new boolean[m][n][1 << k];`, state `(r,c,mask)`.

### What changes?
- Number of distinct items (`K`) and bit-to-item mapping.
- How entering a state updates the mask.
- Door/requirement validation: check required bit before entering.
- Goal condition: `mask == allMask`, or a custom condition.
- State count is exponential: practical when K is small.

Practice:
- [864. Shortest Path to Get All Keys](https://leetcode.com/problems/shortest-path-to-get-all-keys/)
- [847. Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)

### Diagram and dry run: subset state

```text
@  a  A  b
```

Start at @; a and b are keys; A requires key a. Bits 0 and 1 represent a and b. Goal mask = (1 << 2) - 1 = 3.

| Step | Cell | Mask (binary) | Change |
|---|---|---|---|
| 0 | @ | 00 | No keys |
| 1 | a | 01 | OR with bit 0 |
| 2 | A | 01 | Allowed because bit 0 is set |
| 3 | b | 11 | OR with bit 1; goal reached |

Revisiting @ after collecting a would have mask 01, a different state from the initial @ with 00. The shortest path is 3 moves. For LC 847, every starting node counts as already visited: initialize (i, 1 << i) for every i at distance 0, and update nextMask = mask | (1 << next). For key letters that are not guaranteed contiguous, map actual keys to dense bit indices or use their full fixed alphabet range.

---

## 15. Grid as a graph

A grid is a representation choice, not a separate shortest-path algorithm. A cell is a node; a legal move is an edge.

### Direction arrays

```java
int[] dr = {-1, 1, 0, 0};
int[] dc = {0, 0, -1, 1};
```

### Grid traversal template

```java
Queue<int[]> queue = new ArrayDeque<>();
boolean[][] visited = new boolean[m][n];

queue.offer(new int[]{sr, sc});
visited[sr][sc] = true;

while (!queue.isEmpty()) {
    int[] cur = queue.poll();
    int r = cur[0], c = cur[1];

    for (int d = 0; d < 4; d++) {
        int nr = r + dr[d], nc = c + dc[d];

        if (nr < 0 || nr >= m || nc < 0 || nc >= n) continue;
        if (visited[nr][nc]) continue;
        if (!allowedMove(r, c, nr, nc)) continue; // CHANGE

        visited[nr][nc] = true;
        queue.offer(new int[]{nr, nc});
    }
}
```

### Pick the algorithm after defining moves/costs

| Grid requirement | Use |
|---|---|
| Count connected regions / reachability | DFS/BFS |
| Minimum number of moves, equal-cost moves | BFS |
| Several starting cells | Multi-source BFS |
| Each move costs 0 or 1 | 0-1 BFS |
| Arbitrary non-negative move costs | Dijkstra |
| K walls/resources can be used | State BFS (or weighted state search if costs vary) |
| Collect keys / subset of items | Bitmask BFS |
| Strictly increasing transitions / DAG-like optimization | Graph DP |

A height restriction such as `neighbor.height <= current.height` merely determines whether an edge exists; if all legal moves cost the same, use DFS/BFS, not Dijkstra.

Practice:
- [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)
- [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/)
- [733. Flood Fill](https://leetcode.com/problems/flood-fill/)
- [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
- [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
- [1368. Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)
- [2290. Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/)
- [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)
- [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

### Diagram and dry run: grid component scan

```text
1 1 0
0 1 0
1 0 1
```

Each 1 is land; only four-directionally adjacent land cells are connected.

| Starting cell discovered by scan | Cells consumed by traversal | Island count |
|---|---|---:|
| (0,0) | (0,0),(0,1),(1,1) | 1 |
| (2,0) | (2,0) | 2 |
| (2,2) | (2,2) | 3 |

The row/column scan and four neighbor checks replace the vertex scan and adjacency-list lookup. To solve shortest path in a binary matrix instead, use BFS with eight directions if the problem allows diagonals, and count according to its requested path length (cells versus edges).

---

## 16. Graph DP: DFS + memoization

### Recognition
Usually a DAG, where the answer from a node depends on answers from its outgoing neighbors and subproblems are reused.

**Visited vs memo:**
- `visited[node]`: have I encountered this node?
- `memo[node]`: what is the computed answer for this node?

### Longest path in a DAG

```java
int[] memo = new int[n];
Arrays.fill(memo, -1);

int longestFrom(int node) {
    if (memo[node] != -1) return memo[node];

    int best = 0; // zero edges if no outgoing edge
    for (int next : graph[node]) {
        best = Math.max(best, 1 + longestFrom(next));
    }
    return memo[node] = best;
}
```

Run `longestFrom(i)` for every node if the answer can start anywhere; take the maximum.

### Count paths to a destination

```java
long[] memo = new long[n];
Arrays.fill(memo, -1L);

long countPaths(int node) {
    if (node == destination) return 1L;
    if (memo[node] != -1L) return memo[node];

    long ways = 0;
    for (int next : graph[node]) {
        ways += countPaths(next);
        // CHANGE: apply modulo if required by the problem.
    }
    return memo[node] = ways;
}
```

### Minimum cost path in a weighted DAG

```java
long[] memo = new long[n];
boolean[] computed = new boolean[n];

long minCost(int node) {
    if (node == destination) return 0L;
    if (computed[node]) return memo[node];

    long best = Long.MAX_VALUE / 4;
    for (int[] edge : weightedGraph[node]) {
        int next = edge[0], weight = edge[1];
        long childCost = minCost(next);
        if (childCost == Long.MAX_VALUE / 4) continue; // unreachable
        best = Math.min(best, weight + childCost);
    }

    computed[node] = true;
    return memo[node] = best;
}
```

The `computed[]` array avoids using a numeric sentinel that might also be a valid answer. If some nodes cannot reach the destination, handle unreachable states explicitly before adding costs.

### Recurrence changes
- Longest: `max(contribution + dp[next])`
- Minimum: `min(weight + dp[next])`
- Count: `sum(dp[next])`
- Base cases depend on the target/terminal states.

**Cycle warning:** ordinary DFS + memoization assumes a DAG or another cycle-safe state design. A cycle can cause infinite recursion. Do not blindly replace Dijkstra with graph DP for a general weighted shortest-path problem.

Practice:
- [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) — strict increase creates a DAG.
- [797. All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/) — path enumeration in a DAG; standard DFS/backtracking is also natural.

### Diagram and dry run: reuse answers on a DAG

```text
     A
    / \
   v   v
   B   C
    \ /
     v
     D
```

For longest path measured in edges, leaves have value 0. For number of paths to D, the destination contributes 1.

| DFS completion | Longest-from value | Paths-to-D value |
|---|---:|---:|
| D | 0 | 1 |
| B | 1 + 0 = 1 | 1 |
| C | 1 + 0 = 1 (reuse D) | 1 (reuse D's base answer) |
| A | max(1,1) + 1 = 2 | 1 + 1 = 2 |

For weighted minimum-cost DP, replace max/sum with min(weight + child cost); initialize destination cost to zero and skip unreachable child results before adding the edge weight. If paths count vertices (e.g. increasing paths in a matrix), a leaf's longest-path length is 1 rather than 0.

A strict movement condition like nextValue > currentValue makes a grid acyclic: following a cycle would require a value to be strictly greater than itself. For problems where path results are not monotone under extension (e.g. minimizing XOR), a single best value at a cell may lose information: track all reachable XOR values as an additional DP dimension.

---

## 17. Dijkstra

### Recognition
Single-source shortest paths with arbitrary **non-negative** edge weights. BFS is wrong when minimizing total cost rather than number of edges.

### Template

```java
int[] dist = new int[n];
Arrays.fill(dist, Integer.MAX_VALUE);

PriorityQueue<int[]> pq =
    new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));

dist[source] = 0;
pq.offer(new int[]{source, 0}); // {node, distance}

while (!pq.isEmpty()) {
    int[] cur = pq.poll();
    int node = cur[0], currentDist = cur[1];

    if (currentDist != dist[node]) continue; // stale heap entry

    for (int[] edge : graph[node]) {
        int next = edge[0], weight = edge[1];
        // Use long for candidate distances if int overflow is possible.
        int candidate = currentDist + weight;

        if (candidate < dist[next]) {
            dist[next] = candidate;
            pq.offer(new int[]{next, candidate});
            // CHANGE: parent[next] = node, if reconstructing a path.
        }
    }
}
```

### Must-understand details
- Relax only when the new distance is smaller.
- A node may be inserted into the heap multiple times. `currentDist != dist[node]` skips stale entries.
- `dist[node] != INF` only means discovered; it does **not** mean finalized.
- With non-negative weights, a valid minimum-distance heap pop is finalized. Negative edges break the guarantee.
- Do not use a simple visited-on-insertion rule to block later improvements.

### Common variants
- Network Delay Time: run Dijkstra; if any node is unreachable return `-1`, otherwise answer is maximum distance.
- Reconstruct path: record `parent[next] = node` on successful relaxation.
- Maximum probability: max-heap, initialize source probability to 1, combine with multiplication, and relax when probability increases.
- Grid with arbitrary non-negative move cost: state `(r,c)`, dist is 2D.
- Minimum-effort path uses a minimax transition: candidate effort is `max(currentEffort, abs(height difference))`, not ordinary addition.

**Complexity:** `O((V + E) log V)` with a binary heap (commonly written `O(E log V)` for connected graphs), plus graph and distance storage.

Practice:
- [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/)
- [1514. Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/)
- [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)

### Diagram and dry run: relaxation and lazy deletion

```text
A --4--> B
 \
  1
   v
   C --2--> B
```

Heap entries are shown sorted by priority for readability (Java's underlying heap array need not be sorted). Distances are from source A; order (A,B,C).

| Pop | What happens | Heap afterward | Distances |
|---|---|---|---|
| — | Seed (A,0) | [(A,0)] | [0,∞,∞] |
| (A,0) | Relax B=4, C=1 | [(C,1),(B,4)] | [0,4,1] |
| (C,1) | B improves: 1+2=3 | [(B,3),(B,4)] | [0,3,1] |
| (B,3) | Valid minimum; finalize B | [(B,4)] | [0,3,1] |
| (B,4) | Stale: 4 != dist[B] | [] | [0,3,1] |

B was discovered with cost 4 and later improved. Do not permanently visit B on its first insertion. The heap selects the globally cheapest currently known distance **from the source**, not the edge with the smallest weight from the last processed node. For a single destination and non-negative weights, return early only when the target is popped with its current distance.

---

## 18. State + Dijkstra / bounded-stop shortest path

Some problems combine extra state with a cost. The full state must be included in the distance table and priority-queue entry.

Generic shape:
- State: `(node, extra)`
- Distance: `dist[node][extra]`
- Heap entry: `(node, extra, cost)`
- Transition: compute both `nextNode` and `nextExtra`, then relax that exact state.

### Cheapest Flights Within K Stops: important nuance
[787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

This is not ordinary Dijkstra with just `dist[city]`, because the number of edges/stops used affects which future routes are allowed. Common valid approaches include:
- Bellman-Ford-style relaxation for at most K + 1 edges (we are not studying the general Bellman-Ford pattern here; this is a bounded-round solution), or
- BFS/priority-queue search that tracks stops/edges used and applies the constraint correctly.

Do not assume that keeping only the cheapest cost to each city is always sufficient when the stop budget differs. The state/constraint must be represented by your algorithm.

### Diagram and dry run: cheapest path with a stop budget

```text
S --1--> A --1--> X --1--> T
 \                ^
  \------5--------/
```

Allow at most 1 intermediate stop, i.e. at most 2 edges. State = (city, edgesUsed), priority = total cost.

| Pop (city, edges, cost) | New useful states |
|---|---|
| (S,0,0) | (A,1,1), (X,1,5) |
| (A,1,1) | (X,2,2) |
| (X,2,2) | No further edge allowed |
| (X,1,5) | (T,2,6) |
| (T,2,6) | Return 6 |

Keeping only dist[X] = 2 loses the viable route through (X,1,5). A bounded-stop implementation must preserve the edge budget as part of its state. Initialize dist[source][0] = 0 and all other states to infinity; allocate K+2 entries for edge counts 0…K+1. Do not apply ordinary level-based BFS to arbitrary weighted edges.

---

## 19. Bus Routes — LC 815

Problem: [815. Bus Routes](https://leetcode.com/problems/bus-routes/)

### Recognition
Minimize number of buses, not number of stops. Model **routes as BFS nodes**. Two routes are connected if they share a stop.

### Initialization
Build `stopToRoutes: stop -> list of route indices`. Add every route containing `source` to the initial queue; mark each route visited. Initial bus count is 1 because the queue already represents buses you can board immediately. If `source == target`, answer is 0. If source has no route, answer is -1.

### Java template

```java
class Solution {
    public int numBusesToDestination(int[][] routes, int source, int target) {
        if (source == target) return 0;

        Map<Integer, List<Integer>> stopToRoutes = new HashMap<>();
        for (int r = 0; r < routes.length; r++) {
            for (int stop : routes[r]) {
                stopToRoutes.computeIfAbsent(stop, k -> new ArrayList<>()).add(r);
            }
        }

        List<Integer> startingRoutes =
            stopToRoutes.getOrDefault(source, Collections.emptyList());
        if (startingRoutes.isEmpty()) return -1;

        Queue<Integer> queue = new ArrayDeque<>();
        boolean[] visitedRoutes = new boolean[routes.length];
        Set<Integer> visitedStops = new HashSet<>();

        for (int route : startingRoutes) {
            queue.offer(route);
            visitedRoutes[route] = true;
        }

        int buses = 1;
        while (!queue.isEmpty()) {
            int size = queue.size();

            while (size-- > 0) {
                int route = queue.poll();

                for (int stop : routes[route]) {
                    if (stop == target) return buses;

                    // Process a stop's route list only once.
                    if (!visitedStops.add(stop)) continue;

                    for (int nextRoute :
                         stopToRoutes.getOrDefault(stop, Collections.emptyList())) {
                        if (!visitedRoutes[nextRoute]) {
                            visitedRoutes[nextRoute] = true; // mark on enqueue
                            queue.offer(nextRoute);
                        }
                    }
                }
            }
            buses++;
        }
        return -1;
    }
}
```

### Why both visited structures?
- `visitedRoutes[route]`: prevents enqueueing/processing the same route repeatedly.
- `visitedStops`: prevents repeatedly scanning all routes serving the same stop.
- The stop IDs can be large/sparse; a `HashSet<Integer>` avoids allocating a huge array indexed by maximum stop ID. A boolean array is also possible if its memory cost is acceptable.

Expected time is `O(S)` and space `O(S + R)`, where S is total route-stop entries and R is number of routes, with hash-based operations treated as expected `O(1)`.

### Diagram and dry run: routes, not stops, are BFS nodes

```text
Bus 0: 1 --- 2 --- 7
                    | transfer at 7
Bus 1: 3 --- 6 --- 7

Route graph: Bus 0 --- Bus 1
```

Source = 1, target = 6. Initialize the queue to all routes visiting 1, here [0]. Stops-to-routes index: 1→[0], 2→[0], 7→[0,1], 3→[1], 6→[1].

| BFS step | Routes processed / action | Queue after action | Visited routes | Buses taken |
|---|---|---|---|---:|
| Start | Enqueue route 0 | [0] | {0} | 1 |
| Level 1 | Inspect stops 1,2,7; stop 7 discovers route 1 | [1] | {0,1} | 1 |
| Level 2 | Inspect route 1; stop 6 is the target | — | {0,1} | 2 |

The first level visits stops {1,2,7}. A set/boolean array of visited stops ensures each stop-to-routes list is scanned at most once; the visited-routes array separately ensures routes are enqueued once. If IDs are bounded to 0…999999, `boolean[1_000_000]` is a valid alternative to the stop HashSet.

---

## 20. Common initialization recipes

| Pattern | Initialization to remember |
|---|---|
| DFS/BFS traversal | `boolean[] visited = new boolean[n]` |
| BFS distances | fill `dist[]` with `-1`; source = 0 |
| Dijkstra | fill `dist[]` with `INF`; source = 0 |
| Directed cycle | `int[] state = new int[n]`, all zero |
| Bipartite | fill `color[]` with `-1` |
| Kahn | calculate indegrees; enqueue all indegree-0 nodes |
| Multi-source BFS | enqueue every source; distance = 0 |
| State BFS with K resource units | `boolean[n][K+1]` or `boolean[m][n][K+1]` |
| Bitmask BFS with K items | `boolean[n][1 << K]` or `boolean[m][n][1 << K]` |
| DSU | `parent[i]=i`, `size[i]=1` |
| Graph DP | memo sentinel or separate `computed[]` |
| Grid traversal | `visited[m][n]`; 4- or 8-direction arrays as required |

**Sentinel trap:** using `-1` for memo is only safe when `-1` cannot be a legitimate computed answer. Otherwise use a separate `computed[]` array.

---

## 21. Complexity reference

| Pattern | Typical time | Auxiliary space |
|---|---:|---:|
| DFS / BFS | `O(V + E)` | `O(V)` |
| Connected components | `O(V + E)` | `O(V)` |
| Bipartite / 3-state DFS | `O(V + E)` | `O(V)` |
| Topological sort | `O(V + E)` | `O(V)` |
| DSU operations | amortized `O(α(V))` each | `O(V)` |
| Multi-source BFS | `O(V + E)` | `O(V)` |
| 0-1 BFS | `O(V + E)` | `O(V)` |
| Dijkstra (binary heap) | `O((V + E) log V)` | `O(V + E)` |
| Graph DP on DAG | `O(V + E)` | `O(V)` |
| State BFS | proportional to reachable states + transitions | proportional to reachable states |
| Bitmask BFS | up to `O((V + E) × 2^K)` | `O(V × 2^K)` |
| Grid traversal | `O(mn)` | `O(mn)` |
| Bus Routes | expected `O(S)` | `O(S + R)` |

For an m × n grid, ordinary traversal is `O(mn)`. State dimensions multiply the state count.

---

## 22. Common mistakes and interview traps

1. **Wrong state:** ask whether position alone determines future possibilities.
2. **Wrong optimization target:** minimum buses is not minimum stops; minimum cost is not minimum edges.
3. **BFS with arbitrary weights:** plain BFS minimizes edge count, not total weight.
4. **Using 0-1 BFS on non-binary weights:** every edge must cost 0 or 1.
5. **Visited too early/late:** mark BFS states when enqueuing; Dijkstra must allow a later shorter distance and ignore stale heap entries.
6. **Visited doesn't include all state dimensions:** `(node,resource=0)` differs from `(node,resource=1)`.
7. **Bitmask sizing:** for K bits there are `1 << K` masks; `allMask = (1 << K) - 1`. Ensure K is small enough for int bit operations.
8. **Disconnected graphs:** use an outer loop for components, bipartite checks, and cycle detection.
9. **Directed vs undirected cycle:** parent-based undirected DFS is not directed-cycle detection; directed graphs need recursion-stack state or another directed-cycle algorithm.
10. **Topological sort:** processed count less than V means a cycle exists.
11. **DSU:** compare roots; never blindly set `parent[b] = a`.
12. **Graph DP cycles:** DFS + memo can recurse forever on cycles unless the problem's structure prevents them or cycles are handled.
13. **Integer overflow:** use `long` when sums of weights/counts may exceed int range.
14. **Grid conditions:** a rule that forbids a move defines whether an edge exists; it does not automatically mean Dijkstra.
15. **Multi-source BFS:** initialize all sources at distance zero before starting; do not run one BFS per source unless necessary.
16. **Bus Routes:** enqueue routes available from source; `visitedRoutes` and `visitedStops` track different things.
17. **Dijkstra discovery vs finalization:** `dist[node] != INF` means discovered, not finalized; a valid minimum-distance pop is the key.
18. **State + cost:** for constrained shortest paths, don't collapse states that have different remaining budgets.

---

## 23. LeetCode revision checklist

Tick each problem after solving it without looking at the solution. Revisit any problem where you could not identify the state/initialization before coding.

### DFS / BFS fundamentals
- [ ] [200. Number of Islands](https://leetcode.com/problems/number-of-islands/)
- [ ] [695. Max Area of Island](https://leetcode.com/problems/max-area-of-island/)
- [ ] [733. Flood Fill](https://leetcode.com/problems/flood-fill/)
- [ ] [547. Number of Provinces](https://leetcode.com/problems/number-of-provinces/)
- [ ] [841. Keys and Rooms](https://leetcode.com/problems/keys-and-rooms/)

### Implicit graph / state space
- [ ] [752. Open the Lock](https://leetcode.com/problems/open-the-lock/)
- [ ] [127. Word Ladder](https://leetcode.com/problems/word-ladder/)
- [ ] [1306. Jump Game III](https://leetcode.com/problems/jump-game-iii/)

### Cycles / DSU
- [ ] [684. Redundant Connection](https://leetcode.com/problems/redundant-connection/)
- [ ] [261. Graph Valid Tree](https://leetcode.com/problems/graph-valid-tree/) — Premium

### Bipartite
- [ ] [785. Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/)
- [ ] [886. Possible Bipartition](https://leetcode.com/problems/possible-bipartition/)

### Directed graphs / topological sort
- [ ] [207. Course Schedule](https://leetcode.com/problems/course-schedule/)
- [ ] [210. Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)
- [ ] [802. Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/)
- [ ] [1059. All Paths from Source Lead to Destination](https://leetcode.com/problems/all-paths-from-source-lead-to-destination/) — Premium

### Multi-source BFS
- [ ] [994. Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
- [ ] [542. 01 Matrix](https://leetcode.com/problems/01-matrix/)
- [ ] [1162. As Far from Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/)

### 0-1 BFS
- [ ] [1368. Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)
- [ ] [2290. Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/)

### State-augmented BFS / constrained shortest path
- [ ] [1129. Shortest Path with Alternating Colors](https://leetcode.com/problems/shortest-path-with-alternating-colors/)
- [ ] [1293. Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/)
- [ ] [787. Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)
- [ ] [815. Bus Routes](https://leetcode.com/problems/bus-routes/)

### Bitmask BFS
- [ ] [864. Shortest Path to Get All Keys](https://leetcode.com/problems/shortest-path-to-get-all-keys/)
- [ ] [847. Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/)

### Graph DP
- [ ] [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)
- [ ] [797. All Paths From Source to Target](https://leetcode.com/problems/all-paths-from-source-to-target/)

### Dijkstra
- [ ] [743. Network Delay Time](https://leetcode.com/problems/network-delay-time/)
- [ ] [1514. Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/)
- [ ] [1631. Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)

---

## Deliberately not covered yet

These were postponed in our study plan; do not treat them as completed notes:
- Bellman-Ford (general pattern)
- Floyd-Warshall
- Minimum Spanning Trees: Kruskal and Prim

Threshold + 0-1 BFS and minimum edge reversals were discussed as pattern ideas, but not completed as a dedicated LeetCode problem walkthrough in this revision sprint.
