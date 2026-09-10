# aitoolsor.com — Path to 10K Ahrefs Organic Traffic

**Prepared:** 2026-09-10
**Source data:** `google_us_allkeywords_20260910_182310.csv` (2,500 keywords, US)
**Site state at kickoff:** WordPress 7.1, Blogsy theme, Hostinger. 1 post ("Hello world!"), 1 draft page, 0 categories, 0 tagline. Domain effectively 2 days old.

---

## 1. Honest diagnosis of the keyword file

The uploaded file is **not an AI-tools keyword set.** It is a generic Ahrefs opportunity sweep of all of Google US, filtered to roughly `Volume >= 7,700` and `KD <= 1`. What it actually contains:

| Metric | Value |
|---|---|
| Keywords | 2,500 |
| Total monthly volume | 48,657,400 |
| KD 0 | 2,351 (94%) |
| Informational intent | 2,308 (92%) |
| **Has AI Overview in SERP** | **1,465 (59%)** |
| Genuinely AI-tool related | **2** |

Topical distribution:

| Theme | Keywords | % |
|---|---|---|
| Health / Medical | 815 | 32.6% |
| Unclassified | 561 | 22.4% |
| Tech / Software / Internet | 238 | 9.5% |
| Entertainment / Media | 237 | 9.5% |
| Reference / Education | 196 | 7.8% |
| Home / DIY / Auto | 164 | 6.6% |
| Pets / Animals | 126 | 5.0% |
| Beliefs / Lifestyle | 65 | 2.6% |
| Food / Diet | 55 | 2.2% |
| Finance / Legal / Business | 43 | 1.7% |

**Three problems with using this file as given:**

1. **Off-brand.** A domain called *aitoolsor.com* publishing "333 angel number meaning", "does medicare cover hearing aids" and "what does mouse poop look like" builds zero topical authority. Google's site-level quality and topical-relevance signals treat that shape as a content farm. This is the single fastest way to get a new domain permanently capped.
2. **32.6% is YMYL health.** Dental, medication, hypertension, cancer, OBGYN. A two-day-old anonymous domain has effectively no path into those SERPs — this is exactly what Google's quality raters screen for.
3. **KD 0 is a backlink metric, not a "new site can win" metric.** It measures referring domains to *currently ranking pages*, not domain-level competition. Verified live:
   - `free qr code generator` (115K vol, KD 0) → SERP owned by QRCode Monkey, **Adobe Express, Canva**, qr-code-generator.com, Flowcode.
   - `hourly to salary calculator` (29K vol, KD 0) → SERP owned by **Indeed, ADP, SoFi**, Omni Calculator, calculator.net.

   These are not winnable in month 3. They are winnable in month 12–24 *with the right page type*.

**Fourth gap:** the file was filtered at `Volume >= 7,700`, which means **all long-tail was excluded.** A new domain's first 12 months of traffic comes almost entirely from long tail. The file therefore contains the destination but none of the on-ramp.

---

## 2. What the file *is* good for

Filtering the 2,500 keywords for brand coherence (AI, online tools, tech reference; excluding local, YMYL health, entertainment, slang, adult) leaves **53 usable keywords** — 2.1% of the file — but they are high quality:

| Cluster | Keywords | Volume/mo | Page type |
|---|---|---|---|
| C1 Document & image converters | 6 | 127,300 | **Tool** |
| C2 Generators | 5 | 181,000 | **Tool** |
| C3 Calculators | 14 | 219,500 | **Tool** |
| C4 AI tools | 3 | 39,000 | **Tool + review** |
| C5 Translation | 6 | 134,000 | **Tool** |
| C6 Tech utilities | 4 | 34,800 | **Tool** |
| C7 AI / CS explainers | 4 | 332,700 | Content |
| C8 Software how-to | 11 | 195,700 | Content |
| **Total** | **53** | **1,264,000** | |

**The decisive insight: 38 of the 53 are tool-intent queries, not article queries.** Someone searching "jpg to pdf free" wants a converter, not a blog post about converters. Google knows this — every top result is a working tool. A blog post cannot rank for these at any authority level.

So the winning strategy is not a content plan. It is a **tool plan with content support** — which is also exactly what the domain name promises.

