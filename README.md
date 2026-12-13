<a id="readme-top"></a>

<div align="center">

[![CI Status][ci-shield]][ci-url]
[![Version][version-shield]][repo-url]
[![Python 3.9+][python-shield]][python-url]
[![Pydantic v2][pydantic-shield]][pydantic-url]
[![Gemini 2.5 Flash][gemini-shield]][gemini-url]
[![Ruff Checked][ruff-shield]][ruff-url]
[![Pytest 46 Passing][pytest-shield]][tests-url]
[![Modularity Guard][modularity-shield]][modularity-url]
[![License: MIT][license-shield]][license-url]

<h1>blog-toolkit</h1>

<p>
  <strong>Domain-agnostic bilingual SEO/AEO content engine, editorial planner, multi-surface cannibalization gatekeeper, and Next.js/Markdown/JSON publisher powered by Gemini AI.</strong>
</p>

<p>
  <a href="#production-case-study-bilingual-local-laundromat"><strong>Production Results »</strong></a>
  ·
  <a href="#architecture">Architecture</a>
  ·
  <a href="#full-cli-reference">Full CLI Reference</a>
  ·
  <a href="graph/GRAPH_REPORT.md">Knowledge Graph</a>
  ·
  <a href="index.md">Wiki Index</a>
  ·
  <a href="https://github.com/rojasdali/blog-toolkit/issues">Report Bug</a>
  ·
  <a href="https://github.com/rojasdali/blog-toolkit/issues">Request Feature</a>
</p>

</div>

---

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#about-the-project">About The Project</a></li>
    <li><a href="#production-case-study-bilingual-local-laundromat">Production Case Study (Bilingual Local Laundromat)</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#setup">Setup</a></li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#quickstart-laundromat-example">Quickstart (Laundromat Example)</a></li>
        <li><a href="#verification--quality-gates">Verification &amp; Quality Gates</a></li>
        <li><a href="#full-cli-reference">Full CLI Reference</a></li>
        <li><a href="#python-sdk--exports">Python SDK &amp; Exports</a></li>
      </ul>
    </li>
    <li><a href="#stack">Stack</a></li>
    <li><a href="#folder-structure">Folder Structure</a></li>
    <li><a href="#knowledge-graph--ai-agent-skills">Knowledge Graph &amp; AI-Agent Skills</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
  </ol>
</details>

---

## About The Project

**`blog-toolkit`** unifies editorial calendar planning, Google Search Console (GSC) striking-distance topic discovery, bilingual (`ES` + `EN`) structured article synthesis, multi-surface cannibalization detection, authentic brand photo matching, and Next.js/Markdown/JSON publishing behind a single configurable `BrandRuleset` abstraction. Whether publishing for a neighborhood laundromat, local service brand, or niche publication, every generated article enforces strict brand facts, high-density Answer Engine Optimization (AEO) blocks, zero duplicate URL slugs, and zero synthetic AI photography.

