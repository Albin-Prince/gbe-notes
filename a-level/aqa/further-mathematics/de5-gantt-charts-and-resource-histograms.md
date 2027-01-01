**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DE5.

## What you need to know

### Turning a network into a timetable

An activity network (DE1–DE3) shows the order in which jobs must be done. It does not show when each job actually happens, or how many people are needed at the same time. A **Gantt chart** (also called a **cascade chart**) shows the timing of every activity on one time axis. A **resource histogram** shows the total amount of a resource (workers, machines, money) needed at each moment.

**Analogy:** An activity network is a recipe that says "chop the onions before you fry them". A Gantt chart is the cooking timetable pinned on the kitchen wall. The resource histogram adds up how many cooks must stand at the stove at each minute.

### Quick recall: the five times

Every activity needs these numbers before you can draw either diagram.

1. **Earliest start time (EST)** = the latest of the earliest finish times of all immediate predecessors (0 if there is no predecessor).
2. **Earliest finish time (EFT)** = EST $+$ duration.
3. **Project duration $T$** = the largest EFT in the network.
4. **Latest finish time (LFT)** = the earliest of the latest start times of all immediate successors (equal to $T$ for an activity with no successor).
5. **Latest start time (LST)** = LFT $-$ duration.

The **float** (total float) of an activity is LST $-$ EST, which equals LFT $-$ EFT. Float is the amount of spare time an activity has. An activity with zero float is **critical**: any delay to it delays the whole project.

### Gantt charts

A Gantt chart has a horizontal time axis from 0 to $T$ and one row for each activity. A bar is drawn from the chosen start time of the activity to its chosen finish time.

1. Work out the EST, EFT, LFT and LST of every activity.
2. Draw a time axis from 0 to $T$, with equal spacing for equal time units.
3. For the **earliest-start schedule**, draw each bar from EST to EFT.
4. For the **latest-start schedule**, draw each bar from LST to LST $+$ duration $=$ LFT.
5. You may draw a lighter bar from EFT to LFT to show the float.
6. Check the chart: if an arc goes from $X$ to $Y$, the bar for $Y$ must start at or after the end of the bar for $X$.

A Gantt chart is a picture of **one chosen schedule**. A non-critical activity can start anywhere between its EST and its LST, so the same project has many Gantt charts. All of them finish at time $T$.

### Resource histograms

Each activity uses some amount of a resource (for example, a number of workers). To draw the resource histogram for a chosen schedule:

1. List the activities that are running during each time interval on the Gantt chart.
2. Add their resource requirements. This total is the height of the histogram on that interval.
3. Draw a bar (or step) of that height for each interval.
4. Find the **peak** = the largest total. The peak is the most resource needed at any one time.
5. Find the **total work** = $\sum$ (duration $\times$ resource) over all activities. This is the area under the histogram, measured in worker-days (or similar units).
6. Find the **average demand** = total work $\div T$.

Because the peak is at least as large as the average, the peak must be at least the average rounded up to a whole number. So

$$\text{peak} \ge \left\lceil \frac{\text{total work}}{T} \right\rceil.$$

This bound is a useful check, but it is not always achievable: the activities may not fit together within the limit.

## Key terms

| Term | Meaning |
| --- | --- |
| Gantt chart | A chart with a time axis and one bar per activity, showing when each activity is scheduled to run. |
| Cascade chart | Another name for a Gantt chart. |
| Earliest-start schedule | The schedule in which every activity starts at its EST. |
| Latest-start schedule | The schedule in which every activity starts at its LST. |
| Float | LST $-$ EST (same as LFT $-$ EFT): the spare time an activity can use without delaying the project. |
| Resource histogram | A bar chart of the total resource needed on each time interval for a chosen schedule. |
| Resource | Anything limited in supply that activities use, for example workers or machines. |
| Peak | The largest total resource shown on a resource histogram. |
| Total work | The sum of duration $\times$ resource over all activities (area under the histogram). |
| Average demand | Total work divided by the project duration $T$. |
| Critical activity | An activity with zero float; a delay to it delays the project. |
| Lower bound on workers | $\lceil \text{total work}/T \rceil$, the smallest peak a histogram could possibly have. |
| Schedule | A choice of start time for every activity that respects all precedence rules. |

## Worked examples

### Example 1: finding the times for a project (7 marks)

A project has four activities. A and B have no predecessors; C must follow A; E must follow B. The durations and resource needs are:

