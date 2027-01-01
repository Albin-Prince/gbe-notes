**Specification:** OCR A Level Mathematics A H240 — 1.09a Locating roots by change of sign (Numerical methods).

## What you need to know

A **root** of an equation $f(x)=0$ is a value of $x$ that makes $f(x)$ equal zero. Most equations met at A-level cannot be solved exactly by algebra (for example $x^3-x-1=0$ or $xe^x=2$). **Numerical methods** find roots approximately by repeated calculation to a required accuracy, such as 2 or 3 decimal places.

**Analogy:** imagine a friend sitting somewhere along a straight row of seats, and you can only call out "in front of you" or "behind you". If the friend is in front of you at seat 1 and behind you at seat 10, they must be somewhere between seats 1 and 10. Now halve the gap and ask at the middle seat: each answer traps them between two closer seats, until you know the seat to the accuracy you need.

### 1. The change-of-sign rule

**Change-of-sign rule:** if a function $f$ is **continuous** on the interval $[a,b]$ (its graph is unbroken there) and $f(a)$ and $f(b)$ have **opposite signs** ($f(a)f(b)<0$), then there is at least one root of $f(x)=0$ in the open interval $(a,b)$.

The rule depends on three things, and exam answers should mention them:

1. $f$ is continuous on $[a,b]$;
2. $f(a)$ and $f(b)$ are evaluated and shown to have opposite signs;
3. the root therefore lies between $a$ and $b$ (write the interval clearly, use open brackets $(a,b)$).

The rule proves **at least one** root exists. It does not prove there is exactly one root (that needs a sketch or a derivative argument; see Section 4).

### 2. Locating a root to a required accuracy (the decimal search method)

1. Write the equation in the form $f(x)=0$ and check where the root is roughly (sketch or trial), to find a first interval of width 1.
2. Evaluate $f$ at the two endpoints; check for a sign change and state the unit interval, for example $(1,2)$.
3. Subdivide the interval into steps of $0.1$: evaluate $f$ at the multiples of $0.1$ and find the pair where the sign changes; state the new interval, for example $(1.3,1.4)$.
4. To quote the root to **1 decimal place**, test the midpoint too: if the sign changes between $1.3$ and $1.35$, the root lies in $(1.3,1.35)$ and so rounds to $1.3$ to 1 d.p. (If the change is between $1.35$ and $1.4$, it rounds to $1.4$.)
5. To reach 2 d.p., split the correct tenth again into hundredths and find the sign change; test the midpoint between the two hundredths to decide the rounding.
6. Continue with thousandths for 3 d.p. Stop when the bracketing interval is narrow enough for the accuracy asked for and state the root to that accuracy.
7. Check by substituting the root back into the original equation (the value of $f$ should be close to zero).

**Why the midpoint test matters:** a sign change between $1.3$ and $1.4$ only shows the root is in $(1.3,1.4)$, which could round to either $1.3$ or $1.4$. Testing $1.35$ pins it to one side of the rounding boundary.

### 3. Worked illustration: $f(x)=x^3-x-1$

| $x$ | $1$ | $2$ |
| --- | --- | --- |
| $f(x)$ | $-1$ | $5$ |

$f(1)=-1<0$ and $f(2)=5>0$, so a root lies in $(1,2)$.

| $x$ | $1.3$ | $1.4$ | $1.35$ |
| --- | --- | --- | --- |
| $f(x)$ | $-0.103$ | $0.344$ | $0.110375$ |

$f(1.3)<0$ and $f(1.35)>0$, so the root lies in $(1.3,1.35)$, and to 1 d.p. the root is $1.3$.

For 2 d.p.: $f(1.32)=-0.020032<0$ and $f(1.33)=0.022637>0$, so the root is in $(1.32,1.33)$. Test $1.325$: $f(1.325)=0.001203>0$, so the root is in $(1.32,1.325)$ and to 2 d.p. the root is $1.32$. (The true value is $1.3247\ldots$.)

### 4. Showing there is only one root

The sign change proves existence, not uniqueness. To show a root is unique:

- sketch the graph and note where it crosses the $x$-axis; or
- show $f'(x)>0$ for all $x$ in the interval (or $f'(x)<0$), so $f$ is strictly increasing (or decreasing) and can cross zero only once.

For example, for $f(x)=x^3+x-4$, $f'(x)=3x^2+1>0$ for all $x$, so $f$ is increasing and has exactly one root.

### 5. Accuracy, rounding and presenting the working

