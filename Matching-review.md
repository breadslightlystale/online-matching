# Adversarial review · Matching v0.1

**13 December 2026 · Internal AI review.** The proof survived the objections below. This assessment is part of the research project. Independent human specialist review and formal verification remain outstanding. The tests are supplementary.

## Claims examined

For a fixed edge stream let $A$ be the accepted set and $m>0$ the maximum matching size. Theorem 1 gives the largest constant $c$ such that $\mathbb E|A|\ge m/2+c$ on every input in the stated class for the given fixed bias $p$. The word “sharp” refers to this question. Corollary 2 gives the order of the correction in the competitive ratio.

## Attempts to break the proof

**Can pairs whose endpoints are covered separately spoil (4)?** Fix the maximum matching once for the whole stream. If an optimum edge arrives available, accepting it is a sufficient event for both endpoints to finish covered. A pair finishing entirely uncovered requires that this edge was available and rejected. Later acceptances can only strengthen these two inequalities. With $S$ as in the paper, $(1-p)\mathbb E B\ge p(1-p)S\ge p\mathbb E Z$. Adding $(1-p)\mathbb E Z$ proves $\mathbb E Z\le(1-p)\mathbb E(B+Z)$ without dividing by $1-p$. The outside count $U$ is nonnegative. No independence between different optimum pairs is needed.

**Can a run avoid the stopping state?** If $D=0$, each covered vertex belongs to a different optimum pair, and there are exactly $m$ such vertices at the end. Acceptance increases the count by two and coverage never shrinks. Thus for even $m$ the algorithm must have covered exactly $m-2$ vertices in distinct pairs at some prefix. The prefix can be empty. The proof conditions only on this prefix and its observed past, never on the future event $D=0$.

**Could a future edge block the disjoint partner?** On a run reaching that state, any further acceptance using an outside vertex or the free endpoint of an already touched pair makes $D=0$ impossible. Accepting one of the two untouched optimum edges also spoils it. Therefore on a hypothetical run ending with $D=0$ the only permitted future acceptance is a single cross edge between the two untouched pairs. Arbitrary interleavings pose no exception. Assigning unused coins to blocked edges in advance leaves the law unchanged.

**Are the classes independent and is the probability large enough?** After fixing the stopping history the classes involve disjoint sets of independent coins. A two-edge class has probability $p^2+(1-p)^2$ of avoiding exactly one head. Its excess over $1-p$ is $p(2p-1)\ge0$. If there are no heads, there is no cross acceptance. Otherwise the earliest cross head and its later disjoint partner force two acceptances on the putative run. A crossing of lines in the diagram is not a graph vertex.

**Does triangle-freeness really suffice?** Take any edge from each class. They share an endpoint and their two remaining endpoints form one of the optimum edges. Those three edges would make a triangle. Thus at most one class is nonempty. Only one factor of $1-p$ is needed. The four-vertex path witnesses equality and is bipartite.

**Are the constants uniform?** The tight general example has expected size $1+(1-p)^2(2p-1)$. Removing the second edge gives $1+(1-p)(2p-1)$. One edge has expected size $p$. These streams establish sharpness separately in the applicable classes for every allowed bias. At $p=1$, the even examples give no gain. For $p<1/2$, disjoint edges give arbitrarily negative gain.

## Boundaries with explicit failure cases

- **Duplicate retries.** Allowing repeated failed offers adds independent chances to accept an early obstructing edge. At $p=2/3$ the stream $ac,ac,ad,ad,ab,cd$ gives expected size $244/243$ if every copy is tried. The optimum is two. The intended rule processes only first occurrences.
- **Adaptive adversary.** Offer $ac$. If it is taken, reveal $ab,cd$. Otherwise end the stream. Then $\mathbb E |A|=p$ and $\mathbb E m=1+p$. Even the expected excess over half the realised optimum is negative for $p<1$. This adversary chooses the stream after observing a decision and is excluded.
- **Known horizon.** The price argument on page 4 needs decisions that have the same law on common prefixes. Telling the algorithm in advance how many edges will arrive can change that law. The stated rule itself ignores such information.

## Reproduction

Extract [Matching-supplement.zip](Matching-supplement.zip), check its manifest and run `sh verify.sh`. All five checks reproduced the recorded results during preparation.

| Check | Coverage | Result |
|---|---|---|
| suffix.py | All 65 possible ordered cross-edge suffixes | Largest probability of exactly one acceptance at $2/3$ is $8/9$ |
| four.py | 1,956 nonempty ordered streams, 204 triangle-free | All 15,120 polynomial residual coefficients nonnegative over the two checks |
| five.cpp | 9,864,101 ordered streams including empty | Minimum gains $1/6$ for $m=1$ and $1/27$ for $m=2$ at $p=2/3$ |
| large.py | 1,464 general streams and 258 bipartite prefix tests | Exact state distributions meet the expectation and probability bounds |
| upper.py | Even side sizes 2 through 128 | Prefix and vertex-price identities hold |

The larger cases include optimum sizes up to six. The four-vertex polynomial check verifies all biases in the interval for those streams. The five-vertex enumeration checks one bias. None of the runs settles priority or replaces the proof for arbitrary input size.

## Assessment

I found no unresolved mathematical objection within the stated hypotheses. I would welcome particular scrutiny of the stopped-history argument, of earlier work on integral edge arrivals and of the scope of the optimality statements. See [CITATIONS.md](CITATIONS.md) for the comparison to previous results.
