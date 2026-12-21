
# Madad | مداد — Modern Data Engineering Capstone

> From raw order events to reliable, traceable, and AI-ready data.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)


## 1. Project Overview

Madad is a hands-on data engineering capstone project developed during the Modern Data Engineering for AI Systems program at SDAIA Academy.

The project focuses on building a Mini-Lakehouse that transforms raw order fulfilment events into reliable, validated, and point-in-time datasets for downstream analytics and future AI applications.

The implementation follows the Medallion Architecture, progressively transforming raw data through Bronze, Silver, and Gold layers while maintaining data quality, traceability, and reproducibility.


## 2. Business Problem

Order fulfilment systems continuously generate events representing different stages of an order lifecycle, including creation, shipment, and delivery.

However, incoming data may contain:

- Duplicate and replayed events.
- Missing identifiers and invalid records.
- Conflicting event information.
- Late-arriving events.
- Invalid business sequences.
- Information unavailable at the original decision time.

These challenges can lead to inaccurate reporting, unreliable analytics, and data leakage in future machine learning applications.Madad addresses these by preserving raw evidence, validating incoming events, and generating reliable point-in-time order snapshots.

## 3. Target Beneficiaries

| Beneficiary | Value Delivered |
|---|---|
| Order Fulfilment Team | Reliable order status and operational visibility |
| Data Engineering Team | Traceable, reproducible data pipelines |
| Data Quality Team | Validation, quarantine, and replay auditing |
| Analytics Team | Consistent and trustworthy datasets |
| AI and ML Teams | Point-in-time features for future predictive modelling |

## 4. Project Objectives

- Design a Mini-Lakehouse using Medallion Architecture.
- Preserve original records and source information.
- Implement batch and incremental data ingestion.
- Compare ETL and ELT transformation approaches.
- Apply data contracts and validation rules.
- Handle duplicate, conflicting, and invalid events.
- Generate point-in-time features without data leakage.
- Protect published data through quality gates and recovery.
- Verify consistency between batch and streaming pipelines.
- Maintain reproducibility and technical documentation.

## 5. System Architecture

```mermaid
flowchart TD
    A["Source Data — JSONL Files"] --> B["Bronze — Raw Arrivals"]
    B --> C["Data Validation & Quality Rules"]
    C --> D["Silver — Trusted Events"]
    C --> E["Quarantine — Rejected Records"]
    C --> F["Replay Audit"]
    D --> G["Point-in-Time Feature Engineering"]
    G --> H{"Publishing Quality Gate"}
    H -->|Pass| I["Gold — Order Snapshots"]
    H -->|Fail| J["Preserve Last Valid Gold"]
    J --> K["Correct & Rebuild Affected Date"]
    K --> G
    I --> L["Analytics & Future AI Applications"]
```

### Medallion Architecture

| Layer | Responsibility |
|---|---|
| Bronze | Preserve all raw arrivals, original JSON payloads, and source filenames |
| Silver | Validate records and retain one trusted event per event ID |
| Gold | Generate order-level features using a strict decision-time cutoff |
| Quarantine | Isolate invalid or conflicting records with rejection reasons |
| Replay Audit | Track identical event replays without duplicating trusted events |

### Compute and Storage

The project separates data processing from persistent storage:

- **Apache Spark:** Executes data processing, filtering, and transformations.
- **Delta Lake:** Stores table data and maintains transaction logs.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Pipeline development |
| PySpark | Data processing and transformation |
| Delta Lake | Persistent table storage and transaction management |
| Spark Structured Streaming | Incremental file ingestion |
| JSON Lines | Raw event data format |
| Google Colab | Development and execution environment |
| Git & GitHub | Version control and project documentation |

## 7. Dataset

The project uses synthetic order fulfilment data provided through the workshop.

The dataset includes an initial batch of 12 arrivals and two additional file drops containing 5 arrivals. No external or real customer data is required.

### Data Dictionary

| Field | Description |
|---|---|
| arrival_id | Unique identifier of each incoming record |
| event_id | Identifier of the business event |
| order_id | Identifier of the associated order |
| warehouse | Warehouse identifier |
| event_type | Type of order lifecycle event |
| event_time | Timestamp when the event occurred |
| arrival_time | Timestamp when the event reached the system |
| batch_id | Identifier of the ingestion batch |

An order can have multiple events, and a single business event can have multiple arrivals.

## 8. Implementation Roadmap

The project is developed incrementally over three days using one cumulative notebook.

### Day 1 — Land the Data

**Focus: Data ingestion and Bronze implementation**

- Configure Spark and Delta Lake.
- Generate synthetic JSONL records.
- Ingest raw arrivals into Bronze.
- Preserve original payloads and source filenames.
- Compare ETL and ELT workflows.
- Verify storage persistence across Spark sessions.

**Key learning:** Raw data completeness does not necessarily mean data cleanliness. Bronze preserves what was received, while downstream layers determine what can be trusted.

### Day 2 — Validate, Publish & Recover

**Focus: Data quality, Silver and Gold implementation**

