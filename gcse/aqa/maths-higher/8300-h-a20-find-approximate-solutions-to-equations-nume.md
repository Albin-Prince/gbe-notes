**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A20 Find approximate solutions to equations numerically using iteration · **Tier:** Higher

## What you need to know

Some equations cannot be solved by factorising or by the quadratic formula. For example, the equation

$$x^3 - x - 1 = 0$$

has no neat exact answer you can write down. We can still find a **decimal answer** that is correct to a certain number of decimal places. The method is called **iteration**.

### The idea in plain words

Imagine you are trying to guess a number that solves an equation. You make a guess, put it through a rule, and the rule gives you a better guess. You feed that new guess through the same rule again, and again. Each answer gets closer to the true solution. When the answers stop changing (to the accuracy you need), you have your approximate solution.

An **iterative formula** is that rule. It tells you how to get the next value from the current value. It is often written as $x_{n+1} = \ldots$ where the right-hand side uses $x_n$.

### Turning an equation into an iteration formula

The aim is to rearrange the equation into the form

$$x = \text{something involving } x$$

Then you can use that "something" as the rule. For example:

- $x^2 - x - 1 = 0 \;\Rightarrow\; x^2 = x + 1 \;\Rightarrow\; x = 1 + \dfrac{1}{x}$, so $x_{n+1} = 1 + \dfrac{1}{x_n}$.
- $x^3 - 3x - 1 = 0 \;\Rightarrow\; x^3 = 3x + 1 \;\Rightarrow\; x = \sqrt[3]{3x + 1}$, so $x_{n+1} = \sqrt[3]{3x_n + 1}$.

There can be more than one way to rearrange the same equation. In an exam question you are normally **given** the iteration formula and a starting value $x_0$. Use the one they give you.

### Carrying out an iteration step by step

1. Write down the starting value $x_0$.
2. Substitute $x_0$ into the right-hand side of the formula. This gives $x_1$.
3. Substitute $x_1$ into the formula. This gives $x_2$. Keep going.
4. Write each answer to at least **one more decimal place than the question asks for** (for example 4 or 5 decimal places when the answer is needed to 2 decimal places). Do not round early: the next calculation uses the value you wrote down.
5. Stop when the values **settle** (two values in a row round to the same answer at the required accuracy).
6. Round only your final answer, and give it in the form asked for.

On a calculator, use the **ANS** key or store the value in a memory key so you do not have to type it in each time. Type the formula once, then press equals repeatedly.

### Checking where a root lies (change of sign)

A **root** of $f(x) = 0$ is a value of $x$ that makes the equation true. If $f(a)$ and $f(b)$ have **opposite signs** (one positive and one negative), and $f(x)$ is continuous, then there is a root between $a$ and $b$.

For example, for $f(x) = x^3 + 2x - 5$:

- $f(1) = 1 + 2 - 5 = -2$ (negative)
- $f(2) = 8 + 4 - 5 = 7$ (positive)

The sign changes from negative to positive, so a root lies between 1 and 2. This also helps you choose a starting value for an iteration.

### When an iteration will not settle

Sometimes an iteration formula does not work for a chosen start value. The values may grow bigger and bigger, or jump around instead of settling. We say the iteration **diverges**. If that happens, the rearrangement is not suitable for that root, and a different rearrangement or a different starting value is needed. If the values get closer and closer to one number, we say the iteration **converges** to that number.

### Using the iteration to answer the question

A typical exam question says: "Use the iteration $x_{n+1} = \ldots$ with $x_0 = \ldots$ to find a solution of the equation correct to 2 decimal places. Give your answer to 2 decimal places." You are expected to show a table or list of values $x_1, x_2, x_3, \ldots$ and then state the settled value.

## Key terms

| Term | Meaning |
| --- | --- |
| Iteration | Repeating a calculation over and over, using each answer as the input for the next |
| Iterative formula | A rule in the form $x_{n+1} = \ldots$ that gives the next value from the current value |
| $x_0$ | The starting value for an iteration |
| Converge | When the values from an iteration settle towards one number |
| Diverge | When the values from an iteration grow or do not settle to one number |
| Root | A value of $x$ that makes $f(x) = 0$ true |
| Approximate solution | A decimal answer that is close enough to the true solution, rounded to the accuracy asked for |
| Change of sign | When $f(a)$ and $f(b)$ have opposite signs, showing a root lies between $a$ and $b$ |
| Decimal places (dp) | The number of digits after the decimal point |
| Significant figures | The number of meaningful digits in a value, counted from the first non-zero digit |

## Worked examples

**Worked example 1 (3 marks).** The equation $x^2 - x - 1 = 0$ has a solution near 1.6. Use the iteration $x_{n+1} = 1 + \dfrac{1}{x_n}$ with $x_0 = 1$ to find a solution correct to 3 decimal places. Show all your working.

