**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC7.

## What you need to know

In a flow network, each arc has a capacity. Sometimes a **vertex** also has a capacity: at most $k$ units per unit time can pass through it. Examples: a junction with one narrow bridge, a converter that can process at most $k$ units per hour, a warehouse with $k$ loading bays, a road junction with a limit on vehicles passing through.

The rules for a feasible flow stay the same — capacity on each arc, and conservation at internal vertices — plus one new rule:

$$\text{flow passing through vertex } v \le k_v,$$

where $k_v$ is the capacity of the vertex. The flow through $v$ is the total flow entering $v$ (which equals the total flow leaving $v$ by conservation).

**Analogy:** A motorway service station has many lanes in and many lanes out, but only 3 charging bays. However wide the roads are, at most 3 cars per minute can get through the station. The station is a vertex of capacity 3.

### 1. Node splitting

A vertex capacity is not an arc, so the usual augmenting-path method does not apply directly. The trick is **node splitting**: replace each restricted vertex $v$ (capacity $k_v$) by two vertices $v_{\text{in}}$ and $v_{\text{out}}$, joined by a new arc

$$v_{\text{in}} \to v_{\text{out}} \quad \text{of capacity } k_v.$$

Then:

- every original arc $u \to v$ that entered $v$ now ends at $v_{\text{in}}$;
- every original arc $v \to w$ that left $v$ now starts at $v_{\text{out}}$;
- unrestricted vertices stay as single vertices and keep their names.

Now the vertex capacity is an ordinary arc capacity, so the network is a standard flow network. Any maximum-flow method works: augmenting paths, labelling, or finding a minimum cut.

### 2. What the split network means

1. The flow on the split arc $v_{\text{in}} \to v_{\text{out}}$ is the flow through the vertex $v$.
2. Conservation at $v_{\text{in}}$ forces all flow entering $v$ to go through the split arc; conservation at $v_{\text{out}}$ forces all flow leaving $v$ to come from it.
3. So the capacity $k_v$ really limits the flow through $v$.
4. A flow in the split network corresponds exactly to a feasible flow in the original network.

### 3. Minimum cuts and node capacities

A cut in the split network may contain a split arc $v_{\text{in}} \to v_{\text{out}}$. When that happens, the capacity of the vertex $v$ is part of the cut capacity. In the original network we say the cut **passes through the vertex $v$**.

So a minimum cut in a node-capacity network can contain a mixture of original arcs and vertex capacities. The max-flow min-cut theorem still holds: maximum flow = minimum cut capacity, where the cut capacity is the sum of capacities of all arcs in the split network from $X$ to $Y$, including split arcs.

### 4. Restricted sources and sinks

If the source or sink itself has a capacity, split it in the same way: a source of capacity $k$ becomes a new source joined to the old source vertex by an arc of capacity $k$, and a sink of capacity $k$ is joined to a new sink by an arc of capacity $k$. Equivalently, add $S \to S'$ (capacity $k$) and use $S'$ as the source.

### 5. Method

1. Identify each vertex with a capacity and write its value $k_v$.
2. Split each such vertex into $v_{\text{in}}$ and $v_{\text{out}}$ with the arc $v_{\text{in}} \to v_{\text{out}}$ of capacity $k_v$.
3. Redirect arcs into $v$ to end at $v_{\text{in}}$, and arcs out of $v$ to start at $v_{\text{out}}$.
4. Find the maximum flow from $S$ to $T$ in the split network by augmenting paths, writing flow/capacity on each arc.
5. Report the flow on each original arc and the flow through each restricted vertex (the flow on its split arc).
6. Give the minimum cut, naming any split arcs it uses: "node $B$ (capacity 3) and arc $A\to C$ (capacity 4)".

## Key terms

| Term | Meaning |
|---|---|
| Vertex (node) capacity | Most flow per unit time that can pass through a vertex. |
| Node splitting | Replacing a vertex $v$ by $v_{\text{in}} \to v_{\text{out}}$ with an arc of capacity $k_v$. |
| Split arc | The arc $v_{\text{in}} \to v_{\text{out}}$; its flow is the flow through the vertex. |
| $v_{\text{in}}$ | Copy of $v$ receiving all arcs that entered $v$. |
| $v_{\text{out}}$ | Copy of $v$ sending out all arcs that left $v$. |
| Unrestricted vertex | A vertex with no capacity limit; it is not split. |
| Flow through a vertex | Total flow entering the vertex (equal to total flow leaving it). |
| Cut through a vertex | A minimum cut in the split network that includes a split arc. |
| Split-network cut capacity | Sum of capacities of arcs from $X$ to $Y$ in the split network, including split arcs. |
| Restricted source/sink | A source or sink with a capacity; split, or joined to a new source or sink by an arc of capacity $k$. |

## Worked examples

### Example 1: two restricted vertices (6 marks)

