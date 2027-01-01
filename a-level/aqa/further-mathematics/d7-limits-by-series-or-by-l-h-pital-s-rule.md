**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D7.

## What you need to know

A **limit** is the value a function approaches as its input gets close to some number. We write
$$\lim_{x\to a} f(x)=L.$$
This means: take $x$ as close to $a$ as we like (but not equal to $a$), and $f(x)$ gets as close to $L$ as we like. The function does not need to be defined at $x=a$; only the journey towards $a$ matters.

When you substitute $x=a$ and get a finite number, the function is continuous there and the limit is just that value. Trouble arises only when substitution gives no answer. The two **indeterminate forms** are
$$\frac{0}{0} \qquad\text{and}\qquad \frac{\infty}{\infty}.$$
Such a result does not mean the limit fails to exist. It means the top and bottom are racing to zero (or infinity) at the same time, and the limit is decided by how fast each one gets there.

**Analogy:** two people walk towards a door and both reach it at the same moment. Their positions are both zero at that moment, so "position divided by position" is $0/0$. What we can still measure is their speeds: the ratio of positions as they near the door settles to the ratio of their speeds. L'Hôpital's rule is exactly this idea: replace each position by its speed.

There are two tools, and each exam question uses one of them (some questions allow either).

### Tool 1: limits by series

Near $x=0$, a function can be replaced by its **Maclaurin series** (see D5 and D6). The standard ones are:
$$e^x=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots,\qquad \sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots,\qquad \cos x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots,$$
$$\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots\ (-1<x\le 1),\qquad (1+x)^n=1+nx+\frac{n(n-1)}{2!}x^2+\cdots.$$
If you substitute $kx$ for $x$, every $x$ becomes $kx$; for example $\sin 3x=3x-\dfrac{(3x)^3}{6}+\cdots=3x-\frac{9}{2}x^3+\cdots$.

**Numbered method (limits by series, $x\to 0$):**

1. Substitute $x=0$ to confirm the form is $0/0$.
2. Expand the numerator and the denominator in powers of $x$, using the standard series above.
3. Expand far enough that the first power that does not cancel appears. If every term up to $x^2$ cancels, expand one more power.
4. Cancel the common power of $x$ from top and bottom.
5. Let $x\to 0$. Every remaining term containing $x$ tends to $0$, leaving the constant fraction.

For example, $\displaystyle\lim_{x\to0}\frac{\sin x-x}{x^3}$: $\sin x-x=\left(x-\frac{x^3}{6}+\cdots\right)-x=-\frac{x^3}{6}+\cdots$, so the fraction is $\frac{-x^3/6+\cdots}{x^3}=-\frac{1}{6}+\cdots$, which tends to $-\frac{1}{6}$. Terms in $\cdots$ are killed by the $x^3$ and tend to $0$.

Series are best when $x\to 0$ and the functions are ones whose series you know. They also show *why* a limit takes its value: the first surviving power decides it.

### Tool 2: L'Hôpital's rule

**L'Hôpital's rule.** If $\displaystyle\lim_{x\to a}\frac{f(x)}{g(x)}$ has the form $\dfrac{0}{0}$ or $\dfrac{\infty}{\infty}$, and $f$ and $g$ are differentiable near $a$ with $g'(x)\ne 0$ near $a$, then
$$\lim_{x\to a}\frac{f(x)}{g(x)}=\lim_{x\to a}\frac{f'(x)}{g'(x)},$$
provided the limit on the right exists (or is $\pm\infty$). The same rule holds as $x\to\pm\infty$ or for one-sided limits.

Key points about using it:

1. **Check the form first.** It applies only to $\frac00$ or $\frac\infty\infty$. Writing it for a form such as $\frac{2}{0}$ or $\frac{1}{\infty}$ is an error.
2. **Differentiate top and bottom separately.** It is *not* the quotient rule: $\dfrac{f}{g}$ becomes $\dfrac{f'}{g'}$, not $\dfrac{f'g-fg'}{g^2}$.
3. **Repeat only while the form persists.** Differentiate again only if the new fraction is still $\frac00$ or $\frac\infty\infty$.
4. **Stop and read the answer** when substitution gives a finite value.
5. **Rewrite other indeterminate forms** before using it. For example, $x\ln x$ as $x\to0^+$ is $0\cdot(-\infty)$, which is not a quotient: write it as $\dfrac{\ln x}{1/x}$ to obtain $\dfrac{\infty}{\infty}$.

