**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DG9.

## What you need to know

A **group** is a set $G$ together with a binary operation $*$ on $G$ such that four rules hold: the set is **closed** (if $a,b\in G$ then $a*b\in G$), the operation is **associative** ($(a*b)*c=a*(b*c)$), there is an **identity** $e$ with $e*a=a*e=a$, and every element $a$ has an **inverse** $a^{-1}$ with $a*a^{-1}=a^{-1}*a=e$. This note looks at the size of a group, at symmetry groups as examples, and at two special types of group: abelian and cyclic.

**Analogy:** Think of a group as a box of moves on a shape. You can do one move then another, every move can be undone, and doing nothing is a move. A cyclic group is a box where one single move, repeated over and over, produces the whole box.

### 1. Finite and infinite groups

1. A group is **finite** if it has finitely many elements. Otherwise it is **infinite**.
2. The **order** of a finite group $G$, written $|G|$, is its number of elements.
3. The **order of an element** $a$, written $|a|$ or $o(a)$, is the smallest positive integer $m$ such that $a^m=e$. If no such $m$ exists the element has infinite order.
4. In a finite group every element has finite order: the list $e,a,a^2,a^3,\dots$ must repeat, and cancellation shows the repeat is with $e$.

Examples of infinite groups:

- $(\mathbb{Z},+)$: the integers under addition. Identity $0$, inverse of $n$ is $-n$. Infinite order; the element $1$ has infinite order.
- $(\mathbb{R}\setminus\{0\},\times)$: non-zero reals under multiplication. Identity $1$, inverse of $x$ is $1/x$.
- The set of $2\times2$ matrices with non-zero determinant under matrix multiplication. This group is **not abelian** (matrix multiplication does not commute in general).

### 2. Symmetry groups

A **symmetry** of a shape is a movement of the shape in the plane that leaves it looking exactly the same, including the labels of the corners if the corners are labelled. The symmetries of a shape always form a group under "do one, then the other":

- the identity (do nothing) is present;
- taking two symmetries in turn gives another symmetry (closure);
- every symmetry can be undone by its inverse symmetry;
- "do nothing" then "do $A$" is the same as $A$ (associativity is automatic for movements).

**Symmetries of a non-square rectangle:** identity $e$, half-turn $r$ about the centre, reflection $h$ in the horizontal line, reflection $v$ in the vertical line. Every element is its own inverse: $r^2=h^2=v^2=e$. This group has order $4$ and is abelian.

**Symmetries of an equilateral triangle:** three rotations ($0^\circ,120^\circ,240^\circ$) and three reflections. It has order $6$. Label the corners $1,2,3$. The rotation $r=(1\ 2\ 3)$ sends $1\to2$, $2\to3$, $3\to1$. The reflection $s=(2\ 3)$ fixes $1$ and swaps $2,3$. This group is **not abelian**: $r\circ s=(1\ 2)$ and $s\circ r=(1\ 3)$, which are different.

**Symmetries of a square:** four rotations ($0^\circ,90^\circ,180^\circ,270^\circ$) and four reflections, so order $8$.

### 3. Abelian groups

A group $G$ is **abelian** (or commutative) if $a*b=b*a$ for all $a,b\in G$. To prove a group is abelian, work with general elements. To prove it is not abelian, one pair with $a*b\ne b*a$ is enough.

1. State the operation and the general elements $a,b$.
2. Simplify $a*b$ and $b*a$ using the definition.
3. Show they are equal for all choices, or give a counterexample pair.

### 4. Cyclic groups

A group $G$ is **cyclic** if there is an element $g\in G$ such that every element of $G$ is a power of $g$: $G=\{g^n : n\in\mathbb{Z}\}$. We write $G=\langle g\rangle$ and call $g$ a **generator** of $G$. The powers include $g^0=e$ and negative powers $g^{-n}=(g^{-1})^n$.

- $(\mathbb{Z}_n,+)$, the integers modulo $n$ under addition, is cyclic with generator $1$: the elements are $0,1,2,\dots,n-1$, all multiples of $1$.
- $(\mathbb{Z},+)$ is infinite cyclic with generators $1$ and $-1$.
- If $g$ has order $m$ in a finite group, then $\langle g\rangle=\{e,g,g^2,\dots,g^{m-1}\}$ has exactly $m$ elements. So the order of a cyclic group equals the order of any generator.

### 5. Every cyclic group is abelian

