**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DB3.

## What you need to know

A postman, a street sweeper or a gritter lorry must travel along **every road** in an area and come back to the depot. The roads form a weighted graph: the vertices (nodes) are junctions, the edges are roads, and the weight of each edge is the length (or time, or cost) of that road. The question is: what is the shortest closed route that uses every edge **at least once**?

This is the **route inspection problem**, also called the **Chinese postman problem**. You are given a connected weighted network and must find the length of its shortest closed route that covers every edge.

**Analogy:** Imagine drawing a picture in one stroke without lifting your pen and without tracing any line twice. You can do this only when every junction has an even number of lines meeting there. If some junctions have an odd number, you must retrace at least one line, and the shortest stretch you retrace is the extra distance you pay.

### 1. Degree and Eulerian circuits

- The **degree** of a vertex is the number of edges that meet at it.
- A **walk** is a sequence of edges, each starting where the last one ended. A **closed** walk ends where it started.
- An **Eulerian circuit** is a closed walk that uses every edge of the graph exactly once.
- A connected graph has an Eulerian circuit **if and only if every vertex has even degree**.

Why even degrees are needed: each time the walk visits a vertex it arrives along one edge and leaves along another. So the edges used at each vertex come in pairs, and the number of used edges at that vertex is even.

The **handshaking lemma** says the sum of all degrees equals twice the number of edges:

$$\sum \deg(v) = 2\lvert E\rvert.$$

Because the right-hand side is even, the number of vertices with **odd** degree must be even. So a graph has 0, 2, 4, … odd vertices, never 1 or 3.

### 2. What odd vertices force you to do

Take any closed route that uses every edge at least once but may repeat some edges. Count how many times the route uses the edges at a vertex. Again the visits come in pairs (arrive, leave), so the **used** edges at every vertex have even total count.

If a vertex has odd degree, it cannot be covered with each edge used exactly once. At least one edge touching it must be used an extra time. The extra (repeated) edges therefore form paths whose endpoints are the odd vertices.

Conversely, if you repeat a set of paths that makes every vertex even, the enlarged multigraph is connected with all degrees even. It then has an Eulerian circuit, which uses every original edge and every repeated edge once. So that circuit is a valid closed route.

Putting the two directions together:

$$\text{shortest route} = (\text{sum of all edge weights}) + (\text{smallest total weight of paths that pair off the odd vertices}).$$

### 3. The method

1. Check the network is connected (if not, no single closed route can cover it).
2. Add up all edge weights. Call this total $S$.
3. Write down the odd vertices. If there are none, the answer is $S$: an Eulerian circuit exists and no edge is repeated.
4. Find the **shortest-path distance** between every pair of odd vertices. Use Dijkstra's algorithm or careful inspection; the shortest path need not be a direct edge and may pass through other vertices.
5. List every way to split the odd vertices into pairs.
6. For each pairing, add the shortest-path distances of its pairs. Choose the pairing with the smallest total $M$.
7. The repeated edges are the edges along the shortest paths of that best pairing. Repeat those edges.
8. Give the answer as $S + M$, with units, and state which paths are repeated.

How many pairings are there? For 4 odd vertices there are 3 pairings; for 6 odd vertices there are 15. So for four odd vertices you can always list them all and compare.

### 4. Showing the route

After the best pairing is repeated, every vertex has even degree, so an Eulerian circuit exists. To write it out, start anywhere and keep following unused edges; do not return to the start until no other unused edge leaves the current vertex. The finished circuit has length $S + M$. In an exam you normally show the total, the pairing and the repeated paths; write out the whole circuit only if the question asks.

### 5. Reading the answer in context

The weights have units, for example metres, kilometres or minutes. "Every edge at least once" means repeats are allowed but cost extra. A route may start and finish at the same junction (closed route); the choice of starting junction does not change the answer.

## Key terms

