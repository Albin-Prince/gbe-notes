**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF5.

## What you need to know

### Why mixed strategies?

A **zero-sum game** has a pay-off matrix $A$: R chooses a row, C chooses a column, and the entry is R's gain. If maximin $=$ minimax (DF3), the game is **stable** and pure play-safe strategies solve it. If maximin $<$ minimax, there is no saddle point, and a player who always picks the same strategy can be exploited. Then each player should **randomise**.

A **mixed strategy** for R is a list of probabilities on the rows, $p_1,\dots,p_m$ with $\sum p_i=1$, $p_i\ge 0$: R plays row 1 with probability $p_1$, and so on. A mixed strategy for C is a list of probabilities $q_1,\dots,q_n$ on the columns.

### Expected pay-off and optimal mixed strategies

If R uses $p$ and C uses $q$, the **expected pay-off** to R per play is

$$E(p,q)=\sum_i\sum_j p_i a_{ij} q_j.$$

- R's problem is to choose $p$ to **maximise the smallest** expected pay-off: $\max_p \min_q E(p,q)$.
- C's problem is to choose $q$ to **minimise the largest** expected pay-off: $\min_q \max_p E(p,q)$.

For any zero-sum game these two numbers are equal. That common number is the **value** $v$ of the game. A strategy that achieves it is an **optimal mixed strategy**: R's optimal $p$ guarantees R at least $v$ whatever C does; C's optimal $q$ holds R to at most $v$ whatever R does. If the game has a saddle point $v$, then $v$ equals the maximin and the minimax. If not,

$$\text{maximin} < v < \text{minimax}.$$

**Analogy:** A batsman who always plays the same shot gets found out, and a bowler who always bowls the same ball gets hit. Good players mix their choices in fixed proportions so that the opponent cannot predict them. The value is the average score per ball when both players mix well.

### The two-by-two formula (derivation)

Let $A=\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ and suppose the game has no saddle point. Let R play row 1 with probability $p$ and row 2 with probability $1-p$. Then:

- against column 1, R's expected pay-off is $pa+(1-p)c$;
- against column 2, R's expected pay-off is $pb+(1-p)d$.

C will pick whichever column is worse for R, so R should make the two equal:

$$pa+(1-p)c=pb+(1-p)d \implies p(a-b-c+d)=d-c \implies p=\frac{d-c}{a-b-c+d}.$$

Let $D=a-b-c+d$. Substituting back gives the **value**

$$v=\frac{ad-bc}{D}.$$

Similarly, let C play column 1 with probability $q$. Equate R's expected pay-off for the two rows, $qa+(1-q)b=qc+(1-q)d$, which gives

$$q=\frac{d-b}{D}.$$

So C plays column 1 with probability $\frac{d-b}{D}$ and column 2 with probability $1-q=\frac{a-c}{D}$.

### Conditions and warnings

1. Check for a saddle point first. If maximin $=$ minimax, pure play-safe strategies are optimal and there is nothing to mix.
2. If $D=0$, the formula fails. Then the two rows (or columns) are parallel in a way that gives no unique mixing; the game usually has a saddle point or dominated/identical strategies (DF4). Delete any dominated or identical strategy and re-check.
3. Both probabilities must be between $0$ and $1$. If a "probability" comes out negative or greater than $1$, there is an arithmetic slip, or the game is stable, or a dominated strategy should first be removed.
4. Check the answer: find the expected pay-off against every column with $p$ and every row with $q$. Each must be at least $v$ (for $p$) or at most $v$ (for $q$), with equality on the strategies the other player actually uses.

### Graphical solution for a two-by-$n$ game (row player)

R has two rows and C has $n$ columns. Let $p$ be the probability R plays row 1 and $1-p$ the probability of row 2. Against column $j$, R's expected pay-off is

$$L_j(p)=p\,a_{1j}+(1-p)\,a_{2j},$$

which is a straight-line function of $p$ on $0\le p\le 1$. Plot all $n$ lines against $p$. C chooses the column that gives R the smallest pay-off, so R actually receives the **lower envelope**: the lowest of the lines at each $p$. R wants the best guaranteed pay-off, so the optimum is the **highest point of the lower envelope**:

1. draw the lines $L_j(p)=a_{2j}+p(a_{1j}-a_{2j})$ for $p\in[0,1]$;
2. shade or mark the lowest line at each $p$;
3. find the highest point of that lower envelope: usually where two lines cross, or an end point $p=0$ or $p=1$;
4. read off $p$, and the value $v$ from the height;
5. the columns whose lines meet at the optimum are the **active columns**. C mixes between those two columns only; find the probabilities $q$ by solving the two-by-two game made of the two rows and the two active columns.

