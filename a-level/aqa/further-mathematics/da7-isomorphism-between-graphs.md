**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DA7.

## What you need to know

Two graphs are **isomorphic** if they have exactly the same structure, drawn differently or with the vertices renamed. This note teaches how to prove two graphs are isomorphic by giving a mapping, and how to prove they are not by finding an **invariant** that differs.

**Analogy:** Two road maps of the same town drawn in different styles are isomorphic: every junction on one matches a junction on the other, and every road matches a road. A map with a roundabout cannot match a map with a T-junction, because the shape of one junction differs.

### 1. The definition

Graphs $G$ and $H$ are **isomorphic**, written $G\cong H$, if there is a **one-to-one correspondence** (bijection) $f$ from the vertices of $G$ to the vertices of $H$ such that two vertices $u,v$ are adjacent in $G$ if and only if $f(u), f(v)$ are adjacent in $H$.

- The map $f$ must pair **every** vertex of $G$ with a distinct vertex of $H$, and it covers all of $H$.
- The edges must match exactly: an edge in $G$ gives an edge in $H$, and a non-edge in $G$ gives a non-edge in $H$.
- Isomorphism is an equivalence relation: reflexive, symmetric and transitive.

### 2. Invariants: properties that do not change

An **invariant** is a property that isomorphic graphs share. If any invariant differs, the graphs are **not** isomorphic.

1. Number of vertices $n$.
2. Number of edges $e$.
3. The **degree sequence** (the sorted list of degrees) — isomorphic graphs have the same degree sequence.
4. For each vertex, the multiset of its neighbours' degrees. For example, a vertex of degree $3$ whose neighbours all have degree $1$ cannot match a vertex of degree $3$ with neighbours of degrees $2,3,3$.
5. The number and lengths of cycles, in particular whether the graph contains a triangle.
6. Connectedness; the number of components.
7. Whether the graph is bipartite, planar, Eulerian or Hamiltonian.
8. Being a tree, a complete graph, or a cycle, and the number of spanning trees.
9. The complement: $G\cong H$ if and only if $\overline{G}\cong\overline{H}$.
10. The adjacency matrices are related by a simultaneous permutation of rows and columns: $A_H = P A_G P^{-1}$ for a permutation matrix $P$. So $A_G$ and $A_H$ have the same eigenvalues (if you have met them).

**Warning:** the degree sequence is a necessary condition, not a sufficient one. Two non-isomorphic graphs can have the same degree sequence. For example, $C_6$ (a 6-cycle, connected) and $C_3\cup C_3$ (two disjoint triangles) both have degree sequence $2,2,2,2,2,2$ and $6$ edges, but one is connected and the other is not.

### 3. Method: proving two graphs are isomorphic

1. Check the easy invariants first: $n$, $e$, degree sequence.
2. Pick a structural feature (highest degree vertex, a cycle, a vertex adjacent to all others) and map it to a matching feature in the other graph.
3. Build the mapping $f$ vertex by vertex, keeping adjacency.
4. Verify: list the edges of $G$ and check each image pair is an edge of $H$; because $e(G)=e(H)$, this shows every edge of $H$ is used.
5. State the mapping clearly, e.g. $a\leftrightarrow p$, $b\leftrightarrow q$, $\dots$

### 4. Method: proving two graphs are not isomorphic

Find **one** invariant that differs and say it explicitly. Common quick tests:

- different number of vertices or edges;
- different degree sequence;
- same degree sequence but one graph is connected and the other is not;
- same degree sequence but a vertex of degree $2$ lies on a triangle in one graph and not in the other;
- one graph contains $C_3$ (a triangle) and the other does not;
- one is bipartite and the other is not;
- one is planar and the other contains $K_{5}$ or $K_{3,3}$ as a subdivision.

## Key terms

