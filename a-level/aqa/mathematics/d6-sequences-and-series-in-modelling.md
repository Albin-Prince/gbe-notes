**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D6.

## What you need to know

**Analogy:** A bank statement shows two ways money can change. A fixed charge of £5 a month adds or removes the same amount each time, like an arithmetic sequence. Interest of 2% a month multiplies the balance by 1.02 each time, like a geometric sequence.

A **model** replaces a real situation with mathematics so you can calculate and predict. Sequences model amounts that change in regular steps: each year, each month, each bounce.

### 1. Choosing between arithmetic and geometric

| Change in the real situation | Model | Rule | Example |
| --- | --- | --- | --- |
| Same amount added or taken each step | Arithmetic | $u_n=a+(n-1)d$ | Saving £50 a month; falling £2000 a year |
| Same percentage change each step | Geometric | $u_n=ar^{n-1}$ | 3% pay rise; 15% depreciation; 4% population growth |
| Total of the first $n$ steps | Series | $S_n$ of the matching sequence | Total pay over 15 years; total interest |

An arithmetic sequence has a common difference $d$. A geometric sequence has a common ratio $r$. A percentage increase of $p\%$ gives $r=1+\frac{p}{100}$; a percentage decrease of $p\%$ gives $r=1-\frac{p}{100}$.

### 2. Define the terms clearly

The biggest source of lost marks is a shift of one step. Decide and state:

1. What $n=1$ means ("$n=1$ is the value after one year").
2. Whether the first term $a$ is the starting amount (before any change) or the amount after one change.
3. The units: pounds, people, metres.

For example, a car worth £18 000 at the start that loses 15% each year has value £18 000 after 0 years, $18000\times0.85$ after 1 year, and $18000\times0.85^n$ after $n$ years. So $a=18000$ with power $n$, not $n-1$, on this labelling.

### 3. Formula summary

- Arithmetic: $u_n=a+(n-1)d$ and $S_n=\frac{n}{2}\bigl(2a+(n-1)d\bigr)$.
- Geometric: $u_n=ar^{n-1}$ and $S_n=\frac{a(1-r^n)}{1-r}$ for $r\ne1$.
- Sum to infinity (only for $\lvert r\rvert<1$): $S_\infty=\frac{a}{1-r}$.

These are in the AQA formulae booklet (Appendix B). The conditions are not printed, so you must check them.

### 4. Method for a modelling question

1. Identify the type of change: constant amount means arithmetic, constant percentage means geometric.
2. Write $a$ and $d$ or $r$, and say what each one means in the context.
3. Decide what $n$ counts and state it.
4. Choose the right formula: a single value uses $u_n$; a total uses $S_n$.
5. Solve, keeping full accuracy, then round and give units with the context.
6. For "when does it first exceed or fall below" questions, solve an equation or inequality with logarithms (for geometric) or algebra (for arithmetic), then test the whole numbers either side.
7. Comment on the model: state one assumption and one limitation.

### 5. Weaknesses of these models

- A constant percentage assumes the same rate for every step; real rates, prices and populations change.
- Arithmetic decrease can continue past zero and give impossible negative values (such as a negative population or a negative price). A geometric decrease never reaches zero but may also be unrealistic.
- Steps may be too coarse: a yearly model ignores changes within the year.
- Populations and money are whole numbers (or whole pence), while the formulas give decimals.

## Key terms

| Term | Meaning |
| --- | --- |
| Model | A mathematical description of a real situation, used to calculate and predict |
| Arithmetic sequence | Sequence with a constant common difference $d$ |
| Geometric sequence | Sequence with a constant common ratio $r$ |
| Common difference $d$ | The amount added at each step |
| Common ratio $r$ | The multiplier at each step, $1\pm\frac{p}{100}$ for a percentage change |
| Growth factor | The ratio when the quantity grows; 1.04 for a 4% rise |
| Decay factor | The ratio when the quantity falls; 0.85 for a 15% fall |
| $u_n$ | The value at step $n$ |
| $S_n$ | The total of the first $n$ values |
| Discrete model | A model that updates in separate steps such as years, not continuously |
| Assumption | Something taken as true to make the model workable |
| Limitation | A way the model fails to match reality |
| Extrapolation | Using the model for values beyond the data or time used to build it |

## Worked examples

### Example 1: depreciation (5 marks)

A car costs £18 000. It loses 15% of its value each year. Find (a) its value after 5 years, (b) the first year when its value is below £8000.

1. The value is multiplied by 0.85 each year, so after $n$ years the value is $18000\times0.85^n$. (M1 A1)
2. After 5 years: $18000\times0.85^5=7986.70$, that is £7987 to the nearest pound. (A1)
3. Below £8000: $0.85^n<\frac{8000}{18000}=0.4444$, so $n>\frac{\ln0.4444}{\ln0.85}=4.99$, using the negative logs correctly. (M1)
4. The first whole number is $n=5$. Check: $n=4$ gives £9396 and $n=5$ gives £7987. (A1)

### Example 2: salary with a fixed percentage rise (5 marks)

A salary starts at £24 000 and rises by 3% at the start of each year. Find (a) the salary in year 10, (b) the total earned over the 15 years, to the nearest pound.

1. Geometric with $a=24000$ and $r=1.03$; year $n$ salary is $24000\times1.03^{n-1}$. (B1)
2. Year 10: $24000\times1.03^9=31314.56$, so £31 315. (M1 A1)
3. Total for 15 years: $S_{15}=\frac{24000(1.03^{15}-1)}{1.03-1}=24000\times18.5989=446373.93$. (M1)
4. Total £446 374. (A1)

### Example 3: saving a fixed amount with interest (4 marks)

