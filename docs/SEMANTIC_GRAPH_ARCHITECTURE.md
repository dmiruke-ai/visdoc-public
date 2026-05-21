# Semantic Graph Architecture for VisDoc

**Status:** ✅ Implemented
**Date:** 2026-04-20
**Purpose:** Multi-level hierarchical document navigation (Obsidian/Graphipy-style)

---

## Overview

The VisDoc Semantic Graph Builder extends basic document navigation with deep semantic hierarchy, enabling:

- **Multi-level navigation**: Document → Sections → Subsections → Paragraphs → Concepts
- **Semantic relationships**: Hierarchy, sequence, references, dependencies
- **Optional LLM enhancement**: Entity and concept extraction
- **Interactive visualization**: React Flow + ElkJS layout

---

## Architecture

### Comparison: Basic vs Semantic Graph

| Feature | Basic Graph | Semantic Graph |
|---------|-------------|----------------|
| Max Depth | 2-3 levels | 5+ levels |
| Node Types | 4 types (root, section, subsection, page) | 7 types (+ paragraph, entity, concept) |
| Edge Types | 2 types (hierarchy, sequence) | 6 types (+ reference, dependency, association, contains) |
| Content | Section previews only | Full content + metadata |
| Entities | None | Optional LLM extraction |
| Concepts | None | Optional LLM extraction |
| Use Case | Basic navigation | Deep semantic exploration |

### Hierarchy Levels

```
Level 0: Document (root)
  ├─ Level 1: Sections
  │   ├─ Level 2: Subsections
  │   │   ├─ Level 3: Sub-subsections
  │   │   │   ├─ Level 4: Paragraphs
  │   │   │   │   └─ Level 5: Entities/Concepts
```

---

## Node Types

### SemanticNodeType Enum

```python
class SemanticNodeType(Enum):
    ROOT = "root"                # Document root
    SECTION = "section"          # Top-level section (e.g., "1. Introduction")
    SUBSECTION = "subsection"    # Nested section (e.g., "1.1 Background")
    PARAGRAPH = "paragraph"      # Text block (5+ words)
    ENTITY = "entity"            # Extracted entity (LLM)
    CONCEPT = "concept"          # Extracted concept (LLM)
    PAGE = "page"                # Fallback for unstructured docs
```

### SemanticNode Structure

```python
@dataclass
class SemanticNode:
    id: str                      # Unique identifier
    label: str                   # Display name (truncated)
    node_type: SemanticNodeType  # Node type
    level: int                   # Hierarchy level (0-5+)
    parent_id: Optional[str]     # Parent node ID
    viewer_ref: Optional[str]    # Content reference
    page_number: Optional[int]   # Source page number
    content: str                 # Full content
    content_preview: str         # First 200 chars
    word_count: int              # Total words
    entities: List[str]          # Extracted entities
    concepts: List[str]          # Extracted concepts
    metadata: Dict[str, Any]     # Additional metadata
```

**Example Node:**

```json
{
  "id": "sec_0_introduction",
  "label": "1. Introduction",
  "type": "section",
  "level": 1,
  "parent": "root",
  "viewer_ref": "sec_0_introduction",
  "page_number": 1,
  "content_preview": "This paper introduces a novel approach to...",
  "word_count": 342,
  "entities": ["neural networks", "transformer architecture"],
  "concepts": ["attention mechanism", "self-supervised learning"],
  "metadata": {
    "full_title": "1. Introduction",
    "end_page": 3,
    "paragraph_count": 5
  }
}
```

---

## Edge Types

### SemanticEdgeType Enum

```python
class SemanticEdgeType(Enum):
    HIERARCHY = "hierarchy"      # Parent → Child
    SEQUENCE = "sequence"        # Sequential flow (e.g., para 1 → para 2)
    REFERENCE = "reference"      # Cross-reference (e.g., "see Section 3")
    DEPENDENCY = "dependency"    # A depends on B
    ASSOCIATION = "association"  # Related concepts
    CONTAINS = "contains"        # Section contains paragraph
```

