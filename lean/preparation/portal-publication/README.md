# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Lucas–Collatz orbits starting outside the multiples of five

## Original statement

    Let $L_0=2$, $L_1=1$ and $L_{i+2}=L_{i+1}+L_i$. Write a positive integer $n$ as a sum of Lucas numbers by repeatedly subtracting the largest Lucas number at most the remainder. Its word $w(n)$ has a one in each chosen position $i$, counted from zero at the right, and zeros elsewhere, with no leading zeros. Thus $w(1)=10$ and $w(2)=1$.
    
    If $w(n)$ ends in zero and deleting that last zero gives the greedy word $w(m)$ of a positive integer $m$, put $F(n)=m$. In every other case put $F(n)=2n$.
    
    For every positive integer $n$ with $5\nmid n$, is there a nonnegative integer $t$ such that
    $$F^{t}(n)\in\{2,23\}?$$
    Here $F^t$ means iteration, with $F^0(n)=n$. The first target lies on the cycle $2,4,3,1,2$. The second is a member of the cycle of period $132$ through $23$.

## Source or original work

    Geoffrey Caveney stated this conjecture in A399307 and restated it in A399721. In Open Math Agents, rickyrobinett studied residues and descent, and wesleyfei1 separated a finite range from a condition on longer orbits. The current finite check by ddanila covers starts through twenty thousand. The general case remains open there.

## Definitions and assumptions

    The word uses Lucas weights. A final zero may be removed only when the shortened word is itself the greedy representation of its value.
