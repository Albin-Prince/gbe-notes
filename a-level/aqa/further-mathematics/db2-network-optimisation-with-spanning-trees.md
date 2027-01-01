**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DB2.

## What you need to know

A **minimum spanning tree** (MST) of a connected network is a set of edges that connects every vertex, contains no cycle, and has the smallest possible total weight. This note teaches the two standard algorithms that find one: **Kruskal's algorithm** and **Prim's algorithm**.

**Analogy:** You must connect every house in a village to the water main using the least total length of pipe. You keep adding the shortest pipe that joins a new house to the network, never making a closed loop. Kruskal picks the shortest pipes from a global list; Prim grows from one house outwards.

### 1. What an MST is

- A **spanning tree** of a network with $n$ vertices is a tree containing all $n$ vertices, so it has exactly $n-1$ edges.
- A **minimum spanning tree** is a spanning tree with the least total weight.
- The MST of a connected network is not necessarily unique when several edges have the same weight; when all weights are different, the MST is unique.
- A network that is not connected has no spanning tree.
- Both algorithms below produce an MST for any connected network. You must show the **order** in which the edges are chosen, and list the edges of the MST and its total weight.

### 2. Kruskal's algorithm

1. List all edges with their weights.
2. Sort the edges into **ascending order of weight** (lightest first).
3. Go down the list and add each edge to the tree unless it would form a cycle with the edges already chosen. To test for a cycle, check that the edge joins two different components of the partial tree.
4. Stop when $n-1$ edges have been chosen. These edges form a minimum spanning tree.

**Note:** If you prefer, write the list in order and mark each edge "take" or "reject (cycle)".

### 3. Prim's algorithm

1. Start at any chosen vertex; the tree is just that vertex.
2. Find the smallest-weight edge that joins a vertex already in the tree to a vertex not yet in the tree.
3. Add that vertex and edge to the tree.
4. Repeat steps 2 and 3 until all $n$ vertices are in the tree. There will be $n-1$ edges added.

**Prim's algorithm in table form** is the quickest way to present it in an exam. Use one row for each vertex added, with columns for its nearest connections and the weight. For example, start at $A$:

- Row 1: add $A$, nearest connection $B(3)$.
- Row 2: add $B$, nearest connection $C(4)$.
- Continue until all vertices are added.

Alternatively, show each step as "from the tree $\{A,B\}$, the smallest edge out is $BC(4)$".

### 4. Comparing the two algorithms

- Kruskal works on edges and needs the full list of weights in order. It is easy on a picture or an edge list.
- Prim works from vertices and needs a matrix or a table of nearest links. It is easy when the network is given as a matrix.
- Both give the same total weight. If the question says "use Kruskal's algorithm" or "use Prim's algorithm", you must use that one; marks are given for the correct order of edges.
- Stating only the final tree without the order of choices loses method marks.

### 5. Link to the travelling salesperson problem

An MST is **not** a travelling salesperson tour. A tour is a cycle through every vertex, so it never uses fewer than $n$ edges, while an MST has exactly $n-1$ edges. An MST gives information about a tour: traversing every edge of the MST twice gives a closed walk through all vertices, which is an upper bound for the tour; and lower bounds can be built from the two smallest edges at each vertex.

## Key terms

| Term | Meaning |
| --- | --- |
| Minimum spanning tree | Spanning tree of connected network with smallest total weight |
| Spanning tree | Tree containing all vertices of a connected network |
| Kruskal's algorithm | Add edges in increasing weight, rejecting any that makes a cycle |
| Prim's algorithm | Grow a tree from a start vertex, always adding the lightest edge out |
| Cycle | Closed loop of edges; a tree contains none |
| Component | Maximal connected part of a graph |
| Total weight | Sum of the weights of the chosen edges |
| Graph | Set of vertices joined by edges |
| Complete graph $K_n$ | Graph with an edge between every pair of vertices |

## Worked examples

### Example 1: Kruskal's algorithm (4 marks)

The network on $A,B,C,D,E$ has edges $AC(2)$, $CD(3)$, $AB(4)$, $DE(4)$, $BC(5)$, $CE(6)$, $BD(7)$. Use Kruskal's algorithm to find a minimum spanning tree and state its total weight.

Solution: Sorted edges: $AC(2)$, $CD(3)$, $AB(4)$, $DE(4)$, $BC(5)$, $CE(6)$, $BD(7)$ (M1). Choose $AC(2)$; $CD(3)$; $AB(4)$; $DE(4)$ (M1). Four edges have been chosen and $n-1=4$, so stop (M1). The MST is $AC,CD,AB,DE$ with weight $2+3+4+4=13$ (A1).

### Example 2: Prim's algorithm (5 marks)

The network on $A,B,C,D,E,F$ has edges $AB(3)$, $AC(5)$, $AD(6)$, $BC(4)$, $BD(7)$, $BE(8)$, $CD(2)$, $CE(9)$, $DE(3)$, $EF(1)$, $CF(5)$, $BF(6)$. Use Prim's algorithm starting at $A$ to find a minimum spanning tree and its weight.

