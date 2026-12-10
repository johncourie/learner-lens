# Learner Lens

<img align="right" src="assets/learner-lens-icon.png" alt="Learner Lens mascot — a friendly magnifying glass holding an open book" width="180">

An open, harness-agnostic Agent Skill for auditing interactive educational
tools, simulations, and instructional artefacts through simulated student
personas and inclusive-reduction pedagogy heuristics.

Inclusive reduction pedagogy is basically the final form of a synthesis of two
distinct perspectives that arguably require equal consideration:

- Inclusive pedagogy which I was initially introduced to by a colleague Camille
  Freeman during an internal pedagogy club reading of
  [*Teaching to Transgress*](https://doi.org/10.4324/9780203700280) by
  [bell hooks](https://en.wikipedia.org/wiki/Bell_hooks) (1994) at MUIH, now the
  [School of Integrative Health](https://ndm.edu/academics/school-of-integrative-health/)
  at Notre Dame of Maryland University.
- Curriculum (*cognitive load*) Reduction was a concept I was introduced to
  oddly by reading [David Graeber](https://en.wikipedia.org/wiki/David_Graeber),
  it's also something I have strong opinions on but the consensus on this as a
  measurement largely arises from the work of Sweller et al. (1998; cf. Paas,
  1992).

There is a whole rich history of these approaches to pedagogy that I think are
critical in this era. Especially with our current challenges as educators and
learners often in asynchronous environments.

When it comes to the utility of these approaches, also being a part of this
era, I will leave further exploration of these approaches that inspired the
need for this skill to the readers and their increasingly central agentic
assistants.

Surface readability formulas such as Flesch-Kincaid (Kincaid et al., 1975)
penalize authentic multisyllabic disciplinary vocabulary while missing discourse
coherence and dense visual layouts (Bailin & Grafstein, 2001; Redish, 2000).
Automated WCAG accessibility checkers verify programmatic DOM rules such as
color contrast and ARIA attributes (World Wide Web Consortium [W3C], 2024a,
2024b), yet pass interfaces that separate a control from its visual output by
1,500 pixels of scrolling or clip a primary button below the fold on a student
laptop.

`learner-lens` fills the gap between code review and real student testing: it
runs an evidence-first walkthrough from a compact set of realistic learner
constraint profiles, maps friction onto six learning-science and HCI
dimensions, and synthesizes **subtractive, rigor-preserving fixes**.

## Limitations

<img align="right" src="assets/ux-theorist.jpg" alt="Minimalist illustration with the caption: 'I am something of a UX/UI theorist myself'" width="33%">

> [!IMPORTANT]
> **`learner-lens` is not a substitute for testing with real learners, real assistive-technology users, or classroom observation.** Simulated personas cannot reproduce the lived accessibility barriers, emotional responses, or unexpected workarounds of actual students.

What `learner-lens` *is*: a fast, structured, evidence-grounded pre-flight
walkthrough that catches layout cutoffs, cognitive load walls, inconsistent
terminology, and safety traps before students hit them—so scarce time with real
learners goes toward deeper instructional questions rather than preventable
friction.

<br clear="right">

## The six assessing student personas

All six personas share the **exact same underlying robot**—deliberately separating *who a learner is* from *which situated constraint and epistemic stance is active in the moment*, since any real student moves across multiple lenses in a single week.

<table>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/01-tuesday-night-returner.png" alt="Shared Learner Lens robot holding a terracotta mug and an open bookmarked notebook beside a warm brass desk lamp" width="136">
    </td>
    <td valign="middle">
      <strong>1. Tuesday-Night Returner</strong> <em>(Core — Fast Pass)</em><br>
      An experienced working adult studying at 8:30 PM on a 13-inch laptop in focused 45-to-60-minute weekly blocks, arriving cold without a manual. They look for the core question first, expect clear cause-and-effect sightlines, and need the workspace to remember where they stopped next Tuesday.
      <blockquote>“I only have an hour tonight, and I’m happy to wrestle with the hard ideas once I’m oriented—just don’t drop me back onto a wall of twenty identical settings and make me spend fifteen minutes figuring out what I changed last week and where I left off.”</blockquote>
    </td>
  </tr>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/02-cross-domain-eal-translator.png" alt="Shared Learner Lens robot holding two distinct color- and pattern-coded study cards bridged by a golden bidirectional arch arrow" width="136">
    </td>
    <td valign="middle">
      <strong>2. Cross-Domain / EAL Translator</strong> <em>(Full Panel)</em><br>
      An analytically disciplined learner studying in an additional language or bridging in from an adjacent practical or clinical field alongside a personal glossary. They track terminology across headings, labels, charts, and error banners—wanting authentic disciplinary vocabulary preserved, defined locally, and named consistently everywhere.
      <blockquote>“Don’t simplify away the exact term—I want to master the real vocabulary. Just define it where it first appears, keep the same name on the button as on the chart, and tell me plainly what the error means.”</blockquote>
    </td>
  </tr>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/03-keyboard-zoom-navigator.png" alt="Shared Learner Lens robot pressing a tactile arrow keycap cluster while holding a golden dashed focus-ring frame around distinct geometric shapes" width="136">
    </td>
    <td valign="middle">
      <strong>3. Keyboard / Zoom / Low-Vision Navigator</strong> <em>(Core — Fast Pass)</em><br>
      Navigates at 200% browser zoom, with low vision or color-vision deficiency, or exclusively through keyboard controls and assistive technology. They move methodically through tab order, focus indicators, custom widgets, non-color visual cues, and reflow—catching brittle structure that quietly hinders pointer users too.
      <blockquote>“At 200% zoom, the sticky header takes half the viewport and slices off the primary button—and when I <code>Tab</code> down into the workspace, the focus ring disappears and skips straight past the interactive slider.”</blockquote>
    </td>
  </tr>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/04-cautious-explorer.png" alt="Shared Learner Lens robot hovering one hand deliberately above a terracotta button while holding up a golden counter-clockwise undo arrow" width="136">
    </td>
    <td valign="middle">
      <strong>4. Cautious / Low-Trust Explorer</strong> <em>(Full Panel)</em><br>
      A conscientious learner who reads instructions carefully, inspects downstream tabs before committing, and treats ambiguous controls as possible grade, submission, or data-loss traps. They never ask for lowered academic standards—only honest rules of engagement and visible reversibility so they can take real intellectual risks.
      <blockquote>“That button just says ‘Check Solution,’ and the next tab already reads ‘Ready’ even though I haven’t saved anything—if I click this now, does it lock my attempt or reveal the answer key, and can I start fresh if I’m only testing an idea?”</blockquote>
    </td>
  </tr>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/05-split-screen-skimmer.png" alt="Shared Learner Lens robot holding a horizontal split-screen tablet beside a cream-faced stopwatch showing a 15-minute quarter wedge" width="136">
    </td>
    <td valign="middle">
      <strong>5. 15-Minute Split-Screen Skimmer</strong> <em>(Full Panel)</em><br>
      A time-constrained adult working in short 15-minute pockets on a tablet or narrow <code>600–820px</code> split-screen window beside notes or an LMS, scanning structure in the first five seconds. They surface wrapped sticky headers, intro prose walls, sliced visuals, and fragile state that drops work on a quick refresh.
      <blockquote>“I’ve got fifteen minutes and half my screen is my notes—your sticky header wrapped onto three rows, an intro paragraph ate the rest of the fold, and the actual tool is sliced in half before I can even find the button to start.”</blockquote>
    </td>
  </tr>
  <tr>
    <td width="152" align="center" valign="middle">
      <img src="assets/mascots/06-capable-skeptic.png" alt="Shared Learner Lens robot with one subtly arched eyebrow using golden precision calipers to measure a plotted scientific curve card" width="136">
    </td>
    <td valign="middle">
      <strong>6. Capable Skeptic</strong> <em>(Core — Fast Pass · Rigor Guardrail)</em><br>
      An experienced practitioner, domain-adjacent career-switcher, or mastery-driven learner who probes edge cases, model limits, and underlying assumptions from the first click. Holding the <strong>Rigor Veto</strong> in every audit, they welcome cleaner defaults whenever authentic depth and non-linear iteration remain one click away.
      <blockquote>“I’m fine with a cleaner default view, as long as you didn’t quietly delete the parameters or lock me inside a four-step wizard just to rerun a boundary case. Show me the model’s assumptions—tuck the advanced controls behind one click if you want, don’t pretend they aren’t there.”</blockquote>
    </td>
  </tr>
</table>

<p align="right"><a href="#install"><strong>Skip to Install ↓</strong></a></p>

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

Every observed finding maps onto six dimensions grounded in established
learning science, human–computer interaction (HCI), and public accessibility
frameworks—Cognitive Load Theory (Sweller, 1988; Sweller et al., 1998), the
Cognitive Theory of Multimedia Learning (Mayer, 2020), Universal Design for
Learning Guidelines 3.0 (CAST, 2024), andragogy (Knowles et al., 2020),
human-centered interaction design and progressive disclosure (Carroll &
Carrithers, 1984; Nielsen, 2006, 2024; Norman, 2013), plain-language design
paired with disciplinary literacy (International Organization for
Standardization [ISO], 2023; Shanahan & Shanahan, 2008, 2012), and WCAG 2.2
Level AA (W3C, 2024b)—translated into pragmatic `learner-lens` audit pass bars:

| Code | Dimension | Audit pass bar |
|---|---|---|
| `CL` | **Cognitive Load & Progressive Disclosure** | 3–5 primary levers visible; advanced controls tucked into 1-click disclosures without deleting capability |
| `SC` | **Sightline, Contiguity & Feedback** | Controls and live consequences share a viewport; no silent cross-tab dependencies |
| `OR` | **Orientation & Multi-Session Continuity** | Visit 1 offers a quick (<30s) mental model before config flags; Visit 2+ resumes where the learner left off |
| `LG` | **Linguistic Precision** | Keep authentic domain vocabulary and gloss it inline; one canonical name per concept; actionable errors (*what + why + next step*) |
| `AF` | **Affective Safety & Adult Agency** | Confirm irreversible actions; clean reset/sandbox path; honest readiness cues; adult tone |
| `AX` | **Structural & Perceptual Accessibility** | Keyboard parity on custom widgets, non-color redundancy, `prefers-reduced-motion`, unclipped primary actions at desktop, laptop, and split-screen widths |

To prevent multi-persona feedback from piling on extra banners and warning
boxes, fixes pass through two gates:

1. **Reduce Before You Add ladder:** `1. Remove` -> `2. Layer` ->
   `3. Clarify inline` -> `4. Guard` -> `5. Add` (last resort), converging
   overlapping symptoms into shared curb-cut changes (Blackwell, 2017).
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

## Repository layout

```text
learner-lens/
├── SKILL.md                      # Skill entry point, workflow, modes, output contract
├── assets/
│   ├── learner-lens-icon.png     # Repository icon
│   ├── ux-theorist.jpg           # Limitations illustration
│   └── mascots/                  # Six shared-substrate persona robot mascots (PNG)
├── references/
│   ├── personas.md               # Six orthogonal student personas + panel & context rules
│   ├── heuristics.md             # Six heuristic families, Reduce-Before-Add ladder, Rigor Veto
│   └── browser-probes.md         # Harness-agnostic live browser evidence runbook
├── README.md
└── LICENSE
```

## References

Bailin, A., & Grafstein, A. (2001). The linguistic assumptions underlying readability formulae: A critique. *Language & Communication*, *21*(3), 285–301. https://doi.org/10.1016/S0271-5309(01)00005-2

Blackwell, A. G. (2017). The curb-cut effect. *Stanford Social Innovation Review*, *15*(1), 28–33. https://doi.org/10.48558/YVMS-CC96

Carroll, J. M., & Carrithers, C. (1984). Training wheels in a user interface. *Communications of the ACM*, *27*(8), 800–806. https://doi.org/10.1145/358198.358218

CAST. (2024). *Universal design for learning guidelines version 3.0*. https://udlguidelines.cast.org/

hooks, b. (1994). *Teaching to transgress: Education as the practice of freedom*. Routledge. https://doi.org/10.4324/9780203700280

International Organization for Standardization. (2023). *Plain language—Part 1: Governing principles and guidelines* (ISO Standard No. 24495-1:2023). https://www.iso.org/standard/78907.html

Kincaid, J. P., Fishburne, R. P., Jr., Rogers, R. L., & Chissom, B. S. (1975). *Derivation of new readability formulas (Automated Readability Index, Fog Count and Flesch Reading Ease Formula) for Navy enlisted personnel* (Research Branch Report 8-75). Chief of Naval Technical Training. https://eric.ed.gov/?id=ED108134

Knowles, M. S., Holton, E. F., III, Swanson, R. A., & Robinson, P. A. (2020). *The adult learner: The definitive classic in adult education and human resource development* (9th ed.). Routledge. https://doi.org/10.4324/9780429299612

Mayer, R. E. (2020). *Multimedia learning* (3rd ed.). Cambridge University Press. https://doi.org/10.1017/9781316941355

Nielsen, J. (2006, December 3). *Progressive disclosure*. Nielsen Norman Group. https://www.nngroup.com/articles/progressive-disclosure/

Nielsen, J. (2024, January 30). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

Norman, D. A. (2013). *The design of everyday things* (Rev. and expanded ed.). Basic Books.

Paas, F. G. W. C. (1992). Training strategies for attaining transfer of problem-solving skills in statistics: A cognitive-load approach. *Journal of Educational Psychology*, *84*(4), 429–434. https://doi.org/10.1037/0022-0663.84.4.429

Redish, J. C. (2000). Readability formulas have even more limitations than Klare discusses. *ACM Journal of Computer Documentation*, *24*(3), 132–137. https://doi.org/10.1145/344599.344637

Shanahan, T., & Shanahan, C. R. (2008). Teaching disciplinary literacy to adolescents: Rethinking content-area literacy. *Harvard Educational Review*, *78*(1), 40–59. https://doi.org/10.17763/haer.78.1.v62444321p602101

Shanahan, T., & Shanahan, C. R. (2012). What is disciplinary literacy and why does it matter? *Topics in Language Disorders*, *32*(1), 7–18. https://doi.org/10.1097/TLD.0b013e318244557a

Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. *Cognitive Science*, *12*(2), 257–285. https://doi.org/10.1207/s15516709cog1202_4

Sweller, J., van Merriënboer, J. J. G., & Paas, F. G. W. C. (1998). Cognitive architecture and instructional design. *Educational Psychology Review*, *10*(3), 251–296. https://doi.org/10.1023/A:1022193728205

World Wide Web Consortium. (2024a, May 13). *Selecting web accessibility evaluation tools*. Web Accessibility Initiative. https://www.w3.org/WAI/test-evaluate/tools/selecting/

World Wide Web Consortium. (2024b, December 12). *Web content accessibility guidelines (WCAG) 2.2* (W3C Recommendation). https://www.w3.org/TR/WCAG22/

## Acknowledgments

Developed with gratitude to the
[**School of Integrative Health**](https://ndm.edu/academics/school-of-integrative-health/)
at **Notre Dame of Maryland University** for the faculty scholarship time that
supported this work. The skill itself is general-purpose and carries no
institutional content, proprietary rubrics, or platform dependencies.

Co-developed with [**Google Antigravity**](https://antigravity.google/) (skill
architecture, citation verification, documentation, and inclusive mascot art
direction, with illustrations generated via Gemini Nano Banana 2.1) under human
editorial direction by John Courie.

## License

MIT ([`LICENSE`](LICENSE)). Copyright (c) 2026 John Courie.
