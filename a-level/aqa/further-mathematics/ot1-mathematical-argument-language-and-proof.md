**Specification:** AQA A-Level Further Mathematics 7367 — Overarching themes, OT1.

## What you need to know

**Analogy:** a proof is like a set of directions to a place on a map. Each direction must be correct and must follow from the one before it; one wrong turn, or one missing direction, and the traveller does not arrive. A diagram is only a sketch of the map, not the journey itself.

Overarching theme **OT1** runs through the whole 7367 course. It asks you to write mathematics as a mathematician does: use words and symbols precisely, state what you are assuming, justify each step, and judge whether someone else's argument is sound. It is assessed in Papers 1 and 2 wherever you use proof, notation or reasoning.

### 1. The vocabulary of mathematical statements

These words have exact meanings. Use them correctly in explanations.

| Word | Meaning | Example |
| --- | --- | --- |
| Variable | a letter that stands for a value that can change | $x$ in $3x+2$ |
| Constant | a fixed number (or a quantity with fixed value) | $3$ and $2$ in $3x+2$ |
| Coefficient | the constant multiplying a variable or a power | $3$ in $3x^2$, $-5$ in $-5x$ |
| Term | one part of a sum or expression | $3x^2$, $-5x$ and $4$ are the three terms of $3x^2-5x+4$ |
| Index (power) | the small raised number telling how many times a factor is used | $2$ in $x^2$ |
| Expression | numbers, letters and operations with no equals sign | $2x+7$ |
| Equation | a statement that two expressions are equal and is true only for particular values | $2x+7=15$ is true only for $x=4$ |
| Identity | an equation true for every allowed value | $(x+3)^2 \equiv x^2+6x+9$ |
| Function | a rule that assigns exactly one output to each allowed input | $f(x)=x^2$, domain $\mathbb{R}$ |

The symbol $\equiv$ means "is identical to", used for identities. A single counterexample kills an identity, but no number of examples proves one.

### 2. Set notation and function notation

- $\mathbb{N}$ = natural numbers $0,1,2,\dots$ (strings of $0$ you can count); $\mathbb{R}$ = real numbers; $\mathbb{Z}$ = integers; $\mathbb{R}^+$ = positive reals.
- $x\in A$ means $x$ is an element of $A$; $A\subseteq B$ means every element of $A$ is in $B$ (subset).
- $A\cup B$ is union (in $A$ or $B$ or both); $A\cap B$ is intersection (in both); $A'$ is the complement (not in $A$); $\emptyset$ is the empty set.
- The set-builder form $\{x\in\mathbb{R}: x>2\}$ reads "all real $x$ such that $x>2$".
- A function $f$ has a **domain** (allowed inputs) and a **range** (outputs that actually occur). $f\circ g$ means the composite rule $f(g(x))$.
- Solve problems by writing the answer as a set when the question asks for all values, e.g. $x\in(-\infty,-1)\cup(3,\infty)$.

### 3. What a proof is

A proof is a written argument with three parts:

1. **Assumptions ("Let …")**: state the general case, e.g. "Let $n$ be an integer" or "Let $a,b$ be odd integers".
2. **Justified steps**: each line follows from a definition, an earlier line, or an accepted result; say which.
3. **Conclusion**: state clearly that the required statement follows.

### 4. The four proof methods you must recognise

**Proof by deduction**: start from assumptions and use algebra.
To prove a statement for all integers, write the general integer as a letter, e.g. $n=2m+1$ is odd, $n=2m$ is even.

**Proof by exhaustion**: break the claim into a finite number of cases and check each.
For example, to check $n^2+n$ is even, check both cases: $n=2m$ gives $2m(2m+1)$, even; $n=2m+1$ gives $(2m+1)(2m+2)=2(2m+1)(m+1)$, even.

**Proof by contradiction**: assume the opposite of the conclusion, follow logical steps until you reach something impossible, so the assumption was false.
Standard examples: $\sqrt{2}$ is irrational; there are infinitely many primes.

**Disproof by counterexample**: to disprove "for all $x$, $P(x)$", give ONE value of $x$ in the domain for which $P(x)$ is false. A counterexample must satisfy the hypothesis but fail the conclusion.

### 5. Logic words: $\Rightarrow$, $\Leftrightarrow$, converse and contrapositive

