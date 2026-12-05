# Exercise 11. An nth root

## Problem Statement

Evaluate the exponential-root sequence.

## Theoretical Background and Concepts

Factor the largest exponential inside the root so its root is a constant.

## Detailed Step-by-Step Solution

The expression is $5(1+(2/5)^n)^{1/n}$. The second factor lies between $1$ and $2^{1/n}$, which tends to one, so the limit is $5$. The dominant object is an exponential base under a root, unlike the polynomial case where one divides a quotient by a leading power.

## Verification and Consistency Checks

Squeezing gives $5\le\sqrt[n]{5^n+2^n}\le5\cdot2^{1/n}$.
