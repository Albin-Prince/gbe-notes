**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE2.

## What you need to know

Once the precedence network is drawn (DE1), we give each activity four times. They say when it can start and finish at the earliest and at the latest without making the project late.

| Time | Meaning |
|---|---|
| **EST** | Earliest start time: the soonest the activity can begin |
| **EFT** | Earliest finish time: $\text{EST}+\text{duration}$ |
| **LFT** | Latest finish time: the latest it can end without delaying the project |
| **LST** | Latest start time: $\text{LFT}-\text{duration}$ |

**Analogy:** Think of a train timetable with slack. The earliest time you can board is when the platform opens (EST). The latest you can finish the trip and still make the connection is the deadline (LFT). The gap between them, minus the ride, is your spare time.

### 1. Where the times go

On each node, a common layout is a box with the activity letter and duration inside. Write EST and EFT under the node (or at the left and right ends) and LFT and LST on top. For example, an activity $C$ of duration 4 with EST 3, EFT 7, LFT 9 and LST 5.

What matters is that a marker can see all four numbers for each activity. Label them or state the layout clearly.

### 2. Forward pass: earliest times

Work from the start of the network to the end, in order of precedence.

1. Every start activity (no predecessors) has $\text{EST}=0$.
2. For a start activity, $\text{EFT}=\text{duration}$.
3. Take the next activities in order. For activity $X$:
   $$\text{EST}(X)=\max\{\text{EFT of the immediate predecessors of }X\}.$$
   In words: $X$ can start only when **every** predecessor has finished, so take the **largest** predecessor EFT.
4. Then $\text{EFT}(X)=\text{EST}(X)+\text{duration}(X)$.
5. Repeat until every activity has an EST and an EFT.

The **minimum completion time** of the project is the largest EFT in the whole network. It lies on the end activities.

Why the maximum? Each predecessor finishes at its EFT at the earliest, so $X$ must wait for the last of them. Why EST 0 at the start? Time starts now, and no work can begin before the project begins.

### 3. Backward pass: latest times

Work from the end of the network back to the start.

1. Every end activity (no successors) has $\text{LFT}=$ minimum completion time.
2. For an end activity, $\text{LST}=\text{LFT}-\text{duration}$.
3. Take the activities in reverse order. For activity $X$:
   $$\text{LFT}(X)=\min\{\text{LST of the immediate successors of }X\}.$$
   In words: $X$ must finish before **every** successor can start at its latest, so take the **smallest** successor LST.
4. Then $\text{LST}(X)=\text{LFT}(X)-\text{duration}(X)$.
5. Repeat until every activity has an LFT and an LST.

Why the minimum? Each successor must still start by its own LST. The first of those deadlines is the one that limits $X$.

### 4. A full example: six activities

Activities: $A$ (3, none), $B$ (2, none), $C$ (4, $A$), $D$ (3, $A$), $E$ (5, $B$), $F$ (2, $C$, $D$), $G$ (4, $D$, $E$), $H$ (2, $F$, $G$).

Forward pass:

| Activity | Duration | Predecessors | EST | EFT |
|---|---|---|---|---|
| $A$ | 3 | none | 0 | 3 |
| $B$ | 2 | none | 0 | 2 |
| $C$ | 4 | $A$ | 3 | 7 |
| $D$ | 3 | $A$ | 3 | 6 |
| $E$ | 5 | $B$ | 2 | 7 |
| $F$ | 2 | $C$, $D$ | $\max(7,6)=7$ | 9 |
| $G$ | 4 | $D$, $E$ | $\max(6,7)=7$ | 11 |
| $H$ | 2 | $F$, $G$ | $\max(9,11)=11$ | 13 |

Largest EFT is 13, at the only end activity $H$. So the minimum completion time is 13.

Backward pass: set $\text{LFT}(H)=13$, so $\text{LST}(H)=11$.

| Activity | Successors | LFT | LST |
|---|---|---|---|
| $H$ | none | 13 | 11 |
| $G$ | $H$ | 11 | 7 |
| $F$ | $H$ | 11 | 9 |
| $E$ | $G$ | 7 | 2 |
| $D$ | $F$, $G$ | $\min(9,7)=7$ | 4 |
| $C$ | $F$ | 9 | 5 |
| $B$ | $E$ | 2 | 0 |
| $A$ | $C$, $D$ | $\min(5,4)=4$ | 1 |

