**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC5.

## What you need to know

In a flow network each arc is labelled flow/capacity, for example $4/6$ means capacity 6 with flow 4. A flow is **feasible** if no arc carries more than its capacity, no arc carries a negative flow, and at every vertex except the source $S$ and sink $T$ the total flow in equals the total flow out.

An exam question often gives a partly completed feasible flow and asks you to **augment** it: increase the value of the flow until it is as large as possible.

**Analogy:** Think of tapping extra water through a system of pipes. A pipe that is not full can take more. A pipe that is full can take more only if you first send some of its water back the other way, freeing space for a new route.

### 1. Residual capacity

For each arc $i \to j$ with capacity $c$ and current flow $f$:

- **Forward spare capacity** $= c - f$. Room to send more along the arrow.
- **Backward spare capacity** $= f$. Room to cancel flow, moving up to $f$ units back against the arrow.

An **augmenting path** is a path from $S$ to $T$ where every step goes with the arrow along an arc with $c-f>0$, or against the arrow along an arc with $f>0$. The path may use backward steps.

The **bottleneck** $\delta$ is the smallest spare capacity among the steps of the path. Add $\delta$ to the flow on each forward arc of the path and subtract $\delta$ from the flow on each backward arc. The result is still feasible, and the value $F$ of the flow increases by $\delta$.

### 2. The labelling procedure

1. Start at $S$. Mark (label) $S$ as reached.
2. From a reached vertex $i$, you may reach $j$ along an arc $i \to j$ if $c(i,j)-f(i,j)>0$ (forward spare capacity).
3. From a reached vertex $j$, you may reach $i$ along an arc $i \to j$ if $f(i,j)>0$ (cancel some flow, a backward step).
4. Repeat until $T$ is reached, or until no more vertices can be reached.
5. If $T$ is reached, record the path found, send the bottleneck amount along it, and start again from $S$ with the updated flows.
6. If $T$ cannot be reached, the flow is maximum. The vertices reached from $S$ form the source side $X$ of a minimum cut; the remaining vertices form $Y$.

### 3. Why the procedure stops at the maximum

When $T$ cannot be reached, let $X$ be the reached vertices and $Y$ the rest. Every arc from $X$ to $Y$ must be saturated, otherwise its end in $Y$ would be reachable. Every arc from $Y$ to $X$ must carry zero flow, otherwise its start in $Y$ would be reachable by a backward step from $X$. So the flow value equals

$$F = f(X,Y) - f(Y,X) = c(X,Y) - 0 = c(X,Y).$$

Thus the flow value equals the capacity of a cut, so by the max-flow min-cut theorem the flow is maximum.

### 4. Method for an exam question

1. Check the given flow is feasible: conservation at each internal vertex and $0 \le f \le c$.
2. Write the spare capacities: forward $c-f$ and backward $f$.
3. Find an augmenting path from $S$ to $T$; state its bottleneck $\delta$.
4. Update the flow: forward arcs $+\delta$, backward arcs $-\delta$.
5. Repeat until no augmenting path remains.
6. State the maximum value and give the minimum cut from the reachable vertices, with its capacity equal to the value.

Note: if a question already gives a complete flow and only asks for the final value, still check the residual network. A path that uses a backward arc can exist even when every arc leaving $S$ towards the obvious route is full.

## Key terms

| Term | Meaning |
|---|---|
| Flow/capacity | Notation such as $4/6$: flow 4 on an arc of capacity 6. |
| Feasible flow | $0\le f\le c$ on every arc and flow conserved at every internal vertex. |
| Value $F$ | Net flow leaving the source $S$; also the net flow entering $T$. |
| Forward spare capacity | $c-f$: amount by which the flow on an arc can be increased. |
| Backward spare capacity | $f$: amount by which the flow on an arc can be decreased. |
| Augmenting path | A path $S$ to $T$ in the residual network, possibly using backward steps. |
| Bottleneck $\delta$ | The smallest spare capacity on the augmenting path; the amount added to $F$. |
| Backward step | Moving against an arc that carries flow, subtracting from its flow. |
| Labelling procedure | Marking vertices reachable from $S$ in the residual network to find a path or a min cut. |
| Reachable set | Vertices reachable from $S$ when no augmenting path exists; source side of a min cut. |

