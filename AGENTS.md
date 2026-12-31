# AGENTS.md — Persistent Project Context for `Portfolio-tushn`

> **Purpose:** This file is the canonical reference for AI coding agents working on Tushar's (`TushN101`) personal portfolio and technical blog (`Portfolio-tushn`). Read this before exploring the codebase from scratch, and keep it synchronized whenever the repository evolves.

---

## 1. Project Overview

- **What this site is:** Personal portfolio and technical blog of **Tushar (`TushN101`)**, featuring technical deep dives, responsible vulnerability disclosures (including CERT-In reports), network/mobile/API/cryptography writeups, and systems/observability engineering guides.
- **Design philosophy:** **Claude Desktop Design System (CDS v1 — Live Skin v20.10192.1)** with **zero JavaScript** — calm neutral surfaces (`#f9f9f9`/`#ffffff` light, `#0b0b0b`/`#191919`/`#1f1f1f` dark via automatic OS `prefers-color-scheme`), hairline outer/inset rings, editorial font pairing (`default-serif` headings, `default-sans` UI/prose, `default-mono` tabular data & Atom One Dark code blocks), `20×20` thin-stroke SVG icons (`glyphs.svg`), soft chromatic tint topic badges, fluid responsive layout (scales smoothly on zoom-out and mobile `320px+`), and scrape-friendly semantic HTML.
- **Nature of the project:** **Continuously evolving.** New blog posts, topics, and improvements will be added over time.
- **Runtime stack:**
  - **Backend:** Python `>=3.12` with **FastAPI** (`app.py`), typed post registry (`posts.py`), and **Starlette `Jinja2Templates`**.
  - **Frontend:** Server-rendered Jinja2 HTML templates (`templates/`) and minimal semantic CSS (`static/styles/style.css`). No JavaScript bundle or frontend build step.
  - **Deployment:** **Vercel** via `@vercel/python` (`vercel.json`), routing all requests `/(.*)` to `app.py`.
  - **Analytics:** Optional **Supabase** visitor logging via FastAPI HTTP middleware + `BackgroundTasks` (`analytics_middleware` in `app.py`), gated on `SUPABASE_URL` and `SUPABASE_KEY` environment variables.

---

## 2. Repository Structure & File Inventory

```text
Portfolio-tushn/
├── app.py                   # FastAPI app, routes, static robots/sitemap FileResponse, Supabase analytics
├── posts.py                 # Single source of truth: Topic & Post dataclasses, TOPICS, POSTS, helpers
├── vercel.json              # Vercel deployment config routing /(.*) -> app.py (@vercel/python)
├── requirements.txt         # Runtime dependencies used by Vercel (fastapi, uvicorn, jinja2, python-dotenv, supabase)
├── pyproject.toml           # PEP 621 project metadata synced with requirements.txt
├── uv.lock                  # Lockfile tracked for uv setups
├── plan.md                  # HTML-first redesign design direction and implementation roadmap
├── .gitignore               # Ignores .venv/, __pycache__/, *.py[cod], .env, lowercase agents.md (AGENTS.md is tracked)
├── templates/
│   ├── base.html            # Root HTML5 shell, SEO/OG/favicon links, CDS token stylesheet, sticky frosted nav (Home/Archive/About/Contact), footer
│   ├── index.html           # Home (/): editorial hero, Recent Posts table card with topic badges, Topics pill filter bar
│   ├── archive.html         # Topic-filtered / year-grouped archive (/posts): server-side ?topic= filter pills
│   ├── post_base.html       # Shared post layout: SEO/BlogPosting JSON-LD, rel=prev/next, breadcrumb, <details class="toc-card">, prev/next cards
│   ├── about.html           # Bio, overview, focus card grid, tools/stack table card, CTAs (/about)
│   ├── contact.html         # Zero-JS anti-bot email reveal card via GET/POST form (/contact)
│   └── posts/
│       ├── post1.html       # Government site debug-mode disclosure (CERT-In) + MP4 PoC video
│       ├── post2.html       # College Wi-Fi MAC-based access control research + C++ PoC
│       ├── post3.html       # File-sharing platform (fs.sujal.xyz) unauthenticated PocketBase API
│       ├── post4.html       # University Android mobile app static analysis (no images)
│       ├── post5.html       # Public directory exposure on phdcci.in (CERT-In)
│       ├── post6.html       # Encrypted file-sharing low-entropy 4-digit access code hash lookup
│       ├── post7.html       # qobo.dev exposed master X-API-KEY writeup
│       └── post8.html       # Full-stack observability with Prometheus, Node Exporter & Grafana
└── static/
    ├── claude-design/       # Copied CDS v1 assets: fonts/ (10 .woff2), icons/glyphs.svg (186 symbols), tokens/claude-design-tokens.css
    ├── styles/style.css     # CDS v1 site stylesheet: automatic Light/Dark skin, optical weights, frosted header, cards, badges, code, print
    ├── favicon.svg          # Light/dark-adaptive TN monogram SVG favicon
    ├── robots.txt           # Static crawler rules file served at /robots.txt
    ├── sitemap.xml          # Static XML sitemap served at /sitemap.xml (update whenever adding posts!)
    └── post1/, post2/, post3/, post5/, post6/, post7/, post8/
        └── ...              # Per-post screenshots and static/post1/poc_video.mp4 (4.4 MB). Note: no post4/ folder.
```

