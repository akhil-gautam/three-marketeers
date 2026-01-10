---
name: battlecards
description: Generate competitive battlecards from competitor websites and internal context. Use this skill when users ask for competitive analysis, battlecards, competitor research, sales enablement content, or "why us vs them" materials.
license: MIT
---

# Competitive Battlecard Generator

Generate actionable, sales-ready competitive battlecards by combining real-time competitor data with your product context. Output in Markdown, HTML, and JSON formats.

## Input

The user provides:
- **Competitor identifier**: Name (e.g., "Notion") or URL (e.g., "notion.so")
- **Optional flags**:
  - `--batch`: Process multiple competitors in one run
  - `--setup`: Configure or update your product context
  - `--reset`: Clear saved product context
  - `--quick`: Generate only core sections (Overview, Pricing, Strengths, Weaknesses)

### Invocation Examples

```
/battlecards Notion
/battlecards https://competitor.com
/battlecards Notion Coda Slite --batch
/battlecards --setup
```

---

## First-Run Setup

Before generating battlecards, you need context about the user's product. Check for `.battlecards/context.json` in the project root.

**If no context exists**, run this setup flow:

### Setup Questions

Ask these questions one at a time:

**1. Product Name**
"What's your product called?"

**2. Website URL**
"What's your product's website URL?"

**3. One-Liner**
"Give me a one-sentence description of what your product does."

**4. Key Differentiators**
"What are your 2-3 key differentiators? What do you do better than anyone else?"

**5. Target Audience**
"Who's your ideal customer? (e.g., 'Series A-C B2B SaaS companies with 50-500 employees')"

### Save Context

Save responses to `.battlecards/context.json`:

```json
{
  "product_name": "Acme CRM",
  "website": "https://acme.com",
  "one_liner": "The CRM that actually helps you close deals",
  "differentiators": [
    "AI-powered deal scoring",
    "Native email integration",
    "5-minute setup, no implementation needed"
  ],
  "target_audience": "SMB sales teams (10-100 reps)",
  "created": "2026-01-10",
  "updated": "2026-01-10"
}
```

Confirm: "Got it! I've saved your product context. You won't need to enter this again. Run `/battlecards --setup` anytime to update it."

---

## Runtime Flow

### Step 1: Resolve Competitor

If user provided a name (not URL):
1. Use WebSearch to find the competitor's official website
2. Confirm with user: "I found [Competitor] at [URL]. Is this correct?"
3. If wrong, ask for the correct URL

### Step 2: Fetch Competitor Data

Fetch these pages using WebFetch (in parallel where possible):

| Page | URL Pattern | Purpose |
|------|-------------|---------|
| Homepage | `{domain}/` | Positioning, messaging, tagline |
| Pricing | `{domain}/pricing` | Tiers, pricing model |
| About | `{domain}/about` | Company info, team, mission |
| Product | `{domain}/product` or `/features` | Capabilities, features |
| Customers | `{domain}/customers` | Target audience signals |

**Supplemental sources** (fetch if available):
- G2: `https://www.g2.com/products/{product-slug}/reviews`
- Capterra: `https://www.capterra.com/software/{product-slug}`

**Handle failures gracefully:**
- If pricing page blocked/missing: Note "Pricing not publicly available"
- If any page fails: Continue with available data, note gaps in output

### Step 3: Section Selection

Present this selection prompt:

```
Which sections should I include in this battlecard?

1. [x] Company Overview - What they do, funding, size
2. [x] Positioning & Messaging - How they describe themselves
3. [x] Target Audience - Who they sell to
4. [x] Product & Features - Core capabilities, recent launches
5. [x] Pricing - Tiers, model, known discounts
6. [x] Strengths - Where they win, what customers love
7. [x] Weaknesses - Where they lose, common complaints
8. [x] Objection Handling - "Why not [competitor]?" responses
9. [ ] Landmines - Questions to ask that expose their weaknesses
10. [ ] Win/Loss Insights - Patterns from your deals (requires your input)

Options:
A) Use defaults (1-8) - Recommended
B) Select specific sections (enter numbers: 1,2,5,6,7)
C) Quick mode (1,5,6,7 only)
D) All sections (1-10, will ask for deal notes)
```

**If user selects Win/Loss Insights:**
"To generate win/loss insights, paste any relevant context - deal notes, call transcripts, or CRM notes. Type 'done' when finished."

### Step 4: Optional Additional Context

After fetching public data:

```
I've gathered public data on [Competitor]. Want to add any internal context?

A) Paste call transcript or deal notes
B) Paste internal competitive doc
C) Skip - use public data only
```