| Step | Working | Value |
| --- | --- | --- |
| $x_1$ | $1 + 1 \div 1$ | $2$ |
| $x_2$ | $1 + 1 \div 2$ | $1.5$ |
| $x_3$ | $1 + 1 \div 1.5$ | $1.666667$ |
| $x_4$ | $1 + 1 \div 1.666667$ | $1.6$ |
| $x_5$ | $1 + 1 \div 1.6$ | $1.625$ |
| $x_6$ | $1 + 1 \div 1.625$ | $1.615385$ |
| $x_7$ | $1 + 1 \div 1.615385$ | $1.619048$ |
| $x_8$ | $1 + 1 \div 1.619048$ | $1.617647$ |
| $x_9$ | $1 + 1 \div 1.617647$ | $1.618182$ |
| $x_{10}$ | $1 + 1 \div 1.618182$ | $1.617978$ |
| $x_{11}$ | $1 + 1 \div 1.617978$ | $1.618056$ |
| $x_{12}$ | $1 + 1 \div 1.618056$ | $1.618026$ |

The values settle at $x = 1.618$ to 3 decimal places.

**Mark scheme points:** M1 for substituting $x_0$ into the iteration (the first value $x_1 = 2$ seen); A1 for correct iterates that settle; A1 for the final answer 1.618 (accept a value between 1.6175 and 1.6185).

**Worked example 2 (4 marks).** Use the iteration $x_{n+1} = \sqrt[3]{3x_n + 1}$ with $x_0 = 1$ to find a root of $x^3 - 3x - 1 = 0$ correct to 2 decimal places.

- $x_1 = \sqrt[3]{3(1) + 1} = \sqrt[3]{4} = 1.587401$
- $x_2 = \sqrt[3]{3(1.587401) + 1} = 1.792790$
- $x_3 = 1.854542$, $x_4 = 1.872325$, $x_5 = 1.877384$
- $x_6 = 1.878819$, $x_7 = 1.879225$, $x_8 = 1.879340$, $x_9 = 1.879372$, $x_{10} = 1.879382$

The values settle at $1.879\ldots$, so the root is **1.88** to 2 decimal places.

**Mark scheme points:** M1 for using the formula with $x_0 = 1$; A1 for a correct iterate; A1 for continuing until the values settle; A1 for 1.88 (accept 1.88 or a value between 1.875 and 1.885).

**Worked example 3 (3 marks).** $f(x) = x^3 + 2x - 5$. Show that $f(x) = 0$ has a root between 1 and 2. Then use the iteration $x_{n+1} = \sqrt[3]{5 - 2x_n}$ with $x_0 = 1$ to find the root correct to 2 decimal places.

- $f(1) = 1^3 + 2(1) - 5 = -2$ (negative)
- $f(2) = 2^3 + 2(2) - 5 = 7$ (positive)

There is a change of sign and $f(x)$ is continuous, so a root lies between 1 and 2.

- $x_1 = \sqrt[3]{5 - 2(1)} = \sqrt[3]{3} = 1.442250$
- $x_2 = 1.283722$, $x_3 = 1.344893$, $x_4 = 1.321957$, $x_5 = 1.330649$
- $x_6 = 1.327369$, $x_7 = 1.328609$, $x_8 = 1.328140$, $x_9 = 1.328317$

The values settle at about 1.328, so the root is **1.33** to 2 decimal places.

**Mark scheme points:** M1 for calculating $f(1)$ and $f(2)$; A1 for a correct conclusion from the change of sign (root lies between 1 and 2); M1 for substituting into the iteration; A1 for the final answer 1.33.

**Worked example 4 (2 marks).** A student tries to solve $x^2 - x - 2 = 0$ using the iteration $x_{n+1} = x_n^2 - 2$ with $x_0 = 3$. The first two values are $x_1 = 7$ and $x_2 = 47$. Explain why this iteration is not suitable.

The values are getting bigger and bigger (they are diverging) instead of settling down towards a root. So the iteration will not give the approximate solution, and a different rearrangement is needed. (The equation can instead be rearranged as $x_{n+1} = 1 + \dfrac{2}{x_n}$.)

## Exam technique and mark-scheme wording

- Iteration questions are almost always on a **calculator paper** and are usually worth **2 to 5 marks**.
- Typical wording: "Use the iteration $x_{n+1} = \ldots$ with $x_0 = \ldots$ to find a solution of the equation correct to 2 decimal places. Give your answer to 2 decimal places." or "Show that $f(x) = 0$ has a root between $a$ and $b$."
- **Show every substitution.** Write the values in a list or table. Usually there is a method mark (M1) for substituting the starting value, then accuracy marks (A1) for correct values and for the final rounded answer.
- Write values to **more decimal places than you need** (at least one or two extra). Round only at the very end. If you round early, every later value is slightly wrong and you can lose marks.
- Keep going until **two successive values round to the same answer** at the accuracy asked for (or until the question tells you to stop). For example, for 2 decimal places stop when two values in a row round to the same 2 dp.
- For a **change of sign** question, write both function values with their signs and then state: "There is a change of sign, so a root lies between $a$ and $b$." The conclusion is the reason mark. Just writing the two values without a conclusion may not earn full marks.
- For a **"show that the equation has a root between..."** question, you must substitute both values and show that one answer is positive and the other is negative.
- For a **"why is the iteration not suitable?"** question, say the values do not settle (they diverge / keep growing / move away from a root).
- If the question says "Give your answer to 2 decimal places" or "to 3 significant figures", do exactly that in the final line.
- Always check the iteration formula is written exactly as given, with the subscripts right: $x_{n+1}$ means the **next** value, $x_n$ means the **current** value.

