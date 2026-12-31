**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** R16 Set up, solve and interpret the answers in growth and decay problems · **Tier:** Higher

## What you need to know

### Growth and decay: the big idea

**Growth** means a quantity gets bigger by the same percentage each time. **Decay** means it gets smaller by the same percentage each time.

Examples are compound interest on savings, depreciation of a car, a population growing each year, and the number of bacteria doubling each hour.

The key idea is that each step is a **multiplier** applied to the current amount, not a fixed amount added. That is why growth gets faster and faster over time, and decay slows down but never quite reaches zero.

### Percentage multipliers

To increase by $p\%$, multiply by $1 + \dfrac{p}{100}$.

To decrease by $p\%$, multiply by $1 - \dfrac{p}{100}$.

| Change | Multiplier |
| --- | --- |
| Increase by $5\%$ | $1.05$ |
| Increase by $12\%$ | $1.12$ |
| Decrease by $15\%$ | $0.85$ |
| Decrease by $3\%$ | $0.97$ |
| Double (increase by $100\%$) | $2$ |
| Halve (decrease by $50\%$) | $0.5$ |

Think of the multiplier as "the whole amount plus the change": $100\% + 5\% = 105\% = 1.05$.

### Simple interest vs compound interest

**Simple interest** adds the same amount every year, because it is always worked out on the original amount.

**Compound interest** adds interest on the interest. Each year's interest is worked out on the new, larger balance.

Example: £1000 at $10\%$ for 3 years.

- Simple interest: $10\%$ of $1000 = £100$ each year, so total $= £1000 + 3 \times £100 = £1300$.
- Compound interest: year 1 $= £1100$; year 2 $= £1210$; year 3 $= £1331$.

Compound interest gives more because you earn interest on the interest.

### The compound interest formula

If the starting amount (principal) is $P$, the rate per period is $r\%$, and there are $n$ periods:

$$ \text{Amount after } n \text{ periods} = P\left(1 + \frac{r}{100}\right)^n $$

For **decay** (depreciation), subtract instead:

$$ \text{Amount after } n \text{ periods} = P\left(1 - \frac{r}{100}\right)^n $$

The rate and the number of periods must match. If interest is $6\%$ per year compounded monthly, use $r = 6 \div 12 = 0.5\%$ per month and $n =$ number of months.

### Working step by step

1. Write down the starting amount $P$.
2. Write the multiplier as a decimal (for example $1.04$ for a $4\%$ increase).
3. Count the number of periods $n$.
4. Raise the multiplier to the power $n$.
5. Multiply by $P$.
6. Round only at the end, and give the answer in the units asked (often money to the nearest penny).

### Growth and decay in other contexts

- **Population:** a town of 20,000 grows by $6\%$ per year. After 5 years: $20000 \times 1.06^5$.
- **Depreciation:** a car worth £12,000 loses $15\%$ of its value each year. After 3 years: $12000 \times 0.85^3$.
- **Bacteria:** a colony doubles every hour, so the multiplier is $2$ per hour.
- **Half-life:** a radioactive substance halves every given time, so the multiplier is $0.5$.
- **Cooling:** a temperature falls by a fixed percentage per minute, so the multiplier is less than $1$.

### Finding an earlier amount (reverse)

If you know the amount after growth or decay, divide by the multiplier raised to the power $n$ to go backwards.

For example, if an amount is £2500 after 3 years at $5\%$ compound interest:

$$ \text{original} = \frac{2500}{1.05^3} $$

### General iterative processes

An **iterative process** uses the answer from one step as the input to the next step, again and again. A formula written as

$$ x_{n+1} = f(x_n) $$

means "take the current value $x_n$, put it into the rule $f$, and the result is the next value $x_{n+1}$".

You start with a given value $x_0$, then work out $x_1$, then $x_2$, and so on. If the values settle towards one number, that number is a **limit**, and it is often the solution to an equation.

Iteration can be used for growth and decay too, for example a population formula $P_{n+1} = 1.08\,P_n$.

**How to do an iteration question:**

1. Write the starting value $x_0$ given in the question.
2. Substitute it into the right-hand side to find $x_1$.
3. Substitute $x_1$ to find $x_2$, and so on.
4. Write each value to the accuracy asked (often 4 decimal places) and do not round the value you put into the next step — use the calculator's answer key.
5. Stop when the values stop changing at the required accuracy, or when you reach the step the question asks for.

