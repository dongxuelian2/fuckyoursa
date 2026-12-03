# Literature baseline — 2026-12-03

## Problem statement

Classical integer factorization is a search problem on binary-encoded positive integers. A polynomial bound must be in the input bit length, not in the integer's numerical value. RSA inversion and factorization are related but unrestricted equivalence is not established.

## Evidence ledger

| Date | Source | Scope and status |
| --- | --- | --- |
| 1992 | [Lenstra–Pomerance, A rigorous time bound for factoring integers](https://doi.org/10.1090/S0894-0347-1992-1137100-0) | Published rigorous randomized expected subexponential bound, L[1/2,1]. |
| 1993 | Lenstra and Lenstra, The Development of the Number Field Sieve | Classical heuristic L[1/3,(64/9)^(1/3)] benchmark; not an unconditional bound. |
| 2016 | [Aggarwal–Maurer](https://doi.org/10.1109/TIT.2016.2594197) | Equivalence in the generic ring model. Do not generalize to unrestricted computation. |
| 2020 | [Harvey](https://arxiv.org/abs/2010.05450) | Rigorous historical deterministic N^(1/5+o(1)) bound. |
| 2021/2022 | [Harvey–Hittmeir](https://doi.org/10.1090/mcom/3708) | Log-log improvement to the historical exponent-one-fifth bound. |
| 2026-10-30 | [An Improved Subexponential Bound for Deterministic Integer Factorization](https://hexagonmath.org/2610.00711v1) | Preprint; independent theorem and proof verification outstanding. |
| 2026-11-25 | [Cogentic integer factorization](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/integer_factorization/README.md) | Authors claim unconditional Las Vegas expected L[1/3,105] time and L[1/3,40] space; independent review outstanding. |
| 2026-11-25 | [Cogentic deterministic factoring](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) | Claimed unconditional deterministic subexponential time; independent review outstanding. |
| 2026-11-26 | [Provable Integer Factorization via Multilevel Descent](https://github.com/ai4crypt/factoring) | New manuscript; upstream acknowledges errata and follow-up dated 2026-11-30. |
| 2026-11-29 | [Factoring every integer N > 2 in expected randomized bit time L[1/3,1.9431417]](https://hexagonmath.org/2611.01427v1) | Preprint claim; independent review outstanding. |
| 2026-12-01 | [Harvey–Hittmeir, Deterministic methods for finding elements of large multiplicative order](https://doi.org/10.1007/s40993-026-00824-0) | Published mathematical work; not itself a general polynomial-time factorization theorem. |

## Complexity conventions

Let x = ln N and n = floor(log2 N)+1. For fixed positive c, the notation L_N[a,c] means exp((c+o(1)) x^a (ln x)^(1-a)). For every fixed a in (0,1), this is subexponential but superpolynomial in n. Indeed, its logarithm divided by ln n tends to infinity, while its logarithm divided by n tends to zero. For fixed 0 < a < b < 1 and positive c,d, L_N[a,c] grows asymptotically slower than L_N[b,d]. These are elementary consequences of the definitions, not novel results.

A theorem stated with a large constant and an unspecified o(1) cannot be converted directly into a concrete runtime prediction. Complexity claims must distinguish expected time, worst-case time, deterministic time, space, and correctness probabilities.

## Review protocol

Record theorem number, exact hypotheses, computational model, proof version, publication status, and unresolved objections. Mark formalization claims separately from independent build and theorem-statement checks. Record primary source URLs rather than relying on news summaries.

This ledger is a metadata and statement-level review. It is not a full proof audit and establishes no new factorization theorem.
