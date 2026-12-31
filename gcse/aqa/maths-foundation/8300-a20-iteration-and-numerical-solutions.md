**Specification:** AQA GCSE Mathematics 8300 (Foundation tier) · **Sub-point:** A20 Iteration and numerical solutions · **Tier:** Foundation

> **Higher tier only.** In the AQA 8300 specification, A20 (iteration) is Higher tier content only. Foundation tier students are **not** assessed on this sub-point. It is included here for reference so the Foundation course list is complete; do not spend Foundation revision time on it.

## What you need to know

Some equations cannot be solved by factorising or by a simple formula. **Iteration** is a numerical method that finds an approximate solution by repeating a calculation again and again, getting closer to the answer each time.

### Rearranging to an iterative formula

An iterative formula gives the next value of $x$ in terms of the current value. We write $x_{n+1}$ for the next value and $x_n$ for the current value (this is called **suffix notation**):

$$x_{n+1} = f(x_n)$$

A question usually says "show that the equation $x^2 + x - 5 = 0$ can be written as $x_{n+1} = \sqrt{5 - x_n}$". You get there by rearranging the equation:

- $x^2 + x - 5 = 0$
- $x^2 = 5 - x$
- $x = \sqrt{5 - x}$ (taking the positive square root)

Replacing $x$ on the left with $x_{n+1}$ and $x$ on the right with $x_n$ gives $x_{n+1} = \sqrt{5 - x_n}$.

### Using the formula

Start with a given value, often called $x_0$. Put it into the formula to get $x_1$. Then put $x_1$ back in to get $x_2$, and so on. Use the **ANS** button on a calculator to repeat quickly: type the starting value, press $=$, then type the formula using ANS and press $=$ again and again.

For $x_{n+1} = \sqrt{5 - x_n}$ with $x_0 = 1$:

$$x_1 = \sqrt{5 - 1} = 2$$
$$x_2 = \sqrt{5 - 2} = \sqrt{3} \approx 1.732$$
$$x_3 = \sqrt{5 - 1.732} \approx 1.808$$
$$x_4 \approx 1.787$$

The values are settling down towards about $1.79$. Keep repeating until the value stays the same to the accuracy asked for.

### Checking a solution lies between two values

If $f(a)$ and $f(b)$ have **opposite signs**, the graph of $y = f(x)$ must cross the $x$-axis between $x = a$ and $x = b$. For example, for $f(x) = x^2 + x - 5$: $f(1) = 1 + 1 - 5 = -3$ (negative) and $f(2) = 4 + 2 - 5 = 1$ (positive). There is a change of sign, so a root lies between $1$ and $2$.

### How accurate is the answer?

Iteration gives an **approximate** solution. Give each iterate to the accuracy asked for (for example 3 decimal places) and do not round too early, because rounding changes the next value.

## Key terms

| Term | Meaning |
| --- | --- |
| Iteration | Repeating a calculation to get closer to a solution |
| Iterative formula | A rule that gives the next value from the current value, e.g. $x_{n+1} = f(x_n)$ |
| Suffix notation | Writing $x_n$ for the $n$th value and $x_{n+1}$ for the next value |
| Root | A solution of an equation |
| Approximate solution | A value close to the exact answer, found numerically |
| Change of sign | When $f(a)$ and $f(b)$ have opposite signs, so a root lies between $a$ and $b$ |
| Converge | When the iterates settle towards a fixed value |
| ANS button | Calculator button that repeats the last answer |
| $x_0$ | The starting value for an iteration |
| Rearrange | Make $x$ the subject of the equation |

## Worked examples

**Worked example 1 (2 marks).** Show that $x^2 + 2x - 4 = 0$ can be written as $x_{n+1} = \sqrt{4 - 2x_n}$ (taking the positive root).

Rearrange: $x^2 = 4 - 2x$ ($M1$).
Take the positive square root: $x = \sqrt{4 - 2x}$.
Write with suffix notation: $x_{n+1} = \sqrt{4 - 2x_n}$ ($A1$).

**Worked example 2 (2 marks).** Using $x_{n+1} = \sqrt{4 - 2x_n}$ with $x_0 = 1$, find $x_1$ and $x_2$, each to 3 decimal places.

$x_1 = \sqrt{4 - 2(1)} = \sqrt{2} \approx 1.414$ ($M1$).
$x_2 = \sqrt{4 - 2(1.414)} = \sqrt{1.172} \approx 1.083$ ($A1$).

**Worked example 3 (2 marks).** Show that $x^3 - x - 2 = 0$ has a root between $1$ and $2$.

$f(1) = 1^3 - 1 - 2 = -2$, which is negative ($M1$).
$f(2) = 2^3 - 2 - 2 = 4$, which is positive.
There is a change of sign, so a root lies between $1$ and $2$ ($A1$).

**Worked example 4 (3 marks).** Using $x_{n+1} = \sqrt{5 - x_n}$ with $x_0 = 2$, find $x_1$, $x_2$ and $x_3$ to 3 decimal places.

$x_1 = \sqrt{5 - 2} = \sqrt{3} \approx 1.732$ ($M1$).
$x_2 = \sqrt{5 - 1.732} = \sqrt{3.268} \approx 1.808$ ($M1$).
$x_3 = \sqrt{5 - 1.808} = \sqrt{3.192} \approx 1.787$ ($A1$).

