**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** N16 Limits of accuracy · **Tier:** Higher

## What you need to know

When a measurement is **rounded**, the number you are told is not the exact value. For example, if a length is "25 cm to the nearest cm", the real length could be a little under 25 cm or a little over 25 cm. The **limits of accuracy** are the smallest and largest possible true values. Together they make the **error interval**.

Think of it like a door that closes on a range: the number you are told is the middle of the range, and the limits are the two edges.

### Finding the error interval for a rounded value

For a value rounded to the nearest unit $u$:

- the **lower bound** is the stated value minus **half a unit**: $\text{value} - \dfrac{u}{2}$ (this end **is** included, $\le$);
- the **upper bound** is the stated value plus **half a unit**: $\text{value} + \dfrac{u}{2}$ (this end is **not** included, $<$).

So the error interval is

$$x - \frac{u}{2} \le \text{true value} < x + \frac{u}{2}$$

The upper end is excluded because a value exactly at the upper limit would round **up** to the next number, not to the stated value.

**Example 1: nearest whole number.** A length is $25$ cm to the nearest cm. Unit $u = 1$ cm, half unit $= 0.5$ cm.

$$25 - 0.5 = 24.5, \qquad 25 + 0.5 = 25.5$$

Error interval: $24.5 \le x < 25.5$ cm. Lower bound $24.5$ cm, upper bound $25.5$ cm.

**Example 2: one decimal place.** A mass is $4.2$ kg to the nearest $0.1$ kg. Unit $u = 0.1$ kg, half unit $= 0.05$ kg.

$$4.2 - 0.05 = 4.15, \qquad 4.2 + 0.05 = 4.25$$

Error interval: $4.15 \le m < 4.25$ kg.

**Example 3: nearest ten.** A number is $360$ to the nearest $10$. Unit $u = 10$, half unit $= 5$.

$$360 - 5 = 355, \qquad 360 + 5 = 365$$

Error interval: $355 \le x < 365$.

**Example 4: significant figures.** A number is $0.40$ to 2 significant figures. Unit $u = 0.01$, half unit $= 0.005$.

$$0.40 - 0.005 = 0.395, \qquad 0.40 + 0.005 = 0.405$$

Error interval: $0.395 \le x < 0.405$.

### Truncated values

**Truncation** means cutting off digits without rounding up. A number given as $7.6$ truncated to 1 decimal place could be $7.6$, or $7.61$, or $7.699$, but not $7.7$.

For a truncated value $a$ to unit $u$:

$$a \le x < a + u$$

So $7.6$ truncated to 1 d.p. gives $7.6 \le x < 7.7$. The lower end is the value itself, because nothing is rounded up.

### Using bounds in calculations

This is where Higher tier questions earn most marks. Always write the bounds out first.

For two positive quantities $a$ and $b$ with bounds $a_L \le a < a_U$ and $b_L \le b < b_U$:

| Operation | To get the **minimum** | To get the **maximum** |
| --- | --- | --- |
| $a + b$ | $a_L + b_L$ | $a_U + b_U$ |
| $a - b$ | $a_L - b_U$ | $a_U - b_L$ |
| $a \times b$ | $a_L \times b_L$ | $a_U \times b_U$ |
| $a \div b$ | $a_L \div b_U$ | $a_U \div b_L$ |

The rule for subtraction and division is the one students forget: for a **minimum difference** you subtract the **upper** bound of the second quantity, and for a **maximum** you subtract the **lower** bound. For a **minimum division** you divide by the **upper** bound.

**Example 5: rectangle area.** A rectangle is $10$ cm by $6$ cm, each measured to the nearest cm.

- Length bounds: $9.5 \le l < 10.5$.
- Width bounds: $5.5 \le w < 6.5$.
- Minimum area $= 9.5 \times 5.5 = 52.25\ \text{cm}^2$.
- Maximum area $= 10.5 \times 6.5 = 68.25\ \text{cm}^2$.

**Example 6: speed.** A distance of $100$ m is measured to the nearest metre, and a time of $20$ s to the nearest second. Speed $=$ distance $\div$ time.