- Use a calculator and write values to at least one more significant figure than the accuracy required (for example 4 d.p. when finding a root to 3 d.p.) so rounding does not hide a sign change.
- Do not round intermediate values: carry the full calculator value and round only the final answer.
- State the final answer with the required accuracy and a sentence: "So the root is $1.32$ to 2 d.p." Do not give extra figures unless asked.
- If an endpoint gives exactly zero, that endpoint is a root; the sign-change test is not needed (and there is no "change" to see).

### 6. Bisection (repeated halving)

**Bisection** is the same idea done systematically: evaluate $f$ at the midpoint $m=\frac{a+b}{2}$ of the current interval, keep whichever half still changes sign, and repeat. The error halves at each step, so after $n$ steps the root is known to within $\frac{b-a}{2^n}$. It is slow but reliable once a sign change is established.

## Key terms

| Term | Meaning |
| --- | --- |
| Root | A solution of $f(x)=0$ |
| Numerical method | Approximate method using repeated arithmetic, not exact algebra |
| Continuous | Graph is unbroken on the interval; no jumps or asymptotes |
| Change of sign rule | Opposite signs at the ends of a continuous interval imply a root between them |
| Interval | Range of $x$ values, written $[a,b]$ or $(a,b)$ |
| Decimal search | Checking values in steps of 0.1, 0.01, ... and looking for sign changes |
| Bisection | Repeatedly halving the interval that contains the root |
| Sign change | $f(a)$ and $f(b)$ have opposite signs (one positive, one negative) |
| Accuracy | Required number of decimal places or significant figures |
| Midpoint test | Evaluating the rounding boundary to decide rounding |
| Unique root | Exactly one root in the interval; needs extra justification |
| Convergence | Iteration approaches a root to the required accuracy |

## Worked examples

### Example 1: showing a root exists and locating it to 1 d.p. (4 marks)

$f(x)=x^3+x-4$. Show that $f(x)=0$ has a root in $(1,2)$ and find the root to 1 decimal place.

1. $f(1)=1+1-4=-2<0$ and $f(2)=8+2-4=6>0$ (M1). $f$ is continuous, so by the change-of-sign rule there is a root in $(1,2)$ (A1).
2. $f(1.3)=0.197+1.3-4=-0.503<0$ and $f(1.4)=2.744+1.4-4=0.144>0$, so the root is in $(1.3,1.4)$ (M1).
3. $f(1.35)=2.460375+1.35-4=-0.189625<0$. Sign change between $1.35$ and $1.4$, so the root rounds to $1.4$ (A1). Root $=1.4$ to 1 d.p. (The true value is $1.3788\ldots$)

### Example 2: locating a root to 2 d.p. with a table (5 marks)

$f(x)=x^3-x-1$. Show that the root near $1.3$ is $1.32$ to 2 decimal places.

1. $f(1.3)=-0.103<0$, $f(1.4)=0.344>0$, so the root is in $(1.3,1.4)$ (B1).
2. $f(1.32)=-0.020032<0$ and $f(1.33)=0.022637>0$ (M1), so the root is in $(1.32,1.33)$ (A1).
3. $f(1.325)=0.001203>0$ (M1): the sign change is between $1.32$ and $1.325$, so the root is less than $1.325$ and rounds to $1.32$ to 2 d.p. (A1).
4. Statement: the root is $1.32$ (2 d.p.).

### Example 3: showing there is exactly one root (5 marks)

Show that $f(x)=x^3+x-4$ has exactly one root.

1. $f(1)=-2<0$, $f(2)=6>0$ and $f$ is continuous, so at least one root lies in $(1,2)$ (M1 A1).
2. $f'(x)=3x^2+1$ (M1). Since $3x^2\ge 0$ for all $x$, $f'(x)\ge 1>0$, so $f$ is strictly increasing on $\mathbb{R}$ (A1).
3. A strictly increasing function crosses the $x$-axis at most once; combined with the sign change, there is exactly one root (A1).

### Example 4: explaining a step (2 marks)

A student finds $f(0.8)=-0.220$ and $f(0.9)=0.214$ for a continuous function $f$. What can be concluded?

$f$ is continuous and $f(0.8)<0<f(0.9)$ (B1), so there is at least one root of $f(x)=0$ in $(0.8,0.9)$ (B1). It cannot be concluded that there is exactly one root or where in the interval it lies without further testing.

## Exam technique and mark-scheme wording

