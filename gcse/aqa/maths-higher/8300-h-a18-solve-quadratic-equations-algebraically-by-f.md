**Specification:** AQA GCSE Mathematics 8300 (Higher tier) · **Sub-point:** A18 Solving quadratic equations · **Tier:** Higher

## What you need to know

A **quadratic equation** is an equation where the highest power of the unknown is $2$. The standard form is

$$ax^2 + bx + c = 0 \quad (a \ne 0)$$

Examples are $x^2 - 5x + 6 = 0$, $2x^2 + 7x - 4 = 0$ and $3x^2 - 12 = 0$. The letter $a$ is the number in front of $x^2$, $b$ is the number in front of $x$, and $c$ is the constant term.

A quadratic equation can have **two solutions**, **one repeated solution**, or **no real solutions**. Solving means finding every value of $x$ that makes the equation true. On a graph of $y = ax^2 + bx + c$, the solutions are the $x$-values where the curve crosses the $x$-axis.

### Method 1: Solving by factorising

The key fact is the **zero product rule**: if two things multiply to give $0$, then at least one of them must be $0$. In symbols:

$$\text{if } AB = 0 \text{ then } A = 0 \text{ or } B = 0$$

So if an equation can be written as (bracket)(bracket) $= 0$, each bracket can be set equal to $0$ in turn.

**Step-by-step for $x^2 + bx + c = 0$ (when $a = 1$):**

1. Rearrange so that the right-hand side is $0$.
2. Find two numbers that multiply to give $c$ and add to give $b$.
3. Write the equation as $(x + \text{first})(x + \text{second}) = 0$.
4. Set each bracket equal to $0$ and solve.

Example: solve $x^2 - 5x + 6 = 0$. The two numbers that multiply to $6$ and add to $-5$ are $-2$ and $-3$. So $(x - 2)(x - 3) = 0$. Therefore $x - 2 = 0$ or $x - 3 = 0$, giving **$x = 2$ or $x = 3$**.

**When $a \ne 1$:** multiply $a$ by $c$, then find two numbers that multiply to $ac$ and add to $b$. Split the middle term and factor by grouping.

Example: solve $2x^2 + 7x + 3 = 0$. Here $ac = 2 \times 3 = 6$. The pair $6$ and $1$ multiplies to $6$ and adds to $7$.

$$2x^2 + 6x + x + 3 = 2x(x + 3) + 1(x + 3) = (2x + 1)(x + 3) = 0$$

So $x = -\dfrac{1}{2}$ or $x = -3$.

**Difference of two squares:** an expression such as $x^2 - 9$ factorises as $(x - 3)(x + 3)$. So $x^2 - 9 = 0$ gives $x = 3$ or $x = -3$, and $4x^2 - 25 = 0$ gives $(2x - 5)(2x + 5) = 0$, so $x = \dfrac{5}{2}$ or $x = -\dfrac{5}{2}$.

**Rearranging first:** many equations must be rearranged before you can factorise.

- $x^2 + 2x = 15$ becomes $x^2 + 2x - 15 = 0$, so $(x + 5)(x - 3) = 0$ and $x = -5$ or $x = 3$.
- $x^2 = 4x$ becomes $x^2 - 4x = 0$, so $x(x - 4) = 0$ and $x = 0$ or $x = 4$.

**Never divide both sides by $x$.** In $x^2 = 4x$ that would lose the solution $x = 0$. Always rearrange to $= 0$ and factorise.

### Method 2: Completing the square

**Completing the square** rewrites a quadratic in the form $(x + p)^2 + q$. The number $p$ is always half of the coefficient $b$.

$$x^2 + 6x + 2 = (x + 3)^2 - 9 + 2 = (x + 3)^2 - 7$$

To solve $(x + 3)^2 - 7 = 0$: move the $-7$ across to get $(x + 3)^2 = 7$. Then take the square root of both sides. Remember the $\pm$ sign:

$$x + 3 = \pm\sqrt{7} \quad\Rightarrow\quad x = -3 \pm \sqrt{7}$$

So $x \approx -0.35$ or $x \approx -5.65$ (to 2 decimal places).

When $a \ne 1$, first factor out $a$:

$$2x^2 + 8x + 5 = 2(x^2 + 4x) + 5 = 2\big[(x + 2)^2 - 4\big] + 5 = 2(x + 2)^2 - 3$$

### Method 3: The quadratic formula

For any quadratic equation written as $ax^2 + bx + c = 0$ with $a \ne 0$:

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

Write down $a$, $b$ and $c$ carefully, including their signs, before you substitute.

Example: solve $2x^2 - 3x - 4 = 0$. Here $a = 2$, $b = -3$, $c = -4$.

$$x = \frac{-(-3) \pm \sqrt{(-3)^2 - 4(2)(-4)}}{2(2)} = \frac{3 \pm \sqrt{9 + 32}}{4} = \frac{3 \pm \sqrt{41}}{4}$$

