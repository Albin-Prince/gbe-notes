**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D8.

## What you need to know

An **inequality** is a statement that one expression is larger (or smaller) than another. To **solve** an inequality is to find every value of $x$ that makes it true. The answer is a **solution set**, written as an inequality such as $x<-2$ or $1<x\le 3$, or as an interval such as $(-\infty,-2)\cup(1,3]$.

This note deals with inequalities involving cubic and quartic polynomials, and with fractions whose numerator and denominator are polynomials. The key idea is always the same: **the sign of a product can only change where one of its factors is zero**.

**Analogy:** imagine walking along the $x$-axis in the dark with a torch that shines above the axis. At each root you cross a line on the floor and the torch flips to the other side of the axis (above or below). A **repeated root** is like a double line on the floor: you flip twice, so you end up on the same side. The solution is simply the stretches of floor where the torch is on the side the question asks for.

### Step 1: move everything to one side

Rewrite the inequality so that one side is $0$, for example $x^3-2x^2-5x+6<0$ or $x^4-5x^2+4\ge0$. Never divide both sides by an expression containing $x$: you do not know its sign, and dividing by a negative number reverses the inequality.

### Step 2: factorise completely

Use the factor theorem and inspection, or compare coefficients. For a cubic with a known root $x=r$, divide out $(x-r)$ and factorise the remaining quadratic. For a quartic, look for a quadratic factor in $x^2$ (a **quadratic in disguise**), or use two known roots.

Every root of the factorised form is a **critical value**: a value where the expression equals $0$.

### Step 3: make a sign table or a sketch

The expression can change sign only at its critical values. Put the critical values in order on a number line; they cut it into intervals. Pick one test value in each interval, work out the sign of the expression there, and record it. A sketch uses the same information: the roots are the $x$-intercepts, and the sign of the leading term tells you the behaviour at the two ends.

- **Cubic** $ax^3+\cdots$: if $a>0$ the graph rises to the right (positive for large positive $x$) and falls to the left (negative for large negative $x$). If $a<0$, the reverse.
- **Quartic** $ax^4+\cdots$: if $a>0$ both ends go up, so the expression is positive for large $|x|$ at both sides. If $a<0$, both ends go down.

### Repeated roots and the sign change rule

If a factor $(x-r)$ appears an **odd** number of times (once, three times), the sign flips when you pass through $r$. If it appears an **even** number of times (a squared factor $(x-r)^2$), the sign is the same on both sides of $r$: the curve touches the axis and turns back. At $r$ itself the expression equals $0$, so $r$ is included for $\le$ or $\ge$ but excluded for $<$ or $>$.

For example, in $(x-1)^2(x+3)>0$ the squared factor is never negative, so the sign is that of $x+3$: the solution is $x>-3$ with $x\ne1$ (at $x=1$ the expression is $0$, not positive).

### Quadratic in disguise

An expression such as $x^4-5x^2+4$ contains only even powers. Let $y=x^2$:
$$x^4-5x^2+4\ge0 \iff y^2-5y+4\ge0 \iff (y-1)(y-4)\ge0 \iff y\le1\text{ or }y\ge4.$$
Now translate back, remembering $y=x^2\ge0$:

- $x^2\le1 \iff -1\le x\le1$ (because $|x|\le1$).
- $x^2\ge4 \iff x\le-2$ or $x\ge2$ (because $|x|\ge2$).

So the solution is $x\le-2$, or $-1\le x\le1$, or $x\ge2$.

### Numbered method for cubic and quartic inequalities

1. Move every term to one side so the other side is $0$ (keep the leading coefficient positive if you can).
2. Factorise completely into linear factors (allow repeated factors).
3. List the critical values and any repeated ones.
4. Put the critical values in order and test one value in each interval; or sketch using the roots and the end behaviour.
5. Write the solution as intervals, including endpoints where the inequality is $\le$ or $\ge$, and excluding any repeated root where the inequality is strict.

