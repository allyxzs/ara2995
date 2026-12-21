# Contributing to ARA 2995 · Host

Thanks for helping the Home Safety Host stay welcoming, safe and private.

## Ground rules
- **Local-first:** no trackers, analytics, external fonts, CDNs or network calls for core features. Everything must work offline from `index.html`.
- **Trilingual parity (i18n):** every user-facing string ships in English, Português (pt-BR) and Español in the same change. Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes.
- **Safety first:** hosting advice must be practical and non-alarmist. Never publish real addresses, alarm codes, guest health details or photos of someone's home.
- **Accessibility:** keep semantic HTML, visible focus, sufficient contrast and keyboard operation.

## Development
1. Fork and clone the repository.
2. Open `index.html` in a browser; there is no build step and no dependency install.
3. Make focused changes with clear commit messages.
4. Run the tests before opening a pull request:

```bash
node tests/run.mjs
```

The test script checks that the page, READMEs, banner, guide, scenarios and workflows exist and that the three locales are present.

## Pull requests
- Describe what changed, why, and how you tested it (`node tests/run.mjs` output).
- Include screenshots for visual changes in EN, PT and ES if layout or text length changed.
- Keep each pull request to one topic; small, reviewable commits are welcome.
- Update `CHANGELOG.md` under Unreleased for user-visible changes.

## Reporting issues
Use fictional examples only. For a safety-content concern, explain the scenario and the safer alternative you propose in any of the three languages.
