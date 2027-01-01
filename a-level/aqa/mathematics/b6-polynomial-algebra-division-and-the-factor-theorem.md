**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, B6.

## What you need to know

**Analogy:** a polynomial is like a number written in base $x$: the coefficients are the "digits" and the powers of $x$ are the place values. Dividing polynomials works like long division of numbers, and a factor is an exact division with no leftover remainder.

### 1. Polynomials

A **polynomial** in $x$ is an expression of the form

$$a_nx^n+a_{n-1}x^{n-1}+\dots+a_1x+a_0,$$

where the powers are whole numbers and the coefficients $a_i$ are numbers. The **degree** is the highest power of $x$. For example, $3x^4-2x^2+5$ has degree $4$, leading coefficient $3$ and constant term $5$. A polynomial with one term is a monomial, with two terms a binomial, and with three terms a trinomial.

Two polynomials are **identically equal**, written $\equiv$, if they agree for every value of $x$. To find unknown coefficients, expand the right-hand side and compare coefficients of matching powers; this is the method of **equating coefficients**.

### 2. Multiplying and factorising

To **expand** products of brackets, multiply every term in one bracket by every term in the other, then collect like terms. Three linear brackets are best multiplied in stages: multiply two first, then multiply the result by the third.

Factorising is the reverse:

1. Take out any common factor.
2. Look for a **difference of two squares**: $a^2-b^2=(a-b)(a+b)$.
3. Factorise a quadratic trinomial $ax^2+bx+c$ by finding two numbers with the right product and sum.
4. For four terms, try **factorising by grouping**, for example $x^3+2x^2-x-2=x^2(x+2)-(x+2)=(x+2)(x^2-1)=(x+2)(x-1)(x+1)$.
5. For a cubic, use the factor theorem to find one linear factor, then divide to get a quadratic, and factorise that.

### 3. Dividing polynomials

A polynomial $f(x)$ divided by a divisor gives a **quotient** and a **remainder**:

$$f(x)=\text{divisor}\times\text{quotient}+\text{remainder}.$$

**Long division by a linear expression** works step by step:

1. Divide the leading term of the dividend by the leading term of the divisor. Write the answer above.
2. Multiply the whole divisor by that term and subtract the result from the dividend.
3. Bring down the next term and repeat until the degree of what remains is less than the degree of the divisor.
4. The number left at the end is the remainder; it is zero when the divisor is a factor.

**Division by $(ax+b)$** works the same way, with $ax$ as the leading term of the divisor.

### 4. The remainder theorem

**Remainder theorem:** when a polynomial $f(x)$ is divided by $(x-a)$, the remainder is $f(a)$.

Why: write $f(x)=(x-a)Q(x)+r$, with $r$ a constant. Put $x=a$: every term with $(x-a)$ is zero, so $f(a)=r$.

More generally, when $f(x)$ is divided by $(ax+b)$, the remainder is $f\left(-\frac{b}{a}\right)$, because $-\frac{b}{a}$ is the value of $x$ that makes $ax+b=0$.

### 5. The factor theorem

**Factor theorem:** $(x-a)$ is a factor of $f(x)$ if and only if $f(a)=0$.

It follows directly from the remainder theorem: $(x-a)$ is a factor exactly when the remainder is zero. This gives a reliable method for cubic and quartic expressions:

1. Try small whole numbers such as $x=1,2,-1,-2$ until one gives $f(a)=0$.
2. Divide by $(x-a)$ to obtain a quadratic quotient.
3. Factorise the quadratic.
4. Check the full factorisation by expanding.

When the question asks to "show that $(x-2)$ is a factor", you must evaluate $f(2)$ and show that the result is zero.

### 6. Algebraic fractions

To **simplify an algebraic fraction**, factorise the numerator and the denominator completely, then cancel common factors. Cancelling is allowed only for factors multiplied across the whole numerator and denominator, never for single terms in a sum. State any value of $x$ that would make a cancelled factor or a denominator zero.

## Key terms