## Common examiner mistakes

- **Rounding too early.** Rounding a midway value (for example to 2 dp) makes the next answer wrong. Keep 4 or 5 decimal places until the final line.
- **Writing too few decimal places while working.** If you write only 2 dp at each step, the iteration can settle on the wrong value. Write enough digits to do the next calculation accurately.
- **Using the old value in the wrong place.** In $x_{n+1} = \ldots$, you must substitute the **most recent** value of $x_n$ each time.
- **Stopping after one or two steps.** One substitution does not show the values have settled. Show several iterations until they settle.
- **Not showing working.** Just writing the final answer earns 0 or 1 mark. Write out the iterations so the method marks can be awarded.
- **Forgetting the conclusion for change of sign.** "f(1) = -2 and f(2) = 7" is not a full answer. You must say the signs are different / there is a change of sign, so a root lies between 1 and 2.
- **Thinking the iteration has failed when the values jump around.** That means the formula is not suitable for that root (it diverges). Say that it diverges, and do not give a settled value that is not there.
- **Using the wrong root symbol or operation.** For example, using a square root instead of a cube root, or forgetting to cube, changes every value. Check the formula carefully.
- **Rounding the final answer too much or not enough.** Answer to the accuracy asked for (2 dp, 3 dp, 3 sf) and include the required form.

## Self-check quiz

1. An iteration is $x_{n+1} = 1 + \dfrac{1}{x_n}$ with $x_0 = 1$. Work out $x_1$, $x_2$ and $x_3$, giving each to 4 decimal places.
2. Use $x_{n+1} = \sqrt[3]{3x_n + 1}$ with $x_0 = 1.5$ to find a solution of $x^3 - 3x - 1 = 0$ correct to 2 decimal places.
3. $f(x) = x^3 - 2x - 5$. Work out $f(2)$ and $f(3)$. Show that $f(x) = 0$ has a root between 2 and 3.
4. The iteration $x_{n+1} = x_n^2 - 2$ starts with $x_0 = 3$. Work out $x_1$ and $x_2$, then explain why this iteration is not suitable for finding a root of $x^2 - x - 2 = 0$.
5. State what is meant by "the iteration converges".
6. Use $x_{n+1} = \dfrac{x_n + 2}{x_n + 1}$ with $x_0 = 2$ to find a solution of $x^2 = 2$ correct to 3 decimal places.
7. A root of $x^3 - x - 1 = 0$ lies between 1 and 2. Use $x_{n+1} = \sqrt[3]{x_n + 1}$ with $x_0 = 1$ to find the root correct to 2 decimal places.
8. The equation $x^3 + 2x - 5 = 0$ has a root between 1 and 2. Explain how you know this from the values of $f(x) = x^3 + 2x - 5$.

```youtube
id: WHZ2IiKcqeU
title: Iteration - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $x_1 = 2.0000$, $x_2 = 1.5000$, $x_3 = 1.6667$. (M1 for substituting $x_0$; A1 for each correct value.)
2. $x_1 = 1.765174$, $x_2 = 1.846477$, $x_3 = 1.870022$, $x_4 = 1.876731$, $x_5 = 1.878633$, $x_6 = 1.879172$, $x_7 = 1.879325$. The values settle at 1.88 to 2 dp.
3. $f(2) = 8 - 4 - 5 = -1$ (negative); $f(3) = 27 - 6 - 5 = 16$ (positive). There is a change of sign, so a root lies between 2 and 3.
4. $x_1 = 3^2 - 2 = 7$; $x_2 = 7^2 - 2 = 47$. The values are growing quickly (diverging), not settling towards a root, so the iteration is not suitable.
5. The values from the iteration get closer and closer to one number (the root) as you keep going.
6. $x_1 = 1.333333$, $x_2 = 1.428571$, $x_3 = 1.411765$, $x_4 = 1.414634$, $x_5 = 1.414141$, $x_6 = 1.414226$, $x_7 = 1.414211$. The values settle at $1.414$ to 3 dp (this is $\sqrt{2}$).
7. $x_1 = 1.259921$, $x_2 = 1.312294$, $x_3 = 1.322354$, $x_4 = 1.324269$, $x_5 = 1.324633$, $x_6 = 1.324702$, $x_7 = 1.324715$, $x_8 = 1.324717$. The root is $1.32$ to 2 dp (accept 1.32–1.33 boundary values).
8. $f(1) = 1 + 2 - 5 = -2$ and $f(2) = 8 + 4 - 5 = 7$. One value is negative and the other is positive (a change of sign), and $f(x)$ is continuous, so a root lies between 1 and 2.
