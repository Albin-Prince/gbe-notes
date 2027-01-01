**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D5.

## What you need to know

**Analogy:** A geometric sequence is like a bouncing ball that rises to the same fraction of its last height each time: 100 cm, then 80 cm, then 64 cm, then 51.2 cm. Each bounce multiplies the height by 0.8.

A **sequence** is an ordered list of numbers, called **terms**. A **geometric sequence** is a sequence in which you go from one term to the next by multiplying by the same fixed number each time. That multiplier is the **common ratio** $r$.

To find $r$, divide any term by the term before it: $r=\frac{u_{n+1}}{u_n}$. If every term is 5 times the one before, then $r=5$; if each term is 20% less than the one before, then $r=0.8$.

### 1. The $n$th term

If the first term is $a$, then
$$u_n=ar^{n-1}.$$
The power is $n-1$, not $n$: the first term is $ar^0=a$, the second is $ar^1=ar$, and so on.

For example, 3, 6, 12, 24, ... has $a=3$ and $r=2$, so $u_{10}=3\times2^9=1536$.

The size of $r$ tells you how the sequence behaves:

| Value of $r$ | Behaviour | Example |
| --- | --- | --- |
| $r>1$ | Terms grow in size, all the same sign | 2, 6, 18, ... ($r=3$) |
| $0<r<1$ | Positive terms decrease towards 0 | 8, 4, 2, ... ($r=\frac12$) |
| $r<0$ | Signs alternate and sizes grow if $\lvert r\rvert>1$ | 2, $-6$, 18, ... ($r=-3$) |
| $r=1$ | Every term equals $a$ | 7, 7, 7, ... |
| $r=0$ | All terms after the first are 0 | 4, 0, 0, ... |

### 2. Finding $a$ and $r$ from two terms

Two terms give two equations. Divide one equation by the other to remove $a$:
$$u_p=ar^{p-1},\qquad u_q=ar^{q-1},\qquad \frac{u_q}{u_p}=r^{q-p}.$$
If $q-p$ is even, such as $r^2=4$, there are two values of $r$ (here $r=2$ or $r=-2$). Work out $a$ separately for each value, then answer the question for each case.

### 3. The sum of the first $n$ terms

Let $S_n=a+ar+ar^2+\dots+ar^{n-1}$.

1. Multiply by $r$: $rS_n=ar+ar^2+ar^3+\dots+ar^n$.
2. Subtract: $S_n-rS_n=a-ar^n$.
3. Factor: $S_n(1-r)=a(1-r^n)$.
4. Divide by $1-r$, which is allowed when $r\ne1$:
$$S_n=\frac{a(1-r^n)}{1-r}=\frac{a(r^n-1)}{r-1}.$$
The two forms are identical; pick the one that keeps the denominator positive. If $r=1$, the sequence is $a,a,a,\dots$ and $S_n=na$.

### 4. Sum to infinity

If $\lvert r\rvert<1$, then $r^n$ becomes as small as you like as $n$ grows, so $S_n$ gets closer and closer to a fixed number. That limit is the **sum to infinity**:
$$S_\infty=\frac{a}{1-r}\qquad\text{only when }\lvert r\rvert<1.$$
If $\lvert r\rvert\ge1$ and $a\ne0$, the terms do not tend to 0, so the series **diverges** and no finite sum exists. Always write the condition $\lvert r\rvert<1$ before using $S_\infty$.

Useful check: the "tail" left after $n$ terms is $S_\infty-S_n=\frac{ar^n}{1-r}$.

### 5. Using logarithms to count terms

To find the smallest $n$ with $u_n>k$ (or the first $n$ with $u_n<k$), solve $ar^{n-1}>k$ with logarithms:
$$r^{n-1}>\frac{k}{a}\quad\Rightarrow\quad (n-1)\ln r>\ln\frac{k}{a}.$$
If $r<1$ then $\ln r$ is negative, so dividing by $\ln r$ reverses the inequality. Since $n$ is a whole number, round up. Check the term just before and the term you found.

### 6. What the formulae booklet gives

The AQA formulae booklet (Appendix B) gives $u_n=ar^{n-1}$, $S_n=\frac{a(1-r^n)}{1-r}$ and $S_\infty=\frac{a}{1-r}$ for $\lvert r\rvert<1$. You must still quote the condition $\lvert r\rvert<1$ and check that a sum to infinity is asked for before using it.

