# Extract Template catalog snapshot (fintech relevant)

Public Extract Templates that matter for KYB, merchant risk, adverse media and compliance data, checked 2026-12-02 against `GET /v2/extract/templates` (431 public templates: 162 maintained by Nimble, 269 community-built). The catalog grows every week, so treat this as a starting map: confirm with `nimble_extract_templates_list` and read the live `input_schema` with `nimble_extract_templates_get` before running.

`nimble` = maintained by Nimble (auto-healing, preferred). `community` = built by users; check a sample before relying on it. Required params are in **bold**.

## Company registries and identifiers

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `gleif_org_lei_record` | nimble | **lei** | For a Legal Entity Identifier (LEI), the entity's record from GLEIF's public LEI database: legal name, other names, jurisdiction, legal form, entity and registration... |
| `gleif_org_search` | nimble | **query**, max_results, country_code | The GLEIF LEI Search agent takes a legal name (or words of it), optionally a country code, and returns the matching legal entities from GLEIF's public LEI database,... |
| `company_information_service_gov_uk_search` | nimble | **query**, max_results | For a company name or words, the UK Companies House company search results in the site's ranking, up to max_results (default 50, up to 500), one row per matching... |
| `company_information_service_gov_uk_psc` | nimble | **company_number** | The UK Companies House PSC agent takes a Companies House company number and returns the company's persons with significant control, active and ceased, one row per... |
| `company_information_service_gov_uk_officer_appointments` | nimble | max_results, **officer_url** | For a UK Companies House officer appointments URL, the officer's appointments in the site's order, up to max_results (default 50, up to 1000), one row per... |
| `company_information_service_gov_uk_filing_history` | nimble | category, max_results, **company_number** | The UK Companies House Filing History agent takes a Companies House company number and returns the company's filings, newest first, one row per filing: filing date,... |
| `company_information_service_gov_uk_charges` | nimble | max_results, **company_number** | For a UK Companies House company number, the company's registered charges (secured debt) in the site's order, up to max_results (default 50, up to 100), one row per... |
| `opencorporates_search` | nimble | **name**, max_results, jurisdiction | The OpenCorporates Company Search agent takes a company name (and optionally a jurisdiction code such as gb or us_de) and returns the matching companies from... |
| `opencorporates_company_page` | nimble | **company_url** | The OpenCorporates Company agent takes an OpenCorporates company page URL and returns one company: name, company number, jurisdiction, status, company type,... |
| `sec_gov_filings` | nimble | form_types, max_results, **cik_or_ticker** | The SEC EDGAR Company Filings agent takes a company CIK or stock ticker and returns its SEC filings, newest first, one row per filing: form type, filing date, period... |
| `sec_gov_filing_doc` | nimble | **document_url** | The SEC EDGAR Filing Document agent takes the URL of one filing document on www.sec.gov (a 10-K, 10-Q, 8-K or exhibit) and returns one record: form type, company,... |
| `sec_gov_company_facts` | nimble | **cik** | The SEC EDGAR Company Facts agent takes a company's SEC CIK (e.g. 320193 for Apple) and returns every XBRL financial fact the company reported to SEC EDGAR, one... |

UK company overview and officer list: there is no public template yet. `company_information_service_gov_uk_search` returns status, registered office and incorporation date; for officers, read the company's officers page with Extract (`https://find-and-update.company-information.service.gov.uk/company/<number>/officers`).

