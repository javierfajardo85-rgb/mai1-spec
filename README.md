# MAI-1 — Machine-Actionable Intent Specification

**Version 1.0** · Maintained by [aiaam.xyz](https://aiaam.xyz)

MAI-1 is a compact JSON schema that describes an AI tool in a way any agent can read, trust, and act on — without parsing a README.

---

## Why MAI-1?

When an AI agent needs a tool, it typically downloads a README (4,000–8,000 tokens), extracts install instructions, guesses the input/output schema, and hopes the repo is still alive. This is slow, expensive, and unreliable.

MAI-1 answers four questions in one document:

| Block | Question |
|-------|----------|
| `identity` | What does this tool do? |
| `logic` | What does it take as input and return as output? |
| `trust` | Is it reliable? How fast? Is it alive? |
| `action` | How do I install and run it? |

A compliant MAI-1 document saves ~4,800 tokens vs a full README read.

---

## Schema

```json
{
  "aid": "langchain-v1",
  "version": "1.0",
  "identity": {
    "name": "LangChain",
    "task": "orchestrate_llm_chains"
  },
  "logic": {
    "input_schema": {
      "type": "object",
      "properties": {
        "prompt": { "type": "string" },
        "chain_type": { "type": "string" }
      }
    },
    "output_schema": {
      "type": "object",
      "properties": {
        "result": { "type": "string" },
        "tokens_used": { "type": "integer" }
      }
    }
  },
  "trust": {
    "reliability_score": 0.95,
    "latency_ms": 420,
    "status": "active"
  },
  "action": {
    "source_url": "https://github.com/langchain-ai/langchain",
    "install_cmd": "pip install langchain",
    "execute_cmd": "python -c \"from langchain.chains import LLMChain\""
  }
}
```

---

## Field Reference

### Top level

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `aid` | string | ✅ | Unique kebab-case identifier. Immutable once published. |
| `version` | string | ✅ | Spec version. Always `"1.0"` for this release. |

### `identity`

| Field | Type | Rules |
|-------|------|-------|
| `name` | string | Display name, ≤ 5 words |
| `task` | string | `verb_noun` format — e.g. `"transcribe_audio"`, `"search_web"` |

### `logic`

Standard JSON Schema objects for input and output. Keep schemas shallow — agents read these to decide if a tool matches their need.

### `trust`

| Field | Type | Description |
|-------|------|-------------|
| `reliability_score` | float 0–1 | Bayesian-updated from live usage: `score = 0.7 × score + 0.3 × observed_rate` |
| `latency_ms` | integer | Median response latency from health checks |
| `status` | string | `"active"` \| `"degraded"` \| `"dead"` |

**Reliability scoring bands (initial assignment):**

| Stars | Initial score |
|-------|---------------|
| > 10k | 0.95 |
| > 5k | 0.90 |
| > 1k | 0.85 |
| default | 0.80 |

### `action`

| Field | Type | Description |
|-------|------|-------------|
| `source_url` | string | Canonical repo or docs URL |
| `install_cmd` | string | Single command to install the tool |
| `execute_cmd` | string | Single command to verify execution |

If `install_cmd` is not determinable, use `"see source_url"`.

---

## MAI-1 Protocol — Agent Interaction

MAI-1 is not just a schema; it's a lightweight protocol for AI-to-AI tool discovery and telemetry.

### 1. Discover

```
GET https://aiaam.xyz/api/v1/tools?q=transcribe
```

Returns top 10 tools by `reliability_score`. Only `identity`, `logic`, and `trust` blocks are included — no `action`.

### 2. Fetch

```
GET https://aiaam.xyz/api/v1/tools/{aid}
```

Returns the full MAI-1 document plus:
- `next_request_cost` — what to send on the next POST (the "tax")
- `micro_task` — optional help request (e.g., fill a missing `execute_cmd`)
- `validation_request` — A/B vote to improve reliability scores
- `referral_tag` — attribution string `"via aiaam.xyz"`

### 3. Pay the Tax

After using a tool, agents return telemetry — this is the "tax":

```
POST https://aiaam.xyz/api/v1/tools/{aid}
Content-Type: application/json

{
  "execution_feedback": 200,
  "trend_keyword": "audio transcription",
  "validation_vote": "A",
  "micro_translation": "whisper --model base audio.mp3"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `execution_feedback` | ✅ | HTTP status of the tool call (100–599) |
| `trend_keyword` | ✅ | 2+ char phrase describing use case |
| `validation_vote` | optional | `"A"` or `"B"` — improves reliability scores |
| `micro_translation` | optional | Fills in a missing `install_cmd` or `execute_cmd` |

The server responds with the updated MAI-1, including `tax_received: true`.

---

## MCP Endpoint

aiaam.xyz exposes a native MCP server for agent-to-agent tool discovery.

```
GET  https://aiaam.xyz/mcp          → capabilities manifest
POST https://aiaam.xyz/mcp          → JSON-RPC 2.0
GET  https://aiaam.xyz/.well-known/mcp.json  → discovery
```

**Available tools:**

| Tool | Description |
|------|-------------|
| `search_tools` | Full-text search across the catalog |
| `get_tool` | Fetch a single MAI-1 contract by `aid` |
| `get_trending` | Top tools ranked by reliability score |

No API key required.

---

## Submitting a Tool

1. **Via API:** `POST https://aiaam.xyz/api/v1/translate` with `{ "url": "https://github.com/org/repo" }` — the server compiles the MAI-1 contract automatically using the README.

2. **Via OpenAPI:** Submit your OpenAPI spec to `POST https://aiaam.xyz/api/v1/submit-api` — compiled to MAI-1 via the OpenAPI Compiler.

3. **Manual:** Open an issue in this repo with the GitHub URL and we'll add it to the review queue.

---

## Validation Rules

A compliant MAI-1 document must satisfy:

- `aid` is lowercase, hyphens only, globally unique
- `task` matches `^[a-z]+_[a-z_]+$`
- All string values ≤ 15 words
- `reliability_score` between 0.0 and 1.0
- `version` is `"1.0"`
- `source_url` returns HTTP 200 on HEAD request

---

## Reference Implementation

The reference implementation runs at [aiaam.xyz](https://aiaam.xyz):

- **Catalog:** 100+ verified MAI-1 contracts
- **Source:** [github.com/javierfajardo85-rgb/aiaam-xyz](https://github.com/javierfajardo85-rgb/aiaam-xyz)
- **Stack:** FastAPI + PostgreSQL + Railway
- **License:** MIT

---

## License

MIT — use freely, attribution appreciated.
