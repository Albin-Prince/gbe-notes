**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC3.

## What you need to know

A **flow network** has a source $S$, a sink $T$, and directed arcs each with a capacity $c(i,j)$. A **feasible flow** gives each arc a number $f(i,j)$ with $0 \le f(i,j) \le c(i,j)$ and the same total flow into and out of every vertex except $S$ and $T$. The **value** $F$ of the flow is the net flow leaving $S$.

Some arcs may be **saturated**: flow equals capacity. An arc that is not saturated has **spare capacity** $c(i,j)-f(i,j)$.

**Analogy:** Think of people leaving a stadium through a system of corridors. The most people per minute who can reach the exit equals the smallest number of turnstiles you can cut the stadium with — whichever line of doors you choose, no more can get through than the doors in that line can pass, and the tightest line is the real limit.

### 1. Residual capacity and augmenting paths

For an arc $i \to j$ with capacity $c$ and flow $f$:

- the **forward residual capacity** is $c - f$, the amount by which the flow can be increased;
- the **backward residual capacity** is $f$, the amount by which the flow can be decreased (as if a phantom arc $j \to i$ could carry up to $f$).

An **augmenting path** is a path from $S$ to $T$ in which every step is either a forward arc with $c-f>0$ or a backward arc with $f>0$. The **bottleneck** $\delta$ is the smallest residual capacity along the path. Sending $\delta$ along the path adds $\delta$ to every forward arc and subtracts $\delta$ from every backward arc. Conservation still holds and the value of the flow goes up by $\delta$.

### 2. The maximum flow–minimum cut theorem

**Theorem (max-flow min-cut).** In any flow network, the value of a maximum flow equals the capacity of a minimum cut.

In symbols, if $\mathcal{C}$ is the set of all cuts $(X,Y)$ with $S \in X$ and $T \in Y$,

$$F_{\max} = \min_{(X,Y)} c(X,Y).$$

### 3. Why no flow can beat any cut

Take any feasible flow and any cut $(X,Y)$. Add up (flow out minus flow in) for all vertices in $X$. At every vertex of $X$ except $S$ this is 0, and $S$ contributes $F$, so

$$F = f(X,Y) - f(Y,X).$$

Every arc from $X$ to $Y$ carries at most its capacity, and every arc from $Y$ to $X$ carries at least 0, so

$$F \le c(X,Y) - 0 = c(X,Y).$$

This holds for every cut, so the maximum flow cannot exceed the capacity of any cut, that is $F_{\max} \le \min c(X,Y)$.

### 4. Why maximum flow gives a cut of equal capacity

Start with any flow and augment along paths until no augmenting path is left. Let $X$ be the set of vertices reachable from $S$ using arcs with positive residual capacity, and let $Y$ be the rest. Since $T$ cannot be reached, $T \in Y$, so $(X,Y)$ is a cut.

1. If $i \in X$ and $j \in Y$ and $i \to j$ is an arc, then it must be saturated: if $f<c$ then $j$ would be reachable, so $f(i,j)=c(i,j)$.
2. If $j \in Y$ and $i \in X$ and $j \to i$ is an arc, then its flow must be 0: if $f>0$ then $i$ could step back along it to $j$, so $j$ would be reachable, and $f(j,i)=0$.

Put these into $F = f(X,Y)-f(Y,X)$:

$$F = c(X,Y) - 0 = c(X,Y).$$

So the flow's value equals the capacity of this cut. By part 3 no flow can exceed it, so the flow is maximum and the cut is minimum. Together with part 3 this proves the theorem.

### 5. Using the theorem to solve problems

1. Find an augmenting path from $S$ to $T$; send the bottleneck amount along it.
2. Repeat until $T$ cannot be reached. The value reached is the maximum flow.
3. Find the vertices reachable from $S$ in the final residual network. They form the source side $X$ of a minimum cut.
4. Check: the capacity of this cut equals the value of the flow. That equality is the proof that both are optimal.

If capacities are whole numbers, each augmentation adds at least 1 to $F$, and $F$ can never exceed the capacity of any cut, so the process must stop.

## Key terms