£200 is paid into a savings account at the start of each year for 10 years. The account earns 4% interest at the end of each year. Find the total in the account at the end of 10 years, to the nearest penny.

1. The payment at the start of year $k$ has $11-k$ years of interest, so it becomes $200\times1.04^{11-k}$. (M1)
2. The powers run from $1.04^{10}$ down to $1.04^1$: a geometric series with $a=200\times1.04$ and $r=1.04$. (M1)
3. $S_{10}=200\times1.04\times\frac{1.04^{10}-1}{1.04-1}=208\times\frac{0.480244}{0.04}=2497.27$. (M1 A1)
4. The total is £2497.27.

### Example 4: population growth and a limitation (5 marks)

A town has population 25 000 and grows by 4% per year. Find (a) when the population first reaches 40 000, (b) one limitation of the model.

1. Model: $P_n=25000\times1.04^n$. (B1)
2. Solve $1.04^n=\frac{40000}{25000}=1.6$: $n=\frac{\ln1.6}{\ln1.04}=11.98$. (M1 A1)
3. The first whole number is $n=12$. Check: $25000\times1.04^{11}=38486$ and $25000\times1.04^{12}=40026$. (A1)
4. Limitation: a constant 4% growth is unlikely for 12 years; housing, migration and births change the rate, and the model takes no account of these. (B1)

## Exam technique and mark-scheme wording

- Say what the model is: "Let $n$ be the number of years after 2026 and let $V_n$ be the value in pounds." A clear definition usually earns the first mark and prevents shift errors.
- For "first" or "least" value, the answer must be a whole number and the mark-scheme expects a check of the value either side. Show both checks.
- Dividing by a negative logarithm reverses an inequality. Write the inequality sign at every line; a missing flip loses the accuracy mark.
- Money: round to the nearest penny or pound as asked, and write the units. Populations: round to a whole number.
- Percentage change: state the multiplier. "A 3% rise means multiply by 1.03" earns the mark for $r$; "r = 3%" does not.
- Modelling marks (AO3) come from context: interpret the answer in words ("the car is worth about £7987 after 5 years"), and give a reason for each assumption or limitation.
- Do not use $S_\infty$ in a money context unless the situation really continues for ever with $\lvert r\rvert<1$.

## Common examiner mistakes

1. Using $r=0.03$ for a 3% rise. Correct: $r=1.03$; a 3% fall gives $r=0.97$.
2. Mixing up $u_n$ and $S_n$: giving the salary in year 10 when the question asks for total pay over 15 years, or the reverse.
3. Being one step out: using power $n$ when $n=1$ is meant to be the value after one year, or power $n-1$ when $n=1$ is the start. Correct: state the meaning of $n$ and check with $n=1$.
4. Forgetting to reverse the inequality when dividing by $\ln r$ for $r<1$.
5. Rounding a logarithm too early, such as $n=4.9$ rounded to 4, then taking the wrong year. Correct: compare the two whole numbers.
6. Using an arithmetic model for a percentage change, such as adding £720 each year instead of multiplying by 1.03.
7. Giving no context or units in the final answer. Correct: "£7987 after 5 years".
8. Giving a "limitation" that is only a restatement ("the model is not exact"). Correct: name a specific effect, such as a changing rate or whole-number populations.

## Self-check quiz

1. Does each sequence model a constant amount change or a constant percentage change? (a) A salary rising by £1500 a year; (b) a population rising by 2% a year.
2. A machine worth £12 000 loses 20% of its value each year. Find its value after 3 years.
3. A price of £40 rises by 5% each year. Write the price after $n$ years and find the first year the price exceeds £50.
4. A savings scheme pays in £100 at the start of each of 5 years and earns 6% per year. Write the total as a geometric series and evaluate it to the nearest penny.
5. A count of 8000 falls by 300 each year. When does it first fall below 5000?
6. A town of 60 000 falls by 3% each year. Find the population after 10 years to the nearest 10 people.
7. For the geometric model $u_n=ar^{n-1}$ with $r=0.9$, find $S_\infty$ when $a=40$.
8. Give one reason why a geometric model of a car's value may be unrealistic after 20 years.

```youtube
id: TwlfJNPvbIA
title: Geometric Series modelling - How to handle Investment style problems : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. (a) Constant amount: arithmetic, $d=1500$. (b) Constant percentage: geometric, $r=1.02$. (2 marks)
2. $12000\times0.8^3=12000\times0.512=6144$, so £6144. (2 marks)
3. $40\times1.05^n>50$, so $1.05^n>1.25$ and $n>\frac{\ln1.25}{\ln1.05}=4.57$. First whole number $n=5$. Check: $40\times1.05^4=48.62$ and $40\times1.05^5=51.05$. (3 marks)
4. $100\times1.06^5+100\times1.06^4+\dots+100\times1.06$. This is $a=106$, $r=1.06$, $n=5$: $S_5=106\times\frac{1.06^5-1}{0.06}=106\times5.63709=597.53$, so £597.53. (3 marks)
5. $8000-300(n-1)<5000$, so $300(n-1)>3000$ and $n-1>10$, $n>11$. Check: $n=11$ gives 5000 (not below), $n=12$ gives 4700. So the first year is $n=12$. (2 marks)
6. $60000\times0.97^{10}=60000\times0.737424=44245.4$, so 44 250 people to the nearest 10. (2 marks)
7. $\lvert r\rvert=0.9<1$, so $S_\infty=\frac{40}{1-0.9}=400$. (2 marks)
8. A 10% fall each year never reaches zero, so the model predicts a positive value for ever, and gives small fractions of a penny; in reality the car reaches a minimum scrap value, and the rate of loss usually slows. (1 mark)
