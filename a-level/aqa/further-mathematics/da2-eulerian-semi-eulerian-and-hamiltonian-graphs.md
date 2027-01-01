**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA2.

## What you need to know

Some graphs can be drawn in one stroke without lifting the pen or repeating a line. Others must be visited as a tour of all the points. These two ideas give two famous families of graphs: **Eulerian** graphs and **Hamiltonian** graphs.

**Analogy:** An Eulerian trail is a postman who must walk every street on his round exactly once. A Hamiltonian cycle is a visitor who must visit every house once, using any roads in between. The first is about edges, the second is about vertices.

### Eulerian graphs

A connected graph is **Eulerian** if it has a trail that uses every edge exactly once and ends at its starting vertex. Such a trail is an **Eulerian trail** (or Eulerian circuit).

**Theorem.** A connected graph is Eulerian if and only if every vertex has even degree.

Reason: every time the trail arrives at a vertex it also leaves, so each visit uses edges in pairs and the degree is even. The reverse direction is built by starting at any vertex and following unused edges until you cannot; you must return to the start, and if unused edges remain you splice in another closed trail at a vertex of the first trail that has unused edges.

A connected graph is **semi-Eulerian** if it has a trail that uses every edge exactly once but starts and ends at different vertices.

**Theorem.** A connected graph is semi-Eulerian if and only if it has exactly two vertices of odd degree. The trail must start at one odd vertex and end at the other.

So the classification of a connected graph is:

1. All degrees even: Eulerian.
2. Exactly two odd degrees: semi-Eulerian.
3. More than two odd degrees: neither, and the edges cannot be covered in one trail.

The rule also tells you the end points of any Eulerian trail, and it is the basis of route inspection (the Chinese postman problem), where odd vertices are paired up by repeating paths.

### Hamiltonian graphs

A **Hamiltonian cycle** is a cycle that visits every vertex exactly once and returns to the start. A graph with such a cycle is **Hamiltonian**. A **Hamiltonian path** visits every vertex exactly once without returning to its start.

Unlike Eulerian graphs, there is no simple "if and only if" degree test for Hamiltonian graphs. Three usable tools are:

1. **Necessary condition (cut vertices).** If a graph is Hamiltonian, then removing any one vertex leaves it connected. More generally, removing $k$ vertices leaves at most $k$ components. So if some vertex disconnects the graph (a cut vertex), or one vertex of degree 1 exists, there is no Hamiltonian cycle.
2. **Necessary condition (degree 1).** A graph with $n \ge 3$ and a vertex of degree 1 is not Hamiltonian, because that vertex would need both its two cycle edges but has only one.
3. **Sufficient condition (Dirac).** If a simple graph has $n \ge 3$ vertices and every vertex has degree at least $n/2$, then the graph is Hamiltonian (state it, do not prove it). Ore's version: if every pair of non-adjacent vertices has degrees summing to at least $n$, then the graph is Hamiltonian.

To prove a graph is Hamiltonian, just exhibit the cycle and write it out, for example $A \to B \to C \to D \to A$. To prove it is not, give a reason: a cut vertex, more components than vertices removed, or a degree-1 vertex.

### Eulerian versus Hamiltonian

- Eulerian: every **edge** exactly once (edges may be visited once each, vertices many times).
- Hamiltonian: every **vertex** exactly once (edges may be left out).
- Every Eulerian graph need not be Hamiltonian, and every Hamiltonian graph need not be Eulerian.
- A graph that is both must have all degrees even and a cycle through all vertices.

## Key terms

| Term | Meaning |
| --- | --- |
| Eulerian graph | Connected graph with a closed trail using every edge exactly once |
| Semi-Eulerian graph | Connected graph with a trail using every edge once, starting and ending at different vertices |
| Eulerian trail | The trail itself; it uses each edge exactly once |
| Odd vertex | A vertex of odd degree |
| Hamiltonian cycle | A cycle that visits every vertex exactly once and returns to its start |
| Hamiltonian path | A path that visits every vertex exactly once |
| Hamiltonian graph | A graph that has a Hamiltonian cycle |
| Cut vertex | A vertex whose removal disconnects the graph |
| Bipartite graph | A graph whose vertices split into two sets with edges only between the sets |
| Dirac's theorem | A simple graph with $n \ge 3$ vertices and minimum degree at least $n/2$ is Hamiltonian |
| Ore's theorem | A simple graph with $n$ vertices where every pair of non-adjacent vertices has degree sum at least $n$ is Hamiltonian |

## Worked examples

### Example 1: classify by degree (4 marks)

A connected graph has degrees $4, 3, 3, 2, 2, 2$. (a) State whether it is Eulerian, semi-Eulerian or neither, giving a reason. (b) Write down the possible start and end vertices of an Eulerian trail.

Solution:
(a) Count odd degrees: 3, 3, so exactly two odd vertices (M1). By the Eulerian trail theorem the graph is semi-Eulerian (A1).
(b) Any Eulerian trail must start at one of the odd vertices and end at the other (M1). The two vertices of degree 3 are the start and end, in either order (A1).

### Example 2: the bowtie graph (5 marks)

Two triangles $ABC$ and $CDE$ share the single vertex $C$. Show that the graph is Eulerian but not Hamiltonian.

