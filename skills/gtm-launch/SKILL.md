---
name: gtm-launch
description: Plan and execute product launches with tiered checklists, messaging frameworks, and content generation. Use when users need to launch products, features, campaigns, or coordinate cross-functional go-to-market efforts.
license: MIT
---

# GTM Launch Command Center

Plan and execute launches with structured briefs, cross-functional checklists, and ready-to-use content drafts. Supports tiered launches from major product releases to minor updates.

## Input

**Commands:**

| Command | Description |
|---------|-------------|
| `new "{name}"` | Start a new launch |
| `new "{name}" --tier {1\|2\|3}` | Start with specific tier |
| `checklist` | View/update current launch checklist |
| `content {type}` | Generate specific content piece |
| `brief` | View/edit launch brief |
| `status` | See launch progress |

### Examples

```
/gtm-launch new "AI Assistant Feature"
/gtm-launch new "Product Rebrand" --tier 1
/gtm-launch checklist
/gtm-launch content press-release
/gtm-launch content blog-post
/gtm-launch content email-announcement
/gtm-launch content social-posts
/gtm-launch status
```

---

## Launch Tiers

| Tier | Use Case | Examples |
|------|----------|----------|
| **Tier 1** | Major launch, company-wide impact | New product, rebrand, major platform |
| **Tier 2** | Significant feature or campaign | New feature, integration, campaign |
| **Tier 3** | Minor update, limited scope | Bug fix, small improvement, changelog |

### Tier Asset Requirements

| Asset | Tier 1 | Tier 2 | Tier 3 |
|-------|--------|--------|--------|
| Launch brief | ✅ Full | ✅ Standard | ✅ Minimal |
| Cross-functional checklist | ✅ Full (all teams) | ✅ Reduced | ⚠️ Marketing only |
| Press release | ✅ Required | ⚠️ Optional | ❌ Skip |
| Blog post | ✅ Required | ✅ Required | ⚠️ Optional |
| Email announcement | ✅ Required | ✅ Required | ⚠️ Changelog only |
| Social posts | ✅ Full campaign | ✅ Key posts | ❌ Skip |
| Sales enablement | ✅ Full kit | ✅ Summary | ❌ Skip |
| Internal comms | ✅ All-hands | ✅ Team update | ✅ Slack post |

---

## New Launch Flow

When user runs `/gtm-launch new "{name}"`:

### Step 1: Gather Launch Details

Ask these questions sequentially:

**Launch name:** (from command)

**Tier selection:** (if not provided)
```
What tier is this launch?

1. Tier 1 - Major (new product, rebrand, platform)
2. Tier 2 - Significant (feature, integration, campaign)
3. Tier 3 - Minor (update, improvement, changelog)
```

**Launch date:**
```
When is the target launch date? (YYYY-MM-DD or "TBD")
```

**One-liner:**
```
Describe what you're launching in one sentence.
```

**Target audience:**
```
Who is this launch primarily for?
- Existing customers
- New prospects
- Specific segment: ___
- Internal team
```

**Key benefit:**
```
What's the #1 benefit or outcome for the audience?
```

**Success metrics:**
```
How will you measure launch success? (1-3 metrics)
```

### Step 2: Generate Launch Brief

Create `launches/{launch-slug}/brief.md`:

```markdown
# Launch Brief: {Launch Name}

## Overview

| Attribute | Value |
|-----------|-------|
| **Launch Name** | {name} |
| **Tier** | {tier} |
| **Target Date** | {date} |
| **Owner** | {TBD - assign} |
| **Status** | Planning |

## Positioning

**One-liner:**
> {one-liner}

**Target Audience:**
{audience description}

**Key Benefit:**
{primary benefit}

**Supporting Benefits:**
1. {benefit 2}
2. {benefit 3}
3. {benefit 4}

## Messaging Framework

**Headline:**
{Generated headline}

**Subhead:**
{Generated supporting statement}

**Key Messages:**
1. {Message 1 - primary value}
2. {Message 2 - differentiation}
3. {Message 3 - proof point}

**Proof Points:**
- {Stat, case study, or evidence}
- {Additional proof}

## Success Metrics

| Metric | Target | How to Measure |
|--------|--------|----------------|
| {metric 1} | {target} | {method} |
| {metric 2} | {target} | {method} |

## Competitive Context

**How this compares to alternatives:**
{Brief competitive positioning}

**Key differentiators to emphasize:**
- {Differentiator 1}
- {Differentiator 2}

---

*Created: {date} | Last updated: {date}*
```

### Step 3: Generate Checklist

Create `launches/{launch-slug}/checklist.md` based on tier:

---

## Checklist Templates

### Tier 1 Checklist (Full)

