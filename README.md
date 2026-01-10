# Three Marketeers

The complete marketing plugin suite for Claude Code. 7 specialized skills covering landing pages, competitive intelligence, SEO optimization, sales enablement, product launches, ABM campaigns, and programmatic content.

**Built for:** B2B SaaS teams, marketing agencies, and e-commerce brands.

## Installation

### Via Marketplace (Recommended)

```bash
/plugin marketplace add akhil-gautam/three-marketeers
```

### Manual Installation

```bash
git clone https://github.com/akhil-gautam/three-marketeers.git
/plugin add /path/to/three-marketeers
```

## Skills Overview

| Skill | Command | What It Does |
|-------|---------|--------------|
| [Landing Pages](#1-landing-pages) | `/landing-pages` | Create stunning websites with 5 design systems |
| [Battlecards](#2-competitive-battlecards) | `/battlecards` | Generate competitive intelligence battlecards |
| [SEO Optimizer](#3-seo--aeo-optimizer) | `/seo-optimize` | Analyze content for SEO + AI Engine Optimization |
| [Sales Content](#4-sales-enablement-content) | `/sales-content` | Generate persona-aware sales materials |
| [GTM Launch](#5-gtm-launch-command-center) | `/gtm-launch` | Plan and execute product launches |
| [ABM Personalize](#6-abm-personalization-engine) | `/abm-personalize` | Create account-personalized content at scale |
| [Programmatic SEO](#7-programmatic-seo) | `/programmatic-seo` | Generate unique pages at scale |

---

## 1. Landing Pages

Create stunning marketing websites with intentional design systems. No more generic templates.

### Usage

```
Build me a landing page for my SaaS product
```

### How It Works

1. **Style Discovery** — 5 questions determine the right aesthetic
2. **Design System Selection** — Scores answers to recommend best-fit system
3. **Code Generation** — Applies 50+ design tokens rigorously

### Design Systems

| System | Vibe | Best For |
|--------|------|----------|
| **Minimalist Monochrome** | Editorial luxury | Luxury brands, portfolios, agencies |
| **Warm & Editorial** | Magazine sophistication | SaaS, productivity, content platforms |
| **Dark Cinematic** | Tech product launch | Developer tools, premium software |
| **Playful & Colorful** | Joyful approachability | Consumer apps, EdTech, creative tools |
| **Brutalist Tech** | Raw authenticity | Indie hackers, open source |

---

## 2. Competitive Battlecards

Generate sales-ready competitive battlecards from competitor websites and internal context.

### Usage

```bash
/battlecards Notion                    # By competitor name
/battlecards https://competitor.com    # By URL
/battlecards Notion Coda --batch       # Multiple competitors
/battlecards --setup                   # Configure your product context
```

### Features

- **10 customizable sections:** Overview, positioning, pricing, strengths, weaknesses, objection handling, landmines, win/loss insights
- **Three output formats:** Markdown, styled HTML, JSON (for CRM integration)
- **Auto-fetches:** Competitor websites, pricing pages, G2/Capterra reviews
- **Product context:** Learn once, reuse for all battlecards

### Example Output

```
battlecards/
  notion/
    battlecard.md      # Human-readable
    battlecard.html    # Shareable
    battlecard.json    # For integrations
    sources.md         # Data freshness tracking
```

---

## 3. SEO + AEO Optimizer

Analyze content for traditional SEO and AI Engine Optimization (AEO). First-mover in optimizing for AI citations.

### Usage

```bash
/seo-optimize https://example.com/blog/article   # Analyze URL
/seo-optimize ./content/blog-post.md             # Analyze local file
/seo-optimize ./draft.md --keyword "saas pricing" # Override keyword
```

### Dual Scoring

| SEO Score (100pts) | AEO Score (100pts) |
|--------------------|--------------------|
| Title optimization | Entity clarity |
| Meta description | Factual density |
| Heading structure | FAQ presence |
| Content depth | Schema markup |
| Internal links | Source attribution |
| Readability | Concise summaries |

### Generated Improvements

- Schema markup (JSON-LD) ready to paste
- Title and meta description variants
- FAQ section suggestions
- Key takeaways block for AI citation
- Content gap recommendations

---

## 4. Sales Enablement Content

Generate persona-aware sales content on-demand. Solves the "65% of content goes unused" problem.

### Usage

```bash
/sales-content one-pager                     # Product one-pager
/sales-content email-sequence --persona cto  # Email sequence for CTO
/sales-content call-script discovery         # Discovery call script
/sales-content objection "too expensive"     # Handle specific objection
/sales-content demo-prep "Acme Corp"         # Account-specific prep
/sales-content follow-up demo                # Post-meeting email
```

### Content Types

| Type | Output |
|------|--------|
| `one-pager` | Single-page PDF-ready product overview |
| `email-sequence` | 3-5 email nurture/outreach sequence |
| `call-script` | Discovery, demo, or closing scripts |
| `objection` | Talk track for specific objections |
| `demo-prep` | Account research + customization notes |
| `follow-up` | Post-meeting email templates |

### Persona System

Define your buyer personas once, reference by name:

```bash
/sales-content --setup    # Define personas (CTO, CFO, etc.)
/sales-content one-pager --persona cto
```

Content adapts tone, pain points, and metrics per persona.

---

## 5. GTM Launch Command Center

Plan and execute product launches with structured checklists and content generation.

### Usage

```bash
/gtm-launch new "AI Feature"           # Start new launch
/gtm-launch new "Product X" --tier 1   # Major (Tier 1) launch
/gtm-launch checklist                  # View/update checklist
/gtm-launch content press-release      # Generate press release
/gtm-launch content blog-post          # Generate blog post
/gtm-launch status                     # Check progress
```

### Launch Tiers

| Tier | Use Case | Assets |
|------|----------|--------|
| **Tier 1** | Major product, rebrand | Full checklist, all content |
| **Tier 2** | Feature, campaign | Reduced checklist, blog + email |
| **Tier 3** | Minor update | Minimal checklist, changelog |

### Generated Content

- Launch brief with messaging framework
- Cross-functional checklist with owners
- Press release draft
- Blog post draft
- Email announcement
- Social posts (LinkedIn, Twitter/X)

---

## 6. ABM Personalization Engine

Generate hyper-personalized marketing content for target accounts. Democratizes $50K+ ABM platforms.

### Usage

```bash
/abm-personalize "Acme Corp"                      # Single account
/abm-personalize target-accounts.csv              # Batch from CSV
/abm-personalize "Acme Corp" --assets landing,email
/abm-personalize "Acme" "Beta" --cluster "FinTech B"  # Cluster similar accounts
```

### Personalization Tiers

| Tier | Depth | Volume |
|------|-------|--------|
| **1:1** | Deep — company-specific pain points, news, exec names | 1-10 accounts |
| **1:few** | Medium — industry + segment specific | 10-50 accounts |
| **1:many** | Light — industry/vertical level | 50+ accounts |

### Generated Assets

- Personalized landing page copy
- Personalized email sequences
- Personalized ad copy variants
- Auto-generated account research brief

---

## 7. Programmatic SEO

Generate unique, high-quality content at scale. Avoids the "thin content" trap that gets 98% of programmatic attempts deindexed.

### Usage

```bash
/programmatic-seo template integration           # Create template
/programmatic-seo generate integration data.csv  # Generate pages
/programmatic-seo preview integration "Salesforce"
/programmatic-seo audit ./pages/integrations/    # Check uniqueness
```

### Template Types

| Type | Use Case | Example |
|------|----------|---------|
| `location` | "{Product} in {City}" | Local SEO pages |
| `integration` | "{Product} + {Tool}" | Integration directory |
| `use-case` | "{Product} for {Use Case}" | Use case pages |
| `comparison` | "{Product} vs {Competitor}" | Comparison pages |

### Quality Enforcement

- **Uniqueness scoring** — Flags pages >40% similar
- **Minimum depth** — Word count requirements per section
- **Auto schema** — JSON-LD generated for each page
- **Audit command** — Check existing pages for issues

---

## Context Sharing

Skills share context to avoid duplicate setup:

```
.battlecards/context.json    ← Product info (name, differentiators)
.sales-content/context.json  ← Personas, objections, case studies
.abm/config.json             ← Base messaging for personalization
```

Run `/battlecards --setup` first — other skills inherit from it.

---

## Output Structure

```
your-project/
  battlecards/
    {competitor}/
  seo-reports/
    {content-slug}/
  sales-content/
    one-pagers/
    emails/
    scripts/
  launches/
    {launch-slug}/
  abm/
    {account-slug}/
```

---

## Why This Suite?

### Market Research Backed

Built from analysis of:
- Marketing automation market ($7.2B → $16B by 2030, 12-15% CAGR)
- Sales enablement statistics (65% content unused, 400+ hrs/year wasted searching)
- SEO shifts (AI Overviews reducing clicks 30%+, 33% of search now AI agents)
- ABM challenges ($50K+ platforms, personalization at scale impossible)

### Gaps Filled

| Pain Point | Plugin Solution |
|------------|-----------------|
| PMMs spend hours on manual competitor research | `/battlecards` |
| AI Overviews reducing organic traffic | `/seo-optimize` with AEO scoring |
| 65% of sales content goes unused | `/sales-content` with persona-awareness |
| Launch alignment is #1 GTM failure point | `/gtm-launch` with checklists |
| ABM personalization requires $50K+ tools | `/abm-personalize` |
| 98% of programmatic SEO gets deindexed | `/programmatic-seo` with uniqueness |

---

## Contributing

PRs welcome! Each skill is a standalone SKILL.md file:

```
skills/
  landing-pages/SKILL.md
  battlecards/SKILL.md
  seo-optimize/SKILL.md
  sales-content/SKILL.md
  gtm-launch/SKILL.md
  abm-personalize/SKILL.md
  programmatic-seo/SKILL.md
```

## License

MIT
