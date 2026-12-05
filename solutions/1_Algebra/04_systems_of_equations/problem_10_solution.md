# Exercise 10. Polynomial interpolation

## Problem Statement

Find the quadratic through the three specified points.

## Theoretical Background and Concepts

Each point imposes a linear equation in the polynomial coefficients.

## Detailed Step-by-Step Solution

The equations are $c=1$, $a+b+c=3$, and $4a+2b+c=9$. Substitute $c=1$ to get $a+b=2$ and $4a+2b=8$. Subtract twice the first from the second to get $2a=4$. Thus $a=2,b=0,c=1$ and $p(x)=2x^2+1$.

## Verification and Consistency Checks

The three values are $p(0)=1$, $p(1)=3$, and $p(2)=9$.
