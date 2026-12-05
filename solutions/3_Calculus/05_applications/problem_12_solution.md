# Exercise 12. Exhibition room

## Problem Statement

Model the geometry, optimize analytically, and verify numerically and graphically.

## Theoretical Background and Concepts

Let $x$ meters be the depth perpendicular to the wall and $y$ meters the length along it. Only two lengths $x$ and one length $y$ are paid for. With both dimensions positive, increasing either dimension increases area, so a maximizer exhausts the budget.

## Detailed Step-by-Step Solution

The budget constraint is $600x+500y\le30000$. At equality $y=60-1.2x$, with geometric domain $0<x<50$ and area $A=x(60-1.2x)$ in square meters. The derivative $60-2.4x$ vanishes at $x=25$, and $A''=-2.4<0$. Equivalently $A=750-1.2(x-25)^2$ proves the global maximum. The room is $25$ m deep and $30$ m along the wall, giving $750$ square meters. Modeling required choosing the variables, identifying the three paid sides, and translating cost and geometry into constraints. Substitution and differentiation were the calculation steps.

## Verification and Consistency Checks

After the analytic solution, evaluating $A$ by computer at $x=23,24,25,26,27$ m gives $745.2,748.8,750,748.8,745.2$ square meters respectively. Also $600(25)+500(30)=30000$ PLN. The objective plot uses the closure $[0,50]$ to show limiting zero areas at degenerate endpoints. ![Objective curve with optimum](sketch-12.svg)
