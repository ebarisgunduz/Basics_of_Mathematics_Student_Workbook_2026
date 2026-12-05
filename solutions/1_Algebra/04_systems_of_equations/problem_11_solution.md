# Exercise 11. Parameter in three equations

## Problem Statement

Analyze the solution count for every $t$.

## Theoretical Background and Concepts

Eliminate before dividing by parameter-dependent pivots and check where those pivots vanish.

## Detailed Step-by-Step Solution

Subtract equation 1 from equations 2 and 3, giving $(t-1)y=1$ and $(t-1)z=2$. For $t\ne1$, the unique solution is $(1-3/(t-1),1/(t-1),2/(t-1))$. At $t=1$, elimination gives $0=1$ and $0=2$, so no solution exists.

## Verification and Consistency Checks

The proposed values satisfy $x+y+z=1$. Adding $(t-1)y$ and $(t-1)z$ to this sum separately gives $2$ and $3$, as required.
