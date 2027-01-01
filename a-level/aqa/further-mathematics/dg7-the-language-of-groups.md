**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG7.

## What you need to know

**Analogy:** A group is like a set of "moves" on a puzzle. You can do one move then another, there is a "do nothing" move, every move can be reversed, and the order of moves matters only when you put brackets in a different place.

A **group** $(G,*)$ is a non-empty set $G$ together with a binary operation $*$ such that:

1. **Closure:** for all $a,b\in G$, $a*b\in G$.
2. **Associativity:** for all $a,b,c\in G$, $(a*b)*c=a*(b*c)$.
3. **Identity:** there is an element $e\in G$ with $e*a=a*e=a$ for all $a\in G$.
4. **Inverses:** for every $a\in G$ there is $a^{-1}\in G$ with $a*a^{-1}=a^{-1}*a=e$.

If also $a*b=b*a$ for all $a,b\in G$, the group is **abelian** (commutative). A group that is not abelian is **non-abelian**.

### The words used to describe a group

- **Order of the group** $G$, written $|G|$: the number of elements of $G$. A group is **finite** if $|G|$ is finite, and **infinite** otherwise.
- **Order of an element** $a$: the least positive integer $m$ with $a^m=e$, where $a^m$ means $a$ combined with itself $m$ times. The identity $e$ has order $1$. The order of $a$ is finite for every element of a finite group.
- **Powers:** $a^0=e$, $a^1=a$, $a^{m}a^{n}=a^{m+n}$, $(a^m)^n=a^{mn}$ and $(a^{-1})^m=a^{-m}$. These follow from associativity.
- **Cyclic group:** a group in which some single element $g$ produces every element as a power: $G=\{e,g,g^2,\dots,g^{m-1}\}$. The element $g$ is called a **generator**, and we write $G=\langle g\rangle$.
- **Subgroup:** a subset $H$ of $G$ that is itself a group under the same operation $*$. The **trivial subgroup** is $\{e\}$ and $G$ itself is the **improper** subgroup.
- **Notation:** the operation may be written $*$, $\circ$, $+$ or just by putting symbols together ($ab$ means $a*b$). The identity is often $e$, but $1$ (multiplicative) and $0$ (additive) are common too.

### Standard examples of groups

| Group | Set | Operation | Order | Abelian? |
| --- | --- | --- | --- | --- |
| $(\mathbb{Z},+)$ | integers | addition | infinite | yes |
| $(\mathbb{Z}_n,+_n)$ | $\{0,1,\dots,n-1\}$ | addition modulo $n$ | $n$ | yes |
| $(\mathbb{Z}_p^{\times},\times_p)$ | $\{1,2,\dots,p-1\}$, $p$ prime | multiplication modulo $p$ | $p-1$ | yes |
| $D_3$ | 6 symmetries of an equilateral triangle | apply one move then another | 6 | no |
| $D_4$ | 8 symmetries of a square | apply one move then another | 8 | no |
| $GL_2(\mathbb{R})$ | invertible $2\times2$ matrices | matrix multiplication | infinite | no |

### Non-examples

- $\mathbb{Z}$ with multiplication is not a group: $2$ has no inverse.
- Odd integers under $+$ is not a group: it is not closed ($1+1=2$ is even).
- $\mathbb{N}$ with subtraction is not a group: not closed, no identity that works for all $a$, and e.g. $a*b\ne b*a$.
- Matrices with determinant $0$ under multiplication: no identity row for them, and no inverse.

### Reading properties from a Cayley table

