**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC4.

## What you need to know

A standard flow network has one source $S$ and one sink $T$. Many real problems have several starting points (factories, reservoirs, depots) and several finishing points (warehouses, towns, customers). Each starting point can supply only a limited amount per unit time. Each finishing point needs or can accept only a limited amount per unit time.

**Analogy:** Several factories send goods to several warehouses. You invent one imaginary "head office" that sends goods to every factory, and one imaginary "mail-order centre" that receives goods from every warehouse. The most goods the whole system can move is now an ordinary single-source, single-sink flow problem from head office to mail-order centre.

### 1. What a supersource and supersink are

A **supersource** (write it $SS$, or $S^*$) is a new vertex joined to every source vertex by an arc. A **supersink** ($TT$, or $T^*$) is a new vertex joined from every sink vertex by an arc.

The **augmented network** is the original network plus these two vertices and their arcs. In the augmented network $SS$ is the only source and $TT$ is the only sink, so all the earlier flow tools (augmenting paths, cuts, max-flow min-cut) apply.

### 2. Capacities of the new arcs

1. Put an arc $SS \to$ each source with capacity equal to that source's **supply**, the most it can send per unit time.
2. Put an arc from each sink $\to TT$ with capacity equal to that sink's **demand** (or capacity to accept), the most it can receive per unit time.
3. Leave every original arc and its capacity unchanged.
4. All capacities must be in the same units, for example tonnes per day or litres per second.

The **maximum flow in the augmented network**, from $SS$ to $TT$, equals the **maximum total flow** from all the sources to all the sinks. Every unit leaving $SS$ enters the real network, and every unit reaching $TT$ has arrived at a real sink.

### 3. Reading the answer in context

- **Total supply** $= \sum$ capacities of arcs leaving $SS$. **Total demand** $= \sum$ capacities of arcs entering $TT$.
- If the maximum flow equals the total demand, every sink gets its full demand: every arc into $TT$ is saturated.
- If the maximum flow is less than the total demand, some demand cannot be met. The **shortage** is total demand $-$ maximum flow. To see which sinks are short, compare the flow on each sink $\to TT$ arc with its capacity.
- If the maximum flow equals the total supply, all supply is used and the shortage is caused by supply being less than demand, or by bottlenecks inside the network.
- A **cut** in the augmented network may contain arcs out of $SS$ (supply is the bottleneck), arcs into $TT$ (demand is the bottleneck), or original arcs (the network itself is the bottleneck). Its capacity still proves the maximum flow is no larger.

### 4. Method

1. Draw the network. Add $SS$ and $TT$.
2. Add $SS\to$ each source with capacity equal to its supply, and each sink $\to TT$ with capacity equal to its demand.
3. Find the maximum flow from $SS$ to $TT$ by augmenting paths, writing each arc as flow/capacity.
4. State the maximum total flow with units.
5. Answer the question asked: is all demand met, which sink is short and by how much, or which supply is unused.
6. Prove optimality by giving a cut in the augmented network whose capacity equals the flow value.

## Key terms

| Term | Meaning |
|---|---|
| Supersource ($SS$) | New source joined to every real source; the only source in the augmented network. |
| Supersink ($TT$) | New sink reached from every real sink; the only sink in the augmented network. |
| Augmented network | The original network plus $SS$, $TT$ and the new arcs. |
| Supply | Most a source can send per unit time; capacity of the arc $SS\to$ source. |
| Demand | Most a sink needs or can accept per unit time; capacity of the arc sink $\to TT$. |
| Total supply | Sum of the capacities of the arcs leaving $SS$. |
| Total demand | Sum of the capacities of the arcs entering $TT$. |
| Saturated sink arc | Flow equals capacity on sink $\to TT$: that sink receives its full demand. |
| Shortage | Total demand minus maximum flow when the maximum flow is less than total demand. |
| Unused supply | Supply at a source minus the flow on its arc from $SS$. |
| Bottleneck | A minimum cut: it may be supply arcs, demand arcs or arcs inside the network. |
| Flow value | Total flow leaving $SS$, equal to the total flow entering $TT$. |

