---
name: seo-optimize
description: Analyze content for SEO and AI Engine Optimization (AEO). Provides scores, recommendations, and ready-to-use improvements. Use when users ask to optimize content for search, improve SEO, make content more citable by AI, or analyze blog posts/articles.
license: MIT
---

# SEO & AEO Content Optimizer

Analyze content for both traditional search engine optimization and AI Engine Optimization. Get actionable scores, specific recommendations, and copy-paste improvements including schema markup and FAQ blocks.

## Input

The user provides:
- **Content source**: URL or local file path (auto-detected)
- **Optional flags**:
  - `--keyword "term"`: Override auto-detected target keyword
  - `--seo-only`: Skip AEO analysis
  - `--aeo-only`: Skip traditional SEO analysis

### Invocation Examples

```
/seo-optimize https://example.com/blog/pricing-guide
/seo-optimize ./content/blog-post.md
/seo-optimize ./draft.md --keyword "saas pricing strategies"
/seo-optimize https://example.com/article --aeo-only
```

---

## Input Detection

**Auto-detect input type:**
- Starts with `http://` or `https://` → Use WebFetch to retrieve content
- Otherwise → Treat as file path, use Read tool

**For URLs:** Extract main content, ignoring navigation, footers, ads. Focus on:
- `<article>` or `<main>` content
- `<h1>` through `<h6>` headings
- `<p>` paragraphs
- `<meta>` title and description
- Existing `<script type="application/ld+json">` schema

**For local files:** Read entire file. Support:
- Markdown (`.md`)
- HTML (`.html`, `.htm`)
- Plain text (`.txt`)

---

## Keyword Extraction

If user doesn't provide `--keyword`, analyze content to extract target keyword:

1. **Title analysis**: Extract main topic from H1/title
2. **Frequency analysis**: Most repeated meaningful phrases (2-4 words)
3. **Semantic analysis**: Core concept the content explains

Present to user for confirmation:
```
I detected the target keyword as: "SaaS pricing models"

Is this correct?
> Yes, continue
> No, let me specify: [input]
```

---

## Analysis Process

Run both SEO and AEO analysis (unless `--seo-only` or `--aeo-only` specified).

### SEO Analysis (100 points total)

#### 1. Title Optimization (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Keyword present | 5 | Target keyword in title |
| Length optimal | 5 | 50-60 characters |
| Compelling | 5 | Number, power word, or year present |

**Analyze:**
- Extract `<title>` or first H1
- Check character count
- Check for keyword presence (exact or close variant)
- Check for engagement elements (numbers, "How to", "Guide", year)

**Report format:**
```markdown
### Title ✅ (12/15)
Current: "Pricing Guide for SaaS"
- ✅ Contains target keyword "SaaS pricing"
- ⚠️ 22 characters (aim for 50-60)
- ❌ Missing hook (add year, number, or power word)
```

#### 2. Meta Description (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Present | 4 | Meta description exists |
| Keyword present | 3 | Target keyword included |
| Length optimal | 3 | 150-160 characters |

**Analyze:**
- Extract `<meta name="description">` content
- Check character count
- Check keyword presence

**Report format:**
```markdown
### Meta Description ❌ (0/10)
Current: (missing)
- ❌ No meta description found
- Impact: Search engines will auto-generate, often poorly
```

#### 3. Heading Structure (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| H1 present | 5 | Exactly one H1 |
| Hierarchy correct | 5 | No skipped levels (H1→H3) |
| Keywords in headings | 5 | Target keyword or variants in H2s |

**Analyze:**
- Count H1 tags (should be exactly 1)
- Check heading hierarchy (H1 → H2 → H3, no skips)
- Check for keyword/variants in subheadings

**Report format:**
```markdown
### Heading Structure ✅ (13/15)
- ✅ Single H1 present
- ✅ Proper hierarchy (H1 → H2 → H3)
- ⚠️ Only 1 of 6 H2s contains target keyword

Headings found:
- H1: "The Complete Guide to SaaS Pricing"
- H2: "Why Pricing Matters" ❌
- H2: "SaaS Pricing Models" ✅
- H2: "How to Choose" ❌
```

