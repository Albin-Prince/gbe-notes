**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE6.

## What you need to know

### Two different resource questions

A Gantt chart and resource histogram (DE5) show how much resource one schedule needs. Often the peak is too high or too uneven: there are not enough workers at the busiest time, while workers stand idle later. There are two standard responses.

1. **Resource levelling:** the project duration $T$ (the critical path length) is fixed. Move non-critical activities within their float so that the resource histogram is smoother and its peak is smaller.
2. **Restricted resources (resource-limited scheduling):** the amount of resource is fixed at some limit. Arrange the activities within that limit, even if the project must take longer than $T$.

**Analogy:** Levelling is re-arranging the washing so the machine is never overloaded while you keep the same end time. Restricted resources is having only one machine, so you accept that some washing must wait until the next day.

### Facts you need first

- **Float** of an activity is LST $-$ EST $=$ LFT $-$ EFT. It is the total time the activity can be delayed without delaying the project.
- **Critical activities** have float 0. They cannot move: any delay extends the project.
- In levelling, an activity can start at any time from its EST to its LST. If it starts at time $s$, it finishes at $s+$ duration, and it must finish by its LFT.
- The **total work** is $\sum$ (duration $\times$ resource). The **average demand** is total work $\div T$.
- Two lower bounds on the peak (or on the number of workers needed): the critical path length, and $\lceil \text{total work} \div \text{limit} \rceil$ for the project duration when the resource is limited.

### Method for resource levelling

1. Draw the network and find EST, LST and float for every activity.
2. Draw the Gantt chart at earliest start and its resource histogram. Note the peak and when it happens.
3. Find the activities that cause the peak. Leave critical activities where they are.
4. Move a non-critical activity later within its float, so that it no longer overlaps a busy period. Check that it still starts at or after its EST, starts no later than its LST, and still finishes after all its predecessors.
5. Recompute the histogram. Repeat if another move reduces the peak.
6. Check the project still finishes at $T$ and state the new peak and the activities moved.

Levelling **cannot** shorten the project: the critical path does not change and the project still finishes at $T$. Levelling aims only to lower or smooth the peak.

### Method for restricted resources

1. State the resource limit.
2. Find the critical path length $T$ and the total work. The duration must be at least $T$ and at least $\lceil \text{total work} \div \text{limit} \rceil$.
3. List the activities in order, respecting precedence, and place them so that the total resource used never exceeds the limit.
4. Draw the histogram to check that no interval goes above the limit.
5. Find the shortest finish time you can achieve. If it equals the lower bound, it is the minimum.

When resources are limited the project may finish **later** than $T$. An activity that was critical in the unlimited project can be delayed by a shortage of resource, and a new critical path (the longest path in the resource-limited schedule) decides the finish time.

## Key terms

| Term | Meaning |
| --- | --- |
| Resource levelling | Moving non-critical activities within their float to reduce or smooth the resource histogram without changing $T$. |
| Restricted resources | A fixed limit on the resource available at any one time. |
| Resource-limited schedule | A schedule that never uses more than the limit, possibly finishing after $T$. |
| Peak | The largest total resource used at any one time. |
| Total work | Sum of duration $\times$ resource over all activities. |
| Average demand | Total work divided by the project duration. |
| Float | LST $-$ EST: the time an activity can be delayed without delaying the project. |
| Critical path | The chain of zero-float activities; its length is $T$. |
| Lower bound on duration | $\max(T,\ \lceil \text{total work} \div \text{limit} \rceil)$ for a resource limit. |
| Idle time | A period when a worker or machine is available but has no activity to do. |
| Smoothing | Reducing the variation in the histogram, not only its peak. |
| Precedence rule | An activity cannot start until all its predecessors are complete. |

## Worked examples

### Example 1: levelling with float (7 marks)

A project has activities A (2 days, 4 workers, no predecessor), B (1 day, 2 workers, no predecessor), C (3 days, 3 workers, after A) and E (2 days, 2 workers, after B). The project duration is 5 days. The earliest-start schedule has a peak of 6 workers. Use float to level the resources and state the new peak.

