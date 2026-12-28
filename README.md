# Kernel clustering for variable targets and uncentered inputs

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 28 December 2026

[Paper](https://ghoulrabbit.github.io/kernel-clustering-thresholds/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/kernel-clustering-thresholds/) · [Version 1.0](https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/v1.0)

We answer Khot and Naor’s Questions 1 and 3 on kernel clustering. We give deterministic assignments for variable target size and the approximation threshold for uncentered inputs.

## The approximation guarantee and its computational cost

Can kernel clustering produce a near-optimal rounding for every target size, and how does the threshold change without centering?

Khot and Naor asked both questions in §1.1 of Sharp kernel clustering algorithms and their associated Grothendieck inequalities. The input A and target B are positive semidefinite matrices of orders n and k. A clustering assigns one of the k labels to each of the n indices. Write R(B) for the radius of the smallest ball containing the Gram vectors of B and C(B) for the Gaussian partition optimum. Assume the target has positive diameter.

Question 1 concerns centered inputs, whose row sums vanish. Theorem 1.1 gives a deterministic algorithm for rational data. It returns an assignment worth at least C(B)/((1+ε)R(B)²) times the optimum and estimates C(B) to relative error ε. Its running time is L^O(1) k^O(1/ε²), with L the input bit length. Thus every fixed accuracy allows polynomial time in both n and k.

Under the Exponential Time Hypothesis, Theorem 11.1 rules out polynomial dependence on 1/ε for the assignment itself, even for rational orthogonal projections with n = k². In the fixed Gaussian dimension problem with C_d(B), the sharp power of 1/ε in the exponent, up to logarithmic factors, is 1/2 for d = 2 and 1 for d ≥ 3. In unrestricted dimension the powers 1 and 2 remain apart.

For Question 3, Theorem 8.1 gives a Gaussian formula β(B) for the optimal fraction of the maximum on uncentered inputs. For every fixed target and every fixed η > 0, deterministic polynomial time achieves β(B) − η. Achieving β(B) + η when it is at most 1 is NP-hard, even on rational orthogonal projections by Theorem 10.6. The threshold is computable for rational targets. Proposition 13.3 gives a strict drop for three Gram vectors (−1,−4/5), (1,−4/5), (0,6/5), with 200/(123π) ≤ β(B) < C(B)/R(B)² = 128/(75π).

OpenAI proved the Gaussian propeller conjecture in Question 2. Building on prior stability results, Theorem 1.3 controls two partitions relative to a common labeled propeller for small correlations of either sign, without equal-mass constraints.

## 目标规模可变与输入无中心化约束的核聚类

Khot 和 Naor 在第 1.1 节问，核聚类的目标规模 k 随输入规模 n 增长时，怎样高效求出具体赋值？放开输入的中心化条件，最优近似阈值又是多少？对有理半正定输入和正直径的有理半正定目标，若输入各行和为零，定理 1.1 给出确定性算法，在 L^O(1) k^O(1/ε²) 时间内返回价值至少为最优值 C(B)/((1+ε)R(B)²) 倍的赋值，同时以相对误差 ε 估计高斯分割常数 C(B)。L 是输入比特长度，R(B) 是目标向量的最小包围球半径。在指数时间假设下，即使 n = k² 且输入为有理正交投影，赋值算法对 1/ε 的依赖也无法同时做到多项式。固定高斯维数 d 并采用 C_d(B) 时，忽略对数因子，运行时间指数中 1/ε 的最优幂在 d = 2 时为 1/2，在 d ≥ 3 时为 1。对无中心化约束的输入和任一固定的正直径半正定目标，定理 8.1 给出最优近似比例 β(B) 的高斯变分公式。有理目标的阈值可计算，定理 10.6 在有理正交投影上给出匹配的 NP 困难性。命题 13.3 用三个标签就使最优比例严格下降。第 2 问的螺旋桨猜想已由 OpenAI 证明。定理 1.3 给出小正相关和小负相关下两个分割相对于同一带标号螺旋桨分割的稳定性。

## Problem and related results

- [Khot and Naor, §1.1, Questions 1 and 3, pp. 5–6](https://arxiv.org/pdf/0906.4816v1#page=5)
- [Question 3 and the centering hypothesis](https://arxiv.org/pdf/0906.4816v1#page=6)
- [Khot and Naor, earlier kernel clustering bounds](https://arxiv.org/abs/0807.4626)
- [OpenAI, The Unique Games Theorem](https://github.com/openai/math/blob/main/preprints/The-Unique-Games-Theorem-September-23-2026/paper.pdf)
- [OpenAI, the Gaussian propeller bound in every dimension](https://github.com/openai/math/tree/main/preprints/The-Gaussian-Propeller-Bound-in-Every-Dimension-September-24-2026)
- [Kang, stability at zero correlation](https://doi.org/10.5281/zenodo.23274166)
- [clareLab, R0432–R0434](https://github.com/clareLab/math/tree/7890d0f63e91930938f377f50528187300080231dd3cb346c02ad2a809572fdf/batches/B0172/B0172)

## Verification

The manuscript contains the proofs. Version 1.0 has no Lean formalization.

## Citation

Zirun Nie. Kernel clustering for variable targets and uncentered inputs. Preprint, version 1.0, 28 December 2026. https://github.com/GhoulRabbit/kernel-clustering-thresholds/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
