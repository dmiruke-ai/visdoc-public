# VisDoc AWS Lambda Architecture

**Status:** Live as of 2026-05-09  
**Supersedes:** `docs/AWS_ARCHITECTURE.md` (that document described the earlier EC2 plan, now abandoned)  
**Account:** *(AWS account ID redacted)*
**Region:** us-east-1  
**Live URLs:**
- CloudFront UI: `https://d1gub3laivgf4x.cloudfront.net`
- API docs: `https://d1gub3laivgf4x.cloudfront.net/api/docs`
- API Gateway: `https://1ieie5ja6b.execute-api.us-east-1.amazonaws.com/`

**Cost at 1,000 docs/month:** $9.53/mo (well within $20 budget)

---

## Level 1 — AWS Service Topology

```
BROWSER
  │ HTTPS
  ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│  CloudFront Distribution  EACY4SVGO17K9  (PriceClass_100)                    │
│                                                                               │
│  Behaviour rules:                                                             │
│  /api/*  → API Gateway HTTP API (origin: 1ieie5ja6b.execute-api.us-east-1…) │
│  /*      → S3 bucket visdoc-frontend-prod (OAC; no public bucket policy)    │
│                                                                               │
│  index.html served: Cache-Control: no-cache,no-store,must-revalidate         │
│  static assets:     Cache-Control: public,max-age=31536000,immutable         │
└──────────────────────┬────────────────────────────────────────────────────────┘
                       │  /api/* forwarded
                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  API Gateway HTTP API                                                        │
│  (invoke URL: https://1ieie5ja6b.execute-api.us-east-1.amazonaws.com/)      │
│  Stage: $default (auto-deploy)                                               │
│  Routes: ANY /{proxy+} → Lambda visdoc-api                                  │
└──────────────────────┬───────────────────────────────────────────────────────┘
                       │  Lambda invocation (sync)
                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│  Lambda: visdoc-api  (Flask + Mangum + asgiref)                              │
│  Image: ECR visdoc/backend:lambda  (x86_64)                                 │
│  Memory: 512 MB  Timeout: 30s  No VPC                                       │
│  Entry: app.lambda_handler                                                   │
│  Routes implemented:                                                         │
│    GET  /health                                                              │
│    GET  /api/openapi.json                                                    │
│    GET  /api/docs         (Swagger UI, CDN-hosted swagger-ui-dist@5)         │
│    POST /api/documents/presign                                               │
│    POST /api/documents                       (presign alias)                 │
│    POST /api/documents/<id>/submit                                           │
│    POST /api/documents/upload                (small-file, <10 MB path)       │
│    GET  /api/documents                       (list, DynamoDB status-index)  │
│    GET  /api/documents/<id>                  (metadata)                     │
│    GET  /api/documents/<id>/status                                           │
│    GET  /api/documents/<id>/results                                          │
│    GET  /api/documents/<id>/file             (presigned S3 GET, 302)         │
│  Dependencies: flask, flask-cors, mangum, asgiref, boto3, PyMuPDF           │
└──────────────────────┬───────────────────────────────────────────────────────┘
     │DynamoDB read/write    │S3 presign/put    │SQS send
     ▼                       ▼                  ▼
┌────────────────┐  ┌─────────────────┐  ┌─────────────────────────────────┐
│  DynamoDB      │  │  S3             │  │  SQS visdoc-prod-processor      │
│  visdoc-prod-  │  │  visdoc-docs    │  │  Standard queue                 │
│  documents     │  │  (presigned URL │  │  visibility_timeout=360s        │
│  (see Level 3) │  │  handed to      │  │  receive_wait_time=20s          │
└────────────────┘  │  browser;       │  │  redrive → DLQ after 3 fails    │
                    │  browser PUTs   │  └────────────────┬────────────────┘
                    │  directly)      │                   │  SQS trigger (batch=1)
                    └─────────────────┘                   ▼
                                          ┌──────────────────────────────────────┐
                                          │  Lambda: visdoc-processor            │
                                          │  Image: ECR visdoc/backend:lambda    │
                                          │  Memory: 3,008 MB  Timeout: 300s     │
                                          │  No VPC                              │
                                          │  Entry: processor.lambda_handler     │
                                          │                                      │
                                          │  For PDF: PyMuPDF text extract →     │
                                          │    Bedrock Nova Micro (text model)   │
                                          │  For images: Bedrock Nova Lite       │
                                          │    (vision model, base64 inline)     │
                                          │                                      │
                                          │  Returns JSON:                       │
                                          │    {text, tables, entities,          │
                                          │     page_count}                      │
                                          └──────────────┬───────────────────────┘
                                                         │ S3 PUT results
                                                         │ DynamoDB UPDATE status
                                                         ▼
                                          ┌───────────────────────────────────┐
                                          │  S3 results/{id}/output.json      │
                                          │  DynamoDB status → "completed"    │
                                          │  DynamoDB results_key attr set    │
                                          └───────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│  Lambda: visdoc-notifier  (webhook fanout)                                   │
│  Memory: 256 MB  Timeout: 30s  No VPC                                       │
│  Entry: notifier.lambda_handler                                              │
│  Triggered by: SQS (completion notifications, separate from processor queue) │
│  Behaviour: reads DynamoDB webhook_url; fires HTTP POST (best-effort)        │
│  Note: Terraform provisions this Lambda; no SQS event source mapping to     │
│  a second queue defined in current main.tf — this is provisioned but        │
│  the trigger wire is not yet connected.                                      │
└──────────────────────────────────────────────────────────────────────────────┘

IAM Role: visdoc-lambda-execution
  AWSLambdaBasicExecutionRole (CloudWatch Logs)
  + s3:{GetObject,PutObject,DeleteObject,ListBucket} on visdoc-documents
  + sqs:{ReceiveMessage,DeleteMessage,GetQueueAttributes,SendMessage} on *
  + dynamodb:{GetItem,PutItem,UpdateItem,Query,Scan} on *
  + bedrock:InvokeModel on *
  + ssm:{GetParameter,GetParameters} on arn:…:parameter/visdoc/*

Bedrock models in use:
  BEDROCK_VISION_MODEL: amazon.nova-lite-v1:0   (images)
  BEDROCK_TEXT_MODEL:   amazon.nova-micro-v1:0  (PDF text structuring)

Build requirement (D16):
  docker build --platform linux/amd64 --provenance=false …
  Rationale: BuildKit default wraps in OCI image index; Lambda rejects manifest list.
  Must also be enforced in GitHub Actions: provenance: false in docker/build-push-action.
```

