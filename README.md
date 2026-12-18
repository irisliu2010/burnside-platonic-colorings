# Painting the Platonic Solids: Counting Under Rotational Symmetry

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![Slides PDF](https://img.shields.io/badge/Slides-PDF-blue.svg)](slides/burnside-platonic-colorings.pdf)

> **Expository Mathematics Presentation (SUMaC 2026):** Slides and summary notes from an individual expository talk on group actions, the Orbit–Stabilizer Theorem, and Burnside's Lemma (Cauchy–Frobenius Lemma) applied to face colorings of the five Platonic solids.

## Problem & Motivation

If each of the 6 faces of a cube is painted one of two colors, there are $2^6 = 64$ labeled colorings on paper. Under 3D rotations, however, many of these represent the same physical cube. Direct casework by hand yields **10** distinct 2-colored cubes, but case analysis breaks down quickly as the number of colors or faces grows—for 3 colors on a cube there are $3^6 = 729$ labeled colorings, and for 2 colors on an icosahedron there are $2^{20} = 1{,}048{,}576$.

Reframing the question as counting **orbits** of a finite group action—where the rotational symmetry group $G$ acts on the set $X$ of all labeled colorings—replaces ad-hoc casework with a uniform algebraic formula via Burnside's Lemma.

## Main Results (Face Colorings of the Platonic Solids)

For any Platonic solid with rotational symmetry group $G$, a rotation $g \in G$ fixes a coloring if and only if every face in each cycle of $g$ receives the same color. If $g$ decomposes the faces into $c(g)$ cycles, then $|\text{Fix}(g)| = n^{c(g)}$ for $n$ available colors, and:

$$|X / G| = \frac{1}{|G|} \sum_{g \in G} n^{c(g)}$$

| Solid | Faces | $\|G\|$ | Face-Coloring Formula ($n$ colors) | $n = 2$ | $n = 3$ |
|---|---:|---:|---|---:|---:|
| Tetrahedron | 4 | 12 | $\frac{1}{12}(n^4 + 11n^2)$ | 5 | 15 |
| Cube | 6 | 24 | $\frac{1}{24}(n^6 + 3n^4 + 12n^3 + 8n^2)$ | 10 | 57 |
| Octahedron | 8 | 24 | $\frac{1}{24}(n^8 + 17n^4 + 6n^2)$ | 23 | 333 |
| Dodecahedron | 12 | 60 | $\frac{1}{60}(n^{12} + 15n^6 + 44n^4)$ | 96 | 9,099 |
| Icosahedron | 20 | 60 | $\frac{1}{60}(n^{20} + 15n^{10} + 20n^8 + 24n^4)$ | 17,824 | 58,130,055 |

For the cube ($|G| = 24$), the five conjugacy classes of rotations give:
- 1 identity ($c = 6$), 6 face-axis $90^\circ/270^\circ$ turns ($c = 3$), 3 face-axis $180^\circ$ turns ($c = 4$), 8 vertex-axis $120^\circ/240^\circ$ turns ($c = 2$), and 6 edge-axis $180^\circ$ turns ($c = 3$).
- At $n = 2$: $(64 + 48 + 48 + 32 + 48) / 24 = 240 / 24 = 10$, matching the direct hand count ($1 + 1 + 2 + 2 + 2 + 1 + 1 = 10$).

## Proof Roadmap

```mermaid
flowchart LR
    A["Group Action<br/>G acts on coloring set X"] --> B["Define Orb(x), Stab(x), Fix(g)<br/>Stab(x) ⊆ G vs. Fix(g) ⊆ X"]
    B --> C["Orbit-Stabilizer Theorem<br/>|Orb(x)| · |Stab(x)| = |G|"]
    C --> D["Double-Count S = {(g, x) : g·x = x}<br/>Σ|Fix(g)| = Σ|Stab(x)|"]
    D --> E["Group by Orbits<br/>Each orbit O contributes |O|·(1/|O|) = 1"]
    E --> F["Burnside's Lemma<br/>#orbits = (1/|G|) Σ|Fix(g)|"]
```

The talk also highlights two structural consequences:
- **Computing $|G|$ in one line:** Letting $G$ act on the faces instead of the colorings gives $|G| = |\text{Faces}| \times |\text{Stab}(\text{face})|$ directly (e.g., cube $6 \times 4 = 24$, tetrahedron $4 \times 3 = 12$, dodecahedron $12 \times 5 = 60$).
- **Same group, different action:** The cube and octahedron share the same 24-element rotation group ($S_4$), yet yield different counts ($10$ vs. $23$ at $n = 2$) because the group acts on 6 faces versus 8 faces.

## Repository Structure & Reading Guide

If you have 2–3 minutes, open **`slides/burnside-platonic-colorings.pdf`**:
- **Slides 1–6:** Problem setup, hand-counting the 10 two-colored cubes, and why casework fails at $n = 3$.
- **Slides 7–11:** Orbit, stabilizer, fixed set, Orbit–Stabilizer Theorem, and the double-counting proof of Burnside's Lemma.
- **Slides 12–14:** Cycle decomposition of cube rotations and the unified table for all five Platonic solids.
- **Slide 15:** Extension to $n$-bead $k$-color necklaces ($\frac{1}{n}\sum_{d \mid n} \varphi(d)k^{n/d}$) and historical attribution to Cauchy and Frobenius.

```text
.
├── README.md
├── LICENSE
└── slides/
    ├── burnside-platonic-colorings.pdf     # Exported presentation slides (16 slides)
    └── burnside-platonic-colorings.pptx    # Original slide deck
```

## Context & Contribution

This presentation was prepared and delivered independently by **Iris Liu** at the **Stanford University Mathematics Camp (SUMaC) 2026**. It is an expository mathematical talk synthesizing classical group-theoretic counting results rather than an original theorem.

## Limitations & Open Questions

1. **Rotations Only (No Reflections):** The formulas above count colorings up to proper rotations ($|G| = 24$ for the cube). Including mirror reflections doubles the symmetry group to $48$ elements (the full octahedral group) and merges chiral pairs (enantiomorphic colorings).
2. **Total Counts vs. Color-Inventory Counts:** Burnside's Lemma counts total orbits for $n$ available colors, but does not directly answer how many distinct colorings use an exact multiset of colors (e.g., 2 red, 2 blue, 2 green faces). Extending to **Pólya's Enumeration Theorem** using the cycle index polynomial resolves this.
3. **Duality & Alternative Actions:** Acting with the cube's 24 rotations on its 8 vertices gives 23 distinct 2-colorings—identical to face-colorings of the octahedron by polyhedral duality. Extending the same table to edge colorings or to Archimedean solids (where the face action is no longer transitive) is a natural next step.

## References

- Burnside, W. (1897). *Theory of Groups of Finite Order*. Cambridge University Press. (Historically preceded by Cauchy, 1845, and Frobenius, 1887.)
- Neumann, P. M. (1979). A lemma that is not Burnside's. *The Mathematical Scientist*, 4(2), 133–141.

## License

Slides and notes are released under [CC-BY-4.0](LICENSE).
