# Security Policy

## Supported version

The latest state of the `main` branch is supported.

## Reporting a vulnerability

Do not publish sensitive vulnerability details in a public issue. Use GitHub private vulnerability reporting if it is enabled for the repository, or contact the repository owner privately through an appropriate GitHub channel.

Include:

- The affected file and page.
- Reproduction steps.
- Expected and observed behavior.
- Potential impact.
- A suggested mitigation, if available.

## Security model

RiskVerse is a static client-side application. It has no application server, user account system, database, or payment processing. Tracker selections are stored locally in the browser. Calculator values are processed locally.

```mermaid
flowchart TD
    B[Browser] --> S[Static GitHub Pages files]
    B --> L[localStorage]
    B --> C[Local calculations]
    S -. no application API .-> N[No backend]
```

## Maintainer checklist

- Keep GitHub Actions pinned to trusted official actions.
- Review changes to external font requests.
- Avoid inserting untrusted HTML.
- Do not add secrets to JavaScript or workflow files.
- Maintain least-privilege workflow permissions.
- Treat calculator output as educational rather than authoritative financial advice.