---

## Level 2 — Document Processing Pipeline

```
BROWSER
  │
  │ 1. POST /api/documents (JSON: {filename, content_type})
  ▼
Lambda: visdoc-api
  │ 2. DynamoDB PUT: {document_id, status: "pending_upload", s3_key, created_at}
  │ 3. s3.generate_presigned_url("put_object", Expires=300s)
  │ 4. Return {document_id, upload_url, s3_key}
  ▼
BROWSER
  │ 5. PUT file bytes to upload_url (S3 CORS allows PUT from CloudFront origin)
  │    → s3://visdoc-documents/uploads/{document_id}/{filename}
  │ 6. POST /api/documents/{document_id}/submit
  ▼
Lambda: visdoc-api
  │ 7. DynamoDB UPDATE status → "queued"
  │ 8. SQS send: {document_id, s3_key, filename}
  │ 9. Return {document_id, status: "queued"} HTTP 202
  ▼
SQS: visdoc-prod-processor (visibility_timeout=360s, long-poll 20s)
  │ batch_size=1, ReportBatchItemFailures enabled
  ▼
Lambda: visdoc-processor (3,008 MB, 300s timeout)
  │ 10. DynamoDB UPDATE status → "processing"
  │ 11. S3 GET uploads/{id}/{filename} → content bytes + ContentType header
  │
  │ Branch on ContentType:
  │
  │  ── If image (png/jpeg/tiff):
  │       Bedrock.invoke_model(amazon.nova-lite-v1:0)
  │       payload: {messages: [{role:user, content:[{image:{format,source:{bytes:b64}}},
  │                {text:"Extract all content...return JSON {text,tables,entities,page_count}"}]}]}
  │       parse: raw["output"]["message"]["content"][0]["text"] → JSON
  │
  │  ── If PDF:
  │       PyMuPDF fitz.open() → extract text per page → join
  │       Bedrock.invoke_model(amazon.nova-micro-v1:0)
  │       payload: {messages: [{role:user, content:[{text:"Structure this…{text,tables,entities,page_count}\n\n<text[:8000]>"}]}]}
  │       parse: raw["output"]["message"]["content"][0]["text"] → JSON
  │
  │ 12. S3 PUT results/{id}/output.json ← {text, tables, entities, page_count}
  │ 13. DynamoDB UPDATE status → "completed", results_key, page_count
  │
  │ On exception: DynamoDB UPDATE status → "failed", error=str(e)
  │              return {batchItemFailures:[{itemIdentifier: messageId}]}
  │              (SQS will redeliver; max_receive_count=3, then → DLQ)
  ▼
Browser polls: GET /api/documents/{id}/status  (every 2s)
  Lambda: visdoc-api
    DynamoDB GET → status string
    maps status → {completed_steps, current_step, pending_steps, progress %}
    returns until status == "completed" or "failed"
  ▼
Browser: GET /api/documents/{id}/results
  Lambda: visdoc-api
    DynamoDB GET → results_key
    S3 GET results_key → raw JSON
    reshapes raw → DocumentResults shape:
      {metadata:{filename,pages,...},
       content:{text:{full_text,page_count,...},
                tables:{count,tables:[{headers,rows}]},
                forms:{field_count:0,fields:{}},
                entities:{total_count,by_type}},
       summary:{tags:[],key_topics:[]},
       quality:{overall_confidence:0.9}}

Browser: GET /api/documents/{id}/file
  Lambda: visdoc-api
    S3 generate_presigned_url("get_object", s3_key, Expires=300s)
    return HTTP 302 → presigned URL
    (Used by PDF.js DocumentViewer to display original document)
```

