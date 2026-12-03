---
name: filings-orders-pdfs
description: Retrieve and parse documents for fintech risk, KYB and compliance work with Nimble. Use when the task involves a PDF, scan or spreadsheet, such as a regulator consent order, cease-and-desist or final notice, an enforcement complaint, a court filing or bankruptcy first-day declaration, an annual report, 10-K or audited accounts, a certificate of incorporation or register extract, a merchant's terms, refund or subscription policy PDF, or a bank or regulator letter; turning it into markdown; pulling penalties, dates, parties and obligations out of it; or archiving a point-in-time copy as onboarding or monitoring evidence. Uses Nimble Extract with file_parsing_options and the Nimble Media API.
---

# Orders, filings and PDFs for fintech risk and compliance

Two Nimble capabilities do this work:

| Capability | Endpoint | Returns | Use it to |
| - | - | - | - |
| **Extract + file parsing** | `POST https://sdk.nimbleway.com/v2/extract` with `file_parsing_options` | The document as markdown in `data.markdown` | **Read** a PDF, DOCX, XLSX/XLS/ODS/CSV or PPTX: summarize it, quote it, pull penalties and obligations, compare versions |
| **Media Download** | `POST https://sdk.nimbleway.com/v2/media` (realtime) or `/v2/media/async` (to your bucket) | The raw file (binary), validated against the MIME types you expect | **Keep** the original file: archive the exact document a decision relied on, or hand it to another tool |

Rule of thumb: if the next step is reading, parse with Extract. If the next step needs the file itself (an audit trail, a case file), download with Media.

Both run through the REST API, the SDKs (`nimble_python`, `@nimble-way/nimble-js`, `nimble-go`) or the `nimble` CLI with `NIMBLE_API_KEY` set. The Nimble MCP server does not expose Media or file-parsing options, so when you only have MCP, use `nimble_extract` for HTML pages and tell the user the CLI or API is needed for parsing documents and downloading files. Never print the API key; let the shell expand `$NIMBLE_API_KEY`.

## 1. Find the right document first

- **Prefer the HTML record to a PDF.** Enforcement pages, register records and SEC filings usually exist as HTML. Extract those directly and save parsing for documents that only exist as PDFs.
- **Locate PDFs with Search:** `content_type: ["pdf"]`, `include_domains` set to the regulator or court, and a date window. Example: query `"Block, Inc." consent order`, `include_domains: ["files.consumerfinance.gov","consumerfinance.gov"]`.
- **Confirm the entity and the version**: the right legal entity (the order may name a subsidiary), the latest amendment or termination, the right fiscal year. Record the URL and the date you fetched it.
- Common fintech documents: CFPB, FTC, OCC, Fed, FDIC and state consent orders; FinCEN and OFAC penalty notices; SEC and FINRA orders; FCA final notices; court complaints, dockets and bankruptcy first-day declarations; annual reports and audited accounts (Companies House filings are PDFs); 10-K risk factors and subsidiaries lists (Ex. 21); certificates of incorporation and good standing; merchant terms, refund and subscription policies published as PDFs.

## 2. Parse a document into markdown

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/extract \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{
    "url": "https://files.consumerfinance.gov/f/documents/cfpb_block-inc-consent-order_2025-01.pdf",
    "formats": ["markdown"],
    "file_parsing_options": {"mode": "light", "max_pages": 80}
  }' | jq -r '.data.markdown' > cfpb_block_consent-order_2025-01.md
```

Tested 2026-12-02: the 75-page order parsed in 24 seconds (91,000 characters). Section IX gives the civil money penalty ($55 million) and the redress section caps consumer redress at $120 million, so the $175 million in the press release is the two together.

Python (plain HTTP, works with any SDK version):

```python
import os, requests
r = requests.post("https://sdk.nimbleway.com/v2/extract",
    headers={"Authorization": f"Bearer {os.environ['NIMBLE_API_KEY']}"},
    json={"url": url, "formats": ["markdown"],
          "file_parsing_options": {"mode": "pro", "max_pages": 150}},
    timeout=300)
