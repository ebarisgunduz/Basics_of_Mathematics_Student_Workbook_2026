# Exercise 2. Gaussian elimination

## Problem Statement

Solve all three equations by elimination.

## Theoretical Background and Concepts

Row operations preserve the solution set. Back-substitution resolves the pivots from bottom to top.

## Detailed Step-by-Step Solution

Subtract twice row 1 from row 2 to get $-3y-z=-9$. Subtract row 1 from row 3 to get $y-2z=-4$. Add three times the new third row to the new second to get $-7z=-21$. Thus $z=3$, $y=2$, and the first equation gives $x=1$. The three variables are determined uniquely.

## Verification and Consistency Checks

At $(1,2,3)$ the left sides are $1+2+3=6$, $2-2+3=3$, and $1+4-3=2$.