Since $\sqrt{41} \approx 6.403$, the solutions are $x \approx 2.35$ or $x \approx -0.85$ (to 2 decimal places).

The discriminant $b^2 - 4ac$ tells you how many solutions there are:

- $b^2 - 4ac > 0$: two different solutions;
- $b^2 - 4ac = 0$: one repeated solution;
- $b^2 - 4ac < 0$: no real solutions.

### Method 4: Approximate solutions from a graph

If the graph of $y = x^2 + 2x - 3$ is drawn, the solutions of $x^2 + 2x - 3 = 0$ are the $x$-coordinates of the points where the curve crosses the $x$-axis. Here the curve crosses at $x = -3$ and $x = 1$.

If the equation does not equal $0$, for example $x^2 + 2x = 5$, find where the graph of $y = x^2 + 2x$ crosses the line $y = 5$. Read the $x$-values of the crossing points.

### Checking your answers

Always substitute each answer back into the **original** equation. For $x^2 - 5x + 6 = 0$ with $x = 2$: $4 - 10 + 6 = 0$. ✓

## Key terms

| Term | Meaning |
| --- | --- |
| Quadratic equation | An equation where the highest power of the unknown is 2, e.g. $x^2 - 5x + 6 = 0$ |
| Standard form | Written as $ax^2 + bx + c = 0$ with $a \ne 0$ |
| Coefficient | The number in front of a letter. In $3x^2$, the coefficient is 3 |
| Factorising | Writing an expression as a product of brackets, e.g. $(x - 2)(x - 3)$ |
| Zero product rule | If $AB = 0$, then $A = 0$ or $B = 0$ |
| Difference of two squares | $a^2 - b^2 = (a - b)(a + b)$ |
| Completing the square | Rewriting $x^2 + bx + c$ in the form $(x + p)^2 + q$ |
| Quadratic formula | $x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ |
| Roots | The solutions of an equation; the $x$-values where a graph crosses the $x$-axis |
| Repeated root | When both solutions are the same and the curve just touches the $x$-axis |
| Discriminant | The value $b^2 - 4ac$, which tells you how many solutions there are |

## Worked examples

**Worked example 1 (3 marks).** Solve $x^2 - 7x + 12 = 0$.

The pair that multiplies to $12$ and adds to $-7$ is $-3$ and $-4$.

- $(x - 3)(x - 4) = 0$ (M1 for the correct factorised form)
- $x - 3 = 0$ or $x - 4 = 0$ (M1)
- $x = 3$ or $x = 4$ (A1)

Check: $3^2 - 7(3) + 12 = 9 - 21 + 12 = 0$. ✓

**Worked example 2 (4 marks).** Solve $2x^2 + 5x - 3 = 0$.

Here $ac = 2 \times (-3) = -6$. The pair $6$ and $-1$ multiplies to $-6$ and adds to $5$.

- Split the middle term: $2x^2 + 6x - x - 3 = 0$ (M1)
- Factor by grouping: $2x(x + 3) - 1(x + 3) = 0$, so $(2x - 1)(x + 3) = 0$ (M1)
- $2x - 1 = 0$ or $x + 3 = 0$ (M1)
- $x = \dfrac{1}{2}$ or $x = -3$ (A1)

**Worked example 3 (3 marks).** Solve $x^2 - 4x - 2 = 0$ by completing the square. Give your answers correct to 2 decimal places.

- Half of $-4$ is $-2$, so write $x^2 - 4x - 2 = (x - 2)^2 - 4 - 2 = (x - 2)^2 - 6$ (M1)
- $(x - 2)^2 = 6$, so $x - 2 = \pm\sqrt{6}$ (M1)
- $x = 2 \pm \sqrt{6}$, so $x = 4.45$ or $x = -0.45$ (A1)

**Worked example 4 (3 marks).** Solve $3x^2 - 4x - 5 = 0$ using the quadratic formula. Give your answers correct to 2 significant figures.

Here $a = 3$, $b = -4$, $c = -5$.

- Substitute: $x = \dfrac{-(-4) \pm \sqrt{(-4)^2 - 4(3)(-5)}}{2(3)}$ (M1)
- Simplify: $x = \dfrac{4 \pm \sqrt{16 + 60}}{6} = \dfrac{4 \pm \sqrt{76}}{6}$ (M1)
- $x = 2.119\ldots$ or $x = -0.786\ldots$, so $x = 2.1$ or $x = -0.79$ (A1)

**Worked example 5 (2 marks).** The graph of $y = x^2 - 4x + 3$ is drawn. Write down the solutions of $x^2 - 4x + 3 = 0$.

The curve crosses the $x$-axis where $y = 0$. Reading off the $x$-coordinates gives **$x = 1$ and $x = 3$** (B1 each).

## Exam technique and mark-scheme wording

