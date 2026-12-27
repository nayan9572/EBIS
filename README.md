# 🧠 EBIS — Engine Behavior Intelligence System

**Evidence-driven runtime reasoning for engine systems.**  
Status: **Active research** · August 2026 · Some components are experimental.

EBIS is a research runtime for causal discovery, evidence-backed decision support, trust/uncertainty estimation, and closed-loop stabilization — not a static engine simulator.

## What It Does

- Observes engine behavior and discovers candidate causal relationships (**DIFC**)
- Treats discovered relationships as hypotheses, not permanent knowledge
- Evaluates evidence, confidence, uncertainty, and knowledge gaps
- Selects and verifies actuator decisions in a closed loop
- Keeps physics, discovery, trust, and orchestration under clear authority boundaries

## Runtime Authority Architecture

| Layer | Responsibility |
|---|---|
| **Orchestrator** | Coordinates execution and canonical runtime state |
| **Calibration Hub** | Owns calibration values and controlled parameter evolution |
| **Theta Kernel** | Authoritative physics model |
| **Outputs Layer** | Standardized observations and derived metrics |
| **Observer** | Detects anomalies, residuals, and instability |
| **DIFC** | Discovers, evaluates, and refines causal relationships |
| **Trust Layer** | Scores evidence quality, confidence, uncertainty, and belief maturity |

## Verified Milestones

- **v227 forensic audit** (July 2026, boot `25e76ee6`) — reproducible causal structure across repeated DIFC runs, named uncertainty components, prediction verification (including an honest miss). Discovery/prediction only; trust stayed `0.00`.
- **v25 stabilization** (boot `39bc7861`) — DIFC discovery on `ca50`, 12-node actuator sweep, two live stabilization attempts. First failed verification; the system detected a stale graph, refreshed it, and the second attempt passed. Trust was reported as `WEAK` (`0.1673`), not high confidence.
- Fuel integration phase completed.

## Theoretical Foundation

**Causal Entropy Hypothesis (CEH):** entropy as the realized unfolding of causal structure, with explicit uncertainty and evidence-revisable knowledge. See [`causal_entropy_preprint_2026-06-06.pdf`](./causal_entropy_preprint_2026-06-06.pdf).

## Project Documents

- [`PROJECT_STATUS_AUGUST_2026.md`](./PROJECT_STATUS_AUGUST_2026.md) — current status and v25 closed-loop stabilization summary
- [`EBIS_Runtime_Stabilization_v25_Report.md`](./EBIS_Runtime_Stabilization_v25_Report.md) — verbatim v25 runtime transcript
- [`EBIS_v227_Annotated_Audit_Trail.pdf`](./EBIS_v227_Annotated_Audit_Trail.pdf) — annotated v227 forensic audit log
- [`EBIS_Comparative_Landscape_Research_Note.pdf`](./EBIS_Comparative_Landscape_Research_Note.pdf) — comparative landscape note
- [`LICENSE`](./LICENSE) — governing terms of use

## Related Project

[**AKE Runtime**](https://github.com/nayan9572/ake-runtime) is maintained separately. AKE provides architecture-knowledge and workbook-verification tooling and uses an EBIS workbook as a reference dataset. Integration is a future direction, not present coupling.

## Roadmap

1. Strengthen the evidence pipeline
2. Improve trust and uncertainty quantification
3. Plan the most informative next experiment
4. Formalize hypothesis-to-knowledge promotion
5. Validate across more operating regimes and real datasets

## Scope

EBIS is active research, not a production or certified tool. It is intended for transparent engineering decision support where uncertainty is shown rather than hidden.

> *"Reality remains the ultimate authority."*