| Capability Layer | Key Mechanisms & Enforced Guards (`src/blog_toolkit/` verified) |
| :--- | :--- |
| **Brand Rulesets & Guardrails** | `BrandRuleset` (`BrandProfile` alias) loads reusable JSON/Python presets with brand voice, geographic entities, pricing facts, cutoff times, category taxonomy, and deduplicated `forbidden_terms` / `forbidden_phrases`; `strict_aeo=True` validates 42–58 char mobile SERP titles and `>= 3` AEO `key_takeaways` (`>= 20` chars each) per locale |
| **1–2x/Week Editorial Planner** | `ContentPlanner` schedules balanced publication dates (`posts_per_week`, default `1.5`), rotates categories against unserved demand pools (`RETAIL_TOPICS`, `B2B_AND_CARE_TOPICS`), and prioritizes live GSC striking-distance queries (`position 8.0–25.0`, `impressions >= 3`) |
| **Multi-Surface Cannibalization Gatekeeper** | `ContentDeduplicator` + `check_topic_against_surfaces()` compute bilingual ES/EN stopword-stripped Jaccard similarity across existing blog posts, commercial service pillars, and neighborhood landing pages (slug `>= 0.50`, title `>= 0.40`, keyword `>= 0.45`, multi-surface gatekeeper `>= 0.35`), paired with post-generation `sanitize_post_keywords()` |
| **Bilingual Parallel Synthesis** | `GeminiClient` + `BlogGenerator` generate native Spanish and English `PostLocaleContent` side-by-side (`title`, `slug`, `excerpt`, `key_takeaways`, structured `BlogSection` headings/paragraphs/bullets/callouts) with deprecated model ID auto-healing (`gemini-2.5-flash`) |
| **Authentic Photo Matching (`Zero Fake AI`)** | `ImageCatalog` + `ImageMatcher` strictly resolve post photography from a curated local catalog of real store/team/equipment photos (`resolve_authentic_image`, `validate_image_path`), rejecting uncataloged or AI-generated image paths and deprioritizing already-used photos |
| **Multi-Format Exporters & `/llms.txt` Sync** | `TypeScriptExporter` (type-safe Next.js module append/export), `MarkdownExporter` (YAML frontmatter), `JsonExporter`, plus `sync_post_to_llms_txt()` keeping bilingual `/llms.txt` AI discovery endpoints in sync |
| **Agent-Ready CLI & Knowledge Graph** | `blog-toolkit` (`--json` mode on every subcommand: `plan`, `generate`, `curate`, `check-topic`), bundled `.agents/skills/blog-toolkit/SKILL.md`, and deterministic `scripts/build_graph.py` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Production Case Study: Bilingual Local Laundromat

To ground how **`blog-toolkit`** performs in production, the metrics below come from an **anonymized single-location bilingual neighborhood laundromat** in South Florida operating across self-service coin laundry, same-day wash-and-fold, oversized comforter care, and commercial B2B accounts (`2025-04` – `2026-12`).

### 1. Publishing Output & Content Footprint

| Metric | Production Verified Value | Notes |
| :--- | :--- | :--- |
| **Published Bilingual Corpus** | **`57` posts (`114` ES + EN article pages)** | Compiled into a `234 KB` type-safe Next.js TypeScript store (`2025-04-15` → `2026-11-10`) |
| **Editorial Taxonomy** | **`6` balanced categories** | `wash-and-fold`, `comforters`, `self-service`, `commercial`, `care-guides`, `tips-and-life` |
| **Media & Slug Hygiene** | **`0` AI images · `0` duplicate slugs** | Every post paired with verified store/equipment photography via `ImageMatcher` |

### 2. Google Search Console Organic Trajectory (`91`-Day Live API Readout)

Over a continuous 91-day window (`Sep–Dec 2026`), structured bilingual content plus striking-distance topic targeting drove a **nearly `4×` acceleration in daily organic impressions**:

| Period | Window | Organic Impressions | Daily Pace (Impr/Day) | Organic Clicks | Notable Progression |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Sep 2026** | `19` days | `2,795` | `147 / day` | `17` | Baseline bilingual indexation (`avg pos 13.4`) |
| **Oct 2026** | `31` days | `5,464` | `176 / day` (`+19.7%`) | `26` (`+52.9%` MoM) | Striking-distance articles begin indexing (`avg pos 16.2`) |
| **Nov 2026** | `30` days | `8,806` | `294 / day` (`+66.5%` MoM) | `39` (`+50.0%` MoM) | **`+129%` clicks vs Sep** across Spanish + English queries (`avg pos 17.5`) |
| **Dec 2026** | `11` days *(partial)* | `6,342` | **`577 / day`** (**`3.9×` vs Sep**) | `11` | High-intent long-tail impression surge continuing into December |
| **91-Day Total** | **`Sep–Dec 2026`** | **`23,407`** | **`257 / day`** | **`93`** | Surfacing bottom-of-funnel striking queries (e.g. `"lavado por libra"` pos `8.4`, `"lavado cortinas black out"` pos `24.3`) |

### 3. GA4 Organic & AI-Assistant (AEO) Discovery (`Sep–Dec 2026`)

