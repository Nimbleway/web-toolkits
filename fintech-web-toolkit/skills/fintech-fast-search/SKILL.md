---
name: fintech-fast-search
description: Fast, cited lookups for fintech risk, onboarding and compliance with Nimble Search, Extract and Extract Templates. Use for quick questions a KYB, risk or compliance agent asks about a business, such as a registry record by company number or LEI, a UK company's owners (PSC) or charges, a US public company's latest SEC filings, a regulator license or firm reference number, a sanctions list hit on a business name, a court docket, a merchant's refund or terms page, a review score, or a recent news check, where one to a few searches, records or known pages answer it in seconds. Covers registry and sanctions templates, query writing, source priority, date scoping and entity disambiguation. Escalate to fintech-deep-research when the question needs many sources, a verdict or a per-field verification record.
---

# Fast web search for fintech risk and compliance

Nimble gives three fast tools. Pick the cheapest one that answers the question, and answer in seconds rather than minutes.

| Tool | What it does | Use it for |
| - | - | - |
| **Extract Template** (`nimble_extract_templates_*`, `POST /v2/extract/templates/run`) | Structured JSON from a supported register or site: GLEIF, Companies House, OpenCorporates, SEC EDGAR, OFAC, UK sanctions list, OpenSanctions, CourtListener, Trustpilot | You hold an identifier (LEI, company number, CIK, a business name to screen, a domain) |
| **Search** (`nimble_search`, `POST /v2/search`) | Live web results across engines; optional cited answer (`include_answer`), full page text (`full_content`); structured company records with the `company` focus mode | Finding the page: the register record, the regulator notice, the press release. One closed fact |
| **Extract** (`nimble_extract`, `POST /v2/extract`) | Clean markdown from one known URL, rendered and unblocked when needed | Reading the page you found: a license record, a merchant's terms page, an enforcement notice |

**Escalate** to `fintech-deep-research` when the answer needs more than about three searches or pages, several sources reconciled, a verdict, or a check of every claim an applicant made. To read a consent order or annual report PDF, use `filings-orders-pdfs`. For hundreds of businesses, use `fintech-data-at-scale`.

## Registry and sanctions templates (start here when you hold an identifier)

These are maintained by Nimble and return the same fields every time, in 2 to 15 seconds. Results tested 2026-12-02 on the inputs shown.

| Need | Template | Params | Tested on |
| - | - | - | - |
| Legal entity record for an LEI: legal name, status, jurisdiction, home registry and number, addresses, direct and ultimate parent | `gleif_org_lei_record` | `lei` | Revolut, Adyen, Klarna Bank: 3/3 match the GLEIF API |
| Find an LEI from a name | `gleif_org_search` | `query`, `country_code`, `max_results` | "Klarna Bank" → Swedish entity plus its French and UK branches |
| UK company search: number, status, registered office, incorporation date | `company_information_service_gov_uk_search` | `query`, `max_results` | Monzo Bank Limited → 09446231, Active, 18 Feb 2015 |
| UK persons with significant control (owners) | `company_information_service_gov_uk_psc` | `company_number` | Monzo → Monzo Bank Holding Group Limited, 75%+ |
| UK filings, charges (secured debt), an officer's other appointments | `company_information_service_gov_uk_filing_history`, `_charges`, `_officer_appointments` | `company_number` (or `officer_url`) | |
| Company record in 140+ jurisdictions, including US states | `opencorporates_search`, then `opencorporates_company_page` | `name`, `jurisdiction` (e.g. `us_de`, `gb`) | Brex Inc → Delaware 6269494, incorporated 2017-01-03 |
| US public company filings and XBRL facts | `sec_gov_filings`, `sec_gov_company_facts`, `sec_gov_filing_doc` | `cik_or_ticker` (use the CIK), `cik` | Chime, CIK 1795586 |
| OFAC SDN and non-SDN list screen, with OFAC's match score | `sanctionssearch_ofac_treas_gov_search` | `name`, `type`, `min_score` | Garantex → SDN, score 100 |
| UK sanctions list (FCDO) screen | `sanctionslist_fcdo_gov_uk_screen` | `name`, `dob`, `nationality` | Garantex Europe OU → Russia regime, with statement of reasons |
| Sanctions, PEP and crime lists combined (200+ sources) | `opensanctions_org_search`, `opensanctions_org_entity` | `query` | Garantex → EU, UK, Swiss, Japanese lists (slow: up to 100 s) |
| Latest OFAC actions (designations, delistings, civil penalties) | `ofac_treasury_gov_recent_actions`, `_recent_action_details` | `date_from`, `query` | |
| US federal court and bankruptcy dockets | `courtlistener_search`, `courtlistener_docket` | `query`, `court_id`, `date_from` | Synapse Financial Technologies → Ch. 11, 1:24-bk-10646, filed 2024-04-22 |
| Review score and complaint volume | `trustpilot_company_page`, `trustpilot_reviews` | `business_domain` | monzo.com → 4.6 on 74,924 reviews |