Let $G=\langle g\rangle$ and let $a=g^r$, $b=g^s$. Then
$$a*b=g^r*g^s=g^{r+s}=g^{s+r}=g^s*g^r=b*a.$$
So a cyclic group is always abelian. The converse is false: the rectangle symmetry group is abelian but not cyclic, because no single element produces all four symmetries.

### 6. Subgroups and Lagrange's theorem

A **subgroup** $H$ of $G$ is a subset of $G$ that is a group under the same operation. Lagrange's theorem says $|H|$ divides $|G|$. Hence the order of every element divides $|G|$, because $\langle g\rangle$ is a subgroup. Groups of prime order are cyclic. These ideas are proved in the Lagrange's theorem note.

## Key terms

| Term | Meaning |
| --- | --- |
| Finite group | Group with finitely many elements |
| Order of a group $\lvert G\rvert$ | Number of elements in a finite group |
| Order of an element | Least positive $m$ with $a^m=e$ |
| Symmetry | Movement of a shape that leaves it looking the same |
| Abelian group | Group where $a*b=b*a$ for all elements |
| Cyclic group | Group generated by one element: $G=\langle g\rangle$ |
| Generator | Element whose powers give every element of the group |
| $\mathbb{Z}_n$ under addition | Integers modulo $n$ with addition mod $n$ |
| Trivial subgroup | The subgroup $\{e\}$ |
| Non-abelian | Some pair $a,b$ has $a*b\ne b*a$ |
| Infinite order | No positive power of $a$ equals $e$ |
| Group axioms | Closure, associativity, identity, inverses |

## Worked examples

### Example 1: the symmetry group of a rectangle (6 marks)

Show that the four symmetries $e,r,h,v$ of a non-square rectangle form a group of order $4$, and state whether it is cyclic.

1. Each symmetry is listed: $e$ (identity), $r$ (half-turn), $h$ (horizontal reflection), $v$ (vertical reflection). (B1)
2. Closure: $h\circ v=r$, $v\circ h=r$, $h\circ r=v$, $r\circ v=h$, and each element squared is $e$. All results lie in the set. (M1 A1)
3. Identity: $e$ works. Inverses: $e^{-1}=e$, $r^{-1}=r$, $h^{-1}=h$, $v^{-1}=v$. (A1)
4. Elements are movements, so the operation is associative. The group has $4$ elements. (A1)
5. Element orders: $e$ has order $1$, and $r,h,v$ each have order $2$. There is no element of order $4$, so the group is **not cyclic**. (B1)

### Example 2: the triangle symmetries do not commute (5 marks)

For the equilateral triangle with corners $1,2,3$, let $r=(1\ 2\ 3)$ and $s=(2\ 3)$. Show that $r\circ s\ne s\circ r$, where $r\circ s$ means "do $s$ first, then $r$".

1. $r\circ s$: $1\to1\to2$, $2\to3\to1$, $3\to2\to3$. So $r\circ s=(1\ 2)$. (M1 A1)
2. $s\circ r$: $1\to2\to3$, $2\to3\to2$, $3\to1\to1$. So $s\circ r=(1\ 3)$. (M1)
3. The two results are different, so $r\circ s\ne s\circ r$. (A1)
4. The triangle symmetry group is therefore **not abelian** (it is the group $S_3$ of order $6$). (B1)

### Example 3: every cyclic group is abelian (3 marks)

Prove that if $G=\langle g\rangle$ is cyclic then $G$ is abelian.

1. Let $a,b\in G$. Since $g$ generates $G$, $a=g^r$ and $b=g^s$ for some integers $r,s$. (M1)
2. $a*b=g^{r+s}$ and $b*a=g^{s+r}$. (M1)
3. $r+s=s+r$ for integers, so $a*b=b*a$. Hence $G$ is abelian. (A1)

### Example 4: generators and element orders in $\mathbb{Z}_7^\times$ (7 marks)

The set $\{1,2,3,4,5,6\}$ under multiplication modulo $7$ is a group. Show that $3$ generates it, list the order of every element, and decide whether the group is cyclic.