Solution: Start at $A$. The smallest edge from $A$ is $AB(3)$: add $B$ (M1). From $\{A,B\}$ the smallest edge out is $BC(4)$: add $C$ (M1). From $\{A,B,C\}$ the smallest edge out is $CD(2)$: add $D$ (M1). From $\{A,B,C,D\}$ the smallest out is $DE(3)$: add $E$ (M1). From $\{A,B,C,D,E\}$ the only edge to $F$ is $EF(1)$: add $F$. The MST is $AB,BC,CD,DE,EF$ with weight $3+4+2+3+1=13$ (A1).

### Example 3: checking a rejected edge (4 marks)

Use Kruskal's algorithm on the network in Example 2. List the first six edges in order and state which are rejected and why.

Solution: Sorted order: $EF(1)$, $CD(2)$, $AB(3)$, $DE(3)$, $BC(4)$, $AC(5)$, $CF(5)$, $AD(6)$, $BF(6)$, $BD(7)$, $BE(8)$, $CE(9)$ (M1). Take $EF$, $CD$, $AB$, $DE$, $BC$ — five edges, the tree is complete at that point (M1). The next edge $AC(5)$ would make the cycle $A-B-C-A$, so reject it (M1). Similarly all remaining edges would form a cycle, so the MST has weight $1+2+3+3+4=13$, the same as Prim (A1).

### Example 4: unique or not? (4 marks)

Explain why a network whose edges all have different weights has a unique minimum spanning tree. What happens if two edges have the same weight?

Solution: Suppose two different MSTs existed. Take the lightest edge that is in one but not the other; adding it to the second tree creates a cycle, and that cycle must contain an edge heavier than it (otherwise the second tree would not be minimum) (M1). Swapping the heavier edge for the lighter one gives a tree of smaller total weight, a contradiction (M1 A1). So the MST is unique. If two edges have equal weight, two different trees with the same total weight can exist, for example a triangle with edges of weights $1,2,2$ — take the $1$ and either $2$ (A1).

## Exam technique and mark-scheme wording

- "Use Kruskal's algorithm" — show the edges **in order of weight** and say "accept" or "reject" for each. A bare final tree loses the method marks.
- "Use Prim's algorithm starting at $X$" — show the tree growing $X\to\dots$ with the weight added at each step, until $n-1$ edges.
- Always finish with "The minimum spanning tree has weight $\dots$" and, where asked, list the edges.
- If two edges tie, take them in either order; if the question asks whether the MST is unique, comment on the tied weights.
- If the network is disconnected, write "there is no spanning tree because the network is not connected".
- AO2 wording: "each step adds the least-weight edge that does not create a cycle, so the final tree is minimum".

## Common examiner mistakes

1. Not showing the order in which edges are chosen; the method marks are for the sequence.
2. Adding an edge that closes a cycle and then forgetting to remove it; stop as soon as $n-1$ edges are chosen.
3. Stopping at $n-1$ edges before making sure all $n$ vertices are connected; if the network has ties, check connectivity.
4. Starting Prim's algorithm from the wrong vertex when the question states the start vertex.
5. Calling an MST the shortest path or the travelling salesperson tour; they are different problems.
6. Sorting edges in decreasing order in Kruskal; the list must be ascending.
7. Forgetting to state the total weight, or adding an edge's weight twice.

## Self-check quiz

1. State the number of edges in a spanning tree of a network with $8$ vertices.
2. Kruskal's algorithm is applied to a network of $6$ vertices. After how many chosen edges does the algorithm stop?
3. In Prim's algorithm starting at $P$, the tree contains $P,Q,R$. Which edge is chosen next?
4. A network has edges $AB(1)$, $BC(2)$, $AC(3)$. Which edge does Kruskal reject, and why?
5. A network has two components. How many spanning trees has it?
6. Why does every tour of the travelling salesperson problem use exactly two edges at each vertex?
7. A network on $5$ vertices has edges $AB(2)$, $BC(2)$, $AC(2)$, $AD(3)$, $DE(4)$. Is the minimum spanning tree unique? Explain.
8. A minimum spanning tree has edges of weights $4,5,7,9$. State its total weight and the number of vertices.

```youtube
id: vt7CmzkDWWU
title: AQA Decision 1 4.01a Introducing Minimum Spanning Trees and Kruskal's Algorithm
channel: TLMaths
```

```youtube
id: iC8vE_0D0hE
title: AQA Decision 1 4.02a Introducing Prim's Algorithm
channel: TLMaths
```

## Self-check answers

1. $8-1=7$ edges. (1 mark)
2. $6-1=5$ edges. (1 mark)
3. The smallest-weight edge that joins one of $P,Q,R$ to a vertex outside the tree. (1 mark)
4. $AC(3)$ is rejected, because after $AB(1)$ and $BC(2)$ are chosen it would close the cycle $A-B-C-A$. (2 marks)
5. None; a spanning tree must connect all vertices, and a disconnected network has no spanning tree. (1 mark)
6. A tour visits every vertex and returns to the start, so it enters and leaves each vertex exactly once, using two distinct edges at each vertex. (1 mark)
7. Not unique: $DE(4)$ and $AD(3)$ must be chosen, and then any two of the three weight-2 edges $AB,BC,AC$ join $A,B,C$ without a cycle. Each choice gives total weight $4+3+2+2=11$, so three different MSTs exist. (2 marks)
8. Total weight $=4+5+7+9=25$; a tree with $4$ edges has $4+1=5$ vertices. (2 marks)