| Term | Meaning |
| --- | --- |
| Isomorphism | A bijection between vertex sets that preserves adjacency |
| Isomorphic graphs $G\cong H$ | Graphs with the same structure up to relabelling |
| Invariant | Property shared by all isomorphic graphs |
| Degree sequence | List of vertex degrees in decreasing order |
| Bijection | One-to-one map that covers every element exactly once |
| Complement | Graph with the same vertices, with edges where $G$ has none |
| Regular graph | Graph in which every vertex has the same degree |
| Adjacent vertices | Vertices joined by an edge |
| Permutation matrix | Matrix with one 1 in each row and column, used to relabel |
| Connected | Path between every pair of vertices |

## Worked examples

### Example 1: same degree sequence, not isomorphic (4 marks)

Graph $G$ has vertices $A,B,C,D,E,F$ and edges $AB,BC,CA,DE,EF,FD$. Graph $H$ is the cycle $C_6$ with edges $PQ,QR,RS,ST,TU,UP$. Show that $G$ and $H$ are not isomorphic.

Solution: Both have $6$ vertices, $6$ edges and degree sequence $2,2,2,2,2,2$, so the degree sequence does not separate them (M1 A1). $G$ has two connected components (two triangles), and $H$ is connected (M1). Connectedness is an invariant, so $G\not\cong H$ (A1).

### Example 2: finding an isomorphism (6 marks)

Graph $G$ is a path $A-B-C-D$ with an extra vertex $E$ joined to $B$ and $C$. Graph $H$ has vertices $1,2,3,4,5$ and edges $12,23,34,25,35$. Find an isomorphism $f:G\to H$ and verify it.

Solution: Degrees in $G$: $A:1$, $B:3$, $C:3$, $D:1$, $E:2$ (M1). Degrees in $H$: $1:1$, $2:3$, $3:3$, $4:1$, $5:2$ (M1). Map the degree-1 vertices to degree-1 vertices: $A\leftrightarrow1$, $D\leftrightarrow4$; map $B\leftrightarrow2$, $C\leftrightarrow3$, $E\leftrightarrow5$ (M1 A1). Check edges of $G$: $AB\to12$; $BC\to23$; $CD\to34$; $EB\to52$; $EC\to53$. All five edges of $H$ are $12,23,34,25,35$, so every edge matches and both graphs have $5$ edges (M1 A1). Thus $G\cong H$.

### Example 3: neighbour degrees (5 marks)

Graph $G$ has vertices $A,B,C,D,E$ and edges $AB,BC,CA,AD,DE$. Graph $H$ has vertices $1,2,3,4,5$ and edges $12,13,14,25,35$. Are $G$ and $H$ isomorphic?

Solution: In $G$: $\deg A=3$, $\deg B=2$, $\deg C=2$, $\deg D=2$, $\deg E=1$, so the degree sequence is $3,2,2,2,1$ and $e=5$ (M1). In $H$: $\deg1=3$, $\deg2=2$, $\deg3=2$, $\deg4=1$, $\deg5=2$, the same degree sequence $3,2,2,2,1$ and $e=5$ (M1). So $A$ must map to $1$, the only vertices of degree $3$ (M1). The neighbours of $A$ are $B,C,D$, with degrees $2,2,2$. The neighbours of $1$ are $2,3,4$, with degrees $2,2,1$ (M1). The multiset of neighbour degrees is an invariant, and $2,2,2$ differs from $2,2,1$, so $G\not\cong H$ (A1).

### Example 4: isomorphic complements (4 marks)

Show that if $G\cong H$ under the map $f$, then $\overline{G}\cong\overline{H}$ under the same map.

Solution: Let $u,v$ be vertices of $G$ (M1). $uv$ is an edge of $\overline{G}$ if and only if $uv$ is not an edge of $G$ (M1). Because $f$ preserves non-adjacency as well as adjacency, this holds if and only if $f(u)f(v)$ is not an edge of $H$ (M1), which holds if and only if $f(u)f(v)$ is an edge of $\overline{H}$. So $f$ is an isomorphism from $\overline{G}$ to $\overline{H}$ (A1).

## Exam technique and mark-scheme wording