---

## 3. Backend Architecture & Routes (`app.py` & `posts.py`)

### Configuration & Environment
- Loads `.env` via `python-dotenv` (`load_dotenv()`).
- Environment variables:
  - `SITE_URL`: Optional explicit canonical base URL (e.g., `https://example.com`). If unset, `get_base_url(request)` falls back to `x-forwarded-proto` + `x-forwarded-host` / `host` headers.
  - `SUPABASE_URL` & `SUPABASE_KEY`: Optional credentials for visitor logging. If unset or import fails, `supabase` stays `None` and the app runs normally without analytics.

### Middleware (`analytics_middleware`)
- Runs on every HTTP request.
- Calls `should_track_request(path)` — skips `/favicon.ico`, `/robots.txt`, `/sitemap.xml`, and paths containing `"static"` or starting with `/static`.
- Extracts IP (`x-real-ip` → first entry of `x-forwarded-for` → `request.client.host`) and `user-agent`.
- Schedules `log_visitor_task` on `response.background` (`BackgroundTasks` → `run_in_threadpool(send_supabase_log, ...)`) so Supabase writes never block the response.
- Inserts `{visited_proj: "blog", visited_route, remote_ip, remote_ua}` into Supabase table `"logs"`.

### Template Globals
- `url_for`: `custom_url_for` bridges Flask-style `url_for('static', filename='...')` calls in templates to FastAPI/Starlette's `path=...` parameter.
- `get_base_url`: Exposed globally to templates.
- `topics`: `TOPICS` dictionary from `posts.py`.

### Endpoints
| Method & Path | Handler | Template / Response | Notes |
| --- | --- | --- | --- |
| `GET /` | `index` | `templates/index.html` | Single-liner intro, all `POSTS` in `Recent Posts` table, `topic_counts`. Redirects `/?topic=<valid>` → `/posts?topic=<valid>`. |
| `GET /posts` | `archive` | `templates/archive.html` | Year-grouped archive supporting server-side `?topic=<slug>` filtering. |
| `GET /about` | `about` | `templates/about.html` | Bio, overview, writing topics, stack table, and links. |
| `GET /contact` | `contact` | `templates/contact.html` | Renders zero-JS reveal form (`email_revealed=False`). |
| `POST /contact` | `contact_reveal` | `templates/contact.html` | Reveals `mailto:` address on explicit submit (`Cache-Control: no-store`). |
| `GET /posts/{id:int}` | `post_detail` | `templates/posts/post{id}.html` | Validates `get_post(id)` + catches `jinja2.TemplateNotFound` → `404`. Passes `post`, `topic`, `newer_post`, `older_post`. |
| `GET /robots.txt` | `robots` | `FileResponse` | Serves `static/robots.txt` directly from disk (not dynamically generated). |
| `GET /sitemap.xml` | `sitemap` | `FileResponse` | Serves `static/sitemap.xml` directly from disk (not dynamically generated). |
| `GET /favicon.ico` | `favicon` | `FileResponse` or `204` | Serves `static/favicon.ico` if present (`base.html` links `static/favicon.svg`). |
| `/static/*` | `StaticFiles` | Static files | Mounted from `BASE_DIR / "static"`. |

---

## 4. Frontend & Scraper-Friendly Conventions (`templates/` & `static/`)

