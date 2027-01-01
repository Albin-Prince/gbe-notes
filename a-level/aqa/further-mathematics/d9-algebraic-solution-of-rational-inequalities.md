**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D9.

## What you need to know

**Analogy:** a rational inequality is like a road that is closed at certain places. The fraction can change sign only where the top is zero or where the bottom is zero, so those places split the number line into stretches. You test one value in each stretch, then read off the stretches that pass the test.

### 1. What a rational inequality is

A **rational expression** is a fraction whose numerator and denominator are polynomials, such as $\frac{2x+1}{x-3}$ or $\frac{x^2-1}{x^2-4x+3}$. A **rational inequality** asks for all real values of $x$ for which a rational expression is greater than, or less than, a number or another expression. The answer is a set of intervals on the number line, called the **solution set**.

The expression is **undefined** where its denominator is zero, so those values can never be in the solution.

### 2. The one rule you must never break

You may add or subtract the same thing on both sides, but you must **not multiply or divide an inequality by an expression whose sign you do not know**. For example, going from $\frac{2x+1}{x-3}\ge 1$ to $2x+1\ge x-3$ is wrong: when $x<3$, the denominator $x-3$ is negative, so multiplying by it reverses the inequality.

Safe alternatives:

1. Move every term to one side, leaving $0$ on the other side, and write the result as a single fraction.
2. Or multiply both sides by the square of the denominator. Since $g(x)^2>0$ wherever $g(x)\ne0$, the inequality direction does not change.

### 3. The sign-table method (use this every time)

The sign of $\frac{f(x)}{g(x)}$ depends only on the signs of $f(x)$ and $g(x)$, and each of those can change sign only where it is zero. So:

1. **Move everything to one side.** Write the inequality as $\frac{f(x)}{g(x)}>0$ (or $<0$, $\ge0$, $\le0$).
2. **Make one fraction.** Put over a common denominator, simplify the numerator, and **factorise** numerator and denominator fully.
3. **List the critical values.** These are the zeros of the numerator and the zeros of the denominator. Solve each factor $=0$.
4. **Mark them in order** on a number line. A denominator zero is always an **open** point (never included). A numerator zero is included when the sign is $\ge$ or $\le$, and open when it is $>$ or $<$.
5. **Test one value in each stretch.** Pick any convenient number between two neighbouring critical values and find the sign of the numerator and of the denominator; the quotient's sign is $+$ if they match and $-$ if they differ.
6. **Read the answer.** Choose the stretches where the sign satisfies the inequality, and write the solution with the correct open or closed endpoints.
7. **Check** one value from an accepted stretch and one from a rejected stretch by substituting into the original inequality.

### 4. The product form (a quick equivalent)

Because $g(x)^2>0$ for $g(x)\ne0$, multiplying $\frac{f(x)}{g(x)}\ge0$ by $g(x)^2$ gives the equivalent statement

$$\frac{f(x)}{g(x)}\ge0 \iff f(x)g(x)\ge0 \text{ and } g(x)\ne0.$$

For a single linear fraction this is fast. For $\frac{x+4}{x-3}\ge0$, the product $(x+4)(x-3)\ge0$ with $x\ne3$ gives $x\le-4$ or $x>3$. For two fractions or a quadratic numerator, the sign table is safer.

### 5. Special cases

- **A factor that cancels.** If a factor appears in both numerator and denominator, cancel it but **remember the excluded value**. For example $\frac{(x-3)(x+2)}{(x-1)(x-3)}=\frac{x+2}{x-1}$ only when $x\ne3$ and $x\ne1$.
- **A factor with no real roots and positive sign.** $x^2+1>0$ for every real $x$, and $x^2-2x+3=(x-1)^2+2>0$, so such a factor can be dropped from the sign table (it never changes sign).
- **A repeated factor.** $(x-2)^2\ge0$ for all $x$, so it never makes the expression negative; only watch the zero at $x=2$.
- **No critical values.** If the numerator is always positive and the denominator is always positive, the fraction is positive for every real $x$ and the solution is $x\in\mathbb{R}$ (or no solution if the inequality asks for $<0$).

### 6. Sketch check

The graph of $y=\frac{x+4}{x-3}$ has a vertical asymptote at $x=3$ and the horizontal asymptote $y=1$. Where the graph is above $y=0$ matches the algebra $x\le-4$ or $x>3$. A quick sketch or a sign check catches endpoint mistakes.

