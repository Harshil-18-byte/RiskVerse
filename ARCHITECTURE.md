# RiskVerse Architecture

## System overview

RiskVerse is a zero-build static web application. HTML files define navigable destinations, shared CSS files define the visual systems, JavaScript renders curriculum data and performs calculations, and GitHub Pages serves the resulting files.

```mermaid
graph TD
    I[index.html] --> S[styles.css]
    I --> A[app.js]
    C[curriculum.html] --> S
    B[book pages] --> D[curriculum-data.js]
    B --> A
    CH[chapter.html] --> D
    CH --> A
    RL[Risk Lab pages] --> RP[risklab-pages.css]
    RL --> RT[risklab theme layers]
    RL --> RN[risklab-nav.js]
    RC[Calculator pages] --> RX[risklab-calc.js]
```

## Main application rendering

`curriculum-data.js` defines four book objects. Each contains a name, display color retained for data compatibility, examination weight, and ordered chapter tuples. `app.js` reads the `data-book` attribute on a book page to render its chapter index. `chapter.html` passes the selected book and chapter index through query parameters.

```mermaid
sequenceDiagram
    participant U as Learner
    participant B as Book page
    participant D as curriculum-data.js
    participant A as app.js
    participant C as chapter.html
    U->>B: Open book
    B->>D: Load curriculum data
    B->>A: Call renderBook
    A-->>B: Render ordered chapter cards
    U->>C: Select chapter with book and c parameters
    C->>D: Resolve book and chapter
    C->>A: Call renderLesson
    A-->>C: Render core, deep, and 3D lesson layers
```

## Chapter composition

The chapter page is generated in three stages:

1. `renderLesson()` creates the initial chapter heading, concept list, formulas, practice sequence, and assessment gate.
2. `enhanceLesson()` appends objectives, prerequisites, intuition, applications, assumptions, recall, assessment, and revision material.
3. `expandLessonDepth()` prepends the 3D concept model and adds guided prose, evidence mapping, derivation, cases, comparisons, extended practice, and summary content.

This architecture makes every chapter consistently structured while allowing chapter-specific titles, concept lists, and formulas.

## Risk Lab architecture

```mermaid
graph LR
    N[risklab-nav.js] --> P[All multipage Risk Lab pages]
    T[risklab-pages.css] --> P
    F[risklab-force-light.css] --> T
    C[risklab-calc.js] --> CALC[Calculators and Quant Studio]
    LEG[risklab-legacy-theme.css] --> HOME[Risk Lab landing]
```

The Risk Lab has separate pages for navigation clarity. `risklab-nav.js` injects the internal navigation and theme link. `risklab-calc.js` implements transparent calculation functions whose outputs include intermediate steps and interpretation.

## State model

Only tracker selections persist. Each select element with `data-progress` maps to a key prefixed with `rv-` in browser `localStorage`.

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Learning
    Learning --> Practiced
    Practiced --> RevisionRequired
    RevisionRequired --> Practiced
    Practiced --> Mastered
    Mastered --> RevisionRequired: recall deteriorates
```

## Visual rendering

- The landing risk surface uses a Canvas 2D projection of a three-dimensional grid.
- Curriculum weights use CSS perspective and extruded columns.
- Chapter models use a six-face CSS cube with a reduced-motion fallback.
- Risk Lab spatial models use Canvas and CSS transforms.
- Text, labels, legends, and exact numerical values remain semantic DOM content.

## Deployment architecture

```mermaid
sequenceDiagram
    participant G as Git push
    participant A as GitHub Actions
    participant P as Pages artifact
    participant D as GitHub Pages
    G->>A: Push to main
    A->>A: Checkout repository
    A->>P: Upload static site
    P->>D: Deploy
    D-->>D: Serve over HTTPS and CDN
```

## Extension points

- Add formulas to the `FORMULAS` object in `app.js`.
- Add chapters only after verifying the applicable official curriculum source.
- Add Risk Lab calculators in `risklab-calc.js` with visible formulas and intermediate steps.
- Add a Risk Lab page by including `risklab-pages.css`, loading `risklab-nav.js`, and calling `mountLabNav()`.
- Keep official curriculum material distinguishable from original supplementary explanations.

