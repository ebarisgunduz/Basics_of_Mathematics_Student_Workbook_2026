# Exercise 13. Undoing a composition

## Problem Statement

Compute $T^{-1}$ both ways and compare the opposite order.

## Theoretical Background and Concepts

For two invertible matrices $(HS)^{-1}=S^{-1}H^{-1}$.

## Detailed Step-by-Step Solution

$T=HS=\begin{pmatrix}2&1\\0&1\end{pmatrix}$. Its inverse by the two-by-two formula is $\begin{pmatrix}1/2&-1/2\\0&1\end{pmatrix}$. Multiplying $S^{-1}=\operatorname{diag}(1/2,1)$ by $H^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$ gives exactly that result. The composition scales then shears, so the inverse removes the shear and then the scaling.

## Verification and Consistency Checks

The other order gives $H^{-1}S^{-1}=\begin{pmatrix}1/2&-1\\0&1\end{pmatrix}$. On multiplying it by $T$ on the left, the upper-right entry becomes $-2+1=-1$, whereas the correct inverse gives $-1+1=0$.
