# The Riemann Hypothesis as a Correction-to-Scaling Spectrum: SU(2) Wilson-Loop Clocks and the Zeros of ζ(s)

**Roger Cooperman** ([ORCID 0009-0009-5011-2135](https://orcid.org/0009-0009-5011-2135)) and
**A.E. Petrunina V.V.** ([ORCID 0009-0002-4595-736X](https://orcid.org/0009-0002-4595-736X))
XISOSIS Institutional Research Paper, Vienna, 18 December 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25417478.svg)](https://doi.org/10.5281/zenodo.25417478)
[![alphaXiv](https://img.shields.io/badge/alphaXiv-2612.riemann--hypothesis--wilson--loop--clocks-b31b1b.svg)](https://www.alphaxiv.org/abs/2612.riemann-hypothesis-wilson-loop-clocks)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

- **GitHub:** https://github.com/teknoquants/The-Riemann-Hypothesis-as-a-Correction-to-Scaling-Spectrum
- **DOI:** https://doi.org/10.5281/zenodo.25417478
- **alphaXiv:** https://www.alphaxiv.org/abs/2612.riemann-hypothesis-wilson-loop-clocks

## Abstract

From Quantum Mechanics to Prime Counting: SU(2) Wilson Loops and the Riemann Hypothesis built an explicit lattice of SU(2) Wilson loops whose averaged traces give a prime count Ḡ∞(x) that tracks Chebyshev's ψ(x) to within O(log x). Here we normalize it into an arithmetic clock c_arith(x) = Ḡ∞(x)/x and read it in the language of the renormalization group used for spatial blocking in The Physical Clock under Spatial Blocking in SU(N) Lattice Yang–Mills. Under the two structural rules of the model, the clock has zero drift, c_arith(x) → 1, unconditionally, by the prime number theorem. Its deviation from unit speed is governed by an exact correction-to-scaling spectrum {ρ − 1}, one exponent for each non-trivial zero ρ of ζ(s), whose imaginary parts produce log-periodic oscillations. The Riemann hypothesis is exactly the statement that every exponent has real part −½, so that the clock converges at the optimal square-root rate; a Lean 4 bridge theorem records this equivalence. With holonomies drawn from the Wilson measure at coupling β, the clock runs at speed I₂(2β)/I₁(2β) while its exponents and RH criterion stay universal; at β = 0 (the Sato–Tate law) it stops.

## Main results

| Result | Statement | Status |
|---|---|---|
| Theorem 1.3 | Correction-to-scaling expansion of the clock, exponents {ρ − 1}, explicit remainder | Proved |
| Corollaries 1.4–1.5 | Square-root clock convergence ⟺ RH | Proved |
| Theorem 1.6 | Coupling universality: speed I₂(2β)/I₁(2β), universal exponents, Sato–Tate limit | Proved; checked numerically |
| Proposition 1.8 | Exact centre-vortex defect ψ − Ḡ∞ = P(4) log x + O(1); Lemma 3 constant optimal | Proved; checked numerically |
| Appendix A | Lean 4 bridge theorems | Written for Lean 4.36.0; compilation against Mathlib pending |

## Contents

| Path | Description |
|---|---|
| `The-Riemann-Hypothesis-as-a-Correction-to-Scaling-Spectrum.pdf` | The white paper |
| `tex/Master.tex` | Master file (inputs the four parts below) |
| `tex/P15.tex` | Front page, Parts I–III |
| `tex/PA.tex` | Part IV (bibliography) and Appendix A (Lean 4 code) |
| `tex/PB.tex` | Appendix B |
| `tex/PL.tex` | Repository, citation and licence section |
| `LICENSE` | MIT License |
| `CITATION.cff` | Citation metadata |

## Building the PDF

Requires XeLaTeX and the fonts Caladea, Carlito and DejaVu Sans Mono.

```bash
cd tex
xelatex Master.tex
xelatex Master.tex
xelatex Master.tex
```

## How to cite

R. Cooperman and A.E. Petrunina V.V., *The Riemann Hypothesis as a Correction-to-Scaling Spectrum: SU(2) Wilson-Loop Clocks and the Zeros of ζ(s)*, XISOSIS Institutional Research Paper, Vienna, 18 December 2026. DOI: [10.5281/zenodo.25417478](https://doi.org/10.5281/zenodo.25417478). alphaXiv: https://www.alphaxiv.org/abs/2612.riemann-hypothesis-wilson-loop-clocks. Repository: https://github.com/teknoquants/The-Riemann-Hypothesis-as-a-Correction-to-Scaling-Spectrum.

```bibtex
@techreport{CoopermanPetrunina2026CorrectionToScaling,
  author      = {Cooperman, Roger and {Petrunina V.V.}, A.E.},
  title       = {The Riemann Hypothesis as a Correction-to-Scaling Spectrum:
                 SU(2) Wilson-Loop Clocks and the Zeros of zeta(s)},
  institution = {XISOSIS},
  address     = {Vienna},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.25417478},
  note        = {alphaXiv: https://www.alphaxiv.org/abs/2612.riemann-hypothesis-wilson-loop-clocks},
  url         = {https://github.com/teknoquants/The-Riemann-Hypothesis-as-a-Correction-to-Scaling-Spectrum}
}
```

## Related papers

- R. Cooperman and A.E. Petrunina V.V., *From Quantum Mechanics to Prime Counting: SU(2) Wilson Loops and the Riemann Hypothesis*, DOI [10.5281/zenodo.25175854](https://doi.org/10.5281/zenodo.25175854)
- R. Cooperman and A.E. Petrunina V.V., *The Physical Clock under Spatial Blocking in SU(N) Lattice Yang–Mills*, DOI [10.5281/zenodo.24446069](https://doi.org/10.5281/zenodo.24446069), [publications](https://www.iqclock.eu/publications.html)

## Licence

Released under the [MIT License](LICENSE). Copyright (c) 2026 Roger Cooperman and A.E. Petrunina V.V.
