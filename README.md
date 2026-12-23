### F.-X. Cart-Tanneur

I have written practical, code-driven introductions to life and non-life actuarial mathematics, drawing on more than two decades in the insurance industry in capital, risk management and finance. Every figure in my books is reproduced by open-source Python code that runs in a web browser, with nothing to install.

**Books: *Practical Introduction to Actuarial Mathematics with Python***

| Book | Code | Run in your browser |
|---|---|---|
| [Practical Introduction to Life Actuarial Mathematics](https://www.amazon.com/dp/B0HRKQ1HJD): interest, mortality, annuities, insurance and reserves | [life-actuarial-math-code](https://github.com/fxcarttanneur/life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/life-actuarial-math-code/) |
| [Practical Introduction to Non-Life Actuarial Mathematics](https://www.amazon.com/dp/B0HVFQHHZG): claims, reserves, pricing and reinsurance | [non-life-actuarial-math-code](https://github.com/fxcarttanneur/non-life-actuarial-math-code) | [Notebooks](https://fxcarttanneur.github.io/non-life-actuarial-math-code/) |

Comments and corrections on the books are welcome through each repository's issue tracker.

**Featured project: [Lumen Suite](https://github.com/fxcarttanneur/lumen-suite), the IFRS 17 close for life and P&C insurers in one command line**

One `lumen` command in two editions. It holds no actuarial formulas or data of its own: it calls each module's own entry point in turn, applies that module's control gates and writes a single close summary.

- **Lumen Suite** is free and open source (MIT) and runs Lumen-17. The [latest release](https://github.com/fxcarttanneur/lumen-suite/releases/latest) has the code, documentation and notebooks of Lumen-17 in one download.
- **Lumen Suite Pro** is commercial. It adds the other seven modules to the same command, for one close across life and P&C.

All eight modules are part of the [Lumen series](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs). Life and P&C logic stay in separate packages and every module still runs on its own. The documentation of all eight modules is public.

| Module | Business | What it covers | Docs |
|---|---|---|---|
| [Lumen-17](https://github.com/fxcarttanneur/lumen-17-ifrs17-expenses) (free) | Life | GL expense attribution into IFRS 17 directly attributable and non-attributable buckets (B65-B66), two-stage step-down, penny-exact reconciliation and A/E variance analysis | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-17) |
| [Lumen-CSM](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-csm) (commercial) | Life | CSM roll-forward from the actuarial projections tied out to the cent with the subledger, under the GMM and the VFA, with twelve controls before the quarter is locked | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-csm) |
| [Lumen-AoM](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-aom) (commercial) | Life | Analysis of movement of the liability for remaining coverage (BEL, RA, CSM, loss component) under the GMM and the VFA, routed to the CSM, P&L and OCI, with a CFO commentary whose every figure is checked against the books | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-aom) |
| [Lumen-Life-Bridge](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-life-bridge) (commercial) | Life | Dual-basis close on Swiss statutory and IFRS 17 bases (GMM and VFA) with an exact equity and profit bridge, driver by driver | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-life-bridge) |
| [Lumen-PC-Bridge](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pc-bridge) (commercial) | P&C | Dual-ledger close on Swiss statutory and IFRS 17 (PAA) bases with an exact Combined Ratio walk, driver by driver | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pc-bridge) |
| [Lumen-RI](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-ri) (commercial) | P&C, net | Reinsurance held (IFRS 17.60-70A) and the gross-to-net close bridge for quota share, surplus and excess of loss treaties, including the Loss-Recovery Component | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-ri) |
| [Lumen-PAA](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-paa) (commercial) | P&C | Premium allocation approach (IFRS 17.53-59): eligibility test for multi-year groups, onerous groups, liabilities for remaining coverage and incurred claims, and the walk from the undiscounted to the IFRS 17 Combined Ratio | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-paa) |
| [Lumen-Pulse](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pulse) (commercial) | Group | Flash estimate of the IFRS 17 insurance result on working day 2 with a band, CSM runway, what-if stresses, draft CFO commentary and a comparison with the final close | [GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/lumen-pulse) |

`lumen run all --verify` runs every installed module and writes one `suite_close_summary.json`; `lumen status` lists the modules with their versions. Every module comes with synthetic data, and Lumen-17 has a notebook you can [run in your browser](https://fxcarttanneur.github.io/lumen-17-ifrs17-expenses/lab/index.html?path=01_monthly_close.ipynb). Read the [Lumen documentation on GitBook](https://fx-cart-tanneur.gitbook.io/fx-cart-tanneur-docs/).

**Tools:** Python (NumPy, pandas, SciPy, Matplotlib), pytest, Jupyter and JupyterLite, Quarto and LaTeX.


