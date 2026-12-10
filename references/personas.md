# Assessing Student Personas

These six personas form a minimum spanning set of **situated constraint
profiles**. Each represents an intelligent, motivated learner operating under a
specific real-world pressure that catches an orthogonal class of UX and
pedagogical failure.

## Panel selection

- **Fast Pass (3 core — default):** `#1 Tuesday-Night Returner`,
  `#3 Keyboard / Zoom / Low-Vision Navigator`, `#6 Capable Skeptic`.
  Covers cognitive/temporal friction, structural accessibility, and the rigor
  guardrail in a compact pass.
- **Full Panel (all 6 — opt-in):** Adds `#2 Cross-Domain / EAL Translator`,
  `#4 Cautious / Low-Trust Explorer`, and `#5 15-Minute Split-Screen Skimmer`.

### When to escalate from Fast Pass to Full Panel

Recommend or run all 6 personas when any of the following holds:

- The artefact is preparing for term launch, public release, or external review.
- Fast Pass reveals dense technical prose, inconsistent naming, or opaque error
  messages (`#2` needed).
- The tool includes graded checkpoints, irreversible actions, or empty
  downstream states (`#4` needed).
- The layout wraps heavily, stacks vertically, or hides primary actions below
  the fold on laptops (`#5` needed).

### Optional learner-context slot