Find others with `nimble_extract_templates_list(query="<site>")`, inspect params with `nimble_extract_templates_get`, run with `nimble_extract_templates_run`. The fintech catalog is in `../fintech-data-at-scale/references/template-catalog.md`. Prefer templates `managed_by: "nimble"`; community templates vary in quality.

**A sanctions hit is a lead, not a match.** The templates return name matches with scores. Confirm a hit on a second identifier (registration number, address, date of birth, nationality) before calling it a match, and treat these lookups as research support, not as your screening tool of record.

## The fast loop

1. **Pin the entity.** Write down legal name, country or US state, registry number, LEI and primary domain before searching (and ticker or CIK when it is listed). Use two of them in every query. Watch for namesakes, trading names that differ from the legal entity, parents and subsidiaries (the licensed entity is often a subsidiary), UK and EU branches with their own LEIs, and former names after a rename.
2. **Use a template if one fits** (above). Otherwise decide what kind of source answers it (see `references/source-map.md`) and aim the query there with `include_domains` or a `site:` operator.
3. **Search narrow.** `max_results` 3 to 5, `search_depth: "lite"` when titles and URLs are enough to pick the page, the default (`standard`) when snippets may hold the answer.
4. **Read the primary page** with Extract when the snippet is not enough or the value matters. Quote the value from the register page, not from the snippet.
5. **Answer with the citation and its date**: the value, the URL it was read on, and the date the source published or last updated it. Say what you checked and did not find, naming the exact register and the date you checked it.

Stop at the first primary source that answers the question. If after three searches you are reconciling conflicting pages, escalate to a Web Search Agent instead of searching more.

## Writing queries

- **Quote exact phrases** a record would contain: `"company number"`, `"firm reference number"`, `"NMLS ID"`, `"consent order"`, `"cease and desist"`, `"civil money penalty"`, `"Chapter 11"`, `"operated by"`.
- **Scope by domain**: `include_domains: ["find-and-update.company-information.service.gov.uk"]` for UK companies, `["register.fca.org.uk"]` for FCA firms, `["nmlsconsumeraccess.org"]` for US money transmitter and lender licenses, `["consumerfinance.gov","ftc.gov","sec.gov","finra.org","occ.gov","federalreserve.gov","fdic.gov"]` for US enforcement, `["courtlistener.com"]` for dockets. Up to 50 domains; `exclude_domains` drops data-broker mirrors and content farms.
- **Scope by time**: `time_range` (`day`, `week`, `month`, `year`) for "latest" questions, or `start_date` / `end_date` (YYYY-MM-DD) for a window such as "since onboarding". They cannot be combined.
- **Pick the focus**: leave the default (`general`) unless the question calls for another mode. `focus: "news"` for what happened recently (needs `search_depth: "lite"`); `focus: "company"` for a firmographic profile of a private business (HQ, headcount, revenue estimate, funding). Treat `company` fields as provider estimates; a register beats them.
- **One question per search.** Run independent searches in parallel rather than one long query.

Patterns that travel across most tasks:

| Need | Query sketch |
| - | - |
| UK company record, owners, filings | Templates above; or Extract `https://find-and-update.company-information.service.gov.uk/company/<number>` (`/officers`, `/persons-with-significant-control`) |
| US company in a state register | `opencorporates_search` with `jurisdiction: "us_<state>"`; then the state Secretary of State page for status where it is free |
| FCA authorisation and firm reference number | `"<Firm>" "firm reference number"` with `include_domains: ["register.fca.org.uk"]`, then Extract the firm page |
| US state licenses (money transmission, lending) | `"<Company>" "NMLS ID"`, then Extract the NMLS Consumer Access record |
| FinCEN MSB registration | `"<Company>" MSB registration FinCEN`; the FinCEN MSB search is a form, so cite the record page if you find one |
| EU payment or e-money license | The national register (DNB, BaFin, Banque de France REGAFI, Central Bank of Ireland) plus the EBA payment institutions register |
| US enforcement action | `"<Company>" "consent order" OR "civil money penalty"` on the regulator's domain, date-scoped |
| Lawsuit or bankruptcy | `courtlistener_search` with the legal name; for state courts, Search with the court's domain |
| Merchant policies | Extract `https://<domain>/policies/refund-policy` (Shopify) or the site's refund and terms pages; for many stores, `fintech-data-at-scale` |
| Who operates a website | Extract the terms and contact pages and look for "operated by" or the imprint (EU sites must publish one) |
| Recent news | `"<Legal name>" <domain or ticker>`, `focus: "news"`, `time_range: "month"` |

For a single closed fact, set `include_answer: true` (Nimble Answer; not with the `company` focus) and still check that the answer cites a primary page.

## Reading pages with Extract

- Pass the exact URL. Default output is markdown, which is what an agent should read.
- If the page comes back empty or truncated, retry with a rendering driver (`vx8`) or a stealth driver (`vx10`) before giving up; add `wait` (ms) for register pages that load data late.
- Use `country` (and `locale`) when a register or merchant site is geo-restricted.
- For PDFs (consent orders, annual reports, certificates), use `filings-orders-pdfs`.

## Source priority

Use secondary pages to find facts and primary pages to cite them.

1. **Registers and regulators**: company registers, GLEIF, regulator license registers, enforcement pages, sanctions lists, court dockets.
2. **The company's own statements and filings**: SEC filings, annual reports, terms and imprint pages, press releases. Primary but self-reported.
3. **Original reporting** from reputable outlets and trade press.
4. **Aggregators, data brokers and directories.** Useful for discovery; often stale, merged across namesakes or wrong on status.
5. **Reviews, social posts and forums.** Signals and complaints, never facts on their own.

When two sources disagree, the primary one wins; report the conflict if it matters for the decision.

## Timing and point-in-time

- Registers update on their own clocks: Companies House filings appear within days; GLEIF records are renewed yearly (a `LAPSED` registration status means not renewed, not that the company is gone); US state status can lag; sanctions lists change any business day.
- For "as of" questions, use only records dated on or before that date. Before concluding, check once for a newer filing, an amendment or a delisting.
- Check whether a problem is still live. A consent order can be terminated, a lawsuit dismissed, a sanctions designation lifted; say `terminated on <date>` rather than reporting it as current.

## Guardrails (apply to every lookup)

- **Public information only.** Do not get past logins, paywalls, registration forms or CAPTCHAs, and do not create accounts to see data. A paid register extract is "not checked", never guessed.
- **Businesses, not consumers.** Collect officers' and owners' details only as the public register shows them and only as the check needs. No consumer KYC.
- **Support, not a decision of record.** Lookups support a compliance team; they do not replace a sanctions screening tool of record.

## Answer format

Lead with the answer, then the evidence:

> **Answer:** Monzo Bank Limited, company number 09446231, is active (incorporated 18 Feb 2015).
> **Source:** Companies House, https://find-and-update.company-information.service.gov.uk/company/09446231, read 2026-12-02.
> **Also on the register:** outstanding charges in favour of the Bank of England (latest created 11 March 2022), https://find-and-update.company-information.service.gov.uk/company/09446231/charges.
> **Checked, nothing found:** no OFAC SDN or non-SDN entry for "Monzo Bank" at the default match score of 90, sanctionssearch.ofac.treas.gov, 2026-12-02.

Keep values exactly as the register shows them, include every URL, and say how fresh each source is.

See `references/source-map.md` for the full map of fintech questions to registers, regulators and their timing.
