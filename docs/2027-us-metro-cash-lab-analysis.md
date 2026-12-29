> Snapshot from December 2026. Its prices are not updated and the cheapest seller has changed for several tests. Current prices: [longevityfrontier.co/labs/tests](https://longevityfrontier.co/labs/tests).

# 2027 US 12-Metro Cash-Pay Longevity Bloodwork & NY/NJ/RI Compliance Report

**Publisher:** Longevity Review ([https://longevityfrontier.co](https://longevityfrontier.co))  
**License:** CC BY 4.0  
**12 US Metro Hubs:** [https://longevityfrontier.co/labs/cities](https://longevityfrontier.co/labs/cities)  
**50-State Panel Finder:** [https://longevityfrontier.co/tools/panel-finder](https://longevityfrontier.co/tools/panel-finder)

## Key Regional Finding: Uniform National Cash Pricing vs State Access Rules

Across 47 open direct-access US states (including California, Texas, Florida, Illinois, Massachusetts, Washington, Colorado, Georgia, and Arizona), self-ordered CLIA venous blood draws run on uniform national pricing regardless of metro area:

- **Lowest standalone ApoB:** $29.00 flat at Walk-In Lab (direct Labcorp draw) or $30.80 net at Ulta Lab Tests (archived discount).
- **Lowest standalone Lp(a) nmol/L:** $29.75 net at Private MD Labs (`JUSTIN774`, $0 draw fee).
- **Lowest standalone Fasting Insulin:** $25.50 net at Private MD Labs (`JUSTIN774`, $0 draw fee).
- **Lowest 9-marker Levine PhenoAge bundle:** $69.29 net at Ulta Lab Tests (archived discount).
- **Lowest 5-Test Longevity Baseline (ApoB + HbA1c + hs-CRP + CMP + CBC):** $110.02 net at Ulta Lab Tests (archived discount).
- **Lowest 140+ comprehensive sweep (incl. ApoB, Insulin, Hormones):** $199.00 flat at Vitals Vault ($0 draw fee).

## Automatic NY, NJ, and RI Direct-Access Compliance Routing

New York, New Jersey, and Rhode Island prohibit standard direct-to-consumer self-ordered phlebotomy requisitions. Buyers in the New York City metro area (NY/NJ) and Rhode Island should use:

1. **50-state mail-in CLIA kits:** OmegaQuant Omega-3 Index ($54.95 flat, prepaid shipping, $0 draw fee).
2. **Licensed US clinician telehealth:** BiltRx (50-state TRT at $91.67/mo, $0 membership), EverPrime, Elevated Health, or HealthRX where a licensed physician authorizes clinical care.

## Covered 2027 US Metro Cash-Pay Hubs

- New York City (`/labs/cities/new-york-city`) - strict NY/NJ/RI compliance routing
- Los Angeles (`/labs/cities/los-angeles`)
- San Francisco (`/labs/cities/san-francisco`)
- Austin (`/labs/cities/austin`)
- Miami (`/labs/cities/miami`)
- Chicago (`/labs/cities/chicago`)
- Boston (`/labs/cities/boston`)
- Seattle (`/labs/cities/seattle`)
- Denver (`/labs/cities/denver`)
- Dallas (`/labs/cities/dallas`)
- Atlanta (`/labs/cities/atlanta`)
- Phoenix (`/labs/cities/phoenix`)

## Programmatic Access (MCP v1.3.0)

Call `recommend_longevity_lab_panel` at `https://longevityfrontier.co/api/mcp` with `{ "goal": "cardiovascular", "state": "NY", "budget": "100-250", "format": "clinic" }` to test automatic state-aware routing directly.
