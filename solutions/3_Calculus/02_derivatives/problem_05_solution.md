# Exercise 5. Two layers

## Problem Statement

Identify inner and outer functions and differentiate.

## Theoretical Background and Concepts

For $g(h(x))$, multiply the outer derivative evaluated at $h(x)$ by $h'(x)$.

## Detailed Step-by-Step Solution

The inner function is $h(x)=3x^2-2x+1$, with $h'=6x-2$. The outer function is $g(u)=u^5$, with $g'=5u^4$. Thus $f'=5(3x^2-2x+1)^4(6x-2)$. The last factor captures the inner rate of change.

## Verification and Consistency Checks

At $x=1/3$ the inner derivative is zero and so is the composite derivative.
