# Exercise 9. Minimal cylinder material

## Problem Statement

Use fixed volume to minimize the area of a closed cylinder.

## Theoretical Background and Concepts

The surface consists of two disks and a lateral surface. Eliminate height using the volume constraint.

## Detailed Step-by-Step Solution

For $r,h>0$, $\pi r^2h=V$, so $h=V/(\pi r^2)$. The area is $S(r)=2\pi r^2+2V/r$. The derivative is $4\pi r-2V/r^2$ and vanishes at $r^3=V/(2\pi)$. Substitution gives $h=2r$, meaning the height equals the diameter.

## Verification and Consistency Checks

$S''(r)=4\pi+4V/r^3>0$ for every $r>0$. Also $S(r)$ diverges at zero and infinity, so this is the unique global minimum.
