# Proofs and Extensions of Three Shafer–Fink Type Conjectures

**三个 Shafer–Fink 型猜想的证明及推广**

Identical · v1.0 · 1 January 2027 · Mathematical preprint

| Language | Manuscript | LaTeX source |
| --- | --- | --- |
| 中文 | [阅读论文（PDF）](./Three-Shafer-Fink-Conjectures-zh.pdf) | [中文源文件](./Three-Shafer-Fink-Conjectures-zh.tex) |
| English | [Read the paper (PDF)](./Three-Shafer-Fink-Conjectures.pdf) | [English source](./Three-Shafer-Fink-Conjectures.tex) |

## Main result

We prove [Conjectures 1–3 of Xu, Sun and Chen](https://doi.org/10.2298/AADM250324010X) as special cases of a monotonicity theorem for the ratio of an approximant to a binomial integral. Put

$$
F_{p,\sigma}(x)=\int_0^x(1+\sigma t^2)^{-p}\,dt,\qquad
R_{p,\sigma}(x)=\frac{(1+b_p)x}{b_p+(1+\sigma c_px^2)^{d_p}}.
$$

The condition $R_{p,\sigma}(x)-F_{p,\sigma}(x)=O(x^9)$ at the origin determines the three parameters in the ranges below.

| Range of $p$ | $\sigma$ | Interval | $R_{p,\sigma}/F_{p,\sigma}$ |
| --- | --- | --- | --- |
| $0<p<27/43$ | $-1$ | $(0,1]$ | Strictly decreasing |
| $19/20\le p<39/31$ | $+1$ | $(0,\infty)$ | Strictly increasing |
| $19/20\le p<39/31$ | $-1$ | $(0,1/\sqrt{c_p}]$ | Strictly increasing |

These ranges are sufficient. We do not claim that they are optimal. The ratios tend to one at the origin. The cases $(p,\sigma)=(1/2,-1),(1,1),(1,-1)$ give a lower bound for the inverse sine and upper bounds for the inverse tangent and inverse hyperbolic tangent, respectively.

## 中文摘要

本文证明 Xu、Sun 和 Chen 关于反正弦、反正切和反双曲正切函数的三个猜想，并将其推广至一类二项积分。证明利用原点处的九阶误差，确定一个广义多项式在 $u=1$ 处的零点重数，再由 Descartes 符号法则估计其正零点个数。由此得到三个近似式与原函数之比的精确值域，并确定有限区间上使一致相对误差最小的常数因子。

中文版定理 1.1 给出一般结论，第 2 节推导参数，第 3、4 节证明单调性。三个猜想的证明见第 5 节，一致相对误差的估计见第 6 节。中英文稿的章节编号有所不同。

## AI use disclosure · 人工智能使用声明

ChatGPT (OpenAI) was used for literature searches, mathematical reasoning, proof generation and manuscript preparation. The manuscript has not been peer reviewed.

本文使用 ChatGPT（OpenAI）进行文献检索、数学推理、证明生成及论文撰写。本文尚未经过同行评议。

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
