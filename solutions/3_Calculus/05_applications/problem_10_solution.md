# Exercise 10. Cable route

## Problem Statement

Model and minimize the underwater-plus-land installation cost.

## Theoretical Background and Concepts

The underwater length follows from the Pythagorean theorem. The land distance is measured along the far bank.

## Detailed Step-by-Step Solution

Let $x$ be signed distance in meters along the far bank from the point opposite $A$ toward $B$, and let $k>0$ be the land cost per meter. The full model is $C(x)=k(2\sqrt{10000+x^2}+\lvert500-x\rvert)$ for real $x$. A landing point $x<0$ costs more than $x=0$, and one beyond $500$ costs more than $x=500$, so minimize on $[0,500]$. Inside, $C'/k=2x/\sqrt{10000+x^2}-1$. It vanishes at $x=100/\sqrt3\approx57.74$ m. Thus install about $115.47$ m underwater and $442.26$ m on land, at cost $k(500+100\sqrt3)$.

## Verification and Consistency Checks

On $[0,500]$, $C''/k=20000/(10000+x^2)^{3/2}>0$, and the derivative changes from negative to positive at the stated interior point. This and the exclusion of exterior points prove global optimality.
