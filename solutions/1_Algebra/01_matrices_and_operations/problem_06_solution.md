# Exercise 6. Transpose

## Problem Statement

Compute $A^T$, $B^T$, and $AB$, and check the transpose of the product.

## Theoretical Background and Concepts

Transposition swaps rows and columns. Multiplication contracts the shared index.

## Detailed Step-by-Step Solution

$A^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}$ and $B^T=\begin{pmatrix}1&2&-1\\0&1&3\end{pmatrix}$.
$AB=\begin{pmatrix}1+4-3&0+2+9\\4+10-6&0+5+18\end{pmatrix}=\begin{pmatrix}2&11\\8&23\end{pmatrix}$.

## Verification and Consistency Checks

Multiplying separately gives $B^TA^T=\begin{pmatrix}1+4-3&4+10-6\\0+2+9&0+5+18\end{pmatrix}=\begin{pmatrix}2&8\\11&23\end{pmatrix}=(AB)^T$.
