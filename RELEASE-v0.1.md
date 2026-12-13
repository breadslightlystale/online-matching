# Matching v0.1 · A sharp additive guarantee for randomized online matching

**13 December 2026 · Research draft for independent review**

For any fixed nonempty sequence of distinct edges of a simple unweighted graph, accept each feasible edge with an independent probability of $2/3$. The expected size of the resulting matching is at least half the offline optimum plus $1/27$. On triangle-free graphs, probability $3/4$ gives a gain of $1/8$. Both additive guarantees are attained on four vertices.

The draft gives the sharp guarantee for every fixed bias between $1/2$ and $1$. The competitive ratio has a correction of order $1/n$ above one half. The best leading coefficient across online algorithms remains open here.

## Reading and checking the release

Start with **Matching-summary.pdf** or the four-page **Matching.pdf**. **Matching-source.zip** contains both LaTeX sources, the vector figure, its generator and bibliography. **Matching-supplement.zip** contains five reproducible checks, exact expected results and a replay script. **SHA256SUMS** covers these files and the repository documentation. Both archives have their own manifests.

The referee brief and adversarial review are in the repository. Proof objections, earlier results and reproducibility reports are welcome through GitHub Issues.

ChatGPT 6.3 Astra produced the original proof and draft. Subsequent work in ChatGPT extended and reviewed the result and prepared this release. The human coordinator has not independently verified the mathematics. Specialist review is requested. Original material is offered under CC0 1.0 Universal.
