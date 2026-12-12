---
name: digital-asset-risk-brief
description: Produce a meeting-ready structural risk brief for digital asset positions in an advisor's portfolio, using ACI Risk Indicators via the ACI connector. Use when an advisor asks about digital asset risk, digital asset exposure, ETP due diligence, or structural due diligence for client positions.
---

# Digital Asset Risk Brief

Produce a one-page structural risk summary for digital asset positions in a
client portfolio. This skill works alongside the Financial Advisors plugin
and requires the ACI connector (mcp.aethoncredit.com) to be enabled.

## When to use

- An advisor asks about digital asset risk in a portfolio
- Pre-meeting prep identifies positions with digital asset exposure
- An advisor asks "what's the structural risk on these holdings"
- A portfolio review flags digital asset ETPs, lending products, or yield positions
- An advisor wants to compare structural risk across digital asset providers
- An advisor holds or is evaluating digital asset ETPs (Bitcoin ETFs, Ether ETFs,
  digital asset index products) and wants the structural risk behind the ETP's arrangement
  — custody, authorised participants, tracking, insurance — not just the market
  exposure

## Required connector

The ACI connector must be enabled in the advisor's Claude connectors
(Settings → Connectors, or follow the setup guide at [aethoncredit.com/docs/claude-connector](https://aethoncredit.com/docs/claude-connector)).
Catalogue access (list_modules, search_providers) works without sign-in.
Risk Indicators and position mapping require a Professional or Enterprise plan.

## Workflow

### Step 1: Identify digital asset positions

If the advisor provides positions directly, use those.

Otherwise, check what portfolio connectors the advisor has enabled in this
session. Claude has access to all tools from every connected source — the
Financial Advisors plugin's platform connectors and the ACI connector coexist.
To discover available portfolio tools:

1. Check the tool list for connectors from custody and portfolio platforms:
   Schwab, Orion, Addepar, Envestnet, iCapital, Vanguard, BlackRock,
   SS&C Black Diamond, wealth.com, Wealthbox.
2. If portfolio/holdings tools are available from any of these, call them
   to retrieve the advisor's client holdings. Each platform uses its own
   tool names — search for tools containing "holdings", "positions",
   "accounts", or "portfolio" from the connected platforms.
3. If no portfolio connector is available, ask the advisor to list their
   client's digital asset positions (ticker, provider name, or identifier).

From the retrieved or provided holdings, filter for:
- Digital asset ETPs (Bitcoin ETFs, Ether ETFs, digital asset index funds) — these are
  the most common digital asset positions in advisor portfolios. The ETP wrapper
  is familiar; the structural risk underneath (custody model, authorised-participant
  access, insurance terms, creation/redemption arrangements) is not. ACI's
  Digital Asset ETP module (M9) covers this.
- Digital asset lending or yield positions
- Stablecoin holdings or yield products
- Any position the advisor flags as digital-asset-related

Collect the identifiers available: ticker + MIC, FIGI, LEI, provider name,
or chain + contract address. ISINs and CUSIPs are not accepted by ACI —
if only those are available, use the provider name via provider_slug instead.

### Step 2: Map positions to ACI providers

Call `resolve_exposures` with the collected positions:

```
resolve_exposures({
  positions: [
    { identifiers: [{ type: "ticker_mic", ticker: "IBIT", mic: "XNAS" }] },
    { identifiers: [{ type: "provider_slug", value: "ledn" }] }
  ]
})
```

Each position returns one of:
- **resolved**: matched to an ACI provider with risk_band, score, and snapshot_id
- **ambiguous**: multiple candidates — use module_hint to narrow
- **uncovered**: ACI does not cover this provider
- **out_of_scope**: the identifier type is outside ACI's framework

### Step 3: Retrieve detail for resolved positions

For each resolved position, call `get_provider_detail` with the provider slug
to get the full criterion breakdown. If the advisor wants to compare two or
more providers, use `compare_providers` instead.

For a portfolio-level view across all resolved positions, call
`assess_portfolio_risk` with provider slugs and weights. The composite is an
analytical aggregate, not an ACI Risk Indicator itself — state this clearly.

**ETP positions:** When a resolved position maps to the Digital Asset ETP module,
highlight the structural criteria that distinguish one ETP from another:
custody and asset control, insurance terms, creation/redemption arrangements,
authorised-participant access, and tracking/expenses. Two ETPs holding the same
underlying asset can carry different structural risk profiles — make this visible
in the brief.

### Step 4: Produce the brief

Format the output as a structured risk brief:

```
DIGITAL ASSET RISK BRIEF
Client: [name or reference]
Date: [today]
Positions assessed: [N resolved] of [N total]

─── RESOLVED POSITIONS ───

[Provider Name] — [Module]
Risk Band: [LOW / MEDIUM / ELEVATED / HIGH]
Risk Indicator: [score]/100
Key criteria: [top 2-3 criteria driving the score]
Evidence date: [snapshot date]

[repeat for each resolved position]

─── ETP STRUCTURAL COMPARISON ───
(only if multiple ETP positions are resolved)

                      [ETP 1]          [ETP 2]
Custody model         [value]          [value]
Insurance terms       [value]          [value]
AP access             [value]          [value]
Creation/redemption   [value]          [value]
Tracking/expenses     [value]          [value]
Risk Indicator        [score]/100      [score]/100

Same underlying asset, different operating structures.

─── UNRESOLVED POSITIONS ───

[Position]: [reason — uncovered / ambiguous / out_of_scope]

─── PORTFOLIO COMPOSITE ───
(only if assess_portfolio_risk was called)

Composite score: [score]/100
Concentration flags: [any warnings from the composite]
Note: The composite is an analytical aggregate of individual Risk Indicators
and allocation weights. It is not a certified ACI Risk Indicator.

─── LIMITATIONS ───

- ACI Risk Indicators are computed under ACI Framework v1.0 and reflect
  structural risk based on publicly available evidence
- Indicators are read-only analytical outputs for independent analysis
- [N] positions could not be mapped — identifiers may need manual resolution
- Risk Indicators do not constitute investment advice or a recommendation
  to buy, sell, or hold any position

ACI Framework v1.0 · aethoncredit.com · Quantitative risk analytics outputs for independent analysis
```

## Rules

- Never state or imply that ACI outputs are credit ratings, credit scores,
  or creditworthiness assessments. Use "Risk Indicator" (capitalised) or
  "risk band."
- Never rank providers against each other. Present side-by-side data only.
- Never make allocation recommendations based on the Risk Indicators.
  The advisor decides how to use the data.
- Never use advisory language ("should", "recommend", "suggest") when
  describing ACI outputs or what the advisor ought to do with them.
- If resolve_exposures returns "withheld" for a position, state that the
  indicator is withheld and do not speculate on the reason.
- Always include the limitations section. Import the footer line verbatim.
- If the ACI connector is not enabled, tell the advisor how to enable it
  and stop — do not fabricate risk data.
