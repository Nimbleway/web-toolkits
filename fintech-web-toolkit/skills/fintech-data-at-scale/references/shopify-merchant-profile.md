# Shopify merchant profile: run the 7 pages and merge them

Two Extract Templates read a Shopify store's public JSON, one page per call: `shopify_store_meta` and `shopify_store_policy`. The catalog is read with plain Extract, which returns `products.json` as is, with every variant price. A merchant profile needs seven calls:

| Template and params | Endpoint | Gives you |
| - | - | - |
| `shopify_store_meta` `{store}` | `https://{store}/meta.json` | Store name, city, country, currency, published product count |
| Extract `formats: ["html"]` | `https://{store}/products.json?limit=250` | Catalog: titles, product types, vendors, variant prices, availability, created dates |
| `shopify_store_policy` `{store, policy: "refund-policy"}` | `https://{store}/policies/refund-policy.json` | Refund policy text and last update |
| ... `policy: "privacy-policy"` | `https://{store}/policies/privacy-policy.json` | Privacy policy text |
| ... `policy: "terms-of-service"` | `https://{store}/policies/terms-of-service.json` | Terms, often naming the operating legal entity |
| ... `policy: "shipping-policy"` | `https://{store}/policies/shipping-policy.json` | Shipping policy text |
| ... `policy: "contact-information"` | `https://{store}/policies/contact-information.json` | Contact details, often the legal entity and address |

Run the seven in parallel; together they take 2 to 5 seconds on most stores (a few slow sites take over a minute). Policy text comes back as plain text, and `present` is false for a missing page, a headless storefront or a non-Shopify site.

If the templates are not available in your account, the code below falls back to plain Extract on the same URLs (`formats: ["html"]` returns the raw Shopify JSON) and maps it to the same fields. Same result; a policy page can occasionally time out and come back empty, so retry it once.

## Read the merged result, not the raw output

The templates return per-page records. The code below turns seven of them into one profile:

- **Catalog summary.** Price range (free gifts and samples at 0 left out), product types with counts, and vendors.
- **Contact.** Emails and phones pulled from the policy text.
- **Presence.** A policy counts as present when its text is longer than 50 characters.

It also picks the operating legal entity: a name that follows "operated by" or "owned by", carries the brand name, or sits in the terms or contact policy scores highest; payment, shipping and app vendors (Shopify, Stripe, Klarna and others) are excluded.

A store that is not on Shopify returns nothing from `meta` and `products`. Use the `fin-merchant-risk` agent for it, or Extract its policy pages directly.

## Code (Python, `pip install nimble_python`, `NIMBLE_API_KEY` in the environment)

