# Receipt Flow GCP

A serverless event-driven pipeline for receiving, storing and processing receipt events using Google Cloud.

This project demonstrates Cloud Run functions, Cloud Storage, Eventarc, Pub/Sub, Firestore, Secret Manager, IAM, Terraform and GitHub Actions.

## Problem

Companies often receive receipts or expense payloads from external systems, employees or vendors. The system should accept the incoming data quickly, keep the original payload for auditability, process it asynchronously and publish an event so other systems can react.

This project models that flow with a small but production-minded architecture:

```text
HTTP Function -> Cloud Storage -> Eventarc -> Processing Function -> Firestore + Pub/Sub -> Notification Function
```

## Architecture

```mermaid
flowchart LR
  A["HTTP Function: ingest receipt"] --> B["Cloud Storage: raw payload"]
  B --> C["Eventarc: storage finalized event"]
  C --> D["Processing Function"]
  D --> E["Firestore: processed state"]
  D --> F["Pub/Sub: receipt processed event"]
  F --> G["Notification Function"]
  D --> H["Cloud Logging"]
```

## Services Used

- Cloud Run functions for HTTP and event-driven functions.
- Cloud Storage for durable raw receipt payloads.
- Eventarc for routing Cloud Storage and Pub/Sub events to functions.
- Firestore for processed receipt state.
- Pub/Sub for asynchronous integration events.
- Secret Manager for sensitive runtime configuration.
- IAM and service accounts for least-privilege permissions.
- Terraform for infrastructure as code.
- GitHub Actions for CI/CD with Workload Identity Federation.

## Local Prerequisites

- Google Cloud CLI (`gcloud`)
- Node.js 22
- npm
- Terraform
- Git

## Initial GCP Setup

Choose a globally unique project id:

```bash
gcloud auth login
gcloud projects create receipt-flow-dev-YOUR_SUFFIX --name="Receipt Flow Dev"
gcloud config set project receipt-flow-dev-YOUR_SUFFIX
gcloud config set run/region us-central1
```

Enable the APIs used by the project:

```bash
gcloud services enable run.googleapis.com
gcloud services enable cloudbuild.googleapis.com
gcloud services enable artifactregistry.googleapis.com
gcloud services enable eventarc.googleapis.com
gcloud services enable pubsub.googleapis.com
gcloud services enable storage.googleapis.com
gcloud services enable firestore.googleapis.com
gcloud services enable secretmanager.googleapis.com
```

More setup details are available in [docs/setup-gcp.md](docs/setup-gcp.md).

## Concepts Demonstrated

- HTTP-triggered functions
- Event-driven functions
- CloudEvents
- Eventarc triggers
- Pub/Sub messaging
- Cloud Storage object events
- Firestore persistence
- IAM least privilege
- Secret Manager
- Infrastructure as Code
- CI/CD with GitHub Actions and Workload Identity Federation

## Production Considerations

This repository will document production-oriented concerns as the implementation evolves:

- idempotency for duplicated events;
- retries and dead-letter handling;
- least-privilege IAM;
- cold starts, timeout, memory and concurrency;
- environment variables vs Secret Manager;
- structured logs;
- cost control and cleanup;
- manual deployment vs Terraform vs CI/CD.

