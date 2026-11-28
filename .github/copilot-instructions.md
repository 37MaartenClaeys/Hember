# Project instructions

## Repository overview

- Hember is a Dutch-language, static band website.
- The deployable website is in `docs/`.
- `docs/index.html` is the complete page: HTML structure, inline CSS, and the inline concert-list script.
- `docs/concerten.json` is the source for future concert listings. Its records use `datum`, `locatie`, `plaats`, `link`, and `linktekst`.
- `docs/fotos/` contains the images referenced by the page.
- There is no package manager, build step, framework, test runner, or configured linter.

## Editing rules

- Keep the implementation as a static, dependency-free page unless the user explicitly requests a toolchain or file split.
- Edit `docs/index.html` for page structure, styling, and inline behavior. Edit `docs/concerten.json` only for concert data.
- Preserve the existing single-page, Dutch-language structure and section IDs: `muziek`, `concerten`, `over`, and `contact`.
- Preserve all existing user-facing copy and the placeholder Hember content unless the task explicitly asks to replace it.
- Do not invent real band members, biographies, booking details, ticket URLs, or social/profile URLs. Leave `#` placeholders or placeholder text as placeholders.
- Keep CSS in the existing `<style>` block and reuse the variables and component classes in `docs/index.html`.
- Preserve the current dark ink background, indigo/violet/teal/ice palette, rounded glass panels, responsive fluid typography, and grayscale photo treatment.
- Keep layout changes responsive, including the mobile fallback and the two-column photo/gallery arrangements.
- Preserve the inline concert behavior: future dates only, ascending date order, Dutch (`nl-BE`) formatting, a hidden empty state, and a load-error state.
- Use ISO `YYYY-MM-DD` values in `docs/concerten.json`. Keep optional fields optional and retain safe handling of missing `locatie`, `plaats`, `link`, or `linktekst`.
- Reference local images with paths relative to `docs/`, and verify that every added image exists and has useful alt text.
- Preserve semantic landmarks, `lang="nl"`, heading/anchor coherence, visible keyboard focus, sufficient contrast, and reduced-motion behavior.
- Keep external embedded content privacy-conscious and lazy-loaded where appropriate; preserve `referrerpolicy`, `allow`, and `noopener` for external links.

## Validation

- There is no automated test suite. Use the smallest relevant checks and test the page as served by a local HTTP server.
- Validate concert data with `python3 -m json.tool docs/concerten.json`.
- From the repository root, run `python3 -m http.server 4173 --directory docs`, then check `http://localhost:4173/` and `http://localhost:4173/concerten.json`.
- After HTML or CSS changes, inspect desktop and narrow/mobile layouts in a browser. Verify navigation, image loading, keyboard focus, contrast, reduced motion, the concert empty/error states, and placeholder links.
- Inspect the final diff and avoid unrelated changes or adding generated files.