| Term | Meaning |
| --- | --- |
| Polynomial | An expression with whole-number powers of $x$ and constant coefficients. |
| Degree | The highest power of $x$ in the polynomial. |
| Coefficient | The number multiplying a power of $x$. |
| Leading coefficient | The coefficient of the highest power of $x$. |
| Constant term | The term with no $x$, the value at $x=0$. |
| Identical ($\equiv$) | Equal for every value of $x$; lets you compare coefficients. |
| Factor theorem | $(x-a)$ is a factor of $f(x)$ exactly when $f(a)=0$. |
| Remainder theorem | The remainder on dividing $f(x)$ by $(x-a)$ is $f(a)$. |
| Quotient | The result of a division, excluding the remainder. |
| Divisor | The expression you divide by. |
| Factorise fully | Write as a product of factors none of which can be factorised further. |
| Algebraic fraction | A fraction with polynomials in the numerator and denominator. |

## Worked examples

### Example 1: divide a cubic and factorise it fully (5 marks)

Divide $2x^3-5x^2-4x+3$ by $(x-3)$ and hence factorise the cubic fully.

1. Set up long division. $2x^3\div x=2x^2$; multiplying gives $2x^3-6x^2$, and subtracting gives $x^2-4x+3$. (M1)
2. $x^2\div x=x$; multiplying gives $x^2-3x$, and subtracting gives $-x+3$. (A1)
3. $(-x)\div x=-1$; multiplying gives $-x+3$, and the remainder is $0$. The quotient is $2x^2+x-1$. (A1)
4. Factorise the quotient: $2x^2+x-1=(2x-1)(x+1)$. (M1)
5. Therefore $2x^3-5x^2-4x+3=(x-3)(2x-1)(x+1)$. (A1)

Check by expanding: $(2x-1)(x+1)=2x^2+x-1$, and $(x-3)(2x^2+x-1)=2x^3+x^2-x-6x^2-3x+3=2x^3-5x^2-4x+3$.

### Example 2: finding two unknown coefficients (4 marks)

The polynomial $f(x)=x^3+ax^2+bx+6$ has $(x-1)$ as a factor, and $f(-2)=0$. Find $a$ and $b$.

1. Since $(x-1)$ is a factor, $f(1)=0$: $1+a+b+6=0$, so $a+b=-7$. (M1)
2. Use $f(-2)=0$: $-8+4a-2b+6=0$, so $4a-2b=2$, which divides to $2a-b=1$. (M1)
3. Add the equations $a+b=-7$ and $2a-b=1$: $3a=-6$, so $a=-2$. (A1)
4. Substitute $a=-2$ into $a+b=-7$: $b=-5$. (A1)

Check: $f(x)=x^3-2x^2-5x+6$ gives $f(1)=1-2-5+6=0$ and $f(-2)=-8-8+10+6=0$.

### Example 3: using the remainder theorem twice (4 marks)

Find the remainder when $f(x)=2x^3-4x^2+5$ is divided by (a) $(x+2)$, (b) $(2x-1)$.

1. (a) By the remainder theorem, divide by $(x+2)=(x-(-2))$, so the remainder is $f(-2)=2(-8)-4(4)+5$. (M1)
2. $f(-2)=-16-16+5=-27$. (A1)
3. (b) Divide by $(2x-1)$, which is zero at $x=\frac12$, so the remainder is $f\left(\frac12\right)=2\left(\frac18\right)-4\left(\frac14\right)+5$. (M1)
4. $f\left(\frac12\right)=\frac14-1+5=\frac{17}{4}$. (A1)

### Example 4: simplifying an algebraic fraction (4 marks)

Simplify $\frac{x^3-7x-6}{x^2-9}$.

1. Find a root of the numerator: at $x=-1$, $-1+7-6=0$, so $(x+1)$ is a factor. Dividing gives $x^3-7x-6=(x+1)(x^2-x-6)$. (M1)
2. Factorise the quadratic: $x^2-x-6=(x-3)(x+2)$, so the numerator is $(x+1)(x-3)(x+2)$. (A1)
3. Factorise the denominator: $x^2-9=(x-3)(x+3)$. (A1)
4. Cancel the common factor $(x-3)$: the fraction is $\frac{(x+1)(x+2)}{x+3}$ for $x\ne 3$ (and $x\ne -3$). (A1)

## Exam technique and mark-scheme wording

