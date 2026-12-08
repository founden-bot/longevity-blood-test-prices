# Longevity Review Open Dataset: US Blood-Test Prices, Human Evidence Grades & PhenoAge Reference

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Zenodo DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24819271-blue.svg)](https://zenodo.org/records/24819271)

Open, citation-ready longevity dataset published by **[Longevity Review](https://longevityfrontier.co)** under **CC BY 4.0**. Includes:

- **55 evidence-graded longevity interventions** (G1 proven in people through G7 claim outruns evidence) backed by **354 completed human clinical trials** ([data/interventions.csv](data/interventions.csv), [data/human-trials.csv](data/human-trials.csv), [data/human-trials-summary.json](data/human-trials-summary.json)).
- **Verified December 2026 US self-order blood-test & longevity telehealth prices** across Quest Diagnostics and Labcorp brokers ([data/longevity-prices.json](data/longevity-prices.json), [data/longevity-prices.md](data/longevity-prices.md), live index at [longevityfrontier.co/labs/price-index](https://longevityfrontier.co/labs/price-index)).
- **Morgan Levine (2018) / Liu (2019) PhenoAge biological-age reference math** ([data/phenoage-reference.json](data/phenoage-reference.json)).
- **Free, No-Auth Remote MCP Server** for AI assistants (`https://longevityfrontier.co/api/mcp`).
- **Free 1-Line Embeddable Calculators** for longevity Substacks, blogs, coaches, and clinics (`https://longevityfrontier.co/embed`).

---

## Verified December 2026 US Cash-Pay Blood Test Benchmarks

| Panel / Goal | Cheapest Self-Order Route | Verified Code | Est. Net Price (HSA/FSA Eligible) |
| :--- | :--- | :--- | :--- |
| Levine PhenoAge 3-Test (CMP + CBC w/ Diff + hs-CRP) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $66.28 list (+ $12.95 draw) |
| 5-Test Longevity Baseline (ApoB + HbA1c + hs-CRP + CMP + CBC) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $114.20 list (+ $12.95 draw) |
| Cardiometabolic + ApoB + Lp(a) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $127.00 list (+ $12.95 draw) |
| 120+ Biomarker Quest Sweep (No Subscription) | Vitals Vault (Quest) | None needed | $99 all-in ($0 draw fee) |
| 140+ Quest Sweep w/ ApoB & Fasting Insulin | Vitals Vault (Quest) | None needed | $199 all-in ($0 draw fee) |
| Labcorp Walk-In (Lp(a) / HbA1c / CBC+CMP) | Private MD Labs | `JUSTIN774` (15% off) | ~$33 to $48.45 |
| Standalone ApoB / hs-CRP All-In Draw | Everlywell | None needed | $50 ApoB / $56 hs-CRP |

Compare custom biomarker combinations live: **[Custom Longevity Lab Panel Cost Optimizer](https://longevityfrontier.co/labs/panel-optimizer)** | **[Function Health vs InsideTracker vs DIY Break-Even Calculator](https://longevityfrontier.co/labs/membership-vs-diy)** | **[Verified Promo Codes Hub](https://longevityfrontier.co/labs/coupons)**

---

## Free 1-Line Embeddable Calculators (Blogs, Clinics & Coaches)

Drop either calculator onto any HTTPS website (WordPress, Ghost, Webflow, Notion, or custom HTML) in one line. Zero API keys, zero logins, and zero reader blood values stored on our servers.

### 1. Morgan Levine PhenoAge Biological Age Calculator (US + SI Units)
```html
<iframe src="https://longevityfrontier.co/embed/phenoage?from=embed_github" title="Morgan Levine PhenoAge Biological Age Calculator by Longevity Review" width="100%" height="920" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>
```

### 2. Custom Longevity Lab Panel Cost Optimizer
```html
<iframe src="https://longevityfrontier.co/embed/panel-optimizer?from=embed_github" title="Custom Longevity Lab Panel Cost Optimizer by Longevity Review" width="100%" height="980" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>
```

Customize your newsletter tag or grab Substack-friendly links at **[longevityfrontier.co/embed](https://longevityfrontier.co/embed)**.

---

## Free Remote MCP Server Quickstart (Claude, Cursor, AI Agents)

Longevity Review hosts a public, read-only Streamable HTTP **Model Context Protocol (MCP)** server with zero authentication required:

- **Endpoint:** `https://longevityfrontier.co/api/mcp`
- **Official MCP Registry:** `co.longevityfrontier/longevity-review` ([Registry API](https://registry.modelcontextprotocol.io/v0/servers?search=longevityfrontier))
- **Glama Verified Listing:** [glama.ai/mcp/connectors/co.longevityfrontier/longevity-review](https://glama.ai/mcp/connectors/co.longevityfrontier/longevity-review)
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://longevityfrontier.co/.well-known/mcp.json) | [`/.well-known/agent-card.json`](https://longevityfrontier.co/.well-known/agent-card.json) | [`/llms.txt`](https://longevityfrontier.co/llms.txt)

```json
{
  "mcpServers": {
    "longevity-review": {
      "type": "http",
      "url": "https://longevityfrontier.co/api/mcp"
    }
  }
}
```

### Exposed MCP Tools
1. `calculate_phenoage`: Computes Morgan Levine (2018) / Liu (2019) PhenoAge biological age, 10-year mortality score `M`, and per-marker drivers (US or SI units).
2. `compare_lab_panel_prices`: Computes lowest verified US cash-pay self-order lab routes for any custom biomarker combination.
3. `compare_longevity_telehealth`: Ranks verified 12-month US cash-pay telehealth costs by goal (GLP-1, TRT, longevity Rx, NAD+) and state.
4. `lookup_longevity_evidence`: Queries human evidence grades (G1-G7) and clinical trial summaries across the graded corpus.

---

## Citation

> Longevity Review (2026). *Evidence-Graded Longevity Interventions, Human Trials, and Open US Biomarker Price Index*. Zenodo DOI: [10.5281/zenodo.24819271](https://zenodo.org/records/24819271). Available at `https://longevityfrontier.co/labs/price-index`.

Educational only, not medical advice. Licensed under [CC BY 4.0](LICENSE).


## 2027 Benchmark Report & Interactive Tools

- **[2027 US Longevity Blood Test Price Benchmark](docs/2027-longevity-blood-test-benchmark.md)** - summary findings across 27 single-biomarker self-order tests vs $199 to $489 annual memberships (CC BY 4.0).
- **[2027 Interactive Longevity Blood Panel Builder](https://longevityfrontier.co/labs/panel-builder)** - toggle 16 biomarkers (including ApoB, Lp(a), hs-CRP, HbA1c, Fasting Insulin, Cystatin C, and Omega-3 Index) to compare lowest DIY Quest/Labcorp/OmegaQuant pricing vs Superpower ($199/yr), Function Health ($365/yr), and InsideTracker ($489).
- **[27 Single-Biomarker US Self-Order Price Guides](https://longevityfrontier.co/labs/tests)** - line-by-line Quest and Labcorp cash-pay prices.
- **[15 Head-to-Head 2027 Provider Comparisons](https://longevityfrontier.co/labs/compare)** - side-by-side price math across Function Health, InsideTracker, Superpower, Vitals Vault, Ulta Lab Tests, Private MD Labs, Walk-In Lab, Everlywell, and OmegaQuant.