A network has arcs $S\to A$ (6), $S\to B$ (4), $A\to B$ (2), $A\to T$ (5), $B\to T$ (5). Vertex $A$ has capacity 4 and vertex $B$ has capacity 3. Find the maximum flow and a minimum cut.

Solution: Split $A$ and $B$: replace with $A_{\text{in}}\to A_{\text{out}}$ (4) and $B_{\text{in}}\to B_{\text{out}}$ (3). The arcs become $S\to A_{\text{in}}$ (6), $S\to B_{\text{in}}$ (4), $A_{\text{out}}\to B_{\text{in}}$ (2), $A_{\text{out}}\to T$ (5), $B_{\text{out}}\to T$ (5) (M1).

Flow: $S\to A_{\text{in}}=4$, $A_{\text{in}}\to A_{\text{out}}=4$, $A_{\text{out}}\to T=4$; $S\to B_{\text{in}}=3$, $B_{\text{in}}\to B_{\text{out}}=3$, $B_{\text{out}}\to T=3$; $A_{\text{out}}\to B_{\text{in}}=0$ (M1, A1).

Value $=4+3=7$ (A1). No augmenting path remains: $A_{\text{in}}\to A_{\text{out}}$ and $B_{\text{in}}\to B_{\text{out}}$ are saturated, and both arcs from $S$ lead only to these. Take $X=\{S,A_{\text{in}},B_{\text{in}}\}$, $Y=\{A_{\text{out}},B_{\text{out}},T\}$. The arcs from $X$ to $Y$ are the split arcs $A_{\text{in}}\to A_{\text{out}}$ (4) and $B_{\text{in}}\to B_{\text{out}}$ (3), giving cut capacity 7 (M1). The cut passes through nodes $A$ and $B$; flow 7 = cut 7, so the maximum is 7 (A1).

### Example 2: node and arc bottlenecks together (7 marks)

A network has arcs $S\to A$ (7), $S\to B$ (6), $A\to B$ (2), $A\to C$ (4), $B\to C$ (3), $B\to T$ (4), $C\to T$ (6). Nodes $A$, $B$, $C$ have capacities 5, 3, 4. Find the maximum flow and a minimum cut.

Solution: Split each node: $A_{\text{in}}\to A_{\text{out}}$ (5), $B_{\text{in}}\to B_{\text{out}}$ (3), $C_{\text{in}}\to C_{\text{out}}$ (4). The arcs become $S\to A_{\text{in}}$ (7), $S\to B_{\text{in}}$ (6), $A_{\text{out}}\to B_{\text{in}}$ (2), $A_{\text{out}}\to C_{\text{in}}$ (4), $B_{\text{out}}\to C_{\text{in}}$ (3), $B_{\text{out}}\to T$ (4), $C_{\text{out}}\to T$ (6) (M1).

Augment: $S\to A_{\text{in}}\to A_{\text{out}}\to C_{\text{in}}\to C_{\text{out}}\to T$, bottleneck $\min(7,5,4,4,6)=4$; then $S\to B_{\text{in}}\to B_{\text{out}}\to T$, bottleneck $\min(6,3,4)=3$ (M1). Value $=4+3=7$ (A1).

Flow through the nodes: $A$ carries 4 of 5, $B$ carries 3 of 3, $C$ carries 4 of 4 (A1). Residual: from $S$ reach $A_{\text{in}}$ and $B_{\text{in}}$; $B_{\text{in}}\to B_{\text{out}}$ is saturated, but $A_{\text{in}}\to A_{\text{out}}$ has spare 1, so $A_{\text{out}}$ is reached; from $A_{\text{out}}$ no arc has spare capacity ($A_{\text{out}}\to C_{\text{in}}$ is saturated, $A_{\text{out}}\to B_{\text{in}}$ leads to a reached node); $C_{\text{in}}$ is not reached (M1). Take $X=\{S,A_{\text{in}},A_{\text{out}},B_{\text{in}}\}$, $Y=\{B_{\text{out}},C_{\text{in}},C_{\text{out}},T\}$. Cross arcs: $B_{\text{in}}\to B_{\text{out}}$ (3) and $A_{\text{out}}\to C_{\text{in}}$ (4), capacity 7 (A1). So the maximum flow is 7, limited by node $B$ and arc $A\to C$ (A1).

### Example 3: a node that is the only bottleneck (4 marks)

A network has arcs $S\to A$ (8), $A\to B$ (3), $A\to T$ (4), $B\to T$ (4). Node $A$ has capacity 5 and node $B$ has capacity 2. Find the maximum flow and state the minimum cut in the original network.

Solution: Split: $S\to A_{\text{in}}$ (8), $A_{\text{in}}\to A_{\text{out}}$ (5), $A_{\text{out}}\to B_{\text{in}}$ (3), $A_{\text{out}}\to T$ (4), $B_{\text{in}}\to B_{\text{out}}$ (2), $B_{\text{out}}\to T$ (4) (M1).

