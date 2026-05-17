# SPEC.md — Ravenhill Farm Book Landing Page

## 1. Concept & Vision

A single-page book landing page for *The Whispers of Ravenhill Farm* — a gothic family thriller. The page should feel like stepping into the book's atmosphere: dark, brooding, quietly terrifying, with the weight of old secrets pressing through every pixel. This is not a commerce page — it's a portal. The reader lands, feels the dread, and buys the book.

**Tagline:** "Some places remember... and they don't forgive."
**Author:** Luis De Sousa
**Genre:** Gothic family thriller / literary horror

---

## 2. Design Language

### Aesthetic Direction
**Gothic cinematic horror** — like the book cover brought to life as a web experience. Think: slow fog rolls across the screen, a single warm light glows against overwhelming darkness, the typography feels carved and weathered. Not campy, not slasher — literary horror that respects the reader's intelligence.

### Color Palette
| Role | Hex | Use |
|------|-----|-----|
| Background | `#0a0908` | Near-black, slightly warm |
| Surface | `#141210` | Card/section backgrounds |
| Primary Text | `#e8e0d0` | Warm cream — readable on dark |
| Muted Text | `#8a7f6e` | Subtitles, secondary copy |
| Accent Warm | `#c9643a` | Buttons, highlights (lit window orange) |
| Accent Glow | `#f5a623` | Hover states, subtle glows |
| Fog/Mist | `rgba(200,190,170,0.06)` | Overlay texture on hero |

### Typography
- **Headings:** `Cormorant Garamond` (Google Fonts) — elegant, literary serif, slightly distressed feel
- **Body:** `Crimson Text` (Google Fonts) — readable serif for prose, classic book feel
- **UI/CTA:** `Montserrat` (Google Fonts) — clean sans-serif for buttons, labels
- **Title treatment:** Cormorant Garamond, uppercase, letter-spaced — weathered, gothic weight

### Spatial System
- Generous whitespace — sections breathe, nothing is cramped
- Max content width: 720px (centered) — keeps reading comfortable
- Section padding: 80px–120px top/bottom on desktop, 48px on mobile
- Vertical rhythm: 1.8 line-height for body text

### Motion Philosophy
- **Hero:** Subtle CSS fog/mist overlay on the cover image, slow parallax drift
- **Scroll reveals:** Sections fade in and slide up on scroll (Intersection Observer)
- **CTA button:** Warm glow pulse on hover — like the lit window beckoning
- **No jarring animation** — everything slow, atmospheric, deliberate

### Visual Assets
- **Cover image:** `ravenhill_cover.jpg` (provided by Luis — atmospheric farmhouse with lit window, ravens, fog)
- **Icons:** None needed — typography and atmosphere carry the page
- **Decorative:** CSS-only fog overlay, subtle grain texture on dark sections
- **Background:** Near-black with very subtle warm noise texture

---

## 3. Layout & Structure

### Page Flow (top to bottom)

```
┌─────────────────────────────────────────┐
│  HERO                                   │
│  Full-viewport-height section          │
│  Cover image (full bleed, dark overlay)│
│  Title + tagline centered over image    │
│  "Buy on Amazon" CTA button            │
│  Gentle scroll indicator               │
├─────────────────────────────────────────┤
│  THE HOOK                               │
│  ~2 paragraph book blurb, no spoilers  │
│  Atmospheric, builds dread             │
│  "One family. One house. Twenty-six    │
│   children."                            │
├─────────────────────────────────────────┤
│  WHAT READERS SAY                       │
│  3–4 pull quote testimonials          │
│  Styled as book review cards          │
├─────────────────────────────────────────┤
│  ABOUT THE AUTHOR                      │
│  Luis De Sousa bio                    │
│  Clean, dignified layout               │
├─────────────────────────────────────────┤
│  JOIN THE READERS LIST                 │
│  Email capture form (inline)          │
│  "Be the first to know about new books" │
├─────────────────────────────────────────┤
│  FOOTER                                │
│  Amazon link | Social links | Copyright │
└─────────────────────────────────────────┘
```

### Responsive Strategy
- Mobile-first breakpoints: 375px / 768px / 1200px
- Hero image: `object-fit: cover`, 100vh on mobile
- Testimonial grid: 1 col mobile → 2 col tablet → 4 col desktop
- Single column on all sections for readability
- Font sizes scale with clamp() for fluid typography

