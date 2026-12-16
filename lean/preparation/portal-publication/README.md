# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    The Erdős–Davies superlinear distinct-distance question in each fixed Euclidean dimension

## Original statement

    Let $D(A)$ be the number of distinct distances determined by the whole set.
    $$D(A)=\bigl|\{\lVert x-y\rVert_2:x,y\in A,\ x\ne y\}\bigr|.$$
    Each distance value is counted once, and both endpoints range over the whole set.
    
    For every fixed integer $k\ge 1$, is there a function $f_k:\mathbb{N}\to\mathbb{R}$ with $f_k(n)\to+\infty$ as $n\to\infty$ such that every point set satisfying the assumptions in that dimension has $D(A)\ge n f_k(n)$? The function may depend on the dimension.

## Source or original work

    Paul Erdős, Problems and Results on Combinatorial Number Theory (1973), printed p. 136, Section 14, item 5, equation (14.8), attributed to Erdős and R. O. Davies.

## Definitions and assumptions

    Fix an integer $k\ge 1$ and let $A$ be a finite subset of the Euclidean space $\mathbb{R}^{k}$. Write $n=|A|$. For every three pairwise distinct points $x,y,z\in A$, require $\lVert x-y\rVert_2\ne\lVert x-z\rVert_2$. Since every ordering of the triple is included, its three distances must be pairwise distinct. This also excludes equilateral triples and collinear triples in which one point is the midpoint of the other two.
