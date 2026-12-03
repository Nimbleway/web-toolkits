---
name: fintech-deep-research
description: "Deep, cited research on a business for fintech risk, onboarding and compliance teams, run by Nimble Web Search Agents. Use when a question needs many sources or a per-field verification record, such as KYB business verification (registry number, status, officers, beneficial owners, licenses, LEI, website-to-entity link), a merchant risk check for card acceptance or underwriting (what the merchant sells, restricted categories, website policies, operator, complaints, regulator actions), or company news and adverse media screening (enforcement, litigation, fraud, sanctions, insolvency, breaches) since a date, an SMB underwriting profile (age, locations, licenses, inspections, reviews, liens, lawsuits), turning card or bank transaction descriptors into real vendors and spend categories, or a list of new rules, guidance and enforcement from named regulators on a topic in a window. Also use when the request fits none of those: the skill shows how to create and run a custom Web Search Agent. Do NOT use for a single fact or one known register page (use fintech-fast-search), for parsing consent orders, filings or PDFs (use filings-orders-pdfs), for registry or sanctions lookups across a list (use fintech-data-at-scale), or for consumer KYC on individuals."
---

# Fintech deep research with Nimble Web Search Agents

A Web Search Agent takes one research question, plans its own searches, reads dozens of pages in parallel and returns a cited answer, either free text or JSON that matches a schema. This skill runs the six fintech agents bundled with this toolkit, and builds a custom agent when a request falls outside them.

## 1. Route before you spend a run

| The request | Use |
| - | - |
| One closed fact ("What is Monzo's FCA firm reference number?", "Is company 09446231 active?") | `fintech-fast-search` (Search with an answer, or a registry template) |
| One known register page, LEI, company number or sanctions name | `fintech-fast-search` (Extract Template) |
| A consent order, 10-K, annual report or terms PDF to read | `filings-orders-pdfs` |
| A list of businesses or merchants to check against registers or sanctions lists | `fintech-data-at-scale` |
| A decision on one business (onboard, underwrite, escalate) or a screen that needs many sources | **This skill: one agent run** |

Use one run per business and question. Do not research first and then start a run, and do not split one check across several runs. Put every claim and sub-question in the run's `input`.

## 2. Pick the agent

| Agent (`agent_name`) | Use it when the user asks... | Returns first |
| - | - | - |
| `fin-kyb-verification` | whether a business is who it says it is: legal entity, registry number and status, incorporation date, address, officers, beneficial owners, regulator licenses, LEI, and the link between the website and the legal entity | `bottom_line.verdict`: `verified`, `partially_verified`, `mismatch` or `not_verified`, with red flags and what is missing; then one `checks` row per claim (`verified`, `mismatch`, `not_found`, `not_checked`) |
| `fin-merchant-risk` | whether to accept payments for a merchant, or what changed at one: what it sells, card-network restricted and high-risk categories, card-acceptance website checks (refund, terms, privacy, contact, pricing), operator identity, complaints, regulator actions | `bottom_line.risk_level` and `recommended_action` (`approve`, `approve_with_monitoring`, `manual_review`, `decline`), a suggested MCC, one `website_checks` row per requirement |
| `fin-adverse-media` | for news and adverse media on a company since a date: regulator enforcement, litigation and bankruptcy, fraud and financial crime, sanctions, breaches and outages, plus neutral events (funding, M&A, licences) | `bottom_line.risk_level` and the most material event; each event with category, severity, status (`alleged`, `open`, `resolved`, `historical`), `entity_match` and an evidence grade |
| `fin-underwriting-profile` | to profile a small business for credit, merchant or insurance underwriting: years in business, locations, licenses, health or safety inspections, ratings and complaints, liens, judgments and lawsuits, published financial signals | `bottom_line.risk_level` with red flags and what is missing; then one section per signal, each value sourced |
| `fin-vendor-enrichment` | to turn raw card or bank transaction descriptors (`SQ *BLUE BOTTLE COFFEE`, `AMZN Mktp US*2K4AB1C2`) into real vendors | one row per descriptor: processor or platform prefix, merchant brand and legal name, website, what it sells, spend category, software yes or no, `match_confidence` and a source |
| `fin-regulatory-monitor` | what named regulators published on one topic in a window: new rules, proposals, guidance, statements and enforcement actions | `bottom_line` (most material item, action needed); then one dated `items` row per publication with type, status, deadline, penalty and the regulator's own page |