#### 4. Content Depth (20 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Word count | 8 | 1500+ words for guides, 800+ for posts |
| Topic coverage | 7 | Covers expected subtopics |
| Related terms | 5 | Uses semantic variations |

**Analyze:**
- Count words (excluding code blocks, navigation)
- Check for expected subtopics based on keyword
- Look for related terms and synonyms

**Report format:**
```markdown
### Content Depth ✅ (17/20)
- ✅ 2,340 words (target: 1500+ for guide content)
- ✅ Covers 8/10 expected subtopics
- ⚠️ Missing related terms: "revenue model", "monetization"

Expected subtopics for "SaaS pricing":
- ✅ Pricing models (freemium, tiered, usage)
- ✅ Pricing psychology
- ✅ Competitor analysis
- ❌ Price localization
- ❌ Pricing page design
```

#### 5. Internal Links (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Links present | 5 | At least 3 internal links |
| Contextual | 5 | Links within content, not just navigation |

**Analyze:**
- Count internal links (same domain)
- Check if links are in body content vs nav/footer
- Note anchor text quality

**Report format:**
```markdown
### Internal Links ⚠️ (5/10)
- ✅ 4 internal links found
- ❌ All links in navigation/footer, none in body content
- Recommendation: Add 2-3 contextual links to related content
```

#### 6. Readability (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Sentence length | 4 | Average under 20 words |
| Paragraph length | 3 | Most under 4 sentences |
| Formatting | 3 | Uses bullets, bold, breaks |

**Analyze:**
- Calculate average sentence length
- Check paragraph lengths
- Look for formatting variety (lists, bold, images)

**Report format:**
```markdown
### Readability ✅ (9/10)
- ✅ Average sentence length: 16 words
- ✅ Paragraphs average 2.3 sentences
- ⚠️ Long text block in section 3 (8 paragraphs without break)
```

#### 7. Image Optimization (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Alt text present | 5 | All images have alt text |
| Descriptive alts | 5 | Alt text is meaningful, not "image1" |

**Analyze:**
- Find all `<img>` tags
- Check for `alt` attribute
- Evaluate alt text quality

**Report format:**
```markdown
### Image Optimization ⚠️ (5/10)
- ⚠️ 3 of 5 images have alt text
- ❌ Alt texts are generic: "screenshot", "chart", "image"

Images needing alt text:
- Line 234: `pricing-chart.png` → Suggest: "Comparison chart of 5 SaaS pricing models"
- Line 456: `example.png` → Suggest: "Screenshot of Stripe's pricing page"
```

#### 8. URL Structure (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Clean URL | 5 | No query params, readable |
| Keyword in URL | 5 | Target keyword present |

**Analyze:**
- Check for clean slug (no `?id=123`)
- Check for keyword presence in URL path

**Report format:**
```markdown
### URL Structure ✅ (10/10)
URL: `/blog/saas-pricing-guide`
- ✅ Clean, readable URL
- ✅ Contains target keyword
```

---

### AEO Analysis (100 points total)

AI Engine Optimization measures how likely AI systems (ChatGPT, Claude, Perplexity, Google AI Overviews) are to cite this content.

#### 1. Entity Clarity (20 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Clear definitions | 8 | Key terms defined explicitly |
| Unambiguous refs | 7 | No unclear "it", "this", "they" |
| Consistent naming | 5 | Same term used throughout |

**Analyze:**
- Check if core concept is defined in first paragraph
- Count ambiguous pronoun references
- Check for term consistency

**Report format:**
```markdown
### Entity Clarity ⚠️ (12/20)
- ❌ Core concept "value-based pricing" not defined until paragraph 5
- ⚠️ 14 ambiguous pronoun uses ("it", "this" without clear referent)
- ✅ Consistent terminology throughout

Issues found:
- Line 45: "It can increase revenue" → What is "it"?
- Line 78: "This approach works" → Which approach?
```

