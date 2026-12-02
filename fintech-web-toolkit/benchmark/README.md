# Benchmark: fintech research

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../skills/onboard-your-fintech-agent/assets/benchmark-chart-dark.svg">
  <img alt="Deep research task comparison for fintech: accuracy + coverage score vs. cost per run. Nimble 0.668 at $0.43, GPT-6.1 Sol 0.578 at $0.69, Exa 0.508 at $0.47, Parallel 0.475 at $0.52, Firecrawl 0.425 at $0.42." src="../skills/onboard-your-fintech-agent/assets/benchmark-chart-light.svg" width="640">
</picture>

*Finance Use-Case Benchmark v2, fintech jobs, 30 tasks, November 2026. Higher and further left is better.*

This page has two parts:

1. **Nimble against other research APIs** on the six finance jobs that fintech products run, from Nimble's public **Finance Use-Case Benchmark v2** (runs November 3 to 10, 2026; judged November 10; corrections November 11). The full method, task instructions, raw provider outputs, verdicts and answer keys are in [Nimbleway/Public-benchmarks/Finance-Use-Case-Benchmark](https://github.com/Nimbleway/Public-benchmarks/tree/main/Finance-Use-Case-Benchmark).
2. **This toolkit's three agents against one plain web search call**, on ten fintech questions (December 2, 2026). Questions, answer keys, raw outputs and scores are in [`agent-vs-search/`](agent-vs-search/).

## 1. Nimble against other research APIs (30 tasks)

### How it is scored

Every provider gets the same instructions and output schema for a job. A judge (Claude Sonnet 5.5) breaks each answer into atomic facts, fetches every page any provider cited, and marks each fact true, wrong, off scope or unverifiable. Then:

- **Coverage**: weighted share of all facts verified true (from any provider) that this provider found. Critical facts weigh 6, useful 2, minor 0.5, and x1.5 when fresh.
- **Accuracy**: weighted share of the provider's own facts that were right (unverifiable counts as half wrong).
- **Combined**: for decision jobs, F1 of accuracy and coverage, scaled by how many critical answer-key questions the provider got right (the keys were written by a separate run before any provider output was seen). Market mapping, where reviewing an extra candidate is cheap, uses F2, which weights coverage twice.

All providers ran at their high tier. The four research APIs are matched on list price per run (about $0.50); GPT-6.1 Sol runs with its own web tools at high effort.

### Which jobs

The fintech view keeps the six of the benchmark's eight finance jobs that AI-native fintech products run, five tasks each. Hedge fund company research and investment thesis testing are investor jobs and are left out.

| Benchmark job | Fintech use case |
| - | - |
| KYC, AML and compliance screening | KYB and AML screening |
| Adverse media investigation | Adverse media and AML |
| Answer a current question with sources | Grounding for research and support assistants |
| Investment due diligence | Private company profile |
| Credit and counterparty risk assessment | Credit and counterparty research, underwriting |
| Deal sourcing and market mapping | Market mapping |

### Results

| Provider | Combined | Accuracy | Coverage | Critical key items correct | Facts (true / wrong) | Wins | Avg cost / run | Median seconds |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Nimble | **0.668** | 0.911 | **0.584** | **0.951** | **842** / 37 | **17/30** | $0.43 | 277 |
| GPT-6.1 Sol | 0.578 | 0.968 | 0.484 | 0.865 | 600 / 10 | 9.5/30 | $0.69 | 350 |
| Exa | 0.508 | 0.972 | 0.417 | 0.838 | 518 / 7 | 2.5/30 | $0.47 | 187 |
| Parallel | 0.475 | **0.976** | 0.387 | 0.813 | 481 / 6 | 1/30 | $0.52 | 514 |
| Firecrawl | 0.425 | 0.935 | 0.346 | 0.759 | 461 / 15 | 0/30 | $0.42 | 254 |

Combined score by job (mean of 5 tasks; these are the published per-job scores):

| Job | Nimble | GPT-6.1 Sol | Exa | Parallel | Firecrawl |
| :--- | :---: | :---: | :---: | :---: | :---: |
| KYC, AML and compliance screening | **0.844** | 0.781 | 0.641 | 0.741 | 0.624 |
| Answer a current question with sources | **0.806** | 0.659 | 0.574 | 0.461 | 0.594 |
| Credit and counterparty risk assessment | **0.645** | 0.570 | 0.494 | 0.479 | 0.406 |
| Investment due diligence | **0.587** | 0.527 | 0.433 | 0.381 | 0.376 |
| Deal sourcing and market mapping (F2) | **0.586** | 0.402 | 0.302 | 0.327 | 0.240 |
| Adverse media investigation | 0.541 | 0.531 | **0.607** | 0.458 | 0.312 |

