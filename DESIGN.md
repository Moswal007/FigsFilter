---
name: Fig & Filter
colors:
  surface: '#fdf9f3'
  surface-dim: '#dddad4'
  surface-bright: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-container-high: '#ebe8e2'
  surface-container-highest: '#e6e2dc'
  on-surface: '#1c1c18'
  on-surface-variant: '#4d444b'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f4f0ea'
  outline: '#7e747c'
  outline-variant: '#cfc3cc'
  surface-tint: '#755377'
  primary: '#331736'
  on-primary: '#ffffff'
  primary-container: '#4a2c4d'
  on-primary-container: '#ba94bb'
  inverse-primary: '#e3b9e3'
  secondary: '#7d5700'
  on-secondary: '#ffffff'
  secondary-container: '#ffc55f'
  on-secondary-container: '#755100'
  tertiary: '#1b2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#303b0f'
  on-tertiary-container: '#98a66f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6fe'
  primary-fixed-dim: '#e3b9e3'
  on-primary-fixed: '#2c1030'
  on-primary-fixed-variant: '#5b3c5e'
  secondary-fixed: '#ffdeaa'
  secondary-fixed-dim: '#f5bd58'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5f4100'
  tertiary-fixed: '#dbe9ac'
  tertiary-fixed-dim: '#bfcd92'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#404b1e'
  background: '#fdf9f3'
  on-background: '#1c1c18'
  surface-variant: '#e6e2dc'
  ink: '#221E1F'
  surface-subtle: '#F2ECE4'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Literata
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Literata
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Source Sans 3
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Source Sans 3
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.05em
  price-tag:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-margin: 24px
  gutter: 16px
  section-gap: 64px
  stack-sm: 12px
  stack-md: 24px
---

## Brand & Style
The design system reflects the identity of a neighborhood institution: reliable, warm, and artisanal. The brand personality is grounded and plainspoken, avoiding the "over-caffeinated" energy of modern tech-forward shops in favor of a dry-humored, "baked-from-scratch" authenticity.

The aesthetic follows a **Modern / Minimalist** approach with a **Tactile** warmth. It prioritizes clarity and high-quality photography over complex UI patterns. The visual language uses heavy whitespace to evoke the calm of a morning café, while the deep purple and amber palette provides a sophisticated, "ripe" contrast to the warm off-white background. The single-column focus ensures the message remains direct and accessible for customers on the move.

## Colors
The palette is rooted in organic, earthy tones that mimic the ingredients of the café.
- **Deep Fig Purple (Primary):** Used for headers, primary buttons, and strong brand statements. It conveys depth and quality.
- **Warm Amber (Secondary/Accent):** Reserved strictly for accents—call-to-action highlights, small icons, or specific status markers. It must never be used for body text to maintain legibility.
- **Warm Off-White (Background):** The canvas for the entire system, providing a softer, more inviting experience than pure white.
- **Near-Black Ink (Text):** Used for all primary reading material to ensure maximum contrast and clarity against the warm background.

## Typography
The typography pairing balances character with utility. 
- **Literata** (Serif) brings a literary, editorial feel to headlines, embodying the "dry-humored" and established voice of the brand. It should be used for all page titles and section headers.
- **Source Sans 3** (Sans-Serif) provides a clean, highly legible counterpoint for menu items, body copy, and instructional text. 

On mobile, heading sizes are slightly reduced to prevent awkward line breaks while maintaining their distinctive serif personality. All numerical data, such as prices and opening hours, should utilize the sans-serif for immediate clarity.

## Layout & Spacing
This design system employs a **Fluid Grid** model optimized for single-column consumption.
- **Mobile First:** The core experience is a single vertical stack. Margins are fixed at 24px to give the content "breathing room" against the edge of the device.
- **Desktop Reflow:** For wider screens, the layout maintains a maximum content width of 1024px, centered. The Menu and Catering packages may reflow into a 2-column or 3-column grid respectively, but the primary narrative always remains centered.
- **Vertical Rhythm:** A generous section gap (64px) is used to separate distinct content blocks (e.g., between the founding story and the founder profiles), reinforcing the calm, unhurried pace of the café.

## Elevation & Depth
To maintain the "plainspoken" and tactile brand voice, this design system avoids heavy shadows or complex gradients. 
- **Tonal Layering:** Depth is primarily created through subtle color shifts. Cards (like catering packages or menu sections) use a `surface-subtle` background color (#F2ECE4) to sit slightly "behind" the main content or provide a soft container.
- **Low-Contrast Outlines:** Where separation is needed for inputs or cards, a thin (1px) border in the Primary Fig Purple at 10-15% opacity is used.
- **Flat Imagery:** Photography provides the "window" into the café; images should be flush or slightly inset, acting as the primary source of visual depth rather than UI shadows.

## Shapes
The shape language is **Soft (Level 1)**. Elements like buttons and cards feature a subtle 0.25rem (4px) corner radius. This choice avoids the clinical feel of sharp corners while remaining more "sturdy" and "hand-crafted" than overly rounded or pill-shaped designs. It reflects the architectural nature of the "old picture-framing shop" home of the café.

## Components
### Navigation
- **Header:** A sticky, minimal bar with the Fig & Filter logo (text-based Serif) and a hamburger menu for mobile, or a horizontal list for desktop.
- **Footer:** High-density information block. Uses `label-caps` for headers (OPENING HOURS, ADDRESS). The "Order catering" link should be underlined and clearly legible.

### Buttons & Actions
- **Primary Button:** Solid Deep Fig Purple (#4A2C4D) background with Off-White text. Used only once per page (e.g., "Find us", "Order catering").
- **Secondary Link:** Text-only in Primary Purple with a subtle underline, used for the Menu link on the Home page.

### Cards & Lists
- **Catering Cards:** Use the `surface-subtle` background with Amber (#D9A441) used for the price display to catch the eye of the office manager.
- **Menu Lists:** Single-column layout. Item name and price on one line, description/dietary markers (V, VG, GF) in a smaller `body-md` size below.

### Forms & Inputs
- **Inquiry Fields:** Minimalist style. 1px bottom border in Deep Purple for text fields. Focus state uses a 1px Amber border to guide the user.

### Imagery
- **Full-Width Hero:** Photography should have a slight dark overlay if text is placed on top to ensure the tagline remains readable.