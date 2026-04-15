# Design System Strategy: The Kinetic Navigator

## 1. Overview & Creative North Star
The "Kinetic Navigator" is the creative North Star for this design system. It moves beyond the static, grid-locked nature of traditional logistics tools to create an **"Atmospheric Intelligence"** experience. The system is designed to feel like a high-end command center—precise, authoritative, yet fluid.

Instead of a flat, "web-template" aesthetic, we employ **Dimensional Minimalism**. This is achieved through intentional asymmetry—where map modules might bleed to the edge of the viewport while data cards float with varying weights—and a "Void-First" philosophy. By treating the deep charcoal `#0e0e0e` background as an infinite canvas rather than a page, we allow the vibrant route data (`primary`, `secondary`, `tertiary`) to pop with cinematic clarity.

## 2. Colors: The "Luminous Void" Palette
This system utilizes a deep, multi-layered dark theme. The objective is to eliminate visual noise so that critical route data (Low Risk vs. High Risk) is processed instantly.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to section off content.
Visual hierarchy must be achieved through **Tonal Shifting**. A dashboard section should be defined by placing a `surface-container-low` (`#131313`) module against the `background` (`#0e0e0e`). If more definition is needed, use a soft gradient transition rather than a stroke.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of semi-translucent materials:
*   **Base:** `surface` (`#0e0e0e`) – The infinite floor.
*   **Secondary Level:** `surface-container` (`#1a1a1a`) – Primary content zones.
*   **Action Level:** `surface-container-high` (`#20201f`) – Hover states and active cards.
*   **The Glass Rule:** For floating navigation or real-time alerts, use `surface-container-highest` (`#262626`) at 80% opacity with a `24px` backdrop blur. This creates a "frosted glass" effect that allows the underlying map or route data to bleed through subtly.

### Signature Textures
Main CTAs (e.g., "Start Navigation") must not be flat. Use a linear gradient from `primary` (`#3fff8b`) to `primary_container` (`#13ea79`) at a 135-degree angle. This adds a "lithium-ion" glow that signifies energy and movement.

## 3. Typography: Editorial Precision
The typography pairs **Manrope** (Display/Headlines) for a technical, modern edge with **Inter** (Body/Labels) for maximum legibility at high speeds.

*   **The Display Scale:** Use `display-lg` (3.5rem) sparingly for high-level metrics like "Estimated Time of Arrival." Its wide tracking and Manrope’s geometric builds feel like automotive instrumentation.
*   **The Technical Label:** `label-md` and `label-sm` use Inter. These should be set in `on_surface_variant` (`#adaaaa`) to create a clear distinction between "The Data" (White/Bright) and "The Context" (Muted Grey).
*   **Hierarchy through Scale:** We use a high-contrast scale. A `headline-lg` (2rem) title should sit near a `body-sm` (0.75rem) description to create an editorial, "Swiss-style" layout that feels premium.

## 4. Elevation & Depth
In this system, elevation is a product of light, not lines.

*   **The Layering Principle:** Depth is achieved by "stacking." A `surface-container-lowest` card placed on a `surface-container-low` section creates a natural "recessed" look, perfect for data entry fields.
*   **Ambient Shadows:** When a card must float (e.g., a route detail modal), use a shadow with a `40px` blur and `6%` opacity. The shadow color should be sampled from the background (a deep charcoal tint) rather than pure black to avoid a "dirty" look.
*   **The "Ghost Border" Fallback:** If accessibility requirements demand a container boundary, use the `outline_variant` (`#484847`) at **15% opacity**. It should be felt, not seen.

## 5. Components: Fluid Primitives

### Buttons & Interaction
*   **Primary Action:** Gradient-filled (`primary` to `primary_container`) with `9999px` (full) roundedness. No border.
*   **Secondary/Ghost:** `surface_bright` background with `on_surface` text.
*   **The Kinetic State:** Upon hover, buttons should scale to 102% and increase their `surface_tint` intensity.

### Route Risk Cards
*   **Construction:** Use `surface_container_low` with a `lg` (1rem) corner radius.
*   **Risk Indicators:** Do not use heavy red/green backgrounds. Instead, use a **4px vertical "accent bar"** on the left edge of the card using `tertiary` (High Risk) or `primary` (Low Risk). 
*   **No Dividers:** Separate "Route Duration" from "Fuel Consumption" using `1.5rem` of vertical whitespace. Never use a horizontal rule.

### Input Fields
*   **State:** The default state is a `surface_container_highest` fill with no border. 
*   **Focus:** Upon focus, the container shifts to `surface_bright` and a `primary` "glow" (not a stroke) appears via a subtle `4px` outer shadow.

### Chips & Badges
*   **Status Chips:** Small, `md` (0.75rem) roundedness. Use `on_primary_container` text on a `primary_fixed_dim` background for a "low-light" professional look that doesn't overwhelm the user.

## 6. Do’s and Don’ts

### Do:
*   **Do** use asymmetrical layouts. Let a map occupy 65% of the screen while data cards stack in the remaining 35%.
*   **Do** use "Breathing Room." If you think there is enough margin between cards, double it.
*   **Do** use `secondary` (`#fdc003`) exclusively for warnings or "Caution" states to maintain a strict semantic meaning.

### Don't:
*   **Don't** use pure white (`#ffffff`) for large blocks of text. Use `on_surface_variant` to reduce eye strain in the dark environment.
*   **Don't** use 90-degree sharp corners. Every element must have at least a `sm` (0.25rem) radius to feel "engineered" rather than "default."
*   **Don't** use standard drop shadows. If a card doesn't feel elevated enough, increase the background lightness (`surface_container_high`) instead of darkening the shadow.