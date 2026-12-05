# Exercise 11. When Do Matrices Commute?

## Problem Statement

Find every $B$ that commutes with the given $A$.

## Theoretical Background and Concepts

Two matrices are equal exactly when all corresponding entries are equal.

## Detailed Step-by-Step Solution

$AB=\begin{pmatrix}a+c&b+d\\c&d\end{pmatrix}$ and $BA=\begin{pmatrix}a&a+b\\c&c+d\end{pmatrix}$.
Comparing the upper-left entries gives $c=0$, and comparing the upper-right entries gives $d=a$. The bottom row imposes no further restriction. Thus $B=\begin{pmatrix}a&b\\0&a\end{pmatrix}$ for arbitrary $a,b$.

## Verification and Consistency Checks

Substitution gives $AB=BA=\begin{pmatrix}a&a+b\\0&a\end{pmatrix}$, so the conditions are sufficient as well as necessary.
