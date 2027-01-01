**Specification:** OCR A Level Mathematics A H240 — 1.01a Structure of mathematical proof and deduction (Proof).

## What you need to know

A **proof** is a chain of logical steps that starts from things you are given or already know to be true and ends with the statement you were asked to prove. It is how mathematics settles a question: one digit of evidence is never enough, but a valid chain of reasoning settles a claim for all time.

**Analogy:** a proof is like a train journey between two stations. The assumptions and known facts are where you start, the conclusion is where you must finish, and each logical step is one link of track. A missing link breaks the journey, no matter how short the gap. Every step must be justified so that a reader can follow the track without jumping.

### The words used in proof

- A **theorem** is a statement that has been proved true.
- A **conjecture** is a statement that looks true but has not yet been proved.
- An **axiom** (or assumption) is a statement accepted without proof as a starting point.
- A **proposition** or **lemma** is a smaller proved statement used inside a larger proof.
- The **conclusion** is the statement you finish with, worded to match the question.

### Proof by deduction

**Proof by deduction** (also called direct proof) uses algebra or known results to work forwards from the assumptions to the conclusion. For statements about integers, start by declaring what your letters are: "let $n$ be an integer".

1. Write down the given information and choose a general variable. Never use a single number to stand for the general case.
2. Express the quantity in the question in algebra.
3. Simplify using valid algebra.
4. Show that the result has the required form (for example "is divisible by 8" means "equals $8k$ for some integer $k$").
5. Finish with a sentence stating the conclusion.

Standard algebraic patterns:

- Even integer: $2n$. Odd integer: $2n + 1$ (or $2n - 1$).
- Consecutive integers: $n$, $n + 1$, $n + 2$.
- Divisibility by $d$: the expression can be written as $dk$ where $k$ is an integer.
- To prove an inequality such as $f(x) > 0$ for all $x$, you can **complete the square**: $f(x) = a(x + p)^2 + q$, and use $(x + p)^2 \ge 0$.

### Proof by exhaustion

**Proof by exhaustion** splits the possible cases into a finite list and proves each case separately.

1. Explain why your list of cases covers every possibility.
2. Prove the claim for each case in turn.
3. State that, as all cases are covered, the statement is true.

A common example uses **remainders**. Every integer leaves remainder $0,1,2,3,4$ or $5$ on division by 6. If $n > 3$ is prime, it cannot leave remainder $0, 2$ or 4 (then it would be even) or remainder 3 (then it would be a multiple of 3). So $n$ is one more or one less than a multiple of 6, that is $n = 6k \pm 1$.

### Structure of a good written proof

- Begin with the given information and the notation you use.
- Use general letters whose domains are stated: $n \in \mathbb{Z}$, $x \in \mathbb{R}$.
- Justify each line: say what rule or fact you are using.
- Do not write "obviously". Do not skip algebra steps in a "show that" question.
- End with a concluding sentence: for example "so the sum of two odd integers is always even".

## Key terms

| Term | Meaning |
| --- | --- |
| Proof | A logical argument from assumptions and known facts to a conclusion |
| Theorem | A statement that has been proved true |
| Conjecture | A statement believed true but not yet proved |
| Axiom | A statement accepted as a starting point without proof |
| Deduction | Proving a general result by logical steps using algebra or known facts |
| Exhaustion | Proving a statement by checking every case in a finite list |
| Counterexample | A single case where a statement is false; it disproves a universal claim |
| Integer | A whole number, positive, negative or zero: $n \in \mathbb{Z}$ |
| Divisibility | $d$ divides $a$ if $a = dk$ for some integer $k$ |
| Complete the square | Writing $ax^2+bx+c$ as $a(x+p)^2+q$ to reveal a minimum or maximum |
| General variable | A letter standing for any value in the domain, not one chosen number |
| Conclusion | The sentence that states what has been proved, matching the question |

## Worked examples

### Example 1: sum of two odd integers (2 marks)

Prove that the sum of two odd integers is even.

**Solution**

1. Let the two odd integers be $2m + 1$ and $2n + 1$, where $m$ and $n$ are integers (M1).
2. Their sum is $(2m + 1) + (2n + 1) = 2m + 2n + 2 = 2(m + n + 1)$ (M1).
3. Since $m + n + 1$ is an integer, the sum has the form $2 \times \text{integer}$, so the sum is even (A1).

### Example 2: a multiple of 8 (3 marks)

Prove that $(2n + 1)^2 - (2n - 1)^2$ is a multiple of 8 for every integer $n$.

**Solution**

1. Expand both squares: $(2n+1)^2 = 4n^2 + 4n + 1$ and $(2n-1)^2 = 4n^2 - 4n + 1$ (M1).
2. Subtract: $(4n^2 + 4n + 1) - (4n^2 - 4n + 1) = 8n$ (M1).
3. Since $n$ is an integer, $8n$ is a multiple of 8. So the difference is always a multiple of 8 (A1).

### Example 3: completing the square for an inequality (3 marks)

Prove that $x^2 + 4x + 7 > 0$ for all real $x$.

**Solution**

