**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DB5.

## What you need to know

A network model turns a real problem (delivering parcels, gritting roads, pumping water) into a graph with numbers on its edges. The model is not the real world: it rests on **assumptions**. In the exam you must **evaluate** a model (say which assumptions hold and which do not), **modify** it (change an edge, weight or vertex and work out the new answer) and **refine** it (improve the model so it fits reality better).

**Analogy:** A paper map of a town is a model of the town. It is very good for finding a short route, but it does not tell you that the high street is closed on market day or that the hill is slow uphill. A good planner uses the map, then checks where the map might mislead, and adjusts the route.

### 1. Evaluating a network model

To evaluate a model, follow these steps:

1. List the assumptions the model makes.
2. Say whether each assumption is reasonable in the real situation.
3. Say what goes wrong if an assumption fails.
4. Suggest a refinement that would fix it.

Assumptions in the network models you have met:

- **Weights are known and fixed.** Real travel times change with traffic, weather and time of day.
- **Weights are symmetric.** Going uphill takes longer than going down, and one-way streets exist, so the time from $A$ to $B$ may differ from $B$ to $A$.
- **Weights are distances, not costs.** A short route may be slow or expensive.
- **Every edge can be used.** Closures, roadworks and bans are ignored.
- **The network is static.** In route inspection and the TSP the route is planned once, with no capacity limits or time windows.
- **For flows:** capacity is constant, flow is steady, supply can be split in any amount, and nothing is lost in the middle. In reality capacity can change and flow may be impulsive or blocked.

### 2. Modifying a network: what changes

**Adding or removing an edge in route inspection.** Every time you add or remove one edge, the degree of its two endpoints changes by 1. So the parity (odd or even) of both endpoints **toggles**. This changes the set of odd vertices, so the pairing changes and the repeated paths change. Sometimes removing an edge **shortens** the shortest route: a shortcut edge can turn two even vertices into odd ones and force an expensive repeat.

**Changing a weight.** The total weight changes by the amount changed. The choice of pairing may also change if a shortest path becomes longer than an alternative. Always recompute the shortest paths between odd vertices.

**Adding or removing an edge or vertex in a spanning tree.** Re-run Kruskal's or Prim's algorithm. An edge is kept only if it joins two different components at the moment it is chosen. An edge is in the MST only if it is lighter than the heaviest edge on the alternative path that would connect its ends.

**Changing capacities in a flow network.** A cut still limits the flow. Raising the capacity of one arc can raise the maximum flow by at most the amount raised, and only if that arc lies in every minimum cut. Check the cuts again.

**Adding a town or a depot.** New edges appear, so the mst, tours and bounds all have to be found again for the larger network.

### 3. Sensitivity: how much can a weight change?

A useful modification question asks for the **range** of a weight for which the current solution stays the same.

1. Identify the edge of interest and the role it plays (in the MST, on the best tour, or on a repeated path).
2. Find the best alternative that does not use the edge.
3. The solution stays optimal while the edge's weight is no larger than that alternative. At the break-even value there are two equally good solutions; beyond it the solution changes.

### 4. Refining a network model

1. Use **travel times** instead of distances, or a weighted combination of time and cost.
2. Replace a two-way edge by **two directed arcs** with different weights when uphill and downhill differ.
3. Update weights for the time of day (morning, off-peak) and re-solve for each period.
4. Add new vertices for depots, or split a large route into several routes for several vehicles.
5. Check that a repeated edge really costs the same as the first use (a second pass over the same street may be quicker).
6. State the effect of the refinement: how the optimum changes and whether the route or pairing changes.

## Key terms

| Term | Meaning |
| --- | --- |
| Network model | A graph with weighted edges that represents a real situation |
| Assumption | Something the model treats as true to make the problem solvable |
| Evaluation | Saying whether the assumptions are reasonable and how they affect the answer |
| Refinement | A change to the model that makes it closer to reality |
| Modification | A change to the network (edge, weight, vertex, capacity) and the new solution |
| Parity | Whether a degree is odd or even |
| Sensitivity | How much a weight can change before the optimal solution changes |
| Break-even value | The weight at which two solutions are equally good |
| Directed arc | An edge with a direction, used when the two directions have different weights |
| Minimum cut | The cut with the smallest capacity; it limits the maximum flow |
| Static model | A model in which weights and routes do not change over time |
| Steady flow | A flow that does not change over time, with conservation at each vertex |

