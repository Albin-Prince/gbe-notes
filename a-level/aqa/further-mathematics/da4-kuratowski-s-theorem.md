**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA4.

## What you need to know

Some graphs cannot be drawn in the plane without crossing edges. $K_5$ (five vertices, all joined) and $K_{3,3}$ (two sets of three vertices, every vertex in one set joined to every vertex in the other) are the two smallest such graphs. **Kuratowski's theorem** says they are the only obstructions: every non-planar graph hides a stretched copy of one of them.

**Analogy:** Think of a forbidden ingredient in a recipe. A graph is non-planar exactly when, somewhere inside it, you can find the "ingredient" $K_5$ or $K_{3,3}$, perhaps with some edges lengthened by extra vertices. Adding extra dots along an edge does not make a crossing disappear, just as stretching a rubber band does not change a tangle.

### Subdivisions and suppressing vertices

1. A **subdivision** of a graph is made by replacing one or more edges with paths: each chosen edge $AB$ becomes $A \to X \to B$ with a new vertex $X$ of degree 2. You can subdivide an edge more than once, giving longer paths.
2. A graph is **homeomorphic** to another graph if one is a subdivision of the other. In practice this means: ignore all vertices of degree 2, look at the remaining "junction" vertices and how they are joined, and compare that with the original graph.
3. **Suppressing a degree-2 vertex** $X$ with neighbours $A$ and $B$ means removing $X$ and its two edges and adding the single edge $AB$. Doing this to every degree-2 vertex turns a subdivision back into the graph it came from.
4. A **subgraph** of $G$ is any graph formed from some of the vertices and some of the edges of $G$ (an edge is kept only if both its ends are kept).

### Kuratowski's theorem

**Theorem (Kuratowski).** A graph is planar if and only if it has no subgraph that is a subdivision of $K_5$ or $K_{3,3}$.

In words: a graph is non-planar exactly when you can find, inside it, five "junction" vertices all joined to each other by paths that do not share vertices, or six "junction" vertices split into two sets of three with a path between every pair in different sets, again with paths meeting only at their ends.

The two forbidden graphs are:

- $K_5$: $V = 5$, $E = 10$, every vertex of degree 4. It breaks the Euler bound, since $3(5) - 6 = 9 < 10$.
- $K_{3,3}$: $V = 6$, $E = 9$, bipartite, every vertex of degree 3. It breaks the bipartite bound, since $2(6) - 4 = 8 < 9$.

### Numbered method: use Kuratowski's theorem

1. Remove any vertices and edges you do not need, but keep every edge you need to build the forbidden shape.
2. Suppress every vertex of degree 2 (replace two edges in a line by one edge). This gives the reduced subgraph.
3. If the reduced subgraph is $K_5$ or $K_{3,3}$, the graph is non-planar. State which one and describe where it sits in the graph.
4. If the graph has at most 4 vertices, it is always planar (neither forbidden graph fits), so no test is needed.
5. If the graph is simple with $V \ge 3$ and $E \le 3V - 6$ (or $E \le 2V - 4$ if bipartite), the bound alone does not decide. You must find a subdivision of $K_5$ or $K_{3,3}$, or give a plane drawing to show the graph is planar.
6. To prove a graph is planar: give a drawing with no crossings, or build it from planar pieces joined at single vertices or along edges.

### How this links to Euler's formula

- The edge bounds prove $K_5$ and $K_{3,3}$ are non-planar.
- But subdividing an edge adds a vertex and an edge while lowering $E$ relative to $V$, so a subdivision of $K_{3,3}$ or $K_5$ may pass every edge-bound test and still be non-planar. Kuratowski's theorem catches these.
- Planarity is unchanged by subdivision: a subdivision of a planar graph is planar, and a subdivision of a non-planar graph is non-planar.

## Key terms

