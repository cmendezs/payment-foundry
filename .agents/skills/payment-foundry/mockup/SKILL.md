---
name: mockup
description: Optional. Build a static, clickable, branded concept mockup of the payment journeys in scope, using brand values confirmed by the company, so specialists can review the concept and the team can adjust the scope before implementation begins.
disable-model-invocation: false
user-invocable: true
---

# /mockup, Build a Branded Concept Mockup for Review

When the team runs `/mockup`, follow these steps as the Engagement Manager (per `CLAUDE.md`).

This step is **optional**. It is offered during `/start-session` and can be run at any later point (for example when a new product line enters scope). If the team declines it, skip it entirely: no other step depends on it.

The mockup is a **concept artifact**, not an integration. It contains no PSP code, no API keys, no network calls, and no field that collects payment data. Its purpose is to let stakeholders and specialist sub-agents react to a concrete journey before core payments are implemented.

## When to Run

- After `/start-session` (engagement name and product lines in scope are known) and after `/validate-context`.
- Before core payments (step 4 of the engagement sequence in `CLAUDE.md`).
- Again, if the scope changes enough that the journey changes (new product line, new market with a different language or writing direction).

## Step 0: Check preconditions

Confirm that the engagement name and the product lines in scope are known from `/start-session`. If they are not, stop and ask the team to run `/start-session` first.

All files produced by this skill go under `outputs/<short-engagement-name>/mockup/`. Create the folder if it does not exist.

## Step 1: Choose the brand source

Ask the team which source to use:

1. **Official brand guidelines supplied by the company** (hex codes, font names, logo file). This is the most reliable source.
2. **Extraction from the company's public website.** Use the "Website" line in `context/business-info.md`, or a URL the team provides.
3. **Neutral theme.** No branding, for teams that want to review the journey only.

For option 2, state the exact URL that will be fetched and wait for the team to confirm before fetching. Fetch only that home page and the stylesheets, logo, and icon files it links to directly. When any of those files sit on another host (for example a CDN), list the hosts and wait for the team to confirm them before fetching. If the team declines a host, mark the values that depend on it `[Not extracted]`. Do not follow links to other pages, and do not run a generic web search.

## Step 2: Extract brand values (option 2 only)

Fetch the home page, then the stylesheets it links to. Extract:

- **Colors.** In this order of preference: CSS custom properties (for example `--color-primary`), then the colors of primary buttons, links, and the header, then the most frequent non-grey colors. Propose a role for each: `primary`, `primary-contrast` (text on primary), `secondary`, `text`, `muted-text`, `background`, `surface`, `border`, `error`, `success`.
- **Fonts.** `font-family` declarations for headings and body text, and any web font links. Record the names only.
- **Logo.** In this order: an `<img>` or inline `<svg>` whose `class`, `id`, or `alt` contains "logo", then the `og:image` meta tag, then the favicon. Save the file to `outputs/<short-engagement-name>/mockup/assets/`.
- **Tone of voice.** The wording of the main call-to-action buttons and of one or two headings, used to write mockup copy in the brand's register.

If the site blocks automated fetches, renders its styles with JavaScript, or returns nothing usable, record what was found, mark every missing value `[Not extracted]`, and offer option 1 or option 3. Never invent a value.

## Step 3: Record and confirm the brand values

Write `outputs/<short-engagement-name>/mockup/brand.md`:

```markdown
# Brand Values, <engagement>

Source: <guidelines document name | website URL | neutral theme>
Captured: <date>

| Token | Value | Status |
|---|---|---|
| primary | #RRGGBB | [Extracted, unconfirmed] |
| primary-contrast | #RRGGBB | [Confirmed by <name, role>] |
| ... | ... | ... |

| Font role | Brand font | Mockup font | Status |
|---|---|---|---|
| Headings | <name> | <system font stack used in the mockup> | [Extracted, unconfirmed] |
| Body | <name> | <system font stack used in the mockup> | [Extracted, unconfirmed] |

Logo: assets/<file> (<source>), <status>
Tone notes: <one or two lines>
```

Present the values to the team and ask for confirmation or corrections. Building may start with unconfirmed values, but each unconfirmed value is an `[Open]` item with an owner, carried into the Implementation Brief at `/wrap-up`.

Check the contrast of `text` on `background` and of `primary-contrast` on `primary` against WCAG 2.1 AA (4.5:1 for body text). If a pair fails, say so in `brand.md` and propose the nearest compliant shade for the mockup, keeping the brand value on record.

## Step 4: Agree the screen list

Propose screens only for the product lines in scope, then confirm the list with the team before building:

| In scope | Screens |
|---|---|
| Core payments | Cart or order summary, checkout, payment method selection, authentication challenge (3DS) placeholder, processing, success, decline with retry |
| Payment Links | Link landing page, hosted checkout placeholder, confirmation |
| Billing | Plan selection, subscription confirmation, failed renewal notice, manage subscription |
| Tax | Price display with tax, tax ID entry, reverse charge mention where relevant |
| Platform (Connect) | Seller or provider onboarding entry point, payout summary |
| Capital, Treasury, Issuing, Stablecoins, Crypto Onramp | One summary screen each, with placeholders for the disclosures these product lines require |
| Terminal | A note that in-person hardware is outside mockup scope, plus the receipt screen if relevant |