## Key terms

| Term | Meaning |
| --- | --- |
| Sequence | An ordered list of numbers called terms |
| Term | One entry in a sequence; $u_n$ is the term in position $n$ |
| Geometric sequence | A sequence with a constant multiplier from one term to the next |
| Common ratio $r$ | The fixed multiplier, $r=\frac{u_{n+1}}{u_n}$ |
| First term $a$ | $u_1$, the starting value |
| Geometric series | The sum of the terms of a geometric sequence |
| $S_n$ | The sum of the first $n$ terms |
| Convergent | The running total settles towards a finite limit |
| Divergent | No finite sum exists; happens when $\lvert r\rvert\ge1$ and $a\ne0$ |
| Sum to infinity $S_\infty$ | The limit of $S_n$ for $\lvert r\rvert<1$, equal to $\frac{a}{1-r}$ |
| Alternating | Signs change at each step, which happens when $r<0$ |
| Growth factor | The ratio written as a decimal multiplier, such as $1.05$ for 5% growth |

## Worked examples

### Example 1: term and sum from a list (5 marks)

The geometric sequence 3, 6, 12, ... has first term $a=3$. Find (a) the common ratio, (b) $u_{10}$, (c) $S_{10}$.

1. $r=\frac{6}{3}=2$. (B1)
2. $u_{10}=3\times2^9=3\times512=1536$. (M1 A1)
3. $S_{10}=\frac{3(2^{10}-1)}{2-1}=3(1024-1)=3069$. (M1 A1)

### Example 2: finding $a$ and $r$ from two terms (6 marks)

The 3rd term of a geometric sequence is 12 and the 6th term is 96. Find $a$ and $r$, and find the least $n$ for which $u_n>1000$.

1. $ar^2=12$ and $ar^5=96$. (M1)
2. Divide: $r^3=\frac{96}{12}=8$, so $r=2$. (M1 A1)
3. Substitute: $a=12\div2^2=3$. (A1)
4. Solve $3\times2^{n-1}>1000$: $2^{n-1}>333.3$, so $(n-1)\ln2>\ln333.3$ and $n-1>8.38$. (M1)
5. Hence $n>9.38$, so the least whole number is $n=10$. Check: $u_9=768$ and $u_{10}=1536$. (A1)

### Example 3: sum to infinity and a partial sum (4 marks)

A geometric series has first term 8 and sum to infinity 12. Find (a) the common ratio $r$, (b) $S_5$ as a fraction and as a decimal.

1. $\frac{8}{1-r}=12$, so $1-r=\frac{8}{12}=\frac23$ and $r=\frac13$. Since $\lvert r\rvert<1$, the sum converges. (M1 A1)
2. $S_5=\frac{8(1-(1/3)^5)}{1-1/3}=\frac{8\times\frac{242}{243}}{\frac23}=\frac{968}{81}=11.95$ to 3 s.f. (M1 A1)
Check: $S_\infty-S_5=\frac{8/243}{2/3}=\frac{4}{81}$ and $12-\frac{968}{81}=\frac{972-968}{81}=\frac{4}{81}$.

### Example 4: two possible ratios (5 marks)

A geometric series has 2nd term 6 and 4th term $\frac32$. Find both possible values of $r$ and, for each, the sum to infinity.

1. $ar=6$ and $ar^3=\frac32$. (B1)
2. Divide: $r^2=\frac{3/2}{6}=\frac14$, so $r=\frac12$ or $r=-\frac12$. (M1 A1)
3. If $r=\frac12$ then $a=12$ and $S_\infty=\frac{12}{1-\frac12}=24$. If $r=-\frac12$ then $a=-12$ and $S_\infty=\frac{-12}{1+\frac12}=-8$. Both have $\lvert r\rvert<1$. (M1 A1)

## Exam technique and mark-scheme wording

