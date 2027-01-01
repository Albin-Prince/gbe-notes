**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG8.

## What you need to know

**Analogy:** The four group axioms are like the four rules a card game needs before it is fair to play. Two cards always make a legal hand (closure), the order you group plays in does not change the result (associativity), there is a harmless "pass" card (identity), and every card can be answered by another (inverses).

A **group** is a set $G$ with a binary operation $*$ that satisfies four **axioms**:

1. **Closure:** for all $a,b\in G$, $a*b\in G$.
2. **Associativity:** for all $a,b,c\in G$, $(a*b)*c=a*(b*c)$.
3. **Identity:** there is an element $e\in G$ with $a*e=e*a=a$ for every $a\in G$.
4. **Inverses:** for every $a\in G$ there is an element $a^{-1}\in G$ with $a*a^{-1}=a^{-1}*a=e$.

If, in addition, $a*b=b*a$ for all $a,b\in G$, the group is **abelian**. Commutativity is not one of the four axioms; it is an extra property.

### How to prove that a set with an operation is a group

1. **Say what you must check.** List closure, associativity, identity and inverses.
2. **Closure.** For general elements, show the result of the operation is still in the set. For a finite set, a Cayley table with every entry in the set is enough.
3. **Associativity.** Use a general argument from the definition of the operation. One triple is not enough. For numbers modulo $n$ or matrices, say that adding or multiplying integers is associative and that taking remainders or the usual matrix product keeps this true.
4. **Identity.** Give the candidate $e$, show $e$ is in the set, then check both $e*a=a$ and $a*e=a$ for general $a$.
5. **Inverses.** For each $a$ (or general $a$), give a formula or table entry for $a^{-1}$, check it lies in the set, and check both $a*a^{-1}=e$ and $a^{-1}*a=e$.
6. **Conclude.** State "all four axioms hold, so $(G,*)$ is a group". Add "abelian" only if you have shown $a*b=b*a$ for all $a,b$.

### How to prove that something is NOT a group

Find one counterexample to one axiom. Say which axiom fails, give the elements, and show the failure. For example, odd integers under addition fail closure because $1+1=2$ is even.

### Standard proofs using the axioms

- **Identity is unique:** if $e$ and $f$ are identities then $e=e*f=f$.
- **Inverse is unique:** if $b$ and $c$ are inverses of $a$ then $b=b*e=b*(a*c)=(b*a)*c=e*c=c$.
- **Cancellation law:** if $a*b=a*c$ then multiply on the left by $a^{-1}$ to get $b=c$. Similarly $b*a=c*a$ gives $b=c$.
- **Reversal rule:** $(a*b)^{-1}=b^{-1}*a^{-1}$, checked by multiplying $a*b$ by $b^{-1}a^{-1}$ on both sides and getting $e$.
- **Solving equations:** in a group, $a*x=b$ has the unique solution $x=a^{-1}*b$.
- **Latin square property:** in the Cayley table of a group, each element appears exactly once in every row and column.

### A useful check with modular arithmetic

For $\mathbb{Z}_n=\{0,1,\dots,n-1\}$ under addition modulo $n$: the result of $a+b$ reduced modulo $n$ is always in $\mathbb{Z}_n$ (closure); adding integers is associative and reducing at the end gives the same remainder (associativity); $0$ is the identity; the inverse of $a$ is $n-a$ for $a\ne0$, and $0^{-1}=0$.

## Key terms

| Term | Meaning |
| --- | --- |
| Axiom | A rule that must hold; the group axioms are closure, associativity, identity and inverses. |
| Closure | $a,b\in G$ always gives $a*b\in G$. |
| Associativity | $(a*b)*c=a*(b*c)$ for all $a,b,c\in G$. |
| Identity | An element $e$ with $e*a=a*e=a$ for all $a$. |
| Inverse | An element $a^{-1}$ with $a*a^{-1}=a^{-1}*a=e$. |
| Abelian | Also commutative: $a*b=b*a$ for all $a,b$. |
| Counterexample | A single case where an axiom fails; it proves the set is not a group. |
| Cancellation law | $a*b=a*c$ implies $b=c$, and $b*a=c*a$ implies $b=c$. |
| Latin square property | Each element appears once in every row and column of the Cayley table. |
| $\mathbb{Z}_n$ | The set $\{0,1,\dots,n-1\}$ with addition modulo $n$. |

