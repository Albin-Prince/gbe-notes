**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, I1.

## What you need to know

**Analogy:** imagine a path that goes above sea level and later goes below sea level. Somewhere in between it must cross sea level. That is a sign change. But if the path only touches sea level and turns back, or if the path has a hole in it, the "crossing" rule is fooled.

### 1. What a root is

A **root** of an equation $f(x)=0$ is a value of $x$ that makes $f(x)=0$. On the graph $y=f(x)$, a root is an $x$-value where the curve cuts or touches the $x$-axis. Many equations cannot be solved exactly by algebra, so we locate roots using numbers instead.

### 2. The change-of-sign rule

If a function $f$ is **continuous** on the interval $[a,b]$ (its graph has no breaks, jumps or asymptotes between $a$ and $b$), and $f(a)$ and $f(b)$ have **opposite signs**, then the equation $f(x)=0$ has **at least one root** in the interval $(a,b)$.

In symbols: if $f(a)>0$ and $f(b)<0$, or $f(a)<0$ and $f(b)>0$, then a root lies between $a$ and $b$.

Why it works: a continuous curve moving from below the $x$-axis to above it (or the other way round) must pass through the $x$-axis. It says "at least one" root, not "exactly one", because a curve can cross more than once.

### 3. The method

1. Choose two values $a$ and $b$ that you think surround a root.
2. Substitute each value into $f(x)$ and write down both answers with their signs.
3. State that $f(x)$ is continuous on $[a,b]$.
4. State that the sign changes, so by the change-of-sign rule a root lies in $(a,b)$.

A change of sign is only evidence that a root exists. It does not prove the root is unique.

### 4. Narrowing the interval (bisection)

To get a better approximation, evaluate $f$ at the midpoint of the interval. Keep the half that has the sign change. Repeat until the interval is as narrow as the question asks.

Example: if a root is in $(2,3)$, test the midpoint $2.5$. If $f(2)$ is negative, $f(2.5)$ is positive and $f(3)$ is positive, the root is in $(2,2.5)$, and you throw away the right half. Each step halves the width of the interval.

### 5. How the change-of-sign method fails

The rule needs **continuity** and a genuine **crossing**. It can fail in three ways.

1. **A repeated root (the curve touches the axis).** For $f(x)=(x-2)^2$, the curve touches the $x$-axis at $x=2$ and turns back. Both sides are positive, so there is no sign change even though a root exists.
2. **A discontinuity or asymptote inside the interval.** For $f(x)=\frac{1}{x-1}$ on $[0,2]$, $f(0)=-1$ and $f(2)=1$, but the function jumps from $-\infty$ to $+\infty$ at $x=1$ and never equals $0$. There is no root.
3. **Two roots in the same interval.** For $f(x)=x^2-1$ on $[-2,2]$, $f(-2)=3$ and $f(2)=3$. The curve crosses twice (at $-1$ and $1$) and comes back to the same sign, so no sign change is seen.

A sign change can also fail to be *unique*: for example $f(x)=x^3-x$ on $[-2,2]$ changes sign, but there are three roots ($-1,0,1$). So a sign change proves "at least one", never "only one".

### 6. Calculator care

Evaluate $f(a)$ and $f(b)$ to at least the accuracy asked for (usually 3 significant figures or 2 decimal places). Use radians if the function contains trigonometric functions. Write the values to more decimal places than the final answer so rounding does not hide a small sign change.

## Key terms

| Term | Meaning |
| --- | --- |
| Root | A solution of $f(x)=0$; a value where the graph meets the $x$-axis. |
| Continuous | A function whose graph has no breaks, jumps or asymptotes on the interval. |
| Change of sign | $f(a)$ and $f(b)$ have opposite signs (one positive, one negative). |
| Interval $(a,b)$ | The values strictly between $a$ and $b$. |
| Interval $[a,b]$ | The values from $a$ to $b$, including both ends. |
| Sign change rule | If $f$ is continuous and $f(a)$, $f(b)$ have opposite signs, a root lies in $(a,b)$. |
| Bisection | Halving the interval by testing the midpoint to locate a root more closely. |
| Repeated root | A root where the curve touches the $x$-axis without crossing it. |
| Discontinuity | A point where the graph breaks or has an asymptote. |
| Asymptote | A line the curve approaches but never reaches; here the vertical break in a graph. |
| At least one root | The conclusion a sign change gives; it does not say the root is unique. |
| Numerical method | A method that gives an approximate answer using repeated calculation. |
| Midpoint | The value halfway between $a$ and $b$, $\frac{a+b}{2}$. |

## Worked examples

### Example 1: showing a root lies in an interval (3 marks)

The function $f(x)=x^3+x-1$. Show that $f(x)=0$ has a root in the interval $(0.6,0.7)$.

Solution: $f(0.6)=0.6^3+0.6-1=0.216+0.6-1=-0.184$ (M1). $f(0.7)=0.7^3+0.7-1=0.343+0.7-1=0.043$ (A1). The function is continuous and the values have opposite signs ($-0.184$ and $0.043$), so by the change-of-sign rule there is a root in $(0.6,0.7)$ (A1).

### Example 2: narrowing the interval (4 marks)

The function $f(x)=x^3-2x-5$. Show that there is a root between $2$ and $3$, and find an interval of width $0.05$ that contains the root.

Solution: $f(2)=8-4-5=-1$ and $f(3)=27-6-5=16$ (M1). The function is continuous and the signs are opposite, so a root lies in $(2,3)$ (A1). Test $2.05$: $f(2.05)=8.615-4.1-5=-0.485$. Test $2.1$: $f(2.1)=9.261-4.2-5=0.061$ (M1). There is a sign change between $2.05$ and $2.1$, so the root lies in $(2.05,2.1)$ (A1).

