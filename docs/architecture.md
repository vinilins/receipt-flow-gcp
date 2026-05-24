# Architecture

## Goal

Receive receipt payloads through an HTTP endpoint, store raw data in Cloud Storage, process storage events asynchronously, persist processed state in Firestore and publish processing events to Pub/Sub.

## Initial Architecture

```mermaid
flowchart LR
  A["HTTP Function: ingest receipt"] --> B["Cloud Storage bucket: raw receipts"]
  B --> C["Eventarc trigger: object finalized"]
  C --> D["Processing Function"]
  D --> E["Firestore: receipts collection"]
  D --> F["Pub/Sub topic: receipt-processed"]
  F --> G["Notification Function"]
```

## Runtime Flow

1. A client sends a receipt payload to the HTTP function.
2. The HTTP function validates the minimum required fields and stores the original payload in Cloud Storage.
3. Cloud Storage emits an object finalized event.
4. Eventarc routes the event to the processing function.
5. The processing function reads the raw receipt, validates and normalizes it.
6. The processed state is saved in Firestore.
7. A `receipt-processed` event is published to Pub/Sub.
8. The notification function consumes the Pub/Sub event and records the final action in logs.

## Data Boundaries

Cloud Storage keeps the raw source of truth for audit and reprocessing.

Firestore keeps the queryable state that the system understood after processing.

Pub/Sub carries integration events so future consumers can react without changing the processing function.

## Why Event-Driven

The HTTP function should respond quickly and avoid doing all work in a single request. Splitting ingestion, processing and notification makes the system easier to retry, observe and evolve.

