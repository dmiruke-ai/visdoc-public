# VisDoc — Architecture Reference

**Document scope:** Technical reference for engineers joining the project.
Covers both deployment targets: the Hetzner bare-metal VPS and the AWS
serverless stack.

**Last updated:** 2026-05-10

---

## Table of Contents

1. [Section 1 — Bare-Metal Architecture (Hetzner VPS)](#section-1-bare-metal-architecture)
   - Component diagram
   - Data flow diagram
   - End-to-end process flow
   - Key design decisions

2. [Section 2 — AWS Architecture (Serverless)](#section-2-aws-architecture)
   - Component diagram
   - Data flow diagram
   - End-to-end process flow
   - Key design decisions

---

# Section 1: Bare-Metal Architecture

**Live URL:** `https://95.216.28.183:7443/visdoc/`
**Host:** Hetzner VPS (single server, Docker Compose)
**Stack:** nginx → Flask/Gunicorn → Celery workers → Redis → PostgreSQL +
pgvector, MinIO, Ollama (local LLMs)

---

## 1.1 Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│  HETZNER VPS — 95.216.28.183  (Docker network: visual-doc-network)  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  nginx  :7443 (HTTPS/TLS)                                    │   │
│  │  /visdoc/      → static files (React, /var/www/visdoc/dist/) │   │
│  │  /visdoc/api/  → proxy_pass localhost:5007 (Gunicorn)        │   │
│  │  client_max_body_size 50M                                    │   │
│  └──────────────────┬───────────────────────────────────────────┘   │
│                     │ reverse proxy                                  │
│                     ▼                                                │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │  Flask API  :5007 / Gunicorn (4 workers, 120s timeout)       │   │
│  │  :9090 — Prometheus metrics endpoint                          │   │
│  │  Role: HTTP handler, task dispatch, DB reads for results      │   │
│  └──────┬─────────────────────────────────────────────────────┬─┘   │
│         │ CELERY_BROKER_URL redis://redis:6379/0              │     │
│         │ CELERY_RESULT_BACKEND redis://redis:6379/1          │     │
│         ▼                                                     │     │
│  ┌───────────────────────────────────────────────────────┐    │     │
│  │  Redis  :6379                                         │    │     │
│  │  DB 0 = task broker   DB 1 = result backend           │    │     │
│  │  maxmemory 1 GB, eviction: allkeys-lru                │    │     │
│  └───┬──────┬──────┬──────┬────────────────────────┬────┘    │     │
│      │      │      │      │                         │         │     │
│      ▼      ▼      ▼      ▼                         ▼         │     │
│  ┌──────┐┌──────┐┌─────┐┌─────────────┐  ┌──────────────┐   │     │
│  │ ocr  ││ extr ││ nlp ││ llm-worker  │  │ celery-beat  │   │     │
│  │worker││worker││work ││ queue=llm   │  │ scheduled    │   │     │
│  │conc=4││conc=3││conc=││ conc=1      │  │ tasks        │   │     │
│  │      ││      ││  2  ││ rate=100/m  │  └──────────────┘   │     │
│  └──┬───┘└──┬───┘└──┬──┘└─────────────┘                     │     │
│     │       │       │                                         │     │
│     └───────┴───────┴─────────────┐                          │     │
│                                   ▼                          │     │
│  ┌────────────────────────────────────────────────────────┐  │     │
│  │  PostgreSQL  :5432   DB: visual_doc_processor          │  │     │
│  │  Extension: pgvector (HNSW index, vector(384))         │  │     │
│  │  Tables: documents, extracted_text, extracted_tables,  │  │     │
│  │          extracted_entities, document_embeddings, ...  │  │     │
│  │  Row Level Security: tenant_id on all tables           │  │     │
│  └────────────────────────────────────────────────────────┘  │     │
│                                                               │     │
│  ┌──────────────────────┐  ┌─────────────────────────────┐   │     │
│  │  MinIO  :9000        │  │  Ollama  (host process)      │   │     │
│  │  Console :9001       │  │  llava-phi3:latest (vision)  │   │     │
│  │  bucket: visual-docs │  │  nomic-embed (embeddings)    │   │     │
│  │  S3-compat API       │  │  :11434                      │   │     │
│  └──────────────────────┘  └─────────────────────────────┘   │     │
│                                                               │     │
│  ── monitoring profile (optional) ────────────────────────── │     │
│  ┌────────────────────┐  ┌──────────────────────────────┐    │     │
│  │  Prometheus :9091  │  │  Grafana  :3000              │    │     │
│  │  scrapes Flask     │  │  datasource: Prometheus      │    │     │
│  │  :9090 endpoint    │  │                              │    │     │
│  └────────────────────┘  └──────────────────────────────┘    │     │
│                                                               │     │
│  ┌────────────────────────────────────────────────────────┐  │     │
│  │  Flower  :5555 — Celery task monitor UI                │◄─┘     │
│  │  (known issue: Redis disconnected in last observation) │        │
│  └────────────────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 1.2 Data Flow Diagram — Document Upload and Processing

```
BROWSER
  │
  │  1. HTTPS POST /visdoc/api/documents/upload  (multipart, up to 50 MB)
  ▼
┌──────────────────────────────────────────────────────────────────────┐
│  nginx  :7443                                                         │
│  SSL termination → proxy_pass → localhost:5007                        │
│  proxy_read_timeout 300s                                              │
└──────────────────────────────┬───────────────────────────────────────┘
                               │
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Flask API / Gunicorn                                                 │
│  2. Write to /tmp/uploads/ (upload-temp volume)                       │
│  3. PUT → MinIO: uploads/{doc_id}/{filename}                          │
│  4. INSERT INTO documents (status='pending')                          │
│  5. Celery apply_async: process_document_pipeline                     │
│  6. Return {document_id, status: "pending"}                           │
└──────────────────────────────┬───────────────────────────────────────┘
                               │ Redis DB 0 (Celery broker)
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│  STAGE 1 — Sequential tasks                                           │
│                                                                       │
│  validate_document  [queue: extraction]                               │
│    → GET from MinIO → file type / size / hash checks                 │
│    → UPDATE documents SET status='valid', num_pages=N                │
│                                                                       │
│  classify_document  [queue: nlp]                                      │
│    → BERT model → invoice|contract|medical|legal|general             │
│    → UPDATE documents SET category=X                                 │
│                                                                       │
│  plan_processing_strategy  [queue: extraction]                        │
│    → SELECT num_pages, file_size → StrategyPlanner                   │
│    → UPDATE documents SET processing_strategy=JSON                   │
└──────────────────────────────┬───────────────────────────────────────┘
                               │ Celery group() → parallel chord
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│  STAGE 2 — Parallel extraction                                        │
│                                                                       │
│  ┌────────────────────┐  ┌────────────────────┐                      │
│  │ process_ocr        │  │ extract_tables      │                      │
│  │ [queue: ocr]       │  │ [queue: extraction] │                      │
│  │ Tesseract primary  │  │ Camelot border-based│                      │
│  │ TrOCR fallback     │  │ ML borderless detect│                      │
│  │ Vision LLM fallback│  └────────────────────┘                      │
│  └────────────────────┘                                               │
│  ┌────────────────────┐  ┌────────────────────┐                      │
│  │ extract_forms      │  │ analyze_charts      │                      │
│  │ [queue: extraction]│  │ [queue: extraction] │                      │
│  │ LayoutLMv2 + Vision│  │ CV + BLIP-2         │                      │
│  └────────────────────┘  │ + Vision LLM        │                      │
│                           └────────────────────┘                      │
└──────────────────────────────┬───────────────────────────────────────┘
                               │ chord callback
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│  STAGE 3 — Aggregate, NLP, LLM, store                                 │
│                                                                       │
│  aggregate_extraction_results  [queue: extraction]                    │
│    → merge OCR, tables, forms, charts into full_text                 │
│                                                                       │
│  recognize_entities  [queue: nlp]                                     │
│    → spaCy en_core_web_trf → PERSON, ORG, DATE, MONEY, LOC          │
│    → INSERT INTO extracted_entities                                   │
│                                                                       │
│  continue_with_llm_enhancement  [queue: llm]                          │
│    → Ollama (llava-phi3 / nomic-embed) or OpenAI GPT-4o              │
│    → summary, key insights, Q&A index, tags                          │
│                                                                       │
│  finalize_document_storage  [queue: extraction]                       │
│    → StorageManager: INSERT to PostgreSQL + PUT to MinIO             │
│    → UPDATE documents SET status='completed'                         │
│    → generate_document_embeddings.delay()  [queue: nlp]              │
│       pgvector HNSW index via Ollama nomic-embed                     │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 1.3 End-to-End Process Flow — User Uploads a PDF

1. Browser sends HTTPS POST to `https://95.216.28.183:7443/visdoc/api/documents/upload` with the PDF as multipart form data (max 50 MB enforced by nginx).

2. nginx terminates TLS and forwards the request to the Flask/Gunicorn process on port 5007, with a 300s proxy timeout to accommodate long uploads.

3. Flask writes the uploaded file to the `/tmp/uploads/` volume, then uploads it to MinIO at `uploads/{doc_id}/{filename}`.

4. Flask inserts a record into PostgreSQL `documents` table with `status='pending'` and returns the `document_id` and status to the browser.

5. Flask enqueues a `process_document_pipeline` Celery task on Redis DB 0. The browser can immediately start polling `/api/documents/{id}/status`.

6. Celery picks up the task and runs Stage 1 sequentially: `validate_document` (extraction queue), `classify_document` (nlp queue), `plan_processing_strategy` (extraction queue). Each task updates the `documents` row in PostgreSQL.

7. Stage 2 runs as a Celery chord: four worker tasks execute in parallel across the `ocr`, `extraction`, and `nlp` queues — OCR via Tesseract/TrOCR/Vision-LLM, table extraction via Camelot, form field extraction via LayoutLMv2, chart analysis via BLIP-2. All results are stored in their respective PostgreSQL tables.

8. The chord callback fires Stage 3: results are aggregated, spaCy NER runs in-process, the LLM worker sends the text to Ollama (local) or OpenAI for summarisation and insight extraction, and `finalize_document_storage` writes the combined output to PostgreSQL and MinIO.

9. After storage, `generate_document_embeddings` runs asynchronously on the `nlp` queue: text chunks are embedded with Ollama `nomic-embed` and stored in `document_embeddings` as `vector(384)` with an HNSW index — enabling semantic search and RAG via pgvector.

10. The browser polling `/api/documents/{id}/status` reads the `status` column from PostgreSQL. When it reaches `completed`, the browser fetches `/api/documents/{id}/results` to display extracted text, tables, entities, and embeddings.

---

## 1.4 Key Design Decisions

- **Docker Compose on a single VPS** — chosen for simplicity and zero infrastructure overhead. A single `docker compose up` starts all 13 containers. No Kubernetes, no orchestrator. Appropriate for a research/demo workload with a single operator.

- **nginx as the TLS terminator** — nginx handles HTTPS on port 7443, SSL offload, static file serving from `/var/www/visdoc/dist/`, and reverse proxying to Gunicorn. Separating TLS from the Python app avoids complexity in Flask and enables 50 MB upload limits to be enforced at the proxy layer.

- **Celery + Redis for async processing** — PDF processing is CPU-intensive and can take minutes. Celery lets Flask return immediately (HTTP 202) while workers process in the background. Redis is used as both the task broker (DB 0) and result backend (DB 1) with a 1 GB memory cap and LRU eviction.

- **Specialised worker queues** — four separate queues (`ocr`, `extraction`, `nlp`, `llm`) allow independent concurrency tuning per task type. OCR gets 4 workers; the LLM queue gets 1 with a 100/min rate limit to avoid runaway API costs.

- **Celery chord for parallel extraction** — OCR, table extraction, form extraction, and chart analysis are CPU-independent and run in parallel via a chord group. The chord callback fires Stage 3 only after all four complete, guaranteeing consistent aggregation.

- **PostgreSQL + pgvector** — a single database stores both relational metadata (documents, entities, tables) and vector embeddings (document_embeddings). This avoids an additional vector-database service. Row Level Security provides multi-tenant isolation at the engine layer with no app-level filter needed.

- **MinIO as local S3** — provides an S3-compatible API on the same host. The same boto3/S3 client code works against MinIO locally and against AWS S3 in the cloud stack, enabling code reuse without environment-specific branches.

- **Ollama for local LLMs** — Ollama runs `llava-phi3` for vision tasks and `nomic-embed` for embeddings as host processes (not containers). This eliminates GPU pass-through complexity in Docker while keeping LLM inference on-premise with zero API cost.

- **Prometheus + Grafana (optional profile)** — monitoring containers are gated behind `--profile monitoring` so they don't consume resources on constrained hosts. Flask exposes a `/metrics` endpoint on port 9090 scraped by Prometheus.

---

# Section 2: AWS Architecture

**Live URL:** `https://d1gub3laivgf4x.cloudfront.net/visdoc/`
**Account:** 610751227008 — InferloopDev / us-east-1
**Stack:** CloudFront → S3 (frontend) + API Gateway → Lambda (Flask+Mangum) →
SQS → Lambda processor → S3 (documents) + DynamoDB, Bedrock (Nova Micro/Lite)
**Estimated cost:** $9.53/month at 1,000 docs/month

---

## 2.1 Component Diagram

```
BROWSER
  │ HTTPS
  ▼
┌──────────────────────────────────────────────────────────────────────┐
│  CloudFront Distribution  EACY4SVGO17K9  (PriceClass_100)           │
│                                                                      │
│  Cache behaviour rules:                                              │
│  /*      ──► S3 visdoc-frontend-prod  (OAC, no public bucket)      │
│              index.html: Cache-Control: no-cache,no-store           │
│              assets:     Cache-Control: public,max-age=31536000     │
│  /api/*  ──► API Gateway HTTP API (origin: execute-api.us-east-1)  │
└──────────────────────┬───────────────────────────────────────────────┘
                       │ /api/* forwarded (HTTPS)
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│  API Gateway HTTP API                                                │
│  Route: ANY /{proxy+} → Lambda visdoc-api                           │
│  Stage: $default (auto-deploy)                                       │
└──────────────────────┬───────────────────────────────────────────────┘
                       │ synchronous Lambda invocation
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Lambda: visdoc-api                                                  │
│  Image: ECR visdoc/backend:lambda  (x86_64, --provenance=false)     │
│  Memory: 512 MB    Timeout: 30s    No VPC                           │
│  Runtime adapter: Flask + Mangum + asgiref                          │
│                                                                      │
│  Routes:                                                             │
│  POST /api/documents          → presign S3 upload URL               │
│  POST /api/documents/{id}/submit → enqueue to SQS                  │
│  POST /api/documents/upload   → small-file path (<10 MB)           │
│  GET  /api/documents          → list (DynamoDB GSI status-index)   │
│  GET  /api/documents/{id}     → metadata (DynamoDB get-item)       │
│  GET  /api/documents/{id}/status  → polling endpoint               │
│  GET  /api/documents/{id}/results → S3 read + reshape              │
│  GET  /api/documents/{id}/file    → 302 presigned S3 GET           │
│  GET  /api/docs               → Swagger UI                          │
│  GET  /api/openapi.json       → OpenAPI 3.0.3 spec                 │
│  GET  /health                 → health check                        │
└───────┬──────────────────────────────────────────────────┬──────────┘
        │ DynamoDB read/write                              │ SQS send
        ▼                                                  ▼
┌──────────────────────┐                    ┌─────────────────────────┐
│  DynamoDB            │                    │  SQS visdoc-prod-       │
│  visdoc-prod-        │                    │  processor              │
│  documents           │                    │  visibility_timeout=360s│
│  GSI: status-index   │                    │  long-poll 20s          │
│  TTL: 90 days        │                    │  DLQ after 3 failures   │
│  PITR enabled        │                    └────────────┬────────────┘
└──────────────────────┘                                 │ SQS trigger
                                                         │ batch=1
                                                         ▼
                                          ┌──────────────────────────┐
                                          │  Lambda: visdoc-processor │
                                          │  Image: ECR (same image)  │
                                          │  Memory: 3,008 MB         │
                                          │  Timeout: 300s  No VPC   │
                                          │                           │
                                          │  PDF path:                │
                                          │   PyMuPDF text extract   │
                                          │   → Bedrock Nova Micro   │
                                          │     (amazon.nova-micro-  │
                                          │      v1:0)               │
                                          │                           │
                                          │  Image path:              │
                                          │   base64 encode          │
                                          │   → Bedrock Nova Lite    │
                                          │     (amazon.nova-lite-   │
                                          │      v1:0)               │
                                          │                           │
                                          │  Output JSON:             │
                                          │   {text, tables,          │
                                          │    entities, page_count}  │
                                          └────────────┬─────────────┘
                                                       │ S3 PUT results
                                                       │ DynamoDB UPDATE
                                                       ▼
                                          ┌──────────────────────────┐
                                          │  S3: visdoc-documents    │
                                          │  uploads/{id}/{filename} │
                                          │  results/{id}/output.json│
                                          └──────────────────────────┘

┌──────────────────────────────────────────────────────────────────────┐
│  Lambda: visdoc-notifier  (provisioned, trigger not yet wired)       │
│  Memory: 256 MB   Timeout: 30s                                       │
│  Reads DynamoDB webhook_url → HTTP POST on completion (best-effort)  │
└──────────────────────────────────────────────────────────────────────┘

IAM Role: visdoc-lambda-execution
  AWSLambdaBasicExecutionRole (CloudWatch Logs)
  s3:{GetObject,PutObject,DeleteObject,ListBucket} on visdoc-documents
  sqs:{ReceiveMessage,DeleteMessage,GetQueueAttributes,SendMessage}
  dynamodb:{GetItem,PutItem,UpdateItem,Query,Scan}
  bedrock:InvokeModel
  ssm:{GetParameter,GetParameters} on /visdoc/* only
```

---

## 2.2 Data Flow Diagram — Document Upload and Processing

```
BROWSER
  │
  │  1. POST /api/documents  {filename, content_type}
  ▼
Lambda: visdoc-api
  │  2. DynamoDB PUT: {document_id, status:"pending_upload",
  │                    s3_key, created_at}
  │  3. s3.generate_presigned_url("put_object", Expires=300s)
  │  4. Return {document_id, upload_url, s3_key}
  ▼
BROWSER
  │  5. PUT file bytes directly to S3 via upload_url
  │     → s3://visdoc-documents/uploads/{doc_id}/{filename}
  │     (S3 CORS allows PUT from CloudFront origin)
  │  6. POST /api/documents/{doc_id}/submit
  ▼
Lambda: visdoc-api
  │  7. DynamoDB UPDATE status → "queued"
  │  8. SQS SendMessage: {document_id, s3_key, filename}
  │  9. Return {document_id, status:"queued"}  HTTP 202
  ▼
SQS: visdoc-prod-processor
  │  (visibility_timeout=360s, long-poll 20s)
  │  batch_size=1, ReportBatchItemFailures enabled
  ▼
Lambda: visdoc-processor  (3,008 MB, 300s timeout)
  │  10. DynamoDB UPDATE status → "processing"
  │  11. S3 GetObject uploads/{id}/{filename} → bytes + ContentType
  │
  │  ── If application/pdf:
  │       PyMuPDF fitz.open() → extract text per page → join
  │       Bedrock InvokeModel(amazon.nova-micro-v1:0)
  │       payload: {messages:[{role:user, content:[{text:
  │         "Structure this…return JSON\n\n<text[:8000]>"}]}]}
  │
  │  ── If image (png/jpeg/tiff):
  │       Bedrock InvokeModel(amazon.nova-lite-v1:0)
  │       payload: {messages:[{role:user, content:[
  │         {image:{format,source:{bytes:b64}}},
  │         {text:"Extract all content…return JSON"}]}]}
  │
  │  Both paths parse: raw["output"]["message"]["content"][0]["text"]
  │  → JSON: {text, tables:[{headers,rows}],
  │           entities:[{type,value}], page_count}
  │
  │  12. S3 PUT results/{id}/output.json
  │  13. DynamoDB UPDATE status → "completed", results_key, page_count
  │
  │  On exception:
  │      DynamoDB UPDATE status → "failed", error=str(e)
  │      return {batchItemFailures:[{itemIdentifier: messageId}]}
  │      (SQS redelivers; max_receive_count=3, then → DLQ)
  ▼
Browser polls: GET /api/documents/{id}/status  (every 2s)
  Lambda: visdoc-api
  │  DynamoDB GET → status string
  │  maps to {completed_steps, current_step, pending_steps, progress%}
  │  returns until status == "completed" or "failed"
  ▼
Browser: GET /api/documents/{id}/results
  Lambda: visdoc-api
  │  DynamoDB GET → results_key
  │  S3 GET results_key → raw JSON
  │  reshape → DocumentResults:
  │    {metadata:{filename,pages,...},
  │     content:{text:{full_text,page_count},
  │              tables:{count,tables:[{headers,rows}]},
  │              entities:{total_count,by_type}},
  │     summary:{tags:[],key_topics:[]},
  │     quality:{overall_confidence:0.9}}
  ▼
Browser: GET /api/documents/{id}/file  (PDF viewer)
  Lambda: visdoc-api
  │  S3 generate_presigned_url("get_object", s3_key, Expires=300s)
  │  return HTTP 302 → presigned URL
  └─► PDF.js DocumentViewer renders the original document
```

---

## 2.3 End-to-End Process Flow — User Uploads a PDF

1. Browser POSTs `{filename, content_type}` to `/api/documents`. CloudFront forwards `/api/*` traffic to API Gateway, which invokes `visdoc-api` Lambda synchronously.

2. `visdoc-api` writes a new item to DynamoDB (`status: "pending_upload"`) and calls `s3.generate_presigned_url` for a PUT operation expiring in 300 seconds. Returns the presigned URL and `document_id` to the browser.

3. Browser PUTs the raw file bytes directly to S3 using the presigned URL. This bypasses Lambda entirely, removing the 10 MB API Gateway body limit and eliminating Lambda execution costs for the upload itself. S3 CORS is configured to allow PUT from the CloudFront origin.

4. Browser POSTs to `/api/documents/{id}/submit`. `visdoc-api` updates DynamoDB to `status: "queued"` and calls `SQS.send_message` with `{document_id, s3_key, filename}`. Returns HTTP 202 immediately.

5. SQS delivers the message to `visdoc-processor` Lambda (visibility timeout 360s, longer than the 300s Lambda timeout). The processor updates DynamoDB to `status: "processing"`, then fetches the file from S3.

6. For PDFs, PyMuPDF extracts text per page. Up to 8,000 characters are sent to Bedrock Nova Micro with a prompt requesting structured JSON output (`{text, tables, entities, page_count}`). Nova Micro is a text-only model — cheaper and faster than vision models for clean PDF text.

7. For images (PNG, JPEG, TIFF), the file is base64-encoded and sent inline to Bedrock Nova Lite as a vision model request. Nova Lite handles charts, scanned images, and non-PDF documents.

8. The processor writes the structured JSON to `s3://visdoc-documents/results/{id}/output.json` and updates DynamoDB to `status: "completed"` with `results_key` and `page_count`.

9. If the processor throws any exception, DynamoDB is updated to `status: "failed"` with the error message, and the SQS message is returned as a batch item failure. SQS redelivers up to 3 times; on the fourth failure it routes to the dead-letter queue.

10. The browser polls `/api/documents/{id}/status` every 2 seconds. `visdoc-api` reads the DynamoDB `status` attribute and maps it to a pipeline progress shape (completed steps, current step, pending steps, percentage).

11. When `status == "completed"`, the browser fetches `/api/documents/{id}/results`. `visdoc-api` reads `results_key` from DynamoDB, fetches the JSON from S3, reshapes it into the `DocumentResults` schema, and returns it to the browser.

12. The browser renders the extracted text, tables, and entities. For PDF viewing, it calls `/api/documents/{id}/file`, which returns an HTTP 302 to a presigned S3 GET URL (300s TTL), which PDF.js uses to stream the original document.

---

## 2.4 Key Design Decisions

- **Lambda over EC2 for the demo/production stack** — Lambda eliminates the always-on compute cost ($0 when idle). At 1,000 docs/month the total stack costs $9.53 versus $16.52 for the EC2 variant. The tradeoff is a 30s API timeout limit and cold starts, both acceptable for an async processing workflow.

- **Flask + Mangum** — the bare-metal stack runs Flask. Mangum wraps Flask in an ASGI adapter so the same application code runs on Lambda with API Gateway HTTP API events without rewriting routes. This keeps both deployment targets in sync.

- **Presigned S3 upload (browser-direct PUT)** — API Gateway imposes a 10 MB payload limit; Lambda adds a 6 MB base64 limit. Large PDFs would fail on a Lambda-proxied upload. By issuing a presigned S3 URL, the browser uploads directly to S3 at full bandwidth with no intermediary. Lambda only handles the lightweight presign request.

- **SQS as the async broker** — Celery + Redis is replaced by SQS + Lambda. SQS is fully managed, scales to zero, costs $0.00/month at low volume (first 1M requests free), and provides at-least-once delivery with a dead-letter queue. The `visdoc-processor` Lambda is triggered by SQS events at `batch_size=1` to isolate failures per document.

- **DynamoDB for metadata** — PostgreSQL is not needed for the single-tenant Lambda stack. DynamoDB is serverless, on-demand priced ($0.28/month at 1K docs), and provides a `status-index` GSI for listing documents by status and creation time. TTL on `expires_at` auto-deletes records after 90 days.

- **Bedrock Nova Micro for PDF text, Nova Lite for images** — Nova Micro is the cheapest text model available in Bedrock (well within FinOps budget) and sufficient for structuring clean PDF text. Nova Lite adds vision capability for image inputs. Neither requires Tesseract, Camelot, or spaCy to be bundled in the Lambda image, keeping the container slim (D13 decision).

- **OCI manifest flag (`--provenance=false`)** — BuildKit wraps multi-arch builds in an OCI image index (manifest list). Lambda's container runtime rejects manifest lists and expects a single-platform manifest. The `--provenance=false` flag disables the wrapper. This must be enforced in both local builds and GitHub Actions (`provenance: false` in `docker/build-push-action`).

- **CloudFront with two origins** — a single CloudFront distribution serves both the React SPA (from S3 via OAC) and the API (from API Gateway). Path-based routing `/api/*` → API Gateway; everything else → S3. This avoids cross-origin issues, lets the browser use a single hostname, and keeps HTTPS management centralised.

- **No VPC for Lambda** — running Lambda without a VPC means all AWS service calls (S3, DynamoDB, SQS, Bedrock, SSM) traverse AWS's internal network at $0 networking cost. A VPC would require NAT Gateway ($32/month) for Lambda to reach the internet. Because the Lambda stack has no RDS or ElastiCache, there is nothing that requires VPC placement.

- **GitHub Actions + ECR for CI/CD** — the workflow in `.github/workflows/deploy-lambda.yml` triggers on pushes to `infra/lambda/**` or `infra/frontend/src/**`. It builds the container image for `linux/amd64`, pushes to ECR, and updates the Lambda function code. OIDC is used (no long-lived AWS keys in GitHub secrets).

---

## Appendix: Stack Comparison at a Glance

| Dimension           | Bare-Metal (Hetzner VPS)      | AWS Serverless (Lambda)        |
|---------------------|-------------------------------|--------------------------------|
| Compute             | Gunicorn 4 workers (always-on)| Lambda (pay-per-invocation)    |
| Task queue          | Celery + Redis                | SQS                            |
| Object storage      | MinIO (local S3-compat)       | Amazon S3                      |
| Database            | PostgreSQL + pgvector         | DynamoDB (no vector search yet)|
| LLM inference       | Ollama local (llava-phi3)     | Bedrock Nova Micro/Lite        |
| OCR                 | Tesseract / TrOCR / Vision LLM| Bedrock (no Tesseract)         |
| Monitoring          | Prometheus + Grafana          | CloudWatch                     |
| Multi-tenancy       | PostgreSQL RLS                | Not implemented (single-tenant)|
| Semantic search     | pgvector HNSW (RAG)           | Deferred (D28)                 |
| Est. cost @ 1K docs | $0 (fixed VPS fee)            | $9.53/month                    |
| Cold start          | None                          | ~1–3s (container image)        |
| Upload size limit   | 50 MB (nginx)                 | Unlimited (presigned S3 PUT)   |
| CI/CD               | Manual                        | GitHub Actions + ECR           |