## Worked examples

### Example 1: augmenting with a backward arc (5 marks)

A network has arcs $S\to A$ (4), $S\to B$ (3), $A\to B$ (3), $A\to T$ (3), $B\to T$ (4). The current flow is $S\to A=4$, $S\to B=1$, $A\to B=3$, $A\to T=1$, $B\to T=4$ with value 5. Augment the flow to the maximum.

Solution: Check conservation: at $A$, in 4, out $3+1=4$; at $B$, in $1+3=4$, out 4; value $=4+1=5$ (M1).

Spare capacities: $S\to A$ forward 0; $S\to B$ forward 2; $A\to B$ forward 0, backward 3; $A\to T$ forward 2; $B\to T$ forward 0 (M1).

$S\to A$ and $B\to T$ are saturated, so go $S\to B$ (spare 2), then backward along $A\to B$ from $B$ to $A$ (spare 3), then $A\to T$ (spare 2). The bottleneck is $\delta=\min(2,3,2)=2$ (M1).

Update: $S\to B$ goes from 1 to 3; $A\to B$ goes from 3 to 1 (subtract 2); $A\to T$ goes from 1 to 3. New value $=5+2=7$ (A1).

No augmenting path remains: $S\to A$ and $S\to B$ are both saturated. With $X=\{S\}$, the cut capacity is $4+3=7$, so the maximum flow is 7 (A1).

### Example 2: augmenting from zero to maximum (5 marks)

A network has arcs $S\to A$ (5), $S\to B$ (3), $A\to B$ (2), $A\to C$ (3), $B\to C$ (2), $C\to T$ (4), $A\to T$ (1). Find the maximum flow.

Solution: Augment along:

1. $S\to A\to T$: bottleneck 1. Flow: $S\to A=1$, $A\to T=1$.
2. $S\to B\to C\to T$: bottleneck $\min(3,2,4)=2$. Flow: $S\to B=2$, $B\to C=2$, $C\to T=2$.
3. $S\to A\to C\to T$: spare on $S\to A$ is 4, on $A\to C$ is 3, on $C\to T$ is 2, so bottleneck 2. Flow: $S\to A=3$, $A\to C=2$, $C\to T=4$ (M1, A1).

Value $=3+2=5$ (A1). No augmenting path remains: from $S$ we reach $A$ (spare 2) and $B$ (spare 1); from $A$ we reach $C$ (spare 1 on $A\to C$) and from $B$ to $C$, but $C\to T$ is full and $A\to T$ is full. So $X=\{S,A,B,C\}$ and $Y=\{T\}$ (M1). Cut capacity $=A\to T\,(1)+C\to T\,(4)=5$, so the maximum flow is 5 (A1).

### Example 3: maximum flow and the cut from the reachable set (4 marks)

A network has arcs $S\to A$ (4), $S\to B$ (3), $A\to B$ (3), $A\to C$ (2), $B\to C$ (2), $C\to T$ (4), $A\to T$ (2), $B\to T$ (1). Find the maximum flow and the minimum cut.

Solution: Augment along $S\to A\to T$, $\delta=2$; $S\to B\to T$, $\delta=1$; $S\to A\to C\to T$, $\delta=2$; $S\to B\to C\to T$, $\delta=2$ (M1). Final flows: $S\to A=4$, $S\to B=3$, $A\to T=2$, $A\to C=2$, $B\to T=1$, $B\to C=2$, $C\to T=4$, value $=7$ (A1).

