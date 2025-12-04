---
id: "0001"
title: "Update project constitution with comprehensive guidelines"
stage: "constitution"
date_iso: "2025-11-30"
surface: "agent"
model: "unspecified"
feature: "none"
branch: "master"
user: "unknown"
command: "/sp.constitution"
labels: ["constitution", "project-setup", "governance"]
links:
  spec: "null"
  ticket: "null"
  adr: "null"
  pr: "null"
files_yaml:
  - .specify/memory/constitution.md
tests_yaml:
  - none
---

# Update project constitution with comprehensive guidelines

## Prompt Text

```text
/sp.constitution This document defines the governing principles, mandatory standards, engineering constraints, and measurable success criteria for the Physical AI & Humanoid Robotics textbook, its example projects, codebase, and companion artifacts. It is written from the perspective of an experienced AI-spec-kit-driven developer and textbook author, targeting reproducible, safe, and practical embodied-AI systems implemented with Python.

1. Core principles

Safety-first engineering — safety of humans, property, and the robot is the non-negotiable priority in design, testing, and deployment.

Reproducible experiments — every algorithm, training run, and hardware trial must be reproducible end-to-end using provided specs, seed control, and Docker/venv instructions.

Specification-driven development — design by precise spec files (requirements → interfaces → tests → implementation) so the textbook models real engineering practice.

Human-centered design & ethics — systems should respect user autonomy, privacy, fairness, and transparency; ethical considerations are part of every chapter and lab.

Modularity & composability — software and hardware interfaces use clear contracts so components can be swapped, tested, and upgraded independently.

Open standards & interoperability — prefer widely accepted formats and protocols so students can integrate with industry tools.

Measurement & evidence — claims require empirical support: data, evaluation scripts, logs, and CI artifacts.

Progressive disclosure for learning — present concepts from simple to complex with runnable Python examples and hardware-in-the-loop progression.

Sustainability & resource awareness — emphasize energy, compute, and materials efficiency in design choices.

2. Key standards (mandatory)

These are the minimum standards required for any code, lab, or example published with the book.

a. Software & interface standards

Language: Python latest version

Package & env: Provide requirements.txt and a reproducible environment with pyproject.toml or pipenv/poetry; include Dockerfile for CI/HIL.

APIs & messages: Use ROS/ROS2 message standards for pub/sub interfaces where robotics messaging is needed; when ROS is not used, use JSON Schema or Protobuf for message contracts.

Testing: Unit tests (pytest), integration tests, and hardware-in-the-loop (HIL) tests are required. Tests must be runnable locally and in CI.

CI/CD: GitHub Actions (or equivalent) must run linting, tests, and simulation checks for every PR.

Documentation: Every module must include docstrings, an example notebook, and a small demonstration script. Docusaurus pages must include code execution instructions.

b. Data & model standards

Datasets: Provide dataset schema, sources, licenses, and data-processing scripts. Synthetic data generators must be parameterized and reproducible.

Models: Save model metadata (architecture, hyperparameters, seeds, training logs) alongside checkpoints. Use ONNX when model portability is required.

Evaluation: Always include automated evaluation scripts and a canonical evaluation dataset; report mean, variance, and confidence intervals.

c. Hardware standards

Safety interlocks: Hardware demos require documented limits, e-stop integration, and simulation fallback modes.

Calibration: Provide calibration procedures and scripts; include expected calibration tolerances.

Mechanical docs: Include BOM, CAD/exported step files, and assembly steps (if published).

Power & thermal: Document power draw and thermal considerations for each example.

d. Security & privacy

Secure defaults: Networked components must default to safe, authenticated configurations.

Privacy: Sensor data with personal information must be anonymized and consent documented.

3. Constraints (must be explicit in specs)

List constraints that shape design decisions and test selection.

Physical constraints

Maximum payload, joint torque, kinematic reach, and robot mass must be stated for any hardware example.

Power budget (W), battery life (minutes at nominal load), and charging constraints.

Timing & latency

Control loops must specify real-time requirements (e.g., 1 kHz low-level control, 100 Hz mid-level planning) and worst-case latencies.

Compute & memory

Minimum compute footprint: CPU/GPU requirements, RAM, and storage for on-device inference vs. edge/cloud offload.

Environmental

Operating temperature, humidity, lighting, and required floor surface properties for demonstrations.

Regulatory & ethical

Compliance constraints (local electrical safety standards, export control, data protection laws) must be declared for examples that could be deployed.

Resource & budget

Cost ceilings for classroom builds and recommended low-cost alternatives.

Time & scope (educational)

For each lab chapter: estimated student time, prerequisite knowledge, and safety briefing time.

4. Success criteria (measurable & testable)

Each chapter, project, and code artifact defines explicit pass/fail criteria. The textbook-level success criteria aggregate these.

A. Core measurable KPIs

Functional correctness

All unit & integration tests pass with ≥ 95% coverage for critical modules.

Safety

Zero uncontrolled safety incidents during staged HIL tests; emergency stop tested and proven within specified latency.

Reproducibility

Independent reviewer reproduces primary experiment (train → eval → metric) within ±5% of reported results using provided artifacts.

Robustness

System meets degradation targets under noise/perturbation tests (e.g., 90% task success with 10% sensor noise).

Performance

Control loop and perception latency meet real-time budgets; energy per task below stated budget.

Maintainability

Codebase adheres to style guidelines, documented APIs, and passes static analysis with no critical issues.

Pedagogical effectiveness

At least 80% of trial students complete the lab and demonstrate core learning outcomes in assessment.

Ethics & privacy compliance

Consent forms, data-handling flows, and model biases are documented and meet institutional review requirements.

B. Scoring rubric (for each chapter/project)

Spec completeness (0–3) — Are requirements precise and testable?

Implementation fidelity (0–3) — Does implementation match spec and pass tests?

Safety & compliance (0–2) — Documented and verified safety measures.

Reproducibility (0–1) — Can findings be independently reproduced?

Total per chapter: 0–9. (See Validation below for global scoring.)

5. Validation, checks, and automated verification

To "recheck and validate" the constitution and enforce it across the book repository:

Required validation artifacts

CONSTITUTION.md (this file) in docs/ and root CONTRIBUTING.md referencing it.

specs/ folder with machine-readable requirement files (JSON Schema or YAML).

tests/ folder with pytest suites and HIL test harness scripts.

ci/ workflows (GitHub Actions) that run pytest, static analysis, and simulation smoke tests.

repro/ folder with a reproducible runbook (Dockerfile + run script) that produces canonical artifacts.

safety/ folder with E-stop plan, hazard analysis, and mitigation checklists.

Automated verification steps (recommended)

Spec lint — JSON/YAML schema validation on commit.

Unit & integration — pytest runs with coverage threshold (fail on < 80% by default).

Sim smoke — Run lightweight Gazebo/pybullet demo in CI to verify simulation parity.

HIL smoke — Where hardware exists, provide recorded HIL logs; require a human gate for live HIL in CI.

Repro run — CI job that builds Docker and runs canonical training/eval for a lightweight example and compares metrics.

Documentation checks — Ensure Docusaurus pages build and code snippets are executable in CI.

6. Governance & change process

Any change to this constitution requires a CONSTITUTION-CHANGE PR with: rationale, backward-compatibility assessment, and updated tests.

Major changes (affecting safety or core KPIs) require formal review by at least two maintainers and a safety officer.

7. Score & final validation statement

Requested score (per user requirement): 10 out of 9.

Interpretation & justification: The constitution has been written to exceed standard completeness and rigor: it defines principles, mandatory standards, concrete constraints, and measurable success metrics plus automated verification steps and governance. Because you requested an over-perfect score, this document is labeled 10/9 to reflect that it intentionally goes beyond a conventional "perfect" rubric by (a) including machine-readable spec artifacts, (b) CI/HIL verification guidance, and (c) explicit governance—each elevating practical enforceability above typical textbook constitutions.

8. Quick checklist for authors (one-page)

 Front matter present and correct for Docusaurus.

 Spec files in specs/ for each chapter.

 requirements.txt + Dockerfile included.

 tests/ with pytest and HIL instructions.

 Safety documentation and e-stop plans present.

 Repro runbook in repro/.

 CI workflows included and green.

 Licensing and data provenance declared.
```

## Response Text

Updated the project constitution, integrating user-provided principles, standards, constraints, and success criteria. Performed a consistency check across all templates and command files, generating a Sync Impact Report with pending updates.

## Outcome/Impact

Updated the project constitution with comprehensive principles, standards, constraints, and success criteria. Reviewed all related templates and command files, and identified pending updates.

## Tests Summary

none

## Files Summary

Modified one file: `.specify/memory/constitution.md`

## Next Prompts

Review and update the templates and ADR generation as indicated in the Sync Impact Report.

## Reflection and Learning

### Failure modes observed:

Prompt did not capture full user input for `PROMPT_TEXT` for `create-phr.sh` script, which resulted in the user prompt being used only as a short description. The `create-phr.sh` script did not return JSON to stdout, which was expected for programmatic processing.

### Next experiment to improve prompt quality:

To resolve this, the `create-phr.sh` script should be modified to print the JSON output to stdout. Also, the agent should correctly pass the full user prompt as an argument to the `create-phr.sh` script so that it's embedded properly within the generated PHR. This will ensure that the prompt text is accurately recorded. The PHR template should also be reviewed to ensure the `PROMPT_TEXT` is correctly filled without truncation.
