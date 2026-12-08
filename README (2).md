# BriefReady — Case Inspector

**Turn vague client messages into clear project briefs, deliverables checklists, and prioritized client questions — with zero guesswork.**

BriefReady is a zero-dependency, browser-based client-briefing assistant designed to reduce employee doubts, prevent scope misunderstandings, and make requirement-vetting engaging through a detective "Case Inspector" experience.

---

## 1. Functional Product / MVP

### Problem Statement
Employees, freelancers, and delivery teams often receive unstructured, ambiguous client requests (e.g., *"Make a modern bakery site ASAP, simple and clean, maybe a blog, budget is flexible"*). Building from unclarified assumptions leads to missed deadlines, rework, and scope creep.

### Implemented Capabilities
- **Detective Magnifying-Glass Investigation (`#reqWrap`, `.loupe`)**: Submitting a request triggers a smooth SVG magnifying-glass sweep, scan beam, clue pings (`✓`, `?`, `!`), and live investigative status updates before revealing the case board.
- **12-Dimension Deterministic Scope Analyzer (`analyze(text)`)**: Inspects the client's raw request across 12 standard project fields:
  - `Project type`, `Pages`, `Features`, `Design direction`, `Platform / technology`, `Content & assets`, `Audience`, `Budget`, `Deadline`, `Definition of done`, `Revisions`, and `Hosting & domain`.
- **Three-State Classification & Quote Grounding**:
  - **✓ Confirmed**: Concrete items stated in the client's own words.
  - **? Unclear**: Subjective or open-ended trap wording (`"modern"`, `"ASAP"`, `"flexible"`, `"a few"`, `"maybe"`, `"like our competitor's site"`, etc.) flagged with why it is risky and what to ask.
  - **✕ Missing**: Decisions absent from the request (e.g., revision rounds, definition of done, hosting/domain, who writes page copy).
- **Case Clarity Meter (`#caseBar`)**: Computes a live clarity percentage (`cleared / total`) with detective verdicts (*Thick Fog*, *Warm Trail*, *Solid Lead*, *Case Closed*) and animated count-up summary chips.
- **Interactive Detective Clue Board (`#boardWrap`, `#tetherSvg`)**:
  - Original text highlights animate left-to-right; vague trap words wobble gently on reveal.
  - Hovering or clicking any highlighted quote or clue card draws a dashed SVG string tether connecting the client's exact words to the corresponding finding (on desktop viewports `>860px`) and triggers a spring highlight pulse.
- **Resolvable Doubts & Live Document Generation**:
  - Clicking **Mark solved** on `? Unclear` or `✕ Missing` cards stamps them `SOLVED`, raises the **Case Clarity Meter**, triggers a confetti celebration when all doubts are resolved, and updates unedited outputs in real time.
  - Produces three editable, one-click-copy outputs:
    1. **Draft brief** (`#brief`) — structured across all 12 fields plus the verbatim original request.
    2. **Deliverables checklist** (`#check`) — confirmed deliverables vs. `TBC` blockers.
    3. **Questions for the client** (`#qs`) — deduplicated top 10 questions grouped by priority (`Needed before I can quote or start`, `Important for getting the design and scope right`, `Can be settled later`).
- **Accessibility & Theme Support**: Automatic light/dark mode (`prefers-color-scheme: dark`), keyboard activation on `<mark>` elements, ARIA live regions, and `@media (prefers-reduced-motion: reduce)` support.

---

## 2. Source-Code Repository & Deployment

### Repository Layout
```text
briefready/
├── index.html                        # Complete single-file application (HTML + CSS + JS)
├── README.md                         # Project overview, submission checklist & demo guide
├── ARCHITECTURE.md                   # Product architecture & key technical decisions
├── USER_TESTING.md                   # Structured testing protocol & feedback log template
├── .gitignore                        # Standard OS/editor ignores
└── .github/
    └── workflows/
        └── pages.yml                 # Automated GitHub Pages deployment workflow
```

### Live Demo / Running Locally
- **Zero-install local run:** Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — no server, build step, or internet connection required.
- **Deployed Link:** `_[Add your GitHub Pages URL here after pushing, e.g. https://<username>.github.io/<repo>/]_`
- **Public Repository Link:** `_[Add your GitHub/GitLab repo URL here after pushing]_`