- "Show that $f(x)=0$ has a root between $a$ and $b$": you must show both function values **with signs** and say $f$ is continuous. Just writing "$f(1)=-2$, $f(2)=6$" can lose the conclusion mark; write "there is a change of sign, so a root lies between 1 and 2".
- "Locate the root to 1 d.p." / "to 2 d.p.": M1 for a correct sub-interval evaluation, A1 for the correctly rounded answer. Show the interval you found and any midpoint check; a bare answer with no values usually gets 0.
- Use the exact function value from your calculator, not a rounded one, when testing for a sign change; if the value is small, quote more decimal places.
- "Give a reason why there is only one root": refer to $f'(x)$ being always positive (or negative), or to a sketch or the shape of the curve.
- "Hence" means use the previous part's result. If part (a) gives a bracket $(1.3,1.4)$, start the next part from it.
- Command word "determine": show the method and the answer to the stated accuracy; "estimate" allows a numerical approximation method.

## Common examiner mistakes

1. Claiming a root exists from a sign change without mentioning **continuity**.
2. Claiming a sign change proves **exactly one** root. Correct: it proves at least one; add a derivative or sketch argument for uniqueness.
3. Evaluating at rounded values, where a small function value flips sign. Correct: use full calculator accuracy.
4. Quoting a root to 1 d.p. from a bracket like $(1.3,1.4)$ without deciding which side of $1.35$ the root lies on. Correct: test $1.35$.
5. Giving too many decimal places or not rounding: "1.324718" when asked for 2 d.p. Correct: 1.32.
6. Writing an interval with wrong brackets or endpoints, e.g. "$f(1.3)$ and $f(1.4)$ both ... so root is 1.35". Correct: state the sign change and the interval $(1.3,1.4)$.
7. Forgetting to check the sign of both endpoints (giving only one function value).
8. Choosing too wide a starting interval and missing a second root, or assuming there is only one root because the first check found one.

## Self-check quiz

1. State the change-of-sign rule, including the condition needed for it to apply.
2. $f(x)=x^3+x-4$. Evaluate $f(1)$, $f(2)$ and state what can be concluded.
3. For the same $f$, $f(1.3)=-0.503$ and $f(1.4)=0.144$. Between which two values does the root lie? Evaluate $f(1.35)$ and decide the root to 1 d.p.
4. Explain why a sign change does not prove that there is only one root.
5. Show that $f(x)=x^3+2x-5$ has exactly one root.
6. In a decimal search for a root to 2 d.p., the sign change is between $1.32$ and $1.33$ and $f(1.325)>0$ with $f(1.32)<0$. What is the root to 2 d.p.? Explain your answer.
7. A continuous function has $f(0.7)=-0.04$ and $f(0.8)=0.03$. A student concludes "the root is 0.75". Comment on the answer.

```youtube
id: TPYMMgv4ePE
title: Change of Sign Method to Locate a Root in an interval : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. If $f$ is continuous on $[a,b]$ and $f(a)$ and $f(b)$ have opposite signs, then $f(x)=0$ has at least one root in $(a,b)$ (B1 for continuity, B1 for opposite signs and conclusion).
2. $f(1)=1+1-4=-2$ (B1), $f(2)=8+2-4=6$ (B1). $f$ is continuous and there is a change of sign, so a root lies in $(1,2)$ (B1).
3. Root lies in $(1.3,1.4)$ (B1). $f(1.35)=2.460375+1.35-4=-0.189625<0$ (M1); sign change between $1.35$ and $1.4$, so the root is $1.4$ to 1 d.p. (A1).
4. A sign change only proves at least one root (B1); a curve can cross zero more than once in the interval, and the rule says nothing about the number of roots (B1); uniqueness needs a sketch or $f'(x)$ argument.
5. $f(1)=-2<0$, $f(2)=8+4-5=7>0$ and $f$ is continuous, so there is a root in $(1,2)$ (M1 A1). $f'(x)=3x^2+2>0$ for all $x$ (M1), so $f$ is strictly increasing and crosses zero exactly once (A1).
6. $f(1.32)<0$ and $f(1.325)>0$, so the root is in $(1.32,1.325)$ and so is below $1.325$; therefore it rounds down to $1.32$ to 2 d.p. (M1 A1).
7. The sign change shows only that the root is in $(0.7,0.8)$, not that it is the midpoint (B1); 0.75 would only be justified if the curve were linear there or if a midpoint evaluation confirmed the rounding (B1).
