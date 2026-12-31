**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** R16 Growth and decay, including compound interest · **Tier:** Foundation

## What you need to know

Many real-life quantities grow or shrink by the same percentage each year: savings earning interest, a population increasing, a car losing value. When the change is a fixed **percentage** of the current amount, the change repeats on the new amount each time. This is called **growth** (when it increases) or **decay** (when it decreases).

The key tool is the **multiplier**. Instead of adding or subtracting a percentage each year, you multiply by a single number.

### Multipliers

To increase an amount by $r\%$, multiply by $1 + \dfrac{r}{100}$.

- Increase by 5%: multiplier $= 1 + 0.05 = 1.05$.
- Increase by 12%: multiplier $= 1.12$.

To decrease an amount by $r\%$, multiply by $1 - \dfrac{r}{100}$.

- Decrease by 5%: multiplier $= 1 - 0.05 = 0.95$.
- Decrease by 12%: multiplier $= 0.88$.

Think of it like this: £100 increased by 5% becomes £105, and dividing 105 by 100 gives 1.05. That number is the multiplier.

### Simple interest

With **simple interest**, the interest each year is worked out on the **original** amount only.

For £300 at 4% simple interest for 2 years:

$$I = P \times r \times t = 300 \times 0.04 \times 2 = £24$$

Total amount $= £300 + £24 = £324$.

Each year adds the same £12. Simple interest grows in a straight line.

### Compound interest

With **compound interest**, interest is added to the balance, so next year's interest is worked out on the **new** balance. You earn interest on your interest.

Use the multiplier once for each time period:

$$A = P \times (\text{multiplier})^n$$

where $P$ is the starting amount and $n$ is the number of periods.

For £300 at 4% compound interest for 2 years:

$$A = 300 \times 1.04^2 = 300 \times 1.0816 = £324.48$$

Compound interest (£324.48) is more than simple interest (£324) because you earn interest on the first year's interest.

**Example.** £2000 is invested at 3.5% compound interest for 4 years.

$$A = 2000 \times 1.035^4 = 2000 \times 1.14752\ldots = £2295.04\ (\text{to the nearest penny})$$

The interest earned is £2295.04 − £2000 = £295.04.

### Growth

The same multiplier method works for any repeated percentage increase: populations, bacteria, house prices.

**Example.** A population of 1200 increases by 6% per year for 3 years.

$$1200 \times 1.06^3 = 1200 \times 1.191016 = 1429.2192 \approx 1429$$

So the population is about 1429 after 3 years.

### Decay

For repeated percentage decrease, use a multiplier less than 1.

**Example.** A car worth £12 000 loses 15% of its value each year. Find its value after 3 years.

Multiplier $= 1 - 0.15 = 0.85$.

$$12000 \times 0.85^3 = 12000 \times 0.614125 = 7369.50$$

The car is worth £7369.50 after 3 years.

Other decay examples: radioactive substances halving, a price falling by 10% each year, or a quantity reducing by 20% each month.

### Percentages greater than 100% and fractional multipliers

- An increase of 150% gives multiplier $2.5$ (an amount grows to 2.5 times its original).
- A decrease of 100% gives multiplier $0$ (the amount becomes zero).
- A decrease of 25% gives multiplier $0.75$.

### General iterative processes (Higher tier only)

At Higher tier you may use a simple iterative rule that feeds each answer back into the formula, for example

$$u_{n+1} = 0.5u_n + 12, \qquad u_0 = 30$$

Then $u_1 = 0.5(30) + 12 = 27$, $u_2 = 0.5(27) + 12 = 25.5$, and so on. General iterative processes are Higher tier only; at Foundation you only need growth and decay, including compound interest.

## Key terms

| Term | Meaning |
| --- | --- |
| Compound interest | Interest added to the balance so later interest is earned on the new balance |
| Simple interest | Interest worked out on the original amount only |
| Multiplier | The number you multiply by to apply a percentage change, e.g. 1.05 for +5% |
| Growth | A repeated percentage increase |
| Decay | A repeated percentage decrease |
| Depreciation | Loss in value of an item over time, e.g. a car losing value each year |
| Principal | The original amount of money invested or borrowed |
| Per annum | Per year (often written "p.a.") |
| Power | The number of times the multiplier is repeated, e.g. $^3$ for 3 years |
| Iterative process (Higher only) | A rule that feeds each answer back to produce the next term |

## Worked examples

**Worked example 1 (2 marks).** Work out the value of £500 invested at 3% compound interest for 3 years.

1. Multiplier $= 1.03$. Value $= 500 \times 1.03^3$ (1 mark).
2. $500 \times 1.092727 = £546.36$ (to the nearest penny) (1 mark).

