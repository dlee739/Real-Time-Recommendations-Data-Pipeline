# Real‑Time Recommendations Data Pipeline on AWS

End‑to‑end data pipeline that powers product recommendations using a batch layer for ML training data, a vector database for embeddings, and a streaming layer for real‑time enrichment. Infrastructure is provisioned with Terraform; processing is implemented with AWS Glue and Lambda.

## Architecture

Batch (training data):

![Batch Architecture](images/recs-diagram-batch.drawio.png)

Streaming (real‑time enrichment):

![Streaming Architecture](images/recs-diagram-stream.drawio.png)

## What It Does

- Batch ETL (AWS Glue): Ingests MySQL OLTP data, joins customer/product/ratings, writes partitioned Parquet to S3 for model training.
- Vector DB (Amazon RDS PostgreSQL + pgvector): Stores user and item embeddings to power fast similarity search.
- Streaming (Kinesis → Firehose → Lambda): Enriches live user activity with recommendations and lands outputs to S3.

## Components

- Terraform modules: `terraform/modules/etl`, `terraform/modules/vector-db`, `terraform/modules/streaming-inference`
- Glue ETL script: `terraform/assets/glue_job/etl_job.py`
- Streaming transform Lambda: `terraform/assets/transformation_lambda/main.py`
- Embeddings import SQL: `sql/embeddings.sql`
- Diagrams: `images/`

## Prerequisites

- AWS account with permissions for RDS, Glue, S3, Kinesis, Lambda, IAM.
- Terraform and AWS CLI installed; credentials configured.
- Existing or accessible resources (provide or adapt as needed):
  - MySQL (RDS) with `classicmodels` schema and a `ratings` table.
  - S3 bucket for ML artifacts with embeddings at:
    - `s3://lee1579-ml-artifacts/embeddings/item_embeddings.csv`
    - `s3://lee1579-ml-artifacts/embeddings/user_embeddings.csv`
  - Kinesis Data Stream for activity events.
  - Inference API (Lambda URL) that supports endpoints used in `main.py`.

## Setup

1) Configure environment variables and upload the Glue script key to the scripts bucket:

```bash
source ./scripts/setup.sh
```

2) Initialize and deploy infrastructure:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

3) Run the batch ETL job (from AWS Console or CLI) and validate S3 output under the data lake bucket’s `ratings_ml_training/` prefix.

4) Create and load the vector DB:

- Get DB host from Terraform outputs, connect with psql, and run:

```sql
\i '../sql/embeddings.sql'
```

5) Start/validate streaming:

- Ensure Kinesis is producing records.
- Firehose invokes the transform Lambda; outputs appear in the recommendations bucket.

## Validation Checklist

- Glue job succeeds; partitioned Parquet files exist in the data lake bucket.
- Postgres contains `item_emb` and `user_emb` with vectors loaded.
- Streaming Lambda logs show activity; new files appear in the recommendations bucket (partitioned by time).

## Configuration Notes

- Prefix/region: change `de_project` or `AWS_DEFAULT_REGION` in `scripts/setup.sh` if needed.
- Buckets: script sets `scripts`, `datalake`, and `recommendations` buckets based on prefix and account/region. Embeddings SQL uses `lee1579-ml-artifacts` by default—adjust if you prefer a different bucket.
- Kinesis stream ARN and inference URL are pulled into Terraform via the setup script.

## Cleanup

Destroy provisioned resources:

```bash
cd terraform
terraform destroy
```

## Notes

- This repo focuses on the data plumbing and infra-as-code to support recommendations. The model itself is assumed to be trained externally; embeddings are expected in the ML artifacts bucket.

