---
name: fintech-data-at-scale
description: Run registry, sanctions, court, review and merchant-website lookups across hundreds or thousands of businesses for fintech onboarding, portfolio monitoring and compliance with Nimble Extract Templates, using batch runs, async delivery, scheduled Extract Jobs, and template generation for unsupported sites. Use for a list of applicants, merchants, counterparties or partner banks to check against GLEIF, Companies House, OpenCorporates, SEC EDGAR, OFAC, the UK sanctions list, OpenSanctions, CourtListener, Trustpilot or BBB, for Shopify merchant profiles (catalog, prices, policies, operator) at scale, and for re-screening a portfolio on a schedule into S3 or Databricks. Do NOT use for a one-off lookup (use fintech-fast-search) or a verdict on one business (use fintech-deep-research).
---

# Fintech data at scale with Nimble Extract Templates

An **Extract Template** is a maintained scraper for one page type on one site (a GLEIF LEI record, a Companies House PSC page, an OFAC sanctions search, a Trustpilot company page). You pass parameters (an LEI, a company number, a name, a domain) and get the same JSON fields every time. That consistency is what turns registers and websites into a table a risk team can monitor.

| Scale | Mode | Endpoint |
| - | - | - |
| 1 to a few inputs, need it now | Realtime run | `POST /v2/extract/templates/run` (MCP `nimble_extract_templates_run`) |
| One input, deliver later | Async | `POST /v2/extract/templates/async` (MCP `nimble_extract_templates_run_async`) |
| Up to 1,000 inputs at once | Batch | `POST /v2/extract/templates/batch` |
| Thousands of inputs, on a schedule | Extract Job | `POST /v2/jobs` or online.nimbleway.com/jobs |
| A site with no template | Template generation | `POST /v2/extract/templates/generations` |

Base URL `https://sdk.nimbleway.com`, header `Authorization: Bearer $NIMBLE_API_KEY` (never print the key). For large pulls prefer the CLI, SDKs or REST over MCP, so results go to files, not the context window.

## 1. Frame the dataset like a risk team

Before running anything, write down with the user:

