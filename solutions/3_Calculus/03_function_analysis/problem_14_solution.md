# Exercise 14. Reconstructing from a derivative

## Problem Statement

Infer shape, then verify the specified example.

## Theoretical Background and Concepts

The sign of the known derivative determines monotonicity. The derivative leaves the additive constant free.

## Detailed Step-by-Step Solution

The derivative $(x-1)(x+2)$ has signs $+,-,+$ across $-2,1$. Thus the function increases on $(-\infty,-2)$ and $(1,\infty)$ and decreases on $(-2,1)$, with maximum at $x=-2$ and minimum at $x=1$, both local. Differentiating $g$ gives $x^2+x-2=(x-1)(x+2)$. Its extrema are $(-2,10/3)$ and $(1,-7/6)$. All such functions are vertical translates of $g$. ![One graph with the prescribed derivative](sketch-14.svg)

## Verification and Consistency Checks

For test points $-3,0,2$, the derivative has values $4,-2,4$, confirming the rise–fall–rise sketch.
