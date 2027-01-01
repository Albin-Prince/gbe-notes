**Specification:** AQA A-Level Further Mathematics 7367 — Optional application 3 – discrete mathematics, DF1.

## What you need to know

### Games, players and strategies

A **game** in this topic is a situation with two players, each of whom chooses one option from a list at the same time, without knowing the other's choice. Each option is called a **strategy**. The pair of strategies chosen decides what each player receives.

A game is **zero-sum** when one player's gain equals the other player's loss. Money is only passed from one player to the other, so the total gain of the two players is zero. That means one number describes each outcome: the **pay-off to the row player**.

**Analogy:** Two friends play rock–paper–scissors for £1 a game. Every time one wins £1 the other loses £1, so you only need to record "how much does player A win?" for each pair of choices. That record is the pay-off matrix.

### The pay-off matrix

Call the players the **row player** (R) and the **column player** (C). A pay-off matrix has one row for each strategy of R and one column for each strategy of C. The entry in row $i$ and column $j$ is the gain to R when R plays row $i$ and C plays column $j$.

$$A = \begin{pmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{pmatrix}$$

- If $a_{ij} > 0$, R receives $a_{ij}$ from C.
- If $a_{ij} < 0$, R pays $-a_{ij}$ to C.
- If $a_{ij} = 0$, neither player gains.

C's pay-off is always $-a_{ij}$: the same number with the opposite sign. So a matrix of gains for R is also a matrix of losses for C.

**Steps to build a pay-off matrix from a worded situation:**

1. Name the two players and list the strategies of each.
2. Decide which player is the row player; store the gain to the row player. (If the question gives a cost to C, the row player's gain is the negative of that cost.)
3. Put the row player's strategies down the side and the column player's strategies across the top, in order.
4. Fill each cell with the row player's gain for that pair of choices, using $+$, $0$ or $-$.
5. Check that the row player wants large entries and the column player wants small entries or negatives.

### Reading a matrix

- The **row player** prefers larger entries. The **column player** prefers smaller entries.
- R's **row minimum** is the worst entry in that row. R can guarantee at least that amount by choosing that row.
- C's **column maximum** is the largest entry in that column, which is the worst entry for C. C can make sure R receives at most that amount by choosing that column.
- The row player is the maximiser (maximin) and the column player the minimiser (minimax). These play-safe ideas are developed in DF2.

### Shifting and scaling a matrix

Adding the same constant $c$ to every entry adds $c$ to every expected pay-off: it does not change which strategies are best, and the value of the game rises by $c$. Adding $c$ can therefore remove negative entries and make a matrix easier to read. Multiplying every entry by a positive constant $k$ multiplies the value by $k$ and also leaves the best strategies unchanged.

### Dominated strategies

A row is **dominated** if every one of its entries is less than or equal to the corresponding entry in another row. The row player would never choose it, so it can be deleted. A column is dominated if every one of its entries is greater than or equal to the corresponding entry in another column; the column player would never choose it, so it can be deleted. Removing dominated strategies lowers the size of the matrix without changing the game.

### Expected pay-off when a player mixes strategies

If R chooses row 1 with probability $p$ and row 2 with probability $1-p$, the expected pay-off against column 1 is

$$E = p\,a_{11} + (1-p)\,a_{21}.$$

Do the same against every column. Over many plays this weighted average is the amount R expects to win per play from that column. If C then chooses the column giving the smallest expected pay-off for R, the worst case for R is found.

## Key terms

| Term | Meaning |
| --- | --- |
| Game (two-player) | A situation where two players each choose a strategy at the same time. |
| Zero-sum game | A game in which one player's gain equals the other player's loss. |
| Player | One of the two decision makers; the row player (R) and the column player (C). |
| Strategy | One option a player can choose, for example one row or one column. |
| Pay-off | The amount won or lost; the number in a cell of the matrix. |
| Pay-off matrix | A table of gains to the row player, rows for R's strategies, columns for C's strategies. |
| Row player | The player who chooses a row; the maximiser. |
| Column player | The player who chooses a column; the minimiser. |
| Expected pay-off | Average gain to R when a strategy is mixed with given probabilities. |
| Dominated row | A row with every entry $\le$ the matching entry in another row; the row player can ignore it. |
| Dominated column | A column with every entry $\ge$ the matching entry in another column; the column player can ignore it. |
| Mixing | Choosing strategies at random with fixed probabilities, for example row 1 with probability $p$. |

## Worked examples

### Example 1: building a pay-off matrix (5 marks)

R and C each show either 1 finger or 2 fingers at the same time. If the total number of fingers is even, R wins that many pounds from C. If the total is odd, C wins that many pounds from R. Build the pay-off matrix for R.

**Solution:** R's strategies (rows) are 1 and 2; C's (columns) are 1 and 2 (M1). The pay-off stored is the gain to R.

- R1, C1: total $1+1 = 2$, even, so R wins £2: entry $2$ (A1).
- R1, C2: total $3$, odd, so R loses £3: entry $-3$ (A1).
- R2, C1: total $3$, odd, so entry $-3$ (A1).
- R2, C2: total $4$, even, so R wins £4: entry $4$ (A1).

$$A = \begin{pmatrix} 2 & -3 \\ -3 & 4 \end{pmatrix}$$

The game is zero-sum: a positive entry is a gain for R and the same loss for C.

### Example 2: reading a pay-off matrix (4 marks)

Use the matrix $A = \begin{pmatrix} 2 & -3 \\ -3 & 4 \end{pmatrix}$ from Example 1.

(a) Find the result when R plays row 1 and C plays column 2. (b) Find C's gain when R plays row 2 and C plays column 2. (c) Which row gives R the larger pay-off against column 1? (d) Which column gives R the smaller pay-off against row 2?

**Solution:** (a) Entry $-3$: R pays £3 to C (A1). (b) The entry is $4$, so R gains 4; C's gain is $-4$, that is C pays £4 (A1). (c) Column 1 entries are $2$ and $-3$; R prefers $2$, so row 1 (A1). (d) Row 2 entries are $-3$ and $4$; C prefers R's pay-off to be small, so column 1, giving $-3$ (A1).

### Example 3: shifting and dominance (5 marks)

A game has pay-off matrix $B = \begin{pmatrix} -2 & 3 \\ 1 & -4 \end{pmatrix}$. (a) Add 4 to every entry and find the row minimum of each row and the column maximum of each column of the new matrix. (b) State the row and column the cautious players would choose in each matrix, and explain why these do not change.

**Solution:** (a) Adding 4: $B + 4 = \begin{pmatrix} 2 & 7 \\ 5 & 0 \end{pmatrix}$ (M1 A1). Row minima: 2 and 0 (row 1 gives the larger). Column maxima: 5 and 7, so the smallest is 5 (column 1) (A1).

(b) In $B$: row minima are $-2$ and $-4$, so the larger is $-2$ (row 1); column maxima are $\max(-2,1) = 1$ and $\max(3,-4) = 3$, so the smallest is 1 (column 1). Both matrices give the same cautious choices, row 1 and column 1 (A1). Adding 4 adds 4 to every pay-off, so it adds 4 to every comparison: R's best worst case changes from $-2$ to 2, and C's best worst case from 1 to 5. The order of entries never changes, so the choices do not change (A1).

### Example 4: expected pay-off with a mixed strategy (5 marks)

For $A = \begin{pmatrix} 2 & -3 \\ -3 & 4 \end{pmatrix}$, R plays row 1 with probability 0.3 and row 2 with probability 0.7. Find R's expected pay-off against each of C's columns. What should C do, and what does R expect to lose per play?

**Solution:** Against column 1: $E = 0.3(2) + 0.7(-3) = 0.6 - 2.1 = -1.5$ (M1 A1). Against column 2: $E = 0.3(-3) + 0.7(4) = -0.9 + 2.8 = 1.9$ (A1).

C chooses the column with the smaller expected pay-off for R, which is column 1, giving $-1.5$ (A1). So with this mix R expects to lose £1.50 per play on average over many plays; R should change the probabilities (A1).

## Exam technique and mark-scheme wording

- Write down what the entries mean before answering: "the entries are gains to the row player in pounds". Marks are lost when a sign is reversed because the matrix stores the other player's pay-off.
- Always state rows as R's strategies and columns as C's strategies. When asked for C's gain, give the negative of the entry.
- For a worded game, show each cell calculation: "total 3, odd, R loses 3".
- When shifting a matrix, write the new matrix explicitly and say that adding $c$ to every entry adds $c$ to the value and does not change the best strategies.
- When removing a dominated row or column, quote the comparisons: "row 1 $\le$ row 2 in every entry".
- For expected pay-off, show the substitution with the probabilities summing to 1, and state the units (£ per play) and that it is a long-run average.
- Interpret the numbers: which player prefers larger, which prefers smaller, and what the opponent will do about it.

## Common examiner mistakes

1. Writing C's gain as the matrix entry. C's gain is the negative of the entry.
2. Putting C's strategies in rows and R's in columns. The convention is rows for the row player, and the entries are the row player's gains.
3. Giving a positive pay-off to both players in a zero-sum game; $+3$ for R means $-3$ for C.
4. Deleting the wrong dominated row: the row player keeps large entries, so a row with all entries $\le$ another row is the one to delete.
5. Deleting the wrong dominated column: the column player wants small entries, so a column with all entries $\ge$ another column is deleted.
6. Claiming that adding a constant changes the best strategies or the stability of a game. It changes only the value.
7. Mixing probabilities that do not sum to 1, or weighting the wrong entries when finding expected pay-off.

## Self-check quiz

1. Define a zero-sum game.
2. In a pay-off matrix, what do the rows, the columns and the entries represent?
3. For $A = \begin{pmatrix} 3 & -1 \\ 0 & 2 \end{pmatrix}$, state the gain to R when R plays row 2 and C plays column 2.
4. For the same matrix, state C's gain when R plays row 1 and C plays column 2.
5. Add 5 to every entry of $\begin{pmatrix} -3 & 1 \\ 2 & -4 \end{pmatrix}$. Write the new matrix.
6. Which row is dominated in $\begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$, and why?
7. Which column is dominated in $\begin{pmatrix} 1 & 4 \\ 3 & 5 \end{pmatrix}$, and why?
8. For $A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}$, R plays row 1 with probability 0.25 and row 2 with probability 0.75. Find the expected pay-off against each column.

## Self-check answers

1. A game in which one player's gain equals the other player's loss, so the two pay-offs add to zero. (1 mark)
2. Rows are the row player's strategies, columns are the column player's strategies, and each entry is the gain to the row player (and the loss to the column player) for that pair of choices. (2 marks)
3. Entry 2: R gains £2. (1 mark)
4. The entry is $-1$, so R loses 1 and C gains 1 (£1). (1 mark)
5. $\begin{pmatrix} 2 & 6 \\ 7 & 1 \end{pmatrix}$. (1 mark; one error loses the mark)
6. Row 1, because $1 \le 3$ and $2 \le 4$: row 2 gives R at least as much in every column. (1 mark)
7. Column 2, because $4 \ge 1$ and $5 \ge 3$: column 1 gives R less in every row, so the column player never chooses column 2. (1 mark)
8. Against column 1: $0.25(4) + 0.75(2) = 1 + 1.5 = 2.5$. Against column 2: $0.25(1) + 0.75(3) = 0.25 + 2.25 = 2.5$. (M1 A1 each = 2 marks; R receives 2.5 per play whichever column C chooses.)
