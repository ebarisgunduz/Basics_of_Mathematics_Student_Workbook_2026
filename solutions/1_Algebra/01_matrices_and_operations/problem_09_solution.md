# Exercise 9. Composing Transformations

## Problem Statement

Compute $RSx$ and $SRx$ and explain the geometric difference.

## Theoretical Background and Concepts

Composition acts right to left. Here $S(u,v)=(2u,v)$ and $R(u,v)=(-v,u)$.

## Detailed Step-by-Step Solution

Scaling first gives $Sx=(2,2)^T$, then $RSx=(-2,2)^T$. Rotating first gives $Rx=(-2,1)^T$, then $SRx=(-4,1)^T$.
Scaling before rotation doubles the component that becomes vertical. Scaling after rotation doubles the new horizontal component.

## Verification and Consistency Checks

Direct products give $RS=\begin{pmatrix}0&-1\\2&0\end{pmatrix}$ and $SR=\begin{pmatrix}0&-2\\1&0\end{pmatrix}$. Applying them to $(1,2)^T$ gives the same respective vectors.
