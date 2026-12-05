# Exercise 5. Row operations

## Problem Statement

Use elimination and track the determinant at every step.

## Theoretical Background and Concepts

Row additions preserve the determinant and the diagonal product applies to the triangular result.

## Detailed Step-by-Step Solution

Apply $R_2\gets R_2-2R_1$ to get $(0,-3,-6)$ and $R_3\gets R_3+R_1$ to get $(0,6,5)$. Then $R_3\gets R_3+2R_2$ gives $(0,0,-7)$. Each operation preserves the determinant, so the answer is $1(-3)(-7)=21$.

## Verification and Consistency Checks

Original cofactor expansion yields $2-2(4)+3(9)=21$.
