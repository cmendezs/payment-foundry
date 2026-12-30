# Payment Foundry — Changelog

Entries are organised by date (newest first) and by version. Each entry records what changed and the commit it shipped in.

---

## How to update this file

When a meaningful change is made to the engagement framework:
1. Add a dated, versioned section at the top.
2. Summarise what changed and why, with the commit hash.
3. If a GitHub release or tag is created, record the tag name and link here.

---

## 2026-12-30

### Tool-neutral layout

One real copy of the instructions and of each skill, shared by every supported tool.

- `AGENTS.md` now holds the full Engagement Manager instructions. `CLAUDE.md` is one line that imports it.
- Skills moved from `skills/payment-foundry/<name>/` to `skills/<name>/`.
- `.claude/skills` and `.agents/skills` are now links to `skills/`, replacing the copied files. On Windows, turn on Developer Mode and set `core.symlinks` to `true` before cloning.
- `scripts/setup-agents.sh` now generates only the Mistral Vibe profile.

---

## 2026-11-28

### v0.4.0: Optional concept mockup, output path consolidation

Added an optional engagement step that builds a static, clickable, branded concept mockup of the payment journeys in scope, reviewed by specialist sub-agents before implementation starts, so the team can validate the concept and adjust the scope early. Engagement sequence renumbered from 15 to 16 steps (README stages from 16 to 17).

New skill:

