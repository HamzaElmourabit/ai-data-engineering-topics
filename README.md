# Data & AI Engineering Topics

**A growing collection of practical notes, visual explanations, and project-oriented resources covering Data Engineering, Data Science, Machine Learning, MLOps, AIOps, and AI agent engineering.**

The goal is to connect the full lifecycle: building reliable data pipelines, preparing useful features, developing machine-learning models, and operating AI-enabled systems responsibly.

## Explore the topics

### 1. Data Engineering

Concepts for building dependable data platforms and pipelines.

- **ETL vs. ELT** — how extraction, transformation, and loading patterns differ.
- **Data Lake, Data Warehouse, and Lakehouse** — storage and analytics architectures.
- **Data Quality** — completeness, validity, consistency, freshness, and practical checks.
- **[Data Swamp](./topics/data-swamp/README.md)** — how unmanaged data accumulation can make a data lake difficult to discover, trust, and use.
- **[Data Stewardship](./topics/data-steward/README.md)** — the Data Steward role, key responsibilities, and the distinction between Data Owners, Stewards, and Custodians.
- **Data Governance** — ownership, policies, definitions, metadata, and quality responsibilities.
- **Apache Iceberg** — table formats, snapshots, schema evolution, time travel, and partitioning.
- **[Data Contracts](./topics/data-contracts/README.md)** — explicit agreements between data producers and consumers covering schema, semantics, quality expectations, ownership, service expectations, and change management.

**Available guides:**
- [Data Swamp — practical guide, lifecycle diagram, and health checklist](./topics/data-swamp/README.md).
- [Data Stewardship — roles, responsibilities, and practical checklist](./topics/data-steward/README.md).

- **[Data Mesh](./topics/data-mesh/README.md)** — a decentralized, domain-oriented approach built around data as a product, a self-serve platform, and federated computational governance.

### 2. Data Science & Machine Learning

Core ideas behind preparing data and evaluating models.

- **Feature Engineering** — creating and validating useful model inputs.
- **Data Leakage** — identifying information that would not legitimately be available at prediction time.
- **Overfitting and Underfitting** — understanding generalization and model complexity.
- **Model Evaluation** — choosing metrics and validation methods that match the problem.

*Status: topic notes will be added progressively.*

### 3. MLOps & Production AI

Practical concerns that arise when models move from experiments into real systems.

- **[Train–Serving Mismatch](./topics/train-serving-mismatch/README.md)** — keeping feature definitions and preprocessing consistent between training and inference.
- **Data Drift** — recognizing changes in incoming data distributions.
- **Concept Drift** — investigating changes in the relationship between features and outcomes.
- **Model Monitoring** — tracking input health, predictions, operational signals, and outcomes when labels are available.
- **Feature Stores** — managing reusable feature definitions and serving patterns.

Start with the detailed guide: **[Train–Serving Mismatch: guide, checklist, and diagrams](./topics/train-serving-mismatch/README.md)**.

### 4. AIOps — Artificial Intelligence for IT Operations

Applying AI, machine learning, and analytics to operational data to support monitoring, incident investigation, and IT service reliability.

- **[AIOps](./topics/aiops/README.md)** — an introductory guide covering telemetry sources, anomaly detection, event correlation, root cause analysis support, architecture, use cases, challenges, and related technologies.

Start with the guide: **[AIOps — concepts, architecture, examples, and good practices](./topics/aiops/README.md)**.

### 5. AI Agents & Tool Connectivity

Concepts for connecting AI applications and agents to external tools, APIs, and services.

- **[MCP vs UTCP](./topics/mcp-vs-utcp/README.md)** — compares the Model Context Protocol and Universal Tool Calling Protocol, including their architectures, tool discovery models, interoperability, and security considerations.

Start with the guide: **[MCP vs UTCP — connecting AI agents to external tools](./topics/mcp-vs-utcp/README.md)**.

## Featured resources

- [Data Stewardship guide](./topics/data-steward/README.md) — role distinctions, responsibilities, lifecycle, example, and checklist.
- [Data Swamp guide](./topics/data-swamp/README.md) — causes, consequences, prevention practices, and a data lake health checklist.
- [Train–Serving Mismatch guide](./topics/train-serving-mismatch/README.md) — concepts, validation checklist, and diagrams.
- [AIOps guide](./topics/aiops/README.md) — an introduction to AI-driven IT operations.
- [MCP vs UTCP guide](./topics/mcp-vs-utcp/README.md) — architecture and tool-connectivity comparison for AI agents.
- [Data Mesh guide](./topics/data-mesh/README.md) — principles, logical architecture, benefits, trade-offs, and an adoption checklist.
- [Data Contracts guide](./topics/data-contracts/README.md) — producer-consumer agreements, quality rules, ownership, compatibility, and practical adoption checklist.

The SVG diagrams in `assets/` are original explanatory illustrations used by the topic guides.

## Repository structure

```text
.
├── README.md
├── Train_Serving_Mismatch_Checklist_Corrected.pdf
├── assets/
│   ├── data-swamp-lifecycle.svg
│   ├── mismatch-points.svg
│   ├── monitoring-loop.svg
│   ├── parity-checklist.svg
│   ├── train-serving-flow.svg
│   └── validation-layers.svg
└── topics/
    ├── aiops/
    │   └── README.md
    ├── data-steward/
    │   └── README.md
    ├── data-swamp/
    │   └── README.md
    ├── data-mesh/
    │   └── README.md
    ├── mcp-vs-utcp/
    │   └── README.md
    └── train-serving-mismatch/
        └── README.md
```

## How this repository will grow

Each topic should aim to include:

1. A clear definition and why it matters.
2. A practical example or scenario.
3. Common mistakes and limitations.
4. A checklist, diagram, or small hands-on exercise where useful.
5. References to related topics and tools.

## Scope

This repository is an educational resource. Examples are illustrative and should be adapted to the requirements, data, and risks of each real-world system. A concept note is not a substitute for application-specific design, testing, or review.

## Related project

- [Train–Serving Mismatch repository](https://github.com/HamzaElmourabit/train-serving-mismatch) — the dedicated project page, if you want to explore the original standalone version.

---

**Topics will be added incrementally.** The focus is on clear explanations, accurate distinctions, and practical engineering lessons rather than a large list of definitions.
