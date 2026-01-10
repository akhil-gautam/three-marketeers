---
name: abm-personalize
description: Generate account-personalized marketing content at scale. Creates personalized landing pages, emails, and ad copy using account research. Use when users need ABM campaigns, account-specific content, or personalization at scale.
license: MIT
---

# ABM Personalization Engine

Generate hyper-personalized marketing content for target accounts. Researches accounts automatically and creates personalized landing pages, email sequences, and ad variants.

## Input

**Commands:**

| Command | Description |
|---------|-------------|
| `"{company}"` | Personalize for single account |
| `{file.csv}` | Batch personalize from CSV |
| `--assets {types}` | Specify asset types (landing, email, ad) |
| `--tier {1:1\|1:few\|1:many}` | Personalization depth |
| `--cluster "{name}"` | Group accounts for 1:few |
| `--setup` | Configure base messaging |

### Examples

```
/abm-personalize "Acme Corp"
/abm-personalize "Acme Corp" --assets landing,email
/abm-personalize target-accounts.csv --tier 1:many
/abm-personalize "Acme Corp" "Beta Inc" --cluster "FinTech Series B"
/abm-personalize --setup
```

---

## Personalization Tiers

| Tier | Use Case | Depth | Volume |
|------|----------|-------|--------|
| **1:1** | Strategic accounts, high ACV | Deep - company-specific pain points, news, exec names | 1-10 accounts |
| **1:few** | Similar accounts clustered | Medium - industry + segment specific | 10-50 accounts |
| **1:many** | Scaled ABM | Light - industry/vertical level | 50+ accounts |

### Personalization Elements by Tier

| Element | 1:1 | 1:few | 1:many |
|---------|-----|-------|--------|
| Company name | ✅ | ✅ | ❌ |
| Company logo | ✅ | ❌ | ❌ |
| Industry pain points | ✅ Custom | ✅ Cluster | ✅ Vertical |
| Recent news/events | ✅ | ❌ | ❌ |
| Tech stack mentions | ✅ | ✅ If known | ❌ |
| Competitor references | ✅ If relevant | ✅ Common | ❌ |
| Executive names | ✅ | ❌ | ❌ |
| Case study match | ✅ Same industry | ✅ Similar | ✅ Generic |

---

## Setup: Base Messaging

Before personalizing, the skill needs your base messaging. Run `/abm-personalize --setup`:

### Setup Questions

1. **Product one-liner:**
   "What's your product in one sentence?"

2. **Core value props:**
   "What are your 3 key value propositions?"

3. **Target verticals:**
   "What industries do you primarily sell to?" (Multi-select)

4. **Base landing page copy:**
   "Paste your current landing page headline and subhead, or describe the structure."

5. **Base email template:**
   "Paste your best-performing cold email, or describe your approach."

### Save to `.abm/config.json`:

```json
{
  "product_name": "AcmeCRM",
  "one_liner": "The CRM that closes deals faster",
  "value_props": [
    "AI-powered deal scoring",
    "Native email integration",
    "5-minute setup"
  ],
  "verticals": ["FinTech", "SaaS", "Healthcare"],
  "base_messaging": {
    "headline": "Close More Deals with Less Effort",
    "subhead": "AI-powered CRM that prioritizes your best opportunities"
  },
  "created": "2026-01-10"
}
```

---

## Account Research

For each account, the skill automatically researches:

### Data Gathered (via WebFetch)

| Source | Data Extracted |
|--------|----------------|
| Company website | Description, products, messaging |
| LinkedIn (if accessible) | Size, industry, recent posts |
| News/press | Recent announcements, funding, hires |
| Tech stack (BuiltWith signals) | Technologies used |

### Research Output

Saved to `abm/{account-slug}/research.md`:

```markdown
# Account Research: {Company Name}

## Company Overview
- **Industry:** {industry}
- **Size:** {employees}
- **Location:** {HQ}
- **Description:** {what they do}

## Recent Activity
- {Recent news item 1}
- {Recent news item 2}

## Likely Pain Points
Based on industry and signals:
1. {Pain point 1}
2. {Pain point 2}
3. {Pain point 3}

## Personalization Hooks
- {Hook 1 - tie to recent news}
- {Hook 2 - tie to industry challenge}
- {Hook 3 - tie to growth signals}

## Tech Stack Signals
- {Technology 1}
- {Technology 2}

## Best Case Study Match
{Recommend most relevant case study from your library}
```

---

## Generated Assets

### 1. Personalized Landing Page Copy

**Output:** `abm/{account}/landing-page.md`

```markdown
# Landing Page: {Company Name}

## Hero Section

**Headline:**
{Personalized headline mentioning company or industry pain}

**Subhead:**
{Value prop contextualized to their situation}

**CTA:** {Action} →

---

## Pain Point Section

### {Industry} teams like {Company} struggle with:

- **{Pain 1}:** {Contextualized description}
- **{Pain 2}:** {Contextualized description}
- **{Pain 3}:** {Contextualized description}

---

## Solution Section

### How {Product} helps {Industry} companies:

**{Benefit 1}**
{Description tailored to their context}

**{Benefit 2}**
{Description}

---

## Social Proof

> "{Quote from similar company}"
> — {Name}, {Title} at {Similar Company in same industry}

**Trusted by {industry} leaders:**
{Logos of similar customers}

---

## CTA Section

**Ready to see how {Product} works for {Company/Industry}?**

{CTA Button}

---

## Implementation Notes

- Replace {Company} with dynamic variable or hardcode
- Hero image: Consider {industry}-relevant imagery
- Logo: Include {Company} logo if 1:1 tier
```