The values are settling towards about $1.79$.

## Exam technique and mark-scheme wording

- **Command words:** "Show that ... can be written as ..." means rearrange algebraically and write out the steps. "Use the formula with $x_0 = \ldots$" means substitute and repeat. "Show that a root lies between ..." means substitute both values and show a change of sign.
- **Write the iterates in a list** with the subscript, e.g. $x_1 = 1.732$, $x_2 = 1.808$, so the marker can see each step.
- **Keep full accuracy on the calculator** and round only when writing the final answer. Using a rounded value too early changes the next iterate.
- **Always start with the given value** ($x_0$ or $x_1$). Do not choose your own starting value unless the question allows it.
- **Marks:** $M1$ for a correct rearrangement or substitution; $A1$ for the correct values. If the question says "to 3 decimal places", the final mark requires that accuracy.
- **Use ANS** on the calculator to avoid copying errors: press ANS once to use the previous answer.

## Common examiner mistakes

- **Rearranging the equation wrongly.** For $x^2 + 2x - 4 = 0$, taking the positive square root gives $x = \sqrt{4 - 2x}$, not $\sqrt{4 + 2x}$. Correct version: move $2x$ to the other side and change its sign.
- **Rounding each iterate too early.** Using $1.414$ instead of a more precise value can change the next iterate. Correct version: keep the full value in the calculator and round only at the end.
- **Not showing the rearrangement** for "show that" questions. The marks are for the algebra steps, not just the final formula.
- **Forgetting a change of sign statement.** For "show the root lies between $1$ and $2$", write both values and say they have opposite signs. Correct version: "$f(1) = -2 < 0$ and $f(2) = 4 > 0$, so there is a change of sign."
- **Copying the formula wrongly into the calculator.** Check that you replace every $x$ and include $\sqrt{\phantom{x}}$ or brackets as needed.
- **Claiming the exact answer.** Iteration gives an approximate value. Correct version: write "approximately $1.787$" or use the $\approx$ sign.

## Self-check quiz

1. Show that $x^2 + x - 3 = 0$ can be written as $x_{n+1} = \sqrt{3 - x_n}$.
2. Using $x_{n+1} = \sqrt{3 - x_n}$ with $x_0 = 1$, find $x_1$ and $x_2$ to 3 decimal places.
3. Show that $f(x) = x^2 + 3x - 2$ has a root between $0$ and $1$.
4. Using $x_{n+1} = \sqrt{4 - x_n}$ with $x_0 = 2$, find $x_1$, $x_2$ and $x_3$ to 3 decimal places.
5. Explain why a change of sign shows a root lies between two values.
6. Show that $x^3 + x - 6 = 0$ can be written as $x_{n+1} = \sqrt[3]{6 - x_n}$.
7. Using $x_{n+1} = \sqrt[3]{6 - x_n}$ with $x_0 = 1$, find $x_1$ and $x_2$ to 3 decimal places.
8. State one reason why the answer from iteration is only approximate.

```youtube
id: WHZ2IiKcqeU
title: Iteration - GCSE Higher Maths
channel: 1st Class Maths
```

```youtube
id: eWP15jyatIo
title: Iteration - Corbettmaths
channel: corbettmaths
```

## Self-check answers

1. $x^2 = 3 - x$, take the positive square root: $x = \sqrt{3 - x}$, so $x_{n+1} = \sqrt{3 - x_n}$. ($M1$ rearrangement; $A1$)
2. $x_1 = \sqrt{3 - 1} = \sqrt{2} \approx 1.414$; $x_2 = \sqrt{3 - 1.414} \approx \sqrt{1.586} \approx 1.259$. ($M1$; $A1$)
3. $f(0) = 0 + 0 - 2 = -2 < 0$ and $f(1) = 1 + 3 - 2 = 2 > 0$. Opposite signs, so a root lies between $0$ and $1$. ($M1$ both values; $A1$ change of sign)
4. $x_1 = \sqrt{4 - 2} = \sqrt{2} \approx 1.414$; $x_2 = \sqrt{4 - 1.414} \approx \sqrt{2.586} \approx 1.608$; $x_3 = \sqrt{4 - 1.608} \approx \sqrt{2.392} \approx 1.546$. ($M1$; $M1$; $A1$)
5. If $f(a)$ and $f(b)$ have opposite signs, the continuous graph must cross the $x$-axis (where $f(x) = 0$) between $a$ and $b$, so there is a root there. ($B1$)
6. $x^3 = 6 - x$ ($M1$), take the cube root: $x = \sqrt[3]{6 - x}$, so $x_{n+1} = \sqrt[3]{6 - x_n}$ ($A1$).
7. $x_1 = \sqrt[3]{6 - 1} = \sqrt[3]{5} \approx 1.710$; $x_2 = \sqrt[3]{6 - 1.710} = \sqrt[3]{4.290} \approx 1.625$. ($M1$; $A1$)
8. Each step rounds the value (or the formula can only be evaluated numerically), so the iterates get close to the root but do not give the exact value. ($B1$)
