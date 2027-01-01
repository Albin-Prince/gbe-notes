**Specification:** OCR A Level Mathematics A H240 — 1.04k Modelling with sequences and series (Sequences and series).

## What you need to know

**Modelling** means replacing a real situation by a mathematical rule. Sequences and series model two common patterns: a quantity that changes by the same amount each step (an AP) and a quantity that changes by the same factor each step (a GP). The skill is choosing the right model, setting up $a$ and $d$ or $r$ from the context, and saying what the model assumes.

**Analogy:** choosing a model is like choosing a tool. A fixed-rate saving plan is a staircase (AP, same rise each step); compound interest is a ramp that gets steeper (GP, same multiplier each step). Using the wrong tool gives a neat answer to the wrong question.

### 1. Choosing an arithmetic model

Use an AP when the change each step is the **same amount**:

- a salary that rises by a fixed sum each year;
- a savings account that receives the same deposit each month;
- rows of seats that increase by the same number each row.

Then $u_n = a + (n-1)d$ is the value at step $n$ and $S_n$ is the total of the first $n$ values.

### 2. Choosing a geometric model

Use a GP when the change each step is the **same factor** (a repeated percentage change):

- compound interest: multiply by $1 + \frac{\text{rate}}{100}$ each year;
- depreciation: multiply by $1 - \frac{\text{rate}}{100}$ each year;
- a quantity that halves each day: multiply by $\tfrac12$.

Then $r$ is the multiplier, $u_n = ar^{n-1}$ is the value after $n - 1$ steps, and $S_\infty = \frac{a}{1-r}$ applies only when $|r| < 1$.

### 3. Setting up a model from a word problem

1. Write down what is constant: the difference (AP) or the ratio (GP). Look for words like "each year by £1200" (AP) or "by 15% each year" (GP).
2. Identify $a$: the value at the start, or the first payment.
3. Decide whether the question asks for one value ($u_n$) or a total ($S_n$), and whether the first term is in the total.
4. Check "at the start" versus "at the end" of a period. A payment at the end of each year means the total after $n$ years is the sum of $n$ payments, with no interest on the last one.
5. Solve, then interpret the answer in context: money to 2 decimal places or the nearest penny, whole numbers of years or terms.

### 4. Interest, savings and depreciation

For an amount $P$ with annual rate $p\%$:

$$r = 1 + \frac{p}{100} \text{ (growth)}, \qquad r = 1 - \frac{p}{100} \text{ (decay)}.$$

1. Write the amount after $n$ years as $u_n = P r^{\,n-1}$ if year 1 is the starting amount; often it is simpler to write $A_n = P r^{\,n}$ for $n$ full years after the start.
2. For a sum of yearly amounts, add them with $S_n$.
3. For "how long until", solve an inequality using logarithms and round to whole years.

### 5. Criticising a model

A model is only as good as its assumptions. Always name them:

- the rate stays constant every year (real interest rates and prices change);
- the same amount is paid every period (wages and deposits change);
- no tax, fees or inflation are included;
- a GP model of depreciation may fall below a realistic second-hand value;
- the model is discrete: change happens once a year, not continuously.

## Key terms

| Term | Meaning |
| --- | --- |
| Model | A mathematical rule that represents a real situation |
| Arithmetic model | Uses an AP: constant change in amount each step |
| Geometric model | Uses a GP: constant multiplier each step |
| Compound interest | Interest added to the balance so later interest earns interest |
| Depreciation | Loss in value by a fixed percentage each year |
| Appreciation | Rise in value by a fixed percentage each year |
| Growth factor (multiplier) | $r = 1 + p/100$ for a percentage increase |
| Decay factor (multiplier) | $r = 1 - p/100$ for a percentage decrease |
| Assumption | A simplification taken to be true in the model |
| Interpretation | Explaining the mathematical answer in the real context |

## Worked examples

### Example 1: arithmetic model (3 marks)

A salary starts at £24,000 and rises by £1,200 each year. Find the total earned over the first 10 years.

1. This is an AP with $a = 24000$, $d = 1200$, $n = 10$. (M1)
2. $S_{10} = \dfrac{10}{2}\bigl(2(24000) + 9(1200)\bigr) = 5(48000 + 10800)$. (M1)
3. $= 5 \times 58800 = £294\,000$. (A1)

### Example 2: depreciation (2 marks)

