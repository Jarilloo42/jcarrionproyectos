---
name: Kinetic Precision
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daec'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3ff'
  surface-container: '#e8eeff'
  surface-container-high: '#e1e8fb'
  surface-container-highest: '#dce2f5'
  on-surface: '#151c29'
  on-surface-variant: '#424751'
  inverse-surface: '#2a303e'
  inverse-on-surface: '#ecf0ff'
  outline: '#737783'
  outline-variant: '#c2c6d3'
  surface-tint: '#255dad'
  primary: '#00346f'
  on-primary: '#ffffff'
  primary-container: '#004a99'
  on-primary-container: '#9bbdff'
  inverse-primary: '#abc7ff'
  secondary: '#8b5000'
  on-secondary: '#ffffff'
  secondary-container: '#ff9800'
  on-secondary-container: '#653900'
  tertiary: '#0d3566'
  on-tertiary: '#ffffff'
  tertiary-container: '#2a4c7e'
  on-tertiary-container: '#9dbdf7'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#abc7ff'
  on-primary-fixed: '#001b3f'
  on-primary-fixed-variant: '#00458f'
  secondary-fixed: '#ffdcbe'
  secondary-fixed-dim: '#ffb870'
  on-secondary-fixed: '#2c1600'
  on-secondary-fixed-variant: '#693c00'
  tertiary-fixed: '#d6e3ff'
  tertiary-fixed-dim: '#a9c7ff'
  on-tertiary-fixed: '#001b3d'
  on-tertiary-fixed-variant: '#244779'
  background: '#f9f9ff'
  on-background: '#151c29'
  surface-variant: '#dce2f5'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is engineered for **JCARRION PROYECTOS**, an electrical services firm that balances technical mastery with approachable local service. The brand personality is authoritative yet energetic, evoking the reliability of a seasoned engineer and the forward-thinking nature of modern energy solutions.

The visual style follows a **Corporate / Modern** aesthetic with **Minimalist** tendencies. It prioritizes clarity through heavy whitespace and a structured grid, ensuring that complex technical information remains digestible. To reflect the nature of electrical work, the system utilizes "active" visual cues: high-contrast accents, precise iconography, and a sense of structural integrity. The interface should feel "built," not just designed—utilizing clean lines and logical hierarchies to establish immediate trust with commercial and residential clients.

## Colors

The palette is anchored by **Electric Blue**, representing professional stability and technical depth. This is contrasted by **Vibrant Orange**, used strategically for high-visibility calls to action and safety-related highlights—mimicking the functional aesthetics of the electrical industry.

- **Primary (Electric Blue):** Use for brand elements, primary navigation, and core interaction states.
- **Secondary (Vibrant Orange):** Reserved strictly for high-conversion buttons (CTAs), critical alerts, and accent icons that signify energy.
- **Tertiary (Deep Navy):** Used for footer backgrounds, deep contrast sections, and sophisticated overlays.
- **Neutrals:** A scale of cool greys is utilized for borders and secondary text, ensuring the interface feels clinical and clean. The background remains primarily white to maximize legibility.

## Typography

This design system employs a dual-font strategy to balance character with functionality. 

**Montserrat** is used for headings to provide a strong, geometric, and authoritative voice. Its bold weights are essential for communicating value propositions and service categories.

**Inter** is the workhorse for body copy and technical specifications. It was chosen for its exceptional legibility in data-heavy contexts and its neutral, systematic feel. 

For mobile devices, display sizes are reduced to ensure headings do not break awkwardly while maintaining a high visual impact. All labels use an increased letter-spacing and uppercase styling to denote a "technical tag" aesthetic.

## Layout & Spacing

The layout utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The philosophy is "Technical Spacing"—where every element is aligned to a strict 8px baseline grid to ensure visual precision.

- **Margins:** Large 64px margins on desktop create a "premium" feel, while 20px margins on mobile maximize screen real estate.
- **Vertical Rhythm:** Content sections are separated by `stack-lg` (48px) to provide breathable space between different service offerings.
- **Reflow:** On tablet/mobile, complex 3-column service grids reflow into a single column stack to maintain touch-target integrity.

## Elevation & Depth

To maintain a professional and clean look, this design system avoids heavy shadows. Instead, it uses **Tonal Layers** and **Low-Contrast Outlines**.

- **Surface Levels:** The primary background is white (Level 0). Secondary containers (like "Request a Quote" forms) use a very light grey tint (#F8F9FA) to create subtle separation (Level 1).
- **Shadows:** When depth is required (e.g., for hovering over cards), use a single, highly diffused ambient shadow: `0px 4px 20px rgba(0, 45, 94, 0.08)`. This creates a soft lift without looking "clunky."
- **Interactive States:** Buttons and inputs use a 1px solid border (#E2E8F0) which transitions to the Primary Electric Blue upon focus or interaction.

## Shapes

The shape language is **Rounded**, signifying a modern and approachable company. 

- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) corner radius.
- **Large Containers:** Hero sections and large content blocks use a 1rem (16px) radius to soften the technical nature of the content.
- **Icons:** Icons should be contained within circular or "squircle" backdrops when used as primary decorative elements to maintain the "friendly professional" balance.

## Components

### Buttons
- **Primary:** Electric Blue background with white text. Used for main site navigation and secondary actions.
- **Action (CTA):** Vibrant Orange background with navy text. Used exclusively for "Get a Quote," "Emergency Service," or "Contact Us."
- **Outline:** Transparent background with an Electric Blue 2px border. Used for tertiary actions.

### Cards & Service Blocks
Service cards should feature a 1px border and a subtle lift on hover. They must include a technical icon (e.g., circuit, bolt) in the top left, colored in Electric Blue.

### Input Fields
Inputs are minimal: white background, light grey border, and 16px internal padding. Labels are positioned above the field using the `label-md` typography style.

### Technical Lists
Use custom bullet points. Instead of standard dots, use a "Small Bolt" icon or a Primary Blue checkmark to reinforce the electrical theme.

### Chips/Tags
Used for service categories (e.g., "Industrial," "Residential," "Maintenance"). These feature a light blue background (#E6F0FF) with deep navy text and a 0.5rem radius.