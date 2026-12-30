# Construction News Agent (Singapore) — Daily Scheduled Digest

> Status: **Live since 2026-09-06.** This file is the design reference the
> daily routine reads each run. As of 2026-10-17 it matches the routine's
> live prompt; when either changes, update the other (see Routine management).

## How it runs

- **Cloud routine** `construction-news-agent` (created via the `schedule`
  skill), daily **07:00 SGT (23:00 UTC prev. day)**, on public repo
  [Keanlim86/construction-news-agent](https://github.com/Keanlim86/construction-news-agent).
  Each fire clones the repo fresh, works, commits back, publishes the
  dashboard. No local persistence, no `SKILL.md`: the routine's instructions
  live in its own prompt (edit via the `schedule` skill or
  claude.ai/code/routines).
- **Routine config**: a cloud session can *read* the live prompt via the
  Claude_Code_Remote tools (`list_triggers`/`get_trigger`), but cannot edit
  it: `update_trigger` only works on routines an agent created, and this one
  was made in the UI. Trigger id `trig_01XiwXHr6pxUX42vwhZZ3Qm4`, model
  `claude-sonnet-5`, cron `0 23 * * *` UTC. **`ROUTINE_PROMPT.md` is the
  source of truth for the prompt**: edit it, then the user pastes it whole at
  claude.ai/code/routines (never a partial paste — one once dropped the rest of
  the prompt, 2026-09-21). Keep exact command syntax in `scripts/`, not in the
  prompt: an earlier UI paste stripped `_` and `*` from commands (see Source
  quirks). (`CronCreate`/`CronList` are an unrelated session-only scheduler.)
- **Repo files**: `news_store.json` (active store, 90 days, drives the
  dashboard), `news_archive.json` (append-only history), `dashboard.html`,
  `archive.html`, `backups/news_store_<YYYYMMDD_HHMMSS>.json`, `README.md`
  (human doc), `Link.txt` (dashboard URL), `ROUTINE_PROMPT.md`, and
  `scripts/`: `fetch_sources.py` (Step 1 feeds), `update_store.py` (Step 4),
  `render_dashboard.py` + `dashboard_template.html` (Step 5). The scripts
  exist to cut tokens: raw feeds, the store and the dashboard HTML never enter
  the run's conversation.
- **Published pages**:
  - Dashboard: https://claude.ai/code/artifact/092b0df4-41bf-4f2f-9b53-6983fe8902d1
    (`.../artifact/28fUQ9iv...` is a short alias of the same artifact, not a
    duplicate). Sharing: "Anyone with the link".
  - Archive: [Blueprint Brief Archive](https://claude.ai/artifact/5wVjEVJvDELacJ3DH1NUt5).
    **Manual to-do**: created private by default — the user must change its
    sharing via the page's Share menu or the dashboard's Archive button
    won't work for others.
- **Repo file is source of truth** if `dashboard.html` in the repo and the
  live artifact disagree. If someone publishes to the artifact directly
  (out of band), read the live HTML and sync it into the repo verbatim —
  this silently diverged once (2026-09-21 controls-bar).

## The 10 categories (priority order resolves ambiguity within 1–9)

Categories 1–9 are Singapore construction/built-environment news. Category
10 sits outside that order and is only reached after an article fails the
Singapore test.

1. **Accidents/Workplace Safety** — any injury/death/safety incident always wins.
2. **Legal & Disputes/Arbitration** — lawsuits, arbitration, contract disputes.
3. **Policy/Regulatory** — new laws, BCA/MOM/URA/HDB rules, codes of practice, licensing.
4. **Project Awards/Tenders** — tender wins, contract awards, groundbreakings/completions as milestones.
5. **Sustainability/Green Building** — Green Mark, carbon/net-zero, sustainable materials, when that IS the story.
6. **Manpower/Labour** — workforce policy, worker quotas, training, shortages, worker housing supply (not a specific incident).
7. **New Technology/Innovation** — BIM, robotics, prefab/DfMA, AI, worksite tech trials, when the innovation is the story.
8. **Public Feedback/Community** — resident objections, consultations, community impact; also backlash over clearing forest/green sites (distinct from 5, which is a building's own green credentials).
9. **Media Features/Company News** — default: profiles, exec moves, PR, earnings, awards/rankings.
10. **International/Regional News** — major global/regional construction, property-development or real-estate-finance stories with no direct SG link (developer insolvency, private-credit exposure, major cross-border award, regional regulatory shift). Mainly via Bloomberg; high bar, not a catch-all.

Anything neither SG-relevant nor clearing category 10's bar is discarded, not force-fit.

## Data schemas

`news_store.json`:
```json
{
  "schema_version": 1,
  "last_run": "2026-08-18T07:00:00+08:00",
  "articles": [{
    "url": "https://www.straitstimes.com/singapore/...",
    "title": "BCA awards $200m tender for Tuas mega hospital",
    "source": "The Straits Times",
    "category": "Project Awards/Tenders",
    "summary": "BCA has awarded a $200m construction tender for a new hospital in Tuas, with completion slated for 2029.",
    "date_published": "2026-08-17",
    "date_found": "2026-08-18",
    "is_new_today": true
  }]
}
```
- `url` is the dedup key, normalized (strip tracking params/fragment/trailing
  slash, lowercase scheme+host). Dedup is **strictly URL-based**: one outlet's
  URL may represent an event (by design), but a *different* URL for the same
  event — especially a primary source adding new facts — is not a duplicate.
- `is_new_today` is recomputed every run (`date_found == today`); drives NEW badges.
- `date_published` falls back to `date_found` only if genuinely unavailable.

`news_archive.json` (append-only; created as `{"schema_version": 1, "articles": []}`
if missing): same article shape minus `is_new_today`, plus `archived_on`
(date it crossed 90 days). Nothing removes entries or reads them back into
the store; it feeds only `archive.html`.

## Daily routine logic

**Step 0 — Load state**: handled inside the scripts. `update_store.py`
restores a corrupt store from the latest readable `backups/` file (and exits
non-zero if none; the run then notifies and stops), treats a missing store as
a first run, and dedups on normalized URLs.

**Step 1 — Gather candidates**. Window: last 24–48h normally; 7 days on first
run. "Wide window" below = 7–14 days on any run (lower-frequency sources).
Skip any unreachable/paywalled source and continue.

- **Search list lives in `scripts/searches.txt`** (printed by `python3
  scripts/fetch_sources.py searches`; the routine prompt just says to run each
  line, which keeps the prompt short). The bullets below are the design
  rationale; when adding a query or watchlist name, edit `searches.txt` (and
  `fetch_sources.py` WATCHLIST/KEYWORDS, README.md), not the prompt.
- **Source searches (WebSearch)**: `site:straitstimes.com`, `site:businesstimes.com.sg`,
  CNA construction/property, BCA/HDB/URA press releases,
  `site:constructionplusasia.com`.
- **Changi Airport Group newsroom (wide)**:
  changiairport.com/en/corporate/our-media-hub/newsroom.html — `site:` search
  indexes it poorly; cross-check with trade press (Passenger Terminal Today,
  Future Travel Experience).
- **Feeds and listings: `python3 scripts/fetch_sources.py`** (14-day
  window) fetches Straits Times RSS, Business Times RSS, the ST MND tag page,
  the LTA newsroom listing (News Releases only, not Media Replies — user's
  choice 2026-09-30), MND speeches + press releases, and the MOM (Ministry of
  Manpower) press-releases listing (added 2026-10-17 after an MOM enforcement
  release — 8 charged over phantom-worker/CPF fraud at several construction
  firms — was missed on 2026-10-17's run; see Backfill log). It drops known
  URLs (store + archive), applies a loose keyword filter and LTA's
  fare/ERP/COE/bus/licensing exclusion, and prints one line per candidate with
  the publisher's date. `fetch_sources.py text URL` returns an article's plain
  text (straitstimes.com, mnd.gov.sg via its API, mom.gov.sg, LTA, others).
  Internals worth knowing when maintaining it:
  - MND (mnd.gov.sg is a client-rendered Next.js app) is read through its
    Directus API `https://www.mnd.gov.sg/api/articles`. Filters **must** use
    Directus operators: `filter[_and][0][status][_eq]=published`,
    `filter[_and][1][article_type][_eq]=<TYPE>` (speeches
    `e45b3aaf-3de0-4c98-922a-d5ad73ab5c0b`, press releases
    `bcb1e98c-5a6c-4f76-a93a-6c263b9aecda`), `sort=-article_date_time`; full
    text via `filter[_and][1][url][_eq]=<slug>` + `fields=*,title.*` (HTML
    in `content`). Always fetch full text for relevant MND titles even if a
    same-event story from another outlet is stored; add the MND URL as its own
    entry only if it adds material specifics.
  - LTA's newsroom.html is one ~1.1MB static page with every item since 2020;
    each `<li class="item">` has the title link, `news-paragraph` summary and a
    hidden `<span class="date">YYYY-MM-DD</span>`. If LTA is unreachable,
    fall back to WebSearch `site:lta.gov.sg newsroom "awards" OR contract OR
    tender OR construction` (reachability varies by environment; if blocked,
    allow `www.lta.gov.sg` in the environment's network settings).
  - ST MND tag page dates come from the embedded page data
    (`"title","/path","updatedDate","publishedDate"`).
  - MOM's press-releases listing (mom.gov.sg) is plain server-rendered HTML,
    7 items per page, `?page=N` for more; each `<article>` block has an
    `<h3 class="item-title"><a>` title/link and a `<time datetime="YYYY-M-D">`.
    Like MND, MOM items are auto-included (changed 2026-11-19: titles such as
    "Seven Individuals and a Company Charged for False Declarations in Work Pass
    Applications" were being dropped by the keyword filter though the cases
    involve construction firms). Only `MOM_SKIP` titles (labour-market stats,
    wage council, etc.) are dropped; expect some non-construction items and
    judge each on its merits, fetching the text to check for construction firms/workers.
    Individual press-release pages are static HTML (unlike MND's
    client-rendered site), so the generic paragraph-extraction fallback in
    `fetch_sources.py text URL` handles them without special-casing.
  - **BCA newsroom RSS** (`www1.bca.gov.sg/resources/newsroom/rss.xml`, 200
    items, publisher dates) and **Shimizu's English "News & Information"
    listing** (`shimz.co.jp/en/information/`, server-rendered, "Latest News"
    tab: `<div class="date">Month D, YYYY</div>` + `<div class="text"><a>`)
    added 2026-11-20 after the Shimizu Singapore co-creation centre release
    (19 Nov) was missed: it sat under `/en/information/others/`, not the
    news-release path, and the watchlist WebSearch still returned only old
    evergreen pages the next day. Both skip the keyword filter (auto-included
    like MND/MOM); the model applies the SG test. Expect Shimizu non-SG items
    (aerospace, Japan/Philippines projects) and discard them unless they are
    construction-tech news under the Shimizu rule or clear cat. 10. Kajima's
    English news list is JS-rendered (empty server HTML), so Kajima stays
    search-only.
  - **UOL Group press releases** (`uol.com.sg/investors-and-media/press-releases/`)
    added 2026-11-20 at the user's request. Server-rendered list:
    `<li class="boxes"><a href="...pdf"><h3>Month D, YYYY</h3><p>title</p>`,
    ~10 items in the current year. Behind Cloudflare: the bot UA gets 403, so
    `get()` sends a browser UA for hosts in `BROWSER_UA_HOSTS`. Each release is
    a PDF; `fetch_sources.py text URL` extracts PDFs (pdftotext, else pypdf).
    Auto-included; keep launches, GLS/land bids, earnings, project and
    sustainability news (usually cat. 9, 4 or 5) and discard arts-prize and
    hospitality items with no property/construction angle.
  - **CapitaLand newsroom** (`capitaland.com/en/about-capitaland/newsroom.html`)
    added 2026-11-20 at the user's request. The page renders its list
    client-side, so `fetch_sources.py` calls the endpoint the page's JS uses:
    `https://www.capitaland.com/api-v1/capitaland/newslisting.<selectors>.json`
    (selectors in `CAPITALAND_API`, copied from clientlib-site JS: listFrom
    tags, parentPages `.../news-releases/international`, preTags
    `capitaland:international-newsroom`, year `<last>-<this>`, newest first,
    limit 20). JSON `data[]` has `title`, `publishedDate` ("20 Nov 2026") and
    a `/content/capitaland/global/en/...` `url`, mapped to the public
    `https://www.capitaland.com/en/...` page (`text URL` reads it). If the
    endpoint breaks, re-derive the selectors from the page's JS
    (`let h="/api-v1/capitaland/newslisting"`). `CAPITALAND_SKIP` drops mall
    promotions, festive campaigns, Ascott, overseas-trust results, routine REIT
    "Business Updates" and credit ratings; the rest is auto-included. Keep SG
    development, launch/sales, land, AEI/redevelopment, sustainability and
    group-level company news; discard CSR and overseas-only items unless they
    clear cat. 10.
  - **Strata Titles Boards (STB) News & Judgments** (`stratatb.gov.sg/news-and-judgments/`)
    added 2026-12-14 after a Zaobao report on an STB ruling (two commercial-unit
    owners' 17-order application over residents parking in a commercial carpark
    and unapproved awnings, dismissed with $12,000 costs) was missed. Server-rendered
    (Isomer CMS): `<a href="URL"><p class="...md:w-[140px]">D Month YYYY</p>...
    <span class="line-clamp-3" title="TITLE">`. Judgments are Grounds of Decision
    PDFs on `isomer-user-content.by.gov.sg` (filenames can contain raw spaces/`&amp;`
    in the href — unescape then percent-encode before fetching); News items are
    board-administration notices (member appointments/retirements) on relative
    `/news-and-judgments/...` paths. `fetch_sources.py text URL` reads the PDFs
    like UOL's. Auto-included (titles are case names like "STB 36 of 2026 –
    Robinson Suites", never say "construction"); judge each on its merits against
    cat. 2 (MCST/strata disputes), skip pure board-administration notices.
    **Written grounds lag press coverage by weeks** (the carpark/awnings ruling
    was reported 12 Dec but as of 14 Dec the newest listed judgment was from
    16 Oct), so this source mainly catches rulings that never get media coverage;
    a `searches.txt` query (`Singapore Strata Titles Board OR MCST ruling OR
    dispute OR tribunal`) covers same-week press reports like Zaobao's, which
    isn't itself a direct source.
  - **8world** (Mediacorp, Chinese) added 2026-12-30 at the user's request
    after its 29 Dec IDA Technology BIMatrix 2.0 story was missed. Read through
    the Google News sitemap advertised in its robots.txt
    (`8world.com/google-news-sitemap/171`: title, publish time, URL; holds only
    about two days, enough for a daily run but a failed run can lose items).
    `/api/*` (including the RSS feed there) is disallowed by robots.txt, so
    don't use it. Only `/singapore/`, `/videos/` and `/finance/` paths are kept,
    filtered by the Chinese keywords in `RELEVANT_ZH`. `text URL` reads the
    articles. Store an **English title and summary**, source "8world"; skip a
    video clip that repeats an article.
- **Category seeds**: safety, sustainability, manpower, disputes, tenders, plus
  dedicated queries:
  - Tech: `Singapore construction robots OR robotics OR automation OR autonomous machinery OR BIM`
  - Policy: `Singapore URA OR BCA OR HDB OR MOM construction OR building policy OR guideline OR regulation review`
    (guideline reviews, e.g. URA GFA rules, often lack "construction").
  - Materials: `Singapore construction sand OR cement OR concrete OR steel OR rebar supply OR shortage OR price`
    (import ban → cat. 3; company operations → cat. 9; unless 1/2/4 applies).
  - Heat stress: `Singapore construction heat stress OR outdoor worker cooling OR heat-resilient wearable OR climate adaptation worksite`
    (MOM's mandatory heat stress framework starts Dec 2026). Won't catch a
    single buried mention in an unrelated headline — accepted tradeoff.
- Energy (added 2026-10-24, after an ST biomethane pilot story, Gan Kim Yong,
  was flagged): `Singapore energy OR electricity OR gas OR biomethane OR carbon tax OR building energy standard construction OR cement OR steel OR building OR Green Mark`.
  High bar: keep only stories with an explicit construction/materials/building
  angle (energy cost to cement/steel, carbon rules, building energy standards,
  power/gas infrastructure projects); route to cat. 5, 3 or 4. Pure national
  energy-supply news with no such angle is discarded. `fetch_sources.py`
  keyword filter gained energy/electricity/biomethane/solar/natural gas/carbon tax.
- **Bloomberg (cat. 10)**: e.g. `site:bloomberg.com construction OR property developer insolvency Asia`.
- **Data centres (wide)**: `data centre Singapore construction OR safety OR tender OR community`
  (routes to 1/4/7/8/9) and `data centre Asia safety OR regulatory OR community reaction` (cat. 10).
- **Purpose-built dormitories (wide)**:
  `Singapore purpose-built dormitory OR "worker dormitory" tender OR site OR construction`
  → usually cat. 6; an awarded/closed land tender → cat. 4.
- **Semiconductor/pharma/high-tech plants (wide)**:
  `Singapore semiconductor fab OR wafer fab OR chip plant OR pharmaceutical plant OR biomanufacturing facility groundbreaking OR opening OR construction`
  — often reported as tech/business news on GlobeNewswire/SEMI/EDB.
- **Company/entity watchlist (wide)** — one search per name, as the user
  specified (grouping into OR queries was considered for cost and declined).
  "Named companies/agencies worth a per-name pass", not strictly SGX-listed:
  Wee Hur, BRC Asia, Lian Beng, Koh Brothers, Hock Lian Seng, CSC Holdings,
  Chip Eng Seng, UOL Group, CapitaLand, City Developments, Tiong Seng, BBR,
  Hwa Seng, Kajima, Shimizu, JTC, Kok Tong Construction, KTC Engineering,
  The GEAR by Kajima, Pan-United Corporation, Continental Steel, HSC Pipeline Engineering,
  DLM, DLE M&E.
  - Kok Tong Construction Pte Ltd and **KTC Civil Engineering & Construction
    Pte Ltd** are separate sister companies (KTC Group, 27 Pandan Crescent) —
    separate queries, attribute hits to the correct one.
  - The GEAR by Kajima (Global Engineering, Architecture & Real Estate;
    Changi Business Park, opened 16 Aug 2023) is Kajima's Asia HQ and
    tech co-creation hub (houses KaTRIS) — not a separate company, but
    coverage often names only "The GEAR".
  - Shimizu Corporation: major Japanese general contractor with a long-running
    Singapore office/subsidiary; Singapore is reportedly its largest foreign
    market (~30-40% of overseas revenue) via projects like Thomson Line MRT
    tunnels, Marina Bay Financial Centre and Changi Airport work. Treated like
    Kajima — its SG-relevant news (including global company/tech news, since
    the SG office makes the company itself SG-relevant) fits whichever of
    categories 1-9 the story matches, not a fixed category. Added 2026-10-16
    after a Shimizu/Noble Machines (humanoid construction-robot startup)
    investment release with no explicit SG mention; classified cat. 7 since
    the SG office presence was judged enough to clear the SG test and the
    story's content is squarely construction-robotics innovation.
  - HSC Pipeline Engineering (civil works; MD Shane Shi) and DLM (M&E
    contractor; MD Joseph Goh) added 2026-10-24 after both appeared in an ST
    skills-first hiring story (2026-10-19) that no query would catch.
  - DLE M&E Pte Ltd (formerly Double Lion Electrical; M&E specialist
    contractor, founded 1975) added 2026-10-24 at the user's request as a
    company related to DLM. Both formerly had "Double" names, but a group
    link is unconfirmed; treat as separate companies, attribute hits correctly.
  - Pan-United (SGX: P52): SG's largest ready-mix concrete producer (~40%
    share), only carbon-mineralised concrete provider. Continental Steel:
    major SEA steel supplier (SG rebar/steel fibre).
  - Keep this list in sync with README.md and `ROUTINE_PROMPT.md`.

**Step 2 — Filter**: discard non-SG stories that don't clear cat. 10's bar.
Confirm survivors via `fetch_sources.py text URL` or WebFetch. Paywall fallback: a clear, specific
search snippet plus a cross-check against one freely-accessible outlet with
the same facts. Verify dates — WebSearch can resurface old stories as
"recent" (see Source quirks).

**Step 3 — Classify & summarize**: one category per article via the rubric;
factual 1–2 sentence summary, no editorializing. Written as a JSON list to
`new_articles.json` (fields: url, title, source, category, summary,
date_published) for Step 4.

**Step 4 — Update store** (`python3 scripts/update_store.py new_articles.json`,
or `--none`): append new entries (`date_found` = today,
`is_new_today` = true); set all others false; move any entry with
`date_found` > 90 days old into `news_archive.json` with `archived_on` = today
(never delete without archiving); back up `news_store.json` to `backups/`;
write the store with new `last_run`. The script also refuses unknown
categories and never archives the same URL twice. Its one-line JSON summary
gives the counts for the notification.

**Step 5 — Regenerate & publish** (`python3 scripts/render_dashboard.py`):
fills `scripts/dashboard_template.html` from the full store (stats, last-run
time, legend, one section per category, newest `date_published` first, NEW
badges, counts; empty categories get an `.empty-panel`). Never edit
`dashboard.html` by hand; make design changes in the template (Blueprint Brief
tokens: Fraunces / IBM Plex Sans / IBM Plex Mono, blueprint-grid background).
Verified 2026-09-30 to reproduce the live dashboard byte for byte. Publish: Artifact `read` the stable dashboard
URL, then `publish` `dashboard.html` with `url` set to it (same title "Blueprint
Brief", omit the icon) so it updates in place.
**The template's chrome — keep it intact when editing the template:**
- **Search bar** + `applyFilter()`: a card must match the keyword query, the
  today-only state, *and* the selected date.
- **`.controls-bar`**: `#todayToggle` pill (shows only `is-new` cards);
  `#datePicker`/`#dateSelect` dropdown populated from cards' `.date` text,
  newest first, formatted `DD/MM/YY`; a `#clearFilters` `.ctrl-btn` ("Clear
  filters", added 2026-11-20) right of the dropdown that resets the search,
  Today only and the date in one click, disabled whenever no filter is
  active; an **Archive** `.ctrl-btn` (filing-box
  icon, `target="_blank"`) linking to the archive page URL above.
- **Collapse**: `buildCollapse()` IIFE per `.cards` block moves `is-new`
  cards to the top (relative order kept) and caps visible cards at
  `VISIBLE_TOTAL = 2` (visible old = `max(0, 2 - newCount)`); remaining old
  cards go in a hidden `.cards-extra` revealed by a `.more-toggle` ("Show N
  more" + rotating chevron, right-aligned via `justify-content:flex-end`,
  `2px dashed var(--green)` top border, no other button chrome).
  `syncCollapse(filtersActive)` force-expands a group while any filter is
  active and restores its prior state when cleared.
- Generated markup must keep: one `.cards` container per category of sibling
  `article.card` elements, `is-new` on today's finds.
- **`archive.html` is never regenerated.** It fetches `news_archive.json`
  client-side via a relative URL (the artifact CSP blocks external hosts,
  incl. GitHub raw) and renders legend, stats, search, `.archived` pills
  (showing `archived_on`), empty and load-error states from it; no NEW badges
  or collapse. Only on runs where Step 4 archived something: Artifact
  `publish` with `url` = the archive page URL,
  `files: {"news_archive.json": "news_archive.json"}`, **and** `file_path`
  set to the repo's own unmodified `archive.html` (verified 2026-12-17: the
  Artifact tool now refuses a `files`-only publish with no `file_path` at
  all, contradicting the older "no file_path" guidance here; passing the
  repo's byte-identical copy is harmless since it's never edited, but never
  pass a `file_path` other than the current `archive.html` as committed).

**Step 6 — Commit, push, land on `main`, notify**: commit and push. The
environment may force a per-run branch and block direct pushes to `main`;
check `git branch --show-current` and, if not `main`, fast-forward it:
`git push origin <branch>:main` (safe — the branch forked from `main` and only
adds commits). If refused as non-fast-forward, **stop and flag it**, never
force (something wrote to `main` out of band). This is mandatory: skipping
it left `main` 3 days stale and two orphan branches in 2026-09-09..11 (the
trigger also fired twice on 09-09). The session git credential can't delete
refs (403), so orphan branches can't be cleaned up from a session. Then send
one `PushNotification` (<200 chars, one line, no markdown), e.g.
`Construction News: 5 new (2 Tenders, 1 Safety, 1 Sustainability). Dashboard: <url>`,
or a quiet-day, first-run, total-failure, or "main has diverged — needs
manual merge" message. On total failure, write and push nothing.

**First run**: 7-day window, build initial dashboard, "set up complete"
notification. **Total failure** (no sources reachable): don't write the
store/dashboard; send a failure notification.

## Source quirks (learned the hard way)

- **straitstimes.com**: WebFetch refuses the whole domain; `curl` works (200).
  Pre-2026-09-21 ST entries were built from snippets + cross-checks, not direct fetches.
- **WebSearch misdating**: snippets can present old stories as current (a PIE
  and an Upper Changi story turned out to be Sept 2023 / Sept 2025). Prefer
  publisher timestamps (RSS `<pubDate>`, LTA hidden date span, MND API dates).
- **Large listing pages** (LTA, ST tag page, RSS): fetch raw with `curl` and
  parse locally; WebFetch's summarizer is unreliable on them. WebFetch is fine
  on individual LTA press-release pages.
- **JS-rendered sites** (MND): use the underlying API, not the page.
- **Title-driven triage** misses construction detail buried in unrelated
  headlines; accepted tradeoff.
- **Prompt display vs stored text**: the trigger listing shows the prompt
  rendered: links appear as their titles and `_`/`*` pairs in commands look
  stripped (e.g. the old MND `filter[_and][0][status][_eq]` showed as
  `filter[and][0][status][eq]`). Whether the stored text was actually damaged
  is unknown; the stripped form does fail against MND's API. Exact command
  syntax now lives in `scripts/`, and CLAUDE.md carries both artifact URLs,
  so the prompt no longer depends on either.

## Fixing a miss (rule, added 2026-11-20)

When the user reports a missed story, fix the source gap, not just the query:

1. **Find where the story was first published.** If that is the
   organisation's own newsroom/press page (agency, company, developer),
   check whether `fetch_sources.py` can read it: a static HTML listing, an
   RSS feed, or an API behind a JS-rendered page. If it can, **add it as a
   direct source** in `fetch_sources.py`, not only a WebSearch line. Search
   indexes press pages late or never: the 2026-10-16 Shimizu fix added only a
   search term, and its 2026-11-19 Singapore release was still missed. Only
   if the page can't be read (JS-only with no API, blocked) does search
   alone stay, and the reason is noted here.
2. **Adding a watchlist name** means `searches.txt` **and** the
   `fetch_sources.py` WATCHLIST (it lets RSS items naming the firm through
   the keyword filter), plus README.md and the watchlist bullet above.
3. **Record the real gap** in the Backfill log: "source not fetched" or
   "not indexed by search", not just "not on watchlist".
4. **Run `python3 scripts/fetch_sources.py`** after the change to confirm the
   new source returns the missed item (or would have, inside its window).

## Backfill log (misses found by the user, fixed in store + dashboard)

| Date | Story | Cat. | Gap |
|---|---|---|---|
| 09-08 | CAG contract to Nakano Singapore, T3 six-storey office (16 Jul 2026) | 4 | CAG newsroom not a source (now added) |
| 09-08 | CNA: Bangkok data centres under safety/regulatory scrutiny | 10 | No data-centre query (now added) |
| 09-12 | [JTC PBD sites Mandai ~15,000 / Upper Jurong ~8,100 beds, tender H2 2027](https://www.straitstimes.com/singapore/sites-in-mandai-and-upper-jurong-road-to-be-sold-for-purpose-built-dormitories-over-by-end-2027) (~71,500 beds by early 2030s) | 6 | No dormitory query (now added) |
| 09-18 | [JTC/Kajima autonomous excavator/compactor trial, Bulim; deploy ~2028](https://www.straitstimes.com/singapore/construction-robots-on-trial-could-be-deployed-as-early-as-2028) (KTC operators) | 7 | No tech query (now added) |
| 09-28 | [VSMC 300mm fab grand opening, Tampines](https://www.globenewswire.com/news-release/2026/09/28/3369483/0/en/vsmc-celebrates-the-grand-opening-of-its-first-300mm-fab-in-singapore.html) (VIS/NXP JV; 22-month build; ~1,600 jobs) | 4 | No plant query (now added) |
| 09-28 | [MND: Chee Hong Tat, HDB Awards 2026](https://www.mnd.gov.sg/newsroom/speeches/view/speech-by-minister-chee-hong-tat-at-the-hdb-awards-ceremony-2026) — Smart Passenger & Material Hoist (LiDAR/anti-pinch, 1 worker : 3 hoists), hoists + screeding robots at all new BTO sites, STCS | 7 | MND full text skipped as "covered" (now added) |
| 09-28 | [ST cooling gadgets roundup](https://www.straitstimes.com/singapore/environment/solar-powered-air-cons-freeze-tech-and-fan-jakketos-among-innovative-cooling-gadgets-on-the-market) — Freeze Tech cooling wear (up to 9°C) trialled by an SG contractor | 7 | Buried mention (heat-stress query now added; partial) |
| 09-30 | [LTA Tuas Road Viaduct Phase 2 awards](https://www.lta.gov.sg/content/ltagov/en/newsroom/2026/9/news-releases/lta-awards-contracts-for-tuas-road-viaduct-phase-2.html), S$1.2b: Hwa Seng (Pioneer Rd, S$381.6m), CCCC SG (Tuas South Ave 3, S$430.3m), China Harbour (Tuas South Blvd, S$404.4m); works 2027–2032 | 4 | No LTA source (now added) |
| 10-16 | [Shimizu completes investment in Noble Machines, US humanoid construction-robot startup](https://www.shimz.co.jp/en/company/about/news-release/2026/2026044.html) | 7 | Shimizu not on watchlist (now added); no explicit SG mention in the release, but user judged Shimizu's SG office presence sufficient for the SG test |
| 10-16 | [MOM: 8 charged over phantom-worker/CPF fraud](https://www.asiaone.com/singapore/phantom-workers-false-cpf-declarations-8-charged) at several construction firms (Blue Sky Builder, Wang Da Construction, Urban Builders, He Jian Construction, Advanced Coretrades) | 6 | MOM's own press-releases listing wasn't a source and no WebSearch query targets MOM enforcement announcements (MOM listing now added to `fetch_sources.py`) |
| 10-24 | [ST: skills-first hiring framework](https://www.straitstimes.com/singapore/employers-urged-to-look-beyond-degrees-job-titles-in-hiring-under-new-skills-first-framework) (IAL, 12 pilots); HSC Pipeline Engineering and DLM quoted on non-degree hiring | 6 | Neither firm on watchlist (both now added) |
| 11-20 | [Shimizu opens co-creation centre with startups at BCA Braddell Campus (BEIH)](https://www.shimz.co.jp/en/information/others/20261119.html) | 7 | Shimizu was on the watchlist, but the release wasn't indexed by search the next morning and lived under `/information/others/` (Shimizu listing + BCA newsroom RSS now added to `fetch_sources.py`) |
| 11-20 | [UOL/CLD unveil 1,268-unit Thomson Reserve, Bright Hill Drive; previews 17 Oct, launch 31 Oct 2026](https://www.uol.com.sg/wp-content/uploads/uol-news-releases/Media_Release_UOL_Group_and_CLD_to_unveil_1_268-Unit_Thomson_Reserve_15_Oct.pdf) (15 Oct) | 9 | Source not fetched: UOL was on the watchlist (search only) but its press-releases page was not read directly; found while adding that page (now a source in `fetch_sources.py`) |
| 11-20 | [UOL/CLD sell 1,143 of 1,268 Thomson Reserve units (>90%) at launch, avg $2,900 psf](https://www.capitaland.com/en/about-capitaland/newsroom/news-releases/international/2026/october/thomson-reserve-sold-90-per-cent-launch.html) (31 Oct) | 9 | Source not fetched: CapitaLand newsroom (JS-rendered) was not read; found while adding its listing API as a source |
| 11-20 | [Tampines Mall completes S$24m AEI](https://www.capitaland.com/en/about-capitaland/newsroom/news-releases/international/2026/november/tampines-mall-completes-sgd24-million-asset-enhancement-initiative-with-21-new-brands-and-the-east-largest-beauty-cluster.html) (10 Nov) | 4 | Same as above; title lacks construction keywords, so RSS/search coverage would also have been filtered |
| 12-14 | [Zaobao: two commercial-unit owners lose bid for 17 orders over residents' use of commercial carpark, STB orders them to pay $12,000 costs](https://www.zaobao.com.sg/en/news/singapore/two-owners-lose-bid-17-orders-over-residents-use-commercial-carpark-ordered-pay-12000-costs) (12 Dec) | 2 | Not indexed by search (no query targeted Strata Titles Board/MCST rulings) and Zaobao isn't a direct source; the STB's own decisions listing is server-rendered and readable but its written grounds lag press coverage by weeks, so it alone wouldn't have caught this one either (STB listing now added to `fetch_sources.py` as a backstop; a dedicated `searches.txt` query now covers press reports) |
| 12-30 | [8world: local firm's VR/AI design tool BIMatrix 2.0](https://www.8world.com/singapore/be-industry-digital-transformation-with-new-technologies-3381396) (IDA Technology, 29 Dec); also backfilled 28 Dec BCA young-talent survey and Riviera MRT noise barriers | 7 | Source not fetched: no Chinese-language outlet was read (8world sitemap now in `fetch_sources.py`) |

Related non-miss (2026-09-21): an ST Jurong Port Road hose-strike death was
already stored via a MustShareNews URL — URL dedup working as designed.