1. **The decision.** For example: "Which of our 400 UK merchants changed owners this quarter?", "Re-screen every counterparty against OFAC and the UK list after each update", "Which Shopify merchants added a restricted product category?"
2. **The universe and its keys.** One row per business with the identifiers the templates need: company number, LEI, CIK, legal name plus country, domain. Keep your own internal ID on every row. A business without a key is a matching problem; solve it first (search templates, then a person's review), not inside the panel.
3. **The fields that drive the decision**: status, owners (PSC), officers, charges, parents, sanctions hits with scores, open dockets, review score and volume, policies present, product types.
4. **Cadence.** Sanctions lists change any business day; registers weekly to monthly; reviews and merchant catalogs weekly.
5. **History.** Web data mostly starts the day you begin collecting. Keep every run so you can diff. A change is the same field for the same key between two runs; never fill a gap with an assumed value.

Pilot on 20 to 50 inputs, check the fields, then scale.

## 2. Find the template

1. **List**: `nimble_extract_templates_list(query="companies house")` or `GET /v2/extract/templates?limit=200&offset=0`. Each item has `name`, `managed_by` (`nimble` or `community`), and `metadata` (vertical, data source, description).
2. **Inspect**: `nimble_extract_templates_get(template_name=...)` or `GET /v2/extract/templates/{name}`. Read `published_version.input_schema` (required params and their exact names), `output_schema` and `samples`.
3. **Prefer `managed_by: "nimble"`** templates: Nimble maintains them and they auto-heal when sites change. Community templates work but vary; check a sample run before building on one.
4. **Param names differ between templates**: `gleif_org_lei_record` takes `lei`; the Companies House templates take `company_number` (8 characters, zero-padded); `sec_gov_filings` takes `cik_or_ticker` (pass the CIK); `sanctionssearch_ofac_treas_gov_search` takes `name` and `min_score`; `trustpilot_company_page` takes `business_domain`. Always copy names from the `input_schema`.

`references/template-catalog.md` lists the fintech-relevant templates as of 2026-12-02, grouped by use. Typical starting points:

| Use | Templates to start with |
| - | - |
| Legal entity and parents | `gleif_org_lei_record`, `gleif_org_search` |
| UK companies: status, owners, filings, secured debt | `company_information_service_gov_uk_search`, `_psc`, `_filing_history`, `_charges`, `_officer_appointments` |
| Company records in other jurisdictions | `opencorporates_search`, `opencorporates_company_page` |
| US public companies | `sec_gov_filings`, `sec_gov_company_facts`, `sec_gov_filing_doc` |
| Sanctions and PEP lists | `sanctionssearch_ofac_treas_gov_search`, `sanctionslist_fcdo_gov_uk_screen`, `opensanctions_org_search`, `ofac_treasury_gov_recent_actions` |
| Courts | `courtlistener_search`, `courtlistener_docket`, `caselaw_nationalarchives_gov_uk_search` |
| Reviews and complaints | `trustpilot_company_page`, `trustpilot_reviews`, `bbb_org_business_search_*`, `google_maps_reviews` |
| Merchant websites (Shopify) | `shopify_store_meta`, `shopify_store_policy`, plus Extract on `products.json` (seven calls per store; merge with `references/shopify-merchant-profile.md`) |
| Company profiles and funding (provider data) | `crunchbase_org_page`, `pitchbook_company_page`, `tracxn_company_page` |

## 3. Run it

**Realtime (pilot and spot checks)**

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/extract/templates/run \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{"template": "gleif_org_lei_record", "params": {"lei": "213800MQORWPL582SW82"}}' \
  | jq '.data.parsing'
```

Structured fields are in `data.parsing`. Add `"formats": ["markdown"]` only when you need the raw page too (for audit).

**Batch (up to 1,000 inputs per request)**

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/extract/templates/batch \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "shared_inputs": {"template": "company_information_service_gov_uk_psc", "params": {"tag": "uk_owners_2026-12-02"}},
    "inputs": [ {"params": {"company_number": "09446231"}}, {"params": {"company_number": "09092149"}},
                {"params": {"company_number": "08130873"}} ]
  }'
```

Tested 2026-12-02: owners for Monzo, Starling and Gymshark came back in 18 seconds.

- `shared_inputs.template` is required and applies to every item; per-item `params` merge over `shared_inputs.params` (per-item wins).
- Delivery options go in `shared_inputs.params`: `storage_type` (`s3` or `gs`), `storage_url`, `storage_compress`, `callback_url`.
- Poll `GET /v2/batches/{batch_id}/progress` until `completed: true`, then `GET /v2/batches/{batch_id}` for each task's `state` and `download_url`, and fetch each `success` task's results (`GET /v2/tasks/{task_id}/results`). Each result carries the URL it read, which maps back to your input. Retry `error` tasks once in a new batch.
- Put a `tag` in params (for example `uk_owners_2026-12-02`) so rows can be traced to a collection run.

**Async (single input, delivered)**: `POST /v2/extract/templates/async` with `template`, `params`, and optional `storage_type`, `storage_url`, `storage_object_name`, `storage_compress` or `callback_url`. Poll `GET /v2/tasks/{task_id}` until `state` is `success`, then `GET /v2/tasks/{task_id}/results`.

**Extract Jobs (recurring re-screens)**: the right tool once the pilot works. A job binds one template to an input set, a schedule and a destination, then fans out one run per input row with retries and concurrency handled by Nimble.

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/jobs \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "name": "weekly-uk-merchant-owners",
    "extract_template_name": "company_information_service_gov_uk_psc",
    "schedule": {"cron": "0 6 * * 1", "enabled": true},
    "inputs": {"type": "inline", "data": [{"company_number": "09446231"}, {"company_number": "09092149"}]},
    "destination": {"type": "s3", "path": "s3://risk-data/uk-psc/", "format": "parquet"}
  }'
