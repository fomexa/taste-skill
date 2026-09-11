# Tool Page Build Spec

Every tool page follows this pattern. It is what makes the difference between ranking and not.

## Non-negotiables

1. **The tool is the first thing on the page.** Above any prose. Intent satisfied in under one second.
2. **100% client-side.** No upload, no server round-trip. This is a real ranking and trust advantage over the incumbents and it is cheap: `<script>` + browser APIs.
3. **No gate.** No signup, no email, no watermark, no daily limit. Every incumbent gates something — the gate is the keyword.
4. **Works on mobile.** More than half these queries are mobile.
5. **Schema:** `WebApplication` (`applicationCategory: UtilitiesApplication`, `offers.price: 0`) + `FAQPage`.

## Required page sections, in order

| Order | Section | Purpose |
|---|---|---|
| 1 | Working tool | Satisfy intent immediately |
| 2 | One-line "no signup, no watermark, runs in your browser" | Differentiator, above the fold |
| 3 | How to use it (3–5 steps) | Featured snippet target |
| 4 | One genuinely useful explainer H2 | Information gain — the thing competitors omit |
| 5 | FAQ (4–6 Q&As) | `FAQPage` schema + People Also Ask capture |
| 6 | Links down to 5–8 long-tail supports | Distributes authority into the cluster |

Section 4 is where pages win. Examples that are actually useful rather than filler:
- QR generator → static vs dynamic codes, and why dynamic codes die
- GPA calculator → how weighted scales differ between districts
- JPG to PDF → why 300 dpi matters for print and how to check it
- Hourly to salary → why 2,080 hours is the standard and when it is wrong

## Library sources (CDN, pinned versions)

| Tool | Library |
|---|---|
| QR code | `qrcodejs 1.0.0` |
| JPG/image → PDF | `jspdf 2.5.1` |
| PDF edit/merge | `pdf-lib 1.17.1` |
| EPUB → PDF | `epubjs` + `jspdf` |
| Text to speech | native `SpeechSynthesis` API — no library |
| Calculators | plain JS, no library |
| IP lookup | server-side only; use a WP REST endpoint that echoes `REMOTE_ADDR` |

## Reference implementation

`/tools/qr-code-generator/` (page ID 9) is built and live. Use it as the template: inline styles so it survives any theme change, IIFE-scoped JS so multiple tools can coexist, graceful failure if the CDN library does not load.

## Anti-pattern to avoid

Do not write a *blog post about* a tool and expect it to rank for the tool query. `jpg to pdf free` returns eight working converters and zero articles. A 2,000-word article on "how to convert JPG to PDF" ranks for the *how-to* query, not the *tool* query — those are two different URLs serving two different intents.

---

## Two production gotchas found while building the first four tools

### 1. `wpautop` corrupts inline JS that builds block-level HTML

WordPress runs `wpautop` on `the_content` at **render time**. It injects `</p>` before and after any *block-level* tag it finds — **including tags inside a JavaScript string literal**. The stored content stays clean, so the database looks fine while the live page is broken.

Observed on `/tools/gpa-calculator/`: the source line

```js
tr.innerHTML='<td style="padding:4px">…
```

rendered as

```js
tr.innerHTML='</p>
<td style="padding:4px">…
```

— an unterminated string literal, so the whole tool silently failed.

**Block-level tags that trigger it:** `table thead tfoot caption col colgroup tbody tr td th div dl dd dt ul ol li pre form blockquote address style p h1–h6 hr fieldset legend section article aside hgroup header footer nav figure figcaption details menu summary`

**Safe inside JS strings:** `span strong em b i a label select option input br img button`

**Rule: never build block-level HTML from a string inside inline JS.** Use `document.createElement` and `appendChild`. This is what the fixed GPA calculator does — see `msel()` / `cel()` / `mk()` in page ID 11.

A `<p>` wrapper placed *around* the whole `<script>` tag is harmless; only injection *inside* the string breaks it.