| Channel / Signal | Observed Production Metrics (Live GA4 Data API) |
| :--- | :--- |
| **Organic Search Growth** | Grew **`11.8×`** from Sep (`4` sessions) → Oct (`28` sessions) → Nov (`47` sessions, `+67.9%` MoM), hitting **`57.4%` engagement rate** and **`17` organic key conversion events** (`1` Sep → `5` Oct → `7` Nov → `4` in first 13 days of Dec) |
| **AI Assistant / AEO Referrals (`chatgpt.com`)** | **`7` AI-referred sessions** (`3` Oct, `4` Nov) at **`75%–100%` engagement rate**, producing **`3` key conversion events** (**`42.9%`** session-to-conversion rate) via `/llms.txt` + structured AEO takeaways |
| **Content Breadth** | **`32+` distinct bilingual blog URLs** earned live traffic across king-size comforter guides, blackout curtain care, baby hypoallergenic wash-and-fold, commercial uniform service, and detergent comparisons |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Architecture

```mermaid
flowchart LR
    GSC["GSC Telemetry (pos 8.0–25.0) & BrandRuleset (JSON)"] --> PLAN["ContentPlanner & Multi-Surface Gatekeeper (Jaccard)"]
    PLAN --> GEN["BlogGenerator (Gemini 2.5 Flash ES/EN)"]
    CAT["ImageCatalog (Real Store Photos)"] --> MATCH["ImageMatcher (Zero Fake AI Policy)"]
    MATCH --> GEN
    GEN --> VAL["Validator (Brand Guardrails, strict_aeo, Keyword Sanitizer)"]
    VAL --> EXP["Exporters (Next.js TS, YAML Markdown, JSON) + /llms.txt Sync"]
```

