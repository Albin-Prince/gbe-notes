**Specification:** OCR A Level Mathematics A H240 — 1.02v Inverse and composite functions (Algebra and functions).

## What you need to know

Two functions can be combined in two different ways: you can apply one and then the other (**composition**), or you can undo a function (**inverse**). Both ideas depend on one rule: each input has exactly one output.

**Analogy:** a function is like a set of directions from home to school. Composing $f\!g$ means "follow directions $g$, then directions $f$". The inverse $f^{-1}$ is the route back home: it undoes every step of $f$ in reverse order.

### Composite functions

The **composite function** $fg(x)$ means $f(g(x))$: apply $g$ first, then $f$. Write $fg$ with no space and no dot: it is **not** $f \times g$.

- The **domain of $fg$** is the set of $x$ such that $x$ is in the domain of $g$ **and** $g(x)$ is in the domain of $f$.
- In general $fg(x) \ne gf(x)$: order matters.
- For example, if $f(x)=2x+3$ and $g(x)=x^2$, then $fg(x)=2x^2+3$ but $gf(x)=(2x+3)^2$.

Steps to build a composite:

1. Write the output of the inner function, $g(x)$.
2. Replace every $x$ in the rule for $f$ by that whole expression.
3. Simplify.
4. Check the domain: start from the domain of the inner function and remove any inputs that make the composite undefined.

Example with a restriction: $f(x)=\ln x$ and $g(x)=x-2$. Then $fg(x)=\ln(x-2)$, which needs $x-2>0$, so the domain of $fg$ is $x>2$ even though the domain of $f$ alone is $x>0$.

### Inverse functions

The **inverse function** $f^{-1}$ undoes $f$: if $f(a)=b$ then $f^{-1}(b)=a$. It exists **only if $f$ is one-one**, because each output must come from exactly one input.

- The domain of $f^{-1}$ is the range of $f$; the range of $f^{-1}$ is the domain of $f$.
- $ff^{-1}(x)=x$ for $x$ in the domain of $f^{-1}$, and $f^{-1}f(x)=x$ for $x$ in the domain of $f$.
- The graph of $y=f^{-1}(x)$ is the reflection of $y=f(x)$ in the line $y=x$.
- $f^{-1}(x)$ means the inverse, **not** $\frac{1}{f(x)}$. Write $\frac{1}{f(x)}$ as $(f(x))^{-1}$ only if you say so.

Steps to find an inverse:

1. Check (or be told) that $f$ is one-one.
2. Write $y=f(x)$.
3. Rearrange to make $x$ the subject.
4. Replace $y$ by $x$: the result is $f^{-1}(x)$.
5. State the domain of $f^{-1}$ as the range of $f$.

If a function is many-one, a domain restriction can make it one-one. For $f(x)=x^2-4$ with domain $x \ge 0$: $y=x^2-4$ gives $x=\sqrt{y+4}$ (positive root only), so $f^{-1}(x)=\sqrt{x+4}$ with domain $x \ge -4$.

A function can be its own inverse (self-inverse): $f(x)=\frac{1}{x}$ for $x \ne 0$ has $f^{-1}(x)=\frac{1}{x}$, and its graph is unchanged by reflection in $y=x$.

### Solving equations with composites and inverses

- To solve $fg(x)=k$, first apply $f^{-1}$ (if $f$ is one-one) or solve $f(g(x))=k$ by working from the outside in.
- To solve $f^{-1}(x)=k$, apply $f$ to both sides: $x=f(k)$.
- Always check whether the solution lies in the domain.

## Key terms

| Term | Meaning |
| --- | --- |
| Composite function | $fg(x)=f(g(x))$: apply $g$, then $f$ |
| Inverse function | $f^{-1}$: the function that undoes $f$ |
| One-one function | Different inputs give different outputs, so an inverse exists |
| Restriction | A smaller domain that makes a many-one function one-one |
| Reflection in $y=x$ | The graph relation between $f$ and $f^{-1}$ |
| Self-inverse | A function equal to its own inverse |
| Domain of $fg$ | Inputs in the domain of $g$ with $g(x)$ in the domain of $f$ |
| $ff^{-1}(x)=x$ | Inverse property: undoing and doing returns the input |
| Range | The set of outputs; the domain of the inverse |
| Mapping | The pairing of inputs with outputs |

## Worked examples

### Example 1: composite functions and a domain (4 marks)

$f(x)=2x+3$ and $g(x)=\dfrac{1}{x-1}$ for $x \ne 1$. Find $fg(x)$ and $gf(x)$, and state the domain of $fg$.

1. $fg(x)=f(g(x))=2\left(\dfrac{1}{x-1}\right)+3=\dfrac{2}{x-1}+3$ (M1, A1).
2. $gf(x)=g(2x+3)=\dfrac{1}{(2x+3)-1}=\dfrac{1}{2x+2}$ (A1).
3. $g$ needs $x \ne 1$; $g(x)$ is never $0$ (a reciprocal), so $g(x)$ always lies in the domain of $f$. Domain of $fg$: $x \ne 1$ (B1).

