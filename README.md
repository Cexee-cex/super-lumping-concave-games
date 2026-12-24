# Super-Lumping and Continuous Best-Response Dynamics in Concave Games over Product Spaces

**Author:** Cexee · December 2026

## Abstract
We investigate the convergence properties of continuous best-response dynamics in multi-agent concave games defined over structured product spaces. By introducing the framework of super-lumping Markov chains—wherein dynamics on $\mathfrak{X}^n$ consistently restrict to lower-dimensional marginals—we establish novel Lyapunov stability criteria guaranteeing global convergence to Nash equilibria with polylogarithmic sample complexity. We prove five central theorems regarding contraction rates, spectral gap preservation, finite-time perturbation bounds, and asymptotic stability. Comprehensive Monte Carlo simulations ($N=100,000$ trials up to $n=128$) corroborate our theoretical bounds across varying dimension regimes.

## Files
- `paper.pdf`, `paper.tex`, `make_figures.py`, `cexee_style.sty`

## Reproduce
```bash
pip install numpy scipy matplotlib
python make_figures.py
xelatex paper.tex
```

## AI-Assistance Disclosure
Claude Sonnet 5.6 and Google Gemini assisted with framing, line-by-line proof verification, simulation code, and LaTeX typesetting. Final review by Cexee.
