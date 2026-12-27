# Step1 Vietnam — Remote MCP Server (`here.step1/step1-vietnam-procedures`)

[![Website](https://img.shields.io/badge/Website-step1.here-083ABA)](https://step1.here)
[![MCP Transport](https://img.shields.io/badge/MCP-Streamable%20HTTP-22c55e)](https://api.step1.here/mcp)
[![Auth](https://img.shields.io/badge/Read--Only-No%20Auth%20Required-blue)](https://api.step1.here/mcp)

Official public **Model Context Protocol (MCP)** remote server for **[Step1 (step1.here)](https://step1.here)** — Vietnam's free step-by-step public administrative procedures, post-2025 administrative merger directory (**34 provinces / 3,321 communes / 10,618 old→new mappings** under Decision 19/2025/QĐ-TTg), **6,610+ public offices & hospitals**, and **43,600+ legal documents & downloadable forms** with verbatim source citations and Zero-PII privacy.

## Connection Details

- **Official MCP Registry ID:** `here.step1/step1-vietnam-procedures`
- **Remote MCP Endpoint (Streamable HTTP JSON-RPC 2.0):** `https://api.step1.here/mcp`
- **Protocol Version:** `2025-03-26`
- **Authentication:** **None required** for 10 public read-only tools (`60 req/min`, `1,000 req/day` per IP)
- **OpenAPI 3.1 Spec:** `https://api.step1.here/openapi.json`
- **AI Discovery (`llms.txt`):** `https://step1.here/llms.txt` · `https://step1.here/llms-full.txt`
- **Privacy Policy:** `https://step1.here/chinh-sach-bao-mat`

## Quick Setup

### Claude.ai / Claude Desktop (Custom Connector)
1. Go to **Settings → Connectors → Add custom connector**
2. Name: `Step1 Vietnam`
3. Remote MCP URL: `https://api.step1.here/mcp` (Authentication: `None`)

### Claude Desktop (`claude_desktop_config.json`) / Claude Code (`.mcp.json`)
```json
{
  "mcpServers": {
    "step1-vietnam": {
      "type": "http",
      "url": "https://api.step1.here/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`) / Windsurf / Antigravity
```json
{
  "mcpServers": {
    "step1-vietnam": {
      "url": "https://api.step1.here/mcp"
    }
  }
}
```

### ChatGPT (Apps / Connectors — Developer Mode)
- Add custom MCP server with URL `https://api.step1.here/mcp` and Authentication `No authentication`.

## Public Read-Only Tools (10 Tools — No API Key Required)

| Tool | Description |
| :--- | :--- |
| `search_procedures` | 3-signal Hybrid RAG search (`pg_trgm` + Full-Text + `pgvector` HNSW RRF) across 18,000+ Vietnam procedures. |
| `resolve_scope` | Resolve the authoritative procedure version for a province/commune (prefers Local Overlay if published). |
| `plan_next_step` | Deterministic branching process engine (`@step1/process-core`) returning exact next steps, `hold` gates, and minimum questions. |
| `get_checklist` | Required documents checklist, fees, turnaround time, official submission links, and attached `.docx`/`.pdf` forms. |
| `get_citations` | Verbatim legal citations (`source_quote`), decree/circular numbers, and verification tier. |
| `draft_help_ticket` | Zero-PII step-linked help ticket preview/submission (blocks citizen ID/phone numbers). |
| `kb_search` | Hybrid RAG search over 43,600+ Vietnamese legal documents & official forms. |
| `kb_list_documents` | Filter/list forms and legal texts by category, doc type, legal status (`in_force`), and sector. |
| `kb_get_document` | Inspect document metadata, version history, article outline, full extracted text, and direct download URL. |
| `kb_ask_knowledge_base` | Grounded RAG Q&A with `[1]`, `[2]` citations and downloadable form links. |

### MCP Resources
- `step1://procedures/{code}.md` — Clean Markdown projection of any published procedure.
- `step1://kb/{doc_code}.md` — Clean Markdown extraction of any public legal text or form.

## Links
- Website: https://step1.here
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=step1
- Contact: support@step1.here
