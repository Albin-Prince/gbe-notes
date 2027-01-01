**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE1.

## What you need to know

A project is a set of jobs that must be done in a fixed order. Examples are building a house, printing a magazine or cooking a meal. Some jobs can only start when other jobs have finished. The rule "B cannot start until A is finished" is called a **precedence constraint**.

A **precedence network** (or **activity network**) is a diagram of all the jobs and these rules. In this course we draw it as **activity-on-node**: each job (called an **activity**) is a box, and an arrow shows which activities must come before which.

**Analogy:** Think of a recipe plan pinned on the wall. Each step is a card. Pieces of string run from a card to any card that cannot begin until that card is done. The cards are the jobs; the string is the order rule.

### 1. What goes in a node

Each activity is shown as a node (a box or circle). Write three things in it:

- the **activity letter** (the name of the job),
- the **duration** (the time the job takes),
- later, its timing numbers (start and finish times, see DE2).

Time is measured in one unit only (hours, days or weeks). Do not mix units.

### 2. What goes on an arc

A directed arc (an arrow) from node $A$ to node $B$ means: "$B$ cannot start until $A$ has finished." So $A$ is an **immediate predecessor** of $B$, and $B$ is an **immediate successor** of $A$.

Two rules keep the diagram honest:

1. Draw an arrow only for an **immediate** predecessor. If $A$ comes before $C$ only through $B$, do not also draw $A \to C$.
2. Every arrow must point forward in time. If the arrows form a cycle, the rules contradict each other and the project is impossible.

### 3. Reading a precedence table

Questions usually give a table of activities, durations and immediate predecessors. Read each row like this: "activity $S$, duration 5, can start only after $P$ and $Q$ are both complete".

| Activity | Duration | Immediate predecessors |
|---|---|---|
| $P$ | 4 | none |
| $Q$ | 2 | none |
| $R$ | 3 | $P$ |
| $S$ | 5 | $P$, $Q$ |
| $T$ | 2 | $R$, $S$ |

### 4. Method: drawing the network

1. Write down every activity with its duration.
2. Find the **start activities**: those with no immediate predecessor. They will have no arrows into them.
3. Draw each start activity as a node.
4. Take the remaining activities in turn. For each one, look up its immediate predecessors.
5. Draw a node for it and draw one arrow from every predecessor to it.
6. Check the **end activities**: nodes with no arrows out of them. There may be more than one.
7. Check every row of the table again: the arrows into each node must be exactly its immediate predecessors.

For the table above:

- Start activities: $P$ and $Q$.
- $R$ has predecessor $P$: arrow $P \to R$.
- $S$ has predecessors $P$ and $Q$: arrows $P \to S$ and $Q \to S$.
- $T$ has predecessors $R$ and $S$: arrows $R \to T$ and $S \to T$.
- End activity: $T$ only (it has no arrows out).

### 5. Source, sink and paths

- A **source node** has no arrows into it (a start activity).
- A **sink node** has no arrows out of it (an end activity).
- A **path** is a chain of activities joined by arrows, such as $P \to R \to T$.
- The **length** of a path is the sum of the durations of its activities.

For the table above the paths from start to finish are:

- $P \to R \to T$: length $4+3+2=9$.
- $P \to S \to T$: length $4+5+2=11$.
- $Q \to S \to T$: length $2+5+2=9$.

The **minimum completion time** is the length of the longest path, because every activity on that path must be done one after the other. Here it is 11 time units, along $P \to S \to T$. Paths are analysed fully in DE3.

### 6. Dummy activities

Sometimes a precedence rule cannot be drawn with ordinary arrows without also claiming a false rule. Then you may add a **dummy activity**: an activity of duration 0, shown as a dashed arrow, which carries no time and no resource. In an activity-on-node diagram dummies are rarely needed, because each node has its own incoming arrows. In the older activity-on-arc diagram, where arrows are the activities, dummies are used often:

Suppose $A$ and $B$ start the project. $C$ needs only $A$. $D$ needs both $A$ and $B$. If you try to join the end of $A$ straight to the start of $D$, you also get "$B$ comes before $D$" for free, which is wrong. A dummy arrow from the end of $A$ to the start of $C$ separates the two rules.

