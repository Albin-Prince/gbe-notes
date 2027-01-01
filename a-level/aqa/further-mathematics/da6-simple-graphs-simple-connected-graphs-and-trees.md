**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA6.

## What you need to know

This note defines three kinds of graph that the rest of the discrete mathematics course relies on: **simple graphs**, **connected graphs**, and **trees**. You must be able to recognise them, prove their basic properties, and count edges and vertices in them.

**Analogy:** Think of a road map. A simple graph is a map with no loops and no two parallel roads between the same towns. A connected graph is a map where you can drive between any two towns. A tree is a connected map with no round trips — exactly one route between any two towns.

### 1. Simple graphs

A **simple graph** has no **loops** (edges that start and end at the same vertex) and no **multiple edges** (more than one edge joining the same pair of vertices).

- In a simple graph on $n$ vertices, every vertex has degree at most $n-1$.
- The maximum number of edges is $\dfrac{n(n-1)}{2}$, reached only by $K_n$.
- A simple graph with $n\ge 2$ has at least one vertex of degree at most $\frac{n-1}{2}$; this follows from the handshaking lemma.

The **handshaking lemma** says: the sum of the degrees of all vertices equals twice the number of edges,

$$\sum_{v}\deg(v)=2e.$$

Consequences: the number of odd-degree vertices is always even, and you can never have exactly three vertices of odd degree.

### 2. Connected graphs

A graph is **connected** if there is a path between every pair of vertices. If not, it is **disconnected**, and its **components** are the maximal connected subgraphs.

- A **walk** uses edges in order, with repeats allowed; a **trail** has no repeated edges; a **path** has no repeated vertices; a **cycle** is a closed path.
- A connected graph on $n$ vertices has at least $n-1$ edges, because a connected graph contains a spanning tree.
- A connected graph on $n$ vertices with exactly $n-1$ edges is a tree.
- Adding an edge to a connected graph never disconnects it; removing an edge can disconnect it only if the edge is a **bridge** (an edge not in any cycle).
- The **cycle rank** (also called the number of independent cycles) of a connected graph is $e-n+1$: each edge beyond the $n-1$ needed for a spanning tree creates one extra independent cycle.

### 3. Trees

A **tree** is a connected graph with no cycles. Equivalent descriptions:

1. A connected graph with no cycles.
2. A connected graph with exactly $n-1$ edges, where $n$ is the number of vertices.
3. A graph in which there is exactly one path between any two vertices.

**Theorem.** A tree on $n$ vertices has $n-1$ edges.

**Proof by induction on $n$.** For $n=1$, a tree has $0=1-1$ edges. Suppose every tree on $k$ vertices has $k-1$ edges. Take a tree $T$ on $k+1$ vertices. Because $T$ is acyclic, the graph has a vertex $v$ of degree $1$: follow a longest path, and its end vertex cannot have degree $2$ or more without creating a cycle or a longer path. Remove $v$ and its single edge. The result is still connected (paths that used $v$ went through its only edge) and acyclic, so it is a tree on $k$ vertices, with $k-1$ edges by the inductive hypothesis. Hence $T$ has $(k-1)+1=k$ edges. By induction, the result holds for all $n$.

**Further facts about trees:**

- Every tree with $n\ge 2$ vertices has at least two **leaves** (vertices of degree $1$).
- A **forest** with $n$ vertices and $c$ components has $n-c$ edges.
- Any connected graph has a **spanning tree**: a tree containing all its vertices. The minimum spanning tree of a weighted connected graph is found by Kruskal's or Prim's algorithm (see DB2).
- Adding one edge to a tree creates exactly one cycle; deleting one edge from a tree disconnects it.

## Key terms

| Term | Meaning |
| --- | --- |
| Simple graph | Graph with no loops and no multiple edges |
| Connected graph | Graph with a path between every pair of vertices |
| Component | Maximal connected subgraph of a graph |
| Tree | Connected graph with no cycles |
| Forest | Graph with no cycles (each component is a tree) |
| Leaf | Vertex of degree $1$ |
| Walk, trail, path | Edge sequence with repeats, without repeated edges, without repeated vertices |
| Cycle | Closed path with no repeated vertices except the start and end |
| Bridge | Edge whose removal disconnects the graph |
| Spanning tree | Tree that contains every vertex of a connected graph |
| Cycle rank | Number $e-n+1$ of independent cycles in a connected graph |
| Handshaking lemma | Sum of all degrees equals $2e$ |
| Subgraph | Graph formed from a subset of vertices and edges of another graph |

## Worked examples

### Example 1: edges and odd vertices (4 marks)

A simple connected graph has $9$ vertices and $12$ edges. Find its cycle rank. Explain why it cannot have exactly three vertices of odd degree.

Solution: Cycle rank $=e-n+1=12-9+1=4$ (M1 A1). By the handshaking lemma, the degree sum is $2e=24$ (M1), which is even, and the sum of an odd number of odd numbers is odd, so the number of odd-degree vertices must be even. Hence $3$ odd vertices are impossible (A1).

### Example 2: a tree with a given degree sequence (5 marks)

