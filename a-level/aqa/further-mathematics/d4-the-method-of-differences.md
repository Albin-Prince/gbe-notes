**Specification:** AQA A-Level Further Mathematics 7367 — Compulsory content, D4.

## What you need to know

**Analogy:** a row of dominoes falling: each one knocks over the next and only the first and last dominoes matter at the end. In a telescoping sum every middle term cancels with its neighbour, leaving only the first and last pieces.

The **method of differences** sums a series whose terms can be written as $f(r)-f(r+1)$ (or $f(r+1)-f(r)$). Almost everything cancels, and what remains is a short expression that often simplifies.

### 1. The telescoping idea

Suppose the $r$th term is $f(r)-f(r+1)$. Write out the first terms and the last terms:

$$\sum_{r=1}^{n}\bigl(f(r)-f(r+1)\bigr)=\bigl(f(1)-f(2)\bigr)+\bigl(f(2)-f(3)\bigr)+\cdots+\bigl(f(n)-f(n+1)\bigr).$$

Every $f(2),f(3),\dots,f(n)$ appears once with a plus and once with a minus, so they cancel:

$$\sum_{r=1}^{n}\bigl(f(r)-f(r+1)\bigr)=f(1)-f(n+1).$$

For the other orientation, $\sum_{r=1}^{n}\bigl(f(r+1)-f(r)\bigr)=f(n+1)-f(1)$.

### 2. Split into the right number of pieces

If the terms are $f(r)-f(r+k)$ (a gap of $k$), the first $k$ terms and the last $k$ terms survive:

$$\sum_{r=1}^{n}\bigl(f(r)-f(r+2)\bigr)=\bigl(f(1)+f(2)\bigr)-\bigl(f(n+1)+f(n+2)\bigr).$$

### 3. Where the difference comes from: partial fractions

Most AQA questions hide the difference inside an algebraic fraction. Split it first:

$$\frac{1}{r(r+1)}=\frac{1}{r}-\frac{1}{r+1}.$$

$$\frac{1}{r(r+2)}=\frac{1}{2}\left(\frac{1}{r}-\frac{1}{r+2}\right).$$

$$\frac{1}{4r^2-1}=\frac{1}{(2r-1)(2r+1)}=\frac{1}{2}\left(\frac{1}{2r-1}-\frac{1}{2r+1}\right).$$

$$\frac{2r+1}{r^2(r+1)^2}=\frac{1}{r^2}-\frac{1}{(r+1)^2}.$$

### 4. Numbered method

1. Write the general term in partial fractions or recognise it as $f(r)-f(r+k)$.
2. Write out the sum with the first three and last two terms shown explicitly, **with signs**.
3. Cancel the repeated terms, leaving the "head" and the "tail".
4. Simplify the surviving expression (factorise or combine fractions).
5. Check with $n=1$: the formula must equal the first term.

### 5. Sums to infinity and standard results

If $f(n+k)\to0$ as $n\to\infty$, the sum to infinity is just the head. For example $\sum_{r=1}^{\infty}\frac{1}{r(r+1)}=1$.

The standard result $\sum_{r=1}^{n}r^2=\frac{n(n+1)(2n+1)}{6}$ can be derived by telescoping cubes:

$$r^3-(r-1)^3=3r^2-3r+1 \;\Rightarrow\; n^3=3\sum r^2-3\sum r+n,$$

and solving for $\sum r^2$. The same trick with fourth powers gives $\sum r^3$.

## Key terms

| Term | Meaning |
| --- | --- |
| Method of differences | Summing by writing terms as differences so that interior terms cancel. |
| Telescoping sum | A sum in which consecutive terms cancel, leaving the ends. |
| Head and tail | The surviving first term(s) and last term(s) after cancelling. |
| Partial fractions | Splitting a fraction into simpler fractions, e.g. $\frac{1}{r(r+1)}=\frac{1}{r}-\frac{1}{r+1}$. |
| Gap of $k$ | A difference $f(r)-f(r+k)$: the first $k$ and last $k$ terms survive. |
| Sum to infinity | The limit of the partial sum as $n\to\infty$, when the tail tends to $0$. |
| Dummy variable | The letter $r$ inside the sum; it can be renamed freely. |
| General term | The expression $u_r$ that gives the $r$th term of the series. |
| Standard sums | $\sum r$, $\sum r^2$, $\sum r^3$ used in polynomial sums. |
| Check value | Substituting $n=1$ into the closed form to test it against the first term. |
| Convergence of the tail | The condition $f(n+k)\to0$ that makes a sum to infinity finite. |
| Rewriting orientation | Choosing $f(r)-f(r+k)$ or $f(r+k)-f(r)$ to match the signs of the series. |

## Worked examples

### Example 1 (4 marks)
Show that $\sum_{r=1}^{n}\frac{1}{r(r+1)}=\frac{n}{n+1}$.

