# Exercise 14. Systems and determinants

## Problem Statement

Classify uniqueness for all $b$ and give both requested exceptional examples.

## Theoretical Background and Concepts

Invertibility gives uniqueness for every right-hand side. Dependent rows require the same right-hand-side relation.

## Detailed Step-by-Step Solution

$\det A=4-2k$, so exactly $k\ne2$ gives uniqueness for all $b$. At $k=2$ the second row doubles the first. For $b=(1,2)^T$ every $(1-2s,s)^T$ is a solution. For $b=(1,3)^T$ there is no solution.

## Verification and Consistency Checks

Substituting the family gives $(1,2)^T$ for every real $s$. For the inconsistent case, subtract twice equation 1 from equation 2 to get $0=1$.