## Key terms

| Term | Meaning |
| --- | --- |
| Rational expression | A fraction of two polynomials, such as $\frac{f(x)}{g(x)}$ |
| Rational inequality | An inequality involving a rational expression |
| Solution set | All real values of $x$ that satisfy the inequality |
| Critical value | A value where the numerator or the denominator of the simplified fraction is zero |
| Open endpoint | A boundary value not in the solution (used for $<$ or $>$, and for every denominator zero) |
| Closed endpoint | A boundary value in the solution (used for $\le$ or $\ge$ at a numerator zero) |
| Sign table | A table showing the sign of numerator, denominator and quotient on each stretch |
| Domain restriction | Values of $x$ where a denominator is zero and the expression is undefined |
| Product form | The equivalent inequality $f(x)g(x)\ge0$ with $g(x)\ne0$ |
| Asymptote | A line the graph approaches but never meets; here the vertical line where the denominator is zero |

## Worked examples

### Example 1 — a single fraction (5 marks)

Solve $\frac{2x+1}{x-3}\ge1$.

1. Subtract $1$ from both sides: $\frac{2x+1}{x-3}-1\ge0$ (M1).
2. Put over the common denominator: $\frac{2x+1-(x-3)}{x-3}=\frac{x+4}{x-3}\ge0$ (M1, A1).
3. Critical values: $x=-4$ from the numerator, $x=3$ from the denominator. Call $x=3$ open; $x=-4$ is closed because the sign is $\ge$ (B1).
4. Test $x=-5$: numerator $-1$, denominator $-8$, quotient $+\cdot$ so accepted. Test $x=0$: numerator $4$, denominator $-3$, quotient negative, rejected. Test $x=4$: both positive, accepted.
5. Solution: $x\le-4$ or $x>3$ (A1).

### Example 2 — cancelling a factor (4 marks)

Solve $\frac{x^2-x-6}{x^2-4x+3}\le0$.

1. Factorise: $\frac{(x-3)(x+2)}{(x-1)(x-3)}\le0$, with $x\ne3$ and $x\ne1$ (M1).
2. Cancel $(x-3)$: $\frac{x+2}{x-1}\le0$, keeping the restrictions $x\ne3$, $x\ne1$ (A1).
3. Critical values $x=-2$ and $x=1$. Call $x=1$ open, $x=-2$ closed, and exclude $x=3$ (B1).
4. Test $x=0$: $\frac{2}{-1}=-2\le0$, accepted. Test $x=2$: $\frac{4}{1}=4$, rejected.
5. Solution: $-2\le x<1$ (A1). The value $x=3$ is not in this interval, so it adds nothing more.

### Example 3 — a number on the right (4 marks)

Solve $\frac{3}{x-1}\le2$.

1. Subtract $2$: $\frac{3}{x-1}-2\le0$ (M1).
2. Common denominator: $\frac{3-2(x-1)}{x-1}=\frac{5-2x}{x-1}\le0$ (M1, A1).
3. Multiply numerator and denominator by $-1$: $\frac{2x-5}{x-1}\ge0$. Critical values $x=\frac52$ (closed) and $x=1$ (open).
4. Test $x=0$: $\frac{-5}{-1}=5\ge0$, accepted. Test $x=2$: $\frac{-1}{1}=-1$, rejected. Test $x=3$: $\frac12\ge0$, accepted.
5. Solution: $x<1$ or $x\ge\frac52$. Check $x=0$ in the original: $-3\le2$, true (A1).

### Example 4 — a positive factor (3 marks)

Solve $\frac{x^2+1}{x^2-4}\le0$.

1. $x^2+1>0$ for every real $x$ because $x^2\ge0$ (B1).
2. So the fraction has the sign of the denominator and is undefined when $x^2-4=0$. The inequality holds exactly when $x^2-4<0$ (M1).
3. $x^2<4$, so $-2<x<2$ (A1).

## Exam technique and mark-scheme wording

