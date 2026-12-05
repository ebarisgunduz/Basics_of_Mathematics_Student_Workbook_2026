# Exercise 7. Identity Matrix, Zero Matrix, and Powers

## Problem Statement

Compute the three neutral-element operations and the next two powers, then identify the power pattern.

## Theoretical Background and Concepts

The identity preserves a matrix under multiplication. The zero matrix preserves it under addition.

## Detailed Step-by-Step Solution

1. $AI=IA=A+0=\begin{pmatrix}2&1\\0&2\end{pmatrix}$.
2. $A^2=\begin{pmatrix}2\cdot2&2+2\\0&2\cdot2\end{pmatrix}=\begin{pmatrix}4&4\\0&4\end{pmatrix}$.
3. $A^3=A^2A=\begin{pmatrix}8&4+8\\0&8\end{pmatrix}=\begin{pmatrix}8&12\\0&8\end{pmatrix}$.
The diagonal is $2^n$, the lower-left entry is zero, and the upper-right entry is $n2^{n-1}$ for $n\ge1$.

## Verification and Consistency Checks

Multiplying the proposed $A^n$ by $A$ sends its upper-right entry to $2^n+2n2^{n-1}=(n+1)2^n$ and doubles the diagonal. The formula starts with the given $A$.
