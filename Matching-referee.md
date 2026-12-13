# Referee brief · Matching v0.1

Please read the [four-page paper](Matching.pdf) before the project review. The [source archive](Matching-source.zip) includes both manuscripts and the figure. The proof is intended to stand alone.

## Model

A simple unweighted graph arrives one edge at a time. The adversary fixes the stream independently of all tosses. The algorithm accepts or rejects irrevocably on arrival. The stopping time of the stream is unknown to the algorithm. Every run gives an integral matching. The claims concern the expectation over the algorithm's own coins, with the input fixed.

## Questions to prioritise

1. **Page 2, equations (3)–(4).** Account for vertices outside the chosen maximum matching and pairs whose endpoints become covered by different edges. Does the implication for $\mathbb E Z$ use any independence that is absent? Check the endpoints $p=1/2$ and $p=1$.
2. **Page 2, the stopping history.** For even $m$, is every run ending with $D=0$ forced through the stated prefix? Can the history be identified without examining future coins? Include the case $m=2$ and runs never visiting this state.
3. **Pages 2–3, cross edges.** Try arbitrary interleavings of earlier pairs, outside vertices and the four remaining endpoints. Check why conditioning only on the stopped history suffices. Verify the probability bound even if a cross edge would later be blocked. Does forbidding triangles eliminate an entire class?
4. **Page 3, sharpness.** Derive both gains from the example streams and verify optimality within the family of fixed independent biases. Check the one-edge odd case separately. State whether any example would establish optimality over a larger family.
5. **Page 4, ratio.** Reconstruct the upper bound from the cited prefix example, including the different meanings of the size parameter. Confirm the assumptions under which the algorithm has the same distribution on a prefix if the input stops there.
6. **Prior work.** Identify earlier integral results giving these guarantees under the same model. A reference showing that the fixed-bias rule was previously used would also be useful.

## Requested report

Give separate verdicts for the general bound, triangle-free bound, odd case, sharpness and competitive-ratio statements. Identify the first unsupported step in any disputed claim. Include the graph, arrival order and exact expected size if you find a counterexample. Please distinguish a mathematical objection from an exposition issue or an earlier result. State any parts left unchecked.