- **"Solve"** means find the value or values of $x$. Always show your working; method marks come from a correct factorisation, a correct completed square or a correct substitution into the formula.
- Typical tariffs are **2 to 4 marks**. For a 3-mark factorising question: 1 mark for a correct factorised form, 1 mark for setting the brackets to zero (or for one correct answer), and 1 mark for both answers.
- **Give both solutions.** A quadratic usually has two. Writing only one loses the final accuracy mark.
- **"Give your answers to 2 decimal places"** or **"to 2 significant figures"**: follow the rounding instruction exactly and round only at the end, never during the working.
- **"Show that..."**: start from the given equation and write out every step until you reach the printed result. Do not work backwards from the answer.
- **Quadratic formula:** write the formula, then substitute $a$, $b$ and $c$ in brackets. A sign error inside the square root loses the accuracy mark. $b = -4$ gives $-b = +4$.
- **Completing the square:** remember the $\pm$ when you square root both sides. $(x + p)^2 = k$ gives $x = -p \pm \sqrt{k}$.
- **"Form and solve"**: define your variable, write an equation from the information, solve it, then state the answer in the context of the question with units if needed.
- **Graph questions:** the solutions are the $x$-coordinates of the crossing points. If the equation is not equal to $0$, look for where the curve meets the given line, for example $y = 5$.
- **Check** each answer by substituting it back into the original equation.

## Common examiner mistakes

- **Not rearranging to $= 0$ first.** $x^2 + 2x = 15$ must become $x^2 + 2x - 15 = 0$ before you factorise.
- **Sign errors in factors.** $x^2 - 5x + 6$ factorises as $(x - 2)(x - 3)$, not $(x + 2)(x + 3)$.
- **Giving only one solution.** A quadratic normally has two answers; find both and write both.
- **Using the wrong $a$ in the quadratic formula.** $a$ is the coefficient of $x^2$, not the constant term $c$.
- **Losing a minus sign.** For $b = -3$, $-b = +3$. Always put the negative values in brackets when substituting.
- **Dividing both sides by $x$.** In $x^2 = 4x$ this loses the solution $x = 0$. Rearrange to $x^2 - 4x = 0$ and factorise instead.
- **Rounding too early.** Keep the full value on the calculator and round only at the final step.
- **Forgetting the $\pm$ when completing the square.** $(x + 3)^2 = 7$ gives $x = -3 + \sqrt{7}$ and $x = -3 - \sqrt{7}$.
- **Reading the $y$-coordinate from a graph** instead of the $x$-coordinate when asked for a solution.

## Self-check quiz

1. Solve $x^2 - 9x + 20 = 0$.
2. Solve $x^2 + 3x - 10 = 0$.
3. Solve $x^2 - 16 = 0$.
4. Solve $2x^2 + 7x + 3 = 0$.
5. Solve $x^2 + 4x - 1 = 0$ by completing the square. Give your answers correct to 2 decimal places.
6. Solve $2x^2 - 3x - 4 = 0$ using the quadratic formula. Give your answers correct to 2 decimal places.
7. The graph of $y = x^2 - 4x + 3$ is drawn. Write down the solutions of $x^2 - 4x + 3 = 0$.
8. Solve $x^2 = 6x$.

```youtube
id: GIIOkpebUT4
title: Solving Quadratic Equations by Factorising - GCSE Maths
channel: 1st Class Maths
```

```youtube
id: 522V7v8Y1fQ
title: The Quadratic Formula - GCSE Higher Maths
channel: 1st Class Maths
```

## Self-check answers

1. $(x - 4)(x - 5) = 0$ (M1), so $x = 4$ or $x = 5$ (A1).
2. $(x + 5)(x - 2) = 0$ (M1), so $x = -5$ or $x = 2$ (A1).
3. $(x - 4)(x + 4) = 0$ (M1), so $x = 4$ or $x = -4$ (A1).
4. $ac = 6$, pair $6$ and $1$: $(2x + 1)(x + 3) = 0$ (M1), so $x = -\dfrac{1}{2}$ or $x = -3$ (A1).
5. $(x + 2)^2 - 4 - 1 = 0$, so $(x + 2)^2 = 5$ (M1), $x = -2 \pm \sqrt{5}$ (M1), $x = 0.24$ or $x = -4.24$ (A1).
6. $a = 2$, $b = -3$, $c = -4$: $x = \dfrac{3 \pm \sqrt{9 + 32}}{4} = \dfrac{3 \pm \sqrt{41}}{4}$ (M1), $x = 2.35$ or $x = -0.85$ (A1).
7. The curve crosses the $x$-axis at $x = 1$ and $x = 3$, so $x = 1$ or $x = 3$ (B1 each).
8. $x^2 - 6x = 0$, so $x(x - 6) = 0$ (M1), giving $x = 0$ or $x = 6$ (A1).