Solution:
Degrees: $\deg A = \deg B = \deg D = \deg E = 2$ and $\deg C = 4$ (M1). Every vertex has even degree and the graph is connected, so it is Eulerian (A1). An Eulerian trail is $C \to A \to B \to C \to D \to E \to C$ (A1).
For a Hamiltonian cycle, removing $C$ leaves two separate components, triangles $ABC$ with $C$ removed and $CDE$ with $C$ removed, that is the edges $AB$ and $DE$ (M1). A Hamiltonian cycle would have to pass through $C$ only once, so it could not cover both pieces and return; more simply $C$ is a cut vertex, so no Hamiltonian cycle exists (A1).

### Example 3: Hamiltonian but not Eulerian (4 marks)

The graph on $A, B, C, D$ has edges $AB, BC, CD, DA, AC$. State whether it is Hamiltonian and whether it is Eulerian.

Solution:
The cycle $A \to B \to C \to D \to A$ visits every vertex once, so the graph is Hamiltonian (M1 A1).
Degrees: $\deg A = 3$, $\deg B = 2$, $\deg C = 3$, $\deg D = 2$ (M1). There are two odd vertices, so the graph is semi-Eulerian, not Eulerian: it has no closed trail using every edge once (A1).

### Example 4: Dirac's theorem (4 marks)

A simple graph has 8 vertices and every vertex has degree at least 4. Explain why the graph is Hamiltonian.

Solution:
Here $n = 8$, and $n/2 = 4$ (M1). The minimum degree is at least $4 = n/2$ (M1). The graph is simple with $n \ge 3$ (A1). So by Dirac's theorem the graph has a Hamiltonian cycle (A1).

## Exam technique and mark-scheme wording

- Quote the theorem with its condition: "connected and all degrees even" for Eulerian, "connected and exactly two odd vertices" for semi-Eulerian. The mark is for the condition as well as the label.
- If a question asks for the start and end of a trail, point to the two odd vertices, not to the highest-degree vertices.
- For "not Hamiltonian", give a reason that is checked. Acceptable: "removing vertex $C$ leaves 3 components, but removing 1 vertex from a Hamiltonian graph leaves at most 1 component", or "the vertex $A$ has degree 1, so $A$ cannot be on a cycle". "It is obvious from the picture" gains 0 marks.
- To show a graph is Hamiltonian, write the cycle with its starting vertex repeated at the end, for example $A \to B \to C \to D \to A$.
- State Dirac's theorem by name if you use it for an explanation mark; do not claim it is "if and only if". It is a sufficient condition only.
- Degree counts decide the Eulerian label, so show the degrees of all vertices first.
- For a disconnected graph, say "not connected, so neither Eulerian nor semi-Eulerian" before checking degrees.

## Common examiner mistakes

1. **Assuming every Eulerian graph is Hamiltonian.** The bowtie (two triangles sharing a vertex) is Eulerian but not Hamiltonian.
2. **Assuming every Hamiltonian graph is Eulerian.** A square with one diagonal is Hamiltonian and semi-Eulerian, not Eulerian.
3. **Giving the wrong number of odd vertices.** Count them all and remember the total is even. If there are four or more, the graph is neither Eulerian nor semi-Eulerian.
4. **Forgetting connectedness.** A graph with two separate Eulerian pieces has all even degrees but no single trail covers every edge.
5. **Using Dirac's theorem backwards.** A graph that fails Dirac's condition may still be Hamiltonian; the condition is sufficient, not necessary.
6. **Claiming a graph is not Hamiltonian without a proof.** A degree or cut-vertex argument is needed.
7. **Confusing visits of edges and vertices.** Eulerian is about edges, Hamiltonian is about vertices.
8. **Starting a semi-Eulerian trail at an even vertex.** It must start at one odd vertex and finish at the other.

## Self-check quiz

1. State the condition on the degrees of a connected graph for it to be Eulerian.
2. State the condition for a connected graph to have exactly one trail that uses every edge once but does not return to the start.
3. A connected graph has degrees $2, 2, 2, 3, 3$. Is it semi-Eulerian?
4. What is a Hamiltonian cycle?
5. A graph has 5 vertices and one of them has degree 1. Explain why it is not Hamiltonian.
6. State Dirac's theorem for a simple graph with $n$ vertices.
7. Give an example of a connected graph that is Eulerian but not Hamiltonian.
8. Does $K_4$ have a Hamiltonian cycle and is it Eulerian?

```youtube
id: MeWWFeJY_J0
title: AQA Decision 1 3.02 Eulerian, Semi-Eulerian and Not Eulerian Graphs
channel: TLMaths
```

```youtube
id: TSS8pMbEMpE
title: AQA Decision 1 8.03 The Travelling Salesperson Problem: An example of a Hamiltonian Cycle / Tour
channel: TLMaths
```

## Self-check answers

1. It is connected and every vertex has even degree.
2. It is connected and has exactly two vertices of odd degree; the trail starts at one and ends at the other.
3. Yes. There are exactly two odd-degree vertices, so it is semi-Eulerian.
4. A cycle that visits every vertex of the graph exactly once and returns to its starting vertex.
5. A degree-1 vertex can only be an end of a path and cannot have two edges of a cycle through it, so no cycle can pass through it. Hence no Hamiltonian cycle exists when the graph has 3 or more vertices.
6. A simple graph with $n \ge 3$ vertices and every vertex of degree at least $n/2$ is Hamiltonian.
7. Two triangles sharing one vertex: all degrees are even ($4$ at the shared vertex, $2$ elsewhere), so it is Eulerian, but removing the shared vertex leaves two components, so no Hamiltonian cycle exists.
8. $K_4$ has the cycle $A \to B \to C \to D \to A$, so it is Hamiltonian; every vertex has degree 3, which is odd, so it is not Eulerian.
