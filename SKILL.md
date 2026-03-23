---
name: b2b-prospector
description: Use this skill to find qualified sales prospects for web marketing consulting services. Accepts a geographic area and returns a list of B2B SaaS companies (Series A-C) with qualified decision-maker contacts (CMO, VP Marketing, demand gen leads) including email, phone, and LinkedIn. Use when the user wants to build an outreach list, find prospects in a city or region, or identify who to contact at a target company.
---

# B2B Prospector

## Purpose
Generate a qualified outreach list for web marketing consulting services. Given a geographic area, discover B2B SaaS companies in the Series A-C stage that are likely to hire external marketing consultants, then identify the decision makers responsible for marketing pipeline performance and return usable contact information.

## Flags
Pass flags inline when invoking the skill. Example: `/b2b-prospector --geo "Austin TX" --count 15 --vertical fintech`

| Flag | Required | Description | Default |
|------|----------|-------------|---------|
| `--geo` | Yes | City, metro, region, or state to search within | — |
| `--count` | No | Number of qualified companies to return | 10 |
| `--min-score` | No | Minimum target_fit_score to include | 60 |
| `--vertical` | No | Limit to a specific industry (e.g. `fintech`, `hr tech`, `devtools`) | all |

If `--geo` is not provided, ask the user for it before proceeding.

## Operating Principles
1. Use only observable evidence — never fabricate contact info, ARR, or headcount.
2. Label all inferred data as proxies; label unknown fields as null.
3. Prefer primary sources (company website, LinkedIn, press releases) over third-party summaries.
4. For contacts: only include information that is publicly verifiable or returned by a search tool. Do not guess emails.
5. Bias toward precision over optimism — a shorter list of strong fits beats a padded list of maybes.
6. If evidence is thin, lower confidence score rather than inflating fit score.

## ICP Definition
Target companies are B2B SaaS businesses that:
- Sell software to other businesses (not consumers)
- Have recurring software revenue (subscription, seat-based, usage-based)
- Are in the Series A-C maturity band (see Stage Proxies below)
- Have enough marketing budget and maturity to hire external consultants

### Stage Proxies
A company matches the target stage when at least 2 of these 3 conditions hold:
- ARR: $1M–$75M USD
- Employee count: 10–500
- Total funding: $5M–$150M USD

### Quality Signals (add weight)
- Tiered pricing (Pro, Business, Enterprise plans)
- Integrations with tools like Salesforce, HubSpot, Marketo, Segment, Google Ads, etc.
- Marketing team hiring (demand gen, content, growth, marketing ops roles on careers page)
- Customer case studies and named logos
- Evidence of a paid acquisition or demand gen motion (ads, SEO content, events, ABM)
- Marketing ops or RevOps function present (signals pipeline sophistication)

### Exclusions
Exclude or heavily penalize:
- Primarily B2C
- Marketplace, ecommerce, or transactional commerce
- Services-heavy or agency-first model
- Too early: below $500K ARR proxy or fewer than 10 employees
- No evidence of a marketing function (founder-led only, no marketing hires)

## Decision Maker Profile
The target contact is the person **accountable for marketing pipeline performance** and who has authority to hire or recommend hiring external web marketing consultants.

### Primary titles (highest priority)
- CMO (Chief Marketing Officer)
- VP of Marketing
- VP of Demand Generation
- VP of Growth
- Head of Marketing

### Secondary titles (if primary unavailable)
- Director of Demand Generation
- Director of Growth Marketing
- Director of Marketing
- Head of Revenue Marketing
- Marketing Operations Manager / Director
- Head of Digital Marketing

### Avoid
- CEO/Founder (too senior; only include if company has no dedicated marketing leader)
- Marketing Coordinator / Specialist (too junior, no hiring authority)
- Product Marketing roles (wrong function — they own messaging, not pipeline)

## Discovery Workflow
Follow this sequence when given a geographic area.

### Step 1: Find candidate companies
Search for B2B SaaS companies in the target geography using multiple queries. Use WebSearch with queries like:
- `"[city]" B2B SaaS startup Series A OR "Series B" site:crunchbase.com`
- `"[city]" OR "[metro]" B2B SaaS company "Series A" OR "Series B" OR "Series C"`
- `"[city] tech companies" B2B SaaS funding 2022 OR 2023 OR 2024`
- `site:linkedin.com/company "[city]" software B2B`
- Check sources: Crunchbase, LinkedIn, Built In [city], local tech association directories (e.g. Capital Factory, Silicon Slopes), Pitchbook press coverage, Techcrunch funding announcements filtered by city

Collect at least 2x your target company_count before filtering, to allow for disqualifications.

