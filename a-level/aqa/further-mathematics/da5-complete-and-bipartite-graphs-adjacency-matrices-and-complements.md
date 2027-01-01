**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA5.

## What you need to know

A **graph** is a set of **vertices** (points or "nodes") joined by **edges** (lines). This note teaches three ideas that are central to the discrete mathematics paper: **complete graphs**, **bipartite graphs**, and two ways to describe a graph completely: its **adjacency matrix** and its **complement**.

**Analogy:** A graph is a room of people. An edge means "these two people are talking". A complete graph is a party where everyone talks to everyone. A bipartite graph is a party split into two groups where people only talk across the groups.

### 1. Complete graphs

A **complete graph** $K_n$ has $n$ vertices, and every pair of distinct vertices is joined by an edge.

- Number of edges: $\dfrac{n(n-1)}{2}$.
- Each vertex has degree $n-1$.
- Every complete graph is connected, and every $K_n$ with $n\ge 4$ is non-planar (it contains $K_5$ as a subdivision when $n\ge5$).

The formula for edges comes from counting ordered pairs: $n$ choices for the first vertex, $n-1$ for the second, then halve because $AB$ and $BA$ are the same edge.

### 2. Bipartite graphs

A graph is **bipartite** if its vertex set can be split into two sets $X$ and $Y$ so that every edge joins a vertex in $X$ to a vertex in $Y$. No edge joins two vertices in the same set.

- A complete bipartite graph $K_{m,n}$ has $m$ vertices in one set and $n$ in the other, with every possible edge between the sets.
- Number of edges of $K_{m,n}$: $mn$.
- Each vertex in the part of size $m$ has degree $n$; each vertex in the part of size $n$ has degree $m$.
- A graph is bipartite **if and only if** it has no cycle of odd length. In particular, a bipartite graph cannot contain a triangle.
- $K_{3,3}$ is bipartite and non-planar. Kuratowski's theorem says a graph is non-planar if and only if it contains a subdivision of $K_5$ or $K_{3,3}$.

**How to test for bipartiteness:** colour one vertex red, colour all its neighbours blue, colour their uncoloured neighbours red, and continue. If a vertex is ever forced to be both red and blue, the graph is not bipartite (an odd cycle has been found). If the colouring finishes with no conflict, the graph is bipartite.

### 3. Complements

The **complement** $\overline{G}$ of a simple graph $G$ has the same vertices as $G$, and contains exactly those edges that are **not** in $G$.

- If $G$ has $n$ vertices, every vertex of degree $d$ in $G$ has degree $n-1-d$ in $\overline{G}$.
- Number of edges: $e(\overline{G}) = \dfrac{n(n-1)}{2} - e(G)$.
- $\overline{\overline{G}} = G$, and the complement of $K_n$ is the empty graph with $n$ isolated vertices.
- If $G$ is self-complementary, then $e(G) = \dfrac{n(n-1)}{4}$, so $n(n-1)$ must be divisible by $4$.

### 4. Adjacency matrices

The **adjacency matrix** $A$ of a graph with vertices $v_1,\dots,v_n$ is the $n\times n$ matrix with

$$a_{ij} = \text{number of edges joining } v_i \text{ and } v_j.$$

For a simple graph, $a_{ij}=1$ if $v_i$ and $v_j$ are adjacent and $0$ otherwise. Key properties:

1. $A$ is symmetric ($a_{ij}=a_{ji}$) for an undirected graph.
2. The diagonal entries are $0$ for a simple graph; a loop contributes $1$ to its diagonal entry in the standard convention and $2$ to the degree.
3. The **row sum** of row $i$ equals the degree of $v_i$.
4. The **degree** of $v_i$ is the $i$th diagonal entry of $A^2$: $(A^2)_{ii} = \sum_k a_{ik}a_{ki} = \deg(v_i)$.
5. The number of **walks** of length $k$ from $v_i$ to $v_j$ is the $(i,j)$ entry of $A^k$.
6. If vertices are relabelled, $A$ is permuted by rows and columns in the same order; $A$ records the graph up to relabelling.

**Method: to count walks of length 2 from $v_i$ to $v_j$**, count the common neighbours of $v_i$ and $v_j$. This is exactly $(A^2)_{ij}$.

