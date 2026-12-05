# Exercise 7. Inverse of a product

## Problem Statement

Compute both expressions for the inverse of the product.

## Theoretical Background and Concepts

In a composition the final operation is undone first, so the inverse factors occur in reverse written order.

## Detailed Step-by-Step Solution

$AB=\begin{pmatrix}2&3\\0&3\end{pmatrix}$, hence $(AB)^{-1}=\begin{pmatrix}1/2&-1/2\\0&1/3\end{pmatrix}$. Also $B^{-1}=\operatorname{diag}(1/2,1/3)$ and $A^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$, whose product $B^{-1}A^{-1}$ is the same matrix. Applying $AB$ means applying $B$ then $A$, which is undone by applying $A^{-1}$ then $B^{-1}$.

## Verification and Consistency Checks

Multiplying $AB$ by the proposed inverse has diagonal entries $1,1$ and upper-right entry $2(-1/2)+3(1/3)=0$.