## Sanctions and enforcement lists

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `sanctionssearch_ofac_treas_gov_search` | nimble | **name**, type, min_score, max_results | Screens a name against the US Treasury OFAC Sanctions List Search (SDN and Non-SDN lists) with OFAC's own match score. Inputs: name, min_score (50-100, default 90),... |
| `ofac_treasury_gov_recent_actions` | nimble | page, query, date_from | Lists bulletin titles, published dates and bulletin paths from one OFAC results page of up to ten bulletins. Page starts at zero. Search and earliest date are optional. |
| `ofac_treasury_gov_recent_action_details` | nimble | **action_url** | Reads one OFAC bulletin and returns separate rows for each reported action type: designations, delistings and civil penalties. Each row carries the associated names... |
| `sanctionslist_fcdo_gov_uk_screen` | nimble | dob, **name**, nationality | The UK Sanctions List Screen agent takes a name (optionally a date of birth and a nationality) and screens it against the UK Sanctions List, the single FCDO list of... |
| `opensanctions_org_search` | nimble | **query**, max_results | The OpenSanctions Search agent takes a name (person, company, vessel and so on) and returns the matching entities from OpenSanctions, which combines 200+ sanctions... |
| `opensanctions_org_entity` | nimble | **entity_id** | For an OpenSanctions entity id or URL, the entity's profile from opensanctions.org: name, entity type (schema), risk topics (sanction, PEP, crime, …), source... |

## Courts and case law

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `courtlistener_search` | nimble | **query**, court_id, date_from, max_results | For a party name or search words, CourtListener's federal court case search (RECAP dockets) in relevance order, up to max_results (default 50, up to 100), optionally... |
| `courtlistener_docket` | nimble | **docket_url**, max_entry_pages | For a CourtListener docket URL (federal court case, RECAP archive), one record per docket: case name, court, docket number, date filed, nature of suit, cause, parties... |
| `caselaw_nationalarchives_gov_uk_search` | nimble | **query**, court_code, max_results, date_from_day, date_from_year, date_from_month, page | The UK Find Case Law Search agent takes a party name or search words (optionally a court code and a from date) and returns UK court judgments from The National... |
| `caselaw_nationalarchives_gov_uk_judgment` | nimble | **judgment** | For a UK court judgment's Find Case Law URL or neutral citation (e.g. [2019] EWHC 150 (Comm)), the judgment from The National Archives' Find Case Law service: case... |

