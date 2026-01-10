---
name: sales-content
description: Generate persona-aware sales enablement content including one-pagers, email sequences, call scripts, objection responses, and meeting prep. Use when users need sales collateral, outreach content, or meeting preparation materials.
license: MIT
---

# Sales Enablement Content Factory

Generate on-demand sales content tailored to specific buyer personas. Produces one-pagers, email sequences, call scripts, objection handling, and meeting prep docs.

## Input

The user provides:
- **Content type**: What to generate (see commands below)
- **Optional persona**: `--persona {id}` to tailor content
- **Optional context**: Company name, specific objection, etc.

### Commands

| Command | Description | Example |
|---------|-------------|---------|
| `one-pager` | Single-page product overview | `/sales-content one-pager --persona cto` |
| `email-sequence` | 3-5 email nurture sequence | `/sales-content email-sequence cold-outreach` |
| `call-script` | Conversation guide | `/sales-content call-script discovery` |
| `objection` | Handle specific objection | `/sales-content objection "too expensive"` |
| `demo-prep` | Account-specific prep | `/sales-content demo-prep "Acme Corp"` |
| `follow-up` | Post-meeting email | `/sales-content follow-up discovery` |
| `--setup` | Configure sales context | `/sales-content --setup` |
| `--add-persona` | Add new persona | `/sales-content --add-persona` |

---

## Context System

This skill uses a layered context system:

### Layer 1: Product Context (inherited)

Reads from `.battlecards/context.json` (created by `/battlecards --setup`):
- Product name
- Website URL
- One-liner description
- Key differentiators
- Target audience

**If missing:** Prompt user to run `/battlecards --setup` first.

### Layer 2: Sales Context (this skill)

Stored in `.sales-content/context.json`:
- Buyer personas (2-5)
- Case studies
- Common objections with responses

---

## First-Run Setup

When user runs `/sales-content --setup` or any command without existing context:

### Step 1: Check Product Context

```
Checking for product context...

✅ Found: {product_name} from .battlecards/context.json

or

❌ No product context found.
Run `/battlecards --setup` first to configure your product info.
```

### Step 2: Define Buyer Personas

Ask one at a time:

**Persona 1:**
```
Let's define your buyer personas. These help tailor content to different audiences.

Persona 1 - Who's your primary buyer?
- Job title: (e.g., "CTO", "VP of Engineering")
- Key pain points: (2-3 bullets)
- What tone resonates? (Technical/Business/Casual)
- Top objections they raise: (1-2)
- What metrics matter to them? (e.g., "Time saved", "Cost reduction")
```

Repeat for 2-3 personas, then ask:
```
Add another persona?
> Yes, add more
> No, continue to case studies
```

### Step 3: Add Case Studies (Optional)

```
Case studies add credibility. Add one now?

> Yes
> Skip for now

If yes:
- Company name:
- Industry:
- Key result: (e.g., "40% faster deployments")
- Quote (optional):
```

### Step 4: Common Objections

```
What are the top 3 objections your sales team hears?

1. Objection: (e.g., "It's too expensive")
   Your response:

2. Objection:
   Your response:

3. Objection:
   Your response:
```

### Step 5: Save Context

Save to `.sales-content/context.json`:

```json
{
  "inherits_from": ".battlecards/context.json",
  "created": "2026-01-10",
  "updated": "2026-01-10",
  "personas": [
    {
      "id": "cto",
      "title": "CTO / VP Engineering",
      "pain_points": [
        "Technical debt slowing down releases",
        "Team productivity and velocity",
        "Security and compliance requirements"
      ],
      "tone": "Technical, data-driven, concise",
      "objections": ["Build vs buy debate", "Integration complexity"],
      "success_metrics": ["Time saved", "Reduced incidents", "Faster releases"]
    }
  ],
  "case_studies": [
    {
      "company": "Acme Corp",
      "industry": "FinTech",
      "result": "40% reduction in deployment time",
      "quote": "The best investment we made this year.",
      "contact": "Jane Smith, CTO"
    }
  ],
  "objections": [
    {
      "objection": "It's too expensive",
      "response": "I understand budget is a concern. Let me share how {Company} saw 3x ROI in the first quarter..."
    }
  ]
}
```

Confirm: "Sales context saved! You can now generate persona-aware content."

---

## Content Generation

### One-Pager

**Command:** `/sales-content one-pager [--persona {id}]`

**Output file:** `sales-content/one-pagers/{persona}-one-pager.md`

**Template:**

```markdown
# {Product Name} for {Persona Title}

> {One-liner tailored to persona's pain points}

---

## The Challenge

{2-3 sentences describing the persona's pain points in their language}

Every {persona title} faces these challenges:
- {Pain point 1}
- {Pain point 2}
- {Pain point 3}

---

## The Solution

{Product name} helps {persona title}s {primary benefit}.

### Key Capabilities

**{Capability 1}**
{Brief description focused on persona's needs}

**{Capability 2}**
{Brief description}

**{Capability 3}**
{Brief description}

---

## Results That Matter

{Persona title}s measure success by {their metrics}. Here's what our customers achieve:

| Metric | Result |
|--------|--------|
| {Metric 1} | {Result from case study or typical} |
| {Metric 2} | {Result} |
| {Metric 3} | {Result} |

---

## Customer Success

> "{Quote from case study}"
>
> — {Name}, {Title} at {Company}

---

## Get Started

{CTA appropriate for persona - technical demo vs business case vs free trial}

**Next step:** {Specific action}

---

*{Product name} • {website} • {one-liner}*
```

