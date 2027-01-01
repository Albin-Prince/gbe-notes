**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DB4.

## What you need to know

A salesperson must visit a set of towns once each and return home. The towns and the links between them form a weighted complete network: every town is joined to every other, and each weight is a distance or travel time. A **tour** that visits every vertex exactly once and returns to its start is called a **Hamiltonian cycle**. The **travelling salesperson problem (TSP)** asks for the tour with the smallest total weight.

For $n$ vertices there are $\frac{(n-1)!}{2}$ different tours. For 8 towns that is 2520 tours, and for 12 towns it is nearly 20 million. Listing them all is impossible in an exam, so we **bracket** the answer: find a tour that is certainly possible (an **upper bound**) and a value that no tour can beat (a **lower bound**). Then

$$\text{lower bound} \le \text{optimum tour length} \le \text{upper bound}.$$

**Analogy:** You want to guess a friend's height. You know your shorter friend is 160 cm (so the answer is at least 160 cm) and your taller friend is 180 cm (so the answer is at most 180 cm). If both bounds meet at 170 cm, you know the exact height. If they differ, you only have a range.

### 1. Upper bounds

An **upper bound** is the length of any valid tour, because the optimum is the shortest tour, so the optimum is no longer than your tour.

The standard method is the **nearest-neighbour algorithm**:

1. Choose a starting vertex.
2. Move to the nearest vertex you have not yet visited. If there is a tie, list both possibilities.
3. Repeat step 2 from the newest vertex until every vertex is visited.
4. Return from the last vertex to the starting vertex.
5. Add up the weights of the $n$ edges used. This is an upper bound.

Run the algorithm from **every** starting vertex, then take the smallest tour length found. The smallest upper bound is the best evidence of a short tour. Nearest neighbour is a **heuristic** (a quick rule that gives a good but not always the best answer). It can miss the optimal tour, so an upper bound does not prove the tour is optimal.

### 2. Lower bound from two smallest edges

A **lower bound** is a number that no tour can be shorter than. The optimum is always at least any lower bound.

At each vertex, a tour uses exactly two edges. Those two edges weigh at least as much as the two smallest edges at that vertex. So, writing $a_v$ and $b_v$ for the two smallest weights at vertex $v$:

$$\text{tour length} \ge \frac{1}{2}\sum_{v}\left(a_v+b_v\right).$$

Why half? Each edge of the tour has two ends, so the sum over all vertices counts every tour edge twice.

If all weights are integers, every tour length is an integer. So if the value above is not a whole number, **round it up** to the next whole number. For example $45.5$ gives a lower bound of $46$.

### 3. Lower bound from the residual minimum spanning tree (RMST)

1. Choose a vertex $v$ to remove.
2. Delete $v$ and all its edges.
3. Find the minimum spanning tree (MST) of the remaining vertices, using Kruskal's or Prim's algorithm.
4. Add the two smallest edge weights from $v$ to the rest of the network.
5. The total is a lower bound.

Why it works: any tour uses exactly two edges at $v$. Remove $v$ from the tour and you are left with a Hamilton path through all other vertices, which is a spanning tree of the remaining graph. A spanning tree weighs at least the MST. The two edges at $v$ weigh at least the two smallest edges at $v$. So the tour weighs at least the RMST value.

Repeat steps 1–5 for **every** vertex and take the **largest** lower bound. The largest lower bound is the strongest.

### 4. Using the bounds

- Take the **largest** lower bound and the **smallest** upper bound.
- Write "$\text{LB} \le \text{optimum} \le \text{UB}$".
- If $\text{LB} = \text{UB}$, the optimum tour length is known exactly, even without listing every tour.
- If they differ, the optimum lies between them, and the nearest-neighbour tour of length UB may or may not be optimal.
- A smaller upper bound and a larger lower bound both improve the bracket.

## Key terms