- Distance bounds: $99.5 \le d < 100.5$.
- Time bounds: $19.5 \le t < 20.5$.
- Minimum speed $= 99.5 \div 20.5 \approx 4.85$ m/s.
- Maximum speed $= 100.5 \div 19.5 \approx 5.15$ m/s.

### Choosing the right pair of bounds

For **addition, multiplication** and similar "increasing" operations, the maximum uses the upper bounds and the minimum uses the lower bounds.

For **subtraction** and **division**, the minimum uses a low value divided by a high value (or low minus high), and the maximum uses a high value divided by a low value (or high minus low).

For a **maximum possible difference** between two rounded values, use the upper limit of the larger and the lower limit of the smaller.

**Example 7: maximum difference.** Two crowds are each $10\,200$ to the nearest $100$.

- Each crowd is at least $10\,150$ and less than $10\,250$.
- Maximum difference $= 10\,250 - 10\,150 = 100$.

## Key terms

| Term | Meaning |
| --- | --- |
| Limits of accuracy | The smallest and largest possible values of a rounded or truncated measurement |
| Lower bound | The smallest possible value; the end of the interval is included ($\le$) |
| Upper bound | The largest boundary of the interval; the end is not reached ($<$) |
| Error interval | An inequality showing every value that rounds or truncates to the given value |
| Half a unit | Half the rounding unit, added and subtracted to find the limits |
| Truncation | Cutting off digits without rounding; the lower limit is the value itself |
| Significant figures | Digits that count from the first non-zero digit; rounding to 2 s.f. uses a unit in the second digit |
| Upper and lower bounds | The method of using the limits in calculations to find a maximum or minimum |

## Worked examples

**Worked example 1 (exam style, 2 marks).** A length is $18$ cm to the nearest cm. Write down the error interval.

1. Unit $= 1$ cm, half unit $= 0.5$ cm (M1).
2. Lower bound $= 18 - 0.5 = 17.5$; upper bound $= 18 + 0.5 = 18.5$.
3. Error interval: $17.5 \le x < 18.5$ cm (A1).

**Worked example 2 (exam style, 3 marks).** A rectangle is $10$ cm by $6$ cm, each measured to the nearest cm. Work out the minimum and maximum possible area.

1. Lower bounds: $9.5$ cm and $5.5$ cm (M1).
2. Minimum area $= 9.5 \times 5.5 = 52.25\ \text{cm}^2$ (A1).
3. Upper bounds: $10.5$ cm and $6.5$ cm (M1).
4. Maximum area $= 10.5 \times 6.5 = 68.25\ \text{cm}^2$ (A1).

**Worked example 3 (exam style, 3 marks).** A car travels $100$ m, measured to the nearest metre, in $20$ s, measured to the nearest second. Work out the maximum possible speed. Give your answer to 3 significant figures.

1. Distance upper bound $= 100.5$ m (M1).
2. Time lower bound $= 19.5$ s (M1).
3. Maximum speed $= 100.5 \div 19.5 = 5.1538\ldots$ (M1).
4. Answer: $5.15$ m/s to 3 significant figures (A1).

**Worked example 4 (exam style, 2 marks).** A number $n$ is $0.40$ to 2 significant figures. Write down the error interval for $n$.

1. The 2nd significant figure is the hundredths digit, so unit $= 0.01$ and half unit $= 0.005$ (M1).
2. $0.40 - 0.005 = 0.395$ and $0.40 + 0.005 = 0.405$.
3. $0.395 \le n < 0.405$ (A1).

**Worked example 5 (exam style, 2 marks).** A value $y$ is $7.6$ truncated to 1 decimal place. Write down the error interval for $y$.

1. Truncation: the lower limit is the value itself, $7.6$ (M1).
2. The upper limit is one unit of the last place higher: $7.6 + 0.1 = 7.7$.
3. $7.6 \le y < 7.7$ (A1).

## Exam technique and mark-scheme wording