## Key terms

| Term | Meaning |
| --- | --- |
| Complete graph $K_n$ | Graph on $n$ vertices with every pair of distinct vertices adjacent |
| Bipartite graph | Graph whose vertices split into two sets with edges only between the sets |
| Complete bipartite graph $K_{m,n}$ | Bipartite graph with every one of the $mn$ edges between the parts present |
| Complement $\overline{G}$ | Graph on the same vertices with an edge exactly where $G$ has none |
| Self-complementary graph | A graph isomorphic to its own complement |
| Adjacency matrix | Matrix $A=(a_{ij})$ counting edges between $v_i$ and $v_j$ |
| Walk | A sequence of vertices where each consecutive pair is joined by an edge |
| Odd cycle | A cycle whose length is an odd number of edges |
| Subdivision | A graph obtained by replacing edges by paths of one or more edges |
| Isolated vertex | Vertex of degree 0 |
| Empty graph | Graph with $n$ vertices and no edges, $\overline{K_n}$ |
| Matrix power $A^k$ | $A$ multiplied by itself $k$ times; entry $(i,j)$ counts walks of length $k$ |

## Worked examples

### Example 1: edges and degrees in complete and complete bipartite graphs (6 marks)

A complete graph $K_7$ and a complete bipartite graph $K_{3,5}$ are given. Find the number of edges and the degree of each vertex in both graphs.

Solution: For $K_7$, edges $=\dfrac{7\times 6}{2}=21$ (M1 A1) and each vertex has degree $6$ (A1). For $K_{3,5}$, edges $=3\times 5=15$ (M1 A1) and the degrees are $5$ for the three vertices in one part and $3$ for the five vertices in the other part (A1).

### Example 2: complement of a graph (4 marks)

A simple graph $G$ has $10$ vertices and $23$ edges. Find the number of edges and the total degree sum of $\overline{G}$.

Solution: $K_{10}$ has $\dfrac{10\times 9}{2}=45$ edges (M1). So $\overline{G}$ has $45-23=22$ edges (A1). $G$ has degree sum $2\times 23=46$ (M1). Each vertex has degree $9-d$ in $\overline{G}$, so the degree sum of $\overline{G}$ is $10\times 9-46=90-46=44$, which equals $2\times 22$ (A1).

### Example 3: adjacency matrix and walks (5 marks)

The graph $G$ has vertices $1,2,3,4$ and edges $12,13,23,34$. Write down its adjacency matrix $A$. Find the number of walks of length $2$ from vertex $1$ to vertex $4$, and verify that the diagonal entries of $A^2$ give the degrees.

Solution: $A=\begin{pmatrix}0&1&1&0\\1&0&1&0\\1&1&0&1\\0&0&1&0\end{pmatrix}$ (M1 A1). Common neighbours of $1$ and $4$: $\{2,3\}\cap\{3\}=\{3\}$, so there is $1$ walk, namely $1\to3\to4$ (M1 A1). Squaring:

$$A^2=\begin{pmatrix}2&1&1&1\\1&2&1&1\\1&1&3&0\\1&1&0&1\end{pmatrix},$$

so the diagonal entries $2,2,3,1$ are the degrees of $1,2,3,4$ (M1). Check: sum of degrees $=8=2\times 4$ edges.

### Example 4: is a graph bipartite? (4 marks)

Show that a cycle $C_5$ is not bipartite, and that $K_{2,3}$ is bipartite.

Solution: In $C_5$, colour one vertex red (B1). Its two neighbours must be blue (M1). Working round the cycle, the fourth vertex must be red and the fifth must be blue, but the fifth is also a neighbour of the first red vertex, a contradiction (A1). So $C_5$ has an odd cycle and is not bipartite. For $K_{2,3}$, put the two vertices in $X$ and the three in $Y$; every edge joins $X$ to $Y$, so the graph is bipartite (A1).

## Exam technique and mark-scheme wording

