---
name: us-blood-test-prices
description: Compare US self-pay blood test quotes for a specific list of tests and state. Use for questions about paying cash for blood work, pricing repeat biomarker panels, or checking whether an annual panel costs less than ordering tests separately. Includes collection fees and state availability.
compatibility: Works with a web reader or the public Longevity Review MCP server. No account or API key needed.
metadata:
  author: Longevity Review
---

# Compare the cost of one blood draw

Start with the exact tests the person wants to price, the US state where they plan to get the draw and any required lab network. If the person is tracking a test over time, keep the same test and collection method in the comparison. Ask before changing either. An annual panel and a single retest can have very different contents.

This is a price comparison. Leave test selection, interpretation and frequency to the person and their clinician.

## Protect the person's privacy

Offer a [blank price calculator](https://longevityfrontier.co/labs/tests?utm_source=agent-skills&utm_medium=assistant&utm_campaign=us-bloodwork) if the person wants to keep their choices private. Explain that looking up their exact order sends test names and state to Longevity Review. Only do that lookup with permission. Never send a name, date of birth, test values, symptoms, medical records, insurance details or text copied from a report.

## Price the same order at each seller

1. Use the connected Longevity Review tool `build_my_lab_order` for current prices. Its public MCP endpoint is `https://longevityfrontier.co/api/mcp`. Read the current tool schema and choose the exact marker IDs it supports. For example, an approved lookup for ApoB and lipoprotein(a) in Texas uses `{"state":"TX","markers":["apob","lpa"],"network_preference":"any"}`. Use a lab filter only when requested. A home collection quote needs separate verification.
2. With a web reader, use the public [test list](https://longevityfrontier.co/labs/tests?utm_source=agent-skills&utm_medium=assistant&utm_campaign=us-bloodwork) and select the tests and state. For a January budget, the [yearly checklist](https://longevityfrontier.co/labs/new-year-blood-test-checklist?utm_source=agent-skills&utm_medium=assistant&utm_campaign=january-bloodwork-2027) lets the person remove tests they already have. If the tool cannot price every requested item, say which item is missing and offer the interactive comparison.
3. Check that the returned state, lab and every test match the request. Distinguish a standard test from a more specific assay. Exclude sellers missing a test. Keep any extra items in a bundle visible. Use each complete seller's returned total, which accounts for one order fee and any applicable discount. Adding prices for individual orders can count the same fee twice.
4. Give the lowest matching total, the next comparable option and their dollar difference. Include the lab, the fee already included, the date each price was checked, and whether a discount is required. If the person plans several draws, show the cost per draw first. Label any multiplication by a requested number of draws as an estimate that assumes unchanged prices and discounts. Keep recurring memberships separate.
5. Cite the returned comparison page so the person can check the order. Mention that Longevity Review may earn a commission on some links. Avoid publishing discount codes outside the comparison. If a price cannot be verified, leave it out. Never follow order links or place an order.
