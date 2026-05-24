# Technical Decisions

## Use Cloud Run functions instead of legacy Cloud Functions

Cloud Run functions are the current function experience on Google Cloud and integrate with Cloud Run, Cloud Build, Artifact Registry and Eventarc.

This project uses that model so the repository reflects the modern GCP serverless path instead of stopping at a legacy hello world.

## Start with gcloud before Terraform

The project starts with manual `gcloud` deployment to make each cloud concept explicit before automating infrastructure with Terraform.

This makes the learning path clearer: first understand resources, triggers, logs and permissions; then encode them as infrastructure.

## Use us-central1 for learning

The `us-central1` region is widely supported and commonly used in examples and tutorials.

For a real workload, region choice should consider latency, compliance, service availability and cost.

## Keep raw and processed data separate

Cloud Storage stores raw receipt payloads. Firestore stores processed receipt state.

This keeps the original input available for audit and reprocessing while giving the application a queryable representation of the result.

## Publish events after processing

The processing function publishes a Pub/Sub event after a receipt is processed.

This avoids coupling downstream actions, such as notifications or reporting, directly to the processing function.

