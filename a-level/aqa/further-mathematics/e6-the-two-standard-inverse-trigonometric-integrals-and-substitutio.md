**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, E6.

## What you need to know

In note E5 you learned the derivatives of $\arcsin x$, $\arccos x$ and $\arctan x$. This note does two things. First, it reads those derivatives backwards to give **two standard integrals** that you must recognise instantly. Second, it teaches **trigonometric substitutions**, which turn an awkward square root into a simple trigonometric expression.

**Analogy:** the two standard integrals are like keys that fit a lock. When the denominator looks like $\sqrt{a^2-x^2}$ or $a^2+x^2$, the matching key opens the integral at once. When the expression does not match exactly (for example $5+4x-x^2$), you complete the square first to "reshape the lock" until the key fits. A trigonometric substitution goes further: it changes the variable so that the square root disappears completely.

### 1. The two standard integrals

From the derivatives in E5, and substituting $u=x/a$ with $du=dx/a$:

$$\int\frac{dx}{\sqrt{a^2-x^2}}=\arcsin\frac{x}{a}+C,\qquad |x|<a,$$

$$\int\frac{dx}{a^2+x^2}=\frac{1}{a}\arctan\frac{x}{a}+C,\qquad a>0.$$

Check the second one by differentiating: $\frac{d}{dx}\left(\frac1a\arctan\frac xa\right)=\frac1a\cdot\frac{1/a}{1+x^2/a^2}=\frac1a\cdot\frac{a}{a^2+x^2}=\frac{1}{a^2+x^2}$.

**Special case $a=1$:** $\int\frac{dx}{\sqrt{1-x^2}}=\arcsin x+C$ and $\int\frac{dx}{1+x^2}=\arctan x+C$.

### 2. Recognising the forms in a question

1. Look at the denominator. Is there a square root with $a^2-x^2$ inside? Use $\arcsin$.
2. Is the denominator a sum of two squares, $a^2+x^2$? Use $\arctan$.
3. If a constant multiple sits in front of $x^2$, factor it out to make the coefficient of $x^2$ equal to $1$. For example $9+x^2=3^2+x^2$ ($a=3$), while $4x^2+1=1+(2x)^2$ and $1-4x^2=1^2-(2x)^2$.
4. If there are $x$ terms mixed with $x^2$, complete the square.
5. If the numerator is a linear term, split it: the $x$ part gives a logarithm and the constant part gives an $\arctan$.

### 3. Completing the square to reach a standard form

For $x^2+bx+c$: write $x^2+bx+c=\left(x+\frac b2\right)^2+\left(c-\frac{b^2}{4}\right)$.

- $x^2+4x+13=(x+2)^2+9=(x+2)^2+3^2$, so $\int\frac{dx}{x^2+4x+13}=\frac13\arctan\frac{x+2}{3}+C$.
- $5+4x-x^2=9-(x-2)^2$, so $\int\frac{dx}{\sqrt{5+4x-x^2}}=\arcsin\frac{x-2}{3}+C$.
- If the completed square is negative, $k^2-(x+c)^2$, use $\arcsin$; if positive, $(x+c)^2+k^2$, use $\arctan$.

### 4. Linear numerator over a quadratic

For $\int\frac{px+q}{x^2+ax+b}dx$, split into $\frac{p}{2}\cdot\frac{2x+a}{x^2+ax+b}+\frac{r}{x^2+ax+b}$. The first integrates to $\frac p2\ln\lvert x^2+ax+b\rvert$; the second is completed to a square and gives $\arctan$. For example:

$$\int\frac{x+3}{x^2+2x+5}\,dx=\frac12\ln(x^2+2x+5)+\arctan\frac{x+1}{2}+C,$$

because $x+3=\frac12(2x+2)+2$, and the constant $2$ over $(x+1)^2+4$ gives $\frac{2}{2}\arctan\frac{x+1}{2}$.

### 5. Trigonometric substitutions

Some integrals do not match a standard form but contain a root. Choose the substitution by the root:

