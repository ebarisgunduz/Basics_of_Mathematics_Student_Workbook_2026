# Exercise 12. Inverse identities

## Problem Statement

Use the supplied inverse to compute the three requested matrices.

## Theoretical Background and Concepts

Reciprocal scaling, transposition, and the inverse-of-product rule apply to $A^{-1}$ directly.

## Detailed Step-by-Step Solution

$(3A)^{-1}=\frac13\begin{pmatrix}2&-1\\-3&2\end{pmatrix}$. $(A^T)^{-1}=(A^{-1})^T=\begin{pmatrix}2&-3\\-1&2\end{pmatrix}$. Finally $(A^2)^{-1}=(A^{-1})^2=\begin{pmatrix}7&-4\\-12&7\end{pmatrix}$.

## Verification and Consistency Checks

The first identity follows by cancelling the factors $3$ and $1/3$. Transposing $A^{-1}A=I$ verifies the second. For the third, $AA(A^{-1}A^{-1})=I$ and the computed square has determinant $49-48=1$.
