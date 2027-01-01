**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D3.

## What you need to know

**Analogy:** the symbol $\sum$ is an instruction to add up, like a "total" button. The letter below it tells you where to start, the letter above it tells you where to stop, and the expression after it is the recipe for each term.

The capital Greek letter sigma, $\sum$, means "the sum of". Sigma notation is a short way to write a long addition.

### 1. Reading sigma notation

$$\sum_{r=1}^{4}(2r+1)$$

means: let the index $r$ take the values $1,2,3,4$ in turn, work out $2r+1$ each time, and add the results:

$$3+5+7+9=24.$$

- The letter under $\sum$ is the **index**; it is set to the lower limit first and increased by 1 each time.
- The number above is the **upper limit**, the last value of the index.
- The number of terms is (upper limit) $-$ (lower limit) $+1$.

The index letter can be $r$, $k$, $i$ or any other letter; the letter itself does not matter.

### 2. Writing a sum in sigma notation

To write a list of terms as a sum, find a formula for the $r$th term and count the terms. For example $5+8+11+14$ has first term $5$, step $3$, so the $r$th term is $3r+2$ and there are $4$ terms:

$$5+8+11+14=\sum_{r=1}^{4}(3r+2).$$

If the index starts at a different value, adjust the formula or the limits. For example $\sum_{r=0}^{3}(3r+5)$ gives the same sum.

### 3. Rules for sigma

For constants $c$ and $d$:

$$\sum_{r=1}^{n}(a_r+b_r)=\sum_{r=1}^{n}a_r+\sum_{r=1}^{n}b_r,$$

$$\sum_{r=1}^{n}c\,a_r=c\sum_{r=1}^{n}a_r.$$

These let you split a complicated term into simple pieces.

### 4. Standard results

These three results are not in the formulae booklet; they must be recalled:

$$\sum_{r=1}^{n}1=n,\qquad \sum_{r=1}^{n}r=\frac{n(n+1)}{2},\qquad \sum_{r=1}^{n}r^2=\frac{n(n+1)(2n+1)}{6}.$$

So a sum such as $\sum_{r=1}^{n}(3r+2)$ becomes $3\sum r+2\sum 1=\frac{3n(n+1)}{2}+2n$, which simplifies to $\frac{n(3n+7)}{2}$.

### 5. Method for a sum with a different start

To find $\sum_{r=m}^{n}a_r$ with $m>1$, subtract the missing start:

$$\sum_{r=m}^{n}a_r=\sum_{r=1}^{n}a_r-\sum_{r=1}^{m-1}a_r.$$

## Key terms

| Term | Meaning |
| --- | --- |
| Sigma, $\sum$ | The symbol meaning "the sum of" |
| Index | The variable that counts through the terms, e.g. $r$ |
| Lower limit | The first value given to the index |
| Upper limit | The last value given to the index |
| Term of the sum | The expression after $\sum$, evaluated at each index value |
| Series | The sum of the terms of a sequence |
| Sequence | An ordered list of terms |
| Constant sum $\sum_{r=1}^{n}1$ | Equals $n$ |
| Sum of $r$ | $\sum_{r=1}^{n}r=\frac{n(n+1)}{2}$ |
| Sum of $r^2$ | $\sum_{r=1}^{n}r^2=\frac{n(n+1)(2n+1)}{6}$ |
| Number of terms | (Upper limit) $-$ (lower limit) $+1$ |
| Splitting a sum | Writing $\sum(a_r+b_r)$ as two separate sums |

## Worked examples

### Example 1: evaluate a sum (3 marks)

Evaluate $\sum_{r=1}^{4}(2r+1)$.

Solution: The terms are $2(1)+1=3$, $5$, $7$, $9$ (M1). There are $4$ terms, so the sum is $3+5+7+9=24$ (A1). Check: the terms form an arithmetic progression with mean $\frac{3+9}{2}=6$, so the sum is $4	imes6=24$ (A1).

### Example 2: sum of a linear expression (4 marks)

Show that $\sum_{r=1}^{n}(3r+2)=\frac{n(3n+7)}{2}$.

Solution: Split the sum and take out the constant:

$$\sum_{r=1}^{n}(3r+2)=3\sum_{r=1}^{n}r+2\sum_{r=1}^{n}1$$ (M1)

$$=3\cdot\frac{n(n+1)}{2}+2n$$ (M1)

$$=\frac{3n^2+3n+4n}{2}=\frac{n(3n+7)}{2}$$ (A1)

Check with $n=1$: left side $5$, right side $\frac{1\times10}{2}=5$ (A1).

### Example 3: using the standard results (5 marks)

