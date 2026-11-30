# news-misinformation-blocklist

## Current state
The default branch (`main`) currently contains a single committed file, `handoff (1).md`. That file is a specification/handoff for a future blocklist project. No dataset, feeds, schema, scripts, or CI are committed yet.

## What the handoff specifies
- **Scope:** domains with credible evidence of fabricated news, materially deceptive content, conspiracy claims presented as fact, or impersonation of legitimate publishers. Target coverage: English, Chinese, and Persian/Farsi publishers in the US, China, Iran, Persian diaspora, and international outlets.
- **Consumers:** uBlock Origin, AdGuard, Pi-hole, hosts-based DNS blocking, and other domain-list consumers, with separate conservative and aggressive feeds.
- **Categories:** hard-block categories `fabricated`, `unreliable`, `conspiracy`, `propaganda`, `impersonation`; metadata-only labels `satire`, `bias_left`, `bias_right`, `bias_mixed`, `state_owned`, `partisan`, `unknown` that must not enter the default hard-block feed.
- **Record fields:** `domain`, `category`, `language`, `country`, `evidence_urls`, `evidence_summary`, `first_seen`, `last_reviewed`, `confidence`, `source_names`, `review_status`, `notes`.
- **Proposed layout (not present in the tree):** `data/`, `lists/`, `languages/`, `countries/`, `categories/`, `sources/`, `scripts/`, `.github/workflows/validate.yml`.
- **Proposed scripts (not present):** `scripts/normalize_domains.py`, `validate_data.py`, `deduplicate.py`, `build_lists.py`.
- **Output formats:** plain domain lists, uBlock `||example.invalid^` filters, AdGuard rules, a Pi-hole-ingestible plain list, and hosts `0.0.0.0 example.invalid` entries.
- **Process:** evidence URLs and reviewer approval required for additions; human review before a domain joins the conservative list; a removal/appeal process for false positives.
- The handoff records a user-provided allegation about Factnameh as explicitly unverified and directs that the domain be judged under the same criteria as any other publisher.

## Stack
None committed. Python scripts and a GitHub Actions validation workflow are proposed in the handoff but do not exist in the tree.

## Build / run
No build or run steps exist. Section 13 of the handoff is a 13-step execution plan for a future agent (inspect the repo, add schema and canonical dataset, implement feed generation, add CI, research and verify domains).

## Env / config
None committed.

## Status
Specification/handoff only. The document itself warns not to claim work was pushed unless a commit is visible, and its completion checklist is entirely unchecked.