### Fractional (rational) inequalities

For an inequality such as $\dfrac{x^2-4}{x-1}\le0$ or $\dfrac{2x+1}{x-3}\ge1$:

1. Move all terms to one side, so the other side is $0$. For example $\dfrac{2x+1}{x-3}-1\ge0$.
2. Combine over a single common denominator: $\dfrac{2x+1-(x-3)}{x-3}=\dfrac{x+4}{x-3}\ge0$.
3. Factorise the numerator and denominator fully.
4. Make a sign table using the zeros of the numerator (where the fraction is $0$) and the zeros of the denominator (where it is undefined).
5. **Exclude values that make the denominator zero**, always, even for $\le$ or $\ge$. Use an open endpoint there.
6. Write the solution.

For $\dfrac{x+4}{x-3}\ge0$: critical values $-4$ and $3$. Test $x=-5$: $\frac{-1}{-8}=+$; $x=0$: $\frac{4}{-3}=-$; $x=4$: $\frac{8}{1}=+$. So the fraction is non-negative for $x\le-4$ or $x>3$ (with $x=3$ excluded).

## Key terms

| Term | Meaning |
| --- | --- |
| Inequality | Statement that one expression is less than or greater than another |
| Solution set | All values of $x$ that make the inequality true |
| Critical value | A value where the expression (or a factor) is zero: a possible sign change |
| Factor theorem | If $f(r)=0$ then $(x-r)$ is a factor of $f(x)$ |
| Repeated root | Root from a squared (or higher even-power) factor; sign does not change there |
| Sign table | Number line with the sign of the expression recorded on each interval |
| Leading coefficient | Number in front of the highest power; fixes the end behaviour |
| Quadratic in disguise | Expression in $x^2$ and $x^4$ that is quadratic in $y=x^2$ |
| $|x|\le a$ | Equivalent to $-a\le x\le a$ for $a>0$ |
| Rational inequality | Inequality involving a fraction with $x$ in the denominator |
| Excluded value | Value making a denominator zero; never in the solution set |
| Interval notation | Writing the solution as $(a,b)$, $[a,b]$, $(-\infty,a]$ and so on |
| Open / closed endpoint | $<$ or $>$ gives an open endpoint; $\le$ or $\ge$ a closed one |
| End behaviour | Whether the curve is positive or negative for large positive and large negative $x$ |

## Worked examples

### Example 1 (4 marks)

Solve $x^3-2x^2-5x+6<0$.

1. Test $x=1$: $1-2-5+6=0$, so $(x-1)$ is a factor **(M1)**.
2. $x^3-2x^2-5x+6=(x-1)(x^2-x-6)=(x-1)(x-3)(x+2)$ **(M1)**.
3. Critical values $-2,1,3$. Leading coefficient is positive, so the cubic is positive for large positive $x$ and negative for large negative $x$. Test signs:
   - $x=-3$: $(-4)(-6)(-1)=-24<0$;
   - $x=0$: $(-1)(-3)(2)=6>0$;
   - $x=2$: $(1)(-1)(4)=-4<0$;
   - $x=4$: $(3)(1)(6)=18>0$.
4. The expression is negative for $x<-2$ or $1<x<3$ **(A1)**, and the roots are excluded because the inequality is strict.

Solution: $x<-2$ or $1<x<3$.

### Example 2 (4 marks)

Solve $x^4-5x^2+4\ge0$.

1. Let $y=x^2$: $y^2-5y+4\ge0$ **(M1)**.
2. $(y-1)(y-4)\ge0$, so $y\le1$ or $y\ge4$ **(M1)**.
3. $x^2\le1$ gives $-1\le x\le1$; $x^2\ge4$ gives $x\le-2$ or $x\ge2$ **(M1)**.
4. Solution: $x\le-2$, or $-1\le x\le1$, or $x\ge2$ **(A1)**.

