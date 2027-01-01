**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E1.

## What you need to know

An integral needs a finite range and a function that is defined at every point of that range. An **improper integral** breaks one of those rules: either a limit of integration is infinite (like $\int_1^\infty$), or the function blows up somewhere in the range (like $\frac1{\sqrt x}$ at $x=0$). This note teaches you how to evaluate such integrals safely, and how to decide whether they give a finite answer (**converge**) or not (**diverge**).

**Analogy:** an improper integral is like asking for the total area of a strip that never ends. You cannot measure all of it, so you measure up to a marker $b$, get an answer that depends on $b$, and then ask what that answer settles down to as the marker is moved further and further out.

Prerequisite: you already know that $\int x^n\,dx=\frac{x^{n+1}}{n+1}$ for $n\ne-1$, that $\int\frac1x\,dx=\ln\lvert x\rvert$, and that definite integrals are evaluated by substituting the limits.

### Two kinds of improper integral

1. **Infinite limit** (type 1): one or both limits are $\infty$ or $-\infty$, for example $\int_1^\infty \frac1{x^2}\,dx$.
2. **Infinite integrand** (type 2): the function is undefined at a point in the range (an asymptote), for example $\int_0^1 \frac1{\sqrt x}\,dx$ where the integrand is infinite at $x=0$.
3. An integral can be both types at once, for example $\int_0^\infty \frac1{\sqrt x}\,dx$. Deal with each problem separately.

### Method for an infinite limit

1. Replace the infinite limit by a letter, say $b$: write $\int_a^\infty f(x)\,dx$ as $\lim_{b\to\infty}\int_a^b f(x)\,dx$.
2. Find the antiderivative $F(x)$ and evaluate $\int_a^b f(x)\,dx = F(b)-F(a)$.
3. Take the limit of that expression as $b\to\infty$.
4. If the limit is a finite number, the integral **converges** to that value. If the limit is $\pm\infty$ or does not exist, the integral **diverges** (it has no finite value).

For a lower limit of $-\infty$, use $\lim_{a\to-\infty}\int_a^b f(x)\,dx$. If both limits are infinite, split at a convenient number $c$ and check both parts:

$$\int_{-\infty}^{\infty} f(x)\,dx=\int_{-\infty}^{c} f(x)\,dx+\int_{c}^{\infty} f(x)\,dx.$$

The integral converges only if **both** parts converge on their own.

### Method for an infinite integrand

Suppose the integrand is undefined at the upper limit $b$ (an asymptote at $x=b$):

$$\int_a^b f(x)\,dx=\lim_{c\to b^{-}}\int_a^c f(x)\,dx.$$

For a lower-limit asymptote at $x=a$, use $\lim_{c\to a^{+}}\int_c^b f(x)\,dx$. If the undefined point is **inside** the range, split the integral there and take a separate limit for each side. If either part diverges, the whole integral diverges.

### Worked pattern: the standard example

$$\int_1^\infty \frac1{x^2}\,dx=\lim_{b\to\infty}\left[-\frac1x\right]_1^b=\lim_{b\to\infty}\left(-\frac1b+1\right)=1.$$

The integral converges to $1$, even though the region is infinitely long. The area shrinks faster than the strip grows.

### The $p$-result

For $p>0$,

$$\int_1^\infty \frac1{x^p}\,dx=\lim_{b\to\infty}\left[\frac{x^{1-p}}{1-p}\right]_1^b \quad (p\ne1).$$

- If $p>1$, then $1-p<0$, so $b^{1-p}\to0$ and the integral converges to $\frac1{p-1}$.
- If $p<1$, then $b^{1-p}\to\infty$ and the integral diverges.
- If $p=1$, $\int_1^b\frac1x\,dx=\ln b\to\infty$, so it diverges.

So $\int_1^\infty \frac1{x^p}\,dx$ converges exactly when $p>1$. For the lower end $\int_0^1 \frac1{x^p}\,dx$ the roles reverse: it converges exactly when $p<1$.

### Before you take any limit