Both arcs from $S$ are saturated, so $X=\{S\}$ and $Y=\{A,B,C,T\}$ (M1). Capacity $=4+3=7$, equal to the flow value, so the flow is maximum and the cut is minimum (A1).

## Exam technique and mark-scheme wording

- Show the spare capacity on each arc you use, or state the bottleneck value: "bottleneck $=\min(2,3,2)=2$".
- Say "augment along $S\to B\to A\to T$ with $\delta=2$" and then write the new flow on every arc that changed, or redraw the diagram with new flow/capacity labels.
- If you use a backward arc, write the direction clearly: "$B\to A$ backward along $A\to B$".
- "Explain why the flow is maximum" — give the reachable set $X$ from $S$ in the residual network, the cut capacity, and the sentence "flow value = cut capacity = 7, so by the max-flow min-cut theorem the flow is maximum".
- Do not forget to add $\delta$ to the value of the flow at each augmentation.
- When the answer must be in context, give the meaning of the value, for example "7 vehicles per minute".

## Common examiner mistakes

1. **Adding $\delta$ to every arc on the path.** On a backward arc you subtract $\delta$.
2. **Ignoring backward arcs.** A saturated forward arc may still be used backwards if it carries flow, and that can unlock a new route.
3. **Exceeding an arc capacity.** Check $c-f>0$ on every forward step, and $f\ge\delta$ on every backward step.
4. **Losing conservation.** After updating, check each internal vertex still has flow in equal to flow out.
5. **Stopping at the first blocked route.** Continue until no path from $S$ to $T$ exists in the residual network.
6. **Giving a cut before finding the reachable set.** The source side is the set reachable from $S$, not any convenient collection of vertices.
7. **Forgetting to state the final value separately.** Write "maximum flow $=7$" at the end.

## Self-check quiz

1. Define forward spare capacity and backward spare capacity for an arc of capacity $c$ and flow $f$.
2. How do you recognise an augmenting path from $S$ to $T$?
3. An arc has capacity 8 and flow 5. State its forward spare capacity and its backward spare capacity.
4. A network has $S\to A$ (capacity 6, flow 4), $A\to T$ (capacity 5, flow 4), $S\to B$ (capacity 4, flow 4), $B\to T$ (capacity 6, flow 4). Give an augmenting path and its bottleneck, and the new value of the flow.
5. After the maximum flow is reached, how do you find a minimum cut from the residual network?
6. In the final residual network the vertices reachable from $S$ are $S,A,B$, and the only arcs from this set to the rest are $A\to T$ (capacity 3, flow 3) and $B\to T$ (capacity 4, flow 4). What is the maximum flow?
7. True or false: pushing flow along a backward step reduces the flow on that arc. Explain.
8. Explain why each augmentation increases the value of the flow by exactly the bottleneck.

## Self-check answers

1. Forward $=c-f$; backward $=f$. (2 marks)
2. Every step is either with an arc that is not saturated ($c-f>0$) or against an arc that carries flow ($f>0$). (2 marks)
3. Forward $=8-5=3$; backward $=5$. (2 marks)
4. Current value $=4+4=8$. $S\to A$ is not saturated (spare 2) and $A\to T$ is not saturated (spare 1); $S\to B$ is saturated (spare 0). Path $S\to A\to T$, bottleneck $\min(2,1)=1$. New value $=8+1=9$. (3 marks)
5. Take the vertices reachable from $S$ in the final residual network as $X$; the others form $Y$. Then $(X,Y)$ is a minimum cut and its capacity equals the flow value. (2 marks)
6. The cut capacity is $3+4=7$, so the maximum flow is 7. (1 mark)
7. True. A backward step moves against the arrow along an arc that carries flow, so its flow is reduced by the bottleneck amount. (2 marks)
8. The flow value equals the net flow leaving $S$. The path starts at $S$ along a forward spare arc and ends at $T$, so $\delta$ more leaves $S$, all internal vertices gain and lose the same $\delta$, and $\delta$ more arrives at $T$. (2 marks)