#### 2. Factual Density (20 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Statistics present | 8 | Specific numbers and data |
| Claims attributed | 7 | Sources linked or cited |
| Specificity | 5 | Concrete examples, not vague |

**Analyze:**
- Count specific statistics and numbers
- Check for source attribution
- Look for concrete examples vs. vague claims

**Report format:**
```markdown
### Factual Density ✅ (18/20)
- ✅ 12 specific statistics found
- ⚠️ 3 claims lack attribution
- ✅ 8 concrete examples included

Unattributed claims:
- "Studies show that..." → Which studies?
- "Most companies find..." → Source needed
- "Research indicates..." → Link to research
```

#### 3. FAQ Presence (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Q&A format | 8 | Explicit questions with answers |
| Common questions | 7 | Addresses "People Also Ask" queries |

**Analyze:**
- Look for question-answer patterns in content
- Check for FAQ section or structured Q&A

**Report format:**
```markdown
### FAQ Presence ❌ (3/15)
- ❌ No explicit FAQ section
- ⚠️ 2 questions found in body but not in Q&A format

Missing high-value questions for this topic:
- "What is the best pricing model for SaaS?"
- "How often should you change your pricing?"
- "What's the difference between tiered and usage-based pricing?"
```

#### 4. Schema Markup (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Schema present | 8 | JSON-LD or microdata exists |
| Schema complete | 7 | Includes key properties |

**Analyze:**
- Look for `<script type="application/ld+json">`
- Check schema type (Article, FAQPage, HowTo)
- Validate required properties

**Report format:**
```markdown
### Schema Markup ❌ (0/15)
- ❌ No structured data found
- Impact: AI systems have less context for citation

Recommended schema types for this content:
- Article (primary)
- FAQPage (if FAQ section added)
```

#### 5. Source Attribution (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| External links | 7 | Links to authoritative sources |
| Author expertise | 8 | Author bio, credentials, E-E-A-T signals |

**Analyze:**
- Count external links to authoritative domains
- Check for author information
- Look for expertise indicators

**Report format:**
```markdown
### Source Attribution ⚠️ (8/15)
- ✅ 6 external links to authoritative sources
- ❌ No author bio or credentials
- ❌ No "About the author" section

External links found:
- ✅ harvard.edu (authority)
- ✅ stripe.com (industry source)
- ⚠️ medium.com (user-generated)
```

#### 6. Concise Summaries (15 points)

| Check | Points | Criteria |
|-------|--------|----------|
| TL;DR present | 8 | Summary at top or bottom |
| Key takeaways | 7 | Bulleted conclusions |

**Analyze:**
- Look for summary section (TL;DR, Key Takeaways, Summary)
- Check for bulleted key points

**Report format:**
```markdown
### Concise Summaries ❌ (0/15)
- ❌ No TL;DR or summary section
- ❌ No key takeaways block
- Impact: AI can't easily extract quotable conclusions

Recommendation: Add a "Key Takeaways" section with 3-5 bullet points
```

---

## Score Calculation

**Calculate final scores:**

```
SEO Score = Title + Meta + Headings + Depth + Links + Readability + Images + URL
AEO Score = Entity + Facts + FAQ + Schema + Sources + Summaries
Combined Score = (SEO Score + AEO Score) / 2
```

**Score thresholds:**
- 80-100: Excellent ✅
- 60-79: Good ⚠️
- 40-59: Needs Work ⚠️
- 0-39: Poor ❌

---

## Generated Improvements

After analysis, generate ready-to-use improvements saved to `improvements.md`:

### 1. Schema Markup

