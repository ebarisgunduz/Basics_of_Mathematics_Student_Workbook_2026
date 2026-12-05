# Exercise 8. Two right-hand sides

## Problem Statement

Solve both systems by elimination and identify the reused operations.

## Theoretical Background and Concepts

Elimination multipliers depend on the coefficient matrix. They apply to each right-hand side separately.

## Detailed Step-by-Step Solution

Swap the rows to pivot on $x-y$, then subtract twice the new first row from the second. Both coefficient blocks become rows $(1,-1)$ and $(0,3)$. For the first system the transformed right sides are $(1,3)$, so $y=1$ and $x=2$. For the second they are $(4,-7)$, so $y=-7/3$ and $x=5/3$.

## Verification and Consistency Checks

The first solution yields $(2x+y,x-y)=(5,1)$. The second yields $(10/3-7/3,5/3+7/3)=(1,4)$.