Checks: no EST is bigger than its LST, and every EFT is at most its LFT. If either check fails, you have an arithmetic or diagram error.

### 5. Reading the four numbers

- If $\text{EST}=\text{LST}$, the activity has no spare time; it is **critical** (DE3).
- The **total float** of an activity is $\text{LFT}-\text{EST}-\text{duration}=\text{LST}-\text{EST}$. It is the delay the activity can take without making the project late.
- The value $\text{LFT}-\text{EFT}$ gives the same float. Both routes must agree.

In the example, $C$ has float $9-3-4=2$ and $A$ has float $4-0-3=1$ (also $\text{LST}-\text{EST}=1-0=1$).

## Key terms

| Term | Meaning |
|---|---|
| Earliest start time (EST) | The soonest an activity can start given its predecessors. |
| Earliest finish time (EFT) | EST plus duration. |
| Latest finish time (LFT) | The latest an activity can finish without delaying the project. |
| Latest start time (LST) | LFT minus duration. |
| Forward pass | Working from start to finish to find EST and EFT. |
| Backward pass | Working from finish to start to find LFT and LST. |
| Minimum completion time | The largest EFT in the network. |
| Start activity | An activity with no predecessors; its EST is 0. |
| End activity | An activity with no successors; its LFT is the completion time. |
| Critical activity | An activity with $\text{EST}=\text{LST}$, so zero float. |
| Float | Spare time: $\text{LFT}-\text{EST}-\text{duration}$. |
| Node box | The diagram entry that holds an activity and its four times. |

## Worked examples

### Example 1: forward pass (7 marks)

Activities: $A$ (4, none), $B$ (2, none), $C$ (3, $A$), $D$ (5, $A$, $B$), $E$ (2, $C$, $D$). Find the EST and EFT of every activity and the minimum completion time.

Solution:

1. Start activities: $A$ EST 0, EFT 4; $B$ EST 0, EFT 2. (M1 A1)
2. $C$: $\text{EST}=4$, $\text{EFT}=4+3=7$. (A1)
3. $D$: $\text{EST}=\max(4,2)=4$, $\text{EFT}=4+5=9$. (M1 A1)
4. $E$: $\text{EST}=\max(7,9)=9$, $\text{EFT}=9+2=11$. (A1)
5. Largest EFT is 11, so the minimum completion time is 11 time units. (A1)

### Example 2: backward pass (7 marks)

For the network in Example 1, find the LFT and LST of every activity.

Solution:

1. End activity $E$: $\text{LFT}=11$, $\text{LST}=11-2=9$. (A1)
2. $D$: $\text{LFT}=\text{LST}(E)=9$, $\text{LST}=9-5=4$. (M1 A1)
3. $C$: $\text{LFT}=9$, $\text{LST}=9-3=6$. (A1)
4. $A$: successors $C$ and $D$, so $\text{LFT}=\min(6,4)=4$, $\text{LST}=4-4=0$. (M1 A1)
5. $B$: successor $D$, so $\text{LFT}=4$, $\text{LST}=4-2=2$. (A1)

### Example 3: identifying critical activities from the times (5 marks)

Use the times from Examples 1 and 2. Which activities are critical, and what is the float of $C$?

Solution:

1. Compare EST and LST: $A$: $0=0$; $B$: $0\ne2$; $C$: $4\ne6$; $D$: $4=4$; $E$: $9=9$. (M1)
2. Critical activities are $A$, $D$ and $E$. (A1)
3. Float of $C$: $\text{LFT}-\text{EST}-\text{duration}=9-4-3=2$. (M1 A1)
4. Check with LST $-$ EST: $6-4=2$. The critical path is $A \to D \to E$, length $4+5+2=11$. (A1)

### Example 4: finding the minimum completion time with two paths (7 marks)

Activities: $P$ (2, none), $Q$ (6, none), $R$ (3, $P$), $S$ (1, $R$), $T$ (4, $Q$, $S$). Compute all four times and state the minimum completion time.

Solution:

1. Forward: $P$ 0/2; $Q$ 0/6; $R$ $2/5$; $S$ $5/6$; $T$: $\text{EST}=\max(6,6)=6$, EFT $10$. (M1 A1 A1)
2. Minimum completion time is 10. (A1)
3. Backward: $T$: LFT 10, LST 6; $Q$: LFT 6, LST 0; $S$: LFT 6, LST 5; $R$: LFT 5, LST 2; $P$: LFT 2, LST 0. (M1 A1)
4. Both paths $P \to R \to S \to T$ and $Q \to T$ take 10, so the project cannot finish earlier than 10. (A1)

## Exam technique and mark-scheme wording

- Show the pass as a table or on the diagram, but always label which number is which: EST, EFT, LFT, LST. Unlabelled numbers can lose marks even when the values are right.
- On the forward pass, the mark is for using the **maximum** of the predecessors' EFTs. Write the max, for example $\max(7,6)=7$, so the method is visible.
- On the backward pass, the mark is for using the **minimum** of the successors' LSTs.
- State "minimum completion time = 13" as a sentence with the unit, not just a number.
- For an end activity, check that its LFT equals the completion time. For a start activity, check that its EST is 0.
- "Find the earliest and latest start and finish times" means all four times for every activity, usually in a table.
- A quick sanity check earns no mark but catches errors: EST $\le$ LST and EFT $\le$ LFT for every activity, and EST $\ge$ EFT of each predecessor.
- Method marks (M1) are for the max/min rules; accuracy marks (A1) are for the values.

## Common examiner mistakes

1. **Using the minimum on the forward pass.** EST comes from the **largest** predecessor EFT, because the activity waits for all predecessors.
2. **Using the maximum on the backward pass.** LFT comes from the **smallest** successor LST, because every successor must still meet its own latest start.
3. **Setting the LFT of every end activity to its own EFT.** All end activities take the LFT equal to the minimum completion time.
4. **Giving the project time as the sum of all durations.** It is the largest EFT, the longest path.
5. **Forgetting an activity in the passes.** Count the activities in the table and the rows in your answer.
6. **Treating EST as a clock time.** EST 0 is the start of the project, not midnight.
7. **Rounding or changing units.** If durations are in days, all four times are in days.
8. **Mixing up LST and LFT.** $\text{LST}=\text{LFT}-\text{duration}$; never add the duration.

## Self-check quiz

1. State the formula linking EFT, EST and duration.
2. An activity has immediate predecessors with EFTs 6, 9 and 4. What is its EST?
3. An activity has immediate successors with LSTs 12 and 15. What is its LFT?
4. In a network the largest EFT is 21. What is the LFT of each end activity?
5. An activity has duration 5, EST 3 and LST 7. What is its float?
6. Activities: $A$ (3, none), $B$ (5, none), $C$ (2, $A$), $D$ (4, $A$, $B$). Find all four times and the minimum completion time.
7. In question 6, which activities are critical?
8. A student gets EST 8 and LFT 6 for an activity. Explain why this cannot be right.

```youtube
id: mgN4AMB0LjM
title: OCR MEI MwA G: Critical Path Analysis: 08 Forward and Backward Pass Example 1
channel: TLMaths
```

```youtube
id: 7f-6ZPIQTZQ
title: OCR MEI MwA G: Critical Path Analysis: 09 Forward and Backward Pass Example 2
channel: TLMaths
```

## Self-check answers

1. $\text{EFT}=\text{EST}+\text{duration}$. [B1]
2. 9, the largest of the predecessor EFTs. [B1]
3. 12, the smallest of the successor LSTs. [B1]
4. 21 for every end activity. [B1]
5. $\text{LST}-\text{EST}=7-3=4$; check $\text{LFT}=7+5=12$, $12-3-5=4$. [M1 A1]
6. Forward: $A$ 0/3; $B$ 0/5; $C$ 3/5; $D$ $\max(3,5)=5$ to 9. Backward: $D$ LFT 9, LST 5; $C$ LFT 9, LST 7; $B$ LFT $\text{LST}(D)=5$, LST 0; $A$ LFT $\min(7,5)=5$, LST 2. Minimum completion time 9. [M1 A1 A1 A1]
7. $B$ and $D$, because EST = LST for both. [B1]
8. LFT is the latest allowed finish and EST is the earliest allowed start. Since an activity must be able to run for its duration inside the window, EST must be at most LST and LFT must be at least EFT; LFT 6 below EST 8 would leave a negative window. [B1]