A tree has $8$ vertices. Five of its vertices have degree $1$, and two have degree $2$. Find the degree of the remaining vertex.

Solution: A tree on $8$ vertices has $8-1=7$ edges (M1). The degree sum is $2\times 7=14$ (M1). The known degrees sum to $5\times1+2\times2=9$ (M1). So the remaining vertex has degree $14-9=5$ (M1 A1). Check: the sequence $1,1,1,1,1,2,2,5$ sums to $14$ and has no odd degree total problem.

### Example 3: an impossible degree sequence (4 marks)

A student claims that a simple graph on $10$ vertices has degree sequence $3,3,3,3,2,2,2,1,1,1$. Explain why no such graph exists.

Solution: The degree sum is $4\times3+3\times2+3\times1=12+6+3=21$ (M1). By the handshaking lemma, the degree sum must equal $2e$, which is even (M1). Since $21$ is odd, no graph has this degree sequence (A1). A connected graph on $10$ vertices has an even degree sum of at least $2(10-1)=18$; the parity is the contradiction (B1).

### Example 4: forest with several components (4 marks)

A forest has $15$ vertices and $4$ components. How many edges has it? If one edge is added to connect two components, how many components and edges are there?

Solution: Each tree with $n_i$ vertices has $n_i-1$ edges, so the forest has $n-c=15-4=11$ edges (M1 A1). Adding an edge between two different components joins them into one tree, so the number of components becomes $3$ and the number of edges becomes $12$ (M1 A1). Check: $15-3=12$.

## Exam technique and mark-scheme wording

- "Prove that a tree with $n$ vertices has $n-1$ edges" expects an induction or a clear argument; the marks are for the base case, the induction hypothesis, removing a leaf, applying the hypothesis, and the conclusion. Write the words "by induction" explicitly.
- "Show the graph is a tree" needs both conditions: connected **and** no cycles (or connected with $n-1$ edges). Stating only "no cycles" earns no mark.
- "Find the number of edges" in a tree or forest: quote the formula $e=n-1$ (tree) or $e=n-c$ (forest) before substituting.
- Use AO2 reasoning when you justify why a degree sequence is impossible: write "by the handshaking lemma, the degree sum is even, but $21$ is odd".
- When a graph is described by a diagram, do not assume it is simple; check for loops and multiple edges before using $n-1$ results.

## Common examiner mistakes

1. Saying "no cycles" is enough to be a tree; a tree must also be connected.
2. Using $e=n-1$ for a disconnected forest; the correct formula is $e=n-c$.
3. Giving a tree an odd degree sum, or forgetting to double $e$ in the handshaking lemma.
4. Claiming a connected graph with $n$ vertices and $n-1$ edges might contain a cycle; it cannot, because the cycle rank is $e-n+1=0$.
5. Confusing a trail with a path: a trail may repeat vertices, a path may not.
6. Adding an edge inside one component of a forest creates a cycle instead of joining components.
7. Using "vertex of degree 0" as a leaf; a leaf has degree $1$.

## Self-check quiz

1. State the two conditions for a graph to be simple.
2. How many edges has a tree on $12$ vertices?
3. A forest has $20$ vertices and $5$ components. Find its number of edges.
4. A graph has $7$ vertices and degree sum $15$. Explain why no such graph exists.
5. A connected graph has $11$ vertices and $14$ edges. Find its cycle rank.
6. How many leaves has a path on $6$ vertices?
7. A tree has $10$ vertices. Six have degree $1$, two have degree $2$, and the rest have degree $k$. Find $k$.
8. Is a graph with degree sequence $3,2,2,1$ possible? Justify your answer.

```youtube
id: aWgHJ3aU7x0
title: AQA Decision 1 3.04 Simple Graphs
channel: TLMaths
```

```youtube
id: 4jjcxKwx4bM
title: OCR MEI MwA D: Graph Theory: 13 Trees and Cycles
channel: TLMaths
```

## Self-check answers

1. No loops and no multiple edges (no two edges joining the same pair of vertices). (1 mark)
2. $12-1=11$ edges. (1 mark)
3. $20-5=15$ edges. (1 mark)
4. By the handshaking lemma the degree sum must be $2e$, which is even; $15$ is odd. (1 mark)
5. $e-n+1=14-11+1=4$. (1 mark)
6. The two end vertices, so $2$ leaves. (1 mark)
7. Edges $=10-1=9$, degree sum $=18$ (M1). Known degrees: $6\times1+2\times2=10$ (M1), so the two remaining vertices share $18-10=8$, giving $k=4$ (A1).
8. Degree sum $=8$, even, so it is not ruled out. Check by drawing: a trail of $4$ vertices (path $P_4$) has degrees $1,2,2,1$, not $3,2,2,1$. Try the vertex of degree $3$ joined to the other three: the remaining vertices have degree $1$ each from that vertex, so the sequence would be $3,1,1,1$. To raise one to degree $2$ while keeping others at $2$ and $1$ is impossible because any extra edge adds $1$ to two vertices. So no simple graph has degree sequence $3,2,2,1$ (2 marks).
