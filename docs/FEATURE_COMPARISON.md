# VisDoc Feature Comparison: Bare-Metal vs AWS Lambda

**Bare-metal source:** `deployment/docker/docker-compose.yml` + `src/` codebase  
**AWS Lambda source:** `infra/lambda/` (live as of 2026-05-09)  
**Date produced:** 2026-05-10

Priority definitions:
- **P0** — blocks core product functionality (the product cannot be called a document processor without it)
- **P1** — required for production quality (important for reliability, security, or operational confidence)
- **P2** — nice-to-have / future feature (valuable but can ship without it at current scale)

---

## Core Processing Features

| Feature | Bare-Metal | AWS Lambda (live) | Gap? | Priority | Notes |
|---|---|---|---|---|---|
| Document upload | Flask multipart, gunicorn | Presign + S3 PUT direct; small-file multipart fallback | **Parity** (AWS ahead) | — | AWS approach eliminates 10 MB API GW cap for large files |
| Document upload size limit | No enforced limit (gunicorn body) | ~10 MB via /upload; unlimited via /presign | **Parity** | — | Presign is the recommended path |
| PDF text extraction | PyMuPDF + Tesseract (multi-engine) | PyMuPDF only (Bedrock handles structuring) | **Partial** | P0 | Bare-metal has multi-engine fallback; Lambda only uses PyMuPDF for text |
| Image/scan OCR — Tesseract | ocr-worker, pytesseract, 4 languages | Not implemented | **GAP** | P0 | Bedrock Nova Lite handles image docs, but without Tesseract's per-word confidence or multi-language depth |
| Image/scan OCR — TrOCR (handwriting) | ocr-worker, HuggingFace TrOCR | Not implemented | **GAP** | P1 | No handwriting support in Lambda stack |
| OCR — Google Cloud Vision | ocr-worker, conditional via env var | Not implemented | **GAP** | P2 | Optional cloud OCR fallback; not critical if Bedrock vision covers use cases |
| Image extraction (LLM vision) | ocr-worker → Vision LLM (OpenAI/Anthropic) | Bedrock Nova Lite | **Parity** | — | Different provider; Bedrock is IAM-auth (no key management) |
| PDF structuring (LLM) | llm-worker → GPT-4o | Bedrock Nova Micro | **Parity** | — | Nova Micro is cheaper; quality acceptable at this scale |
| Table extraction (structured) | Camelot (border + ML borderless) → PostgreSQL extracted_tables | Bedrock output: `[{headers, rows}]` raw array | **Partial** | P0 | Lambda has no typed schema validation, page number, or bbox. Raw LLM array may mis-parse complex tables. |
| Form field extraction | LayoutLMv2 + template matching → extracted_form_fields | Not implemented (Bedrock output has no form fields key) | **GAP** | P1 | Lambda results endpoint returns `forms: {field_count:0, fields:{}}` hardcoded |
| Chart analysis | chart_analyzer.py (CV + BLIP-2 + Vision LLM) | Not implemented | **GAP** | P2 | No chart type classification or data point extraction in Lambda |
| Named entity recognition | spaCy en_core_web_trf → extracted_entities | Bedrock output: `[{type, value}]` raw list | **Partial** | P1 | Lambda NER has no position offsets (start/end), no confidence scores, no custom entity patterns |
| Document classification (type) | BERT model → invoice/contract/medical/etc. | Not implemented | **GAP** | P1 | All documents treated as generic; no routing by type |
| Document validation | document_validator.py (type, size, virus, hash) | Not implemented | **GAP** | P1 | Lambda accepts any extension in ALLOWED_EXTENSIONS without content validation |
| Processing strategy planning | strategy_planner.py (per-type task selection) | Not implemented | **GAP** | P2 | Lambda runs same Bedrock path for all documents |
| Barcode detection | barcode_detector.py | Not implemented | **GAP** | P2 | Standalone agent, not in pipeline |
| Checkbox detection | checkbox_detector.py | Not implemented | **GAP** | P2 | Standalone agent |
| Signature detection | signature_detector.py | Not implemented | **GAP** | P2 | Standalone agent |
| Logo detection | logo_detector.py | Not implemented | **GAP** | P2 | Standalone agent |
| PII detection | pii_detector.py | Not implemented | **GAP** | P1 | No redaction or masking in Lambda |
| Document quality analysis | document_quality_analyzer.py | Not implemented (quality.overall_confidence hardcoded 0.9) | **GAP** | P1 | Lambda always returns 0.9 confidence |
| Layout detection | layout_detector.py | Not implemented | **GAP** | P2 | |
| Document structure analysis | document_structure_analyzer.py | Not implemented | **GAP** | P2 | |
| Image extraction (standalone) | image_extractor.py | Not implemented | **GAP** | P2 | |

