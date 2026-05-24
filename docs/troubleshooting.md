# Troubleshooting

This document collects common setup, deployment and runtime issues for the project.

## Wrong Active Project

Before creating resources, confirm that `gcloud` is pointing to the expected project:

```bash
gcloud config get-value project
```

If it is wrong, set the correct project:

```bash
gcloud config set project receipt-flow-dev-YOUR_SUFFIX
```

## Wrong Region

This project uses `us-central1` for the learning environment.

Check the current Cloud Run region:

```bash
gcloud config get-value run/region
```

Set it if needed:

```bash
gcloud config set run/region us-central1
```

## API Not Enabled

If a command fails because a service is disabled, enable the matching API.

Example:

```bash
gcloud services enable run.googleapis.com
```

Useful APIs for this project:

```text
run.googleapis.com
cloudbuild.googleapis.com
artifactregistry.googleapis.com
eventarc.googleapis.com
pubsub.googleapis.com
storage.googleapis.com
firestore.googleapis.com
secretmanager.googleapis.com
```

## Billing Not Linked

Some Google Cloud services require billing, even for small experiments.

If resource creation or deployment fails with a billing-related message, open the Google Cloud Console and link a billing account to the project.

## Project ID Already Exists

GCP project ids are globally unique. If this fails:

```bash
gcloud projects create receipt-flow-dev
```

Use a suffix:

```bash
gcloud projects create receipt-flow-dev-YOUR_SUFFIX --name="Receipt Flow Dev"
```

## Authentication Expired

If `gcloud` says credentials are missing or expired, authenticate again:

```bash
gcloud auth login
```

For local application code that uses Google Cloud client libraries, also configure application default credentials:

```bash
gcloud auth application-default login
```

## Permission Denied

Permission errors usually mean the active user or runtime service account lacks a required IAM role.

Check the active account:

```bash
gcloud auth list
```

Later deliveries will document the exact service accounts and roles used by each function.

## Resource Name Conflicts

Some resources, such as Cloud Storage buckets, also require globally unique names.

If a bucket name already exists, add the project suffix:

```text
receipt-flow-dev-YOUR_SUFFIX-raw
```

## Cleanup

As the project evolves, cleanup commands will be documented for:

- Cloud Run functions;
- Eventarc triggers;
- Cloud Storage buckets;
- Pub/Sub topics;
- Firestore data;
- Secret Manager secrets;
- Terraform-managed resources.

