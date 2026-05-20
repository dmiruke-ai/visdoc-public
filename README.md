[![Live UI](https://img.shields.io/badge/Live%20UI-CloudFront-b48cff?style=for-the-badge)](https://d1gub3laivgf4x.cloudfront.net)
[![API Docs](https://img.shields.io/badge/API%20Docs-Swagger%20UI-5fc77a?style=for-the-badge)](https://d1gub3laivgf4x.cloudfront.net/api/docs)
[![License](https://img.shields.io/badge/License-BSL%201.1-orange.svg?style=for-the-badge)](LICENSE)

# VisDoc

**PDF → Semantic Knowledge Graph**

VisDoc is a document intelligence platform that turns unstructured PDFs into semantically navigable knowledge graphs. A hybrid Python/Rust core handles high-performance parsing, OCR, table and form extraction, and an LLM-assisted NLP stage that constructs a multi-level hierarchy (Document → Section → Subsection → Paragraph) navigable from a React frontend.

---

## Live API

No installation required. The platform is live on AWS:

| Interface | URL |
|-----------|-----|
| Web UI (CloudFront) | https://d1gub3laivgf4x.cloudfront.net |
| Interactive API (Swagger UI) | https://d1gub3laivgf4x.cloudfront.net/api/docs |
| OpenAPI Specification | https://d1gub3laivgf4x.cloudfront.net/api/openapi.json |
| Health Check | https://d1gub3laivgf4x.cloudfront.net/api/health |
| API Gateway (origin) | https://1ieie5ja6b.execute-api.us-east-1.amazonaws.com/ |

### Quick API Usage

```bash
# Health check
curl https://d1gub3laivgf4x.cloudfront.net/api/health

# List processed documents
curl https://d1gub3laivgf4x.cloudfront.net/api/v1/documents

# Fetch OpenAPI spec
curl https://d1gub3laivgf4x.cloudfront.net/api/openapi.json

# Request a presigned S3 URL for upload
curl -X POST https://d1gub3laivgf4x.cloudfront.net/api/documents/presign \
  -H "Content-Type: application/json" \
  -d '{"filename": "sample.pdf", "content_type": "application/pdf"}'

# Get status of a document by id
curl https://d1gub3laivgf4x.cloudfront.net/api/documents/<doc_id>/status

# Get parsed results (sections, tables, entities, graph)
curl https://d1gub3laivgf4x.cloudfront.net/api/documents/<doc_id>/results
```

Full interactive examples available at the Swagger UI above.

---

## Key Features

- **Hybrid Rust/Python core** — Rust accelerates layout and metadata extraction; Python orchestrates the AI/ML stages.
- **Multi-engine OCR** — Tesseract, PaddleOCR, and Google Vision selectable per document.
- **Table & form extraction** — Camelot, Tabula, and custom ML models for structured-data recovery.
- **LLM-assisted NLP** — Entity, concept, and section labelling via Bedrock (Nova Micro/Lite); pluggable to OpenAI / Anthropic / local models.
- **Semantic graph** — 7 node types, 6 edge types, 4–5 levels of hierarchy per document.
- **Real-time tree navigation** — Master-detail React UI (hierarchical tree ↔ document text), client-side search.
- **AWS-serverless deployment** — CloudFront + API Gateway + Lambda + SQS + DynamoDB + S3 + Bedrock; ~$10/month at 1K docs/month.
- **OpenAPI-first** — Swagger UI and machine-readable spec at fixed paths.

---

## Architecture

```
                    ┌─────────────────────────┐
                    │   Browser (React UI)    │
                    └────────────┬────────────┘
                                 │ HTTPS
                    ┌────────────▼────────────┐
                    │  CloudFront (edge CDN)  │
                    │  /  → S3 (frontend)     │
                    │  /api/*  → API Gateway  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  API Gateway HTTP API   │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Lambda: visdoc-api     │
                    │  (Flask + Mangum)       │
                    └──┬───────────────────┬──┘
                       │                   │
              presign  │                   │ enqueue
              S3 PUT   │                   │
                       ▼                   ▼
              ┌────────────────┐   ┌────────────────┐
              │  S3 documents  │   │  SQS processor │
              └────────┬───────┘   └────────┬───────┘
                       │                    │ trigger
                       │                    ▼
                       │           ┌─────────────────────┐
                       │           │  Lambda: processor  │
                       │           │  PyMuPDF + OCR +    │
                       │           │  NLP + Bedrock      │
                       │           └─────────┬───────────┘
                       │                     │
                       │                     ▼
                       │           ┌─────────────────────┐
                       └──────────▶│  DynamoDB           │
                                   │  visdoc-documents   │
                                   └─────────────────────┘
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the full system architecture (bare-metal and AWS variants, data and process flow diagrams).

---

## Quick Start

No install needed. The platform is live at **[https://d1gub3laivgf4x.cloudfront.net](https://d1gub3laivgf4x.cloudfront.net)**.

1. Open the UI in a browser.
2. Upload a PDF (or POST to `/api/documents/presign` then PUT directly to the returned S3 URL).
3. Poll `/api/documents/<id>/status` until `COMPLETED`.
4. Fetch `/api/documents/<id>/results` for the parsed sections, tables, entities, and semantic graph.

---

## Pipeline Stages

| Stage | Capability | Tech |
|-------|-----------|------|
| Ingest | PDF upload, validation, presigned S3 PUT | API Gateway + S3 |
| Parse | Layout and text extraction | PyMuPDF (Lambda) / Rust prototype (bare-metal) |
| OCR | Optical character recognition | Tesseract · PaddleOCR · Google Vision |
| Tables | Table detection and structured extraction | Camelot · Tabula · custom ML |
| Forms | Form-field detection and value extraction | Custom ML |
| NLP | Entity and concept extraction, section labelling | spaCy + Bedrock Nova Micro/Lite |
| Graph | Multi-level hierarchy construction | Custom semantic graph builder |
| Serve | Document metadata, results, presigned downloads | DynamoDB + S3 (presigned GET) |

---

## Core Invariants

1. **Deterministic layout extraction** — same PDF → same section/paragraph boundaries.
2. **Lossless hierarchy** — no text is dropped between raw extraction and the semantic graph; every node has provenance back to a page range.
3. **No client-side keys** — every S3 access is via short-lived presigned URLs minted by the API.
4. **OpenAPI-first** — the Swagger UI and machine-readable spec are first-class endpoints, not generated as an afterthought.
5. **Stage isolation** — each pipeline stage is independently retryable; SQS DLQ catches terminal failures.

---

## Project Structure

```
visdoc-public/
├── docs/
│   ├── ARCHITECTURE.md              # Full system architecture (bare-metal + AWS)
│   ├── AWS_LAMBDA_ARCHITECTURE.md   # Serverless deployment topology
│   ├── SEMANTIC_GRAPH_ARCHITECTURE.md  # Graph schema, node/edge types
│   └── FEATURE_COMPARISON.md        # Capability comparison vs adjacent tools
├── LICENSE                          # BSL 1.1
└── README.md
```

This is a **showcase distribution** — proprietary source (Python pipeline, Rust parser, React frontend, IaC) is not included.

---

## Documentation

- [System Architecture](docs/ARCHITECTURE.md)
- [AWS Lambda Deployment](docs/AWS_LAMBDA_ARCHITECTURE.md)
- [Semantic Graph Schema](docs/SEMANTIC_GRAPH_ARCHITECTURE.md)
- [Feature Comparison](docs/FEATURE_COMPARISON.md)

---

## License

Business Source License 1.1

## Version

1.0.0 (Showcase Distribution)
