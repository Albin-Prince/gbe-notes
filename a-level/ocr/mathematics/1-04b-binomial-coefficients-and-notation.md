**Specification:** OCR A Level Mathematics A H240 — 1.04b Binomial coefficients and notation (Sequences and series).

## What you need to know

The **binomial coefficient** $\binom nr$ (read "$n$ choose $r$") is the number of ways of choosing $r$ things from $n$ different things when the order of choice does not matter. It appears in every binomial expansion as the number multiplying each term, and it has its own notation, formula and properties.

**Analogy:** $\binom{5}{2}$ is the number of different two-scoop flavour choices from five flavours where the order of scooping does not matter — like picking a hand of cards where the order you were dealt them is ignored.

### 1. Definition and formula

$$\binom nr=\frac{n!}{r!(n-r)!}$$

where $n!$ (**n factorial**) is $n\times(n-1)\times\cdots\times2\times1$ and $0!=1$.

- $\binom n0=1$ and $\binom nn=1$.
- $\binom n1=n$ and $\binom n{n-1}=n$.
- $\binom nr=0$ if $r>n$ or $r<0$ (for positive integer $n$) — you cannot choose more than you have.
- Symmetry: $\binom nr=\binom n{n-r}$ because choosing $r$ things leaves $n-r$ behind.
- Pascal's rule: $\binom nr=\binom{n-1}{r-1}+\binom{n-1}{r}$, which builds Pascal's triangle: each entry is the sum of the two above it.

### 2. Link to Pascal's triangle and expanding

For a positive integer $n$, the coefficients of $(a+b)^n$ are the row of Pascal's triangle that starts and ends with 1 and has $n+1$ entries. The **general term** of $(a+bx)^n$ is

$$\text{term}_{r+1}=\binom nr a^{n-r}(bx)^r,$$

where $r=0,1,\ldots,n$. So the term in $x^r$ has coefficient $\binom nr a^{n-r}b^r$.

### 3. Method: evaluating a coefficient (numbered)

1. Identify $n$, $a$, $b$ and the power $r$ of $x$ wanted.
2. Write the coefficient expression $\binom nr a^{n-r}b^r$.
3. Evaluate $\binom nr$ using the formula or a calculator (the $\text{nCr}$ button).
4. Keep signs inside the power: $(-3)^2=9$ but $(-3)^3=-27$.
5. Multiply out carefully and state the sign.

### 4. Method: two coefficients in one expansion (numbered)

For questions such as "the coefficients of $x^2$ and $x^3$ are equal, find $k$":
1. Write the general term for $(a+kx)^n$.
2. Form the coefficient of $x^2$ and of $x^3$ separately as expressions in $k$.
3. Set them equal (or in the given ratio).
4. Solve for $k$; reject any $k$ that contradicts the problem's conditions if stated.

Example: $(2+kx)^4$: coefficient of $x^2$ is $\binom42 2^2k^2=24k^2$; of $x^3$ is $\binom43 2k^3=8k^3$. Equal gives $24k^2=8k^3$, so $k=3$ (or $k=0$, rejected if the question says $k\ne0$).

### 5. Useful identities

- $\sum_{r=0}^n\binom nr=2^n$: put $a=b=1$ in the expansion.
- $\binom nr=\binom n{n-r}$ for symmetry checks.
- $\binom nr=\dfrac{n-r+1}{r}\binom n{r-1}$: a quick recurrence to build coefficients in a row.

### 6. Using factorial notation correctly

- $n!=n(n-1)!$, so $5!=5\times4!=120$.
- $0!=1$ by definition (one way to arrange nothing).
- $\binom{10}{3}=\frac{10!}{3!\,7!}=\frac{10\times9\times8}{3\times2\times1}=120$: cancel top and bottom before multiplying to avoid huge numbers.
- On a calculator, the $\text{nCr}$ function gives $\binom nr$; write it as $\binom nr$ in your working, not just the calculator output.

## Key terms

| Term | Meaning |
| --- | --- |
| Binomial coefficient | The number $\binom nr$ in front of each term of an expansion |
| $\binom nr$ | "$n$ choose $r$": ways to pick $r$ objects from $n$, order ignored |
| Factorial $n!$ | Product $n(n-1)\cdots1$, with $0!=1$ |
| Pascal's triangle | Triangle of binomial coefficients, each entry the sum of the two above |
| Pascal's rule | $\binom nr=\binom{n-1}{r-1}+\binom{n-1}{r}$ |
| Symmetry | $\binom nr=\binom n{n-r}$ |
| General term | $\binom nr a^{n-r}(bx)^r$ |
| $\text{nCr}$ | Calculator function for $\binom nr$ |
| Recurrence | $\binom nr=\frac{n-r+1}{r}\binom n{r-1}$ |
| Sum of coefficients | $\sum_{r=0}^n\binom nr=2^n$ |
| Coefficient of $x^r$ | $\binom nr a^{n-r}b^r$ in $(a+bx)^n$ |
| Choosing without order | Counting selections where arrangement does not matter |

## Worked examples

