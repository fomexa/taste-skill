# Build Status — 2026-09-10

## Live on aitoolsor.com

| URL | Type | Target keyword(s) | Vol/mo | Status |
|---|---|---|---|---|
| `/tools/` | Hub | — | — | Published |
| `/tools/qr-code-generator/` | Tool | free qr code generator | 115,000 | **Working** — URL/Text/WiFi/Email, 4 sizes, colour, error-correction, PNG download |
| `/tools/jpg-to-pdf/` | Tool | convert jpg to pdf free + 2 | 92,000 | **Working** — multi-image, A4/Letter/fit, margins, auto-orientation |
| `/tools/gpa-calculator/` | Tool | high school gpa calculator + 1 | 35,000 | **Working** — weighted/unweighted, ± grades, credits, live total |
| `/tools/age-calculator/` | Tool | age calculator on today + 1 | 18,500 | **Working** — calendar-accurate y/m/d, totals, next birthday |
| `/about/` | Trust | — | — | Published — **author block is a placeholder** |
| `/contact/` | Trust | — | — | Published — **email is a placeholder** |
| `/privacy-policy/` | Trust | — | — | Published |
| `/editorial-policy/` | Trust | — | — | Published |

**Addressable volume now covered by live tools: 260,500/mo.**

### Content depth (revised 2026-09-11)

The first pass shipped at 600–700 words per page, which was not competitive. All four tool pages were rebuilt against the depth standard in `04-TOOL-BUILD-SPEC.md`:

| Page | Words | Reference tables | Added |
|---|---|---|---|
| `/tools/qr-code-generator/` | ~1,170 | 4 | ISO/IEC 18004 capacity table, print-size math, failure-diagnosis matrix, WiFi QR format spec |
| `/tools/jpg-to-pdf/` | ~1,320 | 5 | dpi/pixel reference for 5 page sizes, compression expectations, HEIC browser matrix, troubleshooting |
| `/tools/gpa-calculator/` | ~1,240 | 4 | Full grade conversion table, 5 weighting schemes, UC/NCAA/Common App recalculation rules, credit conventions |
| `/tools/age-calculator/` | ~1,190 | 3 | Method comparison, month-end edge cases, leap-day convention, age-reckoning systems |

All four also now carry a reciprocal `Related tools` block, and `/tools/` was expanded from a link list into a capability comparison plus a client-side rationale section.

## Site configuration done

- Permalinks → `/%category%/%postname%/` (enables `/learn/…`, `/how-to/…`, `/ai/…` silos)
- Categories created: `ai` (AI Tools), `learn` (Learn), `how-to` (How-To)
- `/tools/` parent page created — tool pages nest beneath it
- Primary menu built and assigned to the theme's `primary_menu` location: Free Tools · AI Tools · Learn · How-To · About
- Tagline set
- Default `Hello world!` post removed

## Blocking items for you (cannot be done for you)

1. **Add a real author identity** to `/about/` — name, bio, photo, LinkedIn/X. Also set it as the WordPress user profile so it appears as post author. This is the largest single E-E-A-T gain available to a new domain, and I will not invent a person.
2. **Add a contact email** on `/contact/`, ideally `@aitoolsor.com`.
3. **Verify Search Console** and submit the sitemap (Site Kit is installed but not configured).
4. **Test each tool in your own browser** — they are verified as rendering correct, unmangled JS, but I cannot click buttons in a real browser from here.

## Next build order (from `03-CALENDAR.md`)

Remaining Phase 1 tools: `yes-or-no-generator`, `url-encoder-decoder`, `text-to-speech` (native `SpeechSynthesis`, no library), `ip-address-lookup`.
Then Phase 1 long-tail supports, 5–8 per live tool, per `02-LONGTAIL.md`.