A car worth £18,000 loses 15% of its value each year. Find its value after 5 years, to the nearest penny.

1. $r = 1 - 0.15 = 0.85$ and the value after $n$ years is $18000 \times 0.85^n$. (M1)
2. Value $= 18000 \times 0.85^5 = 18000 \times 0.443705\ldots = £7\,986.70$. (A1)

### Example 3: compound interest total (3 marks)

£2,000 is invested at 4% compound interest per year. Find the total interest earned after 10 years.

1. $A = 2000 \times 1.04^{10}$. (M1)
2. $1.04^{10} = 1.480244\ldots$, so $A = £2\,960.49$. (M1)
3. Interest $= 2960.49 - 2000 = £960.49$. (A1)

### Example 4: when does a total pass a target? (4 marks)

A saver puts £500 into an account at the end of each year. The account pays no interest. How many years until the total saved exceeds £6,000?

1. This is an AP with $a = 500$, $d = 0$, so $S_n = 500n$. (M1)
2. $500n > 6000 \Rightarrow n > 12$. (M1)
3. So $n = 13$ years. (A1) The saver then has $13 \times 500 = £6\,500$. (1 mark)

## Exam technique and mark-scheme wording

- State the model type and the values of $a$ and $d$ (or $r$) with units: "AP with $a = 24000$, $d = 1200$" earns the method mark.
- Watch "at the start" and "at the end": for payments at the end of each year, the first payment happens after one year, so the first term is the first payment itself, not the starting balance.
- Give money to 2 decimal places (or nearest penny) and answer "how many years" with a whole number, checked in the inequality.
- For "compare the models" or "criticise the model", give one assumption and explain why it may fail in context. A bare "it is not accurate" earns no mark.
- Interpret: finish with a sentence in the context, e.g. "the car is worth about £7,987 after 5 years".
- Round only at the end. Keep full calculator values during the working.

## Common examiner mistakes

1. Using an AP for a percentage change. Correct: repeated percentage change is a GP with $r = 1 \pm p/100$.
2. Using $p\%$ as the ratio, e.g. $r = 15$ for 15% depreciation. Correct: $r = 0.85$.
3. Counting one term too many or too few because of start/end timing. Correct: match $n = 1$ to the first payment or first year explicitly.
4. Rounding intermediate values, losing pence or pounds. Correct: keep the full value and round once at the end.
5. Giving a fractional number of years. Correct: "how many years" needs a whole number; check the inequality.
6. Forgetting to subtract the original amount when asked for interest. Correct: interest $= A - P$.
7. Using $S_\infty$ to model a total that grows without limit (e.g. increasing deposits). Correct: the series diverges; use $S_n$.

## Self-check quiz

1. A gym charges £25 in month 1, then £3 more each month. What is the charge in month 12, and the total over 12 months?
2. £1,500 is invested at 3% compound interest. Find its value after 8 years to the nearest penny.
3. A machine worth £12,000 depreciates by 20% per year. When is it first worth less than £5,000?
4. Explain why a GP model of depreciation may stop being realistic after many years.
5. A savings plan pays in £200 at the end of each year at 0% interest. How many years until the total reaches £2,000?
6. The population of a town grows by 2.5% each year from 40,000. Write the population after $n$ years.

```youtube
id: TwlfJNPvbIA
title: Geometric Series modelling - How to handle Investment style problems : ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. AP with $a = 25$, $d = 3$: $u_{12} = 25 + 11(3) = £58$; $S_{12} = 6(50 + 33) = £498$. (3 marks)
2. $1500 \times 1.03^8 = 1500 \times 1.266770\ldots = £1\,900.16$. (2 marks)
3. $12000 \times 0.8^n < 5000 \Rightarrow 0.8^n < \tfrac{5}{12} \Rightarrow n > \frac{\ln(5/12)}{\ln 0.8} \approx 3.97$, so $n = 4$ years (worth $12000 \times 0.8^4 = £4\,915.20$). (3 marks)
4. Real depreciation slows as the value gets low: a car or machine keeps a scrap or resale value, so the GP model (which falls towards zero) overestimates the loss. (1 mark)
5. $200n \ge 2000 \Rightarrow n = 10$ years. (2 marks)
6. $P_n = 40000 \times 1.025^{\,n-1}$ if $n = 1$ is the starting year, or $40000 \times 1.025^n$ after $n$ years of growth. (2 marks)
