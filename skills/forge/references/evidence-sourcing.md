# Evidence Sourcing

Forge's evidence has to survive scrutiny — from a board, from an investor, from anyone who checks a claim. That means sourcing discipline matters as much as coverage.

## The policy

1. **Prefer free, official, primary sources first.** SEC EDGAR full-text search and Form D filings (the actual public record of private placement rounds), a company's own site and press releases, published market/industry reports. These are more defensible than a secondhand summary, and they're free.
2. **`WebSearch`/`WebFetch` are fine against public, unauthenticated pages.** No restriction there.
3. **Never scrape login-gated or ToS-restricted sources.** No LinkedIn scraping — their API doesn't grant general company-research access, and scraping violates their terms and gets blocked technically anyway. No pulling Crunchbase's paywalled data.
4. **Paid/authenticated APIs are opt-in only.** If the user has explicitly configured credentials for something like the Crunchbase API, use it. Never assume it exists, and never treat it as a hard dependency — the research has to work without it.
5. **A missing source is a gap, not a excuse to substitute.** If no free or authorized source covers a claim, mark it as a gap and say so. Don't fill the hole with an unauthorized source or an unlabeled inference.
6. **LinkedIn information enters only through user-supplied intake (Tier 0).** If the user has relevant LinkedIn context — leadership background, headcount signals — they paste it in themselves. It is never fetched directly.

This applies to every evidence-gathering task — funding research, competitive intel, market data, customer-voice mining — not just the funding case it was first worked out for.
