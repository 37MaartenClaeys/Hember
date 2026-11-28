# Project instructions

## Repository overview

- This is a static, Dutch-language website for the Hember pop band.
- The main implementation is `Index.html1/Index.html`; it contains HTML, CSS, and a small inline data/content structure with no build step or framework.
- `README.md` currently contains only the project name.
- There is no package manager, test runner, or configured linting setup.

## Editing rules

- Prefer focused changes in `Index.html1/Index.html` unless the task explicitly calls for splitting the site into separate files or adding a toolchain.
- Preserve the existing single-page structure and Dutch-language navigation and content.
- Do not replace placeholder band content or external URLs (Spotify, YouTube, Instagram, Facebook, or tickets) with invented real-world details.
- Keep inline CSS in the existing `<style>` block and use the existing custom properties and named classes unless a consistent reason requires a change.
- Follow the existing visual design: warm ember/orange accent, plum and ink backgrounds, blush and lilac text, compact spacing, rounded pills, and strong display typography.
- Keep changes responsive. Preserve the desktop two-column release layout and mobile-first fallback.
- Preserve accessibility: semantic landmarks, `lang="nl"`, descriptive link text, visible focus styles, sufficient contrast, reduced-motion handling, and appropriate `aria-label` or `role` attributes where needed.
- Maintain valid HTML and ensure that anchors, heading levels, and section IDs remain coherent.

## Validation

- For HTML or CSS changes, open the page in a browser and verify desktop and narrow/mobile layouts.
- Check keyboard focus, anchor navigation, image/cover accessibility, reduced-motion behavior, and the placeholder/href states.
- Before finishing, inspect the final diff and check for accidental changes outside the requested scope.
- If a change introduces a build, package script, or test command, document it in `README.md` and keep the instructions updated.