---

### Email Sequence

**Command:** `/sales-content email-sequence {type} [--persona {id}]`

**Types:** `cold-outreach`, `follow-up`, `nurture`, `re-engagement`

**Output file:** `sales-content/emails/{type}-{persona}.md`

**Template (Cold Outreach):**

```markdown
# Cold Outreach Sequence: {Persona Title}

**Goal:** Book a discovery call
**Cadence:** 5 emails over 14 days
**Persona:** {Persona title} - {tone description}

---

## Email 1: The Hook (Day 0)

**Subject:** {Curiosity-driven subject referencing their pain}

Hi {First Name},

{Opening that acknowledges their role and a specific challenge}

{One sentence on how you help, focused on outcome not features}

{Social proof - brief mention of similar company/result}

Worth a 15-minute call to see if there's a fit?

{Signature}

---

## Email 2: Value Add (Day 3)

**Subject:** Re: {Previous subject} + quick thought

{First Name},

{Share a relevant insight, stat, or resource - no ask}

{Connect it to their likely situation}

{Soft CTA - "Thought you'd find this useful"}

{Signature}

---

## Email 3: Social Proof (Day 6)

**Subject:** How {Similar Company} solved {pain point}

{First Name},

{Brief case study story - problem → solution → result}

{Connect to their situation}

{CTA - "Want to see if we can do the same for {their company}?"}

{Signature}

---

## Email 4: Direct Ask (Day 10)

**Subject:** Quick question about {their company}'s {relevant area}

{First Name},

{Acknowledge they're busy}

{Direct value proposition in one sentence}

{Clear CTA with specific times}

{Signature}

---

## Email 5: Breakup (Day 14)

**Subject:** Should I close your file?

{First Name},

{Acknowledge no response without guilt-tripping}

{Restate value briefly}

{Leave door open - "If timing's better later, I'm here"}

{Signature}

---

## Subject Line Variants

Test these alternatives:
- Email 1: "{Pain point}?" | "Quick question about {their area}"
- Email 3: "{Result} in {timeframe}" | "{Similar company} + {your company}?"
```

---

### Call Script

**Command:** `/sales-content call-script {type} [--persona {id}]`

**Types:** `discovery`, `demo`, `closing`, `check-in`

**Output file:** `sales-content/scripts/{type}-{persona}.md`

**Template (Discovery):**

```markdown
# Discovery Call Script: {Persona Title}

**Duration:** 30 minutes
**Goal:** Qualify opportunity, understand pain, set up demo
**Persona:** {Title} - {tone notes}

---

## Opening (2-3 min)

**Build rapport:**
> "Thanks for taking the time, {Name}. Before we dive in, I saw {something relevant about them/company} - {brief comment/question}."

**Set agenda:**
> "I'd love to learn more about what you're working on and see if there's a fit. Mind if I ask a few questions first, then happy to share how we might help?"

---

## Discovery Questions (15 min)

Ask in order, but follow the conversation naturally.

### Current State
> "Tell me about how you're currently handling {relevant process}?"

**Listen for:** {Specific signals that indicate fit}

### Pain Points
> "What's the biggest challenge with that approach?"

**Listen for:** {Pain indicators}

> "How does that impact {their metrics}?"

**Listen for:** {Quantifiable impact}

### Decision Process
> "If you found a solution that worked, what would the decision process look like?"

**Listen for:** {Buying signals, stakeholders, timeline}

### Budget
> "Have you set aside budget for solving this, or would this be a new initiative?"

**Listen for:** {Budget reality}

---

## Transition to Value (5 min)

**Match pain to solution:**

> "Based on what you've shared, it sounds like {pain point} is causing {impact}.
>
> What we do is {one sentence solution focused on their specific pain}.
>
> For example, {relevant case study} was dealing with something similar, and they {result}."

---

## Objection Handling

**"We're using {competitor}"**
> "{Acknowledge}. Many of our customers switched from {competitor}. The main difference they found was {differentiator}. Would it be worth seeing how we compare?"

**"Not a priority right now"**
> "Totally understand. What would need to change for this to become a priority? {Listen} Would it make sense to reconnect in {timeframe}?"

**"Need to involve others"**
> "Of course. Who else would need to be part of this decision? Would it help if I put together {resource} they could review?"

---

## Close (5 min)

**If qualified:**
> "Based on our conversation, I think there's a real fit here. The next step would be a {demo/technical deep-dive/business case review} where I can show you exactly how we'd solve {their specific pain}.
>
> Do you have 45 minutes {specific day/time}? I'd suggest including {other stakeholder} if possible."

**If not qualified:**
> "I appreciate you sharing all this. Honestly, it sounds like {reason} might mean we're not the best fit right now. Would it be helpful if I {alternative value - share resource, reconnect later}?"

---

## Post-Call

- [ ] Send follow-up email within 2 hours
- [ ] Log notes in CRM
- [ ] Schedule next step
- [ ] Send relevant resources mentioned
```

