---
name: programmatic-seo
description: Generate unique, high-quality content at scale for programmatic SEO. Creates pages for locations, integrations, use cases, and comparisons. Use when users need to create many similar pages without thin content penalties.
license: MIT
---

# Programmatic SEO Content Generator

Generate unique, substantive content at scale for programmatic SEO pages. Avoids the "thin content" trap that gets 98% of programmatic attempts deindexed.

## The Problem This Solves

Most programmatic SEO fails because:
- Template filling produces duplicate/thin content
- No unique value per page
- Google deindexes 98% within months

This skill generates **genuinely unique content** for each variation while maintaining consistency.

## Input

**Commands:**

| Command | Description |
|---------|-------------|
| `template {type}` | Create a new page template |
| `generate {template} {data.csv}` | Generate pages from data |
| `preview {template} {sample}` | Preview single page |
| `audit {directory}` | Check pages for uniqueness |
| `--dry-run` | Preview without creating files |

### Examples

```
/programmatic-seo template location
/programmatic-seo template integration
/programmatic-seo template use-case
/programmatic-seo template comparison
/programmatic-seo generate location cities.csv
/programmatic-seo preview integration "Salesforce"
/programmatic-seo audit ./pages/integrations/
```

---

## Template Types

### 1. Location Pages

**Use case:** "{Product} in {City}" or "{Service} near {Location}"

**Data CSV:**
```csv
city,state,population,local_stat,local_context
Austin,TX,1000000,47%,"tech hub with growing startup scene"
Denver,CO,750000,38%,"outdoor-focused workforce"
```

**Unique elements per page:**
- City-specific statistics
- Local industry context
- Regional pain points
- Local case study or testimonial
- Nearby alternatives mentioned
- Local regulatory/compliance notes

### 2. Integration Pages

**Use case:** "{Product} + {Integration}" or "{Product} {Integration} Integration"

**Data CSV:**
```csv
integration,category,use_case,popularity,setup_time
Salesforce,CRM,sync contacts and deals,high,15 min
Slack,Communication,get notifications,high,5 min
Zapier,Automation,connect to 5000+ apps,medium,10 min
```

**Unique elements per page:**
- Integration-specific benefits
- Actual setup steps (not generic)
- Specific data that syncs
- Real use case scenarios
- Common questions for this integration
- Alternative integrations comparison

### 3. Use Case Pages

**Use case:** "{Product} for {Use Case}" or "How to {Use Case} with {Product}"

**Data CSV:**
```csv
use_case,persona,pain_point,outcome,features_used
lead scoring,sales managers,prioritizing leads manually,2x qualified meetings,AI scoring + CRM sync
pipeline forecasting,VP Sales,inaccurate forecasts,90% forecast accuracy,analytics + historical data
```

**Unique elements per page:**
- Specific persona and their challenges
- Step-by-step how product solves it
- Features specifically relevant
- Metrics and outcomes
- Before/after scenario
- Related use cases

### 4. Comparison Pages

**Use case:** "{Product} vs {Competitor}" or "{Product} Alternative to {Competitor}"

**Data CSV:**
```csv
competitor,category,their_strength,their_weakness,our_advantage
Competitor A,Enterprise,brand recognition,complexity,ease of use
Competitor B,SMB,price,limited features,better value
```

**Unique elements per page:**
- Honest competitor strengths
- Specific feature comparisons
- Use case fit analysis
- Migration path
- Pricing comparison (if public)
- Customer switch stories

---

## Template Creation

### Command: `/programmatic-seo template {type}`

Interactive template builder:

**Step 1: Define structure**
```
What's the URL pattern?
> /integrations/{integration-slug}

What's the title pattern?
> {Product} + {Integration}: Complete Integration Guide

What's the meta description pattern?
> Learn how to connect {Product} with {Integration}. Step-by-step setup, use cases, and tips. {setup_time} setup.
```

**Step 2: Define sections**
```
What sections should each page have?

1. [x] Hero (intro paragraph)
2. [x] What is {variable}? (context section)
3. [x] Why integrate? (benefits)
4. [x] How to set up (steps)
5. [x] Use cases (scenarios)
6. [x] FAQ (questions)
7. [x] Related pages (internal links)
8. [ ] Pricing (optional)
9. [ ] Alternatives (optional)
```

