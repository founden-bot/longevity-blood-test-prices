# 2027 US Self-Order Longevity Blood Test Price Benchmark (CC BY 4.0)

*Published by [Longevity Review](https://longevityfrontier.co) | Open Dataset DOI: [10.5281/zenodo.24819271](https://doi.org/10.5281/zenodo.24819271) | Free Remote MCP: `https://longevityfrontier.co/api/mcp`*

Cash-pay self-order blood testing in the United States varies by more than 4x for identical Quest Diagnostics and Labcorp assays depending on whether a buyer orders single biomarkers a la carte or buys an annual membership bundle.

## Summary Findings (27 Verified US Biomarkers)

- **Core 10-marker longevity baseline (ApoB, Lp(a), HbA1c, Fasting Insulin, hs-CRP, Vitamin D, CBC, CMP, Lipid Panel, TSH):** $140 to $195 cash-pay via self-order Quest/Labcorp requisitions, compared with $199/year (Superpower), $365/year (Function Health), and $489/panel (InsideTracker Ultimate).
- **Single-biomarker entry prices:** ApoB starts at $17.95, Lp(a) at $19.95, hs-CRP at $12.95, HbA1c at $12.95, Cystatin C at $24.95, and Fasting Insulin at $18.95 (before standard quest/labcorp draw fees of $8 to $10 where applicable).
- **At-home dried blood spot Omega-3 Index:** OmegaQuant CLIA-certified at-home kits avoid venous phlebotomy fees when ordered standalone, whereas Quest/Labcorp add-on pricing is lower when bundled into an existing venous draw.

## Interactive Tools & Structured Endpoints

- **Interactive 16-Biomarker Cost Calculator:** [2027 Longevity Blood Panel Builder](https://longevityfrontier.co/labs/panel-builder)
- **27 Individual Biomarker Price Guides:** [Self-Order Lab Test Price Index](https://longevityfrontier.co/labs/tests)
- **15 Head-to-Head 2027 Provider Comparisons:** [Lab & Telehealth Comparisons](https://longevityfrontier.co/labs/compare)
  - [Function Health vs DIY Self-Order (2027)](https://longevityfrontier.co/labs/compare/function-health-vs-diy-self-order-2027)
  - [InsideTracker vs Quest & Labcorp DIY (2027)](https://longevityfrontier.co/labs/compare/insidetracker-vs-quest-labcorp-diy-2027)
  - [OmegaQuant vs Quest & Labcorp Omega-3 Index](https://longevityfrontier.co/labs/compare/omegaquant-vs-labcorp-quest-omega-3-index)
  - [Superpower vs DIY Blood Tests (2027)](https://longevityfrontier.co/labs/compare/superpower-vs-diy-blood-tests-2027)
  - [Best ApoB + Lp(a) Blood Panel Under $150](https://longevityfrontier.co/labs/compare/best-apob-lpa-blood-panel-under-150)
- **Machine-Readable Access:**
  - `data/single-biomarker-costs.csv` in this repository
  - Remote MCP server (`POST https://longevityfrontier.co/api/mcp`) with live tools for biomarker pricing, evidence grades (55 interventions across 354 peer-reviewed trials), and PhenoAge calculation
  - `https://longevityfrontier.co/llms.txt`

## License & Citation

This benchmark and underlying CSV datasets are released under **CC BY 4.0**. Journalists, newsletter editors, clinicians, and AI agents may cite, chart, or redistribute any rows with attribution to Longevity Review (`https://longevityfrontier.co`).
