# CactusRalph-Coder: AI Code Generation & Cross-Repo Integration Guide

> Last updated: March 2026 | Maintained by AGI Corporation

`CactusRalph-Coder` is AGI Corporation's **autonomous code generation and synthesis agent**, powered by multi-model LLM orchestration and integrated with every active AGI Corp system to deliver context-aware, compliance-ready, and architecturally consistent code artifacts.

---

## What Is CactusRalph-Coder?

CactusRalph-Coder provides:

- **Multi-LLM orchestration** — GPT-4o, Claude 3.5, Gemini Pro, and local Ollama models
- **Context-aware generation** — pulls live repo state, architecture docs, and ontology from Sapient.x
- **Guardrails-validated output** — all generated code passes through safety and compliance checks
- **CMMC-compliant code templates** — built-in secure coding patterns for regulated environments
- **MCP server generation** — automated creation of Route.X-compatible MCP servers

---

## Architecture Overview

```
CactusRalph-Coder
├── orchestrator/          # Multi-LLM routing and prompt management
│   ├── model_router.py    # Dynamic model selection based on task type
│   ├── prompt_engine.py   # Template-based prompt construction
│   └── context_fetcher.py # Live context from Sapient.x + repos
├── generators/            # Specialized code generators
│   ├── api_gen.py         # FastAPI/REST endpoint generation
│   ├── agent_gen.py       # AI agent scaffold generation
│   ├── mcp_gen.py         # MCP server generation for Route.X
│   └── compliance_gen.py  # CMMC/compliance-hardened code templates
├── validators/            # Output validation pipeline
│   ├── guardrails_check.py # Safety validation via guardrails-
│   ├── lint_runner.py     # Automated linting and quality checks
│   └── test_gen.py        # Auto-generated test suites
└── api/                   # REST API for code generation requests
```

---

## Cross-Repo Integration Map

### Sapient.x
- CactusRalph fetches **repo context and ontology** from Sapient.x before generating code
- Generated artifacts are cataloged as `CodeArtifact` nodes in the Sapient.x knowledge graph
- Query: `GET /sapient/context/repo/{repo_name}` for architecture context
- Post-generation: `POST /sapient/ingest/code-artifact` to catalog outputs

### guardrails-
- All generated code passes through guardrails- **security scan** before delivery
- PII patterns, hardcoded secrets, and unsafe patterns are automatically flagged
- Integration: `POST /guardrails/scan/code` with generated artifact payload
- Blocked code triggers regeneration with revised prompt constraints

### evolution-agent
- Post-epoch capability upgrades are reflected in CactusRalph's **model routing logic**
- Evolution-agent broadcasts new synthesis capabilities to CactusRalph via NANDA
- Shared prompt template registry updated on each epoch commit

### Route.X
- CactusRalph generates **MCP server scaffolds** directly for Route.X integration
- Auto-generates OpenAPI specs, Docker configs, and route registration manifests
- Integration: `POST /routex/register-mcp` with generated server manifest

### CMMC-Compliance-Agent
- Compliance-hardened templates available for CMMC Domains: AC, AU, CM, IA, SC, SI
- Generated code includes inline compliance annotations referencing NIST SP 800-171 controls
- CMMC agent queries CactusRalph for compliant code samples during audits

---

## Model Routing Strategy

| Task Type | Primary Model | Fallback | Context Source |
|---|---|---|---|
| API endpoint generation | GPT-4o | Claude 3.5 | Sapient.x repo schema |
| Agent scaffold | Claude 3.5 | Gemini Pro | evolution-agent manifest |
| MCP server | GPT-4o | Ollama (local) | Route.X MCP registry |
| Compliance code | Claude 3.5 | GPT-4o | CMMC domain controls |
| Test generation | Gemini Pro | GPT-4o | Existing codebase AST |
| Security hardening | Claude 3.5 | guardrails- scan | guardrails- policy matrix |

---

## Code Generation Request Flow

```
Request → [Context Fetch: Sapient.x] → [Prompt Construction]
                                              ↓
                                   [Model Router]
                                              ↓
                               [LLM Generation]
                                              ↓
                          [guardrails- Security Scan]
                                    │
                   ┌───── PASS ──────────┐
                   │                         │
              [Deliver Artifact]    [Regenerate w/ Safety Constraints]
                   │
         [Catalog in Sapient.x]
```

---

## MCP Server Generation

CactusRalph-Coder can auto-generate fully functional MCP servers for Route.X:

```python
from cactusralph.generators import MCPGenerator

generator = MCPGenerator(
    context_source="sapient.x",
    compliance_level="CMMC-L2",
    validation="guardrails"
)

server = generator.create(
    name="inventory-tracker-mcp",
    capabilities=["read_inventory", "update_stock", "generate_report"],
    transport="stdio",
    auth="oauth2"
)

server.export_to_routex()  # Auto-registers with Route.X
```

---

## API Reference

| Endpoint | Method | Description |
|---|---|---|
| `/generate/api` | POST | Generate FastAPI endpoint from spec |
| `/generate/agent` | POST | Scaffold new AI agent |
| `/generate/mcp` | POST | Generate MCP server for Route.X |
| `/generate/compliance` | POST | Generate CMMC-compliant code template |
| `/generate/tests` | POST | Auto-generate test suite for codebase |
| `/artifacts/list` | GET | List all generated artifacts |

---

## Related Wiki Pages

- [Guardrails: AGI Corp Cross-Repo Integration Guide](https://github.com/AGI-Corporation/guardrails-/wiki/Guardrails:-AGI-Corp-Cross%E2%80%90Repo-Integration-Guide)
- [Sapient.x: Spatial Intelligence Guide](https://github.com/AGI-Corporation/Sapient.x/wiki/Sapient.x:-Spatial-Intelligence-&-Cross%E2%80%90Repo-Integration-Guide)
- [Evolution-Agent: Epoch Lifecycle Guide](https://github.com/AGI-Corporation/evolution-agent/wiki/Evolution%E2%80%90Agent:-Epoch-Lifecycle-&-Cross%E2%80%90Repo-Integration-Guide)