Read it this way: Nimble had the highest combined score at about the same price as the other research APIs and well under GPT-6.1 Sol's cost. It found the most verified facts, got the most critical answer-key questions right, and led five of the six jobs. On adverse media, Exa scored higher. The other providers were more precise per fact but found much less of what the pool found.

The per-job scores are in the benchmark's `results/summary.json` (`by_job`). The 30-task rows average the same per-task scores over these six jobs; with five tasks per job, the combined score equals the mean of the six per-job scores.

## 2. This toolkit's agents against one plain web search (10 questions)

The public benchmark ran Nimble's general Web Search Agent. This test runs the toolkit's own agents against the cheapest alternative an agent builder has: one search call.

- **Agent**: the matching agent (`fin-kyb-verification`, `fin-merchant-risk`, `fin-adverse-media`) at `high` effort. The input is the question text, unchanged.
- **Plain web search**: one Nimble Search request (`search_depth="standard"`, `include_answer=true`). The scored output is its cited answer.
- **Answer keys**: 47 facts written before any run and checked against primary sources (Companies House, the FCA register, SEC EDGAR, Finansinspektionen, FTC and CFPB case pages, company releases). A fact counts when the output states it correctly: a regex first pass, then every match and miss read in context by hand (one miss overturned, see `agent-vs-search/audit.json`).

| | Agent | Plain web search |
| - | :-: | :-: |
| Answer-key facts correct | **46 / 47 (98%)** | 33 / 47 (68%) |
| Median latency | 13 min | **3.6 s** |
| Cost per run (list price) | $0.50 | **$0.005** |

| Job | Questions | Agent | Search |
| - | - | :-: | :-: |
| KYB business verification | Starling Bank, Monzo Bank, Chime Financial, Klarna Bank | 20 / 20 | 18 / 20 |
| Merchant risk check | fashionnova.com, charlottesweb.com, cerebral.com | 13 / 14 | 12 / 14 |
| Company news and adverse media | Synapse, Robinhood, Coinbase | **13 / 13** | 3 / 13 |

Read it this way:

- **For a registry lookup on a well-known company, plain search is enough.** It got the company number, status, incorporation date, address and FCA number right for Starling and Monzo in under 4 seconds. The skills route these to Search and the registry templates.
- **For adverse media, plain search fails.** Asked to screen Robinhood and Coinbase, search returned earnings and price targets. The agent found the SEC $45M and FINRA $29.75M Robinhood settlements, the 2025 Coinbase breach and the SEC's dismissal of its Coinbase suit, each dated and sourced.
- **Search also states wrong facts with confidence.** It named the wrong ultimate parent for Klarna Bank AB; the agent cited Klarna Group's SEC filing.
- **The agent costs 100x more and takes minutes.** In return it gives a decision-ready record: a verdict, one check row per field with its source, and what it could not verify.

## Caveats

- Five inputs per job in part 1 and one run per question in part 2; small differences are within run-to-run noise.
- Nimble wrote the jobs, inputs, instructions and answer keys. In part 1 the Nimble arm was rerun on November 9 to 10, after Nimble's November extract-template release; the others ran once between November 3 and 10.
- Coverage in part 1 is relative to what the providers found together, not an exhaustive answer set.
- The judge and answer-key writer in part 1 are Claude models. Nimble Extract is one of four page fetchers the judge uses for every provider's citations.
- Part 1 ran Nimble's general Web Search Agent with the benchmark's own instructions and schema, not the `fin-*` agents in `skills/fintech-deep-research/agents/`. Merchant risk is not one of the benchmark's jobs; part 2 is the only test of it here.
- Part 2 measures recall of known facts, not the precision of everything else an answer says. We opened five 2026 claims the keys did not cover at their cited sources, and all five were correct.
- Verdicts and keys are model and author judgments, not reviewed by compliance practitioners.

To recompute part 1 offline, clone the source repo and run `python -m usecase_bench.summary` in `Finance-Use-Case-Benchmark/`, then average the six jobs above.
