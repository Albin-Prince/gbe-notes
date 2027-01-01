**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE4.

## What you need to know

A precedence network is a **model**: a simplified picture of a real project. Real projects change. A job takes longer than planned, a new job is added, two jobs are found to need the same machine, or a deadline is moved.

DE4 is about **refining the model**: changing a duration, adding or removing an activity or a precedence rule, and working out what happens to the earliest times, the latest times, the float and the critical path.

**Analogy:** The network is a road map with one fastest route. If a road on the fastest route gets roadworks, the map changes: the fastest route becomes longer, or a different route becomes equally fast. If a side road gets roadworks, nothing changes until the jam reaches the main route.

### 1. The five changes you must handle

1. **A duration changes.** An activity overruns, or is sped up. Change its duration and redo the forward and backward passes.
2. **An activity is added.** Add a node with its predecessors and duration, then redo both passes.
3. **An activity or precedence rule is removed.** Delete the node or arrow, then redo both passes.
4. **An activity is delayed by more than its float.** The project is delayed by the excess.
5. **The deadline changes.** Compare the required completion time with the current critical path length. If the deadline is shorter, the critical path must be shortened.

### 2. Method for any change

1. Write down the **original** network, times, floats and critical path.
2. Apply the change to the network or the table.
3. Redo the forward pass to find the new EST, EFT and minimum completion time.
4. Redo the backward pass from the new completion time.
5. Recalculate the floats and list the new critical activities and critical paths.
6. Compare with the original. State:
   - the change in project length,
   - which activities became critical or lost critical status,
   - the new float of any activity the question names.

Never just add the change to the old numbers. A change can move the critical path to a different chain.

### 3. What each change usually does

- **Changing a non-critical activity:** the project length stays the same as long as its float does not go below 0. Its float changes by the opposite amount to the change in duration.
- **Shortening a critical activity:** the project may get shorter. But another path can become critical at the same length, so the saving may be less than the shortening. Check every path.
- **Lengthening a critical activity:** the project gets longer by the full amount, and the critical path stays critical.
- **Slack on a parallel path:** if two critical paths exist, you must shorten an activity on **both** to shorten the project.

### 4. Base example used below

Activities: $A$ (3, none), $B$ (4, none), $C$ (5, $A$), $D$ (2, $A$, $B$), $E$ (4, $C$, $D$).

| Activity | Duration | EST | EFT | LFT | LST | Float |
|---|---|---|---|---|---|---|
| $A$ | 3 | 0 | 3 | 3 | 0 | 0 |
| $B$ | 4 | 0 | 4 | 6 | 2 | 2 |
| $C$ | 5 | 3 | 8 | 8 | 3 | 0 |
| $D$ | 2 | 4 | 6 | 8 | 6 | 2 |
| $E$ | 4 | 8 | 12 | 12 | 8 | 0 |

Original project: 12 units, critical path $A \to C \to E$, non-critical $B$ and $D$ with float 2 each.

### 5. Change 1: $B$ is shortened from 4 to 2

Forward: $B$ 0/2; $D$ EST $\max(3,2)=3$, EFT 5; $E$ still starts at 8, ends at 12. Completion time is still 12.

Backward: $E$ 12/8; $D$ LFT 8, LST 6; $B$ LFT 6, LST 4; $C$ 8/3; $A$ 3/0.

Float of $B$: $6-0-2=4$. Shortening a non-critical activity does not shorten the project; it only gives that activity more float (2 became 4).

### 6. Change 2: $C$ is shortened from 5 to 3

Forward: $C$ 3/6; $D$ 4/6; $E$ starts at $\max(6,6)=6$, ends at 10. New completion time 10.

Backward: $E$ LFT 10, LST 6; $C$ LFT 6, LST 3; $D$ LFT 6, LST 4; $A$ LFT $\min(3,4)=3$, LST 0; $B$ LFT 4, LST 0.

Floats: $A=0$, $B=4-0-4=0$, $C=0$, $D=6-4-2=0$, $E=0$. Now $B$ and $D$ are critical too. There are two critical paths: $A \to C \to E$ ($3+3+4=10$) and $B \to D \to E$ ($4+2+4=10$). The project fell by 2, and the critical path changed.

