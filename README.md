# Coordinated Fraud Ring Detection & Investigation

**Temporal Graph Intelligence · Payment Risk · Financial Crime Analytics · Machine Learning**

![Project status](https://img.shields.io/badge/Status-In%20Development-orange) ![Python](https://img.shields.io/badge/Python-Analytics-3776AB) ![SQL](https://img.shields.io/badge/SQL-PostgreSQL-4169E1) ![Graph Analytics](https://img.shields.io/badge/Graph-Intelligence-087E8B) ![Machine Learning](https://img.shields.io/badge/ML-XGBoost-245A81)

An end-to-end, production-inspired financial crime analytics project designed to identify coordinated suspicious transaction networks, quantify their financial exposure, and prioritize evidence-driven investigations.

Rather than treating every transaction as an isolated event, the project models the movement of funds as a **directed temporal graph** and investigates whether network intelligence adds measurable value to conventional transaction-level fraud detection.

> **Research question:** Can graph-based network intelligence detect coordinated fraud structures earlier and more effectively than transaction-only detection, at a comparable investigation workload?

**Project status:** In development. Dataset profiling and core integrity checks have been performed. Data engineering, graph detection, predictive modeling, evaluation and the investigation application are described below as the target system; unmeasured results are not presented as achievements.

## 1. Business problem

Payment fraud and financial crime can involve multiple connected accounts rather than a single anomalous transfer. Individually ordinary transactions may collectively reveal suspicious circular flows, concentrated fund collection, rapid dispersal or coordinated activity across a network.

Transaction-only models may overlook multi-hop relationships, shared counterparties and temporal dependencies. Network-level evidence can complement existing controls by helping analysts understand **who is connected, how funds move, why an alert was generated, and which cases deserve priority**.

| Business capability | Intended outcome |
|---|---|
| Transaction monitoring | Identify suspicious financial activity using behavioral and temporal signals |
| Network detection | Discover coordinated structures beyond individual transaction scores |
| Risk decisioning | Rank suspicious accounts and networks under a limited review capacity |
| Financial exposure analysis | Quantify suspicious transaction value without equating it to confirmed loss |
| Investigation intelligence | Provide traceable transaction paths, detection reasons and case evidence |

The system is an independent portfolio prototype, not an operational fraud prevention or regulatory AML reporting system. Suspicious graph structures are investigation signals, not proof of fraud.

## 2. Dataset and observed findings

**Source:** IBM AMLSim, synthetic transaction simulation benchmark, configuration `100Kvertices-10Medges`. The benchmark name is a configuration designation; the following counts are the observed CSV dimensions.

| Source file | Records | Columns | Purpose |
|---|---:|---:|---|
| `accounts.csv` | 100,000 | 7 | Account attributes and reference labels |
| `transactions.csv` | 12,476,012 | 8 | Directed transfers with amounts and time indices |
| `alerts.csv` | 17,052 | 9 | Simulator-provided alert-transaction associations |

### Data-quality baseline

| Measured indicator | Observed result |
|---|---:|
| Fraud-labelled transactions | 17,052 |
| Non-fraud-labelled transactions | 12,458,960 |
| Fraud prevalence | 0.1367% (approximately 0.14%) |
| Unique alert groups | 3,910 |
| Transaction time-index range | 0–199 |
| Duplicate transaction IDs | 0 |
| Missing sender/receiver account references | 0 |
| Negative transaction amounts | 0 |
| Zero-value transactions | 793 |
| Duplicate alert-transaction pairs | 0 |
| Transactions linked to multiple alert IDs in alerts.csv | 0 |
| Alert groups containing four or five transactions | 94.63% |

The supplied alert records contain two pattern categories: `cycle` (9,513 transaction references) and `fan_in` (7,539). These are simulator-defined reference groups, not independently confirmed real-world fraud rings. Other detection typologies are planned investigative capabilities and do not have explicit pattern labels in these files.

The timestamp unit remains unverified; all elapsed-time calculations must use simulation steps until a reliable conversion is established. Zero-value transactions and repeated maximum amounts require documented treatment, rather than automatic deletion.

**Important leakage observation:** In the observed dataset, `ALERT_ID != -1` aligns exactly with transaction-level `IS_FRAUD=True`. Alert identifiers, alert types, simulator labels and future-derived information must not enter predictive features. Reference labels are reserved for supervised targets, authorized historical evidence where availability is known, and evaluation.

## 3. System architecture

```mermaid
flowchart TD
    A[AMLSim raw CSV files] --> B[Chunked ingestion and provenance]
    B --> C[Schema and integrity validation]
    C -->|Invalid records| Q[Quarantine and quality reports]
    C -->|Accepted records| D[Analytical transaction storage]
    D --> E[Point-in-time behavioral features]
    D --> F[Directed temporal graph snapshots]
    F --> G[Graph features and pattern detectors]
    E --> H[Transaction-only models]
    E --> I[Graph-enhanced models]
    G --> I
    G --> J[Candidate network alerts]
    H --> K[Time-aware comparative evaluation]
    I --> K
    I --> J
    J --> L[Ring consolidation and exposure assessment]
    L --> M[Risk scoring and analyst prioritization]
    M --> N[FraudRing Intelligence investigation application]
    N --> O[Case outcomes and audit trail]
```

The proposed pipeline separates raw evidence, analytical transformations, detection, scoring and investigation. Invalid records are quarantined with reasons and reconciliation reports; source files remain unchanged.

## 4. Temporal graph intelligence

Accounts are nodes and transfers are directed edges from sender to receiver. Each edge retains transaction identity, amount and timestamp.

- **Transaction graph:** NetworkX `MultiDiGraph` preserves parallel transfers between the same accounts.
- **Structural graph:** aggregated directed graphs support degree, centrality and structural analysis without replacing the underlying transaction evidence.
- **Community graph:** a weighted undirected projection supports community discovery; fund-flow investigations retain direction and time.
- **Historical snapshots:** only observable transactions at a defined scoring cutoff are used to generate features.
- **Graph exploration:** Neo4j is a planned graph-storage and investigation integration.

Full-dataset aggregation should run in SQL or memory-efficient tabular processing; NetworkX is used on bounded historical snapshots and investigation subgraphs to control memory and path-search cost.

### Detection framework

| Detector | Network structure | Evidence and signals |
|---|---|---|
| Circular flow | `A → B → C → A` | Closed directed paths, transaction timing, cycle evidence |
| Funnel accounts | Many → One | Unique senders, inbound volume, sender concentration, velocity, onward movement |
| Burst dispersal | One → Many | Fan-out ratio, outgoing velocity, destination diversity, burst score |
| Rapid layering | `A → B → C → D` | Path depth, inter-hop time, amount conservation, repeated intermediaries |
| Shared counterparties | Overlapping neighborhoods | Common counterparties, destination overlap, shared intermediaries, timing similarity |
| Dense communities | Interconnected account groups | Internal edge ratio, group activity, concentration and historical risk |

Detectors will generate candidate structures with supporting transaction IDs and timestamps. Structural cycles and time-respecting cycles are distinguished; equal timestamps do not establish an exact intra-step execution order. Combined detection avoids dependence on a single graph algorithm.

## 5. Feature engineering

Two principal feature tables are planned: **account-level features** and **community-level features**, indexed by historical observation cutoffs. Transaction models join only features available at their scoring time.

| Feature family | Examples |
|---|---|
| Transaction behavior | Amount, counts, incoming/outgoing monetary volume, average transfer size |
| Temporal behavior | Rolling activity, inter-transaction gaps, inbound/outbound velocity |
| Account connectivity | In-degree, out-degree, degree ratio, sender/receiver diversity |
| Network structure | PageRank, betweenness, closeness, eigenvector centrality |
| Relationship overlap | Shared counterparties, common destinations, intermediary exposure |
| Community risk | Community size, volume, internal edge ratio, velocity, concentration |
| Historical fraud exposure | Previously confirmed risk relationships, only when point-in-time availability is established |

The outcome specification proposes 1-hour and 24-hour windows. In AMLSim these must be adapted to justified simulation-step windows unless the timestamp unit is verified. Expensive centrality and path computations may use bounded or approximate algorithms, with their limitations recorded.

## 6. Modeling and experimental design

The central experiment measures the incremental predictive value of graph features over a strong tabular baseline.

| Model | Inputs | Purpose |
|---|---|---|
| Rules-based detection | Behavioral and structural indicators | Interpretable investigation baseline |
| Logistic regression | Transaction and non-graph behavioral features | Linear baseline |
| XGBoost | Same non-graph feature set | Strong tabular baseline |
| Graph-enhanced XGBoost | Tabular features + historical network features | Measure incremental graph value |

**Primary comparison:** XGBoost vs. graph-enhanced XGBoost on the same target, prediction population, chronological splits and review budgets.

The experiment matrix includes removing community features, removing centrality features, and testing on unseen communities. SHAP feature contributions will support model interpretation alongside actual transaction paths and triggered rules. A temporal GNN is a potential extension, not required to establish the core comparison.

### Leakage prevention and validation

- Split training, validation and test data chronologically. Tune models and decision thresholds using validation data only.
- Compute rolling aggregates, centrality and community assignments from edges observable at each scoring cutoff; never from the complete future graph.
- Exclude `ALERT_ID`, `ALERT_TYPE`, account fraud labels and other simulator-derived target proxies from predictors. Do not infer label-availability times from transaction timestamps.
- Fit preprocessing and any imbalance handling on training data only. Keep the test population at its original class prevalence.
- Evaluate generalization on separately held-out fraud communities using historically available or independently justified group definitions.

### Evaluation metrics

| Evaluation level | Metrics |
|---|---|
| Transaction | PR-AUC (with estimator specified), precision, recall, F1, false-positive rate |
| Review budget | Precision@K, Recall@K, fraud capture at matched alert volumes |
| Network | Ring precision, ring recall, fraudulent-account coverage |
| Financial impact | Deduplicated suspicious gross flow and labelled fraud exposure captured |
| Operations | Analyst yield, alerts per analyst, detection timing |

Ring evaluation requires a declared matching rule between predicted networks and reference alert groups, including overlap and deduplication criteria. Detection lead time against actual confirmation and confirmed monetary loss cannot be established without the corresponding timestamps and outcome data. A simulation-step detection delay or workload proxy may be reported explicitly instead.

### Results and performance status

The data-quality baseline above is measured. Model performance, graph uplift, detection lead time and analyst yield are **not yet reported**. The final evaluation will document the split boundaries, feature versions, decision thresholds, test-set metrics, false-positive examples and graph-versus-tabular improvement at a matched review budget.

## 7. Investigation prioritization

A proposed ring-level composite score combines five normalized risk dimensions:

```text
RingRisk = 0.25 × S + 0.20 × V + 0.25 × F + 0.20 × C + 0.10 × I
```

| Dimension | Initial weight | Interpretation |
|---|---:|---|
| Structural anomaly (S) | 25% | Suspicious graph patterns |
| Velocity (V) | 20% | Unusual movement speed |
| Historical fraud exposure (F) | 25% | Known prior risky relationships |
| Community risk (C) | 20% | Suspicious group behavior |
| Financial impact (I) | 10% | Potential monetary exposure |

These weights are design assumptions, not fitted or validated parameters. Each component requires a defined scale; unavailable historical labels must not be replaced with future knowledge. A reduced or recalibrated score may be required for this dataset.

The proposed investigation workflow consolidates overlapping alerts, retains their supporting evidence, ranks cases by risk and exposure, applies review-capacity constraints and records analyst decisions.

**Financial measurement:** gross suspicious flow, potential exposure and confirmed loss are different concepts. The same funds may traverse multiple edges; summed transaction value is not necessarily unique capital at risk or loss prevented.

## 8. FraudRing Intelligence — Network Investigation Platform

The planned Streamlit application is designed as an analyst investigation workspace rather than a conventional reporting dashboard.

| Application page | Intended capability |
|---|---|
| Executive overview | Detected networks, high-priority cases, estimated exposure, quality and review metrics |
| Alert queue | Ranked alerts with pattern, risk, exposure and investigation-status filters |
| Network investigation | Interactive account graphs, directed transaction paths and supporting evidence |
| Investigation timeline | Chronological transfers with source, destination, amount and time index |
| Model explainability | SHAP contributions, triggered rules, community context and transaction evidence |
| Case management | Assignment, analyst notes, review, confirmation/dismissal and outcome records |

Each investigation record is designed to contain a ring ID, involved accounts, suspected pattern, transaction references, risk score, exposure estimate, detection reasons, historical evidence and case status. Actual analyst outcomes are not supplied by AMLSim; any demonstration case workflow must be labeled simulated.

## 9. Technology stack

| Layer | Technologies |
|---|---|
| Data engineering | Python, Pandas, chunked CSV processing, standard-library provenance tooling |
| Analytical storage | SQL, PostgreSQL |
| Graph analytics | NetworkX; planned Neo4j integration |
| Machine learning | scikit-learn, XGBoost, SHAP |
| Investigation visualization | Streamlit, PyVis, Plotly |
| Reproducibility | Jupyter, Git/GitHub, configuration, validation reports and execution logs |

Technology choices beyond the graph/model/application tools in the outcome specification reflect the project's data-engineering approach; this table describes intended components, not a verified installed environment.

## 10. Repository organization

The following is the **target layout**, not a claim that every directory or entry point currently exists.

```text
.
├── README.md
├── notebooks/
│   └── 01_AMLSim_Provenance_and_Data_Inventory.ipynb
├── dataset/
│   └── raw/                        # Locally acquired AMLSim source files
├── src/                            # Ingestion, validation, features and detectors
├── sql/                            # Analytical schema and queries
├── models/                         # Training, evaluation and explainability
├── reports/                        # Manifest, quality reports and evaluation
├── tests/                          # Integrity, reproducibility and leakage checks
└── app/                            # Planned investigation application
    ├── app.py
    ├── pages/
    │   ├── 01_Executive_Overview.py
    │   ├── 02_Alert_Queue.py
    │   ├── 03_Network_Investigation.py
    │   ├── 04_Transaction_Timeline.py
    │   ├── 05_Model_Explainability.py
    │   └── 06_Case_Management.py
    ├── services/
    └── components/
```

### Reproducing the project

Start with the data inventory notebook using the locally acquired AMLSim configuration described above. Set dataset and report paths for your environment, then run the available cells in order and reconcile their outputs against the recorded data-quality baseline. Keep raw files out of Git and preserve their provenance. End-to-end installation and execution commands will be documented once the pipeline entry points, dependencies and repository layout are finalized.

## 11. Implementation status

| Workstream | Status |
|---|---|
| Business and data foundation | Core profiling and integrity checks performed; documentation sign-off pending |
| Raw data ingestion and provenance | Implementation in progress; manifest and chunked ingestion work undertaken |
| Analytical storage and feature generation | Planned / completion not verified |
| Temporal graph construction and six detection methods | Planned / completion not verified |
| Baseline and graph-enhanced models | Planned / no verified test metrics |
| Risk scoring and investigation workflow | Planned |
| Streamlit investigation application | Planned |

## 12. Industry relevance

This portfolio project demonstrates problem-solving relevant to payment risk, fraud analytics and financial crime teams. The organizations below are examples of target domains, not project sponsors, employers or users of this system.

| Organization | Relevant domain | Skills demonstrated or targeted |
|---|---|---|
| PayPal / Stripe / Razorpay | Payment fraud and risk decisioning | Transaction features, model evaluation, review prioritization |
| Wise / Revolut | Financial crime and transaction monitoring | Fund-flow analysis, temporal networks, evidence-led investigation |
| JPMorgan Chase | Banking risk and financial crime analytics | SQL analytics, data integrity, investigation controls |
| Visa / Mastercard | Payment network intelligence | Graph analytics, connected risk signals, network-level evaluation |
| Coinbase | Digital-asset financial crime | Transfer-network investigation concepts; this dataset is not blockchain data |
| PhonePe / Paytm | Digital payment fraud | Behavioral signals, alert quality, risk operations |

## 13. Limitations and responsible use

- AMLSim is synthetic; its patterns and labels do not represent the full complexity of real customer activity.
- Only `cycle` and `fan_in` have explicit pattern labels in the supplied alert records. Evidence for other typologies requires separate validation, rather than claiming measured typology-specific recall.
- Missing confirmation-time, chargeback, loss and actual analyst-outcome data restrict the interpretation of operational metrics.
- Graph density, high degree or rapid transfers can occur in legitimate activity. Detection requires contextual review and calibrated thresholds.
- The prototype is not a substitute for production controls, model governance, human investigation or regulatory compliance.

## Project specification and attribution

- Dataset: IBM AMLSim synthetic financial transaction benchmark. The exact download URL, dataset fingerprint and applicable license should be recorded with the dataset provenance before redistribution.
- Design specification: *Co-Oridinated Fraud Ring Detection - Final Outcome.pdf* (project-authored outcome document).
- Implementation evidence: data inventory and validation notebook, subsequent ingestion work, and future reproducible evaluation reports.

---

**Focus:** measurable fraud detection improvement, leakage-aware graph analytics, explainable risk decisioning and evidence-based financial crime investigation.