Solution:
1. Partial fractions: $\frac{1}{r(r+1)}=\frac{1}{r}-\frac{1}{r+1}$ (B1).
2. Write out:
$$\left(1-\frac12\right)+\left(\frac12-\frac13\right)+\cdots+\left(\frac1n-\frac{1}{n+1}\right)$$
(M1 for the telescoping layout).
3. Cancel everything except $1$ and $-\frac{1}{n+1}$:
$$\sum_{r=1}^{n}\frac{1}{r(r+1)}=1-\frac{1}{n+1}=\frac{n}{n+1}.$$
**(M1, A1)** Check $n=1$: $\frac12$ on both sides. ✓

### Example 2 (4 marks)
Find $\sum_{r=1}^{n}\frac{1}{4r^2-1}$.

Solution:
1. Factorise: $4r^2-1=(2r-1)(2r+1)$ (B1).
2. Partial fractions: $\frac{1}{(2r-1)(2r+1)}=\frac{1}{2}\left(\frac{1}{2r-1}-\frac{1}{2r+1}\right)$ (M1).
3. Sum the bracket:
$$\left(1-\frac13\right)+\left(\frac13-\frac15\right)+\cdots+\left(\frac{1}{2n-1}-\frac{1}{2n+1}\right)=1-\frac{1}{2n+1}.$$
(M1)
4. Multiply by $\frac12$: $\frac12\left(1-\frac{1}{2n+1}\right)=\frac{n}{2n+1}$ (A1). Check $n=1$: $\frac13$. ✓

### Example 3 (5 marks)
Find $\sum_{r=1}^{n}\frac{2r+1}{r^2(r+1)^2}$.

Solution:
1. Notice $\frac{1}{r^2}-\frac{1}{(r+1)^2}=\frac{(r+1)^2-r^2}{r^2(r+1)^2}=\frac{2r+1}{r^2(r+1)^2}$ (M1).
2. Sum:
$$\left(1-\frac14\right)+\left(\frac14-\frac19\right)+\cdots+\left(\frac{1}{n^2}-\frac{1}{(n+1)^2}\right).$$
(M1)
3. No $2$ appears anywhere, so the gap is $1$ and only the head survives:
$$\sum_{r=1}^{n}\frac{2r+1}{r^2(r+1)^2}=1-\frac{1}{(n+1)^2}.$$
**(M1, A1)**
4. Sum to infinity: as $n\to\infty$ the tail goes to $0$, so the sum is $1$ (A1).

### Example 4 (5 marks)
Use the method of differences to find $\sum_{r=1}^{n} r^2$.

Solution:
1. Expand the difference: $r^3-(r-1)^3=3r^2-3r+1$, so $r^2=\frac{1}{3}\bigl(r^3-(r-1)^3\bigr)+\frac{1}{3}\bigl(3r-1\bigr)$ (M1).
2. Sum from $r=1$ to $n$: the first part telescopes to $n^3$, so
$$n^3=3\sum r^2-3\sum r+n.$$
(M1)
3. Put $\sum r=\frac{n(n+1)}{2}$ in:
$$3\sum r^2=n^3+\frac{3n(n+1)}{2}-n.$$
(M1, A1)
4. Simplify: $2n^3+3n(n+1)-2n=2n^3+3n^2+n=n(2n^2+3n+1)=n(n+1)(2n+1)$. Divide by $6$:
$$\sum_{r=1}^{n} r^2=\frac{n(n+1)(2n+1)}{6}.$$
**(A1)** Check $n=1$: $1$. ✓

## Exam technique and mark-scheme wording

- "**Show that**" with a given answer: the first mark is usually for the **partial fractions**, the next for the **telescoping layout**, and the last for the **simplified result**. Show at least three terms and the last term with signs.
- Write the cancellation with a line of dots: $\left(1-\frac12\right)+\left(\frac12-\frac13\right)+\cdots+\left(\frac1n-\frac{1}{n+1}\right)$. This earns the method mark even if the final algebra slips.
- For a gap of $2$ (e.g. $f(r)-f(r+2)$) examiners expect the **first two and last two** terms; a single head mark is for showing both surviving terms.
- "**Find the sum to infinity**" says the series converges: write the limit of the tail as $n\to\infty$ (a line such as "as $n\to\infty$, $\frac{1}{n+1}\to0$").
- "**Hence**" after a partial-fractions part means use those fractions; re-deriving them earns no extra credit.
- Simplification must be **as a single fraction or factorised**. An unsimplified difference of two terms may lose the final A1.
- An AO3 modelling question may ask you to sum annual payments or areas given by a formula $\frac{1}{r(r+1)}$; you must state the value in context with any units.
- Set out the algebra in columns: the marker looks for each cancelled pair, so do not combine two steps on one line.

## Common examiner mistakes

