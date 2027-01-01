**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC6.

## What you need to know

So far each arc has an **upper capacity** $c$: the flow cannot exceed it. Some real networks also have a **lower bound** $\ell$ on an arc: a contract says a pipeline must carry at least 2 million litres a day, or a bus route must run at least 3 buses per hour. We write the arc as $\ell \le f \le c$, for example $2 \le f \le 6$.

A **feasible flow** with lower bounds must satisfy:

- $\ell(i,j) \le f(i,j) \le c(i,j)$ on every arc;
- flow in $=$ flow out at every vertex except $S$ and $T$.

Now three new things can happen: a feasible flow may not exist at all; the minimum possible value of a flow may be more than 0; and the maximum value may be smaller than without the lower bounds. It is also possible to meet the lower bounds and still send extra flow up to the upper capacities.

**Analogy:** A bus company has a contract to run at least 2 buses per hour on some routes (lower bounds) and has only 6 buses available for a route (upper capacity). Even on the quietest schedule it must send the contracted buses; the question is whether the depot and the roads can support that minimum.

### 1. Removing the lower bounds

For each arc, split the flow into two parts: the forced part $\ell$ and the **extra flow** $x$, so

$$f = \ell + x, \qquad 0 \le x \le c - \ell.$$

Replace the arc by one of capacity $u - \ell$ carrying $x$, where $u$ is the upper capacity. Now the lower bound is built in, but conservation may fail, because the forced parts $\ell$ may not balance at a vertex.

At each vertex $v$ define the **excess**

$$e(v) = (\text{total lower bounds on arcs into } v) - (\text{total lower bounds on arcs out of } v).$$

Then conservation for the extra flows needs

$$\sum_{\text{out}} x - \sum_{\text{in}} x = e(v).$$

If $e(v) > 0$ the vertex has a surplus of forced inflow that must be sent out; if $e(v) < 0$ it needs extra inflow to make up a deficit.

### 2. Finding a feasible flow

1. For each arc write the lower bound $\ell$, the upper capacity $c$, and the extra capacity $c-\ell$.
2. Add a **return arc** $T \to S$ with a very large capacity, so that $S$ and $T$ can be treated like ordinary vertices that must conserve flow. Flow on this arc equals the value of the flow from $S$ to $T$.
3. Compute $e(v)$ at every vertex, including $S$ and $T$.
4. Add a supersource $SS$ and supersink $TT$. For each vertex with $e(v)>0$ add $SS \to v$ with capacity $e(v)$. For each vertex with $e(v)<0$ add $v \to TT$ with capacity $-e(v)$.
5. Find the maximum flow from $SS$ to $TT$ on the extra capacities together with the return arc.
6. If the flow saturates every arc out of $SS$ (so its value is $\sum e(v)$ over $e(v)>0$), the lower bounds are feasible. If not, no feasible flow exists.
7. The flow on each original arc is $f = \ell + x$.

### 3. Maximum and minimum value

Once one feasible flow exists with value $F_0$:

- **Maximum:** delete $SS$, $TT$ and the return arc, then augment from $S$ to $T$ in the residual network of the extra capacities ($c-\ell$ is the capacity, $x$ the flow). Every arc stays above its lower bound because $x$ is never negative.
- **Minimum:** augment in the opposite direction, from $T$ back to $S$ along backward arcs of the extra flow, which reduces $x$ and lowers $F$. Stop when no such path exists.
- Every integer value between the minimum and the maximum can be achieved.

**Bounds from cuts.** For any cut $(X,Y)$, flow across it is at most each arc's upper capacity, and arcs from $Y$ to $X$ carry at least their lower bound, so

$$F = f(X,Y) - f(Y,X) \le \sum_{X \to Y} c - \sum_{Y \to X} \ell.$$

A flow whose value equals this bound for some cut proves it is maximum. Also $F$ is at least the sum of the lower bounds on the arcs leaving $S$, and at least the sum of the lower bounds on the arcs entering $T$.

## Key terms

| Term | Meaning |
|---|---|
| Lower bound $\ell$ | The least flow the arc must carry: $f \ge \ell$. |
| Upper capacity $c$ | The most the arc can carry: $f \le c$. |
| Extra capacity | $c-\ell$: the room above the lower bound. |
| Extra flow $x$ | $f-\ell$, with $0 \le x \le c-\ell$. |
| Excess $e(v)$ | Lower-bound inflow minus lower-bound outflow at vertex $v$. |
| Return arc | Artificial arc $T\to S$ of very large capacity; it turns a flow into a circulation so every vertex conserves. |
| Feasible flow | One that respects $0\le f\le c$ (or $\ell\le f\le u$) and conservation at internal vertices. |
| Shortage of feasibility | When the max $SS$–$TT$ flow does not saturate the arcs from $SS$: no feasible flow exists. |
| Range of values | Set of possible values of a feasible flow, from minimum to maximum. |
| Adjusted cut bound | $\sum_{X\to Y} c - \sum_{Y\to X}\ell$: upper bound on the value of any feasible flow. |

