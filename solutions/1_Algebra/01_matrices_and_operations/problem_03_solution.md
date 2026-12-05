# Exercise 3. When Can Matrices Be Multiplied?

## Problem Statement

Determine which of the eight listed products exist and give their sizes.

## Theoretical Background and Concepts

A product $(m\times n)(p\times q)$ exists when $n=p$ and has size $m\times q$.

## Detailed Step-by-Step Solution

| Product | Inner dimensions | Result |
| --- | --- | --- |
| $AB$ | $3=3$ | $2\times4$ |
| $BA$ | $4\ne2$ | Undefined |
| $BC$ | $4=4$ | $3\times2$ |
| $CB$ | $2\ne3$ | Undefined |
| $AC$ | $3\ne4$ | Undefined |
| $CA$ | $2=2$ | $4\times3$ |
| $AD$ | $3\ne2$ | Undefined |
| $DA$ | $2=2$ | $2\times3$ |

## Verification and Consistency Checks

Each defined product has one output row per row of its left factor and one output column per column of its right factor.