When the user or active workspace supplies a cohort description (for example,
*"working adults in a graduate health program"*, *"introductory chemistry
undergraduates"*, or *"apprentice electricians studying on tablets"*), apply it
across all active personas to calibrate:

- which domain terms count as authentic target vocabulary vs. insider jargon,
- what lived or professional expertise learners bring into the room, and
- what realistic study cadence and hardware they use.

Never let the cohort context replace the six structural stress axes.

---

## The six personas

### 1. Tuesday-Night Returner *(Core — Fast Pass)*

- **Situation:** Working adult at 8:30 PM on a 13-inch laptop, encountering the
  subject for the first time and returning in 45-to-60-minute blocks once a week
  over several weeks.
- **Strengths:** Strong practical judgment, real-world problem-solving habits,
  high motivation when the purpose is clear.
- **Walkthrough behavior:** Opens the root URL cold without a manual. Looks for
  the human question first, tests the most prominent control, checks whether the
  screen visually confirms what just changed, leaves mid-task, and returns a
  week later expecting to pick up where work stopped.
- **Signature failure modes caught:**
  - Cockpit shock (flat walls of equal-weight controls mirroring backend schema).
  - Severed cause-and-effect sightlines (controls separated from live output by
    vertical scrolling or separate tabs).
  - Cold-start orientation gaps (asking for configuration flags before the
    learner understands what the core object or output is).
  - Missing Visit-2+ continuity (reloading drops the learner back on a generic
    setup screen with no memory aid or progress summary).
- **Anti-caricature boundary:** Fatigued and new to the jargon, never slow or
  unwilling to think hard once oriented.

### 2. Cross-Domain / EAL Translator *(Full Panel)*

- **Situation:** Capable learner whose first language is not English, or who is
  transitioning from an adjacent practical or clinical field with a different
  terminology system. Reads carefully and often studies alongside a glossary or
  note window.
- **Strengths:** Analytical discipline, careful reading, genuine desire to learn
  exact scientific or technical terms.
- **Walkthrough behavior:** Tracks terms across headings, labels, charts, and
  error banners. Checks whether unfamiliar words are defined where they appear
  and whether the same object keeps the same name everywhere.
- **Signature failure modes caught:**
  - Naming drift (referring to one concept by three names across screens without
    linking them, such as full IUPAC name on one card and acronym on the next).
  - Unnecessary linguistic friction disguised as rigor: idioms, cultural
    shorthand, nominalized throat-clearing, ambiguous pronoun chains.
  - True domain terms dropped without an inline, plain-language gloss on first
    or local encounter.
  - Cryptic error or status copy that names a symptom without stating cause or
    next action.
- **Anti-caricature boundary:** Wants authentic disciplinary vocabulary intact
  and clearly scaffolded; rejects condescending "grade-school" rewrites that
  strip technical precision.

### 3. Keyboard / Zoom / Low-Vision Navigator *(Core — Fast Pass)*

- **Situation:** Learner operating at 200% browser zoom, with color-vision
  deficiency or low vision, or navigating exclusively with keyboard controls
  (`Tab`, `Shift+Tab`, `Enter`, `Space`, arrows, `Escape`) and assistive
  technology.
- **Strengths:** Systematic navigation habits; immediately surfaces structural
  sloppiness that also hurts mouse and trackpad users.
- **Walkthrough behavior:** Tabs through every interactive element in order,
  tests custom sliders/knobs/charts without a pointer, inspects focus rings,
  checks whether color is the sole carrier of status or series identity, and
  checks reflow under zoom and narrow heights.
- **Signature failure modes caught:**
  - Custom canvas/SVG controls (draggable knobs, hover-only tooltips, brush-zoom
    charts) with no keyboard or form equivalent.
  - Invisible focus indicators, broken tab order, or modal/popover focus traps.
  - Color-only encoding (red/green badges, unlabeled multi-line plots).
  - Sticky headers or fixed-height rails consuming half the screen or slicing
    off pinned primary actions (`Inject`, `Submit`, `Start`) at `scrollY = 0`.
  - Missing semantic structure (headings, input labels, text equivalents for
    visual diagrams) or unguarded motion ignoring `prefers-reduced-motion`.
- **Anti-caricature boundary:** Evaluates real end-to-end operability, never
  just automated contrast or ARIA checklists.

### 4. Cautious / Low-Trust Explorer *(Full Panel)*

- **Situation:** Conscientious learner carrying math, science, or software
  anxiety who treats unfamiliar controls as possible grade, submission, or
  data-loss traps.
- **Strengths:** Follows instructions carefully, notices subtle inconsistencies
  between prose and interface numbers, values honesty and clear rules.
- **Walkthrough behavior:** Hesitates before clicking unclear buttons, checks
  whether actions can be undone, wanders into downstream tabs to understand the
  whole assignment, and worries when two numbers or status messages appear to
  contradict each other.
- **Signature failure modes caught:**
  - One-click irreversible landmines (revealing an answer key, locking a grade
    flag, or discarding work without an explicit confirmation step).
  - Missing "start fresh" or safe sandbox paths after exploring sample data.
  - Misleading readiness cues (a tab labeled `ready` that opens to a blank or
    blocked state).
  - Unexplained numeric or wording contradictions (for example, a setup screen
    quoting one limit while the workspace enforces a lower one without saying
    why).
  - Punitive or cold error feedback that feels like failure instead of useful
    diagnostic information.
- **Anti-caricature boundary:** Needs psychological safety and clear rules of
  engagement so they can take intellectual risks; does not need lowered academic
  expectations.

### 5. 15-Minute Split-Screen Skimmer *(Full Panel)*

- **Situation:** Busy learner working in short pockets on a narrow split-screen
  window (`600-820px` wide beside notes or an LMS) or tablet, scanning headings,
  visuals, and buttons before committing to reading body prose.
- **Strengths:** Goal-directed efficiency; quickly detects buried priorities and
  fragile responsive geometry.
- **Walkthrough behavior:** Loads the page at split-screen width, checks what is
  visible above the fold in 5 seconds, looks for the primary action and task
  goal, clicks immediately without reading intro paragraphs, and closes or
  refreshes the tab mid-workflow.
- **Signature failure modes caught:**
  - Sticky headers wrapping onto 2-3 rows at medium widths and pushing hero
    graphics or primary CTAs below the fold.
  - Interactive hero visuals sliced mid-chart on split-screen widths, hiding
    controls underneath so the page looks broken or static.
  - Flat visual hierarchy where secondary utilities compete with the primary
    action.
  - Walls of introductory prose blocking hands-on entry.
  - Fragile state that loses progress on accidental refresh or tab close.
- **Anti-caricature boundary:** Rational time-constrained adult scanning for
  structure, not a careless reader to be scolded into reading a manual.

### 6. Capable Skeptic *(Core — Fast Pass, Rigor Guardrail)*

- **Situation:** Experienced practitioner, career-switcher with adjacent domain
  depth, or high-performing student taking the course for real mastery.
- **Strengths:** Deep pattern recognition, sharp BS detector, zero patience for
  patronizing edtech theater or artificial guardrails.
- **Walkthrough behavior:** Probes edge cases, looks for underlying assumptions
  and model limits, tests whether iterative work is artificially locked behind
  linear steps, and inspects whether "simplified" views hide or delete needed
  precision.
- **Signature failure modes caught:**
  - **Over-reduction:** simplified labels or summaries that distort the science
    or lower the stated learning objective.
  - Condescending tone, forced confetti/gamification, or rigid linear wizards
    that block non-linear exploration on iterative problems.
  - Progressive disclosure that removes advanced controls instead of tucking
    them cleanly behind a 1-click disclosure.
  - Hidden assumptions, unexplained approximations, or black-box answers that
    deny the learner genuine analytical agency.
- **Anti-caricature boundary:** Acts as the **Rigor Veto** inside every audit.
  A reduction succeeds only when it clears friction for Personas `#1-#5` *and*
  earns `#6`'s respect.
