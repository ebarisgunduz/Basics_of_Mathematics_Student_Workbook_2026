# Exercise 11. Choosing methods

## Problem Statement

Name and justify the method for each integral and compute all three.

## Theoretical Background and Concepts

Recognize an inner function and its derivative for substitution, or a product simplified by differentiation for parts.

## Detailed Step-by-Step Solution

1. Substitute $u=3x$ with the factor $1/3$, giving $-\cos(3x)/3+C$. 2. Use parts with $u=\ln x$, $dv=x\,dx$, since $du=dx/x$ simplifies the remaining product. The result on $x>0$ is $(x^2/2)\ln x-\int x/2\,dx=(x^2/2)\ln x-x^2/4+C$. 3. Substitute $u=x^2+1$ because $du=2x\,dx$, giving $\frac12\int u^{-1/2}\,du=\sqrt{x^2+1}+C$.

## Verification and Consistency Checks

Differentiation gives, in the same order, $\sin(3x)$, $x\ln x+x/2-x/2=x\ln x$, and $x/\sqrt{x^2+1}$.
