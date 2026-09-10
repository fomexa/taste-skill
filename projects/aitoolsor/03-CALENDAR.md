# 12-Month Execution Calendar

Cadence assumption: **8 published URLs/week** (2 tools + 6 articles). Adjust proportionally if capacity differs — the ordering matters more than the rate.

## Phase 0 — Foundation (Month 0–1)
Goal: crawlable, trustworthy skeleton. Traffic expectation: **0–200/mo**.

- [x] Permalinks → `/%category%/%postname%/`
- [x] Silos created: `ai`, `learn`, `how-to` categories + `/tools/` parent page
- [x] Tagline set, `Hello world!` removed
- [ ] Trust pages live: About (named author + credentials), Contact, Privacy, Terms, Editorial Policy
- [ ] **P1 tools (10):** qr-code-generator, jpg-to-pdf, gpa-calculator, age-calculator, yes-or-no-generator, url-encoder-decoder, text-to-speech, ip-address-lookup
- [ ] Header nav: Tools / AI Tools / Learn / How-To
- [ ] Google Search Console + sitemap submitted (Site Kit already installed)
- [ ] `llms.txt` at root listing every tool URL

**Do not** chase links yet. Nothing to link to.

## Phase 1 — Long tail (Month 2–4)
Goal: first impressions and the reciprocal link structure. Traffic: **300–1,500/mo**.

- [ ] P2 tools (14): pdf-editor, citation-generator, decimal-to-fraction, hourly-to-salary, time-card, meters-to-feet, epub-to-pdf, zip-code-lookup
- [ ] 40 long-tail supports from `02-LONGTAIL.md`, 5–8 per P1 tool
- [ ] Every support links **up** to its pillar tool; every pillar links **down** to its supports
- [ ] `WebApplication` + `FAQPage` schema on all tool pages
- [ ] GSC review at month 3: any query with impressions and no ranking URL becomes the next article

## Phase 2 — Mid tail + first links (Month 5–7)
Goal: break into top 20 on mid-tail. Traffic: **2,000–4,500/mo**.

- [ ] P3 tools (10): income-tax, savings, va-rating, ap-score, overtime-tax, youtube-to-mp4, can-my-pc-run-it
- [ ] Article count to 80
- [ ] **Link acquisition starts — target 15–25 referring domains:**
  - Tool submissions: AlternativeTo, Product Hunt, Slant, SaaSHub, Toolify, There's An AI For That
  - Subreddit-appropriate shares where the tool genuinely answers a recurring question (r/pdf, r/students for GPA, r/QRcode)
  - "Free alternative to X" comparison pages — these attract links on their own
  - HARO/Featured for the named author
- [ ] Refresh the 10 P1 tools: add whatever the GSC queries reveal is missing

## Phase 3 — Head terms (Month 8–10)
Goal: pillars move to page 1. Traffic: **5,000–8,000/mo**.

- [ ] P4 tools + translation hub
- [ ] Article count to 120
- [ ] **30–60 referring domains cumulative**
- [ ] Content pillars published: what-is-an-algorithm, neural-network, vector-vs-raster (332K combined volume — these are the AI-Overview citation plays)
- [ ] Internal-link audit: every tool ≤2 clicks from the homepage

## Phase 4 — Consolidation (Month 11–12)
Goal: **9,000–13,000/mo**.

- [ ] 40 tools total
- [ ] Refresh every page with impressions but position >15
- [ ] Consolidate any cannibalising pairs into one URL with 301s
- [ ] Add the `$X an hour is how much a year` set (one page per wage value) — cheap, high-volume, near-zero competition

---

## Monthly review — 4 questions

1. Which URLs have impressions but position >15? → refresh, do not write new.
2. Which GSC queries have impressions and **no** matching URL? → that is next month's brief.
3. Did referring domains grow? If flat two months running, the plan stalls in Phase 2 regardless of publishing volume.
4. Any two URLs ranking for the same query? → consolidate immediately.

## Kill criteria — when to change course

- **Month 4, under 200 clicks/mo:** indexation or quality problem, not a volume problem. Audit before publishing more.
- **Month 7, under 1,500 clicks/mo:** tool pages are not competitive. Rebuild the top 5 tools to beat the current #1 on features, not on word count.
- **Month 9, under 20 referring domains:** the head terms will not come. Shift budget from content to outreach and digital PR.