### Edge Relationships

```
Document (root)
  ├─[HIERARCHY]─> Section 1
  │   ├─[HIERARCHY]─> Subsection 1.1
  │   │   ├─[CONTAINS]─> Paragraph 1
  │   │   │   └─[SEQUENCE]─> Paragraph 2
  │   │   └─[HIERARCHY]─> Sub-subsection 1.1.1
  │   └─[HIERARCHY]─> Subsection 1.2
  │       └─[REFERENCE]─> Section 3 (cross-reference)
```

---

## Multi-Pass Extraction Pipeline

The semantic graph builder uses a **4-pass extraction strategy** (inspired by LLM semantic analysis):

### Pass 1: Structural Parsing

**Goal:** Extract document structure (sections, headers)

**Process:**
- Parse markdown headings (`#`, `##`, `###`)
- Parse numbered sections (`1.`, `1.1`, `1.1.1`)
- Parse alternative formats (ALL CAPS, Title Case)
- Build hierarchical parent-child relationships

**Output:** List of sections with hierarchy levels

```python
sections = [
    {
        'id': 'sec_0_introduction',
        'title': '1. Introduction',
        'level': 1,
        'start_page': 1,
        'end_page': 3,
        'full_content': '...',
        'paragraphs': [...]
    },
    ...
]
```

### Pass 2: Paragraph Extraction

**Goal:** Extract paragraph-level text blocks

**Process:**
- Split section content on blank lines
- Filter paragraphs (minimum 5 words, 30 chars)
- Create paragraph nodes
- Build `CONTAINS` edges (Section → Paragraph)
- Build `SEQUENCE` edges (Paragraph → Paragraph)

**Output:** Paragraph nodes added to graph

### Pass 3: Entity Extraction (Optional, requires LLM)

**Goal:** Identify named entities and key components

**Example LLM Prompt:**
```
Extract entities from this text.

Return JSON:
{
  "entities": [
    {"name": "API Gateway", "type": "component"},
    {"name": "PostgreSQL", "type": "database"},
    {"name": "Redis", "type": "cache"}
  ]
}
```

**Output:** Entity nodes + `ASSOCIATION` edges

### Pass 4: Concept Extraction (Optional, requires LLM)

**Goal:** Identify key concepts and relationships

**Example LLM Prompt:**
```
Extract concepts and relationships from this text.

Return JSON:
{
  "concepts": [
    {"name": "microservices architecture", "importance": 0.9},
    {"name": "event-driven design", "importance": 0.8}
  ],
  "relationships": [
    {"from": "API Gateway", "to": "Microservices", "type": "manages"}
  ]
}
```

**Output:** Concept nodes + `DEPENDENCY` edges

---

## API Endpoints

### 1. Get Basic Graph

**Endpoint:** `GET /api/v1/documents/{document_id}/graph`

**Response:**
```json
{
  "document_id": "uuid",
  "graph": {
    "document_title": "Research Paper",
    "nodes": [...],
    "edges": [...],
    "metadata": {
      "total_nodes": 15,
      "total_edges": 14,
      "max_depth": 2
    }
  }
}
```

### 2. Get Semantic Graph (NEW)

**Endpoint:** `GET /api/v1/documents/{document_id}/semantic-graph`

**Query Parameters:**
- `extract_paragraphs=true` (default: true) - Create paragraph nodes
- `extract_entities=false` (default: false) - Extract entities with LLM
- `extract_concepts=false` (default: false) - Extract concepts with LLM

