# References and scope · Matching v0.1

The numbering matches page 4 of [the paper](Matching.pdf). The [source archive](Matching-source.zip) includes references.bib.

## 1. Fractional online matching

David Wajc, *Asymptotically Tight Fractional Online Matching Under Edge Arrivals*, 24 August 2026. [arXiv:2608.23350v1](https://arxiv.org/abs/2608.23350v1) · [PDF, Section 1](https://arxiv.org/pdf/2608.23350#page=1).

Wajc establishes the optimal order $1/2+\Theta(1/n)$ for the fractional problem. A fractional algorithm can put part of a unit on an arriving edge, subject to the vertex capacities. Here every outcome consists of whole edges. Turning a fractional rule into an online distribution of actual matchings would require a separate argument. The proof on pages 2–3 obtains the integral guarantee directly.

## 2. Upper bound by prefixes

Buddhima Gamlath, Michael Kapralov, Andreas Maggiori, Ola Svensson and David Wajc, *Online Matching with General Arrivals*, 60th IEEE Symposium on Foundations of Computer Science, 2019, pp. 26–37. [DOI](https://doi.org/10.1109/FOCS.2019.00011) · [arXiv:1904.08255v1](https://arxiv.org/abs/1904.08255v1) · [Theorem 2.1](https://arxiv.org/pdf/1904.08255#page=5).

The cited theorem uses a bipartite family with the parameter counting vertices on one side. In our Section 3 this parameter is $r=2\lfloor n/4\rfloor$ and $n$ counts all vertices. The upper bound is $1/2+1/(2r+2)$. Isolated vertices handle unused labels. The construction, the idea of stopping at a prefix and the price bound are credited to the authors. Section 3 restates their argument by charging the sum of the prefix sizes directly.

## What the draft contributes

The claims proposed for review are the exact worst-case additive gain of the fixed-bias rule, the triangle-free improvement, the odd-optimum case and their integral competitive consequences. The analysis treats adversarial edge order with a fixed input independent of the algorithm's coins. Vertex arrivals, random arrival order, preemption and fractional relaxations have different assumptions.

A targeted search on 13 December 2026 covered the cited papers, related edge-arrival work and searches for randomized integral matching, fixed acceptance probabilities and triangle-free bounds. We did not identify the same exact guarantees in the works examined. The search was not exhaustive. No claim to inventing the coin rule or to priority is made. Please report overlapping results with a link and theorem number through GitHub Issues.
