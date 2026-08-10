---
name: Lumina Cinematic
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#464554'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#767586'
  outline-variant: '#c7c4d7'
  surface-tint: '#494bd6'
  primary: '#4648d4'
  on-primary: '#ffffff'
  primary-container: '#6063ee'
  on-primary-container: '#fffbff'
  inverse-primary: '#c0c1ff'
  secondary: '#00687a'
  on-secondary: '#ffffff'
  secondary-container: '#57dffe'
  on-secondary-container: '#006172'
  tertiary: '#6b38d4'
  on-tertiary: '#ffffff'
  tertiary-container: '#8455ef'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d0bcff'
  on-tertiary-fixed: '#23005c'
  on-tertiary-fixed-variant: '#5516be'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-hero:
    fontFamily: Plus Jakarta Sans
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-hero-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  mono-label:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 32px
  section-padding: 120px
  card-gap: 24px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style

The design system is centered on the "Cinematic AI" narrative—a fusion of high-end luxury aesthetics and futuristic computational intelligence. It targets a premium audience, evoking a sense of calm authority, precision, and technological sophistication.

The visual style is **Glassmorphic Minimalism**. It leverages the physical properties of light—refraction, reflection, and diffusion—to create a sense of depth without visual clutter. Surfaces are treated as semi-transparent panels floating in a multi-dimensional space, characterized by:

- **Immersive Depth:** Layered frosted glass surfaces with high-precision background blurs.
- **Luminous Accents:** Use of "inner-glow" borders and subtle light leaks to simulate high-tech hardware.
- **Motion-Centric:** A feeling of weightlessness where elements respond to user presence with magnetic attraction and soft luminescence.
- **Refined Tech:** A blend of Apple’s material honesty, Linear’s functional precision, and Vercel’s spatial clarity.

## Colors

The palette is anchored in a sophisticated light-theme environment. The background is not static; it is a four-point environmental gradient that creates a sense of airy, expansive space.

- **Primary (Indigo):** Used for core actions and primary brand touchpoints.
- **Secondary (Cyan):** Represents AI and fluidity; used for highlights and technical data visualizations.
- **Tertiary (Violet):** Adds a luxury "depth" to gradients and hover states.
- **Glass Effects:** Surfaces use white at 40-70% opacity with a 20px-40px backdrop blur.
- **Gradient Text:** Key headings should utilize a linear gradient from Primary to Secondary to emphasize the "Cinematic AI" theme.

## Typography

This design system uses a triple-font strategy to balance personality with technical utility. 

1. **Display/Headings:** Plus Jakarta Sans provides a friendly yet modern geometric structure. Hero headers should use tight tracking and heavy weights.
2. **Body:** Hanken Grotesk ensures maximum readability for long-form content and descriptions, offering a contemporary, sharp aesthetic.
3. **Technical Details:** Geist (Monospace) is reserved for code snippets, AI parameters, and metadata labels to reinforce the software engineering narrative.

Apply `text-wrap: balance` to all headlines to maintain the editorial, cinematic feel.

## Layout & Spacing

The layout philosophy follows a **Floating Grid** model. Elements are not boxed in; they occupy a spacious 12-column grid with generous margins to allow the background gradients to "breathe" through the interface.

- **Desktop:** 12-column grid, 32px gutters, 80px side margins.
- **Tablet:** 8-column grid, 24px gutters, 40px side margins.
- **Mobile:** 4-column grid, 16px gutters, 20px side margins.

Utilize asymmetrical layouts for project showcases to create a more dynamic, cinematic flow. Every major section should be separated by at least 120px of vertical whitespace to signify a transition in the narrative.

## Elevation & Depth

Elevation in this design system is achieved through **Refractive Layering** rather than traditional black shadows.

1.  **Level 1 (Base):** The environmental gradient background.
2.  **Level 2 (Floating Cards):** Background blur (24px) + White (60% opacity) + 1px white border (20% opacity) + Ultra-soft, large-radius shadow (Color: Primary at 5% opacity).
3.  **Level 3 (Interactive Elements):** Buttons and active chips use a more pronounced inner glow and a vibrant shadow that matches the element's primary color, creating a "neon-on-glass" effect.

Avoid using solid fills for any container. Every surface must have at least a subtle degree of transparency to maintain the cinematic depth.

## Shapes

The shape language is **Refined & Rounded**. Consistent corner radii are used to evoke the premium feel of modern hardware (like smartphones and tablets).

- **Standard Cards:** Use `rounded-lg` (1rem).
- **Interactive Controls (Buttons/Inputs):** Use `rounded-xl` (1.5rem) or fully rounded pill shapes for a more futuristic "capsule" look.
- **Gradient Borders:** Use a 1.5px stroke width for card borders, applying a linear gradient from top-left (white) to bottom-right (transparent) to simulate light hitting an edge.

## Components

### Floating Navigation
A centered, pill-shaped navigation bar fixed to the top of the viewport. It should use a heavy backdrop blur and a thin, light-reflecting border. Icons should be minimal, weight 1.5.

### Glass Cards
Project and info cards feature a 1px gradient border and a variable background blur based on scroll depth. On hover, the card's elevation increases via a primary-tinted soft shadow and a slight scale-up (1.02x).

### Magnetic Buttons
Primary buttons should use a "magnetic" interaction where they gravitate toward the cursor when in proximity. On hover, they emit a soft glow (`box-shadow`) in the primary color and the text should slightly shift.

### Skill Progress Indicators
Instead of standard bars, use thin, animated line indicators with a "trailing glow" effect. The progress path should be semi-transparent, with the active progress marked by a cyan-to-indigo gradient line.

### Input Fields
Inputs are glass-morphic with a subtle inner shadow to create an "inset" look. Focus states should transition the border color to the Primary Indigo and increase the background opacity slightly.