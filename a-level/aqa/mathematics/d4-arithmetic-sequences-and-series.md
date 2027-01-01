**Specification:** AQA A-Level Mathematics 7357 — 3.2–3.11 Pure mathematics, D4.

## What you need to know

**Analogy:** an arithmetic sequence is like saving the same amount each week. Each new total adds the same step, and the sum of all the weeks is easy to find by pairing the first week with the last.

An **arithmetic sequence** is a list of numbers in which the difference between consecutive terms is constant. That constant is the **common difference** $d$.

### 1. The $n$th term

If the first term is $a$ and the common difference is $d$:

$$u_n=a+(n-1)d.$$

The formula is not in the formulae booklet; it must be recalled. You start at $a$ and add $d$ exactly $n-1$ times to reach $u_n$.

Check: $u_1=a$, $u_2=a+d$, $u_3=a+2d$.

If you know two terms, $u_p$ and $u_q$, subtract them: $u_q-u_p=(q-p)d$. This gives $d$, and then $a$.

### 2. The sum of the first $n$ terms

Write the sum forwards and backwards and add:

$$S_n=a+(a+d)+\cdots+\bigl(a+(n-1)d\bigr)$$

$$S_n=\bigl(a+(n-1)d\bigr)+\cdots+(a+d)+a.$$

Adding both lines gives $2S_n=n\bigl(2a+(n-1)d\bigr)$, so

$$S_n=\frac n2\bigl(2a+(n-1)d\bigr).$$

If the last term is $l$, then $l=a+(n-1)d$, which gives the second form

$$S_n=\frac n2(a+l).$$

Use the second form when the first and last terms are known; use the first when $a$ and $d$ are known. Neither form is in the formulae booklet.

### 3. Finding $n$ or unknown constants

- Two terms given: subtract to get $d$, then substitute to get $a$.
- $S_n$ and $a$, $d$ given, $n$ unknown: substitute into $S_n=\frac n2(2a+(n-1)d)$, multiply out, and solve the quadratic in $n$. Reject any negative or non-whole answer, since $n$ must be a positive integer.
- Sigma notation can describe the same sum: $\sum_{r=1}^{n}(a+(r-1)d)$ is an arithmetic series with $n$ terms.

### 4. Modelling with arithmetic sequences

Arithmetic sequences model situations with a constant change per step: a fixed annual salary rise, equal yearly depreciation, a fixed number of items added each day. State what $a$ and $d$ represent with units, and check whether a constant change is realistic (prices tend to rise by a percentage, not a fixed amount).

## Key terms

| Term | Meaning |
| --- | --- |
| Arithmetic sequence | A list where consecutive terms differ by a constant |
| Common difference, $d$ | The constant amount added to reach the next term |
| First term, $a$ | $u_1$, the starting value |
| $n$th term, $u_n$ | $a+(n-1)d$ |
| Last term, $l$ | The final term of a finite sum |
| Arithmetic series | The sum of the terms of an arithmetic sequence |
| $S_n$ | The sum of the first $n$ terms |
| $S_n=\frac n2(2a+(n-1)d)$ | Sum formula using the first term and common difference |
| $S_n=\frac n2(a+l)$ | Sum formula using the first and last terms |
| Number of terms, $n$ | A positive whole number; reject other roots |
| Decreasing arithmetic sequence | One with $d<0$ |
| Sigma form | $\sum_{r=1}^{n}(a+(r-1)d)$, the same sum in sigma notation |

## Worked examples

### Example 1: find $a$ and $d$ from two terms (3 marks)

The 5th term of an arithmetic sequence is $17$ and the 9th term is $29$. Find the first term and the common difference.

Solution: $u_9-u_5=4d=29-17=12$ (M1), so $d=3$ (A1). Then $a+4(3)=17$, so $a=5$ (A1).

### Example 2: sum of the first $n$ terms (3 marks)

For the sequence in Example 1, find the sum of the first 20 terms.

Solution: $S_{20}=\frac{20}{2}\bigl(2(5)+19(3)\bigr)$ (M1) $=10(10+57)$ (M1) $=670$ (A1).

### Example 3: find the number of terms for a given sum (5 marks)

The arithmetic series $4+7+10+\cdots$ has sum $175$. How many terms does it have?

Solution: Here $a=4$, $d=3$, so $S_n=\frac n2\bigl(8+3(n-1)\bigr)=\frac n2(3n+5)$ (M1). Setting this equal to $175$: $n(3n+5)=350$ (M1), so $3n^2+5n-350=0$ (M1). Using the quadratic formula: $n=\frac{-5\pm\sqrt{25+4200}}{6}=\frac{-5\pm65}{6}$ (A1). This gives $n=10$ or $n=-\frac{35}{3}$; $n$ must be a positive integer, so $n=10$ (A1). Check: $\frac{10}{2}(8+27)=5\times35=175$.

