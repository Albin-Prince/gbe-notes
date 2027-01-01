**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE3.

## What you need to know

Every activity has four times (DE2). Compare the two start times:

- If the earliest start equals the latest start, the activity has **no spare time**. Any delay to it delays the whole project. It is a **critical activity**.
- If the earliest start is smaller than the latest start, the activity has spare time. It is **non-critical**, and the spare time is its **float**.

A chain of critical activities from the start to the end of the network is a **critical path**. Its length is the minimum completion time of the project.

**Analogy:** Think of a relay race with a strict finish deadline. The runner who must hand over the baton without any waiting is on the critical path. A runner who can wait a little at the changeover without the team finishing late has float.

### 1. Float: the key formula

For every activity:

$$\text{Float}=\text{LFT}-\text{EST}-\text{duration}=\text{LST}-\text{EST}=\text{LFT}-\text{EFT}.$$

All three versions give the same number. The first is the one most used in exams: the time window from the earliest start to the latest finish, minus the work itself.

What float means in practice: the activity can start late, run over, or a mix of both, as long as the total delay is no more than its float. If it is delayed by more than its float, the project finishes late.

### 2. Critical activities and critical paths

1. Find all four times by the forward and backward passes.
2. Compute the float of each activity with the formula above.
3. An activity is **critical** if its float is 0. Otherwise it is **non-critical**.
4. Join the critical activities by the network arrows from a start activity to an end activity. That chain is a **critical path**.
5. Check: the sum of the durations along every critical path equals the minimum completion time.

There can be **more than one critical path**. Then every critical path has the same length, equal to the minimum completion time. Each critical activity lies on at least one critical path, and an activity on a critical path is critical.

### 3. Why the critical path is the longest path

Consider any path from a start activity to an end activity. The activities on a path must run one after another, with no overlap. So the project takes at least the sum of their durations. Therefore the project takes at least as long as the **longest** path. Conversely, the forward pass schedules every activity as early as its predecessors allow, and finishes in exactly the longest path length. So:

$$\text{minimum completion time}=\text{length of the longest path}.$$

The critical activities are exactly those that lie on at least one longest path.

### 4. Why float matters to a manager

- A critical activity cannot slip at all. If it overruns by $x$ units, the project finishes $x$ units late unless another change is made.
- A non-critical activity can slip by up to its float without affecting the project finish.
- Delays to several activities that share a path can add up. Float is shared: using float on one activity can reduce the float of activities after it on the same path.
- A non-critical activity that uses all its float becomes critical. The critical path can then change.

### 5. Independent float (extension)

Total float is the delay allowed when everything else is at its earliest. The brief also names **independent float**: the delay allowed if all predecessors finish as late as possible and all successors start as early as possible.

$$\text{Independent float}=\text{EST of the earliest successor}-\text{LFT of the latest predecessor}-\text{duration}.$$

If this is negative, take it as 0. Independent float is never bigger than total float. An activity with positive independent float can be delayed even when the rest of the project is already at its latest dates. For most AQA questions on DE3, total float is the value you must give.

### 6. Full example

Activities: $A$ (4, none), $B$ (3, none), $C$ (5, $A$), $D$ (2, $B$), $E$ (3, $C$), $F$ (4, $C$, $D$).

| Activity | Duration | EST | EFT | LFT | LST | Float |
|---|---|---|---|---|---|---|
| $A$ | 4 | 0 | 4 | 4 | 0 | 0 |
| $B$ | 3 | 0 | 3 | 9 | 6 | 6 |
| $C$ | 5 | 4 | 9 | 9 | 4 | 0 |
| $D$ | 2 | 3 | 5 | 9 | 7 | 4 |
| $E$ | 3 | 9 | 12 | 13 | 10 | 1 |
| $F$ | 4 | 9 | 13 | 13 | 9 | 0 |

- Minimum completion time: 13.
- Critical activities: $A$, $C$, $F$ (float 0).
- Critical path: $A \to C \to F$, length $4+5+4=13$.
- Non-critical activities: $B$ (float 6), $D$ (float 4), $E$ (float 1).
- Independent float: $E$: $13-9-3=1$; $D$: $9-9-2=-2$, so 0; $B$: $3-0-3=0$.

## Key terms

| Term | Meaning |
|---|---|
| Float (total float) | Spare time: $\text{LFT}-\text{EST}-\text{duration}$. |
| Critical activity | An activity with zero float; any delay to it delays the project. |
| Non-critical activity | An activity with positive float. |
| Critical path | A chain of critical activities from start to end. |
| Minimum completion time | The length of a critical path. |
| Longest path | The path (or paths) with the greatest total duration. |
| Zero float | Condition $\text{LST}=\text{EST}$, equivalently $\text{LFT}=\text{EFT}$. |
| Shared float | Float along one path that several activities draw from. |
| Independent float | Float available when predecessors run late and successors start early; never above total float. |
| Overrun | An activity taking longer than planned. |
| Delay | An activity starting later than planned. |
| Slack on the critical path | Never more than 0. |

## Worked examples

### Example 1: float of each activity (6 marks)

For the example network above, calculate the float of $B$, $D$ and $E$, and say which of them can start 3 days late without delaying the project.

Solution:

1. Float of $B$: $\text{LFT}-\text{EST}-\text{duration}=9-0-3=6$. (M1 A1)
2. Float of $D$: $9-3-2=4$. (M1 A1)
3. Float of $E$: $13-9-3=1$. (A1)
4. A 3-day delay is allowed only if the float is at least 3: $B$ (6) and $D$ (4) can start 3 days late; $E$ (1) cannot. (A1)

### Example 2: finding the critical path (4 marks)

Use the same network. State the critical activities and the critical path, and confirm the project length.

