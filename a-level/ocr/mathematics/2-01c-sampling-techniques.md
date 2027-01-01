**Specification:** OCR A Level Mathematics A H240 — 2.01c Sampling techniques (Statistical sampling).

## What you need to know

A sampling technique is a recipe for choosing which members of the population end up in the sample. Different recipes are better for different situations, and OCR tests whether you can describe one precisely, carry it out with numbers, and say what could go wrong. This note covers the random methods (simple random, systematic, stratified) and the non-random ones (opportunity, quota and cluster) that you must recognise and critique.

**Analogy:** choosing a sample is like picking a team from a school to represent it. Picking the first 11 people you see in the corridor (opportunity) is quick but not fair; drawing names from a hat (simple random) is fair to everyone; picking one person from each year group in proportion (stratified) makes sure the team looks like the school.

### 1. Simple random sampling

**Definition:** every member of the population has an equal chance of being selected, and every combination of $n$ members has the same chance of being the sample.

**Method (numbered steps):**

1. Obtain a sampling frame: a numbered list of all $N$ members (1 to $N$).
2. Sample $n$ numbers using a random number table, calculator or spreadsheet random function, ignoring repeats and numbers above $N$.
3. Match the chosen numbers to members on the frame and measure them.

Without replacement, each chosen member is removed from the pool before the next number is chosen; this is what usually happens in practice.

**Advantages:** fair, every member is equally likely, easy to explain, supports valid inference. **Disadvantages:** needs a complete numbered frame; may be awkward if the sample is spread across the country; random numbers are needed.

### 2. Systematic sampling

**Definition:** members are chosen at fixed intervals from an ordered list, after a random starting point.

**Method:**

1. Number the frame 1 to $N$ in some natural order (alphabetical, by production line).
2. Calculate the interval $k = \dfrac{N}{n}$ (round down if needed, then choose a random start $r$ from 1 to $k$).
3. Select members $r,\ r+k,\ r+2k,\ \dots$ until $n$ are chosen.

**Advantages:** quick, easy to do on a production line, spreads the sample across the whole list. **Disadvantages:** if the list has a repeating cycle that matches $k$ (every 10th item is faulty because a machine has a 10-item cycle), the sample is biased. A random start reduces but does not remove this risk.

### 3. Stratified sampling

**Definition:** the population is divided into **strata** (groups with something in common, such as year group or sex) that differ from each other, and a random sample is taken within each stratum in proportion to stratum size.

**Method:**

1. Split the population into strata. Identify the population size $N_h$ of each stratum $h$ and the total $N$.
2. Work out the allocation for each stratum: $n_h = \dfrac{N_h}{N} \times n = \text{stratum fraction} \times \text{sample size}$.
3. Round the allocations so they total $n$ (adjust the largest remainder).
4. In each stratum, take a simple random sample of size $n_h$ using the frame for that stratum.

**Why it helps:** each stratum is represented in the correct proportion, so the sample cannot be, for example, mostly Year 12 by chance. For a fixed total sample size, stratified sampling usually reduces sampling variability when the strata differ a lot. **Disadvantages:** needs the frame split by stratum and the extra information of stratum sizes; if the strata are not relevant to the variable measured, the gain is small.

### 4. Opportunity, quota and cluster sampling

- **Opportunity (convenience) sample:** interview whoever is easiest to reach, such as the first 50 shoppers who walk past. Quick and cheap, but strongly biased because the people most available may differ from the population. Not a random sample; do not call it one.
- **Quota sample:** the interviewer fills fixed quotas per group (for example 20 men and 20 women) but the people within each group are chosen by convenience. It deliberately matches the group sizes, unlike opportunity sampling, but it is still not random, so bias remains possible. No sampling frame is needed.
- **Cluster sample:** the population is divided into clusters (schools, postcode areas); a random selection of whole clusters is taken and then members within those clusters are measured or questioned. Cheaper than sampling scattered individuals, but individuals in the same cluster tend to be similar, so the sample may be less varied than a simple random sample and sampling variability may be higher.

### 5. Comparing the methods in an exam answer

When asked to "choose and justify a sampling method", link each point to the context:

| Method | Random? | Needs a frame? | Main strength | Main risk |
| --- | --- | --- | --- | --- |
| Simple random | Yes | Yes | Unbiased, every member equal chance | Needs a complete list; ignores group structure |
| Systematic | Yes (random start) | Yes | Quick, spreads across the list | Coincides with periodic pattern in the list |
| Stratified | Yes (within strata) | Yes, split by strata | Guarantees each group is represented; lower variability | Needs strata sizes; more planning |
| Cluster | Yes (clusters) | Only cluster list | Cheap for wide geographic populations | Less diverse; members within cluster similar |
| Opportunity | No | No | Fast and cheap | Strong bias |
| Quota | No | No | Matches group sizes cheaply | Within-group selection biased |

## Key terms

| Term | Meaning |
| --- | --- |
| Simple random sample | Every member has an equal chance of selection |
| Systematic sample | Every $k$th member after a random start |
| Stratified sample | Random samples taken within strata in proportion to size |
| Strata | Groups of similar members of the population |
| Proportional allocation | $n_h = \frac{N_h}{N}n$ |
| Opportunity sample | Sample of the most convenient members |
| Quota sample | Fixed numbers per group, chosen by convenience |
| Cluster sample | Randomly chosen whole groups, then members inside them |
| Sampling frame | List from which the sample is drawn |
| Random numbers | Numbers from a generator or table with no pattern |
| Bias | Systematic tendency to misrepresent the population |
| With replacement | A member can be selected more than once |