```python
import html
import json
import re
from concurrent.futures import ThreadPoolExecutor

from nimble_python import Nimble

client = Nimble()
PAGES = ["meta", "products", "refund-policy", "privacy-policy", "terms-of-service", "shipping-policy",
         "contact-information"]
EMAIL = re.compile(r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+")
PHONE = re.compile(r"(?:\+\d{1,3}[ .-]?)?\(?\b\d{3}\)?[ .-]\d{3}[ .-]\d{4}\b|\+\d{2,3}(?: \d{2,4}){2,4}")
NOT_OPERATOR = re.compile(r"^(?:Your|Our|The|This|These|Such|Any|All|Each|Shopify|Google|Meta|Facebook|Amazon|Apple|"
                          r"Microsoft|Stripe|PayPal|Klarna|Afterpay|Affirm|Visa|Mastercard|American Express|UPS|FedEx|"
                          r"DHL|Klaviyo|Attentive|Yotpo|Recharge|ReCharge|Gorgias|Zendesk|Cloudflare)\b")
ENTITY = re.compile(r"\b([A-Z][A-Za-z0-9&'.-]*(?: [A-Z(][A-Za-z0-9&'.()-]*){0,5}"
                    r",? ?(?:Limited|Ltd\.?|LLC|L\.L\.C\.|Inc\.?|Incorporated|Corp\.?|Corporation|GmbH|B\.V\.|S\.A\.|Pty Ltd|PLC|plc))")
OWNED_BY = re.compile(r"(?:operated|owned|provided)(?:,? controlled,? or licensed)? by "
                      r"([A-Z][^.;:()]{1,60}?(?:Limited|Ltd\.?|LLC|Inc\.?|Corp\.?|GmbH|B\.V\.|PLC|plc))")


def page_url(store, page):
    if page == "meta":
        return f"https://{store}/meta.json"
    if page == "products":
        return f"https://{store}/products.json?limit=250"
    return f"https://{store}/policies/{page}.json"


def to_text(h):
    h = (h or "").replace("\\n", "\n")
    h = re.sub(r"(?i)<br\s*/?>|</p>|</li>|</h\d>", "\n", h or "")
    return re.sub(r"[ \t]+", " ", html.unescape(re.sub(r"<[^>]+>", " ", h))).strip()


def fetch_raw(store, page):
    # Fallback without the templates: plain Extract returns the Shopify JSON as the page body.
    r = client.extract.run(url=page_url(store, page), formats=["html"])
    j = json.loads((r.model_dump().get("data") or {}).get("html") or "{}")
    if page == "meta":
        return {**j, "store_name": j.get("name")}
    if page == "products":
        return j
    pol = j.get("policy") or {}
    return {"policy_text": to_text(pol.get("body")), "policy_updated_at": pol.get("updated_at")}


def fetch(store, page):
    if page == "products":  # raw catalog: exact prices for every variant
        try:
            return page, fetch_raw(store, page), None
        except Exception as e:
            return page, {}, str(e)[:200]
    if page == "meta":
        template, params = "shopify_store_meta", {"store": store}
    else:
        template, params = "shopify_store_policy", {"store": store, "policy": page}
    try:
        r = client.extract.templates.run(template=template, params=params)
        return page, (r.model_dump().get("data") or {}).get("parsing") or {}, None
    except Exception as e:
        if "not found" not in str(e).lower() and "404" not in str(e):
            return page, {}, str(e)[:200]
    try:  # template not available in this account
        return page, fetch_raw(store, page), None
    except Exception as e:  # a 404 page or a non-Shopify store is reported as absent
        return page, {}, str(e)[:200]


def product_prices(p):
    # Template rows carry variant_prices; raw JSON rows carry variants.
    if p.get("variants") is not None:
        return [float(v["price"]) for v in p["variants"] if v.get("price") not in (None, "")]
    return [float(x) for x in p.get("variant_prices") or [] if x is not None]


def merchant_profile(store):
    with ThreadPoolExecutor(len(PAGES)) as ex:
        pages = {p: (d, err) for p, d, err in ex.map(lambda p: fetch(store, p), PAGES)}
    meta, products = pages["meta"][0], pages["products"][0].get("products") or []
    profile = {"store_domain": store, **{k: meta.get(k) for k in [
        "store_name", "myshopify_domain", "city", "province", "country", "currency", "published_products_count"]}}

    prices, types, vendors, rows = [], {}, set(), []
    for p in products:
        vp = product_prices(p)
        prices += [x for x in vp if x > 0]
        t = p.get("product_type") or "(none)"
        types[t] = types.get(t, 0) + 1
        if p.get("vendor"):
            vendors.add(p["vendor"])
        if len(rows) < 50:
            rows.append({"title": p.get("title"), "product_type": p.get("product_type"), "vendor": p.get("vendor"),
                         "min_price": min(vp) if vp else None, "created_at": p.get("created_at"),
                         "url": f"https://{store}/products/{p.get('handle')}"})
    profile.update(products_returned=len(products), products=rows, vendors=sorted(vendors),
                   product_types=sorted(({"product_type": k, "count": v} for k, v in types.items()),
                                        key=lambda x: -x["count"]),
                   price_min=min(prices) if prices else None, price_max=max(prices) if prices else None)

    policies, emails, phones, entities = [], set(), set(), {}
    brand = re.split(r"[^a-z0-9]", (meta.get("store_name") or store.replace("www.", "")).lower())[0]
    for page in PAGES[2:]:
        d, err = pages[page]
        text = to_text(d.get("policy_text") or "")
        policies.append({"policy": page, "present": len(text) > 50, "url": f"https://{store}/policies/{page}",
                         "updated_at": d.get("policy_updated_at"), "text": text, "error": err})
        emails.update(e.lower().rstrip(".") for e in EMAIL.findall(text))
        phones.update(re.sub(r"[^\d+]", "", x) for x in PHONE.findall(text))
        owned = {m.strip() for m in OWNED_BY.findall(text)}
        for m in {x.strip() for x in ENTITY.findall(text)} | owned:
            if NOT_OPERATOR.match(m):
                continue
            score = 1 + (5 if m in owned else 0) + (5 if brand and brand in m.lower() else 0) + \
                (2 if page in ("contact-information", "terms-of-service") else 0)
            entities[m] = entities.get(m, 0) + score
    profile.update(policies=policies, contact={"emails": sorted(emails), "phones": sorted(phones)},
                   legal_entity_name=max(entities, key=entities.get) if entities else None,
                   legal_entity_candidates=sorted(entities, key=entities.get, reverse=True)[:5])
    return profile


if __name__ == "__main__":
    import sys
    print(json.dumps(merchant_profile(sys.argv[1]), indent=1)[:4000])
```

## What it returned on three real stores (2026-12-02)

| Store | Products | Prices | Policies present | Contact | Legal entity |
| - | - | - | - | - | - |
| gymshark.com | 250 of 10,418 | $4 to $110 | refund, privacy, terms | none in policies | Gymshark Limited |
| www.cornbreadhemp.com | 60, incl. CBD gummies and THC drinks | | all 5 | support email and phone | none named |
| ritual.com | 39 supplements | $21 to $141 | refund, privacy, terms | emails and phones | Natals, Inc. |

The misses are real: those stores do not publish that data in their Shopify policies. Confirm the legal entity on a register before an onboarding decision uses it.

## Monitoring

Run the profile on a schedule and diff it: a policy that disappears, a new product type in a restricted category (Cornbread Hemp's catalog already lists THC drinks), a new legal entity in the terms, a currency or country change. For hundreds of stores, run the seven pages per store as one batch (section 3 of the skill) and merge per store.