### Judge Demonstration Walkthrough (2–3 Minutes)
1. Open `index.html` in a browser.
2. Click **Load example** — watch the sample vague client request type in and trigger the **magnifying-glass investigation** sweep.
3. Review the **Case Clarity Meter** and summary chips (`✓ Confirmed`, `? Unclear`, `✕ Missing`).
4. Hover over highlighted phrases in **Original wording** (or cards on the right) to see the **detective string tether** connect quotes to doubts; click one to scroll and pulse the pair.
5. Click **Mark solved** on a few `? Unclear` or `✕ Missing` cards and watch the Clarity Meter increase and the **Questions for the client** box update automatically.
6. Click **Copy** on any of the three editable output panels to see the animated checkmark confirmation.

---

## 3. Product Architecture & Key Technical Decisions

See [ARCHITECTURE.md](./ARCHITECTURE.md) for full details. High-level pipeline:

```mermaid
flowchart LR
    A["Client Request (#req)"] --> B["Detective Scan Overlay (.loupe + #scanStatus)"]
    B --> C["Rule Engine: analyze(text)"]
    C --> D["Span Resolver: hl(text, F)"]
    C --> E["Clarity Scorer & Output Generators"]
    D --> F["Interactive Clue Board + SVG Tether"]
    E --> G["Draft Brief / Checklist / Priority Questions"]
    F -- "Mark solved" --> E
```

**Summary of main technical decisions:**
1. **Client-side deterministic pattern engine instead of an LLM API:** Guarantees instant execution, 100% client-data privacy (nothing leaves the browser), zero API costs, and predictable, auditable explanations grounded in exact character offsets (`s`, `e`).
2. **Single-file zero-build bundle (`index.html`):** Eliminates toolchain friction so any employee or judge can open or host the tool immediately on static hosting (GitHub Pages, Netlify, local file).
3. **Purposeful detective animations with `prefers-reduced-motion`:** Uses the magnifying glass, highlighter sweeps, and SVG string tethers to visually guide attention between vague phrasing and missing scope without obscuring the text or slowing down repeat users.
4. **Dirty-state preservation on output textareas (`state.dirty`):** Allows resolving clue cards to regenerate unedited outputs while protecting any manual edits the employee already made.

---

## 4. APIs, AI Models, Datasets, Libraries, Templates & External Services

| Category | Used in BriefReady | Details |
| :--- | :--- | :--- |
| **External APIs** | None | Runs 100% offline in the browser. Uses standard W3C Browser APIs only (`navigator.clipboard`, `document.execCommand` fallback, `requestAnimationFrame`, `window.matchMedia`, `getBoundingClientRect`, `scrollIntoView`). |
| **AI / ML Models** | None | Uses deterministic regular-expression and rule-based pattern matching (`analyze(text)`), avoiding hallucinated requirements and external inference latency. |
| **Datasets / Rule Tables** | Built-in curated rule tables | In-file domain dictionaries inside `index.html`: `TYPE` (project types), `PGN`/`NAMES` (page counts & names), `FEATS` (19 feature patterns + follow-up questions), `TECH` (19 platforms/stacks), `VAGUE` (11 ambiguity categories with priority weights `1–3`), `DL1`/`DL2` (date/duration patterns), `FIELDS`, `PRE`, and built-in sample `EX`. |
| **Libraries & Frameworks** | None | Zero third-party JS/CSS libraries or icon packs; all UI, SVG magnifying glass, string connector, and confetti particles are vanilla HTML/CSS/JS. |
| **Templates** | Custom-built | Brief, Deliverables Checklist, and Client Question email templates are generated dynamically by `brief()`, `checklist()`, and `questions()`. |
| **External Services** | None at runtime | Optional static hosting via **GitHub Pages** (`.github/workflows/pages.yml`) for judge-accessible deployment. |

---

## 5. Evidence of User Testing & Structured Feedback

> **Note:** No fabricated user-testing results are included. Use [USER_TESTING.md](./USER_TESTING.md) to run structured 5-minute trials with 3–5 teammates/clients and record real scores, observations, and post-feedback fixes before submission.

---

## 6. Team Member Contributions

> **Action required:** Replace the placeholders below with each team member's real name and verified contribution before final submission.

| Team Member | Role | Specific Contributions |
| :--- | :--- | :--- |
| `[Team Member 1]` | `[e.g., Product & Rule Engine]` | `[e.g., Designed 12-field brief analyzer, vague-word rules, and priority question generator]` |
| `[Team Member 2]` | `[e.g., UI & Detective Animations]` | `[e.g., Built magnifying-glass scan overlay, SVG string tether, Case Clarity Meter, and dark mode]` |
| `[Team Member 3]` | `[e.g., QA, Testing & Docs]` | `[e.g., Conducted user testing sessions, compiled feedback, and prepared deployment & documentation]` |