### Example 1: evaluate a binomial coefficient (2 marks)

Evaluate $\binom{10}{3}$.

1. $\binom{10}{3}=\dfrac{10!}{3!\,7!}=\dfrac{10\times9\times8}{3\times2\times1}$ (M1).
2. $=\dfrac{720}{6}=120$ (A1).

### Example 2: coefficient of a term (3 marks)

Find the coefficient of $x^3$ in $(2+x)^5$.

1. General term: $\binom5r 2^{5-r}x^r$ (M1).
2. Put $r=3$: $\binom53 2^2=10\times4$ (M1).
3. $=40$ (A1).

### Example 3: coefficient with a negative bracket (3 marks)

Find the coefficient of $x^2$ in $(3-2x)^5$.

1. Term in $x^2$: $\binom52 3^3(-2x)^2$ (M1).
2. $=10\times27\times4$ (M1).
3. $=1080$ (A1).

### Example 4: two coefficients equal (4 marks)

In the expansion of $(2+kx)^4$, the coefficients of $x^2$ and $x^3$ are equal. Given $k\ne0$, find $k$.

1. Coefficient of $x^2$: $\binom42 2^2k^2=6\times4k^2=24k^2$ (M1).
2. Coefficient of $x^3$: $\binom43 2^1k^3=4\times2k^3=8k^3$ (M1).
3. $24k^2=8k^3\Rightarrow k^3-3k^2=0\Rightarrow k^2(k-3)=0$ (M1).
4. Since $k\ne0$, $k=3$ (A1).

## Exam technique and mark-scheme wording

- Write the phrase "the general term is $\binom nr\ldots$" before substituting; it earns the method mark even if a later slip occurs.
- For "coefficient of $x^r$", make clear you are taking $r$ equal to the power of $x$ — the power of $x$ comes only from $(bx)^r$ when $a$ is a constant.
- Show the value of $\binom nr$ (for example $\binom53=10$); marker schemes usually give M1 for the correct binomial coefficient and A1 for the final value and sign.
- If a question says "in ascending powers of $x$", list the terms in order of increasing power and stop at the term asked for.
- For "find $k$" questions, state the equation from the given condition and reject solutions that do not fit (for example $k=0$ when the question says the coefficient is non-zero).
- Answers should be exact integers or fractions unless decimals are requested.
- A check: for $(1+x)^n$, the sum of the coefficients should equal $2^n$. Use this to test your arithmetic in the margin.

## Common examiner mistakes

1. Using $\binom nr=\frac{n!}{r!}$ and forgetting $(n-r)!$. Correct: $\frac{n!}{r!(n-r)!}$.
2. Treating $\binom nr$ as $n/r$ or $\frac nr$. Correct: it is a whole-number count, not a fraction.
3. Forgetting $0!=1$ when $r=0$ or $r=n$. Correct: $\binom n0=\binom nn=1$.
4. Dropping the sign of $b$ in $(a-bx)^n$ for even powers. Correct: $(-b)^2=+b^2$, $(-b)^3=-b^3$.
5. Missing the power of $a$ when $a\ne1$. Correct: include $a^{n-r}$ in the coefficient.
6. Assuming the coefficient of $x^r$ is always positive. Correct: it depends on the signs and powers.
7. For an equality question, forgetting to divide out the common factor and losing a solution. Correct: factorise fully before solving.
8. Reading the wrong row of Pascal's triangle (using row $n-1$). Correct: $(a+b)^n$ uses the row with $n+1$ entries starting with 1.

## Self-check quiz

1. Evaluate $\binom{7}{2}$.
2. Evaluate $\binom{8}{8}$ and explain why.
3. Write the general term of $(3+2x)^6$.
4. Find the coefficient of $x^4$ in $(1-2x)^5$.
5. Simplify $\binom{12}{9}$ using symmetry.
6. In $(1+kx)^5$, the coefficient of $x$ equals the coefficient of $x^2$. Find the non-zero value of $k$.
7. State $\sum_{r=0}^{4}\binom4r$ and explain how you know.
8. Find the coefficient of $x^2$ in $(5-x)^4$.

```youtube
id: MqOhV9110y0
title: Binomial Expansion | nCr, What is it? | ExamSolutions Maths Revision
channel: ExamSolutions
```

## Self-check answers

1. $\dfrac{7\times6}{2}=21$ (1 mark).
2. $\binom88=1$: there is one way to choose all eight objects (1 mark).
3. $\binom6r 3^{6-r}(2x)^r$ (1 mark).
4. $\binom54(1)^1(-2)^4=5\times16=80$ (2 marks).
5. $\binom{12}{9}=\binom{12}{3}=\dfrac{12\times11\times10}{6}=220$ (1 mark).
6. $\binom51k=5k$ and $\binom52k^2=10k^2$; $5k=10k^2$, so $k=\frac12$ (2 marks).
7. $2^4=16$: it is the sum of the row of Pascal's triangle 1+4+6+4+1 (1 mark).
8. $\binom42 5^2(-1)^2=6\times25=150$ (1 mark).