## Worked examples

### Example 1: modifying a network by adding a road (4 marks)

A network has vertices $A, B, C, D, E$ and edges $AB=4$, $AC=6$, $BC=3$, $BD=5$, $CD=7$, $DE=2$, $CE=8$. Find the weight of a minimum spanning tree. A new road $AE$ of weight 4 is then built. Find the new minimum spanning tree weight.

1. Kruskal in order: $DE=2$, $BC=3$, $AB=4$, $BD=5$ is the next edge that joins two components. (M1)
2. MST weight $= 2+3+4+5 = 14$. (A1)
3. With $AE=4$: choose $DE=2$, $BC=3$, $AB=4$, then $AE=4$ joins the group $\{A,B,C\}$ to the group $\{D,E\}$. The edge $BD=5$ is no longer needed. (M1)
4. New MST weight $= 2+3+4+4 = 13$, a saving of 1. (A1)

### Example 2: closing a road in a route inspection problem (5 marks)

A road network has edges $AB=5$, $BC=4$, $CD=6$, $DA=7$, $AC=3$. Find the shortest route inspection route. The road $AC$ is then closed. Find the new shortest route inspection route and comment.

1. Total weight with $AC$: $5+4+6+7+3 = 25$. Degrees: $A$ has 3, $B$ has 2, $C$ has 3, $D$ has 2. Odd vertices $A$ and $C$. (M1)
2. Shortest path $A$ to $C$ is the direct edge, weight 3. Route length $= 25+3 = 28$. (M1)(A1)
3. Close $AC$: total weight $= 5+4+6+7 = 22$. Degrees: $A, B, C, D$ all have degree 2, so all are even. (M1)
4. An Eulerian circuit exists: $A-B-C-D-A$ has length $5+4+6+7 = 22$. No edge needs repeating. (A1)
5. Comment: the route is now shorter (22 instead of 28). Removing $AC$ changed the parity of $A$ and $C$ from odd to even, so the expensive repeat of $AC$ is no longer needed.

### Example 3: refining for asymmetric travel times (5 marks)

Four depots have symmetric travel times $AB=10$, $AC=15$, $AD=20$, $BC=12$, $BD=18$, $CD=8$ minutes. The best tour in this model has length 50 minutes. The road between $C$ and $D$ is uphill from $D$ to $C$, so $D\to C$ takes 14 minutes instead of 8; all other times are unchanged. Evaluate and refine the tour.

1. Symmetric tours: $A-B-C-D-A$: $10+12+8+20 = 50$; $A-B-D-C-A$: $10+18+8+15 = 51$; $A-C-B-D-A$: $15+12+18+20 = 65$. Best is 50. (M1)
2. The model assumes travel times are symmetric, which is false on the hill. (B1)
3. With $D\to C = 14$ and $C\to D = 8$: $A-B-C-D-A$ travels $C\to D$, so it is $10+12+8+20 = 50$; $A-D-C-B-A$ travels $D\to C$, so it is $20+14+12+10 = 56$; $A-B-D-C-A$ also travels $D\to C$, so it is $10+18+14+15 = 57$. (M1)(A1)
4. Refined answer: travel $A-B-C-D-A$, 50 minutes. The refinement leaves the original (clockwise) tour best, because it uses the cheaper $C\to D$ direction; the reverse tour rises to 56 minutes. (A1)

### Example 4: sensitivity of a minimum spanning tree (4 marks)

In the network of Example 1 (before the new road), the MST uses $BD=5$. Find the range of weights of $BD$ for which the MST remains unchanged, and state what happens if $BD$ rises above that range.

