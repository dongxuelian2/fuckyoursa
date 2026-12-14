# Research foundations

## Central problem

For a positive integer N represented in binary, study the classical computational complexity of producing its prime factorization. Write n = ceil(log2(N+1)) for the input length. Distinguish worst-case, expected, and heuristic running times, and count bit operations and space rather than treating arbitrary-precision arithmetic as constant cost.

The long-term mathematical question is whether general integer factorization admits a classical polynomial-time algorithm. A stronger rigorous bound, a structural theorem, or a precise limitation of a natural mathematical model may independently constitute a publishable result.

## Baseline

| Reference | Significance |
| --- | --- |
| Lenstra and Pomerance (1992), [A rigorous time bound for factoring integers](https://doi.org/10.1090/S0894-0347-1992-1137100-0) | Rigorous probabilistic subexponential factoring |
| Lenstra and Lenstra, eds. (1993), The development of the number field sieve | General number field sieve and its heuristic analysis |
| Harvey and Hittmeir (2021), [A log-log speedup for exponent one-fifth deterministic integer factorisation](https://arxiv.org/abs/2105.11105) | Historical rigorous deterministic complexity benchmark |
| Aggarwal and Maurer (2016), [Breaking RSA Generically is Equivalent to Factoring](https://doi.org/10.1109/TIT.2016.2594197) | Equivalence in the generic ring model, not an unrestricted equivalence theorem |

The November 2026 Cogentic manuscripts report stronger bounds. Treat these as claims requiring independent proof review before incorporating them into the established baseline. See the [upstream manuscript directory](https://github.com/google-research/google-research/tree/master/cogentic_research_papers).

## Standards for mathematical contributions

- State the computational model, input family, quantifiers, assumptions and complexity measure.
- Separate exact theorems, conjectures, numerical observations and heuristic estimates.
- Account for preprocessing, representation size, arithmetic cost and space.
- Compare each claimed result with the relevant literature; do not infer asymptotic improvement from small experiments.
- Preserve counterexamples and failed arguments when they clarify a mathematical obstruction.
- Use synthetic mathematical instances for reproducibility.

## Open questions

1. Which structural properties of integer multiplication are visible in restricted computational models?
2. Which known bounds are unconditional, and which depend on distributional or number-theoretic hypotheses?
3. Can natural representations of arithmetic be characterized by provable complexity bounds?
4. Which apparently promising claims fail under worst-case quantification or full bit-complexity accounting?

## Status

Foundational questions and literature references only. No new theorem or complexity improvement is claimed.