### Example 3: failure with a repeated root (3 marks)

The function $f(x)=x^2-4x+4$. Explain why the change-of-sign method fails on the interval $[1,3]$, even though the equation $f(x)=0$ has a root.

Solution: $f(x)=(x-2)^2$ (M1). Then $f(1)=1$ and $f(3)=1$, which are both positive (A1). The curve touches the $x$-axis at $x=2$ and turns back up, so there is no sign change, even though $x=2$ is a root (A1).

### Example 4: two roots in the interval (3 marks)

The function $f(x)=x^2-1$. Show that $f(-2)=f(2)$ and explain why the change-of-sign method gives no information about the roots in $[-2,2]$.

Solution: $f(-2)=4-1=3$ and $f(2)=4-1=3$ (M1). The signs are the same, so the method does not signal a root (A1). The curve crosses the $x$-axis at $x=-1$ and again at $x=1$ and returns to the same sign, so a root exists but no sign change is seen (A1).

## Exam technique and mark-scheme wording

- "Show that there is a root in the interval $(a,b)$" needs three things: the two function values, the words **sign change**, and the word **continuous**. Missing any one usually loses the final mark.
- Write the values to at least 3 significant figures or 2 decimal places, for example $f(0.6)=-0.184$, not just "negative".
- "Verify that" means substitute the given root and show the answer is $0$ (or close to $0$ to the stated accuracy).
- "Narrow the interval" or "use bisection" means test the midpoint, then state the new interval that keeps the sign change.
- For "explain why the method fails" questions, give the specific reason for the given function: touches the axis (repeated root), asymptote or discontinuity, or two roots giving the same sign at both ends.
- Do not write "the change of sign proves there is exactly one root". It only proves at least one. If the question asks whether there is only one root, say the curve would need checking for further crossings.
- In an AO3 question about accuracy, mention that a small sign change can be hidden if you round the function values too early.
- For 7357 nothing is printed in the exam; the rule itself is recalled, not given in a formula book.

## Common examiner mistakes

1. **Not stating continuity.** A sign change alone is not enough; write "continuous on $[a,b]$".
2. **Only giving the sign change with no values.** Write $f(0.6)=-0.184$ and $f(0.7)=0.043$, not just "the graph crosses".
3. **Claiming exactly one root from a sign change.** The rule gives "at least one"; three roots are possible in one sign-changing interval.
4. **Missing a repeated root.** If $f(x)\ge0$ throughout, the curve may touch the axis; check for a repeated factor.
5. **Ignoring an asymptote inside the interval.** For $\frac{1}{x-1}$ on $[0,2]$ there is a sign change but no root because the function is not continuous at $x=1$.
6. **Concluding "no root" when $f(a)$ and $f(b)$ have the same sign.** There may be two roots in the interval.
7. **Using degrees in radian functions.** Check the mode before evaluating trigonometric functions.
8. **Rounding too early.** Round $f(a)$ and $f(b)$ at the end, not before deciding the sign.

## Self-check quiz

1. State the change-of-sign rule, including the condition about the function.
2. For $f(x)=x^3+x-1$, $f(0.68)=-0.0056$ and $f(0.69)=0.0185$. What does this tell you?
3. For $f(x)=x^3-2x-5$, show that there is a root between $2$ and $3$.
4. For $f(x)=x^3-2x-5$, $f(2.09)=-0.0507$ and $f(2.095)=0.0050$. Write the narrowest interval you can for the root.
5. Explain why the change-of-sign method fails for $f(x)=(x-1)^2$ on $[0.5,1.5]$.
6. For $f(x)=\frac{1}{x-2}$ on $[1,3]$, $f(1)=-1$ and $f(3)=1$. Explain why there is no root in the interval.
7. For $f(x)=x^2-9$ on $[-4,4]$, explain why the method gives no sign change although there are two roots.
8. Why must you write both function values and state that the function is continuous?

```youtube
id: gjrOBrW5jAg
title: A-Level Maths I1-01 Locating Roots: Introducing the Change of Sign Method
channel: TLMaths
```

```youtube
id: bfOpEoiUlnQ
title: A-Level Maths I1-04 Locating Roots: Failure of the Change of Sign Method
channel: TLMaths
```

## Self-check answers

1. If $f$ is continuous on $[a,b]$ and $f(a)$ and $f(b)$ have opposite signs, then $f(x)=0$ has at least one root in $(a,b)$. (1 mark)
2. There is a sign change between $0.68$ and $0.69$, and $f$ is continuous, so a root lies in $(0.68,0.69)$. (1 mark)
3. $f(2)=2^3-2(2)-5=-1$ and $f(3)=3^3-2(3)-5=16$. The function is continuous and the signs are opposite, so a root lies in $(2,3)$. (2 marks)
4. $f(2.09)=-0.0507$ and $f(2.095)=0.0050$, so the root lies in $(2.09,2.095)$, an interval of width $0.005$. (1 mark)
5. $f(0.5)=0.25$ and $f(1.5)=0.25$ have the same sign. $f(x)=(x-1)^2$ touches the $x$-axis at $x=1$ and does not cross it, so there is no sign change. (2 marks)
6. $f$ is not continuous at $x=2$: the graph has a vertical asymptote there and jumps from $-\infty$ to $+\infty$. The function never equals $0$, so the sign change comes from the break, not from a root. (2 marks)
7. $f(-4)=16-9=7$ and $f(4)=7$ have the same sign. The curve crosses at $x=-3$ and at $x=3$ and returns to positive, so two crossings give no net sign change. (2 marks)
8. The values show the sign change and the continuity condition is needed for the rule to apply. Without both, the conclusion "a root lies in $(a,b)$" is not justified and the explanation mark is lost. (1 mark)