A Cayley table of a finite group is a **Latin square**: every element appears exactly once in each row and exactly once in each column. If it fails, the set is not a group. The table shows the identity (the row and column that copy the headings) and the inverse of each element (the column heading where $e$ appears in that element's row). A table that is symmetric about its main diagonal means the group is abelian.

## Key terms

| Term | Meaning |
| --- | --- |
| Group | A set with an associative operation, an identity, and inverses for every element; closure is built in. |
| Abelian | A group in which $a*b=b*a$ for all elements. |
| Order of a group | The number of elements in it, written $|G|$. |
| Order of an element | The smallest $m\ge1$ with $a^m=e$. |
| Cyclic group | A group whose elements are all powers of one element. |
| Generator | An element whose powers give the whole group. |
| Subgroup | A subset that is itself a group under the same operation. |
| Trivial subgroup | The subgroup $\{e\}$. |
| $a^m$ | $a$ combined with itself $m$ times; $a^0=e$. |
| Latin square | A table in which every element appears once in each row and once in each column. |

## Worked examples

### Example 1: the group $\{1,2,3,4\}$ modulo 5 (5 marks)

Show that $S=\{1,2,3,4\}$ under multiplication modulo $5$ is a group, and find the order of each element.

1. Build the table: $1*a=a$; $2^2=4$, $2\times3=6\equiv1$, $2\times4=8\equiv3$; $3^2=9\equiv4$; $3\times4=12\equiv2$; $4^2=16\equiv1$. Every entry is in $S$, so $S$ is closed. (M1 A1)
2. Associativity: the operation is multiplication of integers followed by taking remainders, so brackets do not change the final remainder. (A1)
3. Identity is $1$; inverses: $1^{-1}=1$, $2^{-1}=3$, $3^{-1}=2$, $4^{-1}=4$. So $S$ is a group of order $4$. (M1 A1)
4. Elements are not powers of $4$ (only $4,1$), so $S$ is not the Klein four-group. Order of $1$ is $1$; order of $4$ is $2$; $2^1=2,2^2=4,2^3=3,2^4=1$ gives order $4$; $3$ has order $4$ likewise. (bonus accuracy)

### Example 2: multiplication modulo 7 (4 marks)

The set $S=\{1,2,3,4,5,6\}$ has multiplication modulo $7$. State the order of $S$, the order of $3$ and the order of $6$, and name one generator.

1. $|S|=6$; it is a group because $7$ is prime, so every element has an inverse. (A1)
2. Powers of $3$: $3^1=3$, $3^2=9\equiv2$, $3^3=6$, $3^4=18\equiv4$, $3^5=12\equiv5$, $3^6=15\equiv1$. So $3$ has order $6$ and generates $S$. (M1 A1)
3. $6^1=6\ne1$, $6^2=36\equiv1$ because $36=5\times7+1$, so $6$ has order $2$. (A1)

### Example 3: symmetries of an equilateral triangle (4 marks)

The six symmetries of an equilateral triangle are the identity $e$, rotations $r$ ($120^\circ$) and $r^2$ ($240^\circ$), and reflections $s$, $rs$, $r^2s$. Give the order of each element and explain why the group is not abelian.

1. The order of the group is $6$; $e$ has order $1$. (A1)
2. $r^3=e$ and $r,r^2\ne e$, so $r$ and $r^2$ have order $3$. (M1 A1)
3. Every reflection applied twice gives $e$, so $s$, $rs$ and $r^2s$ have order $2$.
4. Compose the moves: $rs$ (rotate then reflect) is one reflection, while $sr$ is the other kind; for example $sr=r^2s\ne rs$. So $rs\ne sr$ and the group is not abelian. (A1)

## Exam technique and mark-scheme wording

- To prove a finite set is a group, work through the four axioms in order. Use a Cayley table for closure, a general argument for associativity, the table or a general check for the identity and inverses.
- "Find the order of the element $a$" expects a list of powers until $e$ appears; the number of powers you wrote down is the order. Do not guess from the group order.
- "Explain why the group is not abelian" needs an actual pair with $a*b\ne b*a$, not just "it is not commutative".
- To show something is NOT a group, one counterexample to one axiom is enough. Name the axiom and give the counterexample.
- For infinite sets, check closure and inverses algebraically for general elements; a table is not available.
- Word answers as "closed because ...", "associative because ...", "the identity is ...", "every element has an inverse, for example ...". This matches the mark scheme.

## Common examiner mistakes

- **Assuming every group is abelian.** Matrix multiplication and symmetry groups are not commutative. The correct version checks or states non-commutativity only when there is an example.
- **Confusing the order of an element with the order of the group.** In Example 3 the group has order $6$ but a reflection has order $2$.
- **Writing $a^m=e$ using the identity of another operation.** The identity must be the identity of the group you are working in.
- **Checking associativity with one triple of numbers.** One check proves nothing. Use the nature of the operation, or a general argument.
- **Forgetting a row or column of the Cayley table.** A missing inverse or a repeated entry in a row means the set is not a group.
- **Thinking the identity is always $1$.** In $(\mathbb{Z}_5,+)$ the identity is $0$; in the example $a*b=2ab$ the identity is $\tfrac12$.
- **Using "order" loosely.** Say "order of the group" or "order of the element $a$".

## Self-check quiz

1. State the four axioms of a group.
2. Define the order of an element of a group.
3. What is a cyclic group?
4. In the group $\{1,2,3,4\}$ modulo $5$, find the order of $2$ and of $4$.
5. In $\{1,2,3,4,5,6\}$ modulo $7$, find the order of $2$ and state whether $2$ generates the group.
6. What is a subgroup? Give the two trivial subgroups of a group $G$.
7. Show that the reflexive symmetries of a rectangle form the group $\{e,r,s,rs\}$ with $r^2=s^2=e$ and $rs=sr$. What is the name of this group?
8. Explain why even integers under addition form a group but even integers under multiplication do not.

## Self-check answers

1. Closure, associativity, identity, inverses. (4 marks)
2. The least positive integer $m$ with $a^m=e$. (1 mark)
3. A group in which every element is a power of one element, $G=\langle g\rangle$. (1 mark)
4. $2^1=2$, $2^2=4$, $2^3=3$, $2^4=1$, so $2$ has order $4$; $4^2=1$ and $4\ne1$, so $4$ has order $2$. (2 marks)
5. $2^1=2$, $2^2=4$, $2^3=1$, so $2$ has order $3$; the group has $6$ elements, so $2$ does not generate it (it generates only $\{1,2,4\}$). (2 marks)
6. A subset that is itself a group under the same operation. The trivial subgroups are $\{e\}$ and $G$. (2 marks)
7. The four symmetries are $e$, $r$ ($180^\circ$), and the two reflections $s$ and $rs$. The table is closed; $r^2=s^2=(rs)^2=e$, each is its own inverse, and the moves commute, so the set is a group of order $4$ in which every element is self-inverse. This is the Klein four-group $V_4$ (not cyclic). (4 marks)
8. Even integers under $+$: closed, associative, identity $0$, inverse of $2k$ is $-2k$. Under $\times$: closed and associative, but $2$ has no inverse among even integers because $2b$ is never $1$. (3 marks)
