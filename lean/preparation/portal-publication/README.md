# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Chung’s Conjecture 5.3 on the central coprime binomial gcd for powers of two plus two

## Original statement

    Let $P=p^e$ be the largest prime power at most $n$ and put $b(n)=n-P$. Define the finite set
    
    $$
    B_1(n)=\left\{\binom{n}{k}: k\in\mathbb Z,\ b(n)<k<n-b(n),\ \gcd(n,k)=1\right\}.
    $$
    
    For every positive integer $r$ divisible by $6$, the conjecture asserts
    $$
    \gcd B_1(2^r+2)=2^{r+2}+8.
    $$
    
    For such an $r$, set $n=2^r+2$ and $M=(2^r-1)/9$, so $n=9M+3$. Write $m\preceq_3 M$ if every base-$3$ digit of $m$ is at most the corresponding digit of $M$, with leading zeros allowed. By Kummer’s theorem, for $1\le k\le n-1$ with $\gcd(n,k)=1$, the condition $\nu_3\!\left(\binom{n}{k}\right)=1$ is equivalent to $k=c+9m$ for some $c\in\{1,2\}$ and integer $m\ge0$ with $m\preceq_3 M$. Here $\nu_3$ denotes the $3$-adic valuation. The conjecture is equivalent to the existence of an odd $k$ of this form for each such $r$, with $2<k<2^r$ and $\gcd(k,2^{r-1}+1)=1$.

## Source or original work

    Chan-Liang Chung, On the greatest common divisor of central binomial coefficients with coprime lower and upper indices, arXiv:2612.11603v1 (7 December 2026), DOI 10.48550/arXiv.2612.11603. §5, printed p. 11, Conjecture 5.3 and the following Kummer reduction. The central band and B₁(n) are defined in §1, pp. 2–3.

## Definitions and assumptions

    $r$ is a positive integer with $r\equiv0\pmod{6}$. For $n=2^r+2$, maximality of $P=p^e$ means that $p$ is prime, $e\ge1$, $P\le n$, and $q^f\le P$ for all primes $q$ and integers $f\ge1$ with $q^f\le n$. The gcd of the empty set is $0$.
