# Exercise 7. Choosing a method

## Problem Statement

Complete the triangular case and select methods for the two other scenarios.

## Theoretical Background and Concepts

Back-substitution uses triangular structure. A known inverse can be reused across right-hand sides. Gaussian elimination can solve one system directly.

## Detailed Step-by-Step Solution

For case 1, use back-substitution: $4y=8$ gives $y=2$, and $2x-2=3$ gives $x=5/2$. For case 2, multiply each $b_i$ by the same already known $A^{-1}$. The inverse is reused across all three products. For case 3, eliminate on the single augmented column $[A\mid b]$ and back-substitute if the pivots determine a unique solution. Computing an entire inverse would require extra right-hand sides unnecessary for this task.

## Verification and Consistency Checks

In case 1, $2(5/2)-2=3$ and $4(2)=8$. In case 2, $A(A^{-1}b_i)=b_i$ for each $i$. In case 3, row operations preserve the equation set and substitution verifies any vector obtained.
