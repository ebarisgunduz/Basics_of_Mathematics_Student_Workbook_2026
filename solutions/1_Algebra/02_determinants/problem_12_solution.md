# Exercise 12. Parameter by row addition

## Problem Statement

Apply the required operation and find the singular parameter.

## Theoretical Background and Concepts

Row additions preserve determinants. A square matrix with zero determinant is singular.

## Detailed Step-by-Step Solution

Apply $R_2\gets R_2-2R_1$ to get $(0,0,t-6)$. Expansion down column 1 gives $\det A(t)=6-t$. Thus $t=6$ is the only singular value. At this value the original second row equals twice the first.

## Verification and Consistency Checks

At $t=6$ row 2 reduces to zero. For $t\ne6$, the lower right block has determinant $6-t\ne0$ and the first pivot is $1$.
