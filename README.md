### F.-X. Cart-Tanneur

I have written practical, code-driven introductions to life and non-life actuarial mathematics, drawing on more than two decades in the insurance industry in capital, risk management and finance. Every figure in my books is reproduced by open-source Python code that runs in a web browser, with nothing to install.

**Books: *Practical Introduction to Actuarial Mathematics with Python***

| Book | Code | Run in your browser |
|---|---|---|
| [Practical Introduction to Life Actuarial Mathematics](https://www.amazon.com/dp/B0HRKQ1HJD): interest, mortality, annuities, insurance and reserves | [life-actuarial-math-code](https://github.com/fxcarttanneur/life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/life-actuarial-math-code/) |
| [Practical Introduction to Non-Life Actuarial Mathematics](https://www.amazon.com/dp/B0HVFQHHZG): claims, reserves, pricing and reinsurance | [non-life-actuarial-math-code](https://github.com/fxcarttanneur/non-life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/non-life-actuarial-math-code/) |

Comments and corrections on the books are welcome through each repository's issue tracker.

**Featured project: [Prism-17](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses), IFRS 17 expense attribution for life insurers**

An open-source Python pipeline, paired with an AI governance agent, that replaces the monthly Excel mapping workbook for a life insurer's expenses. It sorts general-ledger postings into IFRS 17 directly attributable and non-attributable buckets (B65-B66), allocates grey-area cost centres such as IT, Actuarial, Legal, HR and Facilities with a two-stage step-down, reconciles to the cent and decomposes actual-versus-expected expense variances. The close runs monthly on GitHub Actions, and a human signs off every reclassification the agent proposes through a pull request.

| Area | What it covers |
|---|---|
| Pipeline | Guardrails, two-stage allocation, penny-exact reconciliation, A/E variance analysis and unit-cost forecasts |
| Governance | AI review agent that only proposes, human sign-off by pull request, monthly Audit Pack |
| Documentation | [Methodology](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses/blob/main/docs/methodology.md), [controls and audit evidence](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses/blob/main/docs/controls_and_audit.md), [operations](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses/blob/main/docs/operations.md) and a reproducible Q1-Q4 case study on synthetic data |

Read the [documentation on GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-17) (start with [Getting started](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-17/getting-started)), the [white paper](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses/blob/main/docs/paper/prism17_white_paper.md), or [run the notebooks in your browser](https://fxcarttanneur.github.io/prism-17-ifrs17-expenses/lab/index.html?path=01_monthly_close.ipynb). Releases are archived on Zenodo: [DOI 10.5281/zenodo.25092978](https://doi.org/10.5281/zenodo.25092978).

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib), pytest, Jupyter and JupyterLite, Quarto and LaTeX.


