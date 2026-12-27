# Parity MCP (`https://mcp.paritysci.com`)

The cloud for computational and physical science, over MCP. Remote Streamable HTTP server for **Parity** — run **57** scientific compute models (`compute_*`), order **4** fixed-scope physical lab assays (`lab_*`), and query **3** free reference databases (`data_*`: UniProt, RCSB PDB, AlphaFold DB) via **37** tools (9 zero-auth, 28 OAuth 2.1 + PKCE). Also includes the portable [`parity-protein-design`](skills/parity-protein-design/SKILL.md) Agent Skill.

- **Endpoint:** `https://mcp.paritysci.com`
- **Documentation:** [www.paritysci.com/mcp](https://www.paritysci.com/mcp) · [Compute MCP Docs](https://compute.paritysci.com/docs/mcp) · [Lab MCP Docs](https://lab.paritysci.com/docs/api/mcp)
- **SDK & Workflow Examples:** [paritysci/parity-examples](https://github.com/paritysci/parity-examples)

> **7-Day Free Trial:** Eligible new accounts automatically activate a 7-day free trial on Parity Compute (Starter preview, 5 concurrent jobs, no credit card required) upon OAuth 2.1 sign-in. Afterward, continue on Starter ($20/mo, 5 concurrent jobs) or pay-as-you-go from $0.001/run.

---

## Quick Install

### Gemini CLI
```bash
gemini extensions install https://github.com/paritysci/parity-mcp
```

### Claude Code
```bash
claude plugin marketplace add paritysci/parity-mcp
claude plugin install parity@paritysci
```

### Agent Skill (`parity-protein-design`)
```bash
npx skills add paritysci/parity-mcp --skill parity-protein-design
```

### Claude, ChatGPT, Grokbot, Cursor & Custom MCP Clients
Add **`https://mcp.paritysci.com`** as a remote **Streamable HTTP** MCP server and sign in via OAuth 2.1 + PKCE (`Dynamic Client Registration` and `CIMD` enabled).

---

## Zero-Auth Public Discovery Tools (`9` of `37`)

`initialize`, `tools/list`, and 9 read-only tools work without authentication:

| Tool | Description |
| :--- | :--- |
| `data_lookup_uniprot` | Cached UniProtKB protein lookup or search |
| `data_fetch_pdb` | Cached RCSB PDB structure & docking box lookup |
| `data_fetch_alphafold` | Cached AlphaFold DB structure & pLDDT lookup |
| `compute_list_models` | List all 57 verified scientific AI models with transparent pricing |
| `compute_get_model` | Complete input/output JSON schemas & caveats for a model |
| `compute_estimate_job` | Deterministic upfront cost estimate without spending credits |
| `lab_list_services` | Overview and specifications for 4 fixed-scope physical lab assays |
| `lab_estimate_experiment` | Check assay eligibility, blockers, and upfront pricing |
| `lab_get_sample_package` | Archived sample summary, preview rows, and PDF/CSV/JSON exports |

---

## OAuth 2.1 Scopes

- `compute:read` — Read models, jobs, artifacts, usage, and cached reference data
- `compute:run` — Submit and cancel compute jobs
- `lab:read` — Read drafts, requests, quotes, releases, and PDF/CSV reports
- `lab:write` — Create/edit drafts and submit sample imports or quote requests
- `lab:approve` *(optional)* — Explicitly confirm quote accept/decline actions
- `lab:billing` *(optional)* — Authorize prepaid order payments and billing actions

---

## Policies & Security
- [Privacy Policy](https://www.paritysci.com/privacy)
- [Terms of Service](https://www.paritysci.com/terms)
- [Security & Data Isolation](https://www.paritysci.com/security)