- `skills/payment-foundry/mockup/SKILL.md` (`/mockup`): brand source choice (company guidelines, extraction from the company's public website after the team confirms the URL and any other host serving its assets, or a neutral theme), `brand.md` with a confirmation status per value and a WCAG AA contrast check, screen list per product line in scope, a self-contained `index.html` using system fonts by default, a `walkthrough.md` for sub-agent review, optional screenshots, `review.md` with approve / flag / block outcomes kept per review round, and scope changes written back to the requirements files. Built-in safety rules: a "concept mockup" banner on every screen, no submitting forms or payment-data inputs, no network requests, `noindex`, and internal sharing only.

Orchestration updates:

- `CLAUDE.md`: new step 3 "Concept mockup (optional)"; former steps 3 to 15 renumbered 4 to 16, with every internal cross-reference updated (Tax depends on step 6, Capital on step 8, Treasury on steps 8 and 11, Stablecoins cross-cut steps 4, 6 to 7, 11, and 12, Crypto Onramp references step 13); Code Examples step range updated to "4 to 14"; new Context Routing row and Specialist Sub-Agents row for `/mockup`; two new invariants (company website fetch only during `/mockup` after confirmation, mockup safety rules).
- `start-session`: Step 5 asks whether the team wants the optional mockup and records the answer; declining removes step 3 and changes nothing else.
- `wrap-up`: reads `mockup/review.md` and `mockup/brand.md` when present, reports a mockup that was never reviewed and roles whose stakeholder requirements were never captured, adds mockup reviews and resulting scope changes to the Decisions Log, and carries unresolved flags, blocks, and unconfirmed brand values into Open Items.
- `sub-agents/frontend-developer.md`, `sub-agents/head-of-payments.md`: concept mockup review added to "When the EM Should Invoke You".
- `scripts/setup-agents.sh`: `mockup` added to the distributed skills.

Output path consolidation:

- Requirements files and the context validation output now live in the per-engagement folder: `outputs/<engagement>/<role>-requirements.md` and `outputs/<engagement>/context-validation.md`. Three inconsistent spellings were in use across `CLAUDE.md`, `start-session`, the eight sub-agents, the eight context templates, and `psps/stripe/README.md`; all now use the per-engagement folder.
- `.gitignore`: everything under `outputs/` is ignored except `outputs/.gitkeep`. Previously only the flat paths were ignored, so per-engagement folders (briefs, checklists, and now mockups with brand assets) could be committed by mistake. The unused `outputs/implementation-briefs/` placeholder was removed.

Documentation:

- `README.md` and its seven translations (fr, de, it, es, pt, pl, ar): flow diagram, commands table, stage list, and directory tree updated.
- `setup/installation-guide.md`, `setup/other-agents.md`, `CONTRIBUTING.md`: `/mockup` added where the skills are listed.

Cross-tool command mapping:

- `CLAUDE.md`: skill references now point to the canonical `skills/payment-foundry/<skill>/SKILL.md` instead of the generated `.claude/skills/` copies, and a new rule maps each command to its procedure file for tools without slash commands.
- `AGENTS.md`: new "Commands on every tool" section with the same mapping, so Codex, Kiro, Antigravity, Vibe, and other `AGENTS.md`-aware tools can run every command, including `/mockup`.
- `setup/other-agents.md`: new OpenAI Codex CLI section.

---

## 2026-06-24

### v0.3.0 — Stripe product-line expansion

Added six new Stripe product-line files and extended three existing files to cover Payment Links, Radar for Fraud Teams, a shared products-and-prices catalog, Tax, Capital, Treasury, stablecoins (cross-cutting), and the Crypto Onramp. Engagement sequence expanded from 9 to 15 steps; Specialist Sub-Agents mapping table extended with fifteen new decision rows.

New product-line files under `psps/stripe/`:

- `products-and-prices.md`: shared catalog primitives (`Product`, `Price`, `tax_code`, `tax_behavior`, `currency_options`, `lookup_key`, tiered pricing) consumed by Billing, Tax, and the API path of Payment Links.
- `tax.md`: registrations, automatic tax calculation on Invoices and Checkout/Payment Links, Customer Tax IDs and reverse charge, marketplace-facilitator handling under Connect, exports for filing.
- `capital.md`: Stripe Capital platform model (eligibility surface, offer presentation and disclosures, application redirect, automated repayment, webhooks, combined cash-flow impact). Connect-coupled.
- `treasury.md`: platform-integrator Treasury path (financial accounts, ReceivedCredits/Debits, OutboundPayments vs. OutboundTransfers, Issuing pairing, pending-vs.-final ledger model, sponsor-bank framing).
- `stablecoins.md`: canonical cross-cutting reference for the Stripe stablecoin surface (Optimized Checkout acceptance, Treasury stablecoin balances US-only, Open Issuance via Bridge), regulatory and operational framing, supported-asset volatility framing, cross-cutting patterns.
- `crypto-onramp.md`: standalone embeddable fiat-to-crypto purchase product (no-code, embeddable, headless US-preview), KYC modes including the lower-threshold $500 mode and KYC sharing private preview, custom-stablecoin delivery via Open Issuance, regulatory framing.

Extensions to existing product-line files:

- `payments.md`: Payment Links subsection (dashboard-first, then API path with and without `on_behalf_of` for Connect, webhook handling, pitfalls); Stablecoin payments via Optimized Checkout subsection.
- `fraud-and-disputes.md`: Radar for Fraud Teams advanced capabilities (advanced rule patterns, custom lists CRUD via API, Risk Insights, reviews and analytics, tier gating).
- `billing.md`: cross-references to `products-and-prices.md`, new Stablecoin subscriptions subsection, new Tax on Invoices subsection.
- `treasury.md` (also new this release): Stablecoin financial accounts subsection added as part of the stablecoin cross-cutting work.
- `issuing.md`: Spending stablecoin balances subsection (card spend funded from a Treasury stablecoin balance).

Orchestration updates:

- `psps/stripe/README.md`: six new product-line table rows, load-guidance entries, sub-agent cross-references in General notes.
- `CLAUDE.md`: engagement sequence expanded from 9 to 15 steps (Products and Prices catalog, Tax, Capital, Treasury, Stablecoin extensions, Crypto Onramp inserted at the right dependency points); Specialist Sub-Agents mapping table extended with fifteen new decision rows covering Payment Links, catalog design, Tax, Radar for Fraud Teams, Capital, Treasury, stablecoins, and Crypto Onramp; Code Examples step range updated to "3 to 13".

Tagged `v0.3.0`.

---

## 2026-06-14

### v0.2.0 — Multi-platform agent support

- Skills moved to `skills/payment-foundry/<skill>/SKILL.md`, the new single source of truth for `/start-session`, `/validate-context`, and `/wrap-up`.
- `scripts/setup-agents.sh` added: distributes `skills/payment-foundry/` into `.claude/skills/` (Claude Code), `.agents/skills/payment-foundry/` (Google Antigravity / AWS Kiro), and `.vibe/agents/payment-foundry.toml` (Mistral Vibe).
- `setup/installation-guide.md` updated with a new "Bootstrap AI Agent Frameworks" step running the setup script.
- `setup/other-agents.md` rewritten to document the shared-source architecture and per-tool notes for Antigravity, Kiro, and Vibe.
- `README.md` updated to present payment-foundry as usable from Claude Code, Google Antigravity, AWS Kiro, and Mistral Vibe.

Tagged `v0.2.0`.

---

## 2026-06-12

### v0.1.0 — Initial engagement framework

- Initial scaffold of the Engagement Manager framework: `CLAUDE.md`, `AGENTS.md`, `README.md`.
- `.claude/skills/start-session/SKILL.md`, `.claude/skills/validate-context/SKILL.md`, `.claude/skills/wrap-up/SKILL.md` added.
- `context/` populated with per-role requirements templates and `engagement-template.md`.
- `psps/stripe/` PSP reference content and `sub-agents/` specialist definitions added.
- `setup/first-session-checklist.md` added.
- (`6a3497b`)

Updated after the first end-to-end test run:

- `context/business-info.md` added: persistent company profile template, refreshed in place across engagements rather than copied per engagement.
- `context/go-live-checklist-template.md` added: per-engagement go-live checklist template, adapted at `/wrap-up`.
- `context/engagement-template.md` removed, superseded by `business-info.md` and the go-live checklist template.
- `.claude/skills/start-session/SKILL.md`, `.claude/skills/validate-context/SKILL.md`, and `.claude/skills/wrap-up/SKILL.md` updated based on first end-to-end test run.
- `CLAUDE.md`, `AGENTS.md`, `README.md`, and `setup/first-session-checklist.md` updated to reflect the revised context-routing and output structure.
- Per-role requirements files in `context/` (`backend-developer-requirements.md`, `compliance-officer-requirements.md`, etc.) updated with minor corrections.
- `psps/stripe/testing-and-ops.md` updated.
- (`f733045`)

Tagged `v0.1.0` on `f733045`.

---

## GitHub release status

`v0.3.0` tagged (2026-06-24) and pushed to `https://github.com/cmendezs/payment-foundry`.

`v0.2.0` tagged (2026-06-14) and pushed to `https://github.com/cmendezs/payment-foundry`.

`v0.1.0` tagged on `f733045` (2026-06-14) and pushed to `https://github.com/cmendezs/payment-foundry`.
