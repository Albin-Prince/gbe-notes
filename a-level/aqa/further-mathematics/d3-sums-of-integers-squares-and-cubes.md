**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D3.

## What you need to know

**Analogy:** counting a staircase of unit cubes is easy one step at a time, but if you know the total for each layer you can add whole layers at once. The standard sums for $r$, $r^2$ and $r^3$ are those pre-counted layer totals, so any series built from powers of $r$ can be added up in one line.

This note covers **sums of integers, squares and cubes**: the sigma notation, the three standard results you must know, why they are true, and the numbered method for summing any polynomial in $r$.

### 1. Sigma notation

$\sum_{r=1}^{n} f(r)$ means $f(1)+f(2)+\cdots+f(n)$. The letter $r$ is a **dummy variable** (its name does not matter); $1$ is the lower limit and $n$ is the upper limit.

Two rules let you split and scale sums:

$$\sum_{r=1}^{n} \bigl(A f(r) + B g(r)\bigr) = A\sum_{r=1}^{n} f(r) + B\sum_{r=1}^{n} g(r)$$

where $A$ and $B$ are constants. A constant sum counts itself $n$ times: $\sum_{r=1}^{n} c = cn$.

### 2. The three standard results

$$\sum_{r=1}^{n} r = \frac{n(n+1)}{2}$$

$$\sum_{r=1}^{n} r^2 = \frac{n(n+1)(2n+1)}{6}$$

$$\sum_{r=1}^{n} r^{3} = \left(\frac{n(n+1)}{2}\right)^{2}$$

The first is the familiar arithmetic series with first term $1$ and last term $n$. The third is the square of the first: the sum of the first $n$ cubes equals the square of the sum of the first $n$ integers.

**Why the squares result is true (method of differences).** Start from $(r-1)^3=r^3-3r^2+3r-1$, so

$$r^3-(r-1)^3 = 3r^2-3r+1.$$

Sum both sides from $r=1$ to $n$. The left side telescopes: $n^3-0$. So

$$n^3 = 3\sum r^2 - 3\sum r + n.$$

Put $\sum r=\frac{n(n+1)}{2}$ in, rearrange, and factorise:

$$3\sum r^2 = n^3+\frac{3n(n+1)}{2}-n = \frac{n(n+1)(2n+1)}{2},$$

so $\sum r^2=\frac{n(n+1)(2n+1)}{6}$. The cube result follows in the same way from $(r+1)^4-r^4$ or by induction.

### 3. Numbered method for a polynomial sum

1. Expand the brackets so the summand is a sum of powers of $r$ and constants.
2. Split the sigma into separate sums using the linearity rules, and take out numerical factors.
3. Replace each $\sum r^k$ by its standard formula, and each constant $c$ by $cn$.
4. Factorise the answer (a common factor and, for a cubic result, a linear factor such as $n$ or $n+1$).
5. Check with $n=1$ (the answer must equal the first term) and sometimes $n=2$.

### 4. Shifting the index

If the sum starts at $r=2$ or ends early, subtract the missing terms:

$$\sum_{r=2}^{n} r^2 = \frac{n(n+1)(2n+1)}{6} - 1^2.$$

More generally $\sum_{r=k}^{n} f(r)=\sum_{r=1}^{n} f(r)-\sum_{r=1}^{k-1} f(r)$.

### 5. Useful consequences to recognise

- $\sum_{r=1}^{n}(2r-1)=n^2$ (the first $n$ odd numbers).
- $\sum_{r=1}^{n} r(r+1)=\sum(r^2+r)=\frac{n(n+1)(n+2)}{3}$.
- $\sum_{r=1}^{n} (ar+b)=a\frac{n(n+1)}{2}+bn$.

## Key terms

| Term | Meaning |
| --- | --- |
| Sigma notation | The symbol $\sum$ meaning "add up"; $\sum_{r=1}^{n}f(r)=f(1)+\cdots+f(n)$. |
| Dummy variable | The letter $r$ inside a sum; replacing it by $k$ changes nothing. |
| Standard sum | One of $\sum r$, $\sum r^2$, $\sum r^3$ with its known formula. |
| Linearity | $\sum(Af(r)+Bg(r))=A\sum f(r)+B\sum g(r)$ for constants $A,B$. |
| Telescoping | Cancelling interior terms when summing a difference such as $f(r)-f(r+1)$. |
| Summand | The expression $f(r)$ being added inside the sum. |
| Index shift | Changing the starting value of $r$ and adding or subtracting the missing terms. |
| Polynomial sum | A sum whose summand expands into powers of $r$ and constants. |
| Lower and upper limits | The starting value ($r=1$) and ending value ($r=n$) of the sum. |
| Proof by induction | Proving a sum formula by checking $n=1$ and showing $n=k$ implies $n=k+1$. |
| Method of differences | Deriving a sum by telescoping a difference of consecutive terms. |
| Check value | Testing the formula at $n=1$ or $n=2$ against direct addition. |