| Term | Meaning |
| --- | --- |
| Subdivision | Graph made by replacing edges with paths through new degree-2 vertices |
| Homeomorphic graphs | Graphs that become the same after suppressing degree-2 vertices |
| Suppress a vertex | Replace a degree-2 vertex and its two edges by one edge joining its neighbours |
| Subgraph | Graph built from some vertices and some edges of a graph |
| Kuratowski's theorem | A graph is planar if and only if it has no subgraph that is a subdivision of $K_5$ or $K_{3,3}$ |
| $K_5$ | Complete graph on five vertices: 5 vertices, 10 edges, all degrees 4 |
| $K_{3,3}$ | Complete bipartite graph with parts of size 3: 6 vertices, 9 edges, all degrees 3 |
| Planar graph | A graph that can be drawn in the plane with no crossing edges |
| Non-planar graph | A graph that has no crossing-free drawing |
| Edge bound | For a simple planar graph with $V \ge 3$, $E \le 3V - 6$ |
| Bipartite bound | For a simple bipartite planar graph, $E \le 2V - 4$ |

## Worked examples

### Example 1: a subdivided $K_5$ (4 marks)

The graph $H$ is made from $K_5$ by adding a new vertex $X$ on one edge, so that edge is replaced by two edges through $X$. Show that $H$ is non-planar.

Solution:
$X$ has degree 2 and its two neighbours are adjacent to each other in $K_5$; suppressing $X$ replaces the two edges by the original edge of $K_5$ (M1). The reduced graph is $K_5$ (A1). So $H$ contains a subdivision of $K_5$ as a subgraph (indeed, as the whole graph) (M1). By Kuratowski's theorem $H$ is non-planar (A1).

### Example 2: a graph that passes the edge bound (5 marks)

A bipartite graph has 7 vertices and 10 edges. It is made from $K_{3,3}$ by subdividing one edge once. Show that the edge bound does not prove non-planarity, but Kuratowski's theorem does.

Solution:
For a bipartite graph, $E \le 2V - 4 = 2(7) - 4 = 10$ (M1). Here $E = 10$, so the bound is met exactly and does not show the graph is non-planar (A1).
The new vertex has degree 2 (M1). Suppressing it turns the two edges back into one edge and gives $K_{3,3}$ (A1). So the graph contains a subdivision of $K_{3,3}$, and by Kuratowski's theorem it is non-planar (A1).

### Example 3: using Kuratowski on a larger graph (4 marks)

A simple graph has 8 vertices: four vertices $A, B, C, D$ forming a cycle, four vertices $W, X, Y, Z$ each joined to all of $A, B, C, D$ and to no other vertex. Decide whether the graph is planar.

Solution:
The four vertices $W, X, Y, Z$ together with $A, B, C$ contain every edge between $\{W, X, Y, Z\}$ and $\{A, B, C\}$: that is 12 edges, and it is $K_{4,3}$ (M1 A1). Inside $K_{4,3}$, take the three vertices $W, X, Y$ and the three vertices $A, B, C$: every one of the first three is joined to every one of the last three, which is $K_{3,3}$ (M1). So the graph contains a $K_{3,3}$ subgraph and is non-planar by Kuratowski's theorem (A1).

### Example 4: a planar graph (3 marks)

A graph has 4 vertices and 6 edges, so it is $K_4$. State whether it is planar and explain why no Kuratowski obstruction can occur.

Solution:
$K_4$ is planar: draw a triangle with the fourth vertex inside and joined to all three corners (A1).
Neither forbidden graph fits: $K_5$ needs 5 vertices and $K_{3,3}$ needs 6, and subdividing only adds vertices (M1). With 4 vertices no subgraph can be a subdivision of $K_5$ or $K_{3,3}$, so Kuratowski's theorem gives no obstruction and the graph is planar (A1).

## Exam technique and mark-scheme wording