---

## 4. Features & Interactions

### Hero Section
- Full-viewport background: cover image with dark gradient overlay (bottom-heavy, like fog rolling in from the ground)
- Title: "THE WHISPERS OF RAVENHILL FARM" — large, white, Cormorant Garamond, uppercase
- Subtitle/tagline: *"Some places remember... and they don't forgive."* — italic, muted cream
- CTA: "Buy on Amazon" button — warm orange accent, rounded, glows on hover
- On click: opens Amazon UK product page in new tab
- Scroll indicator: subtle animated chevron

### The Hook (Book Blurb)
- Two atmospheric paragraphs — no plot spoilers, just the hook
- Opening sentence should pull readers in immediately
- Max ~200 words total
- "Available now on Amazon" italic footnote at end

### What Readers Say
- 4 review pull quotes displayed in cards
- Each card: quote text + attribution (name + star rating)
- 2-column grid on tablet+, 1-col on mobile
- Cards have subtle warm border, dark surface background

### About the Author
- Left/right split on desktop: author name + short bio on right, clean space on left
- Single column on mobile
- Author name in display type
- Short bio (~80 words): Luis De Sousa, gothic thriller writer

### Join the Readers List
- Heading: "Join the Readers List"
- Subtext: "Be the first to hear about new releases and exclusive chapters."
- Email input + "Subscribe" button (inline, not stacked)
- On submit: show inline success message "You're in! Check your inbox."
- Form action: mailto: link to nelson6737@yahoo.com as interim (no backend needed — shows Luis's email as the list address)
- Note: can be wired to Mailchimp/Resend later

### Footer
- Minimal: Amazon link | © 2026 Luis De Sousa | "The Whispers of Ravenhill Farm"
- All text muted, small

### Interactions
- All section transitions: fade + slide up on scroll (CSS class toggled via JS IntersectionObserver)
- CTA button: scale(1.03) + orange glow on hover, scale(0.98) on active
- Email form: success state replaces form inline
- Smooth scroll to sections when nav links clicked

---

## 5. Component Inventory

### Hero
- States: default (loads immediately), scroll-fade (opacity reduces as user scrolls)
- Background: cover image + gradient overlay
- No nav needed — single-page, no navigation links

### CTA Button ("Buy on Amazon")
- Default: `#c9643a` background, cream text, rounded corners (8px)
- Hover: lighter orange `#e07a4a`, subtle box-shadow glow, scale up slightly
- Active: darker `#a8482a`, scale down
- External link icon after text

### Testimonial Card
- Default: `#141210` background, warm cream border (1px), padding 24px
- Quote marks: decorative large `"` in accent warm color
- Attribution: name + star rating below quote

### Email Capture Form
- Input: dark background (`#1a1816`), cream border, placeholder in muted color
- Button: same style as CTA
- Success state: replaces form with "✓ You're in!" message in accent warm

---

## 6. Technical Approach

- **Single HTML file** with embedded CSS and JS — no build step needed
- **Google Fonts** loaded via `<link>` (Cormorant Garamond, Crimson Text, Montserrat)
- **No framework** — pure HTML/CSS/JS, works on any host (Netlify, GitHub Pages, Railway)
- **No backend** — email capture goes to `mailto:nelson6737@yahoo.com` as interim or mailto-based action
- **File to produce:** `index.html` — self-contained, deployable immediately
- **Images:** Cover image referenced as `ravenhill_cover.jpg` in same directory
- **Hosting recommendation:** Netlify free tier — drag-and-drop deploy, SSL included

---

## Content Draft

### Hero
**Title:** THE WHISPERS OF RAVENHILL FARM
**Tagline:** "Some places remember... and they don't forgive."

### The Hook
*The De Sousa family expected a fresh start when they moved to Ravenhill Farm. They got something else.*

*Set in the wild reaches of rural England, this is a story about what happens when a house that's been holding secrets for nearly a century finally finds someone who'll listen. Twenty-six children. One farmhouse. And the ghost of a girl who just wants someone to say her name.*

*Some houses hold secrets. This one held the children themselves.*

*Available now on Amazon.*

### About the Author
**Luis De Sousa** writes gothic family thrillers that linger long after the last page. Born in Portugal, he now lives in the UK, where he divides his time between building software businesses and crafting dark, atmospheric stories about the重量 that the past places on the present.