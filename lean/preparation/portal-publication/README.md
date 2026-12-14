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
