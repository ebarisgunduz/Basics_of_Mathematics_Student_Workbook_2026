# Exercise 15. Comparing two solution methods

## Problem Statement

Solve the same system by inversion and elimination, then compare the work.

## Theoretical Background and Concepts

Inversion computes a matrix that can be reused. Elimination with a single right-hand side directly reduces that system.

## Detailed Step-by-Step Solution

Inverse method: compute determinant $5$, form the adjugate, and multiply by $b$ with the factor $1/5$. This yields $\frac15(21-8,-7+16)^T=(13/5,9/5)^T$. Elimination: subtract half of equation 1 from equation 2, giving $(5/2)y=9/2$, then solve for $y=9/5$ and back-substitute to obtain $x=13/5$. Both descriptions have three essential stages under this count. Elimination is simpler here because one elimination and two scalar solves suffice, with no inverse construction or matrix-vector product.

## Verification and Consistency Checks

$2(13/5)+9/5=7$ and $13/5+3(9/5)=8$.
