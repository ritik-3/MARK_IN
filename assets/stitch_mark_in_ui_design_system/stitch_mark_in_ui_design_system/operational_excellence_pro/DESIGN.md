---
name: Operational Excellence Pro
colors:
  surface: '#fbf8fd'
  surface-dim: '#dbd9de'
  surface-bright: '#fbf8fd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f8'
  surface-container: '#efedf2'
  surface-container-high: '#e9e7ec'
  surface-container-highest: '#e3e2e7'
  on-surface: '#1b1b1f'
  on-surface-variant: '#45464f'
  inverse-surface: '#303034'
  inverse-on-surface: '#f2f0f5'
  outline: '#757680'
  outline-variant: '#c5c6d0'
  surface-tint: '#4b5c91'
  primary: '#00051b'
  on-primary: '#ffffff'
  primary-container: '#041b4d'
  on-primary-container: '#7385bc'
  inverse-primary: '#b3c5ff'
  secondary: '#004bda'
  on-secondary: '#ffffff'
  secondary-container: '#2864ff'
  on-secondary-container: '#f9f7ff'
  tertiary: '#01060e'
  on-tertiary: '#ffffff'
  tertiary-container: '#181f29'
  on-tertiary-container: '#7f8793'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b3c5ff'
  on-primary-fixed: '#00174a'
  on-primary-fixed-variant: '#334577'
  secondary-fixed: '#dce1ff'
  secondary-fixed-dim: '#b6c4ff'
  on-secondary-fixed: '#00164f'
  on-secondary-fixed-variant: '#003baf'
  tertiary-fixed: '#dce3f1'
  tertiary-fixed-dim: '#c0c7d4'
  on-tertiary-fixed: '#151c26'
  on-tertiary-fixed-variant: '#404752'
  background: '#fbf8fd'
  on-background: '#1b1b1f'
  surface-variant: '#e3e2e7'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  code-sm:
    fontFamily: Inter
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
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 32px
  container-max: 1440px
---

## Brand & Style

This design system is engineered for high-stakes operational environments where precision, speed, and reliability are paramount. The brand personality is "The Expert Assistant"—highly capable, unobtrusive, and authoritative. It targets administrative professionals and power users who require high data density without cognitive overload.

The visual style is **Corporate / Modern** with a lean toward **Minimalism**. It prioritizes structural clarity through a rigorous grid, deliberate whitespace, and a "Pro" aesthetic that avoids decorative flourishes in favor of functional elegance. The emotional response should be one of absolute trust and effortless control.

## Colors

The palette is anchored by a deep Navy and a vibrant Electric Blue, creating a high-contrast foundation that signals professional stability. 

- **Primary (Navy):** Used for global navigation, headers, and primary branding to establish a grounded hierarchy.
- **Secondary (Electric Blue):** Reserved for primary actions, active states, and critical indicators.
- **Neutrals:** A sophisticated range of cool grays (Slate and Light Gray) provides the canvas. We use `#F8FAFC` as the primary background to maintain a "clean-room" aesthetic, with `#E2E8F0` for hairline borders that define structure without adding visual noise.
- **Semantic:** Success (Green), Warning (Amber), and Danger (Red) are desaturated slightly to align with the professional tone, ensuring they inform the user without causing alarm.

## Typography

The typography system utilizes **Inter** exclusively to leverage its exceptional legibility and neutral, technical character. 

- **Hierarchy:** High contrast is achieved through weight rather than just size. Headlines use Semi-Bold (600) and Bold (700) weights with tight letter-spacing to appear "locked-in" and authoritative.
- **Body Text:** Standardized at 14px for dashboards to maximize information density while maintaining readability via a generous 20px line height.
- **Labels:** Small caps or bolded 12px labels are used for metadata and table headers to create a clear distinction from interactive data points.

## Layout & Spacing

The layout follows a **Fluid Grid** model based on a 4px baseline shift and a 12-column system for desktop.

- **Desktop:** 32px outer margins with 24px gutters. Content cards often span 3, 4, or 6 columns.
- **Tablet:** 24px margins, 16px gutters. Sidebars collapse into icons or a hamburger menu.
- **Mobile:** 16px margins. Layout reflows to a single column.
- **Rhythm:** Spacing between related elements (e.g., label and input) uses 8px (2 units), while spacing between sections uses 32px (8 units) to ensure a clear "grouping" effect that aids rapid scanning.

## Elevation & Depth

To maintain a "Pro" feel, depth is communicated through **Tonal Layers** and **Ultra-Soft Ambient Shadows**.

- **Surface Tiers:** The base background is `#F8FAFC`. Elevated containers (cards) use a pure white `#FFFFFF` surface. This 1-step tonal shift provides the primary separation.
- **Shadows:** Avoid heavy, dark shadows. Use a "Micro-Drop" shadow: `0px 1px 3px rgba(0, 0, 0, 0.05), 0px 10px 15px -3px rgba(0, 0, 0, 0.03)`. This creates a sense of the interface floating just millimeters above the base.
- **Borders:** Use subtle `#E2E8F0` borders on all cards to define edges in high-brightness environments, ensuring the UI remains structural even if shadow rendering is subtle.

## Shapes

The design system employs a **Soft (1)** roundedness level to balance professional rigor with modern approachability. 

- **Small Components:** Checkboxes and small tags use a 4px (`0.25rem`) radius.
- **Standard Components:** Buttons and Input fields use an 8px (`0.5rem`) radius to feel comfortable but precise.
- **Large Components:** Main dashboard cards and modals use a 12px (`0.75rem`) radius to soften the overall layout.
- **Strictness:** Avoid pill-shaped buttons; rectangular buttons with soft corners maintain the "operational" aesthetic better than organic curves.

## Components

- **Buttons:** Primary buttons use the Electric Blue gradient-free fill with white text. Hover states should be a subtle darkening of the blue with a 2px elevation lift. Secondary buttons use a ghost style with a Navy border and text.
- **Input Fields:** Use a 1px border (`#E2E8F0`). On focus, the border transitions to Electric Blue with a subtle 2px outer glow of the same color at 10% opacity.
- **Cards:** White background, 1px border, and the Micro-Drop shadow. Headers within cards should have a subtle bottom divider.
- **Chips/Badges:** Use desaturated background tints of the semantic colors (e.g., Success is light emerald background with dark forest green text) for a refined look.
- **Lists/Tables:** Use Zebra-striping only on very dense data. Otherwise, use thin dividers. Rows should have a subtle hover state (`#F1F5F9`) to provide immediate feedback on the "Pro" precision.
- **Micro-interactions:** Use 150ms "Ease-Out" transitions for all hover and focus states. Avoid bouncy or elastic animations to keep the interface feeling stable and high-performance.