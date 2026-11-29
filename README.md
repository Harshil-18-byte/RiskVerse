# RiskVerse

RiskVerse is a browser-based FRM Part I learning platform designed for conceptual, mathematical, practical, and exam-oriented mastery. It combines a structured four-book curriculum, individual chapter lessons, revision and practice workspaces, progress tracking, interactive 3D learning objects, and a multipage quantitative Risk Lab.

> RiskVerse is an independent educational project. It is not affiliated with, endorsed by, or sponsored by GARP. FRM is a trademark of the Global Association of Risk Professionals. Curriculum titles are used only to organize original study material; proprietary textbook content is not reproduced.

## Live website

After GitHub Pages finishes deploying, the website will be available at:

**https://harshil-18-byte.github.io/RiskVerse/**

## What the platform contains

| Area | Purpose | Main files |
|---|---|---|
| Landing portal | Introduces the learning system and renders a monochrome risk surface | `index.html`, `styles.css`, `app.js` |
| Curriculum | Organizes all four FRM Part I books and 62 chapters | `curriculum.html`, `curriculum-data.js` |
| Book pages | Provides separate ordered chapter indexes for every book | `book-*.html` |
| Chapter engine | Builds detailed, query-driven chapter lessons | `chapter.html`, `app.js` |
| Progress | Stores study status locally in the browser | `tracker.html`, `app.js` |
| Practice | Provides the assessment architecture | `practice.html` |
| Revision | Provides the retention and review system | `revision.html` |
| Risk Lab | Provides spatial models, calculators, quant topics, markets, credit, and advanced models | `risk-lab*.html`, `risklab-*.js`, `risklab-*.css` |

## Curriculum structure

```mermaid
pie showData
    title FRM Part I curriculum weight
    "Foundations of Risk Management" : 20
    "Quantitative Analysis" : 20
    "Financial Markets and Products" : 30
    "Valuation and Risk Models" : 30
```

| Book | Chapters in RiskVerse | Weight represented in the interface |
|---|---:|---:|
| Foundations of Risk Management | 11 | 20% |
| Quantitative Analysis | 15 | 20% |
| Financial Markets and Products | 20 | 30% |
| Valuation and Risk Models | 16 | 30% |
| **Total** | **62** | **100%** |

## Learning architecture

```mermaid
flowchart LR
    A[Choose a book] --> B[Open a chapter]
    B --> C[Build intuition]
    C --> D[Study assumptions]
    D --> E[Derive formulas]
    E --> F[Apply to a case]
    F --> G[Answer questions]
    G --> H{Mastery demonstrated?}
    H -- No --> I[Record the error]
    I --> J[Schedule revision]
    J --> C
    H -- Yes --> K[Advance to next chapter]
```

Every dynamically generated chapter includes:

1. A rotating 3D concept model.
2. A guided first-principles lesson.
3. Core concepts and terminology.
4. Prerequisite knowledge.
5. Variables and evidence mapping.
6. Mathematical relationships.
7. A derivation workshop.
8. A worked-example protocol.
9. A professional application.
10. An applied case study.
11. Assumptions and limitations.
12. Common mistakes and exam traps.
13. Concept comparisons.
14. Active-recall cards.
15. Conceptual, numerical, and professional practice prompts.
16. A chapter assessment gate.
17. A spaced-repetition schedule.
18. A close-out summary.

## Risk Lab map

```mermaid
flowchart TB
    L[Risk Lab Home] --> S[3D Showroom]
    L --> C[Risk Calculators]
    L --> Q[Quant Studio]
    L --> M[Markets Studio]
    L --> R[Credit and Operations]
    L --> A[Advanced Models]
    L --> G[Glossary]
    C --> C1[VaR and Expected Shortfall]
    C --> C2[Portfolio volatility]
    C --> C3[Backtesting]
    C --> C4[Bond duration and DV01]
    Q --> Q1[Bayes]
    Q --> Q2[Sample moments]
    Q --> Q3[OLS regression]
    Q --> Q4[EWMA volatility]
    A --> A1[Monte Carlo and bootstrapping]
    A --> A2[GARCH, EVT, copulas, PCA]
    A --> A3[Greeks, xVA, liquidity]
    A --> A4[ML and model validation]
```

