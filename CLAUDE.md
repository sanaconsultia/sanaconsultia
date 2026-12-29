# SanaConsultIA — Project instructions

## Project overview

- This is a bilingual (Spanish and Catalan) static website for SanaConsultIA.
- The site is hosted on GitHub Pages from the `main` branch. Pushing to `main` publishes changes.
- Preserve the existing visual design, page structure, responsive behavior, and language selector unless the user explicitly asks to change them.
- Do not publish, push, or deploy unless the user explicitly asks for publication.

## Languages and content

- Keep all user-facing content available in both Spanish and Catalan.
- Write natural, idiomatic copy in each language; do not rely on literal translation.
- On pages using `data-es` and `data-ca`, update both values and the element’s initial text when needed.
- Keep each Catalan presentation (`presentaciones/*-ca.html`) faithful to its Spanish counterpart: both must describe the same service, features, conditions, and contact options.
- Maintain correct language metadata and localized page titles and descriptions.
- Preserve the distinction between the two languages throughout navigation, forms, notices, legal copy, and consent UI.

## Facts and business constraints

- Do not change established implementation or maintenance prices, contact forms, phone/WhatsApp numbers, or the Fulvia case facts without explicit instruction.
- The Fulvia website chatbot helps manage reservations; Fulvia personally answers incoming WhatsApp enquiries. Do not describe those WhatsApp replies as automated.
- The restaurant voice agent supports Spanish and Catalan.
- Do not invent statistics, customer outcomes, guarantees, or service capabilities. Flag claims that lack a verified source instead of presenting them as confirmed facts.
- Keep optional analytics and advertising disabled unless the user explicitly asks to configure them and provides the required account identifiers. The user requires solutions with no cost.
- Preserve the cookie-consent gate: optional analytics and advertising scripts must not load before the corresponding consent is given.

## Relevant files

- `index.html`: homepage, language selector, services, contact form, metadata, and links to the sector presentations.
- `portfolio.html`: project and proposal examples, including the Fulvia case.
- `presentaciones/`: Spanish sector pages and their Catalan counterparts.
- `aviso-legal.html`, `politica-privacidad.html`, `politica-cookies.html`: bilingual legal information.
- `js/cookie-consent.js` and `css/cookie-consent.css`: consent behavior and styling.
- `src/hero-network.js`: Three.js hero-network source.
- `js/hero-network.bundle.js`: locally bundled hero-network script loaded by the site.

## Development and validation

- Install dependencies only when required by a dependency change or a missing-dependency error:
  - `npm install`
- Rebuild the local Three.js bundle after changing its source:
  - `npm run build`
- Run `node --check js\cookie-consent.js` after editing the consent script.
- Run `git diff --check` before considering a change complete.
- For content changes, check both language versions and all corresponding presentation pairs.
- When practical, inspect the affected pages at mobile and desktop widths and check the browser console.
- Do not include generated or unrelated files in a commit. Review `git status` and the full diff before committing.

## Change workflow

1. Inspect the relevant files and current repository state before editing.
2. Make focused changes that follow the existing HTML, CSS, and JavaScript patterns.
3. Keep the Spanish and Catalan versions consistent in meaning and behavior.
4. Run the smallest relevant validation commands and report any remaining unverified claims or limitations.
5. Commit or publish only when the user explicitly requests it.
