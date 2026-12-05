# Exercise 13. Accumulated area

## Problem Statement

Find $F$, differentiate, and interpret the derivative.

## Theoretical Background and Concepts

The fundamental theorem of calculus relates the local accumulation rate to the integrand's height.

## Detailed Step-by-Step Solution

$F(x)=[t^3/3+t]_0^x=x^3/3+x$, so $F'(x)=x^2+1$, the original integrand evaluated at $x$. Over a short increment $h$, the added signed area is approximately the local height times $h$. Dividing by $h$ yields the height in the limit.

## Verification and Consistency Checks

The difference quotient is $x^2+1+xh+h^2/3$, tending to $x^2+1$ for either sign of $h$.