If user chooses A or B, collect their input until they type "done".

### Step 5: Generate Battlecard

Generate the battlecard using the templates below. Create all three output formats.

### Step 6: Save Output

Create output directory and files:

```
battlecards/
  {competitor-slug}/
    battlecard.md
    battlecard.html
    battlecard.json
    sources.md
```

Confirm completion: "Battlecard generated! Files saved to `battlecards/{competitor}/`"

---

## Section Templates

Use these templates for each section. Maintain this exact structure for consistency.

### Header (Always Include)

```markdown
# {Competitor} Battlecard

> **TL;DR:** {One-sentence competitive summary - where they're strong, where they're weak, and your key advantage}

| Generated | Last Fetch | Your Product | Confidence |
|-----------|------------|--------------|------------|
| {date} | {date} | {product_name} | {High/Medium/Low} |
```

**Confidence scoring:**
- **High**: Homepage + pricing + reviews all fetched successfully
- **Medium**: Homepage + one other source
- **Low**: Homepage only, or data older than 30 days

---

### 1. Company Overview

```markdown
## Company Overview

| Attribute | Value |
|-----------|-------|
| **Founded** | {year} |
| **Headquarters** | {city, country} |
| **Funding** | {total funding, last round} |
| **Employees** | {range, e.g., 100-200} |
| **Key People** | {CEO, notable leaders} |

**What they do:** {2-3 sentence description of the company and product}

**Recent news:** {Any notable recent developments - funding, acquisitions, pivots. "None found" if nothing recent}
```

---

### 2. Positioning & Messaging

```markdown
## Positioning & Messaging

**Tagline:** "{Their exact tagline from homepage}"

**How they describe themselves:**
> {Direct quote from their homepage or about page}

**Key value propositions:**
1. {Value prop 1}
2. {Value prop 2}
3. {Value prop 3}

**Messaging themes:**
- {Theme 1 - e.g., "Speed/efficiency focus"}
- {Theme 2 - e.g., "Enterprise-grade security"}
- {Theme 3}

**Brand personality:** {Professional/Playful/Technical/Enterprise/Startup-y}
```

---

### 3. Target Audience

```markdown
## Target Audience

**Primary ICP:** {Who they primarily sell to}

**Company signals:**
- Size: {SMB/Mid-market/Enterprise}
- Industry: {Verticals they focus on}
- Tech stack: {Integrations they highlight}

**Buyer personas:**
| Persona | Title | Pain points they address |
|---------|-------|-------------------------|
| {Persona 1} | {Title} | {Pain points} |
| {Persona 2} | {Title} | {Pain points} |

**Customer logos:** {Notable customers from their website}
```

---

### 4. Product & Features

```markdown
## Product & Features

**Core capabilities:**
| Category | Features |
|----------|----------|
| {Category 1} | {Feature list} |
| {Category 2} | {Feature list} |
| {Category 3} | {Feature list} |

**Recent launches:** {New features, products announced in last 6 months. "None found" if unknown}

**Integrations:** {Key integrations they promote}

**Platform availability:** {Web/Desktop/Mobile/API}
```

---

### 5. Pricing

```markdown
## Pricing

**Pricing model:** {Per seat/Usage-based/Flat rate/Hybrid}

**Tiers:**
| Tier | Price | Key Features | Limits |
|------|-------|--------------|--------|
| {Tier 1} | {Price} | {Features} | {Limits} |
| {Tier 2} | {Price} | {Features} | {Limits} |
| {Enterprise} | {Contact sales} | {Features} | {Limits} |

**Notable pricing tactics:**
- {Free trial length}
- {Annual discount %}
- {Known negotiation room}

**How this compares to {your_product}:**
{Brief comparison of pricing model and value}
```

---

### 6. Strengths

```markdown
## Strengths (Where They Win)

**Product strengths:**
- {Strength 1}: {Evidence/detail}
- {Strength 2}: {Evidence/detail}
- {Strength 3}: {Evidence/detail}

**Market strengths:**
- {Brand recognition, market share, partnerships}

**What customers love (from reviews):**
> "{Direct quote from G2/Capterra}"
> "{Another quote}"

**When they're the right choice:**
{Scenarios where the competitor genuinely is a better fit}
```

---

### 7. Weaknesses

