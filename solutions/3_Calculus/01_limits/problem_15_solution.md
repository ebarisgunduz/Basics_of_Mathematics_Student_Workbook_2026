# Exercise 15. Observation and proof

## Problem Statement

Sample one sequence and one function, sketch them, and compare with proofs.

## Theoretical Background and Concepts

Finite samples illustrate a limit. An algebraic limit controls every sufficiently close input or large index.

## Detailed Step-by-Step Solution

Choose $(2/3)^n$, with $n=1,3,6,10,20$ giving about $0.666667,0.296296,0.087791,0.017342,0.000301$. For $(x^2-4x+3)/(x-3)$, paired left and right samples at $x=2.9,3.1$ give $1.9,2.1$, at $2.99,3.01$ give $1.99,2.01$, and at $2.999,3.001$ give $1.999,2.001$. The function sketch is a line with a hole at $(3,2)$. ![Sampled sequence and function](sketch-15.svg)

## Verification and Consistency Checks

The first proof uses geometric decay and the second uses equality to $x-1$ off the hole. Finite observed values and sketches leave other inputs unchecked, so they cannot prove existence of a limit.