```markdown
# Launch Checklist: {Launch Name}

**Tier:** 1 (Major) | **Target Date:** {date} | **Status:** {status}

---

## Phase 1: Planning (T-4 weeks)

### Strategy
- [ ] Launch brief approved by stakeholders
- [ ] Messaging framework finalized
- [ ] Competitive positioning documented
- [ ] Success metrics defined
- [ ] Budget allocated

### Cross-functional Alignment
- [ ] **Product:** Feature complete, QA passed
- [ ] **Engineering:** Performance tested, monitoring ready
- [ ] **Design:** Assets created (logo, screenshots, graphics)
- [ ] **Legal:** Reviewed messaging, terms updated
- [ ] **Support:** Documentation ready, team trained
- [ ] **Sales:** Enablement materials ready, team briefed

---

## Phase 2: Content Creation (T-3 weeks)

### External Content
- [ ] Press release drafted → `/gtm-launch content press-release`
- [ ] Blog post drafted → `/gtm-launch content blog-post`
- [ ] Landing page copy ready
- [ ] Email announcement drafted → `/gtm-launch content email-announcement`
- [ ] Social posts drafted → `/gtm-launch content social-posts`
- [ ] Video/demo script (if applicable)

### Internal Content
- [ ] Sales one-pager → `/sales-content one-pager`
- [ ] Sales FAQ / objection handling
- [ ] Customer success talking points
- [ ] Internal announcement draft

---

## Phase 3: Pre-Launch (T-1 week)

### Technical Readiness
- [ ] Feature flag configured
- [ ] Monitoring/alerts set up
- [ ] Rollback plan documented
- [ ] Load testing complete

### Content Staging
- [ ] Blog post scheduled
- [ ] Email scheduled
- [ ] Social posts scheduled
- [ ] Press release ready to distribute
- [ ] Landing page staged

### Team Readiness
- [ ] Sales team briefed
- [ ] Support team briefed
- [ ] Executives briefed
- [ ] PR/comms aligned

---

## Phase 4: Launch Day (T-0)

### Morning
- [ ] Feature enabled / announcement live
- [ ] Blog post published
- [ ] Email sent
- [ ] Social posts started
- [ ] Press release distributed (if applicable)

### Monitoring
- [ ] Watching error rates
- [ ] Monitoring social mentions
- [ ] Tracking email metrics
- [ ] Tracking landing page traffic

### Communications
- [ ] Internal Slack announcement sent
- [ ] Customer-facing channels updated
- [ ] Sales notified of go-live

---

## Phase 5: Post-Launch (T+1 week)

### Performance Review
- [ ] Traffic/engagement metrics collected
- [ ] Conversion data analyzed
- [ ] Customer feedback gathered
- [ ] Press coverage tracked

### Follow-up
- [ ] Retro scheduled
- [ ] Success metrics reviewed
- [ ] Learnings documented
- [ ] Thank you to contributors

---

## Content Status

| Content | Status | Owner | Link |
|---------|--------|-------|------|
| Press release | ⬜ Not started | | |
| Blog post | ⬜ Not started | | |
| Email | ⬜ Not started | | |
| Social posts | ⬜ Not started | | |
| Sales enablement | ⬜ Not started | | |

---

*Progress: 0/{total} items complete*
```

### Tier 2 Checklist (Reduced)

```markdown
# Launch Checklist: {Launch Name}

**Tier:** 2 (Feature) | **Target Date:** {date}

---

## Planning (T-2 weeks)
- [ ] Launch brief complete
- [ ] Messaging approved
- [ ] Success metrics defined

## Content (T-1 week)
- [ ] Blog post drafted
- [ ] Email announcement drafted
- [ ] Social posts drafted
- [ ] Sales summary created

## Pre-Launch (T-2 days)
- [ ] Content scheduled
- [ ] Sales team notified
- [ ] Support team notified

## Launch Day
- [ ] Blog published
- [ ] Email sent
- [ ] Social posted
- [ ] Internal announcement

## Post-Launch
- [ ] Metrics reviewed
- [ ] Feedback collected
```

### Tier 3 Checklist (Minimal)

```markdown
# Launch Checklist: {Launch Name}

**Tier:** 3 (Minor) | **Target Date:** {date}

---

## Pre-Launch
- [ ] Changelog entry drafted
- [ ] Documentation updated
- [ ] Support team notified

## Launch
- [ ] Feature enabled
- [ ] Changelog published
- [ ] Slack announcement posted

## Post-Launch
- [ ] Monitor for issues
- [ ] Collect initial feedback
```

---

## Content Generation

### Press Release

**Command:** `/gtm-launch content press-release`

```markdown
# Press Release: {Launch Name}

**FOR IMMEDIATE RELEASE**

## {Headline: Company Announces Launch Name}

**{City, Date}** — {Company name}, {company description}, today announced {launch description with key benefit}.

{Second paragraph: Expand on the announcement, key features, why it matters}

"{Quote from executive about the launch significance}," said {Name}, {Title} at {Company}.

{Third paragraph: Details on availability, features, or how it works}

**Key highlights include:**
- {Feature/benefit 1}
- {Feature/benefit 2}
- {Feature/benefit 3}

{Customer quote if available}

"{Quote from customer or partner}," said {Name}, {Title} at {Customer Company}.

**Availability**
{Launch name} is available {now/date} at {website/pricing info}.

**About {Company}**
{Boilerplate company description}

**Media Contact**
{Contact name}
{Email}
{Phone}

###
```