## Worked examples

### Example 1: stratified sample allocation (3 marks)

A college has 300 students in Year 10, 200 in Year 11 and 100 in Year 12. A stratified sample of 60 is to be chosen. Calculate the number from each year group.

1. Total $N = 300 + 200 + 100 = 600$. (B1)
2. Year 10: $\frac{300}{600} \times 60 = 30$. Year 11: $\frac{200}{600} \times 60 = 20$. Year 12: $\frac{100}{600} \times 60 = 10$. (M1)
3. Check: $30 + 20 + 10 = 60$. (A1)

### Example 2: systematic sampling with a random start (3 marks)

A factory produces 1200 bulbs in a shift. A systematic sample of 40 bulbs is to be taken. Explain how to choose the sample.

1. Number the bulbs 1 to 1200 in production order. (B1)
2. Interval $k = \frac{1200}{40} = 30$. Choose a random starting number from 1 to 30, say 17. (M1)
3. Select bulbs 17, 47, 77, … adding 30 each time, until 40 bulbs have been chosen. (A1)

### Example 3: critique an opportunity sample (2 marks)

To find the mean waiting time for a theme park ride, a researcher times the first 60 people in the queue at 9 am on a Monday. Give two reasons why this sample may be biased.

1. The first people to arrive are likely to be local visitors or people who arrive early, not typical of all visitors. (1 mark)
2. A single Monday in the first hour is not representative of different days and times such as weekends and afternoons. (1 mark)

## Exam technique and mark-scheme wording

- "Describe how to take a stratified sample": the M1 is for the proportional allocation $\frac{N_h}{N}n$; an A1 for the allocation numbers and total checking.
- "Describe how to take a simple random sample": marks for numbering the population and using a random number generator/table, ignoring repeated or out-of-range values. Saying "pick people at random" without a mechanism earns nothing.
- "Give one advantage and one disadvantage of this method": must be linked to the method and context, not generic ("it is easy" is not enough unless "easy because the bulbs come off the line in order").
- For systematic sampling, the examiner wants the interval $k = N/n$ and a random start; 0 marks if the start is not random.
- For quota versus stratified, the key difference: quota is not random within groups; stratified is. State that explicitly.
- "Critique" answers earn marks for naming the type of bias, explaining the direction or consequence, and suggesting an improvement.

## Common examiner mistakes

1. Calling an opportunity or quota sample "random". Correct: neither uses random selection.
2. In systematic sampling, choosing $k$ but forgetting the random start. Correct: random start from 1 to $k$, then every $k$th item.
3. Stratifying by year group but allocating equal numbers rather than proportional numbers. Correct: $n_h = \frac{N_h}{N}n$ unless the question says equal allocation.
4. Forgetting to check the strata allocations sum to $n$. Correct: adjust rounding and check the total.
5. Ignoring periodic patterns in systematic sampling. Correct: explain the bias if the list has a cycle that matches $k$.
6. Thinking stratified sampling removes all bias. Correct: it removes sampling error due to strata imbalance, not measurement error or non-response.
7. Calling a cluster sample "stratified". Correct: strata are similar groups across the whole population; clusters are natural groups that are randomly chosen whole.

## Self-check quiz

1. Define a simple random sample in one sentence.
2. A population of 900 items is sampled systematically with a sample of 30. Find the interval and state how the starting point is chosen.
3. A school has 480 pupils: 180 in Year 9, 160 in Year 10 and 140 in Year 11. A stratified sample of 48 is required. Calculate the allocation.
4. Explain one way systematic sampling could be biased when sampling a conveyor belt.
5. Give one advantage and one disadvantage of stratified sampling compared with simple random sampling.
6. What is the difference between a quota sample and a stratified sample?
7. State whether each is random: (a) the first 10 students in the dining hall; (b) names drawn from a hat; (c) every 20th can from a production line with a random start.
8. Describe one weakness of a cluster sample for estimating the mean income of a whole city.

```youtube
id: yGREJSLx0pc
title: Random Sampling methods (A level) | ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. A simple random sample is a sample in which every member of the population has an equal chance of selection and every possible sample of that size has the same chance. (1 mark)
2. $k = \frac{900}{30} = 30$; choose the start randomly from 1 to 30, then pick every 30th item. (2 marks)
3. Total 480. Year 9: $\frac{180}{480} \times 48 = 18$; Year 10: $\frac{160}{480} \times 48 = 16$; Year 11: $\frac{140}{480} \times 48 = 14$. Check $18+16+14=48$. (3 marks)
4. If the belt has a repeating cycle that matches $k$ (for example a machine fault every 30th can), the sample will repeatedly hit the same part of the cycle and be biased. (1 mark)
5. Advantage: each group is guaranteed to be represented in correct proportion and variability is often lower. Disadvantage: needs a frame split by strata and stratum sizes; more planning than plain simple random. (2 marks)
6. Quota sampling selects convenience members within each group (not random); stratified sampling selects randomly within each group and in proportion to size. (2 marks)
7. (a) not random (opportunity); (b) random (simple random); (c) random (systematic with random start). (3 marks)
8. Whole clusters (e.g. one district or estate) are chosen; people within a cluster tend to have similar incomes, so different clusters can give very different estimates and variability is higher than a simple random sample. (1 mark)
