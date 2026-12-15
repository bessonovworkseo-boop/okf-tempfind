# Change log

## 2026-12-15

* **Rechecked**: Read the live tempfind.com pages and the policies updated on 2026-12-01 and 2026-12-08; see docs/review-2026-12-15.md in the repository. 36 stable records now carry `verified` 2026-12-15 and `stale_after` 2027-01-14, so the public export works again (34 records).
* **Updated**: New plans and prices (Pay Per Hire $69, Business Unlimited $149, Network Enterprise from $1,290, CAD before tax), Shift Admin Fee for professionals, Stripe Connect payouts, clinic and professional cancellation policies, Direct Hire Agency Fees, Terms of Use Version 5.2 wording, single phone number, dated company figures, revised verification wording, US placeholders, French on the Ottawa page.
* **Added**: `brand/contact.md` with all contact channels.
* **Governance**: Open questions rewritten: 8 resolved, 16 open (including new conflicts on professional fees, placement fee trigger and break-even).
* **Tooling**: Validator accepts the official policy names "replacement guarantee" and "placement guarantee"; test clock moved to 2026-12-15.
* **Not rechecked**: `citations/blog-guides.md` stays stale and is excluded from the export until the blog URLs are checked with a crawl.

## 2026-11-12

* **Restructured**: Moved the bundle to the repository root with the folders brand, citations, competitors, concepts, destinations, docs, evaluations, faq, governance, guides, internal, internal-links, markets, policies and products.
* **Profile**: Added the Tempfind publishing profile: `id`, `audience`, source IDs with body footnotes, `verified` only after an actual source reading, `review_required` on drafts, 30-day `stale_after`.
* **Added**: Wording rules and reported metrics (brand), official source directory, TempStars profile (editorial), platform vs agency concept, province page, FAQ split into ten topics, governance rules and open questions, 18 evaluation cases, English reference, entity map, internal SEO findings, filtered public export.
* **Status**: Records read in full against public pages on 2026-11-12 and free of open questions are `stable` with `verified: claude/source-review`. Others are `draft`. No human Tempfind approval is recorded.
* **Created**: Initial OKF v0.2 bundle built from the 2026-11-12 crawl (954 URLs) and live pages.
