# Exercise 11. Shortening the calculation

## Problem Statement

Create zeros and use the simplified matrix.

## Theoretical Background and Concepts

Adding a multiple of one row to another preserves the determinant.

## Detailed Step-by-Step Solution

Subtract row 1 from each of rows 2 and 3 to get $(0,1,1)$ and $(0,2,3)$. Then $R_3\gets R_3-2R_2$ gives $(0,0,1)$. Each operation preserves the determinant and the triangular product gives $1$.

## Verification and Consistency Checks

Direct expansion gives $(18-16)-2(6-4)+3(4-3)=1$.