---

## Storage & Retrieval

| Feature | Bare-Metal | AWS Lambda (live) | Gap? | Priority | Notes |
|---|---|---|---|---|---|
| Original file storage | MinIO `visual-documents` bucket (local) | S3 `visdoc-documents` (AWS-managed) | **Parity** | — | Same key layout: uploads/{id}/{filename} |
| Extracted result storage | PostgreSQL (typed tables) + MinIO JSON | DynamoDB (metadata) + S3 JSON (flat blob) | **Partial** | P0 | Lambda lacks typed per-table/entity/field rows; single JSON blob only |
| Result schema (typed) | 6 tables: extracted_text, _tables, _form_fields, _entities, _charts, _embeddings | S3 JSON: {text, tables:[{headers,rows}], entities:[{type,value}], page_count} | **GAP** | P0 | No structured.json; no per-field confidence; no page-level text breakdown beyond char count |
| Document list / index | PostgreSQL SELECT with filters | DynamoDB GSI status-index (completed only, max 50) | **Partial** | P1 | No filter by date range, category, or tenant. Max 50 hard limit. Only completed docs shown. |
| Document delete | PostgreSQL DELETE + MinIO remove | Not implemented | **GAP** | P1 | No DELETE /api/documents/{id} route |
| Result download (JSON/CSV) | /api/documents/{id}/download | Not implemented | **GAP** | P2 | |
| Document versioning | POST /documents/{id}/versions | Not implemented | **GAP** | P2 | Frontend UI exists but backend route absent |
| Annotations | CRUD /documents/{id}/annotations | Not implemented | **GAP** | P2 | Frontend UI exists but backend route absent |
| Document search (text) | Elasticsearch (--profile full) | Not implemented | **GAP** | P1 | ES is optional in bare-metal but designed; absent entirely in Lambda |
| Semantic search (vector) | pgvector HNSW via `services/vector_search.py` | Not implemented (D28 deferred) | **GAP** | P1 | pgvector fully implemented in bare-metal; Lambda has no vector store |
| PDF viewer | Not in docker-compose | PDF.js via presigned S3 GET URL (/file redirect) | **AWS ahead** | — | Lambda has this; bare-metal does not |

---

## AI / LLM Features