### Example 4: modelling with an arithmetic sequence (5 marks)

Maya's salary in her first year is $£24{,}000$. It rises by a fixed $£900$ each year. Find (a) her salary in year 8, and (b) her total earnings over the first 10 years.

Solution: This is arithmetic with $a=24{,}000$ and $d=900$. (a) $u_8=24{,}000+7(900)$ (M1) $=£30{,}300$ (A1). (b) $S_{10}=\frac{10}{2}\bigl(2(24{,}000)+9(900)\bigr)$ (M1) $=5(48{,}000+8{,}100)$ (A1) $=£280{,}500$ (A1).

## Exam technique and mark-scheme wording

- Start every solution with "Let $a$ be the first term and $d$ be the common difference"; this makes the following lines easy to follow and earns the first method mark.
- "Show that" requires the algebra from the formula, not just a substituted number. "Find" needs the final value.
- After solving a quadratic for $n$, always reject the root that is negative or not a whole number and say why: "$n$ is a positive integer, so $n=10$".
- If a question asks for the number of terms, give the value of $n$, not the last term. If it asks for the last term, use $a+(n-1)d$.
- In modelling, define the meaning of $n$ and the units of $a$ and $d$. Answer with a full sentence and units, e.g. "£30,300 in year 8".
- To check a sum, use the other form of the formula: $S_n=\frac n2(a+l)$ should give the same result as $\frac n2(2a+(n-1)d)$.
- For "how many terms of the series are needed for the sum to exceed $X$", solve the quadratic equality and take the next integer up, then check.

## Common examiner mistakes

1. Using $u_n=a+(n-1)d$ with $n$ replaced by $n+1$, or using $a+nd$. Correct: $u_1=a$, and $d$ is added $n-1$ times.
2. Mixing up the two sum forms, e.g. writing $S_n=\frac n2(2a+ld)$. Correct: $\frac n2(2a+(n-1)d)=\frac n2(a+l)$.
3. Forgetting to halve, or writing $\frac{n}{2}(a+l)$ when there are $n+1$ terms.
4. Accepting a negative or fractional value of $n$ from the quadratic. Correct: reject it and state the reason.
5. Confusing the common difference with the common ratio, or adding $d$ rather than subtracting when finding $a$ from a late term.
6. In modelling, failing to say what $d$ means (for example "£900 per year") and omitting units.
7. Dropping the brackets in $\frac n2(2a+(n-1)d)$ and multiplying only part of the expression by $n$.
8. Answering a "find $n$" question with the value of the last term.

## Self-check quiz

1. An arithmetic sequence has first term $7$ and common difference $4$. Find the 15th term.
2. For the sequence $3,7,11,\dots$, find the 10th term and the sum of the first 10 terms.
3. Find the sum of the first 30 even numbers $2+4+6+\cdots+60$.
4. An arithmetic sequence has 4th term $11$ and 10th term $35$. Find $a$ and $d$.
5. How many terms are there in the arithmetic sequence $5,8,11,\dots,32$?
6. Find the sum of the first 12 terms of an arithmetic sequence with $a=12$ and $d=-2$.
7. An arithmetic series has 8 terms, first term $6$ and last term $44$. Find its sum.
8. A bonus starts at $£2{,}000$ in year 1 and rises by $£150$ each year. Find the bonus in year 6 and the total bonus over the first 6 years.

```youtube
id: 7zDVw3DHXOA
title: A-Level Maths: D4-06 Arithmetic Sequences: Introducing Arithmetic Series
channel: TLMaths
```

## Self-check answers

1. $u_{15}=7+14(4)=63$. (2 marks)
2. $u_{10}=3+9(4)=39$; $S_{10}=\frac{10}{2}(3+39)=5\times42=210$. (3 marks)
3. $a=2$, $d=2$, $n=30$: $S_{30}=\frac{30}{2}(2+60)=15\times62=930$. (2 marks)
4. $u_{10}-u_4=6d=24$ (M1), so $d=4$ (A1) and $a=11-3(4)=-1$ (A1). (3 marks)
5. $32=5+3(n-1)$ gives $3(n-1)=27$, so $n-1=9$ and $n=10$. (2 marks)
6. $S_{12}=\frac{12}{2}\bigl(2(12)+11(-2)\bigr)=6(24-22)=12$. (2 marks)
7. $S_8=\frac82(6+44)=4\times50=200$. (2 marks)
8. $u_6=2000+5(150)=£2{,}750$ (M1 A1); $S_6=\frac62\bigl(2(2000)+5(150)\bigr)=3(4000+750)=£14{,}250$ (M1 A1). (4 marks)
