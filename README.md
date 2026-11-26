# The Li–Guo Laplacian square-tail inequality

[Research note (PDF)](paper/manuscript.pdf) · [LaTeX source](paper/manuscript.tex) · [中文说明](README.zh-CN.md)

Li and Guo proposed a bound on the sum of $(\mu-2)^2$ over Laplacian eigenvalues $\mu>2$. For connected graphs with an edge, the bound holds exactly outside the cycles of length $4r+1$, $r\geq1$. This proves the connected version of Conjecture 1.1 in their 2025 paper. For graphs of maximum degree two, an explicit sum over odd cycle components decides the disconnected case. [Original paper](https://doi.org/10.2298/FIL2513551L) · [Earlier correction by Kerem Özdemir](https://keremozdemir.de/discoveries/)

## Results

| Statement | Scope |
| --- | --- |
| Laplacian square-tail inequality | All finite simple graphs of maximum degree at least three. The note gives an exact criterion at maximum degree two. |
| Signless Laplacian square-tail inequality | All finite simple graphs of maximum degree at least four. |
| Companion inequality for the sum of the largest Laplacian eigenvalues | All connected simple graphs with an edge except the five-cycle, the previously reported counterexample. |

The proof uses a random matching to transfer a fractional-coloring spectral bound to the signed edge matrix. When Edmonds's matching polytope rules out uniform edge inclusion probabilities, the offending odd vertex set is dense enough for a trace estimate to pay for separating its edges.

## Research status

This is a public research draft dated November 26, 2026. Lean verification and external peer review have not been completed. The note gives the literature comparison and makes no priority claim. OpenAI Codex assisted with literature discovery, developed the proof in response to the research prompt, and drafted the note.

Build the self-contained source from the repository root with `tectonic paper/manuscript.tex`.
