**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DC1.

## What you need to know

A **flow network** (also called a **directed network** or **digraph**) models liquid in pipes, cars on roads, parcels in a delivery system or data on cables. The network has:

- a **source** $S$, where the flow starts (for example a reservoir or a factory);
- a **sink** $T$, where the flow ends (for example a town or a warehouse);
- **arcs** (directed edges) with arrows showing which way the flow can go;
- a **capacity** $c(i,j)$ on each arc, the maximum amount that can pass along that arc per unit time.

A **flow** $f(i,j)$ is a number on each arc telling how much is actually passing along it per unit time. It can be written on a diagram as "flow / capacity", for example $4/6$.

**Analogy:** Think of water pipes. Each pipe can carry at most a certain number of litres per second — that is its capacity. The water actually moving through the pipe is the flow. At every junction, the water coming in must equal the water going out: nothing is stored and no water is created at a junction.

### 1. The two rules for a feasible flow

A flow is **feasible** (valid) if both rules hold.

1. **Capacity constraint:** on every arc,

$$0 \le f(i,j) \le c(i,j).$$

Flow cannot be negative (it cannot go against the arrow) and cannot exceed the capacity.

2. **Flow conservation:** at every vertex other than $S$ and $T$,

$$\text{total flow into the vertex} = \text{total flow out of the vertex}.$$

In symbols, at an intermediate vertex $v$:

$$\sum_{\text{arcs into } v} f(\cdot, v) = \sum_{\text{arcs out of } v} f(v, \cdot).$$

### 2. The value of a flow

The **value** $F$ of a flow is the total flow leaving the source:

$$F = \sum_{\text{arcs out of } S} f(S,\cdot) - \sum_{\text{arcs into } S} f(\cdot, S).$$

Because of conservation at every other vertex, this is also the total flow arriving at the sink minus any flow leaving the sink. In simple networks no arc enters $S$ and no arc leaves $T$, so $F$ is simply the sum of flows on the arcs leaving $S$, which equals the sum of flows on the arcs entering $T$.

An arc is **saturated** if its flow equals its capacity. Flow **can be augmented** along an arc if it is not saturated.

### 3. How to solve flow questions

1. Read the diagram. Write each arc as a pair: flow and capacity.
2. Check the capacity constraint on every arc.
3. Use conservation at each intermediate vertex to find missing flows: "flow in equals flow out".
4. Find the value $F$ from the arcs leaving $S$ (or the arcs entering $T$). Check both give the same number.
5. Interpret $F$ in context: for example "70 vehicles per hour can travel from $S$ to $T$".

### 4. Interpreting in context

- The units of a capacity are units of **quantity per unit time**: litres per second, vehicles per hour, parcels per minute, megabits per second.
- A flow describes a **steady state**: the same amount passes every second (or hour), so nothing builds up at any junction.
- If the source sends more than the sink receives, or a junction has a mismatch, the flow is not feasible.
- A flow problem asks either for a feasible flow, for the value of a given flow, or for the **maximum** flow. The maximum flow is the largest value of any feasible flow (see DC2 and DC3).

## Key terms

| Term | Meaning |
| --- | --- |
| Directed network | A graph whose edges have directions, called arcs |
| Arc | A directed edge, written $A\to B$, allowing flow from $A$ to $B$ only |
| Source $S$ | The vertex where the flow starts |
| Sink $T$ | The vertex where the flow ends |
| Capacity $c(i,j)$ | Maximum flow allowed along arc $i\to j$ per unit time |
| Flow $f(i,j)$ | Amount actually passing along arc $i\to j$ per unit time |
| Feasible flow | A flow that obeys the capacity constraint and conservation |
| Capacity constraint | $0 \le f(i,j) \le c(i,j)$ for every arc |
| Conservation | At each intermediate vertex, flow in equals flow out |
| Value of a flow | Total flow leaving the source per unit time |
| Saturated arc | An arc whose flow equals its capacity |
| Residual capacity | Capacity left on an arc: $c(i,j) - f(i,j)$ |
| Steady state | Flow that does not change with time |

## Worked examples

### Example 1: finding missing flows (4 marks)

A flow network has arcs $S\to A$ (flow 6, capacity 8), $S\to B$ (flow 5, capacity 7), $A\to B$ (flow 2, capacity 3), $A\to T$ (flow $x$, capacity 5) and $B\to T$ (flow $y$, capacity 8). Find $x$, $y$ and the value of the flow.

1. Conservation at $A$: flow in $= 6$, flow out $= 2+x$, so $2+x = 6$ and $x = 4$. This is within the capacity 5. (M1)(A1)
2. Conservation at $B$: flow in $= 5+2 = 7$, flow out $= y$, so $y = 7$. This is within the capacity 8. (M1)(A1)
3. Value $= 6+5 = 11$ from the source, and $4+7 = 11$ into the sink. The value is 11.

### Example 2: completing a flow to make it feasible (4 marks)

In the same network, the flows are $S\to A$: $4$ (capacity 4), $S\to B$: $3$ (capacity 3), $A\to B$: $1$ (capacity 2), $A\to T$: $3$ (capacity 5), and $B\to T$: $z$ (capacity 4). Find $z$ and the value, and check the capacity constraint.