## Worked examples

### Example 1 (2 marks)
Find $\sum_{r=1}^{n} (4r^2 - r + 5)$ in terms of $n$.

Solution:
1. Split the sum: $4\sum r^2 - \sum r + \sum 5$ (M1).
2. Substitute the standard results: $4\cdot\frac{n(n+1)(2n+1)}{6} - \frac{n(n+1)}{2} + 5n$ (M1, A1 for the correct terms).
3. Put over the common denominator $6$:
$$\frac{4n(n+1)(2n+1)-3n(n+1)+30n}{6} = \frac{n\bigl(8n^2+12n+4-3n-3+30\bigr)}{6}.$$
4. Simplify:
$$\sum_{r=1}^{n}(4r^2-r+5)=\frac{n(8n^2+9n+31)}{6}.$$
**(A1)** Check $n=1$: $4-1+5=8$ and $\frac{1(8+9+31)}{6}=8$. ✓

### Example 2 (3 marks)
Evaluate $\sum_{r=1}^{20} (2r^3 - r^2)$.

Solution:
1. Split: $2\sum r^3-\sum r^2$. With $n=20$, $\sum r=\frac{20\cdot21}{2}=210$ (B1).
2. $\sum r^3=210^2=44100$ and $\sum r^2=\frac{20\cdot21\cdot41}{6}=2870$ (M1).
3. Answer: $2(44100)-2870=85330$ (A1).

### Example 3 (3 marks)
Find $\sum_{r=1}^{n}(r+1)^2$ in terms of $n$.

Solution:
1. Expand: $(r+1)^2=r^2+2r+1$, so the sum is $\sum r^2+2\sum r+\sum 1$ (M1).
2. Substitute (A1):
$$\frac{n(n+1)(2n+1)}{6}+n(n+1)+n.$$
3. Put over $6$: $(n+1)(2n+1)+6(n+1)+6=2n^2+3n+1+6n+6+6=2n^2+9n+13$, so
$$\frac{n(2n^2+9n+13)}{6}.$$
**(A1)** Check $n=1$: $4$; $\frac{1(2+9+13)}{6}=4$. ✓
4. Shorter check by index shift: $(r+1)^2$ for $r=1,\dots,n$ runs through $2^2,3^2,\dots,(n+1)^2$, which is $\sum_{k=1}^{n+1}k^2-1^2$, so the sum is also
$$\frac{(n+1)(n+2)(2n+3)}{6}-1.$$
Both forms agree: for $n=1$, $\frac{2\cdot3\cdot5}{6}-1=4$. ✓

### Example 4 (4 marks)
Prove by induction that $\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}$.

Solution:
1. Base case $n=1$: left side $1$, right side $\frac{1\cdot2\cdot3}{6}=1$. True (B1).
2. Assume the result for $n=k$: $\sum_{r=1}^{k} r^2=\frac{k(k+1)(2k+1)}{6}$.
3. For $n=k+1$ add the next term:
$$\sum_{r=1}^{k+1} r^2=\frac{k(k+1)(2k+1)}{6}+(k+1)^2$$
(M1).
4. Factor out $\frac{(k+1)}{6}$:
$$\frac{(k+1)\bigl(k(2k+1)+6(k+1)\bigr)}{6}=\frac{(k+1)(2k^2+7k+6)}{6}.$$
5. Factorise $2k^2+7k+6=(k+2)(2k+3)$, giving
$$\frac{(k+1)(k+2)(2(k+1)+1)}{6}$$
(M1, A1), which is the $n=k+1$ formula.
6. Since it holds for $n=1$ and $n=k\Rightarrow n=k+1$, it holds for all $n\ge1$ (A1 statement).

## Exam technique and mark-scheme wording

