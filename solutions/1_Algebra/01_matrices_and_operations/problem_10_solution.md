# Exercise 10. Columns of a Matrix Product

## Problem Statement

Compute both column images and compare them with $AB$.

## Theoretical Background and Concepts

In $(AB)_{ij}=\sum_k A_{ik}B_{kj}$, fixing $j$ fixes the column of $B$ used in every dot product.

## Detailed Step-by-Step Solution

$Ab_1=(1-2+0,-1+3)^T=(-1,2)^T$ and $Ab_2=(2+0+0,0+1)^T=(2,1)^T$.
Row-by-column multiplication gives $AB=\begin{pmatrix}-1&2\\2&1\end{pmatrix}$. Its columns are the two computed images by the fixed-column rule.

## Verification and Consistency Checks

Writing $e_j$ for the standard basis vectors, $(AB)e_j=A(Be_j)=Ab_j$. In the numerical product, the first and second columns match in both coordinates.