- "State the common ratio" is a direct accuracy mark: show $u_{n+1}\div u_n$ rather than just writing a value.
- Two terms: M1 for writing both equations or for dividing; A1 for $r$; A1 for $a$. If you find only one value of $r$ when $r^2$ appears, you lose the last accuracy mark.
- For any $S_\infty$ question write "$\lvert r\rvert<1$, so the series converges" before using $\frac{a}{1-r}$. This is often the explanation mark. Using $S_\infty$ when $\lvert r\rvert\ge1$ loses the method mark.
- "Use logarithms to find the least $n$" needs visible $\ln$ or $\log$ working and a whole-number answer. A value found by trial with no method earns at most the method mark.
- Give exact fractions or surds unless told to round. Round only at the last step; a rounded answer earns A0 if the question says "exact form".
- In context, say what $r$ means: "each year the value is multiplied by 0.85, a fall of 15%" earns the interpretation mark.
- Check with $S_\infty-S_n=\frac{ar^n}{1-r}$ when a sum to infinity is involved.

## Common examiner mistakes

1. Using $u_n=ar^n$ instead of $ar^{n-1}$, which makes the first term $ar$. Correct: the power is $n-1$ so that $u_1=a$.
2. Dividing the earlier term by the later one. Correct: $r$ is later term $\div$ earlier term.
3. Using $S_\infty=\frac{a}{1-r}$ when $\lvert r\rvert\ge1$, such as $r=2$. No finite sum exists then; write "diverges".
4. Missing the second value of $r$ when an even power appears: $r^2=\frac14$ gives both $r=\frac12$ and $r=-\frac12$. Work out $a$ for each.
5. Treating a geometric sequence like an arithmetic one and subtracting to find a common difference. Correct: divide to find the common ratio.
6. Using $S_n=\frac{a(1-r^n)}{1-r}$ with $r=1$, which divides by zero. If $r=1$ then $S_n=na$.
7. Dropping the sign when $r<0$: $2(-3)^3=-54$, not $54$. Keep the bracket round the negative ratio.
8. Rounding each term before adding a long sum. Keep the exact expression and round once at the end.

## Self-check quiz

1. State the common ratio of the geometric sequence 5, 15, 45, 135, ...
2. Find the 7th term of the geometric sequence with first term 2 and ratio 3.
3. A geometric sequence has $u_2=10$ and $u_5=80$. Find $r$ and $a$.
4. Find the sum of the first 6 terms of $4+2+1+\frac12+\dots$
5. Find $S_\infty$ for the geometric series with first term 18 and ratio $\frac23$.
6. For which values of $r$ does the sum to infinity $\frac{a}{1-r}$ exist?
7. A geometric series has first term 5 and ratio $-0.4$. Find $S_\infty$ as a fraction.
8. A quantity starts at 500 and falls by 20% each year. Write the term for year $n$ and find the first year when it falls below 200.

```youtube
id: QX1QjCsdPug
title: A-Level Maths: D5-01 Geometric Sequences: Introducing Geometric Sequences
channel: TLMaths
```

```youtube
id: Ud0vZp7RPx4
title: A-Level Maths: D5-08 Geometric Sequences: Introducing Summing to Infinity
channel: TLMaths
```

## Self-check answers

1. $r=\frac{15}{5}=3$. (1 mark)
2. $u_7=2\times3^6=2\times729=1458$. (1 mark)
3. $\frac{u_5}{u_2}=r^3=\frac{80}{10}=8$, so $r=2$. Then $a=\frac{10}{2}=5$. (2 marks)
4. $a=4$, $r=\frac12$: $S_6=\frac{4(1-(1/2)^6)}{1-1/2}=8\left(1-\frac{1}{64}\right)=\frac{63}{8}=7.875$. (2 marks)
5. $\lvert r\rvert=\frac23<1$, so $S_\infty=\frac{18}{1-\frac23}=18\times3=54$. (2 marks)
6. $\lvert r\rvert<1$, that is $-1<r<1$. (1 mark)
7. $\lvert r\rvert=0.4<1$, so $S_\infty=\frac{5}{1-(-0.4)}=\frac{5}{1.4}=\frac{25}{7}\approx3.57$. (2 marks)
8. Year 1 is 500, so year $n$ is $500\times0.8^{n-1}$. Solve $500\times0.8^{n-1}<200$: $0.8^{n-1}<0.4$, so $(n-1)\ln0.8<\ln0.4$. Since $\ln0.8<0$ the inequality reverses: $n-1>4.106$, so $n>5.106$ and the first year is $n=6$. Check: $500\times0.8^4=204.8$ and $500\times0.8^5=163.84$. (3 marks)