| Activity | Duration (days) | Workers | Predecessors |
| --- | --- | --- | --- |
| A | 2 | 4 | none |
| B | 1 | 2 | none |
| C | 3 | 3 | A |
| E | 2 | 2 | B |

Find the EST, EFT, LFT, LST and float of each activity, the project duration and the critical path.

**Solution:** Forward pass (M1): A: EST 0, EFT 2. B: EST 0, EFT 1. C: EST $=$ EFT of A $= 2$, EFT $= 2+3 = 5$. E: EST $=$ EFT of B $= 1$, EFT $= 1+2 = 3$ (A1).

Project duration $T = \max(2, 1, 5, 3) = 5$ days (A1).

Backward pass (M1): C has no successor, so LFT $= 5$, LST $= 5-3 = 2$. E has no successor, so LFT $= 5$, LST $= 5-2 = 3$. A's LFT $=$ LST of C $= 2$, so A's LST $= 2-2 = 0$. B's LFT $=$ LST of E $= 3$, so B's LST $= 3-1 = 2$ (A1).

| Activity | EST | EFT | LST | LFT | Float |
| --- | --- | --- | --- | --- | --- |
| A | 0 | 2 | 0 | 2 | 0 |
| B | 0 | 1 | 2 | 3 | 2 |
| C | 2 | 5 | 2 | 5 | 0 |
| E | 1 | 3 | 3 | 5 | 2 |

Float (A1): A and C have float 0, so the critical path is A $\to$ C (or just "A, C") (A1).

### Example 2: Gantt chart at earliest start, and its resource histogram (5 marks)

For the project in Example 1, draw the Gantt chart at earliest start and the resource histogram. State the peak and when it occurs.

**Solution:** Bars from EST to EFT: A from 0 to 2, B from 0 to 1, C from 2 to 5, E from 1 to 3 (M1). Every bar starts at or after the end of any predecessor, so the chart is valid (A1).

Running activities and totals (M1):

- Day 0 to 1: A (4) and B (2), total 6.
- Day 1 to 2: A (4) and E (2), total 6.
- Day 2 to 3: C (3) and E (2), total 5.
- Day 3 to 5: C (3) alone, total 3.

The histogram is 6, 6, 5, 3 over the intervals 0–1, 1–2, 2–3, 3–5 (A1). The peak is 6 workers, during the first two days (A1).

### Example 3: a different project (6 marks)

A project has activities A (2 days, 3 workers, no predecessor), B (4 days, 2 workers, no predecessor), C (3 days, 2 workers, after A) and D (2 days, 1 worker, after both B and C). Find $T$, the critical path, and the resource histogram at earliest start. State the peak.

**Solution:** EST: A 0, B 0, C 2. D needs B (EFT 4) and C (EFT $2+3 = 5$), so EST of D is $\max(4, 5) = 5$ (M1). EFT of D $= 5+2 = 7$, so $T = 7$ days (A1).

Backward pass: D float 0 (LST 5). C: LFT 5, LST 2, float 0. B: LFT $=$ LST of D $= 5$, LST $= 5-4 = 1$, float 1. A: LFT $=$ LST of C $= 2$, LST 0, float 0. Critical activities: A, C, D (path A $\to$ C $\to$ D).

Gantt at earliest start (M1): A 0–2 (3 workers), B 0–4 (2 workers), C 2–5 (2 workers), D 5–7 (1 worker).

Histogram (A1): 0–2: $3+2 = 5$; 2–4: $2+2 = 4$; 4–5: 2; 5–7: 1. The peak is 5 workers, during the first two days (A1).

### Example 4: total work and a lower bound (5 marks)

For Example 3, find the total work. Show that the peak cannot be below 4 workers. Explain whether moving B by its float can reduce the current peak of 5.

**Solution:** Total work $= 2\times3 + 4\times2 + 3\times2 + 2\times1 = 6+8+6+2 = 22$ worker-days (M1 A1).

Average demand $= 22 \div 7 = 3.14$ workers, so the peak is at least 4 (M1 A1).

B has float 1, so it can start at 0 or at 1. A needs 3 workers from day 0 to day 2. B needs 2 workers for 4 days, so whether B runs from 0 to 4 or from 1 to 5 it overlaps A for at least one day, giving $3+2 = 5$. So the peak stays 5 (A1).

## Exam technique and mark-scheme wording

