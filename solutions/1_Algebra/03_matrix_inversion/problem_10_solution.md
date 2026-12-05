# Exercise 10. Diagonal inverse

## Problem Statement

Classify $D,E$ and invert the invertible one.

## Theoretical Background and Concepts

For a diagonal matrix each coordinate scales independently, so each diagonal entry must be nonzero.

## Detailed Step-by-Step Solution

$D$ is invertible with $D^{-1}=\operatorname{diag}(1/2,-1/3,1/5)$. $E$ has a zero diagonal entry and sends $(0,1,0)^T$ to zero, so it is singular.

## Verification and Consistency Checks

$DD^{-1}=\operatorname{diag}(2/2,(-3)(-1/3),5/5)=I_3$.