1. Powers of $3$ modulo $7$: $3^1=3$, $3^2=9\equiv2$, $3^3\equiv6$, $3^4\equiv4$, $3^5\equiv5$, $3^6\equiv1$. (M1 A1)
2. The powers give $3,2,6,4,5,1$, which is every element, so the group is cyclic with generator $3$ and order $6$. (A1)
3. Powers of $2$: $2,4,1$ give the identity at the third power, so $|2|=3$. Similarly $|4|=3$. (M1)
4. $6^2=36\equiv1$ so $|6|=2$. Powers of $5$: $5^2\equiv4$, $5^3\equiv6$, $5^4\equiv2$, $5^5\equiv3$, $5^6\equiv1$, so $|5|=6$. (M1)
5. Orders: $|1|=1$, $|6|=2$, $|2|=|4|=3$, $|3|=|5|=6$. (A1)
6. Each order $1,2,3,6$ divides the group order $6$, as Lagrange's theorem predicts. (B1)

## Exam technique and mark-scheme wording

- "Show that $G$ is a group" needs all four axioms checked in words: closure, associativity, identity, inverse. Each is normally a mark. For symmetries, say "composition of movements is associative" and "the identity is the movement that does nothing".
- "Show that $G$ is not abelian" needs one explicit pair with $a*b\ne b*a$, with the two results worked out.
- "Show that $G$ is cyclic" needs an explicit generator and the list of its powers, or a proof that the powers are all distinct and fill $G$ (for a group of order $n$, it is enough to show $g^n=e$ and $g^k\ne e$ for $1\le k<n$).
- "Find the order of the element $a$" needs the smallest positive power equal to $e$, not just any power. Write "$a^3=e$ and $a^1,a^2\ne e$, so $|a|=3$".
- For "finite or infinite", give the order for finite groups ($|G|=6$) and an infinite family $a,a^2,a^3,\dots$ of distinct elements for infinite ones.

## Common examiner mistakes

1. Checking only a few pairs instead of all pairs when proving an identity such as associativity or commutativity; use general elements $a,b$.
2. Forgetting that a non-abelian group needs a counterexample pair, and writing only "it is not commutative" with no pair.
3. Confusing the order of a group with the order of an element. In the triangle group $|G|=6$ but no element has order $6$.
4. Saying every abelian group is cyclic; the rectangle group (order $4$, all elements of order $1$ or $2$) is abelian but not cyclic.
5. Giving the wrong order of an element by stopping at the first power that repeats some earlier value instead of at $e$.
6. Believing the symmetries of a rectangle form the cyclic group of order $4$. It is the Klein four-group: four elements, none of order $4$.
7. Assuming every symmetry group is abelian because the shape "looks symmetric"; the triangle and square symmetry groups are not abelian.

## Self-check quiz

1. Define the order of a finite group and the order of an element.
2. Give an example of an infinite group, with its identity and inverses.
3. How many symmetries has an equilateral triangle? How many has a square?
4. Prove that a cyclic group is abelian.
5. The rectangle symmetry group has elements $e,r,h,v$. Is it cyclic? Give a reason.
6. In $\mathbb{Z}_6$ under addition, state the generators of the group.
7. In $\mathbb{Z}_7^\times$ (multiplication modulo $7$), find the order of $2$ and of $6$.
8. A group has order $5$ and is not cyclic. Explain why this is impossible.

## Self-check answers

1. The order of a finite group $G$ is its number of elements $|G|$. The order of an element $a$ is the least positive integer $m$ with $a^m=e$. (2 marks)
2. $(\mathbb{Z},+)$: identity $0$, inverse of $n$ is $-n$; there are infinitely many elements. (2 marks)
3. Triangle: $6$ (three rotations, three reflections). Square: $8$ (four rotations, four reflections). (2 marks)
4. If $G=\langle g\rangle$ and $a=g^r$, $b=g^s$, then $a*b=g^{r+s}=g^{s+r}=b*a$. (2 marks)
5. No. Every element has order $1$ or $2$ ($r^2=h^2=v^2=e$), so no element has order $4$. A cyclic group of order $4$ needs an element of order $4$. (2 marks)
6. $1$ and $5$. The multiples of $1$ give all six elements, and the multiples of $5$ give $0,5,4,3,2,1$; $2,3,4$ give only $\{0,2,4\}$ or $\{0,3\}$. (2 marks)
7. $|2|=3$ since $2,4,1$ are the powers up to $1$; $|6|=2$ since $6^2=36\equiv1$ and $6\ne1$. (2 marks)
8. Take a non-identity element $a$. Its order divides $5$ by Lagrange's theorem, so it is $5$. Then $e,a,a^2,a^3,a^4$ are five distinct elements and fill the group, so the group is cyclic. Contradiction. (3 marks)