## Worked examples

### Example 1: feasible flow and maximum value (6 marks)

A network has arcs with bounds $S\to A$: $2 \le f \le 6$; $S\to B$: $0 \le f \le 4$; $A\to B$: $0 \le f \le 2$; $A\to T$: $1 \le f \le 5$; $B\to T$: $0 \le f \le 5$. Find a feasible flow and the maximum value of a flow.

Solution: Lower bounds are $S\to A=2$ and $A\to T=1$. Extra capacities: $S\to A$ 4, $S\to B$ 4, $A\to B$ 2, $A\to T$ 4, $B\to T$ 5 (M1).

Add the return arc $T\to S$. Excesses: $e(S)=0-2=-2$, so $S\to TT$ (2); $e(A)=2-1=+1$, so $SS\to A$ (1); $e(B)=0$; $e(T)=1-0=+1$, so $SS\to T$ (1) (M1).

Max $SS\to TT$ flow is 2, using $SS\to A\to T\to S\to TT$ (1) and $SS\to T\to S\to TT$ (1). The extra flow is $x(A\to T)=1$ and the return arc carries 2, so the value is 2 (A1). Hence $f(S\to A)=2$, $f(A\to T)=1+1=2$, all other arcs 0. Check: $S\to A$ out 2 equals $A\to T$ out 2, and both lower bounds hold (A1).

Maximum: remove $SS$, $TT$ and the return arc; augment from $S$ to $T$ in the extra network:

1. $S\to A\to T$: $\min(4,3)=3$, value 5; extra flow $S\to A=3$, $A\to T=4$.
2. $S\to A\to B\to T$: $\min(1,2,5)=1$, value 6; extra flow $S\to A=4$, $A\to B=1$, $B\to T=1$.
3. $S\to B\to T$: $\min(4,4)=4$, value 10; extra flow $S\to B=4$, $B\to T=5$ (M1).

Final flow $f=\ell+x$: $S\to A=6$, $S\to B=4$, $A\to B=1$, $A\to T=5$, $B\to T=5$. Value $=10$ (A1). The cut $X=\{S\}$ has upper capacity $6+4=10$, so no feasible flow can exceed 10: the maximum is 10.

### Example 2: range of possible values (6 marks)

A network has arcs with bounds $S\to A$: $3 \le f \le 7$; $S\to B$: $1 \le f \le 5$; $A\to B$: $0 \le f \le 4$; $A\to C$: $2 \le f \le 6$; $B\to C$: $0 \le f \le 3$; $B\to T$: $1 \le f \le 4$; $C\to T$: $2 \le f \le 6$. Find the range of possible values of a feasible flow.

Solution: Every feasible flow has value at least the lower bounds leaving $S$: $3+1=4$ (M1). This is achievable: $S\to A=3$, $S\to B=1$, $A\to C=3$, $B\to T=1$, $C\to T=3$, and $A\to B=B\to C=0$ (A1). Check: at $A$, in 3, out 3; at $B$, in 1, out 1; at $C$, in 3, out 3; all bounds hold. So the minimum value is 4 (A1).

For the maximum, take the cut $X=\{S,A,B,C\}$, $Y=\{T\}$: no arcs go from $Y$ to $X$, so the adjusted bound is $c(B\to T)+c(C\to T)=4+6=10$ (M1).

A flow of value 10 exists: $S\to A=5$, $S\to B=5$, $A\to C=5$, $B\to C=1$, $B\to T=4$, $C\to T=6$, with $A\to B=0$ (M1). Check conservation: at $A$, 5 in and 5 out; at $B$, 5 in and $1+4=5$ out; at $C$, $5+1=6$ in and 6 out. All bounds hold (A1). So the range of possible values is $4 \le F \le 10$.

### Example 3: showing that no feasible flow exists (3 marks)

A network has arcs with bounds $S\to A$: $4 \le f \le 6$; $S\to B$: $1 \le f \le 3$; $A\to T$: $1 \le f \le 2$; $B\to T$: $0 \le f \le 1$; $A\to B$: $0 \le f \le 1$. Show that no feasible flow exists.

