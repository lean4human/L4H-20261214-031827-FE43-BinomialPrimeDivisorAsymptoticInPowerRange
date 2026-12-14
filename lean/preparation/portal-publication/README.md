# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Asymptotic Count of Distinct Prime Divisors of Binomial Coefficients (Erdős Problem 685, Power Range)

## Original statement

    Write $\omega(m)$ for the number of distinct prime divisors of a positive integer $m$. For each fixed $\varepsilon>0$, does the following asymptotic formula hold as $n\to\infty$, uniformly in $k$ over the stated range?
    
    $$
    \omega\!\left(\binom{n}{k}\right)=(1+o(1))\,k\sum_{\substack{k<p<n\\p\ \mathrm{prime}}}\frac{1}{p}.
    $$

## Source or original work

    Paul Erdős, Some unconventional problems in number theory, Acta Mathematica Academiae Scientiarum Hungaricae 33 (1–2), 1979, pp. 71–80. The conjecture appears on printed p. 77 in the last two paragraphs of Section 2. The precise power range follows the first question in Erdős Problems no. 685.

## Definitions and assumptions

    Let $n,k\in\mathbb{N}$ with $n^\varepsilon<k\le n^{1-\varepsilon}$. Let $S(k,n)$ be the sum of $1/p$ over the primes $p$ strictly between $k$ and $n$. The uniform error condition is that for every $\delta>0$ there is a threshold $N$ depending only on $\varepsilon$ and $\delta$ such that, for all $n\ge N$ and all $k$ in that range,
    
    $$
    \left|\omega\!\left(\binom{n}{k}\right)-k S(k,n)\right|\le \delta\, k S(k,n).
    $$

## Source attribution

Authors: Paul Erdős

Location: Acta paper, printed p. 77, closing two paragraphs of Section 2, with the first question of Erdős Problems no. 685 specifying the power range.

Paul Erdős posed the conjecture in the 1979 Acta paper. Erdős Problems gives the precise power range. The Formal Conjectures authors express the uniform relative error as a Lean proposition.

Previous manuscript commit: `c462f85fc71d7d947ffc808c9ef03ebcbbf7ba8f`

## 中文题名

二项式系数不同素因子数的渐近公式（Erdős 第 685 题，幂次范围）

## 中文题面

对正整数 $m$，用 $\omega(m)$ 表示其不同素因子的个数。固定任意 $\varepsilon>0$。当 $n\to\infty$ 时，下列渐近公式是否对指定范围内的所有 $k$ 一致成立？

$$
\omega\!\left(\binom{n}{k}\right)=(1+o(1))\,k\sum_{\substack{k<p<n\\p\ \mathrm{prime}}}\frac{1}{p}.
$$

## 中文假设

取 $n,k\in\mathbb{N}$，且 $n^\varepsilon<k\le n^{1-\varepsilon}$。记 $S(k,n)$ 为严格介于 $k$ 和 $n$ 之间的素数 $p$ 的倒数之和。误差对 $k$ 一致的含义是，对任意 $\delta>0$，存在仅依赖 $\varepsilon$ 和 $\delta$ 的阈值 $N$，使得对所有 $n\ge N$ 及该范围内的所有 $k$，都有

$$
\left|\omega\!\left(\binom{n}{k}\right)-k S(k,n)\right|\le \delta\, k S(k,n).
$$

## 中文来源说明

Paul Erdős，《数论中的一些非常规问题》，Acta Mathematica Academiae Scientiarum Hungaricae 第 33 卷第 1–2 期，1979 年，第 71–80 页。猜想见印本第 77 页第 2 节末两段。确切的幂次范围见 Erdős Problems 第 685 题首问。
