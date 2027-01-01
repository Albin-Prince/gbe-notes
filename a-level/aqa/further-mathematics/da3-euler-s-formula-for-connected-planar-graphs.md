**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA3.

## What you need to know

A graph is **planar** if it can be drawn in the plane so that no two edges cross. A drawing with no crossings is a **plane embedding**. The edges divide the plane into regions called **faces**; the unbounded region outside the drawing counts as one face (the **exterior face**).

**Analogy:** Think of a spider's web or a map of countries. The graph is the borders, and the faces are the countries. The "outside" beyond the edge of the map is one more country, which is why it must be counted.

### Euler's formula

**Theorem.** For a connected planar graph drawn with $V$ vertices, $E$ edges and $F$ faces,

$$V - E + F = 2$$

where $F$ counts the exterior face.

**Proof idea (by induction on the number of edges).** Start with a single vertex: $V = 1$, $E = 0$, $F = 1$, and $1 - 0 + 1 = 2$. Now build the graph one edge at a time. If a new edge leads to a new vertex, $V$ and $E$ both rise by 1 and $F$ does not change, so $V - E + F$ stays the same. If a new edge joins two existing vertices in the same face, it splits that face into two, so $E$ and $F$ both rise by 1 and again $V - E + F$ does not change. Any connected graph can be built this way from a single vertex. So the value is always 2.

### Consequences for simple planar graphs

For a simple connected planar graph with $V \ge 3$:

1. **Face lengths.** The length of a face is the number of edges around its boundary. Each edge has two sides and borders two faces (possibly the same face twice), so the sum of all face lengths is $2E$.
2. **Triangular faces are the smallest.** In a simple graph with $V \ge 3$, every face has length at least 3, so $3F \le 2E$.
3. **Edge bound.** Combine $3F \le 2E$ with $F = 2 - V + E$: $3(2 - V + E) \le 2E$, which gives $E \le 3V - 6$.
4. **Bipartite bound.** In a bipartite graph every cycle is even, so every face has length at least 4 and $4F \le 2E$. Together with Euler's formula this gives $E \le 2V - 4$.
5. **A low-degree vertex always exists.** A simple planar graph has a vertex of degree at most 5. If every degree were at least 6, then $2E \ge 6V$, so $E \ge 3V$, which contradicts $E \le 3V - 6$.

These bounds prove that some graphs are **not** planar:

- $K_5$: $V = 5$, $E = 10$, but $3V - 6 = 9 < 10$, so $K_5$ is non-planar.
- $K_{3,3}$: $V = 6$, $E = 9$, bipartite, but $2V - 4 = 8 < 9$, so $K_{3,3}$ is non-planar.

### Numbered method for Euler's formula questions

1. Check the graph is connected. The formula does not hold for a disconnected graph.
2. Write down $V$ and $E$, counting carefully.
3. Rearrange to $F = 2 - V + E$.
4. State that the answer counts the exterior face. If the question asks for "regions inside the graph", subtract 1.
5. Check your answer is sensible: a tree has $F = 1$, and adding an edge inside a face adds one face.

### The dual graph

For a plane graph, put a vertex in each face, including the exterior face, and join two new vertices by an edge when the faces share an edge. The result is the **dual graph**. It has $F$ vertices and $E$ edges, and its faces are the vertices of the original graph. Duality explains the symmetry in Euler's formula: $V$ and $F$ swap.

## Key terms

| Term | Meaning |
| --- | --- |
| Planar graph | A graph that can be drawn in the plane with no crossing edges |
| Plane embedding | A particular drawing of a planar graph with no crossings |
| Face | A region of the plane cut off by the edges of a plane graph |
| Exterior face | The unbounded region outside the graph; it counts as one face |
| Length of a face | The number of edges on its boundary |
| Euler's formula | For a connected planar graph, $V - E + F = 2$ |
| Dual graph | Graph with a vertex for each face and an edge for each shared edge |
| Edge bound | For a simple planar graph with $V \ge 3$, $E \le 3V - 6$ |
| Bipartite bound | For a simple bipartite planar graph, $E \le 2V - 4$ |
| Non-planar graph | A graph that cannot be drawn without crossing edges |

## Worked examples

### Example 1: counting faces (4 marks)

A connected planar graph has 8 vertices and 13 edges. Find the number of faces of a plane drawing. Explain how many of these faces are inside the graph.

Solution:
Substitute into Euler's formula: $8 - 13 + F = 2$ (M1). So $F = 2 - 8 + 13 = 7$ (A1). This includes the exterior face (M1). So there are $7 - 1 = 6$ faces inside the graph (A1).

### Example 2: proving non-planarity with the edge bound (5 marks)

Show that $K_{3,3}$ is not planar, stating any result you use.

Solution:
$K_{3,3}$ has $V = 6$ vertices and $E = 3\times 3 = 9$ edges (M1). It is bipartite, so every cycle has even length and every face in a plane drawing would have length at least 4. Hence $4F \le 2E = 18$, so $F \le 4.5$ (M1). Euler's formula gives $F = 2 - V + E = 2 - 6 + 9 = 5$ (M1). Five faces would need $4\times 5 = 20 \le 18$, impossible (A1). So $K_{3,3}$ is not planar (A1).

