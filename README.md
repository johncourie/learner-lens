<p align="center">
  <img src="assets/learner-lens-icon.png" alt="Learner Lens mascot — a friendly magnifying glass holding an open book" width="200">
</p>

# Learner Lens

An open, harness-agnostic Agent Skill for auditing interactive educational
tools, simulations, and instructional artefacts through simulated student
personas and inclusive-reduction pedagogy heuristics.

Readability formulas such as Flesch-Kincaid penalize authentic disciplinary
vocabulary while missing dense visual layouts. Automated ADA / WCAG scanners
verify DOM contrast and ARIA attributes while passing pages that separate a
control from its visual output by 1,500 pixels of scrolling or hide a primary
button below the fold on a student laptop.

`learner-lens` fills the gap between code review and real student testing: it
runs an evidence-first walkthrough from a compact set of realistic learner
constraint profiles, maps friction onto six learning-science and HCI
dimensions, and synthesizes **subtractive, rigor-preserving fixes**.

## The six assessing student personas

Every persona is a **situated constraint profile**, never a demographic
stereotype. Each represents an intelligent, motivated learner under a distinct
real-world pressure that surfaces a different class of UX or pedagogical
failure.

| # | Persona | Default? | Situated constraint | What they catch |
|---|---|---|---|---|
| 1 | **Tuesday-Night Returner** | **Core (Fast Pass)** | Working adult, 8:30 PM on a 13" laptop, new to the concepts, returning weekly in 45-minute blocks | Cockpit shock (flat 25-control walls), severed cause-and-effect sightlines, missing Visit-1 orientation, missing Visit-2+ "where I left off" continuity |
| 2 | **Cross-Domain / EAL Translator** | Full Panel | Capable learner whose first language is not English or who crosses in from a hands-on field | Naming drift across screens, idioms and throat-clearing, undefined authentic domain terms, cryptic error copy |
| 3 | **Keyboard / Zoom / Low-Vision Navigator** | **Core (Fast Pass)** | Operating at 200% zoom, color-vision deficiency, or keyboard-only / assistive-tech navigation | Custom SVG/canvas controls without keyboard parity, invisible focus, color-only encoding, sticky headers eating narrow screens, clipped pinned buttons |
| 4 | **Cautious / Low-Trust Explorer** | Full Panel | Conscientious learner carrying math, science, or software anxiety | One-click irreversible traps, missing reset/sandbox paths, misleading `ready` cues on empty views, unexplained numeric contradictions |
| 5 | **15-Minute Split-Screen Skimmer** | Full Panel | Time-bound learner working in narrow split-screen (`600-820px` beside notes) or tablet, scanning first | Buried primary CTAs, hero/chart slicing at split-screen widths, header wrapping bloat, fragile state on mid-task refresh |
| 6 | **Capable Skeptic** *(Rigor Guardrail)* | **Core (Fast Pass)** | Experienced practitioner or advanced student taking the course for real mastery | Over-reduction, lowered objectives, condescending tone, rigid linear wizards on iterative work, deleted expert controls |

### Fast Pass default (3 core) vs. Full Panel (all 6)

- **Default: Fast Pass (3 core personas)** — `#1 Tuesday-Night Returner`,
  `#3 Keyboard / Zoom / Low-Vision Navigator`, and `#6 Capable Skeptic`. Fast
  enough for routine iteration while covering cognitive/temporal friction,
  structural accessibility, and the rigor guardrail.
- **Opt-in: Full Panel (all 6 personas)** — Request *"full panel"* or *"all 6
  personas"* before term launch, public release, or whenever Fast Pass flags
  heavy technical prose, irreversible traps, or narrow-viewport layout stress.

### Optional learner-context slot

The skill itself stays general and institution-agnostic. You can supply a
one-line cohort description in your prompt—or let your active workspace context
(`CLAUDE.md`, `AGENTS.md`, or project notes) supply it automatically—such as:

- *"Cohort: working adults in an introductory graduate health science course"*
- *"Cohort: first-year chemistry undergraduates on campus laptops"*
- *"Cohort: trade apprentices reviewing lab safety on tablets"*

That context grounds vocabulary expectations and study cadence without altering
the six structural stress profiles.

## Inclusive reduction heuristics