| Term | Meaning |
| --- | --- |
| Route inspection problem | Find the shortest closed route that uses every edge of a network at least once |
| Chinese postman problem | Another name for the route inspection problem |
| Weighted network | A graph whose edges have numbers (weights) such as distances or times |
| Degree | Number of edges that meet at a vertex |
| Odd vertex | A vertex with odd degree |
| Eulerian circuit | A closed walk that uses every edge exactly once |
| Handshaking lemma | The sum of all degrees equals twice the number of edges |
| Shortest path | The route between two vertices with the smallest total weight |
| Pairing | A way of splitting the odd vertices into pairs |
| Minimum-weight pairing | The pairing whose total shortest-path distance is smallest |
| Repeated edge | An edge the route uses more than once (a duplicated copy) |
| Multigraph | A graph in which repeated edges are drawn as separate copies |

## Worked examples

### Example 1: two odd vertices (4 marks)

A connected network has edges $AB=5$, $BC=4$, $CD=6$, $DA=7$, $AC=10$. Find the length of the shortest route inspection route.

1. Total weight: $S = 5+4+6+7+10 = 32$. (M1)
2. Degrees: $\deg A = 3$, $\deg B = 2$, $\deg C = 3$, $\deg D = 2$. The odd vertices are $A$ and $C$. (M1)
3. Shortest path from $A$ to $C$: direct edge $AC = 10$; via $B$: $AB+BC = 5+4 = 9$; via $D$: $AD+DC = 7+6 = 13$. The shortest is $9$, along $A-B-C$. (M1)
4. Shortest route length $= S + 9 = 32+9 = 41$. (A1)

Repeat the edges $AB$ and $BC$, then a circuit such as $A-B-C-B-A-D-C-A$ exists. Length $5+4+4+5+7+6+10 = 41$.

### Example 2: four odd vertices (5 marks)

A network has vertices $P,Q,R,S,T$ and edges $PQ=6$, $QR=5$, $RS=4$, $ST=7$, $TP=3$, $PR=8$, $QS=9$. Find the length of the shortest route inspection route.

1. Total weight: $S = 6+5+4+7+3+8+9 = 42$. (M1)
2. Degrees: $\deg P = 3$ (to $Q,T,R$), $\deg Q = 3$ (to $P,R,S$), $\deg R = 3$ (to $Q,S,P$), $\deg S = 3$ (to $R,T,Q$), $\deg T = 2$. The odd vertices are $P, Q, R, S$. (B1)
3. Shortest paths between the odd vertices:
   - $PQ = 6$ (direct).
   - $RS = 4$ (direct).
   - $PR = 8$ (direct; $P-Q-R=11$ is longer).
   - $QS = 9$ (direct, and $Q-R-S = 5+4 = 9$ as well).
   - $QR = 5$ (direct).
   - $PS = 10$ (via $T$: $3+7 = 10$; $P-R-S = 12$; $P-Q-R-S = 15$). (M1)
4. The three pairings:
   - $(PQ)(RS)$: $6+4 = 10$.
   - $(PR)(QS)$: $8+9 = 17$.
   - $(PS)(QR)$: $10+5 = 15$. (M1)
5. Minimum pairing weight $M = 10$ (repeat $PQ$ and $RS$). Shortest route length $= 42+10 = 52$. (A1)

Check: the circuit $P-Q-R-S-T-P-R-S-Q-P$ has length $6+5+4+7+3+8+4+9+6 = 52$ and uses every edge, with $PQ$ and $RS$ used twice.

### Example 3: using a shortest-path table (4 marks)

A connected network has total edge weight $38$ and exactly four odd vertices $A, B, C, D$. The shortest-path distances between them are $AB=5$, $AC=7$, $AD=10$, $BC=4$, $BD=9$, $CD=6$. Find the length of the shortest route inspection route.

1. Pairings: $(AB)(CD) = 5+6 = 11$; $(AC)(BD) = 7+9 = 16$; $(AD)(BC) = 10+4 = 14$.
2. The minimum pairing weight is $M = 11$, pairing $A$ with $B$ and $C$ with $D$. (M1)(A1)
3. Shortest route length $= 38+11 = 49$. (M1)(A1)

### Example 4: explaining the repeated edge (2 marks)

A connected network has two odd vertices. Explain why every closed route that uses every edge must repeat at least one edge.

In a closed route each arrival at a vertex is matched by a departure, so the route uses an even number of edge-ends at every vertex. (B1) At an odd vertex the original edges give an odd number of edge-ends, so at least one edge at that vertex must be used an extra time. (B1)