- "Write down an adjacency matrix" means write the matrix directly; show the row labels or state the vertex order so the reader can follow the rows.
- "Use your adjacency matrix to find the number of walks of length 2 from $P$ to $Q$" — the mark is for evaluating the $(P,Q)$ entry of $A^2$, not for the whole of $A^2$. Show $(A^2)_{PQ}=\sum_k a_{Pk}a_{kQ}$ or list the common neighbours.
- "Show that $G$ is bipartite" earns marks for giving the two sets explicitly, e.g. $X=\{A,C,E\}$, $Y=\{B,D,F\}$, and saying every edge joins one set to the other.
- "Show that $G$ is not bipartite" needs a reason: find an odd cycle, or use the colouring argument and state the contradiction.
- For complements, quote $\deg_{\overline{G}}(v)=n-1-\deg_G(v)$ and \ $e(\overline{G})=\binom{n}{2}-e(G)$ and substitute.
- AO2 reasoning is tested when you explain why a graph with a triangle cannot be bipartite or why a degree sequence forces an odd cycle.

## Common examiner mistakes

1. Forgetting to halve $n(n-1)$ when counting the edges of $K_n$; the correct value is $\frac{n(n-1)}{2}$, e.g. $K_6$ has $15$ edges, not $30$.
2. Giving degrees $m$ and $n$ the wrong way round for $K_{m,n}$: a vertex in the part of size $m$ has degree $n$.
3. Saying "bipartite" when the graph contains a triangle or any odd cycle; an odd cycle rules out bipartiteness.
4. Using $n-d$ instead of $n-1-d$ for the degree in the complement; the vertex itself is excluded from its own neighbours.
5. Treating $A^2_{ij}$ as the number of edges between $i$ and $j$; entries of $A^2$ count walks of length $2$.
6. Forgetting that the adjacency matrix of a simple graph has $0$ on the diagonal, or writing only the upper triangle of a symmetric matrix.
7. Claiming the complement of a bipartite graph is bipartite; this is false in general (for example, the complement of the star $K_{1,3}$ is $K_3$ plus an isolated vertex, and $K_3$ is not bipartite).

## Self-check quiz

1. How many edges does $K_9$ have?
2. State the degree of each vertex of $K_{4,6}$ and the number of edges.
3. A simple graph $G$ has $8$ vertices and $17$ edges. How many edges does $\overline{G}$ have?
4. A graph $G$ on $12$ vertices has a vertex $v$ of degree $4$. State $\deg_{\overline{G}}(v)$.
5. Write down the adjacency matrix of $K_3$ with vertices $1,2,3$.
6. The graph $G$ has edges $12,13,23,34$. How many walks of length $2$ go from vertex $2$ to vertex $4$?
7. A graph on $5$ vertices contains a cycle $C_3$. State, with a reason, whether it can be bipartite.
8. For which $n\le 5$ can a self-complementary graph exist? Check the condition $n(n-1)$ divisible by $4$.

```youtube
id: rmhasdXpKVk
title: AQA Decision 1 6.01 Introducing Bipartite Graphs and Adjacency Matrices
channel: TLMaths
```

```youtube
id: rsF_EA8WLjo
title: OCR MEI MwA D: Graph Theory: 06 Complete Graphs
channel: TLMaths
```

## Self-check answers

1. $\dfrac{9\times 8}{2}=36$ edges. (1 mark)
2. Vertices in the part of size $4$ have degree $6$; vertices in the part of size $6$ have degree $4$; edges $=4\times 6=24$. (2 marks)
3. $\dfrac{8\times 7}{2}-17=28-17=11$ edges. (2 marks)
4. $11-4=7$. (1 mark)
5. $A=\begin{pmatrix}0&1&1\\1&0&1\\1&1&0\end{pmatrix}$. (1 mark)
6. Common neighbours of $2$ and $4$: $\{1,3\}\cap\{3\}=\{3\}$, so $1$ walk, $2\to3\to4$. (2 marks)
7. Not bipartite: $C_3$ is an odd cycle, and a bipartite graph has no odd cycle. (1 mark)
8. $n(n-1)$ divisible by $4$: $n=1$ (a single vertex), $n=4$ (a path on $4$ vertices, $3$ edges, complement is also a path) and $n=5$ ($5\times 4=20$, e.g. a 5-cycle is self-complementary). $n=2$ gives $2$ and $n=3$ gives $6$, not divisible by $4$. (2 marks)
