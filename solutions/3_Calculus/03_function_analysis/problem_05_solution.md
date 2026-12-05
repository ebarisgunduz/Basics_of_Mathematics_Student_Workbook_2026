# Exercise 5. Exponential maximum

## Problem Statement

Find the monotonicity, extrema, and right-end behavior.

## Theoretical Background and Concepts

A product derivative provides the sign. Exponential growth dominates polynomial growth as $x\to+\infty$.

## Detailed Step-by-Step Solution

$f'=e^{-x}(1-x)$, so $f$ increases to $x=1$ and decreases thereafter. The global maximum is $f(1)=1/e$. There is no minimum since $xe^{-x}\to-\infty$ as $x\to-\infty$. On the right $x/e^x\to0$, so the positive branch descends toward $y=0$ from above.

## Verification and Consistency Checks

At $x=0$ the derivative is positive and at $x=2$ it is negative. For large positive $x$, $e^x\ge x^2/2$ bounds $x/e^x$ by $2/x$.
