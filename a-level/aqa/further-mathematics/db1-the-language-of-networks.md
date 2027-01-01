**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DB1.

## What you need to know

A **network** is a graph whose edges carry numbers (called **weights**). The weights usually stand for real quantities: distances, times, costs or capacities. This note sets out the vocabulary you need for the rest of section DB: trees, spanning trees, how short a route can be, and how the words "directed", "undirected", "arc" and "edge" are used.

**Analogy:** A network is a rail map with journey times printed on each line. The towns are vertices, the lines are edges, and the minutes are weights. A tree is a rail map with no loops, so you can reach every town and there is exactly one way to travel between any two towns.

### 1. Vertices, edges and weights

- A **vertex** is a point (junction, town, computer). An **edge** joins two vertices.
- In a network each edge has a **weight** (also called length, cost or capacity). Write the weight in brackets next to the edge, e.g. $AB(7)$.
- A **weighted graph** (or network) can be drawn as a table or an **adjacency weight matrix**: the entry in row $A$, column $B$ is the weight of the edge $AB$, and a dash or a large number (often $\infty$) means "no edge".
- An **undirected** network has edges you can travel both ways. A **directed** network (or **digraph**) has **arcs** with arrows, so an arc from $A$ to $B$ may exist while $B$ to $A$ does not.
- The **degree** of a vertex is the number of edge ends at it. A vertex of odd degree is an **odd vertex**; one of even degree is an **even vertex**.
- A **walk** is a sequence of edges; a **trail** repeats no edge; a **path** repeats no vertex. In a network, the **length (weight) of a path** is the sum of its edge weights.

### 2. Trees and spanning trees

- A **tree** is a connected graph with no cycles. A tree on $n$ vertices has exactly $n-1$ edges.
- A **spanning tree** of a connected network is a tree that contains **every** vertex of the network.
- A **minimum spanning tree (MST)** is a spanning tree of smallest total weight. It is the cheapest way to connect all the vertices.
- A network is **connected** if there is a path between every pair of vertices. If a network is not connected, it has no spanning tree.
- A **bipartite network** has its vertices split into two sets, with every edge joining the two sets. A **simple network** has no loops and at most one edge (in each direction) between any pair of vertices.
- Every connected network contains at least one spanning tree: delete edges from cycles one at a time until no cycle remains.

### 3. Where these ideas are used

The rest of DB builds on this language:

1. **Spanning trees (DB2):** Kruskal's algorithm sorts the edges by weight and adds the smallest edge that does not create a cycle. Prim's algorithm starts at a vertex and repeatedly adds the smallest edge that joins the growing tree to a new vertex. Both stop after $n-1$ edges and both give a minimum spanning tree.
2. **Route inspection (DB3):** find the shortest closed route that uses every edge at least once. If all vertices are even, the total weight is the answer; otherwise duplicate shortest paths between the odd vertices.
3. **Travelling salesperson (DB4):** find the shortest **Hamiltonian cycle** (a cycle through every vertex once). A minimum spanning tree gives a **lower bound**: for any vertex $v$, add the two smallest weights at $v$; the sum over all vertices divided by $2$ is a lower bound because every tour uses two edges at each vertex.
4. **Network flows (DC):** each arc has a **capacity**, a maximum amount that can flow along it; a **cut** separates the source from the sink and its capacity bounds the flow.

### 4. Shortest path and distance

The **distance** between two vertices is the weight of the shortest path between them (not necessarily a single edge). In an unweighted graph it is the number of edges on the shortest path. The triangle inequality holds: $d(A,C)\le d(A,B)+d(B,C)$. This is why, in route inspection, odd vertices are paired using shortest-path distances rather than the direct edge weight.

### 5. Reading a network from a matrix

Given an adjacency weight matrix, list the edges from the entries above the diagonal (for an undirected network). Each entry gives the weight of one edge. The row entries that are not blank give the neighbours of that vertex, and the count of them gives its degree.

## Key terms

| Term | Meaning |
| --- | --- |
| Network | A graph with a number (weight) on each edge |
| Weight | The number on an edge: distance, time, cost or capacity |
| Arc | A directed edge, written with an arrow |
| Digraph | A directed network (graph with arcs) |
| Degree | Number of edge ends incident at a vertex |
| Path | Edge sequence with no repeated vertices |
| Connected network | There is a path between every pair of vertices |
| Tree | Connected graph with no cycles; has $n-1$ edges for $n$ vertices |
| Spanning tree | Tree containing every vertex of a connected network |
| Minimum spanning tree | Spanning tree with the smallest total weight |
| Hamiltonian cycle | Cycle visiting every vertex exactly once |
| Shortest path (distance) | Path of least total weight between two vertices |
| Cut | Set of edges whose removal separates two chosen vertices |
| Bipartite network | Vertices split into two sets, edges only between the sets |

## Worked examples

### Example 1: degrees, edges and odd vertices (4 marks)

A network has vertices $A,B,C,D,E$ and edges $AB(5)$, $AC(3)$, $BC(7)$, $CD(4)$, $DE(6)$. State the degree of each vertex, and explain whether the network is connected and whether it has any odd vertices.

Solution: Degrees: $A$ has edges $AB,AC$, so $\deg A=2$; $B$ has $AB,BC$, so $\deg B=2$; $C$ has $AC,BC,CD$, so $\deg C=3$; $D$ has $CD,DE$, so $\deg D=2$; $E$ has $DE$, so $\deg E=1$ (M1 A1). There is a path from any vertex to any other (for example $A$ to $E$ is $A-C-D-E$), so the network is connected (M1). Odd vertices are $C$ (degree 3) and $E$ (degree 1), two odd vertices — an even number, as the handshaking lemma requires (A1).