### 2. Personalized Email Sequence

**Output:** `abm/{account}/email-sequence.md`

```markdown
# Email Sequence: {Company Name}

**Tier:** {1:1|1:few|1:many}
**Personalization hooks used:**
- {Hook 1}
- {Hook 2}

---

## Email 1: Personalized Opener

**Subject:** {Personalized subject referencing company/industry}

Hi {First Name},

{Opening line referencing something specific about their company - news, growth, challenge}

{Bridge to your value prop}

{One sentence on relevant outcome/result}

Worth a quick chat to see if there's a fit?

{Signature}

---

## Email 2: Industry Pain Point

**Subject:** How {similar company} solved {pain point}

{First Name},

{Industry}-specific pain point opener}

{Brief story of similar company's challenge → solution → result}

{Tie back to their likely situation}

{Soft CTA}

---

## Email 3: Value Add

**Subject:** {Resource relevant to their industry}

{First Name},

{Share insight, stat, or resource specific to their vertical}

{No hard sell - just value}

{Open for conversation}

---

## Email 4: Direct + Specific

**Subject:** Quick question about {their specific area}

{First Name},

{Direct value prop in context of their business}

{Specific times for a call}

---

## Personalization Variables

| Variable | Value |
|----------|-------|
| {Company} | {account name} |
| {Industry} | {detected industry} |
| {Pain Point} | {top pain point} |
| {Similar Company} | {case study match} |
| {Hook} | {news/event reference} |
```

### 3. Personalized Ad Copy

**Output:** `abm/{account}/ad-copy.md`

```markdown
# Ad Copy Variants: {Company Name}

**Platform:** LinkedIn / Google / Meta
**Tier:** {tier}

---

## LinkedIn Ads

### Variant 1: Pain Point Focus
**Headline:** {Industry} teams: Stop {pain point}
**Description:** {Product} helps companies like {Company/Similar} {outcome}. See how.
**CTA:** Learn More

### Variant 2: Social Proof
**Headline:** How {Similar Company} {achieved result}
**Description:** {Brief outcome}. Your turn?
**CTA:** See the Case Study

### Variant 3: Direct Value
**Headline:** {Outcome} for {Industry} Teams
**Description:** {Value prop contextualized}
**CTA:** Get Demo

---

## Google Ads

### Search Ad
**Headline 1:** {Product} for {Industry}
**Headline 2:** {Key Benefit}
**Headline 3:** Trusted by {Similar Companies}
**Description:** {Outcome-focused description with industry context}

---

## Display/Retargeting

### Banner Copy
**Headline:** {Short personalized headline}
**Body:** {One line value prop}
**CTA:** {Action}

---

## A/B Test Recommendations

Test these variations:
1. Company name in headline vs. industry only
2. Pain point lead vs. outcome lead
3. Case study social proof vs. metric social proof
```

---

## Batch Mode (CSV)

**Input CSV format:**

```csv
company_name,website,industry,tier
Acme Corp,acme.com,FinTech,1:1
Beta Inc,beta.io,SaaS,1:few
Gamma Co,gamma.com,Healthcare,1:few
```

**Process:**

1. Read CSV
2. For each account:
   - Research (or use provided data)
   - Generate assets based on tier
   - Save to `abm/{account-slug}/`
3. Generate summary report

**Summary output:** `abm/batch-{date}/summary.md`

```markdown
# ABM Batch: {date}

**Accounts processed:** {count}
**Tiers:** {breakdown}

| Account | Industry | Tier | Assets | Status |
|---------|----------|------|--------|--------|
| Acme Corp | FinTech | 1:1 | All | ✅ |
| Beta Inc | SaaS | 1:few | Email, Ad | ✅ |

**Output location:** `abm/`
```

---

## Cluster Mode (1:few)

Group similar accounts for shared personalization:

**Command:** `/abm-personalize "Acme" "Beta" "Gamma" --cluster "Series B FinTech"`

**Creates:**
- Shared research brief for cluster
- Shared pain points (industry-level)
- Personalized elements (company name) as variables

**Output:** `abm/clusters/{cluster-name}/`

```
clusters/
  series-b-fintech/
    cluster-brief.md
    landing-page-template.md   # {company_name} as variable
    email-sequence-template.md
    ad-copy-template.md
    accounts/
      acme.json                # Account-specific variables
      beta.json
      gamma.json
```

---

## Output Structure

```
abm/
  config.json                  # Base messaging config
  {account-slug}/
    research.md               # Account research
    landing-page.md           # Personalized landing copy
    email-sequence.md         # Personalized emails
    ad-copy.md                # Ad variants
  clusters/
    {cluster-name}/
      cluster-brief.md
      templates/
      accounts/
  batch-{date}/
    summary.md
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No setup config | "Run `/abm-personalize --setup` first to configure base messaging." |
| Company not found | "Couldn't find info on {company}. Provide website URL?" |
| CSV format error | "CSV must have columns: company_name, website. Optional: industry, tier" |
| Research failed | "Limited data found for {company}. Generating with available info + industry defaults." |
