**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA1.

## What you need to know

A **graph** is a set of **vertices** (dots) joined by **edges** (lines). Edges are undirected unless we say otherwise. A graph is a model of "things and the connections between them": cities and roads, people and friendships, rooms and doors. In the language of graphs, "what is connected to what" is the only thing that matters, not the drawing.

**Analogy:** A graph is like a tube map. The stations are vertices and the tube lines between them are edges. Stretching or bending the map, or renaming the stations, does not change the network of connections.

### The basic words

1. The **order** of a graph is its number of vertices, written $V$.
2. The **size** of a graph is its number of edges, written $E$.
3. The **degree** of a vertex is the number of edge ends at that vertex. A **loop** (an edge from a vertex to itself) counts twice at its vertex.
4. Two vertices are **adjacent** (or **neighbours**) if an edge joins them.
5. A **multiple edge** is a pair of edges joining the same two vertices. A **simple graph** has no loops and no multiple edges.
6. A **subgraph** is a graph made from some vertices of $G$ and some edges of $G$ whose ends are both kept. A subgraph **spans** $G$ if it keeps every vertex.
7. The **complement** $\overline{G}$ of a simple graph $G$ has the same vertices, and two vertices are adjacent in $\overline{G}$ exactly when they are not adjacent in $G$.

### Walks, trails, paths and cycles

These four words are tested often, so learn the exact difference.

- A **walk** is a sequence of vertices joined by edges. Vertices and edges may repeat.
- A **trail** is a walk with no repeated edge. Vertices may repeat.
- A **path** is a walk with no repeated vertex, so no edge repeats either.
- A **cycle** (or **circuit**) starts and ends at the same vertex and repeats no other vertex.

Numbered test for a sequence $v_0, e_1, v_1, \dots, e_k, v_k$: check edges first. If an edge appears twice, it is only a walk. Then check vertices: if one repeats (other than the start and end), it is a trail, not a path. If the walk returns to its start with no other repeat, it is a cycle.

### Handshaking lemma

Each edge has two ends, so counting edge ends over all vertices gives twice the number of edges:

$$\sum_{\text{vertices}} \deg(v) = 2E$$

Consequences:

1. The sum of the degrees is always even, so the number of odd-degree vertices is even.
2. A graph cannot have exactly one vertex of odd degree. This gives a quick way to show a degree list is impossible.
3. A graph with $V$ vertices in which every vertex has degree $d$ is **regular**, and then $2E = Vd$. In particular, a 3-regular (cubic) graph has an even number of vertices.

### Special graphs and families

- The **complete graph** $K_n$ joins every pair of vertices. Every vertex has degree $n-1$, and $E = \binom{n}{2} = \frac{n(n-1)}{2}$.
- The **cycle graph** $C_n$ is a single cycle through $n$ vertices; every vertex has degree 2 and $E = n$.
- A **tree** is a connected graph with no cycles. A tree on $n$ vertices always has exactly $n-1$ edges, and there is exactly one path between any two vertices.
- A **bipartite graph** has its vertices split into two sets so that every edge joins a vertex of one set to a vertex of the other. It has no odd cycle. $K_{m,n}$ is the complete bipartite graph with parts of sizes $m$ and $n$; it has $mn$ edges.
- A **connected** graph has a path between every pair of vertices. The **components** of a graph are its separate connected pieces.
- A **planar graph** can be drawn in the plane with no edges crossing. A **face** is a region cut off by edges, and the outside region counts as a face.

### Method: find the degree of every vertex

1. Write the vertices of the graph in a list.
2. For each vertex, count the edges that touch it. Count a loop as 2.
3. Check that the total is $2E$. If not, you have missed an edge or double-counted a non-loop edge.

## Key terms

| Term | Meaning |
| --- | --- |
| Vertex | A point of the graph, also called a node |
| Edge | A line joining two vertices |
| Order | The number of vertices of the graph |
| Size | The number of edges of the graph |
| Degree | The number of edge ends at a vertex, counted with loops twice |
| Adjacent | Joined by an edge |
| Simple graph | A graph with no loops and no multiple edges |
| Walk | A sequence of vertices joined by edges; repeats allowed |
| Trail | A walk with no repeated edge |
| Path | A walk with no repeated vertex |
| Cycle | A walk that starts and ends at the same vertex with no other repeat |
| Tree | A connected graph with no cycles; it has $n-1$ edges |
| Connected graph | A graph with a path between every pair of vertices |
| Complement | Same vertices; edges are the pairs that are not edges of the original graph |

## Worked examples

### Example 1: degrees and the handshaking lemma (6 marks)

A simple graph has vertices $A, B, C, D, E$ with degrees $3, 3, 2, 2, 2$. (a) State the size of the graph. (b) Show that a simple graph cannot have degree sequence $3, 3, 3, 2, 1$.

Solution:
(a) $\sum \deg = 3+3+2+2+2 = 12$ (M1). By the handshaking lemma $2E = 12$, so $E = 6$ (A1).

(b) The sum is $3+3+3+2+1 = 12$, which is even, so the handshaking lemma alone allows it (M1). There are four odd-degree vertices, also an even number. Now use simplicity: the vertex $E$ of degree 1 joins one vertex, say $A$ (M1). Each of the three degree-3 vertices must join all others apart from possibly one: $A$ is already joined to $E$, and the three degree-3 vertices need 3 edges each among the 5 vertices. A vertex of degree 3 in a 5-vertex simple graph misses exactly one other vertex. Vertex $E$ has degree 1, so it is missed by 3 of the 4 others, which means the three degree-3 vertices cannot all have degree 3 (A1). So no simple graph has this sequence (A1).