Add the refund request or order history screen when refunds are customer-initiated.

## Step 5: Build the mockup

Write a single self-contained file, `outputs/<short-engagement-name>/mockup/index.html`, with inline CSS and a small amount of inline JavaScript to move between screens. It must open directly in a browser, with no build step and no server.

Theming:

- Declare every brand value from `brand.md` as a CSS custom property on `:root`, using the same token names.
- Use **system font stacks by default** (for example `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`). Load a web font only if the team explicitly asks for it, and record that choice in `brand.md`. When the brand font is licensed or unavailable, use the closest system font and say so in `brand.md`.
- Reference the logo from `assets/` with a relative path.

Safety rules (all mandatory):

- A visible banner on every screen: "Concept mockup, not a live site. No payment is processed."
- No `<form>` element that submits anywhere, and no input that accepts a card number, expiry, security code, IBAN, or password. Show each payment field area as a clearly labelled block: "Payment form provided by <PSP> appears here".
- No network requests: no external scripts, no analytics, no remote images. Web fonts are the only possible exception, and only when the team asked for them.
- `<meta name="robots" content="noindex, nofollow">` in the document head.
- The mockup is for internal review only. Share it as a local file or through the company's internal tools, never on a public URL.

Quality:

- Localization: write the copy in the main language of the markets in scope. If a market with a right-to-left language is in scope, add one screen rendered with `dir="rtl"`.
- Accessibility: semantic HTML (`<main>`, `<nav>`, `<button>`, headings in order), full keyboard navigation between screens, visible focus styles, and error messages announced through an `aria-live` region.
- Navigation: a screen list (for reviewers) plus the in-journey buttons. Each screen has a stable `id` that matches its name in the walkthrough.

## Step 6: Write the walkthrough

Sub-agents review text, so the walkthrough is the artifact they review. Write `outputs/<short-engagement-name>/mockup/walkthrough.md` with one section per screen:

```markdown
## <Screen name> (`#<screen-id>`)

- Purpose: <what the customer does here>
- States shown: <default, loading, error, empty, and so on>
- Copy: <headings, button labels, error messages, disclosures, verbatim>
- Decisions this screen implies: <for example "wallet buttons above the card form", "saved cards offered to returning customers">
- Open questions: <items the team has not decided>
```

**Screenshots are optional.** Offer them only when a browser automation tool is available in the current environment. If the team accepts, save one PNG per screen to `outputs/<short-engagement-name>/mockup/screenshots/<screen-id>.png` and reference each one from its walkthrough section.

Present the mockup and the walkthrough to the team. Collect their first reactions before invoking any sub-agent.

## Step 7: Specialist review

Follow `sub-agents/README.md`. For each reviewer, load the sub-agent file, its requirements file (`outputs/<short-engagement-name>/<role>-requirements.md`), and `mockup/walkthrough.md` together. For `frontend-developer`, also load `mockup/brand.md`, which the theming review depends on. If a role has no requirements file, review against the sub-agent's own criteria and say in the review that no stakeholder requirements were captured. Review, respond in the sub-agent's voice, then release those files before the next reviewer.

Reviewers:

- Always: `frontend-developer` (states, error handling, accessibility, localization, theming feasibility with the PSP's components) and `head-of-payments` (conversion, journey fit with business goals).
- When disclosures, consent, SCA wording, Capital, stablecoins, or Crypto Onramp are on screen: `compliance-officer`.
- When currencies, tax display, fees, or payout figures are on screen: `finance-treasury`.
- When friction points, authentication placement, or manual review messaging are on screen: `fraud-officer`.

Write the outcomes to `outputs/<short-engagement-name>/mockup/review.md` under a heading `## Review round <n> (<date>)`, one row per reviewer: sub-agent, what was reviewed, verdict (approve / flag / block), reasoning, resolution or deferral. Blocks follow the rule in `sub-agents/README.md`: resolved, or deferred with a recorded owner and deadline.

When `/mockup` is run again, append a new round and keep every earlier round. Go through the flags and blocks still open from earlier rounds: record the resolution on the original row where the new round settles them, and leave the others open.

## Step 8: Apply scope changes

For each change agreed during the review:

- Add it to the matching requirements file under a heading `## Changes from concept mockup review (<date>)`. If that role has no requirements file, create it with this line at the top, above the change: `[Open] Stakeholder requirements not captured: no <role> was available during /start-session.` `/wrap-up` reports that line as a gap.
- If a product line enters or leaves scope, confirm it with the team and present the updated engagement sequence. If a product line enters scope, offer to re-run `/validate-context` for it.
- Update `index.html` and `walkthrough.md` if the team wants the mockup to reflect the agreed changes.

## Notes

- This skill writes only under `outputs/<short-engagement-name>/mockup/` and to the engagement's requirements files. It does not modify `psps/`, `sub-agents/`, or `context/`, except reading the "Website" line of `context/business-info.md`.
- The mockup is not runnable integration code, so it is not appended to `implementation-detailed.md`. The confirmed brand tokens in `brand.md` can be reused at step 4 (core payments) to theme the PSP's embedded components.
- `/wrap-up` reads `mockup/review.md` and `mockup/brand.md` if they exist. If the step was skipped, `/wrap-up` is unaffected.