### Graphical solution for an $m$-by-two game (column player)

C has two columns and R has $m$ rows. Let $q$ be the probability C plays column 1. Against row $i$, R's expected pay-off is

$$R_i(q)=q\,a_{i1}+(1-q)\,a_{i2}.$$

Plot all $m$ lines on $0\le q\le 1$. R chooses the row with the largest pay-off, so C faces the **upper envelope**: the highest line at each $q$. C wants the smallest allowed pay-off, so the optimum is the **lowest point of the upper envelope**. The rows whose lines meet there are the **active rows**; R mixes between those two rows only, and the probabilities $p$ come from solving the two-by-two game of the two active rows and the two columns.

### Method: solve an unstable game

1. Delete any dominated strategies (DF4) and check again for a saddle point.
2. If the reduced game is $2\times2$, use the formula for $p$, $q$ and $v$.
3. If it is $2\times n$, graph the lower envelope for R; if it is $m\times 2$, graph the upper envelope for C.
4. Find the best point of the envelope, read $p$ (or $q$) and the value, and identify the two active lines.
5. Solve the $2\times2$ game of the active rows and columns for the other player's strategy.
6. Check: every column pay-off under $p$ is $\ge v$, every row pay-off under $q$ is $\le v$, and the value lies between the maximin and minimax.
7. State the strategies in probabilities and the value in context.

## Key terms

| Term | Meaning |
| --- | --- |
| Mixed strategy | Probabilities on the available rows (or columns) that add to 1. |
| Expected pay-off | The average gain per play, $E(p,q)=\sum_i\sum_j p_i a_{ij} q_j$. |
| Optimal mixed strategy | A strategy that guarantees the value $v$ against every opponent strategy. |
| Value of the game | The common optimal expected pay-off $v$; between maximin and minimax if unstable. |
| Active strategy | A row or column that gets non-zero probability in an optimal mixed strategy. |
| Lower envelope | The lowest of the lines $L_j(p)$ at each $p$; what R guarantees with $p$. |
| Upper envelope | The highest of the lines $R_i(q)$ at each $q$; the most R gets against C's $q$. |
| Two-by-two formula | $p=\frac{d-c}{a-b-c+d}$, $q=\frac{d-b}{a-b-c+d}$, $v=\frac{ad-bc}{a-b-c+d}$. |
| Saddle point | A stable entry that is the smallest in its row and largest in its column. |
| Pure strategy | Playing one row or column every time, without randomising. |
| Zero-sum game | A game where R's gain equals C's loss. |
| Maximin | The largest row minimum; the lower bound if only pure strategies are used. |
| Minimax | The smallest column maximum; the upper bound if only pure strategies are used. |

## Worked examples

### Example 1: a two-by-two game (5 marks)

Find the optimal mixed strategies and the value of the game with pay-off matrix

$$A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}.$$

**Solution:** Row minima are $1$ and $2$, so maximin $=2$; column maxima are $4$ and $3$, so minimax $=3$. Since $2\ne3$ there is no saddle point, so mix (M1).

Here $a=4$, $b=1$, $c=2$, $d=3$ and $D=4-1-2+3=4$. For R: $p=\frac{d-c}{D}=\frac{3-2}{4}=\tfrac14$, so row 1 has probability $\tfrac14$ and row 2 has probability $\tfrac34$ (M1)(A1). For C: $q=\frac{d-b}{D}=\frac{3-1}{4}=\tfrac12$, so each column has probability $\tfrac12$ (A1).

The value is $v=\frac{ad-bc}{D}=\frac{12-2}{4}=\tfrac52$ (A1). Check: against column 1, $4(\tfrac14)+2(\tfrac34)=2.5$; against column 2, $1(\tfrac14)+3(\tfrac34)=2.5$; and $2<2.5<3$ as expected.

### Example 2: a two-by-three game by graph (6 marks)

Solve the game with pay-off matrix

$$A = \begin{pmatrix} 1 & 4 & 2 \\ 3 & 1 & 3 \end{pmatrix}.$$

**Solution:** Row minima are $1$ and $1$, so maximin $=1$. Column maxima are $3$, $4$ and $3$, so minimax $=3$. No saddle point (M1).

Let $p$ be the probability R plays row 2 (so row 1 is played with probability $1-p$). The expected pay-offs against the three columns are $L_1(p)=1(1-p)+3p=1+2p$, $L_2(p)=4(1-p)+1p=4-3p$ and $L_3(p)=2(1-p)+3p=2+p$ (M1). Plotting these three lines on $0\le p\le 1$, R receives the lower envelope. Line 3 is never below line 1, because $L_3-L_1=(2+p)-(1+2p)=1-p\ge0$, so line 3 does not form the lower envelope. The lower envelope is line 1 up to the point where it meets line 2, and line 2 after that. Lines 1 and 2 cross where $1+2p=4-3p$, giving $p=\tfrac35$, where both equal $1+\tfrac65=\tfrac{11}{5}=2.2$. Line 1 rises and line 2 falls, so the highest point of the lower envelope is this crossing (A1)(A1).