- **Zero JavaScript:** Navigation (`Home`, `Archive`, `About`, `Contact`), topic filtering (`<a href="/posts?topic=...">`), collapsible TOC (`<details>`), automatic Light/Dark mode (`@media (prefers-color-scheme: dark)`), and contact reveal (`POST /contact`) all work natively in HTML/CSS without JS. Do not add client-side JS.
- **CDS v1 Tokens & Typography:** `base.html` preloads the 4 critical `.woff2` fonts (`DefaultSans-Variable`, `DefaultSansDisplay-Variable`, `DefaultSerif-Roman-Variable`, `DefaultMono-Regular` with `crossorigin`), loads `static/claude-design/tokens/claude-design-tokens.css` (`font-display: block`) before `static/styles/style.css`, sets `<meta name="color-scheme" content="light dark">` and light/dark `theme-color` meta tags. `app.py` serves `/static/claude-design/fonts/*` with `Cache-Control: public, max-age=31536000, immutable`. Uses bundled `default-serif` (headings/article deck), `default-sans` (UI/prose), `default-mono` (`tabular-nums` metadata, code, inline code), and Atom One Dark (`#282c34`) for `<pre>` blocks. Variable weights step down in dark mode (`360–560`) to prevent halation.
- **Fluid Containers, Badges & Responsive Tables:** Header, main, articles, and footer span fluidly with proportional gutters (`--site-gutter: clamp(14px, 3vw, 48px)`) so content adapts cleanly when zooming out or on ultrawide displays without stranded center margins. Topic pills use soft CDS chromatic tints (`.cds-badge.topic-<slug>`) paired with `static/claude-design/icons/glyphs.svg` thin-stroke symbols. Listings use hairline `<table>` rows inside `.table-card` (`border-collapse: separate`) that convert into card-rows below `700px`; on mobile (`<=700px`), `.site-header` switches to `position: static` and keeps brand + nav on one single horizontal row (`.site-brand-text` hides below `355px` so `[TN]` + all 4 links still fit), long tokens wrap via `overflow-wrap: anywhere`, and figures hug media cleanly (`width: fit-content; max-width: 100%`) while `<pre>` blocks stay horizontally scrollable.
- **Scraper-Friendly Markup:** Semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`), Schema.org microdata (`CollectionPage`, `BlogPosting`, `Person`) + JSON-LD, `<time datetime="YYYY-MM-DD">`, `rel="prev"` / `rel="next"` links on posts, static `/robots.txt` (`Allow: /`) and static `/sitemap.xml`, and `POST`-gated `/contact` form so `GET` crawlers only see clean content URLs.

---

## 5. How to Add a New Blog Post (Step-by-Step Guide for AI Agents)

Follow these exact steps whenever asked to add a new post. Currently, the highest existing post ID is **`8`**, so the next post ID is **`9`** (check `_RAW_POSTS` in `posts.py` first in case more posts were added).

### Step 1 — Add Media Assets (if the post has images or video)
- Create directory `static/post{N}/` (e.g., `static/post9/`).
- Place web-optimized screenshots/media inside `static/post{N}/` (avoid spaces in filenames).
- Keep paths relative to `/static/post{N}/...`.

### Step 2 — Create the Article Body Template (`templates/posts/post{N}.html`)
Create `templates/posts/post{N}.html` extending `"post_base.html"`. Put **only** the article body inside `{% block article_body %}...{% endblock %}` — **do not** duplicate `<head>`, JSON-LD, `<title>`, breadcrumb, `<h1>`, or prev/next footer (`post_base.html` generates all of those automatically from `posts.py`).

Use this exact markup skeleton and conventions:
```jinja2
{% extends "post_base.html" %}
{% block article_body %}
<aside class="post-note">
    <p><strong>Disclaimer / Note:</strong> Optional contextual note or redaction notice.</p>
</aside>

<h2 id="section-one">1. Section Heading</h2>
<p>Article prose paragraph...</p>

<pre><code># Code blocks use &lt;pre&gt;&lt;code&gt;; wrap Jinja-like {{ syntax }} in {% raw %}...{% endraw %}
</code></pre>

<figure>
    <img src="/static/post{N}/screenshot.png" alt="Descriptive alt text" loading="lazy" decoding="async">
    <figcaption>Figure 1 — Caption describing the screenshot</figcaption>
</figure>

<!-- Optional PoC video -->
<figure>
    <video controls preload="metadata">
        <source src="/static/post{N}/demo.mp4" type="video/mp4">
        Your browser does not support the video tag.
    </video>
    <figcaption>Video PoC — Description</figcaption>
</figure>

<!-- Optional correspondence / email quote -->
<aside class="dev-response">
    <div class="dev-response-meta">
        <strong>From / To:</strong> Sender or recipient<br>
        <strong>Date / Subject:</strong> Timestamp or subject
    </div>
    <p>Quoted correspondence text...</p>
</aside>
{% endblock %}
```
- **Important:** If the post includes literal `{{ ... }}` (e.g., PromQL/Helm/Go templates), wrap them in `{% raw %}...{% endraw %}` so Jinja2 does not evaluate them!
- If you declare a `toc` in `posts.py`, every `("anchor", "Heading")` entry MUST have a matching `<h2 id="anchor">` in `post{N}.html`.

### Step 3 — Register Metadata in `posts.py`
Open `posts.py` and add a new `Post(...)` instance to `_RAW_POSTS` (chronological ordering, `/`, `/posts`, topic counts, and prev/next navigation update automatically):

```python
    Post(
        id=9,
        title="Canonical Title of the New Post",
        summary=(
            "Concise 1-2 sentence summary shown on home, archive, meta description, and Open Graph."
        ),
        published=date(2026, 12, 4),
        tag="Short Tag Label",
        category="devops",  # Must match a key in TOPICS: "api", "disclosure", "crypto", "network", "mobile", "devops"
        read_time="6 min read",
        image="/static/post9/cover.png",  # Optional OG/Twitter preview image path (or "")
        featured=False,                   # Set True if highlighted with [Featured]
        toc=(                             # Optional: renders collapsible <details> Table of Contents
            ("section-one", "1. Section Heading"),
        ),
    ),
