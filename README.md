# NaderNemati.github.io

Personal academic website of Nader Nemati, hosted with GitHub Pages at <https://nadernemati.github.io/>.

## Maintenance

- `index.html` contains the live page structure, styles, and interactive behavior, including the responsive research map and career timeline.
- Original institutional logos are stored in `assets/logos/`. Keep their proportions and colors intact; do not apply grayscale or silhouette filters.
- The header uses the University of Turku emblem cropped from its existing wordmark, with a square button matching the other profile buttons. The email link is intentionally wider.
- The three Turku PET Centre research appointments (June 2024–March 2025, February–August 2026, and August 2026–present) display both the University of Turku and Turku PET Centre emblems together. Cropping is performed with inline SVG viewBoxes, leaving the original PNG artwork unchanged.
- Career logo tiles use fixed dimensions. Hover and keyboard focus may highlight the card, but must not resize or zoom its logo.
- The full-width hero background fades into the About section's theme background. Keep the final gradient stop synchronized with the `--alt` color in both themes.

## Visual regression checklist

Check desktop, tablet, and mobile layouts in dark and light mode: header-to-About transition, equal-sized profile buttons, email width, paired logos, SBU emblem fit, logo stability on hover/focus, and research map/navigation links.
