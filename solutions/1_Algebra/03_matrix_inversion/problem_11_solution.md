# Exercise 11. Invertibility with a parameter

## Problem Statement

Find the admissible real values and the inverse formula.

## Theoretical Background and Concepts

Use the determinant and the $2\times2$ adjugate formula.

## Detailed Step-by-Step Solution

$\det A(t)=1-t^2$, so the admissible values are $t\ne1,-1$. The inverse is $\frac1{1-t^2}\begin{pmatrix}1&-t\\-t&1\end{pmatrix}$. The denominator vanishes at both excluded values and the rows there are equal or opposite.

## Verification and Consistency Checks

Multiplication before division gives $(1-t^2)I$. At the excluded values a nonzero kernel vector is $(1,-t)^T$.