1. **Wrong split**: writing $\frac{1}{r(r+1)}=\frac{1}{r}-\frac{1}{r+1}$ is correct, but $\frac{1}{r(r+2)}$ needs $\frac{1}{2}\left(\frac{1}{r}-\frac{1}{r+2}\right)$; forgetting the $\frac{1}{2}$ is the most common error.
2. **Losing a sign**: if the term is $f(r+1)-f(r)$ the answer is $f(n+1)-f(1)$, not $f(1)-f(n+1)$.
3. **Assuming only one term survives**: with a gap of $2$ you must keep two terms at each end.
4. **Writing the sum without the dots or cancellation**: examiners cannot award the method mark if the telescoping is not shown.
5. **Not simplifying**: the answer $\frac12\left(1-\frac{1}{2n+1}\right)$ must be simplified to $\frac{n}{2n+1}$ for the final accuracy mark.
6. **Sum to infinity with a non-zero tail**: only take the limit if the tail $f(n+k)\to0$; otherwise the series diverges.
7. **Confusing the series index with the answer**: the answer is in terms of $n$, never $r$.
8. **Dropping the factor in front of the sum**: for $\frac{1}{4r^2-1}$ the $\frac12$ must multiply every term, including the head.

## Self-check quiz

1. Find $\sum_{r=1}^{n}\frac{1}{r(r+1)}$.
2. Find $\sum_{r=1}^{n}\left(\frac{1}{r}-\frac{1}{r+1}\right)$.
3. Find $\sum_{r=1}^{n}\frac{1}{(2r+1)(2r+3)}$.
4. Find $\sum_{r=1}^{n}\left(\frac{2}{r}-\frac{2}{r+1}\right)$.
5. Find $\sum_{r=1}^{n}\frac{1}{r(r+3)}$.
6. Find $\sum_{r=1}^{\infty}\frac{1}{r(r+1)(r+2)}$.
7. Find $\sum_{r=1}^{n}\frac{1}{r(r+1)(r+2)}$.
8. Show that $\sum_{r=1}^{n}\left(\frac{1}{(r+1)^2}-\frac{1}{r^2}\right)=-\frac{n(n+2)}{(n+1)^2}$.

```youtube
id: a-MQg6ygQS0
title: A-Level Further Maths D4-01 Method of Differences: Example 1
channel: TLMaths
```

## Self-check answers

1. $\frac{1}{r(r+1)}=\frac1r-\frac{1}{r+1}$, so the sum telescopes to $1-\frac{1}{n+1}=\frac{n}{n+1}$ (M1, A1). Check $n=1$: $\frac12$.
2. This is the telescoping sum written out: $1-\frac{1}{n+1}=\frac{n}{n+1}$ (B1).
3. $\frac{1}{(2r+1)(2r+3)}=\frac12\left(\frac{1}{2r+1}-\frac{1}{2r+3}\right)$ (M1); sum $=\frac12\left(\frac13-\frac{1}{2n+3}\right)=\frac12\cdot\frac{2n}{3(2n+3)}=\frac{n}{3(2n+3)}$ (M1, A1). Check $n=1$: $\frac{1}{15}$.
4. Each term is $\frac{2}{r}-\frac{2}{r+1}$, so only the head survives: $2\left(1-\frac{1}{n+1}\right)=\frac{2n}{n+1}$ (M1, A1). Check $n=1$: $1$.
5. $\frac{1}{r(r+3)}=\frac13\left(\frac1r-\frac{1}{r+3}\right)$ (M1). The gap is $3$, so the head is $\frac13\left(1+\frac12+\frac13\right)=\frac{11}{18}$ and the tail is $\frac13\left(\frac{1}{n+1}+\frac{1}{n+2}+\frac{1}{n+3}\right)$, giving $\frac{11}{18}-\frac13\left(\frac{1}{n+1}+\frac{1}{n+2}+\frac{1}{n+3}\right)$ (M1, A1). Check $n=1$: $\frac{11}{18}-\frac13\cdot\frac{13}{12}=\frac14=\frac{1}{1\cdot4}$. ✓
6. $\frac{1}{r(r+1)(r+2)}=\frac12\left(\frac{1}{r(r+1)}-\frac{1}{(r+1)(r+2)}\right)$ (M1), so the partial sum is $\frac12\left(\frac12-\frac{1}{(n+1)(n+2)}\right)$. As $n\to\infty$ the tail $\to0$, so the sum is $\frac14$ (A1).
7. Same split: $\frac12\left(\frac12-\frac{1}{(n+1)(n+2)}\right)=\frac14-\frac{1}{2(n+1)(n+2)}$ (M1, A1). Check $n=1$: $\frac14-\frac{1}{12}=\frac16=\frac{1}{1\cdot2\cdot3}$. ✓
8. Rewrite as $\sum\left(f(r+1)-f(r)\right)$ with $f(r)=\frac{1}{r^2}$: the sum is $f(n+1)-f(1)=\frac{1}{(n+1)^2}-1$ (M1). Then $\frac{1}{(n+1)^2}-1=\frac{1-(n+1)^2}{(n+1)^2}=\frac{-n^2-2n}{(n+1)^2}=-\frac{n(n+2)}{(n+1)^2}$ (M1, A1). Check $n=1$: $\frac14-1=-\frac34$. ✓
