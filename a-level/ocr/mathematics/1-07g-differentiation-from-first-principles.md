**Specification:** OCR A Level Mathematics A H240 — 1.07g Differentiation from first principles (Differentiation).

## What you need to know

**Differentiation from first principles** means finding a derivative from its definition, using the limit of chord gradients, instead of quoting a rule. For small positive integer powers of $x$ you must be able to do this. The method builds the derivative of $x^n$ from scratch and shows why the rule $\frac{d}{dx}(x^n)=nx^{n-1}$ works.

**Analogy:** finding the speed at one instant from a distance–time graph. You cannot measure a speed at a single point with an ordinary stopwatch, so you measure over a very short interval and shrink the interval. In the limit the average speed over the tiny interval becomes the instantaneous speed — exactly the "from first principles" process.

### 1. The definition

For $f(x)$, the **derivative from first principles** is

$$f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h},$$

where $h$ is a small change in $x$. The fraction is the gradient of the chord from $x$ to $x+h$. As $h\to 0$ the point $x+h$ moves towards $x$ and the chord becomes the tangent.

To find the derivative at a particular point $x=a$, use the same definition with $a$ in place of $x$:

$$f'(a)=\lim_{h\to 0}\frac{f(a+h)-f(a)}{h}.$$

### 2. The five-step method

1. Write $f(x+h)$ by replacing every $x$ in the formula with $x+h$.
2. Subtract $f(x)$ and simplify the numerator $f(x+h)-f(x)$.
3. Expand the brackets and collect like terms. The terms without $h$ must cancel; if they do not, check the expansion.
4. Factor out $h$ from the numerator and cancel it with the $h$ in the denominator (valid because $h\ne 0$ before the limit).
5. Let $h\to 0$: every remaining term containing $h$ tends to zero, leaving the derivative.

### 3. Deriving the derivative of $x^2$

1. $f(x+h)=(x+h)^2=x^2+2xh+h^2$.
2. $f(x+h)-f(x)=x^2+2xh+h^2-x^2=2xh+h^2$.
3. $\frac{f(x+h)-f(x)}{h}=\frac{2xh+h^2}{h}=2x+h$.
4. As $h\to 0$, $2x+h\to 2x$.

So $f'(x)=2x$. At $x=3$ the gradient is 6.

### 4. Deriving the derivative of $x^3$

1. $(x+h)^3=x^3+3x^2h+3xh^2+h^3$.
2. Subtract $x^3$: $3x^2h+3xh^2+h^3$.
3. Divide by $h$: $3x^2+3xh+h^2$.
4. Let $h\to 0$: the terms with $h$ vanish, leaving $3x^2$.

So $f'(x)=3x^2$. At $x=2$ the gradient is $3(4)=12$.

### 5. Deriving the derivative of $x^4$ and the pattern

1. $(x+h)^4=x^4+4x^3h+6x^2h^2+4xh^3+h^4$.
2. Subtract $x^4$ and divide by $h$: $4x^3+6x^2h+4xh^2+h^3$.
3. As $h\to 0$: $f'(x)=4x^3$.

The coefficients come from Pascal's triangle: the first term after $x^n$ in the expansion of $(x+h)^n$ is $nx^{n-1}h$, and every later term contains $h^2$, so it vanishes in the limit. This is why the rule

$$\frac{d}{dx}(x^n)=nx^{n-1}$$

holds for every positive integer $n$.

### 6. First principles for a linear function

For $f(x)=mx+c$:

1. $f(x+h)-f(x)=m(x+h)+c-(mx+c)=mh$.
2. Divide by $h$: $m$.
3. As $h\to 0$: $m$.

So the derivative is $m$, the gradient of the line, as expected.

### 7. Using the limit at a point

For $f(x)=x^2+3x$, the derivative at a general $x$ is:

1. $f(x+h)=(x+h)^2+3(x+h)=x^2+2xh+h^2+3x+3h$.
2. Subtract $f(x)$: $2xh+h^2+3h$.
3. Divide by $h$: $2x+h+3$.
4. Let $h\to 0$: $f'(x)=2x+3$.

Then $f'(1)=5$: substitute $x=1$ into the derivative.

### 8. What "show that" answers need

A first-principles answer earns method marks for:

- substituting correctly into the limit definition;
- expanding the brackets;
- cancelling the $h$;
- taking the limit.

The final accuracy mark is for the derivative. Quoting the answer without the limit work earns no marks.

## Key terms

| Term | Meaning |
| --- | --- |
| First principles | Finding a derivative from its limit definition |
| Limit | Value a quantity tends to as $h$ becomes very small |
| Increment $h$ | The small change in $x$ in the definition |
| Chord gradient | $\frac{f(x+h)-f(x)}{h}$, the gradient of the chord over the increment $h$ |
| Derivative | $f'(x)$; the gradient of the tangent at $x$ |
| Tangent | Straight line touching the curve with the same gradient |
| Expansion of $(x+h)^n$ | Binomial expansion using coefficients from Pascal's triangle |
| Cancelling $h$ | Dividing numerator and denominator by $h$ before taking the limit |
| $h\ne 0$ | The condition that allows division by $h$ before the limit |
| Pascal's triangle | Triangle of binomial coefficients giving the expansion of $(x+h)^n$ |