### Example 2: reading a network from a matrix (5 marks)

The adjacency weight matrix of a network on $A,B,C,D$ is

$$\begin{pmatrix}-&6&-&2\\6&-&5&7\\-&5&-&3\\2&7&3&-\end{pmatrix}.$$

List the edges with their weights, find the total weight of all edges, and find the shortest path from $A$ to $C$.

Solution: Edges come from entries above the diagonal: $AB(6)$, $AD(2)$, $BC(5)$, $BD(7)$, $CD(3)$ (M1 A1), so there are $5$ edges and the total weight is $6+2+5+7+3=23$ (M1). Paths from $A$ to $C$: $A-D-C$ has length $2+3=5$; $A-B-C$ has length $6+5=11$; $A-D-B-C$ has length $2+7+5=14$ (M1). The shortest is $A-D-C$ with length $5$ (A1).

### Example 3: counting spanning trees (4 marks)

A triangle $ABC$ has weights $AB=1$, $BC=2$, $CA=3$. List all spanning trees of this network and find the minimum spanning tree and its weight.

Solution: A spanning tree needs $3-1=2$ edges (M1). Any two of the three edges form a tree, so there are $3$ spanning trees: $\{AB,BC\}$ (weight $3$), $\{AB,AC\}$ (weight $4$), $\{BC,AC\}$ (weight $5$) (M1 A1). The minimum spanning tree is $\{AB,BC\}$ with weight $1+2=3$ (A1).

### Example 4: lower bound from a minimum spanning tree (4 marks)

In a network on 4 vertices, the two smallest edge weights at each vertex are: $A$: $2,4$; $B$: $2,5$; $C$: $3,4$; $D$: $3,5$. Find a lower bound for the weight of a travelling salesperson tour and explain why it is a lower bound.

Solution: Add the two smallest weights at each vertex: $6+7+7+8=28$ (M1 A1). Divide by $2$, because each edge is counted at both its endpoints: lower bound $=14$ (M1). Every Hamiltonian cycle uses exactly two edges at each vertex, so its weight is at least these two smallest weights at every vertex; summing and halving therefore cannot exceed the true shortest tour (A1).

## Exam technique and mark-scheme wording

- "Draw the network" means draw vertices as labelled points and label each edge with its weight. Marks are given for correct labels and weights.
- "State the degree of each vertex" — give all of them in one line; do not just give the odd ones.
- "Explain why the network is connected" — refer to a path or route that reaches every vertex.
- "Minimum spanning tree" is not the same as "shortest path" or "travelling salesperson tour". Use the exact term the question asks for.
- Use AO2 marks by linking the definition to the calculation: "a tree has $n-1$ edges, so a spanning tree needs $\dots$ edges", or "the sum of all degrees equals twice the number of edges".
- If the network is not connected, say so: it has no spanning tree, and Prim's or Kruskal's algorithm cannot produce one.

## Common examiner mistakes

1. Counting an edge weight as a degree; degree is the number of edge ends, not the sum of weights.
2. Saying a network is connected when one vertex is isolated or one component is separated.
3. Mixing up "tree" and "spanning tree": a tree need not contain all the vertices of the network; a spanning tree must.
4. Treating the weight of a path as the largest edge weight; it is the **sum** of the edge weights.
5. Reading only above the diagonal of a weight matrix when asked for degrees; each row must be read in full (including entries below the diagonal).
6. Forgetting that a minimum spanning tree of $n$ vertices has exactly $n-1$ edges.
7. Confusing a lower bound with an answer; state "the tour is at least $\dots$" rather than "the tour is $\dots$".

## Self-check quiz

1. Define a network and a weight.
2. State the number of edges in a tree on $9$ vertices.
3. What is a spanning tree?
4. A network has vertices of degrees $4,3,3,2,2,1$. How many edges has it?
5. A weight matrix has entry $7$ in row $B$, column $C$, and $7$ in row $C$, column $B$. What edge does this represent in an undirected network?
6. Why does every tour of the travelling salesperson problem use exactly two edges at each vertex?
7. Give one difference between a minimum spanning tree and a shortest path.
8. A network on $5$ vertices has two components. How many edges has a spanning tree? Explain.

```youtube
id: ffTTIuWmzk0
title: OCR MEI MwA D: Graph Theory: 15 Networks
channel: TLMaths
```

```youtube
id: gh975jW-Y0U
title: OCR MEI MwA D: Graph Theory: 17 Digraphs / Directed Graphs
channel: TLMaths
```

## Self-check answers

1. A network is a graph with a number (weight) on each edge; a weight is that number, standing for distance, time, cost or capacity. (2 marks)
2. $9-1=8$ edges. (1 mark)
3. A tree that contains every vertex of a connected network. (1 mark)
4. Sum of degrees $=4+3+3+2+2+1=15$; number of edges $=15/2$, not an integer, so no such network exists (the handshaking lemma requires an even degree sum). (2 marks)
5. One edge $BC$ of weight $7$ (the two entries describe the same undirected edge). (1 mark)
6. A tour visits every vertex and returns to the start, so it enters and leaves each vertex exactly once, using two distinct edges at each vertex. (1 mark)
7. A minimum spanning tree connects all vertices with the least total weight and has $n-1$ edges; a shortest path joins two chosen vertices and may use fewer than $n-1$ edges and does not need to include all vertices. (2 marks)
8. None: a spanning tree must be connected and contain all $5$ vertices, and a network with two components is not connected. (2 marks)