- $P\Rightarrow Q$ means "if $P$ then $Q$" ($P$ implies $Q$).
- $P\Leftrightarrow Q$ means "$P$ if and only if $Q$": prove both directions, $P\Rightarrow Q$ and $Q\Rightarrow P$.
- The **converse** of $P\Rightarrow Q$ is $Q\Rightarrow P$; it is not automatically true.
- The **contrapositive** of $P\Rightarrow Q$ is $\neg Q\Rightarrow \neg P$ (if not $Q$ then not $P$); it is logically the same statement and is often easier to prove.
- "$P$ is necessary for $Q$" means $Q\Rightarrow P$; "$P$ is sufficient for $Q$" means $P\Rightarrow Q$.

### 6. Critiquing an argument

To judge a proof or justification, ask:

1. Are the definitions used correctly?
2. Are all cases covered (or are there hidden assumptions, such as dividing by zero)?
3. Does each step really follow?
4. Does the conclusion match what was claimed (not a special case)?
5. Is a general conclusion being drawn from examples or a diagram alone? That is not a proof.

## Key terms

| Term | Meaning |
| --- | --- |
| Assumption | a statement taken as true at the start of a proof (e.g. "let $n$ be an integer") |
| Deduction | a proof in which each step follows logically from previous statements |
| Exhaustion | a proof that checks every possible case in a finite list |
| Contradiction | reaching a false statement from the assumed opposite; this disproves the assumption |
| Counterexample | one case in which the hypothesis holds but the conclusion fails |
| Conjecture | a statement believed true but not yet proved or disproved |
| Identity ($\equiv$) | an equation true for all values in the domain |
| Domain | the set of allowed inputs of a function |
| Range | the set of outputs a function actually takes |
| Subset ($\subseteq$) | every element of the first set belongs to the second |
| Implies ($\Rightarrow$) | "if the left statement is true, then the right one is true" |
| If and only if ($\Leftrightarrow$) | a statement that is true in both directions |
| Necessary | $P$ is necessary for $Q$ when $Q$ cannot be true unless $P$ is true ($Q\Rightarrow P$) |
| Sufficient | $P$ is sufficient for $Q$ when $P$ being true guarantees $Q$ ($P\Rightarrow Q$) |

## Worked examples

### Example 1 (counterexample)

A student claims: "If $x^2=9$, then $x=3$." Is the claim true? Give a reason.

**Solution.** The claim is false. Take $x=-3$. Then $(-3)^2=9$ (1 mark), so the hypothesis holds, but $-3\ne 3$ (1 mark). A single counterexample disproves the universal claim. The correct statement is $x^2=9\Rightarrow x=\pm3$ ($x=3$ or $x=-3$).

### Example 2 (proof by deduction)

Prove that if $a$ and $b$ are odd integers, then $ab$ is odd.

**Solution.**
1. Let $a$ and $b$ be odd integers. Then there are integers $m$ and $n$ with $a=2m+1$ and $b=2n+1$ (A1).
2. Multiply: $ab=(2m+1)(2n+1)=4mn+2m+2n+1$ (M1).
3. Factorise the even part: $ab=2(2mn+m+n)+1$ (M1).
4. Since $2mn+m+n$ is an integer, $ab$ is one more than an even number, so $ab$ is odd (A1).

### Example 3 (proof and functions)

The function $f$ is defined by $f(x)=\sqrt{x-2}$ with domain $\{x\in\mathbb{R}:x\ge2\}$. Find the range of $f$ and solve $f(x)=3$.

**Solution.**
1. For $x\ge2$, $x-2\ge0$, so $\sqrt{x-2}$ takes every value from $0$ upwards: the range is $\{y\in\mathbb{R}:y\ge0\}$ (1 mark).
2. $f(x)=3\Rightarrow \sqrt{x-2}=3\Rightarrow x-2=9$ (M1), so $x=11$ (A1).
3. Check: $11\ge2$ is in the domain, and $\sqrt{11-2}=\sqrt9=3$ ✓. The solution set is $\{11\}$.

### Example 4 (necessity and sufficiency)

For real $x$, is "$x>3$" necessary, sufficient, or both for "$x^2>9$" (with $x>0$ assumed)? Explain.

**Solution.** Assume $x>0$. If $x>3$, then $x^2>9$, so $x>3$ is sufficient (1 mark). If $x^2>9$ and $x>0$, then $x>3$, so $x>3$ is also necessary (1 mark). Hence on this domain $x>3\Leftrightarrow x^2>9$. Without the assumption $x>0$ the reverse direction fails, because $x=-4$ gives $x^2=16>9$ but $-4<3$ (1 mark).

