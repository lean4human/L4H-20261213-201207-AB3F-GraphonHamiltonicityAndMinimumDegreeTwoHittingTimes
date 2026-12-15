# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Coincidence of Hamiltonicity and minimum-degree-two hitting times in graphon random graphs

## Original statement

    Let $W$ be a fixed graphon satisfying the three Hamiltonian-graphon conditions in the assumptions. In the $W$-random graph process, write $\tau_{\mathrm{Ham}}(W)$ for the first appearance of a Hamilton cycle and $\tau_2(W)$ for the first time the minimum degree is at least two. Is
    $$\lim_{n\to\infty}\Pr\!\bigl(\tau_{\mathrm{Ham}}(W)=\tau_2(W)\bigr)=1?$$

## Source or original work

    Constanza Gacitúa Fuentes, Marcos Kiwi, and Matías Pavez-Signé. Graphon hitting times: connectivity and minimum degree. Preprint, 24 November 2026, version one. Section Five, page thirty, Conjecture Five point Two, with the three Hamiltonian-graphon conditions on page twenty-nine.

## Definitions and assumptions

    A graphon is a symmetric Lebesgue-measurable function $W\colon[0,1]^2\to[0,1]$. Write $\lambda$ for Lebesgue measure, $d_W(x)=\int_0^1 W(x,y)\,dy$, and $g_W(t)=\lambda\{x\in[0,1]\mid d_W(x)\le t\}$. Call $W$ connected if for every measurable $A\subseteq[0,1]$ with $0<\lambda(A)<1$, the integral of $W$ over $A\times([0,1]\setminus A)$ is positive.
    
    Sample $n$ independent uniform types $X_1,\ldots,X_n$ from $[0,1]$. Conditional on the types, include each unordered pair $\{i,j\}$ of distinct vertices independently with probability $W(X_i,X_j)$, obtaining the host $G(n,W)$. Conditional on the host, order its edges uniformly at random. Let $G_k$ contain the first $k$ edges of this order for $0\le k\le |E(G(n,W))|$. The hitting time of a property is its first such index, with value $+\infty$ when the property is never reached.
    
    The three conditions are that $W$ is connected, that $\lim_{t\downarrow0}g_W(t)/t=0$, and that there are no $a\in(0,\tfrac12]$ and disjoint measurable $A,B\subseteq[0,1]$ with $\lambda(A)=a$ and $\lambda(B)=1-2a$ such that $W=0$ almost everywhere on $A\times(A\cup B)$.

## Source attribution

Authors: Constanza Gacitúa Fuentes, Marcos Kiwi, Matías Pavez-Signé

Location: Section Five, page thirty, Conjecture Five point Two, with the three Hamiltonian-graphon conditions on page twenty-nine.

The authors formulate the first-hitting-time conjecture. Garbe, Hladký, and Piga characterize when the final sampled graph is asymptotically almost surely Hamiltonian, as cited in Section Five.

Previous manuscript commit: `5f5dc01b6376d7cf21e4c1ac180bb7b0dc34a626`

## 中文题面

设固定图核 $W$ 满足假设中给出的三条哈密顿图核条件。在 $W$ 随机图过程中，记哈密顿圈首次出现的时间为 $\tau_{\mathrm{Ham}}(W)$，记最小度首次至少为二的时间为 $\tau_2(W)$。是否有
$$\lim_{n\to\infty}\Pr\!\bigl(\tau_{\mathrm{Ham}}(W)=\tau_2(W)\bigr)=1?$$
