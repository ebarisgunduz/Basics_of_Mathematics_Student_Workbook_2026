# Exercise 8. Row Operations and Their Reversibility

## Problem Statement

Apply the three specified row operations in sequence and identify each inverse.

## Theoretical Background and Concepts

A multiple of a different row is removed by adding its negative. A row swap is its own inverse.

## Detailed Step-by-Step Solution

1. $R_2\gets R_2-2R_1$ gives $\begin{pmatrix}1&2&-1\\0&0&3\\-1&1&3\end{pmatrix}$. Its inverse is $R_2\gets R_2+2R_1$.
2. $R_3\gets R_3+R_1$ gives $\begin{pmatrix}1&2&-1\\0&0&3\\0&3&2\end{pmatrix}$. Its inverse is $R_3\gets R_3-R_1$.
3. Swapping rows 2 and 3 gives $\begin{pmatrix}1&2&-1\\0&3&2\\0&0&3\end{pmatrix}$. Its inverse swaps the same rows.

## Verification and Consistency Checks

From the final matrix, swapping back, subtracting row 1 from row 3, and adding twice row 1 to row 2 recovers rows $(2,4,1)$ and $(-1,1,3)$ in their original positions.