For activity-on-node, use a dummy only when a question asks for one or when an activity has no duration but belongs in the logic. State clearly that its duration is 0.

### 7. What the network does not show

- It does not show resources (people, machines). A resource can be added later on a Gantt chart (DE5).
- It does not show the calendar or start dates. It only shows order and durations.
- An activity with the same predecessors as another can run at the same time as it. The network allows parallel work by default.

## Key terms

| Term | Meaning |
|---|---|
| Activity | A single job in the project that takes time. |
| Duration | The time an activity takes, in one consistent unit. |
| Precedence constraint | A rule that one activity cannot start until another has finished. |
| Immediate predecessor | An activity that must finish directly before this one may start. |
| Immediate successor | An activity that may start directly after this one finishes. |
| Precedence network | A diagram of activities and precedence constraints. |
| Activity-on-node | A network where each activity is a node and arrows show order. |
| Node | A box or circle holding one activity and its duration. |
| Arc | A directed arrow showing precedence from one activity to another. |
| Start activity | An activity with no predecessors; it has no incoming arrows. |
| End activity | An activity with no successors; it has no outgoing arrows. |
| Path | A chain of activities linked by arrows from start to finish. |
| Dummy activity | An activity of duration 0 used to show a precedence rule cleanly. |
| Minimum completion time | The length of the longest path through the network. |

## Worked examples

### Example 1: drawing a network from a table (5 marks)

A project has activities $A$ (duration 5, no predecessor), $B$ (4, no predecessor), $C$ (2, after $A$), $D$ (3, after $B$), $E$ (6, after $C$ and $D$). Draw the precedence network.

Solution:

1. Start activities are $A$ and $B$ (no predecessors). Draw nodes $A(5)$ and $B(4)$. (M1)
2. $C$ has predecessor $A$: draw $C(2)$ with arrow $A \to C$. (A1)
3. $D$ has predecessor $B$: draw $D(3)$ with arrow $B \to D$. (A1)
4. $E$ has predecessors $C$ and $D$: draw $E(6)$ with arrows $C \to E$ and $D \to E$. (A1)
5. The only end activity is $E$. Check each arrow against the table. (A1)

### Example 2: finding predecessors from a description (4 marks)

A network has nodes $P(2)$, $Q(3)$, $R(5)$, $S(4)$, $T(1)$ and arcs $P \to Q$, $P \to R$, $Q \to S$, $R \to S$, $S \to T$. State the immediate predecessors of each activity and the start and end activities.

Solution:

- $P$: none; so $P$ is the only start activity. (A1)
- $Q$: $P$ only. (A1)
- $R$: $P$ only.
- $S$: $Q$ and $R$. (A1)
- $T$: $S$ only; so $T$ is the only end activity. (A1)

### Example 3: using a dummy activity (5 marks)

In an activity-on-arc diagram, $A$ (3) and $B$ (4) start the project. $C$ (5) needs only $A$; $D$ (2) needs both $A$ and $B$. Explain why a dummy activity is needed and how it is placed.

Solution:

1. $A$ and $B$ begin at the start event. Since $C$ needs only $A$, $C$ should leave the end of $A$ only. (M1)
2. Since $D$ needs both $A$ and $B$, $D$ should leave the event where both $A$ and $B$ end. (M1)
3. $A$ cannot end at two events, so add a dummy arc of duration 0 from the end of $A$ to the start event of $C$. (M1 A1)
4. The dummy has duration 0, so it adds no time to any path. The paths are $A$ (3) then dummy (0) then $C$ (5), and $A$ (3) then $D$ (2) after $B$ (4): the order is correct and the durations are unchanged. (A1)

### Example 4: paths and minimum completion time (6 marks)

Use the network from Example 1. List all paths from start to finish, find their lengths and state the minimum completion time.

Solution:

1. Paths start at $A$ or $B$ and finish at $E$. They are $A \to C \to E$ and $B \to D \to E$. (M1 A1)
2. $A \to C \to E$ has length $5+2+6=13$. (M1 A1)
3. $B \to D \to E$ has length $4+3+6=13$. (M1)
4. Both paths have length 13, so the minimum completion time is 13 time units, with two longest paths. (A1)