### 2. The host WAF blocks large script-bearing writes

Hostinger's firewall returned `403 Forbidden` on a full-page `PUT` carrying a rewritten `<script>` block, while the identical smaller writes passed. The block is on request *content*, and it is intermittent — the original `POST` that created the same page succeeded.

**Workflow that works:**
- Create the page once with `POST /wp/v2/pages`.
- Make every subsequent change with `POST /wpvibe/v1/content/edit` (`old_content` / `new_content` patches). Small payloads pass reliably and the content never round-trips.
- Get exact bytes to match with
  `wp db query "SELECT SUBSTRING(post_content, LOCATE('anchor', post_content), 1200) FROM {prefix}posts WHERE ID=N"`.
- A blocked write may or may not have landed — **always read back before retrying.**

Note the stored JS contains literal `\"` sequences (valid but redundant escaping inside single-quoted JS strings). Account for that when writing `old_content` matches.

### 3. Rate limiting
The host throttles WPVibe requests and returns `429` under sustained calls. Pace bulk publishing; do not fire more than a few writes back to back.

---

## Content depth standard (added after the first pass shipped too thin)

The first version of these four pages ran 600–700 words of generic prose. That is not competitive. A tool page beats an incumbent on **two axes at once** — tool capability and reference value — and the second is where a small site can actually win, because Adobe and Indeed do not bother.

### The rule

> Every tool page must contain at least one **reference table a professional would bookmark**, and at least one section that resolves a question the top-ranking pages leave unanswered.

Word count is an output, not a target. The four rebuilt pages landed at 1,100–1,300 words because that is what the tables and the edge cases needed.

### The five depth sections that work for a tool page

| Section | What it contains | Why it earns the ranking |
|---|---|---|
| **1. Capability/spec table** | The hard numbers governing the format: capacity limits, resolution requirements, unit conversions | This is the query behind the query. People searching for a converter also need to know what size to export |
| **2. Decision table** | Which setting to pick for which real situation | Converts a tool into advice; captures long-tail modifier queries directly |
| **3. Edge-case table** | Where the naive implementation is wrong, with worked examples | Pure information gain. Competitors describe the happy path only |
| **4. Troubleshooting table** | Symptom → cause → fix | Captures "why is X not working" searches, which are high-volume and almost unserved |
| **5. Platform/compatibility matrix** | Browser, OS or institution differences | Highly specific, near-zero competition, genuinely useful |

### What was actually added, as a worked reference

| Page | Reference table | Information-gain section |
|---|---|---|
| `/tools/qr-code-generator/` | ISO/IEC 18004 capacity by error-correction level; scan-distance → printed-size → pixels | The WiFi QR string format, its escaping rules, and why iOS and Android behave differently |
| `/tools/jpg-to-pdf/` | Pixel dimensions for A4/Letter/A5/A3/4×6 at 150, 300, 600 dpi | Why a 12 MP phone photo clears 300 dpi A4 but a 150 dpi scan cannot; HEIC decode matrix |
| `/tools/gpa-calculator/` | Full letter→point table; five weighting schemes compared | How UC, NCAA and the Common App each recalculate the number — the transcript GPA is often not the one used |
| `/tools/age-calculator/` | Month-end arithmetic edge cases with worked results | Why two calculators disagree by a day, and the leap-day convention that decides eligibility |

### Sourcing rule

Every number in a reference table must be verifiable. The QR capacities come from ISO/IEC 18004; the UC and NCAA rules were checked against current published requirements. **Do not estimate a spec figure and present it as fact** — either verify it or state the range and say it varies. The dpi tables are arithmetic and can be derived.

### What depth is NOT

- Not restating the tool's UI in prose
- Not "In today's digital world…" preamble
- Not an FAQ padded to ten questions with three duplicates
- Not a history of the file format nobody asked for

If a section would not survive the question *"would a competent user actually use this?"*, cut it.