- **Command words:** "Write down the lower bound", "Write down the error interval", "Work out the maximum possible …", "Give your answer in inequality notation", "Work out the upper bound of …".
- **Always show the half unit.** Writing "$18 - 0.5$" and "$18 + 0.5$" shows the method and earns the **M1** mark. A bare wrong interval earns nothing.
- **Use $\le$ for the lower end and $<$ for the upper end** for a rounded value. Using $\le$ at both ends is a common mark-scheme penalty.
- **Read the accuracy given in the question.** "Nearest $0.1$ kg" uses unit $0.1$, half unit $0.05$. "To 2 significant figures" uses the place value of the second significant digit.
- **Write down all four bounds before calculating.** Label them (for example $l_L$, $l_U$, $w_L$, $w_U$) so the examiner can follow your method.
- **Choose the bounds for the operation.** Maximum product or sum: use upper bounds. Minimum product: use lower bounds. Maximum quotient: upper $\div$ lower. Minimum quotient: lower $\div$ upper.
- **Give the final answer to the accuracy asked for** (often 3 significant figures) and **include the correct units**.
- **For a "maximum possible difference"**, subtract the lower bound of the smaller value from the upper bound of the larger value.
- If a question asks for the **greatest possible value of $a - b$**, use $a_U - b_L$; for the **least possible value**, use $a_L - b_U$.

## Common examiner mistakes

- **Using the whole unit instead of half a unit.** For a value to the nearest $10$, add and subtract $5$, not $10$.
- **Using $\le$ at both ends.** The upper limit uses $<$, because a value at the upper limit would round up to the next number.
- **Confusing the lower bound with the rounded value.** A length of $25$ cm to the nearest cm has a lower bound of $24.5$ cm.
- **Using the wrong accuracy.** A value to 1 d.p. has unit $0.1$, so half a unit is $0.05$.
- **Forgetting that truncation works differently.** For a truncated value the lower limit is the value itself and the upper limit is one unit higher.
- **Adding bounds to get a minimum difference.** For the minimum difference, subtract the upper bound of the second value from the lower bound of the first.
- **Multiplying the wrong bounds for a minimum or maximum.** For positive values, use lower $\times$ lower for the minimum and upper $\times$ upper for the maximum.
- **Forgetting to label the interval with a variable or unit.** Write "$24.5 \le x < 25.5$ cm", not just "$24.5$ and $25.5$".

## Self-check quiz

1. A length is $32$ cm to the nearest cm. Write down the error interval.
2. A mass is $3.6$ kg to the nearest $0.1$ kg. Write down the error interval.
3. A number is $200$ to the nearest $10$. Write down the error interval.
4. A rectangle is $8$ cm by $5$ cm, each measured to the nearest cm. Work out the minimum possible area.
5. Using the same rectangle, work out the maximum possible area.
6. A number $n$ is $0.30$ to 2 significant figures. Write down the error interval for $n$.
7. A value is $7.6$ truncated to 1 decimal place. Write down the error interval.
8. Two lengths are $40$ cm and $50$ cm, each to the nearest cm. Work out the maximum possible difference between them.

```youtube
id: 38aztTAQJDs
title: Upper and Lower Bounds - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: ebMrP74boHw
title: Lower and Upper Bounds - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. Unit $= 1$ cm, half unit $= 0.5$ cm: $31.5 \le x < 32.5$ cm. (2 marks: M1 for $0.5$, A1 for interval)
2. Unit $= 0.1$ kg, half unit $= 0.05$ kg: $3.55 \le m < 3.65$ kg. (2 marks)
3. Unit $= 10$, half unit $= 5$: $195 \le x < 205$. (2 marks)
4. Lower bounds $7.5$ and $4.5$: minimum area $= 7.5 \times 4.5 = 33.75\ \text{cm}^2$. (2 marks: M1 for bounds, A1 for answer)
5. Upper bounds $8.5$ and $5.5$: maximum area $= 8.5 \times 5.5 = 46.75\ \text{cm}^2$. (2 marks)
6. Unit $= 0.01$, half unit $= 0.005$: $0.295 \le n < 0.305$. (2 marks)
7. Truncation: $7.6 \le x < 7.7$. (2 marks)
8. Maximum difference $= 50.5 - 39.5 = 11$ cm. (2 marks: M1 for $50.5 - 39.5$, A1 for $11$ cm)
