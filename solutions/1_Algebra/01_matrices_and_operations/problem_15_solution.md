# Exercise 15. Associativity of Multiplication and Different Calculation Paths

## Problem Statement

Evaluate both parenthesizations and compare arithmetic counts.

## Theoretical Background and Concepts

For dense row-by-column arithmetic, multiplying an $m\times n$ matrix by an $n\times p$ matrix takes $mnp$ multiplications and $mp(n-1)$ additions. Associativity permits regrouping with the factor order fixed.

## Detailed Step-by-Step Solution

1. $AB=\begin{pmatrix}5&2\\1&4\end{pmatrix}$, so $(AB)C=\begin{pmatrix}10&5-2\\2&1-4\end{pmatrix}=\begin{pmatrix}10&3\\2&-3\end{pmatrix}$.
2. $BC=\begin{pmatrix}2&1\\4&1\\-2&-4\end{pmatrix}$, so $A(BC)=\begin{pmatrix}2+8&1+2\\4-2&1-4\end{pmatrix}=\begin{pmatrix}10&3\\2&-3\end{pmatrix}$.
3. The left grouping uses $12+8=20$ multiplications and $8+4=12$ additions. The right uses $12+12=24$ multiplications and $6+8=14$ additions. These counts include operations on zero entries.

## Verification and Consistency Checks

The separately computed entries agree. In general both groupings compute the same finite sum $\sum_{k,\ell}a_{ik}b_{k\ell}c_{\ell j}$ for each entry.