**Response:**
```json
{
  "document_id": "uuid",
  "graph": {
    "document_title": "Research Paper",
    "nodes": [
      {
        "id": "root",
        "label": "Research Paper",
        "type": "root",
        "level": 0,
        ...
      },
      {
        "id": "sec_0_introduction",
        "label": "1. Introduction",
        "type": "section",
        "level": 1,
        "parent": "root",
        "content_preview": "This paper introduces...",
        "word_count": 342,
        "entities": ["neural networks"],
        "concepts": ["attention mechanism"],
        ...
      },
      {
        "id": "sec_0_introduction_para_0",
        "label": "This paper introduces a novel...",
        "type": "paragraph",
        "level": 2,
        "parent": "sec_0_introduction",
        "content": "Full paragraph text...",
        "word_count": 58,
        ...
      }
    ],
    "edges": [
      {
        "id": "root-sec_0_introduction",
        "source": "root",
        "target": "sec_0_introduction",
        "type": "hierarchy"
      },
      {
        "id": "sec_0_introduction-sec_0_introduction_para_0",
        "source": "sec_0_introduction",
        "target": "sec_0_introduction_para_0",
        "type": "contains"
      }
    ],
    "entities": [],
    "concepts": [],
    "metadata": {
      "total_nodes": 45,
      "total_edges": 58,
      "max_depth": 4,
      "node_types": {
        "root": 1,
        "section": 5,
        "subsection": 12,
        "paragraph": 27
      },
      "edge_types": {
        "hierarchy": 17,
        "contains": 27,
        "sequence": 14
      }
    }
  },
  "statistics": {
    "total_nodes": 45,
    "total_edges": 58,
    "total_words": 3824,
    "max_depth": 4,
    "avg_children_per_node": 1.29
  }
}
```

---

## Frontend Visualization

### React Flow Integration

The semantic graph uses **React Flow** for interactive visualization:

**Features:**
- **Hierarchical layout** via ElkJS
- **Node expansion/collapse** for deep hierarchies
- **Color coding** by node type
- **Edge styling** by relationship type
- **Minimap** for large graphs
- **Search/filter** by node type, content
- **Zoom/pan** for exploration

**Node Styling:**
```tsx
const nodeStyle = {
  root: { bg: '#1E3A8A', color: '#FFF' },
  section: { bg: '#3B82F6', color: '#FFF' },
  subsection: { bg: '#60A5FA', color: '#000' },
  paragraph: { bg: '#DBEAFE', color: '#000' },
  entity: { bg: '#10B981', color: '#FFF' },
  concept: { bg: '#8B5CF6', color: '#FFF' }
};
```

**Edge Styling:**
```tsx
const edgeStyle = {
  hierarchy: { stroke: '#6B7280', strokeWidth: 2 },
  contains: { stroke: '#3B82F6', strokeWidth: 1, strokeDasharray: '5,5' },
  sequence: { stroke: '#10B981', strokeWidth: 1 },
  reference: { stroke: '#EF4444', strokeWidth: 2, strokeDasharray: '10,5' }
};
```

---

## Usage Examples

### Example 1: Basic Semantic Graph

```python
from src.services.semantic_graph_builder import semantic_graph_builder_service

# Build semantic graph with paragraphs
graph = semantic_graph_builder_service.build_semantic_graph(
    document_id="123e4567-e89b-12d3-a456-426614174000",
    pages=[
        {'page_number': 1, 'text': '# Introduction\n\nThis is...'},
        {'page_number': 2, 'text': '## Background\n\nThe field...'}
    ],
    document_title="Research Paper",
    extract_paragraphs=True,
    extract_entities=False,
    extract_concepts=False
)

# Get statistics
stats = semantic_graph_builder_service.get_graph_statistics(graph)
print(f"Nodes: {stats['total_nodes']}, Edges: {stats['total_edges']}")
```

### Example 2: Full Semantic Analysis (with LLM)

```python
# Build semantic graph with LLM extraction
graph = semantic_graph_builder_service.build_semantic_graph(
    document_id="123e4567-e89b-12d3-a456-426614174000",
    pages=pages,
    document_title="Technical Architecture Doc",
    extract_paragraphs=True,
    extract_entities=True,   # Requires LLM
    extract_concepts=True    # Requires LLM
)

# Access extracted entities
for entity in graph.entities:
    print(f"Entity: {entity['name']} ({entity['type']})")

# Access extracted concepts
for concept in graph.concepts:
    print(f"Concept: {concept['name']} (importance: {concept['importance']})")
```

