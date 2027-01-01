**Specification:** OCR A Level Mathematics A H240 — 1.09b When change of sign methods fail (Numerical methods).

## What you need to know

The **change-of-sign rule** says that if $f$ is continuous on $[a,b]$ and $f(a)$ and $f(b)$ have opposite signs, then $f(x)=0$ has a root in $(a,b)$. It is a very useful first step, but it has clear limits: sometimes a root is in the interval and the method gives no sign change, and sometimes there is a sign change and no root. This note covers those failures and how to spot and repair them.

**Analogy:** a sign change is like seeing a runner pass you going one way and later pass you going the other way. It is strong evidence they turned round somewhere in between, but not proof of where or how often: they might have turned round twice, turned back on the spot without crossing, or run past you on two separate laps of the track. You need more information about the track to be sure.

### 1. The five ways the method can fail

1. **A repeated root (the curve touches the $x$-axis but does not cross it).** If a root has even multiplicity, $f$ has the same sign on both sides. Example: $f(x)=(x-1)^2$ has $f(0.5)=0.25$ and $f(1.5)=0.25$, both positive, yet $x=1$ is a root (a **repeated root**).
2. **Two (or more) roots in the same interval.** The function can dip below the $x$-axis and come back up between the endpoints, so the endpoint values have the same sign. Example: $f(x)=(x-1.4)(x-1.6)=x^2-3x+2.24$ has $f(1)=0.24$ and $f(2)=0.24$, both positive, but there are roots at $1.4$ and $1.6$.
3. **A discontinuity or asymptote inside the interval.** A sign change can come from the function jumping from large negative to large positive across a vertical asymptote, not from passing through zero. Example: $f(x)=\dfrac1x$ has $f(-1)=-1$ and $f(1)=1$, yet $1/x=0$ has no solution: the function is undefined at $x=0$ and not continuous on $[-1,1]$.
4. **A root exactly at an endpoint.** If $f(a)=0$, the sign change cannot be seen; the endpoint itself is the root. Check $f(a)=0$ or $f(b)=0$ first.
5. **Values too close to zero to show the sign with rounded numbers.** If $f$ changes sign near a shallow crossing and intermediate values are rounded too heavily, the sign change is hidden. Example: $f(x)=(x-1)^2-0.0001$ has roots at $0.99$ and $1.01$, but $f(0.9)=0.0099$ and $f(1.1)=0.0099$ are both positive; you must first narrow the interval and use full accuracy.

### 2. Consequence: sign change is not proof of a root, and no sign change is not proof of no root

- With a sign change and continuity, there is **at least one** root. It may be more than one.
- Without a sign change, a root may still exist (repeated root, or an even number of roots in the interval).
- A sign change alone never tells you where the root is or how many there are. You need a sketch, a derivative check, or narrower intervals.

### 3. How to detect a failure and repair it

1. **Sketch the graph** or use a calculator graph to see the shape: where it crosses, touches, or has asymptotes.
2. **Check the endpoints and the stationary points.** Solve $f'(x)=0$ to find the turning points, then evaluate $f$ at them. If a minimum is $0$ (or just below zero), a repeated root or a pair of close roots hides there.
3. **Narrow the interval.** If the interval was too wide, split it at the stationary point or at the estimated minimum and test each half for a sign change.
4. **Check continuity.** State the domain of $f$; if there is a value where $f$ is undefined inside the interval, split the interval there or exclude it.
5. **Use a different method** if a sign change is still impossible: factorise, inspect a repeated factor such as $(x-a)^2$, use an iteration $x=g(x)$ or Newton–Raphson (which can find repeated roots in some cases), or examine $f'(x)$ and the value of $f$ at the minimum.
6. **Use enough accuracy** in the table of values, and never round intermediate function values when checking signs.

### 4. Repeated roots and the derivative

If $x=a$ is a root of $f$ and also $f'(a)=0$, then the root is repeated: the curve is horizontal at the $x$-axis there, so it touches rather than crosses. For example, $f(x)=(x-1)^2$ has $f(1)=0$ and $f'(x)=2(x-1)$, so $f'(1)=0$. The sign of $f$ does not change at a repeated root of even multiplicity.

For a root where the curve crosses (odd multiplicity), the sign does change, so the change-of-sign method works, as long as the root is not at the end of the interval.

### 5. Choosing safe intervals

