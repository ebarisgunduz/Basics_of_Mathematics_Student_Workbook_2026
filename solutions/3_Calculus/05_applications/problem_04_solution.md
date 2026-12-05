# Exercise 4. Area between curves

## Problem Statement

Find the intersections, ordering, and enclosed area.

## Theoretical Background and Concepts

Between intersections, integrate the upper function minus the lower function.

## Detailed Step-by-Step Solution

$x=x^2$ gives $x=0,1$, hence $(0,0)$ and $(1,1)$. On $[0,1]$, $x-x^2=x(1-x)\ge0$. The area is $\int_0^1(x-x^2)\,dx=[x^2/2-x^3/3]_0^1=1/6$. ![Enclosed region between the line and parabola](sketch-04.svg)

## Verification and Consistency Checks

Subtracting the area $1/3$ under the parabola from the triangle of area $1/2$ under the line gives $1/6$.
