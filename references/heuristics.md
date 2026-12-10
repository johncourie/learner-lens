# Inclusive Reduction Heuristics

Standard compliance checks catch only two narrow slices of learner friction:

- **Flesch-Kincaid and surface readability formulas** count syllables and
  sentence length. They penalize legitimate disciplinary vocabulary (such as
  *chromatography* or *epimerization*) while giving passing scores to hollow
  prose and 30-input form walls.
- **Automated WCAG / accessibility checkers** verify programmatic DOM contrast
  and ARIA attributes. A page can pass automated checks and still separate a
  control from its chart by 1,500 pixels of scrolling, slice a pinned primary
  button off the bottom of a laptop screen, or trap a learner in an unguided
  empty tab.

Inclusive reduction pairs six pedagogical and interaction dimensions with a
subtractive design discipline and an explicit rigor check.

---

## The six heuristic dimensions

### `CL` — Cognitive Load and Progressive Disclosure

- **Grounding:** Cognitive Load Theory (Sweller, 1988; Sweller et al., 1998:
  separate intrinsic task complexity from extraneous interface noise);
  progressive disclosure (Carroll & Carrithers, 1984; Nielsen, 2006).
- **Pass criteria:**
  - The primary workspace surfaces the 3-5 core levers needed for the current
    task at clear visual prominence.
  - Secondary, technician, or advanced controls live behind clean 1-click
    disclosures or drawers, preserving full capability without visual clutter.
  - Top-level navigation reflects the learner's working rooms (typically 3-5
    destinations), while reference or instructor utilities sit in peripheral
    chrome.
- **Failure signals:** 1:1 database-schema dumps (20+ equal-weight inputs on
  screen at once), full-semester flat tab bars on Day 1, redundant control sets
  competing for attention.
- **Preferred reductions:** Group secondary parameters into collapsed
  disclosures; consolidate tabs into task rooms; remove duplicate controls.

### `SC` — Sightline, Contiguity, and Feedback

- **Grounding:** Multimedia Spatial and Temporal Contiguity (Mayer, 2020);
  Gulfs of Execution and Evaluation, signifiers, and feedback (Norman, 2013).
- **Pass criteria:**
  - Adjusting a primary lever displays its visual or textual consequence in the
    same viewport without vertical scroll ping-pong.
  - Interactive visuals and explanatory text respond to or clearly map onto each
    other.
  - Every action produces immediate, legible feedback; downstream views never
    depend silently on hidden selections made on another tab.
- **Failure signals:** Action controls stacked screenfuls above output charts,
  static step tabs sitting beside an unlinked graphic, silent cross-tab state
  coupling, unlabeled overlapping chart annotations.
- **Preferred reductions:** Split-pane sightlines (controls beside live canvas),
  inline selection controls where needed, direct visual linking between steps
  and diagrams.

### `OR` — Orientation and Multi-Session Continuity

- **Grounding:** Pre-training Principle (Mayer, 2020); andragogy (Knowles
  et al., 2020) applied to episodic adult study.
- **Pass criteria:**
  - **Visit 1:** Leads with a concrete, human-stakes question and a 30-second
    mental model (ideally a small interactive preview) before demanding
    configuration flags.
  - **Visit 2+:** Recognizes work in progress and opens to a calm "where you
    left off" summary with one-click resumption, while keeping orientation
    accessible on demand.
  - Work persists cleanly across reloads and supports clean export/import or
    resumption across weekly sessions.
- **Failure signals:** Cold-start configuration forms with zero visual mental
  model, mandatory splash screens blocking returning learners every week, no
  status summary after a 7-day gap.
- **Preferred reductions:** Replace static intro essays with a compact story +
  one-lever preview on Visit 1; switch the home view automatically to a resume
  card once work exists.

### `LG` — Linguistic Precision (Disciplinary Literacy)

- **Grounding:** Plain-language design (ISO 24495-1:2023) paired with
  disciplinary literacy (Shanahan & Shanahan, 2008, 2012), usability error
  guidance (Nielsen, 2024), and EAL inclusion.
- **Pass criteria:**
  - Authentic domain terms stay intact and carry a 1-click or inline
    plain-language gloss where learners first encounter them.
  - Every concept uses **one canonical name** consistently across headings,
    controls, tables, and feedback (introducing synonyms explicitly once if
    both are required).
  - Prose eliminates idioms, nominalized throat-clearing, and ambiguous
    pronouns.
  - Error and empty-state messages follow three beats: *what happened*, *why*,
    and *what to do next*.
- **Failure signals:** Stripping real terminology for readability scores,
  dropping undefined jargon on Day 1, calling one entity by three names across
  screens, blaming or dead-end error strings.
- **Preferred reductions:** Tighten prose; unify labels; attach lightweight
  inline dotted-underline glosses instead of separate manual pages.

