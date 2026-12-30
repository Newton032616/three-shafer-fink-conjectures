# Three Shafer–Fink Conjectures of Xu, Sun and Chen

**Identical** · 30 December 2026 · Mathematical preprint

**[Read in English (PDF)](./Three-Shafer-Fink-Conjectures.pdf)** · **[阅读中文版（PDF）](./Three-Shafer-Fink-Conjectures-zh.pdf)**

[English LaTeX source](./Three-Shafer-Fink-Conjectures.tex) · [中文 LaTeX 源文件](./Three-Shafer-Fink-Conjectures-zh.tex) · [Guide to the proof](#guide-to-the-proof) · [中文摘要](#中文摘要) · [Build instructions](#build-instructions)

> **AI Use Disclosure**  
> ChatGPT (OpenAI) was used for literature searches, mathematical reasoning, proof generation and manuscript preparation. The manuscript has not been peer reviewed.

## Abstract

How far can a local approximation predict a global inequality? Xu, Sun and Chen matched the Maclaurin series of three inverse functions through degree seven. They conjectured that one approximation stays below its target and the other two stay above theirs throughout the proposed intervals.

This preprint proves [Conjectures 1–3 of Xu, Sun and Chen](https://doi.org/10.2298/AADM250324010X) by establishing strict monotonicity of the three approximation ratios. Both inequalities with a finite right endpoint remain strict there.

## Main results

Write $x_\ast=\sqrt{105/109}$. The three approximations are

$$
\begin{aligned}
R_{\mathrm s}(x)&=\frac{1459x}{864+595(1-\frac{1741}{1785}x^2)^{1459/3482}},\\
R_{\mathrm t}(x)&=\frac{53x}{18+35(1+\frac{109}{105}x^2)^{53/109}},\\
R_{\mathrm h}(x)&=\frac{53x}{18+35(1-\frac{109}{105}x^2)^{53/109}}.
\end{aligned}
$$

Each ratio tends to $1$ as $x\to0^+$. The direction of monotonicity therefore determines the inequality.

| Inequality | Interval | Behavior of the approximation divided by the target |
| --- | --- | --- |
| $R_{\mathrm s}(x)<\arcsin x$ | $(0,1]$ | Strictly decreasing |
| $\arctan x<R_{\mathrm t}(x)$ | $(0,\infty)$ | Strictly increasing |
| $\operatorname{arctanh}x<R_{\mathrm h}(x)$ | $(0,x_\ast]$ | Strictly increasing |

**Sharp bounds.** The first ratio attains its minimum at $1$, and the third attains its maximum at $x_\ast$. The second ratio takes every value in $(1,\infty)$. In particular, the approximation to $\arctan x$ has no finite uniform upper bound relative to $\arctan x$ on the positive half-line.

## Guide to the proof

The derivative ratios for the inverse tangent and inverse hyperbolic tangent reduce to the same function on opposite sides of $1$. This leaves two polynomials, each with only seven nonzero terms. In both cases the local approximation forces a triple root at $1$. Descartes' rule of signs then leaves room for at most one further positive root.

| Step | English source | 中文源文件 |
| --- | --- | --- |
| Approximations and main theorem | [Theorem 1](./Three-Shafer-Fink-Conjectures.tex#L57-L78) | [定理 1](./Three-Shafer-Fink-Conjectures-zh.tex#L70-L90) |
| Reduction to two derivative ratios | [Section 2](./Three-Shafer-Fink-Conjectures.tex#L86-L132) | [第 2 节](./Three-Shafer-Fink-Conjectures-zh.tex#L98-L143) |
| Contact at zero and the triple root | [Lemma 2](./Three-Shafer-Fink-Conjectures.tex#L136-L181) | [引理 2](./Three-Shafer-Fink-Conjectures-zh.tex#L147-L188) |
| Coefficient signs and positive roots | [Lemma 3](./Three-Shafer-Fink-Conjectures.tex#L183-L236) | [引理 3](./Three-Shafer-Fink-Conjectures-zh.tex#L190-L237) |
| Monotonicity and endpoint arguments | [Proof of Theorem 1](./Three-Shafer-Fink-Conjectures.tex#L240-L264) | [定理 1 的证明](./Three-Shafer-Fink-Conjectures-zh.tex#L241-L263) |
| Exact ranges and sharp constants | [Corollary 4](./Three-Shafer-Fink-Conjectures.tex#L266-L291) | [推论 4](./Three-Shafer-Fink-Conjectures-zh.tex#L265-L287) |

## 中文摘要

**Xu、Sun 和 Chen 的三个 Shafer–Fink 型猜想**

Xu、Sun 和 Chen 为反正弦、反正切和反双曲正切函数构造了三个近似式。它们在原点处的麦克劳林展开与相应函数直到七次项都相同。这种局部近似能否给出在整个区间上都成立的单侧估计？

本文证明，反正弦的近似式与原函数之比在 $(0,1]$ 上严格递减，反正切和反双曲正切对应的比值则分别在 $(0,\infty)$ 和 $(0,\sqrt{105/109}]$ 上严格递增。三个比值在原点处的右极限均为 $1$，由此得到原论文猜想 1 至 3 中的全部不等式。两个有限右端点处的严格不等式也成立。

证明的关键在于从原点附近的误差展开确定两个七项多项式在 $1$ 处各有一个三重根，再利用笛卡尔符号法则限制其余正根的个数。三个比值的精确值域还给出了相应的最优乘法界。

> **人工智能使用声明**  
> 本研究使用 ChatGPT（OpenAI）进行文献检索、数学推理、证明生成及论文撰写。本文尚未经过同行评议。

## Original conjectures

Shun-Wei Xu, Jun-Ling Sun and Chao-Ping Chen, [New Shafer–Fink type inequalities for inverse trigonometric, inverse hyperbolic and arc lemniscate functions](https://doi.org/10.2298/AADM250324010X), *Applicable Analysis and Discrete Mathematics* **20** (2026), 81–102. See Conjectures 1, 2 and 3, equations (23), (27) and (35).

## Build instructions

Both sources include their bibliographies. Run **pdfLaTeX** for the English manuscript and **XeLaTeX** for the Chinese manuscript, twice each to resolve references. For Chinese typesetting, use XeLaTeX with xeCJK and Fandol fonts, or install Noto Serif CJK SC.

英文版使用 **pdfLaTeX**，中文版使用 **XeLaTeX**。在 Overleaf 中分别选定主文档和编译器。两份源文件均已内嵌参考文献，无需另行运行 BibTeX。

~~~sh
pdflatex Three-Shafer-Fink-Conjectures.tex
pdflatex Three-Shafer-Fink-Conjectures.tex

xelatex Three-Shafer-Fink-Conjectures-zh.tex
xelatex Three-Shafer-Fink-Conjectures-zh.tex
~~~

## Corrections

Reports of proof gaps, related publications and discrepancies between the two versions are welcome. Please include the theorem, equation or source line in your issue.