For example, $\displaystyle\lim_{x\to0}\frac{e^x-1-x}{x^2}$: at $x=0$ this is $\frac{1-1-0}{0}=\frac00$. Differentiate top and bottom: $\dfrac{e^x-1}{2x}$. At $x=0$ this is again $\frac00$, so differentiate again: $\dfrac{e^x}{2}$, which tends to $\frac12$. So the limit is $\frac12$.

### Which tool should I use?

- $x\to0$ and the series are known (polynomials, $e^{kx}$, $\sin$, $\cos$, $\ln(1+x)$): **series** is usually quicker and safer.
- General $x\to a$ with $a\ne 0$, or $x\to\pm\infty$: **L'Hôpital** is usually the tool.
- Do not use L'Hôpital to prove $\displaystyle\lim_{x\to0}\frac{\sin x}{x}=1$: the derivative of $\sin x$ is itself found from that limit, so the argument would go in a circle. That limit is a standard result established from geometry or series.

## Key terms

| Term | Meaning |
| --- | --- |
| Limit | The value $L$ that $f(x)$ approaches as $x$ approaches $a$, written $\lim_{x\to a}f(x)=L$ |
| One-sided limit | Limit as $x$ approaches $a$ from above ($x\to a^+$) or below ($x\to a^-$) only |
| Indeterminate form | A result such as $\frac00$ or $\frac\infty\infty$ that needs further work to evaluate |
| $\frac00$ form | Both numerator and denominator tend to $0$; the limit is decided by their relative rates |
| $\frac\infty\infty$ form | Both numerator and denominator tend to $\pm\infty$ |
| Maclaurin series | $f(x)=f(0)+xf'(0)+\frac{x^2}{2!}f''(0)+\cdots$, used for limits as $x\to0$ |
| Standard series | $e^x$, $\sin x$, $\cos x$, $\ln(1+x)$, $(1+x)^n$, known by heart |
| Leading term | First power of $x$ that survives cancellation; it fixes the limit |
| L'Hôpital's rule | $\lim\frac{f}{g}=\lim\frac{f'}{g'}$ for $\frac00$ or $\frac\infty\infty$ forms |
| Differentiate separately | Apply $\frac{d}{dx}$ to numerator and denominator each on its own |
| Repeated application | Using the rule again when the new ratio is still indeterminate |
| Rewriting a product | Turning $f\cdot g$ into $\frac{f}{1/g}$ or $\frac{g}{1/f}$ to get a quotient |
| Circular reasoning | Using L'Hôpital to find a limit that the derivative itself depends on |
| $\to$ | "Tends to": the value the expression approaches |

## Worked examples

### Example 1 (3 marks)

Find $\displaystyle\lim_{x\to0}\frac{e^{2x}-1-2x}{x^2}$.

1. At $x=0$: numerator $\frac{1-1-0}{0}$, form $\frac00$ **(B1)**.
2. $e^{2x}=1+2x+\dfrac{(2x)^2}{2!}+\dfrac{(2x)^3}{3!}+\cdots=1+2x+2x^2+\dfrac{4}{3}x^3+\cdots$ **(M1)**.
3. Numerator $=(1+2x+2x^2+\cdots)-1-2x=2x^2+\cdots$.
4. Fraction $=\dfrac{2x^2+\cdots}{x^2}=2+\cdots$, and as $x\to0$ this tends to $2$ **(A1)**.

### Example 2 (4 marks)

Use L'Hôpital's rule to find $\displaystyle\lim_{x\to0}\frac{1-\cos 3x}{x^2}$.

1. At $x=0$: $\dfrac{1-\cos 0}{0}=\dfrac00$ **(B1)**.
2. Differentiate numerator and denominator separately: $\dfrac{3\sin 3x}{2x}$ **(M1)**.
3. At $x=0$ this is still $\dfrac00$. Apply the rule again: $\dfrac{9\cos 3x}{2}$ **(M1)**.
4. At $x=0$ this is $\dfrac{9\times 1}{2}=\dfrac{9}{2}$ **(A1)**.

Check by series: $1-\cos 3x=1-\left(1-\frac{(3x)^2}{2}+\cdots\right)=\frac{9x^2}{2}+\cdots$, so the limit is $\frac92$.

