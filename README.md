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

**Featured project: [Prism-PC-Bridge](https://github.com/fxcarttanneur/prism-pc-bridge), dual-ledger close and Combined Ratio walk for P&C insurers**

An open-source Python pipeline, paired with an AI governance agent, for property and casualty insurers that report under both the Swiss statutory accounts and IFRS 17. In one run it closes the books on both bases, the Local GAAP Combined Ratio and the IFRS 17 insurance service result under the Premium Allocation Approach, and explains the gap between them driver by driver: the B65-B66 expense boundary, acquisition cost timing, claims discounting, and the Risk Adjustment and Loss Component. The reconciliation comes out of the close instead of being rebuilt by hand afterwards. It is the P&C companion to Prism-17: the two share the same expense method but no code, and each runs on its own.

| Area | What it covers |
|---|---|
| Pipeline | Two-stage step-down of expenses, PAA and discounted LIC valuation, exact Combined Ratio walk, eight control gates including multi-period profit conservation |
| Governance | AI agent that drafts the CFO commentary and only proposes reclassifications, human sign-off by pull request, Audit Pack on every close |
| Documentation | [Bridge mathematics](https://github.com/fxcarttanneur/prism-pc-bridge/blob/main/docs/02-combined-ratio-bridge-math.md), [control assertions](https://github.com/fxcarttanneur/prism-pc-bridge/blob/main/docs/appendix-b-control-assertions.md), [close acceleration](https://github.com/fxcarttanneur/prism-pc-bridge/blob/main/docs/05-close-acceleration-dag.md) and a reproducible Q1-Q4 case study on synthetic data, with every figure generated from the code |

Read the [documentation on GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-pc-bridge) (start with [Getting started](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-pc-bridge/getting-started)), the [Q1-Q4 case study](https://github.com/fxcarttanneur/prism-pc-bridge/blob/main/docs/07-q1-q4-case-study.md), or [run the notebook in your browser](https://fxcarttanneur.github.io/prism-pc-bridge/lab/index.html?path=01_pc_combined_ratio_walk.ipynb). Releases are archived on Zenodo: [DOI 10.5281/zenodo.25380818](https://doi.org/10.5281/zenodo.25380818).

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib), pytest, Jupyter and JupyterLite, Quarto and LaTeX.


