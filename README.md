### F.-X. Cart-Tanneur

I have written practical, code-driven introductions to life and non-life actuarial mathematics, drawing on more than two decades in the insurance industry in capital, risk management and finance. Every figure in my books is reproduced by open-source Python code that runs in a web browser, with nothing to install.

**Books: *Practical Introduction to Actuarial Mathematics with Python***

| Book | Code | Run in your browser |
|---|---|---|
| [Practical Introduction to Life Actuarial Mathematics](https://www.amazon.com/dp/B0HRKQ1HJD): interest, mortality, annuities, insurance and reserves | [life-actuarial-math-code](https://github.com/fxcarttanneur/life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/life-actuarial-math-code/) |
| [Practical Introduction to Non-Life Actuarial Mathematics](https://www.amazon.com/dp/B0HVFQHHZG): claims, reserves, pricing and reinsurance | [non-life-actuarial-math-code](https://github.com/fxcarttanneur/non-life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/non-life-actuarial-math-code/) |

Comments and corrections on the books are welcome through each repository's issue tracker.

**Featured project: [Prism Suite](https://github.com/fxcarttanneur/prism-suite), the IFRS 17 close for life and P&C insurers in one command line**

An umbrella for the five Prism modules: one `prism` command, one close run and one release archive. It holds no actuarial formulas or data of its own. It installs the five modules as they are, calls each one's own entry point in turn and writes a single close summary for the group, with each module's control gates applied along the way. Life and P&C logic stay in separate packages and every module still runs on its own.

| Module | Business | What it covers | Docs | Archive |
|---|---|---|---|---|
| [Prism-17](https://github.com/fxcarttanneur/prism-17-ifrs17-expenses) | Life | GL expense attribution into IFRS 17 directly attributable and non-attributable buckets (B65-B66), two-stage step-down, penny-exact reconciliation and A/E variance analysis | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-17) | [DOI](https://doi.org/10.5281/zenodo.25092978) |
| [Prism-CSM](https://github.com/fxcarttanneur/prism-csm-ifrs17-reconciler) | Life | CSM roll-forward from the actuarial projections tied out to the cent with the subledger, under the GMM and the VFA, with twelve controls before the quarter is locked | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-csm) | [DOI](https://doi.org/10.5281/zenodo.25410862) |
| [Prism-AoM](https://github.com/fxcarttanneur/prism-aom) | Life | Analysis of movement of the liability for remaining coverage (BEL, RA, CSM, loss component) under the GMM and the VFA, routed to the CSM, P&L and OCI, with a CFO commentary whose every figure is checked against the books | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-aom) | [DOI](https://doi.org/10.5281/zenodo.25489079) |
| [Prism-PC-Bridge](https://github.com/fxcarttanneur/prism-pc-bridge) | P&C | Dual-ledger close on Swiss statutory and IFRS 17 (PAA) bases with an exact Combined Ratio walk, driver by driver | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-pc-bridge) | [DOI](https://doi.org/10.5281/zenodo.25380818) |
| [Prism-RI](https://github.com/fxcarttanneur/prism-ri) | P&C, net | Reinsurance held (IFRS 17.60-70A) and the gross-to-net close bridge for quota share, surplus and excess of loss treaties, including the Loss-Recovery Component | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/prism-ri) | [DOI](https://doi.org/10.5281/zenodo.25393819) |

`prism run all --verify` runs every installed module and writes one `suite_close_summary.json`; `prism status` lists the modules with their versions and DOIs. Every module runs on synthetic data, with a notebook you can [run in your browser](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/#run-them-in-your-browser). Read the [Prism documentation on GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/).

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib), pytest, Jupyter and JupyterLite, Quarto and LaTeX.