### Recognising a growth or decay question

Look for phrases like "increases by $r\%$ each year", "depreciates by $r\%$ per year", "compound interest", "doubles every", "halves every", "after $n$ years". If the change is a percentage of the **current** amount, it is growth or decay and you need a power.

## Key terms

| Term | Meaning |
| --- | --- |
| Growth | A quantity increasing by a multiplier greater than 1 each period |
| Decay | A quantity decreasing by a multiplier between 0 and 1 each period |
| Compound interest | Interest worked out on the original amount plus earlier interest |
| Simple interest | Interest worked out on the original amount only |
| Depreciation | A loss in value, usually by a fixed percentage each year |
| Multiplier | The decimal you multiply by for a percentage change, such as 1.04 or 0.85 |
| Principal | The original amount of money invested or borrowed |
| Appreciation | An increase in value over time |
| Iterative process | A rule applied repeatedly, using each answer as the next input |
| Limit | The value an iterative process settles towards |
| $n$ | The number of periods (years, months, hours, etc.) |

## Worked examples

**Worked example 1 (compound interest, 3 marks).** £1500 is invested at $4\%$ compound interest per year. Work out the value after 3 years. Give your answer to the nearest penny.

- Multiplier $= 1.04$, $P = 1500$, $n = 3$ (B1 for the multiplier or the power).
- Amount $= 1500 \times 1.04^3$ (M1 for $P \times \text{multiplier}^n$).
- $1.04^3 = 1.124864$, so $1500 \times 1.124864 = 1687.296$ (A1).
- The value is **£1687.30** to the nearest penny (A1, cao). Do not round the multiplier early.

**Worked example 2 (depreciation, 3 marks).** A car is bought for £12,000. It depreciates by $15\%$ each year. Work out its value after 3 years.

- Decrease by $15\%$ means multiplier $= 1 - 0.15 = 0.85$ (B1).
- Value $= 12000 \times 0.85^3$ (M1).
- $0.85^3 = 0.614125$, so $12000 \times 0.614125 = 7369.50$ (A1).
- The car is worth **£7369.50** after 3 years. (Check: it is less than the starting price, which makes sense for depreciation.)

**Worked example 3 (reverse compound interest, 3 marks).** After 3 years at $5\%$ compound interest per year, an investment is worth £2500. Work out the original amount, to the nearest pound.

- Multiplier $= 1.05$, so original $= \dfrac{2500}{1.05^3}$ (M1 for dividing by the multiplier to the power 3).
- $1.05^3 = 1.157625$.
- $2500 \div 1.157625 = 2159.59\ldots$ (A1).
- The original amount was **£2160** to the nearest pound (A1).

**Worked example 4 (iteration, 4 marks).** The equation $x^2 - x - 1 = 0$ has a solution near $1.6$. Use the iteration

$$ x_{n+1} = \sqrt{x_n + 1} $$

with $x_0 = 1.5$ to find $x_1$, $x_2$, $x_3$ and $x_4$. Give each value to 4 decimal places. What does the sequence seem to settle towards?

- $x_1 = \sqrt{1.5 + 1} = \sqrt{2.5} = 1.5811$ (M1 for substituting $x_0$).
- $x_2 = \sqrt{1.5811 + 1} = 1.6066$ (A1).
- $x_3 = \sqrt{1.6066 + 1} = 1.6145$ (A1).
- $x_4 = \sqrt{1.6145 + 1} = 1.6169$ (A1).
- The values are still changing less each time, so the sequence is settling towards about $1.618$. The changes are getting smaller, which suggests it is converging to the root of the equation.

## Exam technique and mark-scheme wording