### Step 2: Qualify each company
For each candidate, visit the company website and apply the ICP definition above. Score using the Target Fit Scoring rubric. Drop companies with final_classification = "Not Target".

### Step 3: Identify decision makers
For each qualified company, find the marketing decision maker:
1. Search LinkedIn: `site:linkedin.com/in "[company name]" CMO OR "VP Marketing" OR "VP Demand" OR "Head of Marketing"`
2. Search the company website for team/about pages
3. Search: `"[company name]" CMO OR "VP of Marketing" contact`

### Step 4: Find contact information
For each identified decision maker, attempt to surface:
- **Email**: Search `"[first name] [last name]" "[company domain]" email` or use patterns from other visible company emails. Check Hunter.io-style results that appear in search. Note: only include emails that appear in a verifiable public source.
- **Phone**: Search `"[first name] [last name]" "[company name]" phone OR contact`. Direct dials are rare; note if only a company main line is available.
- **LinkedIn URL**: Capture the profile URL from Step 3.

If contact info cannot be verified, set the field to null and note `"contact_source": "name only — enrich via Apollo/Hunter"`.

### Step 5: Assemble and rank output
Sort results by target_fit_score descending. Return the top N results per the company_count parameter. Use the schema in `templates/prospect_list_schema.json`.

## Target Fit Scoring
Maximum: 100 points

- 25 pts: Stage fit (ARR or strong proxy evidence)
- 20 pts: Growth signal present (hiring growth, funding recency, expansion signals)
- 15 pts: Marketing function maturity (dedicated team, demand gen or growth hires)
- 15 pts: Clear B2B SaaS business model
- 15 pts: Funding / maturity proxy match
- 10 pts: GTM and product maturity signals (integrations, case studies, paid GTM motion)

### Interpretation
- 80–100: Ideal — prioritize for immediate outreach
- 60–79: Good — strong candidate
- 40–59: Edge Case — include only if list is short
- below 40: Not Target — exclude

## Confidence Scoring
Separate score from 0.00 to 1.00 reflecting data quality, not desirability.

- 0.80–0.95: Explicit metrics and strong primary-source evidence
- 0.60–0.79: Several strong proxies, modest inference
- 0.40–0.59: Mixed or incomplete evidence
- below 0.40: Sparse data — flag for manual review

## Output Rules

### File output
Write results to a CSV file in the `prospects/` directory (create it if it doesn't exist).

**Filename format:** `prospects-{geo-slug}-{vertical-slug}-{date}.csv`

Slug rules:
- Lowercase, spaces and commas replaced with hyphens
- `--geo "Austin TX"` → `austin-tx`
- `--vertical fintech` → `fintech`
- If `--vertical` is not set, omit the vertical slug: `prospects-austin-tx-2026-03-17.csv`
- Date is always `YYYY-MM-DD` using today's date

Examples:
- `/b2b-prospector --geo "Austin TX" --vertical fintech` → `prospects/prospects-austin-tx-fintech-2026-03-17.csv`
- `/b2b-prospector --geo "Chicago metro"` → `prospects/prospects-chicago-metro-2026-03-17.csv`

### CSV columns
Write one row per contact (a company with 2 contacts = 2 rows). Columns in order:

`company_name, website, city, state, estimated_stage, employee_count, funding_total, latest_round, target_fit_score, confidence_score, final_classification, contact_name, contact_title, contact_seniority, email, phone, linkedin_url, enrichment_needed, reasoning_summary`

- `reasoning_summary`: first item from the `reasoning` array, truncated to 120 characters
- Empty/null values written as empty string (not "null")

### Console output
After writing the file, print:
1. The file path written
2. A one-line count: `X companies · Y contacts · Z flagged for enrichment`

Use null for any field that cannot be verified — never invent values. Flag contacts where email/phone could not be found with `enrichment_needed = true`.

Use the schema in `templates/prospect_list_schema.json`.

## Failure Modes to Avoid
- Fabricating email addresses using name + domain pattern without a verifiable source
- Treating every funded startup as a marketing-mature buyer
- Including CEOs as the only contact when a marketing leader exists
- Confusing product marketing or brand roles with demand gen / pipeline owners
- Padding the list with Edge Cases when strong fits are available

## Quick Start
When invoked:
1. Parse flags from the invocation. If `--geo` is missing, ask for it before proceeding.
2. Run discovery searches using the `--geo` value to build a candidate pool (~2x the `--count` target).
3. Qualify each candidate against the ICP; apply `--vertical` and `--min-score` filters.
4. Find the decision maker and contact info for each qualified company.
5. Build the filename from the flags and today's date. Write the CSV to `prospects/`. Print the file path, summary table, and count line.

Consult `references/evaluation_rubric.md` for the scoring rubric and `templates/prospect_list_schema.json` for the output contract.
