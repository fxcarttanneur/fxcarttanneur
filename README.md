### F.-X. Cart-Tanneur

I have written practical, code-driven introductions to life and non-life actuarial mathematics, drawing on more than two decades in the insurance industry in capital, risk management and finance. Every figure in my books is reproduced by open-source Python code that runs in a web browser, with nothing to install.

**Books: *Practical Introduction to Actuarial Mathematics with Python***

| Book | Code | Run in your browser |
|---|---|---|
| [Practical Introduction to Life Actuarial Mathematics](https://www.amazon.com/dp/B0HRKQ1HJD): interest, mortality, annuities, insurance and reserves | [life-actuarial-math-code](https://github.com/fxcarttanneur/life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/life-actuarial-math-code/) |
| [Practical Introduction to Non-Life Actuarial Mathematics](https://www.amazon.com/dp/B0HVFQHHZG): claims, reserves, pricing and reinsurance | [non-life-actuarial-math-code](https://github.com/fxcarttanneur/non-life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/non-life-actuarial-math-code/) |

Comments and corrections on the books are welcome through each repository's issue tracker.

**Featured project: [Lumen Suite](https://github.com/fxcarttanneur/lumen-suite), the IFRS 17 close for life and P&C insurers in one command line**

An umbrella for the six Lumen modules: one `lumen` command, one close run and one release archive. It holds no actuarial formulas or data of its own. It runs the modules you have installed, calls each one's own entry point in turn and writes a single close summary for the group, with each module's control gates applied along the way. Life and P&C logic stay in separate packages and every module still runs on its own. Lumen Suite and Lumen-17 are free and open source; the other five modules are commercial, and their documentation is public.

| Module | Business | What it covers | Docs | Archive |
|---|---|---|---|---|
| [Lumen-17](https://github.com/fxcarttanneur/lumen-17-ifrs17-expenses) (free) | Life | GL expense attribution into IFRS 17 directly attributable and non-attributable buckets (B65-B66), two-stage step-down, penny-exact reconciliation and A/E variance analysis | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-17) | [DOI](https://doi.org/10.5281/zenodo.25092978) |
| [Lumen-CSM](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-csm) (commercial) | Life | CSM roll-forward from the actuarial projections tied out to the cent with the subledger, under the GMM and the VFA, with twelve controls before the quarter is locked | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-csm) | [DOI](https://doi.org/10.5281/zenodo.25410862) |
| [Lumen-AoM](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-aom) (commercial) | Life | Analysis of movement of the liability for remaining coverage (BEL, RA, CSM, loss component) under the GMM and the VFA, routed to the CSM, P&L and OCI, with a CFO commentary whose every figure is checked against the books | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-aom) | [DOI](https://doi.org/10.5281/zenodo.25489079) |
| [Lumen-Life-Bridge](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-life-bridge) (commercial) | Life | Dual-basis close on Swiss statutory and IFRS 17 bases (GMM and VFA) with an exact equity and profit bridge, driver by driver | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-life-bridge) | [DOI](https://doi.org/10.5281/zenodo.25533879) |
| [Lumen-PC-Bridge](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pc-bridge) (commercial) | P&C | Dual-ledger close on Swiss statutory and IFRS 17 (PAA) bases with an exact Combined Ratio walk, driver by driver | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pc-bridge) | [DOI](https://doi.org/10.5281/zenodo.25380818) |
| [Lumen-RI](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-ri) (commercial) | P&C, net | Reinsurance held (IFRS 17.60-70A) and the gross-to-net close bridge for quota share, surplus and excess of loss treaties, including the Loss-Recovery Component | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-ri) | [DOI](https://doi.org/10.5281/zenodo.25393819) |

`lumen run all --verify` runs every installed module and writes one `suite_close_summary.json`; `lumen status` lists the modules with their versions and DOIs. Every module comes with synthetic data, and Lumen-17 has a notebook you can [run in your browser](https://fxcarttanneur.github.io/lumen-17-ifrs17-expenses/lab/index.html?path=01_monthly_close.ipynb). Read the [Lumen documentation on GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/).

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib), pytest, Jupyter and JupyterLite, Quarto and LaTeX.


