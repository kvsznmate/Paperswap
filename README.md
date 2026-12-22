# Paperswap

[![CI](https://github.com/kvsznmate/Paperswap/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/kvsznmate/Paperswap/actions/workflows/ci.yml)

> **Non-commercial demo.** PaperSwap is a portfolio project with no ads, subscriptions or revenue, and it is not affiliated with any publisher. It shows each story's headline, the publisher's own feed description and a link to the original, credited to its publisher; it never copies article text (ADR-015). Stories belong to their publishers. It stores no IP addresses; see [`/privacy`](backend/templates/privacy.html) (ADR-017).

**Swipe your news.**

> **TODO:** add a screenshot or GIF of the swipe UI here.

## Contents

1. [What Paperswap is, and why](#what-paperswap-is-and-why)
2. [How it works, end to end](#how-it-works-end-to-end)
3. [How topics are assigned](#how-topics-are-assigned)
4. [How card descriptions are chosen](#how-card-descriptions-are-chosen)
5. [How the embeddings work](#how-the-embeddings-work)
6. [How related coverage works](#how-related-coverage-works)
7. [How the weekly summaries work](#how-the-weekly-summaries-work)
8. [How the deck is built](#how-the-deck-is-built)
9. [What a swipe records](#what-a-swipe-records)
10. [Tech stack](#tech-stack)
11. [Repository layout](#repository-layout)
12. [Getting started](#getting-started)
13. [API](#api)
14. [Tests and CI](#tests-and-ci)
15. [Deployment](#deployment)
16. [Known gaps](#known-gaps)
17. [Contributing](#contributing)

---

## What Paperswap is, and why

Paperswap is a news reader that borrows the Tinder interaction model. Instead of scrolling an endless list, you get one card at a time:

- 👉 **Swipe right**: interested. Opens the article on the publisher's site.
- 👈 **Swipe left**: pass. The next headline appears.
- **Tap**: flip the card to see the publisher's description and the same story from other publishers.

A separate **Week** view shows a short digest per topic of what was covered in the last completed week.

The repository holds three parts: a **Dockerized FastAPI + PostgreSQL backend** that ingests news across seven topics, deduplicates it, serves a topic-balanced deck over REST, records swipe feedback and writes the weekly digests; a **native Android client** (Kotlin/Compose); and a **touch-enabled web preview** served by the backend.

### Why it exists

Paperswap is a data-science portfolio project. The swipe UI is the visible part, but the point is the data system behind it: ingestion from many sources, atomic deduplication, NLP enrichment (sentence embeddings, story clustering, nearest-neighbour search) on a free 1 GB virtual machine, and the collection of a clean implicit-feedback dataset (every right or left swipe, with dwell time) that a future personalised ranker can be trained on.

### Design principles

Most of the non-obvious code follows from four rules. Each one is recorded as a decision in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) (ADR-001 to ADR-018).

- **No article text.** Paperswap never downloads publishers' article pages. Cards, related coverage and summaries are built only from what the RSS feed publishes (headline, description, link, publisher) and from what the database computes from those fields (ADR-015).
- **Never fake a number.** Every telemetry reading is either measured at request time or `null` with a reason. A missing value stays `NULL` and is never filled with a guess (ADR-010).
- **Fit on the smallest free server.** Everything runs on an Oracle Cloud E2.1.Micro with 956 MB of RAM, shared with Postgres. That constraint drives the choice of models and why enrichment runs as a separate, short-lived process (ADR-003, ADR-012).
- **Privacy by default.** No IP addresses or User-Agents are ever stored, and fonts are self-hosted so no third party sees a visit (ADR-017).

---

## How it works, end to end

```mermaid
graph TD
    A["📱 Android client (Kotlin + Compose)"] -->|"GET /api/v1/feed, /summaries"| B["🐳 FastAPI + Uvicorn"]
    A -->|"POST /api/v1/swipe"| B
    A -->|"Swipe right"| C["🌐 Publisher webpage"]
    S["⏰ APScheduler, every 12 h"] -->|"refresh_pipeline: fetch → summarise → purge"| B
    B --> D["⚡ news_fetcher.py: publisher RSS"]
    B --> E["🐘 PostgreSQL 16"]
    F["🧠 enrichment.py: cron every 6 h, separate container"] -->|"embeddings, related coverage"| E
```

The backend renders nothing. It stores article *fields* (headline, description, source, image URL, link) and the client draws the card ([ADR-001](docs/ARCHITECTURE.md)).

1. **Fetch.** `news_fetcher.py` pulls `ARTICLES_PER_CATEGORY` (12) items per topic, giving 84 candidates per refresh. The only source is the publisher RSS feeds in `TOPIC_FEEDS`, read round-robin as a named user agent that obeys robots.txt. NewsAPI was removed because its free plan rejects requests from servers ([ADR-014](docs/ARCHITECTURE.md)).
2. **Classify.** A weighted keyword scorer can move an article to a different topic ([below](#how-topics-are-assigned)).
3. **Describe.** Each card gets a short description, and the database records where it came from ([below](#how-card-descriptions-are-chosen)).
4. **Deduplicate.** `article_key = md5(title + url)` is a unique column and inserts use `ON CONFLICT DO NOTHING`, so deduplication is atomic and needs no read-before-write ([ADR-004](docs/ARCHITECTURE.md)).
5. **Summarise, then purge.** The weekly summariser runs inside the refresh, *before* the purge deletes its input. Articles are purged after 9 days ([ADR-011](docs/ARCHITECTURE.md)).
6. **Enrich.** A separate one-shot job embeds each article and links each card to the same story from other publishers ([embeddings](#how-the-embeddings-work), [related coverage](#how-related-coverage-works)).
7. **Serve.** `/api/v1/feed` interleaves topics round-robin ([below](#how-the-deck-is-built)). Each article carries its own `category_label` and `accent_color`, so adding a topic needs no client release ([ADR-006](docs/ARCHITECTURE.md)).
8. **Record.** Swipes are stored twice: once for analytics and once, permanently, as training data ([below](#what-a-swipe-records)).

---

## How topics are assigned

There are seven topics: Tech Industry, Finance & Markets, Sports, Politics, Programming, Science, and Beauty & Style. `database.CATEGORIES` is the single source of truth; a new topic needs an entry there plus its feeds in `news_fetcher.TOPIC_FEEDS`, and no client change.

Every feed belongs to one topic, so an article starts with its feed's topic. A keyword classifier (`classify_category` in `news_fetcher.py`) then checks whether the text clearly belongs somewhere else:

- Each topic has a keyword list, matched on word boundaries (so `ai` does not match "said" or "Dubai").
- A keyword in the **title counts twice** as much as one in the description, because a headline says more about the subject.
- Each topic has a **weight**. Narrow topics such as Beauty and Sports (weight 3) outrank broad ones such as Tech and Finance (weight 1), because "skincare" is a much stronger signal than "market".
- The article only moves if the winning topic beats the feed's topic by at least **3 points**. A passing mention of "Apple" should not drag a sports story into Tech.

A trained classifier was considered and rejected for now, because there is no labelled data to train or evaluate it on ([ADR-007](docs/ARCHITECTURE.md)). `tools/label_articles.py` exists to build that labelled holdout set. The current classifier's accuracy is unmeasured.

---

## How card descriptions are chosen

The text on a card (the "blurb") comes from `generate_short_summary_tiered`, which tries three sources in order and records which one it used in `articles.description_source`:

| Tier | `description_source` | When it is used | What it is |
| --- | --- | --- | --- |
| 1 | `publisher` | The feed has a description longer than 30 characters that is not just the headline again (under 70 % word overlap) | The publisher's own description, cleaned of HTML |
| 2 | `keyword_template` | No usable description, but the title matches a keyword rule (e.g. `chip`, `nvidia`) | One of ten fixed sentences, identical for every article that matches the rule |
| 3 | `topic_fallback` | Nothing else matched | One fixed sentence per topic |

On a single card the difference barely matters. It matters a lot to the weekly summaries: a summariser that reads 25 copies of the same "semiconductor supply dynamics" template will report chip supply chains as the theme of the week, which is a fact about the rule table, not about the news. Recording the tier at write time lets the summariser use only tier 1 ([ADR-011](docs/ARCHITECTURE.md)). Rows written before the column existed stay `NULL` and are filtered by text pattern instead; they are never backfilled with a guessed tier.

---

## How the embeddings work

An **embedding** is a list of numbers that represents the meaning of a piece of text, so that texts about the same thing end up close together. Paperswap embeds every article so it can find the same story across publishers and group a week's articles into stories.

**What is embedded.** The string `"<title>. <description>"`, exactly what the reader sees on the card. That keeps the embedding aligned with the swipe labels: a future ranker learns from swipes, so its input should be the same text that produced each swipe.

**The model.** [`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2), a small sentence-transformer that produces a **384-dimensional** vector. Paperswap runs an int8-quantised ONNX export (about 23 MB on disk, about 150 MB peak memory) with `onnxruntime` and the `tokenizers` library, not `sentence-transformers`, which would load PyTorch (about 350 MB) before any model. Larger models such as BART (1.2 to 1.6 GB) do not fit in the memory left beside Postgres and the API.

**The computation** (`Embedder.encode` in `enrichment.py`):

1. Tokenise the text (truncated at 256 tokens).
2. Run the transformer to get one vector per token.
3. **Mean-pool**: average the token vectors, ignoring padding, to get one vector for the text.
4. **L2-normalise** the vector to length 1, so the cosine similarity of two articles is just their dot product.

The vector is stored as packed little-endian `float32` bytes in `articles.embedding` (`BYTEA`, 1,536 bytes per article).

**How it runs.** `enrichment.py` is a one-shot process started by cron every 6 hours (`run_enrichment.sh`), never imported by the API, so the model is only in memory for the few seconds it is needed ([ADR-012](docs/ARCHITECTURE.md)). It:

- picks up articles where `enriched_at IS NULL`, so a run that is killed resumes where it stopped;
- refuses to load the model when the machine has less than 250 MB available, because swapping on this box ends with the kernel killing Postgres;
- commits one article at a time, so a crash keeps the work done so far;
- gives up on an article after 3 failed attempts instead of retrying a broken row forever.

The model files are downloaded once by hand into `backend/models/`; the instructions are in the `enrichment.py` docstring.

---

## How related coverage works

Flipping a card shows "the same story from other publishers". This replaces any text copied from the article: the database works it out from its own vectors, and shows only headline, publisher and link ([ADR-015](docs/ARCHITECTURE.md)).

After embedding, `compute_related` in `enrichment.py` builds the full cosine-similarity matrix of every embedded article (about 1,000 × 1,000, a few milliseconds of numpy) and, for each article, keeps up to **3** neighbours that:

- have cosine similarity **≥ 0.55** (`RELATED_SIMILARITY`);
- come from a **different publisher** (the same outlet's follow-up is not "other coverage");
- were fetched within **72 hours** of each other (`RELATED_WINDOW_HOURS`).

The result is stored as `related_ids`. `NULL` means "not computed yet", and `[]` means "computed, nothing found". It is recomputed for every article on every run, because a new article can be the best match for an old one.

**How 0.55 was chosen.** It was measured on the live deck (300 cards, November 2026): from 0.55 upwards the pairs are almost all the same story from another outlet, while 0.45 to 0.55 is mostly the same *subject* but a different story (for example, a football and a rugby result for the same country). At 0.55, 57 of 300 cards (19 %) got at least one related article.

---

## How the weekly summaries work

The deck only answers "what is there to read now". Articles are deleted after 9 days, so the weekly digests in `topic_summaries` are the only record of what happened in a topic. They are never purged ([ADR-011](docs/ARCHITECTURE.md)).

A digest is a **summary of summaries**: it never reads article bodies, only what the feeds published and the embeddings computed from them.

### When they are written

- The summariser (`summarizer.py`) runs **inside** `refresh_pipeline`, after the fetch and **before** the purge, so it can never race the deletion of its own input. The purge window is clamped to at least 9 days for the same reason.
- It covers the **last completed** Monday to Sunday week in UTC. The current, partial week is never summarised.
- The week is bucketed by `created_at` (when Paperswap ingested the article), not by publication date, because feeds often report no usable date. Every surface that shows a digest says "ingested".
- It only fills gaps, so on most refreshes it costs a single indexed query.

### Which articles go in

1. Only articles whose description came from the **publisher** (tier 1 above). Canned templates would invent themes.
2. At most 80 articles per topic-week, so a feed anomaly cannot create an unbounded job.
3. If fewer than **3** usable articles remain, the topic gets **no row** for that week. A digest built from two articles would be noise with an authoritative label.

### The default generator: `stories:v3`

Deterministic, offline and free. It runs in pure Python inside the API process (about 3,000 dot products once a week), so numpy never has to stay in the API's memory.

1. **Group articles into stories.** Average-linkage agglomerative clustering on the embeddings: start with every article as its own group, then repeatedly merge the two groups whose *average* pairwise cosine similarity is highest, until no pair reaches **0.45** (`SUMMARY_STORY_SIMILARITY`).
   - Average linkage, not *single* linkage, because single linkage chains (A resembles B, B resembles C, so A and C end up together) and glues a topic's distinct stories into one blob.
   - Not *complete* linkage either, because it splits a story as soon as one outlet covers it from an unusual angle.
   - Articles without an embedding yet become single-article stories.
2. **Rank stories** by the number of **distinct publishers**, then by the number of articles. Six outlets covering one event says more about the week than one outlet filing six updates.
3. **Pick a line for each story.** Compute the story's centroid and take the article closest to it that has a publisher description. The line is the **first sentence of that description** (capped at 240 characters), because publishers write feed descriptions lede first. If no article in the story has one, the headline is used.
4. **Assemble the digest.** Up to 5 stories covered by two or more articles. If a week has fewer than 3 such stories, single-article stories fill it up to 3. Each line ends with a coverage count that is entirely counted, never estimated.

The output looks like this (shape only):

```
34 Finance & Markets articles were collected this week. Most covered:
• <first sentence of the most central publisher description> (6 articles · CNBC, BBC and 2 others)
• <next most widely covered story> (3 articles · …)
```

Because every line is a publisher's own sentence plus counts, the digest cannot state anything the feeds did not.

### Optional: an LLM-written digest

With `SUMMARY_GENERATOR=anthropic`, the same ranked story list (coverage, headline and lede, never the URL) is sent to Claude with a strict prompt: 3 to 5 sentences, only facts present in the list, no speculation. Calls are capped (800 output tokens, about 8,000 characters of input), so the worst case on Haiku is about $0.50 a year. If the call fails, the digest falls back to `stories:v3`.

### Safeguards

- **On failure, no row.** A generator raises rather than writing a placeholder. Once the articles are purged, a placeholder would be indistinguishable from a real digest; a missing row is visible and can be regenerated while the articles still exist.
- **Every row names what wrote it** in `generator` (`stories:v3`, `extractive:v1`, or `anthropic:<model-id>`), and older generators' rows stay in the history.
- **Two counts.** `number_of_articles` is what the generator read and `articles_in_window` is what the topic had before filtering, so the page can say "summarised from 34 of 61 articles".
- **Tuning.** `python summarizer.py --explain --week 2026-11-09` prints how a real week is grouped at several thresholds, which is how `SUMMARY_STORY_SIMILARITY` is chosen.

---

## How the deck is built

A plain "newest first" query would return every Sports card in a row, because articles arrive topic by topic. `get_balanced_feed` in `database.py` instead ranks each topic's articles separately with `ROW_NUMBER() OVER (PARTITION BY category ORDER BY id DESC)`, then emits them round by round: the newest card of each topic, then the second newest of each, and so on. Within a round the topic order is shuffled by a hash, so the deck does not repeat the same topic sequence ([ADR-005](docs/ARCHITECTURE.md)).

Every card carries its topic's label and accent colour from the server, and the client makes the colour readable on the card. The deck is currently the same for every user; personalisation is the next step for the swipe data below.

---

## What a swipe records

Each swipe sends `article_id`, `action` (`read` or `pass`) and, when the client measured them, `dwell_ms` (how long the card was on screen) and `flipped` (whether the user turned it over). Values that were not measured stay `NULL` rather than defaulting to 0 or false.

It is written to two tables:

| Table | Kept for | Purpose |
| --- | --- | --- |
| `user_swipes` | 9 days, deleted with its article | Analytics dashboard |
| `swipe_events` | Forever | Training set for a future ranker |

`swipe_events` has no foreign key and stores a copy of the title, description, topic and publisher. That lets a swipe outlive its article, and it means the whole history can be re-embedded with a newer model later. It stores no vector, on purpose: a frozen vector could not be.

Public write endpoints are bounded globally as well as per client, and a client session can record only one swipe per article (`public_limits.py`, [docs/RATE_LIMITS.md](docs/RATE_LIMITS.md)). What is stored and for how long is listed on the [`/privacy`](backend/templates/privacy.html) page.

---

## Tech stack

- **Backend:** Python 3.12 · FastAPI · psycopg2 (pooled) · APScheduler · slowapi · feedparser · PostgreSQL 16
- **Enrichment:** onnxruntime (int8 all-MiniLM-L6-v2) · tokenizers · numpy cosine nearest neighbours
- **Weekly summaries:** pure-Python average-linkage clustering; optional Anthropic API
- **Android:** Kotlin · Jetpack Compose · Retrofit · Coil · Custom Tabs
- **Infrastructure:** Docker Compose on Oracle Cloud Always Free (E2.1.Micro, 956 MB RAM + 2 GB swap), public HTTPS through Cloudflare Tunnel

---

## Repository layout

```
Paperswap/
├── README.md                 # This file
├── CLAUDE.md                 # Working notes for coding agents: invariants and conventions
├── docs/
│   ├── ARCHITECTURE.md       # Decision records (ADR-001..018) and failure modes
│   ├── DATABASE_GUIDE.md     # Tables, retention, how to inspect and back up Postgres
│   ├── RATE_LIMITS.md        # Every rate limit and why it is set there
│   └── DEPLOYMENT.md         # Hosting options and the Cloudflare Tunnel setup
├── backend/                  # FastAPI service, see backend/README.md
│   ├── main.py               # App, routes, auth, request-log buffer, scheduler, CLI
│   ├── database.py           # Pool, schema/migrations, queries, purges, telemetry
│   ├── news_fetcher.py       # Ingestion, classification, card blurbs, publisher credits
│   ├── summarizer.py         # Weekly per-topic digests
│   ├── enrichment.py         # One-shot embeddings + related coverage
│   ├── public_limits.py      # Global budgets for the public write endpoints
│   ├── check_feeds.py        # RSS feed health check (robots.txt, entries, links)
│   ├── run_enrichment.sh     # Cron wrapper for enrichment.py
│   ├── templates/            # mobile_preview, dashboard, analytics and privacy pages
│   ├── static/fonts/         # Self-hosted fonts (no Google Fonts, ADR-017)
│   ├── tests/                # Standalone suites, see tests/README.md
│   └── Dockerfile, docker-compose.yml, .env.example
├── android/                  # Native client, see android/README.md
└── tools/label_articles.py   # Hand-labelling tool for a classifier holdout set
```

---

## Getting started

### Docker Compose (recommended)

```bash
cd backend
cp .env.example .env      # fill in the required values first
docker compose up --build
```

Compose refuses to start without `ADMIN_API_KEY`, `POSTGRES_USER` and `POSTGRES_PASSWORD`. This is deliberate: a missing secret should fail loudly rather than boot on a default ([ADR-008](docs/ARCHITECTURE.md)). Generate secrets with `openssl rand -hex 24` and never base64 ([ADR-009](docs/ARCHITECTURE.md)).

### Local Python

You need a PostgreSQL instance to point at. `backend/.env` is loaded automatically.

```bash
cd backend
pip install -r requirements.txt
export DATABASE_URL=postgresql://user:password@localhost:5432/newsdb
python main.py            # server on :8000
python main.py --cli      # sync once, print a per-topic summary, exit
```

### Then open

| URL | What you get |
| --- | --- |
| `/mobile` | Touch swipe UI in the Paper design: the deck, the week and Saved. Open it on a phone. `/summaries` deep-links to the week |
| `/` | Card gallery dashboard |
| `/privacy` | Privacy policy: what is stored, why and for how long (ADR-017) |
| `/analytics` | Telemetry dashboard. It is gated: sign in with `ADMIN_API_KEY` |
| `/docs` | OpenAPI. Protected routes show a padlock. Off when `API_DOCS_ENABLED=false` |

Configuration is documented in [`backend/.env.example`](backend/.env.example) and [`backend/README.md`](backend/README.md#environment).

---

## API

| Method | Path | Auth | Notes |
| --- | --- | --- | --- |
| `GET` | `/api/v1/feed` | public | Query params: `categories` (comma-separated), `limit` (1–300, default 70), `balanced` (default `true`) |
| `GET` | `/api/v1/categories` | public | Topic catalogue with label, accent colour and live article count |
| `GET` | `/api/v1/summaries` | public | One week's digests. Pass `week_start` to pick a week; topics without enough coverage are listed in `topics_missing` |
| `GET` | `/api/v1/summaries/{topic}` | public | One topic's history, newest week first (`weeks`, default 8) |
| `POST` | `/api/v1/swipe` | public | Body: `{"article_id": int, "action": "read"\|"pass", "dwell_ms"?: int, "flipped"?: bool}` |
| `POST` | `/api/v1/telemetry/heartbeat` | public | Session keepalive |
| `POST` | `/api/v1/cards/refresh` | `X-API-Key` | Runs the refresh pipeline in the background and returns `202` |
| `POST` | `/api/v1/summaries/generate` | `X-API-Key` | Regenerates a week's summaries (`week_start`, `force`) and returns `202` |
| `GET` | `/api/v1/telemetry/stats`, `/logs` | `X-API-Key` or session cookie | Every numeric field declares whether it was `measured` ([ADR-010](docs/ARCHITECTURE.md)) |
| `POST` | `/api/v1/auth/session`, `/logout` | — | Swaps the admin key for a browser session cookie, or ends that session |

Admin auth fails **closed**: with `ADMIN_API_KEY` unset, the admin endpoints return `503`. State-changing routes accept only the header, never the cookie, so they cannot be forged cross-site. Rate limits are listed in [docs/RATE_LIMITS.md](docs/RATE_LIMITS.md).

---

## Tests and CI

The backend tests are standalone scripts (not pytest) that need a live Postgres. Run them inside the container:

```bash
cd backend
docker compose exec news-cards-backend sh -c 'pip install -r requirements-dev.txt && for t in tests/test_*.py; do echo "== $t"; python "$t" || exit 1; done'
```

[`backend/tests/README.md`](backend/tests/README.md) describes what each suite guards. CI (`.github/workflows/ci.yml`) runs on every pull request into `dev` or `main`: `ruff check`, every backend suite against Postgres 16, a Compose boot with a smoke test of the public and admin routes, and the Android debug and release builds.

---

## Deployment

The app runs on an Oracle Cloud E2.1.Micro under Docker Compose ([ADR-003](docs/ARCHITECTURE.md); for other hosts see [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)). Deploying is manual: `git pull` on the VM, then `docker compose down && docker compose up -d`. Use `down`/`up` and not `--force-recreate`, because the latter can carry stale environment forward. Public HTTPS comes from a Cloudflare Tunnel, so the VM opens no inbound port ([setup](docs/DEPLOYMENT.md#public-https-cloudflare-tunnel-32-adr-018), ADR-018).

---

## Known gaps

**Operations**
- CI does not deploy, and there are no Android tests, only the compile. Signed APKs are built and published from the signing machine with `android/release.sh` (`android/README.md`, Releasing).
- Public HTTPS goes through a Cloudflare Tunnel (ADR-018). Until the domain and tunnel are set up on the VM ([docs/DEPLOYMENT.md](docs/DEPLOYMENT.md#public-https-cloudflare-tunnel-32-adr-018)), the server is reachable over plain HTTP on the tailnet only.
- Startup has no database retry, so an unreachable Postgres crash-loops the container. There is no `/health` endpoint.
- `swipe_events`, the one irreplaceable table, has no scheduled backup.

**API**
- `/api/v1/feed` has no `offset`, so the deck ends when the client exhausts it.
- On a cold start, `/api/v1/feed` fetches news synchronously inside the request (see RATE_LIMITS.md).

**Android**
- No offline support, no topic filter on the deck, and no automated tests. See [android/README.md](android/README.md#known-issues).

**Data science**
- The topic classifier, the related-coverage threshold and the weekly digests have never been evaluated against labelled data or a baseline. The 0.55 and 0.45 thresholds come from reading real output, not from a labelled set.
- `swipe_events` collects implicit feedback that nothing consumes yet. The feed is identical for every user.

---

## Contributing

`main` is production. Feature branches start from `dev`, and every pull request targets `dev`; `dev` is merged into `main` only as a deliberate release. To request access, email `mate.kovasznai@gmail.com`. Bug reports and feature suggestions are welcome via Issues.
