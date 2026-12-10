---
name: learner-lens
description: >-
  Simulate realistic student personas to audit interactive learning tools,
  simulations, and instructional artefacts for usability, cognitive load,
  and inclusive pedagogy, then synthesize rigor-preserving reductions
  beyond Flesch-Kincaid readability and automated ADA checks. Use when
  reviewing a teaching app, lab simulator, course page, handout, or
  assignment from a learner's perspective. Not for code-style reviews,
  pure copyediting, or automated accessibility linting alone.
---

# Learner Lens

Audit an educational tool or instructional artefact by simulating real student
constraint profiles against observed evidence, then reducing extraneous friction
without diluting intellectual rigor.

**Audit only by default.** Do not modify application or course files during a
review unless the user explicitly asks to implement fixes.

## Modes and defaults

Choose target mode, panel depth, and learner context before collecting evidence:

| Setting | Default | Options |
|---|---|---|
| **Target mode** | Auto-detect from input | **Live tool / URL** (interactive web app or simulator) or **Static artefact** (page, handout, prompt, syllabus, slide deck) |
| **Panel depth** | **Fast Pass (3 core)** | **Fast Pass (3):** `#1 Tuesday-Night Returner`, `#3 Keyboard / Zoom / Low-Vision Navigator`, `#6 Capable Skeptic`. **Full Panel (6):** adds `#2 Cross-Domain / EAL Translator`, `#4 Cautious / Low-Trust Explorer`, `#5 15-Minute Split-Screen Skimmer`. |
| **Learner context** | General adult / post-secondary learner | Optional one-line cohort description from the user's prompt or active workspace context (for example, *"working adults in a graduate health program"* or *"first-year biology undergraduates"*). |

Escalate from Fast Pass to Full Panel when the user asks for a full audit,
before a term or public release, or when Fast Pass exposes heavy domain prose,
irreversible-action traps, or narrow-viewport clipping.

## Step 1: Collect observed evidence first

No armchair critiques. Every finding must cite an observed screen, viewport,
control, DOM state, or exact text passage.

- **Live tool / URL:** Read [browser-probes.md](./references/browser-probes.md)
  and run one shared browser evidence pass before simulating personas (clean
  Visit-1 storage reset, viewport matrix, novice task flow, keyboard/zoom/color
  probes, safety/error probes, Visit-2+ reload). Inspect screenshots directly
  before judging layout or clipping.
  - **Without a browser tool:** State upfront that live rendering was not
    tested, read the HTML/CSS/JS or rendered copy directly, ask the user for
    screenshots of key screens, and label interactive/viewport checks
    unverified.
- **Static artefact:** Read the full source file(s) from disk. Map the entry
  point, sequence of tasks, domain terms, visual/media elements, and stated
  expectations before running personas.

## Step 2: Simulate the active student personas

Read [personas.md](./references/personas.md).

Walk each active persona (3 in Fast Pass, 6 in Full Panel) through the evidence
collected in Step 1. Apply the optional **learner-context slot** to ground
familiarity, vocabulary, and study setting without overriding each persona's
structural constraint axis.

Rules for disciplined simulation:

- **Dignity over caricature.** Every persona is a capable, motivated learner
  operating under real situational constraints.
- **Evidence over theater.** Quote exact labels, error messages, pixel
  measurements, or scroll distances. Never invent missing screens or imagined
  student monologue.
- **Keep personas orthogonal.** Let each persona surface the failure class it
  is built to catch; do not repeat identical complaints across rows.

## Step 3: Map heuristics and run Inclusive Reduction

Read [heuristics.md](./references/heuristics.md).

1. **Tag every finding** with its primary heuristic code:
   - `CL` Cognitive Load and Progressive Disclosure
   - `SC` Sightline, Contiguity, and Feedback
   - `OR` Orientation and Multi-Session Continuity
   - `LG` Linguistic Precision (Disciplinary Literacy)
   - `AF` Affective Safety and Adult Agency
   - `AX` Structural and Perceptual Accessibility
2. **Converge via curb-cuts.** Group symptoms across personas where a single
   structural change resolves friction for two or more learners at once.
3. **Apply the Reduce Before You Add ladder.** Prefer interventions in strict
   order: `1. Remove` -> `2. Layer` -> `3. Clarify inline` -> `4. Guard` ->
   `5. Add` (last resort). Reject extra banners, sidebars, or modal chains when
   removal, spatial grouping, or inline glosses solve the root cause.
4. **Enforce the Rigor Veto.** Test every proposed change through `#6 Capable
   Skeptic`. Reject any fix that lowers the learning objective, strips authentic
   disciplinary terms to chase a readability score, forces iterative work into a
   patronizing linear wizard, or deletes expert controls instead of tucking them
   cleanly behind a disclosure.

## Step 4: Deliver the audit report

Keep the report direct, scannable, and concrete:

1. **Scope and evidence:** Target reviewed, panel depth (`Fast Pass 3` or
   `Full Panel 6`), active learner context, viewports/states checked, and any
   unverified gaps.
2. **Strength anchors:** What already serves learners well and must not be
   broken during revisions.
3. **Top curb-cut reductions:** Ordered `Blocker` -> `Friction` -> `Polish`.
   For each item state: affected personas, heuristic code, concrete evidence,
   reduction move (with ladder level `1..5`), and Rigor Veto pass note.
4. **Persona findings table:**

   | Persona | Code | Severity | Evidence | Failure mode | Reduction move |
   |---|---|---|---|---|---|

5. **Rigor guardrails:** Explicit "do not dumb down" boundaries to preserve when
   fixing the issues above.
6. **Escalation note (Fast Pass only):** One line stating whether expanding to
   the Full Panel (all 6 personas) is warranted based on what Fast Pass found.
