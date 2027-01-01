**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC2.

## What you need to know

In a flow network the source $S$ sends flow to the sink $T$ along arcs with capacities. A **cut** is a way of splitting the vertices into two groups so that $S$ is in one group and $T$ is in the other. Think of drawing a line across the network that separates $S$ from $T$. Every drop of flow that gets from $S$ to $T$ must cross that line from the $S$-side to the $T$-side.

The **capacity of a cut** is the total capacity of the arcs that cross the line **in the direction from the source side to the sink side**. It measures how much flow could cross that line per unit time. Because all flow must cross every cut, the capacity of any cut is an upper bound on the value of any flow.

**Analogy:** A cut is like the firewall of a building. All the corridors from the street side to the courtyard pass through one wall. If the doorways in that wall can let only 7 people per minute through, then no more than 7 people per minute can get from the street to the courtyard — whatever the rest of the building looks like.

### 1. Definition of a cut and its capacity

A **cut** splits the vertex set into two parts $X$ and $Y$ such that

$$S \in X, \qquad T \in Y, \qquad X \cup Y = \text{all vertices}.$$

The vertices in $X$ are the **source side**; the vertices in $Y$ are the **sink side**.

The **capacity of the cut** $(X, Y)$ is

$$c(X,Y) = \sum_{\substack{i \in X,\; j \in Y}} c(i,j),$$

the sum of capacities of arcs that go **from $X$ to $Y$**.

Two kinds of arc are **not** counted:

- arcs that go from $Y$ to $X$ (from the sink side back to the source side);
- arcs with both ends in the same set ($X\to X$ or $Y\to Y$).

### 2. How much flow crosses a cut

For any feasible flow, let $f(X,Y)$ be the sum of flows on arcs from $X$ to $Y$, and $f(Y,X)$ the sum of flows on arcs from $Y$ to $X$. Then

$$\text{value of the flow} = f(X,Y) - f(Y,X).$$

Why: add up (flow out minus flow in) for all vertices in $X$. At every intermediate vertex in $X$ the result is 0 by conservation, and $S$ contributes the value $F$. Arcs inside $X$ cancel, and arcs crossing the cut give $f(X,Y) - f(Y,X)$. So $F = f(X,Y) - f(Y,X)$.

### 3. The value of a cut is an upper bound for the flow

Put the two facts together. Every flow on an arc is at most its capacity, and every flow is non-negative, so

$$F = f(X,Y) - f(Y,X) \le f(X,Y) \le c(X,Y).$$

So:

- the value of **any** flow is at most the capacity of **every** cut;
- the maximum flow is at most the capacity of any cut;
- the cut with the smallest capacity (the **minimum cut**) gives the best (smallest) upper bound on the maximum flow.

### 4. Finding the minimum cut in a small network

1. List every cut. With $n$ vertices, there are $2^{n-2}$ cuts: $S$ is always in $X$ and $T$ always in $Y$, and each of the other $n-2$ vertices can be in $X$ or in $Y$.
2. For each cut, add the capacities of the arcs that go from $X$ to $Y$. Ignore arcs from $Y$ to $X$ and arcs within one set.
3. Choose the cut with the smallest total. This is the minimum cut.

### 5. Link to the maximum flow

- For any flow, $F \le c(X,Y)$ for every cut.
- The **max-flow min-cut theorem** (DC3) says that the maximum flow equals the capacity of the minimum cut. So when a flow has the same value as the capacity of some cut, the flow is maximum and the cut is minimum.
- Do not confuse the two numbers: the cut capacity is a limit; the flow value is what currently travels.

## Key terms

| Term | Meaning |
| --- | --- |
| Cut $(X,Y)$ | A split of the vertices into a source side $X$ (with $S$) and a sink side $Y$ (with $T$) |
| Source side $X$ | The part of the vertex set that contains the source $S$ |
| Sink side $Y$ | The part of the vertex set that contains the sink $T$ |
| Capacity of a cut $c(X,Y)$ | Sum of capacities of arcs from $X$ to $Y$ |
| Forward arc | An arc from the source side $X$ to the sink side $Y$; counted in the cut capacity |
| Backward arc | An arc from the sink side $Y$ to the source side $X$; not counted in the cut capacity |
| $f(X,Y)$ | Sum of flows on arcs from $X$ to $Y$ |
| Net flow across a cut | $f(X,Y) - f(Y,X)$, which equals the value of the flow |
| Upper bound | A value the maximum flow cannot exceed |
| Minimum cut | The cut with the smallest capacity |
| Max-flow min-cut theorem | Maximum flow value equals minimum cut capacity |
| Number of cuts | $2^{n-2}$ for a network with $n$ vertices |

