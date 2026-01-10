---
name: animated-landing-pages
description: Design and implement unforgettable, high-impact animated landing pages with cinematic motion, strong narrative flow, and a bold visual identity. Use this skill when the user asks for landing pages, marketing sites, product launches, or brand showcases.
license: MIT
---

# Animated Landing Pages Skill

This skill guides the creation of **distinctive, animation-first landing pages** that feel handcrafted, immersive, and intentional — never template-driven, never "AI brochureware."

## Input

The user provides landing page requirements:

- Product or brand context
- Target audience
- Tone and mood
- Conversion goals
- Technical constraints (framework, performance, SEO, accessibility)

---

## Style Discovery

Before writing any code, **discover the visual identity** through these 5 focused questions. Each answer maps to one or more design systems—tally the results to find the best fit.

### Question 1: First Impression
**"What feeling should hit visitors in the first 3 seconds?"**

| Answer | Points To |
|--------|-----------|
| A) Sophisticated calm and confidence | Minimalist Monochrome +1, Warm & Editorial +1 |
| B) Bold energy and forward momentum | Dark Cinematic +1, Brutalist Tech +1 |
| C) Friendly warmth and approachability | Warm & Editorial +1, Playful & Colorful +1 |
| D) Raw authenticity and edge | Brutalist Tech +1, Dark Cinematic +1 |
| E) Delight and curiosity | Playful & Colorful +2 |

### Question 2: Typography Character
**"Pick the typography personality that fits the brand:"**

| Answer | Points To |
|--------|-----------|
| A) Classic serifs — timeless, editorial | Minimalist Monochrome +1, Warm & Editorial +1 |
| B) Modern sans — clean, confident | Dark Cinematic +1, Warm & Editorial +1 |
| C) Monospace — technical, raw | Brutalist Tech +2 |
| D) Rounded/friendly — approachable | Playful & Colorful +2 |
| E) Display/experimental — bold, distinctive | Dark Cinematic +1, Brutalist Tech +1 |

### Question 3: Color Philosophy
**"How should color work on the page?"**

| Answer | Points To |
|--------|-----------|
| A) Pure restraint — black, white, maybe one accent | Minimalist Monochrome +2 |
| B) Warm neutrals with earthy accents | Warm & Editorial +2 |
| C) Rich darks with dramatic gradients | Dark Cinematic +2 |
| D) Vibrant palette with multiple colors | Playful & Colorful +2 |
| E) High contrast, raw, unpolished | Brutalist Tech +2 |

### Question 4: Animation & Motion
**"What motion philosophy fits the brand?"**

| Answer | Points To |
|--------|-----------|
| A) Subtle, almost invisible — let content breathe | Minimalist Monochrome +2 |
| B) Elegant transitions, soft reveals | Warm & Editorial +2 |
| C) Cinematic drama, bold entrances | Dark Cinematic +2 |
| D) Bouncy, elastic, playful physics | Playful & Colorful +2 |
| E) Mechanical, abrupt, intentionally jarring | Brutalist Tech +2 |

### Question 5: Visual Complexity
**"Which visual treatment appeals most?"**

| Answer | Points To |
|--------|-----------|
| A) Stark simplicity — content is king | Minimalist Monochrome +2 |
| B) Soft gradients, gentle textures | Warm & Editorial +2 |
| C) Layered depth, dramatic lighting | Dark Cinematic +2 |
| D) Illustrations, icons, visual richness | Playful & Colorful +2 |
| E) Exposed structure, grids, raw elements | Brutalist Tech +2 |

### Scoring

Tally points for each design system. Use the highest-scoring system. On a tie, present both options with their key differences and let the user choose.

**Maximum possible scores:** 10 points per system (if every answer favors it)

Once you've identified the design system, **apply it rigorously**. Every color, radius, shadow, and animation decision must come from that system's specification below.

---

## Design Systems

The following five design systems provide **complete, production-ready specifications**. Do not mix systems. Do not improvise outside these tokens. The constraint is the creativity.

---

### 1. Minimalist Monochrome

#### Design Philosophy

**Reduction to Essence.** Minimalist Monochrome strips design to its most fundamental elements: black, white, and typography. There are no accent colors to hide behind, no gradients to soften edges, no shadows to create false depth. Every design decision must stand on its own merit. This is design as discipline—where restraint becomes the ultimate form of expression.

**Emotional Keywords**: Austere, Authoritative, Timeless, Editorial, Intellectual, Dramatic, Refined, Stark, Confident, Uncompromising

