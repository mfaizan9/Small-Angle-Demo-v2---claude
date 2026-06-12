# Accessibility Notes — Small-Angle Approximation Demonstrator

Target: WCAG 2.1 AA (AAA where reasonable). Built on the shared KL-UNL
foundation (palette, focus handling, responsive grid) — foundation files are
unmodified.

## Structure & landmarks
- The masthead component renders the page title (the `<h1>`). Panels use `<h2>`
  (`Diagram`, `Distance`, `Diameter`) in a non-skipping order.
- `<main class="app-layout">`; each panel is a `<section>` labelled by its
  heading (`aria-labelledby`). A "Skip to controls" link is the first focusable
  element.

## Text alternatives (1.1.1)
- The canvas is `role="img"` with `aria-label="Small-angle diagram"` and an
  `aria-describedby` pointing at a polite live region that states the current
  diameter, distance, and small-angle angle.
- The reused observer and ball bitmaps are composited on the canvas; their
  meaning is conveyed by that text description (not by the image alone).
- The equation and the angle label **α** are real HTML typeset by MathJax, each
  paired with a screen-reader string via `klunlShowEquation`.

## Math via MathJax (rule 8 / 8a)
- The small-angle equation and **every** math symbol shown (the constant, the
  fraction, the `α` on the arc, and the `α` in the help text) are typeset by the
  locally-vendored MathJax (SVG output, no CDN). Right-clicking any of them opens
  the MathJax menu ("Show Math As → TeX / MathML"). The menu is **not** disabled
  (`enableMenu: true`); the `contextmenu` event is not trapped.
- Nothing mathematical is baked onto the `<canvas>`: the formula and the α label
  live in HTML so they zoom and expose the menu. The α label is absolutely
  positioned over the scaled canvas and repositioned on every render/resize.
- The screen-reader description of the equation is spoken prose, e.g.
  *"Alpha equals 206,265 times linear diameter over distance, equals 10313.3
  arcseconds, for a linear diameter of 2.0 units and a distance of 40.0 units."*

## Color & contrast (1.4.1 / 1.4.3 / 1.4.11)
- All palette colors come from the foundation CSS custom properties.
- **Color remaps** (recorded per the prompt): tangent lines `0xA0A0A0` →
  `#5f5f5f` (the original grey is ~2.6:1 on white, below the 3:1 graphical
  minimum); the angle arc `0x000000` → `--foreground-color` `#1a1a1a`.
- **Color is never the only signal.** Every quantity the diagram encodes is also
  given as text: the slider value outputs, the equation, and the live region.

## Keyboard (2.1.1 / 2.1.2 / 2.4.7)
- Tab order: Skip link → masthead (Reset / About) → distance slider → distance
  presets → diameter slider → diameter presets. Focus is never trapped; the
  masthead dialog manages its own focus and Escape.
- **Both sliders are native `<input type="range">`**, so they are fully
  keyboard-operable for free: ← / ↓ decrement, → / ↑ increment (step 0.1),
  PageUp / PageDown larger steps, Home / End for min / max. Tab moves away
  cleanly. No custom slider was needed, so no foundation override was required.
- **Drag parity:** the ball can be dragged with pointer or touch; the distance
  slider is its exact keyboard equivalent (both mutate the same `state.distance`
  through `setDistance`, with identical clamp + 0.1 snapping).
- Focus is visible via the foundation `:focus-visible` ring. Canvas pointer
  handlers use pointer capture and never steal focus from the controls.

## Timing / motion (2.2.2 / 2.3.3)
- The only motion is the brief **300 ms** ease when a preset button is pressed —
  far under 5 s and nothing flashes. No Pause control is needed (no long-running
  or looping animation).
- `prefers-reduced-motion: reduce` is honored: preset buttons jump straight to
  the end state (no ease).

## Live region (status)
- A polite `aria-live` region (`#stage-desc`) announces the settled state on
  **commit** — slider release (`change`), end of a preset ease, end of a ball
  drag, and Reset — not on every animation tick. Wording matches the on-screen
  equation.

## Forms & language
- `<html lang="en">`. Every control has a real `<label>` (sliders) or is inside a
  `<fieldset>`/`<legend>` group (preset rows use `role="group"` + `aria-label`).
- Touch targets (sliders, buttons) are ≥ 44 px (2.75 rem) via the foundation
  `.button` rules and sim slider sizing; no hover-only affordances.

## Responsiveness
- Web/wide (≥ 60rem): Diagram in the left column; Distance and Diameter stacked in
  the right column with equal width and height; the Diagram's height equals the two
  combined (edges aligned). Below 60rem it collapses to a single stacked column
  (Diagram, Distance, Diameter) down to phone portrait. Controls wrap; the canvas
  scales (keeping original internal stage coordinates) with preserved aspect ratio.
  Usable at 200% zoom.
- The small-angle equation is a single math expression; on very narrow widths it
  scrolls horizontally **within its own box** (math is exempt from 1.4.10
  reflow). Its value is also available in the slider output and live region.

## Still required
Automated checks and this review do not replace **human screen-reader QA**
(NVDA / JAWS / VoiceOver) and real keyboard-only testing, which should be done
before release.