All six run at `high` effort. `fin-underwriting-profile` and the first three are `research` agents; `fin-vendor-enrichment` is `enrichment` (send up to about 5 descriptors per run); `fin-regulatory-monitor` is `dataset_building`. Each agent's full spec (its skill, output schema, effort and example questions) is in `agents/<agent_name>.json` next to this file. Read the matching file before the first run; its `suggested_questions` show the input format the agent expects.

If two agents fit, run the one closest to the user's words. "Can we onboard Acme?" is `fin-kyb-verification`; "can we process cards for acme.com?" is `fin-merchant-risk`; "anything bad on Acme?" is `fin-adverse-media`; "should we lend to Acme's bakery?" is `fin-underwriting-profile`; "what is `SQ *JOES` on this card statement?" is `fin-vendor-enrichment`; "what did the CFPB say about BNPL this quarter?" is `fin-regulatory-monitor`. A full onboarding file is usually KYB first, then adverse media on the verified legal entity, then merchant risk if the business takes card payments.

If none fits, go to section 5 and build a custom agent.

## 3. Get the agent into the account (reuse first)

Check in this order and stop at the first hit:

1. **Already in the account.** `nimble_agents_list` (MCP) or `GET /v2/agents`. Look for an agent named `fin-<name>` or `gallery-fin-<name>`. If found, run it by `agent_id`.
2. **In the gallery.** `nimble_agent_templates_list` (or `GET /v2/agents/templates`). If a template with the same `template_name` exists, create from it: `nimble_agents_create(template="fin-kyb-verification", agent_name="fin-kyb-verification")`. The gallery copy is maintained by Nimble, so prefer it over the bundled file.
3. **From the bundled spec.** Create the agent from `agents/<agent_name>.json`. Pass its `agent_name`, `display_name`, `description`, `use_case`, `effort`, `skill`, `output_schema` and `suggested_questions` unchanged.

MCP:

```
nimble_agents_create(
  agent_name="fin-kyb-verification",
  display_name="KYB business verification",
  description=<description>, use_case="research", effort="high",
  skill=<skill>, output_schema=<output_schema>, suggested_questions=<suggested_questions>)
```

REST (any language, `NIMBLE_API_KEY` from the environment, never printed):

```bash
jq '{agent_name, display_name, description, use_case, effort, skill, output_schema, suggested_questions}' \
  agents/fin-kyb-verification.json |
curl -s -X POST https://sdk.nimbleway.com/v2/agents \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" -d @-
```

Create each agent once and reuse it. A new agent per business loses the agent's learned context and clutters the account.

## 4. Run it and read the result

Write `input` in the shape of the agent's suggested questions: the business's **legal name, country (or US state) and domain**, plus a registry number, LEI or ticker when you have one (two identifiers stop namesake drift). For KYB, add every claim the applicant made (number, address, directors, owners, website): each one becomes a `checks` row. For adverse media, add the window or "since" date (default 24 months). Keep it short; the agent's skill already holds the method.

```
nimble_agents_run(agent_id=<id>,
  input="Verify Acme Payments Ltd, company number 12345678, registered at 1 King Street, London, directors Jane Doe and John Roe, website acmepay.co.uk, for KYB onboarding.")
→ nimble_agents_run_status(run_id)   # waits ~45 s per call; call again until it completes
```

REST: `POST /v2/agents/{agent_id}/runs` with `{"input": ...}`, poll `GET /v2/agents/{agent_id}/runs/{run_id}` while `is_active`, then `GET .../runs/{run_id}/result`.

Python:

```python
from nimble_python import Nimble
import time

client = Nimble()  # reads NIMBLE_API_KEY
run = client.agents.run(agent_name="fin-adverse-media",
                        input="Screen Coinbase Global, Inc. (coinbase.com, COIN, US) for news and adverse media since 2025-01-01.")
while client.agents.runs.get(run.id, agent_id=run.web_search_agent_id).status not in ("completed", "failed"):
    time.sleep(15)
print(client.agents.runs.result(run.id, agent_id=run.web_search_agent_id).output)
```

Timing: `high` runs took 6 to 20 minutes in our tests (median 13). Tell the user the run started and roughly how long it takes. Do not start a second run of the same question while one is active. In a product, run agents asynchronously (at onboarding submission, or a nightly re-screen) and use `fintech-fast-search` templates for the synchronous step.

**Check before you present.** `completed` means finished, not correct:

- **Entity.** Every source is about the right legal entity (registry number, LEI, domain, ticker), not a parent, subsidiary, former entity, branch or namesake. Read `namesakes_excluded` and each event's `entity_match`.
- **Primary source.** Registry numbers, statuses and licenses must cite the register or regulator page itself. A directory site, data broker or blog is a lead, not evidence.
- **Open two or three citations.** Each `source_url` must be the page that states the value, not a search page or API filter URL.
- **Verdict matches the checks.** `verified` with a `mismatch` row, or a red flag that is not in the checks, is an inconsistent answer; say so.
- **Gaps are stated.** Read `missing` and `checked_no_finding`. "Not found on the Delaware register" is different from "not checked" (Delaware charges for good-standing status; most US states do not publish owners; the Dutch UBO register is not public). Never fill those fields from elsewhere.
- **Dates and status.** Event dates, not today's date. A `resolved` or `historical` event is context, not live risk. An executive's personal matter is `entity_match: related`, not the company's own conduct.
- **Required fields can come back null.** The platform does not enforce the schema at run time, so check the `bottom_line` and the required fields and say which are empty rather than filling them.
- **No internal references in text.** Strings such as `quote:/pages/...`, `.md#L12` or file paths inside a field are leaks; remove them and cite the `source_url` instead.

Present the answer with its citations inline. Lead with the `bottom_line`, then the rows that drive it (mismatches, highest-severity events, failed website checks), then what was not checked.

**Follow-ups and monitoring.** For a narrower follow-up on the same business, run the same agent with `previous_interaction_id` set to the earlier run's `interaction_id` (REST), or put the earlier answer's key facts into the new `input`. For ongoing due diligence, rerun `fin-adverse-media` with a later "since" date and diff on each event's `key`; rerun `fin-merchant-risk` with "what changed since <date>".

## 5. When nothing fits: build a custom research agent

Create one agent per repeatable question type, not per business. Name it `fin-custom-<topic>` so it is found and reused next time. Typical fintech gaps: a crypto token or VASP license check, a correspondent bank due-diligence file, a beneficial-owner trace through several jurisdictions, an enforcement-action archive for a sector.

1. **Classify `use_case`.** `research` for a file on one business; `dataset_building` for a list of entities that meet criteria (every CFPB action against BaaS banks since 2024, every licensed money transmitter in a state); `enrichment` for adding fields to rows the user already has (an applicant list or CSV, at most 20 rows and 200 cells per run, practical batch about 5 rows for 6 researched fields).
2. **Write the `skill`** as a playbook, in the style of the bundled specs: where the evidence lives (name the registers, regulators and court systems by country), what each term means, the pitfalls (namesakes, parents and subsidiaries, trading names, former names, branches), and the evidence rules. Copy the citation and "what was not found" rules from `fin-kyb-verification` verbatim.
3. **Write `goals`** (REST only) as 3 to 6 checkable requirements, for example "Every registry value cites the register's own record page".
4. **Design the `output_schema`.** A `bottom_line` object first (the decision field, a summary, red flags, what is missing). Then flat objects with 5 to 8 described fields, `["string","null"]` for anything uncertain, `YYYY-MM-DD` dates, numbers as numbers with the unit in the description, enums for judgments, a `source_url` per value, and a `checked_no_finding` array so absence is reported, not hidden. Keep roles apart (an officer is not an owner; a parent is not the applicant). No `format`, `pattern`, `min*`, `max*` or free-form maps.
5. **Set `sources`** when you know them: `allow` tiers (the register, the regulator, the court system), `block` data-broker mirrors, and `prioritize` such as "registers and regulators beat company statements; company statements beat press; press beats aggregators".
6. **Effort.** `high` for anything with a schema and for all dataset building. `medium` only for a free-text brief. Never `low` when citations matter.
7. **Test on one business you already know the answer for**, check it against section 4, then fix the skill or schema (not the effort) before running the rest.

One-shot create-and-run (MCP): `nimble_agents_run(agent_name="fin-custom-<topic>", use_case=..., effort="high", skill=..., output_schema=..., input=...)`. An unseen name creates the agent; a known name reuses it.

## 6. Rules that apply to every run

- **Public information only.** Nothing behind a login, paywall or registration wall. Paid register extracts (Delaware good standing, some EU UBO registers) are reported as `not_checked`, not guessed.
- **Primary sources win.** Registers, regulators, courts and the company's own statements beat press, and press beats aggregators and data brokers.
- **Every value is sourced and dated.** A value nobody published is null, never an estimate.
- **Businesses, not consumers.** These agents verify companies and their officers and owners as published on public registers. They are not for consumer KYC, and they collect no more personal data than the check needs.
- **Support, not a decision of record.** The agents support onboarding and risk reviews. They do not replace a sanctions screening tool of record or a compliance officer's decision.
- Web Search Agents cannot read login-walled sites (LinkedIn, Glassdoor, X, Facebook and Instagram feeds).
