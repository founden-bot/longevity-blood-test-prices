# How to Check If Two Public Blood Test Menus Are Equivalent After a Panel Is Discontinued or Renamed (2027)

Published by [Longevity Review](https://longevityfrontier.co) under CC BY 4.0. Educational and price-comparison reference only, not medical advice. Never upload or share personal lab results to compare prices.

- Interactive public menu equivalence checker: https://longevityfrontier.co/labs/compare-test-menus
- Full 79-test, 14-seller cash price comparison (order fees included): https://longevityfrontier.co/labs/tests
- Quest and Labcorp test number lookup: https://longevityfrontier.co/labs/test-code-lookup
- 105 named lab packages compared: https://longevityfrontier.co/labs/packages
- Free Remote MCP Server (read-only, zero auth, tool `check_public_test_menu_equivalence`): https://longevityfrontier.co/api/mcp

## Why returning lab customers run into price mismatches

When a direct-to-consumer blood test bundle is discontinued, renamed, or moved to another platform, two panels with nearly identical marketing titles often measure different things. Recent US changes affecting returning buyers include:

- **Rupa Health (closing January 20, 2027)** (Platform closing): Rupa Health stopped taking new orders on October 30, 2026 and closes its login on January 20, 2027 as orders move to Fullscript. Patients re-ordering standard Quest or Labcorp bloodwork can price the exact same tests directly without a practitioner account.
- **WellnessFX (discontinued)** (Discontinued): WellnessFX's standalone blood-panel service closed and its domain now redirects to Thorne's supplement store. Returning customers can match their old baseline or performance test list and price the same venous draws across active US sellers.
- **QuestDirect renamed to Quest Health** (Renamed platform & profiles): Quest Diagnostics rebranded QuestDirect to Quest Health and updated several named profile titles. Check whether a current Quest Health profile covers the exact tests from your older order before paying retail.
- **Pixel by Labcorp renamed to Labcorp OnDemand** (Renamed platform & profiles): Labcorp transitioned Pixel by Labcorp into Labcorp OnDemand and retired several older test codes (such as 140244 and 500108). Match your test list line by line before comparing a renamed Labcorp panel against cash-pay resellers.
- **Restructured annual membership (re-pricing repeat markers)** (Plan restructured): When an annual testing membership changes tiers or price at renewal, compare the exact repeat blood tests you actually want against a one-time cash order without paying for duplicate calculated ratios or unused markers.

## Eight checks before calling two public test menus equal

### 1. Advertised 'biomarker counts' vs actual lab orders

- **What to look for:** Menus advertising '60+ biomarkers' or '100+ biomarkers' without listing the exact underlying panels.
- **Why it breaks price equivalence:** One CMP reports 14 lines and one CBC with differential reports about 20 lines, while calculated ratios (non-HDL, LDL/HDL, A/G, eGFR, HOMA-IR) add zero lab cost. Always match the list of ordered tests, never the headline count.
- **Directory reference:** CMP: Quest 10231 / Labcorp 322000; CBC w/ diff: Quest 6399 / Labcorp 005009

### 2. Standard estradiol vs ultrasensitive estradiol (LC/MS)

- **What to look for:** A replacement bundle listing plain 'Estradiol' when the original menu specified 'Estradiol, Ultrasensitive (LC/MS)'.
- **Why it breaks price equivalence:** Immunoassay estradiol is cheaper than mass-spectrometry ultrasensitive estradiol and has a different measurement floor. The two methods are not interchangeable for price comparison.
- **Directory reference:** Standard: Quest 4021 / Labcorp 004515; Ultrasensitive LC/MS: Quest 30289 / Labcorp 004575

### 3. Standard CRP vs high-sensitivity CRP (hs-CRP)

- **What to look for:** A menu saying 'C-Reactive Protein' without 'High Sensitivity' or 'Cardiac'.
- **Why it breaks price equivalence:** Standard CRP and high-sensitivity CRP are distinct laboratory orders with different reporting ranges and prices.
- **Directory reference:** Standard CRP: Quest 4420 / Labcorp 006627; hs-CRP: Quest 10124 / Labcorp 120766

### 4. Total testosterone vs free and total testosterone

- **What to look for:** A renamed men's or hormone panel listing only 'Testosterone' instead of 'Testosterone, Free and Total' (or swapping LC-MS/MS for immunoassay).
- **Why it breaks price equivalence:** Free plus total testosterone (especially by LC-MS/MS and equilibrium dialysis) costs materially more than a standalone total testosterone immunoassay.
- **Directory reference:** Total: Quest 873 / Labcorp 004226

### 5. Standard lipid panel vs NMR LipoProfile vs Quest Cardio IQ

- **What to look for:** Two 'Advanced Lipid' or 'Heart' panels with similar titles at different sellers.
- **Why it breaks price equivalence:** Quest Cardio IQ (92145) uses ion mobility and bundles standard lipids, ApoB, and Lp(a); Quest 91604 is ion mobility alone. At Labcorp, NMR 884318 omits standard lipids while 884000 and 123638 include them plus an insulin resistance score.
- **Directory reference:** Quest 92145 vs 91604 vs 37847; Labcorp 884318 vs 884000 vs 123638

### 6. CMP vs BMP, and duplicate liver or glucose add-ons

- **What to look for:** A cheaper panel substituting a Basic Metabolic Panel (BMP, 8 lines) for a Comprehensive Metabolic Panel (CMP, 14 lines), or charging separately for fasting glucose or a hepatic panel beside a CMP.
- **Why it breaks price equivalence:** A BMP drops liver enzymes (ALT, AST, ALP), bilirubin, albumin, and total protein. Conversely, a CMP already includes fasting glucose and the hepatic panel markers.
- **Directory reference:** CMP: Quest 10231 / Labcorp 322000; Hepatic: Quest 10256 / Labcorp 322755; Glucose: Quest 483 / Labcorp 001032

### 7. Venous lab draw vs finger-prick mail-in kit (and specimen swaps)

- **What to look for:** A home finger-prick kit compared directly against a Quest or Labcorp venous draw, or a blood vs urine / RBC vs serum swap.
- **Why it breaks price equivalence:** Finger-prick capillary kits use a different collection method from venous draws. Specimen swaps (such as blood iodine Quest 16599 vs urine iodine 16601, or RBC magnesium vs serum magnesium) also change both the price and what is measured.
- **Directory reference:** Blood iodine: Quest 16599 (not 16601); Magnesium RBC: Quest 623 / Labcorp 080283

### 8. Switching Quest vs Labcorp, and reflex add-on charges

- **What to look for:** A cheaper reseller running the same test name at a different performing lab, or omitting reflex follow-up wording.
- **Why it breaks price equivalence:** Quest and Labcorp can use different assay platforms and reference ranges on repeat draws (for example, Labcorp Anti-CCP 164914 measures IgG and IgA while Quest 11173 measures IgG only). Reflex orders (ANA, celiac, CBC smear) can also add separate fees.
- **Directory reference:** Anti-CCP: Quest 11173 vs Labcorp 164914; ANA: Quest 249 / Labcorp 164947

## Dataset files included

1. `public-test-menu-equivalence-traps-2027.csv` (8 structured equivalence checks with Quest and Labcorp references)
2. `quest-labcorp-test-number-crosswalk-2027.csv` (72 verified Quest and Labcorp directory order numbers, checked 2026-12-29, with method and reflex notes)
3. `us-named-lab-packages-contents-2027.csv` (105 named Quest, Labcorp, Life Extension, Everlywell, LetsGetChecked, and myLAB Box packages, checked 2026-12-30, showing exact test lists, collection format, and bundled non-lab extras)

## Compare your exact original list without sharing results

1. Verify every test line and Quest/Labcorp order number in [Compare Two Public Blood Test Menus](https://longevityfrontier.co/labs/compare-test-menus) or [Quest and Labcorp Test Code Lookup](https://longevityfrontier.co/labs/test-code-lookup).
2. Price the exact matched list in one cash order (with your state and preferred lab network) at [US Lab Test Price Comparison](https://longevityfrontier.co/labs/tests).
3. If a clinic gave you a single package quote that also includes imaging scans or a physician visit, check it privately at [Private Screening Quote Checker](https://longevityfrontier.co/labs/screening-quote).