### Example 3 (3 marks)

Find $\displaystyle\lim_{x\to0}\frac{\sin x-x+\dfrac{x^3}{6}}{x^5}$.

1. Form at $x=0$: $\frac00$.
2. $\sin x=x-\dfrac{x^3}{6}+\dfrac{x^5}{120}-\cdots$ **(M1)**.
3. Numerator $=\left(x-\frac{x^3}{6}+\frac{x^5}{120}-\cdots\right)-x+\frac{x^3}{6}=\dfrac{x^5}{120}-\cdots$ **(M1)**.
4. Fraction $=\dfrac{x^5/120+\cdots}{x^5}=\dfrac{1}{120}+\cdots$, so the limit is $\dfrac{1}{120}$ **(A1)**.

One mark is for expanding to the $x^5$ term (not stopping at $x^3$).

### Example 4 (3 marks)

Find $\displaystyle\lim_{x\to 0^+} x^2\ln x$.

1. As $x\to0^+$, this is $0\times(-\infty)$, not a quotient. Rewrite it as $\dfrac{\ln x}{x^{-2}}$ **(M1)**.
2. Now it is $\dfrac{-\infty}{\infty}$. L'Hôpital: $\dfrac{1/x}{-2x^{-3}}=-\dfrac{x^2}{2}$ **(M1)**.
3. As $x\to0^+$, $-\dfrac{x^2}{2}\to 0$. So the limit is $0$ **(A1)**.

L'Hôpital also works for $\displaystyle\lim_{x\to\infty}\frac{\ln x}{x}$: form $\frac\infty\infty$, so the limit is $\displaystyle\lim_{x\to\infty}\frac{1/x}{1}=\lim_{x\to\infty}\frac1x=0$.

## Exam technique and mark-scheme wording

- **Always state the form first.** Write "as $x\to0$ the expression has the form $\frac00$" to earn the start mark and to show the rule is allowed.
- **Name the tool** you are using: "Using the Maclaurin expansion of $\sin x$…" or "Applying L'Hôpital's rule…".
- **Series route:** write the expansion explicitly and then substitute it. Mark schemes give **M1** for the correct expansion, **M1** for substituting and cancelling, **A1** for the final value. Expanding too few terms loses the answer mark.
- **L'Hôpital route:** each application earns **M1** for differentiating numerator and denominator separately; the final value earns **A1**. If you write the quotient rule derivative you score 0.
- **"Hence" or "show that"** questions expect the method stated in the previous part. If the previous part gave a series, use it rather than L'Hôpital.
- **Exact values:** leave answers as exact fractions or multiples of $\pi$ unless the question asks for a decimal.
- **AO2/AO3 wording:** for "explain why L'Hôpital's rule cannot be used on …", say "the expression is not of the form $\frac00$ or $\frac\infty\infty$" or "the limit is needed to find the derivative being used".
- **Limits at infinity:** say what happens to each term, e.g. "$\frac{1}{x}\to0$ as $x\to\infty$". Do not just write the answer with no working.

## Common examiner mistakes