- Choose an interval small enough that the graph cannot cross the axis twice inside it (the turning points are outside the interval, or the function is monotonic there).
- Check $f'(x)$ has constant sign on the interval: that makes $f$ monotonic, so at most one root, and a sign change then finds it.
- For functions with a vertical asymptote, never bracket across the asymptote (for example, do not test $x=-1$ and $x=1$ for $1/x$ or $\tan x$).

### 6. Failure of the method in words (exam wording)

- "The curve touches the $x$-axis at $x=1$ (a repeated root), so $f$ does not change sign either side of the root; the change-of-sign method cannot detect it."
- "There are two roots in the interval, so the function is positive at both ends; the method must be applied to a narrower interval around one turning point."
- "The function is not continuous at $x=0$; it has a vertical asymptote there, so the sign change between $-1$ and $1$ does not establish a root."

## Key terms

| Term | Meaning |
| --- | --- |
| Repeated root | Root where $f(x)=0$ and $f'(x)=0$; the curve touches the axis |
| Multiplicity | Number of times the factor $(x-a)$ occurs in $f(x)$ |
| Even multiplicity | Curve touches axis without changing sign (e.g. $(x-a)^2$) |
| Odd multiplicity | Curve crosses the axis (e.g. $(x-a)$ or $(x-a)^3$) |
| Vertical asymptote | Value where $f$ is undefined and the graph blows up; not continuous |
| Discontinuity | Break in the graph inside the interval |
| Stationary point | Point where $f'(x)=0$; a possible minimum or maximum |
| Monotonic | Always increasing or always decreasing on an interval |
| Bracketing a root | Choosing endpoints with opposite signs around one root only |
| Continuity requirement | $f$ has no break or asymptote between the endpoints |
| Sign change | $f(a)$ and $f(b)$ have opposite signs |
| Hidden root | Root missed because endpoints have the same sign |

## Worked examples

### Example 1: repeated root hidden from the sign test (3 marks)

Explain why the change-of-sign method fails to find the root of $(x-2)^2=0$ on the interval $(1,3)$.

1. Let $f(x)=(x-2)^2$. Then $f(1)=1$ and $f(3)=1$ (M1): both endpoints have the same sign, so there is no sign change (B1).
2. But $x=2$ is a root because $f(2)=0$; the curve touches the $x$-axis at $x=2$ and stays non-negative, so the sign is positive on both sides (B1). (Check: $f'(x)=2(x-2)$, so $f'(2)=0$: repeated root.)
3. To find it, solve $(x-2)^2=0$ directly or inspect the turning point; do not use the sign test.

### Example 2: two roots in one interval (5 marks)

$f(x)=x^2-3x+2.24$. Show that $f(1)>0$ and $f(2)>0$, yet $f(x)=0$ has two roots between 1 and 2, and locate them to 1 d.p.

1. $f(1)=1-3+2.24=0.24>0$ and $f(2)=4-6+2.24=0.24>0$ (M1): no sign change, so the method cannot be applied directly to $[1,2]$.
2. Factorise: $x^2-3x+2.24=0$ gives $x=\dfrac{3\pm\sqrt{9-8.96}}{2}=\dfrac{3\pm0.2}{2}$ (M1 A1) ($x=1.4$ and $x=1.6$).
3. The minimum is halfway between the roots, at $x=1.5$: $f(1.5)=2.25-4.5+2.24=-0.01<0$ (M1).
4. So there is a sign change on $(1,1.5)$ and on $(1.5,2)$: one root in each (to 1 d.p., $1.4$ and $1.6$) (A1). Splitting the interval at the turning point reveals both roots.

### Example 3: sign change but no root (3 marks)

Explain why the sign change of $f(x)=1/x$ between $x=-1$ and $x=1$ does not show that $1/x=0$ has a root.

1. $f(-1)=-1$ and $f(1)=1$, so there is a sign change (B1).
2. But $f(x)=1/x$ is not defined at $x=0$: it is not continuous on $[-1,1]$, and $x=0$ is a vertical asymptote (M1 A1).
3. $1/x$ is never zero for any non-zero $x$, so there is no root. The rule needs continuity on the whole interval.

### Example 4: a correct conclusion with faulty reasoning (3 marks)

$f(x)=x^2-3x+2.5$. A student tests $x=1$ and $x=2$, gets $f(1)=0.5$ and $f(2)=0.5$, and concludes "same sign, so there is no root between 1 and 2". Comment on this answer.

