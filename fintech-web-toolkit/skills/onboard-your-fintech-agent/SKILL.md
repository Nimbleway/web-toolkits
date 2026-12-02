---
name: onboard-your-fintech-agent
description: Onboard a personal AI agent (Claude, ChatGPT, Cursor, Codex and others) to Nimble for fintech risk, onboarding and compliance work by engineering, risk, KYB, underwriting and compliance teams at fintechs, payment companies, banks and lenders. Use when the user first loads these skills, asks how to get started with Nimble for KYB, merchant risk, adverse media or compliance research, wants a free trial, needs to connect Nimble, or asks which skill to use. Shows a benchmark chart and six use-case tiles (each naming the Nimble API and the agents, templates or sources it uses, to test in the user's AI) plus an integrations box, gets the user onto a free Nimble trial and connected, then routes their request to fintech-deep-research, fintech-fast-search, filings-orders-pdfs or fintech-data-at-scale.
---

# Onboard your agent: Nimble for fintech risk and compliance

You are setting up Nimble for someone who builds or runs fintech risk workflows (an engineering lead building a KYB or underwriting agent, a risk or compliance analyst, a merchant underwriter, an onboarding ops lead). Nimble gives you the live web as cited, structured data. Follow the steps in order.

## Step 1: Show the benchmark chart, the six tiles and ask one question

As soon as this skill loads, show the benchmark chart, then the six tiles below it, then ask exactly one question. Do this before any setup talk.

### 1a. Show the prebuilt onboarding screen (never redraw it)

The benchmark chart and the six tiles are prebuilt in `assets/`, next to this file (paths below are relative to this skill's base directory). Show them as they are. Never write chart or tile code yourself: generating it is what makes onboarding slow.

**Show them inline, in the conversation itself.** The user must see the chart and all six tiles in the chat, above your question. Never put them only in a side panel, a file card, a separate artifact or a browser tab, and never tell the user to look in a panel. Pick the first row your host supports:

| Your host can… | Show |
| - | - |
| Render HTML inline in the chat (for example the Claude apps' inline visual or widget tool, an inline HTML block) | Read `assets/onboarding-inline.html` and pass it verbatim: chart and all six tiles in one static fragment (no doctype, no scripts, no libraries, about 9 KB) |
| Render visuals inline only from SVG | Read `assets/benchmark-chart.svg` and pass it verbatim (3 KB of static SVG), then the markdown tiles below in your reply |
| Show an image in the chat | `![Deep research task comparison for fintech](https://raw.githubusercontent.com/Nimbleway/web-toolkits/main/fintech-web-toolkit/skills/onboard-your-fintech-agent/assets/onboarding.png)` (chart and tiles in one image), then the integrations link below as text so it is clickable |
| None of these (plain terminal) | The benchmark table below under its title, with Nimble's row in bold, then the markdown tiles below |

`assets/onboarding.html` is the same screen as a full standalone page, for hosts that can only preview files; if that is all you can do, also put the markdown tiles in your reply so the user sees them in the chat.

For the fallbacks, the chart data: the fintech view of Nimble's public Finance Use-Case Benchmark v2 (the six finance jobs fintech products run: KYC and AML screening, adverse media, grounded answers, due diligence, credit and counterparty risk, market mapping; 30 tasks, November 2026; source: [`benchmark/README.md`](../../benchmark/README.md)). **Title:** "Deep research task comparison for fintech". **Caption:** "Finance Use-Case Benchmark v2, fintech jobs, 30 tasks, November 2026. Higher and further left is better."

| Provider | Accuracy + coverage score | Cost per run (USD) |
| - | - | - |
| Nimble | 0.668 | 0.43 |
| GPT-6.1 Sol | 0.578 | 0.69 |
| Exa | 0.508 | 0.47 |
| Parallel | 0.475 | 0.52 |
| Firecrawl | 0.425 | 0.42 |

Use exactly these numbers; never round them up, reorder them or add providers. If the user asks, the honest read is: Nimble had the highest combined score at about the same price as the other research APIs and well under GPT-6.1 Sol's cost; it led five of the six jobs and was second on adverse media, where Exa scored higher. The benchmark ran Nimble's general Web Search Agent, not this toolkit's six agents. The same numbers and the tile copy live in `assets/build.py`; when either changes, edit it there and run `python3 skills/onboard-your-fintech-agent/assets/build.py` to rebuild the SVGs, the HTML page and fragment, and the PNG.

### 1b. The six tiles

The tiles say what they are: the user is testing Nimble's APIs on real fintech risk use cases, right here in their own AI. Each tile names the Nimble API behind it and the agents, templates or sources it uses. The integrations box below them is for taking those APIs into the user's own stack.

The inline fragment and the PNG already contain the tiles. When you showed only the SVG or the table, put this line above the tiles: **"Test Nimble's APIs on these use cases, right here in your AI."** Then use this markdown:

| 🏢 **KYB verification** · *Web Search Agents API* | 🛒 **Merchant risk & underwriting** · *Web Search Agents + Extract Templates* |
| - | - |
| Checks every claim an applicant made against the home register: number, status, officers, owners, licenses, LEI. Returns a verdict. | What a merchant really sells, restricted categories, card-acceptance policies, operator, complaints; SMB credit profiles with liens and licenses. |
| Agents: KYB business verification | Agents and templates: merchant risk check, SMB underwriting profile, Shopify merchant profile |
| *"Verify Monzo Bank Limited (monzo.com) for KYB onboarding."* | *"Run a merchant risk check on cbdistillery.com."* |
| 🚩 **Adverse media & regulators** · *Web Search Agents + Extract Templates* | ⚡ **Fast search** · *Search + Extract APIs* |
| Dated enforcement, litigation, fraud and breach events since a date; new rules and actions from your regulators; sanctions screens in seconds. | Single facts in seconds from registers and regulators, each with a dated citation. |
| Agents and templates: adverse media, regulatory monitor, OFAC, UK sanctions list, OpenSanctions | Sources: GLEIF, Companies House, SEC EDGAR, OpenCorporates, FCA and NMLS registers |
| *"Screen Coinbase for adverse media since 2025-01-01."* | *"Who are the owners of UK company 09446231?"* |
| 📄 **Orders, filings & PDFs** · *Extract file parsing + Media API* | 📊 **Fintech data at scale** · *Extract Templates + Jobs API* |
| Turn consent orders, court filings, annual reports and policy PDFs into markdown; archive the exact copy a decision used. | Registry, sanctions, review and merchant-site checks across thousands of businesses, as batches or scheduled jobs; card descriptors to real vendors. |
| Documents: consent orders, court filings, annual reports, merchant policies | Templates and agents: Companies House, GLEIF, sanctions lists, Shopify stores, vendor enrichment |
| *"Pull the penalty and redress from this CFPB consent order."* | *"Check owners of my 400 UK merchants every Monday."* |

> 🔌 **Try asking Nimble your most complex web research questions**
>
> Once you're done testing, call the same APIs from your own apps and agents (MCP, SDK, CLI, & more): **https://docs.nimbleway.com/integrations/overview**

Then ask:

> **What fintech risk work do you want to test?** For example, a business you're onboarding, a merchant you're underwriting, a company you need to screen, or a list of applicants you want checked against registers. Or try: *"Verify Monzo Bank Limited (monzo.com) for KYB onboarding."*

Keep the chart, the tiles and the question to one screen. No preamble. Then stop and wait for the user's answer: never run the example prompt yourself or answer it on the user's behalf.

## Step 2: Check whether Nimble is already connected

While the user answers, check silently. This probe is the only Nimble call before the user replies: no Search, Extract or Web Search Agent call on the example prompt or anything else, and no "test" or "verification" call. Either surface working means setup is done; once the user answers, skip to Step 5 and route their request.

- **MCP:** if any Nimble tool is listed, call the read-only `nimble_agents_list`.
- **CLI:** if you can run shell commands: `command -v nimble && nimble --version && nimble agents list`. The CLI reads `NIMBLE_API_KEY` from the environment.

| Result | Next |
| - | - |
| Either probe returns data | Step 5 |
| A Nimble tool returns an auth error or an authorization URL | Step 4 |
| Nothing is installed and the user has no Nimble account | Step 3 |
| Nothing is installed but the user has an account | Step 4 |

## Step 3: Start the free trial

If the user has no Nimble account, this comes first. Say it in two or three lines:

> Nimble has a free trial, and signing up takes about two minutes.
> 1. Open **https://online.nimbleway.com/signup** and create an account with your work email.
> 2. Confirm your email, then log in to the dashboard.
> Tell me when you're in and I'll connect it.

Open the link for them if your host can. Do not fill in the form, create the account or confirm the email for them. Wait for them to confirm, then go to Step 4.

On hosts that use OAuth (most MCP clients), the user can also create the account during the first authorization in Step 4; mention it so they do not sign up twice.

## Step 4: Connect Nimble to this agent

Default to the MCP server: it uses OAuth, so no API key is created, pasted or stored. Pick the row for your host:

| Host | How |
| - | - |
| Claude Code | If the `fintech-web-toolkit` plugin is installed, the Nimble MCP server is bundled: run `/mcp`, pick **nimble** and authorize. If the skills were installed with `npx skills add`, run `claude mcp add --transport http --scope user nimble https://mcp.nimbleway.com/mcp` in a terminal (or run it for the user if you can run shell commands), then `/mcp` to authorize |
| Claude.ai / Claude Desktop / Cowork | Install **Nimble** from the plugin directory, or add a custom connector at `https://mcp.nimbleway.com/mcp` under **Customize → Connectors**, then **Connect** |
| ChatGPT | Settings → Apps & Connectors → add a custom connector with URL `https://mcp.nimbleway.com/mcp` (requires developer mode on some plans), then sign in |
| Cursor, VS Code, other MCP clients | Add `{"mcpServers": {"nimble": {"type": "http", "url": "https://mcp.nimbleway.com/mcp"}}}`; the first tool call starts OAuth |
| Codex Desktop | Plugins → search **Nimble** → install and approve OAuth |
| Codex CLI | In `~/.codex/config.toml`: `[mcp_servers.nimble-mcp-server]`, `url = "https://mcp.nimbleway.com/mcp"`, `bearer_token_env_var = "NIMBLE_API_KEY"` |

**When the CLI or API is also needed.** The MCP server covers Search, Extract, Extract Templates, Map, Crawl and Web Search Agents. Parsing PDFs, downloading files, template batches and scheduled Extract Jobs need the CLI or REST API, and they put results in files instead of the chat (`filings-orders-pdfs`, `fintech-data-at-scale`). If the user's task needs those and the host has a terminal, ask once whether to add the CLI and say why in one sentence:

```bash
npm i -g @nimble-way/nimble-cli
```

Then the user creates a key at **https://online.nimbleway.com/settings/api-keys** (one key per agent, named for it) and sets `NIMBLE_API_KEY` in their shell profile or secret manager.

**Credential safety.** Never ask the user to paste the key into the chat. Never print it (`echo $NIMBLE_API_KEY`, `printenv`) or write it to a file that could be committed or shared. Check it exists with `[ -n "$NIMBLE_API_KEY" ] && echo set || echo missing` and let the shell expand it in an `Authorization: Bearer $NIMBLE_API_KEY` header.

If a tool returns an authorization URL, show it exactly as given and wait. Do not fall back to a generic web search or fetch tool while waiting; that hides the setup problem and returns different data.

**Install these skills** so the agent can route requests (if the user is reading this, they are installed on this host; share this when they want them on another tool or for a teammate):

| Host | How |
| - | - |
| Claude Code, Codex, Cursor and other agents | `npx skills add https://github.com/Nimbleway/web-toolkits/tree/main/fintech-web-toolkit` (one command; then connect the MCP server as above) |
| Claude Code, with the MCP server bundled | `claude plugin marketplace add Nimbleway/web-toolkits && claude plugin install fintech-web-toolkit@web-toolkits` |
| ChatGPT Business, Enterprise and Edu | Zip each folder under `skills/` and upload it under **Skills → Create → Upload from your computer** (one zip per skill; a workspace admin may need to allow uploads) |
| ChatGPT on other plans, or any other agent | Add the `SKILL.md` files to the project or custom GPT instructions |
| Claude.ai | Zip each folder under `skills/` and upload it under **Customize → Skills** |

## Step 5: Route the request to a skill

Once Nimble is connected, say so in one line and route the user's answer from Step 1. Do not run a separate test call first; the user's own request is the first call.

| What the user said | Skill | First move |
| - | - | - |
| A single fact about a business ("is it active", "who owns it", "what's its LEI", "is it licensed") | `fintech-fast-search` | A registry template if they gave an identifier; otherwise one scoped Search, then Extract the register page |
| A name to check against a sanctions list | `fintech-fast-search` | `sanctionssearch_ofac_treas_gov_search`, `sanctionslist_fcdo_gov_uk_screen` or `opensanctions_org_search`; a hit is a candidate until a second identifier matches |
| "Can we onboard this business?", verify an applicant's claims | `fintech-deep-research` | `fin-kyb-verification` |
| "Can we accept payments for this merchant?", underwrite or re-review a merchant | `fintech-deep-research` | `fin-merchant-risk` (plus the Shopify profile from `fintech-data-at-scale` for Shopify stores) |
| News, adverse media, enforcement or lawsuits on a company, ongoing due diligence | `fintech-deep-research` | `fin-adverse-media` with a "since" date |
| Underwrite a small business for credit, merchant or insurance ("should we lend to this bakery?") | `fintech-deep-research` | `fin-underwriting-profile` |
| Card or bank transaction descriptors to real vendors and spend categories | `fintech-deep-research` | `fin-vendor-enrichment`, about 5 descriptors per run |
| New rules, guidance or enforcement from named regulators on a topic | `fintech-deep-research` | `fin-regulatory-monitor` with a date window |
| Anything else about one business that needs many sources | `fintech-deep-research` | Build a custom Web Search Agent (section 5 of that skill) |
| A consent order, court filing, annual report or policy PDF | `filings-orders-pdfs` | Extract with `file_parsing_options`, or Media download for the evidence file |
| A list of businesses or merchants to check, or a portfolio to re-screen on a schedule | `fintech-data-at-scale` | Find the Extract Template, pilot 20 to 50 inputs, then batch or schedule a Job |
| Using Nimble's APIs from their own code, agents, onboarding flow or warehouse | None | Link https://docs.nimbleway.com/integrations/overview and help them pick a path (MCP server, plugin and skills, SDK and CLI, Databricks or Snowflake) |

If the answer spans more than one (common), start with the fastest piece that unblocks the rest and say what comes next. For example: a registry template to pin the legal entity, then a KYB run on it, then adverse media on the verified entity.

By team, the usual starting points:

- **Engineering building a KYB or onboarding agent:** registry templates for the synchronous step (seconds) → `fin-kyb-verification` asynchronously for the decision (minutes) → `fin-adverse-media` on the verified entity → a scheduled re-screen job.
- **Merchant underwriting (acquirers, PayFacs, BNPL, marketplaces):** Shopify merchant profile for Shopify stores → `fin-merchant-risk` → policy PDFs archived as evidence → a weekly catalog and policy diff.
- **Compliance and AML:** sanctions list templates → `fin-adverse-media` with a "since" date → consent orders parsed for the facts → monthly re-screens.
- **Credit and underwriting:** registry and charges templates → `fin-underwriting-profile` → accounts parsed from Companies House filings.
- **Partner bank and vendor risk:** `fin-adverse-media` on each partner → enforcement orders parsed → a watchlist job.
- **Spend management and expense products:** `fin-vendor-enrichment` on unknown descriptors → cache each resolved vendor → rerun only on new descriptors.
- **Compliance and policy:** `fin-regulatory-monitor` monthly per topic (BNPL, EWA, APP fraud, BSA/AML) → consent orders parsed for the facts.

## Ground rules to state once

Say these once during onboarding, briefly, then apply them silently:

- Only public information. No logins, paywalls or paid register extracts; anything behind one is reported as not checked, not guessed.
- Every value comes with its source URL and date; anything unpublished is reported as not found, not estimated. Registers and regulators beat press, and press beats aggregators.
- These tools verify businesses, not consumers, and they support a compliance team: they do not replace a sanctions screening tool of record or a compliance officer's decision.
- Deep research runs take minutes (6 to 20 in our tests). You'll be told when one starts and roughly when it will finish.

## Reference

- Docs index: https://docs.nimbleway.com/llms.txt
- Agent setup (general): https://docs.nimbleway.com/agent-onboarding.md
- Credentials for agents: https://nimbleway.com/auth.md
- Pricing and usage: the Usage page in the Nimble dashboard
