# Three Marketeers

A Claude Code plugin for creating stunning marketing websites with intentional design systems. No more generic dark mode templates — choose from 5 distinct visual identities through an interactive style discovery process.

## Installation

### Via Marketplace (Recommended)

```bash
/plugin marketplace add akhil-gautam/three-marketeers
```

Then browse and install the plugin using the `/plugin` menu in Claude Code.

### Manual Installation

Clone the repository and add it as a local plugin:

```bash
git clone https://github.com/akhil-gautam/three-marketeers.git
cd three-marketeers
```

Then in Claude Code, run:
```bash
/plugin add /path/to/three-marketeers
```

## Usage

Once installed, simply ask Claude to build a landing page:

```
Build me a landing page for my product
```

Claude will automatically:
1. Ask you 5 focused questions about mood, typography, color, animation, and visual style
2. Score your answers to recommend the best-fit design system
3. Apply that system's tokens rigorously to every design decision
4. Generate production-ready code (React/Next.js, HTML/CSS, or your preferred stack)

## Design Systems

| System | Vibe | Best For |
|--------|------|----------|
| **Minimalist Monochrome** | Editorial luxury, high-fashion | Luxury brands, portfolios, agencies |
| **Warm & Editorial** | Magazine sophistication | SaaS, productivity tools, content platforms |
| **Dark Cinematic** | Tech product launch | Developer tools, premium software, gaming |
| **Playful & Colorful** | Joyful approachability | Consumer apps, EdTech, creative tools |
| **Brutalist Tech** | Raw authenticity | Indie hackers, open source, technical products |

Each system includes complete specifications for:
- Color palettes with CSS custom properties
- Typography stacks and scales (display, body, mono)
- Border radius systems
- Shadow/depth approaches
- Texture patterns (with production CSS)
- Component styles (buttons, cards, inputs, links)
- Layout strategies and container widths
- Animation timing, easing, and techniques

## Examples

### Example 1: AI Startup Landing Page

```
Create a landing page for "Synth" — an AI music generation tool for independent musicians.

Target audience: Bedroom producers and indie artists aged 20-35
Mood: Mysterious, powerful, professional
Key features: AI-powered melody generation, stem separation, style transfer
CTA: "Start Creating Free"
```

**Likely result:** Dark Cinematic system with violet/cyan gradients, large commanding typography, and glow effects.

---

### Example 2: EdTech Platform

```
Build a landing page for "CodeBuddies" — a coding education platform for kids aged 8-14.

Tone: Fun, encouraging, not intimidating
Key sections: Hero, how it works, sample lessons, parent testimonials, pricing
The page should make coding feel like a game, not homework.
```

**Likely result:** Playful & Colorful system with bouncy animations, multiple accent colors, rounded corners, and friendly illustrations.

---

### Example 3: Developer Tool

```
Design a landing page for "gitsnap" — an open source CLI tool that creates instant Git snapshots.

Keep it minimal and technical. No marketing fluff.
Show the CLI in action. Include installation instructions.
Target: Senior developers who hate bloated tools.
```

**Likely result:** Brutalist Tech system with monospace typography, hard shadows, hyperlink blue, and zero border radius.

---

### Example 4: Design Agency Portfolio

```
Create a portfolio landing page for a high-end design agency.

Style: Editorial, magazine-like, sophisticated
Show 3-4 case study previews with large imagery
Include a manifesto section about their design philosophy
Mood: Confident but not arrogant
```

**Likely result:** Minimalist Monochrome system with oversized serif typography, black/white palette, sharp corners, and heavy horizontal rules.

---

### Example 5: SaaS Product

```
Build a landing page for "Harvest" — a time tracking tool for freelancers and small teams.

Warm and inviting, not cold or corporate
Key features: Simple timer, invoicing, reports
Show social proof from real freelancers
Pricing section with 3 tiers
```

**Likely result:** Warm & Editorial system with cream backgrounds, burnt orange accents, serif headlines, and soft shadows.

## What Makes This Different

**Before:** Claude generates the same dark gradient template for every landing page.

**After:**
- 5 questions determine the right aesthetic
- Each design system has 50+ specific tokens
- Typography, colors, shadows, animations — all defined
- The constraint becomes the creativity

## The 5 Style Discovery Questions

1. **First Impression** — What feeling should hit visitors in the first 3 seconds?
2. **Typography Character** — Classic serifs, modern sans, monospace, or rounded?
3. **Color Philosophy** — Monochrome, warm neutrals, dark gradients, vibrant, or raw contrast?
4. **Animation & Motion** — Subtle, elegant, cinematic, bouncy, or mechanical?
5. **Visual Complexity** — Stark simplicity, soft textures, layered depth, rich illustrations, or exposed grids?

Each answer awards points to 1-2 design systems. The highest score wins.

## Technical Details

- **Output:** Production-ready React/Next.js, HTML/CSS/JS, or your preferred stack
- **Performance:** 60fps animations, optimized assets
- **Accessibility:** WCAG compliant, keyboard navigation, screen reader friendly
- **Responsive:** Mobile-first, tested across breakpoints
- **SEO:** Semantic HTML, meta tags, structured data ready

## Contributing

Found a bug? Want to add a new design system? PRs welcome.

```bash
git clone https://github.com/akhil-gautam/three-marketeers.git
cd three-marketeers
# Make your changes to skills/landing-pages/SKILL.md
# Submit a PR
```

## License

MIT
