# Posters, Social Graphics, Infographics & Carousels

Synthesized from `anthropics/canvas-design`, `nicobailon/visual-explainer`, `charlie947/graphic-designer` + `gemini-carousel`, and `inference-sh/social-media-carousel`. Load when designing a social post graphic, poster, diagram, infographic, or LinkedIn/Instagram carousel.

## 1. Where to Design & Render (Pick the Right Engine)

| Content Type | Best Engine | Why |
|---|---|---|
| **Technical diagrams, frameworks, before/after comparisons, data cards, LinkedIn PDF carousels** | **HTML/CSS + Inline SVG -> Playwright/Browser 2x DPR PNG or PDF** | Razor-sharp typography, zero AI text misspelling, exact dimensions, 100% editable |
| **Artistic/editorial posters, textured art, whiteboard marker recaps, photorealistic visuals** | **Built-in `image-generator` (Nano Banana)** (or prompt-ready brief) | Authentic texture, lighting, and illustration depth — keep embedded text `<= 30–40 words` |
| **Team-editable brand decks / marketing templates** | **Canva / Figma** (when user wants direct manual editing afterward) | Native team collaboration & brand kits |

Never hand off unrendered HTML or an uninspected prompt as "visually verified" — state status honestly (`HTML + inspected PNG`, `generated & inspected PNG`, or `prompt-ready`).

## 2. Design Principles (90% Visual, 10% Essential Text)

1. **0.5-Second Scroll-Stop & Caption Synergy:** In a feed, the visual stops the thumb before a single caption word is read. Show the **before/after tension, mechanism, or headline digit** visually — never paste the caption text onto the image.
2. **Commit a Visual Philosophy first (`canvas-design`):** Pick 1 named aesthetic + custom OKLCH palette (from `design/core-craft.md`) before laying out elements. Ban stock Tailwind purple/indigo gradients, emoji bullets, clip-art mascots, generic `01/02/03` filler, and dense paragraphs on images.
3. **Draw the mechanism, not labeled boxes (`visual-explainer`):** One claim per visual. Every arrow gets a verb (`loads 38L`, `blocks`). Show differences side-by-side (before vs. after) and give numbers visual form (bars, waffle grids, scale contrast).
4. **Typography & breathing room:** Target **`<= 35–40 words`** per poster/slide. Outer padding `>= 48–80px`. At `1080px` width: headline `48–72px` bold, body `24–28px` regular (`line-height: 1.4–1.55`), captions `18–22px`, contrast `>= 4.5:1`. Nothing overlaps or touches canvas edges.

## 3. Platform Dimensions & Carousel Architecture

- **LinkedIn / Instagram feed (default):** `1080 x 1350` (4:5 vertical — maximizes mobile feed real estate).
- **X / Twitter / OG cards / YouTube:** `1600 x 900` (16:9) or `1080 x 1080` (1:1).
- **Carousel structure (6–8 slides, gate brief for approval before rendering all slides):**
  - **Slide 1 (Cover):** Bold claim or before/after hook (`<= 8 words`), visually distinct from body slides.
  - **Slide 2 (Context):** The concrete pain or hidden cost.
  - **Slides 3 to N-1 (Body):** Strictly **one idea/diagram per slide** (headline `<= 8 words`, body `<= 15–25 words`). Lock identical margins, font family, alignment, and accent across every slide.
  - **Slide N (Ending):** Concrete action or takeaway (distinct layout; CTA only if real and user-approved).

## 4. Feed-Size Inspection Gate (Mandatory Before Shipping)

Inspect every exported PNG/PDF at **two sizes**:
1. **Full resolution** — exact spelling, alignment, contrast, margins, zero overlapping elements or clipped ascenders.
2. **Mobile feed width (`~360px` wide)** — verify headline and key labels stay readable on a phone screen without pinching to zoom. Fix and re-render before handing back.
