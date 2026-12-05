# Exercise 15. Shifted conic and a surface

## Problem Statement

Find the conic's canonical form and identify the surface after taking slices.

## Theoretical Background and Concepts

Complete squares for the conic and compare the horizontal and vertical traces of the surface.

## Detailed Step-by-Step Solution

First, $4(x-1)^2+9(y+2)^2=36$, so the ellipse has center $(1,-2)$ and semiaxes $3,2$ along $x,y$. The major vertices are $(-2,-2),(4,-2)$ and minor vertices are $(1,-4),(1,0)$. The focal distance is $\sqrt{3^2-2^2}=\sqrt5$, so the foci are $(1-\sqrt5,-2)$ and $(1+\sqrt5,-2)$. For the surface, at $z=c\ne0$ the ellipse has semiaxes $\lvert c\rvert/2$ along $x$ and $\lvert c\rvert$ along $y$, and at $c=0$ it is a point. At $x=0$ the traces are $y=\pm z$, and at $y=0$ they are $x=\pm z/2$. These sections identify an elliptic double cone. ![Shifted ellipse and elliptic cone sketches](sketch-15.svg)

## Verification and Consistency Checks

The ellipse vertices make exactly one squared term equal to one in the normalized equation. At height $2$, $(1,0,2)$ and $(0,2,2)$ both satisfy the cone equation and verify the scale ratio.