### Example 2: finding an inverse (4 marks)

Find $f^{-1}(x)$ for $f(x)=x^2+2x$ with domain $x \ge -1$, and state its domain.

1. Let $y=x^2+2x=(x+1)^2-1$ (M1).
2. Rearrange: $(x+1)^2=y+1$, so $x+1=\pm\sqrt{y+1}$ (M1).
3. Since $x \ge -1$, take the positive root: $x=-1+\sqrt{y+1}$ (A1).
4. So $f^{-1}(x)=-1+\sqrt{x+1}$ for $x \ge -1$ (A1). (Check: $x \ge -1$ makes the range of $f$ equal to $f(x) \ge -1$.)

### Example 3: solving an equation using an inverse (3 marks)

$f(x)=e^{2x}$. Solve $f^{-1}(x)=3$.

1. Apply $f$ to both sides: $x=f(3)=e^{6}$ (M1, A1).
2. Check: $f^{-1}(x)=\tfrac12\ln x$, and $\tfrac12\ln(e^6)=3$ ✓ (B1).

## Exam technique and mark-scheme wording

- "Write down" means no working needed; "Find" or "Show that" needs every step.
- In "find the domain of $fg$", show **both** conditions: the domain of $g$ and the condition $g(x)$ in the domain of $f$. A common answer only quotes one.
- For "show that $f^{-1}(x)=\dots$", the marks are for the rearrangement (M1) and the correct final form with the domain (A1).
- "Explain why $f$ does not have an inverse" needs the reason: "$f$ is many-one, e.g. $f(a)=f(b)$ with $a \ne b$".
- When asked to "sketch $y=f^{-1}(x)$", reflect the given graph in $y=x$, draw the line $y=x$, and label the new intercepts.
- For solving $fg(x)=k$ with a ln or exp, state the domain check at the end.
- Deduction marks (A1) are lost if the domain is left out when the question says "state its domain".

## Common examiner mistakes

1. Writing $f^{-1}(x)=\dfrac{1}{f(x)}$. Correct: $f^{-1}$ undoes $f$; use the rearrangement method.
2. Treating $fg(x)$ as $f(x)\times g(x)$. Correct: $fg(x)=f(g(x))$ with $g$ first.
3. Applying $f$ before $g$ in $fg$. Correct: work from the inside out.
4. Forgetting to restrict the domain of $f^{-1}$ to the range of $f$. Correct: state it.
5. Losing the negative root wrongly when inverting $x^2$ with no domain restriction. Correct: when the domain is given as $x \ge -1$, choose the positive root and say why.
6. Assuming $fg=gf$. Correct: test with a number or simplify both; they usually differ.
7. Writing $x \ne 1$ as "$x > 1$". Correct: the exclusion is $x \ne 1$.

## Self-check quiz

1. $f(x)=3x-2$ and $g(x)=x^2+1$. Find $fg(x)$ and $gf(x)$.
2. Find $f^{-1}(x)$ for $f(x)=4x+7$.
3. $f(x)=x^2-9$ with domain $x \ge 0$. Find $f^{-1}(x)$ and its domain.
4. Explain why $f(x)=x^2+3$, domain $x \in \mathbb{R}$, has no inverse.
5. $f(x)=\ln x$ and $g(x)=2x-4$. Find $fg(x)$ and its domain.
6. Show that $f(x)=\dfrac{3}{x}$ with domain $x \ne 0$ is self-inverse.
7. Solve $f^{-1}(x)=2$ where $f(x)=x^2+1$, $x \ge 0$.

```youtube
id: PFyN9_DI95U
title: A-Level Maths: B8-11 Functions: Introducing Inverse Functions and Restricting the Domain
channel: TLMaths
```

## Self-check answers

1. $fg(x)=3(x^2+1)-2=3x^2+1$ (A1); $gf(x)=(3x-2)^2+1=9x^2-12x+5$ (A1).
2. $y=4x+7 \Rightarrow x=\frac{y-7}{4}$ (M1), so $f^{-1}(x)=\frac{x-7}{4}$ (A1).
3. $y=x^2-9 \Rightarrow x=\sqrt{y+9}$ since $x \ge 0$ (M1, A1); $f^{-1}(x)=\sqrt{x+9}$ with domain $x \ge -9$ (the range of $f$) (A1).
4. $f(2)=f(-2)=7$: many-one (1 mark), so no inverse on $\mathbb{R}$ (1 mark).
5. $fg(x)=\ln(2x-4)$ (A1); needs $2x-4>0$, so $x>2$ (B1).
6. Let $y=\frac{3}{x}$; then $x=\frac{3}{y}$ (M1), so $f^{-1}(x)=\frac{3}{x}=f(x)$ (A1).
7. Apply $f$: $x=f(2)=2^2+1=5$ (M1, A1).