| Feature | Bare-Metal | AWS Lambda (live) | Gap? | Priority | Notes |
|---|---|---|---|---|---|
| LLM enrichment (summary, insights) | llm_enhancer.py → GPT-4o, rate_limit=100/m | Not as a separate enrichment step; Bedrock extraction in processor only | **GAP** | P1 | Lambda processor extracts structure; no summary/insights/tags/Q&A generation |
| Document Q&A (RAG) | DocumentQAService (pgvector + Ollama/OpenAI) | Not implemented (D28 deferred) | **GAP** | P1 | Fully implemented in bare-metal; /chat/* routes 404 in Lambda |
| Semantic search queries | vector_search.py + pgvector | Not implemented | **GAP** | P1 | |
| Document chat sessions | /chat/sessions CRUD | Not implemented | **GAP** | P2 | Frontend Chat page exists but hits 404 |
| Document embedding generation | generate_document_embeddings task (nlp queue) | Not implemented | **GAP** | P1 | pgvector HNSW indexing after completion; absent from Lambda pipeline |
| Schema-driven extraction | /schemas CRUD + /documents/{id}/extract | Not implemented | **GAP** | P2 | Frontend Schemas page exists but hits 404 |
| Multi-LLM comparison | multi_llm_comparator.py | Not implemented | **GAP** | P2 | |
| Section summarization | section_summarizer.py | Not implemented | **GAP** | P2 | |
| Mindmap generation | mindmap_generator.py | Not implemented | **GAP** | P2 | |
| Graph builder | services/graph_builder.py | Not implemented | **GAP** | P2 | |

---

## Infrastructure & Operations

| Feature | Bare-Metal | AWS Lambda (live) | Gap? | Priority | Notes |
|---|---|---|---|---|---|
| Async processing | Celery + Redis (4 queues, 10+ workers) | SQS + Lambda (3 functions) | **Parity** (different model) | — | Lambda model is event-driven; no worker pool management |
| Task retries | Celery retry with exponential backoff | SQS redrive (max 3 attempts → DLQ) | **Parity** | — | Both retry on failure; Lambda relies on SQS redrive |
| Scheduled tasks (Celery Beat) | celery-beat service | Not implemented | **GAP** | P1 | No EventBridge rules; no equivalent of periodic cleanup or re-processing |
| Task monitoring / job status | Flower UI :5555 | DynamoDB status field; no admin UI | **GAP** | P2 | DynamoDB is adequate for per-job status; Flower-equivalent admin endpoint not built |
| Metrics (Prometheus scrape) | Flask :9090 + celery worker metrics | Not implemented (CloudWatch only) | **Partial** | P1 | CloudWatch has Lambda invocations/duration/errors for free; no custom business metrics |
| Dashboards | Grafana :3000 (--profile monitoring) | Not implemented; CloudWatch available | **Partial** | P2 | CloudWatch dashboards are sufficient at this scale (D9) |
| Multi-tenancy (isolation) | PostgreSQL RLS + tenant_id on all tables | Not implemented | **GAP** | P1 | Single-tenant only; no Cognito JWT, no tenant_id in DynamoDB |
| Webhook notifications | Storage manager triggers webhook | notifier Lambda (provisioned; SQS trigger not wired) | **GAP** | P2 | Lambda is ready; trigger wire missing |
| CI/CD | Not in docker-compose | deploy-lambda.yml (GitHub Actions) | **AWS ahead** | — | Lambda has automated deployment; bare-metal is manual |
| Swagger UI | Not implemented | /api/docs (Swagger UI + OpenAPI 3.0.3) | **AWS ahead** | — | |
| HITL review workflow | No backend; frontend UI scaffolded | Not implemented | **GAP** | P2 | |
| Grounding / bounding boxes | visdoc/grounding/ package | Not implemented | **GAP** | P2 | |
| MLflow experiment tracking | mlflow env var set; service absent | Not implemented | **GAP** | P2 | Scaffolded in bare-metal, absent in Lambda |

---

## Summary Counts

| Category | Total features | Parity / AWS ahead | Partial | Gap |
|---|---|---|---|---|
| Core processing | 21 | 5 | 3 | 13 |
| Storage & retrieval | 14 | 4 | 3 | 7 |
| AI / LLM | 12 | 0 | 0 | 12 |
| Infrastructure & ops | 14 | 5 | 2 | 7 |
| **Total** | **61** | **14** | **8** | **39** |

**P0 gaps:** 3 (structured extraction results, result storage schema, PDF text multi-engine)  
**P1 gaps:** 14  
**P2 gaps:** 22  

---

## Gap Closure Plan — Both Directions

Two directions of parity gap exist. The AWS direction is the larger surface (39 gaps, 8 partials); the bare-metal direction is small (4 items where AWS is ahead). Both can be closed inside their respective constraints.

### Direction A — Closing AWS gaps (bare-metal → AWS)

The full sprint plan is in **`docs/AWS_PARITY_ROADMAP.md`** (471 lines). Summary:

| Sprint | Gaps closed | Effort | Cumulative cost |
|---|---|---|---|
| Baseline (live today) | — | — | **$9.53/mo** |
| Sprint 1 — structured extraction + LLM enrichment + CloudWatch dashboards | Gaps 1, 5, 8 (P0 + P1) | M + S + M | $9.85/mo |
| Sprint 2 — full-text search + lifecycle + admin endpoint | Gaps 2, 4, 7, 9 (P1) | M each | $9.85/mo |
| Sprint 3 — semantic search / RAG / chat | Gap 3 (P1) | L | $10.07/mo |
| Sprint 4 — multi-tenancy | Gap 6 (P1) | L | $10.12/mo |
| **All P0 + P1 closed** | | | **$10.12/mo** ($9.88 headroom under $20 ceiling) |

**Key technical levers** (excerpted from roadmap):
- **Structured extraction (Gap 1, P0):** split `processor.py` into 2 Bedrock prompts; emit `results/{id}/structured.json` alongside existing `output.json`; add `structured_key`, `table_count`, `entity_count`, `form_field_count` to DynamoDB; use Bedrock `converse` API `toolConfig` to enforce JSON schema. **No new infra.**
- **Full-text search (Gap 2, P1):** maintain an inverted-index manifest at `results/{id}/search-index.json`; query Lambda streams S3 keys via prefix scan. Avoids OpenSearch Serverless ($350/mo floor).
- **Semantic search / RAG (Gap 3, P1):** Bedrock Titan Embeddings at ingest → vectors stored as DynamoDB `B` attribute or S3 `.npy`; FAISS in-process at query time, rebuilt on cold start from DynamoDB. Chat sessions in new DynamoDB table with 30-day TTL. New `chat` Lambda + route.
- **Scheduled tasks (Gap 4, P1):** EventBridge cron rules → housekeeping Lambda (DLQ requeue, expired-doc cleanup, stuck-job sweep).
- **CloudWatch dashboards + alarms (Gap 5, P1):** **already shipped** in commit `34b86a4` (2026-05-10). Mark closed at next roadmap refresh.
- **Multi-tenancy (Gap 6, P1):** Lambda API Gateway authorizer reads API key → tenant_id from SSM; tenant_id stamped on every DynamoDB write; list/search/results endpoints filter by `tenant_id` GSI partition key.
- **Job monitoring (Gap 7, P2):** `/admin/jobs` HTML endpoint reading DynamoDB + SQS attributes; gated behind authorizer.
- **LLM enrichment (Gap 8, P1):** second Bedrock prompt after extraction produces `{summary, key_topics, tags, qa_pairs}` → written into `structured.json`.
- **Document delete (Gap 9, P1):** `DELETE /api/documents/{id}` → DynamoDB delete + S3 `delete_objects` on `uploads/{id}/*` and `results/{id}/*`.

**No-infra-change gaps:** 1, 8, 9 (code only). Largest single addition: Sprint 3 RAG (~$0.20/mo Titan Embeddings, new Lambda + DynamoDB table).

### Direction B — Closing bare-metal gaps (AWS → bare-metal)

Four items where AWS Lambda variant is ahead. All can land in one short sprint.

#### B1 — Presign + S3 PUT upload (eliminates 10 MB cap and Flask streaming pressure)

**Current bare-metal:** `app.py` `/api/v1/documents/upload` accepts multipart through Flask + gunicorn (4 worker threads). Bytes traverse Python; large uploads pin a worker.

**Target:**
1. Add `POST /api/v1/documents/presign` to `src/api/routes.py`:
   ```python
   import boto3
   s3 = boto3.client("s3", endpoint_url=os.environ["MINIO_ENDPOINT"],
                     aws_access_key_id=os.environ["MINIO_ACCESS_KEY"],
                     aws_secret_access_key=os.environ["MINIO_SECRET_KEY"])
   url = s3.generate_presigned_url("put_object",
       Params={"Bucket": "visual-documents", "Key": f"uploads/{doc_id}/{filename}"},
       ExpiresIn=900)
   ```
2. Add `POST /api/v1/documents/{id}/submit` — validates the upload exists in MinIO, writes the DB row, enqueues `process_document_chain1`.
3. Set MinIO CORS to allow PUT from the frontend origin (already-running MinIO has a CORS config command via `mc admin config`).
4. Frontend `api.ts` `uploadDocument()` mirrors the AWS implementation — presign → PUT → submit.

**Effort:** S (1 day). **Cost:** $0. **Files:** `src/api/routes.py`, `infra/frontend/src/services/api.ts`, MinIO startup config.

#### B2 — PDF viewer with presigned GET (already loaded via Flask `/file` route — partial)

**Current bare-metal:** `/api/v1/documents/{id}/file` exists and streams bytes through Flask. Works but proxies through Python.

**Target:** match AWS — return 302 to MinIO presigned GET URL so the browser fetches direct.
1. Replace stream response with:
   ```python
   url = s3.generate_presigned_url("get_object",
       Params={"Bucket": "visual-documents", "Key": doc.s3_key}, ExpiresIn=900)
   return redirect(url, code=302)
   ```
2. MinIO CORS must allow `GET` from the frontend origin.
3. Frontend already renders the PDF via PDF.js; no client change needed.

**Effort:** S (half day). **Cost:** $0. **Files:** `src/api/routes.py`, MinIO CORS.

#### B3 — GitHub Actions CI/CD for bare-metal

**Current bare-metal:** manual `docker compose build && docker compose up -d` on the host.

**Target:** auto-deploy on push to `master` affecting backend / frontend.

1. Add `.github/workflows/deploy-baremetal.yml`:
   - On push affecting `src/**`, `infra/docker/**`, `infra/frontend/src/**`.
   - Job 1: build backend image, push to GHCR (`ghcr.io/mirdattamir/visdoc-backend:sha-${{ github.sha }}`).
   - Job 2: build frontend image likewise.
   - Job 3: SSH to host via `appleboy/ssh-action` or use `DOCKER_HOST=ssh://...`; run `docker compose pull && docker compose up -d --no-deps backend frontend`.
2. Secrets needed: `BAREMETAL_HOST`, `BAREMETAL_SSH_KEY`, `GHCR_TOKEN` (`packages:write` on the repo's PAT).
3. Health-check step: `curl --fail http://${BAREMETAL_HOST}:8080/visdoc/api/v1/health` after deploy.

**Effort:** M (2 days). **Cost:** $0 (GHCR free for public repos; GitHub Actions free tier covers <1K docs/mo workload).
**Files:** `.github/workflows/deploy-baremetal.yml` (new).

#### B4 — Swagger UI at `/api/v1/docs`

**Current bare-metal:** no API documentation surface.

**Target:** match AWS approach (`/api/docs` serves Swagger UI from CDN + handwritten OpenAPI 3.0.3 spec). Two paths:

| Path | Effort | Trade-off |
|---|---|---|
| Handwritten spec + `flask-swagger-ui` | S (1 day) | Mirrors AWS exactly; spec drifts from code unless reviewed in PR |
| Refactor to `apiflask` or `flask-smorest` | L (1 week) | Spec auto-generated from route decorators; full schema validation; large refactor of existing routes |

**Recommended:** handwritten spec for parity (matches AWS path); revisit auto-gen if scope grows.

1. Add `infra/openapi/visdoc-openapi.yaml` (mirror of the AWS spec at `infra/lambda/openapi.yaml`, route paths adjusted from `/api/` to `/api/v1/`).
2. Add `/api/v1/openapi.json` Flask route returning the parsed YAML as JSON.
3. Add `/api/v1/docs` returning the Swagger UI HTML (same CDN bundle as AWS).
4. Pin spec version in PR template so it's reviewed alongside route changes.

**Effort:** S (1 day). **Cost:** $0. **Files:** `src/api/routes.py`, `infra/openapi/visdoc-openapi.yaml` (new).

### Direction B — Roll-up

| Item | Effort | Cost | Files touched |
|---|---|---|---|
| B1 — Presign upload | S | $0 | `src/api/routes.py`, `infra/frontend/src/services/api.ts`, MinIO CORS |
| B2 — Presigned PDF GET | S | $0 | `src/api/routes.py`, MinIO CORS |
| B3 — CI/CD pipeline | M | $0 | `.github/workflows/deploy-baremetal.yml` |
| B4 — Swagger UI | S | $0 | `src/api/routes.py`, `infra/openapi/visdoc-openapi.yaml` |
| **Total** | **~4–5 dev days** | **$0** | |

### Combined parity state after both directions

If both directions are completed, the two stacks become **functionally identical at the API surface**, with the differences reduced to:
- Hosting model (always-on Docker vs event-driven Lambda)
- Cost shape (~$60–80/mo bare-metal host + power, vs $10.12/mo AWS at <1K docs/mo)
- Failure modes (Celery retries vs SQS redrive)
- Data plane (PostgreSQL+pgvector typed schema vs DynamoDB+FAISS in-process)

The **only architectural feature** that doesn't have a clean cross-port is bare-metal's typed PostgreSQL result schema vs AWS's S3-blob-plus-DynamoDB-pointers approach. Closing AWS Gap 1 ("structured extraction results") narrows that to a storage-layout choice rather than a capability gap.
