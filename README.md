# Longevity Review Open Dataset (2027): US Blood-Test Prices, Optimal Ranges, Protocols & Clinical Calculators

## January 2027 Update (62 Tracked Providers · MCP v2.12.0)

- **[January 2027 Longevity Blood Panel, Biological Age & Telehealth Benchmark](docs/january-2027-longevity-buyer-benchmark.md)** ([JSON](data/january-2027-benchmark.json))
- **Live Interactive Checklist**: [January 2027 Longevity Blood Test Checklist](https://longevityfrontier.co/labs/new-year-blood-test-checklist?utm_source=github&utm_medium=referral&utm_campaign=jan2027-readme) | [Biological Age Tests ($66.28 to $499)](https://longevityfrontier.co/labs/biological-age-tests?utm_source=github&utm_medium=referral&utm_campaign=jan2027-readme) | [2027 Telehealth & Peptide Hub](https://longevityfrontier.co/treatments?utm_source=github&utm_medium=referral&utm_campaign=jan2027-readme)
- **Zero-Auth Remote MCP Server (v2.12.0, 25 tools)**: `https://longevityfrontier.co/api/mcp` | **Claude Connector (7 read-only tools)**: `https://longevityfrontier.co/api/mcp/claude`

---


[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Zenodo DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24819271-blue.svg)](https://zenodo.org/records/24819271)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-founden-bot-longevity-blood-test-prices-1574c5cf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-founden-bot-longevity-blood-test-prices-1574c5cf)


Open, citation-ready 2027 longevity dataset published by **[Longevity Review](https://longevityfrontier.co)** under **CC BY 4.0**. Designed for researchers, clinicians, longevity writers, AI agents, and developers building evidence-based blood-work and healthspan tools.

## What it costs in 2027: quick answers

The questions people ask before they buy, answered from the prices in this dataset and on the live pages (snapshot of 16 December 2026; the linked page always carries the current figure and every source).

- **How much does a biological age test cost?** In the US a biological age test costs $66.28 to $499, at the prices on each seller's page on 30 November 2026 (PhenoAge from three routine blood tests on 5 December 2026). The cheapest is PhenoAge from three routine blood tests ($66.28 at Ulta Lab Tests, with a free calculator), which is also validated by researchers outside any seller. At-home DNA methylation kits cost $299 to $499 a test. [Every price and source](https://longevityfrontier.co/labs/biological-age-tests)
- **Which biological age test should I buy?** For a first number, PhenoAge from a routine blood draw: it is the cheapest ($66.28) and its link to death and disease was confirmed in 11,432 adults followed for 12.6 years. For a DNA test, pick one whose clock was validated outside its seller: GrimAge Epigenetic Test Kit ($375) and TruAge ($499). Retest months apart with the same test. [Every price and source](https://longevityfrontier.co/labs/biological-age-tests)
- **How much does a longevity blood panel cost without insurance?** Self-ordered in the US, a longevity blood panel costs $114.20 for the five tests with the strongest outcome evidence (ApoB, HbA1c, hs-CRP, a metabolic panel and a blood count, one Quest draw at Ulta Lab Tests, 15% less with code LONGEVITY15), from $99 for a one-time 120 to 160+ marker Quest panel at Vitals Vault, $199 to $499 a year as a membership (Superpower, Everlywell 360, Function Health). All are HSA and FSA eligible, and none needs a doctor's visit. [Every price and source](https://longevityfrontier.co/labs/longevity-blood-test-panel)
- **How much do NAD+ injections cost?** NAD+ injections cost $90 to $199 a month through US telehealth clinics on their lowest-priced plans, prescription, online visit and shipping included, or $129 to $200 a month with no commitment (6 clinics, each price read on its own page 8 to 12 December 2026). The lowest full year is $1,080 at ProvnRx. For comparison, one 500 mg IV drip costs $350 to $650 a session at the clinics whose menus we read, and oral nicotinamide riboside (Tru Niagen) $49 a month. Compounded NAD+ is not FDA-approved, and no trial has shown it extends healthy life. [Every price and source](https://longevityfrontier.co/treatments/nad-plus-telehealth-cost)

## Dataset Files (CC BY 4.0)

| File | Format | Scope | Live Companion Tool / Hub |
| :--- | :--- | :--- | :--- |
| `data/single-biomarker-costs.csv` / `.json` | CSV, JSON | 27 single-biomarker US self-order lowest cash-pay prices (Quest, Labcorp, at-home DBS), reference vs longevity targets | [27 Biomarker Price Guides](https://longevityfrontier.co/labs/tests) & [Panel Builder](https://longevityfrontier.co/labs/panel-builder) |
| `data/phenoage-optimal-ranges-2027.csv` / `.json` | CSV, JSON | All 9 Morgan Levine (2018) / Liu (2019) PhenoAge markers, coefficients, US/SI units, standard vs optimal longevity ranges | [PhenoAge Calculator](https://longevityfrontier.co/labs/phenoage-calculator) |
| `data/homa-ir-thresholds-2027.csv` / `.json` | CSV, JSON | Peer-reviewed HOMA-IR (Matthews 1985), QUICKI (Katz 2000), and TG:HDL clinical insulin-resistance bands & SI conversions | [HOMA-IR Calculator](https://longevityfrontier.co/labs/homa-ir-calculator) |
| `data/omega3-index-dosing-2027.csv` / `.json` | CSV, JSON | Harris & von Schacky risk zones + Walker et al. (AJCN 2019) EPA+DHA daily dosing matrix by baseline % (3.0%-8.0%), body weight, and rTG vs ethyl ester form | [Omega-3 Index Calculator](https://longevityfrontier.co/labs/omega3-index-calculator) |
| `data/longevity-protocols-2027.csv` / `.json` | CSV, JSON | 10 goal-based 2027 blood-work protocols (ApoB Heart, PhenoAge, Metabolic/HOMA-IR, Hormones, Rapamycin/NAD+, Menopause, Athletes, At-Home) with DIY cost math | [2027 Longevity Protocols](https://longevityfrontier.co/labs/protocols) |
| `data/interventions.csv` | CSV | 55 evidence-graded longevity interventions (G1 proven in people through G7 claim outruns evidence) | [Evidence Matrix](https://longevityfrontier.co) |
| `data/human-trials.csv` & `human-trials-summary.json` | CSV, JSON | 354 completed human clinical trials indexed by intervention and endpoint | [Human Trials Index](https://longevityfrontier.co) |
| `data/longevity-prices.json` / `.md` | JSON, MD | Full verified US self-order lab broker & longevity telehealth 12-month cash-pay index | [Live Price Index](https://longevityfrontier.co/labs/price-index) |
| `docs/2027-longevity-blood-test-benchmark.md` | MD | 2027 US Longevity Blood Test Benchmark report (DIY Quest/Labcorp vs $199-$489 annual memberships) | [15 Provider Comparisons](https://longevityfrontier.co/labs/compare) |

---

## Live Interactive Calculators & Buyer Tools

- **[Morgan Levine PhenoAge Biological Age Calculator](https://longevityfrontier.co/labs/phenoage-calculator)**: Computes PhenoAge biological age, 10-year mortality score `M`, and per-marker year drivers in US or SI units, with a 9-marker DIY Quest blood panel from $54.40 net.
- **[HOMA-IR, QUICKI & TG:HDL Insulin Resistance Calculator](https://longevityfrontier.co/labs/homa-ir-calculator)**: Instant fasting glucose + fasting insulin sensitivity scoring with US/SI unit switching and lowest cash-pay fasting insulin lab routes.
- **[Omega-3 Index & EPA+DHA Dosing Calculator](https://longevityfrontier.co/labs/omega3-index-calculator)**: Estimates daily EPA+DHA dose (triglyceride vs ethyl ester) required to reach the >= 8.0% RBC Omega-3 Index longevity band, paired with CLIA at-home testing.
- **[2027 Interactive Longevity Blood Panel Builder](https://longevityfrontier.co/labs/panel-builder)**: Select up to 16 core longevity biomarkers (ApoB, Lp(a), hs-CRP, HbA1c, Fasting Insulin, Cystatin C, Omega-3 Index, Hormones) to compare DIY Quest/Labcorp/OmegaQuant pricing against Superpower ($199/yr), Function Health ($365/yr), and InsideTracker ($489).
- **[10 Goal-Based 2027 Longevity Lab Protocols](https://longevityfrontier.co/labs/protocols)**: Exact biomarker lists, retest cadences, and verified DIY self-order math by health goal.
- **[Verified Lab & Clinic Deal Codes Hub](https://longevityfrontier.co/codes)**: Active, verified discount codes and real all-in annual price breakdowns (including draw fees).

---

## Verified 2027 US Cash-Pay Blood Test Benchmarks

| Panel / Goal | Cheapest Self-Order Route | Verified Code | Est. Net Price (HSA/FSA Eligible) |
| :--- | :--- | :--- | :--- |
| Levine PhenoAge 3-Test (CMP + CBC w/ Diff + hs-CRP) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $54.40 - $66.28 (+ $12.95 draw) |
| 5-Test Longevity Baseline (ApoB + HbA1c + hs-CRP + CMP + CBC) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $110.02 net (+ $12.95 draw) |
| Cardiometabolic + ApoB + Lp(a) | Ulta Lab Tests (Quest) | `LONGEVITY15` (partner links) | $120.90 net (+ $12.95 draw) |
| 120+ Biomarker Quest Sweep (No Subscription) | Vitals Vault (Quest) | None needed | $99 all-in ($0 draw fee) |
| 140+ Quest Sweep w/ ApoB & Fasting Insulin | Vitals Vault (Quest) | None needed | $199 all-in ($0 draw fee) |
| At-Home RBC Omega-3 Index (CLIA Dried Blood Spot) | OmegaQuant | Check `/codes` | $54.95 Basic / $79.95 Plus / $99.95 Complete ($0 draw) |
| At-Home HbA1c / Thyroid / Metabolism / Anti-Aging Kits | myLab Box | None needed | $74 HbA1c / $99 Metabolism / $139 Thyroid / $225 Anti-Aging ($0 draw) |
| Nationwide Walk-In Panels (4,500+ US draw sites, Labcorp) | Walk-In Lab | None needed | Standalone IGF-1 ($75) & full hormone/metabolic panels |
| Labcorp Walk-In (Lp(a) / HbA1c / CBC+CMP) | Private MD Labs | `JUSTIN774` (15% off) | ~$33 to $48.45 |
| Standalone ApoB / hs-CRP All-In Draw | Everlywell | None needed | $50 ApoB / $56 hs-CRP |

---

## Free 1-Line Embeddable Calculators (Substacks, Blogs, Clinics & Coaches)

Drop any of our four calculators onto any HTTPS website (WordPress, Ghost, Webflow, Notion, or custom HTML) in one line. Zero API keys, zero logins, and zero reader blood values stored on our servers. Grab custom tags or Substack-friendly links at **[longevityfrontier.co/embed](https://longevityfrontier.co/embed)**.

```html
<!-- 1. PhenoAge Biological Age Calculator (US + SI) -->
<iframe src="https://longevityfrontier.co/embed/phenoage?from=embed_github" title="PhenoAge Biological Age Calculator by Longevity Review" width="100%" height="920" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>

<!-- 2. HOMA-IR & QUICKI Insulin Resistance Calculator (US + SI) -->
<iframe src="https://longevityfrontier.co/embed/homa-ir?from=embed_github" title="HOMA-IR Insulin Resistance Calculator by Longevity Review" width="100%" height="780" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>

<!-- 3. Omega-3 Index EPA+DHA Dosing Calculator -->
<iframe src="https://longevityfrontier.co/embed/omega3-index?from=embed_github" title="Omega-3 Index Dosing Calculator by Longevity Review" width="100%" height="780" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>

<!-- 4. Custom Longevity Lab Panel Cost Optimizer -->
<iframe src="https://longevityfrontier.co/embed/panel-optimizer?from=embed_github" title="Custom Longevity Lab Panel Cost Optimizer by Longevity Review" width="100%" height="980" style="border:1px solid #e5e7eb;border-radius:8px;max-width:780px;background:#fff;" loading="lazy"></iframe>
```

---

## Free Remote MCP Server Quickstart (Claude, Cursor, AI Agents)

Longevity Review hosts a public, read-only Streamable HTTP **Model Context Protocol (MCP)** server with zero authentication required:

- **Endpoint:** `https://longevityfrontier.co/api/mcp`
- **Official MCP Registry:** `co.longevityfrontier/longevity-review` v1.1.0 ([Registry API](https://registry.modelcontextprotocol.io/v0/servers?search=longevityfrontier))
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
1. `calculate_phenoage`: Computes Morgan Levine (2018) / Liu (2019) PhenoAge biological age, 10-year mortality score `M`, and per-marker year drivers (US or SI units).
2. `calculate_homa_ir`: Computes HOMA-IR, QUICKI, and optional TG:HDL insulin-resistance score and clinical band (US or SI units).
3. `calculate_omega3_dose`: Computes RBC Omega-3 Index cardiovascular risk band and daily EPA+DHA dosing target (triglyceride vs ethyl ester) to reach >= 8.0%.
4. `compare_lab_panel_prices`: Computes lowest verified US cash-pay self-order lab routes for any custom biomarker combination.
5. `compare_longevity_telehealth`: Ranks verified 12-month US cash-pay telehealth costs by goal (GLP-1, TRT, longevity Rx, NAD+) and state.
6. `lookup_longevity_evidence`: Queries human evidence grades (G1-G7) and clinical trial summaries across the graded corpus.

---

## Citation

> Longevity Review (2026-2027). *Evidence-Graded Longevity Interventions, Human Trials, Clinical Calculator Reference Tables, and Open US Biomarker Price Index*. Zenodo DOI: [10.5281/zenodo.24819271](https://zenodo.org/records/24819271). Live calculators and price index at `https://longevityfrontier.co/labs/price-index`.

Educational only, not medical advice. Licensed under [CC BY 4.0](LICENSE).

## 2027 Annual Lab & Longevity Clinic Spend Optimizer (MCP v1.1.0)

In addition to single-biomarker cash-pay prices, Longevity Review publishes an interactive **Annual Lab & Clinic Spend Optimizer** ([longevityfrontier.co/labs/spend-optimizer](https://longevityfrontier.co/labs/spend-optimizer)) and exposes the same deterministic engine via the `optimize_annual_longevity_spend` tool on our public Streamable HTTP MCP server (`https://longevityfrontier.co/api/mcp`).

### 2027 Verified Longevity Telehealth Benchmark (12-Month All-In Cost)

| Clinic / Program | Focus | Verified Listed Monthly Range | 12-Month Modeled Cost | Breakdown |
| :--- | :--- | :--- | :--- | :--- |
| **EverPrime** | NAD+ injections/spray, Sermorelin, Glutathione, Vitamin B12, Microdosing GLP-1 | $35 to $189/mo | **$679.80/yr** (longevity-rx) | [EverPrime pricing & code audit](https://longevityfrontier.co/codes/everprime) |
| **Nu Image Medical** | NAD+, Sermorelin, GLP-1, TRT | $89 to $199/mo | $1,068 to $1,188/yr | [12-month cost calculator](https://longevityfrontier.co/labs/cost-calculator) |
| **HealthRX** | Rapamycin, Metformin, NAD+, GLP-1 | $105 to $107/mo | $1,260 to $1,284/yr | [Longevity clinic comparisons](https://longevityfrontier.co/labs/compare) |

*Note: All self-order blood lab and telehealth prices are audited from public US cash-pay listings. Walk-In Lab orders operate across 47 US states (excluding NY, NJ, RI).*

### Machine-Readable 2027 Benchmark CSV Tables (CC BY 4.0)

- [`data/2027-us-blood-panel-prices.csv`](./data/2027-us-blood-panel-prices.csv) - Verified US self-order cash-pay blood panel & single-biomarker net prices (Ulta Lab Tests with `LONGEVITY15`, Private MD Labs with `JUSTIN774`, Vitals Vault, Everlywell, OmegaQuant, myLab Box, Walk-In Lab, Function Health)
- [`data/2027-us-longevity-telehealth-12mo-costs.csv`](./data/2027-us-longevity-telehealth-12mo-costs.csv) - Verified 12-month effective US longevity, GLP-1, NAD+, and TRT telehealth pricing (EverPrime, HealthRX, Direct Meds, Strut Health, Elevated Health, BiltRx, Gala TRT)

### 2027 Commercial Buyer Guides on Longevity Review

- [Longevity Blood Panel Cost (2027)](https://longevityfrontier.co/labs/longevity-blood-test-panel) - the 5 core tests, one-time full Quest panels and yearly memberships, priced
- [ApoB, Lp(a) & hs-CRP Direct-to-Consumer Lab Prices 2027](https://longevityfrontier.co/labs/compare/apob-lpa-hscrp-direct-to-consumer-lab-prices-2027) - Standalone & bundled cardiovascular biomarker pricing
- [Biological Age Test Cost (2027)](https://longevityfrontier.co/labs/biological-age-tests) - every consumer test priced, from PhenoAge on routine blood to $499 DNA methylation kits, graded on outside evidence
- [ApoB Test Cost Without Insurance 2027](https://longevityfrontier.co/labs/compare/apob-test-cost-without-insurance-2027)
- [Lp(a) Blood Test Price Comparison 2027](https://longevityfrontier.co/labs/compare/lpa-blood-test-price-comparison-2027)
- [Omega-3 Index Test Cost: OmegaQuant vs Quest & Labcorp](https://longevityfrontier.co/labs/compare/omega-3-index-test-cost-omegaquant-vs-quest-labcorp-2027)
- [Comprehensive Hormone & TRT Lab Panel Cost 2027](https://longevityfrontier.co/labs/compare/comprehensive-hormone-and-trt-lab-panel-cost-2027)
- [Biological Age & Epigenetic Test Cost 2027](https://longevityfrontier.co/labs/biological-age-tests)
- [DEXA Scan Cost Guide 2027](https://longevityfrontier.co/labs/compare/dexa-scan-cost-guide-2027)
- [NAD+ Telehealth Pricing Comparison 2027](https://longevityfrontier.co/treatments/nad-plus-telehealth-cost)
- [Metformin & Rapamycin Telehealth Cost 2027](https://longevityfrontier.co/labs/compare/metformin-and-rapamycin-telehealth-cost-2027)
- [Peptide Telehealth Clinic Prices 2027](https://longevityfrontier.co/labs/compare/peptide-telehealth-clinic-prices-2027)
- [Function Health vs InsideTracker vs Direct Labs 2027](https://longevityfrontier.co/labs/compare/function-health-vs-insidetracker-vs-direct-labs-2027)
- [Walk-In Lab vs Ulta Lab Tests vs Private MD Labs 2027](https://longevityfrontier.co/labs/compare/walk-in-lab-vs-ulta-lab-tests-vs-private-md-labs-2027)
- [At-Home Blood Test Kits vs Labcorp & Quest Cost 2027](https://longevityfrontier.co/labs/compare/at-home-blood-test-kits-vs-labcorp-quest-cost-2027)

### Canonical 2027 Datasets & Interactive Consumer Tools (Updated Dec 2026)

| File / Tool | Coverage | Direct Link |
|---|---|---|
| `data/2027-us-longevity-lab-prices.csv` | 34 verified 2027 US panels & standalone biomarkers (Ulta `LONGEVITY15`, Private MD Labs `JUSTIN774`, Vitals Vault, Walk-In Lab, myLab Box, OmegaQuant, Everlywell, Function Health, InsideTracker) with NY/NJ/RI gating & all-in draw fees | [CSV](data/2027-us-longevity-lab-prices.csv) |
| `data/2027-telehealth-pricing.json` | 12 verified 2027 US telehealth protocols across Longevity Rx, GLP-1, NAD+, and TRT (EverPrime, HealthRX, Direct Meds, Nu Image Medical, Strut Health, Effecty, Elevated Health, BiltRx, Gala TRT) | [JSON](data/2027-telehealth-pricing.json) |
| Custom Longevity Panel Builder | Interactive 5-goal panel builder with 50-state NY/NJ/RI self-order gating & cheapest-lab split optimizer | [longevityfrontier.co/labs/panel-builder](https://longevityfrontier.co/labs/panel-builder) |
| Optimal Biomarker Targets Lookup | 42 longevity vs standard clinical reference ranges with cheapest lab test & clinician protocol routing | [longevityfrontier.co/labs/biomarker-targets](https://longevityfrontier.co/labs/biomarker-targets) |
| Annual Lab Budget Optimizer ($150/$350/$750) | Interactive 3-budget x 4-goal stack planner with NY/NJ/RI gating, JSON dataset (`data/2027-annual-lab-budget-stacks.json`), and printable 2027 protocol | [longevityfrontier.co/tools/lab-budget-planner](https://longevityfrontier.co/tools/lab-budget-planner) |
| 2027 Provider, Biomarker & Blood-Panel Cost Guides (24 Guides) | Bottom-funnel 2027 US cash-pay comparisons (`/vs`, `/biomarkers`, `/panels`) with verified promo codes and retest reminders | [longevityfrontier.co/panels](https://longevityfrontier.co/panels) |
| `data/2027-us-cash-pay-biomarker-benchmark.json` | Canonical 2027 US cash-pay biomarker benchmark, Stack-Cost Overlap Calculator (`/tools/stack-cost-calculator`), & 12 US metro hubs (`/labs/cities`) | [JSON](data/2027-us-cash-pay-biomarker-benchmark.json) |
## 2027 Cash-Pay Analyses & Interactive 50-State Matcher (Dec 2026 / 2027 Update)

- **4-Step 50-State Longevity Blood Panel Finder:** [https://longevityfrontier.co/tools/panel-finder](https://longevityfrontier.co/tools/panel-finder) (automatic NY/NJ/RI compliance routing + confirmed codes `LONGEVITY15` & `JUSTIN774`)
- **Membership vs Cash-Pay Biomarker Analysis:** [`docs/2027-membership-vs-cash-lab-analysis.md`](./docs/2027-membership-vs-cash-lab-analysis.md) (Function Health, InsideTracker, Superpower, Mito Health, Lifeforce, AgelessRx, Hone Health vs DIY Quest/Labcorp cash-pay)
- **12-Metro US Cash-Pay & NY/NJ/RI Compliance Report:** [`docs/2027-us-metro-cash-lab-analysis.md`](./docs/2027-us-metro-cash-lab-analysis.md)
- **Remote MCP Server v1.5.0 (10 free tools incl. `recommend_longevity_lab_panel`, `optimize_biomarker_cart`, `plan_phenoage_retest_cadence` & `plan_annual_lab_budget`):** `https://longevityfrontier.co/api/mcp`
- **Custom 3-to-12 Biomarker Bundle Builder:** [https://longevityfrontier.co/tools/biomarker-bundle-builder](https://longevityfrontier.co/tools/biomarker-bundle-builder)
- **12-Month PhenoAge & Longevity Lab Retest Cadence Planner:** [https://longevityfrontier.co/tools/phenoage-retest-planner](https://longevityfrontier.co/tools/phenoage-retest-planner)
- **12 Goal & Age-Bracket Blood-Panel Protocol Hubs:** [https://longevityfrontier.co/protocols](https://longevityfrontier.co/protocols)

## 2027 Open Cost Benchmark PDF Suite (15 Reports + CSV/JSON)

Interactive HTML catalog (GitHub Pages): https://founden-bot.github.io/longevity-blood-test-prices/

| Code | 2027 Open Benchmark Report | PDF | CSV | JSON | Canonical Guide |
|---|---|---|---|---|---|
| `LR-2027-01` | 2027 US Cash-Pay Longevity Blood Panel Cost Index | [PDF](reports/2027/2027-us-longevity-blood-panel-cost-index.pdf) | [CSV](data/2027/2027-us-longevity-blood-panel-cost-index.csv) | [JSON](data/2027/2027-us-longevity-blood-panel-cost-index.json) | [Guide](https://longevityfrontier.co/labs/price-index) |
| `LR-2027-02` | 2027 ApoB, Lp(a) & Cardiometabolic Cash-Pay Lab Price Benchmark | [PDF](reports/2027/2027-apob-lpa-direct-to-consumer-lab-price-benchmark.pdf) | [CSV](data/2027/2027-apob-lpa-direct-to-consumer-lab-price-benchmark.csv) | [JSON](data/2027/2027-apob-lpa-direct-to-consumer-lab-price-benchmark.json) | [Guide](https://longevityfrontier.co/labs/apob) |
| `LR-2027-03` | 2027 Levine PhenoAge 9-Biomarker Blood Test Cost & Reference Guide | [PDF](reports/2027/2027-levine-phenoage-9-biomarker-cost-and-reference.pdf) | [CSV](data/2027/2027-levine-phenoage-9-biomarker-cost-and-reference.csv) | [JSON](data/2027/2027-levine-phenoage-9-biomarker-cost-and-reference.json) | [Guide](https://longevityfrontier.co/labs/phenoage) |
| `LR-2027-04` | 2027 Epigenetic Biological-Age Clocks vs Routine Blood Panels Benchmark | [PDF](reports/2027/2027-epigenetic-biological-age-clocks-vs-blood-panels-benchmark.pdf) | [CSV](data/2027/2027-epigenetic-biological-age-clocks-vs-blood-panels-benchmark.csv) | [JSON](data/2027/2027-epigenetic-biological-age-clocks-vs-blood-panels-benchmark.json) | [Guide](https://longevityfrontier.co/treatments/epigenetic-age-vs-blood-tests) |
| `LR-2027-05` | 2027 US GLP-1 & Metabolic Longevity Telehealth Annual Cost Index | [PDF](reports/2027/2027-us-glp1-longevity-telehealth-annual-cost-index.pdf) | [CSV](data/2027/2027-us-glp1-longevity-telehealth-annual-cost-index.csv) | [JSON](data/2027/2027-us-glp1-longevity-telehealth-annual-cost-index.json) | [Guide](https://longevityfrontier.co/treatments/glp1-longevity-telehealth) |
| `LR-2027-06` | 2027 US TRT & Enclomiphene Telehealth Annual Cost & Lab Benchmark | [PDF](reports/2027/2027-us-trt-enclomiphene-telehealth-annual-cost-benchmark.pdf) | [CSV](data/2027/2027-us-trt-enclomiphene-telehealth-annual-cost-benchmark.csv) | [JSON](data/2027/2027-us-trt-enclomiphene-telehealth-annual-cost-benchmark.json) | [Guide](https://longevityfrontier.co/treatments/trt-baseline-followup-labs) |
| `LR-2027-07` | 2027 NAD+ & Sermorelin Peptide Telehealth Pricing Comparison | [PDF](reports/2027/2027-nad-sermorelin-peptide-telehealth-pricing-benchmark.pdf) | [CSV](data/2027/2027-nad-sermorelin-peptide-telehealth-pricing-benchmark.csv) | [JSON](data/2027/2027-nad-sermorelin-peptide-telehealth-pricing-benchmark.json) | [Guide](https://longevityfrontier.co/treatments/nad-plus-telehealth-cost) |
| `LR-2027-08` | 2027 Rapamycin & Metformin Off-Label Longevity Prescribing & Lab Cost Guide | [PDF](reports/2027/2027-rapamycin-metformin-longevity-prescribing-and-lab-cost-guide.pdf) | [CSV](data/2027/2027-rapamycin-metformin-longevity-prescribing-and-lab-cost-guide.csv) | [JSON](data/2027/2027-rapamycin-metformin-longevity-prescribing-and-lab-cost-guide.json) | [Guide](https://longevityfrontier.co/treatments/rapamycin-lab-monitoring) |
| `LR-2027-09` | 2027 Women's Menopause & Perimenopause HRT Telehealth + Lab Cost Guide | [PDF](reports/2027/2027-womens-menopause-hrt-telehealth-and-hormone-lab-cost-guide.pdf) | [CSV](data/2027/2027-womens-menopause-hrt-telehealth-and-hormone-lab-cost-guide.csv) | [JSON](data/2027/2027-womens-menopause-hrt-telehealth-and-hormone-lab-cost-guide.json) | [Guide](https://longevityfrontier.co/treatments/menopause-hrt-labs-cost) |
| `LR-2027-10` | 2027 Executive Physical & Longevity Clinic Cost Comparison ($4,500-$25,000 vs DIY $199-$499) | [PDF](reports/2027/2027-executive-physical-and-longevity-clinic-cost-comparison.pdf) | [CSV](data/2027/2027-executive-physical-and-longevity-clinic-cost-comparison.csv) | [JSON](data/2027/2027-executive-physical-and-longevity-clinic-cost-comparison.json) | [Guide](https://longevityfrontier.co/labs/compare) |
| `LR-2027-11` | 2027 NY, NJ & RI Direct-Access Blood Testing & 50-State Telehealth Access Matrix | [PDF](reports/2027/2027-ny-nj-ri-direct-access-blood-testing-50-state-matrix.pdf) | [CSV](data/2027/2027-ny-nj-ri-direct-access-blood-testing-50-state-matrix.csv) | [JSON](data/2027/2027-ny-nj-ri-direct-access-blood-testing-50-state-matrix.json) | [Guide](https://longevityfrontier.co/labs/order-blood-tests-without-a-doctor) |
| `LR-2027-12` | 2027 HSA & FSA Eligible Preventive Blood Panels & Longevity Spending Guide | [PDF](reports/2027/2027-hsa-fsa-eligible-preventive-blood-panels-spending-guide.pdf) | [CSV](data/2027/2027-hsa-fsa-eligible-preventive-blood-panels-spending-guide.csv) | [JSON](data/2027/2027-hsa-fsa-eligible-preventive-blood-panels-spending-guide.json) | [Guide](https://longevityfrontier.co/labs/hsa-fsa-blood-tests) |
| `LR-2027-13` | 2027 Continuous Glucose Monitor (CGM) vs HOMA-IR & HbA1c Blood Test Benchmark | [PDF](reports/2027/2027-cgm-metabolic-insulin-resistance-homa-ir-cost-benchmark.pdf) | [CSV](data/2027/2027-cgm-metabolic-insulin-resistance-homa-ir-cost-benchmark.csv) | [JSON](data/2027/2027-cgm-metabolic-insulin-resistance-homa-ir-cost-benchmark.json) | [Guide](https://longevityfrontier.co/treatments/cgm-metabolic-bloodwork-cost) |
| `LR-2027-14` | 2027 DEXA, VO2 Max & Coronary Artery Calcium (CAC) Screening Cost Guide | [PDF](reports/2027/2027-dexa-vo2max-cac-cardiovascular-screening-cost-guide.pdf) | [CSV](data/2027/2027-dexa-vo2max-cac-cardiovascular-screening-cost-guide.csv) | [JSON](data/2027/2027-dexa-vo2max-cac-cardiovascular-screening-cost-guide.json) | [Guide](https://longevityfrontier.co/labs/vo2-max) |
| `LR-2027-15` | 2027 Omega-3 Index, Vitamin D, hs-CRP & Micronutrient Lab Cost Benchmark | [PDF](reports/2027/2027-omega3-index-vitamin-d-hscrp-micronutrient-lab-cost-benchmark.pdf) | [CSV](data/2027/2027-omega3-index-vitamin-d-hscrp-micronutrient-lab-cost-benchmark.csv) | [JSON](data/2027/2027-omega3-index-vitamin-d-hscrp-micronutrient-lab-cost-benchmark.json) | [Guide](https://longevityfrontier.co/labs/vitamin-d) |
