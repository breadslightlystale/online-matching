# A sharp additive guarantee for randomized online matching

**AI-generated research draft for independent review · Matching v0.1 · 13 December 2026**

**Can randomised integral online matching beat half the offline optimum under adversarial edge arrivals?**

Theorem 1 gives a sharp additive gain for a fixed-bias acceptance rule against an oblivious adversary. For a nonzero offline optimum m, the expected matching size is at least m/2 + 1/27 on simple graphs with acceptance probability 2/3, or m/2 + 1/8 on triangle-free graphs with probability 3/4. The limiting competitive ratio remains one half.

**Full proof text** · [Matching.tex](Matching.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/online-matching/main/Matching.tex))

[Versioned release](https://github.com/breadslightlystale/online-matching/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper · 4 pages](Matching.pdf) · [One-page summary](Matching-summary.pdf) · [LaTeX and BibTeX](Matching-source.zip) · [Reproducible checks](Matching-supplement.zip)

[Referee brief](Matching-referee.md) · [Adversarial review](Matching-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.1.md)

An edge arrives. If both endpoints are free, take it with probability $p$ using a fresh coin. Otherwise skip it. How much more than half the offline optimum can this simple rule guarantee in expectation?

The algorithm must return an actual matching. An adversary fixes the edge sequence before the algorithm tosses any coins. The graph is simple, undirected and unweighted. Decisions are immediate and irrevocable. The rule needs no advance knowledge of the graph size or optimum. Process only the first occurrence of each edge.

## Main result

Write $m>0$ for the offline maximum matching size, $n$ for the vertex count and $A$ for the output. Theorem 1 gives the following **sharp uniform additive guarantees** for $1/2\le p\le 1$.

| Input class | Guaranteed gain above $m/2$ | Best fixed bias for this gain | Expected size at that bias |
|---|---|---|---|
| All simple graphs | $(2p-1)(1-p)^2$ | $2/3$ | At least $m/2+1/27$ |
| Triangle-free graphs, including bipartite graphs | $(2p-1)(1-p)$ | $3/4$ | At least $m/2+1/8$ |

For odd $m$ the sharp gain is $p-1/2$ in both classes. The competitive ratio $\mathbb E[\lvert A\rvert]/m$ is at least $1/2+2/(27n)$ for the first choice and $1/2+1/(4n)$ for the second in its stated class.

The $1/n$ correction has optimal order by [Gamlath et al., Theorem 2.1](https://arxiv.org/pdf/1904.08255#page=5). [Wajc](https://arxiv.org/abs/2608.23350) gives the corresponding order for fractional matching. The exact leading coefficient over all online algorithms remains open here. The limiting ratio is still one half.

## Why four vertices matter

Reveal $ac,ad,ab,cd$ in order. The offline optimum takes $ab$ and $cd$. Accept either of the first two edges and the algorithm finishes with just one. Skip both and it gets two independent chances to accept the final two edges. At $p=2/3$ its expectation is exactly $28/27$. Removing $ad$ gives the sharp triangle-free example.

The proof for arbitrary graphs also comes down to four vertices. It stops when only two pairs of a fixed maximum matching remain untouched and each earlier pair has exactly one covered endpoint. The possible edges between those last pairs split into two classes. Without triangles, only one class can occur.

## Independent review

Start with the [referee brief](Matching-referee.md) and the [paper](Matching.pdf). The critical steps are the conditioning on pages 2–3 and the claim that other interleaved edges cannot invalidate the argument. The [project review](Matching-review.md) records failure cases outside the hypotheses and the limits of the computational evidence.

For corrections, earlier work and reproduction reports, use this repository's **Issues** tab. Please identify the version, page and first disputed step. Include the edge order for a counterexample or the command and software versions for a failed check.

## Reproduce the checks

Extract [Matching-supplement.zip](Matching-supplement.zip) and run these commands in the extracted folder. Use Python 3.10 or later and a C++17 compiler. Python uses only the standard library.

~~~sh
sha256sum -c SHA256SUMS
sh verify.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. The [source archive](Matching-source.zip) includes a build script for both PDFs. The [top-level manifest](SHA256SUMS) covers every other file in this directory. Each inner archive has its own manifest.

## Research and review

ChatGPT 6.3 Astra produced the original proof and draft. Further work in ChatGPT extended the argument to a range of fixed biases and to triangle-free graphs, checked the proofs and prepared this release. The human coordinator organised the work without independently verifying the mathematics.

The review and tests were AI-assisted. Independent specialist review is invited. No formal verification or priority is claimed. This independent project is not an OpenAI publication. Model names imply no endorsement.

## Reuse

The original paper, summary, figure, documentation, code and verification data are dedicated to the public domain under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Third-party work, dependencies and fonts retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
