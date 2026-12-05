# Exercise 5. The number e

## Problem Statement

Evaluate the classical limit and compare numerical values.

## Theoretical Background and Concepts

Take logarithms and use $\lim_{u\to0}\ln(1+u)/u=1$, which follows by the mean value theorem.

## Detailed Step-by-Step Solution

For $n=1,10,100,1000$, the values are about $2,2.593742,2.704814,2.716924$. The log equals $n\ln(1+1/n)$ and the mean value theorem puts it between $1/(1+1/n)$ and $1$. Thus the logs tend to $1$, and exponentiation gives $e\approx2.718282$.

## Verification and Consistency Checks

The computed values lie below $e$ and approach it. A finite list samples only finitely many indices, whereas the logarithmic bounds control all sufficiently large $n$.