### Example 3: faces of equal length (5 marks)

A simple connected planar graph is drawn so that every face, including the exterior, is a triangle. Given that $V = 7$, find $E$ and $F$.

Solution:
Every face is a triangle, so each face length is 3 and $3F = 2E$ (M1), so $F = \frac{2E}{3}$.
Euler's formula: $7 - E + \frac{2E}{3} = 2$ (M1). So $7 - \frac{E}{3} = 2$, giving $\frac{E}{3} = 5$ (M1) and $E = 15$ (M1). Then $F = \frac{2\times 15}{3} = 10$ (A1). Check: $7 - 15 + 10 = 2$ and $E = 15 = 3(7) - 6$.

### Example 4: a tree and the exterior face (4 marks)

A tree has 15 vertices. Find the number of faces in a plane drawing, and show that in general a tree has one face.

Solution:
A tree on 15 vertices has $E = 14$ edges (M1). Euler's formula: $F = 2 - V + E = 2 - 15 + 14 = 1$ (A1).
In general a tree on $n$ vertices has $n-1$ edges, so $F = 2 - n + (n-1) = 1$ (M1). There is no cycle, so the edges cut the plane into no separate pieces, and the single face is the exterior face (A1).

## Exam technique and mark-scheme wording

- Write the formula, then substitute. A method mark is usually available for $F = 2 - V + E$ or for $V - E + F = 2$.
- Answer the question asked. "Faces" includes the exterior face; "regions inside the graph" does not. Add one sentence to say which you have given.
- Before using Euler's formula, state "the graph is connected". For a disconnected graph with $c$ components the formula becomes $V - E + F = 1 + c$.
- To show a graph is non-planar with a bound, state the bound ($E \le 3V-6$, or $E \le 2V-4$ for bipartite), compute the right-hand side, and compare with $E$. A comparison without the inequality stated earns no reasoning mark.
- Remember the condition $V \ge 3$ and "simple" for $E \le 3V - 6$. A multigraph with multiple edges can exceed it.
- A face-length argument needs "each edge is counted twice", giving $\sum(\text{face lengths}) = 2E$.
- Marks for AO2 questions often come from combining two facts: Euler's formula and $3F \le 2E$.

## Common examiner mistakes

1. **Forgetting the exterior face.** A plane drawing with 6 regions inside has $F = 7$.
2. **Using Euler's formula on a disconnected graph.** It needs the graph to be connected.
3. **Writing $E \le 3V - 6$ for a bipartite graph.** Bipartite graphs have the sharper bound $E \le 2V - 4$ because their faces have length at least 4.
4. **Applying $E \le 3V - 6$ when $V = 1$ or $2$.** The bound needs $V \ge 3$ and a simple graph.
5. **Counting faces from the picture only and missing the outside.** Count regions of the plane, not enclosed regions only.
6. **Claiming a graph is planar because it "looks" crossing-free.** A planar graph can be redrawn; a non-planar graph cannot, however hard you try.
7. **Using $3F = 2E$ when faces have different lengths.** It is an inequality $3F \le 2E$ unless every face is a triangle.
8. **Mixing up vertices and faces in the dual.** The dual swaps them, and has the same number of edges.

## Self-check quiz

1. State Euler's formula for a connected planar graph, defining each symbol.
2. A connected planar graph has $V = 6$ and $E = 10$. Find $F$.
3. A simple planar graph has 10 vertices. What is the largest possible number of edges?
4. What is the largest number of edges in a simple bipartite planar graph with 10 vertices?
5. Why does $K_5$ fail to be planar by the edge bound?
6. A tree has $n$ vertices. What is its number of faces in a plane drawing?
7. In a plane drawing of a simple planar graph every face has length at least 3. What inequality on $F$ and $E$ does this give, and how does it combine with Euler's formula?
8. A connected planar graph has $F = 5$ and $V = 4$. Find $E$ and say whether $V - E + F = 2$ holds for a disconnected graph with 2 components and $V = 4$, $E = 2$.

## Self-check answers

1. $V - E + F = 2$, where $V$ is the number of vertices, $E$ the number of edges and $F$ the number of faces including the exterior face.
2. $F = 2 - V + E = 2 - 6 + 10 = 6$.
3. $E \le 3V - 6 = 3(10) - 6 = 24$.
4. $E \le 2V - 4 = 2(10) - 4 = 16$.
5. For $K_5$, $V = 5$ and $E = 10$, but $3V - 6 = 9$. Since $10 > 9$, $K_5$ breaks the bound, so it is not planar.
6. $F = 2 - n + (n-1) = 1$.
7. $3F \le 2E$. With $F = 2 - V + E$ this gives $3(2 - V + E) \le 2E$, so $E \le 3V - 6$.
8. $E = V + F - 2 = 4 + 5 - 2 = 7$. For the disconnected graph with 2 components, $V - E + F = 1 + c = 3$, not 2, so it fails.
