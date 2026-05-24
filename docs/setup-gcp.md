# GCP Setup

This document describes the manual setup for the learning phase of the project. The first implementation uses `gcloud` so each cloud concept is explicit before the infrastructure is automated with Terraform.

## Prerequisites

- A Google Cloud account.
- An active billing account.
- Google Cloud CLI installed and authenticated.
- A terminal with access to this repository.

## Project

Create a project id with a unique suffix:

```bash
gcloud auth login
gcloud projects create receipt-flow-dev-YOUR_SUFFIX --name="Receipt Flow Dev"
gcloud config set project receipt-flow-dev-YOUR_SUFFIX
gcloud config set run/region us-central1
```

`project_id` values are globally unique across Google Cloud, so `receipt-flow-dev` may already be taken.

## Billing

This project requires an active billing account because Cloud Run, Cloud Build, Artifact Registry, Cloud Storage and other services may require billing even for low-volume usage.

For this learning project, keep usage low and destroy resources when finished.

## Region

The recommended learning region is:

```text
us-central1
```

It is widely supported and commonly used in examples. A production system serving users in Brazil might evaluate `southamerica-east1` for latency, availability and cost.

## Required APIs

Enable the services used by the project:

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

## Verify Configuration

```bash
gcloud config list
gcloud services list --enabled
```

## Cleanup Reminder

Later deliveries will include concrete cleanup commands for Cloud Storage, Pub/Sub, Cloud Run functions, Eventarc triggers, Firestore, Secret Manager and Terraform-managed resources.

