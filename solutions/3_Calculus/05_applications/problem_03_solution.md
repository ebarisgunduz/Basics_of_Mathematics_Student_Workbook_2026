# Exercise 3. Open box

## Problem Statement

Model the volume and find the optimal cut size.

## Theoretical Background and Concepts

The height is the cut size and each base dimension decreases by twice that size.

## Detailed Step-by-Step Solution

$V=x(30-2x)(40-2x)$ cubic centimeters for $0<x<15$ cm. Then $V'=1200-280x+12x^2$. The roots are $(35\pm5\sqrt{13})/3$. Only $x=(35-5\sqrt{13})/3\approx5.6574$ cm is feasible. The derivative is positive before that root and negative after it up to fifteen, so this gives the greatest volume.

## Verification and Consistency Checks

The volume tends to zero at both endpoints, and the feasible critical point satisfies $V''=-280+24x=-40\sqrt{13}<0$.