1. Complete the square: $x^2 + 4x + 7 = (x + 2)^2 - 4 + 7 = (x + 2)^2 + 3$ (M1).
2. For any real $x$, $(x + 2)^2 \ge 0$ (M1).
3. Adding 3 gives $(x + 2)^2 + 3 \ge 3 > 0$, so $x^2 + 4x + 7 > 0$ for all real $x$ (A1).

### Example 4: exhaustion with primes (3 marks)

Prove by exhaustion that every prime greater than 3 is of the form $6k \pm 1$ for some integer $k$.

**Solution**

1. Every integer leaves remainder $0, 1, 2, 3, 4$ or $5$ on division by 6 (1 mark).
2. If the remainder is $0, 2$ or $4$, the number is even, so with $n > 3$ it is not prime. If the remainder is 3, the number is a multiple of 3, so with $n > 3$ it is not prime (1 mark).
3. Only remainders 1 and 5 remain, that is $n = 6k + 1$ or $n = 6k - 1$. All cases are covered (1 mark).

## Exam technique and mark-scheme wording

- "**Prove**" and "**show that**" require every algebraic step and a final concluding sentence. The answer is given in the question, so all marks are for the method.
- "**Prove by exhaustion**": list the cases and say why the list is complete before proving each case.
- "**Find a counterexample**": state the value, then show that the hypothesis is true and the conclusion is false for it.
- Start with a clear declaration: "Let $n$ be an integer". A proof that begins with a number scores no deduction marks.
- Finish with a sentence: "So the sum of two odd integers is even." Do **not accept** an expression left without explanation as the conclusion.
- Method marks (M1) come from the correct algebraic setup; accuracy marks (A1) come from showing the required form and stating the conclusion.
- For inequality proofs, state $(x+p)^2 \ge 0$ explicitly. Do not accept "it is positive because it is a square" without this statement where the mark is for justification.
- In "explain why" parts, link each case to the assumption: say which remainder makes the number even or a multiple of 3.

## Common examiner mistakes

1. Checking several values (for example $n = 1, 2, 3$) and claiming that proves a general statement. Correct: use a general variable such as $n$ and algebra.
2. Leaving out a case in an exhaustion proof, or not saying why the cases are complete. Correct: state the full list and justify that nothing else is possible.
3. Writing "obviously" or skipping the expansion. Correct: show each algebraic step in a "show that" question.
4. Forgetting to state that $n$ is an integer, so $k$ in $dk$ is an integer. Correct: declare domains at the start.
5. Proving the converse by accident, for example proving "$n^2$ odd when $n$ is odd" when asked for the reverse. Correct: read the direction of the implication.
6. Ending without a conclusion sentence. Correct: link the algebra back to the claim in words.
7. Using $2n + 1$ for an even number. Correct: even is $2n$; odd is $2n + 1$.
8. For an inequality, claiming the square is "always positive". Correct: it is non-negative, $(x+p)^2 \ge 0$, so add the constant carefully.

## Self-check quiz

1. Define deduction and exhaustion in one sentence each.
2. Prove that the sum of three consecutive integers is always a multiple of 3.
3. Prove that $(3n + 1)^2 - (3n - 1)^2$ is a multiple of 12 for every integer $n$.
4. Prove that $x^2 - 6x + 13 > 0$ for all real $x$.
5. Prove by exhaustion that the square of any integer is of the form $3k$ or $3k + 1$.
6. Which one counterexample disproves "all primes are odd"? Show both parts.
7. Explain why "let $n = 5$, then $(2n+1)^2 - (2n-1)^2 = 120$ is a multiple of 8" is not a proof.
8. Write the even and odd representations for an integer and state why they cover all integers.

```youtube
id: aCjmHy943Zg
title: A-Level Maths: A1-01 [Introduction to Proof]
channel: TLMaths
```

## Self-check answers

1. Deduction proves a general result by logical steps using algebra or known facts. Exhaustion proves it by checking every case in a finite list (2 marks).
2. Let the integers be $n, n+1, n+2$. Sum $= 3n + 3 = 3(n+1)$, a multiple of 3 (2 marks).
3. Expand: $(9n^2+6n+1)-(9n^2-6n+1) = 12n$, a multiple of 12 (2 marks).
4. $x^2-6x+13 = (x-3)^2 + 4 \ge 4 > 0$ (2 marks).
5. Any integer is $3k$, $3k+1$ or $3k+2$. Squaring: $(3k)^2 = 9k^2 = 3(3k^2)$; $(3k+1)^2 = 9k^2+6k+1 = 3(3k^2+2k)+1$; $(3k+2)^2 = 9k^2+12k+4 = 3(3k^2+4k+1)+1$, which is $3K+1$. So every square is $3k$ or $3k+1$ (3 marks).
6. $n = 2$: 2 is prime, but 2 is even, so the statement is false (2 marks).
7. It proves the claim only for $n = 5$, one value. A universal claim needs a general argument for all integers $n$ (1 mark).
8. Even: $2n$; odd: $2n+1$, for $n \in \mathbb{Z}$. Every integer is either a multiple of 2 or one more than a multiple of 2, so these cover all integers (2 marks).