The calculators show formulas, entered values, substituted values, intermediate arithmetic, final results, interpretation, and model limitations. They are educational implementations and must not be used as production risk engines or investment advice.

## Technical architecture

RiskVerse intentionally uses a static architecture so it can run directly on GitHub Pages without a build step, server, database, or paid infrastructure.

```mermaid
flowchart TD
    U[Browser] --> H[Static HTML pages]
    H --> CSS[Shared CSS systems]
    H --> JS[Vanilla JavaScript]
    JS --> DATA[curriculum-data.js]
    JS --> LS[Browser localStorage]
    JS --> CANVAS[Canvas and CSS 3D visuals]
    GH[GitHub repository] --> ACTION[Pages deployment workflow]
    ACTION --> CDN[GitHub Pages CDN]
    CDN --> U
```

### Technology choices

- Semantic HTML5 for page structure.
- CSS Grid, Flexbox, perspective transforms, and CSS 3D geometry.
- Canvas 2D for the animated landing-page risk surface.
- Vanilla JavaScript for curriculum rendering, lesson generation, calculators, local progress, and navigation.
- Browser `localStorage` for persistent tracker selections.
- Mermaid in Markdown documentation for repository-native diagrams.
- GitHub Actions and GitHub Pages for deployment.

No package manager or compilation step is required.

## Run locally

### Option 1: open directly

Open `index.html` in a modern browser. Most functionality works directly from the filesystem.

### Option 2: local HTTP server

Recommended because it matches the deployed environment more closely:

```bash
python3 -m http.server 4174
```

Then open:

```text
http://localhost:4174/
```

## GitHub Pages deployment

This repository includes `.github/workflows/pages.yml`. On every push to `main`, GitHub Actions uploads the repository as a static Pages artifact and deploys it.

If Pages is not enabled automatically:

1. Open the repository on GitHub.
2. Select **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Open **Actions** and wait for the `Deploy RiskVerse to GitHub Pages` workflow to finish.
6. Visit `https://harshil-18-byte.github.io/RiskVerse/`.

See [DEPLOYMENT.md](DEPLOYMENT.md) for troubleshooting and verification.

## Project tree

```text
RiskVerse/
├── index.html
├── curriculum.html
├── curriculum-data.js
├── chapter.html
├── book-foundations.html
├── book-quantitative.html
├── book-markets.html
├── book-valuation.html
├── tracker.html
├── practice.html
├── revision.html
├── risk-lab.html
├── risk-lab-showroom.html
├── risk-lab-calculators.html
├── risk-lab-quant.html
├── risk-lab-markets.html
├── risk-lab-credit.html
├── risk-lab-advanced.html
├── risk-lab-glossary.html
├── app.js
├── risklab-calc.js
├── risklab-nav.js
├── styles.css
├── risklab-pages.css
├── risklab-theme.css
├── risklab-force-light.css
├── risklab-legacy-theme.css
├── assets/
│   └── riskverse-logo.png
├── .github/workflows/pages.yml
└── documentation files
```

## Data and privacy

- The project has no backend.
- No learner information is transmitted by the application.
- Tracker selections are stored only in the current browser using `localStorage`.
- Clearing site data resets locally stored progress.
- Calculator inputs remain in the browser and are not uploaded.

## Accessibility and performance

- Semantic headings and links are used throughout.
- Canvas elements include accessible labels.
- Reduced-motion preferences disable continuous 3D rotation and nonessential animation.
- Responsive layouts adapt to mobile and tablet widths.
- Device pixel ratio is capped for the animated risk surface.
- Static deployment keeps hosting and runtime overhead low.

## Content integrity

The public curriculum structure is used as an organizational reference. Explanations, practice prompts, diagrams, cases, formula walkthroughs, and Risk Lab content are original supplementary materials. Users should verify exam-year details against official GARP materials.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — system structure and rendering flow.
- [CURRICULUM.md](CURRICULUM.md) — books, chapters, learning model, and content boundaries.
- [DEPLOYMENT.md](DEPLOYMENT.md) — local use and GitHub Pages deployment.
- [CONTRIBUTING.md](CONTRIBUTING.md) — development and content contribution standards.
- [SECURITY.md](SECURITY.md) — security and vulnerability reporting.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community participation standards.

## License

See [LICENSE](LICENSE).

