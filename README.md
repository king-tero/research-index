# Research Index — Combinatorics, Extremal Graph Theory & Formal Verification

**Author:** Bernardo Quintero · **ORCID:** [`0009-0001-4667-150X`](https://orcid.org/0009-0001-4667-150X) · **GitHub:** [`@king-tero`](https://github.com/king-tero)

This repository indexes my public preprints and accompanying formal verification packages. Each paper is maintained in its own self-contained repository (LaTeX source, deterministic PDF, Lean 4 formalization and/or reproducible verification scripts, `SHA256SUMS`, and GitHub Actions CI), archived with a permanent Zenodo DOI and independently verified on certXiv and Hexagon.

**19 published preprints** · **19/19 Zenodo DOIs** · **15/19 Lean 4 `TCB-0` verified** · **certXiv mean score: 81.5/100** (range 71–88) · **6 on Hexagon**

## Hypergraph Extremal Problems (Apex Hypergraphs & Loose Triangles)

| Paper | Summary | Zenodo DOI | certXiv | Hexagon |
|---|---|---|---|---|
| [**Extremal numbers for the loose triangle with few apices**](https://github.com/king-tero/loose-triangle-few-apices) | Exact Turán exponents Θ(n<sup>4</sup>) (2 apices), Θ(n<sup>9/2</sup>) (3 apices), and uniform Θ(t<sup>1/3</sup> n<sup>14/3</sup>) for t ≥ 7; Lean 4. | [`zenodo.25527910`](https://doi.org/10.5281/zenodo.25527910) | [`2612.00163`](https://certxiv.org/abs/certxiv:2612.00163)<br>`TCB-0` · **88/100** | — |
| [**A counterexample to Lee's conjecture on apex hypergraphs**](https://github.com/king-tero/lee-apex-counterexample) | Disproves Lee's conjecture on apex hypergraphs via a 5-uniform loose-triangle counterexample; Lean 4. | [`zenodo.25505126`](https://doi.org/10.5281/zenodo.25505126) | [`2612.00159`](https://certxiv.org/abs/certxiv:2612.00159)<br>`TCB-0` · **86/100** | [`2612.05742`](https://hexagonmath.org/2612.05742) |

## Extremal Graph Theory: Zarankiewicz, Theta Graphs & Pseudorandom Ramsey

| Paper | Summary | Zenodo DOI | certXiv | Hexagon |
|---|---|---|---|---|
| [**A linear error term for asymmetric extremal numbers of even subdivisions**](https://github.com/king-tero/even-subdivisions-linear-error) | Removes the log m error factor in asymmetric extremal bounds for even subdivisions (Jiang–Longbrake §6.1, new range L ≥ 4) and extends to apex hypergraph incidence graphs. | [`zenodo.25543574`](https://doi.org/10.5281/zenodo.25543574) | [`2612.00174`](https://certxiv.org/abs/certxiv:2612.00174)<br>`TCB-3` | — |
| [**Fourteen directions for graphs of girth at least five**](https://github.com/king-tero/fourteen-directions-girth-five) | Erdős Problem #573: 14-direction construction over F<sub>169</sub> giving limsup ≥ 1.00117115… for ex(n,{C<sub>3</sub>,C<sub>4</sub>})/z(n,C<sub>4</sub>), plus prime-field optimality via double Pollard; 40 Lean 4 theorems. | [`zenodo.25542343`](https://doi.org/10.5281/zenodo.25542343) | [`2612.00170`](https://certxiv.org/abs/certxiv:2612.00170)<br>`TCB-0` · **83/100** | — |
| [**Spectral bounds for algebraic graphs and rational Ramsey exponents with two forbidden colours**](https://github.com/king-tero/rational-ramsey-exponents-two-colours) | Realises every rational exponent γ > 1 in mixed and diagonal Ramsey problems with two forbidden colours via spectral algebraic graphs. | [`zenodo.25534540`](https://doi.org/10.5281/zenodo.25534540) | [`2612.00167`](https://certxiv.org/abs/certxiv:2612.00167)<br>`TCB-2` · **79/100** | — |
| [**The dependence on the number of paths in even theta graphs**](https://github.com/king-tero/even-theta-path-dependence) | v2: Tight Θ(√t n<sup>1+1/ℓ</sup>) path-number order for every fixed even length ℓ ≥ 4 (A<sub>ℓ</sub> log n ≤ t ≤ n<sup>2/(ℓ(ℓ−1))</sup>); Lemma 16 in Lean 4. | [`zenodo.25539100`](https://doi.org/10.5281/zenodo.25539100) | [`2612.00162`](https://certxiv.org/abs/certxiv:2612.00162)<br>`TCB-0` · **83/100** | — |
| [**Turán and multicolour Ramsey bounds for suspensions of even cycles**](https://github.com/king-tero/even-cycle-suspension-ramsey) | Sharp Turán and multicolour Ramsey orders for suspensions of C<sub>6</sub> and C<sub>10</sub> in every fixed uniformity r ≥ 3; Lean 4. | [`zenodo.25501829`](https://doi.org/10.5281/zenodo.25501829) | [`2612.00150`](https://certxiv.org/abs/certxiv:2612.00150)<br>`TCB-0` · **81/100** | [`2612.05600`](https://hexagonmath.org/2612.05600) |
| [**Improving the leading constant in the Zarankiewicz problem**](https://github.com/king-tero/zarankiewicz-leading-constant) | Improves the leading constant in the Zarankiewicz problem for K<sub>s,t</sub>; Lean 4. | [`zenodo.25502447`](https://doi.org/10.5281/zenodo.25502447) | [`2612.00152`](https://certxiv.org/abs/certxiv:2612.00152)<br>`TCB-0` · **81/100** | [`2612.05743`](https://hexagonmath.org/2612.05743) |
| [**Smaller exponential thresholds for Zarankiewicz, Turán and multicolour Ramsey numbers**](https://github.com/king-tero/exponential-zarankiewicz-thresholds) | Smaller exponential thresholds for Zarankiewicz, Turán, and multicolour Ramsey numbers; Lean 4. | [`zenodo.25502630`](https://doi.org/10.5281/zenodo.25502630) | [`2612.00154`](https://certxiv.org/abs/certxiv:2612.00154)<br>`TCB-0` · **81/100** | [`2612.05745`](https://hexagonmath.org/2612.05745) |
| [**Counting independent sets in pseudorandom graphs and multicolour Ramsey numbers**](https://github.com/king-tero/pseudorandom-independent-sets-ramsey) | Independent-set counting in pseudorandom graphs with applications to multicolour Ramsey numbers; Lean 4. | [`zenodo.25502548`](https://doi.org/10.5281/zenodo.25502548) | [`2612.00153`](https://certxiv.org/abs/certxiv:2612.00153)<br>`TCB-0` · **74/100** | [`2612.05744`](https://hexagonmath.org/2612.05744) |

## Algebraic Graph Constructions (Lazebnik–Ustimenko & Terlep–Williford)

| Paper | Summary | Zenodo DOI | certXiv | Hexagon |
|---|---|---|---|---|
| [**A periodic lower bound and exact girths for the ternary Lazebnik–Ustimenko graphs**](https://github.com/king-tero/ternary-girth-obstructions) | Period-48 rigidity lower bound β(k) for D(k,3), search-free G(52)=60, exact girths for 2 ≤ k ≤ 179 (sharp on 84–179), and Theorem 13 reduction; 523 Lean 4 theorems. | [`zenodo.25539441`](https://doi.org/10.5281/zenodo.25539441) | [`2612.00168`](https://certxiv.org/abs/certxiv:2612.00168)<br>`TCB-0` · **85/100** | — |
| [**A square-root bound for the girth of the ternary Lazebnik–Ustimenko graphs**](https://github.com/king-tero/ternary-lazebnik-ustimenko-girth) | Quantitative O(√k) girth excess and explicit O(k<sup>2/3</sup>) bound for D(k,3), bounded gaps, and substitution obstruction; 221 Lean 4 theorems. | [`zenodo.25533461`](https://doi.org/10.5281/zenodo.25533461) | [`2612.00164`](https://certxiv.org/abs/certxiv:2612.00164)<br>`TCB-0` · **85/100** | — |
| [**Automorphisms of the Lazebnik–Ustimenko graphs**](https://github.com/king-tero/lazebnik-ustimenko-automorphism) | Determines part-exchanging and full automorphism groups of D(k,q) and CD(k,q) (Lazebnik–Wang Problem 44); 146 Lean 4 theorems for even q. | [`zenodo.25534441`](https://doi.org/10.5281/zenodo.25534441) | [`2612.00165`](https://certxiv.org/abs/certxiv:2612.00165)<br>`TCB-0` · **80/100** | — |
| [**Fourteen-cycles in the Terlep–Williford graphs**](https://github.com/king-tero/terlep-williford-fourteen-cycles) | Excludes 14-cycles, determines girth, 12-cycle counts, and exact component counts in Terlep–Williford graphs; Lean 4. | [`zenodo.25506082`](https://doi.org/10.5281/zenodo.25506082) | [`2612.00151`](https://certxiv.org/abs/certxiv:2612.00151)<br>`TCB-0` · **86/100** | [`2612.05741`](https://hexagonmath.org/2612.05741) |
| [**Diameters and eigenvalues of the Lazebnik–Ustimenko graphs**](https://github.com/king-tero/lazebnik-ustimenko-diameters-eigenvalues) | Resolves diameter and spectral problems (Lazebnik–Wang Conjectures 71–72) for D(k,q); 120 Lean 4 theorems. | [`zenodo.25526619`](https://doi.org/10.5281/zenodo.25526619) | [`2612.00161`](https://certxiv.org/abs/certxiv:2612.00161)<br>`TCB-0` · **83/100** | — |

## Finite Geometry, Structural Graph Theory & Grid Colorings

| Paper | Summary | Zenodo DOI | certXiv | Hexagon |
|---|---|---|---|---|
| [**Maximum four-general sets in PG(5,4) and six-point exchanges**](https://github.com/king-tero/pg54-four-general-classification) | Classifies all maximal 21-point 4-general sets in PG(5,4) (equivalently [21,15,5]<sub>4</sub> codes) into 2 classes, intersection counts, and 6-point exchanges. | [`zenodo.25534489`](https://doi.org/10.5281/zenodo.25534489) | [`2612.00166`](https://certxiv.org/abs/certxiv:2612.00166)<br>`TCB-2` · **80/100** | — |
| [**Resolution of the Girth-Eight Conjecture and Nonexistence of Efficient Dominating Sets at Girth Seven for Well-ve-Covered Graphs**](https://github.com/king-tero/well-ve-covered-girth) | Resolves the girth-8 conjecture and proves nonexistence of efficient dominating sets at girth 7 for well-ve-covered graphs; Lean 4. | [`zenodo.25372806`](https://doi.org/10.5281/zenodo.25372806) | [`2612.00157`](https://certxiv.org/abs/certxiv:2612.00157)<br>`TCB-0` · **84/100** | — |
| [**Regular K<sub>3</sub>-irregular graphs with fewer triangles than edges, and a 9-regular example of order 22**](https://github.com/king-tero/regular-k3-irregular-graphs) | Regular K<sub>3</sub>-irregular graphs with fewer triangles than edges and an explicit 9-regular example on 22 vertices. | [`zenodo.25502748`](https://doi.org/10.5281/zenodo.25502748) | [`2612.00155`](https://certxiv.org/abs/certxiv:2612.00155)<br>`TCB-2` · **77/100** | — |
| [**Algebraic, Extremal, and Asymptotic Results on Box-Free 2-Colorings of Grids**](https://github.com/king-tero/box-free-grid-colorings) | Algebraic, extremal, and asymptotic bounds on box-free 2-colorings of grids; Lean 4. | [`zenodo.25372812`](https://doi.org/10.5281/zenodo.25372812) | [`2612.00156`](https://certxiv.org/abs/certxiv:2612.00156)<br>`TCB-0` · **71/100** | — |

## Verification & Attribution Notes

- **Independent Lean 4 kernel checks (`TCB-0`):** Every Lean-backed repository pins its toolchain and Mathlib revision, checks axioms via `#print axioms` against the standard trio (`propext`, `Classical.choice`, `Quot.sound`), and replays cleanly in CI and certXiv's isolated sandbox.
- **AI assistance disclosure:** These manuscripts and formalizations were developed in an AI-assisted mathematical research and formalization workflow; full methodological disclosures and formal scope notes appear in each paper and repository.
- **License:** Code, verification artifacts, and documentation in these repositories are released under the [Apache License 2.0](LICENSE) unless stated otherwise inside an individual repository.

*Index generated from structured release metadata on 2026-12-22.*