### Example 3: API Request

```bash
# Get semantic graph with paragraphs
curl -X GET \
  "http://localhost:8080/api/v1/documents/123e4567-e89b-12d3-a456-426614174000/semantic-graph?extract_paragraphs=true" \
  -H "Authorization: Bearer your-api-key"

# Get semantic graph with LLM extraction
curl -X GET \
  "http://localhost:8080/api/v1/documents/123e4567-e89b-12d3-a456-426614174000/semantic-graph?extract_paragraphs=true&extract_entities=true&extract_concepts=true" \
  -H "Authorization: Bearer your-api-key"
```

---

## Performance Considerations

### Graph Complexity

| Document Size | Nodes (Basic) | Nodes (Semantic) | Build Time |
|---------------|---------------|------------------|------------|
| 10 pages | 15-20 | 50-100 | 0.5s |
| 50 pages | 50-80 | 200-500 | 2s |
| 100 pages | 100-150 | 500-1000 | 5s |
| 500 pages | 500-800 | 2000-5000 | 25s |

**Note:** LLM extraction adds 5-10s per document (depending on model)

### Optimization Strategies

1. **Lazy Loading**: Load paragraph nodes on-demand
2. **Caching**: Cache generated graphs in Redis
3. **Pagination**: Limit initial graph to top 3 levels
4. **Incremental Build**: Build sections first, paragraphs later
5. **Batch LLM**: Process multiple sections in parallel

---

## Future Enhancements

### Phase 1: ✅ Complete
- [x] Multi-level hierarchy (sections → paragraphs)
- [x] Semantic node types
- [x] Multiple edge types
- [x] Content preservation
- [x] API endpoint

### Phase 2: Planned (Q2 2026)
- [ ] LLM entity extraction
- [ ] LLM concept extraction
- [ ] Cross-reference detection
- [ ] Automatic table of contents generation
- [ ] Diagram semantic parsing

### Phase 3: Advanced (Q3 2026)
- [ ] Knowledge graph integration
- [ ] Semantic search within graph
- [ ] Graph-based Q&A
- [ ] Collaborative annotation
- [ ] Version comparison (diff graphs)

---

## Comparison with Other Tools

| Feature | VisDoc Semantic Graph | Obsidian | Graphipy | Roam Research |
|---------|----------------------|----------|----------|---------------|
| Auto-structure | ✅ Yes | Manual | Manual | Manual |
| Paragraph nodes | ✅ Yes | No | No | Block-level |
| LLM extraction | ✅ Planned | No | No | No |
| API access | ✅ Yes | Plugin only | No | No |
| PDF support | ✅ Native | Via import | Limited | Via import |
| Hierarchical layout | ✅ ElkJS | Force-directed | Force-directed | Outliner |
| Multi-tenant | ✅ Yes | No | No | No |

---

## Troubleshooting

### Issue: Graph too flat / not enough hierarchy

**Solution:**
- Enable `extract_paragraphs=true` (default)
- Check document has proper heading structure
- Use markdown headings (`#`, `##`) or numbered sections (`1.`, `1.1`)

### Issue: Too many paragraph nodes

**Solution:**
- Increase `paragraph_min_words` (default: 5)
- Increase `paragraph_min_chars` (default: 30)
- Adjust in `semantic_graph_builder.py`

### Issue: Missing sections

**Solution:**
- Check heading patterns match document format
- Add custom patterns to `heading_patterns` or `numbered_section_patterns`
- Use `alternative_patterns` for non-standard formats

---

## AWS Lambda Prompt Chain (Sprint 1B — 2026-05-21)

