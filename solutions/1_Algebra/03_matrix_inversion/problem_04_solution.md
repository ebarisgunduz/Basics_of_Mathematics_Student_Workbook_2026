# Exercise 4. Gauss–Jordan elimination

## Problem Statement

Show each augmented matrix while finding the inverse.

## Theoretical Background and Concepts

The product of the row-operation matrices sends $A$ to $I$, so applying it to the original right block $I$ produces $A^{-1}$.

## Detailed Step-by-Step Solution

Start with $[1,2\mid1,0;\ 3,5\mid0,1]$ in row notation. $R_2\gets R_2-3R_1$ gives $[1,2\mid1,0;\ 0,-1\mid-3,1]$. Negating row 2 gives $[1,2\mid1,0;\ 0,1\mid3,-1]$. Now $R_1\gets R_1-2R_2$ gives $[1,0\mid-5,2;\ 0,1\mid3,-1]$. Thus $A^{-1}=\begin{pmatrix}-5&2\\3&-1\end{pmatrix}$.

## Verification and Consistency Checks

Multiplying by $A$ on the left gives entries $-5+6,2-2,-15+15,6-5$, yielding $I$.