- **Write the multiplier first.** A clear line such as "multiplier $= 1.04$" or "multiplier $= 0.85$" often earns a mark on its own and shows the examiner your method.
- **Use powers.** For repeated percentage change write "$1500 \times 1.04^3$" rather than doing it year by year, unless the question asks for year-by-year values. The power saves time and is less likely to go wrong.
- **Do not round too early.** Keep the full value in the calculator (use the ANS key) and round only the final answer. If a question says "correct to the nearest penny" or "to 2 decimal places", that is when to round.
- **Match the period.** "per year" with "years", "per month" with "months". If the rate is annual but compounding is monthly, divide the rate by 12 and use months for $n$.
- **"Show that" questions.** Show the formula or the multiplication with the numbers substituted. Do not just write the answer.
- **Iteration answers.** Give each iterate to the required accuracy (usually 4 decimal places) and use the unrounded calculator value in the next step. Write $x_1 = \ldots$, $x_2 = \ldots$ in order.
- **Interpret the answer.** If the question asks "what does this mean?", say whether it is growth or decay and give the units or context. For example "the car has lost about £4630 of its value".
- **Check with sense.** Growth should make the answer bigger than the starting amount; decay should make it smaller. If not, you probably used the wrong multiplier or the wrong power.
- **Reverse questions** (finding the original) need division by the multiplier to the power $n$, not multiplication. Say so in your working.

## Common examiner mistakes

- **Using simple interest instead of compound.** Adding the same amount each year ignores interest on interest. Use a power, not repeated addition.
- **Forgetting to add 1 to the decimal rate.** A $4\%$ increase is $1.04$, not $0.04$. A $4\%$ decrease is $0.96$, not $1.04$.
- **Using the wrong multiplier for decay.** A $15\%$ decrease uses $0.85$. Do not use $1.15$ or $0.15$.
- **Rounding the multiplier or the balance each year.** This changes the final answer. Keep full values until the end.
- **Wrong number of periods.** Count carefully: after 5 years is $n = 5$. If the rate is monthly and the time is in years, convert the years to months.
- **Using an annual rate with monthly periods without dividing it.** Divide the annual rate by 12 when compounding monthly.
- **Iteration: feeding the wrong value in.** $x_1$ must come from $x_0$, $x_2$ from $x_1$. Do not put $x_0$ in again.
- **Iteration: rounding before the next step.** Use the full calculator value, not the rounded answer on the page, or the later values drift.
- **Reverse compound: multiplying when you should divide.** To find the original amount, divide by the multiplier raised to the power $n$.
- **No units or no interpretation.** If the question is about money, give the answer in pounds; if it asks what the value means, say whether it is an increase or decrease.

## Self-check quiz

1. Write the multiplier for a $7\%$ increase and for a $7\%$ decrease.
2. £800 is invested at $3\%$ compound interest per year. Work out the value after 4 years, to the nearest penny.
3. A laptop costs £900. Its value falls by $20\%$ each year. Work out its value after 2 years.
4. After 2 years at $6\%$ compound interest per year, an investment is worth £1123.60. Work out the original amount.
5. A population of 20,000 grows by $6\%$ per year. Work out the population after 5 years, to the nearest whole number.
6. Explain the difference between simple interest and compound interest.
7. Use $x_{n+1} = \sqrt{x_n + 1}$ with $x_0 = 1.5$ to find $x_1$ and $x_2$, each to 4 decimal places.
8. A car worth £12,000 depreciates by $15\%$ each year. Explain why its value is multiplied by $0.85^n$ and find its value after 3 years.

```youtube
id: JxzhTD50dQg
title: Compound Interest - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: WHZ2IiKcqeU
title: Iteration - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. Increase: $1.07$; decrease: $0.93$. (B1 each)
2. $800 \times 1.03^4 = 800 \times 1.12550881 = 900.407\ldots$, so **£900.41**. (M1 for $800 \times 1.03^4$, A1 for the answer)
3. $900 \times 0.8^2 = 900 \times 0.64 = £576$. (M1, A1)
4. Original $= 1123.60 \div 1.06^2 = 1123.60 \div 1.1236 = £1000$. (M1 for dividing, A1 for £1000)
5. $20000 \times 1.06^5 = 20000 \times 1.3382255776 = 26764.511\ldots$, so **26,765** to the nearest whole number. (M1, A1)
6. Simple interest is worked out on the original amount every year. Compound interest is worked out on the original amount plus the interest already added, so it grows faster. (2 marks)
7. $x_1 = \sqrt{1.5 + 1} = 1.5811$; $x_2 = \sqrt{1.5811 + 1} = 1.6066$. (M1 for substitution, A1, A1)
8. Each year's value is $100\% - 15\% = 85\%$ of the year before, so multiply by $0.85$ each year, giving $0.85^n$ after $n$ years. Value $= 12000 \times 0.85^3 = 12000 \times 0.614125 = £7369.50$. (B1 for the explanation, M1 for the calculation, A1 for the answer)