Solution: The lower bounds on the arcs leaving $S$ force $F \ge 4+1=5$ (M1). The cut $X=\{S,A,B\}$, $Y=\{T\}$ has arcs $A\to T$ and $B\to T$ only, with total upper capacity $2+1=3$, so every flow has $F \le 3$ (M1). Since $5 \le F \le 3$ is impossible, no feasible flow exists (A1).

## Exam technique and mark-scheme wording

- Write the lower bound, upper capacity and extra capacity of each arc clearly before any flow work. Marks come from the extra capacities and from the excess at each vertex.
- Show the excess at every vertex with its sign, and the arcs $SS\to v$ or $v\to TT$ added. The capacity of $SS\to v$ is $e(v)$ when $e(v)>0$.
- If the $SS$–$TT$ flow does not saturate the arcs from $SS$, write "the lower bounds cannot all be satisfied, so no feasible flow exists". Do not try to force a flow.
- State a feasible flow as flow on each original arc, with $f=\ell+x$ added back, and check the bounds explicitly.
- "Find the range of possible values" — answer as an inequality, $4 \le F \le 10$, and prove minimum and maximum separately.
- The adjusted cut bound is $\sum_{X\to Y} c - \sum_{Y\to X}\ell$. Do not include arcs from $Y$ to $X$ at their upper capacities.

## Common examiner mistakes

1. **Forgetting to add the lower bound back.** Report $f=\ell+x$, not $x$.
2. **Ignoring conservation for the forced parts.** Extra flow can only balance the excess $e(v)$; you must add the $SS$ and $TT$ arcs.
3. **Forgetting the return arc.** Without it, $S$ and $T$ cannot conserve and the feasible flow is lost.
4. **Saying "no feasible flow" too early.** A feasible flow exists whenever the $SS$–$TT$ flow saturates every arc out of $SS$.
5. **Cutting a lower-bound arc at zero in a cut.** An arc from $Y$ to $X$ carries at least its lower bound, so subtract $\ell$ in the adjusted bound.
6. **Assuming the minimum value is 0.** The minimum is at least the sum of the lower bounds leaving $S$ (and of those entering $T$).
7. **Augmenting below a lower bound.** When reducing flow, $x$ cannot go below 0, since $f$ cannot go below $\ell$.

## Self-check quiz

1. Write down the two conditions on the flow in an arc with lower bound $\ell$ and upper capacity $c$.
2. Define the extra capacity and the excess $e(v)$ of a lower-bound network.
3. Why is the return arc $T\to S$ added when finding a feasible flow?
4. A network has arcs with bounds $S\to A$: $2 \le f \le 5$; $S\to B$: $0 \le f \le 3$; $A\to T$: $1 \le f \le 4$; $B\to T$: $0 \le f \le 4$; $A\to B$: $0 \le f \le 2$. Find the minimum and maximum possible values of a feasible flow.
5. In the lower-bound method, what does it mean if the maximum $SS$–$TT$ flow does not saturate the arcs out of $SS$?
6. Can the flow on an arc with lower bound 2 ever be zero? Explain.
7. Why is every feasible flow value at least the sum of the lower bounds on the arcs leaving $S$?
8. State the adjusted cut bound for a cut $(X,Y)$ and explain why arcs from $Y$ to $X$ are subtracted at their lower bounds.

## Self-check answers

1. $\ell \le f \le c$. (1 mark)
2. Extra capacity $=c-\ell$. Excess $e(v)=$ total lower bounds into $v$ minus total lower bounds out of $v$. (2 marks)
3. It lets $S$ and $T$ conserve flow like other vertices and turns a flow from $S$ to $T$ into a circulation; its flow equals the value of the flow. (2 marks)
4. Minimum: lower bounds leaving $S$ sum to $2+0=2$, achieved by $S\to A=2$, $A\to T=2$, all other arcs 0. Maximum: the cut $X=\{S\}$ gives $5+3=8$; a flow of value 8 is $S\to A=5$, $S\to B=3$, $A\to T=4$, $A\to B=1$, $B\to T=4$ (check: at $A$, 5 in, 5 out; at $B$, $3+1=4$ in, 4 out). So $2\le F\le 8$. (4 marks)
5. It means the lower bounds cannot all be met: no feasible flow exists. (1 mark)
6. No. The lower bound requires $f\ge 2$ on that arc. (1 mark)
7. Each arc leaving $S$ carries at least its lower bound, so the total flow out of $S$ is at least the sum of those lower bounds. (1 mark)
8. $F \le \sum_{X\to Y} c - \sum_{Y\to X}\ell$. Each arc from $Y$ to $X$ carries at least $\ell$, and these flows cross the cut back towards the source side, reducing the net flow $F=f(X,Y)-f(Y,X)$. (2 marks)
