# Exercise 8. Undoing scaling

## Problem Statement

Compute the inverse scaling and check it on a vector.

## Theoretical Background and Concepts

A diagonal scaling with nonzero factors is inverted by taking the reciprocal of each factor.

## Detailed Step-by-Step Solution

$S^{-1}=\operatorname{diag}(1/2,2)$. It halves the horizontal coordinate and doubles the vertical coordinate, undoing the original scaling.

## Verification and Consistency Checks

For example $(3,4)^T$ maps by $S$ to $(6,2)^T$ and then by $S^{-1}$ back to $(3,4)^T$.