So R plays row 2 with probability $\tfrac35$ and row 1 with probability $\tfrac25$, and the value is $v=\tfrac{11}{5}$ (A1).

The active columns are columns 1 and 2. C mixes between them. Let $q$ be the probability of column 1. To make R indifferent: $q(1)+(1-q)(4)$ for row 1 equals $q(3)+(1-q)(1)$ for row 2, so $4-3q=1+2q$, giving $q=\tfrac35$. So C plays column 1 with probability $\tfrac35$, column 2 with probability $\tfrac25$, and never column 3 (A1). Check: against row 1, $\tfrac35(1)+\tfrac25(4)=\tfrac{11}{5}$; against row 2, $\tfrac35(3)+\tfrac25(1)=\tfrac{11}{5}$; column 3 against R's mix gives $\tfrac25(2)+\tfrac35(3)=\tfrac{13}{5}>\tfrac{11}{5}$, so column 3 is not worth using by C.

### Example 3: a three-by-two game by graph (5 marks)

Solve the game with pay-off matrix

$$A = \begin{pmatrix} 4 & 1 \\ 0 & 3 \\ 2 & 0 \end{pmatrix}.$$

**Solution:** Row minima are $1$, $0$ and $0$, so maximin $=1$; column maxima are $4$ and $3$, so minimax $=3$. No saddle point (M1).

Let $q$ be the probability C plays column 1. R's expected pay-offs for the three rows are $R_1(q)=1+3q$, $R_2(q)=3-3q$ and $R_3(q)=2q$ (M1). The column player faces the upper envelope of these lines and wants its lowest point. The lines for rows 1 and 2 cross where $1+3q=3-3q$, so $q=\tfrac13$ and the common value is $2$. At $q=\tfrac13$, row 3 gives $\tfrac23<2$, so row 3 lies below the upper envelope there. Thus the optimum is $q=\tfrac13$ with value $v=2$ (A1)(A1).

C plays column 1 with probability $\tfrac13$ and column 2 with probability $\tfrac23$. The active rows are rows 1 and 2. For R's mix, the $2\times2$ sub-game $\begin{pmatrix} 4 & 1 \\ 0 & 3 \end{pmatrix}$ has $D=4-1-0+3=6$ and $p=\frac{3-0}{6}=\tfrac12$, so R plays row 1 and row 2 with probability $\tfrac12$ each and never row 3 (A1). Check: against column 1, $\tfrac12(4)+\tfrac12(0)=2$; against column 2, $\tfrac12(1)+\tfrac12(3)=2$; and $1<2<3$.

### Example 4: choosing the correct crossing on the lower envelope (6 marks)

Find the optimal strategies and the value for

$$A = \begin{pmatrix} 2 & 6 & 1 \\ 5 & 0 & 3 \end{pmatrix}.$$

**Solution:** Row minima are $\min(2,6,1)=1$ and $\min(5,0,3)=0$, so maximin $=1$; column maxima are $5$, $6$ and $3$, so minimax $=3$. No saddle point (M1).

Let $p$ be the probability of row 1. The expected pay-offs are $L_1(p)=5-3p$, $L_2(p)=6p$ and $L_3(p)=3-2p$ (M1). R receives the lowest of these three lines. Lines 2 and 3 cross at $6p=3-2p$, so $p=\tfrac38$, with value $6(\tfrac38)=\tfrac94=2.25$. At $p=\tfrac38$, line 1 gives $5-\tfrac98=\tfrac{31}{8}=3.875>\tfrac94$, so line 1 is above the crossing and does not bind. At the crossing of lines 1 and 2 ($p=\tfrac59$), line 3 is only $3-\tfrac{10}{9}=\tfrac{17}{9}<\tfrac94$, so that crossing is not on the lower envelope (A1)(A1).

So R plays row 1 with probability $\tfrac38$ and row 2 with probability $\tfrac58$, with value $\tfrac94$ (A1). The active columns are columns 2 and 3. Let $q$ be the probability of column 2. Equate R's pay-offs: $6q+1(1-q)=0q+3(1-q)$, so $1+5q=3-3q$ and $q=\tfrac14$. C plays column 2 with probability $\tfrac14$, column 3 with probability $\tfrac34$, and never column 1 (A1). Check: row 1 gives $\tfrac14(6)+\tfrac34(1)=\tfrac94$; row 2 gives $\tfrac14(0)+\tfrac34(3)=\tfrac94$; column 1 against R's mix gives $2(\tfrac38)+5(\tfrac58)=\tfrac{31}{8}>\tfrac94$, as it should be for an unused column.