This is the visual language of:
- High-end fashion editorials (Vogue, Harper's Bazaar covers)
- Architectural monographs and museum catalogs
- Luxury brand identities (Chanel, Celine, Bottega Veneta)
- Award-winning book design and fine typography
- Gallery exhibition materials

#### What This Design Is NOT

- Colorful or playful
- Soft, rounded, or friendly
- Gradient-based or with accent colors
- Shadow-heavy or "elevated"
- Generic or template-like
- Busy or cluttered

#### Color Tokens

```
background:       #FFFFFF (Pure white)
foreground:       #000000 (Pure black)
muted:            #F5F5F5 (Off-white for subtle backgrounds)
mutedForeground:  #525252 (Dark gray for secondary text)
accent:           #000000 (Black IS the accent)
accentForeground: #FFFFFF (White on black)
border:           #000000 (Black borders)
borderLight:      #E5E5E5 (Light gray for subtle dividers)
card:             #FFFFFF (White cards)
cardForeground:   #000000 (Black text)
ring:             #000000 (Black focus rings)
```

**Rule**: No other colors. Ever. The palette is absolute.

#### Typography

**Font Stack**:
- **Display/Headlines**: `"Playfair Display", Georgia, serif`
- **Body**: `"Source Serif 4", Georgia, serif`
- **Mono/Labels**: `"JetBrains Mono", monospace`

**Type Scale**:
```
xs:   0.75rem   (12px)
sm:   0.875rem  (14px)
base: 1rem     (16px)
lg:   1.125rem (18px)
xl:   1.25rem  (20px)
2xl:  1.5rem   (24px)
3xl:  2rem     (32px)
4xl:  2.5rem   (40px)
5xl:  3.5rem   (56px)
6xl:  4.5rem   (72px)
7xl:  6rem     (96px)
8xl:  8rem     (128px)
9xl:  10rem    (160px)
```

**Tracking & Leading**:
- Headlines: `tracking-tight` (-0.025em) or `tracking-tighter` (-0.05em)
- Body: `tracking-normal` (0)
- Small caps/Labels: `tracking-widest` (0.1em)
- Line heights: `leading-none` (1) for display, `leading-relaxed` (1.625) for body

#### Border Radius

```
ALL VALUES: 0px
```

No exceptions. Every element has sharp, 90-degree corners. This is non-negotiable.

#### Borders & Lines

```
hairline:  1px solid #E5E5E5
thin:      1px solid #000000
medium:    2px solid #000000
thick:     4px solid #000000
ultra:     8px solid #000000
```

#### Shadows

```
NONE
```

Depth is created through color inversion, border weight variation, scale contrast, and negative space.

#### Textures & Patterns (Required)

**Horizontal Lines (Global)**:
```css
background-image: repeating-linear-gradient(0deg, transparent, transparent 1px, #000 1px, #000 2px);
background-size: 100% 4px;
opacity: 0.015;
```

**Grid (for editorial sections)**:
```css
background-image: linear-gradient(#00000008 1px, transparent 1px), linear-gradient(90deg, #00000008 1px, transparent 1px);
background-size: 40px 40px;
```

**Noise Texture (paper-like quality)**:
```css
background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
opacity: 0.02;
```

#### Component Stylings

**Primary Button**:
- Background: #000000, Text: #FFFFFF
- Padding: px-8 py-4
- Font: uppercase, tracking-widest, font-medium, text-sm
- Hover: Invert to white bg, black text, black border
- Transition: 100ms max

**Secondary Button**:
- Background: transparent, Border: 2px solid #000000
- Hover: Fill black, text white

**Cards**:
- Border: 1px solid #000000
- Padding: p-6 or p-8
- No shadow, no radius

**Inputs**:
- Border: 2px solid #000000 (bottom only, or full)
- Focus: Border thickens to 4px
- No colored focus ring

#### Layout Strategy

- Container: max-w-6xl (1152px), px-6 md:px-8 lg:px-12
- Section spacing: py-24 md:py-32 lg:py-40
- Between sections: 4px or 8px black horizontal rule

#### Animation & Motion

**Philosophy**: Minimal and Instant

- Transitions: 0-100ms maximum
- Binary states: Sharp on/off, not gradual
- Hover: Full color inversion with 100ms transition
- No bounce, no spring, no parallax

#### Bold Choices (Non-Negotiable)

1. Oversized Hero Typography: At least one word in 8xl or larger
2. Heavy Horizontal Rules: 4px black lines between ALL major sections
3. Inverted Stats Section: Black background, white text
4. Sharp Everything: Zero border-radius everywhere
5. Typography as Graphics: Headlines that function as visual elements

#### What Success Looks Like

The page should feel like opening a high-end fashion magazine or walking through a modern art gallery. It should NOT feel like a generic website template or something that "needs a pop of color."

---

### 2. Warm & Editorial

#### Design Philosophy

**Approachable Sophistication.** Like a well-designed independent magazine or a thoughtful product studio's portfolio. This is the feeling of a sun-lit workspace with quality materials—warm, inviting, but never casual or unrefined.

**Emotional Keywords**: Welcoming, Trustworthy, Refined, Thoughtful, Calm, Premium, Human, Crafted

This is the visual language of:
- Independent magazines and literary journals
- Premium productivity tools (Notion, Linear, Airtable)
- Design-forward startups with taste
- Artisanal brands and craft businesses
- Editorial blogs and content platforms

#### What This Design Is NOT

- Cold or clinical
- Dark or dramatic
- Playful or bouncy
- Stark or austere
- Tech-bro or startup generic

#### Color Tokens

```
background:       #FDFBF7 (warm cream)
backgroundAlt:    #F5F1EA (light sand)
backgroundAccent: #FFF8F0 (soft peach tint)
foreground:       #1A1A1A (near-black, not pure)
foregroundMuted:  #5C5C5C (warm gray)
foregroundFaint:  #8A8A8A (light gray)
accentPrimary:    #D4622A (burnt orange/terracotta)
accentSecondary:  #2D5A4A (muted forest green)
accentTertiary:   #8B6B4D (warm brown)
border:           #E8E4DD (warm gray border)
borderStrong:     #C9C4BB (darker warm gray)
card:             #FFFFFF (pure white cards on cream)
cardForeground:   #1A1A1A
```

**Gradients**:
```css
--gradient-warm: linear-gradient(135deg, #FDF8F3 0%, #F5EDE3 100%);
--gradient-subtle: linear-gradient(180deg, #FDFBF7 0%, #F8F4ED 100%);
--gradient-accent: linear-gradient(135deg, #D4622A 0%, #B8522A 100%);
```

#### Typography

**Font Stack**:
- **Display**: `"Freight Display Pro", "Playfair Display", Georgia, serif`
- **Body**: `"Söhne", "Inter", system-ui, sans-serif`
- **Accent**: `"Freight Text Pro", Georgia, serif`

**Type Scale**:
```
sm:   0.875rem (14px)
base: 1rem    (16px)
lg:   1.125rem (18px)
xl:   1.25rem  (20px)
2xl:  1.5rem   (24px)
3xl:  2rem     (32px)
4xl:  2.5rem   (40px)
5xl:  3rem     (48px)
6xl:  4rem     (64px)
7xl:  6rem     (96px)
```

**Characteristics**:
- Headlines: Serif, tracking -0.02em, line-height 1.2
- Body: Sans-serif, line-height 1.6
- Pull quotes: Serif italic with accent color

#### Border Radius

```
sm:  4px  (inputs, small buttons)
md:  8px  (cards, buttons)
lg:  12px (containers, modals)
xl:  16px (hero elements)
```

#### Shadows

```
sm:    0 1px 3px rgba(26, 26, 26, 0.04)
md:    0 4px 12px rgba(26, 26, 26, 0.06)
lg:    0 8px 24px rgba(26, 26, 26, 0.08)
hover: 0 6px 16px rgba(26, 26, 26, 0.1)
```

Soft, diffused shadows. Never harsh. Elevation is subtle.

#### Textures & Patterns

**Paper Texture**:
```css
background-image: url("data:image/svg+xml,..."); /* noise */
opacity: 0.025;
```

**Organic Blob Shapes**: Use SVG blobs as decorative elements in accent colors at 5-10% opacity

**Hand-drawn Dividers**: Subtle wavy or imperfect lines for section breaks

#### Component Stylings

**Primary Button**:
- Background: accentPrimary (#D4622A), Text: white
- Padding: px-6 py-3
- Radius: 8px
- Shadow: sm
- Hover: Slight lift (translateY -1px), shadow increases

**Secondary Button**:
- Background: transparent
- Border: 1.5px solid borderStrong
- Hover: Background fills with backgroundAlt

**Cards**:
- Background: white
- Border: 1px solid border
- Radius: 12px
- Padding: 32-48px
- Shadow: sm, increases to md on hover

**Inputs**:
- Background: white
- Border: 1px solid border
- Radius: 4px
- Focus: Border becomes accentPrimary

#### Layout Strategy

- Container: max-w-3xl for reading, max-w-6xl for grids
- Section spacing: py-20 md:py-28 lg:py-36
- Generous whitespace between elements
- Asymmetric grids with purposeful negative space
- Content width rarely exceeds 680px for readability

#### Animation & Motion

**Easing**: `cubic-bezier(0.4, 0, 0.2, 1)` — smooth, natural

**Durations**:
- Interactions: 200-400ms
- Reveals: 600-800ms

**Techniques**:
- Subtle opacity fades (0 to 1)
- Gentle translateY (10-20px upward)
- No bounce, no spring
- Everything graceful and unhurried

#### Bold Choices (Non-Negotiable)

1. Serifs on headlines, always
2. Warm backgrounds, never pure white (#FFF)
3. Accent colors are earthy, never neon or saturated
4. Photography over illustration when using imagery
5. Quiet confidence over loud claims
6. At least one pull quote per long page

#### What Success Looks Like

The page feels like it was designed by someone who reads design books. Professional but not corporate. Warm but not casual. Visitors trust the brand immediately.

---

### 3. Dark Cinematic

#### Design Philosophy

**Dramatic Immersion.** The feeling of a high-end software product reveal or a premium tech keynote. Night-time energy. This design commands attention through bold contrasts, gradient glows, and theatrical presentation.

**Emotional Keywords**: Powerful, Premium, Cutting-edge, Immersive, Bold, Dramatic, Confident, Future-forward

This is the visual language of:
- Developer tools (Cursor, Raycast, Warp)
- High-end SaaS products (Vercel, Linear dark mode)
- Tech product launches and keynotes
- Gaming and creative software
- Premium subscription services

#### What This Design Is NOT

- Light or airy
- Soft or approachable
- Minimalist or restrained
- Traditional or conservative
- Corporate or enterprise-y

#### Color Tokens

```
background:       #09090B (rich black)
backgroundAlt:    #111113 (elevated surfaces)
backgroundCard:   #18181B (cards, inputs)
backgroundAccent: #1C1C1F (subtle highlights)
foreground:       #FAFAFA (near-white)
foregroundMuted:  #A1A1AA (zinc-400)
foregroundFaint:  #71717A (zinc-500)
accentPrimary:    #8B5CF6 (violet)
accentSecondary:  #06B6D4 (cyan)
accentTertiary:   #F97316 (orange for energy)
border:           #27272A (zinc-800)
borderLight:      #3F3F46 (zinc-700)
ring:             #8B5CF6 (violet focus ring)
```

**Gradients**:
```css
--gradient-hero: linear-gradient(180deg, #8B5CF6 0%, #06B6D4 50%, #09090B 100%);
--gradient-glow: radial-gradient(ellipse at center, rgba(139, 92, 246, 0.15) 0%, transparent 70%);
--gradient-card: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, transparent 100%);
--gradient-text: linear-gradient(90deg, #8B5CF6, #06B6D4);
```

#### Typography

**Font Stack**:
- **Display**: `"Cal Sans", "Satoshi", "Geist", system-ui, sans-serif`
- **Body**: `"Geist", "Inter", system-ui, sans-serif`
- **Mono**: `"Geist Mono", "Berkeley Mono", "SF Mono", monospace`

**Type Scale**:
```
xs:   0.75rem  (12px)
sm:   0.875rem (14px)
base: 1rem    (16px)
lg:   1.25rem  (20px)
xl:   1.75rem  (28px)
2xl:  2.5rem   (40px)
3xl:  3.5rem   (56px)
4xl:  5rem     (80px)
5xl:  7.5rem   (120px)
```

**Characteristics**:
- Headlines: Large, bold, tracking -0.03em, line-height 1.1
- Body: Regular weight, line-height 1.6
- Gradient text for key headlines

#### Border Radius

```
sm:   6px
md:   10px
lg:   16px
xl:   24px
pill: 9999px (tags, badges)
```

#### Shadows

```
sm:       0 1px 2px rgba(0, 0, 0, 0.5)
md:       0 4px 16px rgba(0, 0, 0, 0.6)
lg:       0 8px 32px rgba(0, 0, 0, 0.7)
glow:     0 0 40px rgba(139, 92, 246, 0.3)
glowCyan: 0 0 40px rgba(6, 182, 212, 0.2)
```

Shadows are dark and heavy. Glows provide the "light source."

#### Textures & Patterns

**Noise Grain** (5-8% opacity on backgrounds):
```css
background-image: url("data:image/svg+xml,...");
opacity: 0.06;
```

**Grid Pattern**:
```css
background-image: linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
                  linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
background-size: 60px 60px;
```

**Gradient Mesh**: Large radial gradients with accent colors at low opacity for hero backgrounds

**Light Beams**: Diagonal or radial gradient rays emanating from focal points

#### Component Stylings

**Primary Button**:
- Background: gradient (violet to cyan)
- Text: white
- Padding: px-6 py-3
- Radius: 10px
- Shadow: glow
- Hover: Glow intensifies, slight scale (1.02)

**Secondary Button**:
- Background: transparent
- Border: 1px solid borderLight
- Hover: Background fills with backgroundCard

**Ghost Button**:
- Text only with accent color
- Arrow animates right on hover

**Cards**:
- Background: rgba(255,255,255,0.05) with backdrop-blur
- Border: 1px solid rgba(255,255,255,0.1)
- Radius: 16px
- Hover: Border brightens, subtle glow

**Inputs**:
- Background: backgroundCard
- Border: 1px solid border
- Focus: Border becomes accentPrimary with glow

#### Layout Strategy

- Container: max-w-7xl (1280px)
- Section spacing: py-28 md:py-40 lg:py-52
- Full-bleed hero sections with dramatic gradients
- Bento grid layouts with varying cell sizes
- Sticky elements for scroll-driven reveals

#### Animation & Motion

**Easing**: `cubic-bezier(0.16, 1, 0.3, 1)` — dramatic, cinematic

**Durations**:
- Interactions: 300-500ms
- Reveals: 800-1200ms

**Techniques**:
- Staggered entrance animations (50-100ms delays)
- Scale transforms (0.95 to 1) combined with opacity
- Glow pulse animations on CTAs
- Parallax depth on hero elements
- Gradient position animations

#### Bold Choices (Non-Negotiable)

1. Always dark, no light mode option
2. Gradients are bold, not subtle
3. At least one "glow" element per section
4. Typography is large and commanding (5xl+ for hero)
5. Interactions feel premium and physics-based
6. Hero section dominates viewport

#### What Success Looks Like

The page feels like a product launch event. Visitors feel like they're seeing something important and cutting-edge. High perceived value. You want to use the product before you even know what it does.

---

### 4. Playful & Colorful

#### Design Philosophy

**Joyful Approachability.** The feeling of a product that doesn't take itself too seriously. Inviting, energetic, and fun to explore. Every interaction should bring a small moment of delight.

**Emotional Keywords**: Friendly, Fun, Energetic, Approachable, Optimistic, Creative, Accessible, Delightful

This is the visual language of:
- Consumer-friendly SaaS (Notion, Figma, Loom)
- Creative tools and platforms
- Collaboration software (Slack, Discord)
- EdTech and learning platforms
- Startups targeting broad audiences

#### What This Design Is NOT

- Serious or formal
- Dark or moody
- Minimal or restrained
- Corporate or enterprise
- Exclusive or intimidating

#### Color Tokens

```
background:       #FFFFFF (pure white)
backgroundAlt:    #F9FAFB (cool gray)
backgroundYellow: #FEF3C7 (warm yellow tint)
backgroundBlue:   #DBEAFE (soft blue tint)
backgroundPink:   #FCE7F3 (soft pink tint)
backgroundGreen:  #D1FAE5 (soft green tint)
backgroundPurple: #EDE9FE (soft purple tint)
foreground:       #111827 (gray-900)
foregroundMuted:  #4B5563 (gray-600)
foregroundFaint:  #9CA3AF (gray-400)
accentYellow:     #F59E0B
accentBlue:       #3B82F6
accentPink:       #EC4899
accentGreen:      #10B981
accentPurple:     #8B5CF6
accentOrange:     #F97316
border:           #E5E7EB (gray-200)
borderStrong:     #D1D5DB (gray-300)
```

**Gradients**:
```css
--gradient-rainbow: linear-gradient(90deg, #F59E0B, #EC4899, #8B5CF6, #3B82F6);
--gradient-sunset: linear-gradient(135deg, #F97316 0%, #EC4899 100%);
--gradient-ocean: linear-gradient(135deg, #3B82F6 0%, #10B981 100%);
```

#### Typography

**Font Stack**:
- **Display**: `"Cabinet Grotesk", "Gordita", "Nunito", sans-serif`
- **Body**: `"Nunito", "DM Sans", system-ui, sans-serif`
- **Mono**: `"JetBrains Mono", monospace`

**Type Scale**:
```
sm:   0.875rem (14px)
base: 1rem    (16px)
lg:   1.125rem (18px)
xl:   1.25rem  (20px)
2xl:  1.5rem   (24px)
3xl:  2rem     (32px)
4xl:  2.5rem   (40px)
5xl:  3rem     (48px)
6xl:  4rem     (64px)
7xl:  5rem     (80px)
```

**Characteristics**:
- Headlines: Bold (700) or Black (900), tracking -0.01em
- Body: Regular (400) or Medium (500), line-height 1.6
- Personality in microcopy

#### Border Radius

```
sm:   8px
md:   12px
lg:   20px
xl:   32px
full: 9999px (pills, avatars, floating elements)
```

Everything is rounded. Sharp corners are forbidden.

#### Shadows

```
sm:      0 2px 4px rgba(0, 0, 0, 0.05)
md:      0 4px 12px rgba(0, 0, 0, 0.08)
lg:      0 8px 24px rgba(0, 0, 0, 0.12)
colored: 0 8px 24px rgba(59, 130, 246, 0.25)
float:   0 20px 40px rgba(0, 0, 0, 0.1)
```

Shadows are soft and can be colored to match accent backgrounds.

#### Textures & Patterns

**Dotted Grid**:
```css
background-image: radial-gradient(circle, #00000010 1px, transparent 1px);
background-size: 20px 20px;
```

**Blob Shapes**: Organic SVG blobs in accent colors as decorative elements

**Doodle Illustrations**: Hand-drawn-style icons and illustrations

**Confetti/Particles**: Sparingly, for celebration moments

#### Component Stylings

**Primary Button**:
- Background: accentBlue or accentPurple
- Text: white
- Padding: px-6 py-3
- Radius: 12px (or full for pill)
- Hover: Scale 1.02-1.05, shadow increases
- Optional: Emoji in button text

**Secondary Button**:
- Background: backgroundAlt
- Border: 1.5px solid borderStrong
- Hover: Background shifts to tinted color

**Cards**:
- Background: white or tinted (yellow, blue, pink, etc.)
- Radius: 20px
- Padding: 24-32px
- Shadow: md
- Icon or illustration at top

**Inputs**:
- Background: white
- Border: 2px solid border
- Radius: 12px
- Focus: Border becomes accent color (thick)

**Tags/Badges**:
- Pill shaped (full radius)
- Tinted background with matching text
- Small text, medium weight

#### Layout Strategy

- Container: max-w-6xl
- Section spacing: py-20 md:py-28
- Sections alternate between white and tinted backgrounds
- Asymmetric layouts with floating decorative elements
- Feature grids with icon-first cards
- Overlapping elements and stacked illustrations

#### Animation & Motion

**Easing**: `cubic-bezier(0.34, 1.56, 0.64, 1)` — bouncy, elastic

**Durations**:
- Interactions: 200-400ms (snappy)
- Reveals: 500-700ms

**Techniques**:
- Scale bounce on hover (1.02-1.05)
- Rotate wobble on icons (±5deg)
- Elastic entrance animations
- Floating idle animations on decorative elements (2-4s cycles)
- Confetti burst on success states

#### Bold Choices (Non-Negotiable)

1. Multiple accent colors used throughout, not just one
2. Rounded corners everywhere, no exceptions (minimum 8px)
3. At least one bouncy/elastic animation per section
4. Illustrations or icons are mandatory, not optional
5. Personality in microcopy (friendly, conversational tone)
6. Tinted section backgrounds alternate

#### What Success Looks Like

Visitors smile. The page feels approachable and makes complex products feel simple. The design invites exploration. You want to sign up just to see more.

---

### 5. Brutalist Tech

#### Design Philosophy

**Raw Authenticity.** Function over form. Deliberately rough around the edges. This design refuses to polish away its edges or hide its structure. It's honest, unpretentious, and stands out by refusing to conform.

**Emotional Keywords**: Raw, Honest, Technical, Unpolished, Anti-design, Authentic, Direct, Functional, No-nonsense

This is the visual language of:
- Hacker culture and developer tools
- Independent software and indie hackers
- Open source projects
- Technical documentation
- Anti-establishment tech brands

#### What This Design Is NOT

- Pretty or polished
- Soft or approachable
- Colorful or playful
- Corporate or marketing-speak
- Trying to impress

#### Color Tokens

```
background:       #FFFFFF (stark white)
backgroundAlt:    #F0F0F0 (light gray)
backgroundDark:   #000000 (pure black for contrast blocks)
backgroundCode:   #1E1E1E (dark blocks for code)
foreground:       #000000 (pure black)
foregroundMuted:  #333333 (dark gray)
foregroundInverse:#FFFFFF (white on black)
accentPrimary:    #0000FF (pure blue — hyperlink blue)
accentDanger:     #FF0000 (pure red — for emphasis)
accentSuccess:    #00FF00 (terminal green — sparingly)
border:           #000000 (bold black)
borderLight:      #CCCCCC (gray for subtle dividers)
```

No gradients. Ever.

#### Typography

**Font Stack**:
- **Display**: `"Space Mono", "IBM Plex Mono", "Courier New", monospace`
- **Body**: `"Space Mono", "JetBrains Mono", monospace`
- **System**: `system-ui, sans-serif` (for contrast/labels only)

**Type Scale**:
```
xs:   0.75rem  (12px)
sm:   0.875rem (14px)
base: 1rem    (16px)
lg:   1.25rem  (20px)
xl:   1.5rem   (24px)
2xl:  2rem     (32px)
3xl:  3rem     (48px)
4xl:  4.5rem   (72px)
```

**Characteristics**:
- Monospace everywhere, no exceptions
- Line-height 1.7 for body (generous for mono readability)
- ALL CAPS for buttons and labels with 0.1em tracking
- No italic (mono italic is usually ugly)

#### Border Radius

```
ALL VALUES: 0px
```

No rounded corners. Ever. Rectangles only. This is absolute.

#### Shadows

```
hard:    4px 4px 0 #000000
hardLg:  8px 8px 0 #000000
```

Hard-edge shadows only. No blur. No softness. Shadows are offset boxes, not glows.

#### Textures & Patterns

**Exposed Grid Lines**:
```css
background-image: linear-gradient(#000 1px, transparent 1px),
                  linear-gradient(90deg, #000 1px, transparent 1px);
background-size: 20px 20px;
opacity: 0.05;
```

**ASCII Art**: Use ASCII characters for decorative elements

**Dither Patterns**: Halftone or dither effects for images

**Visible Table Borders**: 1-2px black borders on all table cells

#### Component Stylings

**Primary Button**:
- Background: #000000
- Text: #FFFFFF, ALL CAPS, tracking-widest
- Padding: px-6 py-3
- Border: 2px solid #000000
- Shadow: hard (4px 4px 0 #000)
- Hover: Invert (white bg, black text), shadow removes
- No radius

**Secondary Button**:
- Background: transparent
- Border: 2px solid #000000
- Text: #000000
- Hover: Background fills black, text white

**Cards**:
- Border: 2-4px solid #000000
- No background (or white)
- No radius
- Shadow: hard or hardLg
- Padding: 16-24px

**Inputs**:
- Border: 2px solid #000000
- Background: white
- No radius
- Font: monospace
- Focus: Border thickens to 3px

**Links**:
- Color: #0000FF (hyperlink blue)
- Always underlined
- Visited: #800080 (purple)

**Tables**:
- Visible borders on all cells
- No zebra striping
- Header row: black background, white text

#### Layout Strategy

- Container: max-w-3xl (600-800px fixed width)
- Single column or simple 2-column grids
- Content-first, decoration-last
- Sections separated by thick horizontal rules (4px)
- No fancy layouts—simplicity is the point
- Visible container borders (optional, for emphasis)

#### Animation & Motion

**Easing**: `linear` or `steps(n)` — mechanical, not smooth

**Durations**:
- Instant (50-100ms) for state changes
- OR deliberately slow (1s+) for effect

**Techniques**:
- No smooth transitions on hover—instant state changes
- Typing animations for text reveals
- Cursor blink effects
- Glitch effects (sparingly, advanced)
- Step-based animations, not eased

#### Bold Choices (Non-Negotiable)

1. Monospace typography everywhere, no exceptions
2. Zero border radius on everything, ever
3. Black borders are mandatory on interactive elements
4. No gradients, no soft shadows, no glows
5. Links are blue (#0000FF) and underlined, always
6. Function over form in every decision
7. Content is the design

#### What Success Looks Like

The page feels honest and unpretentious. Technical users respect the aesthetic. It stands out by refusing to conform. The message is clear: "We care about the product, not the marketing." Visitors know exactly what they're getting.

---

## Narrative & Motion Thinking

Before coding, **design the story**, not just the layout:

### First Impression (0–3s)

What emotion hits immediately on load? Awe, curiosity, confidence, mystery, playfulness?

### Narrative Arc

Landing pages are stories:

- **Hook** → Intrigue
- **Value** → Proof
- **Momentum** → Conversion

Motion should _guide attention_, not decorate randomly.

### Aesthetic Direction

**Use the Style Discovery questions above to identify the right design system, then apply it completely.** The five systems are:

1. **Minimalist Monochrome** — Editorial, austere, typography-driven
2. **Warm & Editorial** — Inviting, sophisticated, magazine-like
3. **Dark Cinematic** — Dramatic, premium, tech-forward
4. **Playful & Colorful** — Friendly, bouncy, approachable
5. **Brutalist Tech** — Raw, honest, function-first

Each system has complete specifications for colors, typography, borders, shadows, textures, components, layout, and motion. Do not improvise outside the chosen system's tokens.

### Signature Moment

Every great landing page has **one unforgettable interaction**:

- A hero animation
- A scroll-driven reveal
- A transformation moment
- A typographic stunt

This is the page's "screenshot moment."

> **CRITICAL**: Motion must feel _designed_, not sprinkled. Choose a clear animation philosophy (cinematic easing, snappy physics, elastic playfulness, mechanical precision) and apply it consistently.

---

## Reference Patterns

Patterns drawn from distinctive landing pages (Cursor, Pulley, Anytype, Flakes, Pylar, Unloop, LiveDocs).

### Visual Design

**Theme Systems**

- Implement dual light/dark modes using CSS custom properties
- Consider making theme toggle a "moment" — Flakes uses a diagonal-sweep clip-path animation during transitions
- Dark-first for developer/technical audiences; warm gradients for approachable/creative products

**Typography Strategy**

- Custom display fonts create brand identity (Cursor uses CursorGothic)
- Mono fonts signal technical credibility (BerkeleyMono, Geist Mono)
- Use weight shifts (500→700) for emphasis rather than multiple font families
- System fonts are acceptable for body if display type carries personality

**Color Restraint**

- Single accent color for CTAs and active states (Pulley: #df6631 orange)
- Warm gradients (315deg, pink-to-cream) for organic feel (Anytype)
- Dark themes should feel intentional — rich blacks, not gray defaults

**Layout Choices**

- Container system with size variants (small/medium/large) for rhythm
- Asymmetrical heroes: narrow text column + expansive imagery
- Card-based feature grids with consistent spacing
- Whitespace as deliberate design element, not leftover space

### Motion Techniques

**Scroll-Triggered Reveals**

- Elements translate 20-30px vertically with opacity fade on viewport entry
- Use Intersection Observer, not scroll event listeners
- Stagger timing between elements (50-100ms delays) for choreographed feel
- Trigger at 10-30% viewport threshold, not on first pixel

**Hover Physics**

- Spin + deceleration on icons (feels physical, not mechanical)
- Opacity reveals for secondary elements (arrows, labels) — 150ms duration
- Weight/color shifts on navigation items simultaneously
- Avoid transform scale on everything — it's overused

**Continuous Ambient Motion**

- Logo carousels: 60-180 second infinite loops, translateX-based
- Sticky gradient backgrounds that maintain continuity during scroll
- Decorative vectors with subtle float animations (3s cycles)
- Auto-playing theme transitions as idle "performances"

**Video/Media Behavior**

- Play/pause videos based on viewport visibility (30% threshold)
- Lazy-load heavy assets on first scroll or interaction
- Never autoplay with sound; muted loops only

**Timing Standards**

- Micro-interactions: 0.15-0.3s (hover states, reveals)
- Section transitions: 0.8-1s (scroll-driven, entrances)
- Ambient loops: 3-8s cycles (floating, theme sweeps)
- Easing: ease-out for entrances, ease-in-out for continuous motion

### Content Structure

**Hero Formulas**

- Problem → Benefit → Outcome: "Manage equity. Make decisions. Get back to work."
- Single bold promise: "Built to make you extraordinarily productive"
- Emotional + curiosity: "See yourself clearly. Find your plot twist."
- Keep to 8 words or fewer for primary headline

**Audience Segmentation**

- Segment by role before listing features: "When you're a founder..." / "When you're a finance leader..."
- Use role-based cards: Product Builders, Growth Teams, Engineers
- Personalizes value props immediately; avoids generic feature dumps

**Social Proof Patterns**

- Place "Trusted by X companies" + logo carousel immediately after hero
- Pull testimonials from varied sources (Twitter, Product Hunt, Reddit) — diversity builds credibility
- Include specific titles and measurable outcomes: "CEO at Linear" not just "Karri S."
- Three testimonial sizes (medium/large/huge) prevent visual monotony

**Competitive Positioning**

- "Replaces X" blocks with 5-9 competitor logos (LiveDocs pattern)
- Visual positioning against known tools anchors your product

**Simplification Patterns**

- Three-step explanations: "Map It → See It → Change It"
- Reduces complexity to digestible chunks; odd numbers work best

**CTA Strategy**

- One primary action, repeated 3+ times with identical phrasing
- Friction reducers adjacent to CTAs: "No credit card required" / "No signup needed"
- Secondary CTAs use directional arrows (→, ↗) to signal intent

---

## Implementation Expectations

Generate **real, production-grade code** (HTML/CSS/JS, React, Next.js, etc.) that is:

- Visually striking and brand-forward
- Smooth at 60fps (or it doesn't ship)
- Accessible and keyboard-safe
- SEO-aware (no animation-only content traps)
- Responsive with intent (not shrink-and-stack laziness)

---

## Motion Guidelines

### Hero Section

The hero is sacred. Use:

- Staggered text reveals
- Large-scale typography motion
- Subtle parallax or depth
- One decisive animation sequence on load

> Avoid autoplay chaos. One strong entrance beats ten weak effects.

### Scroll-Driven Storytelling

Use scroll as a narrative device:

- Progressive reveals
- Section-to-section transitions
- Sticky moments with evolving content

Prefer:

- CSS scroll-linked animations
- Intersection Observer
- Motion libraries (GSAP, Motion, Framer Motion) **only where justified**

### Typography as Motion

Text is not static. Animate:

- Line-by-line entrances
- Word masks
- Letter spacing shifts
- Directional movement

Use typography to _set rhythm_, not just convey words.

### Micro vs Macro Motion

Fewer animations, higher quality.

**Macro moments:**

- Page load
- Section transitions

**Micro moments:**

- Button hover physics
- CTA emphasis
- Cursor interactions (sparingly, tastefully)

> No confetti-on-hover nonsense.

---

## Visual & Aesthetic Rules

> **Note**: For specific color palettes, typography stacks, border radii, shadows, and component styles, use the tokens defined in your chosen Design System above. The rules below are universal principles that apply across all systems.

### Typography

- Use distinctive, characterful fonts
- Pair display fonts with elegant body text
- NEVER default to Inter, Roboto, system UI, or overused tech fonts

### Color & Atmosphere

- Commit to a mood
- Use contrast boldly
- Dark themes should feel intentional, not "developer dark"
- Light themes should feel editorial, not SaaS bland

### Depth & Texture

- Grain
- Noise
- Subtle blur
- Light/shadow layers
- Gradient meshes (used with restraint)

### Layouts

- Break grids
- Use asymmetry
- Embrace overlap and negative space
- Let content breathe OR overwhelm — but choose one

---

## Anti-Patterns

Avoid these completely:

- Generic SaaS layouts
- Purple gradients on white
- Predictable hero-left / image-right patterns
- Stock-illustration vibes
- Overused animation presets
- "Everything fades up on scroll" syndrome

> If it looks like it came from a landing page generator, start over.

---

## Philosophy

> Landing pages are not apps. They are **performances**.

This skill exists to create pages that:

- Feel directed, not assembled
- Move with intention
- Leave an emotional residue
- Make users scroll even when they already understand the product

**Think like a designer, animate like a filmmaker, and code like an engineer.**

No fear. No templates. No apologies.