- "Prove that $G$ and $H$ are isomorphic" needs an explicit mapping and a check of edges; a picture without words earns little. Write "$f(A)=1$, $f(B)=2$, $\dots$" and "every edge maps to an edge, and $e(G)=e(H)$, so the graphs are isomorphic".
- "Prove that $G$ and $H$ are not isomorphic" needs an invariant and its two different values. Write "the degree sequence of $G$ is $\dots$ but the degree sequence of $H$ is $\dots$, and the degree sequence is an invariant".
- Do not use "they look different" as a reason. A rotation of the same drawing is still isomorphic.
- When the degree sequence is the same, look deeper: connectedness, triangles, neighbour degrees, cycle lengths, bipartite.
- AO2 marks come from explaining why an invariant is preserved: for example, "adjacent vertices map to adjacent vertices, so degrees of neighbours are preserved".

## Common examiner mistakes

1. Claiming graphs with the same degree sequence must be isomorphic; $C_6$ and $C_3\cup C_3$ show this is false.
2. Checking adjacency only in one direction (edges of $G$ map to edges of $H$) without noting that the edge counts match; state that $e(G)=e(H)$ so every edge of $H$ is used.
3. Using "number of vertices" only and concluding "same shape"; more invariants must agree.
4. Saying a graph is isomorphic to its subgraph; a subgraph with fewer vertices or edges cannot be isomorphic to the whole graph.
5. Forgetting that a bijection must be one-to-one and onto; mapping two vertices of $G$ to the same vertex of $H$ is not allowed.
6. Reversing the direction: showing a map fails is not enough; you need an invariant whose values differ.
7. Using vertex labels as an invariant; labels can be changed freely.

## Self-check quiz

1. Define what it means for two graphs to be isomorphic.
2. State three invariants that isomorphic graphs share.
3. $G$ has degree sequence $2,2,2,2,2,2$ and $H$ has degree sequence $3,2,2,2,1,0$. Are they isomorphic? Give a reason.
4. $G$ is a 6-cycle, $H$ is two disjoint triangles. Give an invariant that differs.
5. $G$ is a tree on 6 vertices with degrees $3,2,1,1,1,1$. $H$ is a tree on 6 vertices with degrees $3,3,1,1,1,1$. Give a reason why they are not isomorphic.
6. How many edges has $K_4$ and how many has its complement? What is the complement of $K_4$?
7. $G$ is the graph with edges $12,23,31$ and $H$ is the graph with edges $45,56,64$. Give an isomorphism.
8. A graph has $5$ vertices and $8$ edges. Its complement has $2$ edges. Are all graphs on $5$ vertices with $8$ edges isomorphic? Explain briefly.

```youtube
id: XrbXcZBQqMQ
title: OCR MEI MwA D: Graph Theory: 19 Isomorphic Graphs
channel: TLMaths
```

## Self-check answers

1. There is a bijection $f$ from the vertices of $G$ to those of $H$ such that $u$ and $v$ are adjacent in $G$ if and only if $f(u)$ and $f(v)$ are adjacent in $H$. (2 marks)
2. Any three of: number of vertices, number of edges, degree sequence, connectedness, number and lengths of cycles, bipartiteness, planarity, number of components, being a tree. (3 marks)
3. No. The degree sequences differ, and the degree sequence is an invariant. (2 marks)
4. Connectedness: the 6-cycle is connected and two disjoint triangles are not. The number of components also differs ($1$ vs $2$). (2 marks)
5. Their degree sequences differ ($3,2,1,1,1,1$ vs $3,3,1,1,1,1$), and isomorphic graphs have the same degree sequence. (1 mark)
6. $K_4$ has $6$ edges; its complement has $\frac{4\times3}{2}-6=0$ edges, the empty graph on $4$ vertices. (2 marks)
7. $f(1)=4$, $f(2)=5$, $f(3)=6$ (or any pairing of the three vertices matching the triangle). Adjacency is preserved: $12\to45$, $23\to56$, $31\to64$. (2 marks)
8. No. The complement has $10-8=2$ edges, which can meet at a vertex (a path of length 2) or be disjoint (two separate edges). These two complements are not isomorphic (one has a vertex of degree 2, the other all degrees at most 1), so the original graphs are not all isomorphic.