```markdown
## Weaknesses (Where They Lose)

**Product weaknesses:**
- {Weakness 1}: {Evidence/detail}
- {Weakness 2}: {Evidence/detail}
- {Weakness 3}: {Evidence/detail}

**Market weaknesses:**
- {Gaps in their offering, market perception issues}

**Common complaints (from reviews):**
> "{Direct quote from G2/Capterra}"
> "{Another quote}"

**When they're NOT the right choice:**
{Scenarios where prospects should look elsewhere}
```

---

### 8. Objection Handling

This section requires your product context. Compare against the saved `.battlecards/context.json`.

```markdown
## Objection Handling

Use these responses when prospects bring up {Competitor}.

| Objection | Response |
|-----------|----------|
| "We're already using {Competitor}" | {Response acknowledging their investment, highlighting switching value} |
| "{Competitor} is cheaper" | {Response on total value, hidden costs, or specific advantages} |
| "{Competitor} has {feature} and you don't" | {Response - either you have it, it's coming, or why it doesn't matter} |
| "Everyone uses {Competitor}" | {Response on differentiation, specific fit for their needs} |
| "{Competitor} integrates with {tool}" | {Response on your integrations or workarounds} |

**Trap to avoid:** {What NOT to say about this competitor - could backfire}
```

---

### 9. Landmines

Questions for sales reps to ask that expose competitor weaknesses.

```markdown
## Landmines

Ask these questions to highlight {Competitor}'s weaknesses:

**On {weakness area 1}:**
> "How do you currently handle {specific scenario where they struggle}? What's your workaround?"

**On {weakness area 2}:**
> "Have you experienced {known pain point}? How often does that come up?"

**On {weakness area 3}:**
> "What happens when you need to {thing they can't do well}?"

**On pricing/value:**
> "When you factor in {hidden cost}, how does the total compare?"

**Timing tip:** {When in the sales process to deploy these questions}
```

---

### 10. Win/Loss Insights

Only include if user provides deal notes/transcripts.

```markdown
## Win/Loss Insights

Based on your provided deal notes:

**Why we won against {Competitor}:**
- {Pattern 1 from wins}
- {Pattern 2 from wins}
- {Pattern 3 from wins}

**Why we lost to {Competitor}:**
- {Pattern 1 from losses}
- {Pattern 2 from losses}

**Key decision factors:**
| Factor | Our Win Rate | Notes |
|--------|--------------|-------|
| {Factor 1} | {High/Medium/Low} | {Context} |
| {Factor 2} | {High/Medium/Low} | {Context} |

**Recommended plays:**
{Specific tactics based on win/loss patterns}
```

---

## Output Formats

### Markdown (`battlecard.md`)

Use the templates above directly. This is the primary human-readable format.

### HTML (`battlecard.html`)