```
- **If the post starts a new domain:** Add a `Topic(slug=..., label=..., description=...)` entry to `TOPICS` in `posts.py`.

### Step 4 — Update Static Sitemap (`static/sitemap.xml`)
Because `/sitemap.xml` serves `static/sitemap.xml` directly from disk, manually add the new `<url>` entry and update `<lastmod>` on `/` and `/posts`:
```xml
  <url>
    <loc>/posts/{N}</loc>
    <lastmod>YYYY-MM-DD</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
```

### Step 5 — Update `AGENTS.md` Inventory
Update the *Existing Posts* list below (and *Active Topic Slugs* if a new topic was added).

### Current Inventory & Topic Categories
- **Existing Posts (`8` total, newest first):**
  - `8` (`2026-11-22`) — *Building Full-Stack Observability with Prometheus & Grafana* (`devops`, featured)
  - `7` (`2026-03-31`) — *Master API Key Exposure: Infrastructure-Wide Compromise* (`api`, featured)
  - `6` (`2026-02-14`) — *Encrypted File Sharing Website Vulnerability* (`crypto`, featured)
  - `1` (`2025-11-29`) — *Critical Information Disclosure Bug in Government Site* (`disclosure`, featured)
  - `2` (`2025-11-24`) — *College Wi-Fi Security Research: Evaluating MAC-Based Access Controls* (`network`)
  - `4` (`2024-08-15`) — *Security Assessment of University Mobile App* (`mobile`, no image)
  - `3` (`2024-07-28`) — *Exposed Corporate Data on File Sharing Platform* (`api`)
  - `5` (`2024-06-10`) — *Public Directory Exposure on Government Website* (`disclosure`)
- **Active Topic Slugs (`TOPICS` in `posts.py`):**
  - `api` → *Web & APIs*
  - `disclosure` → *Disclosures*
  - `crypto` → *Cryptography*
  - `network` → *Networking*
  - `mobile` → *Mobile AppSec*
  - `devops` → *Systems & DevOps*

### Step 6 — Verify After Adding a Post
1. Run syntax check: `.venv/bin/python -m py_compile app.py posts.py` (or `python3 -m py_compile app.py posts.py`).
2. Start server (`uvicorn app:app --reload` or via FastAPI `TestClient`) and check:
   - `GET /` and `GET /posts` list the post in chronological order.
   - `GET /posts?topic={category}` includes the post.
   - `GET /posts/{N}` returns `200`, valid JSON-LD, working TOC fragment anchors (`#id`), and all `/static/post{N}/*` media return `200`.
   - `GET /sitemap.xml` includes `/posts/{N}`.

---

## 6. Local Development & Verification

- **Run locally** (via `.venv` / `uv` or Python 3.12+ with `requirements.txt`):
  ```bash
  uv run uvicorn app:app --host 0.0.0.0 --port 8000 --reload
  # or
  .venv/bin/python app.py
  ```
- **Smoke checks after edits:**
  - Compile check: `python3 -m py_compile app.py posts.py`
  - Test HTTP routes (`/` → `200`, `/posts` → `200`, `/posts?topic=<slug>` → `200`, `/posts/1`..`/posts/N` → `200`, `/posts/9999` → `404`, `/about` → `200`, `GET`/`POST /contact` → `200`, `/robots.txt` → `200`, `/sitemap.xml` → `200`).
  - Verify static media referenced in HTML exist under `static/` and check mobile (`375px`), tablet (`768px`), desktop (`1440px`), and CSS-disabled rendering.

---

## 7. Documentation Maintenance Rules (`AGENTS.md`)

`AGENTS.md` is a **living document**. Every AI coding agent working in this repository MUST follow these rules:

1. **Structural or architectural changes:** Update `AGENTS.md` in the same task whenever files are added, renamed, or deleted; routes, middleware, or dependencies change; or templating/data storage conventions change.
2. **Blog additions & content evolution:**
   - Every new post MUST update the *Existing Posts* inventory summary in Section 5 (and keep `static/sitemap.xml` updated).
   - If a new post introduces a **new topic slug**, **new media/content convention**, **new `Post` field**, or **changes how posts are authored/registered**, update Section 5 immediately.
3. **Keep `AGENTS.md` truthful:** Only document file paths, symbols, commands, and conventions directly verified in the repository. Never leave stale instructions behind after refactoring.