- Show the five times in a table; AQA awards marks for correct EST/EFT values and for a correct backward pass. Write the rule you use: "EST $=$ max EFT of predecessors", "LFT $=$ min LST of successors".
- Draw the Gantt chart with a labelled time axis and one labelled row per activity. Bars must start exactly at the stated times; a bar in the wrong place loses the accuracy mark.
- For a resource histogram, show the running activities in each interval, then the total. The method mark is often for adding the correct activities, so write the sum, for example "A $+$ B $= 4+2 = 6$".
- Say **when** a peak occurs ("6 workers during days 0 to 1"), not only its value.
- Total work has units "worker-days". State units.
- If asked whether a resource level is possible, quote the lower bound $\lceil \text{total work}/T \rceil$ and then check whether the activities can actually be fitted within it. A lower bound is not a guarantee.

## Common examiner mistakes

1. Drawing a Gantt bar from EST to LST instead of EST to EFT. The bar length must equal the duration; float is shown separately.
2. Putting an activity on the chart before a predecessor has finished. Check every arc of the network against the chart.
3. Adding the durations of overlapping activities when finding total work. Total work is duration $\times$ resource summed over activities, not over time intervals.
4. Reporting the peak without the time it occurs, or reading the histogram at the wrong interval endpoints.
5. Treating the lower bound $\lceil \text{total work}/T \rceil$ as the achievable peak. It is only a bound.
6. Giving total work in "workers" instead of "worker-days" (or the correct compound unit).
7. Believing the earliest-start schedule always has the smallest peak. A different placement of non-critical activities can give a lower peak.

## Self-check quiz

1. State what a Gantt chart shows that an activity network does not.
2. Activities X (3 days, 2 workers) and Y (2 days, 4 workers) both have no predecessors and both start at time 0. State the resource total on each interval from 0 to 3.
3. Activities K (2 days, 4 workers), L (3 days, 2 workers) and M (1 day, 3 workers) run one after another with no overlap. Find the total work.
4. Explain why the area under a resource histogram equals the total work.
5. A project lasts 10 days and its total work is 65 worker-days. State the smallest possible peak.
6. Explain why two correct Gantt charts of the same project can have different resource histograms.
7. For Example 1, what is the peak of the histogram if B and E start at their latest start times? Describe the histogram.
8. A project has duration 4 days. Activity A (2 days, 4 workers) starts at time 0; activity B (1 day, 2 workers) has no predecessors and has float 1. Compare the peak when B starts at time 0 with the peak when B starts at its latest start time.

```youtube
id: KDCAkylj5MU
title: OCR MEI MwA G: Critical Path Analysis: 14 Gantt Charts / Cascade Diagrams
channel: TLMaths
```

```youtube
id: 8vaqfcQR5ag
title: OCR MEI MwA G: Critical Path Analysis: 15 Resource Histograms
channel: TLMaths
```

## Self-check answers

1. It shows **when** each activity is scheduled to start and finish, so you can see which activities overlap and when resources are needed. (The network shows only order and duration.)
2. From 0 to 2 both run: $2+4 = 6$ workers. From 2 to 3 only X runs: 2 workers. (M1 for adding both on 0–2, A1 values.)
3. Total work $= 2\times4 + 3\times2 + 1\times3 = 8+6+3 = 17$ worker-days. (M1 A1)
4. Each bar of height "resource" and width "time" has area resource $\times$ time $=$ work done in that interval. Adding the bars gives the total work. (1 mark)
5. Average $= 65 \div 10 = 6.5$, so peak $\ge \lceil 6.5 \rceil = 7$ workers. (M1 A1)
6. A non-critical activity may start at any time from its EST to its LST. Different start times change which activities overlap, so the totals on each interval change. (1 mark)
7. B runs from 2 to 3 and E runs from 3 to 5. Histogram: 0–2: A only, 4; 2–3: C $+$ B $= 3+2 = 5$; 3–5: C $+$ E $= 3+2 = 5$. Peak 5, during days 2 to 5. (M1 for new bars, A1 for 5, A1 for intervals.)
8. B at time 0: 0–1 has A $+$ B $= 4+2 = 6$; 1–2 has A only, 4; 2–4 none of these. Peak 6. B at its latest start (time 1): 0–1 has A only, 4; 1–2 has A $+$ B $= 6$. Peak 6. The peak is the same because B must overlap A either way. (M1 A1)