Check at $x=0$: $0-0+4=4\ge0$, true; at $x=1.5$: $5.0625-11.25+4=-2.1875<0$, false, and $x=1.5$ is not in the solution set.

### Example 3 (3 marks)

Solve $(x-1)^2(x+3)>0$.

1. $(x-1)^2\ge0$ for all $x$, and equals $0$ only at $x=1$, so it never makes the product negative **(M1)**. The product equals $0$ at $x=1$ and $x=-3$.
2. The sign is therefore the sign of $x+3$ wherever $(x-1)^2>0$: the product is positive for $x>-3$ **(A1)**.
3. At $x=1$ the product is $0$, which is not $>0$, so $x=1$ is excluded **(A1)**.

Solution: $x>-3$ with $x\ne1$, that is $-3<x<1$ or $x>1$.

### Example 4 (4 marks)

Solve $\dfrac{x^2-4}{x-1}\le0$.

1. Factorise the numerator: $\dfrac{(x-2)(x+2)}{x-1}\le0$ **(M1)**.
2. Critical values $-2,1,2$; the denominator is zero at $x=1$, which is excluded **(B1)**.
3. Sign table:
   - $x<-2$: $\frac{(-)(-)}{(-)}=-$;
   - $-2<x<1$: $\frac{(-)(+)}{(-)}=+$;
   - $1<x<2$: $\frac{(-)(+)}{(+)}=-$;
   - $x>2$: $\frac{(+)(+)}{(+)}=+$.
4. The fraction is $\le0$ when $x\le-2$ or $1<x\le2$ **(A1)**; $x=1$ is excluded so it cannot be included at the endpoint.

## Exam technique and mark-scheme wording

- **Always factorise first.** Mark schemes give **M1** for a correct factorisation (or for a correct factor or substitution), **M1** for a correct sign table or critical values, and **A1** for correct intervals with correct endpoints. A sketch that shows the roots and the end behaviour is accepted in place of a sign table.
- **Write the critical values explicitly**: "Critical values: $x=-2, 1, 3$". This makes the sign work easy to follow and earns method marks.
- **Use the correct endpoint symbol.** Write $<$ and $\le$ in the final answer exactly as in the question. An answer using $\le$ when the question asks for $<$ loses the accuracy mark.
- **Command words:** "Solve" means find all $x$. "Find the set of values of $x$ for which…" means the same. "Show that …" expects a reason at each step, for example "since $(x-1)^2\ge0$ for all $x$".
- **Repeated roots need a reason.** State "the squared factor is non-negative, so the sign only changes at …" to earn the explanation mark.
- **Rational inequalities:** show the rearrangement to a single fraction before the sign table. Cross-multiplication by $(x-3)$ without discussing its sign scores 0, even if the final answer is right.
- **Excluded values:** write "($x\ne1$)" or use an open endpoint, and mention "the fraction is undefined at $x=1$" for the mark.
- **AO2 reasoning:** for "explain why the inequality $x^2+1>0$ holds for all real $x$", complete the square: $x^2+1\ge1>0$.

## Common examiner mistakes

1. **Cross-multiplying a rational inequality by the denominator.** Multiplying $\dfrac{x+2}{x-4}<0$ by $(x-4)$ reverses the inequality if $x-4<0$, and you do not know the sign. Move everything to one side instead.
2. **Including a value that makes the denominator zero.** In $\dfrac{x^2-4}{x-1}\le0$ the answer is $x\le-2$ or $1<x\le2$; $x=1$ must be excluded even though the inequality is $\le$.
3. **Assuming the sign changes at every root.** At a repeated root of $(x-1)^2(x+3)$ the sign does not change; the product is positive on both sides of $x=1$.
4. **Wrong end behaviour.** For $a>0$, a cubic is negative as $x\to-\infty$ and positive as $x\to+\infty$; a quartic is positive at both ends. Test a value far out if unsure.
5. **Forgetting to translate back from $y=x^2$.** Writing $1\le y\le4$ is not an answer in $x$: $1\le x^2\le4$ means $-2\le x\le-1$ or $1\le x\le2$, two separate intervals.
6. **Treating $x^2\ge4$ as $x\ge2$ only.** It means $|x|\ge2$, so $x\le-2$ or $x\ge2$.
7. **Losing the sign of the leading term when moving terms.** Solving $x^3<x^2+6x$ means solving $x^3-x^2-6x<0$; changing the side without changing signs gives the wrong inequality.
8. **Writing the solution as one interval when it is two.** For $x^3-2x^2-5x+6<0$ the answer is $x<-2$ or $1<x<3$; writing $-2<x<3$ is wrong.