Generate a self-contained HTML file with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{Competitor} Battlecard</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      line-height: 1.6;
      max-width: 900px;
      margin: 0 auto;
      padding: 2rem;
      color: #1a1a1a;
    }
    h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    h2 {
      font-size: 1.25rem;
      margin-top: 2rem;
      margin-bottom: 1rem;
      padding-bottom: 0.5rem;
      border-bottom: 2px solid #e5e5e5;
    }
    .tldr {
      background: #f8f9fa;
      border-left: 4px solid #0066cc;
      padding: 1rem;
      margin: 1rem 0;
      font-style: italic;
    }
    .meta-table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
      font-size: 0.9rem;
    }
    .meta-table td, .meta-table th {
      padding: 0.5rem;
      border: 1px solid #e5e5e5;
    }
    .meta-table th { background: #f8f9fa; text-align: left; }
    table { width: 100%; border-collapse: collapse; margin: 1rem 0; }
    td, th { padding: 0.75rem; border: 1px solid #e5e5e5; text-align: left; }
    th { background: #f8f9fa; font-weight: 600; }
    blockquote {
      border-left: 3px solid #ccc;
      padding-left: 1rem;
      margin: 1rem 0;
      color: #555;
    }
    ul, ol { margin: 1rem 0; padding-left: 1.5rem; }
    li { margin: 0.5rem 0; }
    .section { margin-bottom: 2rem; }
    .copy-btn {
      background: #0066cc;
      color: white;
      border: none;
      padding: 0.25rem 0.5rem;
      border-radius: 4px;
      cursor: pointer;
      font-size: 0.75rem;
      float: right;
    }
    .copy-btn:hover { background: #0052a3; }
    .strength { color: #16a34a; }
    .weakness { color: #dc2626; }
    @media print {
      body { padding: 1rem; }
      .copy-btn { display: none; }
    }
  </style>
</head>
<body>
  <!-- Convert markdown content to HTML here -->
  <!-- Include copy-to-clipboard buttons on Objection Handling and Landmines sections -->
  <script>
    function copyToClipboard(text, btn) {
      navigator.clipboard.writeText(text);
      btn.textContent = 'Copied!';
      setTimeout(() => btn.textContent = 'Copy', 2000);
    }
  </script>
</body>
</html>
```

### JSON (`battlecard.json`)

Structured data for CRM/tool integration:

```json
{
  "meta": {
    "competitor": "{name}",
    "competitor_url": "{url}",
    "generated": "{ISO date}",
    "last_fetch": "{ISO date}",
    "your_product": "{product_name}",
    "confidence": "high|medium|low",
    "version": "1.0"
  },
  "tldr": "{summary}",
  "sections": {
    "company_overview": {
      "founded": "{year}",
      "headquarters": "{location}",
      "funding": "{amount}",
      "employees": "{range}",
      "description": "{text}"
    },
    "positioning": {
      "tagline": "{text}",
      "value_props": ["{prop1}", "{prop2}"],
      "themes": ["{theme1}", "{theme2}"]
    },
    "target_audience": {
      "primary_icp": "{description}",
      "company_size": "{SMB|Mid-market|Enterprise}",
      "industries": ["{industry1}", "{industry2}"],
      "personas": [
        {"title": "{title}", "pain_points": "{text}"}
      ]
    },
    "pricing": {
      "model": "{per-seat|usage|flat}",
      "tiers": [
        {"name": "{tier}", "price": "{price}", "features": ["{f1}", "{f2}"]}
      ]
    },
    "strengths": [
      {"point": "{strength}", "evidence": "{detail}"}
    ],
    "weaknesses": [
      {"point": "{weakness}", "evidence": "{detail}"}
    ],
    "objection_handling": [
      {"objection": "{text}", "response": "{text}"}
    ],
    "landmines": [
      {"area": "{weakness area}", "question": "{text}"}
    ],
    "win_loss": {
      "win_reasons": ["{reason1}", "{reason2}"],
      "loss_reasons": ["{reason1}", "{reason2}"]
    }
  },
  "sources": [
    {"url": "{url}", "fetched": "{ISO date}", "type": "homepage|pricing|review"}
  ]
}
```

### Sources (`sources.md`)

```markdown
# Sources for {Competitor} Battlecard

Generated: {date}

## Web Sources Fetched
| URL | Type | Fetched | Status |
|-----|------|---------|--------|
| {url} | Homepage | {date} | Success |
| {url} | Pricing | {date} | Success |
| {url} | G2 Reviews | {date} | Success |

## User-Provided Context
- {Description of what user provided, if any}

## Data Freshness
- Oldest source: {date}
- Recommended refresh: {date + 30 days}
```

---

## Tone & Style Guidelines

**Voice:**
- Professional but direct - no fluff
- Factual, not speculative - mark uncertain info as "unverified" or "estimated"
- Actionable for sales reps - every section should help close deals
- Scannable - use tables, bullets, clear headers

**Objectivity:**
- Be honest about competitor strengths - credibility matters
- Don't trash-talk - focus on factual differentiation
- Include "when they're the right choice" - shows maturity

**Formatting:**
- Keep TL;DR to one sentence
- Use tables for comparisons
- Use blockquotes for direct quotes from reviews
- Bold key terms and names

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Competitor name not found | "I couldn't find '{name}'. Did you mean {suggestions}? Or provide the URL directly." |
| Website unreachable | "I couldn't reach {url}. Check the URL or try again later." |
| Pricing page blocked | Include section with: "Pricing not publicly available. Contact their sales team or check G2 for reported pricing." |
| No reviews found | Skip review quotes, note: "No G2/Capterra reviews found." |
| Stale context (>30 days) | "Your product context is {X} days old. Run `/battlecards --setup` to update it." |

---

## Batch Mode

When `--batch` flag is used:

1. Parse all competitor names/URLs from input
2. Run setup check once (not per competitor)
3. Ask section selection once (apply to all)
4. Process competitors sequentially (parallel fetching within each)
5. Create separate output directories for each
6. Summary at end:

```
Batch complete! Generated battlecards for:
- Notion: battlecards/notion/
- Coda: battlecards/coda/
- Slite: battlecards/slite/

Run time: {X} minutes
```

---

## Quick Mode

When `--quick` flag is used:

Skip section selection. Generate only:
1. Company Overview
2. Pricing
3. Strengths
4. Weaknesses

Output note: "Quick mode battlecard. Run without `--quick` for full analysis including objection handling and landmines."
