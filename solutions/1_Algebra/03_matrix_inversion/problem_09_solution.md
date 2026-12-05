# Exercise 9. Matrix equation

## Problem Statement

Solve $AX=B$, specifying which side receives the inverse.

## Theoretical Background and Concepts

Left multiplication by $A^{-1}$ places $A^{-1}$ next to $A$.

## Detailed Step-by-Step Solution

From $A^{-1}AX=A^{-1}B$, use $A^{-1}=\begin{pmatrix}1&-2\\0&1\end{pmatrix}$. The first row of $X$ is $(3,1)-2(2,4)=(-1,-7)$ and the second is $(2,4)$.

## Verification and Consistency Checks

Multiplying by $A$ adds twice row 2 to row 1 and leaves row 2, recovering $B$.