| Root present | Substitution | Identity that removes the root |
| --- | --- | --- |
| $\sqrt{a^2-x^2}$ | $x=a\sin\theta$ | $\sqrt{a^2-a^2\sin^2\theta}=a\cos\theta$ |
| $a^2+x^2$ | $x=a\tan\theta$ | $a^2+a^2\tan^2\theta=a^2\sec^2\theta$ |
| $\sqrt{x^2-a^2}$ | $x=a\sec\theta$ | $\sqrt{a^2\sec^2\theta-a^2}=a\tan\theta$ |

Numbered method for a definite integral:

1. Choose the substitution $x=a\sin\theta$, $x=a\tan\theta$ or $x=a\sec\theta$.
2. Differentiate it: $dx=a\cos\theta\,d\theta$, $dx=a\sec^2\theta\,d\theta$ or $dx=a\sec\theta\tan\theta\,d\theta$.
3. Change the limits from $x$ values to $\theta$ values, using the inverse trigonometric function.
4. Substitute for $x$ and $dx$, simplify with the identity from the table.
5. Integrate in $\theta$ using the usual trigonometric methods.
6. Evaluate between the new limits (for an indefinite integral, substitute back to $x$ using a right-angled triangle).

The nearest A-level Mathematics result is $\int\frac{dx}{\sqrt{x^2-a^2}}=\ln\left(x+\sqrt{x^2-a^2}\right)+C$, which the substitution $x=a\sec\theta$ proves; the hyperbolic form $\operatorname{arcosh}(x/a)$ is covered in section H.

### 6. When not to substitute

Before substituting, always check whether a simpler method works. A numerator that is (a multiple of) the derivative of the inside of the root suggests inspection. For example $\int\frac{x}{\sqrt{4-x^2}}dx=-\sqrt{4-x^2}+C$ needs no trig substitution, because the numerator is $-\frac12$ times the derivative of $4-x^2$.

## Key terms