**Solution:** Earliest-start Gantt chart (M1): A 0–2, B 0–1, C 2–5, E 1–3. Histogram: 0–1: $4+2 = 6$; 1–2: $4+2 = 6$; 2–3: $3+2 = 5$; 3–5: 3. Peak 6 during days 0 to 2 (A1).

From Example 1 of DE5: float of B is 2 (LST 2) and float of E is 2 (LST 3). A and C are critical and cannot move (M1).

Move B to start at day 2 (its LST), finishing at day 3. Move E to start at day 3 (its LST), finishing at day 5 (A1). Check precedence: E follows B, and E starts at 3 after B ends at 3. Both are within their LSTs, so the project still finishes at day 5 (A1).

New histogram: 0–2: A only, 4; 2–3: C $+$ B $= 3+2 = 5$; 3–5: C $+$ E $= 3+2 = 5$ (A1).

The peak is reduced from 6 to 5 workers, and the duration is still 5 days (A1). The total work is 23 worker-days, and $23 \div 5 = 4.6$, so 5 is the smallest peak possible: the levelled schedule is optimal (bonus reasoning mark).

### Example 2: restricted resources with two jobs at once (5 marks)

Three independent activities A (2 days), B (3 days) and C (2 days) each need 2 workers. Only 4 workers are available at any time. Show that the shortest possible duration is 4 days.

**Solution:** The critical path length is 3 days (activity B). Total work $= 2\times2 + 3\times2 + 2\times2 = 4+6+4 = 14$ worker-days. With 4 workers, the duration is at least $\lceil 14 \div 4 \rceil = \lceil 3.5 \rceil = 4$ days (M1 A1).

Schedule (M1): B from 0 to 3 (2 workers) and A from 0 to 2 (2 workers), total 4 workers; C from 2 to 4 (2 workers). Histogram (A1): 0–2: $2+2 = 4$; 2–3: $2+2 = 4$; 3–4: 2. No interval exceeds 4 workers.

The duration is 4 days, which equals the lower bound, so 4 days is the minimum (A1).

### Example 3: restricted resources that extend the project (6 marks)

Activities: A (2 days, 3 workers, no predecessor), B (3 days, 2 workers, no predecessor), C (2 days, 2 workers, after A), D (2 days, 2 workers, after B). With unlimited workers the project takes 5 days. Find the shortest duration when only 4 workers are available.

**Solution:** Unlimited: path A $\to$ C takes $2+2 = 4$ days; path B $\to$ D takes $3+2 = 5$ days (M1). So $T = 5$ days, critical path B $\to$ D (A1).

With a limit of 4 workers, A needs 3 workers and every other activity needs 2. Since $3+2 = 5 > 4$, A cannot overlap any other activity, so A must run alone for 2 days (M1). B and D are a chain (D after B) taking $3+2 = 5$ days. A cannot overlap B or D, so the total is at least $2+5 = 7$ days (A1).

Schedule: A 0–2; B 2–5; C 2–4 (C follows A and overlaps B: $2+2 = 4$ workers, which is allowed); D 5–7 (A1). Histogram (A1): 0–2: 3; 2–4: 4; 4–5: 2; 5–7: 2. No interval exceeds 4 workers and the project finishes at day 7.

So the shortest duration is 7 days, two days longer than the unlimited 5 days. Notice the total-work bound $\lceil 20 \div 4 \rceil = 5$ days is far below 7: the bound is not achievable because of how the activities fit together.

### Example 4: when levelling cannot reduce the peak (5 marks)

A project has P (2 days, 3 workers, no predecessor), Q (2 days, 2 workers, after P) and R (3 days, 2 workers, no predecessor). The earliest-start histogram has peak 5. R has float 1. Show that moving R within its float does not reduce the peak, and explain why.

**Solution:** $T = 4$ days (P $\to$ Q). R has EFT 3 and LFT 4, so float $= 4-3 = 1$, and R can start at 0 or at 1 (M1).

At earliest start: 0–2: P $+$ R $= 3+2 = 5$; 2–3: Q $+$ R $= 2+2 = 4$; 3–4: Q only, 2 (A1). Peak 5.