## Worked examples

### Example 1: two sources and two sinks, all demand met (4 marks)

Sources $A$ (supply 8) and $B$ (supply 6) send flow to sinks $C$ (demand 5) and $D$ (demand 7). The arcs are $A\to C$ (5), $A\to D$ (3), $B\to C$ (2), $B\to D$ (6). Find the maximum total flow and state whether all demand is met.

Solution: Add $SS\to A$ (8), $SS\to B$ (6), $C\to TT$ (5), $D\to TT$ (7) (M1). Augment: $SS\to A\to C\to TT$ sends 5; $SS\to A\to D\to TT$ sends 3 (this uses all of $SS\to A$); $SS\to B\to D\to TT$ sends 4 (M1). Flow: $SS\to A=8$, $SS\to B=4$, $A\to C=5$, $A\to D=3$, $B\to C=0$, $B\to D=4$, $C\to TT=5$, $D\to TT=7$ (A1).

The maximum flow is 12 tonnes per day (say), equal to the total demand $5+7=12$. Both $C\to TT$ and $D\to TT$ are saturated, so all demand is met. Proof: the cut with $X=\{SS,A,B,C,D\}$ and $Y=\{TT\}$ has capacity $5+7=12$ (A1).

### Example 2: a bottleneck that includes the supersource arc (5 marks)

Sources $P$ (supply 6) and $Q$ (supply 7) send flow to sinks $R$ (demand 5) and $S$ (demand 6). The arcs are $P\to R$ (4), $P\to S$ (5), $Q\to R$ (3), $Q\to S$ (2). Find the maximum total flow and a minimum cut.

Solution: Add $SS\to P$ (6), $SS\to Q$ (7), $R\to TT$ (5), $S\to TT$ (6). A feasible flow is:

- $SS\to P=6$, with $P\to R=2$, $P\to S=4$;
- $SS\to Q=5$, with $Q\to R=3$, $Q\to S=2$;
- $R\to TT=5$, $S\to TT=6$.

Total flow $=2+4+3+2=11$ (M1, A1). Check conservation: at $P$, out $2+4=6$; at $Q$, out $3+2=5$; at $R$, in $2+3=5$, out 5; at $S$, in $4+2=6$, out 6 (M1).

Take $X=\{SS,Q\}$ and $Y=\{P,R,S,TT\}$. The arcs from $X$ to $Y$ are $SS\to P$ (6), $Q\to R$ (3) and $Q\to S$ (2), so the capacity is $6+3+2=11$ (A1). The flow value equals this cut capacity, so the flow is maximum. Total demand is 11, so all demand is met, and $Q$ has $7-5=2$ units of supply unused (A1).

### Example 3: supply limits the total flow (4 marks)

Sources $X$ (supply 4) and $Y$ (supply 3) send flow to sinks $M$ (demand 5) and $N$ (demand 4). The arcs are $X\to M$ (3), $X\to N$ (2), $Y\to M$ (2), $Y\to N$ (2). Find the maximum total flow and the shortage.

Solution: Add $SS\to X$ (4), $SS\to Y$ (3), $M\to TT$ (5), $N\to TT$ (4). Flow: $SS\to X=4$ with $X\to M=3$, $X\to N=1$; $SS\to Y=3$ with $Y\to M=2$, $Y\to N=1$; $M\to TT=5$, $N\to TT=2$ (M1, A1).

Total flow $=7$ (A1). The cut $X=\{SS\}$ has capacity $4+3=7$, the total supply, so 7 is maximum. Total demand is 9, so the shortage is $9-7=2$: $M$ receives its full 5 and $N$ receives only 2 of its 4 (A1).

## Exam technique and mark-scheme wording