## Worked examples

### Example 1: $\mathbb{Z}_5$ under addition modulo 5 (5 marks)

Prove that $\mathbb{Z}_5=\{0,1,2,3,4\}$ with addition modulo $5$ is a group.

1. **Closure:** for $a,b\in\mathbb{Z}_5$, $a+b\bmod5$ is one of $0,1,2,3,4$, so it lies in $\mathbb{Z}_5$. (M1)
2. **Associativity:** $(a+b)+c$ and $a+(b+c)$ are the same integer, so they have the same remainder modulo $5$. (A1)
3. **Identity:** $a+0\equiv a$ and $0+a\equiv a\pmod5$ for every $a\in\mathbb{Z}_5$, so $e=0$. (A1)
4. **Inverses:** for $a\ne0$, $a+(5-a)=5\equiv0\pmod5$, so $a^{-1}=5-a$; for $a=0$, $0^{-1}=0$. (M1 A1)
5. All four axioms hold, so $(\mathbb{Z}_5,+)$ is a group of order $5$. It is abelian since $a+b=b+a$. (conclusion)

### Example 2: $\{1,3,5,7\}$ under multiplication modulo 8 (6 marks)

Show that $S=\{1,3,5,7\}$ with multiplication modulo $8$ is a group, and state whether it is cyclic.

1. Cayley table: $1\times a\equiv a$; $3^2=9\equiv1$; $5^2=25\equiv1$; $7^2=49\equiv1$; $3\times5=15\equiv7$; $3\times7=21\equiv5$; $5\times7=35\equiv3$. (M1)
2. Every entry is in $S$, so $S$ is closed. (A1)
3. Associativity comes from integer multiplication followed by taking remainders. (A1)
4. Identity: $1*a=a*1=a$ for all $a\in S$. (A1)
5. Inverses: $1^{-1}=1$, $3^{-1}=3$, $5^{-1}=5$, $7^{-1}=7$, because each squares to $1$ modulo $8$. (A1)
6. So $S$ is a group of order $4$. Every non-identity element has order $2$, so no single element generates all four elements; the group is not cyclic. It is the Klein four-group $V_4$. (A1)

### Example 3: $\{2,4,6,8\}$ under multiplication modulo 10 (5 marks)

Show that $S=\{2,4,6,8\}$ with multiplication modulo $10$ is a group with identity $6$.

1. Cayley table: $2\times2=4$, $2\times4=8$, $2\times6=12\equiv2$, $2\times8=16\equiv6$; $4\times4=16\equiv6$, $4\times6=24\equiv4$, $4\times8=32\equiv2$; $6\times6=36\equiv6$, $6\times8=48\equiv8$; $8\times8=64\equiv4$. (M1)
2. Every entry is in $S$: closed. Associativity is inherited from integer multiplication modulo $10$. (A1)
3. Row $6$ gives $6*2=2$, $6*4=4$, $6*6=6$, $6*8=8$; the table is symmetric, so $a*6=a$ too. The identity is $e=6$. (M1 A1)
4. Inverses: $2*8=6$, $8*2=6$, $4*4=6$, $6*6=6$. So $2^{-1}=8$, $4^{-1}=4$, $6^{-1}=6$, $8^{-1}=2$. All four axioms hold, so $S$ is a group of order $4$. It is cyclic, generated by $2$: $2^1=2$, $2^2=4$, $2^3=8$, $2^4=6$. (A1)

### Example 4: cancellation and solving an equation (5 marks)

Let $(G,*)$ be a group with identity $e$. Prove the cancellation law: if $a*b=a*c$ then $b=c$.

1. Assume $a*b=a*c$. (M1)
2. Multiply both sides on the left by $a^{-1}$: $a^{-1}*(a*b)=a^{-1}*(a*c)$. (M1)
3. Use associativity: $(a^{-1}*a)*b=(a^{-1}*a)*c$. (A1)
4. Since $a^{-1}*a=e$: $e*b=e*c$. (A1)
5. Since $e$ is the identity: $b=c$. (A1)

