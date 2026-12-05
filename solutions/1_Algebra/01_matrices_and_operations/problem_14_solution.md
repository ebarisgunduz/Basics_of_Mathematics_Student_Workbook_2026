# Exercise 14. Rotation Matrices

## Problem Statement

Multiply the two rotation matrices and identify the resulting rotation.

## Theoretical Background and Concepts

Let $c_\gamma=\cos\gamma$ and $s_\gamma=\sin\gamma$. The sine and cosine sum formulas describe a rotation through the sum of two angles.

## Detailed Step-by-Step Solution

Row-by-column multiplication gives
$$
R(\alpha)R(\beta)=\begin{pmatrix}c_\alpha c_\beta-s_\alpha s_\beta&-(c_\alpha s_\beta+s_\alpha c_\beta)\\s_\alpha c_\beta+c_\alpha s_\beta&c_\alpha c_\beta-s_\alpha s_\beta\end{pmatrix}=R(\alpha+\beta).
$$
Geometrically, a vector turns first through $\beta$ and then through $\alpha$ about the same origin. Its direction changes by $\alpha+\beta$ modulo $2\pi$ and its length stays fixed.

## Verification and Consistency Checks

At $\beta=-\alpha$ the formula gives $I$. Each resulting column has unit norm and their dot product is zero.
