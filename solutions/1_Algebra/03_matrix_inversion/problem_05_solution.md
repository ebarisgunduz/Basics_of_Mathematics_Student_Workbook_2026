# Exercise 5. Three-by-three inverse

## Problem Statement

Use Gauss–Jordan elimination and check by multiplication.

## Theoretical Background and Concepts

Reduce $[A\mid I]$ to $[I\mid A^{-1}]$ by operating on whole rows.

## Detailed Step-by-Step Solution

Write each augmented row as left block followed by its right block. Initially the rows are $(1,1,0\mid1,0,0)$, $(0,1,1\mid0,1,0)$, and $(1,0,1\mid0,0,1)$. Subtract row 1 from row 3 to get $(0,-1,1\mid-1,0,1)$, add row 2 to row 3 to get $(0,0,2\mid-1,1,1)$, and halve row 3. Subtract the new row 3 from row 2 to get $(0,1,0\mid1/2,1/2,-1/2)$. Subtract row 2 from row 1 to get $(1,0,0\mid1/2,-1/2,1/2)$. Thus $A^{-1}=\frac12\begin{pmatrix}1&-1&1\\1&1&-1\\-1&1&1\end{pmatrix}$.

## Verification and Consistency Checks

Multiplying by $A$ on the left sums rows 1 and 2, rows 2 and 3, and rows 1 and 3 of the undivided inverse, yielding $(2,0,0)$, $(0,2,0)$, and $(0,0,2)$. Halving gives $I$.
