# Source map for fintech risk and compliance research

What KYB, merchant risk and compliance teams look for on the public web, where it lives, and how fresh it is. Use it to aim a Nimble Search (`include_domains`, `site:`), pick an Extract Template, or pick the page to Extract. Template names are in `code`.

## Company registers (start here for KYB)

| Register | What it tells you | Where | Notes |
| - | - | - | - |
| GLEIF (global LEI index) | Legal name, legal form, jurisdiction, home registry and number, registered and HQ address, direct and ultimate parent | `gleif_org_lei_record`, `gleif_org_search`; api.gleif.org | Free. `LAPSED` = LEI not renewed, not dissolved. Branches have their own LEIs |
| UK Companies House | Status, incorporation, registered office, SIC, officers, persons with significant control, filings, charges | `company_information_service_gov_uk_*`; find-and-update.company-information.service.gov.uk | Free and current. PSC = the UK's beneficial ownership record |
| US Secretaries of State | Entity status, formation date, registered agent, sometimes officers | Each state's business search; `opencorporates_search` with `us_<state>` | Owners are rarely published. Delaware charges for good-standing status |
| SEC EDGAR | Filings, officers and directors, subsidiaries (10-K Ex. 21), XBRL financials | `sec_gov_filings`, `sec_gov_company_facts`, `sec_gov_filing_doc` | Only for SEC registrants. Use the CIK |
| OpenCorporates | Company records across 140+ jurisdictions, branches, previous names | `opencorporates_search`, `opencorporates_company_page` | Aggregator: confirm status on the home register |
| EU national registers | Status, officers, sometimes owners | KVK (NL), Handelsregister and Unternehmensregister (DE), Infogreffe (FR), Bolagsverket (SE), CRO (IE) | Many charge for extracts. UBO registers were closed to the public in most EU states after the 2022 CJEU ruling |
| Other | ASIC (AU), Corporations Canada and provincial registers, ACRA (SG), Companies Registry (HK) | Each register's search | Varies by country |

## Regulator license registers

| Regulator | Licenses | Where |
| - | - | - |
| FCA (UK) | Banks, payment and e-money institutions, consumer credit, appointed representatives, crypto registration | register.fca.org.uk (firm reference number, permissions, status, history) |
| NMLS (US) | State money transmitter, lender, servicer and broker licenses | nmlsconsumeraccess.org (NMLS ID, license by state, status, regulatory actions) |
| FinCEN (US) | Money services business registration | FinCEN MSB registrant search |
| US bank regulators | Bank charters and holding companies | FDIC BankFind, OCC, Federal Reserve NIC |
| EU | Payment and e-money institutions, crypto-asset service providers (MiCA) | EBA payment institutions register, ESMA CASP register, national authorities (DNB, BaFin, AMF/ACPR, CBI) |
| Other | Australia AFS and credit licences, Singapore MAS, Canada FINTRAC MSB | ASIC, MAS Financial Institutions Directory, FINTRAC MSB registry |

## Enforcement, sanctions and courts

| Source | What it tells you | Where |
| - | - | - |
| Sanctions lists | Designated people, companies and vessels | `sanctionssearch_ofac_treas_gov_search` (US SDN and non-SDN), `sanctionslist_fcdo_gov_uk_screen` (UK), `opensanctions_org_search` (200+ lists, PEPs), EU Financial Sanctions Files |
| OFAC actions | New designations, delistings, civil penalties | `ofac_treasury_gov_recent_actions` |
| US financial regulators | Consent orders, cease and desist, civil money penalties | consumerfinance.gov/enforcement, ftc.gov, sec.gov/litigation, finra.org (BrokerCheck, disciplinary actions), occ.gov, federalreserve.gov, fdic.gov, state AGs and banking departments (NYDFS, DFPI) |
| UK and EU regulators | Final notices, fines, warnings about unauthorised firms | FCA final notices and warning list, national authorities |
| Courts | Lawsuits, class actions, bankruptcy | `courtlistener_search`, `courtlistener_docket` (US federal and bankruptcy), state court portals, bankruptcy claims-agent sites (Kroll, Stretto, Epiq, Verita), `caselaw_nationalarchives_gov_uk_search` (UK judgments) |
| Liens | Secured creditors, distress | State UCC searches; UK charges at Companies House |

## Merchant and website signals

| Signal | What it says | Where |
| - | - | - |
| Catalog and prices | What the merchant really sells; restricted categories (CBD, THC, supplements, weapons, adult, gambling, crypto, telehealth) | The site; Extract on `products.json` for Shopify stores (see `fintech-data-at-scale`) |
| Policies | Card-network website requirements: refund, terms, privacy, shipping, contact, cancellation for subscriptions | `/policies/*` on Shopify; footer links elsewhere |
| Operator | Who contracts with the customer | Terms ("operated by"), imprint (required in the EU), contact page; match it to a register |
| Complaints | Chargeback and fraud risk | `trustpilot_company_page`, `trustpilot_reviews`, BBB (`bbb_org_business_search_*`), CFPB complaint database, Google Maps reviews |
| Domain history | Age and changes | web.archive.org snapshots; WHOIS where published |

## Timing

| Source | How fresh |
| - | - |
| Companies House | Filings within days; annual confirmation statements |
| GLEIF | Records renewed yearly; changes reported by the managing LOU |
| US state registers | Varies; annual reports drive status changes |
| Sanctions lists | Any business day; screen at onboarding and on every list update |
| Enforcement pages | Same day as the action; terminations are posted later |
| Court dockets | Same day for federal (PACER); state courts vary |
| News | Hours; dates in articles are publication dates, not event dates |

## Query hygiene

- Pair the legal name with a second identifier (number, LEI, domain, ticker), and use `-` to exclude a known namesake.
- Use the legal name for registers and regulators, the brand for websites and reviews, and the operating subsidiary for licenses.
- Date-scope every "latest" or "since" question.
- A register "not found" names the register, the search terms and the date. A news search that never reached the register is not evidence that nothing exists.