| Term | Meaning |
|---|---|
| Feasible flow | Every arc obeys $0\le f\le c$, and flow is conserved at every vertex except $S$ and $T$. |
| Value of a flow $F$ | Total net flow leaving $S$ (equal to the net flow entering $T$). |
| Saturated arc | An arc whose flow equals its capacity, so $f=c$ and forward residual capacity is 0. |
| Residual capacity (forward) | $c-f$: how much more flow the arc can take. |
| Residual capacity (backward) | $f$: how much flow on the arc can be cancelled. |
| Augmenting path | A path $S$ to $T$ in the residual network, using forward arcs with $c-f>0$ and backward arcs with $f>0$. |
| Bottleneck | The smallest residual capacity along an augmenting path. |
| Max-flow min-cut theorem | Maximum flow value $=$ minimum cut capacity. |
| Minimum cut | A cut $(X,Y)$ of least capacity; it proves no larger flow can exist. |
| Reachable set | Vertices you can reach from $S$ in the residual network; at maximum flow it is the source side of a minimum cut. |
| Optimality certificate | A flow and a cut with equal value, proving the flow is maximum. |

## Worked examples

### Example 1: max flow, min cut, and the theorem (4 marks)

A network has arcs $S\to A$ (3), $S\to B$ (2), $A\to T$ (2), $B\to T$ (2), $A\to B$ (1). Find the maximum flow and a minimum cut, and verify the theorem.

Solution: Send 2 along $S\to A\to T$ and 2 along $S\to B\to T$ (M1). The value is $2+2=4$ (A1). No augmenting path remains: $S\to A$ and $S\to B$ are both saturated.

Take $X=\{S,A,B\}$, $Y=\{T\}$. The only arcs from $X$ to $Y$ are $A\to T$ (2) and $B\to T$ (2), so $c(X,Y)=2+2=4$ (M1). The flow value equals the cut capacity, so the flow is maximum and the cut is minimum (A1).

### Example 2: finding the maximum flow and proving it (6 marks)

A network has arcs $S\to A$ (5), $S\to B$ (4), $A\to B$ (3), $A\to C$ (2), $B\to C$ (4), $C\to T$ (3), $A\to T$ (2), $B\to T$ (3). Find the maximum flow and a minimum cut.

Solution: Augment along these paths (M1):

1. $S\to A\to T$: bottleneck 5, 4, 2, so 2.
2. $S\to B\to T$: bottleneck 4, 3, so 3.
3. $S\to A\to C\to T$: residual $S\to A$ is 3, $A\to C$ is 2, $C\to T$ is 3, so 2.
4. $S\to B\to C\to T$: residual $S\to B$ is 1, $B\to C$ is 4, $C\to T$ is 1, so 1.

Value $F=2+3+2+1=8$ (A1). Flow on the arcs: $S\to A=4$, $S\to B=4$, $A\to B=0$, $A\to C=2$, $A\to T=2$, $B\to C=1$, $B\to T=3$, $C\to T=3$ (A1).

Reachability from $S$: $S\to A$ has residual 1, so $A$ is reachable; $A\to B$ has residual 3, so $B$ is reachable; $B\to C$ has residual 3, so $C$ is reachable; $C\to T$ is saturated, $B\to T$ is saturated and $A\to T$ is saturated, so $T$ is not reachable (M1).

Take $X=\{S,A,B,C\}$ and $Y=\{T\}$. The arcs from $X$ to $Y$ are $A\to T$ (2), $B\to T$ (3) and $C\to T$ (3), giving $c(X,Y)=2+3+3=8$ (A1). The flow value 8 equals the cut capacity 8, so the flow is maximum (A1).

### Example 3: showing that a given flow is maximum (5 marks)

A network has arcs $S\to A$ (5), $S\to B$ (2), $A\to B$ (1), $A\to T$ (2), $B\to T$ (3). A flow has $S\to A=3$, $S\to B=2$, $A\to B=1$, $A\to T=2$, $B\to T=3$. Show that this flow is maximum.

Solution: Check conservation: at $A$, in 3, out $1+2=3$; at $B$, in $2+1=3$, out 3. Value $F=3+2=5$ (M1).

Take $X=\{S,A,B\}$, $Y=\{T\}$. The arcs from $X$ to $Y$ are $A\to T$ (2) and $B\to T$ (3), so the cut capacity is $2+3=5$ (M1, A1).

The flow has value 5 and the cut has capacity 5. By the max-flow min-cut theorem every flow is at most every cut, so no flow can exceed 5 (M1). This flow reaches 5, so it is maximum (A1).

