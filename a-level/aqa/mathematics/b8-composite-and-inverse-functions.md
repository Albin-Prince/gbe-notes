**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B8.

## What you need to know

A **function** is a rule that turns each allowed input into exactly one output. We write $f(x)$ for the output of the input $x$. The **domain** is the set of all allowed inputs. The **range** is the set of all possible outputs. A function is **one-to-one** if different inputs always give different outputs. It is **many-to-one** if two or more inputs can give the same output.

**Analogy:** a function is a vending machine. One button gives one item. A one-to-one machine gives a different item for every button; a many-to-one machine can give the same item from two buttons. A composite machine is two machines joined in a row. An inverse machine runs a machine backwards.

### 1. Composite functions

The notation $fg(x)$ means $f(g(x))$: apply $g$ first, then apply $f$ to the result. Do not confuse $fg(x)$ with the product $f(x)g(x)$.

The **domain** of $fg$ is every $x$ in the domain of $g$ for which $g(x)$ lies in the domain of $f$. In general $fg(x)\ne gf(x)$: the order matters.

To find $fg(x)$:
1. Write down $g(x)$.
2. Replace every $x$ in the rule for $f$ by the whole expression $g(x)$.
3. Simplify, and state the domain.

### 2. Inverse functions

A function has an **inverse** $f^{-1}$ only if it is one-to-one on its domain. The inverse undoes $f$: $f^{-1}(f(x))=x$ and $f(f^{-1}(x))=x$.

$f^{-1}(x)$ is **not** the reciprocal $\frac{1}{f(x)}$. The index $-1$ here means "inverse function".

The graph of $y=f^{-1}(x)$ is the reflection of $y=f(x)$ in the line $y=x$. So:
- the domain of $f^{-1}$ is the range of $f$;
- the range of $f^{-1}$ is the domain of $f$;
- a point $(a,b)$ on $y=f(x)$ becomes $(b,a)$ on $y=f^{-1}(x)$.

Method to find $f^{-1}(x)$:
1. Write $y=f(x)$.
2. Swap $x$ and $y$ (so $x=f(y)$).
3. Rearrange to make $y$ the subject.
4. Replace $y$ by $f^{-1}(x)$ and state the domain of $f^{-1}$ (the range of $f$).

### 3. Restricting the domain

A many-to-one function (for example $f(x)=x^2$ on all real numbers) has no inverse. To give it an inverse, **restrict the domain** to an interval on which it is one-to-one. For $f(x)=x^2$:
- on $x\ge 0$, the inverse is $f^{-1}(x)=\sqrt{x}$ for $x\ge 0$;
- on $x\le 0$, the inverse is $f^{-1}(x)=-\sqrt{x}$ for $x\ge 0$.

The restricted domain must be chosen so the function is one-to-one, and it must be stated.

### 4. Self-inverse functions

If $f^{-1}(x)=f(x)$, the function is its own inverse. For example $f(x)=\frac{1}{x}$ and $f(x)=\frac{3}{x}$ are self-inverse. You can check by showing $f(f(x))=x$.

## Key terms

| Term | Meaning |
| --- | --- |
| Function | A rule giving exactly one output for each allowed input |
| Domain | The set of allowed inputs |
| Range | The set of possible outputs |
| Mapping | The pairing of an input with its output |
| One-to-one | Different inputs give different outputs; has an inverse |
| Many-to-one | Two or more inputs can give the same output |
| Composite function $fg(x)$ | The function $f(g(x))$: $g$ first, then $f$ |
| Inverse function $f^{-1}$ | The function that undoes $f$; exists only if $f$ is one-to-one |
| Restriction of domain | Reducing the domain to an interval where $f$ is one-to-one |
| Reflection in $y=x$ | The graph of $y=f^{-1}(x)$ is the mirror image of $y=f(x)$ in this line |
| Self-inverse | A function with $f^{-1}(x)=f(x)$ |

## Worked examples

### Example 1: composite functions (4 marks)

$f(x)=2x+3$ and $g(x)=x^2-1$. Find $fg(x)$ and $gf(x)$, and evaluate $fg(2)$ and $gf(2)$.

1. $fg(x)=f(g(x))=f(x^2-1)=2(x^2-1)+3=2x^2+1$. (M1 A1)
2. $gf(x)=g(f(x))=g(2x+3)=(2x+3)^2-1=4x^2+12x+8$. (M1 A1)
3. $fg(2)=2(4)+1=9$ and $gf(2)=16+24+8=48$. The two orders give different answers.

### Example 2: inverse of a quadratic on a restricted domain (5 marks)

$f(x)=x^2-4x+7$ for $x\ge 2$. Find $f^{-1}(x)$ and state its domain.

1. Let $y=x^2-4x+7$. Complete the square: $y=(x-2)^2+3$. (M1)
2. Swap: $x=(y-2)^2+3$, so $(y-2)^2=x-3$. (M1)
3. Since $x\ge 2$, $y\ge 2$, so take the positive square root: $y=2+\sqrt{x-3}$. (A1)
4. So $f^{-1}(x)=2+\sqrt{x-3}$. (A1)
5. The range of $f$ is $f(x)\ge 3$, so the domain of $f^{-1}$ is $x\ge 3$. (A1)

