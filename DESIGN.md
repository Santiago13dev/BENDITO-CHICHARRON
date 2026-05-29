---
name: Bendito Chicharrón Design System
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#d5c4ab'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#9e8f78'
  outline-variant: '#514532'
  surface-tint: '#ffba20'
  primary: '#ffdca1'
  on-primary: '#412d00'
  primary-container: '#ffb800'
  on-primary-container: '#6b4c00'
  inverse-primary: '#7c5800'
  secondary: '#ffb59e'
  on-secondary: '#5e1700'
  secondary-container: '#a02f01'
  on-secondary-container: '#ffbeab'
  tertiary: '#e3e0df'
  on-tertiary: '#313030'
  tertiary-container: '#c7c4c4'
  on-tertiary-container: '#525151'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdea8'
  primary-fixed-dim: '#ffba20'
  on-primary-fixed: '#271900'
  on-primary-fixed-variant: '#5e4200'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59e'
  on-secondary-fixed: '#3a0b00'
  on-secondary-fixed-variant: '#842500'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Epilogue
    fontSize: 72px
    fontWeight: '800'
    lineHeight: 76px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Epilogue
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Epilogue
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-xl-mobile:
    fontFamily: Epilogue
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
  label-sm:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

The brand personality is **Authentic, Bold, and Premium**. It celebrates the sensory experience of Colombian street food elevated to an artisanal level. The UI must evoke a "craveable" emotional response, utilizing a **High-Contrast / Modern** style with **Tactile** influences.

The visual direction leans into "Crispy Minimalism"—using deep, dark backgrounds to make food photography and golden accents pop. It balances the grit of a traditional butcher shop with the precision of a high-end culinary brand. High-impact imagery is the primary driver of the experience, supported by a structured, reliable layout.

## Colors

This design system utilizes a **dark mode** foundation to simulate a premium slate or charred wood environment.

- **Primary (Chicharrón Gold):** `#FFB800` — A vibrant, deep amber used for calls to action, highlights, and "crispy" accents.
- **Secondary (Terracotta):** `#CC4E22` — A rustic, burnt orange that anchors the brand in its Colombian roots and artisanal heat.
- **Surface (Charcoal/Black):** `#0D0D0D` and `#1A1A1A` — Used for backgrounds to create a high-contrast environment where photography feels luminous.
- **Accent (Paper):** `#F2F2F2` — Used sparingly for text and icons to maintain high legibility against dark backgrounds.

## Typography

The typography strategy pairs the expressive, geometric weight of **Epilogue** for headlines with the functional clarity of **Work Sans**. 

- **Headlines:** Use Epilogue with tight letter-spacing to mimic vintage wood-block printing. For "Display" sizes, use the Boldest weight to create a sense of "crunch" and impact.
- **Body:** Work Sans provides a grounded, professional feel for menu descriptions and long-form storytelling.
- **Labels:** Space Grotesk is used for price tags, metadata, and technical details to add a subtle modern/technical edge to the artisanal aesthetic.

## Layout & Spacing

The design system employs a **Fluid Grid** model with a 12-column structure for desktop and a 4-column structure for mobile. 

- **Rhythm:** An 8px baseline grid ensures consistent vertical rhythm.
- **Margins:** Large horizontal margins (80px+ on desktop) are used to create a boutique, editorial feel. 
- **White Space:** Generous "Black Space" is essential. Sections should feel distinct, separated by large `xl` padding to allow the food photography to breathe.
- **Reflow:** On mobile, grid gutters shrink to 16px, and display typography scales down significantly to maintain a "bold-but-readable" hierarchy.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** rather than traditional shadows. Since the background is nearly black, elevation is suggested by shifting surface colors from `#0D0D0D` (base) to `#1A1A1A` (cards/containers).

- **Inner Glows:** To mimic the "crispy" texture, cards may feature a very subtle 1px inner stroke in a low-opacity Gold (`#FFB800` at 10%) to define edges.
- **Tactile Overlays:** Use a subtle grain or "greaseproof paper" texture overlay on primary containers to break the digital flatness.
- **Focus:** Active elements utilize a high-intensity outer glow using the Primary Gold color to simulate warmth or heat.

## Shapes

The shape language is **Soft** but intentional. We avoid hyper-rounded or "bubble" shapes to maintain a professional, artisanal butcher-shop aesthetic.

- **Primary Corners:** 4px (0.25rem) for a crisp, "sharp-cut" look that still feels approachable.
- **Containers:** Menu cards and large sections use 8px (0.5rem) to provide a structural frame for imagery.
- **Interactive Elements:** Buttons should remain strictly rectangular or use the 4px radius; avoid pill shapes to keep the brand feeling "grounded" and "raw."

## Components

### Buttons
- **Primary:** Solid Chicharrón Gold (`#FFB800`) with Black text. Bold weight, uppercase Space Grotesk.
- **Secondary:** Transparent with a 2px Terracotta (`#CC4E22`) border.
- **Hover States:** A slight "grow" scale effect (1.02x) to suggest tactile responsiveness.

### Cards & Menu Items
- **Product Cards:** Dark charcoal background (`#1A1A1A`) with full-bleed imagery at the top. Use the Gold inner-stroke for definition.
- **Price Tags:** Use Space Grotesk in Gold, placed in the top right of the card.

### "Crunch" Testimonials
- Use a large quote mark in Terracotta. Typography for the testimonial should be Body-lg italic, creating a "whispered recommendation" feel against the bold display headlines.

### Icons
- Custom line-art icons with a "hand-drawn" or wood-cut quality. Avoid generic system icons; use weights that match the thickness of the body typography.

### Input Fields
- Darker than the background surface with a bottom-only border in Terracotta. This creates a "signed document" or "butcher's order" feel.