**Step 3: Define uniqueness requirements**
```
For each section, what makes it unique per page?

Hero: Must mention specific integration name + primary use case
What is: Pull actual description of the integration (not generic)
Benefits: List 3 specific benefits for THIS integration
Setup: Actual steps specific to this integration
Use cases: 2-3 scenarios specific to this integration's data/features
FAQ: Questions specific to this integration
```

### Template Output

Saved to `.programmatic-seo/templates/{type}.json`:

```json
{
  "name": "integration",
  "url_pattern": "/integrations/{slug}",
  "title_pattern": "{product} + {integration}: Complete Integration Guide",
  "meta_pattern": "Learn how to connect {product} with {integration}. {setup_time} setup.",
  "sections": [
    {
      "id": "hero",
      "name": "Introduction",
      "required": true,
      "uniqueness": "Must mention integration name + primary use case",
      "word_count": "100-150"
    },
    {
      "id": "what_is",
      "name": "What is {integration}?",
      "required": true,
      "uniqueness": "Actual description of integration, not generic",
      "word_count": "100-150",
      "research": true
    },
    {
      "id": "benefits",
      "name": "Why Connect {product} with {integration}",
      "required": true,
      "uniqueness": "3 benefits specific to this integration's data/capabilities",
      "word_count": "200-300"
    },
    {
      "id": "setup",
      "name": "How to Set Up",
      "required": true,
      "uniqueness": "Actual steps for this specific integration",
      "word_count": "300-500",
      "format": "numbered_steps"
    },
    {
      "id": "use_cases",
      "name": "Use Cases",
      "required": true,
      "uniqueness": "2-3 scenarios specific to this integration",
      "word_count": "200-300",
      "format": "subsections"
    },
    {
      "id": "faq",
      "name": "FAQ",
      "required": true,
      "uniqueness": "Questions specific to this integration",
      "word_count": "200-300",
      "format": "qa",
      "schema": "FAQPage"
    },
    {
      "id": "related",
      "name": "Related Integrations",
      "required": true,
      "uniqueness": "Link to same-category integrations",
      "word_count": "50-100",
      "internal_links": true
    }
  ],
  "schema_types": ["Article", "FAQPage", "HowTo"],
  "created": "2026-01-10"
}
```

---

## Content Generation

### Command: `/programmatic-seo generate {template} {data.csv}`

**Process:**

1. **Load template** from `.programmatic-seo/templates/`
2. **Read data CSV** - validate required columns
3. **For each row:**
   - Research if section requires it (e.g., "What is {integration}?")
   - Generate unique content per section
   - Calculate uniqueness score
   - Generate schema markup
   - Save to output directory
4. **Generate index/hub page** linking all generated pages
5. **Output summary report**

### Uniqueness Enforcement

For each page, the skill:

1. **Generates genuinely unique content** - not template filling
2. **Calculates uniqueness score:**
   - Compares against other generated pages
   - Flags if >40% similarity to another page
   - Requires minimum unique word count per section
3. **Adds unique value:**
   - Section-specific research
   - Data-driven insights
   - Integration-specific details

### Page Output

Each page saved as `{output-dir}/{slug}.md`:

