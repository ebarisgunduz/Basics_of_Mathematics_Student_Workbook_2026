# Exercise 13. Three-layer composition

## Problem Statement

List the layers and differentiate.

## Theoretical Background and Concepts

Each outer derivative is evaluated at its inner input and multiplied by the derivative of that input.

## Detailed Step-by-Step Solution

The layers are $x\to x^2\to\sin(x^2)\to e^{\sin(x^2)}$. Start with the exponential derivative, then differentiate its sine argument, then the square argument. Thus $f'=2x\cos(x^2)e^{\sin(x^2)}$.

## Verification and Consistency Checks

At zero the derivative vanishes, consistent with the differentiable function being even.
