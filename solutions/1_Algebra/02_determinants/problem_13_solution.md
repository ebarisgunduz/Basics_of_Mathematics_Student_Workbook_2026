# Exercise 13. Elimination

## Problem Statement

Find the determinant and track the row operations.

## Theoretical Background and Concepts

Adding a multiple of another row preserves determinants.

## Detailed Step-by-Step Solution

$R_2\gets R_2-2R_1$ gives $(0,1,1)$. $R_3\gets R_3-R_1$ gives $(0,-2,-1)$. $R_3\gets R_3+2R_2$ gives $(0,0,1)$. All steps preserve the determinant and the diagonal product is $1$.

## Verification and Consistency Checks

Expansion along the original first row gives $10-2(4-7)+3(0-5)=1$.