1. Check the integrand for asymptotes in the range (denominator zero, $\sqrt{\text{negative}}$, $\ln 0$).
2. Split at each asymptote, or replace an infinite limit by a letter.
3. Find the antiderivative first. This may need **partial fractions** (for example $\frac1{x(x+1)}=\frac1x-\frac1{x+1}$), a **substitution**, or **integration by parts**.
4. Write the limit notation in your solution **before** you evaluate. This earns method marks and shows the examiner you understand it is improper.
5. Interpret the answer: a finite value means converge; $\infty$, $-\infty$ or "no limit" means diverge. A negative value is allowed for a finite integral; it only changes sign, not convergence.

### Traps to know

- Substituting an asymptote directly (such as plugging $x=0$ into $\frac1{x^2}$) is not valid. Split the integral and use a limit.
- An odd-looking shortcut such as $\int_{-1}^{1}\frac1{x^2}\,dx=\left[-\frac1x\right]_{-1}^{1}=-2$ is **wrong**: the integrand is undefined at $x=0$. Splitting at $0$ shows both parts diverge.
- Always write $\lim_{b\to\infty}$ or $\lim_{c\to b^-}$ explicitly at least once; a bare answer with no limit notation loses marks.

## Key terms

| Term | Meaning |
| --- | --- |
| Improper integral | An integral with an infinite limit, or with an integrand undefined at a point in the range |
| Converge | The limit defining the improper integral is a finite number |
| Diverge | The limit is $\pm\infty$ or does not exist; the integral has no finite value |
| Type 1 (infinite range) | One or both limits of integration are $\pm\infty$ |
| Type 2 (infinite integrand) | The function has an asymptote inside or at an end of the range |
| Asymptote | A line the graph approaches but never meets; here a point where the integrand blows up |
| Limit variable | The letter ($b$, $c$) replacing the infinite limit before you take the limit |
| Split point | A number used to break an integral into parts that can be handled separately |
| $p$-integral | $\int_1^\infty x^{-p}\,dx$, which converges when $p>1$ |
| Antiderivative | A function $F$ with $F'(x)=f(x)$, used to evaluate the definite integral |
| Partial fractions | Splitting a fraction into simpler fractions to integrate it |
| Improper to proper | Rewriting an improper integral as a limit of proper integrals |

## Worked examples

### Example 1 (4 marks)

Evaluate $\int_0^\infty x e^{-x}\,dx$.

**Solution**

1. The range is infinite, so write a limit: $\lim_{b\to\infty}\int_0^b x e^{-x}\,dx$ (M1).
2. Integrate by parts with $u=x$ and $\frac{dv}{dx}=e^{-x}$, so $\frac{du}{dx}=1$ and $v=-e^{-x}$:
   $$\int x e^{-x}\,dx=-xe^{-x}+\int e^{-x}\,dx=-(x+1)e^{-x}.$$ (M1)
3. Apply the limits $0$ to $b$: $\left[-(x+1)e^{-x}\right]_0^b=-(b+1)e^{-b}+1$ (A1).
4. As $b\to\infty$, $e^{-b}\to0$, so $(b+1)e^{-b}\to0$ and the limit is $1$ (A1).
5. The integral converges to $1$.

### Example 2 (4 marks)

Evaluate $\int_2^\infty \frac{1}{x(x+1)}\,dx$, giving the exact value and a decimal to 3 significant figures.

**Solution**

1. The range is infinite, so $\int_2^\infty\frac1{x(x+1)}\,dx=\lim_{b\to\infty}\int_2^b\left(\frac1x-\frac1{x+1}\right)dx$ (M1 for partial fractions).
2. The antiderivative is $\ln\lvert x\rvert-\ln\lvert x+1\rvert=\ln\frac{x}{x+1}$ (M1).
3. Evaluate from $2$ to $b$: $\ln\frac{b}{b+1}-\ln\frac23$ (A1).
4. As $b\to\infty$, $\frac{b}{b+1}\to1$, so $\ln\frac{b}{b+1}\to0$. The limit is $0-\ln\frac23=\ln\frac32$ (A1).
5. $\ln\frac32=0.405$ (3 s.f.). The integral converges.

### Example 3 (4 marks)

Explain why $\int_0^1 \frac1{\sqrt x}\,dx$ is improper, and evaluate it.

**Solution**