```markdown
---
title: "{Product} + Salesforce: Complete Integration Guide"
description: "Learn how to connect {Product} with Salesforce. Step-by-step setup, use cases, and tips. 15-minute setup."
slug: salesforce
template: integration
generated: 2026-01-10
uniqueness_score: 87
---

# {Product} + Salesforce Integration

{Unique hero paragraph about Salesforce integration specifically}

## What is Salesforce?

{Actual description of Salesforce - researched, not generic}

Salesforce is the world's leading CRM platform, used by over 150,000 companies...

## Why Connect {Product} with Salesforce

### 1. Sync Your Contacts Automatically
{Specific benefit for Salesforce data sync}

### 2. Enrich Deals with {Product} Insights
{Specific benefit leveraging Salesforce deal data}

### 3. Trigger Actions Based on CRM Events
{Specific automation possibilities}

## How to Set Up the Salesforce Integration

### Step 1: Connect Your Salesforce Account
1. Go to Settings → Integrations
2. Click "Connect Salesforce"
3. Authorize with your Salesforce admin credentials
4. Select the Salesforce objects to sync (Contacts, Leads, Opportunities)

### Step 2: Configure Field Mapping
{Actual field mapping steps for Salesforce}

### Step 3: Set Up Sync Rules
{Sync configuration specific to Salesforce}

### Step 4: Test the Connection
{Testing steps}

## Use Cases

### Use Case 1: Automatic Lead Scoring
{Specific scenario using Salesforce + Product}

### Use Case 2: Deal Intelligence
{Specific scenario}

### Use Case 3: Activity Sync
{Specific scenario}

## Frequently Asked Questions

### Does this integrate with Salesforce Lightning?
{Specific answer}

### How often does data sync between {Product} and Salesforce?
{Specific answer}

### Can I sync custom Salesforce objects?
{Specific answer}

## Related Integrations

- [HubSpot Integration](/integrations/hubspot) - Alternative CRM
- [Pipedrive Integration](/integrations/pipedrive) - SMB-focused CRM
- [Zapier Integration](/integrations/zapier) - Connect to more apps
```

### Schema Output

Each page also generates `{slug}-schema.json`:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Article",
      "headline": "{Product} + Salesforce: Complete Integration Guide",
      "description": "...",
      "author": {...}
    },
    {
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Does this integrate with Salesforce Lightning?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "..."
          }
        }
      ]
    },
    {
      "@type": "HowTo",
      "name": "How to Set Up the Salesforce Integration",
      "step": [...]
    }
  ]
}
```

---

## Quality Audit

### Command: `/programmatic-seo audit {directory}`

Analyzes generated pages for quality issues:

```markdown
# Programmatic SEO Audit: /pages/integrations/

## Summary
- **Pages analyzed:** 47
- **Average uniqueness:** 82%
- **Issues found:** 3

## Quality Scores

| Page | Uniqueness | Word Count | Schema | Issues |
|------|------------|------------|--------|--------|
| salesforce.md | 92% | 1,247 | ✅ | None |
| hubspot.md | 89% | 1,189 | ✅ | None |
| zapier.md | 67% | 890 | ✅ | ⚠️ Low uniqueness |
| slack.md | 45% | 654 | ❌ | 🔴 Too similar to Teams |

## Issues Detail

### 🔴 slack.md - Too Similar
- 78% similar to teams.md
- Recommendation: Add Slack-specific use cases, mention channels/DMs

### ⚠️ zapier.md - Low Uniqueness
- Generic automation language
- Recommendation: Add specific Zap examples, mention trigger types

## Recommendations

1. **Rewrite slack.md** - Focus on Slack-specific features (channels, threads, reactions)
2. **Enhance zapier.md** - Add 3 specific Zap templates
3. **Add internal links** - 12 pages missing related integrations section
```

---

## Output Structure

```
{output-dir}/
  integrations/
    salesforce.md
    salesforce-schema.json
    hubspot.md
    hubspot-schema.json
    ...
    index.md                # Hub page linking all integrations

.programmatic-seo/
  templates/
    integration.json
    location.json
    use-case.json
  generation-log.json       # Track what was generated when
```

---

## Best Practices Enforced

This skill enforces patterns that prevent deindexing:

| Anti-Pattern | How Skill Prevents It |
|--------------|----------------------|
| Template filling | Generates unique prose per page |
| Thin content | Minimum word counts per section |
| Duplicate content | Uniqueness scoring, similarity detection |
| Missing schema | Auto-generates JSON-LD |
| Orphan pages | Auto-generates hub page + internal links |
| Generic titles | Requires specific title patterns |
| No unique value | Requires research for context sections |

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Template not found | "Template '{name}' not found. Run `/programmatic-seo template {type}` to create." |
| CSV missing columns | "CSV missing required columns: {list}. Expected: {required}" |
| Low uniqueness | "Page {slug} has {X}% similarity to {other}. Regenerate with more specific data?" |
| Research failed | "Couldn't research {item}. Provide description in CSV or skip research section." |