### `AF` — Affective Safety and Adult Agency

- **Grounding:** CAST UDL Guidelines 3.0 Engagement (CAST, 2024: welcoming
  interests and identities, sustaining effort, emotional capacity); user control
  and error prevention (Nielsen, 2024); adult self-efficacy.
- **Pass criteria:**
  - Irreversible actions (revealing solutions, locking graded flags, discarding
    notebooks) require a clear confirmation stating the exact consequence.
  - A safe reset or "start fresh" path exists after exploring sample data.
  - Downstream views display honest readiness states (stating what prerequisite
    data is still missing) rather than misleading `ready` indicators.
  - Tone addresses learners as capable adults: no punitive wording, no
    infantilizing gamification, and no rigid linear wizard locks on iterative
    tasks.
- **Failure signals:** One-click irreversible grade flags, locked forms with no
  reset path, contradictions between setup numbers and live limits, patronizing
  praise banners or forced linear step gates.
- **Preferred reductions:** Add lightweight confirmation guards on irreversible
  clicks; replace misleading badges with explicit readiness notes; align copy
  across views.

### `AX` — Structural and Perceptual Accessibility

- **Grounding:** WCAG 2.2 Level AA (W3C, 2024b) as a baseline, extended to real
  keyboard operability, custom widget parity, and split-screen resilience.
- **Pass criteria:**
  - Every custom control (sliders, knobs, canvas/SVG tools, hover popovers) has
    an equal keyboard and screen-reader path with visible focus indicators.
  - Meaning is never carried by color alone (charts, tables, and status badges
    use labels, shapes, or patterns alongside color).
  - Primary visuals and primary CTAs stay unclipped at desktop (`1440×900`),
    laptop (`1280×768`), split-screen (`640-820px` wide), and `200%` zoom, with
    no sticky header or rail overflow cutting off core buttons.
  - Charts, tables, and diagrams carry text/tabular equivalents, and animations
    honor `prefers-reduced-motion`.
- **Failure signals:** Drag-only or hover-only interactions, clipped pinned
  buttons at `scrollY = 0`, sticky headers eating 20%+ of narrow viewports,
  overlapping peak/axis labels at slider extremes, clipped table columns.
- **Preferred reductions:** Compact responsive headers; fix sticky container
  height calculations; move axis labels outside active data areas; provide
  form/table parity for every graphic.

---

## Curb-Cut Convergence

Drawing on the curb-cut effect (Blackwell, 2017), when multiple personas surface
friction in the same region, **do not write six separate fixes.** Cluster
findings by root cause and identify single structural changes that unlock
multiple learners simultaneously.

Example:
- *Symptoms:* Split-Screen Skimmer sees the hero chart sliced in half;
  Tuesday-Night Returner cannot see `Start` above the fold; Keyboard/Zoom
  Navigator loses 25% of the screen to a wrapped sticky header.
- *One curb-cut reduction:* Make the top utility header single-row / compact at
  medium widths and tighten hero vertical padding. One structural fix resolves
  all three personas cleanly.

---

## The Reduce Before You Add Ladder

Multi-persona audits easily trigger **additive bloat** (stacking tutorial
banners, glossary sidebars, and extra help modals). Apply fixes in strict
priority order, stopping at the lowest level that resolves the failure:

1. **Remove** — Cut unnecessary chrome, duplicate controls, verbose filler, or
   non-essential flags from the active surface.
2. **Layer** — Move secondary controls into 1-click disclosures, collapse flat
   tabs into working rooms, or place controls and live output side by side.
3. **Clarify inline** — Unify naming, replace cryptic errors with cause + next
   step, move colliding labels, or attach tap-to-define glosses directly on the
   term.
4. **Guard** — Add confirmation prompts only on genuinely irreversible actions
   and clean reset hatches on stateful sandboxes.
5. **Add** *(last resort)* — Introduce a new UI component (such as a Visit-1
   orientation card or Visit-2+ resume strip) only when Levels 1-4 cannot close
   the gap, and verify it stays out of the way on later visits.

---

## The Rigor Veto Protocol (`#6 Capable Skeptic`)

Every proposed reduction must clear all five binary checks before appearing in
the final report. If any check fails, reject the fix and redesign it:

1. **Objective intact:** Does the learner still demonstrate the exact same
   analytical or disciplinary skill?
2. **Vocabulary intact:** Are authentic domain terms preserved and explained
   rather than replaced with imprecise substitutes?
3. **Depth intact:** Can an advanced learner reach every underlying control,
   assumption, and edge case within one or two clicks?
4. **Non-linear agency intact:** Can the learner iterate freely between bench,
   comparison, analysis, and review without artificial wizard locks?
5. **Adult register intact:** Does the copy respect the learner's intelligence
   without scolding, hand-holding theater, or hollow gamification?