Every observed finding maps onto six dimensions grounded in open learning
science and HCI (Sweller Cognitive Load Theory, Mayer Multimedia Learning, CAST
UDL 3.0, Knowles Andragogy, Norman/Nielsen Interaction Design, Plain-Language
Disciplinary Literacy, and WCAG 2.2 AA):

| Code | Dimension | Pass bar |
|---|---|---|
| `CL` | **Cognitive Load & Progressive Disclosure** | 3-5 primary levers visible; advanced controls tucked into 1-click disclosures without deleting capability |
| `SC` | **Sightline, Contiguity & Feedback** | Controls and live consequences share a viewport; no silent cross-tab dependencies |
| `OR` | **Orientation & Multi-Session Continuity** | Visit 1 offers a <30s mental model before config flags; Visit 2+ resumes where the learner left off |
| `LG` | **Linguistic Precision** | Keep authentic domain vocabulary and gloss it inline; one canonical name per concept; actionable errors (*what + why + next step*) |
| `AF` | **Affective Safety & Adult Agency** | Confirm irreversible actions; clean reset/sandbox path; honest readiness cues; adult tone |
| `AX` | **Structural & Perceptual Accessibility** | Keyboard parity on custom widgets, non-color redundancy, `prefers-reduced-motion`, unclipped primary actions at desktop, laptop, and split-screen widths |

To prevent multi-persona feedback from piling on extra banners and warning
boxes, fixes pass through two gates:

1. **Reduce Before You Add ladder:** `1. Remove` -> `2. Layer` ->
   `3. Clarify inline` -> `4. Guard` -> `5. Add` (last resort), converging
   overlapping symptoms into shared curb-cut changes.
2. **Rigor Veto (`#6 Capable Skeptic`):** Reject any fix that lowers the
   learning objective, strips authentic disciplinary vocabulary, locks
   iterative work into a linear wizard, or talks down to adult learners.

## Install

Clone the repository once and expose it to whichever agent harness you use. All
internal links are relative, with no hardcoded paths or platform dependencies.

```sh
git clone https://github.com/johncourie/learner-lens.git
```

### Claude Code

Symlink the cloned directory into your personal or project skills folder:

```sh
ln -s /path/to/learner-lens ~/.claude/skills/learner-lens
```

### Antigravity

Register the parent directory with `include_only` in `~/.gemini/config/skills.json`
(or `.agents/skills.json` inside a workspace):

```json
{
  "entries": [
    {
      "path": "/path/to/parent-directory",
      "include_only": ["learner-lens"]
    }
  ]
}
```

### Other Agent Skills-compatible tools

Drop or symlink the `learner-lens/` folder into your tool's `skills/` directory
so `learner-lens/SKILL.md` is discovered alongside `./references/`.

## Usage examples

- **Default Fast Pass on a local teaching tool:**
  > Use `learner-lens` to review `http://localhost:5173/` from a student perspective.

- **Full 6-persona panel with a learner-context slot:**
  > Run `learner-lens` (full panel, all 6 personas) on `http://localhost:5173/`.
  > Learner context: working adults taking an introductory laboratory methods
  > course online in evening sessions.

- **Static course artefact review:**
  > Run `learner-lens` on `week-03-lab-handout.md` (full panel). Do not edit the
  > file yet—audit and propose inclusive reductions first.

## What this is and is not

`learner-lens` runs fast, structured, evidence-grounded walkthroughs that catch
layout cutoffs, cognitive load walls, inconsistent terminology, and safety
traps before students hit them. It is **not** a substitute for testing with
real learners, real screen-reader users, or classroom observation.

## Repository layout

```text
learner-lens/
├── SKILL.md                      # Skill entry point, workflow, modes, output contract
├── assets/
│   └── learner-lens-icon.png     # Repository icon
├── references/
│   ├── personas.md               # Six orthogonal student personas + panel & context rules
│   ├── heuristics.md             # Six heuristic families, Reduce-Before-Add ladder, Rigor Veto
│   └── browser-probes.md         # Harness-agnostic live browser evidence runbook
├── README.md
└── LICENSE
```

## Acknowledgments

Developed with gratitude to the **School of Integrative Herbalism (SOIH)** and
**Notre Dame of Maryland University (NDMU)** for the faculty scholarship time
that supported this work. The skill itself is general-purpose and carries no
institutional content, proprietary rubrics, or platform dependencies.

## License

MIT ([`LICENSE`](LICENSE)). Copyright (c) 2026 John Courie.