| Term | Meaning |
| --- | --- |
| Standard inverse-trig integrals | $\int\frac{dx}{\sqrt{a^2-x^2}}$ and $\int\frac{dx}{a^2+x^2}$, read from E5 derivatives |
| Integrand | The function being integrated |
| Completing the square | Writing $x^2+bx+c$ as $(x+\frac b2)^2+k$ |
| Trigonometric substitution | Replacing $x$ by $a\sin\theta$, $a\tan\theta$ or $a\sec\theta$ |
| Roots of the denominator | Used to pick between $\arcsin$ and $\arctan$ forms |
| Improper coefficient | A constant multiplying $x^2$ that must be factored out first |
| $\arcsin$ form | Chosen when the quadratic is $k^2-(x+c)^2$ under a square root |
| $\arctan$ form | Chosen when the quadratic is $(x+c)^2+k^2$ with no square root |
| Splitting the numerator | Writing $px+q$ as a multiple of the denominator's derivative plus a constant |
| Logarithm from inspection | $\int\frac{f'(x)}{f(x)}dx=\ln\lvert f(x)\rvert+C$ |
| Definite integral | Evaluated between limits; change limits with the variable |
| $a$ value | The constant matched to the standard form, as in $a=3$ for $9+x^2$ |

## Worked examples

### Example 1 (3 marks)

Find $\int_0^1\frac{dx}{\sqrt{4-x^2}}$.

1. Match to $\frac{1}{\sqrt{a^2-x^2}}$ with $a=2$ (B1).
2. Integrate: $\left[\arcsin\frac{x}{2}\right]_0^1$ (M1).
3. Evaluate: $\arcsin\frac12-\arcsin0=\frac{\pi}{6}-0=\frac{\pi}{6}$ (A1).

### Example 2 (4 marks)

Find $\int\frac{dx}{x^2+4x+13}$.

1. Complete the square: $x^2+4x+13=(x+2)^2+9=(x+2)^2+3^2$ (M1).
2. This is the $\arctan$ form with $a=3$ and variable $u=x+2$, $du=dx$ (M1).
3. So the integral is $\frac13\arctan\frac{x+2}{3}+C$ (A1), valid for all real $x$ (A1 for the matching form and constant).

### Example 3 (5 marks)

Find $\int\frac{dx}{\sqrt{5+4x-x^2}}$.

1. Complete the square: $5+4x-x^2=9-(x-2)^2$ (M1).
2. It is the $\arcsin$ form with $a=3$ and variable $u=x-2$, $du=dx$ (M1).
3. Read off $\arcsin\frac{x-2}{3}+C$ (A1).
4. Check the domain: $\left|\frac{x-2}{3}\right|<1$, so $-1<x<5$ (B1).
5. At $x=2$ the value is $\arcsin 0=0$, consistent with the integral starting from the centre of the arc (B1 remark, not required in the answer).

### Example 4 (6 marks)

Using the substitution $x=2\tan\theta$, evaluate $\int_0^2\frac{dx}{x^2+4}$.

1. $dx=2\sec^2\theta\,d\theta$ and $x^2+4=4\tan^2\theta+4=4\sec^2\theta$ (M1).
2. Limits: $x=0$ gives $\theta=0$; $x=2$ gives $\tan\theta=1$, so $\theta=\frac{\pi}{4}$ (M1).
3. The integral becomes $\int_0^{\pi/4}\frac{2\sec^2\theta}{4\sec^2\theta}d\theta=\int_0^{\pi/4}\frac12\,d\theta$ (M1, A1).
4. Integrate: $\left[\frac{\theta}{2}\right]_0^{\pi/4}=\frac{\pi}{8}$ (M1, A1).
5. Check by the standard form: $\left[\frac12\arctan\frac{x}{2}\right]_0^2=\frac12\cdot\frac{\pi}{4}=\frac{\pi}{8}$. Agreement confirms the answer.

### Example 5 (5 marks)

Find $\int\sqrt{4-x^2}\,dx$ using $x=2\sin\theta$.

1. $dx=2\cos\theta\,d\theta$ and $\sqrt{4-x^2}=2\cos\theta$ (M1).
2. The integral becomes $\int 4\cos^2\theta\,d\theta$ (M1).
3. Use $\cos^2\theta=\frac12(1+\cos2\theta)$: $\int 2(1+\cos2\theta)d\theta=2\theta+\sin2\theta+C$ (M1).
4. $\sin2\theta=2\sin\theta\cos\theta=2\cdot\frac x2\cdot\frac{\sqrt{4-x^2}}{2}=\frac{x\sqrt{4-x^2}}{2}$ (M1).
5. With $\theta=\arcsin\frac x2$: the answer is $2\arcsin\frac x2+\frac{x\sqrt{4-x^2}}{2}+C$ (A1). This is the same as $\frac{x\sqrt{4-x^2}}{2}+2\arcsin\frac{x}{2}+C$.

## Exam technique and mark-scheme wording

- "**Show that**" with a given substitution: you must show the derivative $dx$ and the substitution, and change the limits if it is definite. The M1 is for the substitution, the M1 for simplifying the integrand and for reaching the integral in $\theta$.
- "**Use the substitution** $u=\ldots$": write $du=\ldots\,dx$ explicitly before substituting, and replace every $x$. Leaving an $x$ in an integral in $\theta$ costs the accuracy mark.
- For an "**exact value**" definite integral, keep $\pi$ and surds. A decimal answer without exact form loses marks.
- A correct standard form with a wrong constant $a$ (for example missing $\frac13$ in $\frac13\arctan\frac{x}{3}$) loses the A1 even when the method is right.
- If you complete the square inside a square root, you may need to write the answer as $\arcsin\frac{2x-1}{3}$, not $\arcsin\frac{x-1/2}{3/2}$; both are equal, but the first is simpler.
- When the denominator has a coefficient in front of $x^2$, such as $1-4x^2$, match with $u=2x$ or write $a^2-x^2$ form with $a=\frac12$; marks are given for either consistent route.
- A question that says "**by using the substitution** $x=3\sin\theta$" expects the right-angled triangle diagram or the surd form when converting back to $x$; both are acceptable.
- AO2: explaining why the $\arctan$ form needs no square root (it comes from $\sec^2 y=1+\tan^2 y$).

## Common examiner mistakes

1. **Missing the factor $\frac1a$** in the $\arctan$ integral: $\int\frac{dx}{9+x^2}=\frac13\arctan\frac x3+C$, not $\arctan\frac x3+C$.
2. **Using $\arctan$ for a square-root denominator** or $\arcsin$ for a sum of squares. The square root goes with $\arcsin$; no root goes with $\arctan$.
3. **Forgetting to change limits** in a definite integral after substituting; evaluating $\theta$ limits at $x$ values gives a wrong number.
4. **Writing $dx=2\cos\theta$ instead of $dx=2\cos\theta\,d\theta$**, losing the $d\theta$.
5. **Not simplifying the root correctly**: $\sqrt{a^2-x^2}=a\cos\theta$ only needs this form when $x=a\sin\theta$ and $\cos\theta>0$ on the chosen range.
6. **Forgetting to factor out a coefficient** before matching a standard form: in $\frac{1}{4x^2+1}$ the $\arctan$ argument is $2x$, giving $\frac12\arctan(2x)$, not $\arctan(2x)$ or $2\arctan(2x)$.
7. **Using a trig substitution when inspection works**: $\int\frac{x}{\sqrt{4-x^2}}dx$ is $-\sqrt{4-x^2}+C$ by inspection; a long substitution usually still gets marks but wastes time.
8. **Dropping the absolute value** in a log obtained from a linear numerator, or mis-splitting $px+q$ so the remainder has the wrong sign.

## Self-check quiz

1. Find $\int\frac{dx}{\sqrt{9-x^2}}$.
2. Find $\int\frac{dx}{x^2+16}$.
3. Find $\int\frac{dx}{\sqrt{1-4x^2}}$.
4. Find $\int\frac{dx}{x^2-6x+13}$.
5. Evaluate $\int_0^{\sqrt3}\frac{dx}{3+x^2}$ in exact form.
6. Find $\int\frac{dx}{4x^2+1}$.
7. Use $x=3\sin\theta$ to evaluate $\int_0^3\sqrt{9-x^2}\,dx$.
8. Find $\int\frac{x+3}{x^2+2x+5}\,dx$.

```youtube
id: oYgFsk8J37I
title: A-Level Further Maths E6-01 Further Integration: Integrating (1-x^2)^(-½)
channel: TLMaths
```

```youtube
id: fbvR5rWxFn8
title: A-Level Further Maths E6-02 Further Integration: Integrating (1+x^2)^(-1)
channel: TLMaths
```

## Self-check answers

1. $\arcsin\frac x3+C$ (B1, M1, A1).
2. $\frac14\arctan\frac x4+C$ (M1, A1).
3. Write $1-4x^2=1-(2x)^2$ or match $a=\frac12$ with $u=2x$: $\frac12\arcsin(2x)+C$ (M1, A1).
4. $x^2-6x+13=(x-3)^2+4$: $\frac12\arctan\frac{x-3}{2}+C$ (M1, M1, A1).
5. $\int_0^{\sqrt3}\frac{dx}{3+x^2}=\left[\frac{1}{\sqrt3}\arctan\frac{x}{\sqrt3}\right]_0^{\sqrt3}=\frac{1}{\sqrt3}\left(\arctan1-\arctan0\right)=\frac{1}{\sqrt3}\cdot\frac{\pi}{4}=\frac{\pi}{4\sqrt3}=\frac{\pi\sqrt3}{12}$ (M1, M1, A1).
6. $4x^2+1=(2x)^2+1$: $\frac12\arctan(2x)+C$ (M1, A1).
7. $x=3\sin\theta$: $dx=3\cos\theta\,d\theta$, limits $0$ to $\frac{\pi}{2}$; integral $=9\int_0^{\pi/2}\cos^2\theta\,d\theta=\frac92\left[\theta+\frac12\sin2\theta\right]_0^{\pi/2}=\frac92\cdot\frac{\pi}{2}=\frac{9\pi}{4}$ (M1, M1, M1, A1).
8. $x+3=\frac12(2x+2)+2$: $\frac12\ln(x^2+2x+5)+\frac{2}{2}\arctan\frac{x+1}{2}+C=\frac12\ln(x^2+2x+5)+\arctan\frac{x+1}{2}+C$ (M1, M1, A1, A1).