- Long division marks usually come as one method mark for the division process and accuracy marks for the quotient and remainder. Lay the working out in columns so every subtraction is visible.
- For "show that $(x-a)$ is a factor", write "$f(a)=$ ... $=0$, therefore $(x-a)$ is a factor by the factor theorem". The conclusion sentence earns the mark.
- When a root is found, say so explicitly. "Try $x=2$: $f(2)=0$, so $(x-2)$ is a factor" is the standard wording.
- If a cubic has a repeated factor, it appears twice in the full factorisation, for example $(x-2)^2(x+1)$. Check the number of linear factors equals the degree.
- "Factorise fully" means keep going until no factor can be broken down further. A product with a quadratic that factorises is not full marks.
- For unknown coefficients, use the factor theorem or remainder theorem to form two equations, then solve them as a pair. State which theorem you are using.
- To simplify an algebraic fraction, factorise everything before cancelling. Show the cancelled factor crossing out or state the result with the restriction on $x$.
- Always check a division by multiplying the quotient back by the divisor and adding the remainder.

## Common examiner mistakes

1. Substituting $x=a$ instead of $x=-a$ for a factor $(x+a)$. For $(x+2)$ use $x=-2$.
2. For a divisor $(ax+b)$, substituting $x=a$ or $x=b$ instead of $x=-\frac{b}{a}$.
3. Saying "$(x-2)$ is a factor" without showing $f(2)=0$. The evaluation must be written out.
4. Cancelling single terms in a sum, such as cancelling the $x^2$ in $\frac{x^2+3x}{x^2+5}$. Only common factors of the whole numerator and denominator may be cancelled.
5. Errors in signs when subtracting during long division. Subtract the whole row, changing every sign, and check by multiplying back.
6. Forgetting a zero coefficient when writing out a polynomial in division, for example writing $2x^3+5$ as only two terms and misaligning the columns. Insert $0x^2$ and $0x$.
7. Stopping the factorisation at $(x-2)(x^2-x-6)$ when the quadratic factorises further. "Factorise fully" needs the last step.
8. Confusing the remainder theorem with the factor theorem and writing "remainder $=0$" when the evaluation is not zero, or forgetting that a zero remainder means a factor.

## Self-check quiz

1. Show that $(x-2)$ is a factor of $f(x)=x^3-4x^2+x+6$.
2. Divide $x^3+2x^2-5x-6$ by $(x+1)$ and factorise the cubic fully.
3. Find the remainder when $x^3+3x^2-2x+4$ is divided by $(x-2)$.
4. $(x-3)$ is a factor of $x^3-2x^2+kx-6$. Find $k$.
5. Expand $(2x-1)(x+3)(x-2)$.
6. Simplify $\frac{x^2+5x+6}{x^2+x-2}$, stating any restrictions on $x$.
7. A polynomial $f(x)$ is divided by $(2x+3)$. Write down the value of $x$ you substitute to find the remainder.
8. Factorise $x^3-2x^2-5x+6$ fully.

```youtube
id: Q3Kbp-NWe4Y
title: A-Level Maths: B6-06 [Polynomials: Polynomial Division using the Long Division Method]
channel: TLMaths
```

```youtube
id: lyMwX8_QZIc
title: A-Level Maths: B6-11 [Polynomials: Introducing the Factor Theorem]
channel: TLMaths
```

## Self-check answers

1. $f(2)=8-16+2+6=0$, so by the factor theorem $(x-2)$ is a factor. (2 marks)
2. Long division: $x^3\div x=x^2$, subtract $x^3+x^2$ to leave $x^2-5x$; then $+x$, subtract $x^2+x$ to leave $-6x-6$; then $-6$, subtract $-6x-6$ to leave $0$. Quotient $x^2+x-6=(x+3)(x-2)$. So the cubic is $(x+1)(x+3)(x-2)$. (4 marks)
3. Remainder $=f(2)=8+12-4+4=20$. (2 marks)
4. $f(3)=27-18+3k-6=0$, so $3+3k=0$ and $k=-1$. (3 marks)
5. First $(x+3)(x-2)=x^2+x-6$. Then $(2x-1)(x^2+x-6)=2x^3+2x^2-12x-x^2-x+6=2x^3+x^2-13x+6$. (3 marks)
6. Numerator $(x+2)(x+3)$; denominator $(x+2)(x-1)$. Cancel $(x+2)$: $\frac{x+3}{x-1}$ for $x\ne 1$ and $x\ne -2$. (3 marks)
7. Set $2x+3=0$, so $x=-\frac32$. The remainder is $f\left(-\frac32\right)$. (1 mark)
8. Try $x=1$: $1-2-5+6=0$, so $(x-1)$ is a factor. Dividing gives $x^2-x-6=(x-3)(x+2)$. So $x^3-2x^2-5x+6=(x-1)(x-3)(x+2)$. (4 marks)
