# Deployment Guide

## GitHub Pages

The repository deploys as a static website through GitHub Actions.

```mermaid
flowchart LR
    P[Push main] --> W[Pages workflow]
    W --> C[Checkout]
    C --> U[Upload artifact]
    U --> D[Deploy Pages]
    D --> URL[Public RiskVerse URL]
```

### Enable Pages

1. Open repository **Settings**.
2. Select **Pages**.
3. Set the source to **GitHub Actions**.
4. Open the **Actions** tab.
5. Select **Deploy RiskVerse to GitHub Pages**.
6. Wait for both build and deploy jobs to succeed.

Expected address:

```text
https://harshil-18-byte.github.io/RiskVerse/
```

## Local preview

```bash
git clone https://github.com/Harshil-18-byte/RiskVerse.git
cd RiskVerse
python3 -m http.server 4174
```

Visit `http://localhost:4174/`.

## Verification checklist

- Landing page loads without a 404.
- Logo is visible.
- All four book pages render chapter cards.
- A chapter query such as `chapter.html?book=quantitative&c=0` loads.
- Risk Lab navigation reaches every internal page.
- Calculators produce step-by-step results.
- Browser console contains no uncaught errors.
- Mobile navigation and reduced-motion behavior work.

## Common problems

### Pages displays the README instead of the website

Confirm that Pages uses the GitHub Actions workflow and that `index.html` is located at the repository root.

### Assets return 404

Use relative paths. RiskVerse uses relative links so it works under the `/RiskVerse/` project subpath.

### Workflow has not run

Open Actions, enable workflows if prompted, and rerun the Pages workflow. Confirm that the repository allows Pages deployment.

### Old design remains visible

Hard-refresh the browser or wait for the Pages CDN to update after a successful deployment.

## Rollback

Use Git history to identify the last working commit. Revert the specific commit that introduced the problem rather than rewriting shared history.