---

## 3. Traffic model

CTR curve used: #1 27%, #2 15%, #3 11%, #4 8%, #5 6%, #6 4.5%, #7 3.5%, #8 3%, #9 2.5%, #10 2.2%.

Against the 53-keyword core (1,264,000 vol/mo):

| Scenario | Assumption | Visits/mo |
|---|---|---|
| Pessimistic | 25% of keywords rank, avg position #8 | **9,480** |
| Base | 40% rank, avg position #6 | **22,752** |
| Good | 55% rank, avg position #5 | **41,712** |

**The 10,000 target is met even in the pessimistic case.** Keyword supply is not the constraint. The constraints are (a) page type — tools, not posts, and (b) domain authority.

### Realistic 12-month ramp

| Phase | Months | Output | Expected Ahrefs traffic |
|---|---|---|---|
| 0 — Foundation | 0–1 | Architecture, trust pages, 5 tools, 10 articles | 0–200 |
| 1 — Long tail | 2–4 | 12 tools, 40 long-tail articles | 300–1,500 |
| 2 — Mid tail | 5–7 | 25 tools total, 80 articles total, first links | 2,000–4,500 |
| 3 — Head terms | 8–10 | 35 tools, 120 articles, 30+ referring domains | 5,000–8,000 |
| 4 — Consolidation | 11–12 | Refresh, internal-link tightening, 40 tools | **9,000–13,000** |

**Hard prerequisites — the plan fails without these:**
- **30–60 referring domains by month 9.** Non-negotiable on a new domain. Free tools are the most linkable asset there is; this is a second reason to build tools rather than posts.
- **Long-tail keyword expansion.** The file supplies none. Needs a fresh Ahrefs/GSC pull per cluster (see `02-LONGTAIL.md`).
- **Real tools, client-side.** Must work without login, without upload where possible (in-browser JS), fast.
- **Named author + trust pages.** E-E-A-T floor for a new domain.

### Why 59% AI Overview presence changes page-type choice
For informational queries, an AI Overview absorbs the click — those keywords are worth less than their volume suggests. **Tool queries are AI-Overview-resistant**: an AI answer cannot convert a JPG for you. This is the third independent reason the plan is weighted to tools.

---

## 4. Site architecture

```
aitoolsor.com/
├── /tools/                       ← traffic engine, real working tools
│   ├── /tools/jpg-to-pdf/
│   ├── /tools/pdf-editor/
│   ├── /tools/qr-code-generator/
│   ├── /tools/age-calculator/
│   ├── /tools/gpa-calculator/
│   ├── /tools/hourly-to-salary-calculator/
│   ├── /tools/time-card-calculator/
│   ├── /tools/text-to-speech/
│   └── … (40 by month 12)
├── /ai/                          ← brand core: AI tool reviews & roundups
│   ├── /ai/ai-image-generator-no-restrictions/
│   └── /ai/ai-resume-builder-free/
├── /learn/                       ← explainers, AI Overview citation targets
│   ├── /learn/what-is-an-algorithm/
│   ├── /learn/what-is-a-neural-network/
│   └── /learn/vector-vs-raster/
├── /how-to/                      ← software how-to
└── trust: /about/ /contact/ /privacy-policy/ /terms/ /editorial-policy/
```

**One intent = one URL.** Duplicate-intent pairs in the file must be consolidated, not written twice:
- `jpg to pdf free` + `convert jpg to pdf free` + `image to pdf converter` → **one** tool page
- `high school gpa calculator` + `gpa calculator high school` → **one** tool page
- `age calculator on today` + `age calculator of upsc` → **one** tool page
- `what does fafo mean` + `what is fafo mean` → one page (if kept at all)

---

## 5. What I am explicitly NOT doing, and why

- **Not using 2,447 of the 2,500 keywords.** Off-brand, YMYL, or local. Using them would trade a real asset for short-term pageviews.
- **Not writing blog posts for tool queries.** They cannot rank.
- **Not targeting head terms in months 1–6.** Adobe and Indeed own them. Long tail first, head terms once authority exists.
- **Not promising 10K by any date without links.** Content alone will not clear it.