1. The other edges in the MST are $DE=2$, $BC=3$, $AB=4$. Without $BD$, the cheapest way to join $\{A,B,C\}$ to $\{D,E\}$ is $CD=7$. (M1)
2. While the weight of $BD$ is below 7, the same MST is the unique minimum. (M1)(A1)
3. At $BD=7$ there are two MSTs of weight 16: one using $BD$, one using $CD$. (A1)
4. If $BD>7$ the MST uses $CD=7$ instead of $BD$, and the MST weight is $2+3+4+7 = 16$.

## Exam technique and mark-scheme wording

- "Evaluate the model" means talk about assumptions in context, not just describe the network. Use sentences like "The model assumes that travel times are symmetric, but the hill means the return journey is slower; the model should use directed arcs with different weights."
- For modification questions, show the new working: the new total weight, the new degrees or odd vertices, the new Kruskal order. Do not simply adjust the old answer.
- When an edge is added or removed, say what happens to the parity: "removing $AC$ changes the degrees of $A$ and $C$ from 3 to 2, so all vertices are even."
- A comment mark is earned by saying the effect on the answer: "the route is shorter," "the MST is unchanged," "the tour uses the opposite direction."
- Sensitivity: show the alternative (the best solution without the edge) and compare. "At $BD=7$ the alternatives tie; beyond 7 the MST changes."
- Refinement answers need three parts: the weakness, the refinement, and the new result in numbers.

## Common examiner mistakes

1. Writing "the model is wrong" instead of naming the assumption and its effect.
2. Thinking that closing a road can only make routes longer. Removing an edge toggles the parity of its endpoints and can make all degrees even, which shortens the route.
3. Changing a weight without recomputing the Kruskal order or the odd vertices.
4. Forgetting that a new edge can replace an existing MST edge only if it is lighter than the heaviest edge on the cycle it creates.
5. Using directed weights as if the network were symmetric, or forgetting that the return direction along a hill may be slower.
6. Giving a sensitivity range without finding the best alternative solution that avoids the edge.
7. Refining a model without giving the new answer, or evaluating with no reference to the context in the question.
8. For flow networks, thinking that raising any single capacity raises the maximum flow by that amount; a cut may still limit the flow.

## Self-check quiz

1. State two assumptions of a basic network model for a delivery firm's routes.
2. Explain how adding one edge to a graph changes the odd vertices of the graph.
3. In the network of Example 1, a new road $AE$ of weight 4 is added. Does the MST weight stay the same, rise or fall? Give the new weight.
4. True or false: closing a road can never shorten the shortest route inspection route. Explain your answer.
5. Describe one refinement to a travelling salesperson model when a road is uphill in one direction and downhill in the other.
6. A minimum spanning tree contains an edge $XY$ of weight 8. Without $XY$, the cheapest way to connect the two parts is an edge of weight 11. For what values of the weight of $XY$ does the MST remain the same?
7. In a flow network, the capacity of one arc is raised by 1. By how much can the maximum flow rise?
8. Give one limitation of a travelling salesperson model in the real world and say how it could be refined.

## Self-check answers

1. Any two: weights (distances or times) are known and fixed; travel is the same in both directions; every road is open; one vehicle covers the whole route; no capacity or time restrictions. (2 marks)
2. Adding one edge increases the degree of its two endpoints by 1, so the parity of each endpoint toggles. An even vertex becomes odd and an odd vertex becomes even. (2 marks)
3. Falls. The MST was 14; with $AE=4$ it becomes $2+3+4+4 = 13$. (2 marks)
4. False. Removing an edge toggles the parity of its two endpoints; this can remove all odd vertices and so remove the need for repeated edges. In Example 2 the route fell from 28 to 22. (2 marks)
5. Replace the single edge by two directed arcs with different weights, one for each direction, and solve the travelling salesperson problem on the directed network. (1 mark)
6. While the weight of $XY$ is less than 11 the same MST is best; at 11 there are two equal MSTs; above 11 the MST changes to the other edge. (2 marks)
7. By at most 1. The maximum flow cannot rise by more than the extra capacity added. (1 mark)
8. For example: it assumes travel times are constant, but traffic varies. Refinement: use travel times for the actual time of day, or split the day into periods and solve separately. (2 marks)