## Worked examples

### Example 1: derivative of $x^2$ from first principles (3 marks)

Prove from first principles that the derivative of $f(x)=x^2$ is $2x$.

1. $f(x+h)-f(x)=(x+h)^2-x^2=2xh+h^2$ (M1, correct expansion).
2. $\frac{2xh+h^2}{h}=2x+h$ (M1, dividing by $h$).
3. As $h\to 0$, $2x+h\to 2x$, so $f'(x)=2x$ (A1).

### Example 2: derivative of $x^3$ from first principles (4 marks)

Find the derivative of $f(x)=x^3$ from first principles.

1. $f(x+h)=(x+h)^3=x^3+3x^2h+3xh^2+h^3$ (M1).
2. $f(x+h)-f(x)=3x^2h+3xh^2+h^3$ (M1).
3. Divide by $h$: $3x^2+3xh+h^2$ (M1).
4. As $h\to 0$, $3xh+h^2\to 0$, so $f'(x)=3x^2$ (A1).

### Example 3: quadratic with a linear term (3 marks)

Find $f'(x)$ for $f(x)=x^2+3x$ from first principles.

1. $f(x+h)-f(x)=\big[(x+h)^2+3(x+h)\big]-\big[x^2+3x\big]=2xh+h^2+3h$ (M1).
2. Divide by $h$: $2x+h+3$ (M1).
3. As $h\to 0$: $f'(x)=2x+3$ (A1).

### Example 4: gradient at a point from first principles (3 marks)

For $f(x)=2x^2$, use first principles to find the gradient at $x=3$.

1. $f(3+h)-f(3)=2(3+h)^2-18=12h+2h^2$ (M1).
2. $\frac{12h+2h^2}{h}=12+2h$ (M1).
3. As $h\to 0$, the gradient is $12$ (A1).

## Exam technique and mark-scheme wording

- The words "from first principles" or "using the definition" mean you must write $\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$ and show the algebra. A derivative obtained by a rule scores 0.
- Show the expansion, then the division by $h$, then the limit step, one line each; this maps to M1, M1, A1.
- Do not replace $h$ by 0 before dividing: cancel $h$ first, then take the limit.
- "Differentiate from first principles" answers end with $f'(x)=\ldots$ (a function); "find the gradient at $x=3$" ends with a number.
- The spec requires first principles for small positive integer powers of $x$. For higher powers you may quote the pattern, but the derivation for $x^2$ and $x^3$ should be known.
- Do not accept "it is obvious from the rule" or "using the derivative formula" when first principles are demanded.
- Check the answer against the power rule: $x^2\to 2x$, $x^3\to 3x^2$, $x^4\to 4x^3$. If your limit does not match, there is an algebra slip.

## Common examiner mistakes

1. Skipping the limit notation altogether when asked "from first principles".
2. Leaving terms in the numerator that do not cancel, such as an $x^2$ that should have been subtracted out: check the subtraction.
3. Dividing by $h$ when $h=0$ (writing $\frac{0}{0}$): cancel $h$ first.
4. Expanding $(x+h)^3$ wrongly, for example missing the $3xh^2$ term.
5. Forgetting the factor 2 when differentiating $f(x)=2x^2$ from first principles: the constant multiplies the whole derivative.
6. Giving the derivative as the value at a point (or the reverse) when the question asks for the other.
7. Cancelling $h$ only from one term of the numerator.
8. Leaving the answer as $2x+h$ without letting $h\to 0$: the derivative is the limit.

## Self-check quiz

1. Write down the definition of the derivative from first principles.
2. Use first principles to differentiate $f(x)=x^2$.
3. Use first principles to differentiate $f(x)=x^3$.
4. Find the derivative of $f(x)=5x$ from first principles.
5. Use first principles to show that the derivative of $x^2+4x$ is $2x+4$.
6. Use first principles to find the gradient of $y=x^2$ at $x=5$.
7. Differentiate $f(x)=x^4$ from first principles.
8. Why must $h$ be non-zero before the limit is taken?

```youtube
id: d1_PQJcQog0
title: Differentiation from First Principles
channel: Maths Genie
```

## Self-check answers

1. $f'(x)=\lim_{h\to 0}\frac{f(x+h)-f(x)}{h}$ (1 mark).
2. $\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h\to 2x$ (2 marks).
3. $\frac{(x+h)^3-x^3}{h}=\frac{3x^2h+3xh^2+h^3}{h}=3x^2+3xh+h^2\to 3x^2$ (2 marks).
4. $\frac{5(x+h)-5x}{h}=5\to 5$ (1 mark).
5. $\frac{(x+h)^2+4(x+h)-x^2-4x}{h}=\frac{2xh+h^2+4h}{h}=2x+h+4\to 2x+4$ (2 marks).
6. $\frac{(5+h)^2-25}{h}=10+h\to 10$ (2 marks).
7. $\frac{(x+h)^4-x^4}{h}=4x^3+6x^2h+4xh^2+h^3\to 4x^3$ (2 marks).
8. Because we divide by $h$; division by zero is undefined, so we cancel $h$ while $h\ne 0$ and then take the limit as $h\to 0$ (1 mark).