The bare-metal implementation above uses spaCy/Python for extraction.
The AWS Lambda deployment uses a **4-stage Bedrock prompt chain** via Amazon Nova Lite,
keeping the Lambda image slim (no spaCy, no torch).

### Chain overview

```
PDF text
  │
  ▼
P1 — Structure (1 call, Nova Lite)
  in:  document text (first 3 000 chars)
  out: root + section + subsection + paragraph nodes
       + hierarchy / sequence / contains edges
  S3:  results/{id}/g1_structure.json
  │
  ▼ (parallel per section, max 4 workers)
P2 — Entities (ThreadPoolExecutor, ≤10 sections)
  in:  per-section text slice (3 000 chars)
  out: entity nodes (person/org/location/date/artifact/reference)
       + contains edges from section → entity
  S3:  results/{id}/g2_entities.json
  │
  ▼ (parallel per section, same pool)
P3 — Concepts (ThreadPoolExecutor, ≤10 sections)
  in:  per-section text + known entity catalog (≤30 entries)
  out: concept nodes + contains edges + defines edges (concept → entity)
  S3:  results/{id}/g3_concepts.json
  │
  ▼ (single whole-doc call)
P4 — Cross-references (1 call, Nova Lite)
  in:  all non-paragraph node catalog (id + label + type, ≤30 entries)
  out: reference / related_to / association / dependency edges only
  S3:  results/{id}/g4_xrefs.json
  │
  ▼
V — Validate + merge (Python, no LLM)
  - Pydantic schema check per node/edge
  - Cross-stage edge refs validated against full merged node set
  - Deduplicate nodes by (type, label.lower())
  - Cap: 200 nodes, 400 edges
  S3:  results/{id}/graph.json
```

### Node types

| Type | Source stage | Description |
|---|---|---|
| `root` | P1 | Document title node |
| `section` | P1 | Top-level section heading |
| `subsection` | P1 | Nested heading (depth ≤ 3) |
| `paragraph` | P1 | First 60 chars of paragraph text |
| `entity` | P2 | Named entity (person/org/location/date/artifact/reference) |
| `concept` | P3 | Key idea or term introduced by a section |

### Edge types

| Label | Source | Meaning |
|---|---|---|
| `hierarchy` | P1 | Parent → child structural edge |
| `sequence` | P1 | Sibling → sibling reading order |
| `contains` | P1/P2/P3 | Section contains paragraph or entity |
| `defines` | P3 | Concept formally defines an entity |
| `reference` | P4 | Node A cites / mentions node B |
| `related_to` | P4 | A and B share a domain/topic |
| `association` | P4 | Weaker semantic link |
| `dependency` | P4 | A logically depends on B |

### Key files

| File | Role |
|---|---|
| `infra/lambda/handlers/graph_schema.py` | Pydantic models + `validate_and_build()` + `merge_stage_outputs()` |
| `infra/lambda/handlers/processor.py` | `_build_graph_chain()` + per-stage helpers |
| `infra/frontend/src/components/SemanticGraph.tsx` | elkjs renderer, fit-to-container, tooltip, node panel, type filter |
| `infra/frontend/src/services/api.ts` | `getDocumentGraph()` method |

### Feature flag

`GRAPH_CHAIN_V2=on` on the `visdoc-processor` Lambda env activates the chain.
Set `BEDROCK_GRAPH_MODEL=amazon.nova-lite-v1:0` to use Nova Lite (required for
reliable structured JSON; Nova Micro truncates complex outputs).

### Typical output (Scientific American 1880, ~495 KB PDF)

- ~200 nodes: root(1) + section(1–4) + subsection(2–50) + entity(50–100) + concept(25–90)
- ~140–260 edges across all 8 types
- Wall-clock time: ~30–45 s (Lambda 3 008 MB, parallel P2/P3)
- Bedrock cost: ~6 Nova Lite calls × ~1 500 output tokens ≈ $0.004/document

---

**Last Updated:** 2026-05-21
**Maintained By:** VisDoc Team
**Status:** Production Ready