**Worked example 2 (3 marks).** A machine costs £8000. Its value falls by 20% each year. Work out its value after 2 years.

1. Multiplier $= 1 - 0.20 = 0.80$ (1 mark).
2. Value $= 8000 \times 0.80^2$ (1 mark).
3. $= 8000 \times 0.64 = £5120$ (1 mark).

**Worked example 3 (2 marks).** £400 is invested at 5% simple interest for 3 years. Work out the total interest earned.

1. Interest per year $= 400 \times 0.05 = £20$ (1 mark).
2. Total interest $= 20 \times 3 = £60$ (1 mark).

**Worked example 4 (3 marks).** A colony of bacteria has 500 bacteria. It doubles every hour. How many bacteria are there after 4 hours? Explain whether this is growth or decay.

1. Multiplier per hour $= 2$. Number $= 500 \times 2^4$ (1 mark).
2. $500 \times 16 = 8000$ bacteria (1 mark).
3. It is growth, because the number increases by the same factor each hour (1 mark).

**Worked example 5 (2 marks).** A town's population decreases by 4% per year. The population is 25 000 now. What will it be after 3 years, to the nearest whole number?

1. Multiplier $= 0.96$. Population $= 25000 \times 0.96^3$ (1 mark).
2. $25000 \times 0.884736 = 22\,118.4 \approx 22\,118$ (1 mark).

## Exam technique and mark-scheme wording

- **Command words.** "Work out the value after...", "Find the amount", "Calculate the interest" and "Explain why..." are common.
- **M and A marks.** Usually one mark for the correct multiplier and one mark for raising it to the power (or for the full expression), then one mark for the final value. Always show the multiplier and the power.
- **Use the multiplier method.** Adding on year by year can take too long and risks rounding errors. Write $P \times (\text{multiplier})^n$.
- **Rounding.** Money answers are usually rounded to the nearest penny (2 decimal places) unless the question says otherwise. Write £ with the answer.
- **Do not round too early.** Keep the full value in your calculator until the final step.
- **Simple or compound?** Read carefully: "simple interest" uses the original amount every year; "compound interest" uses the multiplier every year. "Depreciation" or "falls by x% each year" means decay.
- **"Each year" and "per annum"** mean the power equals the number of years. "Each month" means the power equals the number of months.
- **Interest vs total.** "Find the interest" asks for the increase only; "find the amount" asks for the total. Subtract the principal if you need the interest.
- **Estimate to check.** For growth, the answer should be bigger than the start. For decay, it should be smaller and should stay positive.

## Common examiner mistakes

- **Using the wrong multiplier.** A 20% decrease is $0.8$, not $0.2$ or $1.2$. Check: decreasing by 20% leaves 80%.
- **Using simple interest for a compound question.** Simple adds the same amount each year; compound multiplies by the multiplier each year.
- **Multiplying by the interest rate instead of the multiplier.** For +5% use 1.05, not 0.05.
- **Forgetting the power.** Writing $500 \times 1.03$ instead of $500 \times 1.03^3$ only counts one year.
- **Calculating the interest when the question asks for the total amount**, or the other way round. Read the question.
- **Rounding early.** Rounding £324.48 to £324 before the next step gives the wrong final value.
- **Confusing growth and decay.** If a quantity falls, the multiplier must be less than 1.
- **Forgetting units.** Write £ or "bacteria" or "people" in the final answer.

## Self-check quiz

1. Write the multiplier for a 7% increase.
2. Write the multiplier for a 15% decrease.
3. Work out the value of £400 invested at 5% compound interest for 2 years.
4. A car worth £9000 loses 10% of its value each year. What is it worth after 2 years?
5. Work out the simple interest on £600 at 4% for 3 years.
6. A population of 2000 grows by 2% per year. What is the population after 4 years, to the nearest whole number?
7. Explain the difference between simple interest and compound interest.
8. A quantity halves every hour. Is this growth or decay? Write the multiplier.

```youtube
id: JxzhTD50dQg
title: Compound Interest - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: FBCs95Co_oU
title: Compound Interest - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $1.07$. (1 mark)
2. $0.85$. (1 mark)
3. $400 \times 1.05^2 = 400 \times 1.1025 = £441$. (2 marks)
4. $9000 \times 0.9^2 = 9000 \times 0.81 = £7290$. (2 marks)
5. $600 \times 0.04 \times 3 = £72$. (2 marks)
6. $2000 \times 1.02^4 = 2000 \times 1.08243216 = 2164.86432 \approx 2165$. (2 marks)
7. Simple interest is worked out on the original amount each year. Compound interest is worked out on the changing balance, so you earn interest on interest. (2 marks)
8. Decay (repeated decrease). Multiplier $= 0.5$. (2 marks)