Evaluate $\sum_{r=1}^{10}(r^2-2r)$.

Solution: Split the sum: $\sum r^2-2\sum r$ (M1). Now $\sum_{r=1}^{10}r^2=\frac{10\times11\times21}{6}=385$ (M1 A1) and $2\sum_{r=1}^{10}r=2\cdot\frac{10\times11}{2}=110$ (A1). Subtracting gives $385-110=275$ (A1).

### Example 4: sum starting at a value other than 1 (4 marks)

Evaluate $\sum_{r=4}^{10}(2r-1)$.

Solution: The first term is $2(4)-1=7$ and the last is $2(10)-1=19$ (M1). The number of terms is $10-4+1=7$ (A1). Using the arithmetic sum $\frac{n}{2}(a+l)$: $\frac72(7+19)=\frac72\times26=91$ (M1 A1).

## Exam technique and mark-scheme wording

- "Evaluate" means work out a number. "Show that" means prove the given result: start from the sigma expression and simplify to the answer, showing the split and the standard result.
- The method mark usually goes to splitting the sum or quoting the correct standard result $\sum r$ or $\sum r^2$. Write the formula for $\sum r^2$ with its $n(n+1)(2n+1)$ form; do not just write the final number for a general $n$.
- Count the terms carefully: from $r=m$ to $r=n$ there are $n-m+1$ terms, not $n-m$. Missing the "$+1$" is the most common error.
- When a sum starts at $r=2$ or higher, either subtract $\sum_{r=1}^{m-1}$ or list the arithmetic progression and use $\frac{n}{2}(a+l)$.
- For "write ... in sigma notation", give the correct formula for the $r$th term and the correct limits; both are needed for full marks.
- For AO2 reasoning, checking a general formula with a small value such as $n=1$ earns a check mark and shows good practice.

## Common examiner mistakes

1. Counting $n-m$ terms instead of $n-m+1$. Correct: $\sum_{r=4}^{10}$ has $7$ terms.
2. Using the wrong standard result for $\sum r^2$. Correct: $\sum_{r=1}^{n}r^2=\frac{n(n+1)(2n+1)}{6}$, not $\frac{n(n+1)}{2}$ squared.
3. Forgetting that a constant term needs a sum too. Correct: $\sum_{r=1}^{n}1=n$, so $2$ sums to $2n$.
4. Leaving $r$ in the answer to a sum to $n$. Correct: the answer depends only on $n$.
5. Subtracting limits instead of terms when changing the starting point, e.g. writing $\sum_{r=3}^{n}a_r=\sum_{r=1}^{n}a_r-a_3$. Correct: subtract $\sum_{r=1}^{2}a_r$.
6. Writing the wrong first term after changing the index, e.g. using $r=1$ instead of the stated lower limit.
7. Expanding every term up to $n=10$ and adding by hand when a standard result was intended; this wastes time and invites arithmetic slips.
8. Forgetting the factor outside the sum when a term is doubled: $2\sum r$ means both terms are included after the sum is worked out.

## Self-check quiz

1. Write $\sum_{r=1}^{5}3r$ in full and evaluate it.
2. Evaluate $\sum_{r=1}^{4}r^2$.
3. Evaluate $\sum_{r=1}^{6}(2r-3)$.
4. Express $5+8+11+14$ in sigma notation using an index starting at $1$.
5. Evaluate $\sum_{r=1}^{n}4$.
6. Show that $\sum_{r=1}^{n}(2r+1)=n(n+2)$.
7. Evaluate $\sum_{r=1}^{10}r^2-\sum_{r=1}^{5}r^2$.
8. How many terms are in $\sum_{r=5}^{20}(r+1)$?

```youtube
id: wkdMcYfknw8
title: A-Level Maths: D3-01 Sigma Notation: Introducing Sigma Notation
channel: TLMaths
```

## Self-check answers

1. $3+6+9+12+15=45$. (2 marks)
2. $\frac{4\times5\times9}{6}=30$. (1 mark)
3. Terms $-1,1,3,5,7,9$; sum $24$. Or $2\cdot21-3\cdot6=42-18=24$. (2 marks)
4. $\sum_{r=1}^{4}(3r+2)$. (2 marks)
5. $4n$. (1 mark)
6. $2\cdot\frac{n(n+1)}{2}+n=n(n+1)+n=n^2+2n=n(n+2)$. (2 marks)
7. $\sum_{r=1}^{10}r^2=385$ and $\sum_{r=1}^{5}r^2=55$, so the difference is $330$. (2 marks)
8. $20-5+1=16$ terms. (1 mark)