- Always draw and label $SS$ and $TT$, and write the capacity of each new arc next to it. Marks are given for the correct capacities (supply and demand).
- Write each original arc as flow/capacity, and do the same on the new arcs, so the marker can read off the flows.
- "Find the maximum flow" — give the number and its units, for example "maximum total flow $=11$ tonnes per day".
- "State whether all demand is met" — say yes or no, then check each sink $\to TT$ arc. "All demand is met because the arcs into $TT$ are saturated" earns the explanation mark.
- "Find the shortage" or "which sink is short" — give the size of the shortfall and name the sink: "sink $N$ is short by 2 units".
- To prove the answer is maximum, give a cut in the augmented network, for example "$X=\{SS,Q\}$, capacity $6+3+2=11$". A cut through $SS$ shows supply is the limit; a cut through $TT$ shows demand is the limit.
- Do not write "flow $=11$ so all supply is used": compare 11 with the total supply and with the total demand separately.

## Common examiner mistakes

1. **Giving the arc $SS\to$ source an infinite or wrong capacity.** Its capacity must equal that source's supply.
2. **Leaving out the arcs into $TT$ for some sinks.** Every sink needs its own arc to $TT$ with capacity equal to its demand.
3. **Reading the flow value from the original source only.** Read it from the arcs leaving $SS$ or entering $TT$.
4. **Saying "all demand is met" when the maximum flow is less than the total demand.** Check each sink $\to TT$ arc is saturated.
5. **Saying "all supply is used" when it is not.** Compare the flow on each $SS\to$ source arc with its supply.
6. **Forgetting that $SS$ and $TT$ arcs count in a cut.** A cut capacity includes arcs from $X$ to $Y$ among all arcs, including the new ones.
7. **Using demand as the capacity of $SS\to$ source.** Supply goes with $SS$, demand goes with $TT$.
8. **Mixing units.** Keep one unit throughout, such as litres per second.

## Self-check quiz

1. Why is a supersource added to a network with several sources?
2. What capacity should the arc from $SS$ to a source have?
3. Sources $A$ (supply 6) and $B$ (supply 5) supply sinks $C$ (demand 4) and $D$ (demand 3), with arcs $A\to C$ (3), $A\to D$ (2), $B\to C$ (2), $B\to D$ (2). Find the maximum total flow and state whether all demand is met.
4. True or false: the maximum flow from $SS$ to $TT$ always equals the total supply. Explain.
5. Total supply is 20, total demand is 18, and the maximum flow is 16. What is the shortage, and can all demand be met?
6. Which arcs do you inspect to decide whether all demand is met?
7. A minimum cut in the augmented network contains the arc $SS\to A$. What does that tell you about the bottleneck?
8. Describe how to find the maximum total flow once $SS$ and $TT$ have been added.

```youtube
id: -wGObov7w6I
title: OCR MEI MwA H: Network Flows: 06 Supersinks & Supersources
channel: TLMaths
```

## Self-check answers

1. To turn a network with several sources into a standard network with exactly one source, so that ordinary max-flow methods apply. (1 mark)
2. The capacity equals that source's supply, the most it can send per unit time. (1 mark)
3. Add $SS\to A$ (6), $SS\to B$ (5), $C\to TT$ (4), $D\to TT$ (3). Flow: $SS\to A=5$ with $A\to C=3$, $A\to D=2$; $SS\to B=2$ with $B\to C=1$, $B\to D=1$; $C\to TT=4$, $D\to TT=3$. Total flow $=7$, equal to the total demand $4+3=7$. Both sink arcs are saturated, so all demand is met. The cut $X=\{SS,A,B,C,D\}$ has capacity $4+3=7$, proving maximum. (4 marks)
4. False. The maximum flow can be limited by the total demand, by bottlenecks inside the network, or by supply; it is at most the total supply, but not always equal to it. (2 marks)
5. Shortage $=18-16=2$. Demand cannot all be met, because the maximum flow is less than the total demand. (2 marks)
6. The arcs from each sink to $TT$: all demand is met exactly when every one of them is saturated. (1 mark)
7. The supply at $A$ (the capacity of that arc) is part of the bottleneck: the cut capacity includes $SS\to A$, so the limit on the total flow involves the supply at $A$. (2 marks)
8. Add $SS$ and $TT$ with arcs of capacity equal to each supply and each demand. Then find the maximum flow from $SS$ to $TT$ by augmenting paths, exactly as for a single-source network. (2 marks)