1. The integrand is $\frac{1}{\sqrt x}=x^{-1/2}$ and is undefined (infinite) at $x=0$, so this is a type 2 improper integral (B1).
2. Replace the lower limit by $a$: $\lim_{a\to0^{+}}\int_a^1 x^{-1/2}\,dx$ (M1).
3. Integrate: $\int x^{-1/2}\,dx=2x^{1/2}=2\sqrt x$ (A1).
4. $\lim_{a\to0^{+}}\left[2\sqrt x\right]_a^1=\lim_{a\to0^{+}}(2-2\sqrt a)=2$, since $\sqrt a\to0$ (A1).
5. The integral converges to $2$.

### Example 4 (5 marks)

Evaluate $\int_0^2 \frac{1}{(x-1)^{2/3}}\,dx$.

**Solution**

1. The integrand is undefined at $x=1$, which lies inside $[0,2]$, so split there: $\int_0^1+\int_1^2$ (M1).
2. Write each part as a limit: $\lim_{c\to1^{-}}\int_0^c(x-1)^{-2/3}\,dx+\lim_{d\to1^{+}}\int_d^2(x-1)^{-2/3}\,dx$ (M1).
3. Antiderivative: $3(x-1)^{1/3}$ (A1).
4. First part: $\lim_{c\to1^{-}}3\left[(x-1)^{1/3}\right]_0^c=\lim_{c\to1^{-}}3\big((c-1)^{1/3}+1\big)=3$, since $(c-1)^{1/3}\to0$ (A1).
5. Second part: $\lim_{d\to1^{+}}3\left[(x-1)^{1/3}\right]_d^2=\lim_{d\to1^{+}}3\big(1-(d-1)^{1/3}\big)=3$ (A1).
6. Total $=3+3=6$. Both parts converge, so the integral converges to $6$.

## Exam technique and mark-scheme wording

- **Always write the limit.** The first mark is almost always for rewriting the improper integral as a limit of a proper integral: $\lim_{b\to\infty}\int_a^b\ldots$ or $\lim_{c\to b^-}\int_a^c\ldots$. A solution that just writes $\left[-\frac1x\right]_1^\infty$ with no limit may still gain the answer mark (allow) but risks losing the method mark (do not accept as the only evidence of method on "evaluate" questions).
- **Command words.** "Evaluate" means find the exact value and state the limit. "Determine whether the integral converges" requires a reason: show the limit is finite or infinite, not just "converges". "Show that" means display every step up to the given result.
- **Splitting.** For an interior asymptote, the split mark is free if you write $\int_a^c+\int_c^b$ explicitly. Using one limit variable $c$ with $\lim_{c\to b^-}$ for both parts is sometimes allowed when the two parts are symmetric, but two separate limits are safer.
- **Conclusion.** End with a sentence: "The integral converges to $\ln\frac32$" or "The integral diverges". For divergent integrals, show the limit is $\pm\infty$: for example $\lim_{b\to\infty}\ln b=\infty$.
- **Partial fractions and substitution.** When the antiderivative needs partial fractions first, that is a separate method mark. Show the identity: $\frac1{x(x+1)}=\frac1x-\frac1{x+1}$.
- **Formulae booklet.** Standard integrals such as $\int\frac1x\,dx=\ln\lvert x\rvert$ and integration by parts are in the AQA formulae booklet. The limit notation and the $p$-result are **not** in the booklet: you must know them.
- **AO2/AO3 wording.** For a reasoning mark, use "as $b\to\infty$, $e^{-b}\to0$" (state the decay) and "the integrand is undefined at $x=0$" (state the reason it is improper).

## Common examiner mistakes

