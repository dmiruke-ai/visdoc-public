[![Live UI](https://img.shields.io/badge/Live%20UI-CloudFront-b48cff?style=for-the-badge)](https://d1gub3laivgf4x.cloudfront.net/visdoc/)
[![API Docs](https://img.shields.io/badge/API%20Docs-Swagger%20UI-5fc77a?style=for-the-badge)](https://d1gub3laivgf4x.cloudfront.net/api/docs)
[![License](https://img.shields.io/badge/License-BSL%201.1-orange.svg?style=for-the-badge)](LICENSE)

# VisDoc

**PDF → Semantic Knowledge Graph**

VisDoc is a document intelligence platform that turns unstructured PDFs into semantically navigable knowledge graphs. A hybrid Python/Rust core handles high-performance parsing; an LLM-assisted pipeline (Bedrock Nova Lite) constructs a multi-level hierarchy navigable from a React frontend with interactive graph visualisation, RAG-powered chat, and full-text search.

---

## Live Demo

| Interface | URL |
|-----------|-----|
| Web UI | https://d1gub3laivgf4x.cloudfront.net/visdoc/ |
| Swagger UI | https://d1gub3laivgf4x.cloudfront.net/api/docs |
| OpenAPI spec | https://d1gub3laivgf4x.cloudfront.net/api/openapi.json |
| Health check | https://d1gub3laivgf4x.cloudfront.net/api/health |

### Quick API Usage

```bash
# Upload a PDF (presign → PUT)
PRESIGN=$(curl -s -X POST https://d1gub3laivgf4x.cloudfront.net/api/documents/presign \
  -H "Content-Type: application/json" \
  -d '{"filename":"sample.pdf","content_type":"application/pdf"}')
DOC_ID=$(echo $PRESIGN | python3 -c "import sys,json;print(json.load(sys.stdin)['document_id'])")
PUT_URL=$(echo $PRESIGN | python3 -c "import sys,json;print(json.load(sys.stdin)['upload_url'])")
curl -X PUT "$PUT_URL" -H "Content-Type: application/pdf" --data-binary @sample.pdf
curl -X POST https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID/submit

# Poll until completed
curl https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID/status

# Get results (text, tables, entities, graph)
curl https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID/results

# Get semantic graph
curl https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID/graph

# Full-text search
curl "https://d1gub3laivgf4x.cloudfront.net/api/search?q=neural+network"

# Chat with a document (RAG)
SESSION=$(curl -s -X POST https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID/chat/sessions | python3 -c "import sys,json;print(json.load(sys.stdin)['session_id'])")
curl -s -X POST https://d1gub3laivgf4x.cloudfront.net/api/chat/$SESSION/messages \
  -H "Content-Type: application/json" \
  -d '{"message":"What are the main findings?"}'

# Delete a document
curl -X DELETE https://d1gub3laivgf4x.cloudfront.net/api/documents/$DOC_ID
```

---

## Key Features

- **4-stage Bedrock graph chain** — P1 structure → P2 entities (parallel) → P3 concepts (parallel) → P4 cross-references; Pydantic validator gates the final graph.
- **Semantic graph visualisation** — 7 node types, 8 edge labels, fit-to-container, cursor-zoom, node info panel, per-type filter toggles.
- **RAG chat** — Titan Embed v2 chunked embeddings on ingest; cosine-similarity retrieval at query time; top-5 chunks injected as context; sources returned.
- **Full-text search** — `GET /api/search?q=` across filenames, summaries, and key topics.
- **Document delete** — `DELETE /api/documents/{id}` removes DynamoDB record and all S3 objects.
- **Scheduled housekeeping** — EventBridge fires every 30 min to requeue stuck processing jobs.
- **DynamoDB chat sessions** — 30-day TTL, document-index GSI; replaced S3 ephemeral storage.
- **Multi-engine OCR** — Tesseract, PaddleOCR, Google Vision selectable per document.
- **Table & form extraction** — Camelot, Tabula, custom ML for structured-data recovery.
- **AWS-serverless** — CloudFront + API Gateway + Lambda + SQS + DynamoDB + S3 + Bedrock; ~$10/month at 1K docs/month.
- **Upload rate limit** — 4 uploads / IP / 24h; per-IP DynamoDB table with fixed-window enforcement.
- **OpenAPI-first** — Swagger UI and spec at fixed paths.

---

## Architecture

```
                    ┌─────────────────────────┐
                    │   Browser (React UI)    │
                    └────────────┬────────────┘
                                 │ HTTPS
                    ┌────────────▼────────────┐
                    │  CloudFront (edge CDN)  │
                    │  /visdoc/  → S3         │
                    │  /api/*    → API GW     │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  API Gateway HTTP API   │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Lambda: visdoc-api     │  ← search, delete, chat,
                    │  (Flask + Mangum)       │    housekeeping, admin
                    └──┬──────────────────┬───┘
                       │ presign          │ enqueue
                       ▼                  ▼
              ┌──────────────┐   ┌──────────────────┐
              │  S3 docs     │   │  SQS processor   │
              └──────┬───────┘   └────────┬─────────┘
                     │                    ▼
                     │          ┌──────────────────────┐
                     │          │  Lambda: processor   │
                     │          │  PyMuPDF → Bedrock   │
                     │          │  graph chain (P1-P4) │
                     │          │  Titan Embeddings    │
                     │          └────────┬─────────────┘
                     │                   │ writes
                     ▼                   ▼
              ┌──────────────────────────────────┐
              │  S3: uploads/ results/           │
              │      embeddings/ chat-sessions/  │
              └──────────────┬───────────────────┘
                             │
                    ┌────────▼────────────────────┐
                    │  DynamoDB                   │
                    │  documents · chat-sessions  │
                    │  upload-rate-limit          │
                    └─────────────────────────────┘
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full diagrams (bare-metal and AWS variants).

---

## Pipeline Stages

| Stage | Capability | Tech |
|-------|-----------|------|
| Ingest | PDF upload, rate limiting, presigned S3 PUT | API Gateway + Lambda + DDB |
| Parse | Layout and text extraction | PyMuPDF (Lambda) / Rust prototype |
| OCR | Optical character recognition | Tesseract · PaddleOCR · Google Vision |
| Tables | Table detection and extraction | Camelot · Tabula · custom ML |
| Forms | Form-field detection and extraction | Custom ML |
| Summaries | Document summary, key topics, insights | Bedrock Nova Micro |
| Quality | Confidence scoring, extraction metrics | Bedrock Nova Micro |
| Mindmap | FreeMind-style radial mindmap + .mm export | Bedrock + markmap-view |
| Graph chain | 4-stage Bedrock prompt chain (P1–P4) | Bedrock Nova Lite, parallel |
| Embeddings | Chunked Titan Embed v2 vectors | Bedrock Titan Embed Text v2 |
| Chat / RAG | Cosine retrieval, context injection, sources | Bedrock Nova Lite + DynamoDB |

---

## API Reference (key endpoints)

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/documents/presign` | Get presigned S3 PUT URL |
| `POST` | `/api/documents/{id}/submit` | Queue processing after upload |
| `GET` | `/api/documents/{id}/status` | Poll pipeline status |
| `GET` | `/api/documents/{id}/results` | Full extraction results |
| `GET` | `/api/documents/{id}/graph` | Semantic graph (nodes + edges) |
| `GET` | `/api/documents/{id}/mindmap` | Mindmap JSON |
| `GET` | `/api/documents/{id}/summaries` | LLM summaries |
| `POST` | `/api/documents/{id}/reprocess` | Re-run full pipeline |
| `DELETE` | `/api/documents/{id}` | Delete document + all artifacts |
| `GET` | `/api/search?q=` | Full-text search |
| `POST` | `/api/documents/{id}/chat/sessions` | Create RAG chat session |
| `POST` | `/api/chat/{session_id}/messages` | Send message (RAG) |
| `GET` | `/api/admin/status` | Ops: queue depth, doc counts |

---

## Core Invariants

1. **Deterministic layout extraction** — same PDF → same section/paragraph boundaries.
2. **Lossless hierarchy** — no text dropped between extraction and semantic graph; every node has page provenance.
3. **No client-side keys** — all S3 access via short-lived presigned URLs from the API.
4. **OpenAPI-first** — Swagger UI and machine-readable spec are first-class endpoints.
5. **Stage isolation** — each pipeline stage is independently retryable; SQS DLQ catches terminal failures.
6. **Fail-open rate limiting** — upload throttle fails open on DynamoDB errors; never blocks legitimate uploads.

---

## Project Structure

```
visdoc-public/
├── docs/
│   ├── ARCHITECTURE.md                 # Full system architecture (bare-metal + AWS)
│   ├── AWS_LAMBDA_ARCHITECTURE.md      # Serverless deployment topology
│   ├── SEMANTIC_GRAPH_ARCHITECTURE.md  # Graph chain, node/edge types, prompts
│   └── FEATURE_COMPARISON.md           # Capability comparison vs adjacent tools
├── LICENSE                             # BSL 1.1
└── README.md
```

This is a **showcase distribution** — proprietary source (Python pipeline, Rust parser, React frontend, IaC) is not included.

---

## Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [AWS Lambda Deployment](docs/AWS_LAMBDA_ARCHITECTURE.md)
- [Semantic Graph Architecture](docs/SEMANTIC_GRAPH_ARCHITECTURE.md)
- [Feature Comparison](docs/FEATURE_COMPARISON.md)

---

## License

Business Source License 1.1

## Version

1.1.0 — Sprint 1B Graph Chain + Sprint 2 Search/Delete + Sprint 3 RAG Chat (2026-05-21)