## Self-check quiz

1. Solve $(x-2)(x+1)(x-3)\le0$.
2. Solve $x^3+2x^2-5x-6>0$.
3. Solve $(x-1)^2(x+3)>0$.
4. Solve $x^3\ge4x^2$.
5. Solve $x^4-3x^2-4<0$.
6. Solve $\dfrac{x+2}{x-4}<0$.
7. Solve $\dfrac{2x-1}{x+2}\ge2$.
8. Solve $x^4\ge16$.

```youtube
id: ypEHwSjuvmI
title: AQA A-Level Further Maths D8-01 Polynomial Inequalities: Introducing Cubic Inequalities
channel: TLMaths
```

## Self-check answers

1. Critical values $-1,2,3$; leading coefficient positive. Signs: $x<-1$ negative; $-1<x<2$ positive; $2<x<3$ negative; $x>3$ positive. So $x\le-1$ or $2\le x\le3$. **(M1 critical values; M1 signs; A1)**.

2. $x=2$: $8+8-10-6=0$, so $(x-2)$ is a factor: $x^3+2x^2-5x-6=(x-2)(x^2+4x+3)=(x-2)(x+1)(x+3)$. Critical values $-3,-1,2$; leading positive. Signs: $x<-3$ negative; $-3<x<-1$ positive; $-1<x<2$ negative; $x>2$ positive. Solution: $-3<x<-1$ or $x>2$. **(M1 factorise; M1 signs; A1)**.

3. $(x-1)^2\ge0$, zero only at $x=1$; the sign is that of $x+3$. Product positive when $x>-3$, but $x=1$ gives $0$, not positive. Solution: $-3<x<1$ or $x>1$. **(M1 reason; A1; A1 for excluding 1)**.

4. $x^3-4x^2\ge0 \iff x^2(x-4)\ge0$. $x^2\ge0$ always, so the product is non-negative when $x-4\ge0$ or when $x=0$. Solution: $x=0$ or $x\ge4$. **(M1 factorise; A1 for $x\ge4$; A1 for $x=0$)**.

5. $(x^2-4)(x^2+1)<0$. $x^2+1>0$ always, so need $x^2-4<0$, i.e. $x^2<4$. Solution: $-2<x<2$. **(M1 factorise; A1)**.

6. Critical values $-2$ and $4$ (denominator). Signs: $x<-2$: $\frac{-}{-}=+$; $-2<x<4$: $\frac{+}{-}=-$; $x>4$: $\frac{+}{+}=+$. Solution: $-2<x<4$. **(M1; A1)**.

7. Rearrange: $\dfrac{2x-1-2(x+2)}{x+2}\ge0 \iff \dfrac{-5}{x+2}\ge0$. The numerator is always negative, so the fraction is non-negative only when $x+2<0$: $x<-2$. ($x=-2$ is excluded.) **(M1 rearrange to single fraction; M1 signs; A1)**.

8. $x^4-16=(x^2-4)(x^2+4)\ge0$. Since $x^2+4>0$, need $x^2\ge4$, so $x\le-2$ or $x\ge2$. **(M1 factorise; A1)**.