### Example 2: edges of complete and complete bipartite graphs (3 marks)

Find the number of edges of $K_7$ and of $K_{3,5}$, and state the degree of each vertex.

Solution:
For $K_7$: every vertex joins the other 6, so degree $6$, and $E = \frac{7\times 6}{2} = 21$ (M1 A1).
For $K_{3,5}$: vertices in the part of size 3 have degree 5, vertices in the part of size 5 have degree 3, and $E = 3\times 5 = 15$ (A1).

### Example 3: classifying walks (4 marks)

In the graph with edges $AB, BC, CD, DA, AC$, decide whether $A \to B \to C \to A \to D$ is a trail, and whether $B \to C \to A \to B$ is a cycle.

Solution:
$A \to B \to C \to A \to D$ uses edges $AB, BC, CA, AD$ (M1). No edge repeats (M1). Vertex $A$ repeats, so it is a trail but not a path (A1).
$B \to C \to A \to B$ uses $BC, CA, AB$, starts and ends at $B$ and repeats no other vertex, so it is a cycle of length 3 (A1).

### Example 4: a tree (4 marks)

A tree has 12 vertices. State its size. A connected graph has 12 vertices and 13 edges. Explain why it is not a tree and state how many edges must be removed to leave a spanning tree.

Solution:
A tree on $n$ vertices has $n-1$ edges, so $E = 11$ (A1).
The connected graph has $E = 13$, and $13 > 11$, so it has more edges than a tree on 12 vertices. A connected graph with $n$ vertices is a tree if and only if it has $n-1$ edges, so this graph contains at least one cycle (M1 A1).
A spanning tree on 12 vertices has 11 edges, so $13 - 11 = 2$ edges must be removed (A1).

## Exam technique and mark-scheme wording

- Define words exactly as the spec does. "A trail has no repeated edge; a path has no repeated vertex" earns the mark. "A trail does not visit a vertex twice" is wrong and loses it.
- When asked to prove a degree list is impossible, quote the **handshaking lemma** or "sum of degrees $= 2E$ is even", then give the calculation. Two marks are usually: one for the even-sum check or the count of odd vertices, one for the conclusion with a reason.
- "Explain why no such graph exists" means: state the necessary condition, show it fails, conclude. A bare "it does not work" gains nothing.
- For a simple graph, "degree of a vertex is at most $n-1$" is a standard reason, and "a simple graph with $n$ vertices has at most $\frac{n(n-1)}{2}$ edges" is another.
- In a tree question, quote "a tree on $n$ vertices has $n-1$ edges" and "a connected graph with $n$ vertices and $n-1$ edges is a tree".
- AO2 marks come from using the degree sum to deduce a value, not from reciting the formula.
- A loop adds 2 to the degree of its vertex. State this explicitly when the graph has loops.

## Common examiner mistakes

1. **Loop counted once.** A loop contributes 2 to the degree, because it has two ends at the same vertex.
2. **Path and trail mixed up.** A trail may revisit a vertex; a path may not.
3. **Counting edges of $K_n$ as $n(n-1)$.** Each edge has two ends, so the answer is $\frac{n(n-1)}{2}$.
4. **Forgetting that the number of odd-degree vertices is even.** A list with one or three odd degrees cannot occur.
5. **Using "connected" when only some pairs are joined.** Connected means every pair of vertices has a path between them.
6. **Saying a tree can have $n$ edges.** A tree on $n$ vertices has exactly $n-1$ edges.
7. **Treating isomorphic drawings as different reaches of a graph.** Renaming vertices gives the same structure; count degrees and cycles, not positions on the page.
8. **Ignoring the simple-graph condition.** A degree list can pass the handshaking test and still fail because a simple graph cannot have a vertex of degree above $n-1$.

## Self-check quiz

1. State the order and size of $K_5$.
2. Find the degree of each vertex of the graph with edges $AB, BC, CD, DA, AC$. Is the graph simple? Is it regular?
3. The degrees of a graph are $4, 3, 3, 2, 2, 2$. Find the size of the graph.
4. Explain why there is no graph with exactly three odd-degree vertices.
5. A tree has 25 vertices. How many edges does it have?
6. What is the difference between a trail and a path?
7. In a graph where every vertex has degree 4 and $V = 9$, how many edges are there?
8. A connected graph has 6 vertices and 7 edges. How many edges must be removed to leave a spanning tree?

```youtube
id: E7pzYQ9YbrE
title: OCR MEI MwA D: Graph Theory: 01 Introduction to Graph Theory
channel: TLMaths
```

```youtube
id: ynyfjYk2tHI
title: OCR MEI MwA D: Graph Theory: 10 Order / Degree of a Vertex
channel: TLMaths
```

## Self-check answers

1. Order $V = 5$; size $E = \frac{5\times 4}{2} = 10$.
2. Degrees: $\deg A = 3$ ($AB, AC, AD$), $\deg B = 2$, $\deg C = 3$, $\deg D = 2$. It is simple (no loops or repeated pairs), and not regular because degrees are not all equal. Check: sum $= 10 = 2E$ with $E = 5$.
3. Sum $= 4+3+3+2+2+2 = 16$, so $E = 8$.
4. Each edge contributes 2 to the degree sum, so the sum is even. Odd degrees can only occur in pairs for the sum to stay even, so the number of odd-degree vertices is even.
5. $E = 25 - 1 = 24$.
6. A trail has no repeated edge but may repeat vertices; a path repeats no vertex at all.
7. $2E = 9\times 4 = 36$, so $E = 18$.
8. A spanning tree on 6 vertices has $6-1 = 5$ edges, so $7 - 5 = 2$ edges must be removed.
