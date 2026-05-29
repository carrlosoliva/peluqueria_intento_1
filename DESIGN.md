---
name: Timeless Elegance
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#40000b'
  on-tertiary-container: '#e25160'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffdada'
  tertiary-fixed-dim: '#ffb3b5'
  on-tertiary-fixed: '#40000b'
  on-tertiary-fixed-variant: '#8e0f28'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  gold-muted: '#D2A571'
  wine-rich: '#630317'
  silver-gray: '#BABABA'
  off-white: '#F9F9F9'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.03em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
  section-gap: 120px
---

## Brand & Style

The design system is built for a premium salon experience that balances a rich 45-year heritage with modern, high-end aesthetics. The brand personality is sophisticated, authoritative, and welcoming—evoking the feeling of a luxury boutique where craftsmanship meets comfort.

The design style follows a **Modern / Corporate** approach with a strong **Minimalist** influence. It utilizes generous whitespace to let high-quality photography of hair artistry breathe. The interface feels intentional and curated, prioritizing clarity and ease of booking while maintaining a "high-fashion" editorial feel. Visual elements are refined, avoiding clutter to ensure the user's journey from inspiration to appointment is seamless and elegant.

## Colors

The palette is anchored in a high-contrast foundation of deep blacks and crisp whites to establish a premium editorial look. **Deep Black** serves as the primary driver for typography and structural elements, while **Gold (#D4AF37)** is used sparingly for high-value accents, iconography, and call-to-action highlights to signify luxury.

**Burgundy/Wine** serves as a tertiary accent, adding warmth and depth to secondary buttons or hover states, preventing the design from feeling too clinical. Use **Off-White (#F9F9F9)** for subtle section backgrounds to create soft separation without breaking the minimalist flow. Neutral grays are reserved strictly for utility text or borders to keep the focus on the brand colors.

## Typography

This design system employs a classic "Serif for Titles, Sans for Body" pairing to communicate both heritage and modernity. **Playfair Display** is the voice of the brand, used for all headlines to provide a sense of luxury and sophistication. It should be typeset with slightly tighter letter-spacing in larger sizes.

**Montserrat** provides a clean, geometric contrast for all functional text. Its high legibility ensures that service menus and booking forms remain accessible. For labels and navigation items, Montserrat should be used in uppercase with increased letter-spacing to reinforce the high-end boutique aesthetic.

## Layout & Spacing

The layout utilizes a **Fixed Grid** system for desktop (12 columns, 1200px max-width) to maintain a controlled, gallery-like feel. On mobile, the system transitions to a fluid single-column layout with 20px side margins to maximize real estate for imagery.

Whitespace is used as a structural element. Section gaps are intentionally large (120px on desktop) to separate different service categories and brand stories. Content should follow an 8px base grid for internal component spacing, ensuring a rhythmic and disciplined alignment across all pages.

## Elevation & Depth

Visual hierarchy is achieved primarily through **Tonal Layers** and **Low-contrast Outlines** rather than heavy shadows. The aesthetic remains "flat-premium." 

1.  **Surfaces:** Use white cards against an #F9F9F9 background to create a subtle sense of lift.
2.  **Outlines:** Use 1px solid borders in #BABABA or a very faint Gold for containers to maintain a structured, architectural look.
3.  **Shadows:** When necessary (e.g., for floating booking buttons), use "Ambient Shadows"—extremely soft, blurred, and low-opacity (4-8%) with a hint of the secondary gold color in the tint to keep the depth feeling warm and natural.

## Shapes

The shape language is disciplined and "Soft." UI elements use a subtle 4px (0.25rem) corner radius. This prevents the interface from feeling too sharp or aggressive while maintaining the precision of a professional salon. 

Circular shapes are reserved exclusively for profile images (stylists) or specific decorative elements to mimic the "mirror" experience. Secondary buttons and input fields follow the standard soft radius, while primary booking buttons may occasionally use a "Pill" shape to stand out as the primary conversion point.

## Components

-   **Buttons:** The primary "Book Now" button is Solid Black with White text, transitioning to Gold on hover. Secondary buttons are outlined (Ghost style) with 1px Black or Gold borders.
-   **Cards:** Service cards should be minimalist with no borders, using large-scale imagery and Playfair Display titles. A subtle color fill change on hover provides interactivity.
-   **Input Fields:** Bottom-border only or very light 1px outlines. Focus states should be indicated by the Gold accent color.
-   **Chips/Tags:** Used for "Specialties" (e.g., Balayage, Styling). These should be small, uppercase Montserrat text with a light Burgundy or Gold background at 10% opacity.
-   **Lists:** Service menus use a classic "Price List" format: Title on the left, price on the right, connected by a subtle dotted leader line to evoke traditional high-end salon menus.
-   **Navigation:** A sticky top header that transitions from transparent to solid white (with a thin gray bottom border) upon scrolling to ensure the booking CTA is always reachable.