Flow: $S\to A_{\text{in}}=5$, $A_{\text{in}}\to A_{\text{out}}=5$, $A_{\text{out}}\to T=4$, $A_{\text{out}}\to B_{\text{in}}=1$, $B_{\text{in}}\to B_{\text{out}}=1$, $B_{\text{out}}\to T=1$. Value $=4+1=5$ (A1).

Cut: $X=\{S,A_{\text{in}}\}$, $Y=\{A_{\text{out}},B_{\text{in}},B_{\text{out}},T\}$. The only arc from $X$ to $Y$ is the split arc $A_{\text{in}}\to A_{\text{out}}$ (5), so the capacity is 5 (M1). The minimum cut passes through node $A$: the capacity of $A$ is the bottleneck. Maximum flow $=5$ (A1).

## Exam technique and mark-scheme wording

- Show the split diagram, or list the split arcs with their capacities before finding the flow. Marks are given for splitting correctly and redirecting every arc into $v_{\text{in}}$ and out of $v_{\text{out}}$.
- Label every vertex clearly: $A_{\text{in}}$, $A_{\text{out}}$ (some mark schemes use $A_1$, $A_2$).
- Report the flow through each restricted vertex: "flow through $B=3$ (capacity 3)". This answers "find the flow through the junction".
- For a minimum cut, say which vertices are in $X$ and which are in $Y$ in the split network, then list the arcs from $X$ to $Y$, including split arcs. Translate: "the cut passes through node $B$ (3) and arc $A\to C$ (4)".
- "Explain why the flow is maximum" — give a cut in the split network with capacity equal to the flow value.
- Do not split unrestricted vertices. Splitting them as well does no harm only if the capacity is very large, but it adds clutter.

## Common examiner mistakes

1. **Treating the node capacity as an arc capacity without splitting.** You must split the node; an original arc has its own capacity.
2. **Redirecting arcs wrongly.** Every arc into $v$ ends at $v_{\text{in}}$; every arc out of $v$ starts at $v_{\text{out}}$.
3. **Forgetting a restricted node.** Check every vertex in the question for a capacity.
4. **Giving the split-network cut without translating it.** State which original node or arc each cut arc represents.
5. **Comparing the node capacity with flow out of the vertex only, not flow in as well.** Conservation makes them equal, so check the split arc.
6. **Not splitting a restricted source or sink.** Join a new source or sink by an arc of capacity $k$.
7. **Forgetting that a split arc can be in a minimum cut.** Minimum cuts are not always made of original arcs.
8. **Quoting the flow value without units when the question uses them.** Give the units, for example litres per minute.

## Self-check quiz

1. What is meant by the capacity of a vertex in a flow network?
2. Describe how to split a vertex $v$ of capacity $k$.
3. In the split network, which arcs play the role of the vertex capacity?
4. A vertex $A$ of capacity 4 is split. State which of the original arcs $S\to A$, $A\to T$, $A\to B$ change, and how.
5. A split network has a minimum cut containing the arc $B_{\text{in}}\to B_{\text{out}}$ of capacity 3 and the arc $A_{\text{out}}\to C_{\text{in}}$ of capacity 4. State the minimum cut capacity and what limits the flow.
6. True or false: every vertex in the original network must be split, whatever its type. Explain.
7. A source has capacity 2, and arcs leave it with capacities 5 and 4. How do you model this?
8. Explain why the flow on the split arc $v_{\text{in}}\to v_{\text{out}}$ equals the flow through the original vertex $v$.

## Self-check answers

1. The most flow per unit time that can pass through the vertex. (1 mark)
2. Replace $v$ by two vertices $v_{\text{in}}$ and $v_{\text{out}}$ joined by an arc $v_{\text{in}}\to v_{\text{out}}$ of capacity $k$; arcs into $v$ end at $v_{\text{in}}$ and arcs out of $v$ start at $v_{\text{out}}$. (2 marks)
3. The split arc $v_{\text{in}}\to v_{\text{out}}$: its capacity is $k$ and its flow is the flow through $v$. (1 mark)
4. $S\to A$ becomes $S\to A_{\text{in}}$; $A\to T$ becomes $A_{\text{out}}\to T$; $A\to B$ becomes $A_{\text{out}}\to B_{\text{in}}$. (2 marks)
5. Cut capacity $=3+4=7$. The flow is limited by node $B$ (capacity 3) and arc $A\to C$ (capacity 4). (2 marks)
6. False. Only vertices with a capacity limit need splitting; unrestricted vertices stay as they are. (1 mark)
7. Split the source, or add a new source $S_0$ with an arc $S_0\to S$ of capacity 2, and use $S_0$ as the source. (2 marks)
8. All flow entering $v$ arrives at $v_{\text{in}}$ and can leave $v_{\text{in}}$ only along the split arc; all flow leaving $v$ starts at $v_{\text{out}}$ and can reach $v_{\text{out}}$ only along the split arc. Conservation at both copies makes the split arc carry exactly the flow through $v$. (2 marks)