## Worked examples

### Example 1: capacity of a given cut (3 marks)

A network has arcs $S\to A$ (4), $S\to B$ (3), $A\to B$ (2), $A\to T$ (5), $B\to T$ (4), $B\to A$ (1), where the number in brackets is the capacity. Find the capacity of the cut with $X = \{S, A\}$ and $Y = \{B, T\}$.

1. Arcs from $X$ to $Y$: $S\to B$ (3), $A\to B$ (2), $A\to T$ (5). (M1)
2. Arc $B\to A$ goes from $Y$ to $X$, so it is not counted. (B1)
3. Capacity $= 3+2+5 = 10$. (A1)

### Example 2: finding the minimum cut (5 marks)

For the network in Example 1, list all the cuts and find the minimum cut and the best upper bound on the maximum flow.

1. The vertices other than $S$ and $T$ are $A$ and $B$, so there are $2^{2} = 4$ cuts. (B1)
2. $X=\{S\}$, $Y=\{A,B,T\}$: arcs $S\to A$ (4), $S\to B$ (3), capacity $= 7$. (M1)
3. $X=\{S,A\}$, $Y=\{B,T\}$: capacity $= 3+2+5 = 10$ (Example 1).
4. $X=\{S,B\}$, $Y=\{A,T\}$: arcs $S\to A$ (4), $B\to T$ (4), $B\to A$ (1), capacity $= 9$. (M1)
5. $X=\{S,A,B\}$, $Y=\{T\}$: arcs $A\to T$ (5), $B\to T$ (4), capacity $= 9$. (M1)
6. The minimum cut is $X=\{S\}$, $Y=\{A,B,T\}$ with capacity 7, so every flow has value at most 7. (A1)

A flow of value 7 does exist: send 4 along $S\to A\to T$ and 3 along $S\to B\to T$. So the maximum flow is 7, equal to the minimum cut capacity.

### Example 3: flow crossing a cut (5 marks)

In the network of Example 1, a flow is $S\to A$: 4, $S\to B$: 3, $A\to T$: 5, $B\to T$: 2, $B\to A$: 1, and $A\to B$: 0. For the cut $X=\{S,B\}$, $Y=\{A,T\}$, find the cut capacity, the flow across the cut, and check the bound.

1. Arcs from $X$ to $Y$: $S\to A$ (capacity 4), $B\to T$ (capacity 4), $B\to A$ (capacity 1). Capacity $= 4+4+1 = 9$. (M1)(A1)
2. Flow from $X$ to $Y$: $S\to A$: 4, $B\to T$: 2, $B\to A$: 1, total $f(X,Y) = 7$. (M1)
3. Flow from $Y$ to $X$: $A\to B$: 0, so $f(Y,X) = 0$. (B1)
4. Value $= f(X,Y) - f(Y,X) = 7 - 0 = 7$, which is at most the cut capacity 9. Check at the source: $4+3 = 7$; at the sink: $5+2 = 7$. Conservation holds. (A1)

### Example 4: counting cuts and explaining backward arcs (3 marks)

A flow network has 6 vertices including $S$ and $T$. State how many cuts it has. Explain why arcs from $Y$ to $X$ are not included in the capacity of a cut.

1. The other 4 vertices can each be in $X$ or in $Y$, so there are $2^{4} = 16$ cuts. (B1)
2. An arc from $Y$ to $X$ carries flow from the sink side back to the source side, so it does not help flow get from $S$ to $T$ across the cut. (B1)
3. Such flow reduces the net flow across the cut: $F = f(X,Y) - f(Y,X)$, so it cannot increase the flow value; only arcs from $X$ to $Y$ limit the value. (B1)

## Exam technique and mark-scheme wording