## Exam technique and mark-scheme wording

- **Command words.** "Prove" / "Show that" needs a general argument; "Disprove" needs a counterexample; "Critique" or "Explain why the argument is invalid" needs a specific reason, not just "it is wrong".
- Method marks (M1) come from the correct general starting form: "let $n=2m+1$", "assume the opposite", "consider the cases". Accuracy marks (A1) come from the conclusion: "hence $n^2+n$ is even as required".
- Write "Let $n$ be an integer" or "for all $n\in\mathbb{Z}$" before using $n$. Use $\Rightarrow$ for forward steps and $\Leftrightarrow$ only when both directions are justified.
- For "explain why", write the reason in words, e.g. "because $x=-3$ satisfies $x^2=9$ but not $x=3$, so the statement is false".
- When a "show that" result is given, use it: later parts usually say "hence", which means you must use the statement just proved.
- AO2 reasoning marks reward clear structure: numbered cases or steps, and a final sentence that matches the required conclusion.

## Common examiner mistakes

1. Checking $n=1,2,3$ and claiming the statement is proved. This is not a proof; use algebra, exhaustion of all cases, or induction.
2. Using a diagram as the whole proof. A diagram can suggest the result, but the marks are for the written argument.
3. Using $n$ itself in the general case, e.g. "let $n=2n$". Use a new letter: "let $n=2m$".
4. Giving a counterexample that does not satisfy the hypothesis (e.g. using $x=2$ for "$x^{\text{odd}}$" when the domain is integers).
5. Writing $\Leftrightarrow$ for a one-way step, or claiming the converse is true without proof.
6. Failing to state domain restrictions, e.g. dividing by $x-3$ without saying $x\ne3$, or taking $\sqrt{\phantom{x}}$ of a negative value.
7. Saying "$P$ is necessary" when $P$ is only sufficient. Remember: necessary means $Q\Rightarrow P$; sufficient means $P\Rightarrow Q$.
8. Ending without the conclusion: always finish with "hence …" or "so … as required", linked to the claim.

## Self-check quiz

1. State whether each is an expression, an equation or an identity: (a) $3x+5$, (b) $x^2-1=(x-1)(x+1)$, (c) $5x-2=13$.
2. Disprove: "For all integers $n$, $n^2-n+5$ is prime."
3. Write $\{x\in\mathbb{R}: x^2<9\}$ using interval notation.
4. Prove that if $n$ is odd, then $n^2$ is odd.
5. $f(x)=\dfrac{1}{x-1}$ for $x\in\mathbb{R}, x\ne1$. Find the range of $f$.
6. Is the converse of "$n$ is divisible by 4 $\Rightarrow$ $n$ is even" true? Explain.
7. "$n$ is a factor of 12" and "$n$ is a factor of 18". Is each condition necessary, sufficient or neither for "$n$ is a factor of 36"? Explain.

```youtube
id: aCjmHy943Zg
title: A-Level Maths: A1-01 [Introduction to Proof]
channel: TLMaths
```

## Self-check answers

1. (a) Expression (no equals sign). (b) Identity ($\equiv$: both sides expand to $x^2-1$ for all $x$). (c) Equation (true only for $x=3$).
2. Try $n=5$: $5^2-5+5=25=5^2$ (1 mark), which is not prime, so the statement is false (1 mark). (Also $n=5$ satisfies the hypothesis, and the conclusion "prime" fails.)
3. $x^2<9\Leftrightarrow -3<x<3$, so the set is $(-3,3)$.
4. Let $n=2m+1$ (M1). Then $n^2=4m^2+4m+1=2(2m^2+2m)+1$ (M1), which is one more than an even number, so $n^2$ is odd (A1).
5. $y=\dfrac{1}{x-1}$ cannot be $0$, and every other real $y$ occurs (solve $x=1+\frac1y$), so the range is $\{y\in\mathbb{R}:y\ne0\}$.
6. No. The converse is "$n$ is even $\Rightarrow$ $n$ is divisible by 4". Counterexample: $n=2$ is even but $2$ is not divisible by 4 (1 mark). (The contrapositive "$n$ odd $\Rightarrow$ $n$ not divisible by 4" is true.)
7. $n$ a factor of 12: sufficient for $n$ a factor of 36 ($12\Rightarrow36$), not necessary (counterexample $n=9$ divides 36 but not 12). $n$ a factor of 18: sufficient, not necessary (same reason). Neither is necessary; both are sufficient (1 mark each).
