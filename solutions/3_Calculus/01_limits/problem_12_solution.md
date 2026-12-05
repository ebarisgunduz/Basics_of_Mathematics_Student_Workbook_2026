# Exercise 12. Exponential limit

## Problem Statement

Compute the limit and relate it to the classical limit for $e$.

## Theoretical Background and Concepts

The continuous form $(1+u)^{1/u}\to e$ follows on both sides from the log limit.

## Detailed Step-by-Step Solution

Set $u=3x$. The expression becomes $((1+u)^{1/u})^3$. For $u$ near zero the base is positive and the log of the inner expression is $\ln(1+u)/u\to1$. Therefore the answer is $e^3$. Setting $u=1/n$ recovers the classical sequence.

## Verification and Consistency Checks

The original log is $3\ln(1+3x)/(3x)\to3$, verifying the result directly.