1. The values are correct: $f(1)=1-3+2.5=0.5$ and $f(2)=4-6+2.5=0.5$ (B1).
2. The conclusion happens to be right, but the reasoning is wrong: the same sign at the endpoints does not rule out a root, because the curve could dip below the axis between them (B1).
3. A valid proof that there is no root: complete the square, $f(x)=(x-1.5)^2+0.25$, so $f(x)\ge 0.25>0$ for all $x$ and the discriminant is $9-10=-1<0$: no real roots (B1).

## Exam technique and mark-scheme wording

- Questions often say "Explain why the change-of-sign method may fail to locate this root" or "The change of sign method is used on $[1,2]$. State one problem with this interval." The mark is for naming the specific reason, not the generic rule: "the curve touches the axis / two roots in the interval / the function is not continuous / the root is at an endpoint".
- If asked to "show that the equation has a root in $(a,b)$", you must show continuity and opposite signs; if the function is undefined somewhere inside, the statement is wrong and the expected answer explains that.
- To repair a failed search, answer with a method: sketch the graph, find the turning points by solving $f'(x)=0$, split the interval, or choose an interval where $f$ is monotonic.
- "State one limitation of the change-of-sign method" is a 1-mark answer: for example, it cannot detect repeated roots, or it may miss two roots in the same interval, or it needs a continuous function.

## Common examiner mistakes

1. Writing "same signs, so there is no root". Correct: same signs prove nothing either way; the roots may be even in number or repeated.
2. Writing "sign change, so there is a root" without stating continuity. Correct: a sign change across an asymptote is not a root.
3. Forgetting to test the endpoints when $f(a)=0$ or $f(b)=0$.
4. Checking a wide interval that contains two roots and reporting "no root". Correct: narrow the interval or split it at the turning point.
5. Saying a repeated root "does not exist" because the sign does not change. Correct: it exists and the curve touches the axis there; use $f(a)=0$ and $f'(a)=0$.
6. Finding a sign change across an asymptote and treating the asymptote as a root. Correct: exclude points where $f$ is undefined.
7. Rounding intermediate function values too early, so a small sign change is lost.
8. Thinking the change-of-sign rule can find all roots of any equation. Correct: it proves existence of at least one root under continuity, nothing more.

## Self-check quiz

1. State why the change-of-sign method fails to find the root of $f(x)=(x-3)^2$.
2. $f(x)=1/x$. Explain why $f(-1)<0$ and $f(1)>0$ does not show that $f(x)=0$ has a root.
3. $f(x)=x^2-4x+3.2$. Evaluate $f(1)$ and $f(3)$ and comment, then find the roots.
4. What condition on $f'(x)$ guarantees at most one root in an interval?
5. Why is a root at $x=a$ with $f'(a)=0$ not detected by a sign change?
6. Give two different reasons a change-of-sign search can miss a root.
7. $f(x)=(x-1)^2-0.0001$. Explain why testing $x=0.9$ and $x=1.1$ fails.

```youtube
id: QGN9z7cX-1s
title: Roots - Change of sign method : Edexcel Core Maths C3 January 2012 Q6a : ExamSolutions
channel: ExamSolutions
```

## Self-check answers

1. $f(x)=(x-3)^2\ge 0$ for all $x$, and $f(3)=0$: the curve touches the $x$-axis at $x=3$ with the same sign (positive) on both sides, so there is no sign change (B1 B1).
2. $1/x$ is not continuous on $[-1,1]$: it is undefined at $x=0$, where it has a vertical asymptote (M1 A1); $1/x$ is never zero, so no root exists (B1).
3. $f(1)=0.2>0$ and $f(3)=0.2>0$ (B1): same sign, so the simple test does not locate roots; the minimum is at $x=2$ with $f(2)=-0.8<0$ (M1); roots at $x=1.2$ and $x=2.8$ (A1) (solve $x^2-4x+3.2=0$ or factorise $(x-1.2)(x-2.8)$).
4. $f'(x)$ having constant sign on the interval (always positive or always negative), so $f$ is monotonic (B1 B1).
5. At a repeated root the curve touches the axis and turns back: $f$ has the same sign on both sides (B1); a sign change requires the curve to cross the axis (B1).
6. Any two of: repeated root (touching); two roots in the same interval; discontinuity/asymptote in the interval; root at an endpoint; values rounded too heavily (B1 each).
7. $f(0.9)=0.0099$ and $f(1.1)=0.0099$ are both positive (B1), so there is no sign change on $[0.9,1.1]$; but the curve dips below zero between the roots $0.99$ and $1.01$, which the wide interval hides (B1); narrower intervals around $x=1$ are needed (B1).