---

## Level 3 — Data Stores

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  DynamoDB Table: visdoc-prod-documents                                       │
│  Billing: PAY_PER_REQUEST (on-demand)                                        │
│  PITR: enabled                                                               │
│                                                                               │
│  Primary key:   document_id (S)                    ← hash-only, no range key │
│                                                                               │
│  Attributes stored on each item:                                             │
│    document_id   S   UUID                                                    │
│    status        S   pending_upload | queued | processing | completed | failed│
│    filename      S                                                           │
│    s3_key        S   uploads/{id}/{filename}                                 │
│    created_at    S   ISO-8601 UTC                                            │
│    updated_at    S   ISO-8601 UTC                                            │
│    results_key   S   results/{id}/output.json  (set on completion)          │
│    page_count    N   integer as string  (set on completion)                  │
│    error         S   error message (set on failure)                          │
│    webhook_url   S   optional; used by notifier Lambda                       │
│    expires_at    N   epoch seconds; TTL = created_at + 90 days               │
│                                                                               │
│  GSI: status-index                                                           │
│    Hash key:  status (S)                                                     │
│    Range key: created_at (S)                                                 │
│    Projection: ALL                                                           │
│    Used by: GET /api/documents  (list completed docs, newest first, max 50) │
│                                                                               │
│  TTL attribute: expires_at (auto-delete after 90 days)                      │
│                                                                               │
│  Estimated cost at 1K docs/mo: $0.28/mo (free tier covers most requests)    │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│  S3 Bucket: visdoc-documents                                                 │
│                                                                               │
│  uploads/{document_id}/{filename}             original document              │
│    ContentType: application/pdf | image/png | image/jpeg | image/tiff       │
│    Written by: browser direct PUT via presigned URL                          │
│    Read by: visdoc-processor Lambda                                          │
│    CORS: allow PUT from CloudFront origin; allow GET (for presigned redirect)│
│                                                                               │
│  results/{document_id}/output.json            extraction output             │
│    ContentType: application/json                                             │
│    Written by: visdoc-processor Lambda                                       │
│    Read by: visdoc-api Lambda (GET /results endpoint)                        │
│    Shape: {text: str, tables: [{headers, rows}],                            │
│            entities: [{type, value}], page_count: int}                      │
│                                                                               │
│  (No embeddings in S3 in current live stack; D28 deferred)                  │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│  SQS Queue: visdoc-prod-processor                                            │
│  Dead-letter queue: visdoc-prod-processor-dlq (14-day retention)            │
│  visibility_timeout: 360s (> Lambda 300s timeout + buffer)                  │
│  message_retention: 86,400s (1 day)                                         │
│  long-polling: 20s                                                           │
│  redrive: maxReceiveCount=3 → DLQ                                           │
│                                                                               │
│  Message shape: {document_id, s3_key, filename}                             │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│  Absent from live Lambda stack (vs bare-metal)                               │
│                                                                               │
│  No PostgreSQL / RDS     — all metadata in DynamoDB                         │
│  No Redis / ElastiCache  — SQS replaces Celery/Redis broker                │
│  No Elasticsearch        — full-text search not implemented                 │
│  No pgvector             — semantic search not implemented (D28 deferred)   │
│  No MLflow               — no experiment tracking                           │
│  No Prometheus           — CloudWatch used instead (D9)                     │
│  No Grafana              — CloudWatch dashboards available instead          │
│  No Flower               — no task monitoring UI (DynamoDB holds job state) │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Feature Inventory