## Exam technique and mark-scheme wording

- Structure group proofs under headings: Closure, Associativity, Identity, Inverses. Each axiom is a separate mark point.
- Say "for all $a,b\in G$" or "for general $a,b$" to show your argument is general, not one example.
- For associativity, one sentence of reasoning is enough: "addition of integers is associative, so reducing modulo $n$ afterwards preserves associativity".
- If an axiom needs checking both sides (identity, inverses), write both equations. "Both $e*a=a$ and $a*e=a$ hold" earns credit; one side alone may not.
- "Is the group abelian?" needs a reason. For a finite group, a symmetric Cayley table shows it. For a general proof, show $a*b=b*a$ algebraically; for a counterexample, give one pair with $a*b\ne b*a$.
- "Give a counterexample to show $S$ is not a group under $*$": name the axiom, then the elements. For example, "not closed: $1*1=2\notin S$".
- If the group has an unusual identity (Example 3 has $e=6$), state it clearly. Do not assume $e=1$.

## Common examiner mistakes

- **Checking associativity with a single example.** One triple never proves associativity for all elements. Use a general argument.
- **Leaving out one side of the identity or inverse check.** Check both $e*a$ and $a*e$, and both $a*a^{-1}$ and $a^{-1}*a$.
- **Assuming $e=1$ or $e=0$ automatically.** Find the identity from the operation; in Example 3 it is $6$.
- **Confusing closure with "the answer is a number".** Closure means the answer is in the set. Odd integers under $+$ give numbers, but not odd ones.
- **Thinking the table being symmetric is needed for a group.** Symmetry means abelian. Non-abelian groups have non-symmetric tables.
- **Forgetting that $\mathbb{Z}$ under multiplication has no inverses for $2$.** Multiplicative inverses must be in the set; $\tfrac12\notin\mathbb{Z}$.
- **Treating commutativity as an axiom.** It is an extra property, not one of the four.

## Self-check quiz

1. List the four group axioms.
2. Is commutativity one of the group axioms? Explain.
3. Show that the set of odd integers under addition is not a group.
4. Show that the even integers under addition form a group.
5. On $\mathbb{R}^{+}$ the operation is $a*b=\frac{ab}{2}$. Show that this is a group.
6. On $\mathbb{Z}$ define $a*b=\lvert a-b\rvert$. Show that this is not a group.
7. Prove the cancellation law: in a group, $b*a=c*a$ implies $b=c$.
8. In a group, prove that $a*x=b$ has the unique solution $x=a^{-1}*b$.

## Self-check answers

1. Closure, associativity, identity, inverses. (4 marks)
2. No. Commutativity is not required; a group with it is called abelian. Matrix multiplication gives a group that is not abelian. (2 marks)
3. Not closed: $1+1=2$ is even. So it is not a group. (2 marks)
4. Closed since even $+$ even is even; associative since integer addition is; identity $0$; inverse of $2k$ is $-2k$. (3 marks)
5. Closure: $\frac{ab}{2}>0$. Associativity: $(a*b)*c=\frac{abc}{4}=a*(b*c)$. Identity: $a*e=\frac{ae}{2}=a$ gives $e=2$, and $2*a=a$. Inverse: $\frac{ab}{2}=2$ gives $b=\frac{4}{a}>0$, and $b*a=2$. So it is a group. (5 marks)
6. Closure and identity $0$ hold, inverses hold ($a*a=0$), but associativity fails: $(1*2)*3=1*3=2$ while $1*(2*3)=1*1=0$. So not a group. (3 marks)
7. Multiply $b*a=c*a$ on the right by $a^{-1}$: $(b*a)*a^{-1}=(c*a)*a^{-1}$, so $b*(a*a^{-1})=c*(a*a^{-1})$, giving $b*e=c*e$ and $b=c$. (3 marks)
8. Multiply $a*x=b$ on the left by $a^{-1}$: $a^{-1}*(a*x)=a^{-1}*b$, so $(a^{-1}*a)*x=a^{-1}*b$, giving $e*x=a^{-1}*b$ and $x=a^{-1}*b$. If $x$ is any solution this argument forces $x=a^{-1}*b$, so it is unique. (3 marks)