- **Strict Modularity & Complexity Contract (`tests/test_modularity.py`)**: Every source module in `src/blog_toolkit/` is enforced to stay strictly `< 120` lines with cyclomatic complexity `<= 10`.
- **Zero Fake AI Policy (`tests/test_zero_fake_ai.py`)**: `ImageMatcher` validates every candidate image path against `ImageCatalog`; uncataloged or AI-generated image paths raise `ValueError` instead of shipping fabricated visuals.
- **Stopword-Aware Bilingual Deduplication**: `normalize_tokens()` strips Spanish and English stopwords plus plural suffixes before evaluating Jaccard similarity across blog posts, commercial service pillars, and local landing pages.
- **Resilient Model Resolution**: `resolve_gemini_model()` automatically heals retired/deprecated Gemini model IDs to `gemini-2.5-flash` (`DEFAULT_GEMINI_MODEL`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Setup

### Prerequisites

- **Python `3.9+`** (GitHub Actions CI matrix verified on `3.10`, `3.11`, `3.12`)
- A **Google Gemini API key** (`google-genai`)
- Optional: **Google Search Console** read-only credentials (`GSC_SERVICE_ACCOUNT_JSON` or `GOOGLE_APPLICATION_CREDENTIALS`) for live striking-distance query harvesting

### Installation

```bash
git clone https://github.com/rojasdali/blog-toolkit.git
cd blog-toolkit
pip install -e .
```

<details>
  <summary>Environment Configuration (<code>.env</code>)</summary>

Copy `.env.example` to `.env` in your working directory (all variables are read dynamically via `ToolkitConfig` and `gsc_loader`):

| Variable | Required | Description & Default Behavior |
| :--- | :---: | :--- |
| `GEMINI_API_KEY` | Yes | Google Gemini API key used by `GeminiClient` for structured bilingual post synthesis |
| `GEMINI_MODEL` | No | Overrides default Gemini model (`gemini-2.5-flash`; deprecated IDs auto-heal to `gemini-2.5-flash`) |
| `BLOG_TOOLKIT_PRESET` | No | Default brand preset slug (`default` or a custom JSON preset in `presets/`) |
| `BLOG_TOOLKIT_SYNC_PATH` | No | Destination path for curated Next.js TypeScript post array synchronization |
| `GSC_SITE_URL` | No | Verified Google Search Console property URL (e.g. `https://example-laundry.com/`) |
| `GSC_SERVICE_ACCOUNT_JSON` | No | Inline JSON string for a GSC read-only service account (`webmasters.readonly`) |
| `GOOGLE_APPLICATION_CREDENTIALS` | No | File path fallback for Google Cloud service-account JSON credentials |

</details>

<details>
  <summary>Example Laundromat Brand Ruleset (<code>presets/laundromat.json</code>)</summary>

Drop a domain JSON file into `presets/` or load it via `BrandRuleset.from_file("presets/laundromat.json")`:

```json
{
  "brand_name": "Sunset Wash & Fold",
  "tagline": "Same-Day Drop-Off, 65-lb Giant Washers & Commercial Linen Care",
  "brand_voice": "Warm, neighborly, practical, bilingual clarity with exact pricing and turnaround facts.",
  "target_audience": "Local families, apartment renters, busy professionals, and commercial hospitality/vacation-rental operators.",
  "location_context": {
    "address": "4820 Sunset Palm Blvd",
    "city": "Miami",
    "state": "FL",
    "zip": "33143",
    "landmark": "Sunset Corner Plaza",
    "parking": "Free front-door parking lot for loading & unloading baskets",
    "hours": "Open Daily 7:00 AM - 10:00 PM",
    "neighborhoods_served": ["Coral Gables", "South Miami", "Westchester"]
  },
  "services": [
    "Self-Service Coin & App Laundromat",
    "Same-Day Wash & Fold ($1.55/lb)",
    "King & Queen Oversized Comforter Wash (65-lb Heavy Duty)",
    "Commercial Linen & Vacation Rental Accounts"
  ],
  "pricing_facts": [
    "Wash & Fold starts at $1.55/lb (10-lb minimum)",
    "Same-day turnaround for orders dropped off before 11:00 AM"
  ],
  "cutoff_time": "11:00 AM",
  "forbidden_phrases": ["24 hours", "free pickup nationwide", "cheap detergent"],
  "primary_language": "es",
  "target_languages": ["es", "en"],
  "categories": [
    { "slug": "wash-and-fold", "label_es": "Lavado y Doblado", "label_en": "Wash & Fold" },
    { "slug": "comforters", "label_es": "Edredones", "label_en": "Comforters" },
    { "slug": "self-service", "label_es": "Autoservicio", "label_en": "Self-Service" },
    { "slug": "commercial", "label_es": "Comercial", "label_en": "Commercial" }
  ],
  "posts_per_week": 1.5
}
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Usage

### Quickstart (Laundromat Example)

Every subcommand supports `--json` for deterministic machine-readable output in CI or AI-agent workflows:

```bash
# 1. Check whether a candidate laundromat topic cannibalizes existing blog, pillar, or local pages
blog-toolkit check-topic "Same-Day Drop-Off Wash & Fold for King Comforters" \
  --site-root ../my-laundry-site \
  --threshold 0.35 \
  --json

# 2. Plan a 4-week editorial calendar (1-2x weekly cadence)
blog-toolkit plan --preset default --weeks 4

# 3. Generate a bilingual post and export directly to Next.js TypeScript (or md / json)
blog-toolkit generate \
  --topic "How to Wash King-Size Comforters in 65-lb Commercial Washers" \
  --category "comforters" \
  --preset default \
  --format ts \
  --out ../my-laundry-site/src/lib/blog/comforter-guide.ts
```

### Verification & Quality Gates

| Command | Scope (`Makefile` / `.github/workflows/ci.yml` verified) |
| :--- | :--- |
| `make lint` | `ruff check src/ tests/` (`0` lint warnings) |
| `make format` | `ruff format src/ tests/` |
| `make test` | `pytest tests/ -v` (**`46` offline tests** covering planner, deduplicator, AEO validator, Zero Fake AI, exporters, and modularity) |
| `make graph` | `python3 scripts/build_graph.py` (**`6` nodes, `16` edges, `0` orphans**) |
| `make check` | Full gate (`ruff check` + `pytest`), matching GitHub Actions CI across Python `3.10`, `3.11`, and `3.12` |

> [!IMPORTANT]
> **Editorial & Architecture Invariants**: Generating synthetic placeholder image URLs is blocked at runtime under the Zero Fake AI Policy (`ImageMatcher.validate_image_path`), and CI/Pytest enforces strict modularity (`< 120` lines per `.py` module, cyclomatic complexity `<= 10`) on every commit.

<details id="full-cli-reference">
  <summary>Full CLI Reference (All <code>blog-toolkit</code> Subcommands &amp; Flags)</summary>

```text
blog-toolkit [--json] <subcommand> [options]
```

- **`blog-toolkit plan [--preset NAME] [--weeks INT] [--json]`**
  Generate a multi-week publishing schedule (`weeks` defaults to `4`) honoring `BrandRuleset.posts_per_week`, non-colliding slugs, and balanced categories.
- **`blog-toolkit generate --topic TEXT --category SLUG [--preset NAME] [--date YYYY-MM-DD] [--format ts|md|json] [--out PATH] [--json]`**
  Synthesize a bilingual ES + EN `BlogPost` using `GeminiClient`, match an authentic photo from `ImageCatalog`, run `sanitize_post_keywords()`, and serialize as Next.js TypeScript (`ts`), YAML-frontmatter Markdown (`md`), or structured `JSON` (`json`). Passing `--json` forces structured JSON output (`{"saved": ..., "slug": ...}` when `--out` is set).
- **`blog-toolkit curate [--site-root PATH] [--topic TEXT] [--category SLUG] [--date YYYY-MM-DD] [--json]`**
  End-to-end curation pipeline: inspects existing blog posts, commercial pillars, and neighborhood landing pages under `--site-root`, resolves an explicit topic or live GSC striking-distance query (`position 8.0–25.0`), generates & validates the bilingual post, writes it into the frontend store, and updates bilingual `/llms.txt` summaries.
- **`blog-toolkit check-topic [TOPIC] [--topic TEXT] [--site-root PATH] [--threshold FLOAT] [--json]`**
  Audit a proposed topic or slug against all existing site surfaces using token Jaccard similarity (`threshold` defaults to `0.35`). Exits `0` when approved or `1` when cannibalization risk exceeds `--threshold`.

</details>

<details id="python-sdk--exports">
  <summary>Python SDK &amp; Public Exports (<code>src/blog_toolkit/__init__.py</code>)</summary>

#### Public Package Exports (`__all__`)

- **Versioning**: `__version__` (`"0.2.1"`)
- **Configuration & Guardrails**: `BrandRuleset`, `BrandProfile`, `validate_post_content`
- **Domain Schemas**: `BlogPost`, `BlogSection`, `PostLocaleContent`
- **Generation, Planning & Imagery**: `BlogGenerator`, `ContentPlanner`, `ImageCatalog`
- **Additional Submodules**: `ImageMatcher` (`blog_toolkit.images.matcher`), `ContentDeduplicator` (`blog_toolkit.engine.deduplicator`), `TypeScriptExporter` / `MarkdownExporter` / `JsonExporter` (`blog_toolkit.exporters`), `check_topic_against_surfaces` (`blog_toolkit.adapters.topic_gatekeeper`)

#### End-to-End Python Example (Laundromat Workflow)

```python
from blog_toolkit import (
    BlogGenerator,
    BrandRuleset,
    ContentPlanner,
    ImageCatalog,
    validate_post_content,
)
from blog_toolkit.engine.types import GenerationRequest
from blog_toolkit.exporters.typescript_exporter import TypeScriptExporter

# 1. Load custom laundromat ruleset & real-store image catalog
ruleset = BrandRuleset.from_file("presets/laundromat.json")
catalog = ImageCatalog.from_list([
    {
        "path": "/images/blog/heavy-duty-65lb-washers.webp",
        "category": "comforters",
        "tags": ["comforter", "king", "65lb", "washer", "edredon"],
        "alt_es": "Lavadoras comerciales gigantes de 65 libras para edredones King",
        "alt_en": "65-lb heavy-duty commercial washers for king-size comforters",
    },
    {
        "path": "/images/blog/wash-fold-station.webp",
        "category": "wash-and-fold",
        "tags": ["wash", "fold", "doblado", "drop-off", "libra"],
        "alt_es": "Estación de lavado y doblado el mismo día",
        "alt_en": "Same-day wash and fold laundry counter",
    },
])

# 2. Plan a 4-week schedule and generate a bilingual post
planner = ContentPlanner(ruleset)
plan = planner.plan_calendar(weeks=4)

generator = BlogGenerator(ruleset, catalog=catalog)
post = generator.generate(
    GenerationRequest(
        topic="Washing King-Size Comforters Without Damaging Fill",
        category="comforters",
        target_keywords=["king comforter laundromat", "65 lb washer"],
    )
)

# 3. Validate brand & AEO compliance before exporting
issues = validate_post_content(post, ruleset, strict_aeo=True)
assert not issues, f"Validation failed: {issues}"

ts_module = TypeScriptExporter().export(post)
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Stack

| Layer | Technologies (`pyproject.toml` verified) |
| :--- | :--- |
| **Runtime & Packaging** | Python **3.9+** (CI verified `3.10`, `3.11`, `3.12`), `setuptools` (`src/` layout) |
| **Validation & Config** | `pydantic>=2.0.0` (strict domain schemas & ruleset validators), `python-dotenv>=1.0.0` |
| **AI & Search Telemetry** | `google-genai>=0.1.0` (`gemini-2.5-flash` structured JSON synthesis), `google-api-python-client>=2.100.0`, `google-auth>=2.22.0` (GSC `webmasters.readonly`) |
| **Quality & Dev Tooling** | `pytest` (`46` unit, modularity & policy tests), `ruff` (linting + formatting), GitHub Actions CI + local `githooks/pre-commit` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Folder Structure

```text
├── src/blog_toolkit/
│   ├── core/            # BrandRuleset, BlogPost schemas, ToolkitConfig
│   ├── engine/          # Gemini client, planner, deduplicator, GSC dynamic keywords, validator
│   ├── images/          # ImageCatalog & Zero Fake AI ImageMatcher
│   ├── exporters/       # Next.js TypeScript, YAML Markdown, JSON exporters
│   ├── adapters/        # GSC telemetry loader, topic gatekeeper & /llms.txt sync adapters
│   ├── presets/         # Default & domain-specific BrandRuleset presets
│   └── cli.py           # `--json`-first CLI (`plan`, `generate`, `curate`, `check-topic`)
├── presets/             # External JSON brand configuration templates (`default.json`, etc.)
├── examples/            # Standalone planning & post-generation automation scripts
├── scripts/             # Deterministic Knowledge Graph generator (`build_graph.py`)
├── wiki/ & graph/       # Markdown architecture wiki (`entities/`, `concepts/`, `systems/`) & Graph report
├── .agents/skills/      # Agent skill definition (`SKILL.md`)
└── tests/               # 46 Pytest specs incl. `test_modularity.py` & `test_zero_fake_ai.py`
```

<details>
  <summary>Detailed <code>src/blog_toolkit/</code> Module Map</summary>

```text
src/blog_toolkit/
  core/
    config.py            # Environment resolution & deprecated Gemini model self-healing
    ruleset.py           # BrandRuleset / BrandProfile Pydantic model + forbidden term deduplication
    types.py             # BlogPost, PostLocaleContent & BlogSection contracts
  engine/
    client.py            # Gemini API wrapper enforcing JSON output & fallback handling
    deduplicator.py      # ES/EN stopword-stripped Jaccard collision detector
    dynamic_keywords.py  # Striking-distance GSC keyword category/slug/topic synthesis
    generator.py         # Orchestrates prompt building, generation, image matching & keyword cleanup
    inspector.py         # Multi-surface TypeScript content & slug scanner
    keyword_sanitizer.py # Strips cannibalizing keywords against existing published posts
    planner.py           # Multi-week editorial calendar scheduler
    prompts.py           # System/user prompt builder injecting BrandRuleset & AEO constraints
    types.py             # PlannedTopic, ContentPlan, GenerationRequest & StrikingKeyword
    validator.py         # Forbidden-phrase & strict_aeo density auditor
  images/
    catalog.py           # ImageCatalog loader & lookup helpers
    matcher.py           # Zero Fake AI path validator & unused-photo resolver
    types.py             # ImageItem Pydantic model
  exporters/
    typescript_exporter.py / markdown_exporter.py / json_exporter.py
```

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Knowledge Graph & AI-Agent Skills

Architecture documentation, design invariants, and agent workflows live directly alongside the code:

- **Agent Skill**: [`.agents/skills/blog-toolkit/SKILL.md`](.agents/skills/blog-toolkit/SKILL.md) — ready-to-load skill instructions for autonomous planning and publishing agents.
- **Knowledge Graph Index**: [`index.md`](index.md) and [`graph/GRAPH_REPORT.md`](graph/GRAPH_REPORT.md) (`6` nodes, `16` edges, `0` orphans).
- **Wiki Concepts & Systems**: [`aeo-key-takeaways.md`](wiki/concepts/aeo-key-takeaways.md), [`authentic-photo-matching.md`](wiki/concepts/authentic-photo-matching.md), [`editorial-calendar.md`](wiki/systems/editorial-calendar.md), [`typescript-export.md`](wiki/systems/typescript-export.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Roadmap

- [x] Configurable `BrandRuleset` presets with forbidden-phrase enforcement & category taxonomies
- [x] Bilingual (`ES` + `EN`) parallel post synthesis via Gemini `2.5 Flash` + strict AEO density validation
- [x] Multi-surface Jaccard cannibalization gatekeeper & post-generation keyword sanitizer
- [x] Authentic photography matcher enforcing Zero Fake AI Policy + TypeScript / Markdown / JSON exporters
- [x] Google Search Console striking-distance query harvesting (`pos 8.0–25.0`) + `/llms.txt` parity sync
- [ ] First-class PyPI release & pluggable Anthropic / OpenAI synthesis backends

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

## Contributing

1. Fork or branch off `main` (`feat/<scope>`, `fix/<scope>`, `docs/<scope>`).
2. Ensure every new module stays strictly `< 120` lines with cyclomatic complexity `<= 10`.
3. Run `make check` (`ruff check src/ tests/ && pytest tests/ -v`) and verify all `46+` tests pass before opening a Pull Request.

---

## License

Distributed under the MIT License. Created by [Dali Rojas](https://github.com/rojasdali).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- REFERENCE BADGE LINKS -->
[ci-shield]: https://img.shields.io/github/actions/workflow/status/rojasdali/blog-toolkit/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI
[ci-url]: https://github.com/rojasdali/blog-toolkit/actions/workflows/ci.yml
[version-shield]: https://img.shields.io/badge/version-0.2.1-C2325D?style=for-the-badge
[repo-url]: https://github.com/rojasdali/blog-toolkit
[python-shield]: https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/downloads/
[pydantic-shield]: https://img.shields.io/badge/Pydantic-v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white
[pydantic-url]: https://docs.pydantic.dev/
[gemini-shield]: https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white
[gemini-url]: https://ai.google.dev/
[ruff-shield]: https://img.shields.io/badge/Ruff-checked-D7FF64?style=for-the-badge&logo=ruff&logoColor=black
[ruff-url]: https://docs.astral.sh/ruff/
[pytest-shield]: https://img.shields.io/badge/Pytest-46%20passing-10B981?style=for-the-badge&logo=pytest&logoColor=white
[tests-url]: tests/
[modularity-shield]: https://img.shields.io/badge/Modularity-%3C120%20LoC%20%C2%B7%20CC%E2%89%A410-14B8A6?style=for-the-badge
[modularity-url]: tests/test_modularity.py
[license-shield]: https://img.shields.io/badge/License-MIT-181525?style=for-the-badge
[license-url]: pyproject.toml