| Feature | Component | Trigger | Implementation Status | Notes |
|---|---|---|---|---|
| Document upload (presign + S3 PUT) | `app.py /api/documents/presign` | HTTP POST | Implemented | browser PUTs directly to S3; no Lambda body limit |
| Document upload (small-file fallback) | `app.py /api/documents/upload` | HTTP POST | Implemented | Lambda reads body + S3 PUT; hard limit ~10 MB from API GW |
| Queue processing job | `app.py /api/documents/<id>/submit` | HTTP POST | Implemented | sets DynamoDB status=queued + SQS send |
| Document status polling | `app.py /api/documents/<id>/status` | HTTP GET | Implemented | maps DynamoDB status to pipeline steps |
| Document list | `app.py /api/documents` | HTTP GET | Implemented | DynamoDB GSI status-index, max 50 completed |
| Document metadata | `app.py /api/documents/<id>` | HTTP GET | Implemented | DynamoDB get-item |
| PDF text extraction | `processor.py _pdf_to_text` | SQS | Implemented | PyMuPDF fitz; up to 8,000 chars sent to Bedrock |
| Image extraction | `processor.py _extract_image` | SQS | Implemented | Bedrock Nova Lite base64 inline |
| LLM structuring (PDF) | `processor.py _extract_pdf` | SQS | Implemented | Bedrock Nova Micro; JSON: {text,tables,entities,page_count} |
| LLM structuring (images) | `processor.py _extract_image` | SQS | Implemented | Bedrock Nova Lite; same JSON schema |
| Presigned file retrieval | `app.py /api/documents/<id>/file` | HTTP GET | Implemented | 302 redirect to S3 presigned GET URL (D26) |
| Extraction result delivery | `app.py /api/documents/<id>/results` | HTTP GET | Implemented | S3 read + reshape to DocumentResults |
| Webhook notification | `notifier.py lambda_handler` | SQS (provisioned) | Lambda implemented; SQS trigger not wired | best-effort HTTP POST on completion |
| Swagger UI | `app.py /api/docs` | HTTP GET | Implemented | CDN swagger-ui-dist@5, spec at /api/openapi.json |
| OpenAPI spec | `app.py /api/openapi.json` | HTTP GET | Implemented | OpenAPI 3.0.3, 9 paths |
| PDF viewer | React `DocumentViewer` + PDF.js | Frontend | Implemented | uses /file 302 redirect to S3 presigned URL |
| Processing pipeline UI | React `ProcessingPipeline` component | Frontend | Implemented | polls /status; maps steps from status string |
| Dashboard / document list | React `Dashboard` page | Frontend | Implemented | calls GET /api/documents |
| Upload UI | React `Upload` page | Frontend | Implemented | presign → S3 PUT → submit flow |
| Results UI | React `Results` page | Frontend | Implemented | renders text/tables/entities |
| Chat UI | React `Chat` page | Frontend | Scaffolded | UI exists; backend /chat/* routes not in Lambda |
| HITL review UI | React `HITLReview` page | Frontend | Scaffolded | UI exists; backend routes not in Lambda |
| Schemas UI | React `Schemas` page | Frontend | Scaffolded | UI exists; backend /schemas/* routes not in Lambda |
| Edit UI | React `Edit` page | Frontend | Scaffolded | UI exists; backend routes not in Lambda |
| Settings UI | React `Settings` page | Frontend | Implemented (local storage) | API key stored in localStorage |
| CI/CD (Lambda) | `.github/workflows/deploy-lambda.yml` | Git push | Implemented | triggers on infra/lambda/** or infra/frontend/src/** |
| OCR (Tesseract) | Not in Lambda image | — | Not implemented | removed from slim Lambda image (D13) |
| OCR (Google Vision) | Not in Lambda | — | Not implemented | replaced by Bedrock |
| Table extraction (Camelot) | Not in Lambda image | — | Not implemented | Bedrock returns table JSON instead |
| Structured table JSON | Bedrock output (partial) | SQS | Partial | raw {headers,rows} from LLM; no typed schema validation |
| Form field extraction | Not in Lambda | — | Not implemented | Bedrock extraction does not return form fields |
| NER / Entity recognition | Bedrock output (partial) | SQS | Partial | raw {type,value} list from LLM; no spaCy |
| Chart analysis | Not in Lambda | — | Not implemented | |
| Document classification | Not in Lambda | — | Not implemented | |
| Document validation | Not in Lambda | — | Not implemented | |
| Full-text search | Not implemented | — | Not implemented | |
| Semantic search / RAG | Not implemented | — | Not implemented | D28 deferred |
| Document Q&A (chat) | Not implemented | — | Not implemented | D28 deferred |
| Scheduled tasks | Not implemented | — | Not implemented | no EventBridge rules |
| Task monitoring | Not implemented | — | Not implemented | DynamoDB holds state; no admin UI |
| Metrics / dashboards | CloudWatch (free tier) | — | Basic (CloudWatch only) | Lambda built-in metrics; no custom dashboard deployed |
| Multi-tenancy | Not implemented | — | Not implemented | single-tenant; no Cognito/JWT authorizer |
| Row-level isolation | Not implemented | — | Not implemented | no tenant_id in DynamoDB partition key |
| Delete document | Not implemented | — | Not implemented | DELETE /api/documents/{id} not in app.py |
| Download results | Not implemented | — | Not implemented | download endpoint not in app.py |
| Grounding / bounding boxes | Not implemented | — | Not implemented | |
| Document versioning | Not implemented | — | Not implemented | |
| Annotations | Not implemented | — | Not implemented | |
| Page operations | Not implemented | — | Not implemented | |