### 7. Change 3: $A$ overruns from 3 to 5

Forward: $A$ 0/5; $C$ 5/10; $D$ starts at $\max(5,4)=5$, ends at 7; $E$ starts at $\max(10,7)=10$, ends at 14. Completion time 14.

Backward: $E$ LFT 14, LST 10; $C$ LFT 10, LST 5; $D$ LFT 10, LST 8; $A$ LFT 5, LST 0; $B$ LFT 8, LST 4.

Floats: $B=8-0-4=4$, $D=10-5-2=3$. $A \to C \to E$ stays critical. Because $A$ is critical, the project gets longer by the full 2 units.

### 8. Change 4: a new activity is added

Suppose a new activity $F$ (duration 3) must follow $C$ and must finish before the project ends. Forward: $F$ EST 8, EFT 11. The completion time is still 12 (from $E$). Backward: $F$ LFT 12, LST 9, so float $12-8-3=1$. The critical path and project length do not change; $F$ is non-critical.

### 9. Refining the model itself

A model can be refined for realism as well as for changes:

- **More precedence rules.** Site surveys or safety rules may add constraints, for example $D$ must also follow $C$.
- **Better durations.** Estimates can be replaced by measured times from similar projects.
- **Resources.** The basic network assumes unlimited workers and machines. Adding a resource limit needs a Gantt chart and resource histogram (DE5).
- **Risks.** Some activities may be uncertain, so a manager checks how much overrun each can absorb: exactly its float.

Always state the assumption you are changing and how it affects the network before you calculate.

## Key terms

| Term | Meaning |
|---|---|
| Model | A simplified diagram or set of rules that represents a real project. |
| Refining a model | Changing the model to make it more realistic or to test a change. |
| Overrun | An activity taking longer than planned. |
| Critical path length | The minimum completion time; the length of the longest path. |
| New critical path | A different longest path that appears after a change. |
| Slack absorbed | Float used up by a delay or overrun so the float falls. |
| Sensitivity | How much a project time or float changes when a duration changes. |
| Deadline | A required completion time set by the customer or manager. |
| Assumption | A rule taken for granted in the model, such as unlimited resources. |
| Recalculation | Redoing the forward and backward passes after a change. |

## Worked examples

### Example 1: delay within and beyond float (5 marks)

In the base example ($A$ 3, $B$ 4, $C$ 5, $D$ 2, $E$ 4), activity $B$ (float 2) starts 3 days late. Find the new completion time and comment.

Solution:

1. $B$ now runs from day 3 to day 7. (M1)
2. $D$ starts at $\max(\text{EFT}(A)=3,\text{EFT}(B)=7)=7$ and ends at 9. (M1 A1)
3. $E$ starts at $\max(\text{EFT}(C)=8,9)=9$ and ends at 13. (A1)
4. The project is 1 day late. The delay of 3 exceeds the float of 2 by 1, and that excess delays the project by 1. (A1)

### Example 2: shortening a critical activity (5 marks)

In the base example, $C$ is reduced from 5 to 3. Find the new completion time, the new critical paths and the new float of $D$.

Solution:

1. Forward: $C$ 3/6; $D$ $\max(3,4)=4$ to 6; $E$ $\max(6,6)=6$ to 10. Completion time 10. (M1 A1)
2. Backward: $E$ LFT 10, LST 6; $C$ LFT 6, LST 3; $D$ LFT 6, LST 4; $A$ LFT 3; $B$ LFT 4. (M1)
3. Floats: $D=6-4-2=0$, so $D$ is now critical. (A1)
4. Critical paths: $A \to C \to E$ and $B \to D \to E$, both length 10. (A1)

### Example 3: overrun on a critical activity (4 marks)

In the base example, $A$ takes 5 units instead of 3. Find the new completion time and the new float of $B$.

Solution:

1. Forward: $A$ 0/5; $C$ 5/10; $D$ $\max(5,4)=5$ to 7; $E$ $\max(10,7)=10$ to 14. (M1 A1)
2. Completion time 14. (A1)
3. Backward: $E$ LST 10; $D$ LFT 10, LST 8; $B$ LFT 8, so float $=8-0-4=4$. (A1)

### Example 4: adding a new activity (4 marks)

In the base example, a new activity $F$ (duration 3) must follow $C$ and finish before the project ends. Find the new completion time and the float of $F$.

Solution:

1. $F$ EST $=\text{EFT}(C)=8$, EFT $=11$. (M1)
2. End activities are $E$ (EFT 12) and $F$ (EFT 11), so the completion time is still 12. (A1)
3. Backward: $F$ LFT 12, LST 9. (A1)
4. Float of $F$: $12-8-3=1$; $F$ is non-critical. (A1)

## Exam technique and mark-scheme wording

- Start from the original times. If you do not write them down, a marker cannot follow your new numbers.
- State the new completion time first, then the change: "completion time 10, a reduction of 2".
- For "comment" or "interpret" marks, say what the change means: "shortening $B$ does not shorten the project because $B$ has float 2"; "a delay of 3 on $B$ exceeds its float of 2, so the project is delayed by 1".
- When a question asks for the new critical path, give the ordered chain and check its length equals the completion time.
- If a path becomes critical as well, say "there are now two critical paths". This is often the point of the question.
- For "explain why the project cannot be finished in 9 days", use the longest-path argument (AO2): the remaining critical path of length 10 must run in sequence.
- Calculations with changed durations usually carry M1 for the new pass and A1 for the values.

## Common examiner mistakes

1. **Adding the delay to the old project time without recalculating.** Only the part of a delay beyond the float delays the project, and the critical path may change.
2. **Thinking any shortening shortens the project.** Only shortening an activity on every critical path can reduce the completion time.
3. **Forgetting to redo the backward pass.** Floats and critical activities come from the new LFT and LST, not the old ones.
4. **Keeping the old critical path after a duration change.** A new path can become critical, for example when $C$ is shortened.
5. **Saying the project shortens by the full amount when two critical paths exist.** Both paths must be shortened.
6. **Forgetting the new activity's predecessor.** Add the arrow and check whether the new activity now sets the latest finish times of its predecessors.
7. **Giving a negative float.** If a recomputation gives negative float, the change has made the project longer than the old completion time; report the new completion time instead.
8. **Ignoring the assumptions.** A network assumes unlimited resources and fixed durations; say so when asked to evaluate the model.

## Self-check quiz

1. In the base example, $B$ has duration 4 and float 2. What is its float if its duration becomes 6 with no other change?
2. In the base example, does shortening $B$ to 2 change the completion time? Give a reason.
3. In the base example, $C$ is reduced from 5 to 3. State the new completion time and the new critical paths.
4. In the base example, $A$ overruns by 1 unit. What is the new completion time?
5. In the base example, a new activity $G$ (duration 5) follows $C$ and ends the project. What is the new completion time, and what is the float of $E$?
6. An activity has float 1. It is delayed by 4 units. By how much is the project delayed?
7. Name one assumption of a basic precedence network.
8. Why must you redo both passes after any change?

## Self-check answers

1. $\text{Float}=6-0-6=0$. The activity becomes critical. [M1 A1]
2. No. $B$ is not on the critical path ($A \to C \to E$) and the completion time stays 12; $B$'s float rises to 4. [B1 B1]
3. Completion time 10; critical paths $A \to C \to E$ and $B \to D \to E$. [M1 A1 A1]
4. $A$ becomes 4: $C$ 4/9, $D$ $\max(4,4)=4$ to 6, $E$ $\max(9,6)=9$ to 13. New completion time 13. [M1 A1]
5. $G$: EST 8, EFT 13. Completion time 13; $E$: EFT 12, LFT 13, LST 9, float $=13-8-4=1$. [M1 A1 A1]
6. By $4-1=3$ units. [B1]
7. Unlimited resources (or fixed known durations, or activities cannot overlap when precedence requires order). [B1]
8. Because the new completion time sets the latest finish times, which changes the floats and can change the critical path. [B1]