- The first mark (M1) is for **moving everything to one side** or for a valid alternative such as multiplying by the square of the denominator. A direct cross-multiplication by $x-3$ usually earns no method mark.
- The second method mark is for combining into a single fraction with a common denominator, and the accuracy mark (A1) is for the simplified, factorised numerator.
- Marks are given for **critical values** (B1). Write them explicitly, and mark which are open and which closed.
- The final A1 is for the **complete solution set** with correct endpoints. Write "or" between separate intervals, and use set notation if you prefer: $\{x: x\le-4\}\cup\{x: x>3\}$.
- Command words: "Solve" needs the full solution set; "Find the values of $x$ for which" is the same; "hence" means use the factorised form or the factors from the previous part.
- If a question asks for integers in the solution, first find the interval, then list the integers inside it.
- For AO2/AO3, explaining "the denominator cannot be zero" and "the sign of the denominator is unknown so we do not multiply by it" earns reasoning credit.

## Common examiner mistakes

1. **Cross-multiplying by $x-3$** without checking its sign. Correct: move $1$ to the left and combine into one fraction.
2. **Including the denominator zero** in the answer, writing $x\ge3$ instead of $x>3$. Correct: the denominator zero is always open.
3. **Forgetting a cancelled factor's restriction**: after cancelling $(x-3)$, dropping $x\ne3$. Correct: record every excluded value before cancelling.
4. **Writing one interval when the sign table gives two**, for example $x\le-4$ or $x>3$ written as one range. Correct: read each stretch separately and join accepted stretches with "or".
5. **Reversing the inequality the wrong way** when rearranging $\frac{5-2x}{x-1}\le0$ to $\frac{2x-5}{x-1}\ge0$. Correct: multiplying top and bottom by $-1$ changes both signs and leaves the fraction unchanged; check by substituting.
6. **Assuming the fraction can be zero when it cannot.** Correct: a fraction equals zero only when its numerator is zero and the denominator is not.
7. **Squaring or multiplying two inequalities together** (for example squaring both sides when one side may be negative). Correct: use the sign table or the product form.

## Self-check quiz

1. Solve $\frac{x+3}{x-1}\le0$.
2. Solve $\frac{2x-1}{x+2}>2$.
3. Solve $\frac{x-4}{x+1}\ge1$.
4. Solve $\frac{x^2-4}{x-2}\ge0$.
5. Solve $\frac{4}{x+3}<2$.
6. Solve $\frac{x+1}{x^2-4}\ge0$.
7. Solve $\frac{x^2+4}{x^2+1}>0$.
8. Solve $\frac{x-1}{x+4}<2$.

```youtube
id: Kj2n1YnLUTQ
title: AQA A-Level Further Maths D9-01 Inequalities: Introducing Rational Function Inequalities
channel: TLMaths
```

## Self-check answers

1. Critical values $-3$ and $1$; test $x=0$ gives $-3\le0$, so the solution is $-3\le x<1$. (M1 for factors, A1 for endpoints.)
2. Subtract $2$: $\frac{2x-1-2(x+2)}{x+2}=\frac{-5}{x+2}>0$, so $x+2<0$ and $x<-2$. (A1)
3. Subtract $1$: $\frac{x-4-(x+1)}{x+1}=\frac{-5}{x+1}\ge0$, so $x+1<0$ and $x<-1$. (A1)
4. $\frac{(x-2)(x+2)}{x-2}=x+2$ with $x\ne2$. Need $x+2\ge0$ with $x\ne2$: $x\ge-2$, $x\ne2$. (B1 for the restriction.)
5. Subtract $2$: $\frac{4-2(x+3)}{x+3}=\frac{-2x-2}{x+3}<0$, so $\frac{2x+2}{x+3}>0$. Critical values $-3$ and $-1$ (both open), giving $x<-3$ or $x>-1$. (A1)
6. Critical values $-2$, $-1$, $2$. Sign of $\frac{x+1}{x^2-4}$: negative for $x<-2$ (numerator negative, denominator positive); positive on $(-2,-1]$ (numerator and denominator both negative, zero at $x=-1$); negative on $(-1,2)$; positive for $x>2$; undefined at $x=\pm2$. Solution: $-2<x\le-1$ or $x>2$. (A1)
7. $x^2+4>0$ and $x^2+1>0$ for every real $x$, so the fraction is positive for every real $x$: the solution is $x\in\mathbb{R}$. (B1)
8. Subtract $2$: $\frac{x-1-2(x+4)}{x+4}=\frac{-x-9}{x+4}<0$, so $\frac{x+9}{x+4}>0$. Critical values $-9$ and $-4$ (both open), giving $x<-9$ or $x>-4$. (A1)
