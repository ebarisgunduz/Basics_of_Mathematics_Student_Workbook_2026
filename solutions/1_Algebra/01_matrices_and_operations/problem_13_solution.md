# Exercise 13. A Recurrence Written in Matrix Form

## Problem Statement

Compute powers $F^2$ through $F^5$ and explain how $F$ advances the Fibonacci recurrence.

## Theoretical Background and Concepts

If $f_0=0$ and $f_1=1$, the sequence obeys $f_{n+1}=f_n+f_{n-1}$ for $n\ge1$.

## Detailed Step-by-Step Solution

Successively multiplying by $F$ gives
$F^2=\begin{pmatrix}2&1\\1&1\end{pmatrix}$,
$F^3=\begin{pmatrix}3&2\\2&1\end{pmatrix}$,
$F^4=\begin{pmatrix}5&3\\3&2\end{pmatrix}$, and
$F^5=\begin{pmatrix}8&5\\5&3\end{pmatrix}$.
The entries follow $F^n=\begin{pmatrix}f_{n+1}&f_n\\f_n&f_{n-1}\end{pmatrix}$ for $n\ge1$. Since $F(a,b)^T=(a+b,a)^T$, it maps $(f_n,f_{n-1})^T$ to $(f_{n+1},f_n)^T$.

## Verification and Consistency Checks

The formula holds for $F^1$. Multiplying its general right-hand side by $F$ gives first row $(f_{n+1}+f_n,f_{n+1})$ and second row $(f_n+f_{n-1},f_n)$, proving the pattern.