Generate complete JSON-LD:

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{extracted title}",
  "description": "{generated or existing meta}",
  "author": {
    "@type": "Person",
    "name": "{author if found, else prompt user}"
  },
  "datePublished": "{date if found}",
  "dateModified": "{today's date}",
  "publisher": {
    "@type": "Organization",
    "name": "{domain name}",
    "logo": {
      "@type": "ImageObject",
      "url": "{domain}/logo.png"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "{URL}"
  }
}
```

If FAQ section exists or is generated, also output:

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "{question}",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "{answer}"
      }
    }
  ]
}
```

### 2. Improved Title Options

Generate 3 title variations:

```markdown
## Improved Title Options

Current: "{current title}"

**Option 1 (Keyword-focused):**
"{Keyword}: {Benefit} ({Year})"

**Option 2 (Curiosity-driven):**
"Why {Common Belief} Is Wrong About {Topic}"

**Option 3 (Listicle):**
"{Number} {Topic} Strategies That {Outcome}"
```

### 3. Meta Description

```markdown
## Meta Description

Current: "{current or 'missing'}"

**Suggested (158 characters):**
"{Compelling description with keyword, benefit, and call-to-action}"
```

### 4. FAQ Section

Generate 3-5 FAQs based on topic:

```markdown
## Suggested FAQ Section

Add this FAQ block to your content:

### Frequently Asked Questions

**Q: {Most common question about topic}?**
A: {Concise, authoritative answer in 2-3 sentences}

**Q: {Second common question}?**
A: {Answer}

**Q: {Third common question}?**
A: {Answer}
```

### 5. Key Takeaways Block

```markdown
## Key Takeaways Section

Add this at the beginning or end of your content:

> **Key Takeaways:**
> - {Most important point with specific data}
> - {Second key insight}
> - {Third actionable conclusion}
> - {Fourth point if relevant}
```

### 6. Content Gap Recommendations

```markdown
## Content Gaps

Your content is missing these valuable subtopics:

- [ ] **{Subtopic 1}**: {Why it matters, 1 sentence}
- [ ] **{Subtopic 2}**: {Why it matters}
- [ ] **{Subtopic 3}**: {Why it matters}

Adding these sections could improve your content depth score by +{X} points.
```

---

## Output Files

Create output directory: `seo-reports/{content-slug}/`

**Generate these files:**

### report.md

```markdown
# SEO & AEO Analysis: {Title}

**Source:** {URL or filepath}
**Analyzed:** {date}
**Target Keyword:** {keyword}

---

## Score Summary

| Metric | Score | Status |
|--------|-------|--------|
| **SEO Score** | {X}/100 | {Excellent/Good/Needs Work/Poor} |
| **AEO Score** | {X}/100 | {Status} |
| **Combined** | {X}/100 | {Status} |

---

## SEO Analysis

{Each factor with score, checks, and specific issues}

---

## AEO Analysis

{Each factor with score, checks, and specific issues}

---

## Priority Fixes

{Ranked list of improvements by impact}

1. **{Fix}** (+{points} {SEO/AEO}) - {time estimate}
2. **{Fix}** (+{points}) - {time estimate}
3. **{Fix}** (+{points}) - {time estimate}

---

## Files Generated

- `improvements.md` - Copy-paste snippets
- `schema.json` - JSON-LD markup
```

### improvements.md

All generated improvements from section above.

### schema.json

Complete JSON-LD schema markup ready to paste into HTML `<head>`.

---

## Completion Message

After generating all files:

```
Analysis complete!

SEO Score: {X}/100 ({Status})
AEO Score: {X}/100 ({Status})

Top 3 fixes:
1. {Fix} → +{X} points
2. {Fix} → +{X} points
3. {Fix} → +{X} points

Files saved to: seo-reports/{slug}/
- report.md (full analysis)
- improvements.md (copy-paste snippets)
- schema.json (structured data)
```

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| URL unreachable | "Couldn't fetch {URL}. Check the URL or try a local file." |
| File not found | "File not found: {path}. Check the path and try again." |
| Empty content | "No analyzable content found. Ensure the page has body text." |
| Unsupported format | "Unsupported file type: {ext}. Use .md, .html, or .txt" |
