# Fintech Web Toolkit

Agent skills that give your AI agent (Claude, ChatGPT, Cursor, Codex and others) the live web as cited, structured data for fintech risk, onboarding and compliance, powered by [Nimble](https://www.nimbleway.com). Built for engineering teams building AI agents for KYB, merchant risk, credit and compliance, and for the risk teams who use them.

| Skill | What it does |
| - | - |
| [`onboard-your-fintech-agent`](skills/onboard-your-fintech-agent/SKILL.md) | Start here. Shows the fintech benchmark chart and six use-case tiles for testing Nimble's APIs in your AI plus a box for integrating them into your stack, gets you onto a free Nimble trial and connected, then routes your request. |
| [`fintech-deep-research`](skills/fintech-deep-research/SKILL.md) | Cited deep research with 6 fintech Web Search Agents: KYB business verification (a verdict and one check row per claim), merchant risk check (risk level, recommended action, restricted categories, card-acceptance website checks), company news and adverse media (dated, graded events since a date), SMB underwriting profile (licenses, inspections, reviews, liens, lawsuits), card-spend vendor enrichment (transaction descriptors to real vendors and spend categories) and a regulatory change and enforcement monitor (dated rules, guidance and actions from named regulators), plus a playbook for building your own agent when none fits. |
| [`fintech-fast-search`](skills/fintech-fast-search/SKILL.md) | Answers in seconds with Nimble Search, Extract and Nimble-maintained registry and sanctions Extract Templates (GLEIF, Companies House, OpenCorporates, SEC EDGAR, OFAC, UK sanctions list, OpenSanctions, CourtListener, Trustpilot), with a source map of registers and regulators by country. |
| [`filings-orders-pdfs`](skills/filings-orders-pdfs/SKILL.md) | Parse consent orders, court filings, annual reports and policy PDFs into markdown with Extract file parsing; archive the exact document a decision relied on with the Media API, to disk or straight to S3/GCS. |
| [`fintech-data-at-scale`](skills/fintech-data-at-scale/SKILL.md) | Run registry, sanctions, court, review and Shopify merchant checks across thousands of businesses with Extract Templates: batch runs of up to 1,000 inputs, scheduled Extract Jobs into S3 or Databricks, and template generation for registers without one. |

## Quick start

1. **Get a free trial:** https://online.nimbleway.com/signup
2. **Install the skills.** One command for Claude Code, Codex, Cursor and other agents:

   ```bash
   npx skills add https://github.com/Nimbleway/web-toolkits/tree/main/fintech-web-toolkit
   ```

   Other ways to install:

   - **Claude Code, with the MCP server bundled (one step instead of two):** `claude plugin marketplace add Nimbleway/web-toolkits`, then `claude plugin install fintech-web-toolkit@web-toolkits`.
   - **ChatGPT (Business, Enterprise and Edu):** zip a folder under `skills/` and upload it under **Skills → Create → Upload from your computer**, one zip per skill. On other plans, add the `SKILL.md` files to a project or custom GPT's instructions.
   - **Claude.ai:** zip a folder under `skills/` and upload it under **Customize → Skills**.
   - **Any other agent:** add the `SKILL.md` files to its instructions.

3. **Say "onboard my agent for fintech risk research"**, or try *"Verify Monzo Bank Limited (monzo.com) for KYB onboarding."* The onboarding skill checks whether Nimble is connected and, if not, walks you through it for your host. The Nimble MCP server (`https://mcp.nimbleway.com/mcp`) uses OAuth, so no API key is needed:

   | Host | Connect Nimble |
   | - | - |
   | Claude Code | `claude mcp add --transport http --scope user nimble https://mcp.nimbleway.com/mcp`, then run `/mcp` and authorize **nimble** (already bundled if you installed the plugin) |
   | ChatGPT | Settings → Apps & Connectors → add a custom connector with URL `https://mcp.nimbleway.com/mcp` (developer mode on some plans) |
   | Claude.ai / Claude Desktop | **Customize → Connectors** → add a custom connector at `https://mcp.nimbleway.com/mcp` |
   | Codex, Cursor and other MCP clients | Add the server URL above to the client's MCP config; the first tool call starts OAuth |

   For PDF parsing, file downloads, batches and Jobs, also install the CLI (`npm i -g @nimble-way/nimble-cli`) and set `NIMBLE_API_KEY` from https://online.nimbleway.com/settings/api-keys.

   To call the same APIs from your own code, agents or warehouse, see https://docs.nimbleway.com/integrations/overview.

## Example requests

- "Verify Brex Inc. (brex.com), a Delaware corporation, for KYB onboarding."
- "Verify Acme Payments Ltd, company number 12345678, directors Jane Doe and John Roe, website acmepay.co.uk. Check every claim against the register."
- "Run a merchant risk check on drinkag1.com for card acceptance. Focus on subscription terms and health claims."
- "Screen Evolve Bank & Trust (getevolved.com) for news and adverse media since 2024-01-01."
- "What is the LEI of Klarna Bank AB, and who is its ultimate parent?" (fast search)
- "Who are the persons with significant control of UK company 09092149?" (fast search)
- "Is Garantex on the OFAC or UK sanctions lists?" (fast search)
- "Pull the penalty, redress and compliance deadlines from this CFPB consent order." (orders and PDFs)
- "Check the owners of my 400 UK merchants every Monday and flag changes." (data at scale)
- "Profile these 200 Shopify merchants: catalog, policies, operator." (data at scale)

## Benchmark

On the six finance jobs fintech products run (30 tasks), Nimble had the highest combined accuracy and coverage score of five research providers at about the same price per run. On ten fintech questions, the toolkit's agents got 46 of 47 answer-key facts right against 33 for one plain web search call, and 13 of 13 adverse-media facts against 3. See [`benchmark/README.md`](benchmark/README.md).

## Principles every skill follows

- **Public information only.** No logins, paywalls or paid register extracts. Anything behind one is reported as not checked, not guessed.
- **Primary sources first.** Registers, regulators, courts and the company's own statements are cited over press, and press over aggregators and data brokers.
- **Every value is sourced and dated.** If nobody published a value, it is reported as not found, not estimated. What was checked and found nothing is listed, so an empty section is a verified absence.
- **Businesses, not consumers.** The skills verify companies and their officers and owners as published on public registers. They are not for consumer KYC.
- **Support, not a decision of record.** The output supports a risk or compliance team. It does not replace a sanctions screening tool of record or a compliance officer's decision.

## License

MIT. See [LICENSE](LICENSE).