Move R to start at day 1 (its LST): 0–1: P only, 3; 1–2: P $+$ R $= 5$; 2–4: Q $+$ R $= 4$ (M1). The peak is still 5 (A1).

Reason: R lasts 3 days inside a 4-day project, so in any placement R overlaps P (which runs 0–2) for at least one day, and $3+2 = 5$. Total work is 16 worker-days and $16 \div 4 = 4$, so a peak of 4 would be the ideal, but it cannot be reached because P and R cannot be separated. Levelling can only use float; it cannot change durations or the critical path (A1).

## Exam technique and mark-scheme wording

- Show the EST and LST of every activity you move. A levelled Gantt chart earns marks only when each new start time lies between the activity's EST and LST.
- Write the check: "activity X now starts at ... and finishes at ..., which is before its LFT of ...". This earns the validity mark.
- Always state that the project duration is unchanged in levelling, and quote $T$.
- For restricted resources, start from the two lower bounds: the critical path length and $\lceil \text{total work} \div \text{limit} \rceil$. Then give a schedule and a histogram that stays within the limit.
- If the achieved duration is above the lower bound, explain why, for example "A needs 3 workers and cannot overlap any 2-worker activity".
- When asked to "level the resources", state the new peak and the activities you moved; do not simply draw a new chart.

## Common examiner mistakes

1. Moving a critical activity in levelling. Critical activities have float 0 and cannot move.
2. Starting an activity after its LST, or before its predecessor has finished, so the project becomes longer than $T$.
3. Forgetting that levelling cannot shorten the project: the answer must still finish at $T$.
4. Treating the lower bound $\lceil \text{total work} \div \text{limit} \rceil$ as the achievable duration without checking that a valid schedule exists.
5. Forgetting to check precedence when activities run at the same time under a resource limit.
6. Estimating the peak by eye from the Gantt chart instead of adding the resource values interval by interval.
7. Adding durations of activities that run at the same time when finding total work; total work is duration $\times$ resource summed over activities.
8. Concluding that a project is impossible when resources are restricted; usually the project just takes longer.

## Self-check quiz

1. Define resource levelling.
2. Which activities can be moved during resource levelling, and by how much?
3. Explain why resource levelling cannot shorten a project.
4. A project lasts 14 days and has total work 84 worker-days. Find the lower bound on the number of workers needed at all times.
5. State one difference between resource levelling and scheduling with restricted resources.
6. A project has critical path 9 days and total work 36 worker-days. Only 2 workers are available. Find a lower bound on the duration.
7. Activities A (2 days, 3 workers), B (2 days, 2 workers) and C (1 day, 2 workers) are independent. Only 4 workers are available. Explain why the total-work bound of 3 days cannot be achieved, and find the shortest duration.
8. Explain why the peak of a resource histogram can never be less than the average demand.

## Self-check answers

1. Resource levelling is moving non-critical activities within their float to reduce the peak or smooth the resource histogram, without changing the project duration $T$. (2 marks)
2. Only non-critical activities (float $> 0$). Each can start at any time from its EST to its LST. (2 marks)
3. The critical path is unchanged and the project still ends at $T$; levelling only moves activities that have spare time. (1 mark)
4. $\lceil 84 \div 14 \rceil = \lceil 6 \rceil = 6$ workers. (M1 A1)
5. In levelling the duration is fixed and float is used; with restricted resources the limit is fixed and the duration may increase beyond $T$. (1 mark)
6. Critical path gives 9 days; total work gives $\lceil 36 \div 2 \rceil = 18$ days. So the duration is at least $\max(9, 18) = 18$ days. (M1 A1)
7. Total work $= 6+4+2 = 12$ worker-days, so $12 \div 4 = 3$ days is the bound. But A needs 3 workers and B and C need 2 each, and $3+2 = 5 > 4$, so A must run alone for 2 days. In 3 days that leaves 1 day, but B alone needs 2 days, so 3 days is impossible. Shortest duration = 4 days: A 0–2, then B 2–4 and C 2–3; totals 0–2: 3; 2–3: $2+2 = 4$; 3–4: 2. (M1 A1 A1)
8. The peak is at least as large as the average of the histogram heights, and the average height is total work $\div T$ = average demand. (1 mark)