```

- Inputs: inline JSON, an uploaded CSV or Parquet whose column names match the template params, an S3 file or folder (latest file is used), or a Databricks table via Delta Sharing. Rows may include `tag`.
- Destinations: download from Nimble, S3, or Databricks (Delta Sharing, 14-day retention: materialize into your own table). Formats JSON, CSV or Parquet. Turn on **include input** so each output row carries its input keys for joins.
- Schedule: cron in UTC, or Day / Week / Month presets; manual triggers (`POST /v2/jobs/{job_id}/runs`) add runs without changing the schedule, for example right after a sanctions list update.
- Monitor: `GET /v2/jobs/runs/{run_id}` for status; artifacts hold the input set, valid rows and invalid rows, with success rate and error samples per run. One job runs one template; use one job per register or list.

**Shopify merchants.** Two templates read a Shopify store's public JSON: `shopify_store_meta` (`store`) and `shopify_store_policy` (`store`, `policy`); the catalog is plain Extract on `https://{store}/products.json?limit=250`. A merchant profile is seven calls (meta, products and five policies). Batch them per store, then merge with the code in `references/shopify-merchant-profile.md`, which computes the price range, product types and vendors, pulls emails and phones, and picks the operating legal entity. If the templates are not available in your account, the same code falls back to plain Extract on the seven Shopify JSON URLs. Headless storefronts (no public `meta.json`) return `present: false`; use `fin-merchant-risk` for those.

## 4. When no template exists: generate one

Use generation only when the catalog has nothing for the site and the data will be pulled repeatedly (a state register you check every week, a regulator's action list). For a one-off, use Extract or a Web Search Agent instead.

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/extract/templates/generations \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.example-regulator.gov/enforcement/actions",
    "prompt": "Enforcement actions list. One row per action: respondent legal name, action type, date, penalty amount in USD as a number, link to the order.",
    "name": "example_regulator_enforcement_actions"
  }'
```

- Required: `url` (a representative example page) and `prompt`. Optional: `name` (lowercase, digits and underscores), `input_schema`, `output_schema`, `metadata`.
- Poll `GET /v2/extract/templates/generations/{generation_id}` until `status` is terminal. Check the samples on two or three other pages of the same type before trusting it.
- **Limits we hit building this toolkit:** a generated template reads one page per run, so a record split across several URLs needs one call per URL (that is why the Shopify template takes a `page` param). Responses served as `application/vnd.api+json` can come back unparsed; ask the generator to send `Accept: application/json`.
- Refine with `POST /v2/extract/templates/generations` and `{"from_extract_template": "<name>", "prompt": "..."}`. MCP equivalents: `nimble_extract_templates_generate`, `nimble_extract_templates_generation_status`, `nimble_extract_templates_update_from_template`. Only generate when the user asked for a reusable template.

## 5. Make the data audit-grade

- **Keys and timestamps.** Store every row with your internal ID, the input key, template name and version, collection timestamp (UTC) and `tag`. Keep raw JSON next to the cleaned table so fields can be re-derived and shown to an auditor.
- **Same panel every run.** Version the input list and log every change, so a change in the output is a change at the business, not in your list.
- **Missing is not clear.** A failed or empty fetch is a gap, not "no owners", "no hits" or "no reviews". Track success rate per run and per template; alert when it drops, and rerun gaps before anyone reads "nothing found".
- **Hits need a second identifier.** A sanctions or court name match is a candidate. Confirm on registration number, address, date of birth or nationality before it reaches a decision.
- **Diff on stable fields.** Owners (name plus nature of control), officers (name plus appointed date), status, charges (charge code), sanctions entry IDs, docket numbers, policy presence and product types. Report adds, removals and changes with both run dates.
- **Normalize**: company numbers (zero-pad UK numbers to 8 characters), names (case, punctuation, legal-form suffixes), dates (the registers mix "18 February 2015" and ISO formats), countries (ISO codes).

## 6. Compliance

- Collect public pages only: no logins, created accounts, paywalls or CAPTCHA bypassing.
- Collect officers' and owners' personal details only as published on public registers and only as far as the check needs.
- These lookups support a compliance program; they are not a sanctions screening system of record. Document lineage: the sources, the templates, the cadence and what is and is not covered.
- Keep request volume proportionate; Jobs and batches handle pacing, so do not hand-roll parallel floods on top of them, especially on government registers.
