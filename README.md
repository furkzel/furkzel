# Furkan Özel

**Mathematics · Actuarial Data Science · Scientific Computing**

I study mathematics at Galatasaray University and have experience in actuarial closing and financial planning in the insurance industry. My interests lie at the intersection of mathematical modelling, actuarial data science and software engineering, with a particular focus on risk, pricing, data quality and reproducible computation.

## Mathematical Research

### Conditional Value-at-Risk (CVaR) — Undergraduate Thesis

*Mathematical Formulation & Dual Representation of CVaR*

A study of coherent tail-risk measures through convex analysis, variational formulations and Fenchel–Legendre duality. The computational component compares a sparse linear programming formulation (SciPy / HiGHS) with a sort-based dual evaluation on simulated loss distributions, alongside an empirical study of S&P 500 data (2015–2024).

The numerical experiments illustrate the mathematical theory; they are not a validated risk model. The full thesis manuscript is written in French.

[Repository](https://github.com/furkzel/cvar-dual-representation) · [Interactive book](https://furkzel.github.io/cvar-dual-representation/)

## Featured Software Products

### ExcelLens — v4.0.2

**Workbook intelligence and data quality inspection**

A local, read-only desktop application for exploring complex Excel workbooks. Designed for analytical workflows in insurance and finance, it combines workbook structure discovery, supported formula-dependency tracing, spatial worksheet exploration and statistical data profiling.

- Python desktop application with a native Rust processing engine.
- Five integrated workspaces for workbook overview, worksheet exploration, architecture mapping, dependency analysis and data profiling.
- Local execution and offline installation options; inspection coverage may be incomplete and does not provide audit assurance.

[Product website](https://furkzel.github.io/excellens/) · [Repository](https://github.com/furkzel/excellens) · [Release v4.0.2](https://github.com/furkzel/excellens/releases/tag/v4.0.2) · [PyPI](https://pypi.org/project/excellens/)

### Reconcilia — v3.0.0

**Actuarial data operations and spreadsheet reconciliation**

A local tool for controlled spreadsheet transfers and reconciliation, with field mapping, preflight checks, exception review, independent read-back and verified transfer receipts. It focuses on preserving identifiers and making the outcome of data transfers traceable.

- Studio: a Python desktop application with saved configurations, local audit history and recovery workflows.
- Excel Edition: separate VBA source for authorised preparation and testing in desktop Excel; no signed workbook is supplied.
- Official releases for private, internal evaluation, with offline distribution options.

[Product website](https://furkzel.github.io/Reconcilia/) · [Repository](https://github.com/furkzel/Reconcilia) · [Release v3.0.0](https://github.com/furkzel/Reconcilia/releases/tag/v3.0.0) · [PyPI — Studio](https://pypi.org/project/reconcilia-studio/)

### Licensing

ExcelLens and Reconcilia are proprietary software. All rights are reserved for their first-party materials; publication on GitHub or PyPI does not grant an open-source licence. Third-party components retain their respective licences and associated rights.

- **ExcelLens:** internal review and use are subject to author-approved terms and applicable IT/security governance. Modification, redistribution and public or commercial use require explicit permission. [Licence](https://github.com/furkzel/excellens/blob/v4.0.2/LICENSE)
- **Reconcilia:** official copies are authorised for private, internal evaluation only. Production, public or commercial use, modification, redistribution and signing require separate permission; organisational approvals still apply. [Licence](https://github.com/furkzel/Reconcilia/blob/v3.0.0/LICENSE_NOTICE.md)

## Additional Academic Work

**[PCA for Cancer Genomics](https://github.com/furkzel/pca-cancer-genomics)** — An educational study of principal component analysis, eigenvalue decompositions and singular value decomposition, with NumPy implementations and high-dimensional gene-expression data. The analysis is exploratory, not a clinical or diagnostic tool.

## Areas of Interest

- **Mathematics:** convex analysis, linear algebra, probability, differential equations and optimisation.
- **Actuarial data science:** risk modelling, pricing, statistical learning and insurance data analytics.
- **Financial and data operations:** actuarial closing, financial planning, reconciliation and data quality.
- **Scientific software:** numerical methods, reproducibility, local analytical applications and verifiable computational workflows.

## Technical Toolkit

| Area | Tools and methods |
| --- | --- |
| Scientific computing | Python, NumPy, SciPy, pandas, HiGHS |
| Data and insurance analytics | SQL, SAS, Excel |
| Software development | Python, Rust integration, VBA, Git |
| Mathematical communication | LaTeX, Jupyter, Jupyter Book |

My goal is to develop mathematically grounded analytical tools that make insurance data, financial decisions and risk models more transparent and reproducible.