1. **No limit notation.** Writing $\int_1^\infty\frac1{x^2}\,dx=\left[-\frac1x\right]_1^\infty=0+1=1$ directly. Correct: write $\lim_{b\to\infty}$ first, then evaluate $F(b)-F(a)$, then take the limit.
2. **Treating $\infty$ as a number.** Substituting $\infty$ into $\frac1x$ to get $\frac1\infty=0$ without a limit is not accepted as a proof. Use $\lim_{b\to\infty}\frac1b=0$.
3. **Ignoring an interior asymptote.** Evaluating $\int_{-1}^{1}\frac1{x^2}\,dx$ as $\left[-\frac1x\right]_{-1}^{1}=-2$. The integrand is undefined at $x=0$; split at $0$ and both parts diverge, so the integral diverges.
4. **Saying "diverges" without showing it.** A statement with no limit working earns no marks. Show the limit tends to $\infty$ or does not exist.
5. **Missing a logarithm.** Integrating $\frac1x$ as $x^0$ or as $\frac{x^0}{0}$ instead of $\ln\lvert x\rvert$. Correct: $\int\frac1x\,dx=\ln\lvert x\rvert$.
6. **For a type 2 integral, using the asymptote as a limit directly.** For $\int_0^1\frac1{\sqrt x}\,dx$, plugging $x=0$ into $2\sqrt x$ is fine here only because the limit is finite; you must still show $\lim_{a\to0^+}2\sqrt a=0$.
7. **Forgetting that both parts must converge.** If one part of a split integral diverges, the whole integral diverges; you cannot subtract infinities.
8. **Dropping the negative sign for a lower limit of $-\infty$.** $\int_{-\infty}^{c} f(x)\,dx$ needs $\lim_{a\to-\infty}\int_a^c$, evaluated as $F(c)-F(a)$, not as $F(c)+F(a)$.

## Self-check quiz

1. Evaluate $\int_1^\infty \frac{1}{x^3}\,dx$.
2. Evaluate $\int_0^4 \frac{1}{\sqrt x}\,dx$.
3. Show that $\int_1^\infty \frac{1}{\sqrt x}\,dx$ diverges.
4. Evaluate $\int_1^\infty \frac{1}{(x+1)^2}\,dx$.
5. Evaluate $\int_0^\infty e^{-2x}\,dx$.
6. Evaluate $\int_0^1 x^{-1/3}\,dx$.
7. A student writes $\int_{-1}^{1}\frac{1}{x^2}\,dx=\left[-\frac1x\right]_{-1}^{1}=-2$. Explain what is wrong and state the correct conclusion.
8. Find the constant $k>0$ such that $\int_1^\infty \frac{k}{x^4}\,dx=\frac19$.

```youtube
id: C6WRra1ZsqY
title: A-Level Further Maths E1-01 Improper Integrals: Introducing Improper Integrals
channel: TLMaths
```

## Self-check answers

1. $\lim_{b\to\infty}\left[-\frac{1}{2x^2}\right]_1^b=\lim_{b\to\infty}\left(-\frac{1}{2b^2}+\frac12\right)=\frac12$. Converges (M1 for limit and antiderivative, A1).
2. Type 2 at $x=0$: $\lim_{a\to0^+}\left[2\sqrt x\right]_a^4=\lim_{a\to0^+}(4-2\sqrt a)=4$. Converges (M1, A1).
3. $\lim_{b\to\infty}\int_1^b x^{-1/2}\,dx=\lim_{b\to\infty}\left[2\sqrt x\right]_1^b=\lim_{b\to\infty}(2\sqrt b-2)=\infty$, so it diverges (M1 for integral, A1 for showing the limit is infinite).
4. $\lim_{b\to\infty}\left[-\frac{1}{x+1}\right]_1^b=\lim_{b\to\infty}\left(-\frac{1}{b+1}+\frac12\right)=\frac12$. Converges (M1, A1).
5. $\lim_{b\to\infty}\left[-\frac12 e^{-2x}\right]_0^b=\lim_{b\to\infty}\left(-\frac12 e^{-2b}+\frac12\right)=\frac12$. Converges (M1, A1).
6. Type 2 at $x=0$: $\lim_{a\to0^+}\left[\frac32 x^{2/3}\right]_a^1=\frac32\cdot1-\frac32\cdot0=\frac32$. Converges (M1, A1).
7. The integrand $\frac1{x^2}$ is undefined at $x=0$, so the integral must be split at $0$ and each part treated as a limit (B1). $\int_0^1 x^{-2}\,dx=\lim_{a\to0^+}\left[-\frac1x\right]_a^1=\lim_{a\to0^+}\left(-1+\frac1a\right)=\infty$, and by symmetry the other part also diverges (M1, A1). So the integral diverges; $-2$ is not its value (A1).
8. $\int_1^\infty x^{-4}\,dx=\lim_{b\to\infty}\left[-\frac{1}{3x^3}\right]_1^b=\frac13$ (M1, A1). So $\frac{k}{3}=\frac19$, giving $k=\frac13$ (A1).