## Exam technique and mark-scheme wording

- Start by saying there is no saddle point: quote the maximin and minimax. The method mark for mixing depends on showing why mixing is needed.
- For a $2\times2$ game, show the equating equation before quoting the formula: "equate $4p+2(1-p)=p+3(1-p)$". Then give $p$, $q$ and $v$ with a check.
- For a graph method, draw the lines on $0\le p\le 1$ (or $0\le q\le 1$), label each line with its column (or row), and mark the envelope and its best point. Write the equations of the lines too: a markscheme can award the line equations even if the graph is rough.
- State whether you are maximising the lower envelope (R) or minimising the upper envelope (C).
- Check which lines are active; a line that meets at the wrong crossing is not on the envelope. Say so in words.
- Give both strategies as probabilities, and mention the strategies used with probability $0$.
- State the value with units: "R's expected gain is £2.50 per play".
- Show the check: expected pay-off against each column is $\ge v$, and against each row is $\le v$.

## Common examiner mistakes

1. Using the $2\times2$ formula when the game has a saddle point or when a strategy is dominated. Check for both first.
2. Swapping the formulas for $p$ and $q$. For $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$, $p=\frac{d-c}{D}$ uses the **second column's** entries, and $q=\frac{d-b}{D}$ uses the **second row's** entries.
3. Taking the upper envelope for R in a $2\times n$ game. R gets the **lowest** line, because C chooses the column that hurts R most; R maximises that lower envelope.
4. Choosing the wrong crossing. Check that the chosen point lies on the envelope at that $p$ (or $q$), and that the other lines are above (for R) or below (for C).
5. Forgetting to find the other player's strategy. After finding $p$ from the graph, solve the $2\times2$ sub-game of the active lines for $q$.
6. Reading the value from the $p$-axis instead of from the height of the envelope.
7. Giving probabilities that do not sum to 1, or a negative probability, without noticing that something is wrong.
8. Saying the mixed value equals the maximin or the minimax. For an unstable game, it lies strictly between them.

## Self-check quiz

1. What is a mixed strategy?
2. Explain why a mixed strategy is needed when maximin $<$ minimax.
3. For $A = \begin{pmatrix} 3 & 0 \\ 1 & 2 \end{pmatrix}$, find $p$, $q$ and the value using the $2\times2$ formula.
4. In a $2\times n$ game, why does the row player receive the lower envelope of the lines $L_j(p)$?
5. For $A = \begin{pmatrix} 1 & 4 & 2 \\ 3 & 1 & 3 \end{pmatrix}$, which two columns are active at the optimum?
6. In an $m\times 2$ game, which envelope does the column player minimise, and at which point?
7. State the formula for the value of a $2\times2$ game in terms of $a$, $b$, $c$ and $d$, and the condition for using it.
8. In a $2\times2$ game the denominator $a-b-c+d$ equals $0$. What should you check?

## Self-check answers

1. A list of probabilities on the rows (or columns) that add to 1, giving how often each pure strategy is played. (1 mark)
2. With maximin $<$ minimax there is no saddle point, so any player who always plays the same pure strategy can be exploited by the other. Randomising makes a player's choice unpredictable and guarantees the value $v$. (2 marks)
3. $D=3-0-1+2=4$. $p=\frac{d-c}{D}=\frac{2-1}{4}=\tfrac14$; $q=\frac{d-b}{D}=\frac{2-0}{4}=\tfrac12$; $v=\frac{ad-bc}{D}=\frac{6-0}{4}=\tfrac32$. Check: maximin $=1$, minimax $=2$, and $1<\tfrac32<2$. (M1 A1 A1 A1)
4. Because C chooses the column, so after R fixes $p$ the opponent picks the column whose line gives R the smallest expected pay-off. That is the lowest line at that $p$. (1 mark)
5. Columns 1 and 2: their lines cross at $p=\tfrac35$ and give the highest point of the lower envelope. (1 mark)
6. The upper envelope of the row lines $R_i(q)$: R chooses the row giving the largest pay-off. The column player takes the lowest point of that upper envelope. (1 mark)
7. $v=\frac{ad-bc}{a-b-c+d}$, provided the game has no saddle point and the denominator is non-zero. (1 mark)
8. Check for a saddle point and for dominated or identical rows or columns; when $D=0$ the simple mixing formula does not apply, and after removing a dominated or identical strategy the game can be solved another way. (2 marks)