r.raise_for_status()
doc = r.json()
markdown, warnings = doc["data"].get("markdown", ""), doc.get("warnings", [])
```

**Choose the mode**

| Mode | Best for | Notes |
| - | - | - |
| `light` (default) | Text-native PDFs: orders, notices, complaints, policies, most annual reports | Fast and cheapest. No OCR. Tables can come back flat |
| `pro` | Financial statements and tables, scanned certificates and register extracts, scanned court filings | LLM-based parsing with OCR fallback. About $7.50 per 1,000 pages, on top of the base Extract price |

Start with `light`. Switch to `pro` when tables come back flattened or pages come back empty. Test one document before a large batch.

**Parameters that matter**

- `formats: ["markdown"]`: returns only the parsed text. Without it, the original file also comes back base64-encoded in `data.html`, which bloats the response.
- `max_pages`: a guard against surprise 600-page filings. A PDF over the limit is rejected before parsing (`400 file exceeds limit`), with no parsing charge. It does not truncate: raise the limit, omit it, or find a shorter document.
- Billing is per page parsed, not per document. A parse that fails still returns `200` with a warning and is not billed; check `warnings` and an empty `data.markdown` before trusting the result.
- `country` routes the fetch through a region when a regulator or register site is geo-restricted.

## 3. Work with the parsed text

- **Orders and notices:** read the ordering paragraphs, not the press release. Pull the respondent (exact legal entity), the effective date, the civil money penalty, redress or restitution, the conduct provisions (what the company must do or stop doing), the compliance plan and reporting deadlines, and the term (how long the order lasts). Penalty and redress are separate amounts; say which is which.
- **Status:** an order can be amended or terminated later. Check the regulator's action page for a termination before you call it live.
- **Complaints and lawsuits:** a complaint is an allegation. Report it as alleged, with the court, docket number and filing date, until there is a judgment or settlement.
- **Annual reports and accounts:** carry the units ("in thousands") and the period with every number. Note going-concern language exactly as written: "substantial doubt exists" is not "may".
- **Long documents:** split by headings and read only the sections the question needs. Do not paste a whole filing into context.
- **Citations:** cite the document URL, its date, and the section or paragraph number the value came from. Quote short passages; do not reproduce whole documents.

## 4. Download files with Media

**Realtime (raw bytes back in the response):**

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/media \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://files.consumerfinance.gov/f/documents/cfpb_block-inc-consent-order_2025-01.pdf",
       "expected_mime_types": ["application/pdf"]}' \
  -D headers.txt --output 2026-12-02_block-inc_cfpb-consent-order.pdf
```

The body is the file itself, not JSON. Read the actual type from the `Content-Type` response header. In the SDKs, read the raw response (`nimble.media.with_raw_response.run(...)` in Python, `.asResponse()` in TypeScript).

**Async (file delivered to your bucket):**

```bash
curl -s -X POST https://sdk.nimbleway.com/v2/media/async \
  -H "Authorization: Bearer $NIMBLE_API_KEY" -H "Content-Type: application/json" \
  -d '{"url": "https://example-merchant.com/terms.pdf",
       "expected_mime_types": ["application/pdf"],
       "storage": {"url": "s3://kyb-evidence/acme-payments/", "type": "s3",
                   "object_name": "acme-payments_terms_2026-12-02"}}'
```

It returns a `task.id` at once; poll `GET /v2/tasks/{task_id}` until `state` is `success` (or `failed`). The file lands at `storage.url` + `object_name` + its original extension. Bucket permissions must be granted to Nimble first (see the Callbacks & Delivery guide in the Nimble docs).

**Parameters**

- `expected_mime_types`: always set it. The request fails if the server returns something else, which catches an HTML error or login page served in place of the file.
- `storage.object_name` must be unique. A repeated name overwrites the earlier file. Build names from the entity, the document type and the date.
- Pricing: billed per GB downloaded (about $2.00/GB); failed downloads are not billed.

**Fintech uses for Media**

- **Evidence file:** save the exact terms, refund policy, license record or order a decision relied on, with the fetch date in the name, so the file holds up in an audit after the page changes.
- **Monitoring baseline:** keep the merchant's policy PDFs at onboarding and compare them at each re-review.

## 5. Batch work

For tens to hundreds of documents (every enforcement order against a list of partner banks, the latest accounts for every UK applicant):

1. Build the URL list first (Search, the `company_information_service_gov_uk_filing_history` template for UK accounts, or a Web Search Agent in `dataset_building` mode for "every CFPB and OCC order against these 30 banks since 2023").
2. Parse with Extract in parallel at a modest concurrency, set `max_pages`, and write each result to disk named `<entity>_<doctype>_<date>.md`. Keep a ledger (URL, status, pages, warnings) and retry failures once with `pro`.
3. Archive originals with `/v2/media/async` into the bucket, one unique `object_name` per file.

## 6. Guardrails

- Public documents only. Do not fetch material behind logins, paywalls or registration walls, or confidential supervisory information that has leaked online.
- Respect each source's access policy. SEC EDGAR asks for modest request rates (around 10 requests a second at most); keep batch concurrency low on government sites.
- Collect personal data only as far as the check needs. Court filings and orders can name individuals; keep what the review needs and drop the rest.
- Never print or log `NIMBLE_API_KEY`.
