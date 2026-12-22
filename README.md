
# Madad | مداد — Modern Data Engineering Capstone

> From raw order events to reliable, traceable, and AI-ready data.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)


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

### Core Business Question

- At 09:00 UTC, what did we actually know about each eligible order?
- The objective is to provide the fulfilment team with a reliable view of order status at the decision cutoff, while preparing trustworthy point-in-time features for future shipment delay prediction.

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

### Project Scope

- This project covers the design, implementation, validation, and reconciliation of a local Mini-Lakehouse using synthetic order fulfilment data.
- The deliverable is a reliable data engineering pipeline that supports downstream analytics and future AI applications.
- The project does not include training a machine learning model, developing a user interface, or deploying a production system.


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

### Snapshot Grain and Eligibility

- Each Gold row represents one eligible order per snapshot date.

The composite key is:

`snapshot_day + order_id`

An order is eligible if it was created on the snapshot date and its creation event was known strictly before the cutoff.

The generated features include:

- Warehouse label.
- Order age in minutes.
- Known event count.
- Shipment status.
- Delivery status.

This ensures consistent feature granularity and prevents duplicate order-level snapshots.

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

- Google Colab.
- Internet connection for initial dependency installation.
- CPU runtime.
- Java 17 or 21, configured through the notebook setup.

No GPU, Docker, API keys, paid subscription, or external dataset is required.

### Clean-run Instructions

1. Open [Madad.ipynb](notebooks/Madad.ipynb).
2. Open the notebook in Google Colab.
3. Start a fresh CPU runtime.
4. Execute the Setup cells.
5. Execute Day 1 — Land the Data.
6. Execute Day 2 — Validate, Publish & Recover.
7. Execute Day 3 — Stream & Verify.
8. Execute the Technical Self-Check.
9. Review the generated quality report and validation outputs.

- All stages must be executed sequentially within the same runtime.
- A full Colab runtime reset may remove temporary Delta tables and streaming checkpoints. If this occurs, rerun the notebook from Setup.
- The synthetic dataset is generated automatically by the notebook.



## 12. Results & Validation

The Madad pipeline successfully passed all automated technical
checks across the three implementation stages.

### 12.1 Technical Self-Check Summary

| Metric | Actual Result |
|---|---|
| Automatically Verified Technical Points | 65/65 |
| Automated Success Rate | 100% |
| Total Automated Checks | 11 |
| Passed Checks | 11 |
| Failed Checks | 0 |
| Checker Revision | 2026-12-15 r2 |
| Execution Date | 22 December 2026 |
| Execution Time | 11:15:51 UTC |

### 12.2 Technical Validation by Stage

| Stage | Verified Points | Status |
|---|---:|---|
| Day 1 — Batch Ingestion & Bronze | 15/15 | PASS |
| Day 2 — Validation, Silver & Gold | 30/30 | PASS |
| Day 3 — Streaming & Reconciliation | 20/20 | PASS |
| **Total Automated Technical Points** | **65/65** | **PASS** |

### 12.3 Detailed Technical Checks

| Check | Validation | Score | Status |
|---|---|---:|---|
| T1.1 | Raw payload and source preservation | 5/5 | PASS |
| T1.2 | Source and Bronze reconciliation | 5/5 | PASS |
| T1.3 | ETL and ELT equivalence | 5/5 | PASS |
| T2.1 | Data contract and Quarantine | 6/6 | PASS |
| T2.2 | Silver uniqueness and replay auditing | 6/6 | PASS |
| T2.3 | Gold grain and warehouse join | 5/5 | PASS |
| T2.4 | Point-in-time feature cutoff | 7/7 | PASS |
| T2.5 | Quality gate and Gold version protection | 6/6 | PASS |
| T3.1 | Streaming ingestion and checkpoint | 8/8 | PASS |
| T3.3 | Independent batch-stream reconciliation | 6/6 | PASS |
| T3.4 | Feature parity and quality reporting | 6/6 | PASS |

### 12.4 Key Validation Findings

The automated technical checks verified:

- Preservation of raw data and source information.
- Consistency between ETL and ELT results.
- Correct classification of invalid and replayed events.
- Unique trusted business events in Silver.
- Correct Gold snapshot granularity.
- Strict point-in-time feature eligibility.
- Protection of previously published Gold data.
- Successful targeted rebuilding and version validation.
- Structured Streaming ingestion with checkpoint management.
- Consistency between independent batch and streaming results.
- Feature parity between bulk and single-order requests
  for O2 and O5.

### 12.5 Actual Data Quality Report

The final execution quality report is generated by the
Day 3 reconciliation process and saved as `run_report.json`.

[Insert actual generated JSON report here.]

### 12.6 Execution Evidence

The cumulative notebook contains the implementation,
execution outputs, validation assertions, and technical
self-check evidence.

### 12.7 Assessment Scope

The automated technical self-check verified 65 out of
65 available automated technical points.

The remaining 15 technical points require trainer review.
The 20 administrative points are assessed separately.

These results represent the technical validation of the
executed project and do not constitute the final
official workshop grade.



## 13. Key Engineering Decisions

### Why is a replay not a second event?

A replay represents another arrival of an existing business event, rather than a new business action.

For example, A16 repeats event E04 without changing its business fields.

Counting both arrivals as separate events would inflate event counts and produce misleading order features.

Therefore, both arrivals are preserved in Bronze, while only one trusted event is retained in Silver. The repeated arrival is recorded in Replay Audit.

### Why is E15 absent from the 09:00 feature row?

E15 occurred before 09:00 UTC but arrived after the snapshot cutoff.

Although it satisfies the data contract and belongs in Silver, it was not available to the system at the original decision time.

Including it in the 09:00 Gold snapshot would introduce data leakage.

This distinction ensures that the generated features represent what was genuinely known at the decision cutoff.

## 14. Project Limitations

- The project uses a small synthetic dataset rather than real production data.
- Streaming is simulated through local JSONL file drops, not a production message broker.
- The implementation runs in a local Google Colab CPU environment.
- Delta tables and streaming checkpoints are stored in temporary runtime storage.
- Execution times are local observations, not production performance benchmarks.
- The project does not demonstrate production scalability, infrastructure costs, or real-time SLA compliance.
- Bronze ingestion intentionally does not use a watermark to preserve all raw arrivals for auditing.
- The project prepares AI-ready features but does not train or evaluate a machine learning model.

  
## 15. Learning Outcomes

Through this project, I developed practical experience in:

- Modern data engineering architecture.
- Batch and incremental data processing.
- Data quality and governance.
- Data lineage and auditability.
- Point-in-time feature engineering.
- Data pipeline reliability and recovery.
- Reproducible development and version control.


## 16. Author & Acknowledgements

**Alanoud Almakadi**

- GitHub: [alanoudmk](https://github.com/alanoudmk)
- LinkedIn: [Alanoud Almakadi](https://www.linkedin.com/in/alanoud-almakadi/)


### Training Program

**Modern Data Engineering for AI Systems**

- Institution: [SDAIA Academy](https://github.com/SDAIAAcademy)
- Institution GitHub: 'https://github.com/SDAIAAcademy'
- Teaching Reference: AE-306
- Workshop Instructor: Meaad Saad Al-Marri
- Program Dates: 20–24 December 2026


### Attribution

This project is based on the Madad workshop starter notebook, synthetic dataset, and instructional materials prepared by Meaad Saad Al-Marri.

My contribution focuses on executing, understanding, documenting, and validating the provided data engineering pipeline, with implementation evidence recorded in my personal cumulative notebook.

The original workshop materials are acknowledged and are not presented as independently authored work.