Solution:

1. Critical activities have float 0: $A$, $C$ and $F$. (M1 A1)
2. They form the chain $A \to C \to F$, which starts at a start activity and ends at an end activity. (A1)
3. Length $=4+5+4=13$, which equals the minimum completion time, so this is the critical path. (A1)

### Example 3: two critical paths (5 marks)

Activities: $A$ (2, none), $B$ (3, none), $C$ (4, $A$), $D$ (3, $B$), $E$ (2, $C$, $D$). Find all critical activities and critical paths.

Solution:

1. Forward: $A$ 0/2, $B$ 0/3, $C$ 2/6, $D$ 3/6, $E$ $\max(6,6)=6$ to 8. (M1 A1)
2. Completion time 8. Backward: $E$ LFT 8, LST 6; $C$ LFT 6, LST 2; $D$ LFT 6, LST 3; $A$ LFT 2, LST 0; $B$ LFT 3, LST 0. (M1)
3. Every activity has float 0, so all are critical. (A1)
4. Critical paths: $A \to C \to E$ ($2+4+2=8$) and $B \to D \to E$ ($3+3+2=8$). (A1)

### Example 4: effect of an overrun (5 marks)

In the example network, activity $C$ overruns by 2 days. Find the new minimum completion time and the new critical path, and state the new float of $E$.

Solution:

1. $C$ has duration 7 now. Forward: $C$ 4/11, $E$ EST 11, EFT 14; $F$ EST $\max(11,5)=11$, EFT 15. (M1 A1)
2. Completion time is 15, so the project is 2 days late: this was expected because $C$ is critical. (A1)
3. Backward: $F$ LFT 15, LST 11; $E$ LFT 15, LST 12; $C$ LFT $\min(12,11)=11$, LST 4; $D$ LFT 11, LST 9; $A$ LFT 4, LST 0; $B$ LFT 9, LST 6. (M1)
4. Critical path is $A \to C \to F$; new float of $E$: $15-11-3=1$. (A1)

## Exam technique and mark-scheme wording

- Write the float calculation in full, not just the number: "$9-0-3=6$". The substitution earns the method mark.
- "Identify the critical activities" means a list. "State the critical path" means the ordered chain with arrows, for example $A \to C \to F$.
- Show that the critical path length equals the completion time; examiners often give a mark for that check.
- If several activities have float 0, there may be more than one critical path. Look for all of them and say so.
- Use the word "critical", not "important" or "key".
- For a question that says "explain why the project cannot finish in fewer than 13 days", use AO2 reasoning: the activities on the critical path must run one after another, and their durations total 13.
- If an overrun or delay is given, recalculate the pass and the floats. Do not just add the delay to the old project length.

## Common examiner mistakes

1. **Calling every activity on the longest-path neighbourhood critical.** An activity is critical only if its own float is 0.
2. **Using LST $+$ EST or other wrong combinations.** Float is $\text{LFT}-\text{EST}-\text{duration}$ or $\text{LST}-\text{EST}$.
3. **Assuming there is only one critical path.** Several longest paths may exist, and then all their activities are critical.
4. **Adding a delay to the project time for a non-critical activity.** Only a delay bigger than the float delays the project, and only by the excess.
5. **Giving the critical path as an unordered list.** Show the arrows between the activities in order.
6. **Thinking resource levelling can shorten the project.** Levelling moves non-critical activities within their float; it does not change the critical path length (see DE5).
7. **Mixing up float and duration.** Duration is how long the work takes; float is how long it may be delayed.
8. **Quoting independent float as bigger than total float.** Independent float can never exceed total float.

## Self-check quiz

1. State the formula for the float of an activity in terms of LFT, EST and duration.
2. An activity has EST 6, LFT 15 and duration 4. Find its float.
3. An activity has float 0. What does that mean for the project if it overruns by 2 days?
4. State the link between the critical path length and the minimum completion time.
5. Can a network have more than one critical path? Explain briefly.
6. Activities: $A$ (3, none), $B$ (2, none), $C$ (4, $A$), $D$ (5, $B$), $E$ (1, $C$, $D$). Find the critical path and the completion time.
7. In question 6, find the float of the non-critical activity.
8. Activity $F$ has predecessors $A$ (LFT 4, EST 0, duration 4) and $B$ (LFT 6, EST 0, duration 6). It has successors with EST 12, and duration 2. Find its total float and independent float.

```youtube
id: vb75dlwdb6U
title: OCR MEI MwA G: Critical Path Analysis: 10 Critical Activities & Critical Paths
channel: TLMaths
```

```youtube
id: o213oCCzT5k
title: OCR MEI MwA G: Critical Path Analysis: 12 Total Float, Independent Float & Interfering Float
channel: TLMaths
```

## Self-check answers

1. $\text{Float}=\text{LFT}-\text{EST}-\text{duration}$. [B1]
2. $15-6-4=5$. [M1 A1]
3. The project finishes 2 days later. [B1]
4. They are equal: the critical path is the longest path, and the project cannot be shorter than the longest path. [B1]
5. Yes, if two or more paths from start to finish have the same greatest length; then all their activities have float 0. [B1]
6. Forward: $A$ 0/3, $B$ 0/2, $C$ 3/7, $D$ 2/7, $E$ $\max(7,7)=7$ to 8. Critical path $A \to C \to E$ and also $B \to D \to E$; completion time 8. [M1 A1 A1]
7. All five activities lie on a longest path, so every activity has float 0; there is no non-critical activity. [B1]
8. $F$: EST $=\max(4,6)=6$, EFT $=8$, LFT $=12$, float $=12-6-2=4$. Independent float $=12-6-2=4$ (successor EST 12, latest predecessor LFT 6). [M1 A1 A1]
