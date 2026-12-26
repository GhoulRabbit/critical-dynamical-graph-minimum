# The minimum of the largest component in the critical dynamical Erdős–Rényi graph

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 26 December 2026

[Paper](paper.pdf) · [Source](paper.tex) · [Checksums](SHA256SUMS)

We answer Roberts and Şengül’s fourth question. At edge density 1/n and refresh rate one, the minimum largest component over [0,1] is asymptotic in probability to 1.520178… (n/log n)^(2/3).

The minimum question remained open in [the work on the maximum](https://arxiv.org/abs/2612.07606). Our proof uses a weighted graph exploration and a sharp lower-tail estimate.

## Verification

Compile paper.tex with XeLaTeX until the references stabilize. The fonts are Times New Roman and TeX Gyre Termes Math. The paper gives mathematical proofs. This version does not include a Lean formalization.

## Problem and version links

[Roberts and Şengül, Section 1.1, fourth question after Theorem 1.1](https://arxiv.org/pdf/1610.06000#page=2) · [Paper page](https://ghoulrabbit.github.io/critical-dynamical-graph-minimum/) · [Version 1.0](https://github.com/GhoulRabbit/critical-dynamical-graph-minimum/tree/v1.0) · [Citation](CITATION.cff)

How small does the largest component of a critical dynamical Erdős–Rényi graph become over one unit of time? The limit holds throughout the critical window with an explicit rate-dependent constant for edge refresh rates n^γ, γ > −1/3. We obtain the sharp static lower tail throughout 1 ≪ k ≪ n^(2/3), the occupation exponent and the level-set spectrum of the pointwise lower limit for independent processes across a prescribed sequence of sizes.

临界动态随机图的最大分量在一段时间内最小会降到多少？边概率 1/n、刷新率 1 时，单位时间内最小值除以 (n/log n)^(2/3) 依概率收敛到 1.520178…，并给出一般刷新速率、静态小偏差与逐点下极限的维数谱。

Zirun Nie. The minimum of the largest component in the critical dynamical Erdős–Rényi graph. Preprint, version 1.0, 26 December 2026. https://github.com/GhoulRabbit/critical-dynamical-graph-minimum/tree/v1.0
