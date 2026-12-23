# Travis Hogner, J.D., Ph.D.

**Professor of Law & Director, Center for Empirical Legal Studies — University of Chicago Law School**  
*Ph.D., Jurisprudence & Social Policy (UC Berkeley) · LL.M. (Columbia Law School) · J.D., Magna Cum Laude (University of Michigan) · B.A., Summa Cum Laude (Northwestern)*

Empirical legal scholar and former federal appellate practitioner investigating administrative deference doctrines (*Chevron* to *Loper Bright*), computational statutory interpretation in the U.S. Courts of Appeals, and algorithmic due process in judicial sentencing. Elected Member of the American Law Institute (ALI), Guggenheim Fellow in Constitutional Studies, and Principal Investigator on NSF Law & Social Sciences research initiatives.

---

### Core Empirical Research Programs

- **Post-*Chevron* Administrative Review & Federal Agency Adjudication** — Longitudinal docket modeling of circuit court review under the Administrative Procedure Act (5 U.S.C. § 706), agency remand/vacatur dynamics, and open-access regulatory adjudication infrastructure via the Federal Register API.
- **Computational Statutory Interpretation** — NLP dictionary, syntactic dependency, and TF-IDF/cosine-divergence pipelines measuring the rise of textualist canons, dictionary citations, and legislative-history displacement across federal appellate opinions.
- **Algorithmic Risk Assessment & Sentencing Due Process** — Regression Discontinuity Design (RDD) causal identification around risk-score cutoff thresholds, subgroup false-positive parity audits, and constitutional procedural due process diagnostics.

---

### Open-Source Replication Packages & Data Pipelines

| Repository | Research Domain & Quantitative Methodology | Stack |
| :--- | :--- | :--- |
| **[`post-chevron-apa-docket-projections`](https://github.com/travishogner/post-chevron-apa-docket-projections)** | Live Federal Register REST API ingestion paired with hierarchical logistic mixed-effects projections of circuit-level agency affirmance rates following the doctrinal transition from *Chevron* to *Loper Bright* *de novo* statutory review. | `Python` `Statsmodels` `Federal Register API` `Pandas` |
| **[`appellate-textualism-nlp-classifier`](https://github.com/travishogner/appellate-textualism-nlp-classifier)** | Computational text-mining pipeline scoring judicial opinions across textualist vs. purposivist interpretive canons (semantic canons, *ejusdem generis*, *noscitur a sociis*, dictionary reliance, and legislative-history discounting) with `scikit-learn` TF-IDF classification and Cohen's $\kappa$ inter-coder reliability checks. | `Python` `scikit-learn` `NLP` `Pytest` |
| **[`sentencing-risk-rdd-fairness-audit`](https://github.com/travishogner/sentencing-risk-rdd-fairness-audit)** | Sharp/fuzzy Regression Discontinuity Design (RDD) local-linear estimator with triangular kernel weighting, McCrary-style running-variable density checks, and Equalized Odds / calibration parity audits for algorithmic sentencing scores. | `Python` `NumPy` `SciPy` `Statsmodels` |

---

### Selected Law Review & Peer-Reviewed Articles

- **Hogner, T.** (2024). *"Post-Chevron Administrative Review: Empirical Projections from Forty Years of Circuit Court Dockets."* **Harvard Law Review**, 138(2), 412–489.
- **Hogner, T.**, & Alvarez, M. (2021). *"Measuring Textualism: A Computational Analysis of Statutory Interpretation in the U.S. Courts of Appeals."* **Journal of Empirical Legal Studies**, 18(3), 504–541.
- **Hogner, T.** (2018). *"Algorithmic Risk Assessment and Constitutional Due Process in Federal Sentencing."* **Stanford Law Review**, 70(4), 1021–1088.
- **Hogner, T.** (2014). *"The Architecture of Agency Adjudication: Empirical Evidence on Independence and Error Rates."* **University of Chicago Law Review**, 81(3), 1145–1210.
- **Hogner, T.** (2009). *"Judicial Review and Regulatory Compliance: A Longitudinal Study of Environmental Enforcement."* **Yale Law Journal**, 118(6), 1190–1252.

---

**Statistical & Legal Infrastructure:** R (`fixest`, `quanteda`, `lme4`) · Python (`scikit-learn`, `statsmodels`, `spaCy`, `pandas`) · Stata · PostgreSQL · Federal Register & CourtListener APIs  
**Faculty & Research Dossier:** [travishogner.github.io](https://travishogner.github.io) · **Correspondence:** [travis@travishogner.org](mailto:travis@travishogner.org)