### Example 3: inverse of a rational function (5 marks)

$f(x)=\frac{x+3}{x-2}$ for $x\ne 2$. Find $f^{-1}(x)$ and state its domain.

1. Let $y=\frac{x+3}{x-2}$. Swap: $x=\frac{y+3}{y-2}$. (M1)
2. Multiply by $y-2$: $x(y-2)=y+3$, so $xy-2x=y+3$. (M1)
3. Collect $y$: $xy-y=2x+3$, so $y(x-1)=2x+3$. (M1)
4. Divide: $y=\frac{2x+3}{x-1}$. (A1)
5. So $f^{-1}(x)=\frac{2x+3}{x-1}$ for $x\ne 1$. (A1)

### Example 4: solving with a composite function (4 marks)

$f(x)=x^2$ and $g(x)=x+1$. Solve $fg(x)=gf(x)$.

1. $fg(x)=f(x+1)=(x+1)^2$ and $gf(x)=g(x^2)=x^2+1$. (M1)
2. $(x+1)^2=x^2+1$ gives $x^2+2x+1=x^2+1$. (M1)
3. So $2x=0$ and $x=0$. (A1)
4. Check: $fg(0)=1$ and $gf(0)=1$. The only solution is $x=0$. (A1)

## Exam technique and mark-scheme wording

- "Find $fg(x)$" needs the bracket $f(g(x))$ shown or implied by the substitution. The method mark is for substituting $g(x)$ into $f$; the accuracy mark is for the simplified expression.
- "Find the inverse function" wants the steps: write $y=\dots$, swap, rearrange, state $f^{-1}(x)=\dots$. Write $f^{-1}(x)$ clearly; $f^{-1}$ alone is not an answer.
- Always give the **domain** of the inverse when the question says "state its domain" or "state the range". Domain of $f^{-1}$ = range of $f$.
- When restricting a domain to make an inverse, choose an interval on one side of the vertex (for a quadratic) and say "for $x\ge\dots$".
- "Explain why $f$ has no inverse" needs the key word: "many-to-one", or "fails the horizontal line test".
- Do not write $f^{-1}(x)=\frac{1}{f(x)}$. Do not assume $fg=gf$.

## Common examiner mistakes

1. Writing $fg(x)=f(x)g(x)$. Correct: $fg(x)=f(g(x))$, the function $f$ applied to $g(x)$.
2. Writing $f^{-1}(x)=\frac{1}{f(x)}$. Correct: the inverse function undoes $f$.
3. Applying the functions in the wrong order: $fg$ means $g$ first, then $f$.
4. Forgetting to state the domain of $f^{-1}$, or giving the domain of $f$ instead.
5. Taking $\pm\sqrt{\phantom{x}}$ after completing the square when the restricted domain makes only one sign valid.
6. Saying a function has an inverse when it is many-to-one on the given domain.
7. Swapping $x$ and $y$ but then not rearranging to make $y$ the subject.

## Self-check quiz

1. $f(x)=3x-1$ and $g(x)=x^2$. Find $fg(x)$.
2. $f(x)=x^2+2$ for $x\ge 0$. Find $f^{-1}(x)$ and state its domain.
3. $f(x)=\frac{4}{x}$ for $x\ne 0$. Find $f^{-1}(x)$.
4. $f(x)=2x+5$. Show that $f^{-1}(x)=\frac{x-5}{2}$.
5. Explain why $f(x)=x^2-6x+5$ has no inverse on all real numbers.
6. The graph of $y=f(x)$ passes through $(3,8)$. Which point lies on $y=f^{-1}(x)$?
7. $f(x)=x+2$ and $g(x)=3x$. Find $gf(x)$ and $fg(x)$.
8. $f(x)=(x-1)^2$ for $x\ge 1$. Solve $f^{-1}(x)=5$.

```youtube
id: 6IWs2zwBIEc
title: A-Level Maths: B8-08 Functions: Introducing Composite Functions
channel: TLMaths
```

```youtube
id: _j_l9-YflWc
title: A-Level Maths: B8-12 Functions: Finding an Inverse Function
channel: TLMaths
```

## Self-check answers

1. $fg(x)=f(x^2)=3x^2-1$.
2. $y=x^2+2$ gives $x=\pm\sqrt{y-2}$. Since $x\ge 0$, $f^{-1}(x)=\sqrt{x-2}$ with domain $x\ge 2$.
3. $y=\frac{4}{x}$ gives $x=\frac{4}{y}$, so $f^{-1}(x)=\frac{4}{x}$ for $x\ne 0$. The function is self-inverse.
4. $y=2x+5$ gives $x=\frac{y-5}{2}$. So $f^{-1}(x)=\frac{x-5}{2}$. Check: $f\left(\frac{x-5}{2}\right)=2\cdot\frac{x-5}{2}+5=x$.
5. $f(x)$ is many-to-one: for example $f(1)=f(5)=0$. So no inverse exists on all real numbers; restrict to $x\ge 3$ or $x\le 3$.
6. $(8,3)$.
7. $gf(x)=g(x+2)=3x+6$ and $fg(x)=f(3x)=3x+2$.
8. $f^{-1}(x)=1+\sqrt{x}$, so $1+\sqrt{x}=5$ gives $\sqrt{x}=4$ and $x=16$.
