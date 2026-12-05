# Exercise 13. A logarithm divided by x

## Problem Statement

Analyze the graph, including both ends and the maximum.

## Theoretical Background and Concepts

The quotient rule supplies the first and second derivatives, and end behavior determines asymptotes.

## Detailed Step-by-Step Solution

The domain is $(0,\infty)$. The zero is $1$, with negative values before it and positive values after it. At $0^+$ the limit is $-\infty$, giving $x=0$ as a vertical asymptote. At $+\infty$ the limit is $0^+$, giving horizontal asymptote $y=0$. Since $f'=(1-\ln x)/x^2$, it increases on $(0,e)$ and decreases on $(e,\infty)$, with maximum $(e,1/e)$. Since $f''=(2\ln x-3)/x^3$, it is concave before $e^{3/2}$ and convex after it. The inflection height is $3/(2e^{3/2})$. Domain, intercept, limits, monotonicity, maximum and curvature determine the sketch's features.

## Verification and Consistency Checks

For $0<x<e^{-1}$, $\ln x/x<-1/x$. At infinity the ratio tends to zero by l'Hôpital's rule, since $(\ln x)'/(x)'=1/x\to0$.