1. **Using L'Hôpital on a form that is not indeterminate.** For $\displaystyle\lim_{x\to0}\frac{\cos x}{x}$ the form is $\frac10$, and the limit is not $0$; check the form before differentiating.
2. **Applying the quotient rule.** L'Hôpital replaces $\frac{f}{g}$ by $\frac{f'}{g'}$, differentiating top and bottom separately. $\frac{f'g-fg'}{g^2}$ is wrong here.
3. **Differentiating only the top or only the bottom.** Both must be differentiated in each application.
4. **Stopping the series too early.** In $\frac{\sin x-x+x^3/6}{x^5}$ the $x$ and $x^3$ terms cancel, so you must expand to $x^5$; stopping at $x^3$ gives 0 instead of $\frac{1}{120}$.
5. **Sign slips in the standard series.** $\cos x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots$ has alternating signs, and $\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots$ starts with a plus $x$. Write the signs carefully.
6. **Forgetting to substitute $kx$ properly.** $\sin 3x=3x-\frac{(3x)^3}{6}+\cdots=3x-\frac{9}{2}x^3+\cdots$, not $3x-\frac{3x^3}{6}+\cdots$. Each power of $x$ is multiplied by $(3)^n$.
7. **Forgetting to rewrite a product before L'Hôpital.** $x\ln x$ as $x\to0^+$ must become $\frac{\ln x}{1/x}$; applying L'Hôpital to $x\ln x$ directly has no meaning.
8. **Using L'Hôpital to "prove" $\lim_{x\to0}\frac{\sin x}{x}=1$.** That argument is circular because the derivative of $\sin x$ comes from this limit; quote the standard limit or use series.

## Self-check quiz

1. Find $\displaystyle\lim_{x\to0}\frac{\sin 2x}{x}$.
2. Find $\displaystyle\lim_{x\to0}\frac{\tan x-x}{x^3}$.
3. Find $\displaystyle\lim_{x\to0}\frac{\cos x-1+\dfrac{x^2}{2}}{x^4}$.
4. Find $\displaystyle\lim_{x\to0}\frac{e^x-\cos x}{x}$.
5. Find $\displaystyle\lim_{x\to\infty} x e^{-x}$.
6. Find $\displaystyle\lim_{x\to0}\frac{\ln(1+2x)}{x}$.
7. Find $\displaystyle\lim_{x\to0^+} \sqrt{x}\,\ln x$.
8. Find $\displaystyle\lim_{x\to0}\frac{\sin x-x+\dfrac{x^3}{6}}{x^5}$, and explain why L'Hôpital alone would be slow here.

```youtube
id: KCslzo-K5XM
title: AQA A-Level Further Maths D7-01 Limits: Finding a Limit using Maclaurin Series Example 1
channel: TLMaths
```

```youtube
id: T2QksWBukA0
title: AQA A-Level Further Maths D7-03 Limits: Introducing l'Hôpital's Rule
channel: TLMaths
```

## Self-check answers

1. $\dfrac{\sin 2x}{x}=\dfrac{2x-\frac{(2x)^3}{6}+\cdots}{x}=2-\cdots\to \mathbf{2}$. **(M1 for $\sin 2x\approx 2x-\frac{8x^3}{6}$; A1)**.

2. $\tan x=x+\dfrac{x^3}{3}+\cdots$ (differentiate $\tan$ series or L'Hôpital). So $\dfrac{\tan x-x}{x^3}=\dfrac{x^3/3+\cdots}{x^3}\to \mathbf{\dfrac{1}{3}}$. **(M1 series; A1)**. By L'Hôpital: $\frac{\sec^2x-1}{3x^2}$ is still $\frac00$; $\frac{2\sec^2x\tan x}{6x}\to\frac{2\cdot1\cdot x}{6x}=\frac13$.

3. $\cos x=1-\dfrac{x^2}{2}+\dfrac{x^4}{24}-\cdots$, so the numerator is $\dfrac{x^4}{24}-\cdots$ and the limit is $\mathbf{\dfrac{1}{24}}$. **(M1 expand to $x^4$; A1)**.

4. At $x=0$: $\frac{1-1}{0}=\frac00$. Series: $e^x-\cos x=(1+x+\cdots)-(1-\frac{x^2}{2}+\cdots)=x+\cdots$, so the limit is $\mathbf{1}$. **(M1; A1)**. L'Hôpital: $\frac{e^x+\sin x}{1}\to1$.

5. Rewrite $xe^{-x}=\dfrac{x}{e^x}$, form $\frac\infty\infty$. L'Hôpital: $\dfrac{1}{e^x}\to \mathbf{0}$. **(M1 rewrite; M1 differentiate; A1)**.

6. $\ln(1+2x)=2x-\dfrac{(2x)^2}{2}+\cdots$, so the limit is $\mathbf{2}$. **(M1; A1)**.

7. Rewrite $\sqrt x\ln x=\dfrac{\ln x}{x^{-1/2}}$ ($\frac{-\infty}{\infty}$). L'Hôpital: $\dfrac{1/x}{-\frac12x^{-3/2}}=-2x^{1/2}\to \mathbf{0}$. **(M1 rewrite; M1 differentiate; A1)**.

8. Using the series, the limit is $\mathbf{\dfrac{1}{120}}$ as in Example 3. L'Hôpital alone needs five separate differentiations (each still $\frac00$ until the last) and is easy to get wrong, whereas the series finds the answer in one step. **(M1 series to $x^5$; A1)**