## Exam technique and mark-scheme wording

- Drawing marks sit on the **arcs**, not on neat handwriting. Draw one arrow for every immediate predecessor and no extra arrows. A missing arrow or a spurious arrow usually loses the accuracy mark for that activity.
- Check your arrows against the predecessor column in both directions: every listed predecessor must have an arrow, and every arrow must be listed.
- Use the command words carefully. "Draw the precedence network" means the diagram. "State the immediate predecessors of $E$" means a list, for example "$C$ and $D$".
- When a table gives "none" or "–" in the predecessor column, that activity is a start activity. Questions often hide a second start activity; look for all of them.
- If the network needs a dummy, say why: it keeps $A$ before $C$ without forcing $B$ before $C$. "Dummy of duration 0" earns the mark.
- A "describe the precedence" question wants a sentence for each arc, for example "$S$ cannot start until both $P$ and $Q$ are complete".
- Do not add start or finish times in DE1 unless asked. They belong to DE2 and later.
- Longest-path reasoning is AO2: state that every activity on a path runs one after another, so the longest path sets the shortest possible project length.

## Common examiner mistakes

1. **Arrows only from the immediate predecessors.** A common error is also drawing $A \to C$ when $A$ is only an indirect predecessor through $B$. Draw direct rules only.
2. **Missing a second start activity.** If two rows say "none", there must be two nodes with no arrows into them.
3. **Writing durations on the arrows.** In activity-on-node the duration goes inside the node.
4. **Giving the dummy a duration.** A dummy has duration 0 and no resource; it only carries logic.
5. **Adding shortest paths to find the project time.** The project time is the length of the longest path, not the sum of all activities or the shortest path.
6. **Cycles.** If arrows loop back, the precedence rules contradict each other. Check that every arrow moves you forward through the logic.
7. **Mixing time units.** "3" in a table of days is 3 days, not 3 hours. Keep one unit throughout.
8. **Forgetting end activities.** Several activities may have no successors; all of them are end activities and all must finish before the project ends.

## Self-check quiz

1. State what a directed arc from activity $X$ to activity $Y$ means.
2. In activity-on-node, where do you write the duration of an activity?
3. An activity has immediate predecessors $M$ and $N$. How many arrows enter its node, and from where?
4. What is the duration of a dummy activity?
5. Activities $A$, $B$, $C$ have no predecessors. $D$ needs $A$ and $B$. $E$ needs $C$. $F$ needs $D$ and $E$. List the start activities and the end activity.
6. For the network with arcs $P \to R$, $P \to S$, $Q \to S$, $R \to T$, $S \to T$ and durations $P=4$, $Q=2$, $R=3$, $S=5$, $T=2$, write down all paths from start to finish and their lengths.
7. In question 6, what is the minimum completion time?
8. Explain in one sentence why a dummy activity may be needed in an activity-on-arc diagram.

```youtube
id: ltcrXL1PtQQ
title: OCR MEI MwA G: Critical Path Analysis: 01 Introduction
channel: TLMaths
```

```youtube
id: QAKSpSpoG30
title: OCR MEI MwA G: Critical Path Analysis: 02 Precedence Table Example
channel: TLMaths
```

## Self-check answers

1. $Y$ cannot start until $X$ has finished. [B1]
2. Inside the node (box or circle) with the activity letter. [B1]
3. Two arrows, one from the node for $M$ and one from the node for $N$. [B1]
4. 0 (it carries no time and no resource). [B1]
5. Start activities: $A$, $B$, $C$. End activity: $F$. [B1]
6. $P \to R \to T$: $4+3+2=9$; $P \to S \to T$: $4+5+2=11$; $Q \to S \to T$: $2+5+2=9$. [M1 A1 A1]
7. 11 time units, the longest path $P \to S \to T$. [B1]
8. To show a precedence rule without claiming an extra, false one, for example keeping $A$ before $C$ without forcing $B$ before $C$. [B1]