- Write the two sets of every cut clearly: "$X = \{S, A\}$, $Y = \{B, T\}$", and list the arcs you are adding: "$S\to B$ (3), $A\to B$ (2), $A\to T$ (5)".
- Say why an arc is excluded: "the arc $B\to A$ goes from $Y$ to $X$, so it is not counted." This earns an explanation mark.
- For "find the minimum cut", list **all** the cuts and their capacities. Choose the smallest and state it as a cut with its vertex sets, not only as a number: "minimum cut is $\{S\}$ against $\{A,B,T\}$, capacity 7."
- Give the upper bound conclusion: "so the maximum flow is at most 7."
- To show a flow is maximum, give a flow whose value equals a cut capacity, and quote the theorem: "value 7 equals the capacity of the cut $\{S\}\mid\{A,B,T\}$, so the flow is maximum by the max-flow min-cut theorem."
- Remember the source is always in $X$ and the sink always in $Y$; a split with $T$ in $X$ is not a cut for this purpose.

## Common examiner mistakes

1. Counting arcs from $Y$ to $X$ in the cut capacity. Only arcs from $X$ to $Y$ count.
2. Counting arcs inside $X$ or inside $Y$ because they appear on the diagram near the cut line.
3. Putting $T$ in $X$ or leaving $S$ out of $X$.
4. Missing a cut when listing them all. For 4 non-terminal vertices there are 16 cuts; check you have found the minimum, not just the first one.
5. Treating the capacity of a cut as a flow. The cut capacity is an upper bound; it need not be achievable by a flow.
6. Forgetting that the value of the flow is the **net** flow across the cut: $f(X,Y) - f(Y,X)$, not just $f(X,Y)$.
7. Reporting the minimum cut only as a number without giving the two vertex sets.
8. Thinking that a cut with small capacity near $T$ is automatically the minimum; every cut must be checked.

## Self-check quiz

1. Define a cut $(X,Y)$ of a flow network and define its capacity.
2. Explain why arcs from $Y$ to $X$ are not included in the capacity of the cut.
3. A network has arcs $S\to A$ (6), $S\to B$ (2), $A\to T$ (4), $B\to T$ (5), $A\to B$ (3). Find the capacity of the cut with $X=\{S\}$.
4. For the same network, find the capacity of the cut with $X=\{S,B\}$ and $Y=\{A,T\}$.
5. True or false: the capacity of a cut includes the capacities of arcs from $Y$ to $X$. Explain.
6. The minimum cut of a network has capacity 8. A flow has value 8. What can you conclude?
7. How many cuts does a flow network with 5 vertices, including $S$ and $T$, have?
8. For the network in question 3, find the capacity of the cut $X=\{S,A,B\}$, $Y=\{T\}$ and state the best upper bound on the maximum flow that you can get from questions 3, 4 and 8.

```youtube
id: drANxdVzqNo
title: OCR MEI MwA H: Network Flows: 04 Introducing Cuts
channel: TLMaths
```

```youtube
id: A-Ac-0PPNpw
title: OCR MEI MwA H: Network Flows: 05 Maximum Flow / Minimum Cut Theorem
channel: TLMaths
```

## Self-check answers

1. A cut splits the vertices into $X$ (containing $S$) and $Y$ (containing $T$). Its capacity is the sum of the capacities of the arcs from $X$ to $Y$. (2 marks)
2. Arcs from $Y$ to $X$ carry flow back towards the source side, so they do not carry flow from $S$ to $T$ across the cut. Net flow across the cut is $f(X,Y) - f(Y,X)$, so these arcs reduce the net flow and cannot raise the value. (2 marks)
3. Only $S\to A$ (6) and $S\to B$ (2) go from $X$ to $Y$. Capacity $= 6+2 = 8$. (1 mark)
4. From $X=\{S,B\}$ to $Y=\{A,T\}$: $S\to A$ (6) and $B\to T$ (5). The arc $A\to B$ goes from $Y$ to $X$ and is ignored. Capacity $= 6+5 = 11$. (2 marks)
5. False. Only arcs from $X$ to $Y$ count; arcs from $Y$ to $X$ are not included. (1 mark)
6. The flow is maximum and the cut is a minimum cut, because the flow value equals the cut capacity (max-flow min-cut theorem). (1 mark)
7. $2^{5-2} = 2^{3} = 8$. (1 mark)
8. $X=\{S,A,B\}$, $Y=\{T\}$: arcs $A\to T$ (4) and $B\to T$ (5), capacity $= 9$. The four cut capacities (questions 4, 5, 7 and 8) are 8, 11, 9 and 9, so the best upper bound on the maximum flow is 8 (the minimum cut). (2 marks)