---

### Objection Response

**Command:** `/sales-content objection "{objection text}"`

**Output:** Displayed directly (not saved to file)

**Template:**

```markdown
# Handling: "{Objection}"

## Quick Response (15 sec)

> "{Acknowledge + Bridge + Response}"

## Full Response (with context)

**Acknowledge:**
> "{Validate their concern without agreeing}"

**Bridge:**
> "{Transition phrase}"

**Respond:**
> "{Your response with evidence}"

**Redirect:**
> "{Question to move forward}"

## Supporting Evidence

- **Case study:** {Relevant example}
- **Data point:** {Stat that counters objection}
- **Social proof:** {Customer quote}

## Follow-up Resources

Send after the call:
- {Relevant one-pager or case study}
- {ROI calculator if price objection}
```

---

### Demo Prep

**Command:** `/sales-content demo-prep "{company name}"`

**Uses WebFetch to research the account.**

**Output file:** `sales-content/demo-prep/{company-slug}.md`

**Template:**

```markdown
# Demo Prep: {Company Name}

**Demo date:** {if known, else "TBD"}
**Attendees:** {if known from earlier calls}
**Primary persona:** {best guess based on research}

---

## Company Overview

| Attribute | Value |
|-----------|-------|
| Industry | {industry} |
| Size | {employees, revenue if public} |
| HQ | {location} |
| Tech stack | {relevant technologies if findable} |

**What they do:** {1-2 sentences}

**Recent news:** {Anything relevant - funding, launches, hiring}

---

## Likely Pain Points

Based on their industry and size:

1. **{Pain point 1}**
   - Why it matters to them: {context}
   - How we solve it: {feature/capability}

2. **{Pain point 2}**
   - Why it matters: {context}
   - How we solve it: {feature}

---

## Demo Customization

### Must-show features
1. {Feature} - addresses {their pain}
2. {Feature} - relevant to {their industry}

### Skip these
- {Feature} - not relevant to their use case
- {Feature} - too advanced for first demo

### Custom examples to prepare
- [ ] {Example using their industry/use case}
- [ ] {Sample data that looks like theirs}

---

## Competitive Landscape

They might be evaluating:
- **{Competitor 1}:** {Differentiator to emphasize}
- **{Competitor 2}:** {Differentiator}

---

## Questions to Ask During Demo

1. "{Question to uncover deeper pain}"
2. "{Question about their decision process}"
3. "{Question about success metrics}"

---

## Likely Objections

Prepare for:
- "{Objection}" → {Brief response}
- "{Objection}" → {Brief response}

---

## Next Steps to Propose

Based on their stage:
- If interested: {Propose technical deep-dive / pilot / business case}
- If hesitant: {Propose smaller commitment}
```

---

### Follow-up Email

**Command:** `/sales-content follow-up {type}`

**Types:** `discovery`, `demo`, `proposal`, `check-in`

**Output:** Displayed directly for copy-paste

**Template (Post-Demo):**

```markdown
# Follow-up: Post-Demo

**Send within:** 2 hours of demo
**Subject:** {Company} + {Your Company} - Next Steps

---

Hi {Name},

Thanks for your time today - great conversation about {specific topic discussed}.

**Quick recap:**
- {Key pain point they shared}
- {How your solution addresses it}
- {Specific feature/demo moment they reacted to}

**As promised:**
- {Resource 1 - attached or linked}
- {Resource 2 if applicable}

**Next steps:**
{Clear next action with specific date/time if discussed}

Let me know if any questions come up. Looking forward to {next step}.

{Signature}

---

## If No Response (3 days later)

**Subject:** Re: {Previous subject}

Hi {Name},

Wanted to make sure {resources} came through okay.

{One new value-add or relevant insight}

{Soft CTA - "Any questions I can answer?"}

{Signature}
```

---

## Output Directory Structure

```
sales-content/
  one-pagers/
    cto-one-pager.md
    cfo-one-pager.md
  emails/
    cold-outreach-cto.md
    nurture-cfo.md
  scripts/
    discovery-cto.md
    demo-cfo.md
  demo-prep/
    acme-corp.md
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| No product context | "Run `/battlecards --setup` first to configure your product." |
| No sales context | "Run `/sales-content --setup` to configure personas and objections." |
| Unknown persona | "Persona '{id}' not found. Available: {list}. Or run `--add-persona`." |
| Unknown content type | "Unknown command. Available: one-pager, email-sequence, call-script, objection, demo-prep, follow-up" |
| Demo prep - company not found | "Couldn't find info on {company}. Want to provide context manually?" |