1. Conservation at $A$: in $= 4$, out $= 1+3 = 4$. It holds. (B1)
2. Conservation at $B$: in $= 3+1 = 4$, out $= z$, so $z = 4$. (M1)(A1)
3. $z = 4 \le 4$, so the arc $B\to T$ is saturated. Every other flow is within its capacity.
4. Value $= 4+3 = 7$ leaving $S$, and $3+4 = 7$ entering $T$. The value is 7. (A1)

### Example 3: finding the value and interpreting it (3 marks)

A road network has source $S$ and sink $T$. The flows are $S\to A$: 40 vehicles per hour (capacity 50), $S\to B$: 30 (capacity 40), $A\to T$: 40 (capacity 60), $B\to T$: 30 (capacity 35). State the value of the flow and interpret it in context.

1. Conservation holds at $A$ (40 in, 40 out) and at $B$ (30 in, 30 out). (B1)
2. Value $= 40+30 = 70$ vehicles per hour. (M1)
3. In the steady state, 70 vehicles per hour leave $S$ and 70 vehicles per hour arrive at $T$. (A1)

The arc $A\to T$ has spare capacity of 20, but no single arc change raises the value: each other arc has less than 10 units of spare capacity, so raising the flow needs a change to more than one arc on a path (for example $S\to A$ and $A\to T$).

### Example 4: why the value is the same at source and sink (2 marks)

Explain why, in a feasible flow, the total flow leaving the source equals the total flow entering the sink.

Sum the net flow (out minus in) over all vertices. (B1) Each arc contributes its flow once at its tail and minus its flow once at its head, so the total is 0. Every intermediate vertex contributes 0 by conservation, leaving (net out of $S$) $=$ (net into $T$). (B1)

## Exam technique and mark-scheme wording

- Write the flow on each arc clearly, for example "$S\to A: 6/8$". If the diagram is printed, label the flows on the diagram.
- Method marks for missing flows come from stating the conservation equation: "At $A$: $2+x=6$, so $x=4$." A bare answer with no equation may lose the method mark.
- Check the capacity constraint after finding a missing flow. A question often asks "show that this flow is feasible", so say "$x = 4 \le 5$, and all other flows satisfy $0 \le f \le c$."
- Give the value as a single number with the context units: "the value is 70 vehicles per hour."
- For an interpretation mark, say what the number means physically: "70 vehicles per hour can travel from $S$ to $T$ in the steady state."
- If a flow breaks conservation at a vertex, say where and by how much: "At $B$, flow in is 7 but flow out is 5, so the flow is not feasible."
- Common command words: "state", "find", "show that", "explain why". "Show that" needs the working, not just the answer.

## Common examiner mistakes

1. Allowing flow to go against the arrow. On a directed network, flow on arc $A\to B$ is never negative.
2. Giving an arc a flow larger than its capacity.
3. Forgetting conservation at an intermediate vertex, or checking only the source and sink.
4. Adding arcs into the sink and out of the sink incorrectly: the value is net flow out of the source, not the sum of all arcs touching $S$.
5. Mixing capacity and flow: a flow of 4 on an arc of capacity 8 is more than is needed to compute the value but not more than the capacity.
6. Forgetting the units of the value; capacities are measured per unit time, so the value is too.
7. Treating the value at the source and the value at the sink as different checks when they must agree for a feasible flow.
8. Writing a flow as a number only, without saying which arc it is on.

## Self-check quiz

1. Define the capacity of an arc and the flow on an arc.
2. State the two conditions a feasible flow must satisfy.
3. Explain in words what conservation means at an intermediate vertex.
4. At an intermediate vertex $A$, the flows into $A$ are 6 and 2, and one arc leaves $A$ towards $T$. State the flow on that arc if the flow is feasible.
5. A feasible flow has value 9. What does the number 9 tell you about the arcs leaving $S$ and the arcs entering $T$?
6. In a feasible flow, $S\to A$ has flow 5 (capacity 5) and $S\to B$ has flow 4 (capacity 6). State the value of the flow and say whether $S\to A$ can carry more.
7. True or false: in a directed network, flow on an arc can be negative if it is going the wrong way. Explain.
8. A pipe has capacity 12 litres per second and a flow of 7. State the units of each number and the spare capacity.

```youtube
id: zFQMjjupOGw
title: OCR MEI MwA H: Network Flows: 01 Introduction
channel: TLMaths
```

```youtube
id: Pvj6eljt5io
title: OCR MEI MwA H: Network Flows: 02 Feasible Flows
channel: TLMaths
```

## Self-check answers

1. The capacity is the maximum flow allowed along the arc per unit time; the flow is the amount actually passing along it per unit time. Both satisfy $0 \le f \le c$. (2 marks)
2. The capacity constraint $0 \le f(i,j) \le c(i,j)$ on every arc, and conservation (flow in equals flow out) at every intermediate vertex. (2 marks)
3. The total flow entering the vertex equals the total flow leaving it; nothing is stored at or created at the vertex. (1 mark)
4. $6+2 = 8$, so the arc leaving $A$ carries 8. (1 mark)
5. The total flow leaving $S$ per unit time is 9, and the total flow entering $T$ per unit time is also 9. (1 mark)
6. Value $= 5+4 = 9$. $S\to A$ is saturated (flow equals capacity), so it cannot carry more. (2 marks)
7. False. Flow must go along the arrow, so $0 \le f(i,j) \le c(i,j)$; negative flow is not allowed. (1 mark)
8. Capacity is 12 litres per second and flow is 7 litres per second; spare (residual) capacity is $12-7 = 5$ litres per second. (2 marks)
