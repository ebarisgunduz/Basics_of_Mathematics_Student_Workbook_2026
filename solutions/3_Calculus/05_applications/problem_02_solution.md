# Exercise 2. Maximum rectangle area

## Problem Statement

Model and maximize the area subject to perimeter forty.

## Theoretical Background and Concepts

The side sum is half the perimeter. A concave quadratic is maximized at its vertex.

## Detailed Step-by-Step Solution

For side $x$, the other is $20-x$ and $A=x(20-x)$ for $0<x<20$. Its derivative $20-2x$ changes from positive to negative at $x=10$. The optimal rectangle is $10$ by $10$, with area $100$ square units.

## Verification and Consistency Checks

$A=100-(x-10)^2$ gives a global bound attained precisely at $x=10$. Degenerate endpoint rectangles would have area zero.