### Blog Post

**Command:** `/gtm-launch content blog-post`

```markdown
# {Blog Title: Benefit-Focused Headline}

{Opening hook - problem or opportunity that resonates with audience}

Today, we're {excited/thrilled} to announce {launch name}: {one-liner description}.

## Why We Built This

{2-3 paragraphs on the problem, customer feedback, market need}

## What's New

### {Feature/Capability 1}
{Description with benefit}

### {Feature/Capability 2}
{Description with benefit}

### {Feature/Capability 3}
{Description with benefit}

## See It In Action

{Description of how to try it, screenshot references, or demo link}

## What Our Customers Are Saying

> "{Customer quote}"
> — {Name}, {Title} at {Company}

## Get Started

{CTA: How to access, pricing, next steps}

{Link to docs, demo, or signup}

---

*{Author name} is {title} at {Company}.*
```

### Email Announcement

**Command:** `/gtm-launch content email-announcement`

```markdown
# Email: {Launch Name} Announcement

**To:** {Customer segment}
**Subject Line Options:**
- Introducing {Launch Name}: {Key Benefit}
- {Launch Name} is here: {Outcome they care about}
- New: {Feature} to help you {benefit}

---

Hi {First Name},

{Opening line acknowledging their situation/needs}

Today, we're launching **{Launch Name}** — {one-liner}.

**What's new:**
- {Benefit 1}
- {Benefit 2}
- {Benefit 3}

{1-2 sentences on why this matters to them specifically}

**{CTA Button Text}** → {Link}

{Optional: Quick start info or what to expect}

Questions? Reply to this email or {support channel}.

{Signature}

---

**P.S.** {Secondary hook or urgency if applicable}
```

### Social Posts

**Command:** `/gtm-launch content social-posts`

```markdown
# Social Posts: {Launch Name}

## LinkedIn

### Post 1: Announcement
{Professional tone, 150-200 words}

We're excited to announce {launch name}.

{Why it matters - 2-3 sentences}

Key highlights:
✅ {Benefit 1}
✅ {Benefit 2}
✅ {Benefit 3}

{CTA with link}

#hashtag1 #hashtag2 #hashtag3

---

### Post 2: Behind the Scenes
{Story about building it, team, customer feedback}

---

### Post 3: Customer Impact
{Focus on results/outcomes}

---

## Twitter/X

### Tweet 1: Announcement
{Launch name} is here 🚀

{One-liner benefit}

{Link}

### Tweet 2: Feature highlight
{Specific feature} in {launch name}:

→ {Benefit}
→ {How it works}

{Link}

### Tweet 3: Social proof
"{Short customer quote}"

See how {Customer} uses {launch name}: {link}

---

## Thread Option

1/ Big news: We just launched {launch name}

Here's what it does and why we built it 🧵

2/ The problem: {Pain point description}

3/ Our solution: {How launch solves it}

4/ Key features:
- {Feature 1}
- {Feature 2}
- {Feature 3}

5/ Early results from beta: {proof point}

6/ Try it now: {link}
```

---

## Output Structure

```
launches/
  {launch-slug}/
    brief.md            # Launch brief and messaging
    checklist.md        # Cross-functional checklist
    content/
      press-release.md
      blog-post.md
      email.md
      social-posts.md
    assets/             # For screenshots, graphics (user adds)
```

---

## Status Command

**Command:** `/gtm-launch status`

```markdown
# Launch Status: {Launch Name}

**Tier:** {tier} | **Target Date:** {date}

## Progress

| Phase | Status | Completion |
|-------|--------|------------|
| Planning | ✅ Complete | 5/5 |
| Content | 🔄 In Progress | 3/6 |
| Pre-Launch | ⬜ Not Started | 0/4 |
| Launch | ⬜ Not Started | 0/4 |

**Overall:** {X}% complete ({done}/{total} items)

## Next Actions

1. [ ] {Next unchecked item}
2. [ ] {Second unchecked item}
3. [ ] {Third unchecked item}

## Content Status

| Content | Status |
|---------|--------|
| Press release | ✅ Done |
| Blog post | 🔄 Draft |
| Email | ⬜ Not started |
| Social | ⬜ Not started |

Run `/gtm-launch checklist` for full checklist.
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No active launch | "No active launch found. Run `/gtm-launch new 'Name'` to start." |
| Launch not found | "Launch '{name}' not found. Available launches: {list}" |
| Content already exists | "Content already exists. Overwrite? (y/n)" |
| Missing brief info | "Launch brief incomplete. Run `/gtm-launch brief` to update." |