## Exam technique and mark-scheme wording

- Write down the total weight $S$ as a visible sum. This is usually a method mark.
- List all the odd vertices explicitly: "The odd vertices are $P$, $Q$, $R$ and $S$." A mark is often given just for this list.
- Show the shortest-path distances between the odd vertices, even if they are obvious. "Shortest path $P$ to $S$ is $P-T-S = 10$" earns the method mark; the final correct pairing earns the accuracy mark.
- For four odd vertices, write out all three pairings and their totals. Do not just state one pairing; the examiner wants evidence that you compared.
- Finish with a clear sentence: "Minimum route length $= 42+10 = 52$ km." Include units.
- "Explain why an edge must be repeated" questions want the even-degree argument: a closed route uses an even number of edge-ends at each vertex.
- If the question gives a network with all even degrees, say "Eulerian circuit exists, so no edge is repeated" and give the total weight. Two marks are usually available: one for the reason, one for the value.

## Common examiner mistakes

1. Using the direct edge weight between two odd vertices when a path through other vertices is shorter. Always find the **shortest path** distance.
2. Forgetting to add the total weight $S$ to the pairing total. The answer is $S + M$, not $M$.
3. Pairing four odd vertices only one way without checking the other two pairings.
4. Giving the total weight as the answer when the network has odd vertices. A closed route must repeat at least one edge.
5. Repeating an edge that is not on the best pairing, for example repeating the heaviest edge instead of the shortest path.
6. Thinking that a repeated path cannot pass through another odd vertex. It can; the pairing uses shortest paths, whatever vertices they pass through.
7. Confusing route inspection with the travelling salesperson problem (visit every vertex once) or with the minimum spanning tree (connect every vertex).
8. Leaving out units or mixing units, for example adding metres to kilometres.

## Self-check quiz

1. State what the route inspection problem asks you to find.
2. A connected network has all vertices of even degree and total edge weight $36$. State the length of its shortest route inspection route and explain why.
3. A connected network has total edge weight $46$, and its only odd vertices are $X$ and $Y$. The shortest path from $X$ to $Y$ has weight $7$. Find the length of the shortest route inspection route.
4. A network has exactly four odd vertices $A, B, C, D$, with shortest-path distances $AB=6$, $AC=4$, $AD=8$, $BC=9$, $BD=5$, $CD=7$. Find the minimum pairing weight and state which paths are repeated.
5. True or false: when two odd vertices are paired, you must repeat the direct edge between them. Explain your answer.
6. A connected network has total edge weight $60$ and four odd vertices $W, X, Y, Z$. The smallest total of shortest-path distances over all pairings is $13$. Find the length of the shortest route inspection route.
7. Explain why the number of odd vertices in any graph is even.
8. Explain why there are exactly three ways to pair four odd vertices.

```youtube
id: D-e1OUUwU0Q
title: AQA Decision 1 7.01 Introducing the Chinese Postman Algorithm
channel: TLMaths
```

```youtube
id: xiUk3ymBw0g
title: AQA Decision 1 7.02 Chinese Postman Algorithm: a second example
channel: TLMaths
```

## Self-check answers

1. The shortest closed route that uses every edge at least once. (1 mark)
2. $36$. Every vertex has even degree, so an Eulerian circuit exists that uses each edge exactly once, so no edge needs repeating. (2 marks)
3. $46+7 = 53$. (2 marks: M1 for adding, A1 for 53)
4. Pairings: $(AB)(CD)=6+7=13$; $(AC)(BD)=4+5=9$; $(AD)(BC)=8+9=17$. Minimum $= 9$, repeating the shortest path from $A$ to $C$ and the shortest path from $B$ to $D$. (3 marks)
5. False. You repeat the edges along a **shortest path** between the two odd vertices. That path may go through other vertices and can be shorter than the direct edge. (2 marks)
6. $60+13 = 73$. (1 mark)
7. Each edge has two ends, so the sum of all degrees is $2\lvert E\rvert$, which is even. Odd degrees contribute an odd amount to the sum, so there must be an even number of them. (2 marks)
8. Choose the partner of the first odd vertex: 3 choices. The remaining two vertices must then be paired with each other. So there are $3\times1 = 3$ pairings. (1 mark)