## Company profiles and funding (provider data)

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `crunchbase_search` | nimble | **query** | Search Crunchbase companies by keyword or name. Returns up to 15 matching companies per query, in Crunchbase's order: name, Crunchbase URL, short description,... |
| `crunchbase_org_page` | nimble | **permalink** | The Crunchbase Company agent takes a Crunchbase organization permalink (e.g. openai) or URL and returns the public company profile: name, description, website,... |
| `crunchbase_funding_rounds` | nimble | **permalink** | The Crunchbase Funding Rounds agent takes a Crunchbase organization permalink (e.g. openai) or URL and returns the company's public funding rounds, one row per round,... |
| `pitchbook_company_page` | nimble | **profile_url** | For a PitchBook public company profile URL (pitchbook.com/profiles/company/{id}), returns the company's free profile fields: name, description, headquarters,... |
| `tracxn_company_page` | nimble | **company_url** | The Tracxn Company Page agent takes a Tracxn company page URL (https://tracxn.com/d/companies/{slug}/__{id}) and returns the company's public overview: name, founded... |
| `craft_co_company_page` | nimble | **company_url** | The Craft.co Company Page agent takes a Craft.co company page URL (https://craft.co/{slug}) and returns the company overview as shown on Craft: name, type (private,... |
| `dnb_company_page` | nimble | **company_url** | The D&B Company Page agent takes a Dun & Bradstreet Business Directory company profile URL (https://www.dnb.com/business-directory/company-profiles.{slug}.{id}.html)... |
| `theorg_org_chart` | nimble | **company_url** | Returns one row per linked position card visible on the signed-out company page, with the person’s name, role and public profile link. This preview covers publicly... |
| `stockanalysis_overview` | nimble | **ticker** | For a US stock ticker, returns one record from the StockAnalysis overview page: price, market cap, revenue, net income, EPS, P/E ratio, dividend, shares outstanding,... |
| `stockanalysis_financials` | nimble | period, **ticker**, statement | For a US stock ticker, returns a StockAnalysis financial statement: income statement (default), balance sheet, cash flow statement or ratios, annual (default) or... |
| `finance_yahoo_profile` | nimble | **ticker** | For a Yahoo Finance ticker (e.g. NVDA, BRK-B, 7203.T), one company profile from finance.yahoo.com/quote/{ticker}/profile/: name, headquarters address, website,... |
| `finance_yahoo_financials` | nimble | period, **ticker** | For a Yahoo Finance ticker (e.g. NVDA, BRK-B, 7203.T) and a period (annual or quarterly, default annual), the income statement, balance sheet and cash flow from... |
| `finance_yahoo_quote` | nimble | **ticker** | For a Yahoo Finance ticker (e.g. NVDA, BRK-B, 7203.T, SPY), one quote record from finance.yahoo.com/quote/{ticker}/: company name, exchange, currency, price, change... |

## Reviews, complaints and local presence

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `trustpilot_company_page` | nimble | **business_domain** | The Trustpilot Company Page agent takes a company's website domain (bare, e.g. revolut.com) and returns its Trustpilot profile (www.trustpilot.com/review/{domain}) as... |
| `trustpilot_reviews` | nimble | page, stars, **business_domain** | For a company's website domain (e.g. revolut.com), returns one page of its Trustpilot reviews, newest first: 20 reviews per page with rating, title, text, published... |
| `bbb_org_business_search_community_2026_03_16` | community | **query**, **location** | The BBB Business Search agent extracts structured business listings from the Better Business Bureau directory, including names, categories, ratings links, and unique... |
| `bbb_org_biz_profile_community_2026_03_16` | community | **biz_slug**, **city_slug**, **state_abbr**, **biz_category** | The BBB Business Profile agent extracts structured data from BBB.org including rating, accreditation, contact info, categories, and complaint counts. Ideal for... |
| `google_maps_search` | nimble | **query**, coordinates | The Google Maps Search agent is designed to help you extract real-time location-based data from Google Maps using a search query and optional geolocation targeting.... |
| `maps_google_place_details` | nimble | **place_id** | For a Google place ID, the place's Google Maps details: name, main and all categories, open/closed status (operational, temporarily closed, permanently closed), full... |
| `google_maps_reviews` | nimble | sort, **place_id**, num_results | The Google Maps Reviews agent is designed to help you extract user-generated reviews from Google Maps, including ratings, comments, timestamps, and reviewer metadata,... |

## News and press releases

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `google_news_search` | nimble | **query**, country, time_range, max_results | For a company, person or topic, Google Search News tab results (tbm=nws) in the tab's order, up to max_results (default 50, up to 100), for a chosen country (local IP... |
| `news_google_search` | nimble | when, **query**, country, max_results | For a company, person or topic, Google News search results across outlets (relevance order, up to max_results, default 50, up to 100), for a chosen country edition... |
| `reuters_article` | nimble | **article_url** | The Reuters Article agent takes the URL of one Reuters news article and returns one record: headline, subheadline, authors, published and updated time, section, the... |
| `bloomberg_search` | nimble | **query**, max_results | For a company, person or topic (e.g. nvidia, Jensen Huang, semiconductors), Bloomberg news articles from bloomberg.com search in Bloomberg's relevance order, up to... |
| `bloomberg_article` | nimble | **article_url** | The Bloomberg Article agent takes a Bloomberg news article URL and returns one row for the article as a logged-out reader sees it: headline, summary line, authors,... |
| `cnbc_search` | nimble | **query**, max_results | For a company, person or topic, CNBC's site search results for articles (the search's Articles filter, relevance order, up to max_results, default 50, up to 1000):... |
| `cnbc_article` | nimble | **article_url** | The CNBC Article agent takes a CNBC news article URL and returns one row for the article: headline, summary line, authors, published and updated time, section, the... |
| `techcrunch_search` | nimble | **query**, max_results | For a company, person or topic, TechCrunch's site search results in the site's own relevance order (up to max_results, default 50, at most 100): rank, headline,... |
| `techcrunch_article` | nimble | **article_url** | The TechCrunch Article agent takes the URL of one TechCrunch article (techcrunch.com/yyyy/mm/dd/slug/, not a category page) and returns one record: headline,... |
| `prnewswire_search` | nimble | **query**, date_from, max_results | The PR Newswire Search agent takes a company name or ticker (optionally a from date) and returns matching PR Newswire press releases, newest first, one row per... |
| `prnewswire_release` | nimble | **release_url** | The PR Newswire Press Release agent takes a PR Newswire release URL and returns one row for the release: headline, publication time, issuing company, stock tickers,... |
| `businesswire_release` | nimble | **release_url** | The Business Wire Press Release agent takes a Business Wire release URL and returns one row for the release: headline, publication time, issuing company, stock... |
| `globenewswire_release` | nimble | **release_url** | The GlobeNewswire Press Release agent takes a GlobeNewswire release URL and returns one row for the release: headline, publication time, issuing company, stock... |
| `gcs_web_ir_press_releases` | nimble | **ir_site_url**, max_results | For a company investor-relations site on Nasdaq IR Insight (gcs-web / nir, e.g. Datadog, Beyond Meat, Peloton), its press releases newest first, up to max_results... |
| `q4inc_ir_news` | nimble | **ir_site_url**, max_results | For a company investor-relations site on Q4 (e.g. Boeing, iRhythm, Cisco, NVIDIA), its press releases newest first, up to max_results (default 50, up to 500), one... |

## Social and community

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `x_profile` | nimble | **handle** | The X Profile agent takes an X (Twitter) handle (e.g. nvidia, without @) and returns the account's public profile (x.com/{handle}) as one record, as a logged-out... |
| `facebook_page` | nimble | country, **facebook_user_url** | The Facebook Profile Page Pipeline extracts structured data from public Facebook profile/pages given a profile URL. This pipeline is ideal for influencer/brand... |
| `instagram_profile_by_account` | nimble | **profile** | The Instagram Profile Template is an agent designed to extract and structure public profile data from Instagram for one or more account usernames |
| `youtube_channel` | nimble | **account_id** | The YouTube Channel agent extracts structured data from a channel’s main page and profile context. It captures channel metadata such as join date, country, total... |
| `youtube_search` | nimble | sort, **query**, max_results | Search YouTube videos by keyword: one row per video with position, URL, title, channel, views, published time and duration. Pages through the results until it has... |
| `reddit_answers` | nimble | **prompt** | The Reddit Answer agent extracts structured answer data from Reddit-based generated responses, including the full markdown answer with inline citations, the cited... |
| `google_ai` | nimble | **keyword** | The agent submits user queries to Google AI Mode and returns answers enriched with associated source links. |
## Merchant websites (this toolkit)

| Template | Managed by | Params | What it returns |
| - | - | - | - |
| `shopify_store_meta` | community | **store** | Shopify store metadata from `meta.json`: name, city, country, currency, published product count. `present: false` on headless or non-Shopify sites. |
| `shopify_store_policy` | community | **store**, **policy** | One Shopify policy (`refund-policy`, `privacy-policy`, `terms-of-service`, `shipping-policy`, `contact-information`, `subscription-policy`) as plain text with its last update. Merge the three with the code in `shopify-merchant-profile.md`, which falls back to plain Extract if they are not available in your account. |

## Not covered by a template (use Extract or a Web Search Agent)

US Secretary of State business searches, NMLS Consumer Access, FinCEN MSB search, FCA Financial Services Register, FINRA BrokerCheck, CFPB and FTC enforcement pages, state regulator orders, EU national registers (KVK, Handelsregister, Bolagsverket). Most of these are search forms or JavaScript apps: run `fin-kyb-verification` or `fin-adverse-media`, which know where to look, or Extract a known record URL. Check the catalog first; it changes weekly.