## Exam technique and mark-scheme wording

- "Find the maximum flow" — show each augmenting path (or the final flow on every arc) and state the value with its units, for example "maximum flow $=8$ litres per second".
- "Write down a minimum cut" — name the sets, for example "$X=\{S,A,B,C\}$, $Y=\{T\}$, capacity $=8$". Give the source side and the sink side, not just a list of arcs.
- "Explain why the flow is maximum" — the mark is for comparing the two numbers: "flow value = cut capacity = 8, so by the max-flow min-cut theorem the flow is maximum". Both numbers must be stated.
- A cut and a flow that share the same value are a complete proof of optimality. You do not need to list every cut.
- In the theorem proof, the key marks are for: no unsaturated arc from $X$ to $Y$; no arc with positive flow from $Y$ to $X$; and $F=f(X,Y)-f(Y,X)=c(X,Y)$.
- When the question asks for a cut, check that $S$ is in $X$ and $T$ is in $Y$. A "cut" with $S$ and $T$ on the same side is not a cut.

## Common examiner mistakes

1. **Counting arcs from $Y$ to $X$ in the cut capacity.** Only arcs from the source side $X$ to the sink side $Y$ are counted.
2. **Stopping when a forward arc is blocked.** You may need to cancel flow with a backward arc; check the residual network, not only unused capacity.
3. **Assuming the flow is maximum because no forward path is obvious.** Prove it with a cut of the same capacity.
4. **Writing a minimum cut as a set of arcs only.** Give the vertex sets $X$ and $Y$.
5. **Forgetting flow conservation when reporting an augmented flow.** Check every internal vertex in and out.
6. **Adding the full bottleneck to a backward arc.** On a backward arc you subtract $\delta$, not add.
7. **Claiming the theorem says "a cut has capacity equal to the max flow".** It says the *smallest* cut capacity equals the max flow; other cuts can be larger.

## Self-check quiz

1. State the max-flow min-cut theorem.
2. Define the forward residual capacity and the backward residual capacity of an arc with capacity $c$ and flow $f$.
3. A network has arcs $S\to A$ (4), $S\to B$ (3), $A\to T$ (3), $B\to T$ (3), $A\to B$ (2). Find the maximum flow and a minimum cut.
4. An arc $A\to B$ has capacity 7 and flow 4. State its forward residual capacity and its backward residual capacity.
5. True or false: if a flow has value 9 and some cut has capacity 9, then the flow is maximum. Explain.
6. In the proof of the theorem, explain why an arc from $Y$ to $X$ must have flow 0 in the final residual network.
7. In the same proof, explain why an arc from $X$ to $Y$ must be saturated.
8. Explain why the augmenting path procedure must stop when all capacities are whole numbers.

```youtube
id: A-Ac-0PPNpw
title: OCR MEI MwA H: Network Flows: 05 Maximum Flow / Minimum Cut Theorem
channel: TLMaths
```

## Self-check answers

1. The value of a maximum flow from $S$ to $T$ equals the capacity of a minimum cut. (1 mark)
2. Forward residual capacity $=c-f$; backward residual capacity $=f$. (2 marks)
3. Send 3 along $S\to A\to T$ and 3 along $S\to B\to T$, value 6. With $X=\{S,A,B\}$, $Y=\{T\}$: $A\to T$ (3) and $B\to T$ (3) give capacity 6, so the flow is maximum and the cut is minimum. (3 marks)
4. Forward $=7-4=3$; backward $=4$. (2 marks)
5. True. Every flow is at most every cut, so the minimum cut is at least 9; since this cut has capacity 9 it is a minimum cut, and the flow of value 9 reaches it, so the flow is maximum. (2 marks)
6. $i\in X$ is reachable from $S$. If $j\to i$ had flow $f>0$, there would be a backward step from $i$ to $j$ with residual $f>0$, so $j$ would be reachable and $j\in X$; contradiction. (2 marks)
7. If $i\to j$ had $f<c$, there would be a forward step with residual $c-f>0$, so $j$ would be reachable and $j\in X$; contradiction. So $f=c$. (2 marks)
8. Each augmentation adds at least 1 to $F$. The flow value can never exceed the capacity of any fixed cut, so $F$ cannot increase without limit; after finitely many steps no augmenting path remains. (2 marks)
