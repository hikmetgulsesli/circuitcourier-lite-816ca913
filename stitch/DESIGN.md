---
name: Cyber-Circuit
colors:
  surface: '#111225'
  surface-dim: '#111225'
  surface-bright: '#37374d'
  surface-container-lowest: '#0b0c1f'
  surface-container-low: '#191a2d'
  surface-container: '#1d1e32'
  surface-container-high: '#27283d'
  surface-container-highest: '#323348'
  on-surface: '#e1e0fb'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e1e0fb'
  inverse-on-surface: '#2e2f43'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#ebb2ff'
  on-secondary: '#520071'
  secondary-container: '#ce5dff'
  on-secondary-container: '#480064'
  tertiary: '#e4ffd6'
  on-tertiary: '#053900'
  tertiary-container: '#34fc0d'
  on-tertiary-container: '#106f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#f8d8ff'
  secondary-fixed-dim: '#ebb2ff'
  on-secondary-fixed: '#320047'
  on-secondary-fixed-variant: '#74009f'
  tertiary-fixed: '#79ff5b'
  tertiary-fixed-dim: '#2ae500'
  on-tertiary-fixed: '#022100'
  on-tertiary-fixed-variant: '#095300'
  background: '#111225'
  on-background: '#e1e0fb'
  surface-variant: '#323348'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
  headline-md:
    fontFamily: Sora
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-rg:
    fontFamily: Sora
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  data-lg:
    fontFamily: JetBrains Mono
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
  data-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 16px
  safe-area: 32px
---

## Brand & Style
The design system is engineered for a high-octane, rhythm-based digital environment. It evokes the feeling of navigating the internal architecture of a supercomputer, drawing heavily from **Synthwave** and **Cyberpunk** aesthetics. The target audience is gamers who value speed, precision, and immersive "flow state" experiences.

The style is defined as **Electronic-Futurism**. It utilizes high-contrast neon accents against a void-like background to direct the player's eye toward critical gameplay paths ("lanes"). Design elements are characterized by digital glows, scanline textures, and "light-pipe" borders that mimic energized circuit paths. UI panels utilize **Glassmorphism** with high-blur backdrops to maintain legibility without obscuring the chaotic action of the game world.

## Colors
The palette is built on a foundation of extreme contrast. The background uses a "Deep Space" midnight blue to maximize the perceived luminance of the neon accents.

- **Primary (Cyan):** Used for the player character, active navigation paths, and primary "Go" actions. It carries a heavy outer glow.
- **Secondary (Purple):** Used for power-ups, atmospheric accents, and secondary UI buttons.
- **Success (Green):** Specifically reserved for score multipliers, health recovery, and perfect timing feedback.
- **Danger (Red):** Used for traps, "Overload" warnings, and health depletion.
- **Surface:** A semi-transparent dark navy with 80% opacity, allowing game textures to peek through while maintaining a clear functional layer.

## Typography
The system employs a dual-font strategy to balance aggressive branding with technical clarity.

- **Headlines & Body:** Using **Sora** for its geometric, futuristic construction. Large display titles should use heavy weights and tight letter spacing to feel impactful.
- **HUD & Technical Data:** Using **JetBrains Mono** for all dynamic values, scores, and system readouts. The monospaced nature ensures that jumping numbers (like a rapidly increasing score) do not cause horizontal layout shifts.
- **Visual Treatment:** Headline text often benefits from a subtle `text-shadow` in the primary cyan or secondary purple to simulate a CRT glow.

## Layout & Spacing
The layout follows a **Fluid HUD** model. Functional UI elements are pushed to the screen's periphery (Safe Areas) to keep the central "Circuit Lane" clear for gameplay.

- **Grid:** A 12-column grid is used for menus and settings panels, but the gameplay HUD uses a dynamic anchoring system (Top-Left for stats, Top-Right for mini-map/score, Bottom-Center for abilities).
- **Rhythm:** A 4px base unit governs all spacing. UI panels use `24px` internal padding to feel spacious and high-end.
- **Mobile:** On smaller screens, HUD elements scale down by 20% and use a simplified "Compact Data" view, stripping away non-essential labels in favor of icons.

## Elevation & Depth
Depth is achieved through **Luminance and Blur** rather than traditional shadows.

1.  **Floor Layer:** The game world and background grid.
2.  **Mid Layer:** Semi-transparent panels with a 16px `backdrop-filter: blur()`. These panels feature a 1px solid border (`#2d3163`) to define their boundaries.
3.  **Top Layer:** Active neon elements. These do not have shadows; instead, they use `box-shadow: 0 0 15px [color]` to create a light-emissive effect that appears to cast light onto the layers below.
4.  **Interaction:** When a panel is focused, its border color shifts from the neutral border color to the Primary Cyan.

## Shapes
The design system utilizes **Sharp (0px)** corners to reinforce a digital, hardware-inspired aesthetic. 

Structural elements should feel like "chips" or "modules." To add visual interest without using rounded corners, use 45-degree clipped corners (chamfers) for large containers or primary buttons to mimic stealth-aircraft or advanced circuit traces.

## Components
- **Neon Buttons:** Rectangular with no radius. Solid background is `#0a0b1e` with a 2px primary cyan border. Hover state triggers a full cyan background with black text and a heavy cyan outer glow.
- **HUD Status Bars:** Linear gauges for 'Lives' and 'Overload'. The container is a dark hollow stroke; the "fill" is a solid neon gradient (Primary to Secondary). For 'Overload', the fill should pulse as it nears 100%.
- **Translucent Panels:** Used for Settings/Pause menus. Background: `rgba(16, 18, 45, 0.8)`. Apply a scanline pattern overlay at 5% opacity to give a hardware-readout feel.
- **Input Fields:** Monospace text with a blinking underscore cursor. Bottom-border only, glowing cyan when active.
- **Chips/Badges:** Small rectangular blocks with "Success Green" text for achievements or "Danger Red" for alerts.