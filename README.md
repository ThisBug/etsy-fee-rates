# Etsy seller fee rates, 17 countries — snapshot 2026-09-18

Machine-readable fee data for what Etsy charges a seller on a sale, per seller country:
listing fee, transaction fee, payment processing (rate + fixed), regulatory operating fee
where one applies, Offsite Ads (15% or 12%), currency conversion, and VAT/GST on Etsy's own fees.

One file, `etsy-fees.json`, shaped as a JSON-LD `Dataset`. No build step, no dependency.

## The table

| Seller country | Payment processing | Regulatory operating fee | VAT/GST on Etsy fees | Currency |
|---|---|---|---|---|
| United States (`US`) | 3.0% + $0.25 | not charged | not modelled | USD |
| United Kingdom (`GB`) | 4.0% + £0.20 | 0.48% | 20% | GBP |
| Canada (`CA`) | 3.0% + C$0.25 | 1.15% | not modelled | CAD |
| Australia (`AU`) | 3.0% + A$0.25 | not charged | 10% | AUD |
| Germany (`DE`) | 4.0% + €0.30 | not charged | 19% | EUR |
| France (`FR`) | 4.0% + €0.30 | 1.14% | 20% | EUR |
| Italy (`IT`) | 4.0% + €0.30 | 0.80% | 22% | EUR |
| Spain (`ES`) | 4.0% + €0.30 | 0.88% | 21% | EUR |
| Netherlands (`NL`) | 4.0% + €0.30 | not charged | 21% | EUR |
| Ireland (`IE`) | 4.0% + €0.30 | not charged | 23% | EUR |
| Austria (`AT`) | 4.0% + €0.30 | not charged | 20% | EUR |
| Hungary (`HU`) | 4.0% + €0.30 | 1.97% | 27% | EUR |
| Türkiye (`TR`) | 4.0% + €0.30 | 1.67% | 20% | EUR |
| India (`IN`) | 4.0% + €0.30 | 0.05% | 18% | EUR |
| New Zealand (`NZ`) | 3.0% + NZ$0.25 | not charged | 15% | NZD |
| Vietnam (`VN`) | 4.0% + €0.30 | 1.24% | not modelled | EUR |
| Japan (`JP`) | 6.5% + ¥40.00 | not charged | 10% | JPY |

Listing fee is $0.20 per listing, plus $0.20 again for each extra unit sold in a multi-quantity listing.
Transaction fee is 6.5%.
Offsite Ads is 15% standard / 12% mandatory, capped at $100 per order, charged only on orders attributed to an offsite ad.

## Why this exists

Most Etsy fee calculators are right the day they ship and quietly wrong six months later: rates
differ by country, some fees are percentage, some fixed, and Etsy's fee page is not written for
skimming. This snapshot exists so a spreadsheet, a script or a calculator can start from real
numbers instead of a blog post from 2021.

Etsy's own page is authoritative: <https://www.etsy.com/legal/fees/>. Where this dataset and
that page disagree, the page is right.

## How it was built

- Rates cross-checked against Etsy's fee page and its SEC filings, plus multiple secondary sources.
- The regulatory operating fee revision of 22 June 2026 is included.
- Every country entry carries a `confidence` field (`high` / `low`), so you can see where the number is solid and where it is inferred.
- VAT/GST on Etsy fees is the national rate, not a consolidated Etsy table — Etsy does not publish one, hence `confidence: low`.

## Caveats

- This is a snapshot dated 2026-09-18, not a live feed. Re-check before relying on it for accounting.
- Thresholds, categories and tax status change how fees land on a real order; `etsy-fees.json` models the standard case.
- Offsite Ads only applies to sellers above or below the 10,000 USD annual threshold — see the JSON for both rates.

## Who maintains this

[SellerFeeTools](https://sellerfeetools.com) — a free calculator site for Etsy sellers that keeps
the same numbers and shows their history:

- Calculator, every fee on one order: <https://sellerfeetools.com/tools/etsy-fee-calculator>
- Rate pages with change history, per country: <https://sellerfeetools.com/rates>
- Public change log with before/after values: <https://sellerfeetools.com/changes>
- RSS feed of the same fee changes, one item per rate change: <https://sellerfeetools.com/changes.xml>

The site monitors Etsy's fee page daily and queues any diff for human review, so the numbers either
match the source or the change log says when they stopped matching.

## License

Data: CC BY 4.0 — attribution to SellerFeeTools (<https://sellerfeetools.com>).
See `LICENSE`.