- "**Show that**" means the answer is given: expand, split and substitute the standard sums; every standard result used is usually an accuracy mark (A1).
- "**Hence**" or "**using your result for $\sum r^2$**": use the previous part; do not start again.
- When a question says "**in terms of $n$**", give the answer **factorised**, e.g. $\frac{n(8n^2+9n+31)}{6}$; unsimplified sums of three standard results can score M1 and A1 but not the final accuracy mark.
- For an induction proof, write four things: the base case, "assume true for $n=k$", the $n=k+1$ algebra, and the conclusion sentence "therefore true for all $n$ by induction". Each is a separate mark.
- For a numerical sum $\sum_{r=1}^{20}$, write the substituted values (M1) before arithmetic; answers are exact integers.
- If a sum starts at $r=2$ or $r=0$, adjust with the subtraction $\sum_{1}^{n}-\sum_{1}^{k-1}$; examiners accept one clear subtracted term.
- Common command wording: "evaluate", "find", "show that", "prove by induction". "Evaluate" wants a number; "find" wants an expression in $n$.
- AO2 reasoning: explaining *why* the telescoping $(r-1)^3$ identity gives $\sum r^2$ (or why $(2r-1)=n^2$) earns the explanation mark.

## Common examiner mistakes

1. **Forgetting the $6$ in the squares formula**: it is $\frac{n(n+1)(2n+1)}{6}$, not $\frac{n(n+1)(2n+1)}{2}$.
2. **Using $\sum r = n^2$**: $\sum r=\frac{n(n+1)}{2}$; the sum of the first $n$ *odd* numbers is $n^2$.
3. **Forgetting $\sum 1 = n$**: a constant $5$ summed from $r=1$ to $n$ gives $5n$, not $5$.
4. **Wrong cube formula**: $\sum r^3=\left(\frac{n(n+1)}{2}\right)^2$, not $\frac{n(n+1)(2n+1)}{6}$ or $\frac{n^3(n+1)^3}{4}$ written without the bracket.
5. **Not splitting negative signs**: $\sum(4r^2-r+5)=4\sum r^2-\sum r+5n$; a missed minus sign changes the answer.
6. **Not factorising the final expression**, so the "in terms of $n$" accuracy mark is lost.
7. **Induction omission**: failing to state the base case, or writing "true for $n=k+1$" without deriving it from $n=k$.
8. **Adding terms from a different start**: quoting $\sum_{r=2}^{n}r^2=\frac{n(n+1)(2n+1)}{6}$ — you must subtract $1^2$.

## Self-check quiz

1. Find $\sum_{r=1}^{n}(3r+2)$ in factorised form.
2. Evaluate $\sum_{r=1}^{10} r^3$.
3. Find $\sum_{r=1}^{n}(r^2+1)$ in terms of $n$.
4. Find $\sum_{r=1}^{n}(r+1)^3$ in terms of $n$.
5. Show that the sum of the first $n$ odd numbers is $n^2$.
6. Find $\sum_{r=1}^{n} r(r+1)$ in factorised form.
7. Evaluate $\sum_{r=1}^{15}(2r^2+1)$.
8. Evaluate $\sum_{r=10}^{20} r^2$.

```youtube
id: mYoZvVz5c6s
title: A-Level Further Maths D3-01 Summations: Introduction
channel: TLMaths
```

## Self-check answers

1. $\sum(3r+2)=3\cdot\frac{n(n+1)}{2}+2n=\frac{n(3n+7)}{2}$ (M1 for each sum, A1).
2. $\sum_{1}^{10}r^3=\left(\frac{10\cdot11}{2}\right)^2=55^2=3025$ (A1).
3. $\sum(r^2+1)=\frac{n(n+1)(2n+1)}{6}+n$ (A1).
4. $(r+1)^3$ for $r=1,\dots,n$ gives $\sum_{k=2}^{n+1}k^3=\left(\frac{(n+1)(n+2)}{2}\right)^2-1$ (M1, A1). Check $n=1$: $8$; $3^2-1=8$.
5. $\sum_{r=1}^{n}(2r-1)=2\cdot\frac{n(n+1)}{2}-n=n(n+1)-n=n^2$ (M1, A1).
6. $\sum(r^2+r)=\frac{n(n+1)(2n+1)}{6}+\frac{n(n+1)}{2}=\frac{n(n+1)(2n+4)}{6}=\frac{n(n+1)(n+2)}{3}$ (M1, A1). Check $n=1$: $2$.
7. $2\cdot\frac{15\cdot16\cdot31}{6}+15=2(1240)+15=2495$ (M1, A1).
8. $\sum_{r=10}^{20}r^2=\frac{20\cdot21\cdot41}{6}-\frac{9\cdot10\cdot19}{6}=2870-285=2585$ (M1, A1).