- Quote the theorem correctly: "a graph is planar if and only if it contains no subdivision of $K_5$ or $K_{3,3}$ as a subgraph". The words "subdivision", "subgraph", and both graphs must be there for a full statement mark.
- Show the reduction explicitly. "Suppressing the degree-2 vertex $X$ gives $K_{3,3}$" earns the mark; "it looks like $K_{3,3}$" does not.
- Name the forbidden graph. Saying "$K_5$" when the shape is $K_{3,3}$ loses the mark, so check the degrees: $K_5$ has five degree-4 vertices, $K_{3,3}$ has six degree-3 vertices in a bipartite pattern.
- If a bound already shows non-planarity, you may still quote Kuratowski, but the bound is shorter. If the bound fails to decide, do not stop: search for the forbidden subdivision.
- To show a graph is planar, give a drawing or an argument. Do not say "it has no $K_5$ or $K_{3,3}$ because I cannot find one". Explain that no subgraph can have the required structure, or draw it.
- Watch for extra edges and vertices. A subgraph may be small; you can ignore everything outside the forbidden shape.
- "Homeomorphic to $K_5$" and "contains a subdivision of $K_5$" mean the same thing.

## Common examiner mistakes

1. **Subdividing does not remove non-planarity.** Adding degree-2 vertices to $K_5$ or $K_{3,3}$ keeps the graph non-planar.
2. **Suppressing only some degree-2 vertices.** All of them along the paths must be suppressed before comparing with $K_5$ or $K_{3,3}$.
3. **Forgetting that only a subgraph is needed.** The forbidden shape can sit inside a much larger graph.
4. **Mistaking the two forbidden graphs.** $K_5$ is the 5-vertex complete graph, $K_{3,3}$ is the 6-vertex bipartite graph. Check degrees and bipartite structure.
5. **Using the edge bound to prove planarity.** $E \le 3V - 6$ is necessary, not sufficient. Many graphs satisfy it and are still non-planar.
6. **Claiming non-planarity for a graph that breaks the bound but is not simple.** $E \le 3V - 6$ needs a simple graph with $V \ge 3$.
7. **Saying Kuratowski gives a "method to draw the graph".** The theorem characterises planarity; it does not construct a drawing.
8. **Quoting the theorem without the "if and only if".** A graph is planar if it has no such subgraph, and also only if it has none.

## Self-check quiz

1. State Kuratowski's theorem.
2. What is a subdivision of a graph?
3. How many vertices and edges does $K_{3,3}$ have?
4. A graph is made from $K_{3,3}$ by adding a vertex in the middle of one edge. Explain why it is non-planar.
5. Does $E \le 3V - 6$ prove that a simple graph with $V = 6$, $E = 12$ is planar? Explain.
6. Is every graph with 4 vertices planar? Give a reason.
7. What do you get when you suppress every degree-2 vertex of a subdivision of $K_5$?
8. A graph contains $K_5$ as a subgraph. What can you conclude about its planarity?

## Self-check answers

1. A graph is planar if and only if it contains no subgraph that is a subdivision of $K_5$ or $K_{3,3}$.
2. A graph obtained by replacing one or more edges with paths through new vertices of degree 2.
3. $V = 6$ vertices (two sets of three) and $E = 3 \times 3 = 9$ edges.
4. The added vertex has degree 2. Suppressing it gives back $K_{3,3}$. So the graph is a subdivision of $K_{3,3}$, and by Kuratowski's theorem it is non-planar.
5. No. For $V = 6$ the bound gives $E \le 3(6) - 6 = 12$, so $E = 12$ meets the bound exactly. The bound is necessary, not sufficient; you would need to find a $K_5$ or $K_{3,3}$ subdivision or give a drawing.
6. Yes. A subdivision of $K_5$ needs at least 5 vertices and one of $K_{3,3}$ needs at least 6, so with 4 vertices there is no forbidden subgraph.
7. $K_5$.
8. It is non-planar, because $K_5$ is itself a subdivision of $K_5$.
