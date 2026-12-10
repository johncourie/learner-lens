# Browser Evidence Probes (Live Tools and Interactive Apps)

Run **one disciplined browser walkthrough** before simulating personas. Collect
concrete geometry, interaction traces, and screenshots so every persona finding
rests on verified behavior rather than speculation.

This runbook is harness-agnostic: use whatever browser automation, built-in
webview, or headless Playwright tool your environment provides.

## Probe 0: Clean Visit-1 baseline

1. Clear `localStorage`, `sessionStorage`, and relevant cookies for the target
   origin so no leftover state contaminates the first impression.
2. Navigate to the bare root URL (no fragment/hash unless testing a specific
   deep link) and note where the app routes.
3. Record initial load state *before* scrolling or clicking anything: default
   theme, primary visual, primary CTA visibility, and navigation structure.

## Probe 1: Viewport and split-screen matrix

Capture screenshots **before scrolling** (`scrollY = 0`) and measure layout
geometry at four realistic learner viewports:

| Viewport | Represents | Check specifically |
|---|---|---|
| `1440×900` | Standard desktop / external monitor | Overall hierarchy, above-the-fold primary CTA, sticky rail/footer bottom cutoff |
| `1280×768` | Common 13-14" student laptop | Fold height on primary actions, table horizontal clipping, split-pane breathing room |
| `800×680` | Half-screen study pane (notes beside tool) | Sticky header wrapping height, 2-column to 1-column collapse, hero graphic slicing |
| `640×700` | Narrow split pane / small tablet | Severe vertical header bloat, horizontal overflow (`scrollWidth > clientWidth`), clipped controls |

Programmatic checks to capture where DOM inspection is available:

- Sticky/fixed header + nav total height as a share of viewport height (flag
  above ~18-20%).
- Bounding rect of the hero visual and primary CTA (`Start`, `Inject`, `Run`,
  `Submit`) vs. `window.innerHeight` at `scrollY = 0` (catches pinned rails or
  buttons sliced off at the bottom edge).
- Any container where `scrollWidth > clientWidth` or `overflow: hidden` clips
  text, table columns, or SVG/canvas elements.

## Probe 2: Cold novice flow and edge extremes

Operate the tool like a first-time learner who has not read a manual:

1. Walk through the onboarding or orientation element (if present). Drag any
   interactive sliders or dials all the way to both minimum and maximum extremes
   and inspect for overlapping labels, clipped peaks, or colliding axis text.
2. Perform the core workflow end-to-end (for example: configure -> run ->
   inspect output -> interpret/record). Note whether cause and visual effect
   stay visible simultaneously or require repeated scrolling.
3. Visit every tab, route, drawer, and secondary view out of order to see how
   empty states, prerequisite cues, and cross-tab dependencies behave before
   data exists.
4. Toggle light/dark themes (if available) and verify readability across charts,
   badges, and embedded diagrams.

## Probe 3: Keyboard, focus, zoom, and perceptual parity

1. Walk primary interactive controls with `Tab`, `Shift+Tab`, `Enter`, `Space`,
   and arrow keys. Note any visible focus-ring absence, focus trap, or custom
   SVG/canvas widget with no keyboard or form equivalent.
2. Check whether hover-only tooltips hide essential definitions with no click or
   keyboard trigger.
3. Check whether color is the sole carrier of status (`pass/fail`, active series,
   warnings) without text, shape, or table parity.
4. Test `200%` zoom (or equivalent narrow viewport stress) and check whether
   `prefers-reduced-motion` is respected for animated graphics.

## Probe 4: Safety, error, and reset checks

1. Trigger an invalid, out-of-range, or incompatible setting and record the
   exact error message. Check whether it states *what happened*, *why*, and
   *what to try next*.
2. Locate any irreversible or high-stakes action (revealing solutions, opening
   a tracked debrief, submitting, deleting/resetting work) and check whether a
   clear confirmation step protects against accidental clicks.
3. Load a sample/demo state (if offered), then test how easily a learner can
   discard it and start a clean personal session.

## Probe 5: Visit-2+ return continuity

1. Perform partial progress (for example: one or more runs, saved notes, or
   partial answers).
2. Hard-reload the bare root URL to simulate returning a week later.
3. Record whether state persisted, where the learner lands, and whether the
   landing screen helps them orient (*what did I do last time, and where do I
   resume?*).

## Evidence discipline

- **Inspect every key screenshot visually** before concluding "no clipping" or
  "clean layout." DOM bounds alone can miss SVG label collisions, subtle chart
  truncation, or cramped scroll keyholes.
- Record exact URLs, viewport dimensions, and quoted labels for every issue.
- Separate verified observations from untested areas clearly in the report.

## Fallback without a browser tool

If the current environment has no browser tool:

1. State clearly at the top of the report that live browser probes did not run.
2. Read the app's rendered templates, components, stylesheets, and copy directly
   to audit information architecture, progressive disclosure, copy/glossary
   clarity, safety guards, and responsive CSS breakpoints.
3. Ask the user for screenshots at desktop (`1440×900`), laptop (`1280×768`),
   and split-screen (`~760×680`) widths to verify visual hierarchy and clipping.
4. Mark dynamic layout, keyboard focus, and Visit-2+ runtime checks as
   unverified until inspected in a live browser.
