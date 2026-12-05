# Exercise 12. Formula for a Matrix Power

## Problem Statement

Compute the first three requested powers and prove the general formula by induction.

## Theoretical Background and Concepts

Multiplying upper triangular matrices of the form $\begin{pmatrix}1&k\\0&1\end{pmatrix}$ adds their upper-right entries.

## Detailed Step-by-Step Solution

1. Successive multiplications by $A$ give $A^2=\begin{pmatrix}1&2\\0&1\end{pmatrix}$, $A^3=\begin{pmatrix}1&3\\0&1\end{pmatrix}$, and $A^4=\begin{pmatrix}1&4\\0&1\end{pmatrix}$.
2. For $n=1$, the proposed formula $A^n=\begin{pmatrix}1&n\\0&1\end{pmatrix}$ gives the specified $A$.
3. Assuming the formula at $n$, right multiplication by $A$ gives upper-right entry $1\cdot1+n\cdot1=n+1$, unit diagonal, and lower-left entry zero. Thus the formula holds at $n+1$.

## Verification and Consistency Checks

At $n=0$ the expression gives $I$. Independently, $A=I+N$ with $N^2=0$, so the binomial theorem gives $A^n=I+nN$.
