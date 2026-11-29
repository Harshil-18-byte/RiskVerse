# Contributing to RiskVerse

## Principles

1. Preserve first-principles teaching.
2. Keep formulas, units, sign conventions, assumptions, and limitations explicit.
3. Distinguish public curriculum organization from original supplementary teaching.
4. Do not reproduce proprietary study-material prose.
5. Keep visual depth meaningful and maintain reduced-motion fallbacks.
6. Keep calculators transparent: show formulas, substitutions, steps, results, and interpretation.

## Development workflow

```mermaid
flowchart LR
    I[Open issue] --> B[Create branch]
    B --> E[Edit one concern]
    E --> T[Test locally]
    T --> R[Review content accuracy]
    R --> P[Open pull request]
```

## Content checklist

- Define the concept precisely.
- Explain the economic purpose.
- State assumptions and boundary conditions.
- Explain every formula variable.
- Include a worked method or case.
- Include professional application.
- Identify common mistakes and exam traps.
- Add recall or assessment prompts.
- Identify whether material is curriculum-aligned or supplementary.

## Code checklist

- Use semantic HTML.
- Preserve keyboard navigation.
- Respect `prefers-reduced-motion`.
- Avoid adding a build dependency unless it materially improves the project.
- Test direct navigation and GitHub Pages subpath behavior.
- Do not commit credentials, tokens, learner data, or generated secrets.

## Commit messages

Use clear, plain descriptions such as `Add quantitative chapter curriculum data` or `Create step-by-step risk calculators`. Do not require conventional-commit prefixes.