| Term | Meaning |
| --- | --- |
| Hamiltonian cycle | A closed route that visits every vertex exactly once |
| Tour | Another name for a Hamiltonian cycle in this context |
| Travelling salesperson problem | Find the tour of smallest total weight |
| Complete network | Every pair of vertices is joined by an edge |
| Upper bound | The length of a valid tour; the optimum is at most this value |
| Lower bound | A value that no tour can be shorter than |
| Nearest-neighbour algorithm | Start at a vertex and always go to the nearest unvisited vertex, then return |
| Heuristic | A fast rule that gives a good answer but not a guaranteed best one |
| Minimum spanning tree | The smallest total weight of edges that connects all vertices |
| RMST | Delete a vertex, take the MST of the rest and add its two shortest edges |
| Two-smallest-edges bound | Half the sum of the two smallest edge weights at each vertex, rounded up if needed |
| Optimum | The true shortest tour length |

## Worked examples

### Example 1: nearest-neighbour upper bound (3 marks)

Five towns $A, B, C, D, E$ have distances $AB=10$, $AC=14$, $AD=16$, $AE=12$, $BC=11$, $BD=15$, $BE=9$, $CD=8$, $CE=13$, $DE=7$. Find an upper bound for the travelling salesperson problem.

1. Start at $A$. Nearest town to $A$ is $B$ (10, less than $E=12$). (M1)
2. From $B$, the nearest unvisited town is $E$ (9).
3. From $E$, nearest unvisited is $D$ (7).
4. From $D$, the only unvisited town is $C$ (8).
5. Return from $C$ to $A$ (14).
6. Tour $A-B-E-D-C-A$ has length $10+9+7+8+14 = 48$, so 48 is an upper bound. (M1)(A1)

Starting from the other towns gives the same length or longer (for example from $E$: $E-D-C-B-A-E = 7+8+11+10+12 = 48$), so the best upper bound found is 48.

### Example 2: residual minimum spanning tree lower bound (5 marks)

For the five towns in Example 1, find the lower bound obtained by deleting $A$, then state the best RMST lower bound over all vertices.

1. Delete $A$. Remaining edges: $BC=11$, $BD=15$, $BE=9$, $CD=8$, $CE=13$, $DE=7$.
2. Kruskal on the remaining graph: take $DE=7$, then $CD=8$, then $BE=9$. This connects $D, E, C, B$ with no cycle. (M1)
3. MST weight $= 7+8+9 = 24$ for the four towns without $A$. (M1)(A1)
4. Two smallest edges at $A$: $AB = 10$ and $AE = 12$, total $22$. (B1)
5. RMST via $A$: $24+22 = 46$. (A1)

Repeating for the other vertices gives via $B$: $27+19 = 46$; via $C$: $26+19 = 45$; via $D$: $30+15 = 45$; via $E$: $29+16 = 45$. The best (largest) RMST lower bound is 46.

### Example 3: two-smallest-edges lower bound (4 marks)

For the five towns in Example 1, find the lower bound from the two smallest edges at each vertex, and combine it with the upper bound.

1. Two smallest weights at each town: $A$: $10+12 = 22$; $B$: $9+10 = 19$; $C$: $8+11 = 19$; $D$: $7+8 = 15$; $E$: $7+9 = 16$. (M1)
2. Sum $= 22+19+19+15+16 = 91$. (M1)
3. Half the sum $= 45.5$. All weights are integers, so a tour has integer length; round up to 46. (M1)
4. Lower bound 46, upper bound 48, so $46 \le \text{optimum} \le 48$. (A1)

### Example 4: bounds that meet (5 marks)

Four towns $A, B, C, D$ have $AB=6$, $AC=9$, $AD=8$, $BC=7$, $BD=10$, $CD=5$. Use the nearest-neighbour algorithm from $A$ and the two-smallest-edges bound to find the optimum tour.

1. Nearest neighbour from $A$: $A-B$ (6), $B-C$ (7, less than $BD=10$), $C-D$ (5), return $D-A$ (8). Tour $A-B-C-D-A$ has length $6+7+5+8 = 26$. (M1)(A1)
2. Two smallest at each town: $A$: $6+8=14$; $B$: $6+7=13$; $C$: $5+7=12$; $D$: $5+8=13$. Sum $= 52$. (M1)
3. Lower bound $= 52/2 = 26$. (A1)
4. Upper bound $= 26 =$ lower bound, so the optimum tour length is exactly 26. (B1)