- Apply data contracts and validation rules.
- Separate invalid records into Quarantine.
- Identify identical replays and conflicting events.
- Build the validated Silver layer.
- Generate point-in-time Gold features.
- Implement publishing quality gates.
- Test failure recovery and targeted rebuilding.

**Key learning:** Reliable data pipelines must validate both technical data quality and business logic before publishing results.

### Day 3 — Stream & Verify

**Focus: Incremental ingestion and reconciliation**

- Process additional files using Structured Streaming.
- Maintain checkpoint-based ingestion.
- Verify safe replay without duplicate ingestion.
- Reconcile batch and streaming outputs.
- Compare individual and batch feature extraction.
- Generate the final data quality report.
- Execute the technical self-check.

**Key learning:** Pipeline reliability requires consistent results, reproducibility, and safe recovery across different processing approaches.

## 9. Point-in-Time Correctness

To prevent data leakage, Gold features include only events satisfying both conditions:

- Event time is strictly earlier than 09:00 UTC.
- Arrival time is strictly earlier than 09:00 UTC.

Events arriving exactly at or after the cutoff are excluded from that snapshot, even when they occurred earlier.

This ensures that downstream analytics and future AI models use only information that was genuinely available at the decision time.

## 10. Repository Structure

```text
Madad-Lakehouse/
├── README.md
└── notebooks/
    └── Madad.ipynb
```

The notebook contains the cumulative implementation, technical explanations, execution outputs, validation checks, and final assessment evidence.

## 11. Getting Started

### Prerequisites

- Google Colab account.
- Internet connection for initial dependency installation.
- CPU runtime.
- Java 17 or 21, configured through the notebook setup.

No GPU, Docker, API keys, paid subscription, or external dataset is required. Execute the notebook sequentially from Setup to Day 3 in a fresh runtime to reproduce the complete pipeline.

## 12. Results & Validation

The following reference values are used to verify the implementation against the workshop requirements.

Actual execution results will be documented progressively as each stage is completed.

### Day 1 — Bronze & ETL/ELT

| Validation Metric | Expected | Actual |
|---|---:|---|
| Initial source arrivals | 12 | Pending verification |
| Bronze records | 12 | Pending verification |
| Distinct qualifying orders | 3 | Pending verification |
| ETL result | O1, O2, O3 | Pending verification |
| ELT result | O1, O2, O3 | Pending verification |
| Storage persistence | Pass | Pending verification |

Evidence: [Notebook — Day 1](notebooks/Madad.ipynb), Bronze ingestion and ETL/ELT validation cells.

### Day 2 — Data Quality & Publishing

| Validation Metric | Expected | Actual |
|---|---:|---|
| Bronze arrivals | 12 | Pending |
| Unique valid Silver events | 9 | Pending |
| Quarantined records | 2 | Pending |
| Identical replays | 1 | Pending |
| Gold rows | 5 | Pending |
| Publishing rejection test | Pass | Pending |
| Targeted recovery test | Pass | Pending |

Evidence: [Notebook — Day 2](notebooks/Madad.ipynb), data quality, Gold publishing, and recovery cells.

### Day 3 — Streaming & Reconciliation

| Validation Metric | Expected | Actual |
|---|---:|---|
| Total Bronze arrivals | 17 | Pending |
| Unique valid Silver events | 12 | Pending |
| Quarantined records | 3 | Pending |
| Identical replays | 2 | Pending |
| Gold rows | 5 | Pending |
| New arrivals after checkpoint replay | 0 | Pending |
| Batch/streaming reconciliation | Pass | Pending |

Evidence: [Notebook — Day 3](notebooks/Madad.ipynb), streaming, reconciliation, and final quality report cells.

### Technical Self-Check

The final technical self-check will be executed after completing all three implementation stages.

The actual generated report will be retained in the notebook without modifying its results.

## 13. Learning Outcomes

Through this project, I aim to develop practical experience in:

- Modern data engineering architecture.
- Batch and incremental data processing.
- Data quality and governance.
- Data lineage and auditability.
- Point-in-time feature engineering.
- Data pipeline reliability and recovery.
- Reproducible development and version control.


## 14. Author & Acknowledgements

**Alanoud Almakadi**

Artificial Intelligence | Data Engineering | Digital Business Solutions

- GitHub: [alanoudmk](https://github.com/alanoudmk)
- LinkedIn: [Alanoud Almakadi](https://www.linkedin.com/in/alanoud-almakadi/)

### Training Program

**Modern Data Engineering for AI Systems**

- Institution: [SDAIA Academy](https://github.com/SDAIAAcademy)
- Teaching Reference: AE-306
- Workshop Instructor: Meaad Saad Al-Marri
- Program Dates: 20–24 December 2026


### Attribution

This project is based on the Madad workshop starter notebook, synthetic dataset, and instructional materials prepared by Meaad Saad Al-Marri.

My contribution focuses on executing, understanding, documenting, and validating the provided data engineering pipeline, with implementation evidence recorded in my personal cumulative notebook.

The original workshop materials are acknowledged and are not presented as independently authored work.


