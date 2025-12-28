# projeto-varejo
🏗️ Architecture Overview

The pipeline follows a layered architecture, separating responsibilities to improve reliability and scalability.

High-level flow:

Data Generation

Synthetic orders are generated using Faker.

Raw Layer

Raw data is persisted to ensure no data loss.

Staging & Validation

Basic validations and standardizations are applied.

Transformation Layer

Data is transformed into normalized analytical tables.

Analytical Storage

Final tables are loaded into PostgreSQL.

Orchestration

All steps are orchestrated using Apache Airflow.

This design enables:

Reprocessing (backfill)

Idempotent executions

Clear data lineage

🗂️ Project Structure
project/
│
├── dags/
│   └── orders_pipeline_dag.py      # Airflow DAG definition
│
├── src/
│   ├── generators/                 # Synthetic data generation
│   ├── validators/                 # Data validation rules
│   ├── transformers/               # Data transformations
│   └── loaders/                    # Database load logic
│
├── data/
│   ├── raw/                        # Raw persisted data
│   └── processed/                  # Processed datasets
│
├── docker/                         # Docker and environment setup
│
├── README.md


Even though this is a local project, the structure mirrors what would be used in a production-grade data platform.

🧱 Data Model

The analytical layer is built using a normalized relational model.

Main entities:

customers

orders

order_items

Key design decisions:

Surrogate primary keys

Foreign keys to enforce referential integrity

Separation of transactional and descriptive attributes

This model supports common analytical use cases such as:

Order volume over time

Revenue per customer

Average order value

Item-level analysis

🔄 Data Generation Strategy

Synthetic data is generated using the Faker library to simulate realistic scenarios:

Unique order and customer identifiers

Coherent timestamps

Variable order sizes and values

Order lifecycle statuses

The generation logic intentionally mimics real-world imperfections, such as:

Variable volumes per execution

Multiple items per order

This approach helps validate pipeline robustness and data quality rules.

🧪 Data Quality & Validation

Before loading data into the analytical layer, the pipeline applies basic quality checks:

Mandatory field validation

Type standardization

Deduplication logic

Consistency between orders and order items

These validations represent the minimum baseline expected in production pipelines.

⛓️ Orchestration with Airflow

Apache Airflow is used to orchestrate the entire pipeline.

DAG characteristics:

Task-level separation (generation, validation, load)

Explicit dependencies

Retry and failure handling

Designed for idempotent executions

Backfill-ready

The DAG simulates a daily batch pipeline, commonly used in retail and financial reporting environments.

🐘 Data Storage (PostgreSQL)

PostgreSQL is used as the analytical database due to:

Strong relational support

ACID compliance

Wide adoption in enterprise environments

The pipeline loads:

Raw/staging data for traceability

Final analytical tables for consumption

▶️ How to Run Locally
Prerequisites

Docker

Docker Compose

Python 3.10+

Steps

Clone the repository

Start the environment using Docker

Access Airflow UI

Trigger the DAG manually

Detailed commands and environment variables are documented in the docker/ folder.

🔍 Observability & Reliability

The pipeline includes:

Structured logging

Clear error propagation

Deterministic task behavior

In a production environment, this design could be extended with:

Alerting (Slack, Email)

Data quality frameworks

Monitoring dashboards

🚀 Future Improvements

Possible next steps to evolve this project:

Introduce dbt for transformations

Add cloud storage (S3 / GCS)

Implement CI/CD

Introduce streaming ingestion

Add data quality frameworks

👤 Author

Julio Torres
Senior Data & Analytics Professional
Focused on building scalable, reliable data solutions for retail and financial services.