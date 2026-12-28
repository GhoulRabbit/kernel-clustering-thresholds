# Kernel clustering for variable targets and uncentered inputs

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 28 December 2026

[Paper](https://ghoulrabbit.github.io/kernel-clustering-thresholds/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/kernel-clustering-thresholds/) · [Version 2.0](https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/v1.0)

## Correction to version 1.0

Version 2.0 withdraws the running time lower bounds in Theorems 7.1, 11.1 and 12.1 of version 1.0. They relied on the Exponential Time Hypothesis (ETH), which OpenAI disproved in October 2026. The optimal exponents remain open. The fixed-accuracy algorithm and the approximation threshold for uncentered inputs remain valid. [OpenAI, The Exponential Time Hypothesis is False (25 October 2026)](https://github.com/openai/math/tree/0364b3e06d1c3b91010358658966a9ae79491f15/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026)

OpenAI 已于 2026 年 10 月推翻指数时间假设。第二版撤回第一版定理 7.1、11.1、12.1 中依赖该假设的运行时间下界。最优指数仍是开放问题。固定精度算法和非中心化输入的最优近似阈值保留。

We answer the fixed-accuracy part of Khot and Naor’s Question 1 on kernel clustering for arbitrary target size. For Question 3 we give the sharp threshold on uncentered inputs for every fixed target of positive diameter.

## Assignments and approximation thresholds

Can kernel clustering produce a near-optimal rounding for every target size, and how does the threshold change without centering?

Khot and Naor asked both questions in §1.1 of Sharp kernel clustering algorithms and their associated Grothendieck inequalities. A clustering assigns one of k labels to each of n indices. The input A and target B are positive semidefinite matrices. Assume the Gram vectors of B have positive diameter. Let R(B) be the radius of their smallest enclosing ball and C(B) the Gaussian partition optimum.

Theorem 1.1 answers the fixed-accuracy part of Question 1 for arbitrary target size. Suppose A has zero row sums and both matrices are rational. The deterministic algorithm returns an assignment worth at least C(B)/((1+ε)R(B)²) times the true optimum. It also estimates C(B) to relative error ε. Its running time is L^O(1) k^O(1/ε²), where L is the input bit length. For every fixed ε this is polynomial in n and k.

For Question 3, Theorem 8.1 gives a Gaussian formula for the sharp approximation threshold β(B) on uncentered inputs for every fixed target of positive diameter. For every fixed η > 0 a deterministic polynomial-time algorithm achieves β(B) − η. Achieving β(B) + η when it is at most 1 is NP-hard even on rational orthogonal projections by Theorem 10.6. The threshold is computable for rational targets. Proposition 13.3 exhibits a strict drop with three labels.

Theorem 7.1 proves that approximating C(B) to relative error c/k is NP-hard for an absolute c > 0. The same holds for the optimum C_d(B) in any fixed Gaussian dimension d ≥ 3. Theorem 11.2 gives NP-hardness at relative error b/k² for an absolute b > 0 even when C(B) = C₂(B) and every maximizing partition is planar up to rotation and null sets.

Let U(A) be the maximum of ∑ᵢⱼ aᵢⱼ ⟨xᵢ, xⱼ⟩ over unit vectors x₁, …, xₙ. The assignment algorithm for centered inputs achieves the stronger semidefinite programming (SDP) guarantee C(B)U(A)/(1+ε).

Theorems 11.3 and 12.2 give an equivalence for each of two tasks. A deterministic efficient polynomial-time approximation scheme (EPTAS) exists if and only if FPT = W[1], both for relative estimation of C(B) and for returning an assignment meeting the SDP guarantee. The parameter is ⌈1/ε⌉. For the assignment task this remains true even for centered rational orthogonal projections of order k² and rank O(1/ε) with constant diagonal.

Corollary 12.3 shows that a deterministic algorithm for the SDP guarantee running in time polynomial in L and 1/ε would imply NP = coNP = ZPP. For the guarantee in Theorem 1.1 measured only against the true optimum, whether an EPTAS implies FPT = W[1] remains open.

OpenAI proved the Gaussian propeller conjecture in Question 2. For small correlations of either sign we control two partitions relative to a common labeled propeller without equal-mass constraints.

## 目标规模可变与输入无中心化约束的核聚类

Khot 和 Naor 在第 1.1 节问，核聚类的目标规模 k 随输入规模 n 增长时，怎样求出具体赋值？放开中心化条件，最优近似阈值又是多少？定理 1.1 解答第 1 问中任意固定精度的部分。对有理半正定输入和正直径的有理半正定目标，若输入各行和为零，确定性算法在 L^O(1) k^O(1/ε²) 时间内返回价值至少为真实最优值 C(B)/((1+ε)R(B)²) 倍的赋值。L 为输入比特长度，C(B) 为高斯分割常数，R(B) 为目标向量的最小包围球半径。定理 8.1 解答第 3 问，对每个固定的正直径半正定目标给出非中心化输入的最优近似阈值 β(B)。有理目标的阈值可计算，有理正交投影上也有匹配的 NP 困难性。三个标签就能使阈值严格下降。定理 7.1 与 11.2 证明，对 C(B) 或固定高斯维数 d ≥ 3 的 C_d(B)，相对误差 c/k 的估值已为 NP 难。在 C(B) = C₂(B) 且所有最优分割均可化为平面分割时，相对误差 b/k² 的估值也为 NP 难。这里 c、b 均为绝对正常数。令 U(A) 表示单位向量半定规划的最优值。定理 11.3、12.2 证明，以 ⌈1/ε⌉ 为参数，对 C(B) 相对估值，或在中心化输入上返回达到半定规划保证 C(B)U(A)/(1+ε) 的实际赋值，各自存在确定性高效多项式时间近似方案（EPTAS）当且仅当 FPT = W[1]。赋值结论即使限于 k² 阶、常对角、秩 O(1/ε) 的有理中心化正交投影也成立。推论 12.3 证明，达到这项半定规划保证的确定性全多项式算法会推出 NP = coNP = ZPP。若仅要求相对于真实最优值的保证，EPTAS 是否推出 FPT = W[1] 仍待解。第 2 问的螺旋桨猜想已由 OpenAI 证明，本稿讨论小正负相关下双分割的稳定性。

## Original problem and related results

- [Khot and Naor, §1.1, Questions 1 and 3, pp. 5–6](https://arxiv.org/pdf/0906.4816v1#page=5)
- [Question 3 and the centering hypothesis](https://arxiv.org/pdf/0906.4816v1#page=6)
- [Khot and Naor, earlier kernel clustering bounds](https://arxiv.org/abs/0807.4626)
- [OpenAI, The Unique Games Theorem](https://github.com/openai/math/blob/main/preprints/The-Unique-Games-Theorem-September-23-2026/paper.pdf)
- [OpenAI, the Gaussian propeller bound in every dimension](https://github.com/openai/math/tree/main/preprints/The-Gaussian-Propeller-Bound-in-Every-Dimension-September-24-2026)
- [Kang, stability at zero correlation](https://doi.org/10.5281/zenodo.23274166)
- [clareLab, R0432–R0434](https://github.com/clareLab/math/tree/7890d0f63e91930938f377f50528187300080231dd3cb346c02ad2a809572fdf/batches/B0172/B0172)
- [Dinur, The PCP theorem by gap amplification](https://doi.org/10.1145/1236457.1236459)
- [Chen, Laekhanukit and Zheng, Theorem 1.1](https://arxiv.org/pdf/2612.22155v1#page=2)

## Verification

The paper contains the proofs. This version has no Lean formalization.

Compile [paper.tex](paper.tex) with XeLaTeX until the references stabilize. Use Times New Roman and TeX Gyre Termes Math.

## Citation

Zirun Nie. Kernel clustering for variable targets and uncentered inputs. Preprint, version 2.0, 28 December 2026. https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/v2.0

First posted 28 December 2026 at 07:15:19 UTC. [First public commit](https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/5eeee22c7be7d0f130b4f90b73ecb53c1c982726)

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
