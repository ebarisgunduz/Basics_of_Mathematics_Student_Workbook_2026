# Exercise 4. Matrix Multiplication and Noncommutativity

## Problem Statement

Compute $AB$ and $BA$ and compare them.

## Theoretical Background and Concepts

The $(i,j)$ entry of a matrix product is the dot product of row $i$ of the left factor with column $j$ of the right factor.

## Detailed Step-by-Step Solution

$AB=\begin{pmatrix}2+6&0+2\\0+3&0+1\end{pmatrix}=\begin{pmatrix}8&2\\3&1\end{pmatrix}$.
$BA=\begin{pmatrix}2+0&4+0\\3+0&6+1\end{pmatrix}=\begin{pmatrix}2&4\\3&7\end{pmatrix}$.
Reversing the factors changes the product, so matrix multiplication is noncommutative in general.

## Verification and Consistency Checks

The upper-left entries alone certify the inequality. As a secondary check both products have determinant $2=\det A\det B$.