## Exam technique and mark-scheme wording

- For nearest neighbour, show the order of visits and each edge weight: "$A-B(10)$, $B-E(9)$, …". Method marks come from the correct choices at each step, so a single arithmetic slip does not lose all the marks.
- If two towns are equally near, say so and give both tours. A complete answer checks all starts or states that the best start gives the smallest upper bound.
- Always say which vertex you deleted for the RMST, and show the MST edges: "Delete $A$; MST of remaining graph uses $DE=7$, $CD=8$, $BE=9$."
- "Find a lower bound" questions accept any valid lower bound, but the weakest ones (for example just the largest edge) score no method marks. Use the two-smallest-edges or RMST method.
- Show the rounding step: "$45.5$, and tour lengths are integers, so the lower bound is $46$."
- When both bounds are equal, write "$\text{upper bound} = \text{lower bound} = 26$, so the tour is optimal."

## Common examiner mistakes

1. Confusing an upper bound with a lower bound. A tour length is an upper bound; it can never prove a lower bound.
2. Taking the **smallest** RMST value instead of the **largest**. Every vertex gives a lower bound, and the largest one is the strongest.
3. Forgetting to add the two smallest edges at the deleted vertex in the RMST method.
4. Forgetting to round up a non-integer lower bound to the next whole number when the weights are integers.
5. Using the nearest-neighbour tour as a lower bound, or saying the nearest-neighbour tour is the optimum without comparing it with the lower bound.
6. Giving only one lower bound method when the question asks for "a lower bound from the RMST" or "the best bound"; read which method is wanted.
7. Finding an MST of the whole graph instead of the graph with the chosen vertex deleted.
8. Listing fewer than all vertices in the tour, or forgetting to return to the starting town.

## Self-check quiz

1. Define the travelling salesperson problem for a weighted complete network.
2. Explain why the length of any valid tour is an upper bound for the optimum.
3. How many different tours are there on a complete symmetric network with 5 vertices?
4. A complete network has 5 vertices. The two smallest edge weights at each vertex are: $A$: 3 and 4; $B$: 3 and 5; $C$: 4 and 5; $D$: 2 and 7; $E$: 2 and 4. Find the lower bound given by the two-smallest-edges method.
5. When vertex $X$ is deleted from a network, the MST of the remaining vertices weighs 17, and the two smallest edges at $X$ are 6 and 9. State the RMST lower bound for this choice of vertex.
6. An upper bound is 35 and a lower bound is 32. What can you say about the optimum tour length?
7. True or false: a lower bound can be larger than the optimum tour length. Explain your answer.
8. An upper bound and a lower bound both equal 44. What does this tell you?

```youtube
id: b7wW5mCPh5U
title: AQA Decision 1 8.04 The Travelling Salesperson Problem: The Nearest Neighbour Algorithm
channel: TLMaths
```

```youtube
id: xQbO7Po22rk
title: AQA Decision 1 8.05 The Travelling Salesperson Problem: The Lower Bound Algorithm
channel: TLMaths
```

## Self-check answers

1. Find the tour (Hamiltonian cycle) that visits every vertex exactly once and returns to the start, with the smallest total weight. (2 marks)
2. The optimum is defined as the shortest of all tours. Any particular tour is one of them, so the optimum is at most its length. (1 mark)
3. $\frac{(5-1)!}{2} = \frac{24}{2} = 12$. (1 mark)
4. Sum $= (3+4)+(3+5)+(4+5)+(2+7)+(2+4) = 7+8+9+9+6 = 39$. Half $= 19.5$, and tour lengths are integers, so the lower bound is 20. (3 marks)
5. $17+6+9 = 32$. (1 mark)
6. The optimum lies between 32 and 35 inclusive, so $32 \le \text{optimum} \le 35$. (1 mark)
7. False. A lower bound is a value no tour can be shorter than, and the optimum is a tour length, so the optimum is at least the lower bound. (1 mark)
8. The optimum tour length is exactly 44. The lower bound proves no tour is shorter, and the upper bound shows a tour of that length exists. (2 marks)
